---
title: "Claves de caché en Python: normaliza filtros sin mezclar resultados"
category: "Programación"
date: "2026-12-15"
excerpt: "Define qué peticiones pueden compartir una entrada de caché con filtros, idioma y paginación. Valida el contrato con cinco pruebas en Python."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Imagina un catálogo público que acepta varias etiquetas. Una persona pide `python, api, python` y otra pide `api, python`. Si el catálogo busca los artículos que tienen **todas** las etiquetas elegidas, ambas peticiones devuelven lo mismo. Guardar una entrada por cada combinación escrita obliga al servidor a repetir trabajo. Pero quitar el idioma o la página de la clave tiene el problema contrario: alguien puede recibir la página equivocada o leer la versión en otro idioma.

Antes de elegir una estructura de datos, escribe el contrato: dos peticiones pueden compartir una entrada solo si son equivalentes para la consulta y para la respuesta. Eso no significa que el contenido nunca cambie. Significa que, en el mismo estado del catálogo, ambas peticiones piden la misma representación.

## Decide qué distingue una petición

Para este ejemplo, el catálogo tiene un orden fijo con desempate estable, tamaño de página fijo y solo dos idiomas. Las etiquetas son un conjunto de filtros: ni el orden ni las repeticiones pesan en el resultado, pero las mayúsculas sí importan. Si no se envía página, la aplicación usa la primera. La ausencia de etiquetas equivale a no filtrar.

- **Une** las permutaciones y duplicados de etiquetas, así como la página omitida y la página 1.
- **Separa** idiomas, páginas y etiquetas con distinta capitalización.
- **Rechaza** entradas que el contrato no admite; no las conviertas a un valor válido por conveniencia.

Esto es normalización semántica, no una limpieza genérica. Si el primer filtro influye en el ranking, o si repetir un filtro cambia la consulta, ordenarlo y quitar duplicados sería incorrecto.

## Implementación

Guarda este bloque como `catalog_keys.py`. Funciona con Python 3.11 o posterior y no requiere paquetes. El código recibe parámetros ya extraídos de la petición: tu capa HTTP debe distinguir entre página omitida y valores inválidos como una cadena vacía, y convertir a entero solo los valores válidos. La dataclass congelada evita reasignar campos; todos los campos del ejemplo son inmutables, así que la instancia se puede usar como clave de un diccionario.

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

Usa la clave resultante para consultar el caché **y** para construir la consulta al catálogo. En una entrada ausente, pasa `key.locale`, `key.page` y `key.tags` al origen. Si la clave se calcula con datos normalizados pero el origen todavía usa parámetros sin normalizar, una discrepancia entre las dos rutas puede guardar una respuesta bajo la identidad equivocada.

## Prueba qué se une y qué queda separado

Guarda este bloque como `test_catalog_keys.py` junto al anterior. Ejecuta `python -m unittest -v`. La primera prueba no se queda en la comparación: escribe con una petición y recupera la misma entrada con otra.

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

## Cuándo cambiar la clave

Si agregas un tamaño de página configurable, un orden alternativo o una moneda, inclúyelos cuando cambien la respuesta. La clave de este ejemplo cubre un solo catálogo público con una política fija, no respuestas personalizadas. Si el mismo diccionario sirve a varios catálogos, aísla sus entradas o añade un identificador de catálogo. Este objeto está pensado para un diccionario local: en una caché compartida entre procesos usa un formato estable con estructura y versión, no el resultado de `hash()` de Python.

La clave resuelve **qué comparte** una entrada. El [TTL](/blog/cache-ttl-python-monotonic) controla cuánto dura y [single-flight](/blog/evitar-estampida-cache-python-asyncio) evita cargas simultáneas redundantes para esa misma identidad. Son tres decisiones distintas.

Referencia: documentación de Python sobre [conjuntos y secuencias inmutables](https://docs.python.org/3/library/stdtypes.html).
