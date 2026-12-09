---
title: "Stale-while-revalidate en Python: responde con la caché mientras se actualiza"
category: "Programación"
date: "2026-12-09"
excerpt: "Sirve un catálogo público desde la caché mientras lo actualizas en segundo plano, con un límite estricto de antigüedad."
published: true
tags: ["Python", "Asyncio", "Backend", "Tutorial"]
---

Imagina que una tienda obtiene su catálogo público de un servicio que tarda dos segundos en responder. Si el catálogo cambió hace poco, esperar dos segundos en cada petición que coincide con el vencimiento de la caché puede ser innecesario. El equipo acepta mostrar una copia con menos de 90 segundos de antigüedad, pero no una más vieja. Esa decisión es la base de *stale-while-revalidate*: devuelve la última copia aceptable mientras solicita una nueva en segundo plano.

## Tres decisiones según la antigüedad

| Antigüedad de la copia | Respuesta | Trabajo en segundo plano |
| --- | --- | --- |
| Menos de 30 s | Devuelve la copia fresca | Ninguno |
| De 30 s a menos de 90 s | Devuelve la copia anterior sin esperar | Inicia una actualización si no hay otra en curso |
| 90 s o más, o sin copia | Espera el resultado de la actualización | Comparte la tarea si ya estaba en curso |

Los 90 segundos se cuentan desde que guardamos la última respuesta correcta, no desde el primer intento fallido ni desde el vencimiento de los 30 segundos. Por ejemplo, si una copia de 45 segundos ya se está actualizando y llega otra petición, esta recibe la copia de inmediato. Si llegan peticiones cuando la copia cumple 90 segundos, estas esperan la misma tarea. No se devuelve la copia demasiado antigua, aunque falle el servicio.

## Implementación en un solo proceso

Guarda el primer bloque en `swr.py`. La función que pasas a `CatalogCache` debe ser asíncrona y devolver una instantánea; en el ejemplo es una cadena. Comparte una instancia entre las peticiones de ese proceso. No hay un `await` entre comprobar la tarea y almacenarla, así que dos corrutinas del mismo bucle no crean dos tareas en ese tramo. Esto no coordina varios procesos o servidores.

`asyncio.timeout(2)` limita la espera del servicio de origen si el código coopera con la cancelación. `asyncio.shield` impide que la cancelación de una petición que espera se propague a la actualización compartida. Un fallo se registra y no actualiza el reloj de la copia previa. Cuando se supera el límite, el fallo llega a quien espera; tradúcelo en la capa HTTP a una respuesta de indisponibilidad adecuada. Al detener la aplicación, llama a `await cache.aclose()` para cancelar y esperar la tarea pendiente.

```python
import asyncio
import logging
from contextlib import suppress
from time import monotonic

log = logging.getLogger(__name__)


class CatalogCache:
    """One public snapshot, owned by one asyncio event loop."""

    def __init__(self, load, *, clock=monotonic):
        self._load = load
        self._clock = clock
        self._snapshot = None
        self._refresh = None
        self._closed = False

    async def get(self):
        if self._closed:
            raise RuntimeError("Cache is closed")
        snapshot = self._snapshot
        age = self._clock() - snapshot[1] if snapshot else float("inf")
        if age < 30:
            return snapshot[0]
        # No await between checking and storing the task.
        if self._refresh is None or self._refresh.done():
            self._refresh = asyncio.create_task(self._reload())
            self._refresh.add_done_callback(self._report_failure)
        if age < 90:
            return snapshot[0]
        return await asyncio.shield(self._refresh)

    async def _reload(self):
        async with asyncio.timeout(2):
            value = await self._load()
        self._snapshot = (value, self._clock())
        return value

    @staticmethod
    def _report_failure(task):
        if not task.cancelled() and (error := task.exception()) is not None:
            log.warning("Catalog refresh failed: %s", type(error).__name__)

    async def aclose(self):
        self._closed = True
        if self._refresh is not None and not self._refresh.done():
            self._refresh.cancel()
            with suppress(asyncio.CancelledError):
                await self._refresh
```

## Comprueba las transiciones sin esperar 90 segundos

