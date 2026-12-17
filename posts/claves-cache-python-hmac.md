---
title: "Claves de caché con HMAC en Python: protege identificadores y rota secretos"
category: "Programación"
date: "2026-12-17"
excerpt: "Construye claves de caché con HMAC, aislamiento y rotación de secretos mediante Python."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Una clave SHA-256 sin secreto permite que quien observa el almacén pruebe candidatos de baja entropía. Si el identificador es un correo conocido o una búsqueda predecible, basta calcular el mismo hash para comprobar una hipótesis. En el [tutorial anterior](/blog/claves-cache-distribuida-python) construimos claves estables; ahora añadiremos un secreto mediante HMAC. El objetivo no es cifrar respuestas, sino dificultar la comprobación offline de candidatos por alguien que solo conoce las claves almacenadas.

## Entorno y contrato

Usa Python 3.11 o posterior y crea dos archivos, keys.py y test_keys.py. No necesitas Redis ni dependencias externas. Cada clave identifica una empresa y una consulta de catálogo ya normalizada. La empresa procede de una sesión autorizada. El secreto debe generarse con un generador criptográfico y compartirse únicamente entre los procesos autorizados que necesitan producir las mismas claves.

HMAC combina una clave secreta y un mensaje con una función hash. No implementes una construcción propia concatenando el secreto y el mensaje. La biblioteca estándar proporciona una implementación interoperable. Una misma entrada con el mismo secreto produce la misma salida; cambiar el secreto cambia el espacio de claves.

## Implementación

Guarda este código en keys.py.

```python
import hmac
import json

def cache_key(secret: bytes, version: str, tenant: str, query: str) -> str:
    if not isinstance(secret, bytes) or len(secret) < 32:
        raise ValueError("secret must contain at least 32 bytes")
    if version not in ("v1", "v2"):
        raise ValueError("unknown version")
    for value in (tenant, query):
        if not isinstance(value, str) or not 1 <= len(value) <= 512:
            raise ValueError("invalid input")
    payload = json.dumps(
        ["catalog", version, tenant, query],
        ensure_ascii=True, separators=(",", ":")
    ).encode("ascii")
    return f"catalog:{version}:" + hmac.digest(secret, payload, "sha256").hex()
```

El arreglo JSON delimita los campos sin depender de separadores que puedan aparecer dentro de la consulta. La versión forma parte tanto del mensaje como del prefijo. El prefijo permite identificar la política vigente sin revelar el secreto. El límite de longitud reduce el trabajo por solicitud, pero no sustituye cuotas.

Para experimentar, abre Python en la carpeta del proyecto y ejecuta:

```python
import secrets
from keys import cache_key
secret = secrets.token_bytes(32)
a = cache_key(secret, "v1", "shop", "red")
print(a)
print(a == cache_key(secret, "v1", "shop", "red"))
print(a == cache_key(secret, "v1", "other", "red"))
```

Espera una clave con prefijo catalog:v1: y 64 caracteres hexadecimales, seguida de True y False. Si reinicias el intérprete y generas otro secreto, la clave cambia. En producción carga el secreto persistente desde un gestor de secretos; no generes uno por petición ni lo incluyas en el repositorio.

## Pruebas reproducibles

Guarda el siguiente archivo como test_keys.py y ejecuta python -m unittest -v.

```python
import unittest
from keys import cache_key

class KeyTests(unittest.TestCase):
    def setUp(self):
        self.secret = b"a" * 32  # test fixture only

    def test_repeat(self):
        a = cache_key(self.secret, "v1", "shop", "red")
        self.assertEqual(a, cache_key(self.secret, "v1", "shop", "red"))
        self.assertRegex(a, r"^catalog:v1:[0-9a-f]{64}$")

    def test_isolation(self):
        a = cache_key(self.secret, "v1", "shop", "red")
        self.assertNotEqual(a, cache_key(self.secret, "v1", "other", "red"))
        self.assertNotEqual(a, cache_key(self.secret, "v1", "shop", "blue"))

    def test_rotation(self):
        a = cache_key(self.secret, "v1", "shop", "red")
        self.assertNotEqual(a, cache_key(b"b"*32, "v1", "shop", "red"))
        self.assertNotEqual(a, cache_key(self.secret, "v2", "shop", "red"))

    def test_invalid(self):
        for args in [(b"x", "v1", "shop", "red"),
                     (self.secret, "v3", "shop", "red"),
                     (self.secret, "v1", "", "red")]:
            with self.assertRaises(ValueError):
                cache_key(*args)

if __name__ == "__main__":
    unittest.main()
```

Las cuatro pruebas verifican determinismo, separación de empresas y consultas, rotación y rechazo de entradas inválidas. Los secretos repetitivos son exclusivamente fixtures de prueba: su longitud no garantiza entropía.

## Rotación sin confundir versiones

Distribuye el secreto nuevo antes de activar v2. Durante un despliegue gradual, cada proceso escribe únicamente en su versión activa. Una estrategia sencilla es aceptar fallos de caché durante la transición y dejar expirar v1. No necesitas eliminar todas las claves inmediatamente. Si el secreto anterior fue comprometido, no uses lecturas de respaldo con él; revoca su acceso y aplica el procedimiento de incidentes.

Una migración con lectura de respaldo requiere comprobar que la respuesta antigua conserva permisos, esquema y frescura. No copies una entrada antigua con un TTL nuevo sin conocer su edad. Para una caché de catálogo normalmente es más sencillo recalcular desde el origen. Controla la concurrencia para no saturar la base de datos durante el calentamiento.

## Seguridad y rendimiento

HMAC no cifra el contenido ni oculta que dos solicitudes iguales comparten una clave. Tampoco protege frente a un atacante que posee el secreto o puede consultar un oráculo de claves. Evita registrar secretos, consultas sensibles y respuestas privadas. El control de acceso al almacén sigue siendo necesario. Si la respuesta depende de permisos individuales, incluye su contexto autorizado en el contrato o evita cachearla.

Serializar y autenticar un mensaje cuesta tiempo proporcional a sus bytes. La salida tiene tamaño constante; la cardinalidad de las entradas no. Mide latencia y tasa de fallos durante la rotación y limita la capacidad del almacén. Una colisión sigue siendo teóricamente posible.

## Diagnóstico y conclusión

Si dos procesos no comparten entradas, comprueba versión, secreto, normalización y codificación. Nunca imprimas el secreto para diagnosticarlo. Usa vectores de prueba con secretos ficticios para comprobar interoperabilidad. Si recibes ValueError, revisa el contrato de entrada antes de consultar la caché.

HMAC aporta una propiedad concreta frente al hash público: sin el secreto, comprobar candidatos offline resulta más difícil. No sustituye autenticación, expiración ni aislamiento de empresas. Adóptalo cuando el modelo de amenazas lo justifique y documenta la rotación desde el principio.

## Referencias

- [Python hmac](https://docs.python.org/3/library/hmac.html)
- [Python secrets](https://docs.python.org/3/library/secrets.html)
- [RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)
