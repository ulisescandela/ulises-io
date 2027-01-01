---
title: "Evalúa If-Modified-Since y ETag en un servidor HTTP con Python"
category: "Programación"
date: "2027-01-01"
excerpt: "Implementa la decisión entre HTTP 200 y 304 para un recurso público, comprobando la precedencia de los validadores con pruebas reproducibles."
published: true
tags: ["Python", "Backend", "HTTP", "Tutorial"]
---

En el [tutorial de ETag](/blog/cache-http-etag-python) construimos un cliente que conserva un cuerpo y vuelve a consultar el origen con su identificador de versión. Ahora vamos al otro lado de la conexión: ¿qué debería responder un servidor cuando recibe una condición basada en la fecha y otra basada en el identificador?

Una implementación que evalúa ambas condiciones como si fueran intercambiables puede devolver 304 para una versión que sí cambió. El objetivo de este ejercicio es aislar esa decisión y probarla antes de conectarla a un framework web.

## Alcance del ejemplo

Necesitas Python 3.11 o posterior. Crea conditional.py y test_conditional.py; no hay dependencias externas. Supondremos un GET de un recurso público existente que, sin condiciones, devolvería 200. La autorización, negociación de contenido y selección de representación ya ocurrieron. No implementamos otras precondiciones, rangos ni métodos de escritura.

Last-Modified indica cuándo cambió la representación; un cliente puede devolver ese valor mediante If-Modified-Since. Si la fecha de modificación es posterior a la enviada, necesitamos devolver la representación. De lo contrario, podemos comunicar que no cambió con 304.

La fecha HTTP tiene resolución de segundos. Dos cambios durante un mismo segundo pueden compartir fecha, por lo que un identificador de versión puede ser más preciso. Cuando llega If-None-Match, esta condición tiene precedencia sobre If-Modified-Since, incluso si no coincide.

## Implementación

Guarda conditional.py:

```python
def weak_value(tag):
    return tag[2:] if tag.startswith("W/") else tag

def get_status(*, current_tag, modified, none_match=None, since=None):
    """For an existing public resource with an otherwise successful GET."""
    if none_match is not None:
        if none_match == "*":
            return 304
        # The adapter has parsed a list of valid entity tags.
        if current_tag is not None and any(
            weak_value(tag) == weak_value(current_tag)
            for tag in none_match
        ):
            return 304
        return 200
    # Both dates are validated integer UTC seconds, or None.
    if modified is not None and since is not None and modified <= since:
        return 304
    return 200
```

La función recibe datos ya interpretados por un adaptador HTTP: fechas en segundos enteros UTC, etiquetas válidas con sus comillas y un listado de etiquetas para If-None-Match, o el comodín. None representa ausencia; una fecha inválida se trata como ausente. El comodín coincide porque el recurso existe, aunque no tenga un ETag.

Para GET, la comparación de etiquetas es débil: ignoramos el prefijo W/ pero conservamos las comillas y los caracteres del valor. Si no coincide ninguna etiqueta, devolvemos 200 directamente. Es importante no caer después a la comparación por fechas. Solo evaluamos la fecha cuando no existe la condición de etiquetas.

## Comprueba el contrato

Supongamos versión actual v2 y última modificación en el segundo 200. Las etiquetas de la tabla se muestran abreviadas.

| If-None-Match | If-Modified-Since | Estado |
| --- | ---: | ---: |
| Ausente | 199 | 200 |
| Ausente | 200 | 304 |
| v1 | 200 | 200 |
| v2 | 199 | 304 |

El tercer caso es el que más me interesa probar: aunque la fecha coincida, la etiqueta demuestra que el cliente tiene otra versión. El cuarto evita reenviar un cuerpo cuando la etiqueta coincide incluso si la condición de fecha, evaluada sola, habría solicitado una actualización.

Guarda test_conditional.py:

```python
import unittest
from conditional import get_status

class ConditionalTests(unittest.TestCase):
    def status(self, **overrides):
        args = dict(current_tag='"v2"', modified=200)
        args.update(overrides)
        return get_status(**args)

    def test_dates(self):
        self.assertEqual(self.status(since=199), 200)
        self.assertEqual(self.status(since=200), 304)
        self.assertEqual(self.status(since=201), 304)

    def test_precedence(self):
        self.assertEqual(self.status(none_match=['"v1"'], since=200), 200)
        self.assertEqual(self.status(none_match=['"v2"'], since=199), 304)

    def test_weak_match(self):
        self.assertEqual(self.status(none_match=['"v1"', 'W/"v2"']), 304)

    def test_wildcard(self):
        self.assertEqual(self.status(current_tag=None, none_match="*"), 304)

    def test_no_date(self):
        self.assertEqual(self.status(modified=None, since=200), 200)

    def test_unconditional(self):
        self.assertEqual(self.status(), 200)
        self.assertEqual(self.status(current_tag=None,
                                     none_match=['"v2"'], since=200), 200)

if __name__ == "__main__":
    unittest.main()
```

Ejecuta en la misma carpeta:

```sh
python -m unittest -v
```

Deben pasar seis pruebas. Cubren igualdad y límites de fechas, precedencia, etiquetas débiles, comodín, ausencia de fecha y una petición sin condiciones.

## Integra la decisión con cuidado

La función no procesa directamente encabezados de una petición. En producción usa un parser HTTP que respete la sintaxis de fechas y listas de etiquetas; dividir simplemente por comas puede romper un valor de etiqueta. Rechaza entradas malformadas según el protocolo y limita el tamaño de los encabezados antes de procesarlos. No inventes una fecha si el origen no dispone de una.

Una respuesta 304 no debe incluir el cuerpo del recurso. El framework debe emitir los metadatos requeridos para que el cliente pueda actualizar su entrada almacenada. Genera los validadores para la representación seleccionada, no para otra variante: recuerda la [separación por Vary](/blog/cache-http-vary-python). Obtén la versión y el cuerpo desde un mismo estado coherente para que una escritura concurrente no produzca una combinación incorrecta.

Mide respuestas completas y 304, bytes enviados y coste de generar la representación. Evitar transferir un cuerpo no garantiza evitar el trabajo necesario para detectar cambios. En una API de escritura las condiciones tienen otras consecuencias; no reutilices esta función para PUT o DELETE.

## Referencias

- [RFC 9110, If-None-Match](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.2)
- [RFC 9110, If-Modified-Since](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.3)
- [RFC 9110, orden de evaluación](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.2.2)
