---
title: "Invalida la caché HTTP después de escrituras con Python"
category: "Programación"
date: "2026-12-30"
excerpt: "Invalida variantes HTTP tras escrituras exitosas y evita repoblar la caché con lecturas antiguas mediante generaciones."
published: true
tags: ["Python", "Backend", "HTTP", "Tutorial"]
---

Una respuesta puede ser fresca según su TTL y aun así estar desactualizada después de una escritura. En el capítulo de [admisión HTTP](/blog/cache-http-politica-almacenamiento-python) decidimos qué guardar. Ahora veremos cuándo eliminar lo guardado.

## Objetivo y entorno

Usaremos Python 3.10 o posterior, sin dependencias. Crea dos archivos, cache.py y test_cache.py. Construiremos un componente local que invalida todas las variantes de una URL después de observar una respuesta exitosa a un método inseguro. No es un proxy HTTP completo.

## Qué significa inseguro

En HTTP, seguro describe la semántica del método, no su protección criptográfica. GET, HEAD, OPTIONS y TRACE son seguros; PUT y DELETE son idempotentes pero no seguros. Una escritura exitosa puede cambiar la representación que un GET posterior debería recibir.

RFC 9111 sección 4.4 exige invalidar el URI objetivo al recibir una respuesta no errónea a un método inseguro. Una respuesta 2xx o 3xx cumple esa condición. No confundas una redirección con una garantía de que la base de datos cambió: invalidar de manera conservadora evita reutilizar datos dudosos.

## Implementación

Cada entrada tiene una URL absoluta y una variante previamente calculada. La generación global actúa como barrera para las lecturas iniciadas antes de una invalidación. Guarda este código en cache.py.

```python
from threading import Lock

class Cache:
    def __init__(self):
        self.lock = Lock()
        self.entries = {}
        self.epoch = 0

    def begin(self):
        with self.lock:
            return self.epoch

    def store(self, url, variant, body, epoch):
        with self.lock:
            if epoch != self.epoch:
                return False
            self.entries[(url, variant)] = body
            return True

    def get(self, url, variant):
        with self.lock:
            return self.entries.get((url, variant))

    def after_write(self, method, url, status):
        if method.upper() in {"GET", "HEAD", "OPTIONS", "TRACE"}:
            return
        if not 200 <= status < 400:
            return
        with self.lock:
            self.epoch += 1
            for key in list(self.entries):
                if key[0] == url:
                    del self.entries[key]
```

Antes de consultar el origen, captura begin(). Después de recibir una respuesta apta para almacenamiento, llama a store con esa generación. Si hubo una escritura mientras la consulta estaba en vuelo, store devuelve False. El llamador puede repetir la lectura si necesita una representación posterior a la escritura. La barrera no garantiza que una respuesta ya entregada al cliente sea reciente.

La invalidación y el almacenamiento usan el mismo bloqueo. Sin él, una escritura podría intercalarse entre la comprobación de generación y la inserción. No mantengas el bloqueo durante una llamada de red: impedirías que otros clientes progresen.

## Pruebas reproducibles

Guarda lo siguiente en test_cache.py.

```python
import unittest
from cache import Cache

class Tests(unittest.TestCase):
    def setUp(self):
        self.c = Cache()
        self.url = "https://example.com/items/1"
        self.other = "https://example.com/items/2"
        for url in (self.url, self.other):
            for lang in ("es", "en"):
                self.c.store(url, lang, b"old", self.c.begin())

    def test_write(self):
        self.c.after_write("PUT", self.url, 204)
        self.assertIsNone(self.c.get(self.url, "es"))
        self.assertIsNone(self.c.get(self.url, "en"))
        self.assertEqual(self.c.get(self.other, "es"), b"old")

    def test_failed_write(self):
        self.c.after_write("DELETE", self.url, 500)
        self.assertEqual(self.c.get(self.url, "es"), b"old")

    def test_safe_method(self):
        self.c.after_write("GET", self.url, 200)
        self.assertEqual(self.c.get(self.url, "en"), b"old")

    def test_late_fill(self):
        epoch = self.c.begin()
        self.c.after_write("PATCH", self.url, 200)
        self.assertFalse(self.c.store(self.url, "es", b"old", epoch))
        self.assertTrue(self.c.store(self.url, "es", b"new", self.c.begin()))

if __name__ == "__main__":
    unittest.main()
```

Ejecuta `python -m unittest -v`. El resultado esperado son cuatro pruebas exitosas. La primera comprueba que se eliminan ambos idiomas sin borrar otra URL. La segunda y tercera distinguen errores y métodos seguros. La última reproduce una lectura tardía sin depender de temporizadores ni de una red real.

## Integración y errores

El componente debe observar el método y el estado de la respuesta real del origen, no un estado inventado por el cliente. Si una escritura termina con timeout, su resultado puede ser desconocido: una aplicación que exige consistencia puede invalidar preventivamente y consultar el estado de la operación. No reintentes escrituras arbitrarias sin considerar idempotencia.

Usa exactamente la misma identidad de recurso para lecturas y escrituras. No elimines parámetros de consulta indiscriminadamente: pueden representar recursos diferentes. Una escritura sobre un producto también puede afectar una lista de productos; esa dependencia debe modelarse explícitamente en la aplicación.

## Seguridad y rendimiento

No permitas que una respuesta externa invalide recursos de otro origen. RFC 9111 permite considerar Location y Content-Location bajo restricciones de origen; este ejemplo deliberadamente no los procesa. Tampoco almacena respuestas privadas ni verifica Cache-Control: integra la política de admisión del capítulo anterior antes de llamar a store.

La búsqueda usa un diccionario, pero invalidar recorre todas las entradas: O(n). Un índice de variantes por URL reduce ese trabajo a O(k), donde k es el número de variantes del recurso. La generación global evita mantener un registro ilimitado de versiones por URL, a cambio de rechazar también algunas lecturas concurrentes de otros recursos. Añade límites de memoria y expiración antes de usar este componente en un servicio real.

En varios procesos, el bloqueo local no basta. Necesitarás una estrategia compartida de invalidación y una barrera de versiones coordinada; un mensaje perdido puede dejar datos obsoletos. No confundas consistencia eventual con una garantía de lectura posterior a escritura.

## Conclusión

La invalidación es parte del contrato de escritura, no solamente una tarea de limpieza periódica. Separa la decisión de guardar, la frescura y la eliminación por cambios. Prueba especialmente las lecturas que terminan después de una escritura.

## Referencias

- [RFC 9111, sección 4.4](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.4)
- [RFC 9110, métodos seguros](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.1)
- [Python threading](https://docs.python.org/3/library/threading.html)
