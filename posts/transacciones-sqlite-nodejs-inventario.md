---
title: "Transacciones SQL con Node.js y SQLite: cómo evitar inventarios negativos"
category: "Programación"
date: "2026-11-28"
excerpt: "Construye una reserva de inventario con BEGIN IMMEDIATE, COMMIT, ROLLBACK, restricciones SQL y pruebas que detectan escrituras parciales."
published: true
tags: ["Node.js", "SQLite", "SQL", "Bases de Datos", "Tutorial"]
---

Imagina una tienda con cinco unidades de un producto. Un cliente solicita dos unidades. El backend reduce el inventario y luego intenta crear un pedido. La segunda operación falla porque el identificador del pedido ya existe. Si cada consulta se confirma de forma independiente, ahora hay tres unidades disponibles y ningún pedido nuevo que explique qué pasó con las otras dos.

El problema tiene una solución que sigue siendo esencial aunque utilices un ORM o un sistema distribuido: la transacción. En este sexto capítulo de Backend Engineering from Scratch vamos a implementar una reserva pequeña con SQLite y a provocar errores controlados para comprender cómo se protege el estado.

## 1. La invariant del negocio

El inventario debe ser un entero no negativo y cada reserva realizada debe quedar representada por un pedido. Expresado como una regla simple, la suma de unidades disponibles y reservadas debe mantenerse constante mientras no haya entradas o cancelaciones.

Una respuesta HTTP correcta no basta para garantizar esa regla. La base de datos también tiene que impedir que una operación parcialmente completada deje información inconsistente.

| Acción | Inventario | Pedidos |
|---|---:|---:|
| Estado inicial | 5 | 0 |
| Reserva de 2 confirmada | 3 | 1 |
| Reserva de 4 rechazada | 3 | 1 |
| Reserva de 1 con referencia repetida | 3 | 1 |
| Reserva final de 3 | 0 | 2 |

El tercer y cuarto pasos son especialmente interesantes. El tercero rechaza antes de insertar; el cuarto debe deshacer un cambio que ya ocurrió dentro de la transacción.

## 2. Comprender ACID sin memorizar siglas

Atomicidad significa que las modificaciones de una transacción se confirman como una unidad. Si la reserva necesita dos escrituras, ninguna debe quedar aplicada por separado. Consistencia significa que las reglas que hemos expresado mediante restricciones y lógica se preservan. No es magia: la base de datos no puede adivinar todas las reglas del negocio.

Aislamiento define cómo interactúan transacciones concurrentes. No queremos que dos compradores usen el mismo inventario como si fuera exclusivamente suyo. Durabilidad se refiere a conservar las operaciones confirmadas conforme a las garantías y configuración de almacenamiento. Un ejercicio en memoria demuestra reglas y atomicidad, pero no demuestra supervivencia a un apagón.

SQLite utiliza transacciones incluso para operaciones individuales; iniciar una transacción explícita nos permite agrupar varias sentencias. Los comandos que necesitamos son BEGIN, COMMIT y ROLLBACK. BEGIN IMMEDIATE intenta adquirir la capacidad de escritura al iniciar, en vez de esperar a una actualización posterior.

## 3. Preparar el entorno

Usa Node.js 24 y su módulo integrado node:sqlite. Crea una carpeta transaction-demo y un archivo demo.cjs. No necesitas usuarios reales, un servidor web ni una cuenta de pagos. La reserva es una operación local y su resultado se comprueba con assert.

Copia todo el programa:


```javascript
const { DatabaseSync } = require('node:sqlite');
const assert = require('node:assert/strict');
const db = new DatabaseSync(':memory:');
db.exec(`
  PRAGMA foreign_keys = ON;
  CREATE TABLE products (
    id INTEGER PRIMARY KEY, stock INTEGER NOT NULL CHECK(stock >= 0)
  );
  CREATE TABLE orders (
    id INTEGER PRIMARY KEY, product_id INTEGER REFERENCES products(id) NOT NULL,
    quantity INTEGER NOT NULL CHECK(quantity > 0),
    reference TEXT NOT NULL UNIQUE
  );
  INSERT INTO products VALUES (1, 5);
`);
const decrement = db.prepare(`
  UPDATE products SET stock = stock - ?
  WHERE id = ? AND stock >= ?
`);
const addOrder = db.prepare(`
  INSERT INTO orders(product_id, quantity, reference) VALUES (?,?,?)
