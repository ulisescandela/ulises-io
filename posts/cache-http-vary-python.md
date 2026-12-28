---
title: "Separa variantes de caché HTTP con Vary en Python"
category: "Programación"
date: "2026-12-28"
excerpt: "Implementa claves de variantes HTTP con Vary, límites LRU y pruebas para evitar mezclar idiomas y representaciones."
published: true
tags: ["Python", "Backend", "HTTP", "Tutorial"]
---

Una respuesta fresca no necesariamente es la respuesta correcta. Si un catálogo devuelve español o inglés según Accept-Language, guardar únicamente la URL puede entregar el idioma equivocado. El problema aparece incluso cuando el tiempo de expiración está bien calculado. En el [capítulo de frescura](/blog/cache-http-frescura-python) estudiamos cuándo reutilizar una respuesta; ahora estudiaremos cuál reutilizar.

## Objetivo y entorno

Construiremos un almacén didáctico de variantes para respuestas GET públicas de un origen confiable. Necesitas Python 3.11 o posterior, sin dependencias. Crea variants.py y test_variants.py en un directorio vacío. El ejercicio no realiza peticiones reales: separa la selección de representación de la red y de la política de frescura.

## El contrato de selección

Vary comunica qué campos de la petición influyeron en la representación. Por ejemplo, Vary: Accept-Language permite distinguir dos respuestas de la misma URL. Vary: Accept-Encoding permite separar una representación comprimida de otra sin comprimir. El valor asterisco impide reutilizar la respuesta mediante una comparación ordinaria de campos.

No basta con añadir el idioma a todas las claves: cada recurso puede declarar una política diferente. Conservaremos la URL, la lista ordenada de campos seleccionados y los valores de la petición original. Un campo ausente se representa con None y no se confunde con un campo presente pero vacío. Los nombres de campos se comparan sin distinguir mayúsculas; sus valores se conservan salvo espacios exteriores. Esto es deliberadamente conservador: no intenta reconocer todas las equivalencias semánticas de HTTP.

## Implementación

Guarda el siguiente código en variants.py.

```python
from collections import OrderedDict
from dataclasses import dataclass

ALLOWED = frozenset(("accept-language", "accept-encoding"))

def normalize(headers):
    return {k.lower(): v.strip() for k, v in headers.items()}

@dataclass(frozen=True)
class Entry:
    body: bytes
    vary: tuple
    values: tuple

class Cache:
    def __init__(self, capacity=32):
        if capacity < 1:
            raise ValueError("capacity must be positive")
        self.capacity = capacity
        self.entries = OrderedDict()

    def put(self, url, request, response, body):
        req, res = normalize(request), normalize(response)
        fields = tuple(sorted(set(
            x.strip().lower() for x in
            res.get("vary", "").split(",") if x.strip()
        )))
        # Only explicitly public responses from a trusted origin.
        if (res.get("cache-control", "").lower() != "public"
                or "set-cookie" in res
                or "authorization" in req or "cookie" in req
                or not set(fields).issubset(ALLOWED)):
            return False
        # Drop older variants if the selection policy changes.
        for key in list(self.entries):
            if key[0] == url and key[1] != fields:
                del self.entries[key]
        values = tuple(req.get(f) for f in fields)
        key = (url, fields, values)
        self.entries[key] = Entry(body, fields, values)
        self.entries.move_to_end(key)
        while len(self.entries) > self.capacity:
            self.entries.popitem(last=False)
        return True

    def get(self, url, request):
        req = normalize(request)
        if "authorization" in req or "cookie" in req:
            return None
        for key in reversed(self.entries):
            entry = self.entries[key]
            if key[0] == url and entry.values == tuple(
                req.get(f) for f in entry.vary
            ):
                self.entries.move_to_end(key)
                return entry.body
        return None
```

El diccionario ordenado mantiene el orden de uso. Al guardar una entrada, eliminamos variantes antiguas si cambia la lista de campos de selección. Es una decisión conservadora de este modelo, no una obligación general del protocolo. La capacidad limita el número de entradas y no el número de bytes.

