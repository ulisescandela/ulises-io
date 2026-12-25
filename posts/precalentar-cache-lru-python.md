---
title: "Precalienta una caché LRU en Python sin disparar las consultas al origen"
category: "Programación"
date: "2026-12-25"
excerpt: "Compara el arranque en frío con una precarga limitada de claves y mide su efecto sobre los fallos y las consultas totales al origen."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Después de reiniciar un servicio, una caché vacía puede provocar una avalancha de consultas al origen. Precargar claves populares antes de recibir tráfico parece una solución obvia. Sin embargo, cada precarga también cuesta trabajo. Si el patrón de uso cambia, podríamos consumir capacidad sin beneficiar a ninguna petición.

En el [tutorial sobre distancia de reutilización](/blog/cache-python-distancia-reutilizacion) estimamos el efecto de la capacidad LRU. Ahora mantendremos fija la capacidad y compararemos dos estrategias de arranque: caché vacía y precarga con presupuesto.

## Diseña un experimento justo

Usaremos Python 3.11 o posterior, sin dependencias externas. Crea los archivos warmup.py y test_warmup.py. Primero necesitamos una traza histórica de claves, ordenada cronológicamente. Con ella seleccionamos candidatas. Después evaluamos ambas estrategias sobre una segunda traza, posterior y separada. Si elegimos las claves mirando el futuro, estaríamos introduciendo información que no tendríamos en producción.

Supongamos entradas del mismo tamaño, una carga exitosa al origen por cada fallo o precarga, sin expiración ni concurrencia. El presupuesto indica cuántas cargas anticipadas permitimos, no cuántas consultas por segundo. El resultado registra por separado las precargas, los aciertos y los fallos de las solicitudes reales.

## Implementación

Guarda este código como warmup.py:

```python
# warmup.py
from collections import Counter, OrderedDict
from dataclasses import dataclass

@dataclass(frozen=True)
class Result:
    preloads: int
    hits: int
    misses: int

    @property
    def origin_calls(self):
        return self.preloads + self.misses

def replay(history, requests, capacity, budget):
    if capacity < 0 or budget < 0:
        raise ValueError("capacity and budget must be nonnegative")
    limit = min(capacity, budget)
    keys = [key for key, _ in Counter(history).most_common(limit)] if limit else []
    # Oldest to newest: the most frequent candidate starts as MRU.
    resident = OrderedDict.fromkeys(reversed(keys))
    hits = misses = 0
    for key in requests:
        if key in resident:
            hits += 1
            resident.move_to_end(key)
        else:
            misses += 1
            if capacity:
                resident[key] = None
                if len(resident) > capacity:
                    resident.popitem(last=False)
    return Result(len(keys), hits, misses)
```

El contador agrupa las apariciones históricas; seleccionamos las claves más frecuentes hasta el mínimo entre presupuesto y capacidad. En caso de empate conservamos el orden de primera aparición. El diccionario ordenado representa la caché de menos a más reciente. Insertamos las candidatas en orden inverso para que la más popular sea inicialmente la más reciente. Después aplicamos LRU normal: mover al final cada acierto y expulsar la entrada más antigua cuando excedemos la capacidad.

El número de consultas al origen incluye las precargas y todos los fallos posteriores. Así no confundimos mover trabajo fuera del camino de las peticiones con eliminarlo.

## Comprueba dos escenarios

| Traza posterior | Estrategia | Precargas | Aciertos | Fallos | Consultas al origen |
| --- | --- | ---: | ---: | ---: | ---: |
| ABAB | Fría | 0 | 2 | 2 | 2 |
| ABAB | Precarga | 2 | 4 | 0 | 2 |
| XYXY | Fría | 0 | 2 | 2 | 2 |
| XYXY | Precarga | 2 | 2 | 2 | 4 |

En los cuatro casos usamos historial AAABB y capacidad dos. La estrategia fría tiene presupuesto cero y la otra tiene dos. En el primer escenario se evitan dos fallos durante la atención de solicitudes, pero no se reducen las consultas totales. En el segundo, el cambio de claves hace inútil la precarga y duplica las consultas totales de este ejemplo.

## Pruebas reproducibles

Guarda test_warmup.py:

```python
# test_warmup.py
import unittest
from warmup import replay, Result

class TestWarmup(unittest.TestCase):
    def test_stable(self):
        self.assertEqual(replay("AAABB", "ABAB", 2, 0), Result(0,2,2))
        self.assertEqual(replay("AAABB", "ABAB", 2, 2), Result(2,4,0))
        self.assertEqual(replay("AAABB", "ABAB", 2, 2).origin_calls, 2)

    def test_shift(self):
        self.assertEqual(replay("AAABB", "XYXY", 2, 2), Result(2,2,2))
        self.assertEqual(replay("AAABB", "XYXY", 2, 2).origin_calls, 4)

    def test_tie(self):
        self.assertEqual(replay("BA", "B", 2, 1), Result(1,1,0))

    def test_capacity_caps_budget(self):
        self.assertEqual(replay("BA", "B", 1, 20), Result(1,1,0))
        self.assertEqual(replay("BA", "B", 0, 20), Result(0,0,1))

    def test_empty(self):
        self.assertEqual(replay("", "", 2, 2), Result(0,0,0))

    def test_invalid(self):
        for capacity, budget in [(-1,1),(1,-1)]:
            with self.assertRaises(ValueError):
                replay("", "", capacity, budget)
```

Ejecuta en la misma carpeta:

```sh
python -m unittest -v
python -c "from warmup import replay; print(replay('AAABB','ABAB',2,2))"
```

Deben pasar seis pruebas. La segunda instrucción muestra `Result(preloads=2, hits=4, misses=0)`. Si cambias el presupuesto a cero, obtendrás dos aciertos y dos fallos.

## Lleva el experimento a producción

Este ejemplo simula cargas; no ejecuta consultas reales ni mide latencias. El contador consume memoria proporcional a las claves distintas del historial. Limita la ventana histórica y el tamaño de la entrada. No almacenes credenciales ni datos personales en las trazas; separa ámbitos de autorización y usa identificadores sintéticos o seudonimizados cuando corresponda.

En una aplicación real empezaría con una lista pequeña, cargada en segundo plano con concurrencia y frecuencia acotadas. Un presupuesto de cien claves no evita enviar cien peticiones de golpe. Detén o reduce la precarga ante errores, tiempos de espera o saturación del origen; deja prioridad al tráfico real. Si varias réplicas arrancan juntas, coordina sus límites para evitar que todas dupliquen el mismo trabajo.

Compara ventanas posteriores equivalentes, midiendo latencia de las primeras peticiones, fallos de atención, consultas totales y errores del origen. Si los valores tienen tamaños distintos, aplica también un [presupuesto de bytes](/blog/cache-python-limite-bytes). En entornos compartidos, respeta las [cuotas por tenant](/blog/cache-python-cuotas-tenant).

La decisión no es si una caché caliente tiene más aciertos en abstracto, sino si el coste adicional o adelantado se justifica por una mejora que puedas medir.

## Referencias

- [Python: Counter y OrderedDict](https://docs.python.org/3/library/collections.html)
- [Python: unittest](https://docs.python.org/3/library/unittest.html)
