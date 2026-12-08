---
title: "Cómo evitar una estampida de caché en Python con asyncio y single-flight"
category: "Programación"
date: "2026-12-08"
excerpt: "Comparte una sola consulta por clave entre peticiones simultáneas y evita que la cancelación de un cliente interrumpa a los demás."
published: true
tags: ["Python", "Asyncio", "Backend", "Tutorial"]
---

Si cien peticiones buscan al mismo tiempo el mismo libro y su entrada acaba de vencer, una caché TTL por sí sola puede generar cien consultas al origen. Cada petición detecta el fallo antes de que cualquiera consiga guardar el resultado. Con *single-flight* solo una tarea hace la consulta para esa clave; las demás esperan esa misma tarea.

Este ejemplo usa Python 3.11, no requiere dependencias y se ejecuta en un solo bucle de eventos. Al terminar tendrás una primitiva para compartir trabajo simultáneo, no una caché nueva.

## Una tarea en curso por clave

Imagina dos peticiones para `book` y una para `magazine`. La primera petición de `book` crea una tarea. La segunda encuentra esa tarea en el diccionario y espera su resultado. La petición de `magazine` no espera al libro: tiene otra clave y, por tanto, otra tarea. Cuando ambas terminan, sus entradas salen del diccionario.

| Momento | Petición | Trabajo en el origen |
| --- | --- | --- |
| 0 ms | A pide `book` | Empieza una consulta |
| 10 ms | B pide `book` | No empieza otra; B espera la de A |
| 20 ms | C pide `magazine` | Empieza una consulta independiente |
| 80 ms | Termina `book` | A y B reciben el mismo resultado |

Los tiempos son ilustrativos. Incluso si B decide dejar de esperar a los 50 ms, A debe poder recibir el resultado.

## Implementación completa

Guarda la implementación en `singleflight.py`.

```python
import asyncio


class SingleFlight:
    """Share one in-progress async load per key on one event loop."""

    def __init__(self, load, timeout=2.0):
        self._load = load
        self._timeout = timeout
        self._pending = {}

    async def get(self, key):
        task = self._pending.get(key)
        if task is None or task.done():
            task = asyncio.create_task(self._run(key))
            self._pending[key] = task
            task.add_done_callback(lambda finished: self._finish(key, finished))
        return await asyncio.shield(task)

    async def _run(self, key):
        async with asyncio.timeout(self._timeout):
            return await self._load(key)

    def _finish(self, key, task):
        if self._pending.get(key) is task:
            del self._pending[key]
        if not task.cancelled():
            task.exception()  # Observe failures even if every waiter has left.


async def main():
    calls = 0
    started = asyncio.Event()
    release = asyncio.Event()

    async def load(key):
        nonlocal calls
        calls += 1
        started.set()
        await release.wait()
        return f"result:{key}"

    lookup = SingleFlight(load)
    first = asyncio.create_task(lookup.get("book"))
    await started.wait()
    second = asyncio.create_task(lookup.get("book"))
    await asyncio.sleep(0)  # Let the second caller attach before releasing the load.
    release.set()
    print(await asyncio.gather(first, second))
    print(f"loader calls: {calls}")


if __name__ == "__main__":
    asyncio.run(main())
```

Al ejecutar `python singleflight.py`, verás dos respuestas iguales y `loader calls: 1`. La consulta de la tabla es simulada con dos eventos: uno marca el inicio y el otro deja terminar la carga.

`get` busca y registra la tarea sin hacer `await` entre ambas operaciones. En un solo bucle no hay otro solicitante que pueda intercalarse en ese tramo; eso no implica que la clase sea segura entre hilos. `asyncio.shield` protege la tarea compartida cuando se cancela el solicitante que la espera. El solicitante sigue recibiendo su propia cancelación. La carga conserva su límite de tiempo independiente gracias a `asyncio.timeout`; si el origen tarda demasiado, todos los solicitantes que aún esperan reciben el error de timeout.

La función de limpieza solo elimina la entrada si todavía apunta a la misma tarea. Así, una limpieza tardía no puede borrar una nueva carga para la misma clave. También observa la excepción si todos se fueron, sin impedir que los solicitantes activos la reciban.

## Pruebas

