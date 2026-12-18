---
title: "Limita la memoria de una caché en Python con un presupuesto de bytes"
category: "Programación"
date: "2026-12-18"
excerpt: "Implementa una caché LRU con presupuesto de bytes, reemplazos y pruebas reproducibles."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Una caché limitada a cien entradas puede almacenar cien respuestas pequeñas o cien documentos enormes. El número de claves no describe el coste de los datos. Después de construir [claves distribuidas](/blog/claves-cache-distribuida-python), vamos a controlar otra dimensión: el tamaño del contenido retenido.

## Objetivo y entorno

Necesitas Python 3.11 o posterior. Crea una carpeta con cache.py y test_cache.py. No instalaremos paquetes. La caché acepta claves de texto y respuestas serializadas como bytes; devuelve None cuando no encuentra una clave. Un presupuesto positivo limita la suma de los bytes UTF-8 de las claves y los bytes de las respuestas. No es un límite exacto de memoria del proceso: los objetos, el diccionario y el asignador también consumen memoria.

## Política de expulsión

LRU significa que se elimina primero la entrada utilizada menos recientemente. OrderedDict permite mover una clave al final cuando se consulta y retirar la primera cuando falta espacio. Una entrada grande puede expulsar varias pequeñas. Si una entrada no cabe ni siquiera sola, la rechazamos sin destruir el contenido existente. Al reemplazar una clave descontamos primero su coste anterior. Esta decisión conserva el valor previo cuando el reemplazo resulta demasiado grande; el llamador debe invalidarlo por separado si ya no es válido.

## Implementación

Guarda el siguiente código completo en cache.py.

```python
from collections import OrderedDict

class ByteCache:
    def __init__(self, budget: int):
        if type(budget) is not int or budget < 1:
            raise ValueError("invalid budget")
        self.budget = budget
        self.used = 0
        self.items = OrderedDict()

    def get(self, key: str):
        if key not in self.items:
            return None
        self.items.move_to_end(key)
        return self.items[key]

    def put(self, key: str, value: bytes) -> bool:
        if not isinstance(key, str) or type(value) is not bytes:
            raise TypeError("expected str and bytes")
        size = len(key.encode("utf-8")) + len(value)
        if size > self.budget or size == 0:
            return False
        if key in self.items:
            old = self.items.pop(key)
            self.used -= len(key.encode("utf-8")) + len(old)
        while self.used + size > self.budget:
            k, v = self.items.popitem(last=False)
            self.used -= len(k.encode("utf-8")) + len(v)
        self.items[key] = value
        self.used += size
        return True
```

El contador used mantiene la suma de los tamaños admitidos. Cada inserción válida conserva el invariante `used <= budget`. No contamos caracteres Unicode sino bytes codificados. Los valores son inmutables, de modo que el llamador no puede ampliar un valor después de insertarlo. La entrada de coste cero se rechaza para evitar una política ambigua. El diccionario es interno por contrato: no lo modifiques desde fuera.

## Ejemplo

Abre Python en la carpeta y ejecuta:

```python
from cache import ByteCache
c = ByteCache(6)
c.put("a", b"12")
c.put("b", b"34")
c.get("a")
c.put("c", b"56")
print(c.get("b"), c.used)
```

El resultado esperado es None 6. La consulta de a cambió el orden de uso; b fue expulsada para hacer sitio a c. Un valor vacío es distinto de None, así que comprueba explícitamente el resultado de get.

## Pruebas

Guarda test_cache.py y ejecuta python -m unittest -v.

```python
import unittest
from cache import ByteCache

class CacheTests(unittest.TestCase):
    def test_lru(self):
        c = ByteCache(6)
        c.put("a", b"12")
        c.put("b", b"34")
        c.get("a")
        c.put("c", b"56")
        self.assertIsNone(c.get("b"))
        self.assertEqual(c.used, 6)

    def test_replace(self):
        c = ByteCache(6)
        c.put("a", b"123")
        c.put("a", b"1")
        self.assertEqual(c.used, 2)

    def test_oversize(self):
        c = ByteCache(3)
        c.put("a", b"12")
        self.assertFalse(c.put("a", b"123"))
        self.assertEqual(c.get("a"), b"12")

    def test_unicode(self):
        c = ByteCache(3)
        self.assertTrue(c.put("é", b"x"))
        self.assertEqual(c.used, 3)

if __name__ == "__main__":
    unittest.main()
```

Las pruebas cubren expulsión, reemplazo, rechazo sin pérdida y codificación Unicode. El resultado esperado es cuatro pruebas exitosas. Añade pruebas aleatorias que comparen used con la suma real de los tamaños tras cada operación.

## Rendimiento y seguridad

Las operaciones del diccionario tienen coste promedio constante, pero codificar una clave cuesta tiempo proporcional a su longitud. Una inserción que expulsa k entradas requiere k eliminaciones. El límite de bytes no controla por sí solo el número de objetos ni la memoria temporal de serialización. En producción limita también la longitud de claves, el tamaño de respuestas antes de descargarlas y el número de entradas. No aceptes claves arbitrarias de usuarios sin autorización y cuotas por empresa. Una empresa podría expulsar los datos de todas las demás.

Esta implementación es para un único hilo; las operaciones compuestas no son atómicas. Si compartes la instancia, protege tanto get como put con el mismo bloqueo, sin realizar llamadas de red dentro del bloqueo. No incluye TTL: una política de frescura es independiente de la política de capacidad. Mide memoria real del proceso y tasa de expulsión antes de ajustar el presupuesto. Si los valores son muy grandes, considera no cachearlos o usar almacenamiento externo.

## Diagnóstico y conclusión

Si used parece correcto pero aumenta la memoria residente, revisa referencias externas, objetos temporales y sobrecarga del asignador. Si la tasa de aciertos cae, mide la distribución de tamaños y evita que una sola respuesta monopolice la capacidad. El presupuesto es una herramienta para controlar contenido retenido, no una garantía de memoria total. Combínalo con límites de entradas, expiración y métricas.

## Referencias

- [Python OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict)
- [Python bytes](https://docs.python.org/3/library/stdtypes.html#bytes)
- [Python threading](https://docs.python.org/3/library/threading.html)
