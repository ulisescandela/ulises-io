---
title: "Cómo limitar la concurrencia en Python con asyncio.Semaphore"
category: "Programación"
date: "2026-12-04"
excerpt: "Construye un procesador asíncrono en Python con concurrencia limitada, timeouts, resultados ordenados y pruebas reproducibles."
published: true
tags: ["Python", "Backend", "Asyncio", "Tutorial"]
---

Una API que responde en 200 milisegundos puede parecer rápida hasta que un proceso intenta consultarla miles de veces simultáneamente. Cada operación ocupa recursos: conexiones, memoria, capacidad del servidor y tiempo de ejecución. En este tutorial construiremos un procesador asíncrono que limita cuántas operaciones pueden estar activas a la vez, conserva el orden de los resultados y libera sus permisos incluso cuando una operación excede su tiempo límite.

Este ejercicio complementa el [patrón Circuit Breaker](/blog/circuit-breaker-python-tutorial) y los [reintentos HTTP](/blog/reintentos-http-python-backoff-jitter). El objetivo es entender el control de concurrencia, no construir un cliente HTTP completo.

## 1. Concurrencia no significa paralelismo

Una corrutina es una función declarada con async def. Al invocarla obtenemos un objeto corrutina; su ejecución requiere que alguien lo espere o programe. Cuando encuentra un await que suspende su ejecución, el bucle de eventos puede avanzar otras tareas. Esto permite aprovechar tiempos de espera de entrada y salida sin necesitar un hilo por solicitud. No significa que varias instrucciones de Python se ejecuten simultáneamente en varios núcleos.

Un semáforo mantiene un número de permisos. Con tres permisos, las primeras tres tareas pueden entrar en la sección protegida. Una cuarta espera hasta que otra salga. El permiso representa capacidad disponible, no propiedad de un recurso específico.

| Mecanismo | Qué controla |
| --- | --- |
| Semaphore | Operaciones activas |
| Timeout | Duración de una operación |
| Rate limiter | Operaciones por intervalo |
| Circuit breaker | Admisión según salud de una dependencia |

Un límite de tres operaciones no implica tres solicitudes por segundo. Si cada operación tarda 100 milisegundos, el sistema podría completar aproximadamente treinta por segundo bajo condiciones ideales; si tarda un segundo, aproximadamente tres. Son estimaciones, no mediciones.

## 2. Prepara el entorno

Necesitas Python 3.11 o posterior porque utilizaremos TaskGroup y asyncio.timeout, incorporados en esa versión. No necesitas instalar dependencias ni conectarte a Internet. Crea una carpeta y dos archivos, worker.py y test_worker.py. Comprueba la versión con python --version; en algunos sistemas el comando es python3.

## 3. Implementación completa

Guarda este código en worker.py. La operación simulada multiplica un número después de una espera asíncrona. En un proyecto real podrías sustituirla por una consulta a una base de datos o una llamada HTTP mediante un cliente asíncrono.


```python
import asyncio

async def fetch(item):
    await asyncio.sleep(0.01)
    return item * 2

async def process(items, operation, limit=3, timeout=1):
    if type(limit) is not int or limit < 1:
        raise ValueError("limit must be a positive integer")
    gate = asyncio.Semaphore(limit)

    async def run(item):
        async with gate:
            try:
                async with asyncio.timeout(timeout):
                    return await operation(item)
            except TimeoutError:
                return None

    async with asyncio.TaskGroup() as group:
        tasks = [group.create_task(run(item)) for item in items]
    return [task.result() for task in tasks]

async def main():
    print(await process(range(6), fetch))

if __name__ == "__main__":
    asyncio.run(main())

```


La función process recibe una colección de elementos, una función asíncrona y un límite. Valida que el límite sea un entero positivo: un semáforo con cero permisos podría dejar todas las tareas esperando indefinidamente. Cada invocación crea su propio semáforo; dos invocaciones simultáneas no comparten capacidad.

La función interna run adquiere un permiso mediante async with. Si no hay permisos disponibles, espera sin bloquear el bucle de eventos. Al salir del bloque, incluso por una excepción, el administrador de contexto libera el permiso. Esta propiedad es esencial: perder un permiso tras un error reduce permanentemente la capacidad disponible.

El timeout comienza después de adquirir el permiso. Por tanto, mide el tiempo de servicio, no el tiempo total que el elemento permanece en cola. Cuando vence, asyncio.timeout cancela la espera de la operación y transforma esa cancelación en TimeoutError fuera de su bloque. Devolvemos None para representar un timeout en este ejercicio. En una aplicación real conviene utilizar un resultado estructurado si None también es una respuesta válida.

TaskGroup programa las tareas y espera su finalización al salir del contexto. Si una tarea lanza una excepción inesperada, el grupo cancela las demás y propaga los errores mediante ExceptionGroup. No ocultamos errores de programación. Las tareas se almacenan en el orden de entrada y leemos sus resultados en ese mismo orden, aunque terminen en un orden diferente.

