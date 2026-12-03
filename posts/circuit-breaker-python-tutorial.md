---
title: "Patrón Circuit Breaker en Python desde cero: protege tus servicios de fallos en cascada"
category: "Programación"
date: "2026-12-03"
excerpt: "Implementa un circuit breaker con Python, cooldown, estados CLOSED, OPEN y HALF_OPEN, reloj simulado y pruebas automatizadas."
published: true
tags: ["Python", "Backend", "Arquitectura", "Tutorial"]
---

Tu aplicación depende de un servicio externo para obtener precios. Un día ese servicio empieza a tardar tres segundos antes de fallar. Si recibes cien solicitudes simultáneas, podrías tener cien operaciones esperando por la misma dependencia que está caída. Aunque tu API no tenga un error de código, sus recursos pueden agotarse y perjudicar otras funcionalidades que no necesitan el catálogo.

En el [tutorial de reintentos HTTP con Python](/blog/reintentos-http-python-backoff-jitter) estudiamos cómo recuperarnos de fallos transitorios. Hoy resolveremos el problema complementario: saber cuándo dejar de insistir. Construiremos un **circuit breaker** mediante una máquina de estados, sin paquetes externos, y utilizaremos un reloj simulado para comprobar su comportamiento sin esperar segundos reales.

El programa final no pretende reemplazar una biblioteca de resiliencia distribuida. Es una implementación síncrona, secuencial, diseñada para comprender el patrón y ejecutar pruebas reproducibles antes de incorporarlo a una arquitectura real.

## 1. Circuit breaker: no confundir con retry

Un retry repite una operación que podría funcionar en el siguiente intento. Un circuit breaker recuerda el comportamiento de una dependencia y puede impedir nuevas llamadas mientras existan indicios de que continúa fallando. A diferencia de un simple contador dentro de un bucle, su estado permanece entre solicitudes diferentes.

| Mecanismo | Problema que resuelve | Ejemplo |
| --- | --- | --- |
| Timeout | Una llamada tarda demasiado | Interrumpir una consulta lenta |
| Retry | Fallo posiblemente transitorio | Repetir un GET tras un 503 |
| Circuit breaker | Dependencia con fallos repetidos | Dejar de consultar temporalmente un catálogo |
| Límite de concurrencia | Exceso de operaciones simultáneas | Permitir solo diez consultas activas |

Los mecanismos pueden combinarse, pero cada uno necesita una política independiente. Un circuit breaker no cancela una solicitud ya iniciada ni fija su timeout. Tampoco limita por sí solo la cantidad de operaciones simultáneas. Su responsabilidad es decidir si se permite una nueva operación.

Considera un servicio de pagos y otro de catálogos. Si comparten un mismo breaker, tres fallos del catálogo podrían bloquear pagos saludables. Normalmente conviene mantener el estado por dependencia u operación cuyo comportamiento sea suficientemente independiente.

## 2. Los tres estados

Usaremos un umbral de tres errores de conectividad y una ventana de recuperación de diez segundos. Los números son didácticos, no recomendaciones universales.

```text
                  failure threshold
  CLOSED --------------------------> OPEN
     ^                                 |
     |                                 | cooldown expires
     |                                 v
     +--------- success ----------- HALF_OPEN
                                       |
                                       +-- failure --> OPEN
```

- CLOSED: permite ejecutar la operación. Un error de conectividad incrementa el contador; un éxito lo reinicia.
- OPEN: bloquea la operación inmediatamente mientras no se cumpla el tiempo de enfriamiento.
- HALF_OPEN: tras el enfriamiento, permite una llamada de prueba. Si funciona, vuelve a CLOSED. Si falla, regresa a OPEN con un nuevo plazo.

El nombre puede parecer invertido. La analogía es eléctrica: un circuito cerrado deja pasar corriente; uno abierto interrumpe el flujo. Nosotros decidimos si fluyen las solicitudes. En este ejemplo, HALF_OPEN se establece cuando llega la siguiente petición, no mediante un hilo o temporizador independiente.

## 3. Requisitos y estructura

Instala Python 3.10 o posterior, comprueba que funciona y crea el directorio:

```bash
python --version
mkdir circuit-breaker
cd circuit-breaker
```

Si tu sistema usa python3 en lugar de python, sustituye el nombre en los comandos. No necesitas una API externa, servidor, claves, pip ni una cuenta cloud.

```text
circuit-breaker/
  breaker.py
  demo.py
  test_breaker.py
```

