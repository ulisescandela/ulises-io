---
title: "Cómo comparar políticas de caché con trazas en Python"
category: "Programación"
date: "2026-12-23"
excerpt: "Reproduce una secuencia de peticiones con LRU y admisión por segundo acceso. Separa calentamiento, aciertos y trabajo del origen con pruebas reproducibles."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Una política puede ganar en una gráfica y perder en otra. En una aplicación con ráfagas de consultas únicas, admitir toda respuesta puede expulsar datos muy reutilizados. Pero si casi todas las peticiones se repiten enseguida, retrasar la admisión provoca más fallos de caché al arrancar. ¿Cómo distinguir ambos casos sin desplegar dos versiones del servicio?

Vamos a reproducir una traza, una secuencia ordenada de claves, contra dos políticas independientes. Compararemos la LRU clásica con la [admisión por segundo acceso](/blog/cache-python-admision-dos-accesos). El objetivo es medir decisiones de caché bajo las mismas condiciones, no inventar tiempos de respuesta.

## Define el experimento

Ambas cachés tienen capacidad para dos valores y arrancan vacías. La segunda conserva además hasta ocho marcas recientes. Una consulta con marca y sin valor admite la entrada; la primera consulta deja solamente la marca. Ambas políticas expulsan el valor menos reciente si exceden la capacidad.

Separamos cuatro primeras peticiones como calentamiento en el caso de estudio. Esas peticiones modifican la caché, pero no entran en las métricas. Después reproducimos la misma secuencia restante sin reordenarla. El costo de una carga es un entero no negativo asignado a la clave; si no lo indicamos, vale una unidad. No dormimos ni simulamos llamadas HTTP.

## Implementación

Guarda este bloque como `replay.py`. Necesitas Python 3.11 o posterior sin paquetes adicionales. La clase devuelve si cada acceso es un acierto y conserva solo metadatos, porque no estamos midiendo el contenido. Cada ejecución recibe una política nueva. Se materializa la traza una vez para que incluso un iterador pueda recorrerse dos veces; usa muestras acotadas si la traza es grande.

```python
from collections import OrderedDict
from dataclasses import dataclass

class Policy:
    def __init__(self, capacity, history=8, *, two_hit=False):
        if type(capacity) is not int or capacity < 1:
            raise ValueError("capacity must be a positive integer")
        if type(history) is not int or history < 1:
            raise ValueError("history must be a positive integer")
        self.capacity = capacity
        self.history = history
        self.two_hit = two_hit
        self.live = OrderedDict()
        self.seen = OrderedDict()

    def touch(self, key):
        if key in self.live:
            self.live.move_to_end(key)
            return True
        if self.two_hit:
            if key not in self.seen:
                self.seen[key] = None
                if len(self.seen) > self.history:
                    self.seen.popitem(last=False)
                return False
            del self.seen[key]
        self.live[key] = None
        if len(self.live) > self.capacity:
            self.live.popitem(last=False)
        return False

@dataclass(frozen=True)
class Result:
    hits: int
    misses: int
    origin_work: int

def replay(trace, *, capacity, history=8, warmup=0, costs=None):
    trace = tuple(trace)
    if type(warmup) is not int or not 0 <= warmup <= len(trace):
        raise ValueError("invalid warmup")
    costs = {} if costs is None else costs
    if any(type(v) is not int or v < 0 for v in costs.values()):
        raise ValueError("costs must be nonnegative integers")
    results = {}
    for label, two_hit in (("lru", False), ("two_hit", True)):
        policy = Policy(capacity, history, two_hit=two_hit)
        hits = misses = work = 0
        for i, key in enumerate(trace):
            hit = policy.touch(key)
            if i < warmup:
                continue
            if hit:
                hits += 1
            else:
                misses += 1
                work += costs.get(key, 1)
        results[label] = Result(hits, misses, work)
    return results
```

## Tres cargas que cuentan historias distintas

Guarda este bloque como `test_replay.py`. Ejecuta `python -m unittest -v`.

```python
import unittest
from replay import Policy, Result, replay

class ReplayTests(unittest.TestCase):
    def test_scan_after_warmup(self):
        self.assertEqual(
            replay("ABABXYZAB", capacity=2, warmup=4,
                   costs={"A": 10, "B": 10}),
            {"lru": Result(0, 5, 23), "two_hit": Result(2, 3, 3)}
        )

    def test_cold_start(self):
        self.assertEqual(
            replay("ABAB", capacity=2),
            {"lru": Result(2, 2, 2), "two_hit": Result(0, 4, 4)}
        )

    def test_steady_state(self):
        expected = Result(2, 0, 0)
        self.assertEqual(replay("ABABAB", capacity=2, warmup=4),
                         {"lru": expected, "two_hit": expected})

    def test_empty_trace(self):
        expected = Result(0, 0, 0)
        self.assertEqual(replay([], capacity=2),
                         {"lru": expected, "two_hit": expected})

    def test_bounds(self):
        p = Policy(2, 1, two_hit=True)
        for key in "AABBCCDDE":
            p.touch(key)
            self.assertLessEqual(len(p.live), 2)
            self.assertLessEqual(len(p.seen), 1)

    def test_invalid_inputs(self):
        for args in ({"capacity": 0}, {"capacity": 2, "warmup": 4},
                     {"capacity": 2, "history": 0},
                     {"capacity": 2, "costs": {"A": -1}}):
            with self.subTest(args=args), self.assertRaises(ValueError):
                replay("AB", **args)
```

Con `ABABXYZAB`, las primeras cuatro peticiones dejan A y B en ambas cachés. El tramo medido contiene cinco peticiones. LRU obtiene cero aciertos y hace cinco cargas; la admisión por segundo acceso obtiene dos aciertos y tres cargas. Si A y B cuestan diez unidades y las demás una, el trabajo del origen es respectivamente 23 y 3.

Ahora prueba `ABAB` sin calentamiento. LRU obtiene dos aciertos; la admisión obtiene cero. Finalmente, en `ABABAB` con cuatro peticiones de calentamiento, ambas tienen dos aciertos y ninguna carga en el tramo medido. Por eso conviene publicar resultados de arranque y de régimen estable por separado.

## Lleva el experimento a tu servicio

Conserva el orden de las consultas y usa identificadores sintéticos o un conjunto autorizado y anonimizado. No copies claves ni datos personales de producción al repositorio. Las métricas aquí suponen cargas exitosas, sin TTL, fallos, concurrencia ni cambios de costo. Si tu servicio comparte capacidad entre clientes, estudia también las [cuotas por tenant](/blog/cache-python-cuotas-tenant) y desglosa resultados por cliente.

La capacidad de valores es igual, no así el consumo de memoria: las marcas añaden metadatos. Mide tamaño real, latencia y costo de origen con instrumentos apropiados antes de decidir qué política desplegar. Las unidades de trabajo del ejemplo son supuestos, no milisegundos medidos.

Referencia: [OrderedDict en Python](https://docs.python.org/3/library/collections.html#ordereddict-objects).
