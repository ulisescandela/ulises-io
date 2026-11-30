---
title: "How to Analyze JSON Logs with Python: Build a Diagnostic Tool from Scratch"
category: "Programming"
date: "2026-11-30"
excerpt: "Build a Python CLI that streams JSON Lines logs, validates records, computes error rates and identifies failing endpoints, with unit tests."
published: true
tags: ["Python", "Backend", "Automation", "Security", "Tutorial"]
sourceSlug: "analizar-logs-json-python"
---

When an application starts failing, the first useful question isn't always which source file contains a bug. It may be what changed, which users were affected, which routes are failing and whether we're seeing one problem or many. Structured logs make that behavior analyzable without manually reading thousands of lines.

We'll build a diagnostic tool that reads a JSON Lines file and produces a summary. This complete, dependency-free Python project is useful for learners as well as developers building APIs or running a SaaS. No real customer data or cloud infrastructure is required.

## 1. Structured logs versus free text

A message like "payment failed" may be readable to a person but tells a program little. A structured event has explicitly defined fields: timestamp, severity, route and HTTP status. We can group, filter and count without relying on regular expressions to interpret changing sentences.

JSON Lines uses one JSON object per line in this example. Unlike one large JSON array, we can parse each event independently. If one line is corrupted, the tool can count it as invalid and continue reading later events.

Keep the schema consistent. For a route containing an identifier, record a template like /tasks/:id rather than every actual ID. This prevents potentially millions of distinct groups representing the same conceptual route and reduces the risk of storing personal identifiers.

## 2. Prepare the project

Use Python 3.11 or newer, check python --version and create a log-analyzer directory. If your installation uses python3, substitute it in the commands. Save three files in the directory: analyze.py, sample.jsonl and test_analyze.py. All imported modules are part of the standard library.

First create sample.jsonl with these fictional events. The fourth line is intentionally invalid.


```json
{"time":"2026-11-30T12:00:00+00:00","level":"INFO","route":"/tasks","status":200}
{"time":"2026-11-30T12:00:01+00:00","level":"WARN","route":"/login","status":401}
{"time":"2026-11-30T12:00:02+00:00","level":"ERROR","route":"/tasks","status":503}
not json
{"time":"2026-11-30T12:00:03+00:00","level":"ERROR","route":"/tasks","status":500}
```


Timestamps include an explicit timezone. The different HTTP statuses let us distinguish server failures (5xx) from client responses such as 401. The events do not contain full URLs, passwords, tokens or request bodies.

## 3. Define metrics before implementing them

| Metric | Meaning |
|---|---|
| valid | Number of events matching the expected structure |
| invalid | Lines that violate the expected format |
| levels | Counts by log level |
| server_errors | HTTP responses from 500 to 599 |
| error_rate | Percentage of valid events with a 5xx status |
| top_failing_routes | Five routes with the most 5xx errors |

Four events are valid and two record server errors. The resulting error rate is 2 / 4 x 100 = 50%. That number describes only our fictional file, not the availability of a real application.

A WARN event with status 401 can be important for security, but it isn't a 5xx failure. Log level and HTTP status are different dimensions. A more mature tool lets us count both and ask specific questions.

## 4. Implement the analyzer

Save the complete code below as analyze.py.


```python
import argparse
import json
from collections import Counter
from datetime import datetime


def summarize(lines):
    levels = Counter()
    failed_routes = Counter()
    invalid = 0
    total = 0

    for line in lines:
        try:
            record = json.loads(line)
            if not isinstance(record, dict):
                raise ValueError("Expected object")
            timestamp = datetime.fromisoformat(record["time"])
            if timestamp.tzinfo is None:
                raise ValueError("Timezone required")
            level = record["level"]
            route = record["route"]
            status = record["status"]
            if level not in ("INFO", "WARN", "ERROR"):
                raise ValueError("Invalid level")
            if not isinstance(route, str) or not route.startswith("/"):
                raise ValueError("Invalid route")
            if type(status) is not int or not 100 <= status <= 599:
                raise ValueError("Invalid status")
        except (ValueError, TypeError, KeyError, OverflowError):
            invalid += 1
            continue

        total += 1
        levels[level] += 1
        if status >= 500:
            failed_routes[route] += 1

    failures = sum(failed_routes.values())
    return {
        "valid": total,
        "invalid": invalid,
        "levels": dict(sorted(levels.items())),
        "server_errors": failures,
        "error_rate": round(failures / total * 100, 2) if total else None,
        "top_failing_routes": [
            {"route": route, "count": count}
            for route, count in failed_routes.most_common(5)
        ],
    }


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("file")
    args = parser.parse_args()
    with open(args.file, encoding="utf-8") as file:
        report = summarize(file)
    print(json.dumps(report, indent=2, ensure_ascii=False))


if __name__ == "__main__":
    main()
```