Cada archivo cumple una función: el primero implementa la política, el segundo simula un catálogo que puede fallar y usa un reloj controlable, y el tercero verifica las transiciones. Mantener esa separación facilita reutilizar la clase sin depender de la simulación.

## 4. Implementa la máquina de estados

Crea breaker.py:


```python
from enum import Enum
from math import isfinite
from time import monotonic

class State(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

class CircuitOpen(Exception):
    """The dependency was not called."""

class CircuitBreaker:
    """Sequential, synchronous example; not thread-safe."""
    def __init__(self, threshold=3, cooldown=10, clock=monotonic):
        if (type(threshold) is not int or threshold < 1
                or not isfinite(cooldown) or cooldown <= 0):
            raise ValueError("Invalid circuit configuration")
        self.threshold = threshold
        self.cooldown = cooldown
        self.clock = clock
        self.state = State.CLOSED
        self.failures = 0
        self.open_until = 0.0

    def _open(self):
        self.state = State.OPEN
        self.open_until = self.clock() + self.cooldown

    def call(self, operation, *args, **kwargs):
        if self.state is State.OPEN:
            if self.clock() < self.open_until:
                raise CircuitOpen("Dependency temporarily unavailable")
            self.state = State.HALF_OPEN

        probe = self.state is State.HALF_OPEN
        try:
            result = operation(*args, **kwargs)
        except (TimeoutError, ConnectionError):
            self.failures += 1
            if probe or self.failures >= self.threshold:
                self._open()
            raise
        except Exception:
            # A probe that did not complete cannot establish health.
            if probe:
                self._open()
            raise
        else:
            self.failures = 0
            self.state = State.CLOSED
            return result
```


La enumeración State evita dispersar cadenas de texto por el programa. CircuitOpen comunica una situación distinta a TimeoutError: cuando recibes la primera excepción, la dependencia ni siquiera fue invocada. Esto es útil para las métricas y para decidir si se debe mostrar un resultado alternativo.

El constructor configura un umbral positivo y un cooldown finito mayor que cero. La función clock devuelve tiempo monotónico. No nos interesa la fecha de calendario ni la zona horaria, sino cuánto tiempo ha transcurrido desde que abrimos el circuito. Un reloj de pared podría ajustarse mientras el servicio está bloqueado; un reloj monotónico es más apropiado para medir el intervalo.

La primera condición de call comprueba si el circuito está abierto. Si aún no termina el plazo, lanza CircuitOpen sin ejecutar operation. Cuando vence el plazo, cambia a HALF_OPEN y permite la llamada de prueba. Al ser secuencial, no tenemos otras solicitudes simultáneas que puedan acceder al mismo estado durante esa prueba.

El objeto operation es una función invocable. args y kwargs permiten enviar argumentos a cualquier función compatible sin acoplar el breaker a una implementación HTTP específica. El resultado normal de la función se devuelve intacto.

Contamos TimeoutError y ConnectionError, errores de transporte de este modelo. Una excepción de validación no debe incrementar el contador de un circuito cerrado: que un SKU sea inválido no demuestra que la dependencia esté caída. Si una llamada en HALF_OPEN produce una excepción no clasificada, nuestra política conservadora considera la prueba inconclusa y vuelve a abrir el circuito; la excepción original se propaga en ambos casos. Una respuesta válida reinicia el contador.

Este contador no mide una tasa de errores en una ventana temporal. Recuerda fallos clasificados desde el último éxito, por lo que un servicio de bajo tráfico podría acumularlos durante un periodo largo. Para cargas variables suele ser preferible evaluar ventanas, cantidad mínima de muestras y porcentaje de fallos.

## 5. Simula una dependencia que se recupera

Crea demo.py:


```python
from breaker import CircuitBreaker, CircuitOpen

class FakeClock:
    def __init__(self):
        self.now = 0.0

    def __call__(self):
        return self.now

    def advance(self, seconds):
        self.now += seconds

class Catalog:
    def __init__(self):
        self.available = False
        self.calls = 0

    def price(self, sku):
        self.calls += 1
        if not self.available:
            raise TimeoutError("Catalog timed out")
        return {"sku": sku, "price_cents": 1250}

def main():
    clock = FakeClock()
    catalog = Catalog()
    breaker = CircuitBreaker(threshold=3, cooldown=10, clock=clock)

    def request():
        try:
            result = breaker.call(catalog.price, "A-1")
        except (TimeoutError, CircuitOpen) as exc:
            result = type(exc).__name__
        print(f"t={clock.now:g} state={breaker.state.value} "
              f"calls={catalog.calls} result={result}")

    for _ in range(5):
        request()
    clock.advance(10)
    request()  # First recovery probe still fails.
    catalog.available = True
    clock.advance(10)
    request()  # Successful probe closes the breaker.
    request()

if __name__ == "__main__":
    main()
```


