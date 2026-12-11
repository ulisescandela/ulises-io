---
title: "Distribuye expiraciones de caché con jitter de TTL en Python"
category: "Programación"
date: "2026-12-11"
excerpt: "Reduce picos de expiración con variación controlada del TTL y pruebas reproducibles."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Una caché puede funcionar correctamente durante minutos y aun así provocar un pico de carga cuando miles de entradas vencen juntas. Esto ocurre al precalentar un servicio, importar un catálogo o reiniciar un proceso. El TTL limita la antigüedad de una entrada, pero no garantiza que las expiraciones estén distribuidas. En este tutorial vamos a introducir variación aleatoria controlada, medir su efecto y mantener un límite superior de frescura.

## Entorno y contrato

Necesitas Python 3.11 o posterior. Crea un directorio con jitter.py y test_jitter.py. No instalaremos dependencias. El ejercicio modela expiraciones, no una base de datos ni una caché distribuida. Si todavía no tienes una caché, revisa [la implementación TTL con reloj monotónico](/blog/cache-ttl-python-monotonic).

Supongamos que mil productos se cargan en el mismo instante y tienen un TTL de 60 segundos. Sin variación, todos vencen al segundo 60. Si cada producto recibe una duración aleatoria entre 48 y 60 segundos, la carga potencial se reparte entre varios segundos. La duración nunca supera el máximo configurado. Esta propiedad importa cuando el TTL representa una restricción de frescura y no simplemente una preferencia de rendimiento.

## Implementación

Guarda el siguiente código en jitter.py.

```python
from random import Random
from math import isfinite

def expiration(now, ttl, fraction, rng):
    if not all(isfinite(x) for x in (now, ttl, fraction)):
        raise ValueError("finite values required")
    if ttl <= 0 or not 0 <= fraction < 1:
        raise ValueError("invalid TTL or fraction")
    return now + ttl * (1 - fraction * rng.random())

def simulate(count, ttl, fraction, seed=42):
    rng = Random(seed)
    buckets = {}
    for _ in range(count):
        second = int(expiration(0, ttl, fraction, rng))
        buckets[second] = buckets.get(second, 0) + 1
    return buckets

if __name__ == "__main__":
    for fraction in (0, 0.2):
        buckets = simulate(1000, 60, fraction)
        print(fraction, len(buckets), max(buckets.values()))
```

La función expiration recibe el instante actual, la duración máxima, la fracción de variación y un generador aleatorio. Con una fracción de cero devuelve el vencimiento habitual. Con 0.2 reduce la duración hasta un veinte por ciento. El generador devuelve valores en el intervalo desde cero inclusive hasta uno exclusivo. La fórmula no amplía la vida de los datos. Validamos valores finitos para evitar que NaN o infinito produzcan entradas que nunca venzan correctamente.

La simulación agrupa vencimientos por segundo entero. No representa peticiones reales: una entrada vencida solo genera una consulta cuando alguien la solicita, salvo que exista un proceso de refresco activo. Por eso los resultados son una medida de concentración potencial, no una predicción de latencia ni de throughput.

## Ejecución y resultados esperados

Ejecuta `python jitter.py`. La primera fila debe indicar una sola cubeta con mil expiraciones. La segunda debe mostrar varias cubetas y un máximo inferior a mil. La semilla fija permite repetir el experimento. En producción no inicialices todos los procesos con la misma semilla: volverías a introducir correlación entre ellos. Usa una instancia de Random inicializada normalmente o el generador predeterminado del proceso.

## Pruebas

Guarda este código en test_jitter.py y ejecuta `python -m unittest -v`. Se esperan cuatro pruebas exitosas.

```python
import unittest
from random import Random
from jitter import expiration, simulate

class Tests(unittest.TestCase):
    def test_bounds(self):
        rng = Random(42)
        for _ in range(1000):
            self.assertTrue(48 <= expiration(0, 60, .2, rng) <= 60)

    def test_no_jitter(self):
        self.assertEqual(simulate(1000, 60, 0), {60: 1000})

    def test_spread(self):
        buckets = simulate(1000, 60, .2)
        self.assertEqual(sum(buckets.values()), 1000)
        self.assertGreater(len(buckets), 1)
        self.assertLess(max(buckets.values()), 1000)

    def test_invalid(self):
        for ttl, fraction in [(0, .2), (60, 1), (60, -.1), (float("nan"), 0)]:
            with self.assertRaises(ValueError):
                expiration(0, ttl, fraction, Random(42))
```

Las pruebas verifican propiedades, no un histograma exacto. Esto permite modificar el generador sin acoplar el contrato a una secuencia particular. La prueba de límites es especialmente importante porque un error de signo podría extender la vigencia más allá de lo permitido.

## Integración en una caché real

Calcula el vencimiento después de recibir correctamente el dato del origen. Usa time.monotonic para medir intervalos dentro de un proceso. Conserva el vencimiento junto al valor y comprueba si el reloj alcanzó ese instante antes de devolverlo. No recalcules la duración en cada lectura: eso convertiría el TTL en una ventana deslizante y podría mantener datos antiguos indefinidamente. Si el origen falla, no renueves automáticamente la vigencia.

Un TTL con jitter no evita que dos solicitudes simultáneas consulten la misma clave. Para ese problema utiliza [single-flight](/blog/evitar-estampida-cache-python-asyncio). Tampoco sustituye la invalidación después de una escritura. Si almacenas ausencias, aplica un máximo independiente como se explica en [caché negativa](/blog/cache-negative-python).

## Rendimiento y seguridad

El cálculo requiere tiempo y memoria constantes por entrada. La simulación usa memoria proporcional al número de cubetas ocupadas; no almacena todas las expiraciones. En producción mide consultas al origen por segundo, aciertos, latencia y expulsiones. Compara ventanas equivalentes de tráfico antes y después del cambio. Reducir la duración media puede aumentar el número total de consultas aunque reduzca los picos.

No uses aleatoriedad como mecanismo de autorización. Separa claves por ámbito de acceso y no permitas que clientes externos elijan duraciones arbitrarias. Para revocaciones de permisos o información crítica, una caché con TTL no garantiza invalidación inmediata. Los relojes monotónicos tampoco son comparables entre máquinas; en un almacenamiento distribuido utiliza las operaciones de expiración del servidor.

## Conclusión

El jitter distribuye vencimientos sin aumentar la antigüedad máxima. Empieza con una fracción pequeña, mide el coste de reducir el TTL medio y combina la técnica con coordinación por clave cuando corresponda. Referencias primarias: [random](https://docs.python.org/3/library/random.html), [time.monotonic](https://docs.python.org/3/library/time.html#time.monotonic).
