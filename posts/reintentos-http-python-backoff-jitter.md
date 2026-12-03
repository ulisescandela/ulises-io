---
title: "Reintentos HTTP con Python: backoff exponencial, jitter y Retry-After"
category: "Programación"
date: "2026-12-02"
excerpt: "Construye un cliente HTTP en Python con reintentos limitados, backoff exponencial, jitter y Retry-After; incluye servidor local y pruebas."
published: true
tags: ["Python", "Backend", "Arquitectura", "Tutorial"]
---

Una dependencia externa puede responder con un 503 aunque tu aplicación funcione perfectamente. También puede rechazar temporalmente solicitudes por exceso de tráfico, o cerrar una conexión de manera inesperada. Si tu programa abandona la operación al primer fallo, convierte una incidencia breve en un error visible para el usuario. Pero si reintenta indiscriminadamente, puede empeorar una caída.

En esta guía vamos a construir un cliente HTTP en Python que vuelve a intentar una solicitud GET bajo condiciones específicas. Utilizaremos exclusivamente la biblioteca estándar, un servidor de pruebas local y seis tests automatizados. Aprenderás a distinguir errores transitorios de permanentes, calcular un backoff exponencial con jitter y respetar Retry-After sin bloquear indefinidamente el proceso. No necesitas una cuenta cloud, una API comercial ni credenciales.

Este ejercicio complementa el tutorial de [idempotencia de una API REST](/blog/idempotencia-api-rest-nodejs-sqlite): allí protegemos al servidor de operaciones repetidas; aquí decidimos cuándo y cómo debe repetirlas un cliente.

## 1. Un reintento no es un tratamiento universal

Una respuesta HTTP representa un resultado concreto, mientras que una excepción de red puede significar que no se recibió respuesta alguna. Antes de escribir un bucle, define qué fallos admiten recuperar la operación. Nuestro cliente utiliza una política conservadora para GET.

| Resultado | ¿Reintentar? | Motivo |
| --- | --- | --- |
| 200 con JSON válido | No | La operación terminó correctamente |
| 404 | No | Repetir inmediatamente no crea el recurso |
| 401 o 403 | No | Hay que atender credenciales o permisos |
| 429 | Sí, limitado | El servidor indica exceso de solicitudes |
| 502, 503, 504 | Sí, limitado | Posible fallo temporal de infraestructura |
| Timeout o conexión reiniciada | Sí, limitado | Puede desaparecer en un intento posterior |
| JSON inválido | No | El contrato de datos se incumplió |
| Error de certificado TLS | No | No debemos ocultar un problema de confianza |

La selección no es una ley universal. Un servicio podría documentar otros códigos recuperables. Lo importante es diseñar una política explícita, no envolver toda función en un except genérico que silencie errores de programación.

GET es un método seguro e idempotente según su semántica HTTP prevista. Si un servidor implementa efectos de negocio indebidos en GET, esa garantía no puede darse por supuesta. POST para crear pedidos o cobrar pagos no debe reintentarse automáticamente a menos que exista un contrato de idempotencia adecuado. Un timeout no demuestra que el servidor haya fallado antes de aplicar el cambio.

## 2. Backoff, jitter y Retry-After

Si diez mil clientes reintentan al mismo tiempo, el segundo pico de tráfico puede ser peor que el primero. El backoff exponencial aumenta la ventana de espera tras cada fallo: con un intervalo inicial de 250 milisegundos, las primeras ventanas serán 250, 500 y 1000 milisegundos. Establecemos un máximo de cuatro segundos para cualquier espera calculada.

El jitter introduce aleatoriedad. En este ejemplo elegimos uniformemente una espera entre cero y el tamaño de la ventana. Dos clientes que fallan a la vez no necesariamente volverán a conectarse en el mismo instante.

| Intento que falló | Ventana de espera | Ejemplo de jitter |
| --- | ---: | ---: |
| 1 | 250 ms | 120 ms |
| 2 | 500 ms | 315 ms |
| 3 | 1000 ms | 870 ms |
| 4 | No hay reintento | Se propaga el error |

No confundas intentos con reintentos: cuatro intentos totales implican como máximo tres esperas. La última excepción debe regresar a quien llamó al cliente para que pueda informar del fallo, encolar otro trabajo o aplicar una alternativa.

Retry-After es una cabecera que expresa cuánto esperar antes de repetir una solicitud; puede contener segundos enteros o una fecha HTTP. Si el servidor pide al menos un segundo, no debemos volver antes porque nuestro jitter haya elegido 0.2 segundos. Si exige 60 segundos y nuestro límite es cuatro, devolvemos el error en vez de incumplir su indicación. En un sistema con colas podríamos programar la ejecución futura.

