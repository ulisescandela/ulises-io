---
title: "Decide qué respuestas HTTP almacenar en caché con Python"
category: "Programación"
date: "2026-12-29"
excerpt: "Construye una política conservadora de admisión para una caché HTTP compartida con Python y pruebas reproducibles."
published: true
tags: ["Python", "Backend", "HTTP", "Tutorial"]
---

Una caché rápida puede ser un problema si guarda información que nunca debió conservar. Después de [separar variantes con Vary](/blog/cache-http-vary-python), conviene distinguir admisión, frescura y reutilización. En este tutorial construiremos una política conservadora para una caché compartida de respuestas públicas de una API.

## Objetivo y entorno

Necesitas Python 3.10 o posterior y una terminal. No instalaremos dependencias ni levantaremos un servidor. El proyecto tiene dos archivos, policy.py y test_policy.py. La función recibe metadatos de una respuesta ya obtenida y devuelve una decisión con un motivo. No almacena cuerpos ni realiza peticiones: es una pieza funcional que puedes integrar antes de insertar una entrada en una caché.

## Tres decisiones diferentes

La admisión pregunta si podemos guardar la respuesta. La frescura pregunta cuánto tiempo podemos reutilizarla sin consultar al origen. La validación pregunta si una copia existente sigue siendo válida. Una respuesta admitida no es necesariamente fresca. Una respuesta con no-cache puede ser almacenable según HTTP, pero requiere validación antes de reutilizarse; nuestra implementación la rechaza deliberadamente. No-store prohíbe almacenar; private restringe el almacenamiento compartido. No confundas estas directivas.

Nuestro contrato acepta únicamente GET, estado 200, una política explícita public y max-age positivo. Rechazamos solicitudes con credenciales, cookies o rangos y respuestas con cookies o variantes. No es una implementación general de RFC 9111: es una lista de admisión estricta para un servicio controlado.

## Implementación

Guarda lo siguiente como policy.py:

```python
from dataclasses import dataclass
import re

@dataclass(frozen=True)
class Decision:
    store: bool
    reason: str

def decide(method, status, request, response):
    req = {k.lower(): v for k, v in request.items()}
    res = {k.lower(): v for k, v in response.items()}
    if method != "GET" or status != 200:
        return Decision(False, "unsupported")
    if any(k in req for k in ("authorization", "cookie", "range")):
        return Decision(False, "sensitive-request")
    if any(k in res for k in ("set-cookie", "vary", "content-range")):
        return Decision(False, "unsupported-response")
    # Deliberately accept only a narrow, unambiguous policy.
    if req.get("cache-control") or req.get("pragma"):
        return Decision(False, "request-policy")
    raw = res.get("cache-control", "")
    parts = [p.strip().lower() for p in raw.split(",")]
    if len(parts) != 2 or parts.count("public") != 1:
        return Decision(False, "policy")
    age = next(p for p in parts if p != "public")
    if not re.fullmatch(r"max-age=[0-9]{1,9}", age):
        return Decision(False, "policy")
    if int(age.split("=")[1]) == 0:
        return Decision(False, "zero-lifetime")
    return Decision(True, "candidate")
```

La normalización de nombres permite recibir encabezados con distintas mayúsculas. El conjunto de directivas permitido es intencionalmente pequeño: una extensión desconocida, un valor entre comillas o una directiva repetida producen rechazo. El límite de nueve dígitos evita convertir enteros arbitrariamente grandes. El resultado candidate significa candidato, no autorización para servirlo indefinidamente.

## Pruebas reproducibles

Guarda test_policy.py:

```python
import unittest
from policy import decide

class PolicyTests(unittest.TestCase):
    def test_public(self):
        self.assertTrue(decide("GET", 200, {},
            {"Cache-Control": "public, max-age=60"}).store)

    def test_rejections(self):
        good = {"Cache-Control": "public, max-age=60"}
        cases = [
            ("POST", 200, {}, good),
            ("GET", 206, {}, good),
            ("GET", 200, {"Cookie": "session=x"}, good),
            ("GET", 200, {"Authorization": "Bearer x"}, good),
            ("GET", 200, {}, {**good, "Set-Cookie": "id=x"}),
            ("GET", 200, {}, {**good, "Vary": "Accept-Language"}),
            ("GET", 200, {}, {"Cache-Control": "private, max-age=60"}),
            ("GET", 200, {}, {"Cache-Control": "public, max-age=0"}),
            ("GET", 200, {}, {"Cache-Control": "public, max-age=60, no-store"}),
            ("GET", 200, {}, {"Cache-Control": "public, max-age=60, max-age=90"}),
        ]
        for method, status, req, res in cases:
            with self.subTest(req=req, res=res, status=status):
                self.assertFalse(decide(method, status, req, res).store)

if __name__ == "__main__":
    unittest.main()
```

Ejecuta `python -m unittest -v`. El resultado esperado es que pasen dos métodos de prueba, uno de ellos con diez subcasos. No necesitas conexión a internet. Cambia max-age a cero en el caso positivo y comprueba que la prueba falla; después restaura el valor. Así verificas que la prueba detecta una regresión real.

## Integración y errores frecuentes

Invoca decide después de recibir los encabezados y antes de insertar el cuerpo. Si store es falso, entrega la respuesta al solicitante sin guardarla en la caché compartida. Si es verdadero, aplica además un presupuesto de bytes, una clave que incluya origen y URL completa, y el cálculo de edad de HTTP. No reinicies el tiempo de frescura al recibir una respuesta que ya tiene Age. Consulta el [capítulo de frescura](/blog/cache-http-frescura-python) para ese cálculo.

El ejemplo supone encabezados previamente validados y sin duplicados ambiguos. Un diccionario puede perder líneas repetidas: el adaptador HTTP debe combinar correctamente Cache-Control y rechazar entradas ambiguas antes de llamar a la función. Tampoco basta con buscar Authorization: una API puede personalizar por otros encabezados o por parámetros de URL. Restringe esta política a rutas públicas explícitamente autorizadas. Nunca registres tokens o cookies al contabilizar los motivos de rechazo.

## Rendimiento y límites

El coste es lineal en el tamaño de los encabezados recibidos. Limita ese tamaño en la capa de transporte. Un rechazo puede incrementar las consultas al origen, pero evita asumir que una respuesta desconocida es segura. Mide candidatos, rechazos por motivo, aciertos efectivos y bytes retenidos por separado. No uses el número de candidatos como tasa de aciertos.

Esta política no admite respuestas 304, cachés privadas, s-maxage, Expires, variantes ni almacenamiento heurístico. Para soportarlos, implementa sus reglas explícitamente y añade pruebas antes de ampliar la lista de admisión. La conclusión es sencilla: decide primero si debes guardar una respuesta, y solo después cuánto tiempo conservarla y cómo reutilizarla.

## Referencias

- [RFC 9111, sección 3: almacenamiento](https://www.rfc-editor.org/rfc/rfc9111.html#section-3)
- [RFC 9111, sección 5.2: Cache-Control](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.2)
- [Python unittest](https://docs.python.org/3/library/unittest.html)
