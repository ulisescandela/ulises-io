---
title: "Crea una caché TTL limitada en Python con un reloj monotónico"
category: "Programación"
date: "2026-12-07"
excerpt: "Implementa una caché TTL con capacidad limitada, expulsión LRU y pruebas deterministas en Python."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Una consulta repetida a una base de datos o a una API consume tiempo y recursos aunque el resultado no haya cambiado. Una caché local permite reutilizar ese resultado durante un intervalo definido. El problema es que guardar resultados indefinidamente introduce datos obsoletos y un consumo de memoria sin límite. Vamos a resolver ambos problemas con una estructura pequeña que combina expiración temporal (TTL) y expulsión por uso reciente (LRU).

## Objetivo y requisitos

Necesitas Python 3.11 o posterior, una terminal y dos archivos: cache.py y test_cache.py. No hay dependencias externas. Construiremos una caché síncrona para un único hilo, con capacidad máxima expresada en número de entradas. Aprenderás a distinguir una ausencia de un valor None, a elegir un reloj adecuado y a comprobar la expiración sin esperar segundos reales.

## Dos políticas diferentes

TTL significa time to live. Si guardamos un precio a tiempo 100 con TTL de 30 segundos, deja de ser válido a tiempo 130. Leerlo a tiempo 120 no cambia su vencimiento. LRU significa least recently used: si la capacidad es dos y llegan tres claves distintas, eliminamos la menos recientemente utilizada entre las entradas vigentes. TTL responde a la pregunta de frescura; LRU responde a la pregunta de capacidad. Ninguna garantiza que el dato coincida con la fuente en todo momento.

Usaremos time.monotonic en lugar de time.time porque el primero no retrocede cuando cambia el reloj civil. Su origen es arbitrario: solo importan las diferencias entre lecturas del mismo reloj. No guardes sus valores en una base de datos para interpretarlos después de reiniciar el proceso.

## Implementación completa

Guarda lo siguiente en cache.py.

```python
import time
from collections import OrderedDict

class TTLCache:
    def __init__(self, capacity, ttl, clock=time.monotonic):
        if capacity < 1 or ttl <= 0:
            raise ValueError("positive capacity and TTL required")
        self.capacity = capacity
        self.ttl = ttl
        self.clock = clock
        self.data = OrderedDict()

    def get(self, key):
        now = self.clock()
        if key not in self.data:
            raise KeyError(key)
        value, expires = self.data[key]
        if now >= expires:
            del self.data[key]
            raise KeyError(key)
        self.data.move_to_end(key)
        return value

    def put(self, key, value):
        now = self.clock()
        for k, (_, expires) in list(self.data.items()):
            if now >= expires:
                del self.data[k]
        self.data[key] = (value, now + self.ttl)
        self.data.move_to_end(key)
        while len(self.data) > self.capacity:
            self.data.popitem(last=False)

if __name__ == "__main__":
    cache = TTLCache(2, 30)
    cache.put("product:1", 120)
    print(cache.get("product:1"))
```

Ejecuta `python cache.py`. El resultado esperado es 120. OrderedDict conserva el orden de las claves y permite mover una entrada al extremo final. Interpretamos ese extremo como el más recientemente utilizado. Cada valor interno es una tupla con el dato y su instante de expiración.

El método get primero comprueba la existencia de la clave. Si ha expirado, la elimina y produce KeyError, igual que una clave ausente. Esto permite almacenar None sin confundirlo con un fallo de caché. Si sigue vigente, mueve la clave al final y devuelve el dato. El método put elimina entradas expiradas antes de insertar, renueva el vencimiento de una clave existente y expulsa las entradas más antiguas hasta respetar la capacidad.

## Ejemplo paso a paso

| Operación | Orden de menor a mayor uso reciente |
|---|---|
| put(a, 1) | a |
| put(b, 2) | a, b |
| get(a) | b, a |
| put(c, 3) | a, c |