Guarda las pruebas en `test_singleflight.py` y ejecuta `python -m unittest -v`.

```python
import asyncio
import unittest

from singleflight import SingleFlight


class SingleFlightTests(unittest.IsolatedAsyncioTestCase):
    async def test_same_key_shares_work_but_result_is_not_cached(self):
        started, release = asyncio.Event(), asyncio.Event()
        loads = []

        async def load(key):
            loads.append(key)
            started.set()
            await release.wait()
            return key.upper()

        flight = SingleFlight(load)
        a = asyncio.create_task(flight.get("book"))
        await started.wait()
        b = asyncio.create_task(flight.get("book"))
        await asyncio.sleep(0)
        release.set()
        self.assertEqual(await asyncio.gather(a, b), ["BOOK", "BOOK"])
        self.assertEqual(loads, ["book"])
        self.assertEqual(await flight.get("book"), "BOOK")
        self.assertEqual(loads, ["book", "book"])

    async def test_cancelled_waiter_does_not_cancel_shared_load(self):
        started, release = asyncio.Event(), asyncio.Event()
        loads = []

        async def load(key):
            loads.append(key)
            started.set()
            await release.wait()
            return key.upper()

        flight = SingleFlight(load)
        a = asyncio.create_task(flight.get("book"))
        await started.wait()
        b = asyncio.create_task(flight.get("book"))
        await asyncio.sleep(0)
        a.cancel()
        with self.assertRaises(asyncio.CancelledError):
            await a
        release.set()
        self.assertEqual(await b, "BOOK")
        self.assertEqual(loads, ["book"])

    async def test_failed_load_is_not_reused(self):
        calls = 0

        async def load(key):
            nonlocal calls
            calls += 1
            if calls == 1:
                raise OSError("upstream unavailable")
            return key

        flight = SingleFlight(load)
        with self.assertRaisesRegex(OSError, "upstream unavailable"):
            await flight.get("book")
        self.assertEqual(await flight.get("book"), "book")
        self.assertEqual(calls, 2)

    async def test_different_keys_do_not_share_work(self):
        started, release = asyncio.Event(), asyncio.Event()

        async def load(key):
            if key == "slow":
                started.set()
                await release.wait()
            return key

        flight = SingleFlight(load)
        slow = asyncio.create_task(flight.get("slow"))
        await started.wait()
        self.assertEqual(await flight.get("fast"), "fast")
        release.set()
        self.assertEqual(await slow, "slow")

    async def test_shared_load_has_its_own_deadline(self):
        never = asyncio.Event()

        async def load(key):
            await never.wait()

        flight = SingleFlight(load, timeout=0)
        with self.assertRaises(TimeoutError):
            await flight.get("book")
```

Los eventos permiten decidir cuándo empieza y termina la carga. `sleep(0)` cede el turno al otro solicitante; no espera un número arbitrario de milisegundos. Las pruebas comprueban que el trabajo se comparte, que cancelar la espera no cancela al origen, que un fallo permite reintentar, que las claves son independientes y que la carga tiene un plazo propio.

## Cómo combinarlo con la caché TTL

1. Consulta la [caché TTL acotada](/blog/cache-ttl-python-monotonic). Si hay un valor vigente, devuélvelo.
2. Si no lo hay, llama a `singleflight.get(key)`.
3. Dentro del cargador compartido, vuelve a consultar la caché, carga del origen si sigue vacía y guarda el dato antes de devolverlo. Si falla la carga, no guardes un resultado exitoso ficticio.

La distinción importa: TTL decide cuánto vive un resultado; single-flight decide cuántas cargas simultáneas se hacen para esa clave. Un [semáforo para limitar concurrencia](/blog/limitar-concurrencia-python-asyncio-semaphore) limita cuántas cargas se ejecutan a la vez, incluso para claves distintas; no fusiona llamadas. Para producción, define también un límite de trabajo pendiente para muchas claves distintas. Agrupa únicamente peticiones que puedan compartir el resultado sin mezclar usuarios, permisos u opciones, y no asumas que el diccionario coordina procesos o réplicas diferentes.

Referencia: [tareas, cancelación y timeouts en Python 3.11](https://docs.python.org/3.11/library/asyncio-task.html#shielding-from-cancellation).
