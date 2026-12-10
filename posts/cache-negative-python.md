---
title: "Caché negativa en Python: guarda ausencias sin ocultar errores"
category: "Programación"
date: "2026-12-10"
excerpt: "Implementa una caché negativa con TTL independiente, capacidad limitada e invalidación explícita."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Una consulta que no encuentra un producto también consume recursos. Si miles de peticiones buscan el mismo identificador inexistente, repetir la consulta a la base de datos no aporta información nueva. Una caché negativa permite recordar temporalmente esa ausencia. El objetivo de este tutorial es construir una implementación pequeña que distinga una ausencia confirmada de un fallo de infraestructura.

## Contrato y entorno

Necesitas Python 3.11 o posterior y dos archivos en un directorio vacío: cache.py y test_cache.py. No necesitas instalar paquetes. El cargador recibe una clave y devuelve una cadena o None cuando el registro realmente no existe. Si no puede consultar el origen, debe lanzar una excepción. No conviertas un timeout en None: perderías la distinción entre desconocido e inexistente.

| Resultado | Acción |
| --- | --- |
| Registro encontrado | Guardar durante 60 segundos |
| Ausencia confirmada | Guardar durante 5 segundos |
| Error del origen | Propagar sin guardar |

Los valores son ilustrativos, no recomendaciones universales. Una ausencia suele tener una ventana menor porque un registro puede crearse inmediatamente después de la consulta. Un reloj monotónico mide intervalos sin depender de ajustes de hora del sistema.

## Implementación

Guarda este bloque en cache.py.

```python
from collections import OrderedDict
from time import monotonic

class Cache:
    def __init__(self, load, *, clock=monotonic, capacity=128):
        if capacity < 1:
            raise ValueError("capacity must be positive")
        self.load = load
        self.clock = clock
        self.capacity = capacity
        self.entries = OrderedDict()

    def get(self, key):
        if key in self.entries:
            value, expires = self.entries[key]
            if self.clock() < expires:
                self.entries.move_to_end(key)
                return value
            del self.entries[key]
        value = self.load(key)
        ttl = 5 if value is None else 60
        self.entries[key] = (value, self.clock() + ttl)
        while len(self.entries) > self.capacity:
            self.entries.popitem(last=False)
        return value

    def invalidate(self, key):
        self.entries.pop(key, None)
```

La pertenencia de la clave al diccionario distingue un fallo de caché de un resultado None almacenado. No uses una condición basada en la verdad del valor: una cadena vacía también puede ser válida. Cada entrada conserva su propio vencimiento. Al alcanzar exactamente el límite se consulta nuevamente el origen. El reloj se lee después de cargar, de modo que la duración corresponde al resultado recibido.

OrderedDict permite mover una entrada consultada al final y expulsar la menos recientemente utilizada cuando se supera la capacidad. Esto limita el número de entradas, no sus bytes. La limpieza de entradas vencidas es perezosa: una entrada puede permanecer hasta su próxima consulta o expulsión. Si el cargador lanza una excepción, la asignación posterior nunca ocurre.

## Pruebas reproducibles

Guarda este bloque en test_cache.py y ejecuta `python -m unittest -v` desde el directorio. El resultado esperado son cinco pruebas exitosas. El reloj inyectado permite probar los límites sin dormir.

```python
import unittest
from cache import Cache

class Tests(unittest.TestCase):
    def setUp(self):
        self.now = 0
        self.calls = 0
        self.data = {}
        self.cache = Cache(self.load, clock=lambda: self.now, capacity=2)

    def load(self, key):
        self.calls += 1
        if key == "error":
            raise OSError("offline")
        return self.data.get(key)

    def test_missing(self):
        self.assertIsNone(self.cache.get("a"))
        self.data["a"] = "new"
        self.now = 4
        self.assertIsNone(self.cache.get("a"))
        self.assertEqual(self.calls, 1)
        self.now = 5
        self.assertEqual(self.cache.get("a"), "new")
        self.assertEqual(self.calls, 2)

    def test_failure(self):
        for _ in range(2):
            with self.assertRaises(OSError):
                self.cache.get("error")
        self.assertEqual(self.calls, 2)

    def test_invalidate(self):
        self.cache.get("a")
        self.data["a"] = "new"
        self.cache.invalidate("a")
        self.assertEqual(self.cache.get("a"), "new")

    def test_capacity(self):
        for key in ("a", "b", "c"):
            self.cache.get(key)
        self.cache.get("a")
        self.assertEqual(self.calls, 4)

    def test_positive(self):
        self.data["a"] = ""
        self.assertEqual(self.cache.get("a"), "")
        self.now = 59
        self.assertEqual(self.cache.get("a"), "")
        self.assertEqual(self.calls, 1)
        self.now = 60
        self.cache.get("a")
        self.assertEqual(self.calls, 2)
```

La primera prueba simula la creación de un registro después de una ausencia. Antes de cinco segundos sigue visible la ausencia; al llegar al límite aparece el nuevo valor. La segunda comprueba que una caída no se convierte en un falso resultado negativo. La tercera muestra cómo una escritura puede invalidar inmediatamente una entrada. La cuarta fuerza la expulsión y la quinta comprueba que una cadena vacía es un resultado positivo.

## Integración y seguridad

En una API, traduce None a 404 solamente cuando el cargador haya confirmado la ausencia. Una conexión fallida puede requerir 503; no debe producir un 404 cacheado. Invalida después de confirmar la transacción de creación o modificación, no antes: una lectura intermedia podría volver a guardar el estado anterior.

No compartas entradas entre usuarios con permisos diferentes. Si la visibilidad depende de un tenant, incluye el ámbito autorizado en la clave o evita cachear esa respuesta. Valida identificadores y limita solicitudes: un atacante puede generar claves únicas para expulsar entradas útiles. No registres claves sensibles sin redacción. La capacidad limita el daño en memoria pero no protege por sí sola la base de datos.

## Rendimiento y límites

Una consulta acertada al diccionario y una actualización de orden tienen coste promedio constante. El origen sigue dominando el coste de un fallo de caché. Mide por separado aciertos positivos, negativos, fallos, expulsiones y latencia del origen. Una tasa alta de aciertos negativos puede indicar clientes defectuosos o abuso, no necesariamente una mejora del producto.

Esta implementación es síncrona y está diseñada para un solo hilo. No comparte estado entre procesos ni evita consultas simultáneas. Si necesitas concurrencia, considera coordinación por clave; si necesitas coherencia distribuida, usa un almacenamiento compartido y una estrategia explícita de invalidación. Una caché no reemplaza las restricciones de integridad de la base de datos.

## Conclusión

Cachear ausencias es útil cuando la ausencia es un resultado legítimo y relativamente estable. Mantén separados los errores, usa vencimientos cortos y define cómo invalidar. Continúa con [caché TTL](/blog/cache-ttl-python-monotonic) y [single-flight](/blog/evitar-estampida-cache-python-asyncio). Referencias: [OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict), [monotonic](https://docs.python.org/3/library/time.html#time.monotonic) y [HTTP caching RFC 9111](https://www.rfc-editor.org/rfc/rfc9111).
