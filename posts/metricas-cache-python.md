---
title: "Métricas de caché en Python: aciertos, fallos y expulsiones"
category: "Programación"
date: "2026-12-12"
excerpt: "Instrumenta una caché TTL y calcula tasas por ventana para diagnosticar capacidad, expiraciones y errores del origen."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Una caché no es automáticamente una mejora de rendimiento. Si la mayoría de las claves se consultan una sola vez, puedes estar consumiendo memoria sin ahorrar trabajo. Si los datos vencen demasiado pronto, las consultas al origen pueden aumentar incluso con una capacidad suficiente. Y si el origen falla, una tasa de aciertos elevada puede ocultar un problema grave para los usuarios que necesitan datos nuevos.

Vamos a construir una caché local instrumentada para distinguir estos casos. El objetivo no es implementar un servidor de métricas, sino entender qué eventos medir y cómo interpretar sus diferencias entre dos instantes.

## Entorno y contrato

Necesitas Python 3.11 o posterior. Crea dos archivos, cache.py y test_cache.py, en el mismo directorio. No necesitas paquetes externos. El ejemplo es síncrono y está pensado para un solo hilo. Si necesitas estudiar primero la política de almacenamiento, revisa [la caché TTL limitada](/blog/cache-ttl-python-monotonic) y [el jitter de TTL](/blog/cache-jitter-ttl-python).

Un acierto significa que existe un valor vigente. Un fallo de caché significa que hay que consultar al origen, incluso cuando la consulta posterior termina en error. Una expiración observada significa que se encontró una entrada vencida durante una lectura. Una expulsión significa que se retiró una entrada para liberar capacidad. No confundas un fallo de caché con una excepción.

## Implementación

Guarda el siguiente código en cache.py.

```python
from collections import Counter, OrderedDict
from time import monotonic

class Cache:
    def __init__(self, capacity, ttl, clock=monotonic):
        if capacity < 1 or ttl <= 0:
            raise ValueError("positive capacity and TTL required")
        self.capacity, self.ttl, self.clock = capacity, ttl, clock
        self.data = OrderedDict()
        self.counts = Counter()

    def get(self, key, load):
        now = self.clock()
        if key in self.data:
            value, deadline = self.data[key]
            if now < deadline:
                self.data.move_to_end(key)
                self.counts["hit"] += 1
                return value
            del self.data[key]
            self.counts["expired"] += 1
        self.counts["miss"] += 1
        self.counts["load"] += 1
        try:
            value = load(key)
        except Exception:
            self.counts["load_error"] += 1
            raise
        if len(self.data) >= self.capacity:
            self.data.popitem(last=False)
            self.counts["eviction"] += 1
        self.data[key] = (value, self.clock() + self.ttl)
        return value

    def snapshot(self):
        c = dict(self.counts)
        return {**c, "size": len(self.data)}

def hit_ratio(before, after):
    hits = after.get("hit", 0) - before.get("hit", 0)
    misses = after.get("miss", 0) - before.get("miss", 0)
    if min(hits, misses) < 0:
        raise ValueError("counter reset")
    return hits / (hits + misses) if hits + misses else None

if __name__ == "__main__":
    cache = Cache(2, 60)
    before = cache.snapshot()
    for key in ("a", "a", "b", "c", "a"):
        cache.get(key, str.upper)
    print(cache.snapshot())
    print(hit_ratio(before, cache.snapshot()))
```

El diccionario ordenado conserva las entradas de menor a mayor uso reciente. Cada acierto mueve su clave al final. Cuando se necesita espacio, retiramos la primera entrada. La expiración se calcula después de cargar el valor, de modo que una consulta lenta no consume por sí sola la ventana de vigencia. El reloj inyectable permite probar el límite exacto sin esperar diez segundos.

Counter almacena únicamente nombres de eventos definidos por el programa. El método snapshot devuelve una copia y añade el tamaño actual. No devuelve claves ni valores de clientes. Los contadores son acumulativos, mientras que el tamaño es una medición instantánea. Restar dos tamaños no equivale a contar expulsiones: pueden haber ocurrido inserciones y eliminaciones que se compensen.

El ejemplo admite valores None como datos legítimos porque verifica la presencia de la clave, no la veracidad del valor. Si None representa una ausencia en tu dominio, considera una política explícita de [caché negativa](/blog/cache-negative-python).

## Ejecutar y leer el resultado

Ejecuta `python cache.py`. Se espera un acierto, cuatro fallos, cuatro cargas, dos expulsiones y un tamaño de dos. La tasa esperada es 0.2. La primera consulta a a carga el dato; la segunda lo reutiliza. b ocupa el espacio restante, c expulsa a y la última consulta a a vuelve a cargarlo, expulsando b.

La tasa se calcula como aciertos divididos entre aciertos más fallos. Para diagnosticar un cambio reciente, toma dos instantáneas y usa las diferencias. Si desde el arranque tienes 900 aciertos y 100 fallos, y durante el último minuto hubo 10 aciertos y 90 fallos, la tasa histórica es aproximadamente 83%, pero la del minuto es 10%. La segunda cifra detecta mucho mejor la degradación reciente.