The summarize function accepts an iterable of lines. It doesn't perform file reads itself or depend on a particular filename. That separation means the same algorithm can be reused in unit tests, an import job or a CLI.

json.loads parses each line. We verify that the result is a dictionary containing expected fields and a timestamp with timezone information. We also validate types: a Boolean is not an HTTP status, even though bool is a subclass of int in Python. Expected parsing and validation failures increment invalid rather than stopping the entire operation.

Counter stores keys and their frequencies. Incrementing levels[level] doesn't require manually initializing each new severity. most_common extracts the routes with the most failures. The error count and denominator are calculated only from events that passed validation.

The rate becomes None when valid is zero; JSON represents it as null. Zero percent would mean we observed valid requests and none returned 5xx. Null means we have no denominator. This distinction prevents missing data from looking like perfect uptime.

## 5. Run it and inspect the results

From the project directory run python analyze.py sample.jsonl. Expect valid to equal 4, invalid to equal 1, server_errors to equal 2 and error_rate to equal 50.0. The failing-routes collection should contain /tasks with two errors.

The script uses argparse to accept the filename and a with block to close the resource even when an exception occurs. The file itself is iterable, so we don't use read() to load every event into memory at once.

This approach bounds memory associated with retained lines, but it doesn't guarantee constant memory use: counters grow as distinct keys appear. Keep route cardinality bounded by recording templates. One enormously long line can also consume memory, so a public tool should enforce record-size limits and control the source of its input.

## 6. Test important cases

Create test_analyze.py with the following code.


```python
import unittest
from analyze import summarize


class SummaryTest(unittest.TestCase):
    def test_sample(self):
        with open("sample.jsonl", encoding="utf-8") as f:
            result = summarize(f)
        self.assertEqual(result["valid"], 4)
        self.assertEqual(result["invalid"], 1)
        self.assertEqual(result["error_rate"], 50.0)
        self.assertEqual(result["top_failing_routes"], [{"route": "/tasks", "count": 2}])

    def test_empty(self):
        self.assertIsNone(summarize([])["error_rate"])

    def test_wrong_types(self):
        self.assertEqual(summarize(["[]", "null", "{}"])["invalid"], 3)


if __name__ == "__main__":
    unittest.main()
```


Run python -m unittest -v from log-analyzer. All three cases should pass. The first verifies counts and error rate using known inputs. The second prevents division by zero. The third verifies that syntactically valid JSON is not necessarily a valid event.

Extend the tests with out-of-range status codes, missing timezones and empty routes. Also test that corrupt lines surrounded by valid records do not interrupt the rest of the file. The goal is to test the input contract, not merely execute the last line of code.

## 7. What to measure in a real service

Our summary doesn't distinguish time windows or latency. For a production service, define the question first: how many 5xx responses per minute, what the p95 latency was and which application version was deployed. Those questions require additional fields, consistent time windows and sufficiently representative events.

The error rate must cover the correct population. If a log file is only a partial sample, excludes certain response types or has missing events, the calculated percentage may not represent the overall rate. Report counts alongside percentages and monitor how many events are invalid.

Protect information: don't log passwords, secrets, Authorization headers, payment card data or private documents. Define retention, access controls and redaction. Never execute commands constructed from log fields. Logs can contain third-party-controlled information; they are data, not instructions.

For a local file, this script offers a straightforward way to understand the foundations. With multiple servers you'll need aggregation, suitable correlation identifiers and appropriate storage. No dashboard can compensate for instrumentation that produces unreliable data.

## Conclusion

Observability begins with event design. Using JSON, line-by-line iteration, validation and counters, we can transform data that's difficult to inspect manually into useful signals. The value of this tool isn't producing as many metrics as possible; it is answering specific questions and representing missing or invalid data honestly.

## References

- [Python json module](https://docs.python.org/3/library/json.html)
- [Python collections and Counter](https://docs.python.org/3/library/collections.html)
- [Python datetime](https://docs.python.org/3/library/datetime.html)
- [Python unittest](https://docs.python.org/3/library/unittest.html)