Catalog representa un servicio de precios con un interruptor available y un contador de invocaciones. Cuando no está disponible, lanza una excepción en lugar de esperar. FakeClock es una función invocable cuyo valor controlamos manualmente. Esto permite observar qué sucede después de diez segundos sin que el ejercicio tenga que esperar diez segundos.

Ejecuta:

```bash
python demo.py
```

Deberías obtener:

```text
t=0 state=closed calls=1 result=TimeoutError
t=0 state=closed calls=2 result=TimeoutError
t=0 state=open calls=3 result=TimeoutError
t=0 state=open calls=3 result=CircuitOpen
t=0 state=open calls=3 result=CircuitOpen
t=10 state=open calls=4 result=TimeoutError
t=20 state=closed calls=5 result={'sku': 'A-1', 'price_cents': 1250}
t=20 state=closed calls=6 result={'sku': 'A-1', 'price_cents': 1250}
```

Observa las filas cuarta y quinta. El cliente intentó obtener el precio, pero el contador del catálogo permaneció en tres. Ahí está la diferencia fundamental con un retry: ni siquiera se intenta la operación. En una integración real habríamos evitado dos solicitudes de red y sus tiempos de espera.

A los diez segundos permitimos una prueba, pero todavía falla. Se reinicia el plazo de enfriamiento. A los veinte segundos el catálogo ya responde; la prueba tiene éxito, el estado vuelve a CLOSED y la siguiente solicitud atraviesa normalmente el circuito. HALF_OPEN solo existe durante la ejecución de la prueba, por lo que su estado intermedio no aparece en las líneas finales.

## 6. Escribe pruebas automatizadas

Un patrón de resiliencia puede producir errores sutiles cuando cambia su estado. No basta con observar el caso exitoso. Guarda test_breaker.py:


```python
import unittest
from breaker import CircuitBreaker, CircuitOpen, State
from demo import FakeClock, Catalog

class BreakerTests(unittest.TestCase):
    def setUp(self):
        self.clock = FakeClock()
        self.catalog = Catalog()
        self.breaker = CircuitBreaker(3, 10, self.clock)

    def request(self):
        return self.breaker.call(self.catalog.price, "A-1")

    def fail_three_times(self):
        for _ in range(3):
            with self.assertRaises(TimeoutError):
                self.request()

    def test_threshold_and_fast_failure(self):
        self.fail_three_times()
        self.assertIs(self.breaker.state, State.OPEN)
        with self.assertRaises(CircuitOpen):
            self.request()
        self.assertEqual(self.catalog.calls, 3)

    def test_success_resets_failures(self):
        with self.assertRaises(TimeoutError):
            self.request()
        self.catalog.available = True
        self.request()
        self.assertEqual(self.breaker.failures, 0)
        self.assertIs(self.breaker.state, State.CLOSED)

    def test_failed_probe_reopens(self):
        self.fail_three_times()
        self.clock.advance(10)
        with self.assertRaises(TimeoutError):
            self.request()
        self.assertIs(self.breaker.state, State.OPEN)
        self.assertEqual(self.breaker.open_until, 20)
        with self.assertRaises(CircuitOpen):
            self.request()
        self.assertEqual(self.catalog.calls, 4)

    def test_recovery_probe_closes(self):
        self.fail_three_times()
        self.catalog.available = True
        self.clock.advance(9)
        with self.assertRaises(CircuitOpen):
            self.request()
        self.clock.advance(1)
        self.assertEqual(self.request()["price_cents"], 1250)
        self.assertIs(self.breaker.state, State.CLOSED)
        self.assertEqual(self.breaker.failures, 0)

    def test_validation_error_does_not_trip_closed_circuit(self):
        def invalid():
            raise ValueError("Invalid SKU")
        with self.assertRaises(ValueError):
            self.breaker.call(invalid)
        self.assertEqual(self.breaker.failures, 0)
        self.assertIs(self.breaker.state, State.CLOSED)

    def test_inconclusive_probe_reopens(self):
        self.fail_three_times()
        self.clock.advance(10)
        def invalid():
            raise ValueError("Invalid SKU")
        with self.assertRaises(ValueError):
            self.breaker.call(invalid)
        self.assertIs(self.breaker.state, State.OPEN)
        self.assertEqual(self.breaker.open_until, 20)

if __name__ == "__main__":
    unittest.main()
```


Ejecuta las pruebas con:

