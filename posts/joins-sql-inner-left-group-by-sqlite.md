---
title: "SQL JOIN desde cero: INNER JOIN, LEFT JOIN y GROUP BY con SQLite"
category: "Programación"
date: "2026-12-01"
excerpt: "Aprende SQL JOIN, GROUP BY y agregaciones construyendo un reporte de ventas en SQLite y Python que evita duplicar los ingresos."
published: true
tags: ["SQL", "SQLite", "Python", "Backend", "Tutorial"]
---

Una API que guarda clientes y pedidos necesita algo más que operaciones CRUD. Si quieres responder cuántas compras ha realizado cada cliente, cuánto dinero representan o quién todavía no ha comprado, tendrás que relacionar tablas. SQL permite hacerlo en una sola consulta sin descargar todos los registros y reconstruir las relaciones con bucles en el backend.

Vamos a construir un reporte de ventas usando SQLite y Python. El objetivo es entender **INNER JOIN, LEFT JOIN, GROUP BY, COUNT y SUM** desde sus fundamentos, con datos pequeños que podamos comprobar a mano. Al final tendremos un programa ejecutable, sin dependencias externas, que detecta un error particularmente peligroso en sistemas de facturación: sumar el importe de un pedido más de una vez.

Si ya construiste la [API REST persistente con SQLite](/blog/api-rest-persistente-nodejs-sqlite-tutorial), este ejercicio complementa la parte de consultas. No necesitas haber implementado esa API para seguirlo.

## 1. Una tabla representa una entidad

Imagina una tienda que guarda sus compradores en una tabla llamada customers. Cada cliente tiene un identificador único. Los pedidos pertenecen a un cliente, pero ese cliente puede realizar varias compras o ninguna. Guardar el nombre del comprador en cada pedido repetiría información y complicaría un cambio de nombre. En su lugar, guardamos la clave del cliente.

| customer_id | nombre |
| --- | --- |
| 1 | Ana |
| 2 | Luis |
| 3 | Eva |
| 4 | Mia |

| order_id | customer_id | estado | total en centavos |
| --- | --- | --- | --- |
| 101 | 1 | paid | 12000 |
| 102 | 1 | paid | 8000 |
| 103 | 2 | pending | 5000 |
| 104 | 4 | paid | 12000 |

La columna id de customers es una clave primaria. El campo customer_id de orders es una clave foránea: apunta a una fila concreta de customers. La relación se denomina uno a muchos porque el mismo cliente puede aparecer múltiples veces en orders. Las dos tablas contienen información distinta; no necesitamos duplicar nombres para saber a quién pertenece cada pedido.

Trabajamos con unidades monetarias enteras (centavos), no con números binarios de punto flotante. Por ejemplo, 12000 centavos equivalen a 120 unidades monetarias. En una aplicación de verdad debemos almacenar o determinar también la moneda, aplicar sus reglas de precisión y no sumar monedas diferentes como si fueran iguales.

## 2. Prepara el entorno

Necesitas Python 3.10 o posterior con el módulo sqlite3 disponible. Comprueba ambas cosas:

```bash
python --version
python -c "import sqlite3; print(sqlite3.sqlite_version)"
mkdir sql-joins
cd sql-joins
```

En sistemas donde el ejecutable se llama python3, sustituye python por python3. No necesitas instalar SQLite como servidor ni utilizar pip. Nuestro programa crea una base de datos en memoria, carga cuatro clientes y cuatro pedidos, ejecuta consultas y verifica los resultados. Cada ejecución empieza desde cero, por lo que no modificarás una base de datos real.

La estructura es un único archivo:

```text
sql-joins/
  report.py
```

## 3. INNER JOIN: qué registros coinciden

La consulta INNER del programa combina customers con orders mediante la igualdad entre la clave primaria y la foránea. Los alias c y o son nombres cortos que permiten distinguir las columnas de cada tabla. La condición ON expresa cuándo una pareja de filas debe aparecer en el resultado.

