---
title: "Idempotencia en una API REST: evita pedidos duplicados con Node.js y SQLite"
category: "Programación"
date: "2026-11-29"
excerpt: "Aprende por qué un timeout no implica que una operación haya fallado. Implementa claves de idempotencia, huellas de solicitudes y transacciones."
published: true
tags: ["Node.js", "SQLite", "Backend", "Arquitectura", "Tutorial"]
---

Un cliente pulsa Comprar. El backend crea un pedido y confirma la transacción, pero la conexión se interrumpe antes de devolver la respuesta. El cliente no sabe si el pedido existe. Si repite exactamente la misma solicitud y el servidor crea otro pedido, tendremos dos operaciones de negocio cuando el usuario solamente quiso una.

Este escenario aparece en tiendas, plataformas de reservas y productos SaaS. La pregunta no es cómo garantizar que la red nunca falle, sino cómo hacer que el sistema se comporte correctamente cuando falla. En el séptimo capítulo de Backend Engineering from Scratch estudiaremos la idempotencia de una operación que crea pedidos locales.

## 1. Qué significa idempotente

Una operación es idempotente respecto de su efecto previsto cuando repetirla no cambia dicho efecto después de la primera ejecución. Por ejemplo, establecer el estado completed de una tarea a true repetidamente deja el mismo estado final. Incrementar un contador en uno, en cambio, produce un resultado diferente cada vez.

RFC 9110 define la semántica de los métodos HTTP, incluyendo GET, PUT y DELETE como idempotentes en su efecto previsto. Eso no implica que todas las respuestas HTTP sean idénticas: un DELETE inicial puede devolver éxito y otro posterior indicar que el recurso ya no existe. POST no es idempotente por definición, pero podemos diseñar un contrato de aplicación que le otorgue esa propiedad para una operación determinada.

## 2. Una identidad para la intención del cliente

El cliente genera una clave aleatoria antes de enviar la operación. Si pierde la respuesta, reutiliza exactamente esa clave al reintentar. Si desea crear otro pedido legítimo, genera otra clave. El servidor conserva un resultado asociado a esa identidad.

| Situación | Comportamiento esperado |
|---|---|
| Primera solicitud con clave A | Crear pedido y guardar resultado |
| Repetición de A y mismos datos | Recuperar resultado original |
| Repetición de A con otros datos | Rechazar con conflicto |
| Nueva clave B | Evaluar una operación nueva |

La clave no identifica al usuario. Debe tener un ámbito explícito. En nuestro modelo es la pareja (owner_id, key). Para aplicaciones que comparten una tabla de idempotencia entre distintos endpoints conviene incorporar también el tipo de operación. Una clave utilizada por un usuario no debe permitir recuperar una respuesta privada de otro.

## 3. Crear un proyecto ejecutable

Utiliza Node.js 24 con node:sqlite. Crea una carpeta idempotency-demo y un archivo demo.cjs. No hay dependencias externas ni proveedor de pagos: el ejemplo crea pedidos en la misma base de datos SQLite. Su finalidad es demostrar cómo se conserva una identidad de operación de manera atómica.

Copia el archivo completo.


```javascript
const { DatabaseSync } = require('node:sqlite');
const { createHash } = require('node:crypto');
const assert = require('node:assert/strict');
const db = new DatabaseSync(':memory:');
db.exec(`
  CREATE TABLE orders (
    id INTEGER PRIMARY KEY, owner_id INTEGER NOT NULL,
    sku TEXT NOT NULL, quantity INTEGER NOT NULL
  );
  CREATE TABLE requests (
    owner_id INTEGER NOT NULL, key TEXT NOT NULL,
    fingerprint TEXT NOT NULL, response TEXT NOT NULL,
    PRIMARY KEY(owner_id, key)
  );
`);
const lookup = db.prepare('SELECT * FROM requests WHERE owner_id = ? AND key = ?');
function createOrder(ownerId, key, body) {
  if (typeof key !== 'string' || !/^[a-zA-Z0-9_-]{16,100}$/.test(key) ||
      typeof body?.sku !== 'string' || !/^[a-zA-Z0-9_-]{1,40}$/.test(body.sku) ||
      !Number.isInteger(body.quantity) || body.quantity < 1 || body.quantity > 100)
    throw new Error('Invalid request');
  const { sku, quantity } = body;
  const fingerprint = createHash('sha256')
    .update(JSON.stringify([sku, quantity])).digest('hex');

  db.exec('BEGIN IMMEDIATE');
  try {
    const previous = lookup.get(ownerId, key);
    if (previous) {
      if (previous.fingerprint !== fingerprint)
        throw Object.assign(new Error('Key reused with different data'), { status: 409 });
      const response = JSON.parse(previous.response);
      db.exec('COMMIT');
      return response;
    }
    const result = db.prepare('INSERT INTO orders(owner_id,sku,quantity) VALUES (?,?,?)')
      .run(ownerId, sku, quantity);
    const response = { status: 201, body: { id: Number(result.lastInsertRowid), sku, quantity } };
    db.prepare('INSERT INTO requests VALUES (?,?,?,?)')
      .run(ownerId, key, fingerprint, JSON.stringify(response));
    db.exec('COMMIT');
    return response;
  } catch (error) {
    db.exec('ROLLBACK');
    throw error;
  }
}
const count = () => db.prepare('SELECT COUNT(*) AS n FROM orders').get().n;
const key = 'request-example-0001';
const body = { sku: 'BOOK', quantity: 2 };
const first = createOrder(1, key, body);
const replay = createOrder(1, key, { quantity: 2, sku: 'BOOK' });
assert.deepEqual(first, replay);
assert.equal(count(), 1);
assert.throws(() => createOrder(1, key, { ...body, quantity: 3 }),
  error => error.status === 409);
assert.equal(count(), 1);
createOrder(2, key, body);
assert.equal(count(), 2);
console.log({ first, replay, orders: count() });
db.close();
```


