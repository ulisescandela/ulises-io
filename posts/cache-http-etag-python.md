---
title: "Valida una caché HTTP con ETag en Python"
category: "Programación"
date: "2026-12-26"
excerpt: "Construye un cliente de consultas condicionales que conserva el cuerpo de una respuesta y evita descargarlo otra vez cuando no cambia."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Imagina un servicio que consulta un catálogo público cada minuto. Aunque el catálogo solo cambie una vez por hora, descargarlo completo en cada intervalo consume ancho de banda. Reducir la frecuencia de consulta ahorra peticiones, pero también retrasa la detección de novedades. Hay otra herramienta: validar si la representación que ya tenemos sigue vigente.

En el [tutorial sobre precarga LRU](/blog/precalentar-cache-lru-python) medimos consultas al origen. Hoy vamos a mantener la frecuencia de consulta y reducir potencialmente los bytes transferidos con ETag.

## Modelo y límites

Usa Python 3.11 o posterior y crea feed.py y test_feed.py. No instalaremos dependencias ni consultaremos servidores externos en el ejemplo. Simularemos un único catálogo público, con una variante fija y un origen que permite conservar las respuestas. No es una implementación completa de una caché HTTP.

El servidor puede adjuntar un identificador de versión, ETag, a una respuesta. En la siguiente consulta GET, el cliente envía ese identificador en If-None-Match. Si el servidor encuentra una coincidencia según las reglas HTTP, puede responder 304 sin transferir otra vez el cuerpo. Una respuesta 200 nueva aporta el cuerpo actualizado y posiblemente otro identificador. El cliente debe tratar el identificador como opaco: no quitar comillas ni el prefijo débil W/.

## Implementación

Guarda feed.py:

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Reply:
    status: int
    etag: str | None = None
    body: bytes | None = None

class PublicFeed:
    """Poll a public, fixed-variant feed with a cooperative origin."""
    def __init__(self, get):
        self.get = get
        self.saved = None

    def refresh(self):
        previous = self.saved
        sent = previous.etag if previous else None
        reply = self.get({"If-None-Match": sent} if sent else {})
        if reply.status == 304:
            if not sent or reply.etag not in (None, sent):
                raise ValueError("304 does not match a stored response")
            return previous.body
        if reply.status != 200 or reply.body is None:
            raise ValueError(f"Unexpected response: {reply.status}")
        self.saved = reply if reply.etag else None
        return reply.body
```

Inyectamos la función get para poder probar la lógica sin red. El estado conserva juntos el identificador y el cuerpo. Solo enviamos una condición cuando tenemos una respuesta almacenada. Ante un 304 recuperamos los bytes locales, no los del 304. Este ejemplo rechaza deliberadamente un identificador distinto en la respuesta 304; una caché HTTP completa tiene reglas adicionales para seleccionar y actualizar metadatos.

Si llega un 200 sin ETag, devolvemos su cuerpo pero descartamos la versión anterior. Una respuesta de cero bytes sigue siendo válida; por eso comprobamos si body es None. También rechazamos estados inesperados sin sustituir el estado guardado. No devolvemos contenido antiguo automáticamente ante un error.

## Prueba el flujo

Guarda test_feed.py:

```python
import unittest
from feed import PublicFeed, Reply

class FakeOrigin:
    def __init__(self, *replies):
        self.replies = iter(replies)
        self.headers = []

    def __call__(self, headers):
        self.headers.append(dict(headers))
        return next(self.replies)

class FeedTests(unittest.TestCase):
    def test_unchanged_weak_tag(self):
        origin = FakeOrigin(Reply(200, 'W/"a"', b"one"), Reply(304))
        feed = PublicFeed(origin)
        self.assertEqual(feed.refresh(), b"one")
        self.assertEqual(feed.refresh(), b"one")
        self.assertEqual(origin.headers, [{}, {"If-None-Match": 'W/"a"'}])

    def test_changed(self):
        origin = FakeOrigin(Reply(200, '"a"', b"one"),
                            Reply(200, '"b"', b"two"), Reply(304, '"b"'))
        feed = PublicFeed(origin)
        self.assertEqual([feed.refresh() for _ in range(3)],
                         [b"one", b"two", b"two"])
        self.assertEqual(origin.headers[-1], {"If-None-Match": '"b"'})

    def test_untagged_empty(self):
        origin = FakeOrigin(Reply(200, '"a"', b"one"), Reply(200, body=b""),
                            Reply(200, '"b"', b"two"))
        feed = PublicFeed(origin)
        feed.refresh()
        self.assertEqual(feed.refresh(), b"")
        self.assertIsNone(feed.saved)
        self.assertEqual(feed.refresh(), b"two")
        self.assertEqual(origin.headers[-1], {})

    def test_unsolicited_304(self):
        with self.assertRaises(ValueError):
            PublicFeed(FakeOrigin(Reply(304))).refresh()

    def test_different_tag(self):
        feed = PublicFeed(FakeOrigin(Reply(200, '"a"', b"one"),
                                     Reply(304, '"b"')))
        feed.refresh()
        with self.assertRaises(ValueError):
            feed.refresh()

    def test_error_preserves_body(self):
        feed = PublicFeed(FakeOrigin(Reply(200, '"a"', b"one"),
                                     Reply(503), Reply(304, '"a"')))
        feed.refresh()
        with self.assertRaises(ValueError):
            feed.refresh()
        self.assertEqual(feed.refresh(), b"one")

if __name__ == "__main__":
    unittest.main()
```

Ejecuta:

```sh
python -m unittest -v
```

Deben pasar seis pruebas, incluida la conservación de un identificador débil y un error temporal seguido de una validación correcta.

| Consulta | Condición enviada | Respuesta | Cuerpo entregado al consumidor |
| --- | --- | --- | --- |
| 1 | Ninguna | 200, etiqueta a | one |
| 2 | a | 304 | one (local) |
| 3 | a | 200, etiqueta b | two |

La tabla utiliza etiquetas abreviadas; el código conserva las comillas reales. Hay tres peticiones al origen, pero solo dos respuestas con cuerpo. Con un catálogo grande y cambios infrecuentes, esto puede ahorrar transferencia. Los encabezados, el viaje de red y el trabajo de validación siguen teniendo un coste.

## Antes de usarlo en producción

Conecta get a una biblioteca HTTP que devuelva el estado, ETag y los bytes del cuerpo, sin convertir un 304 en un error genérico. Usa un timeout y limita el tamaño de las respuestas. Define una política explícita de reintentos; no hagas una petición adicional de forma automática e ilimitada si falla la validación.

Este cliente siempre valida: no implementa frescura, Cache-Control, Vary, autorización, concurrencia ni la actualización completa de encabezados. No lo apliques a respuestas privadas o recursos con variantes distintas. Para una caché general, usa una implementación que respete RFC 9111. Si decides almacenar algo, respeta las directivas del origen; por ejemplo, no guardes una respuesta marcada no-store.

Mide respuestas 200 y 304, bytes recibidos, tiempos de respuesta y errores. La tasa de 304 sirve para entender cuántos cuerpos evitas transferir, pero no sustituye la medición del ancho de banda ni demuestra que el servidor ejecute menos consultas a su base de datos.

Una validación condicional complementa la [renovación de una caché con contenido anterior](/blog/cache-stale-while-revalidate-python), pero no es lo mismo: aquí cada actualización consulta al servidor y los bytes anteriores se reutilizan tras confirmación.

## Referencias

- [RFC 9110, If-None-Match](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.2)
- [RFC 9111, validación de respuestas y actualización de metadatos](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.3.4)