Por cada pedido, la base de datos busca su cliente. Ana aparece dos veces porque tiene dos pedidos. Luis y Mia aparecen una vez. Eva no aparece: no existe un pedido cuyo customer_id sea 3. No hay un error de persistencia; la consulta simplemente exige coincidencia en ambas tablas.

Piensa en el resultado como una fila por pedido, no una fila por cliente. Antes de agregar datos, identifica qué representa una fila del resultado. Esa pregunta permite encontrar muchos errores que una consulta sintácticamente válida no señala.

Utiliza INNER JOIN cuando quieres investigar entidades que realmente tienen una relación: por ejemplo, todos los pedidos con los datos de sus compradores.

## 4. LEFT JOIN: incluir lo que no existe

Si construyes un reporte de clientes, Eva debe aparecer aunque no tenga pedidos. LEFT JOIN conserva todas las filas de la tabla escrita a su izquierda y añade los valores de las filas coincidentes a la derecha. Cuando no existe coincidencia, las columnas de la derecha reciben NULL.

En nuestro reporte solo interesan las compras pagadas. El criterio o.status = ? está dentro de ON. Esto es importante: una condición en WHERE se evalúa sobre las filas resultantes del JOIN; exigir que o.status sea paid en WHERE eliminaría las filas que contienen NULL y también a los clientes sin pedidos pagados.

| cliente | pedidos pagados | ingreso en centavos |
| --- | ---: | ---: |
| Ana | 2 | 20000 |
| Luis | 0 | 0 |
| Eva | 0 | 0 |
| Mia | 1 | 12000 |

Luis sí tiene un pedido, pero no está pagado. Eva no tiene ninguno. El reporte conserva ambos porque la entidad central sigue siendo el cliente. El parámetro ? se completa desde Python mediante una tupla; no construimos texto SQL concatenando datos que podrían venir de un usuario.

## 5. GROUP BY y funciones de agregación

Después del LEFT JOIN, Ana tiene dos filas. Para obtener una fila por cliente necesitamos agrupar por c.id y c.name. El identificador es especialmente importante: dos personas pueden tener el mismo nombre, pero no deben convertirse accidentalmente en el mismo cliente.

COUNT(o.id) cuenta identificadores no nulos, así que Luis y Eva obtienen cero. COUNT(*) contaría también la fila de relleno del LEFT JOIN y mostraría un pedido inexistente para cada uno. SUM suma los importes no nulos; en un grupo sin valores devuelve NULL. COALESCE transforma ese resultado nulo en cero sin modificar los registros originales.

En proyectos que necesitan portabilidad, incluye las columnas seleccionadas que no forman parte de una agregación en GROUP BY, como hacemos aquí. SQLite tolera ciertas columnas sin agrupar, pero confiar en ellas puede generar resultados ambiguos y complicar una futura migración.

## 6. El programa completo

Crea report.py con el código siguiente. Incluimos una tabla adicional llamada order_items para demostrar por qué una consulta que relaciona tres tablas puede producir totales financieros incorrectos.


