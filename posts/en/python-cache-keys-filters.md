---
title: "Cache Keys in Python: Normalize Filters Without Mixing Results"
category: "Programming"
date: "2026-12-15"
excerpt: "Decide which requests can share a cache entry across filters, languages, and pages. Verify the contract with five Python tests."
published: true
sourceSlug: "claves-cache-python-filtros"
tags: ["Python", "Backend", "Tutorial"]
---

Imagine a public catalog that accepts multiple tags. One person requests `python, api, python` and someone else requests `api, python`. If the catalog looks for articles that have **all** selected tags, the two requests return the same thing. Storing a separate entry for each spelling of the query makes the server repeat work. Dropping locale or page from the key creates the opposite problem: someone can get the wrong page or a response in the wrong language.

Before choosing a data structure, write down the contract: two requests can share an entry only if they are equivalent for the query and the response. That does not mean the content will never change. It means the requests ask for the same representation when the catalog is in the same state.

## Decide what makes a request distinct

In this example, the catalog has a fixed sort order with a stable tie-breaker, a fixed page size, and two supported locales. Tags are a set of filters: order and repetition do not affect results, but case does. If the request omits the page, the application uses page one. An empty tag set means no tag filter.

- **Combine** tag permutations and duplicates, as well as a missing page and an explicit page one.
- **Separate** locales, pages, and tags with different case.
- **Reject** inputs the contract does not support rather than coercing them into valid values.

This is normalization based on semantics, not generic cleanup. If the first tag affects ranking, or repeating a tag changes the query, sorting and deduplicating would be wrong.

## Implementation

Save this block as `catalog_keys.py`. It runs on Python 3.11 or later and needs no dependencies. The code takes parameters already extracted from the request: your HTTP layer should distinguish an omitted page from invalid values such as an empty string and parse only valid page values as integers. The frozen dataclass prevents field reassignment. Every field here is immutable, so the instance works as a dictionary key.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class CatalogKey:
    locale: str
    page: int
    tags: tuple[str, ...]

def catalog_key(
    locale: str, page: int | None = None, tags: tuple[str, ...] = ()
) -> CatalogKey:
    if locale not in {"es", "en"}:
        raise ValueError("unsupported locale")
    if page is None:
        page = 1
    if type(page) is not int or page < 1:
        raise ValueError("page must be a positive integer")
    if not isinstance(tags, tuple):
        raise ValueError("tags must be a tuple")
    if any(not isinstance(tag, str) or not tag for tag in tags):
        raise ValueError("tags must be nonempty strings")
    return CatalogKey(locale, page, tuple(sorted(set(tags))))
```

Use the resulting key for both the cache lookup **and** the underlying catalog query. On a miss, pass `key.locale`, `key.page`, and `key.tags` to the origin. If you normalize inputs for the key but the origin still uses the raw parameters, a disagreement between the two paths can store a response under the wrong identity.

## Test which requests share an entry

Save this as `test_catalog_keys.py` next to the implementation and run `python -m unittest -v`. The first test goes beyond comparing keys: it writes with one request and retrieves the same dictionary entry with another.

```python
import unittest

from catalog_keys import catalog_key

class CatalogKeyTests(unittest.TestCase):
    def test_equivalent_tag_sets(self):
        a = catalog_key("es", tags=("python", "api", "python"))
        b = catalog_key("es", tags=("api", "python"))
        self.assertEqual({a: "cached"}[b], "cached")

    def test_default_page(self):
        self.assertEqual(catalog_key("es"), catalog_key("es", 1))

    def test_distinct_locale_and_page(self):
        self.assertEqual(
            len({catalog_key("es", 1), catalog_key("en", 1),
                 catalog_key("es", 2)}), 3
        )

    def test_tag_case_is_significant(self):
        self.assertNotEqual(catalog_key("es", tags=("API",)),
                            catalog_key("es", tags=("api",)))

    def test_invalid_inputs(self):
        for page in (True, 0, -1, "1"):
            with self.subTest(page=page), self.assertRaises(ValueError):
                catalog_key("es", page)
        with self.assertRaises(ValueError):
            catalog_key("fr")
        for tags in ("api", ("",), (1,)):
            with self.subTest(tags=tags), self.assertRaises(ValueError):
                catalog_key("es", tags=tags)
```

## When to change the key

If you add configurable page size, another sort order, or currency, include each input when it changes the response. The key here covers one public catalog with a fixed policy, not personalized responses. If one dictionary serves several catalogs, isolate their entries or include a catalog identifier. The object is designed for a local dictionary. For a cache shared across processes, use a stable, structured, versioned encoding, not Python's `hash()` result.

The key determines **what shares** an entry. [TTL](/en/python-ttl-cache-monotonic) determines how long it lives, while [single-flight](/en/python-asyncio-singleflight-cache-stampede) prevents redundant concurrent loads for that same identity. Those are three separate decisions.

Reference: the Python documentation on [sets and immutable sequences](https://docs.python.org/3/library/stdtypes.html).
