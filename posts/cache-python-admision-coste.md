---
title: "Admisión de caché en Python según el coste de carga"
category: "Programación"
date: "2026-12-21"
excerpt: "Implementa una caché LRU que admite resultados según el coste de obtenerlos, con pruebas y criterios para medir su utilidad."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Una caché no tiene que conservar todos los resultados por igual. Una consulta que tarda un milisegundo y otra que consume cien unidades de trabajo pueden competir por el mismo espacio. En el [tutorial anterior](/blog/cache-python-admision-ventana-tiempo) distinguimos reutilización reciente de consultas aisladas. Ahora exploraremos otra dimensión: el coste de recuperar un resultado.

## Objetivo y entorno

Construiremos una caché local con admisión por umbral de coste y expulsión LRU. Necesitas Python 3.11 o posterior, sin dependencias externas. Crea un directorio con dos archivos, `cache.py` y `test_cache.py`. El cargador devuelve una pareja formada por el valor y un coste entero no negativo. Las unidades deben ser consistentes: por ejemplo, milisegundos estimados de trabajo del origen. No mezclaremos dinero, tiempo y bytes en una misma variable.

La admisión decide si guardar un resultado nuevo. La expulsión decide qué resultado existente retirar cuando falta espacio. Son políticas independientes. Aquí usamos un umbral fijo para la primera y recencia para la segunda. Un resultado barato sigue llegando al cliente; simplemente no ocupa espacio persistente en la caché.

## Implementación

Guarda este código en `cache.py`.

```python
from collections import OrderedDict

class Cache:
    def __init__(self, capacity, min_cost):
        if capacity < 1 or min_cost < 0:
            raise ValueError("invalid limits")
        self.capacity = capacity
        self.min_cost = min_cost
        self.data = OrderedDict()

    def get(self, key, load):
        if key in self.data:
            self.data.move_to_end(key)
            return self.data[key]
        value, cost = load(key)
        if not isinstance(cost, int) or cost < 0:
            raise ValueError("invalid cost")
        if cost >= self.min_cost:
            self.data[key] = value
            if len(self.data) > self.capacity:
                self.data.popitem(last=False)
        return value
```

El diccionario ordenado permite mover un acierto al final y retirar el elemento menos reciente desde el inicio. Comprobamos la presencia de la clave en lugar de comprobar si el valor es verdadero: así podemos almacenar cero, cadenas vacías y None. El cargador solo se ejecuta en un fallo. Si lanza una excepción, no modificamos la caché. Si devuelve un coste inválido, rechazamos el contrato antes de guardar nada.

El umbral incluye la igualdad. Con capacidad dos y umbral diez, un resultado de coste diez se admite, mientras uno de coste nueve no. Cuando llega un tercer resultado admitido, retiramos el menos recientemente usado. No se compara su coste con el de la nueva entrada; esta es una limitación deliberada de la política.

## Ejemplo reproducible

Desde el mismo directorio abre Python e importa Cache. Crea una instancia con capacidad dos y umbral diez. Ejecuta `c.get("a", lambda k: ("A", 20))` y después `c.get("b", lambda k: ("B", 1))`. Ambas llamadas devuelven sus valores, pero solo a aparece en `list(c.data)`. Una nueva consulta de a evita el cargador. Una nueva consulta de b vuelve a ejecutarlo.

## Pruebas

Guarda lo siguiente en `test_cache.py`.

```python
import unittest
from cache import Cache

class Tests(unittest.TestCase):
    def test_cheap(self):
        c = Cache(2, 10)
        self.assertEqual(c.get("a", lambda k: (None, 1)), None)
        self.assertNotIn("a", c.data)

    def test_expensive(self):
        c = Cache(2, 10)
        c.get("a", lambda k: (42, 10))
        self.assertEqual(c.get("a", lambda k: self.fail()), 42)

    def test_eviction(self):
        c = Cache(2, 10)
        for k in "abac":
            c.get(k, lambda x: (x, 10))
        self.assertEqual(list(c.data), ["a", "c"])

    def test_invalid(self):
        c = Cache(2, 10)
        with self.assertRaises(ValueError):
            c.get("a", lambda k: (42, -1))
        self.assertFalse(c.data)

    def test_failure(self):
        c = Cache(2, 10)
        def fail(k):
            raise RuntimeError("offline")
        with self.assertRaises(RuntimeError):
            c.get("a", fail)
        self.assertFalse(c.data)
```

Ejecuta `python -m unittest -v`. El resultado esperado son cinco pruebas exitosas. Cubrimos el límite exacto, valores nulos, expulsión, errores del origen y costes inválidos. No necesitamos dormir ni depender de un servidor remoto. La prueba de expulsión vuelve a acceder a a antes de introducir c; por eso b debe desaparecer.

## Cómo elegir el coste

Un tiempo observado puede incluir espera de red, contención y ruido del sistema operativo. Una estimación basada en el tipo de consulta puede ser más estable, pero quedarse obsoleta. Empieza con una unidad explícita y registra tanto el coste estimado como el observado. No permitas que el cliente declare directamente el coste: debe calcularlo el servicio de confianza.

Una consulta barata repetida miles de veces puede justificar más memoria que una consulta cara ejecutada una sola vez. Este algoritmo no estima frecuencia. Para comparar políticas, reproduce la misma traza con LRU normal y con admisión por coste. Registra llamadas al origen, trabajo acumulado, latencia y expulsiones. Un porcentaje de aciertos mayor no garantiza menor trabajo total. Si una política evita cien cargas de una unidad y otra evita dos cargas de cien unidades, la segunda evita más trabajo aunque tenga menos aciertos.

## Rendimiento, seguridad y límites

Las operaciones del diccionario tienen coste promedio constante, sin contar el cálculo del hash ni la carga. La memoria se limita por número de entradas, no por tamaño real. Para valores grandes combina esta política con un [presupuesto de bytes](/blog/cache-python-limite-bytes). No almacenes resultados privados bajo claves compartidas entre empresas; incluye el contexto de autorización y valida permisos antes de consultar la caché. Limita también el tamaño de claves y las peticiones al origen.

Este ejemplo es síncrono, de un solo hilo y no incorpora TTL, invalidación ni coordinación entre procesos. Un resultado caro no es necesariamente válido para siempre. La frescura debe gestionarse aparte. Tampoco es una implementación de GreedyDual-Size ni de TinyLFU: es una política sencilla para aislar y medir una decisión de admisión.

## Conclusión

Separar admisión de expulsión permite experimentar sin cambiar toda la arquitectura. Mide el trabajo evitado, no solo los aciertos, y conserva LRU normal como referencia antes de adoptar una política más compleja.

Referencias oficiales: [OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict) y [unittest](https://docs.python.org/3/library/unittest.html).