```python
import sqlite3
from contextlib import closing

SCHEMA = """
PRAGMA foreign_keys = ON;
CREATE TABLE customers (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL
);
CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL REFERENCES customers(id),
    status TEXT NOT NULL CHECK (status IN ('paid', 'pending')),
    total_cents INTEGER NOT NULL CHECK (total_cents >= 0)
);
CREATE INDEX orders_customer_status ON orders(customer_id, status);
CREATE TABLE order_items (
    id INTEGER PRIMARY KEY,
    order_id INTEGER NOT NULL REFERENCES orders(id),
    product TEXT NOT NULL
);
"""

def seed(db):
    db.executescript(SCHEMA)
    with db:
        db.executemany("INSERT INTO customers VALUES (?, ?)",
                       [(1, "Ana"), (2, "Luis"), (3, "Eva"), (4, "Mia")])
        db.executemany("INSERT INTO orders VALUES (?, ?, ?, ?)", [
            (101, 1, "paid", 12000),
            (102, 1, "paid", 8000),
            (103, 2, "pending", 5000),
            (104, 4, "paid", 12000),
        ])
        db.executemany("INSERT INTO order_items VALUES (?, ?, ?)", [
            (1, 101, "Keyboard"), (2, 101, "Cable"),
            (3, 102, "Mouse"), (4, 103, "Hub"), (5, 104, "Monitor"),
        ])

INNER = """
SELECT c.name, o.id, o.status
FROM customers AS c
INNER JOIN orders AS o ON o.customer_id = c.id
ORDER BY c.id, o.id;
"""

REPORT = """
SELECT c.id, c.name,
       COUNT(o.id) AS paid_orders,
       COALESCE(SUM(o.total_cents), 0) AS revenue_cents
FROM customers AS c
LEFT JOIN orders AS o
  ON o.customer_id = c.id AND o.status = ?
GROUP BY c.id, c.name
ORDER BY c.id;
"""

WRONG = """
SELECT SUM(o.total_cents)
FROM orders AS o
JOIN order_items AS i ON i.order_id = o.id
WHERE o.status = 'paid';
"""

FIXED = """
WITH item_counts AS (
    SELECT order_id, COUNT(*) AS items
    FROM order_items
    GROUP BY order_id
)
SELECT SUM(o.total_cents), SUM(COALESCE(i.items, 0))
FROM orders AS o
LEFT JOIN item_counts AS i ON i.order_id = o.id
WHERE o.status = 'paid';
"""

def main():
    with closing(sqlite3.connect(":memory:")) as db:
        seed(db)
        print("INNER JOIN:", db.execute(INNER).fetchall())
        rows = db.execute(REPORT, ("paid",)).fetchall()
        print("REPORT:", rows)
        wrong = db.execute(WRONG).fetchone()[0]
        fixed = db.execute(FIXED).fetchone()
        print("WRONG:", wrong)
        print("FIXED:", fixed)
        assert rows == [(1, "Ana", 2, 20000), (2, "Luis", 0, 0),
                        (3, "Eva", 0, 0), (4, "Mia", 1, 12000)]
        assert wrong == 44000
        assert fixed == (32000, 4)
        assert db.execute("PRAGMA foreign_key_check").fetchall() == []
        print("All checks passed.")

if __name__ == "__main__":
    main()
```


La función seed crea las tres tablas, activa las comprobaciones de claves foráneas en la conexión y carga datos de ejemplo dentro de una transacción. La restricción CHECK evita estados desconocidos y valores monetarios negativos en este modelo simplificado. No es un esquema completo de comercio electrónico: no modelamos reembolsos, impuestos ni descuentos.

El índice orders_customer_status permite que el motor disponga de una estructura útil al buscar pedidos por cliente y estado. No obliga al optimizador a usarla; SQLite decide según la consulta y sus estadísticas. Para una base de datos pequeña, incluso recorrer una tabla puede ser más barato. Puedes estudiar la elección con EXPLAIN QUERY PLAN y el ejemplo de [paginación e índices](/blog/paginacion-cursor-sqlite-nodejs).

La función main ejecuta las cuatro consultas y compara resultados concretos mediante assert. El contexto closing cierra la conexión cuando termina el programa. La conexión a :memory: no escribe archivos ni requiere credenciales.

## 7. Ejecuta y verifica los resultados

```bash
python report.py
```

La salida esperada es:

```text
INNER JOIN: [('Ana', 101, 'paid'), ('Ana', 102, 'paid'), ('Luis', 103, 'pending'), ('Mia', 104, 'paid')]
REPORT: [(1, 'Ana', 2, 20000), (2, 'Luis', 0, 0), (3, 'Eva', 0, 0), (4, 'Mia', 1, 12000)]
WRONG: 44000
FIXED: (32000, 4)
All checks passed.
```

Los tres pedidos pagados suman 32000 centavos. Sin embargo, la consulta WRONG calcula 44000. El siguiente apartado explica exactamente de dónde viene la diferencia. No ejecutamos Python con la opción -O durante esta prueba, porque esa opción elimina las comprobaciones assert. En aplicaciones más grandes conviene usar unittest o un framework que reporte los fallos explícitamente.

