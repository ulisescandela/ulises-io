---
title: "HTTP Retries in Python: Exponential Backoff, Jitter and Retry-After"
category: "Programming"
date: "2026-12-02"
excerpt: "Build a Python HTTP client with bounded retries, exponential backoff, jitter and Retry-After, including a local server and automated tests."
published: true
tags: ["Python", "Backend", "Architecture", "Tutorial"]
sourceSlug: "reintentos-http-python-backoff-jitter"
---

An external dependency can respond with a 503 even when your own application is working perfectly. It can temporarily reject requests because of excessive traffic or unexpectedly close a connection. If your program gives up after the first failure, it turns a brief incident into a user-visible error. But indiscriminate retries can make an outage worse.

In this guide, we'll build a Python HTTP client that retries GET requests under specific conditions. We'll use only the standard library, a local test server and six automated tests. You'll learn how to distinguish transient from permanent failures, calculate exponential backoff with jitter and respect Retry-After without blocking indefinitely. No cloud account, commercial API or credentials are required.

This exercise complements the [REST API idempotency tutorial](/en/idempotent-rest-api-nodejs-sqlite): that article protects the server from repeated operations; here we decide when and how a client should repeat them.

## 1. A retry is not a universal remedy

An HTTP response represents a specific outcome, while a network exception may mean no response was received at all. Before writing a loop, define which failures allow an operation to recover. Our client applies a conservative policy for GET.

| Outcome | Retry? | Reason |
| --- | --- | --- |
| 200 with valid JSON | No | The operation succeeded |
| 404 | No | An immediate retry won't create the resource |
| 401 or 403 | No | Credentials or permissions need attention |
| 429 | Yes, bounded | The server indicates excessive requests |
| 502, 503, 504 | Yes, bounded | Potentially temporary infrastructure failure |
| Timeout or connection reset | Yes, bounded | May disappear on a subsequent attempt |
| Invalid JSON | No | The data contract has been violated |
| TLS certificate error | No | A trust failure should not be hidden |

This selection isn't a universal rule. A service might document other retryable status codes. The point is to design an explicit policy rather than wrapping every function in a generic except clause that hides programming errors.

GET is safe and idempotent according to its intended HTTP semantics. If a server improperly implements business side effects in GET, that guarantee cannot be assumed. A POST that creates an order or charges a payment should not be automatically retried unless an appropriate idempotency contract exists. A timeout doesn't prove the server failed before applying a change.

## 2. Backoff, jitter and Retry-After

If ten thousand clients retry simultaneously, the second traffic spike can be worse than the original. Exponential backoff increases the wait window after each failure: starting from 250 milliseconds, the first windows are 250, 500 and 1000 milliseconds. We cap each calculated wait at four seconds.

Jitter introduces randomness. This example chooses a uniformly random delay between zero and the size of the window. Two clients that fail together don't necessarily reconnect at the same instant.

| Failed attempt | Wait window | Example jitter |
| --- | ---: | ---: |
| 1 | 250 ms | 120 ms |
| 2 | 500 ms | 315 ms |
| 3 | 1000 ms | 870 ms |
| 4 | No retry | Propagate the error |

Don't confuse attempts with retries: four total attempts allow at most three waits. The final exception must reach the caller so it can report failure, enqueue later work or use an alternative.

Retry-After is a header indicating how long to wait before trying again; it can contain whole seconds or an HTTP date. If a server asks us to wait at least one second, we must not retry sooner just because jitter chose 0.2 seconds. If it asks for 60 seconds and our cap is four, we return the error rather than violate its instruction. A queue-based system could schedule the work for later.

## 3. Set up the project

You need Python 3.10 or later. In a terminal:

```bash
python --version
mkdir http-retries
cd http-retries
```

Use python3 if that's the executable name on your system. There are three files:

```text
http-retries/
  retry.py
  demo_server.py
  test_retry.py
```

There is nothing to install with pip. The server listens exclusively on 127.0.0.1, your machine's loopback interface. The simulated responses do not travel over the internet.

## 4. Implement the HTTP client

Save this code as retry.py:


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


The get_json function accepts the address of a known dependency and a configuration for attempts and timeouts. The urlopen function performs a GET; we read at most 64 KiB plus one byte to detect responses exceeding the accepted size. The with block closes the response even if processing raises an exception.

HTTPError inherits from URLError, so it must be caught first. In that branch, we inspect the status code and header before closing the error response. We continue only if the status is on our list and another attempt remains. Network errors are limited to selected connection and timeout exceptions; we do not retry every URLError or JSON error.

Retry-After is converted to seconds using the current UTC time when applicable. A malformed header is treated as absent. If the header is valid but exceeds the configured wait cap, the client abandons the operation. It does not shorten a server-requested wait to force an early retry.

