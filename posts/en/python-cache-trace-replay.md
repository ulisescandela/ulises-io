---
title: "Replay Request Traces to Compare Python Cache Policies"
category: "Programming"
date: "2026-12-23"
excerpt: "Replay the same request sequence with LRU and two-hit admission. Separate warm-up, cache hits, and modeled origin work with reproducible tests."
published: true
sourceSlug: "comparar-cache-python-trazas"
tags: ["Python", "Backend", "Tutorial"]
---

A policy can win on one chart and lose on another. In an application with bursts of one-off queries, admitting every response can displace heavily reused data. But if most requests are repeated immediately, delaying admission causes extra cold-start misses. How can you distinguish these cases without deploying two versions of your service?

We'll replay a trace, an ordered sequence of keys, against two independent policies. We'll compare ordinary LRU with [two-hit cache admission](/en/python-two-hit-cache-admission). The goal is to measure cache decisions under equivalent conditions, not to invent response times.

## Define the experiment

Both caches have room for two values and start empty. The second also remembers up to eight recent misses. A miss with a marker admits the key; the first miss leaves only a marker. Both policies evict the least recently used stored value if they exceed capacity.

In the case study, the first four requests form a warm-up period. They change the cache state but don't count toward the metrics. Then we replay the same remaining requests in the same order. A load costs a nonnegative integer assigned to the key; the default is one unit. We don't sleep or simulate HTTP calls.

## Implementation

Save the first block as `replay.py`. Python 3.11 or later is enough, with no extra packages. The class returns whether an access is a hit and stores only metadata because we're not measuring payloads. Each run gets a new policy instance. The trace is materialized once so even a one-shot iterator can be replayed twice; use bounded samples for large traces.

```python
from collections import OrderedDict
from dataclasses import dataclass

class Policy:
    def __init__(self, capacity, history=8, *, two_hit=False):
        if type(capacity) is not int or capacity < 1:
            raise ValueError("capacity must be a positive integer")
        if type(history) is not int or history < 1:
            raise ValueError("history must be a positive integer")
        self.capacity = capacity
        self.history = history
        self.two_hit = two_hit
        self.live = OrderedDict()
        self.seen = OrderedDict()

    def touch(self, key):
        if key in self.live:
            self.live.move_to_end(key)
            return True
        if self.two_hit:
            if key not in self.seen:
                self.seen[key] = None
                if len(self.seen) > self.history:
                    self.seen.popitem(last=False)
                return False
            del self.seen[key]
        self.live[key] = None
        if len(self.live) > self.capacity:
            self.live.popitem(last=False)
        return False

@dataclass(frozen=True)
class Result:
    hits: int
    misses: int
    origin_work: int

def replay(trace, *, capacity, history=8, warmup=0, costs=None):
    trace = tuple(trace)
    if type(warmup) is not int or not 0 <= warmup <= len(trace):
        raise ValueError("invalid warmup")
    costs = {} if costs is None else costs
    if any(type(v) is not int or v < 0 for v in costs.values()):
        raise ValueError("costs must be nonnegative integers")
    results = {}
    for label, two_hit in (("lru", False), ("two_hit", True)):
        policy = Policy(capacity, history, two_hit=two_hit)
        hits = misses = work = 0
        for i, key in enumerate(trace):
            hit = policy.touch(key)
            if i < warmup:
                continue
            if hit:
                hits += 1
            else:
                misses += 1
                work += costs.get(key, 1)
        results[label] = Result(hits, misses, work)
    return results
```

## Three workloads that tell different stories

Save the next block as `test_replay.py`. Run `python -m unittest -v`.

```python
import unittest
from replay import Policy, Result, replay

class ReplayTests(unittest.TestCase):
    def test_scan_after_warmup(self):
        self.assertEqual(
            replay("ABABXYZAB", capacity=2, warmup=4,
                   costs={"A": 10, "B": 10}),
            {"lru": Result(0, 5, 23), "two_hit": Result(2, 3, 3)}
        )

    def test_cold_start(self):
        self.assertEqual(
            replay("ABAB", capacity=2),
            {"lru": Result(2, 2, 2), "two_hit": Result(0, 4, 4)}
        )

    def test_steady_state(self):
        expected = Result(2, 0, 0)
        self.assertEqual(replay("ABABAB", capacity=2, warmup=4),
                         {"lru": expected, "two_hit": expected})

    def test_empty_trace(self):
        expected = Result(0, 0, 0)
        self.assertEqual(replay([], capacity=2),
                         {"lru": expected, "two_hit": expected})

    def test_bounds(self):
        p = Policy(2, 1, two_hit=True)
        for key in "AABBCCDDE":
            p.touch(key)
            self.assertLessEqual(len(p.live), 2)
            self.assertLessEqual(len(p.seen), 1)

    def test_invalid_inputs(self):
        for args in ({"capacity": 0}, {"capacity": 2, "warmup": 4},
                     {"capacity": 2, "history": 0},
                     {"capacity": 2, "costs": {"A": -1}}):
            with self.subTest(args=args), self.assertRaises(ValueError):
                replay("AB", **args)
```

With `ABABXYZAB`, the first four requests leave A and B in both caches. The measured segment contains five requests. LRU gets zero hits and five loads; two-hit admission gets two hits and three loads. If A and B each cost ten units and other keys cost one, origin work is 23 versus 3.

Now try `ABAB` without warm-up. LRU gets two hits; two-hit admission gets none. Finally, `ABABAB` with four warm-up requests gives both policies two hits and no measured loads. This is why cold-start and steady-state results deserve separate reporting.

## Apply the experiment to your service

Preserve request order and use synthetic identifiers or an authorized, anonymized dataset. Do not copy production cache keys or personal data into a repository. These metrics assume successful loads, without TTL, failures, concurrency, or changing costs. If capacity is shared across customers, also study [per-tenant quotas](/en/python-cache-tenant-quotas) and break down results per tenant.

The value capacity is identical, but memory consumption isn't: admission markers require extra metadata. Measure real memory, latency and origin cost with appropriate instrumentation before choosing which policy to deploy. The work units in this example are assumptions, not measured milliseconds.

Reference: [Python OrderedDict documentation](https://docs.python.org/3/library/collections.html#ordereddict-objects).