Guarda las pruebas en `test_swr.py` y ejecuta `python -m unittest -v`. Un reloj inyectado cambia la antigüedad sin esperar tiempo real; dos eventos controlan el inicio y el final de la consulta. Las pruebas cubren la lectura fresca, las lecturas vencidas mientras sigue pendiente la actualización, el límite máximo, el fallo y la cancelación de un cliente.

```python
import asyncio
import unittest

from swr import CatalogCache


class CacheTests(unittest.IsolatedAsyncioTestCase):
    def setUp(self):
        self.now = 0
        self.calls = 0
        self.started = asyncio.Event()
        self.release = asyncio.Event()
        self.fail = False
        self.cache = CatalogCache(self.load, clock=lambda: self.now)
        self.addAsyncCleanup(self.cache.aclose)

    async def load(self):
        self.calls += 1
        if self.calls == 1:
            return "catalog-v1"
        self.started.set()
        await self.release.wait()
        if self.fail:
            raise OSError("upstream unavailable")
        return "catalog-v2"

    async def test_fresh_hit_does_not_reload(self):
        self.assertEqual(await self.cache.get(), "catalog-v1")
        self.now = 29
        self.assertEqual(await self.cache.get(), "catalog-v1")
        self.assertEqual(self.calls, 1)

    async def test_stale_hits_return_before_refresh_and_share_it(self):
        await self.cache.get()
        self.now = 30
        self.assertEqual(await self.cache.get(), "catalog-v1")
        await self.started.wait()
        self.assertEqual(await asyncio.gather(self.cache.get(), self.cache.get()),
                         ["catalog-v1", "catalog-v1"])
        self.assertEqual(self.calls, 2)
        self.assertFalse(self.release.is_set())

    async def test_max_age_joins_existing_refresh_and_never_serves_stale(self):
        await self.cache.get()
        self.now = 30
        await self.cache.get()
        await self.started.wait()
        self.now = 90
        waiter = asyncio.create_task(self.cache.get())
        await asyncio.sleep(0)  # Yield one turn, not a wall-clock delay.
        self.assertFalse(waiter.done())
        self.release.set()
        self.assertEqual(await waiter, "catalog-v2")
        self.assertEqual(await self.cache.get(), "catalog-v2")
        self.assertEqual(self.calls, 2)

    async def test_failure_does_not_renew_the_snapshot(self):
        await self.cache.get()
        self.now = 80
        self.fail = True
        with self.assertLogs("swr", level="WARNING"):
            self.assertEqual(await self.cache.get(), "catalog-v1")
            await self.started.wait()
            completed = asyncio.Event()
            self.cache._refresh.add_done_callback(lambda _: completed.set())
            self.release.set()
            await completed.wait()
        self.now = 90
        with self.assertLogs("swr", level="WARNING"):
            with self.assertRaises(OSError):
                await self.cache.get()

    async def test_cancelled_caller_does_not_cancel_shared_refresh(self):
        await self.cache.get()
        self.now = 90
        cancelled = asyncio.create_task(self.cache.get())
        await self.started.wait()
        cancelled.cancel()
        with self.assertRaises(asyncio.CancelledError):
            await cancelled
        self.release.set()
        self.assertEqual(await self.cache.get(), "catalog-v2")
        self.assertEqual(self.calls, 2)
```

## Qué datos pueden esperar

Úsalo para datos públicos y de lectura, como un directorio o catálogo informativo. No compartas esta copia entre usuarios si contiene datos privados, ni uses este patrón para autorizar accesos, mostrar saldos o confirmar disponibilidad de inventario. Si tu origen falla rápido, muchas peticiones sucesivas todavía pueden intentar actualizar: agrega por separado un intervalo de enfriamiento o *backoff* y mide actualizaciones fallidas y antigüedad servida. No conviertas ese intervalo en permiso para reutilizar datos después del límite.

La [caché TTL con reloj monotónico](/blog/cache-ttl-python-monotonic) explica cómo guardar y expirar entradas; [single-flight](/blog/evitar-estampida-cache-python-asyncio) explica por qué las peticiones comparten una consulta. Aquí la pregunta distinta es cuándo una petición no tiene que esperarla. Referencia: [tareas, cancelación y timeouts en Python 3.11](https://docs.python.org/3.11/library/asyncio-task.html).