## 3. Preparación

Necesitas Python 3.10 o posterior. En una terminal:

```bash
python --version
mkdir http-retries
cd http-retries
```

Utiliza python3 si ese es el nombre del ejecutable en tu equipo. El proyecto consta de tres archivos:

```text
http-retries/
  retry.py
  demo_server.py
  test_retry.py
```

No instalaremos paquetes con pip. El servidor escucha exclusivamente en 127.0.0.1, es decir, en la interfaz de loopback de tu máquina. Las respuestas simuladas no salen a Internet.

## 4. Implementa el cliente HTTP

Guarda este código en retry.py:


```python
import json
import random
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError, URLError
from urllib.parse import urlsplit
from urllib.request import Request, urlopen

RETRYABLE_STATUS = {429, 502, 503, 504}
TRANSIENT_NETWORK = (TimeoutError, ConnectionResetError,
                     ConnectionRefusedError, BrokenPipeError)
MAX_BODY = 64 * 1024

def retry_after_seconds(value):
    if not value:
        return None
    raw = value.strip()
    if raw.isascii() and raw.isdigit():
        try:
            return int(raw)
        except ValueError:
            return None
    try:
        when = parsedate_to_datetime(raw)
        if when.tzinfo is None:
            when = when.replace(tzinfo=timezone.utc)
        return max(0, (when - datetime.now(timezone.utc)).total_seconds())
    except (ValueError, TypeError, OverflowError):
        return None

def get_json(url, attempts=4, timeout=2, base_delay=0.25,
             max_delay=4, sleep=time.sleep, jitter=random.uniform):
    if (attempts < 1 or timeout <= 0
            or base_delay <= 0 or max_delay < base_delay):
        raise ValueError("Invalid retry configuration")
    if urlsplit(url).scheme not in {"http", "https"}:
        raise ValueError("Expected an HTTP(S) URL")

    for attempt in range(1, attempts + 1):
        requested_delay = None
        try:
            request = Request(url, headers={"Accept": "application/json"},
                              method="GET")
            with urlopen(request, timeout=timeout) as response:
                body = response.read(MAX_BODY + 1)
                if len(body) > MAX_BODY:
                    raise ValueError("Response too large")
                return json.loads(body)
        except HTTPError as exc:
            requested_delay = retry_after_seconds(
                exc.headers.get("Retry-After"))
            exc.close()
            if exc.code not in RETRYABLE_STATUS or attempt == attempts:
                raise
            if requested_delay is not None and requested_delay > max_delay:
                raise
        except URLError as exc:
            if (not isinstance(exc.reason, TRANSIENT_NETWORK)
                    or attempt == attempts):
                raise
        except TRANSIENT_NETWORK:
            if attempt == attempts:
                raise

        window = min(max_delay, base_delay * 2 ** (attempt - 1))
        delay = jitter(0, window)
        if requested_delay is not None:
            delay = max(delay, requested_delay)
        sleep(delay)

if __name__ == "__main__":
    print(get_json("http://127.0.0.1:8765/flaky"))
```


La función get_json recibe la dirección de una dependencia conocida y una configuración de intentos y tiempos de espera. La función urlopen ejecuta el GET; leemos como máximo 64 KiB más un byte para detectar respuestas que superen el tamaño aceptado. El contexto with cierra la respuesta al terminar, incluso si el procesamiento lanza una excepción.

HTTPError hereda de URLError, por lo que debe capturarse primero. En esa rama examinamos el código de estado y la cabecera antes de cerrar la respuesta de error. Solo continuamos cuando el estado está en nuestra lista y queda al menos un intento. Los errores de red se limitan a determinadas excepciones de conexión o timeout; no se vuelve a intentar cualquier URLError ni cualquier error de JSON.

La cabecera Retry-After se convierte a segundos usando la fecha UTC actual cuando corresponde. Una cabecera inválida se trata como ausente. Si es válida pero excede el presupuesto de espera configurado, el cliente abandona la operación. No se modifica el tiempo pedido por el servidor para forzar un nuevo intento prematuro.

Declaramos sleep y jitter como argumentos opcionales para poder probar las decisiones sin esperar realmente. En ejecución normal son time.sleep y random.uniform. En las pruebas usaremos una lista que registra los retardos y un generador determinista que selecciona el extremo superior de cada ventana.

## 5. Crea un servidor que falle de manera controlada

Guarda este segundo archivo como demo_server.py. El servidor contará solicitudes por ruta y devolverá respuestas distintas según cuántas haya recibido.