`);
function reserve(productId, quantity, reference) {
  if (!Number.isSafeInteger(quantity) || quantity < 1)
    throw new Error('Invalid quantity');
  db.exec('BEGIN IMMEDIATE');
  try {
    const result = decrement.run(quantity, productId, quantity);
    if (result.changes !== 1) throw new Error('Unavailable');
    const order = addOrder.run(productId, quantity, reference);
    db.exec('COMMIT');
    return Number(order.lastInsertRowid);
  } catch (error) {
    db.exec('ROLLBACK');
    throw error;
  }
}
const stock = () => db.prepare('SELECT stock FROM products WHERE id = 1').get().stock;
const orderCount = () => db.prepare('SELECT COUNT(*) AS n FROM orders').get().n;
assert.equal(reserve(1, 2, 'order-1'), 1);
assert.equal(stock(), 3);
assert.throws(() => reserve(1, 4, 'order-2'), /Unavailable/);
assert.equal(stock(), 3);
assert.throws(() => reserve(1, 1, 'order-1'), /UNIQUE/);
assert.equal(stock(), 3);
assert.equal(orderCount(), 1);
assert.equal(reserve(1, 3, 'order-3'), 2);
assert.equal(stock(), 0);
assert.equal(orderCount(), 2);
console.log({ stock: stock(), orders: orderCount() });
db.close();
```


Ejecuta node demo.cjs. El resultado esperado es un objeto con stock: 0 y orders: 2. Si una regla falla, assert interrumpe la ejecución y muestra qué expectativa no se cumplió.

## 4. Por qué UPDATE condicional es fundamental

Un enfoque ingenuo sería ejecutar un SELECT, guardar el stock en una variable JavaScript y restarlo mediante otro UPDATE. Con varias conexiones, la lectura podría dejar de representar el estado actual antes de la escritura. Comprobar en JavaScript y después escribir no es por sí solo una garantía.

Nuestro UPDATE incluye la disponibilidad en su propia condición: modifica la fila únicamente cuando stock es mayor o igual a la cantidad. El número de filas afectadas indica si fue posible realizar la reserva. Si el producto no existe o no hay suficiente inventario, se lanza un error y se efectúa rollback.

La restricción CHECK complementa esta condición. Protege contra otras consultas que podrían intentar introducir números negativos. Las restricciones de integridad son una segunda línea de defensa cuando otro módulo o proceso escribe en la misma tabla.

## 5. Provocar un error entre las dos escrituras

Observa la reserva con la referencia order-1 repetida. Primero cumple la condición de stock suficiente y el motor realiza la resta dentro de la transacción. Después, el INSERT viola UNIQUE. El bloque catch ejecuta ROLLBACK. Por tanto, el inventario vuelve al valor anterior y el número de pedidos no cambia.

Este es el caso que distingue una prueba de transacción útil de una prueba que solamente comprueba el camino exitoso. En un sistema real, la segunda escritura podría fallar por una restricción, un error de aplicación o falta de espacio; el contrato debe contemplar qué sucede con las modificaciones anteriores.

El BEGIN está fuera del bloque try porque si no se logra iniciar la transacción no hay una transacción propia que deshacer. En una aplicación extensa, también conviene tratar cuidadosamente errores de rollback y conservar la causa original para diagnóstico.

## 6. Concurrencia y SQLite

Una base SQLite puede tener múltiples lectores, pero solo un escritor a la vez. BEGIN IMMEDIATE ayuda a definir cuándo se solicita ese acceso. Con varias conexiones la base puede devolver SQLITE_BUSY si el recurso está ocupado. Configura tiempos de espera acotados, reintentos controlados en operaciones apropiadas y métricas para observar contención.

No coloques una llamada HTTP remota ni un await de varios segundos entre BEGIN y COMMIT. Estarías ampliando la ventana de bloqueo y dependiendo de otro sistema que no comparte la transacción. Mantén las transacciones locales cortas y ejecuta acciones externas mediante un flujo explícito que considere reintentos y reconciliación.

Para probar concurrencia de verdad hace falta más de una conexión al mismo archivo temporal. Nuestro ejercicio opera en memoria y una conexión; verifica rollback y reglas de stock, no simula todas las carreras de producción. Una prueba adicional podría iniciar dos procesos que intenten reservar la última unidad, comprobar el retorno de cada uno y verificar el estado final. Nunca hagas esta prueba contra el archivo de una tienda real.

## 7. Aplicar el patrón a otros dominios

Las mismas ideas aparecen al reservar entradas, consumir créditos de una cuenta SaaS, mover cantidades entre registros o crear un documento acompañado de su auditoría. Diseña primero qué modificaciones pertenecen a una misma unidad lógica y luego comprueba que todas participan realmente en la transacción.

Para sistemas con servicios independientes no existe automáticamente una transacción SQLite que incluya las llamadas de red. Un proveedor de pagos puede confirmar una operación mientras tu base local está indisponible. Hay que diseñar estados de negocio y reconciliación, no prometer atomicidad que la arquitectura no proporciona.

## Conclusión

Una transacción protege el estado cuando una operación necesita varias escrituras inseparables. El UPDATE condicional, las restricciones y la prueba de una segunda escritura fallida son tres mecanismos complementarios. El objetivo no es hacer que el camino exitoso funcione una vez; es preservar la regla incluso cuando algo falla.

## Referencias

- [SQLite: Transaction Control](https://www.sqlite.org/lang_transaction.html)
- [Node.js: SQLite](https://nodejs.org/api/sqlite.html)