Supón que todas estas operaciones ocurren antes de la expiración. La lectura de a evita su expulsión, pero no prolonga su TTL. Si necesitas expiración deslizante, debes modificar explícitamente esa política. Una caché de precios suele preferir una fecha de expiración fija para no conservar indefinidamente un precio popular.

## Pruebas reproducibles

Guarda este archivo como test_cache.py.

```python
import unittest
from cache import TTLCache

class CacheTests(unittest.TestCase):
    def setUp(self):
        self.now = 0
        self.cache = TTLCache(2, 10, lambda: self.now)

    def test_expiry(self):
        self.cache.put("a", 1)
        self.now = 9
        self.assertEqual(self.cache.get("a"), 1)
        self.now = 10
        with self.assertRaises(KeyError):
            self.cache.get("a")

    def test_lru(self):
        self.cache.put("a", 1)
        self.cache.put("b", 2)
        self.cache.get("a")
        self.cache.put("c", 3)
        with self.assertRaises(KeyError):
            self.cache.get("b")
        self.assertEqual(self.cache.get("a"), 1)

    def test_refresh(self):
        self.cache.put("a", None)
        self.now = 8
        self.cache.put("a", None)
        self.now = 11
        self.assertIsNone(self.cache.get("a"))
```

Ejecuta `python -m unittest -v`. Se esperan tres pruebas exitosas. Inyectamos un reloj controlable para avanzar de 9 a 10 segundos sin dormir. Esto evita pruebas lentas y permite comprobar exactamente el límite de expiración. También verificamos que una escritura renueva el plazo y que None es un valor legítimo.

## Integración y errores

En una aplicación real, intenta leer la caché y captura KeyError únicamente alrededor de get. En caso de ausencia consulta la fuente y guarda el resultado solo si la consulta fue exitosa. No captures indiscriminadamente las excepciones de la fuente: un fallo de red no es un precio válido. Si la operación modifica un producto, invalida su entrada o actualízala después de confirmar la transacción. Un TTL corto limita la duración de datos antiguos, pero no reemplaza la invalidación.

La clave debe incluir todas las dimensiones que afectan al resultado, por ejemplo identificador de producto, moneda y región. Si almacenas datos privados, incluye el ámbito de autorización y verifica permisos antes de acceder a la caché. Nunca compartas respuestas privadas entre usuarios por reutilizar una clave demasiado general. Evita almacenar secretos y objetos mutables que otros consumidores puedan alterar.

## Rendimiento y límites

Las lecturas y movimientos de OrderedDict tienen coste promedio constante. La escritura recorre todas las entradas para limpiar expiraciones, por lo que cuesta O(n) y crea una lista temporal de tamaño O(n). Es una decisión deliberada para mantener el ejemplo sencillo. Con grandes capacidades conviene estudiar un heap de expiraciones o una biblioteca especializada. La capacidad limita entradas, no bytes: un único valor podría ocupar mucha memoria.

Esta implementación no es segura para múltiples hilos ni ofrece coordinación entre procesos. Tampoco evita que varias solicitudes simultáneas consulten la fuente ante una ausencia. Para ese problema considera coordinación por clave y límites de concurrencia, como los del [tutorial de semáforos](/blog/limitar-concurrencia-python-asyncio-semaphore). No mantengas un bloqueo global durante una llamada de red. Si necesitas una caché compartida entre servidores, evalúa un servicio externo y sus propios modos de fallo.

## Conclusión

Una caché no es una fuente de verdad. Define primero cuánto tiempo toleras datos antiguos y cuánta memoria puedes dedicar. Después mide aciertos, ausencias, expulsiones y latencia de la fuente. La combinación de TTL, capacidad limitada y un reloj inyectable proporciona una base comprensible y comprobable para experimentar con esas decisiones.

## Referencias

- [Python: OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict)
- [Python: time.monotonic](https://docs.python.org/3/library/time.html#time.monotonic)
- [Python: unittest](https://docs.python.org/3/library/unittest.html)