```python
import json
from http.server import BaseHTTPRequestHandler, HTTPServer

class DemoHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        counts = self.server.counts
        counts[self.path] = counts.get(self.path, 0) + 1
        n = counts[self.path]
        extra = {}
        if self.path == "/flaky":
            status = 503 if n <= 2 else 200
        elif self.path == "/limited":
            status = 429 if n == 1 else 200
            if status == 429:
                extra["Retry-After"] = "1"
        elif self.path == "/long-wait":
            status = 503
            extra["Retry-After"] = "60"
        elif self.path == "/down":
            status = 503
        elif self.path == "/broken-json":
            status = 200
        else:
            status = 404
        body = (b"not-json" if self.path == "/broken-json"
                else json.dumps({"status": status, "attempt": n}).encode())
        self.send_response(status)
        for header, value in extra.items():
            self.send_header(header, value)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

def create_server(port=8765):
    server = HTTPServer(("127.0.0.1", port), DemoHandler)
    server.counts = {}
    return server

if __name__ == "__main__":
    with create_server() as httpd:
        print("Listening on 127.0.0.1:8765")
        httpd.serve_forever()
```


La ruta flaky devuelve dos respuestas 503 antes de tener éxito. limited devuelve 429 en la primera llamada junto con Retry-After. long-wait pide un intervalo superior al que podemos aceptar; down nunca se recupera; broken-json devuelve una respuesta exitosa cuyo cuerpo no puede convertirse a JSON. Cualquier otra ruta devuelve 404.

Está pensado únicamente para un laboratorio local; HTTPServer no es un servidor de producción. Los contadores son un estado deliberadamente efímero que vuelve a cero cuando reinicias el proceso. No expongas esta aplicación en una interfaz pública.

## 6. Ejecuta el proyecto

Abre dos terminales en el directorio del proyecto. En la primera inicia el servidor:

```bash
python demo_server.py
```

En la segunda ejecuta el cliente:

```bash
python retry.py
```

La primera vez que consultas flaky verás en la terminal del servidor dos registros HTTP 503 y después uno HTTP 200. En la terminal del cliente aparecerá:

```text
{'status': 200, 'attempt': 3}
```

El tiempo exacto que tarda es variable porque el jitter es aleatorio. Si vuelves a ejecutar el cliente sin reiniciar el servidor, el contador ya habrá avanzado y la siguiente respuesta exitosa llegará en un solo intento del cliente; el campo attempt de la respuesta representa el contador del servidor, no el número de reintentos del cliente.

Detén el servidor manual con Ctrl+C antes de iniciar las pruebas si quieres liberar el puerto 8765.

## 7. Pruebas automatizadas

La comprobación manual confirma una ruta de éxito. Aún faltan escenarios límite: que falle permanentemente, que el servidor pida una espera larga y que una respuesta no recuperable no cause tráfico adicional.

Crea test_retry.py:


```python
import json
import threading
import unittest
from urllib.error import HTTPError
from demo_server import create_server
from retry import get_json, retry_after_seconds

class RetryTests(unittest.TestCase):
    def setUp(self):
        self.server = create_server(0)
        self.thread = threading.Thread(target=self.server.serve_forever,
                                       daemon=True)
        self.thread.start()
        self.base = f"http://127.0.0.1:{self.server.server_port}"
        self.delays = []

    def tearDown(self):
        self.server.shutdown()
        self.thread.join()
        self.server.server_close()

    def request(self, path, **kwargs):
        return get_json(self.base + path, sleep=self.delays.append,
                        jitter=lambda low, high: high, **kwargs)

    def test_recovers_after_two_failures(self):
        self.assertEqual(self.request("/flaky")["attempt"], 3)
        self.assertEqual(self.delays, [0.25, 0.5])

    def test_respects_retry_after(self):
        self.assertEqual(self.request("/limited")["attempt"], 2)
        self.assertEqual(self.delays, [1])

    def test_gives_up(self):
        with self.assertRaises(HTTPError) as error:
            self.request("/down", attempts=3)
        self.assertEqual(error.exception.code, 503)
        self.assertEqual(self.server.counts["/down"], 3)
        self.assertEqual(len(self.delays), 2)

    def test_no_retry_for_404_or_invalid_json(self):
        with self.assertRaises(HTTPError):
            self.request("/missing")
        with self.assertRaises(json.JSONDecodeError):
            self.request("/broken-json")
        self.assertEqual(self.delays, [])
        self.assertEqual(self.server.counts["/missing"], 1)
        self.assertEqual(self.server.counts["/broken-json"], 1)

    def test_does_not_ignore_long_retry_after(self):
        with self.assertRaises(HTTPError):
            self.request("/long-wait")
        self.assertEqual(self.delays, [])
        self.assertEqual(self.server.counts["/long-wait"], 1)

    def test_header_parser(self):
        self.assertEqual(retry_after_seconds("2"), 2)
        self.assertEqual(retry_after_seconds("invalid"), None)
        self.assertEqual(retry_after_seconds("Wed, 01 Jan 2020 00:00:00 GMT"), 0)

if __name__ == "__main__":
    unittest.main()
```


