---
title: "Cómo analizar logs JSON con Python: crea una herramienta de diagnóstico desde cero"
category: "Programación"
date: "2026-11-30"
excerpt: "Construye una CLI con Python para leer logs JSONL, validar registros, calcular tasas de error y detectar endpoints problemáticos, con pruebas."
published: true
tags: ["Python", "Backend", "Automatización", "Seguridad", "Tutorial"]
---

Cuando una aplicación empieza a fallar, la primera pregunta útil no siempre es qué archivo del código contiene el error. Puede ser qué cambió, a qué usuarios afecta, qué rutas fallan y si estamos observando uno o muchos problemas. Un registro estructurado nos permite analizar ese comportamiento sin leer manualmente miles de líneas.

Vamos a construir una herramienta de diagnóstico que analiza un archivo JSON Lines y genera un resumen. Es un proyecto de Python completo y sin dependencias, útil tanto para quien aprende el lenguaje como para quien desarrolla una API o administra un SaaS. No necesitamos datos reales ni una infraestructura cloud.

## 1. Log estructurado frente a texto libre

Un mensaje como "payment failed" puede resultar legible para una persona, pero dice poco a un programa. Un evento estructurado contiene campos con significados explícitos: hora, nivel, ruta y estado HTTP. Podemos agrupar, filtrar y contar sin depender de expresiones regulares que interpreten frases cambiantes.

JSON Lines utiliza un objeto JSON por línea en este ejemplo. A diferencia de un gran array JSON, podemos interpretar cada evento de manera independiente. Si una línea está dañada, la herramienta puede contabilizarla como inválida y continuar con las siguientes.

La estructura debe ser estable. Para una ruta con identificador, registra una plantilla como /tasks/:id en lugar de incluir cada ID real. Así evitas generar millones de agrupaciones distintas para conceptualmente la misma ruta y reduces el riesgo de almacenar identificadores personales.

## 2. Preparar el proyecto

Utiliza Python 3.11 o posterior, verifica python --version y crea una carpeta log-analyzer. Si tu instalación utiliza python3, sustituye python por python3 en los comandos. Guarda tres archivos en la carpeta: analyze.py, sample.jsonl y test_analyze.py. Todos los módulos pertenecen a la biblioteca estándar.

Primero crea sample.jsonl con estos eventos ficticios. La cuarta línea es deliberadamente inválida.


```json
{"time":"2026-11-30T12:00:00+00:00","level":"INFO","route":"/tasks","status":200}
{"time":"2026-11-30T12:00:01+00:00","level":"WARN","route":"/login","status":401}
{"time":"2026-11-30T12:00:02+00:00","level":"ERROR","route":"/tasks","status":503}
not json
{"time":"2026-11-30T12:00:03+00:00","level":"ERROR","route":"/tasks","status":500}
```


El formato usa fechas con zona horaria explícita. La mezcla de estados permite distinguir problemas del servidor (5xx) de respuestas del cliente (por ejemplo, 401). No se incluyen URLs completas, contraseñas, tokens, ni contenido de peticiones.

## 3. Definir las métricas antes de escribir código

| Métrica | Significado |
|---|---|
| valid | Número de eventos con estructura aceptada |
| invalid | Líneas que no cumplen el formato |
| levels | Conteo por nivel de log |
| server_errors | Respuestas HTTP 500 a 599 |
| error_rate | Porcentaje de eventos válidos con estado 5xx |
| top_failing_routes | Las cinco rutas con más errores 5xx |

En nuestro ejemplo cuatro eventos son válidos y dos son errores del servidor. La tasa es 2 / 4 x 100 = 50%. Esa cifra describe exclusivamente el archivo ficticio, no la disponibilidad de una aplicación real.

Un evento WARN con estado 401 puede importar para seguridad, pero no se clasifica como fallo 5xx. El nivel del log y el estado HTTP son dimensiones diferentes. Una herramienta madura permite contar ambos y formular preguntas específicas.

## 4. Implementar el analizador

Guarda el siguiente código completo en analyze.py.


```python
import argparse
import json
from collections import Counter
from datetime import datetime


def summarize(lines):
    levels = Counter()
    failed_routes = Counter()
    invalid = 0
    total = 0

    for line in lines:
        try:
            record = json.loads(line)
            if not isinstance(record, dict):
                raise ValueError("Expected object")
            timestamp = datetime.fromisoformat(record["time"])
            if timestamp.tzinfo is None:
                raise ValueError("Timezone required")
            level = record["level"]
            route = record["route"]
            status = record["status"]
            if level not in ("INFO", "WARN", "ERROR"):
                raise ValueError("Invalid level")
            if not isinstance(route, str) or not route.startswith("/"):
                raise ValueError("Invalid route")
            if type(status) is not int or not 100 <= status <= 599:
                raise ValueError("Invalid status")
        except (ValueError, TypeError, KeyError, OverflowError):
            invalid += 1
            continue

        total += 1
        levels[level] += 1
        if status >= 500:
            failed_routes[route] += 1

    failures = sum(failed_routes.values())
    return {
        "valid": total,
        "invalid": invalid,
        "levels": dict(sorted(levels.items())),
        "server_errors": failures,
        "error_rate": round(failures / total * 100, 2) if total else None,
        "top_failing_routes": [
            {"route": route, "count": count}
            for route, count in failed_routes.most_common(5)
        ],
    }


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("file")
    args = parser.parse_args()
    with open(args.file, encoding="utf-8") as file:
        report = summarize(file)
    print(json.dumps(report, indent=2, ensure_ascii=False))


if __name__ == "__main__":
    main()
```


