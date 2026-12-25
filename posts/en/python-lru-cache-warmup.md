---
title: "Warm an LRU Cache in Python Without Overloading the Origin"
category: "Programming"
date: "2026-12-25"
excerpt: "Compare a cold start with a bounded preload of keys and measure its impact on request misses and total origin calls."
published: true
sourceSlug: "precalentar-cache-lru-python"
tags: ["Python", "Backend", "Tutorial"]
---

After restarting a service, an empty cache can trigger a surge of origin requests. Preloading popular keys before accepting traffic seems like an obvious solution. However, every preload also costs work. If access patterns change, we might consume capacity without helping a single request.

In the [reuse distance tutorial](/en/python-cache-reuse-distance), we estimated the effect of LRU capacity. This time we will keep capacity fixed and compare two startup strategies: an empty cache and a budgeted preload.

## Design a fair experiment

Use Python 3.11 or later with no external dependencies. Create warmup.py and test_warmup.py. First we need a historical trace of keys in chronological order. We use it to select candidates. Then we evaluate both strategies on a separate, later trace. Selecting keys by looking at future requests would introduce information that we would not have in production.

Assume equal-sized entries, one successful origin load per miss or preload, no expiration and no concurrency. The budget specifies how many proactive loads we allow, not how many requests per second. The result tracks preloads, hits and misses on actual requests separately.

## Implementation

Save this code as warmup.py:

```python
# warmup.py
from collections import Counter, OrderedDict
from dataclasses import dataclass

@dataclass(frozen=True)
class Result:
    preloads: int
    hits: int
    misses: int

    @property
    def origin_calls(self):
        return self.preloads + self.misses

def replay(history, requests, capacity, budget):
    if capacity < 0 or budget < 0:
        raise ValueError("capacity and budget must be nonnegative")
    limit = min(capacity, budget)
    keys = [key for key, _ in Counter(history).most_common(limit)] if limit else []
    # Oldest to newest: the most frequent candidate starts as MRU.
    resident = OrderedDict.fromkeys(reversed(keys))
    hits = misses = 0
    for key in requests:
        if key in resident:
            hits += 1
            resident.move_to_end(key)
        else:
            misses += 1
            if capacity:
                resident[key] = None
                if len(resident) > capacity:
                    resident.popitem(last=False)
    return Result(len(keys), hits, misses)
```

The counter groups historical occurrences; we select the most frequent keys up to the smaller of the budget and capacity. Ties preserve the order of first occurrence. The ordered dictionary represents the cache from least to most recent. We insert the candidates in reverse order so the most popular one starts as the most recent. Then we apply standard LRU: move hits to the end and evict the oldest entry when capacity is exceeded.

Total origin calls include preloads and all subsequent misses. This prevents us from confusing moving work off the request path with eliminating it.

## Check two scenarios

| Later trace | Strategy | Preloads | Hits | Misses | Origin calls |
| --- | --- | ---: | ---: | ---: | ---: |
| ABAB | Cold | 0 | 2 | 2 | 2 |
| ABAB | Preload | 2 | 4 | 0 | 2 |
| XYXY | Cold | 0 | 2 | 2 | 2 |
| XYXY | Preload | 2 | 2 | 2 | 4 |

In all four cases we use the history AAABB and capacity two. The cold strategy has a budget of zero; the other has two. In the first scenario we avoid two misses while serving requests, but do not reduce total origin calls. In the second, the change in keys makes the preload useless and doubles total origin calls in this example.

## Reproducible tests

Save test_warmup.py:

```python
# test_warmup.py
import unittest
from warmup import replay, Result

class TestWarmup(unittest.TestCase):
    def test_stable(self):
        self.assertEqual(replay("AAABB", "ABAB", 2, 0), Result(0,2,2))
        self.assertEqual(replay("AAABB", "ABAB", 2, 2), Result(2,4,0))
        self.assertEqual(replay("AAABB", "ABAB", 2, 2).origin_calls, 2)

    def test_shift(self):
        self.assertEqual(replay("AAABB", "XYXY", 2, 2), Result(2,2,2))
        self.assertEqual(replay("AAABB", "XYXY", 2, 2).origin_calls, 4)

    def test_tie(self):
        self.assertEqual(replay("BA", "B", 2, 1), Result(1,1,0))

    def test_capacity_caps_budget(self):
        self.assertEqual(replay("BA", "B", 1, 20), Result(1,1,0))
        self.assertEqual(replay("BA", "B", 0, 20), Result(0,0,1))

    def test_empty(self):
        self.assertEqual(replay("", "", 2, 2), Result(0,0,0))

    def test_invalid(self):
        for capacity, budget in [(-1,1),(1,-1)]:
            with self.assertRaises(ValueError):
                replay("", "", capacity, budget)
```

Run these commands from the same directory:

```sh
python -m unittest -v
python -c "from warmup import replay; print(replay('AAABB','ABAB',2,2))"
```

Six tests should pass. The second command prints `Result(preloads=2, hits=4, misses=0)`. Changing the budget to zero produces two hits and two misses.

## Take the experiment to production

This example simulates loads; it does not execute real origin requests or measure latency. The counter consumes memory proportional to the distinct keys in the history. Limit the historical window and input size. Do not store credentials or personal data in traces; separate authorization scopes and use synthetic or pseudonymized identifiers when appropriate.

For a real application, I would start with a small candidate list, loaded in the background with bounded concurrency and request rate. A budget of one hundred keys does not prevent sending one hundred requests at once. Stop or reduce preloading when errors, timeouts or origin saturation appear; prioritize live traffic. If multiple replicas start together, coordinate their limits so they do not all duplicate the same work.

Compare equivalent later windows, measuring early-request latency, foreground misses, total calls and origin errors. If values have different sizes, also enforce a [byte budget](/en/python-cache-byte-budget). In shared environments, respect [tenant quotas](/en/python-cache-tenant-quotas).

The decision is not whether a warm cache has more hits in the abstract, but whether paying the additional or earlier cost is justified by a measurable improvement.

## References

- [Python: Counter and OrderedDict](https://docs.python.org/3/library/collections.html)
- [Python: unittest](https://docs.python.org/3/library/unittest.html)
