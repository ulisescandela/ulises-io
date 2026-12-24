---
title: "Estima los aciertos de una caché LRU con distancia de reutilización en Python"
category: "Programación"
date: "2026-12-24"
excerpt: "Calcula una curva de aciertos para distintas capacidades LRU a partir de una sola traza, con Python y pruebas reproducibles."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

¿Cuánta capacidad necesita una caché? Aumentarla sin estudiar la carga puede consumir memoria sin reducir las consultas al origen. En el [tutorial de reproducción de trazas](/blog/comparar-cache-python-trazas) comparamos políticas. Ahora vamos a estudiar una sola política, LRU, para estimar cómo cambia su tasa de aciertos con la capacidad.

## Modelo y requisitos

Necesitas Python 3.11 o posterior. Crea dos archivos, reuse.py y test_reuse.py, en una carpeta vacía. No instalaremos paquetes. Suponemos claves hashables, capacidad medida en entradas, caché inicialmente vacía y admisión de todas las consultas. No hay expiración ni invalidaciones.

La distancia de reutilización es el número de claves distintas consultadas desde la última aparición de una clave. Si nunca apareció, la distancia es indefinida. Por ejemplo, en ABACBA la segunda A tiene distancia uno: solo B apareció entre ambas A. La última A tiene distancia dos: C y B.

Una LRU de capacidad C conserva las C claves distintas más recientes. Por tanto, una consulta repetida acierta exactamente cuando su distancia es menor que C. Una primera consulta siempre falla. Esta propiedad permite calcular varias capacidades sin mantener una caché independiente para cada una.

## Implementación

Guarda el siguiente código como reuse.py.

```python
from collections import OrderedDict, Counter

def distances(trace):
    recent = OrderedDict()
    for key in trace:
        if key not in recent:
            yield None
        else:
            yield list(reversed(recent)).index(key)
        recent[key] = None
        recent.move_to_end(key)

def curve(trace, capacities):
    sizes = tuple(capacities)
    if any(type(c) is not int or c < 0 for c in sizes):
        raise ValueError("invalid capacity")
    counts = Counter(distances(trace))
    total = sum(counts.values())
    return {c: (sum(n for d, n in counts.items()
                    if d is not None and d < c), total)
            for c in sizes}
```

OrderedDict mantiene las claves de menos a más reciente. Antes de mover una clave al final, contamos su posición desde el extremo reciente. El generador produce None para un acceso nuevo. Counter agrupa las distancias; para cada capacidad sumamos las frecuencias de las distancias que caben. Devolvemos aciertos y consultas totales, no un porcentaje, para representar también una traza vacía sin dividir por cero.

## Ejecución y resultados esperados

Abre una terminal en la carpeta y ejecuta:

```sh
python -c "from reuse import curve; print(curve('ABACBA', [0,1,2,3]))"
```

El resultado esperado es `{0: (0, 6), 1: (0, 6), 2: (1, 6), 3: (3, 6)}`. La capacidad dos consigue un acierto de seis; la capacidad tres consigue tres. Las tres primeras apariciones de claves distintas son fallos obligatorios, independientemente de la capacidad. En esta muestra aumentar de tres a cuatro no aporta beneficio.

## Pruebas reproducibles

Guarda test_reuse.py:

```python
import unittest
from reuse import distances, curve

class ReuseTests(unittest.TestCase):
    def test_distances(self):
        self.assertEqual(list(distances("ABACBA")),
                         [None, None, 1, None, 2, 2])
    def test_curve(self):
        self.assertEqual(curve("ABACBA", [0, 1, 2, 3]),
                         {0:(0,6), 1:(0,6), 2:(1,6), 3:(3,6)})
    def test_empty(self):
        self.assertEqual(curve([], [2]), {2:(0,0)})
    def test_repeat(self):
        self.assertEqual(curve(iter("AAA"), [1]), {1:(2,3)})
    def test_invalid(self):
        with self.assertRaises(ValueError):
            curve("A", [-1])

if __name__ == "__main__":
    unittest.main()
```

Ejecuta python -m unittest -v. Las pruebas cubren distancias, capacidades, entrada vacía, iteradores de un solo uso y parámetros inválidos. Si el módulo no se encuentra, comprueba el directorio de trabajo y los nombres de los archivos.

## Rendimiento y seguridad

La implementación didáctica conserva todas las claves distintas observadas, incluso si solo queremos evaluar capacidades pequeñas. Para U claves distintas, la memoria es O(U), más el histograma; calcular una distancia cuesta O(U) en el peor caso. No es un algoritmo adecuado para trazas enormes. Una estructura de estadísticas de orden permite reducir el coste de cada consulta, pero añade complejidad. Otra opción es simular directamente un conjunto pequeño de capacidades acotadas.

No exportes claves reales con identificadores de clientes, tokens ni datos personales. Utiliza trazas sintéticas o identificadores seudonimizados autorizados que conserven igualdad y orden. Limita el tamaño de la entrada y no aceptes capacidades arbitrarias de una API pública sin validación.

## Interpretación y límites

Una curva de aciertos no mide latencia. Un fallo puede costar una consulta barata o una operación de varios segundos. Tampoco representa el consumo de memoria de valores de tamaños diferentes. Para eso complementa el análisis con el [presupuesto de bytes](/blog/cache-python-limite-bytes) y mediciones del origen. Si hay TTL, concurrencia o admisión selectiva, la equivalencia matemática deja de describir necesariamente el sistema real.

Usa varias ventanas temporales representativas, conserva el orden y separa arranque de régimen estable. Elige una capacidad candidata donde el beneficio marginal disminuya, y valida con métricas reales antes de desplegar. La curva es una herramienta de decisión, no una garantía de rendimiento.

## Referencias

- [Python: OrderedDict y Counter](https://docs.python.org/3/library/collections.html)
- [Python: unittest](https://docs.python.org/3/library/unittest.html)