## 8. El peligro de duplicar importes

El pedido 101 contiene dos artículos: un teclado y un cable. Al relacionar pedidos y artículos, el pedido 101 produce dos filas. Si seleccionas su importe total en ambas, aparece 12000 dos veces. Los pedidos 102 y 104 proporcionan una fila cada uno. El resultado incorrecto es 12000 + 12000 + 8000 + 12000 = 44000.

No trates de corregirlo con SUM(DISTINCT o.total_cents). Dos pedidos distintos pueden tener el mismo precio, como ocurre con 101 y 104. Eliminar importes iguales también eliminaría dinero legítimo.

La consulta FIXED usa una expresión de tabla común (CTE) llamada item_counts. Primero cuenta artículos por order_id, convirtiendo la tabla de artículos en una relación con como máximo una fila por pedido. Después combina esa relación con orders mediante LEFT JOIN. El importe de cada pedido pagado vuelve a aparecer una sola vez, y podemos calcular simultáneamente el número de artículos. Si un pedido no tiene artículos, COALESCE considera cero para ese conteo.

El resultado contiene un total de 32000 centavos y cuatro artículos pagados. Si deseas que un reporte sin ningún pedido pagado devuelva cero en lugar de NULL, aplica COALESCE también a las dos sumas exteriores. Para obtener solamente ingresos basta consultar orders; no añadas JOIN innecesarios.

## 9. Errores frecuentes y cómo investigarlos

| Síntoma | Posible causa | Qué revisar |
| --- | --- | --- |
| Desaparecen clientes sin compras | INNER JOIN o filtro en WHERE | Preservar la tabla izquierda y colocar el criterio adecuado en ON |
| Se cuenta un pedido inexistente | COUNT(*) después de LEFT JOIN | Contar el identificador del pedido |
| Los ingresos son demasiado altos | Unión con varias filas hijas | Agregar primero por pedido |
| Dos compradores se mezclan | GROUP BY por nombre | Agrupar por identificador único |
| Consultas lentas con muchos datos | Índices inadecuados o demasiadas filas intermedias | Medir, inspeccionar el plan y reducir relaciones innecesarias |

Las claves foráneas no impiden que un pedido tenga muchos artículos; esa multiplicidad es correcta. El problema aparece cuando interpretamos un resultado de varias filas por pedido como si tuviera una sola fila. Un buen caso de prueba incluye un registro sin hijos, uno con varios hijos y dos registros con el mismo nombre o importe.

Si una consulta recibe un identificador desde una API, parametriza los valores y comprueba que el usuario esté autorizado a ver las filas solicitadas. Una consulta correcta desde el punto de vista matemático no garantiza aislamiento entre clientes de un SaaS. En ese contexto, el modelo y los predicados de acceso deben contemplar también el tenant correspondiente.

## Conclusión

Aprender JOIN significa aprender a razonar sobre la granularidad de los datos. INNER JOIN permite exigir coincidencias; LEFT JOIN conserva la entidad principal; GROUP BY resume grupos de filas. Las agregaciones producen números útiles solamente cuando sabemos qué representa cada fila que estamos sumando.

El ejercicio deja un reporte funcional y comprobable. Puedes añadir otro cliente, un pedido sin artículos o un nuevo estado y actualizar las pruebas para confirmar que todavía expresa las reglas de negocio. Si quieres aprender a mantener consistentes esos registros cuando cambian, continúa con el [tutorial de transacciones SQLite](/blog/transacciones-sqlite-nodejs-inventario).

## Referencias oficiales

- [SQLite: SELECT y procesamiento de JOIN](https://www.sqlite.org/lang_select.html)
- [SQLite: funciones de agregación](https://www.sqlite.org/lang_aggfunc.html)
- [Python: módulo sqlite3](https://docs.python.org/3/library/sqlite3.html)