Ejecuta:

```bash
python -m unittest -v test_retry.py
```

Deberás obtener seis pruebas exitosas y varios registros HTTP del servidor. Cada caso utiliza un servidor nuevo en un puerto local asignado automáticamente, con contadores independientes. El método tearDown lo apaga y espera al hilo para evitar fugas de recursos. Las pruebas verifican tanto las respuestas como la cantidad de solicitudes y las esperas calculadas.

No se usa time.sleep de verdad durante las pruebas: sleep es una función que agrega números a self.delays. Esto reduce la dependencia de los tiempos de una computadora específica y permite comprobar un backoff exacto de 0.25 y 0.5 segundos. El parser también se prueba con una fecha fija del pasado; esperamos cero segundos para esa indicación.

Estas seis pruebas comprueban las rutas HTTP y la interpretación de la cabecera. No simulan todos los fallos del sistema operativo, la resolución DNS ni las condiciones TLS; esos casos requieren pruebas de integración adicionales.

## 8. Lleva la idea a aplicaciones reales

Un timeout de dos segundos en urlopen no equivale a un límite estricto de dos segundos para toda la operación. Puede aplicarse a operaciones bloqueantes individuales, y si hay varias lecturas lentas o redirecciones, la duración total puede ser mayor. Combina los límites de intento con un presupuesto end-to-end de tiempo y mecanismos de cancelación si tu SLA lo exige. No prometas una latencia máxima basándote solo en multiplicar intentos por timeout.

En una API que consulta otra API, cuatro intentos significan potencialmente cuatro solicitudes por operación. Si varias capas reintentan por separado, esa amplificación se multiplica. Coordina dónde reside la responsabilidad del reintento, mide el tráfico adicional y establece límites globales. Las colas de trabajo pueden esperar mucho más que una solicitud interactiva; adapta las políticas al contexto.

Cuando una dependencia falla sistemáticamente, puede resultar mejor abrir temporalmente un circuit breaker, es decir, dejar de llamar al servicio durante un intervalo en lugar de insistir. Ese mecanismo requiere estado y reglas de recuperación, por lo que no forma parte de este cliente didáctico. Registra cada intento, motivo, duración y resultado, evitando persistir tokens o datos personales. Puedes utilizar la [herramienta de análisis de logs JSON con Python](/blog/analizar-logs-json-python) para estudiar patrones en los registros.

Por seguridad, el ejemplo presupone que la URL viene de configuración de confianza. No utilices directamente direcciones proporcionadas por usuarios en un backend: existe riesgo de SSRF, acceso a servicios internos y redirecciones inesperadas. En producción valida destinos y redirecciones, limita el tráfico saliente y conserva las verificaciones TLS por defecto. También considera límites de concurrencia y memoria, no solo el tamaño individual de respuesta.

## 9. Problemas típicos

- Si aparece Address already in use, el puerto 8765 está ocupado: cierra el servidor anterior o cambia el puerto en ambos scripts.
- Si obtienes Connection refused, comprueba que el servidor esté escuchando antes de ejecutar retry.py.
- Si la primera llamada devuelve 200, revisa si reiniciaste el servidor y si otra solicitud consumió las respuestas iniciales.
- Si llegas a un 503 final, se agotó la política o el servidor solicitó una espera superior al máximo; no conviertas ese error en un bucle infinito.
- Si trabajas detrás de un proxy, comprueba que las solicitudes a 127.0.0.1 estén exentas del proxy.

## Conclusión

Diseñar reintentos significa aceptar que la red puede fallar sin perder el control del sistema. La política debe distinguir condiciones recuperables, establecer un límite, espaciar solicitudes y respetar la información que devuelve el servidor. Un cliente pequeño pero medible es preferible a un bucle infinito de intentos.

El resultado es un cliente funcional, un servidor reproducible y pruebas que demuestran el comportamiento. La siguiente vez que una integración de tu SaaS tenga errores intermitentes, podrás decidir si reintentar es correcto en vez de aplicarlo por costumbre.

## Referencias oficiales

- [RFC 9110: métodos idempotentes y Retry-After](https://www.rfc-editor.org/rfc/rfc9110.html)
- [Python: urllib.request](https://docs.python.org/3/library/urllib.request.html)
- [Python: http.server](https://docs.python.org/3/library/http.server.html)
