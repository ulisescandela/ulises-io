---
title: "Respeta only-if-cached en una caché HTTP con Python"
category: "Programación"
date: "2026-12-31"
excerpt: "Implementa lecturas HTTP restringidas a caché, respuestas 504 y pruebas que comprueban que no se consulta al origen."
published: true
tags: ["Python", "Backend", "HTTP", "Tutorial"]
---

Una caché no siempre tiene permiso para consultar al servidor de origen. Imagina un cliente que necesita mostrar información disponible localmente sin activar una petición costosa. Si no existe una representación reutilizable, prefiere recibir un error explícito. HTTP ofrece la directiva de petición `only-if-cached` para expresar esa intención.

En el [capítulo anterior](/blog/invalidacion-cache-http-metodos-inseguros-python) estudiamos la invalidación tras escrituras. Ahora vamos a controlar el camino de lectura cuando el cliente no quiere una consulta al origen.

## Objetivo y entorno

Construiremos un componente local para Python 3.10 o posterior, sin dependencias externas. Necesitas conocer funciones, clases y diccionarios. Crea un directorio con dos archivos: `cache.py` y `test_cache.py`. El objetivo no es implementar un proxy completo, sino separar la decisión de reutilización del acceso a la red y probar que el origen no se invoca cuando está prohibido.

## El contrato de lectura

La [RFC 9111, sección 5.2.1.7](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.2.1.7) describe la directiva. Una caché que la respeta debería devolver una respuesta almacenada compatible con las restricciones de la petición o un estado 504. En este ejemplo adoptaremos esa política estrictamente. El 504 no significa necesariamente que haya ocurrido un timeout real: aquí comunica que no podemos satisfacer la petición desde la caché.

Una entrada presente no equivale a una entrada utilizable. Puede haber expirado, pertenecer a otra variante o necesitar validación. Nuestro modelo es deliberadamente conservador: no sirve entradas expiradas, incluso cuando otras políticas HTTP podrían permitirlo.

| Situación | Solo caché | Lectura normal |
|---|---|---|
| Entrada fresca compatible | Respuesta local | Respuesta local |
| Entrada ausente o expirada | 504 | Consultar origen |
| Validación requerida | 504 | Consultar origen |

La bandera de validación representa una decisión tomada antes por la capa HTTP, por ejemplo ante una directiva no-cache. No implementaremos el análisis de encabezados ni la negociación de contenido. La clave debe identificar una representación ya seleccionada de forma segura.

## Implementación

Guarda este código en cache.py.

```python
from dataclasses import dataclass
from time import monotonic
from collections import OrderedDict
from typing import Callable

@dataclass(frozen=True)
class Response:
    status: int
    body: bytes

class Cache:
    def __init__(self, capacity=32, clock=monotonic):
        if capacity < 1:
            raise ValueError("capacity must be positive")
        self.capacity = capacity
        self.clock = clock
        self.entries = OrderedDict()

    def put(self, key, response, ttl):
        if response.status != 200 or not 0 < ttl <= 3600:
            return
        self.entries[key] = (response, self.clock() + ttl)
        self.entries.move_to_end(key)
        while len(self.entries) > self.capacity:
            self.entries.popitem(last=False)

    def get(self, key, *, only_if_cached=False,
            require_validation=False,
            origin: Callable[[], Response]):
        entry = self.entries.get(key)
        if entry:
            response, expires = entry
            if self.clock() >= expires:
                del self.entries[key]
            elif not require_validation:
                self.entries.move_to_end(key)
                return response
        if only_if_cached:
            return Response(504, b"")
        return origin()
```

La clase almacena respuestas inmutables y su instante de expiración. El reloj monotónico evita que un ajuste del reloj civil prolongue artificialmente la vigencia de una entrada. Inyectar el reloj también permite probar el límite exacto sin esperar segundos reales.

La capacidad limita el número de entradas. OrderedDict permite mover al final una entrada utilizada y expulsar la menos reciente. La política de escritura acepta únicamente respuestas 200 con un TTL positivo de hasta una hora. Es una restricción local del ejemplo, no una regla general de HTTP. La capa que llama a put debe decidir previamente si la respuesta es almacenable.

El orden de las condiciones en get importa. Primero comprobamos si existe una respuesta fresca y si puede reutilizarse. Después comprobamos la restricción de acceso al origen. Solo entonces llamamos a la función origin. Si invirtiéramos las dos últimas operaciones, podríamos iniciar una petición externa antes de descubrir que estaba prohibida.

