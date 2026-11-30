---
title: "Paginación por cursor con Node.js y SQLite: de LIMIT y OFFSET a índices"
category: "Programación"
date: "2026-11-27"
excerpt: "Aprende a paginar registros de manera estable, validar cursores, usar índices compuestos e interpretar EXPLAIN QUERY PLAN con un ejemplo ejecutable."
published: true
tags: ["Node.js", "SQLite", "Backend", "Bases de Datos", "Tutorial"]
---

Cuando una API contiene diez tareas, devolverlas todas parece razonable. Cuando contiene millones, la misma operación puede consumir demasiada memoria, ancho de banda y tiempo de CPU. La paginación limita cuántos registros entregamos por petición. Sin embargo, el método elegido también determina qué ocurre cuando el conjunto de datos cambia entre dos peticiones.

En el quinto capítulo de Backend Engineering from Scratch continuaremos el modelo de tareas privadas de la [guía de autenticación](/blog/autenticacion-api-rest-nodejs-sqlite). Este laboratorio es autónomo: estudiaremos la consulta y su contrato antes de conectarla al servidor HTTP.

## 1. OFFSET: empezar por una solución sencilla

Supongamos que una tabla contiene las siguientes tareas de un usuario, ordenadas por ID:

| Posición inicial | ID |
|---|---|
| 1 | 1 |
| 2 | 3 |
| 3 | 5 |
| 4 | 7 |
| 5 | 9 |
| 6 | 11 |

Con un tamaño de página de dos, la primera consulta usa LIMIT 2 OFFSET 0; la segunda usa LIMIT 2 OFFSET 2. El motor omite dos registros y devuelve los siguientes. Es importante ordenar con ORDER BY: sin un orden definido, el resultado de una consulta no es una secuencia en la que pueda confiar el cliente.

Ahora elimina el ID 1 después de leer la primera página. El orden visible pasa a 3, 5, 7, 9, 11. Si solicitas OFFSET 2, empiezas por 7 y nunca recibes 5. Una inserción antes del límite también puede duplicar resultados entre páginas. El problema no es que OFFSET esté roto: su significado es posición en el conjunto actual, no continuación de una lectura anterior.

Los desplazamientos grandes también suelen obligar al motor a recorrer filas que después descarta. Un índice ayuda a encontrar el orden, pero no garantiza que saltar un millón de posiciones sea gratuito. Mide las consultas en tu sistema antes de decidir.

## 2. El cursor representa una frontera

La paginación por cursor, también conocida como keyset pagination, usa una clave del último elemento de la página como frontera. Si la primera página termina en ID 3, la siguiente busca registros con ID mayor que 3. La eliminación del ID 1 ya no cambia el significado de ese filtro.

Para nuestro proyecto elegimos el ID entero, ascendente y único como clave. Cada consulta debe usar el mismo criterio de orden que la comparación del cursor. Si el orden se basa en fecha en lugar de ID, se necesita un desempate único, por ejemplo la pareja (created_at, id). Dos filas pueden compartir fecha y una comparación exclusivamente temporal podría saltarlas.

El cursor no representa un número de página. Por eso este método funciona especialmente bien con interfaces que cargan más resultados o recorren feeds, pero no es ideal cuando el usuario necesita saltar inmediatamente a la página 147.

## 3. Preparar un laboratorio reproducible

Instala Node.js 24 y verifica que node:sqlite esté disponible. Crea una carpeta nueva pagination-demo y un archivo demo.cjs. No instales dependencias. La base en memoria se generará con cien tareas alternadas entre dos propietarios.

Copia el archivo completo:


```javascript
const { DatabaseSync } = require('node:sqlite');
const assert = require('node:assert/strict');
const db = new DatabaseSync(':memory:');
db.exec(`
  CREATE TABLE tasks (
    id INTEGER PRIMARY KEY,
    owner_id INTEGER NOT NULL,
    title TEXT NOT NULL
  );
  CREATE INDEX tasks_owner_id ON tasks(owner_id, id);
`);
const insert = db.prepare('INSERT INTO tasks VALUES (?, ?, ?)');
for (let id = 1; id <= 100; id++)
  insert.run(id, id % 2 ? 1 : 2, 'Task ' + id);

const query = db.prepare(`
  SELECT id, title FROM tasks
  WHERE owner_id = ? AND id > ?
  ORDER BY id ASC LIMIT ?
`);
function page(ownerId, cursor = '0', limit = 5) {
  if (!/^(0|[1-9][0-9]*)$/.test(String(cursor)) ||
      !Number.isSafeInteger(Number(cursor)))
    throw new Error('Invalid cursor');
  if (!Number.isInteger(limit) || limit < 1 || limit > 50)
    throw new Error('Invalid limit');
  const rows = query.all(ownerId, Number(cursor), limit + 1);
  const hasMore = rows.length > limit;
  const items = rows.slice(0, limit);
  return {
    items,
    nextCursor: hasMore ? String(items.at(-1).id) : null
  };
}

const first = page(1);
assert.deepEqual(first.items.map(x => x.id), [1, 3, 5, 7, 9]);
assert.equal(first.nextCursor, '9');
db.prepare('DELETE FROM tasks WHERE id = ?').run(1);
const second = page(1, first.nextCursor);
assert.deepEqual(second.items.map(x => x.id), [11, 13, 15, 17, 19]);
assert.equal(page(1, '99').nextCursor, null);
assert.throws(() => page(1, '-1'));
assert.throws(() => page(1, '0', 500));
console.log(first, second);
console.log(db.prepare(`
  EXPLAIN QUERY PLAN SELECT id, title FROM tasks
  WHERE owner_id = ? AND id > ? ORDER BY id LIMIT ?
