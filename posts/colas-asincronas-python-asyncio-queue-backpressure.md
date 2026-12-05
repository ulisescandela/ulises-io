---
title: "Colas asíncronas en Python con asyncio.Queue y backpressure"
category: "Programación"
date: "2026-12-05"
excerpt: "Practica backpressure en Python con una cola acotada, un grupo fijo de workers y pruebas que demuestran cuándo espera el productor."
published: true
tags: ["Python", "Backend", "Asyncio", "Tutorial"]
---

Si lees trabajos de un archivo o una API por páginas, puedes descubrirlos más rápido de lo que tu programa los procesa. Crear una tarea por trabajo deja que la lista de pendientes crezca con la entrada. Con una cola de tamaño fijo, el consumidor marca el ritmo. Cuando se llena, el productor espera antes de poder agregar otro elemento. Esa espera produce *backpressure*, también llamada contrapresión.

El [tutorial de asyncio.Semaphore](/blog/limitar-concurrencia-python-asyncio-semaphore) limita las operaciones que se ejecutan a la vez. Aquí también vamos a controlar cuántos trabajos esperan y cuántas tareas crea el programa.

## Una cola con espacio para tres trabajos

Usa Python 3.11 o posterior. Guarda el código como `queue_demo.py` y ejecuta `python queue_demo.py`. El programa lee ocho números de un rango y simula una operación de entrada y salida con `asyncio.sleep`. Puedes ejecutarlo sin dependencias ni servicios externos.

```python
import asyncio
from collections.abc import Awaitable, Callable, Iterable
from typing import TypeVar

Item = TypeVar("Item")


async def run_queue(
    items: Iterable[Item],
    handle: Callable[[Item], Awaitable[None]],
    *,
    workers: int = 2,
    capacity: int = 3,
) -> None:
    if workers < 1 or capacity < 1:
        raise ValueError("workers and capacity must both be positive")

    stop = object()
    queue = asyncio.Queue(maxsize=capacity)

    async def consume() -> None:
        while True:
            item = await queue.get()
            try:
                if item is stop:
                    return
                await handle(item)
            finally:
                queue.task_done()

    async with asyncio.TaskGroup() as group:
        for _ in range(workers):
            group.create_task(consume())

        for item in items:
            if queue.full():
                print(f"Queue full; waiting to enqueue {item}")
            await queue.put(item)

        for _ in range(workers):
            await queue.put(stop)

        await queue.join()


async def main() -> None:
    async def handle(item: int) -> None:
        await asyncio.sleep(0.05)
        print(f"Processed {item}")

    await run_queue(range(8), handle)


if __name__ == "__main__":
    asyncio.run(main())
```

Con dos workers y una capacidad de tres, puede haber dos trabajos en proceso y tres en la cola. El productor conserva hasta un trabajo más mientras espera espacio en `put()`. La cola limita el número de elementos. Si cada trabajo contiene un archivo grande, considera encolar las rutas y abrir los archivos dentro del worker. Si la fuente es asíncrona, usa `async for` y conserva el `await queue.put(item)` dentro de ese bucle.

Cada worker llama a `get()` y lo empareja con `task_done()` en un `finally`. Al terminar de producir, se agrega un marcador de fin por worker. La cola es FIFO, así que los workers retiran los trabajos anteriores antes de los marcadores. `join()` espera la confirmación de cada elemento, incluidos los marcadores. El orden de retirada puede diferir del orden en que terminan las operaciones.

Si un handler falla, `TaskGroup` cancela a los demás workers e interrumpe al productor. El error llega al llamador como parte de un `ExceptionGroup`. Los trabajos que seguían en espera quedan sin procesar. Si necesitas retomar trabajos tras un reinicio, guarda su estado fuera del proceso.

## Prueba que el productor espera

Guarda este archivo como `test_queue_demo.py` y ejecuta `python -m unittest -v`.