The sleep and jitter parameters are optional functions so that we can test decisions without actually waiting. In normal operation, they are time.sleep and random.uniform. In tests, we'll use a list that records delays and a deterministic function that selects the upper end of each window.

## 5. Create a server that fails in controlled ways

Save this second file as demo_server.py. The server counts requests per path and returns different responses based on how many it has received.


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


The flaky path returns two 503 responses before succeeding. limited returns 429 on the first call plus Retry-After. long-wait asks for a longer delay than we can accept; down never recovers; broken-json returns a successful response whose body isn't valid JSON. Any other path returns 404.

This is strictly a local lab; HTTPServer isn't a production-grade web server. Its counters are deliberately ephemeral and reset when the process restarts. Don't expose it on a public network interface.

## 6. Run the project

Open two terminals in the project directory. Start the server in the first:

```bash
python demo_server.py
```

Run the client in the second:

```bash
python retry.py
```

The first time you request flaky, the server terminal shows two HTTP 503 records followed by one HTTP 200. The client terminal displays:

```text
{'status': 200, 'attempt': 3}
```

The exact runtime varies because jitter is random. If you run the client again without restarting the server, its counter has already advanced and the next successful response arrives on the client's first attempt; the response's attempt field is the server counter, not the client's retry count.

Stop the manually started server with Ctrl+C before testing if you want to free port 8765.

## 7. Automated tests

A manual run confirms one successful recovery. We still need to exercise the boundaries: persistent failure, a server requesting a long wait, and an unrecoverable response that should not generate extra traffic.

Create test_retry.py:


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


Run:

```bash
python -m unittest -v test_retry.py
```

You should see six passing tests and several HTTP records from the server. Each test starts a fresh server on an automatically assigned local port with independent counters. tearDown shuts it down and joins the thread to avoid leaking resources. The tests check responses, request counts and calculated delays.

The tests don't actually call time.sleep: sleep is a function that appends numbers to self.delays. This makes them less dependent on machine timing and lets us check exact backoff values of 0.25 and 0.5 seconds. The parser is also tested with a fixed date in the past, for which we expect a zero-second delay.

The six tests cover the HTTP paths and header interpretation. They don't simulate every operating-system failure, DNS resolution condition or TLS error; those require additional integration tests.

## 8. Apply the idea to real applications

A two-second urlopen timeout isn't a hard two-second deadline for an entire operation. It can apply to individual blocking operations, and multiple slow reads or redirects can increase total duration. Combine attempt limits with an end-to-end time budget and cancellation mechanisms when your SLA requires them. Don't promise a maximum latency based solely on multiplying attempts by timeout.

In an API that calls another API, four attempts can mean four requests per operation. If multiple layers retry independently, that amplification multiplies. Coordinate where retry responsibility lives, measure additional traffic and enforce global limits. Background jobs can wait much longer than interactive requests, so adapt policies to context.

When a dependency consistently fails, a circuit breaker can temporarily stop calls to that service instead of repeatedly trying it. That mechanism requires state and recovery rules, so it is outside this educational client. Record each attempt, reason, duration and outcome without persisting tokens or personal data. The [Python JSON log analysis tool](/en/analyze-json-logs-python) can help identify patterns in those records.

For security, this example assumes the URL comes from trusted configuration. Don't pass arbitrary user-provided addresses straight into a backend: that risks SSRF, access to internal services and unexpected redirects. In production, validate destinations and redirects, limit network egress and keep default TLS verification enabled. Consider concurrency and overall memory limits as well as individual response sizes.

## 9. Common problems

- If you see Address already in use, port 8765 is occupied. Close the previous server or change the port in both scripts.
- If you get Connection refused, make sure the server is listening before running retry.py.
- If the first call returns 200, check whether you restarted the server and whether another request consumed its initial responses.
- If you reach a final 503, the policy was exhausted or the server requested a delay above the cap. Do not turn that error into an infinite loop.
- If you work behind a proxy, make sure requests to 127.0.0.1 bypass it.

## Conclusion

Designing retries means accepting that networks can fail without losing control of the system. A policy must distinguish recoverable conditions, impose limits, space requests apart and respect information returned by the server. A small, measurable client is preferable to an endless retry loop.

The result is a working client, a reproducible server and tests that demonstrate its behavior. The next time a SaaS integration encounters intermittent errors, you'll be able to decide whether retrying is appropriate rather than applying it reflexively.

## Official references

- [RFC 9110: idempotent methods and Retry-After](https://www.rfc-editor.org/rfc/rfc9110.html)
- [Python: urllib.request](https://docs.python.org/3/library/urllib.request.html)
- [Python: http.server](https://docs.python.org/3/library/http.server.html)
