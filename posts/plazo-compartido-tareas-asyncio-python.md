---
title: "Cómo compartir un plazo entre tareas de asyncio en Python"
category: "Programación"
date: "2026-12-06"
excerpt: "Consulta dos dependencias en paralelo, comparte un solo presupuesto de tiempo y cancela el trabajo pendiente con TaskGroup y asyncio.timeout_at."
published: true
tags: ["Python", "Backend", "Asyncio", "Tutorial"]
---

Tu endpoint necesita el precio de un producto y el costo de envío para responder con una cotización. Ambas consultas son independientes y las dos son obligatorias. Si una falla, el trabajo de la otra deja de aportar valor. Si el cliente espera una respuesta en 250 milisegundos, además tienes que administrar ese tiempo desde que llega la petición, incluso si antes de consultar las dependencias hubo otras operaciones.

Con Python 3.11 puedes agrupar las consultas con `asyncio.TaskGroup` y fijar un plazo compartido con `asyncio.timeout_at`. El ejemplo usa funciones asíncronas simuladas y funciona sin instalar dependencias.

## Calcula el plazo una vez y pásalo a las consultas

El reloj de `asyncio` mide tiempo monotónico. Usa `loop.time() + presupuesto_en_segundos` para calcular el instante límite al entrar al flujo. Si antes de la cotización haces otra operación asíncrona, pasa el mismo valor a `build_quote`. La cotización recibirá el tiempo restante. Evita usar `time.time()` para calcular el plazo porque ese valor corresponde a otro reloj.

Guarda el ejemplo como `quote.py` y ejecuta `python quote.py`. Verás `Total: 34.40`.

```python
import asyncio
from collections.abc import Callable, Coroutine
from dataclasses import dataclass
from decimal import Decimal
from typing import Any


@dataclass(frozen=True)
class Quote:
    price: Decimal
    shipping: Decimal

    @property
    def total(self) -> Decimal:
        return self.price + self.shipping


async def build_quote(
    get_price: Callable[[], Coroutine[Any, Any, Decimal]],
    get_shipping: Callable[[], Coroutine[Any, Any, Decimal]],
    *,
    deadline: float,
) -> Quote:
    async with asyncio.timeout_at(deadline):
        async with asyncio.TaskGroup() as group:
            price = group.create_task(get_price())
            shipping = group.create_task(get_shipping())
    return Quote(price.result(), shipping.result())


async def main() -> None:
    async def get_price() -> Decimal:
        await asyncio.sleep(0.02)
        return Decimal("29.90")

    async def get_shipping() -> Decimal:
        await asyncio.sleep(0.04)
        return Decimal("4.50")

    deadline = asyncio.get_running_loop().time() + 0.25
    try:
        quote = await build_quote(get_price, get_shipping, deadline=deadline)
    except TimeoutError:
        print("Quote deadline expired")
    else:
        print(f"Total: {quote.total}")


if __name__ == "__main__":
    asyncio.run(main())
```

Las dos tareas pueden avanzar mientras la otra espera E/S. El grupo espera a ambas al salir, así que puedes leer sus resultados después del bloque. El contexto de tiempo envuelve al grupo completo y aplica el plazo tanto a la espera de resultados como al punto en el que se solicita la cancelación.

## Sigue el presupuesto paso a paso

Supón que el endpoint dispone de 250 ms y tarda 80 ms en validar la entrada y leer el carrito. Las consultas de precio y envío reciben juntas los 170 ms restantes. Si duran 90 y 150 ms, respectivamente, el grupo puede terminar tras unos 150 ms: las dos esperas se superponen. Si envío dura 200 ms, todavía estaría pendiente al agotarse el plazo. Reiniciar un temporizador de 250 ms después de leer el carrito le permitiría a la cotización olvidar el tiempo que ya consumió la petición.

Si la llamada de envío configura su propio timeout de transporte y este vence antes, esa excepción sale del grupo como un error de la dependencia. El `TimeoutError` que produce el contexto externo significa otra cosa: la operación que reunía los dos resultados agotó su plazo. Registra ambos casos por separado para saber si el cuello de botella es una dependencia o todo el flujo.