```python
import asyncio
import contextlib
import io
import unittest

from queue_demo import run_queue


class QueueTests(unittest.IsolatedAsyncioTestCase):
    async def test_full_queue_blocks_until_workers_resume(self):
        started = asyncio.Event()
        release = asyncio.Event()
        fourth_item_pulled = asyncio.Event()
        active = peak = 0
        pulled = []
        processed = []

        def source():
            for item in range(7):
                pulled.append(item)
                if item == 3:
                    fourth_item_pulled.set()
                yield item

        async def handle(item):
            nonlocal active, peak
            active += 1
            peak = max(peak, active)
            if active == 2:
                started.set()
            try:
                await release.wait()
                processed.append(item)
            finally:
                active -= 1

        with contextlib.redirect_stdout(io.StringIO()) as output:
            async with asyncio.timeout(2):
                async with asyncio.TaskGroup() as group:
                    group.create_task(run_queue(source(), handle, workers=2, capacity=1))
                    await started.wait()
                    await fourth_item_pulled.wait()
                    self.assertEqual(pulled, [0, 1, 2, 3])
                    self.assertEqual(processed, [])
                    release.set()

        self.assertIn("Queue full", output.getvalue())
        self.assertCountEqual(processed, range(7))
        self.assertEqual(peak, 2)
        self.assertEqual(active, 0)

    async def test_worker_failure_cancels_its_peer(self):
        peer_started = asyncio.Event()
        peer_closed = asyncio.Event()

        async def handle(item):
            if item == 0:
                try:
                    peer_started.set()
                    await asyncio.Event().wait()
                finally:
                    peer_closed.set()
            else:
                await peer_started.wait()
                raise RuntimeError("handler failed")

        with self.assertRaises(ExceptionGroup) as caught:
            await asyncio.wait_for(run_queue(range(2), handle), timeout=2)

        self.assertTrue(peer_closed.is_set())
        self.assertEqual([str(exc) for exc in caught.exception.exceptions], ["handler failed"])

    async def test_empty_and_invalid_configuration(self):
        async def handle(item):
            self.fail("empty input must not invoke the handler")

        await asyncio.wait_for(run_queue([], handle), timeout=2)
        for options in ({"workers": 0}, {"capacity": 0}):
            with self.subTest(options=options), self.assertRaises(ValueError):
                await run_queue([], handle, **options)
```

En la primera prueba, dos workers esperan una señal. Un tercer trabajo ocupa la única ranura de la cola y el productor conserva el cuarto mientras espera. Los demás elementos de la fuente se leen después de liberar a los workers. Los eventos permiten comprobar ese orden sin depender de la duración de cada trabajo. La segunda prueba verifica que la falla de un worker ejecuta el bloque de limpieza de su compañero. La tercera cubre una entrada vacía y rechaza configuraciones sin workers o sin un límite positivo.

## Qué ocurre cuando no queda espacio

Imagina un worker y una cola de tamaño uno. El productor agrega A. Cuando el worker retira A, la ranura queda libre, aunque A todavía se está procesando. El productor coloca B y, al intentar colocar C, se suspende. Cuando el worker termina A y retira B, C por fin entra. La diferencia clave: **get() libera una ranura; task_done() actualiza la cuenta que usa join()**.

En la salida del ejemplo puedes ver `Queue full; waiting to enqueue 3` antes de alcanzar `Processed 0`. Eso no significa que haya un error: en ese momento el productor llenó la cola y cedió el control. Al final deben aparecer los ocho trabajos procesados. No uses el orden exacto de las líneas para comprobarlo: un handler real puede tardar más en un trabajo que en otro.

## Qué límite elegir

| Lo que quieres controlar | Punto de partida |
| --- | --- |
| Operaciones activas alrededor de un recurso compartido | Un semáforo. |
| Operaciones activas y trabajos pendientes | Un grupo fijo de workers y una cola acotada. |
| Solicitudes por segundo | Un limitador de tasa; la concurrencia no fija un ritmo por segundo. |
| Trabajos que deben sobrevivir un reinicio | Persistencia externa; esta cola vive en memoria. |

Un buffer más grande absorbe ráfagas breves, pero no hace más rápido al consumidor. Si la espera de `put()` crece de forma sostenida, mide cuánto tarda el handler y cuánto tiempo pasan los trabajos en cola antes de subir la capacidad. Para un servicio con una fecha límite, decide si al agotar el tiempo de espera quieres rechazar el trabajo, reintentarlo o guardarlo fuera del proceso. Cada opción cambia qué puede prometerle el servicio al llamador.

Errores frecuentes: `maxsize=0` deja la cola sin límite; olvidarte de `task_done()` deja a `join()` esperando; y cargar de antemano todos los elementos en una lista elimina el beneficio de leer la entrada bajo demanda. Si el handler usa una llamada bloqueante en el hilo del event loop, aumentar los workers no arreglará ese bloqueo.

La regla práctica: fija primero cuántos trabajos puedes ejecutar y cuántos puedes retener. Después ajusta esos dos números con tiempos de espera y de procesamiento, no con el tamaño total de la entrada.

Consulta el comportamiento de [asyncio.Queue](https://docs.python.org/3.11/library/asyncio-queue.html) y [TaskGroup](https://docs.python.org/3.11/library/asyncio-task.html#task-groups) en la documentación de Python.
