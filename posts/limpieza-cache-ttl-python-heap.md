---
title: "Limpieza de entradas vencidas en una caché TTL de Python con heap"
category: "Programación"
date: "2026-12-13"
excerpt: "Recupera espacio de una caché TTL con un min-heap, versiones y compactación."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Una caché con TTL puede conservar entradas vencidas si nadie vuelve a consultar sus claves. Esto importa cuando los usuarios acceden a objetos distintos cada día: el tamaño observado no representa necesariamente datos vigentes. En el tutorial de [métricas de caché](/blog/metricas-cache-python) distinguimos expiración y expulsión. Ahora construiremos un índice de expiraciones que permite recuperar espacio sin recorrer todo el diccionario en cada lectura.

## Entorno y diseño

Necesitas Python 3.11 o posterior, sin dependencias externas. Crea cache.py y test_cache.py en un directorio vacío. El contrato es síncrono, para un solo hilo: put almacena un valor con TTL positivo, get devuelve el valor vigente o lanza KeyError, purge elimina entradas vencidas y devuelve cuántas eliminó. Si no hay espacio después de limpiar, put rechaza la inserción. No implementaremos LRU: la política de capacidad es deliberadamente explícita.

Un diccionario ofrece acceso directo por clave, pero no ordena fechas de expiración. Un min-heap coloca el menor plazo en la raíz. Podemos consultar esa raíz y detenernos cuando todavía esté vigente. Cada registro del heap contiene plazo, versión y clave. La versión es única, incluso cuando dos escrituras comparten plazo; así Python nunca necesita comparar claves heterogéneas para resolver empates.

## Implementación

Guarda este código en cache.py.

```python
from heapq import heappush, heappop, heapify
from itertools import count
from math import isfinite
from time import monotonic

class Cache:
    def __init__(self, capacity, clock=monotonic):
        if type(capacity) is not int or capacity < 1:
            raise ValueError("invalid capacity")
        self.capacity = capacity
        self.clock = clock
        self.data = {}
        self.heap = []
        self.seq = count()

    def purge(self):
        now = self.clock()
        removed = 0
        while self.heap and self.heap[0][0] <= now:
            deadline, version, key = heappop(self.heap)
            entry = self.data.get(key)
            if entry is not None and entry[1:] == (deadline, version):
                del self.data[key]
                removed += 1
        return removed

    def put(self, key, value, ttl):
        if not isfinite(ttl) or ttl <= 0:
            raise ValueError("invalid TTL")
        self.purge()
        if key not in self.data and len(self.data) >= self.capacity:
            raise OverflowError("cache full")
        deadline = self.clock() + ttl
        if not isfinite(deadline):
            raise ValueError("invalid deadline")
        version = next(self.seq)
        self.data[key] = (value, deadline, version)
        heappush(self.heap, (deadline, version, key))
        if len(self.heap) > 2 * self.capacity:
            self.heap = [(d, v, k) for k, (_, d, v) in self.data.items()]
            heapify(self.heap)

    def get(self, key):
        self.purge()
        return self.data[key][0]
```

El reloj monotónico evita depender de cambios de hora del sistema. Cada escritura crea una versión nueva. No buscamos la versión anterior dentro del heap: hacerlo exigiría una búsqueda lineal. En su lugar, dejamos el registro antiguo hasta que llegue a la raíz. Al retirarlo, comprobamos que la versión y el plazo coincidan con el diccionario. Si no coinciden, ignoramos el registro obsoleto.

Esta técnica se conoce como eliminación diferida. Tiene un coste: si una clave se actualiza muchas veces, el heap puede crecer aunque el diccionario tenga una sola entrada. Por eso reconstruimos el índice cuando supera el doble de la capacidad. heapify construye el heap a partir de las entradas vigentes en tiempo lineal. El límite controla el número de referencias, no los bytes de los valores.

## Ejemplo paso a paso

Abre Python en el directorio del proyecto y ejecuta:

```python
from cache import Cache
now = [0]
c = Cache(2, lambda: now[0])
c.put("a", "old", 5)
c.put("a", "new", 10)
now[0] = 5
print(c.get("a"))
now[0] = 10
print(c.purge())
print(len(c.data))
```