Reserva parte del presupuesto para serializar y devolver la respuesta. Por ejemplo, si el servicio tiene 250 ms, puedes dejar 25 ms fuera del bloque de dependencias y usar el mismo reloj para calcular ese margen. Es un margen operativo, no una garantía: la cancelación es cooperativa y no revierte acciones que un servidor remoto ya aceptó. Tampoco envíes `loop.time()` a otro proceso como si fuera una fecha compartida. Ese valor solo tiene sentido en el reloj que lo produjo.

## Distingue un plazo vencido de una dependencia que falló

Si vence el plazo, `asyncio.timeout_at` cancela la tarea que ejecuta el bloque. El grupo cancela sus hijos y espera a que terminen su limpieza. Al salir del contexto, la aplicación puede capturar `TimeoutError` y devolver una respuesta de timeout. Si una consulta lanza un error como `ValueError`, el grupo cancela a la otra y propaga un `ExceptionGroup` con los fallos. En este ejemplo, las excepciones de las dependencias llegan al llamador. En un endpoint real conviene manejarlas en el límite donde traduces errores a respuestas.

Las corrutinas que abren un recurso pueden cerrarlo con `async with` o `try/finally`. Si atrapas `asyncio.CancelledError` para añadir contexto, vuelve a lanzarlo después de limpiar. El plazo indica cuándo debe empezar la cancelación. La respuesta puede tardar más si la limpieza tarda o si una operación bloquea el hilo. Una biblioteca síncrona usada directamente dentro de una corrutina, por ejemplo, impide que el bucle procese el vencimiento mientras está ocupada.

## Comprueba las tres rutas sin una red externa

Guarda este archivo como `test_quote.py` y ejecuta `python -m unittest -v`. La primera prueba hace que cada consulta espere a que arranque la otra para demostrar concurrencia. La segunda pone un fallo después de que arranca la tarea hermana y comprueba que se ejecuta su limpieza. La tercera entrega un plazo ya vencido y mantiene las dos consultas suspendidas para distinguir el timeout del resultado normal. Un límite exterior de dos segundos mantiene acotada la espera de esa última prueba.

```python
import asyncio
import unittest
from decimal import Decimal

from quote import build_quote


class QuoteTests(unittest.IsolatedAsyncioTestCase):
    async def test_reads_start_concurrently_and_return_total(self):
        price_started = asyncio.Event()
        shipping_started = asyncio.Event()

        async def get_price():
            price_started.set()
            await shipping_started.wait()
            return Decimal("29.90")

        async def get_shipping():
            shipping_started.set()
            await price_started.wait()
            return Decimal("4.50")

        deadline = asyncio.get_running_loop().time() + 2
        quote = await build_quote(get_price, get_shipping, deadline=deadline)
        self.assertEqual(quote.total, Decimal("34.40"))

    async def test_dependency_failure_cancels_sibling_and_waits_for_cleanup(self):
        shipping_started = asyncio.Event()
        shipping_closed = asyncio.Event()

        async def get_price():
            await shipping_started.wait()
            raise ValueError("price unavailable")

        async def get_shipping():
            try:
                shipping_started.set()
                await asyncio.Event().wait()
            finally:
                shipping_closed.set()

        deadline = asyncio.get_running_loop().time() + 2
        with self.assertRaises(ExceptionGroup) as caught:
            await build_quote(get_price, get_shipping, deadline=deadline)
        self.assertEqual(
            [str(error) for error in caught.exception.exceptions],
            ["price unavailable"],
        )
        self.assertTrue(shipping_closed.is_set())

    async def test_expired_budget_raises_timeout_error(self):
        async def never_returns():
            await asyncio.Event().wait()

        deadline = asyncio.get_running_loop().time() - 1
        async with asyncio.timeout(2):
            with self.assertRaises(TimeoutError):
                await build_quote(never_returns, never_returns, deadline=deadline)
```

Este patrón encaja en una cotización con un puñado de consultas obligatorias. Si tu entrada es un flujo de miles de trabajos, usa el patrón de [cola acotada con asyncio.Queue](/blog/colas-asincronas-python-asyncio-queue-backpressure). Si tienes que limitar las llamadas simultáneas a una dependencia compartida, consulta el [tutorial de asyncio.Semaphore](/blog/limitar-concurrencia-python-asyncio-semaphore).

Consulta la documentación oficial de [TaskGroup](https://docs.python.org/3.11/library/asyncio-task.html#task-groups) y [timeouts](https://docs.python.org/3.11/library/asyncio-task.html#timeouts).