El método get busca desde la entrada más reciente. Si la URL y los valores coinciden, actualiza el orden y devuelve los bytes. Un resultado None representa un fallo de caché; un cuerpo vacío sigue siendo un acierto válido. El método put devuelve False si la respuesta no cumple nuestra política restrictiva.

## Pruebas reproducibles

Guarda este archivo como test_variants.py.

```python
import unittest
from variants import Cache

class Tests(unittest.TestCase):
    def setUp(self):
        self.c = Cache(2)
        self.h = {"Cache-Control": "public",
                  "Vary": "Accept-Language"}

    def test_languages(self):
        for lang in ("es", "en"):
            self.c.put("/catalog", {"Accept-Language": lang},
                       self.h, lang.encode())
        self.assertEqual(self.c.get("/catalog",
                         {"accept-language": "es"}), b"es")
        self.assertIsNone(self.c.get("/catalog",
                          {"accept-language": "fr"}))

    def test_missing(self):
        self.c.put("/", {}, self.h, b"default")
        self.assertIsNone(self.c.get("/", {"Accept-Language": ""}))

    def test_star(self):
        self.assertFalse(self.c.put("/", {},
                         dict(self.h, Vary="*"), b"x"))

    def test_private(self):
        self.assertFalse(self.c.put("/", {"Cookie": "sid=x"},
                                    self.h, b"x"))

    def test_policy_change(self):
        self.c.put("/", {}, self.h, b"old")
        self.c.put("/", {}, {"Cache-Control": "public"}, b"new")
        self.assertEqual(len(self.c.entries), 1)
        self.assertEqual(self.c.get("/", {}), b"new")

    def test_eviction(self):
        for url in ("/a", "/b", "/c"):
            self.c.put(url, {}, self.h, b"x")
        self.assertIsNone(self.c.get("/a", {}))

if __name__ == "__main__":
    unittest.main()
```

Ejecuta python -m unittest -v desde el directorio del proyecto. El resultado esperado es seis pruebas correctas. La primera demuestra que el mismo recurso puede almacenar dos idiomas y que una tercera variante no obtiene una respuesta ajena. La segunda comprueba la distinción entre ausencia y valor vacío. Las siguientes cubren asterisco, credenciales, cambios de política y expulsión.

## Integración con un cliente real

Antes de reutilizar el cuerpo, verifica también su frescura y las directivas de la petición. Si está vencido, utiliza el validador de esa misma variante, como se explica en el [tutorial de ETag](/blog/cache-http-etag-python). No compartas un ETag de una representación con otra. Si el origen devuelve 304, conserva el cuerpo correspondiente y actualiza los metadatos según las reglas del protocolo. Si devuelve 200, evalúa nuevamente la política de almacenamiento.

La URL debe identificar al origen y al recurso completo, incluida la consulta. No elimines parámetros arbitrariamente. En este ejercicio las rutas relativas pertenecen a un único origen. En una aplicación con varios orígenes utiliza una identidad absoluta y confiable.

## Seguridad, rendimiento y límites

El modelo rechaza solicitudes con Cookie o Authorization, respuestas con Set-Cookie y campos de selección fuera de una lista permitida. Solo acepta el valor exacto public de Cache-Control como política local de demostración. Esto no sustituye el análisis completo de directivas HTTP ni garantiza que el servidor haya clasificado correctamente el contenido. No uses esta clase para información personal. El llamador debe limitar tamaños de cuerpos y cabeceras, validar respuestas exitosas y evitar orígenes no confiables.

La búsqueda y el cambio de política cuestan O(n) con n entradas; la expulsión del elemento más antiguo es O(1). Para cargas grandes, un índice por URL evita recorrer entradas de recursos ajenos. Limita también las variantes por recurso: un atacante podría enviar muchos valores distintos y desplazar entradas útiles. El modelo no es seguro para acceso concurrente y no implementa cabeceras repetidas, negociación completa, frescura, invalidación por escritura ni almacenamiento distribuido.

## Conclusión

Una clave de caché es parte del contrato de representación, no solamente una optimización. Separa selección, autorización y frescura para que una respuesta rápida siga siendo correcta. Consulta [RFC 9111, sección 4.1](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.1) y la [documentación de OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict) antes de ampliar el ejercicio.