`).all(1, 9, 6));
db.close();
```


Ejecuta node demo.cjs. El programa imprime dos páginas, ejecuta comprobaciones y muestra el plan de consulta. La primera página del propietario 1 contiene los IDs 1, 3, 5, 7 y 9; la segunda, incluso tras eliminar el 1, contiene 11, 13, 15, 17 y 19.

## 4. Entender el límite adicional

La función solicita limit + 1 filas, aunque entrega solamente limit. Si pedimos cinco y llegan seis, sabemos que al menos una fila adicional está disponible en ese instante. No necesitamos ejecutar COUNT(*) en cada petición. El cursor se obtiene del último elemento entregado, no del sexto registro descartado: usar el sexto saltaría una fila.

Cuando no existe otra página, nextCursor es null. Esto permite que el frontend deje de solicitar datos. Un conjunto que cambia después de la consulta puede recibir nuevos registros posteriormente; hasMore describe el resultado observado, no una promesa sobre el futuro.

El límite se valida de 1 a 50 para evitar solicitudes desproporcionadas. El cursor se convierte a número solo después de validar su sintaxis y exigir un entero seguro en JavaScript. Para IDs de 64 bits que excedan Number.MAX_SAFE_INTEGER habría que diseñar una representación compatible con BigInt o strings y probarla de extremo a extremo.

## 5. El índice compuesto

La consulta filtra por owner_id, continúa después de id y ordena por id. Por eso creamos el índice (owner_id, id). Su orden agrupa las tareas de cada propietario y organiza sus IDs. El motor puede buscar el intervalo del propietario y avanzar desde la frontera.

Un índice que contuviera únicamente owner_id todavía permitiría localizar tareas por propietario, pero la estrategia depende de la estructura de la tabla y el plan escogido. No debes crear índices simplemente porque una columna aparece en WHERE. Revisa las consultas reales, la distribución de los datos y el costo de cada escritura.

El ejemplo muestra EXPLAIN QUERY PLAN; en este conjunto, SQLite selecciona el índice tasks_owner_id para buscar owner_id e id. El texto exacto del plan puede cambiar con las versiones y estadísticas. Es una herramienta de diagnóstico, no un formato estable destinado a ser parseado por una aplicación.

Para medir rendimiento de manera útil, repite el experimento con diez mil y cien mil filas, compara consultas de primeros y últimos registros, realiza varias ejecuciones y distingue consultas con caché caliente de consultas frías. No extrapoles los tiempos de una base de cien filas a una aplicación con millones.

## 6. Integrar el contrato en una API

Una interfaz HTTP podría aceptar GET /tasks?cursor=9&limit=5. Extrae ambos parámetros con URLSearchParams, usa los valores predeterminados cuando estén ausentes y convierte limit a entero bajo validación estricta. Llama a page con el propietario obtenido de la sesión validada, nunca desde un parámetro owner_id controlado por el cliente. Devuelve items y nextCursor como JSON. La primera petición omite el cursor; cada petición siguiente envía el valor recibido.

Un cursor numérico no es una credencial. Aunque el consumidor lo modifique, el filtro por propietario sigue siendo obligatorio. Para ordenar por parámetros variables, diseña cursores opacos que codifiquen criterio y filtros; puedes firmarlos para detectar alteraciones si el contrato requiere conservar esos valores. No interpolas nombres de columnas o direcciones de orden recibidos sin una lista permitida.

## 7. Límites y errores habituales

- No uses una columna con valores repetidos como cursor único sin desempate.
- No confundas una lectura por cursor con una instantánea transaccional. Actualizaciones, inserciones y eliminaciones todavía pueden cambiar el conjunto.
- No mantengas una transacción abierta mientras un usuario navega páginas durante minutos. Para exportaciones consistentes utiliza una estrategia explícita de snapshot o versión.
- Una interfaz con páginas numeradas y conjuntos pequeños puede seguir usando OFFSET.
- SQLite permite consultas rápidas, pero sus operaciones síncronas bloquean el event loop. Prueba la carga real y usa otra estrategia cuando el volumen lo exija.

## Conclusión

La paginación es parte del diseño del contrato de datos, no una decoración del frontend. Una clave estable, un límite validado y un índice coherente permiten avanzar sin depender de posiciones que cambian. Antes de introducir una solución compleja, decide qué experiencia de navegación necesitas y qué garantías exige tu aplicación.

## Referencias

- [SQLite: Query Planning](https://sqlite.org/queryplanner.html)
- [SQLite: EXPLAIN QUERY PLAN](https://sqlite.org/eqp.html)
- [Node.js: SQLite](https://nodejs.org/api/sqlite.html)
