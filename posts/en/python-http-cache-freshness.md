---
title: "Calculate HTTP Cache Freshness in Python with Age and max-age"
category: "Programming"
date: "2026-12-27"
excerpt: "Calculate HTTP response age and decide when to reuse or revalidate a cached body using a monotonic clock and reproducible tests."
published: true
sourceSlug: "cache-http-frescura-python"
tags: ["Python", "Backend", "HTTP", "Tutorial"]
---

A cache that contacts the origin on every read can save bytes, but it cannot eliminate network round trips. In the [ETag tutorial](/en/python-http-cache-etag), we retained a representation and asked whether it was still current. Now we will decide when we can avoid asking altogether.

## Goal and environment

We will build a small freshness model for a public catalog with a single representation variant and an explicit storage policy. You need Python 3.11 or later. Create two files, freshness.py and test_freshness.py, in an empty directory. No external packages or network access are required to run the tests.

The goal is not to replace an HTTP library. It is to separate the timing decision from transport so you can test the exact expiration boundary without putting the process to sleep.

## Age versus residence time

Suppose the origin allows a catalog to be reused for ten seconds. An intermediary delivers it with an Age of three seconds, and the request takes two seconds. Starting a fresh ten-second TTL on receipt would incorrectly extend its lifetime. Our model accounts for transit time and the reported age.

RFC 9111 distinguishes apparent age derived from Date, corrected age and the time a response spends in storage. We accept apparent age already calculated by the HTTP adapter as a nonnegative number. For a valid Date, compare the wall-clock receipt time with Date and clamp negative differences to zero. The rest of the calculation uses a monotonic clock. Do not mix Unix timestamps with monotonic values.

## Implementation

Save freshness.py:

```python
from dataclasses import dataclass
from time import monotonic

@dataclass(frozen=True)
class Entry:
    body: bytes
    age_at_receipt: float
    received: float
    max_age: int

    def age(self, now):
        return self.age_at_receipt + max(0, now - self.received)

    def fresh(self, now):
        return self.age(now) < self.max_age

def store(body, *, max_age, age, request_start, response_end,
          date_age=0, no_store=False, no_cache=False):
    if no_store:
        return None
    if min(max_age, age, date_age) < 0 or response_end < request_start:
        raise ValueError("Invalid timing or age")
    corrected = max(date_age, age + response_end - request_start)
    return Entry(body, corrected, response_end,
                 0 if no_cache else max_age)

def read(entry, clock=monotonic):
    if entry is None or not entry.fresh(clock()):
        return None
    return entry.body
```

Entry is immutable: its body and timing metadata belong to the same representation. The store function accepts numbers already validated by the adapter rather than arbitrary headers. It calculates initial age as the maximum of apparent age and reported age plus request duration. The age method then adds time elapsed since receipt.

The comparison is strict: once age reaches max-age, the entry is no longer fresh. The read function returns None when reuse without validation is not possible. Do not use a truthiness check on the result, because an empty body is valid. The caller must distinguish None from empty bytes.

The no-store directive prevents retaining the response; no-cache permits retention but requires validation before reuse. This model represents no-cache with a zero freshness lifetime. If you retain an old response and receive a new one marked no-store, replace your state with the returned None rather than accidentally retaining the previous response as if it were the new one.

## Example execution

With the example parameters, initial age is five seconds. The response arrives at monotonic time 102. At 106.9 its age is 9.9 and it can still be reused. At 107 its age is ten and the origin must be consulted.

| Time | Age | Decision |
| --- | --- | --- |
| 102 | 5 | Reuse |
| 106 | 9 | Reuse |
| 107 | 10 | Validate |

These values are a synthetic scenario, not measured latency. If apparent age were eight seconds, it would take precedence over five and leave only two seconds of freshness.

## Reproducible tests

Save test_freshness.py:

```python
import unittest
from freshness import store, read

class FreshnessTests(unittest.TestCase):
    def make(self, **overrides):
        args = dict(max_age=10, age=3, request_start=100,
                    response_end=102)
        args.update(overrides)
        return store(b"catalog", **args)

    def test_boundary(self):
        entry = self.make()
        self.assertEqual(read(entry, lambda: 106.9), b"catalog")
        self.assertIsNone(read(entry, lambda: 107))

    def test_date_age(self):
        self.assertEqual(self.make(date_age=8).age(103), 9)

    def test_no_store(self):
        self.assertIsNone(self.make(no_store=True))

    def test_no_cache(self):
        self.assertIsNone(read(self.make(no_cache=True), lambda: 102))

    def test_invalid(self):
        with self.assertRaises(ValueError):
            self.make(age=-1)

    def test_empty_body(self):
        entry = store(b"", max_age=10, age=0,
                      request_start=0, response_end=1)
        self.assertEqual(read(entry, lambda: 2), b"")

if __name__ == "__main__":
    unittest.main()
```

Run:

```sh
python -m unittest -v
```

The expected result is six passing tests. We inject a clock to test boundaries without waiting for real seconds to pass. The empty-body test catches a common confusion between missing data and zero-length data.

## Integration and errors

In a real client, capture monotonic immediately before starting the request and when receiving the response. Capture wall-clock time as well to interpret Date. If an explicit freshness policy is missing, this example recommends validation rather than inventing a TTL. It does not implement heuristic freshness. When the server returns 304, use an HTTP implementation that updates stored representation metadata according to the protocol; do not blindly restart the previous TTL.

The adapter must reject malformed, infinite or nonnumeric values and resolve duplicate directives conservatively. This core assumes finite, valid inputs. It does not accept raw headers. It also does not implement s-maxage, Vary, partial requests, client directives or authorization rules.

## Security and performance

Do not share entries between authenticated users. A cache key must distinguish relevant variants and respect origin restrictions. For personal data, consider whether storage is necessary at all. Bound body sizes and counts, because freshness is not a memory budget.

The timing decision takes constant time per read. However, a cache containing millions of entries can consume memory even if all entries have expired: you need a separate eviction policy. Measure fresh hits, validations, full responses and latency separately. An improvement in hit rate does not guarantee an equivalent reduction in overall cost.

## Conclusion

ETag answers whether a representation changed; freshness determines when you can avoid asking that question. Keeping the concepts separate helps design a more efficient client without arbitrarily extending data lifetimes.

## References

- [RFC 9111, calculating age](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.2.3)
- [RFC 9111, response directives](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.2.2)
- [Python, time.monotonic](https://docs.python.org/3/library/time.html#time.monotonic)