```bash
python -m unittest -v
```

El resultado esperado es seis pruebas exitosas. test_threshold_and_fast_failure confirma que las solicitudes bloqueadas no llegan al catálogo. test_success_resets_failures comprueba que un éxito borra los fallos anteriores. Los tests de recuperación verifican tanto el límite temporal exacto como una prueba fallida que inicia otro cooldown. Los otros dos casos comprueban cómo manejamos excepciones no clasificadas en estados diferentes.

No se necesita time.sleep y no dependemos del estado de Internet. Cada test crea su propio reloj, catálogo y circuito. Si modificas la condición de apertura de forma incorrecta, por ejemplo permitiendo una solicitud un segundo antes del plazo, las comprobaciones de límite detectarán el problema.

## 7. Integración y límites reales

Para usar esta clase con una función HTTP, adapta primero las excepciones: una respuesta 503 y una excepción de socket no tienen necesariamente la misma representación en todas las bibliotecas. Define qué errores indican falta de salud; normalmente no querrás contabilizar todos los códigos 4xx ni rechazos de negocio. La función que envuelvas debe lanzar una excepción clasificada ante una condición que quieras contar. Devolver un diccionario que contiene status 503 se interpretaría como éxito porque no se lanzó ninguna excepción.

Decide también dónde ubicar el breaker respecto del retry. Si cada intento individual atraviesa el breaker, cada fallo puede contribuir al estado del circuito. Si envolvemos una operación que ya contiene varios reintentos, el circuito registra el resultado de esa operación completa, no cada solicitud de red. En cualquier caso, el retry debe dejar de insistir cuando recibe CircuitOpen.

Esta implementación no es segura para múltiples hilos ni para tareas asíncronas concurrentes: dos solicitudes podrían interpretar el mismo estado y ambas ejecutar una prueba. En un servicio real se necesita proteger las transiciones y limitar cuántas pruebas están activas; no mantengas un bloqueo global durante llamadas lentas. Utiliza bibliotecas mantenidas que contemplen las propiedades de concurrencia de tu entorno. Una aplicación con varias réplicas tendrá un estado independiente por proceso a menos que diseñes coordinación adicional. Eso no es necesariamente incorrecto, pero puede aumentar el número de sondas durante una caída.

Durante OPEN, el servicio podría devolver un error temporal, una respuesta de caché marcada como antigua o encolar el trabajo. No inventes precios ni devuelvas un éxito falso si no hay información fiable. No uses una caché antigua para decisiones que requieran datos actuales, como confirmar saldo o cobrar un pedido.

Registra el nombre de la dependencia, las transiciones, los errores clasificados y las solicitudes evitadas. Evita incluir credenciales o datos privados. Estos eventos se pueden estudiar con la [herramienta de análisis de logs JSON](/blog/analizar-logs-json-python). Ajustar umbrales sin métricas puede convertir una incidencia pequeña en un bloqueo innecesario.

## 8. Preguntas frecuentes

**¿Por qué se bloquean las llamadas aunque el servicio se haya recuperado?** Porque durante OPEN evitamos consultas hasta que termina el plazo. El servicio puede estar sano antes; la prueba permite descubrirlo sin inundarlo. Un cooldown demasiado largo perjudicará disponibilidad percibida.

**¿Puedo usar un breaker por usuario?** Solo si la política de aislamiento lo justifica. Normalmente es más útil por dependencia o ruta, y una cantidad ilimitada de breakers por usuario puede consumir memoria. No confundas un rechazo de autorización individual con una caída global.

**¿El circuito se abre solo por recibir errores?** En este ejemplo sí. Una versión más avanzada puede observar latencia o una tasa de fallos, siempre con límites y muestras suficientes. Es mejor comenzar con una política que puedas explicar y medir.

## Conclusión

Un buen sistema no es aquel que jamás encuentra un error, sino aquel que limita el efecto de los errores. El breaker convierte una secuencia de fallos en una decisión de control: dejar de llamar, permitir una prueba y volver a operar de manera normal cuando existe evidencia de recuperación.

El ejemplo es pequeño, funcional y comprobable. Si entiendes sus transiciones, ya tienes una base útil para diseñar integraciones más resistentes. Mantén el timeout, los reintentos y los límites de concurrencia como políticas explícitas, y usa las métricas para decidir cómo combinar cada una.

## Referencias oficiales

- [Microsoft Azure Architecture Center: Circuit Breaker pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)
- [Python: time.monotonic](https://docs.python.org/3/library/time.html#time.monotonic)
- [Python: unittest](https://docs.python.org/3/library/unittest.html)