Ejecuta node demo.cjs. El primer resultado y replay contienen exactamente el mismo ID de pedido. Cuando el programa reutiliza esa clave con una cantidad diferente, la operación se rechaza. Cuando otro propietario utiliza la misma cadena, se genera un pedido independiente. El contador final es dos.

## 4. Detectar que la clave se reutilizó con otra intención

Guardar únicamente la clave no es suficiente. Imagina que un error de frontend reutiliza una clave anterior para solicitar diez unidades en vez de dos. Recuperar el viejo resultado sin informar del conflicto podría ocultar un error importante.

Por eso construimos una huella de los campos semánticos validados. La entrada se transforma en un array ordenado con SKU y cantidad antes de calcular SHA-256. Así el orden de las propiedades en el JSON no cambia la huella. No estamos cifrando el pedido ni firmándolo; simplemente utilizamos una representación estable para detectar cambios.

En un sistema real debes incluir todos los campos que afectan a la operación, incluidos parámetros de ruta relevantes y versión del contrato cuando corresponda. No utilices ciegamente una serialización arbitraria de objetos: normaliza los valores que la API considere equivalentes y rechaza entradas inesperadas si pueden tener significado.

## 5. La base de datos es la fuente de verdad

Nuestro servidor conceptual podría comprobar que la clave no existe, crear el pedido y guardar la respuesta. Si las tres operaciones se confirman por separado, dos peticiones concurrentes pueden intentar crear un pedido antes de registrar la clave.

La solución utiliza BEGIN IMMEDIATE, consulta, inserción y almacenamiento del resultado dentro de una única transacción. El capítulo de [transacciones SQL](/blog/transacciones-sqlite-nodejs-inventario) explicó por qué varias escrituras pueden pertenecer a una misma unidad. Aquí lo aplicamos al pedido y al registro de idempotencia.

Si el proceso se interrumpe antes del COMMIT, las escrituras no deberían quedar confirmadas por separado. Si se confirma y se pierde la respuesta HTTP, el siguiente intento consulta el resultado guardado. La clave primaria compuesta protege la unicidad a nivel de base de datos.

El laboratorio usa una conexión y memoria. Para evaluar persistencia, cambia la ubicación a un archivo nuevo y adapta la inicialización para no sobrescribir datos existentes. Para verificar carreras, usa varias conexiones contra un archivo temporal y contempla SQLITE_BUSY con reintentos acotados. No confíes exclusivamente en un Map JavaScript si tienes varios procesos.

## 6. Integración con HTTP

Para integrar la función en una API, define que POST /orders requiere el encabezado Idempotency-Key. El cliente puede generar uno con crypto.randomUUID() y conservarlo durante el ciclo de reintentos. El servidor obtiene ownerId de la sesión validada, valida cuerpo y clave, ejecuta createOrder y devuelve el status y body que la función entrega.

Si la función devuelve un error de conflicto con status 409, informa al cliente que una clave ya usada tiene una intención diferente. No cambies automáticamente la clave para resolver el conflicto; eso podría crear un pedido no deseado. Un error temporal del servicio puede permitir reintentar con la misma clave, siempre que esa política esté documentada.

En este contrato conservamos el 201 original al repetir la operación, aunque no se haya creado una fila nueva en esa segunda petición. Otra API podría escoger un estado distinto e indicar explícitamente que reproduce un resultado. La decisión importa menos que mantener una semántica clara y comprobable.

## 7. El caso difícil: servicios externos

Una transacción en SQLite no incluye una petición enviada a otro proveedor. Supongamos que llamas a un servicio de pagos y se corta la conexión antes de recibir su respuesta. Una clave local no demuestra si el cargo ocurrió. Si ese proveedor admite idempotencia, utiliza una identidad estable para la operación remota y consulta su estado antes de iniciar otra. Diseña reconciliación y estados de negocio explícitos.

También necesitas una política de retención: borrar una clave y aceptar de nuevo la misma operación puede volver a crear un pedido. Define durante cuánto tiempo garantizas reintentos, cómo gestionas solicitudes antiguas y qué datos sensibles puedes conservar. Un registro de resultados no debería convertirse en una copia indefinida de toda la información del cliente.

## Conclusión

Un timeout significa que no recibimos una respuesta a tiempo, no que la operación se haya revertido. Separar la identidad de una intención de la identidad de una petición de red permite tolerar reintentos. Con un ámbito explícito, una huella de la entrada y una transacción local podemos hacer que la repetición de un pedido no multiplique sus efectos.

## Referencias

- [RFC 9110, HTTP Semantics, sección 9.2.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2)
- [SQLite: Transaction Control](https://www.sqlite.org/lang_transaction.html)
- [Node.js: SQLite](https://nodejs.org/api/sqlite.html)
- [Node.js: crypto](https://nodejs.org/api/crypto.html)
