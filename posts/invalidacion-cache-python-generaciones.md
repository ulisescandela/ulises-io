---
title: "Evita repoblar una caché con datos obsoletos en Python mediante generaciones"
category: "Programación"
date: "2026-12-14"
excerpt: "Protege la invalidación de caché frente a lecturas concurrentes con tokens de generación, capacidad limitada y pruebas deterministas."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Eliminar una clave de una caché no siempre basta para invalidarla. Imagina que una lectura consulta la base de datos, otra operación actualiza el registro y elimina la entrada de caché, y finalmente la primera lectura termina y vuelve a guardar el valor anterior. La invalidación ocurrió correctamente, pero el resultado antiguo regresó.

En el tutorial de [limpieza de caché TTL](/blog/limpieza-cache-ttl-python-heap) usamos versiones para impedir que un registro de expiración antiguo borrara una escritura nueva. Hoy aplicaremos una idea relacionada al problema inverso: impedir que una carga antigua publique un valor después de una invalidación.

## Contrato y entorno

Necesitas Python 3.11 o posterior. Crea un directorio con dos archivos: cache.py y test_cache.py. No instalaremos paquetes. El ejemplo es una caché local compartida por hilos, con capacidad medida en claves, expulsión FIFO y una política explícita de reintentos. No es una caché distribuida ni implementa TTL.

Cada clave tiene un token de generación y un indicador de disponibilidad. Una lectura reserva una generación antes de consultar el origen. Al terminar, solo puede publicar si esa generación sigue existiendo y nadie ha publicado antes. Invalidar elimina la reserva junto con el valor. Si se recrea la clave, recibe otro token.

La diferencia entre una reserva y un valor disponible es importante: None puede ser un resultado válido. No debemos interpretarlo automáticamente como ausencia.

## Implementación completa

Guarda este código en cache.py.

```python
from threading import Lock
from itertools import count

class Cache:
    def __init__(self, capacity=128):
        if type(capacity) is not int or capacity < 1:
            raise ValueError("invalid capacity")
        self.capacity = capacity
        self.lock = Lock()
        self.seq = count()
        self.entries = {}

    def begin(self, key):
        with self.lock:
            if key not in self.entries:
                if len(self.entries) == self.capacity:
                    del self.entries[next(iter(self.entries))]
                self.entries[key] = (next(self.seq), False, None)
            return self.entries[key]

    def finish(self, key, token, value):
        with self.lock:
            entry = self.entries.get(key)
            if entry is None or entry[0] != token or entry[1]:
                return False
            self.entries[key] = (token, True, value)
            return True

    def invalidate(self, key):
        with self.lock:
            self.entries.pop(key, None)

    def get(self, key, load, attempts=3):
        for _ in range(attempts):
            token, ready, value = self.begin(key)
            if ready:
                return value
            value = load(key)
            if self.finish(key, token, value):
                return value
        raise RuntimeError("cache refill conflicted")
```

El bloqueo protege únicamente las operaciones sobre el diccionario y el contador. No lo mantenemos mientras se ejecuta load: una consulta lenta no debería impedir invalidar otra clave. La función finish realiza la comprobación y la escritura dentro de la misma sección crítica. Separarlas permitiría que otra invalidación ocurriera entre ambas operaciones.

El contador genera identificadores únicos durante la vida de la instancia. No usamos un contador independiente que se reinicie al eliminar una clave. Eso introduciría el problema ABA: una clave desaparece y reaparece con el mismo identificador, haciendo que una operación antigua parezca vigente.

La capacidad también incluye reservas pendientes. Si hay demasiadas claves, expulsamos la primera insertada. Esto mantiene acotado el número de entradas, aunque no limita el tamaño en bytes ni la cantidad de llamadas simultáneas al origen. Una carga expulsada pierde el derecho a publicar.

## Reproduce la carrera sin depender del planificador

En una consola de Python dentro del directorio ejecuta:

```python
from cache import Cache
c = Cache()
token, ready, value = c.begin("product:1")
c.invalidate("product:1")
print(c.finish("product:1", token, "old"))
print(c.get("product:1", lambda key: "new"))
```

La salida esperada es False y new, en líneas separadas. La primera operación representa una consulta que comenzó antes de la invalidación. No necesita un hilo real para demostrar el orden problemático: controlamos explícitamente las operaciones.

