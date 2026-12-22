---
title: "Cuotas de caché por tenant en Python"
category: "Programación"
date: "2026-12-22"
excerpt: "Implementa una caché LRU con límites globales y por cliente, aislamiento y pruebas reproducibles."
published: true
tags: ["Python", "Backend", "Tutorial"]
---

Una caché compartida por varios clientes puede tener una tasa de aciertos excelente y aun así perjudicar a una empresa pequeña. Basta con que otra empresa recorra miles de claves diferentes para expulsar resultados útiles. En el [capítulo anterior](/blog/cache-python-admision-coste) estudiamos el coste de carga; hoy separamos capacidad global y capacidad por cliente.

## Objetivo y preparación

Construiremos una caché síncrona con dos límites: capacidad total y cuota máxima por tenant. Necesitas Python 3.11 o posterior. Crea un directorio con dos archivos, cache.py y test_cache.py. No necesitas Redis ni instalar paquetes. Un tenant representa una organización autenticada, no un identificador arbitrario enviado por el navegador.

Una cuota es un techo, no una reserva. Si la capacidad global es cuatro y la cuota es dos, un cliente puede almacenar dos resultados como máximo. Tres clientes todavía pueden competir por cuatro espacios. No prometemos que cada cliente tenga dos espacios garantizados. Esta distinción es importante cuando diseñas contratos de servicio.

## Diseño e implementación

Usaremos dos índices ordenados: uno global con parejas de tenant y clave, y otro por tenant con sus claves. Ambos ordenan desde el elemento menos reciente hasta el más reciente. Una entrada existe en ambos índices o en ninguno. Al acertar movemos la entrada al final de ambos. Al fallar cargamos el resultado antes de expulsar nada. Si el tenant alcanzó su cuota, expulsamos su entrada más antigua; si todavía falta capacidad global, expulsamos la más antigua de todo el sistema.

Guarda en cache.py:

```python
from collections import OrderedDict

class TenantCache:
    def __init__(self, capacity, quota):
        if not 1 <= quota <= capacity:
            raise ValueError("invalid limits")
        self.capacity = capacity
        self.quota = quota
        self.data = OrderedDict()
        self.tenants = {}

    def _remove(self, pair):
        tenant, key = pair
        del self.data[pair]
        bucket = self.tenants[tenant]
        del bucket[key]
        if not bucket:
            del self.tenants[tenant]

    def get(self, tenant, key, load):
        pair = (tenant, key)
        if pair in self.data:
            self.data.move_to_end(pair)
            self.tenants[tenant].move_to_end(key)
            return self.data[pair]
        value = load(tenant, key)
        bucket = self.tenants.get(tenant)
        if bucket is not None and len(bucket) >= self.quota:
            self._remove((tenant, next(iter(bucket))))
        if len(self.data) >= self.capacity:
            self._remove(next(iter(self.data)))
        self.data[pair] = value
        self.tenants.setdefault(tenant, OrderedDict())[key] = None
        return value
```

El método privado de eliminación mantiene ambos índices sincronizados. Cuando desaparece la última entrada de una organización eliminamos también su índice; de otro modo, una sucesión de clientes distintos podría dejar metadatos sin límite aunque la caché principal estuviera acotada. La clave compuesta evita confundir dos resultados que comparten un identificador local. El valor None es válido porque comprobamos pertenencia y no veracidad.

## Ejemplo y ejecución

Abre Python en el directorio del proyecto. Importa TenantCache desde cache. Crea una instancia con capacidad cuatro y cuota dos. Llama a get con tenant a y claves x, y, z, usando como cargador una función lambda t,k:k. El resultado esperado es que solo queden y y z para a. Añade dos claves del tenant b. La caché queda llena. Si b pide otra clave, se expulsa primero una entrada de b, no una de a. Si llega un tercer tenant c, la política global puede expulsar una entrada de a o b según recencia.

## Pruebas reproducibles

Guarda en test_cache.py:

```python
import unittest
from cache import TenantCache

class Tests(unittest.TestCase):
    def test_isolation(self):
        c = TenantCache(4, 2)
        self.assertEqual(c.get("a", "x", lambda t,k:t), "a")
        self.assertEqual(c.get("b", "x", lambda t,k:t), "b")

    def test_quota(self):
        c = TenantCache(4, 2)
        for k in "xyz":
            c.get("a", k, lambda t,k:k)
        self.assertEqual(list(c.data), [("a","y"), ("a","z")])

    def test_global(self):
        c = TenantCache(2, 2)
        for t in "abc":
            c.get(t, "x", lambda t,k:t)
        self.assertNotIn("a", c.tenants)
        self.assertEqual(len(c.data), 2)

    def test_recency(self):
        c = TenantCache(4, 2)
        for k in "xyxz":
            c.get("a", k, lambda t,k:k)
        self.assertNotIn(("a","y"), c.data)

    def test_failure(self):
        c = TenantCache(1, 1)
        c.get("a", "x", lambda t,k:None)
        def fail(t,k):
            raise RuntimeError("offline")
        with self.assertRaises(RuntimeError):
            c.get("b", "x", fail)
        self.assertIn(("a","x"), c.data)
```

Ejecuta python -m unittest -v. Espera cinco pruebas exitosas. La prueba de aislamiento comprueba que una clave local idéntica no cruza organizaciones. La prueba de cuota fuerza una expulsión local. La global comprueba también que no quedan índices vacíos. La de recencia distingue FIFO de LRU. La de fallo comprueba que una excepción del origen no destruye una entrada válida.

## Rendimiento y seguridad

Cada operación de índice tiene coste promedio constante para claves de tamaño acotado. Una carga puede expulsar como máximo una entrada con estos límites fijos: si la expulsión local libera espacio, ya no hace falta la global. Los índices duplican referencias a claves, no los valores. El espacio es proporcional a la capacidad, pero no representa un límite de bytes. Para objetos grandes necesitas además un presupuesto de memoria.

La identidad del tenant debe derivarse de una sesión validada. Comprueba autorización antes de consultar la caché e incluye los filtros y permisos relevantes en la clave. No registres valores privados. Una cuota de almacenamiento no limita llamadas al origen: un atacante puede generar fallos continuamente. Combina con límites de solicitudes y concurrencia. Este código es síncrono y no seguro para acceso concurrente; tampoco tiene TTL ni invalidación. No lo compartas entre hilos sin diseñar sincronización y coordinación de cargas.

## Cómo evaluar la política

Reproduce la misma secuencia de solicitudes con LRU global y con cuotas. Mide aciertos y cargas por tenant, además del total. Una mejora agregada puede ocultar una regresión para un cliente pequeño. No uses identificadores de clientes como etiquetas ilimitadas en un sistema de métricas; agrega por grupos o utiliza trazas controladas. Una cuota demasiado baja desperdicia capacidad cuando hay pocos clientes activos. Una cuota demasiado alta apenas protege frente a contaminación. Si necesitas reservas garantizadas, utiliza particiones o una política explícita de reparto; este ejemplo no ofrece esa garantía.

## Conclusión

Los límites globales protegen al proceso y los límites locales reducen la concentración de entradas. Mantener ambas decisiones separadas permite ajustar la política sin confundir aislamiento de claves con equidad de recursos.

Referencias oficiales: [OrderedDict](https://docs.python.org/3/library/collections.html#collections.OrderedDict) y [unittest](https://docs.python.org/3/library/unittest.html).