Una ventana sin solicitudes devuelve None, no cero. Cero implicaría que hubo solicitudes y ninguna acertó. Si los contadores disminuyen, la función rechaza la ventana porque probablemente hubo un reinicio. Un reinicio que no produzca una disminución visible no puede detectarse con este método: en producción conserva también una identidad de proceso o utiliza un sistema de series temporales que trate reinicios.

## Pruebas reproducibles

Guarda este archivo como test_cache.py.

```python
import unittest
from cache import Cache, hit_ratio

class Tests(unittest.TestCase):
    def setUp(self):
        self.now = 0
        self.cache = Cache(2, 10, lambda: self.now)

    def test_hit_and_expiration(self):
        self.cache.get("a", str.upper)
        self.cache.get("a", lambda _: self.fail("unexpected load"))
        self.now = 10
        self.cache.get("a", str.upper)
        c = self.cache.snapshot()
        self.assertEqual((c["hit"], c["miss"], c["expired"]), (1, 2, 1))

    def test_eviction(self):
        for key in ("a", "b", "a", "c"):
            self.cache.get(key, str.upper)
        self.assertNotIn("b", self.cache.data)
        self.assertEqual(self.cache.snapshot()["eviction"], 1)

    def test_failure(self):
        def fail(_):
            raise RuntimeError("offline")
        with self.assertRaises(RuntimeError):
            self.cache.get("a", fail)
        self.assertEqual(self.cache.snapshot()["load_error"], 1)
        self.assertEqual(self.cache.snapshot()["size"], 0)

    def test_window(self):
        self.assertIsNone(hit_ratio({}, {}))
        self.assertEqual(hit_ratio({"hit": 9}, {"hit": 10, "miss": 1}), .5)
        with self.assertRaises(ValueError):
            hit_ratio({"hit": 9}, {"hit": 1})
```

Ejecuta `python -m unittest -v`. Se esperan cuatro pruebas exitosas. La primera verifica que una entrada vence exactamente en su límite; la segunda demuestra que una lectura modifica el orden de expulsión. La tercera comprueba que una excepción no se convierte en un valor almacenado. La última distingue una ventana vacía de una tasa real y detecta una disminución de contadores.

## Diagnóstico y decisiones

Si predominan las expulsiones y hay pocos aciertos, analiza la distribución de claves antes de aumentar la capacidad. Una secuencia de claves únicas no mejora necesariamente con más memoria. Si predominan las expiraciones observadas, revisa el TTL frente a los requisitos de frescura. Si las cargas fallan, examina el origen y sus límites; aumentar el TTL no soluciona una dependencia rota.

La métrica expired no cuenta todas las entradas vencidas: una clave que nunca vuelve a consultarse puede permanecer hasta ser expulsada. Por tanto, size incluye entradas vencidas todavía presentes. Una expulsión también puede retirar una entrada vencida. Si necesitas medir memoria realmente recuperable, incorpora una limpieza periódica con su propio contador.

Mide además latencia del origen y del servicio completo. Una tasa de aciertos del 99% no garantiza una buena latencia p99: el uno por ciento restante puede ser muy lento. Tampoco compares promedios de tasas entre procesos sin ponderar por solicitudes. Suma primero los incrementos de aciertos y fallos de cada instancia y después calcula la proporción global.

## Seguridad, rendimiento y límites

No uses claves, identificadores de usuarios, tokens ni URLs arbitrarias como etiquetas de métricas. Esto puede exponer información y multiplicar el consumo de memoria del sistema de observabilidad. Los nombres de eventos deben pertenecer a un conjunto pequeño y estable. Protege cualquier endpoint de diagnóstico y evita devolver contenido de la caché.

Las operaciones de diccionario y actualización del orden tienen coste promedio constante. El número de entradas está limitado, pero el tamaño en bytes de cada valor no lo está. Valida tamaños de objetos y utiliza límites de memoria adecuados si los datos provienen de clientes. En producción valida también que el TTL sea finito y la capacidad sea un entero positivo; este ejercicio presupone configuración interna válida.

El ejemplo no sincroniza hilos ni coordina procesos. En un servicio asíncrono, varias solicitudes pueden cargar la misma clave; consulta [single-flight](/blog/evitar-estampida-cache-python-asyncio). En ese diseño, distingue solicitudes que fallan en caché de cargas físicas al origen: pueden tener cantidades diferentes. No mantengas un bloqueo global durante una operación de red.

## Conclusión

Instrumentar antes de optimizar permite distinguir problemas de capacidad, frescura y disponibilidad. Empieza con contadores de aciertos, fallos, cargas, errores y expulsiones; calcula tasas por ventana y correlaciónalas con latencia y tráfico. Cambia una política a la vez y compara ventanas equivalentes.

Referencias primarias: [collections.Counter y OrderedDict](https://docs.python.org/3/library/collections.html), [time.monotonic](https://docs.python.org/3/library/time.html#time.monotonic) y [unittest](https://docs.python.org/3/library/unittest.html).