Si dos lectores comparten una generación, ambos pueden consultar el origen, pero solo el primero que publica gana. El otro vuelve a consultar la caché. Esto no sustituye el patrón [single-flight](/blog/evitar-estampida-cache-python-asyncio), que reduce cargas duplicadas; son garantías diferentes.

## Pruebas reproducibles

Guarda test_cache.py con este contenido.

```python
import unittest
from cache import Cache

class Tests(unittest.TestCase):
    def test_invalidation(self):
        c = Cache()
        token, _, _ = c.begin("a")
        c.invalidate("a")
        self.assertFalse(c.finish("a", token, "old"))
        self.assertEqual(c.get("a", lambda k: "new"), "new")

    def test_recreated_key(self):
        c = Cache(1)
        old, _, _ = c.begin("a")
        c.begin("b")
        new, _, _ = c.begin("a")
        self.assertNotEqual(old, new)
        self.assertFalse(c.finish("a", old, 1))
        self.assertTrue(c.finish("a", new, 2))

    def test_none(self):
        c = Cache()
        self.assertIsNone(c.get("a", lambda k: None))
        self.assertIsNone(c.get("a", lambda k: self.fail("loaded")))

    def test_retry(self):
        c = Cache()
        calls = []
        def load(key):
            calls.append(key)
            if len(calls) == 1:
                c.invalidate(key)
                return "old"
            return "new"
        self.assertEqual(c.get("a", load), "new")
        self.assertEqual(len(calls), 2)

    def test_failure(self):
        c = Cache()
        def load(key):
            raise OSError("origin unavailable")
        with self.assertRaises(OSError):
            c.get("a", load)
        self.assertEqual(c.get("a", lambda k: 42), 42)

    def test_competing_refills(self):
        c = Cache()
        token, _, _ = c.begin("a")
        self.assertTrue(c.finish("a", token, 1))
        self.assertFalse(c.finish("a", token, 2))
        self.assertEqual(c.get("a", lambda k: 3), 1)
```

Ejecuta python -m unittest -v. Se esperan seis pruebas exitosas. La prueba de recreación fuerza una expulsión y demuestra que un token anterior no se reutiliza. La de reintentos simula una invalidación durante la carga. La de fallos comprueba que un error del origen se propaga y no se convierte en un valor disponible.

## Integración con una base de datos

En un servicio que modifica productos, confirma primero la transacción de escritura y después invalida la clave correspondiente. Si invalidas antes de confirmar, una lectura puede obtener el dato anterior y publicarlo con una generación nueva. Si la transacción falla, no debes presentar la actualización como exitosa.

Aun siguiendo ese orden existe una ventana entre la confirmación y la invalidación. Además, una réplica de lectura retrasada puede devolver datos anteriores incluso después de invalidar. Los tokens protegen el orden local de las operaciones de caché, no prueban la frescura de una consulta externa. Para garantías más fuertes considera versiones persistentes de registros, lecturas del primario o un protocolo transaccional adecuado.

## Rendimiento y seguridad

Las operaciones de diccionario son normalmente de coste constante promedio. La expulsión FIFO evita ordenar todas las claves. El bloqueo serializa secciones críticas cortas, pero bajo contención puede aumentar la latencia. No confundas la complejidad promedio con una medición real.

Limita las llamadas al origen con un presupuesto de concurrencia y plazos. Los tres intentos predeterminados limitan las repeticiones por conflicto, no el tiempo de una consulta. Una carga con efectos secundarios no debe reintentarse de esta manera. Usa claves que incluyan el ámbito de autorización y no almacenes secretos en ellas. Si los valores son mutables, acuerda una política de copias o inmutabilidad para evitar modificaciones externas.

En varios procesos cada instancia mantiene generaciones independientes. Para invalidación distribuida necesitarás coordinación adicional; un mensaje perdido puede dejar una caché remota obsoleta. Tampoco garantizamos que una lectura ya completada antes de invalidar no llegue después al cliente. La garantía concreta es impedir publicaciones tardías de generaciones invalidadas.

## Conclusión

La invalidación es un protocolo, no solamente una eliminación. Separar la reserva de una carga y su publicación permite comprobar que el resultado todavía pertenece a una generación válida. Combina esta técnica con límites de capacidad, pruebas deterministas y una política de consistencia acorde al origen.

Referencias: [threading.Lock](https://docs.python.org/3/library/threading.html#lock-objects), [itertools.count](https://docs.python.org/3/library/itertools.html#itertools.count), [unittest](https://docs.python.org/3/library/unittest.html).
