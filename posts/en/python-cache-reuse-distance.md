---
title: "Estimate LRU Cache Hit Rates with Reuse Distance in Python"
category: "Programming"
date: "2026-12-24"
excerpt: "Calculate an LRU hit-rate curve across cache capacities from one request trace, using Python and reproducible tests."
published: true
sourceSlug: "cache-python-distancia-reutilizacion"
tags: ["Python", "Backend", "Tutorial"]
---

How much cache capacity do you need? Increasing it without studying the workload can consume memory without reducing origin requests. In the [trace replay tutorial](/en/python-cache-trace-replay), we compared policies. Here we focus on LRU and estimate how its hit rate changes with capacity.

## Model and prerequisites

Use Python 3.11 or later. Create reuse.py and test_reuse.py in an empty directory. No external packages are needed. Assume hashable keys, capacity measured in entries, an initially empty cache and admission on every miss. There is no expiration or invalidation.

Reuse distance counts distinct keys accessed since a key's previous occurrence. If the key has never appeared, its distance is undefined. In ABACBA, the second A has distance one because only B appeared between the two A accesses. The final A has distance two because C and B appeared.

An LRU cache of capacity C retains the C most recently accessed distinct keys. A repeated request therefore hits exactly when its distance is smaller than C. First accesses always miss. This property lets us calculate several capacities without maintaining an independent cache for each one.

## Implementation

Save this code as reuse.py.

```python
from collections import OrderedDict, Counter

def distances(trace):
    recent = OrderedDict()
    for key in trace:
        if key not in recent:
            yield None
        else:
            yield list(reversed(recent)).index(key)
        recent[key] = None
        recent.move_to_end(key)

def curve(trace, capacities):
    sizes = tuple(capacities)
    if any(type(c) is not int or c < 0 for c in sizes):
        raise ValueError("invalid capacity")
    counts = Counter(distances(trace))
    total = sum(counts.values())
    return {c: (sum(n for d, n in counts.items()
                    if d is not None and d < c), total)
            for c in sizes}
```

OrderedDict maintains keys from least to most recent. Before moving a key to the end, we count its position from the recent end. The generator yields None for a new key. Counter groups distances; for each capacity we sum frequencies of distances that fit. We return hits and total requests rather than a percentage so an empty trace does not cause division by zero.

## Run the example

Open a terminal in the directory and run:

```sh
python -c "from reuse import curve; print(curve('ABACBA', [0,1,2,3]))"
```

The expected result is `{0: (0, 6), 1: (0, 6), 2: (1, 6), 3: (3, 6)}`. Capacity two yields one hit out of six; capacity three yields three. The three first occurrences of distinct keys are compulsory misses regardless of capacity. Increasing capacity from three to four adds no benefit for this sample.

## Reproducible tests

Save test_reuse.py:

```python
import unittest
from reuse import distances, curve

class ReuseTests(unittest.TestCase):
    def test_distances(self):
        self.assertEqual(list(distances("ABACBA")),
                         [None, None, 1, None, 2, 2])
    def test_curve(self):
        self.assertEqual(curve("ABACBA", [0, 1, 2, 3]),
                         {0:(0,6), 1:(0,6), 2:(1,6), 3:(3,6)})
    def test_empty(self):
        self.assertEqual(curve([], [2]), {2:(0,0)})
    def test_repeat(self):
        self.assertEqual(curve(iter("AAA"), [1]), {1:(2,3)})
    def test_invalid(self):
        with self.assertRaises(ValueError):
            curve("A", [-1])

if __name__ == "__main__":
    unittest.main()
```

Run python -m unittest -v. These tests cover distances, capacities, empty input, one-shot iterators and invalid parameters. If Python cannot find the module, check the working directory and filenames.

## Performance and security

This teaching implementation retains every distinct observed key, even when we only want to evaluate small capacities. For U distinct keys, memory is O(U), plus the histogram; computing a distance takes O(U) in the worst case. It is not suitable for enormous traces. An order-statistics data structure can reduce the per-access cost but introduces complexity. Alternatively, directly simulate a small set of bounded capacities.

Do not export real keys containing customer identifiers, tokens or personal information. Use synthetic traces or authorized pseudonymized identifiers that preserve equality and ordering. Bound input size and do not accept arbitrary capacity lists from public API clients without validation.

## Interpretation and limitations

A hit-rate curve does not measure latency. A miss may cost a cheap query or a multi-second operation. It also does not represent memory consumption for differently sized values. Complement it with a [byte budget](/en/python-cache-byte-budget) and origin measurements. With TTL, concurrency or selective admission, the mathematical equivalence may no longer describe the real system.

Use several representative time windows, preserve ordering and distinguish cold start from steady state. Pick a candidate capacity where marginal benefits diminish, then validate it against real metrics before deployment. The curve is a decision aid, not a performance guarantee.

## References

- [Python: OrderedDict and Counter](https://docs.python.org/3/library/collections.html)
- [Python: unittest](https://docs.python.org/3/library/unittest.html)