La función summarize recibe un iterable de líneas. No realiza operaciones de lectura por sí misma y no depende de un archivo específico. Esta separación hace que el algoritmo pueda reutilizarse en pruebas, un proceso de importación o una CLI.

json.loads interpreta cada línea. Verificamos que sea un diccionario, que contenga los campos esperados y que el timestamp tenga zona horaria. También comprobamos tipos: un booleano no es un código HTTP aunque en Python bool sea una subclase de int. Los errores previstos se capturan individualmente y se incrementa invalid.

Counter representa una colección de claves y frecuencias. Al hacer levels[level] += 1 no necesitamos inicializar manualmente cada nuevo nivel. most_common permite extraer las rutas que más fallaron. El contador de errores y el denominador se calculan sobre los eventos que pasaron la validación.

La tasa es None cuando no existen eventos válidos; JSON la representa como null. Cero por ciento significaría que observamos peticiones válidas y ninguna devolvió 5xx. Null significa que no tenemos denominador. Esta distinción evita transformar ausencia de datos en una falsa señal de disponibilidad.

## 5. Ejecutar y comprobar el resultado

Desde la carpeta del proyecto ejecuta python analyze.py sample.jsonl. Debes obtener valid igual a 4, invalid igual a 1, server_errors igual a 2 y error_rate igual a 50.0. La ruta /tasks aparece con dos errores en la lista de rutas problemáticas.

El script utiliza argparse para recibir el nombre del archivo y un bloque with para cerrar el recurso, incluso si se produce una excepción. El objeto file es iterable, así que no utilizamos read() para cargar todos los eventos simultáneamente.

Esta estrategia limita la memoria relacionada con las líneas, pero no garantiza consumo constante: los contadores aumentan con el número de claves distintas. Por eso es importante que route sea una plantilla de cardinalidad acotada. Una sola línea gigantesca también puede consumir memoria; en una herramienta pública añade límites de tamaño por registro y controles sobre el origen del archivo.

## 6. Probar los casos importantes

Crea test_analyze.py con este código.


```python
import unittest
from analyze import summarize


class SummaryTest(unittest.TestCase):
    def test_sample(self):
        with open("sample.jsonl", encoding="utf-8") as f:
            result = summarize(f)
        self.assertEqual(result["valid"], 4)
        self.assertEqual(result["invalid"], 1)
        self.assertEqual(result["error_rate"], 50.0)
        self.assertEqual(result["top_failing_routes"], [{"route": "/tasks", "count": 2}])

    def test_empty(self):
        self.assertIsNone(summarize([])["error_rate"])

    def test_wrong_types(self):
        self.assertEqual(summarize(["[]", "null", "{}"])["invalid"], 3)


if __name__ == "__main__":
    unittest.main()
```


Ejecuta python -m unittest -v desde log-analyzer. Las tres pruebas deben pasar. La primera comprueba los conteos y la tasa de error con valores conocidos. La segunda evita una división entre cero. La tercera verifica que una estructura JSON válida no equivale necesariamente a un evento válido.

Puedes ampliar las pruebas con estados fuera del rango, zonas horarias ausentes y rutas vacías. También conviene probar que líneas incorrectas rodeadas de eventos válidos no interrumpan el resto del archivo. El objetivo es comprobar el contrato de entrada, no solamente que el código llegue a la última línea.

## 7. Qué medir en un servicio real

Nuestro resumen no distingue ventanas temporales ni latencias. Para un servicio de producción define primero la pregunta: por ejemplo, cuántas respuestas 5xx hubo por minuto, cuál fue el p95 de latencia y qué versión estaba desplegada. Necesitarías campos adicionales, ventanas temporales consistentes y suficientes eventos representativos.

La tasa de errores debe considerar la población correcta. Si el archivo contiene una muestra parcial, si se filtran ciertos tipos de respuesta o si faltan eventos, el porcentaje puede no representar la tasa global. Acompaña los porcentajes con conteos y vigila la tasa de datos inválidos.

Protege la información: no registres secretos, contraseñas, encabezados Authorization, datos de tarjetas ni documentos privados. Define retención, acceso y redacción. No ejecutes comandos construidos a partir de campos de logs. Los registros pueden contener información controlada por terceros, por lo que son datos y no instrucciones.

Para un archivo local, este script ofrece una forma sencilla de entender los fundamentos. Para múltiples servidores, necesitarás un proceso de agregación, correlación por identificadores apropiados y almacenamiento adecuado. Ningún dashboard sustituye una instrumentación que produce datos fiables.

## Conclusión

La observabilidad comienza en el diseño del evento. Al utilizar JSON, iteración por líneas, validación y contadores, podemos convertir datos difíciles de inspeccionar manualmente en señales útiles. El valor de esta herramienta no consiste en generar muchas métricas, sino en responder preguntas concretas y representar la ausencia o invalidez de datos honestamente.

## Referencias

- [Python: módulo json](https://docs.python.org/3/library/json.html)
- [Python: collections y Counter](https://docs.python.org/3/library/collections.html)
- [Python: datetime](https://docs.python.org/3/library/datetime.html)
- [Python: unittest](https://docs.python.org/3/library/unittest.html)