La salida esperada es new, 1 y 0, cada uno en su propia línea. A los cinco segundos retiramos el registro antiguo sin borrar el nuevo. A los diez segundos la versión vigente vence. El límite es inclusivo: una entrada cuyo plazo coincide con el reloj ya no es válida. El reloj simulado evita esperas y hace reproducible el ejemplo.

## Pruebas

Guarda el siguiente archivo como test_cache.py.

```python
import unittest
from cache import Cache

class Tests(unittest.TestCase):
    def setUp(self):
        self.now = 0
        self.c = Cache(2, lambda: self.now)

    def test_boundary(self):
        self.c.put("a", None, 5)
        self.assertIsNone(self.c.get("a"))
        self.now = 5
        self.assertEqual(self.c.purge(), 1)
        with self.assertRaises(KeyError):
            self.c.get("a")

    def test_replacement(self):
        self.c.put("a", 1, 5)
        self.c.put("a", 2, 10)
        self.now = 5
        self.assertEqual(self.c.get("a"), 2)

    def test_capacity(self):
        self.c.put("a", 1, 1)
        self.c.put("b", 2, 10)
        with self.assertRaises(OverflowError):
            self.c.put("c", 3, 10)
        self.now = 1
        self.c.put("c", 3, 10)
        self.assertEqual(self.c.get("c"), 3)

    def test_compaction(self):
        for i in range(100):
            self.c.put("a", i, 10)
        self.assertLessEqual(len(self.c.heap), 4)
        self.assertEqual(self.c.get("a"), 99)
```

Ejecuta `python -m unittest -v`. Se esperan cuatro pruebas exitosas. La primera distingue un valor None de una ausencia; la segunda protege contra borrados de versiones nuevas; la tercera comprueba que una expiración libera capacidad; la cuarta fuerza reconstrucciones del índice. No uses sleep para probar fronteras temporales: la planificación del sistema operativo introduce variabilidad.

## Rendimiento y decisiones

Con n registros, consultar la raíz cuesta O(1), insertar y retirar cuestan O(log n). Una limpieza que retira k registros cuesta O(k log n); una reconstrucción cuesta O(n). No prometas latencia constante por solicitud: si miles de entradas vencen juntas, una sola lectura puede pagar toda la limpieza. Para reducir ese pico puedes distribuir expiraciones con [jitter](/blog/cache-jitter-ttl-python), o diseñar un mantenimiento periódico. Si limitas el trabajo de purge, get debe comprobar además el plazo de su propia clave para no servir datos vencidos.

Para una caché pequeña, recorrer el diccionario periódicamente puede ser más sencillo. El heap resulta interesante cuando hay muchas entradas y pocas vencen en cada intervalo. Mide ambos enfoques con la misma distribución de escrituras y expiraciones antes de elegir. No confundas complejidad asintótica con un benchmark real.

## Seguridad y límites

Usa claves que incluyan el ámbito de autorización cuando almacenes datos privados. No aceptes TTL arbitrarios de clientes; impón límites de tamaño y frecuencia de escritura. El ejemplo conserva referencias a claves antiguas hasta limpiar o compactar, por lo que no debe almacenar secretos como claves. Tampoco garantiza borrado seguro de memoria. El reloj inyectado debe ser monotónico y finito. No compartas esta instancia entre hilos sin sincronización; tampoco entre procesos esperando coherencia automática. Una tarea de mantenimiento puede llamar purge periódicamente bajo la misma política de sincronización, pero este ejemplo no crea tareas en segundo plano.

## Conclusión

Separar el almacenamiento del índice temporal permite limpiar expiraciones eficientemente y mantener una política de capacidad clara. La versión evita que una expiración antigua borre una escritura nueva; la compactación limita el crecimiento del índice. Son dos invariantes que conviene probar antes de añadir concurrencia o persistencia.

Referencias: [heapq](https://docs.python.org/3/library/heapq.html), [time.monotonic](https://docs.python.org/3/library/time.html#time.monotonic), [unittest](https://docs.python.org/3/library/unittest.html).
