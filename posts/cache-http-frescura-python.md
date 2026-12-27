---
title: "Calcula la frescura de una caché HTTP en Python con Age y max-age"
category: "Programación"
date: "2026-12-27"
excerpt: "Calcula la edad de una respuesta HTTP y decide cuándo reutilizarla o validarla con un reloj monotónico y pruebas reproducibles."
published: true
tags: ["Python", "Backend", "HTTP", "Tutorial"]
---

Una caché que consulta al origen en cada lectura puede ahorrar bytes, pero no elimina viajes de red. En el [tutorial de ETag](/blog/cache-http-etag-python) conservamos una representación y preguntamos si sigue vigente. Ahora vamos a decidir cuándo ni siquiera hace falta preguntar.

## Objetivo y entorno

Construiremos un modelo pequeño de frescura para un catálogo público con una única variante y una política explícita de almacenamiento. Necesitas Python 3.11 o posterior. Crea dos archivos, freshness.py y test_freshness.py, en un directorio vacío. No hacen falta paquetes externos ni acceso a Internet para ejecutar las pruebas.

El objetivo no es reemplazar una biblioteca HTTP. Es separar la decisión temporal del transporte, de manera que puedas probar exactamente el instante de expiración sin dormir el proceso.

## Edad frente a tiempo de residencia

Imagina que el origen permite reutilizar un catálogo durante diez segundos. Una caché intermedia lo entrega con Age de tres segundos y la petición tarda dos segundos. Empezar un TTL nuevo de diez segundos al recibirlo extendería su vida indebidamente. Nuestro modelo considera el tiempo de tránsito y la edad comunicada.

RFC 9111 distingue la edad aparente derivada de Date, la edad corregida y el tiempo que la respuesta permanece almacenada. Recibiremos la edad aparente ya calculada por el adaptador HTTP, con un valor no negativo. Para una respuesta con Date válido se obtiene comparando la hora de recepción de pared con Date y tomando cero si la diferencia es negativa. El resto del cálculo utiliza un reloj monotónico. No mezcles marcas de tiempo Unix con valores de monotonic.

## Implementación

Guarda freshness.py:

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

Entry es inmutable: su cuerpo y los metadatos temporales pertenecen a la misma representación. La función store recibe números ya validados por el adaptador, no encabezados arbitrarios. Calcula la edad inicial como el máximo entre la edad aparente y la edad comunicada más la duración de la petición. Después, age suma el tiempo transcurrido desde la recepción.

La comparación es estricta: al alcanzar max-age, el elemento deja de estar fresco. read devuelve None cuando no puede reutilizarlo sin validación. No uses una comprobación de verdad del resultado, porque un cuerpo vacío es válido. El llamador debe distinguir None de bytes vacíos.

no-store evita conservar la respuesta; no-cache permite retenerla pero exige validarla antes de reutilizarla. En este modelo no-cache se representa con una vida de frescura de cero. Si conservas una respuesta anterior y recibes una nueva con no-store, reemplaza tu estado con el resultado None, no mantengas accidentalmente la anterior como si fuera la nueva.

## Ejemplo de ejecución

Con los parámetros del ejemplo, la edad inicial es cinco segundos. La respuesta llega en el instante monotónico 102. En 106.9 su edad es 9.9 y todavía puede reutilizarse. En 107 su edad es diez y hace falta consultar el origen.

| Instante | Edad | Decisión |
| --- | --- | --- |
| 102 | 5 | Reutilizar |
| 106 | 9 | Reutilizar |
| 107 | 10 | Validar |

Estos valores son un escenario sintético, no mediciones de latencia. Si la edad aparente fuera ocho segundos, prevalecería sobre cinco y quedarían solamente dos segundos de frescura.

## Pruebas reproducibles

Guarda test_freshness.py:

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

Ejecuta:

```sh
python -m unittest -v
```

El resultado esperado es seis pruebas correctas. Inyectamos un reloj para comprobar los límites sin esperar segundos reales. La prueba del cuerpo vacío detecta una confusión frecuente entre ausencia de datos y datos de longitud cero.

## Integración y errores

En el cliente real, captura monotonic inmediatamente antes de iniciar la petición y al recibir la respuesta. Captura también la hora de pared para interpretar Date. Si falta una política de frescura explícita, este ejemplo recomienda validar en vez de inventar un TTL. No implementa frescura heurística. Si el servidor responde con 304, utiliza una implementación HTTP que actualice los metadatos de la representación almacenada conforme al protocolo; no reinicies ciegamente el TTL anterior.

El adaptador debe rechazar valores malformados, infinitos o no numéricos, y resolver directivas duplicadas de manera conservadora. Este núcleo presupone entradas finitas y válidas. No acepta encabezados crudos. Tampoco implementa s-maxage, Vary, solicitudes parciales, directivas del cliente ni reglas de autorización.

## Seguridad y rendimiento

No compartas entradas de usuarios autenticados. Una clave de caché debe distinguir las variantes relevantes y respetar las restricciones del origen. Si hay datos personales, revisa si realmente deben almacenarse. Limita tamaño y cantidad de cuerpos, porque la frescura no es un presupuesto de memoria.

La decisión temporal cuesta tiempo constante por lectura. Sin embargo, una caché con millones de entradas puede consumir memoria incluso si todas están expiradas: necesitas una política de expulsión independiente. Mide aciertos frescos, validaciones, respuestas completas y latencia por separado. Una mejora en el porcentaje de aciertos no garantiza una reducción equivalente del coste total.

## Conclusión

ETag responde si una representación cambió; la frescura determina cuándo puedes evitar esa pregunta. Mantener ambos conceptos separados permite diseñar un cliente más eficiente sin extender arbitrariamente la vida de los datos.

## Referencias

- [RFC 9111, cálculo de edad](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.2.3)
- [RFC 9111, directivas de respuesta](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.2.2)
- [Python, time.monotonic](https://docs.python.org/3/library/time.html#time.monotonic)