La función origin es un parámetro obligatorio incluso para las lecturas restringidas. Esto mantiene una interfaz común y permite usar un contador en las pruebas. No se ejecuta automáticamente al pasarla como argumento. Una lectura normal que falla en caché devuelve el resultado del origen sin almacenarlo; la admisión debe realizarse explícitamente tras evaluar sus encabezados.

## Pruebas reproducibles

Guarda lo siguiente en test_cache.py.

```python
import unittest
from cache import Cache, Response

class CacheTests(unittest.TestCase):
    def setUp(self):
        self.now = 0
        self.cache = Cache(2, lambda: self.now)
        self.calls = 0
        self.ok = Response(200, b"hello")

    def origin(self):
        self.calls += 1
        return self.ok

    def test_hit(self):
        self.cache.put("a", self.ok, 5)
        self.assertEqual(self.cache.get("a", only_if_cached=True,
                                        origin=self.origin), self.ok)
        self.assertEqual(self.calls, 0)

    def test_miss(self):
        self.assertEqual(self.cache.get("a", only_if_cached=True,
                                        origin=self.origin).status, 504)
        self.assertEqual(self.calls, 0)

    def test_expiry(self):
        self.cache.put("a", self.ok, 5)
        self.now = 5
        self.assertEqual(self.cache.get("a", only_if_cached=True,
                                        origin=self.origin).status, 504)
        self.assertEqual(self.calls, 0)

    def test_validation(self):
        self.cache.put("a", self.ok, 5)
        self.assertEqual(self.cache.get("a", only_if_cached=True,
                         require_validation=True, origin=self.origin).status, 504)
        self.assertEqual(self.calls, 0)

    def test_normal_miss(self):
        self.assertEqual(self.cache.get("a", origin=self.origin), self.ok)
        self.assertEqual(self.calls, 1)

    def test_eviction(self):
        for key in ("a", "b", "c"):
            self.cache.put(key, self.ok, 5)
        self.assertEqual(self.cache.get("a", only_if_cached=True,
                                        origin=self.origin).status, 504)
        self.assertEqual(self.calls, 0)

if __name__ == "__main__":
    unittest.main()
```

Ejecuta `python -m unittest -v` desde el directorio. El resultado esperado es seis pruebas exitosas. No necesitas acceso a Internet. El contador calls es una comprobación esencial: verificar solamente el código 504 no detectaría una llamada al origen realizada antes de devolver el error.

La prueba de expiración fija el reloj exactamente en el límite. La de validación muestra que una entrada fresca tampoco basta si el cliente exige consultar al origen. La de expulsión demuestra que la ausencia puede deberse a presión de memoria, no solo a una primera visita.

## Integración y errores frecuentes

En un servicio real, analiza las directivas HTTP antes de invocar el componente. Los nombres de las directivas no distinguen mayúsculas de minúsculas. Utiliza un analizador que respete la gramática HTTP en vez de dividir ingenuamente cualquier encabezado por comas. Si la petición exige validación y prohíbe consultar al origen, no elimines una de las restricciones para obtener una respuesta exitosa.

No conviertas el 504 sintético en una entrada negativa: una petición normal posterior podría recuperar la representación correctamente. Tampoco reintentes automáticamente contra el origen cuando la política del cliente lo prohíbe. Si el origen falla durante una lectura normal, deja que la capa superior gestione la excepción con su política de errores.

## Seguridad y rendimiento

Una clave compartida entre usuarios puede exponer datos privados aunque la lógica de expiración sea correcta. Antes de guardar o consultar una entrada, aplica las reglas de autorización, admisión y selección de variantes. No permitas que una petición restringida omita esos controles. El ejemplo presupone claves confiables y respuestas públicas autorizadas.

Las operaciones de diccionario y actualización LRU tienen coste promedio constante. La capacidad no limita bytes: una respuesta enorme sigue pudiendo consumir mucha memoria. En producción establece también límites de tamaño. Este componente no sincroniza hilos ni procesos; si se comparte entre trabajadores, protege las operaciones compuestas y coordina la invalidación. Una caché distribuida puede requerir una política explícita sobre si consultar otro nodo cuenta como acceso permitido.

Registra por separado aciertos, fallos normales y fallos restringidos. Un aumento de 504 locales puede indicar una caché fría o una capacidad insuficiente, no una caída del servidor. Evita incluir claves sensibles en los registros.

## Conclusión

Separar la selección de una respuesta del permiso para consultar al origen hace que el comportamiento sea predecible. Una caché no debe confundir la ausencia de datos con autorización para obtenerlos. Este pequeño componente permite probar esa frontera sin red ni esperas.

Referencias: [RFC 9111: HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html), [time.monotonic](https://docs.python.org/3/library/time.html#time.monotonic), [OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict), [unittest](https://docs.python.org/3/library/unittest.html).
