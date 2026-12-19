---
title: "Evita que consultas de un solo uso vacíen tu caché LRU en Python"
category: "Programación"
date: "2026-12-19"
excerpt: "Admite una clave solo después de dos fallos de caché recientes para proteger los datos reutilizados. Compara ambas políticas con pruebas en Python."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Un catálogo conserva en caché dos consultas que aparecen todo el día: A y B. De pronto llegan seis consultas distintas que nadie vuelve a pedir. Una caché LRU normal admite cada respuesta. Aunque sabe expulsar la entrada menos reciente, está obligada a hacer espacio para valores que quizá no vuelva a usar. La próxima vez que alguien pida A o B, parte del trabajo tendrá que repetirse.

La expulsión responde **qué sale cuando falta espacio**. La admisión responde **si vale la pena guardar lo que acabas de cargar**. En este ejemplo conservamos la expulsión LRU, pero exigimos una segunda consulta reciente sin valor en caché antes de guardar la respuesta. La primera consulta recibe sus datos normalmente: lo único que no hacemos es reservarle espacio entre los valores.

## Dos estructuras, dos límites

Usamos un diccionario ordenado para los valores y otro para las marcas de fallos de caché. En el de valores, una lectura mueve la clave al final; al superar la capacidad, expulsamos la más antigua. En el historial, la primera consulta de una clave deja solo una marca. Si otra consulta falla mientras esa marca sigue vigente, guardamos el valor y retiramos la marca. Un resultado ya admitido no necesita pasar de nuevo por el filtro mientras siga en la caché.

La vigencia de las marcas se mide en **cantidad**, no en segundos. Si el historial admite cuatro marcas, la quinta nueva desplaza a la primera. No es un contador acumulado de popularidad. El límite impide que una secuencia de claves nuevas haga crecer el historial sin control, aunque las claves grandes aún cuestan memoria.

## Implementación y verificación

Guarda este bloque como `cache.py` en un directorio vacío. Basta Python 3.11 y su biblioteca estándar. El cargador se ejecuta antes de tocar el historial o expulsar entradas, así que un error del origen no convierte un fallo de carga en un voto de admisión. Comprobamos si la clave existe, no si el valor es verdadero: `b""` sigue siendo un resultado válido.

```python
from collections import OrderedDict

class Cache:
    def __init__(self, capacity, history, *, two_hit=True):
        if capacity < 1 or history < 1:
            raise ValueError("capacity and history must be positive")
        self.capacity = capacity
        self.history = history
        self.two_hit = two_hit
        self.live = OrderedDict()
        self.seen = OrderedDict()

    def get(self, key, load):
        if key in self.live:
            self.live.move_to_end(key)
            return self.live[key]

        value = load(key)
        if self.two_hit:
            if key not in self.seen:
                self.seen[key] = None
                if len(self.seen) > self.history:
                    self.seen.popitem(last=False)
                return value
            del self.seen[key]

        self.live[key] = value
        if len(self.live) > self.capacity:
            self.live.popitem(last=False)
        return value
```

Para medir la diferencia, guarda este bloque como `test_cache.py` y ejecuta `python -m unittest -v`.

```python
import unittest
from cache import Cache

TRACE = "A A B B X1 X2 X3 A B X4 X5 X6 A B".split()

def origin_calls(cache, trace):
    calls = []
    def load(key):
        calls.append(key)
        return b""
    for key in trace:
        assert cache.get(key, load) == b""
    return len(calls)

class CacheTests(unittest.TestCase):
    def test_trace(self):
        self.assertEqual(origin_calls(Cache(2, 4, two_hit=False), TRACE), 12)
        self.assertEqual(origin_calls(Cache(2, 4), TRACE), 10)

    def test_empty_bytes(self):
        self.assertEqual(origin_calls(Cache(2, 4), "AAA"), 2)

    def test_history_boundary(self):
        c = Cache(2, 1)
        self.assertEqual(origin_calls(c, "ABAAA"), 4)
        self.assertLessEqual(len(c.seen), 1)

    def test_live_hit_refreshes_recency(self):
        c = Cache(2, 4)
        origin_calls(c, "AABBACC")
        self.assertEqual(list(c.live), ["A", "C"])

    def test_loader_failure_preserves_state(self):
        c = Cache(2, 4)
        origin_calls(c, "AAB")
        before = (list(c.live.items()), list(c.seen.items()))
        def fail(key):
            raise RuntimeError("origin unavailable")
        with self.assertRaises(RuntimeError):
            c.get("B", fail)
        self.assertEqual((list(c.live.items()), list(c.seen.items())), before)
```

## Qué demuestra la traza

Con dos espacios para valores y cuatro marcas, la secuencia empieza con A, A, B, B. LRU normal carga dos veces en ese tramo; la admisión por segundo acceso carga cuatro. Esa es la penalización de arranque. Después llegan dos ráfagas de claves únicas. La caché normal reemplaza A y B en cada ráfaga, mientras la otra guarda solo las marcas de las consultas nuevas. Al final son **12 llamadas al origen con LRU normal y 10 con admisión por segundo acceso**. Es una traza determinista, no una promesa de latencia o ahorro en producción.

Antes de activarlo, reproduce una muestra de claves y compara llamadas al origen, aciertos y memoria del historial. Si casi todo se reutiliza de inmediato y no tienes ráfagas de claves únicas, la carga adicional puede salir más cara. Este ejemplo no expira valores, no fusiona cargas simultáneas ni sincroniza hilos. También limita entradas por cantidad, no por bytes: combina la política con el [presupuesto de bytes](/blog/cache-python-limite-bytes) si los tamaños varían mucho.

Referencias: [OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict) y [unittest](https://docs.python.org/3/library/unittest.html).
