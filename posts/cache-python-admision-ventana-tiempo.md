---
title: "Admisión de caché en Python con una ventana temporal"
category: "Programación"
date: "2026-12-20"
excerpt: "Combina admisión por dos accesos, reloj monotónico y límites de memoria para distinguir reutilización reciente de consultas aisladas."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Una consulta que se repite después de una semana no necesariamente merece el mismo tratamiento que una consulta repetida en nueve segundos. En el [tutorial de admisión por dos accesos](/blog/cache-python-admision-dos-accesos) usamos un historial limitado por cantidad. Hoy añadiremos un límite temporal sin perder la protección contra crecimiento ilimitado.

## Objetivo y entorno

Necesitas Python 3.11 o posterior y un directorio con dos archivos: `cache.py` y `test_cache.py`. No necesitas Redis ni instalar paquetes. Construiremos una caché local LRU con dos límites independientes: capacidad de valores e historial de consultas. El historial conserva únicamente una clave y su vencimiento. Una segunda carga exitosa antes del vencimiento admite el valor. Una carga posterior al vencimiento empieza una ventana nueva.

No confundas esta ventana con el TTL del valor. La ventana controla la admisión; el TTL controla la frescura de un valor ya admitido. Son decisiones independientes. Este ejemplo no implementa TTL de valores.

## Implementación

Guarda el siguiente código en `cache.py`.

```python
from collections import OrderedDict
from time import monotonic
from math import isfinite

class Cache:
    def __init__(self, capacity, history, window, clock=monotonic):
        if capacity < 1 or history < 1:
            raise ValueError("positive limits required")
        if not isfinite(window) or window <= 0:
            raise ValueError("positive finite window required")
        self.capacity = capacity
        self.history = history
        self.window = window
        self.clock = clock
        self.live = OrderedDict()
        self.seen = OrderedDict()

    def get(self, key, load):
        if key in self.live:
            self.live.move_to_end(key)
            return self.live[key]
        value = load(key)
        now = self.clock()
        while self.seen:
            oldest = next(iter(self.seen))
            if self.seen[oldest] > now:
                break
            self.seen.popitem(last=False)
        if key in self.seen:
            del self.seen[key]
            self.live[key] = value
            if len(self.live) > self.capacity:
                self.live.popitem(last=False)
        else:
            self.seen[key] = now + self.window
            if len(self.seen) > self.history:
                self.seen.popitem(last=False)
        return value
```

El reloj monotónico mide intervalos sin depender de ajustes del reloj civil. Inyectamos el reloj para probar los límites sin dormir. Todos los marcadores tienen la misma duración, así que sus vencimientos quedan ordenados por inserción. Esto permite retirar los vencidos desde el inicio del diccionario sin recorrer todos los marcadores vigentes.

Primero buscamos el valor vivo. Un acierto actualiza su posición LRU. Si no existe, ejecutamos el cargador y tomamos el tiempo después de la carga. Esta decisión mide la distancia entre cargas exitosas, no entre llegadas de solicitudes. Si el origen falla, no cambia el estado. Una marca que vence exactamente ahora ya no es válida. Si encontramos una marca vigente, la consumimos y guardamos el resultado; si no, registramos una nueva.

## Pruebas reproducibles

Guarda el siguiente bloque como `test_cache.py` y ejecuta `python -m unittest -v`.

```python
import unittest
from cache import Cache

class Tests(unittest.TestCase):
    def setUp(self):
        self.now = 0
        self.cache = Cache(2, 2, 10, lambda: self.now)
        self.calls = 0

    def load(self, key):
        self.calls += 1
        return key

    def get(self, key):
        return self.cache.get(key, self.load)

    def test_admit(self):
        self.get("a")
        self.now = 9
        self.get("a")
        self.get("a")
        self.assertEqual(self.calls, 2)

    def test_boundary(self):
        self.get("a")
        self.now = 10
        self.get("a")
        self.assertNotIn("a", self.cache.live)
        self.get("a")
        self.assertIn("a", self.cache.live)

    def test_history_limit(self):
        for key in "abc":
            self.get(key)
        self.assertEqual(list(self.cache.seen), ["b", "c"])

    def test_failure(self):
        self.get("a")
        def fail(key):
            raise RuntimeError("offline")
        with self.assertRaises(RuntimeError):
            self.cache.get("a", fail)
        self.assertIn("a", self.cache.seen)
        self.assertNotIn("a", self.cache.live)

    def test_eviction(self):
        for key in "aabbacc":
            self.get(key)
        self.assertEqual(list(self.cache.live), ["a", "c"])
```

El resultado esperado es cinco pruebas exitosas. En la primera, las consultas en los segundos cero y nueve cargan el origen; la tercera obtiene el valor guardado. En la segunda, llegar exactamente al segundo diez obliga a empezar de nuevo. Las demás comprueban el límite del historial, el comportamiento ante errores y la expulsión LRU.

## Rendimiento y seguridad

Las operaciones del diccionario tienen coste promedio constante. Una limpieza puede retirar muchos marcadores en una sola llamada, pero cada marcador se inserta y elimina como máximo una vez por ciclo de admisión. El coste amortizado de mantenimiento es constante por consulta, sin contar el cargador ni el coste de calcular el hash de la clave. La memoria está limitada en cantidad de entradas, no en bytes. Para respuestas grandes aplica también el [presupuesto de bytes](/blog/cache-python-limite-bytes).

Una ventana demasiado corta aumenta las cargas al origen; una demasiado larga admite consultas que rara vez se repiten. Reproduce trazas representativas y mide aciertos, llamadas al origen y latencia antes de elegir valores. No uses claves arbitrarias de tamaño ilimitado ni compartas resultados entre usuarios sin incluir su contexto de autorización. La admisión no sustituye límites de peticiones ni controles de acceso.

Este ejemplo es síncrono y de un solo hilo. Los marcadores vencidos se limpian durante fallos de caché exitosos, no mediante un proceso de fondo; su número permanece acotado incluso si no llegan nuevas consultas. Para múltiples trabajadores necesitas coordinación adicional. Tampoco guarda errores del origen ni garantiza frescura de valores admitidos.

## Conclusión

Una ventana temporal hace explícito qué significa reutilización reciente. Mantener límites separados permite ajustar la política sin confundir popularidad con frescura. Empieza con una configuración conservadora y compara su efecto con LRU normal mediante datos reales.

Referencias oficiales: [OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict), [monotonic](https://docs.python.org/3/library/time.html#time.monotonic) y [unittest](https://docs.python.org/3/library/unittest.html).
