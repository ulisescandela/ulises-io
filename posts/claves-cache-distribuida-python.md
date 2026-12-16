---
title: "Claves de caché distribuida en Python: codificación estable y espacios de nombres"
category: "Programación"
date: "2026-12-16"
excerpt: "Construye claves deterministas para una caché multiempresa con JSON, SHA-256 y pruebas reproducibles."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Una caché local puede usar una tupla como clave. Cuando dos procesos comparten una caché externa, necesitan acordar una representación que no dependa de la memoria ni del proceso que la produjo. En este tutorial construiremos una función determinista para un catálogo multiempresa, sin instalar Redis ni paquetes externos. El resultado se puede usar como identificador en un almacén de claves y valores.

## Contrato y entorno

Necesitas Python 3.11 o posterior. Crea una carpeta con dos archivos: cache_keys.py y test_cache_keys.py. El catálogo acepta un identificador de empresa, un recurso y filtros de texto. El orden de los filtros no importa; sus valores sí. La identidad de empresa debe venir de una sesión autenticada y autorizada, nunca de un encabezado arbitrario del cliente. El ejemplo no implementa autenticación.

En el [tutorial anterior](/blog/claves-cache-python-filtros) normalizamos filtros para una caché local. Aquí resolvemos otro problema: serializar una identidad ya normalizada de forma estable. No uses hash() para ello: Python aleatoriza el hash de cadenas entre procesos por defecto. Tampoco concatenes campos con dos puntos sin escapar: los límites entre campos podrían resultar ambiguos.

## Implementación

Guarda el siguiente código en cache_keys.py.

```python
import hashlib
import json

def cache_key(tenant: str, resource: str, filters: dict[str, str]) -> str:
    for value in (tenant, resource):
        if not isinstance(value, str) or not 1 <= len(value) <= 128:
            raise ValueError("invalid scope")
    if not isinstance(filters, dict) or len(filters) > 32:
        raise ValueError("invalid filters")
    for k, v in filters.items():
        if not isinstance(k, str) or not isinstance(v, str):
            raise ValueError("filters must be strings")
        if not 1 <= len(k) <= 128 or len(v) > 512:
            raise ValueError("filter too large")
    payload = json.dumps(
        [tenant, resource, filters],
        sort_keys=True, ensure_ascii=True, separators=(",", ":")
    ).encode("ascii")
    return "catalog:v1:" + hashlib.sha256(payload).hexdigest()

if __name__ == "__main__":
    print(cache_key("shop-a", "products", {"locale": "es", "page": "1"}))
```

La lista exterior conserva el orden de empresa y recurso; sort_keys ordena las claves del diccionario. Los separadores explícitos evitan diferencias de espacios y ensure_ascii fija el tratamiento de caracteres Unicode. SHA-256 produce un identificador hexadecimal de longitud fija. El prefijo identifica el contrato y su versión, no la empresa.

Ejecuta python cache_keys.py dos veces en procesos independientes. Debes obtener la misma cadena de 75 caracteres. Cambia shop-a por shop-b y el resultado esperado es diferente. No hace falta un servidor para comprobar esta propiedad.

## Pruebas reproducibles

Guarda el siguiente bloque en test_cache_keys.py y ejecuta python -m unittest -v.

```python
import unittest
from cache_keys import cache_key

class KeyTests(unittest.TestCase):
    def test_order(self):
        self.assertEqual(cache_key("a", "p", {"x":"1","y":"2"}),
                         cache_key("a", "p", {"y":"2","x":"1"}))
    def test_scope(self):
        self.assertNotEqual(cache_key("a", "p", {}), cache_key("b", "p", {}))
        self.assertNotEqual(cache_key("a", "p", {}), cache_key("a", "q", {}))
    def test_boundaries(self):
        self.assertNotEqual(cache_key("a:b", "c", {}), cache_key("a", "b:c", {}))
    def test_invalid(self):
        for filters in ({"x": 1}, {"x": "a"*513}):
            with self.assertRaises(ValueError):
                cache_key("a", "p", filters)
    def test_format(self):
        self.assertRegex(cache_key("a", "p", {}), r"^catalog:v1:[0-9a-f]{64}$")

if __name__ == "__main__":
    unittest.main()
```

Las cinco pruebas comprueban equivalencia, separación de recursos y empresas, límites entre campos, rechazo de entradas y formato. Para comprobar estabilidad entre procesos, ejecuta también python cache_keys.py con PYTHONHASHSEED=1 y PYTHONHASHSEED=2 en una terminal compatible con esa sintaxis; las salidas deben coincidir.

## Seguridad y evolución

El hash no cifra datos ni sustituye autorización. No guardes respuestas privadas bajo una clave compartida si dependen de permisos individuales. Incluye una identidad de usuario o una versión de política cuando sea necesario, o evita cachear esas respuestas. Los filtros de baja entropía pueden adivinarse; no incluyas contraseñas ni tokens. Restringe el acceso al almacén y evita registrar datos sensibles.

Los límites de tamaño reducen el trabajo por solicitud, pero no impiden que un atacante genere muchas claves distintas. Combina cuotas, límites de frecuencia, capacidad y TTL. Ordenar n filtros cuesta O(n log n) comparaciones; serializar y calcular el hash requiere trabajo proporcional a los bytes procesados, además del costo de comparar cadenas. Mide antes de optimizar.

Si cambia el contrato, utiliza un prefijo v2. Durante un despliegue gradual, los procesos antiguos y nuevos no compartirán entradas incompatibles. Esto aumenta temporalmente los fallos de caché; permite que las claves anteriores expiren con un TTL razonable. No borres indiscriminadamente una caché compartida.

## Limitaciones y conclusión

Este formato es determinista para los tipos restringidos del ejemplo. No es un estándar universal de JSON canónico entre lenguajes. Si otro servicio escribe claves, acuerda una especificación de bytes y vectores de prueba. Unicode visualmente equivalente puede tener representaciones distintas; normaliza solo cuando el contrato de negocio lo permita. El hash tiene una probabilidad de colisión no nula, aunque extremadamente pequeña para este uso.

Una clave estable resuelve identidad, no frescura. Combínala con el [TTL monotónico](/blog/cache-ttl-python-monotonic) para cachés locales y una política de expiración apropiada en el almacén distribuido.

## Referencias

- [Python json](https://docs.python.org/3/library/json.html)
- [Python hashlib](https://docs.python.org/3/library/hashlib.html)
- [Modelo de datos de Python](https://docs.python.org/3/reference/datamodel.html#object.__hash__)