## 4. Ejecuta y comprende el resultado

Ejecuta python worker.py. El resultado esperado es [0, 2, 4, 6, 8, 10]. Con seis elementos y tres permisos, conceptualmente hay dos grupos de trabajo, aunque no existe una barrera que obligue a esperar a que termine todo el primer grupo. En cuanto una tarea libera un permiso, otra puede comenzar.

Imagina que las primeras tres tareas tardan 100, 200 y 500 milisegundos. La cuarta puede comenzar aproximadamente a los 100 milisegundos, no a los 500. Esta diferencia explica por qué un semáforo suele aprovechar mejor la capacidad que dividir manualmente los elementos en lotes rígidos.

## 5. Pruebas reproducibles

Guarda test_worker.py:


```python
import asyncio
import unittest
from worker import process

class Tests(unittest.IsolatedAsyncioTestCase):
    async def test_limit_and_order(self):
        active = peak = 0
        async def operation(item):
            nonlocal active, peak
            active += 1
            peak = max(peak, active)
            try:
                await asyncio.sleep(0.01)
                return item * 2
            finally:
                active -= 1
        self.assertEqual(
            await process(range(8), operation, limit=2),
            list(range(0, 16, 2)))
        self.assertEqual(peak, 2)
        self.assertEqual(active, 0)

    async def test_timeout_releases_slot(self):
        async def operation(item):
            if item == 0:
                await asyncio.sleep(10)
            return item
        self.assertEqual(
            await process([0, 1], operation, limit=1, timeout=0.02),
            [None, 1])

    async def test_invalid_limit(self):
        with self.assertRaises(ValueError):
            await process([], lambda x: x, limit=0)

if __name__ == "__main__":
    unittest.main()

```


Ejecuta python -m unittest -v. Esperamos tres pruebas exitosas. La primera mide operaciones activas y verifica que el máximo observado sea dos, además del orden de resultados. El contador se decrementa en finally para reflejar correctamente la salida incluso si ocurre una cancelación. La segunda obliga a una tarea a superar su plazo y verifica que la siguiente pueda entrar: si el permiso se perdiera, la prueba quedaría bloqueada. La tercera comprueba la validación del límite. Las esperas son pequeñas y locales, pero una máquina extremadamente saturada puede afectar las pruebas temporales.

## 6. Decisiones para producción

Este ejemplo crea una tarea por elemento. El semáforo limita las operaciones activas, pero no la cantidad de tareas pendientes. Si tienes millones de elementos, utiliza una cola asyncio.Queue con capacidad acotada y un número fijo de consumidores. Así introduces contrapresión: el productor espera cuando la cola está llena, en lugar de acumular trabajo sin límite.

Comparte un semáforo por dependencia cuando distintas rutas deban respetar un presupuesto común. Si tienes cuatro procesos con diez permisos cada uno, podrías alcanzar cuarenta operaciones activas. Un límite local no es un límite distribuido. También debes considerar el tamaño del pool de conexiones y las restricciones del proveedor.

No ejecutes requests.get ni time.sleep dentro de una corrutina esperando que sean asíncronos. Ambos pueden bloquear el bucle de eventos. Utiliza bibliotecas asíncronas o, para trabajo bloqueante apropiado, asyncio.to_thread; cancelar la espera de un hilo no garantiza que su operación subyacente se detenga.

Si combinas reintentos y semáforos, evita retener permisos durante largos periodos de backoff cuando el permiso representa una conexión activa. Define si el límite cubre cada intento o toda la operación lógica. No reintentes automáticamente escrituras que puedan duplicar efectos. Un timeout tampoco demuestra que el servidor remoto no haya ejecutado una solicitud.

Registra latencia de cola, latencia de servicio, operaciones activas, timeouts y errores. No registres tokens ni información privada. Ajusta el límite con mediciones y pruebas de carga; incrementarlo puede empeorar la latencia cuando la dependencia está saturada.

## 7. Ejercicios

Cambia el límite a uno y después a seis. Observa que el resultado conserva el orden. Añade una operación que lance ValueError y comprueba que TaskGroup propaga el fallo. Después añade una medición de tiempo monotónico antes y después de adquirir el permiso para distinguir espera y servicio.

## Conclusión

Un semáforo es una herramienta pequeña para expresar una restricción importante: no iniciar más trabajo del que el sistema puede atender. Combínalo con plazos, contrapresión y políticas de resiliencia independientes. El objetivo no es maximizar la cantidad de tareas creadas, sino completar trabajo útil de manera predecible.

## Referencias oficiales

- [Python: asyncio synchronization primitives](https://docs.python.org/3/library/asyncio-sync.html#asyncio.Semaphore)
- [Python: tasks, TaskGroup and timeouts](https://docs.python.org/3/library/asyncio-task.html)
- [Python: asyncio queues](https://docs.python.org/3/library/asyncio-queue.html)
