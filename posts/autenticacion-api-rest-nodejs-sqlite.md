---
title: "Autenticación segura para una API REST con Node.js y SQLite: tutorial completo"
category: "Programación"
date: "2026-11-26"
excerpt: "Implementa registro, verificación de contraseñas con scrypt, sesiones revocables y aislamiento de tareas. Incluye código y pruebas de integración."
published: true
tags: ["Node.js", "SQLite", "Backend", "Seguridad", "Tutorial"]
---

Una API que permite crear tareas tiene utilidad, pero si cualquier cliente puede consultar los datos de los demás, todavía no sirve como punto de partida de un SaaS multiusuario. Necesitamos identificar al usuario y aplicar esa identidad a cada consulta. En este cuarto capítulo de Backend Engineering from Scratch construiremos una aplicación local que registra usuarios, inicia y cierra sesiones y almacena tareas privadas.

En el [capítulo anterior](/blog/pruebas-api-rest-nodejs-sqlite) aprendimos a probar peticiones HTTP reales. Aquí utilizaremos esa estrategia para verificar los límites entre usuarios. No necesitas copiar el capítulo anterior: todos los archivos están incluidos.

## 1. Identidad, permiso y sesión

La autenticación responde quién realiza una petición; la autorización responde qué puede hacer. La sesión permite relacionar peticiones posteriores con una identidad que ya presentó credenciales válidas. Son problemas distintos. No basta con comprobar una contraseña durante el inicio de sesión si después aceptamos un identificador de usuario enviado por el cliente.

| Operación | Entrada | Resultado |
|---|---|---|
| Registro | Correo y contraseña | Cuenta con credencial derivada |
| Inicio de sesión | Correo y contraseña | Token aleatorio de una hora |
| Consulta de tareas | Token | Solo registros del propietario |
| Cierre de sesión | Token | Revocación en la base de datos |

El token funciona como una credencial temporal. Quien lo obtiene puede presentarlo hasta que expire o sea revocado. Por ello no debe aparecer en logs, URLs ni mensajes de error, y una aplicación pública debe transportarlo exclusivamente mediante HTTPS.

## 2. Por qué no guardamos contraseñas

Un hash rápido como SHA-256 tiene usos legítimos, pero no está diseñado para almacenar contraseñas humanas. Un atacante que obtiene una base de datos puede probar candidatos sin enviar peticiones. Una función de derivación deliberadamente costosa reduce la cantidad de intentos posibles. Un salt aleatorio provoca que dos contraseñas iguales produzcan resultados distintos y evita reutilizar cálculos precalculados entre cuentas.

OWASP recomienda Argon2id como primera opción y scrypt como alternativa. Usaremos scrypt porque Node.js lo incorpora. Los parámetros N=32768, r=8 y p=3 corresponden a una de las configuraciones de compromiso documentadas por OWASP; debemos medir su costo y revisar las recomendaciones antes de desplegar. El hash del token, en cambio, puede ser SHA-256: el token tiene 256 bits aleatorios y no depende de una contraseña humana.

No estamos cifrando contraseñas para recuperarlas. Al iniciar sesión derivamos nuevamente una clave con el salt guardado y comparamos buffers de longitud fija.

## 3. Preparar el proyecto

Instala Node.js 24 con el módulo node:sqlite, comprueba node --version y crea una carpeta auth-demo con dos archivos: app.cjs y app.test.cjs. La extensión .cjs permite utilizar CommonJS independientemente de la configuración de package.json. No necesitas paquetes npm.

El servidor escucha únicamente en 127.0.0.1. Este laboratorio no es un proveedor de identidad listo para Internet: faltan controles de abuso, recuperación de cuentas y verificación de correo. Utiliza cuentas ficticias, no contraseñas reales.

## 4. Implementar el servidor

Guarda el siguiente archivo completo como app.cjs.


```javascript
const http = require('node:http');
const { DatabaseSync } = require('node:sqlite');
const { randomBytes, scrypt, timingSafeEqual, createHash } = require('node:crypto');
const { promisify } = require('node:util');
const derive = promisify(scrypt);
const options = { N: 32768, r: 8, p: 3, maxmem: 64 * 1024 * 1024 };
const hex = bytes => randomBytes(bytes).toString('hex');
const digest = token => createHash('sha256').update(token).digest('hex');

function createApp(filename = ':memory:') {
  const db = new DatabaseSync(filename);
  db.exec(`
    PRAGMA foreign_keys = ON;
    CREATE TABLE IF NOT EXISTS users (
      id INTEGER PRIMARY KEY, email TEXT UNIQUE NOT NULL,
      salt TEXT NOT NULL, password_hash TEXT NOT NULL
    );
    CREATE TABLE IF NOT EXISTS sessions (
      token_hash TEXT PRIMARY KEY, user_id INTEGER NOT NULL
        REFERENCES users(id) ON DELETE CASCADE, expires INTEGER NOT NULL
    );
    CREATE TABLE IF NOT EXISTS tasks (
      id INTEGER PRIMARY KEY, user_id INTEGER NOT NULL
        REFERENCES users(id) ON DELETE CASCADE, title TEXT NOT NULL
    );
  `);
  const send = (res, status, data) => {
    res.writeHead(status, {
      'Content-Type': 'application/json',
      'Cache-Control': 'no-store'
    });
    res.end(JSON.stringify(data));
  };
  async function json(req) {
    let bytes = 0;
    const chunks = [];
    for await (const chunk of req) {
      bytes += chunk.length;
      if (bytes <= 8192) chunks.push(chunk);
    }
    if (bytes > 8192) throw Object.assign(new Error(), { status: 413 });
    const body = JSON.parse(Buffer.concat(chunks).toString('utf8'));
    if (!body || typeof body !== 'object' || Array.isArray(body))
      throw Object.assign(new Error(), { status: 400 });
    return body;
  }
  function credentials(body) {
    const email = typeof body.email === 'string' ? body.email.trim().toLowerCase() : '';
    const password = body.password;
    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email) || email.length > 254 ||
        typeof password !== 'string' || password.length < 15 ||
        Buffer.byteLength(password) > 256)
      throw Object.assign(new Error(), { status: 400 });
    return { email, password };
  }
  function identify(req) {
    const m = /^Bearer ([a-f0-9]{64})$/.exec(req.headers.authorization || '');
    if (!m) return null;
    const tokenHash = digest(m[1]);
    const row = db.prepare('SELECT user_id FROM sessions WHERE token_hash = ? AND expires > ?')
      .get(tokenHash, Date.now());
    return row ? { id: row.user_id, tokenHash } : null;
  }
  const server = http.createServer(async (req, res) => {
    try {
      const route = new URL(req.url, 'http://localhost').pathname;
      const method = req.method;
      if (method === 'POST' && route === '/register') {
        const { email, password } = credentials(await json(req));
        const salt = hex(16);
        const hash = await derive(password, salt, 64, options);
        const result = db.prepare('INSERT OR IGNORE INTO users(email,salt,password_hash) VALUES (?,?,?)')
          .run(email, salt, hash.toString('hex'));
        return send(res, result.changes ? 201 : 409,
          result.changes ? { registered: true } : { error: 'Cannot register' });
      }
      if (method === 'POST' && route === '/login') {
        const { email, password } = credentials(await json(req));
        const user = db.prepare('SELECT * FROM users WHERE email = ?').get(email);
        const hash = await derive(password, user?.salt ?? '0'.repeat(32), 64, options);
        const expected = Buffer.from(user?.password_hash ?? '0'.repeat(128), 'hex');
        if (!timingSafeEqual(hash, expected) || !user)
          return send(res, 401, { error: 'Invalid credentials' });
        const token = hex(32);
        db.prepare('DELETE FROM sessions WHERE expires <= ?').run(Date.now());
        db.prepare('INSERT INTO sessions VALUES (?,?,?)')
          .run(digest(token), user.id, Date.now() + 60 * 60 * 1000);
        return send(res, 200, { token, expiresIn: 3600 });
      }
      if (route !== '/tasks' && route !== '/logout')
        return send(res, 404, { error: 'Not found' });
      const user = identify(req);
      if (!user) return send(res, 401, { error: 'Authentication required' });
      if (route === '/logout' && method === 'POST') {
        db.prepare('DELETE FROM sessions WHERE token_hash = ?').run(user.tokenHash);
        return send(res, 200, { loggedOut: true });
      }
      if (route === '/tasks' && method === 'GET')
        return send(res, 200, db.prepare('SELECT id,title FROM tasks WHERE user_id = ? ORDER BY id').all(user.id));
      if (route === '/tasks' && method === 'POST') {
        const body = await json(req);
        if (typeof body.title !== 'string' || !body.title.trim() || body.title.length > 200)
          return send(res, 400, { error: 'Invalid title' });
        const title = body.title.trim();
        const result = db.prepare('INSERT INTO tasks(user_id,title) VALUES (?,?)').run(user.id, title);
        return send(res, 201, { id: Number(result.lastInsertRowid), title });
      }
      return send(res, 405, { error: 'Method not allowed' });
    } catch (error) {
      if (!res.destroyed) send(res, error.status || (error instanceof SyntaxError ? 400 : 500),
        { error: 'Request failed' });
    }
  });
  server.requestTimeout = 15000;
  return { server, db };
}
if (require.main === module) {
  createApp('auth-demo.db').server.listen(3000, '127.0.0.1', () =>
    console.log('http://127.0.0.1:3000'));
}
module.exports = { createApp };
```


La fábrica createApp permite seleccionar una base temporal para pruebas o un archivo persistente para uso manual. Las claves foráneas impiden asociar una tarea o sesión con una cuenta inexistente. Activamos la comprobación explícitamente en la conexión.

El registro valida la forma básica de correo y longitud de contraseña, crea un salt y deriva la clave. La restricción UNIQUE protege contra duplicados incluso si dos peticiones intentan registrar la misma cuenta. El ejemplo devuelve 409 cuando ya existe; una aplicación pública puede necesitar respuestas indistinguibles y un flujo de verificación para reducir la enumeración de cuentas.

El inicio de sesión calcula scrypt aunque el correo no exista. Reduce una diferencia de trabajo importante, pero no garantiza que toda la operación tenga tiempos idénticos. timingSafeEqual requiere buffers del mismo tamaño. Si las credenciales son correctas, generamos 32 bytes, almacenamos únicamente el digest y asociamos un vencimiento.

identify no confía en un user_id incluido en JSON: lo determina con el token. Cada SELECT e INSERT vincula ese usuario. Si añades PATCH o DELETE, incluye user_id en la condición WHERE además del identificador del recurso. De lo contrario alguien podría modificar datos de otra cuenta aunque el inicio de sesión funcione.

Cache-Control: no-store ayuda a evitar el almacenamiento de respuestas sensibles en cachés. El límite del cuerpo acota la memoria conservada, aunque seguimos consumiendo el cuerpo recibido; aplica límites de tamaño, tiempo y conexiones en una puerta de enlace para una interfaz pública.

## 5. Probar el flujo manual

Abre una terminal para iniciar el servidor y otra con Bash para los comandos restantes. Sustituye el valor de TOKEN por el devuelto por el inicio de sesión.

```bash
node app.cjs
# In a second terminal:
curl -i -X POST http://127.0.0.1:3000/register \
  -H 'Content-Type: application/json' \
  -d '{"email":"alice@example.test","password":"Alice-demo-only-123!"}'
curl -X POST http://127.0.0.1:3000/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"alice@example.test","password":"Alice-demo-only-123!"}'
# Replace the placeholder with the token returned by login.
TOKEN='paste-token-here'
curl -i -X POST http://127.0.0.1:3000/tasks \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -d '{"title":"Learn authentication"}'
curl -i http://127.0.0.1:3000/tasks -H "Authorization: Bearer $TOKEN"
curl -i -X POST http://127.0.0.1:3000/logout -H "Authorization: Bearer $TOKEN"
curl -i http://127.0.0.1:3000/tasks -H "Authorization: Bearer $TOKEN"
```

En una base nueva, el registro devuelve 201 y el inicio de sesión 200 con un token. La consulta lista la tarea recién creada. Tras cerrar sesión, la última petición debe devolver 401: no basta con que el cliente olvide el token, el servidor debe dejar de reconocerlo. Las cuentas sobreviven a un reinicio porque auth-demo.db está en disco; los tokens vigentes también. Cierra el proceso con Ctrl+C. Para repetir el ejercicio utiliza una nueva cuenta ficticia.

## 6. Validar con pruebas automáticas

Guarda este archivo como app.test.cjs.



```javascript
const test = require('node:test');
const assert = require('node:assert/strict');
const { once } = require('node:events');
const { createApp } = require('./app.cjs');

test('registration, login, isolation, expiration and logout', async t => {
  const { server, db } = createApp();
  t.after(async () => {
    await new Promise(resolve => server.close(resolve));
    db.close();
  });
  server.listen(0, '127.0.0.1');
  await once(server, 'listening');
  const base = 'http://127.0.0.1:' + server.address().port;
  async function request(path, body, token) {
    const res = await fetch(base + path, {
      method: body === undefined ? 'GET' : 'POST',
      headers: {
        'Content-Type': 'application/json',
        ...(token ? { Authorization: 'Bearer ' + token } : {})
      },
      body: body === undefined ? undefined : JSON.stringify(body)
    });
    return { status: res.status, data: await res.json() };
  }
  const alice = { email: 'alice@example.test', password: 'Alice-demo-only-123!' };
  const bob = { email: 'bob@example.test', password: 'Bob-demo-only-12345!' };
  assert.equal((await request('/register', alice)).status, 201);
  assert.equal((await request('/register', bob)).status, 201);
  assert.equal((await request('/register', alice)).status, 409);
  assert.equal((await request('/login', { ...alice, password: bob.password })).status, 401);
  const a = (await request('/login', alice)).data.token;
  const b = (await request('/login', bob)).data.token;
  assert.ok(a && b && a !== b);
  assert.equal((await request('/tasks')).status, 401);
  assert.equal((await request('/tasks', { title: 'Private task', user_id: 2 }, a)).status, 201);
  assert.equal((await request('/tasks', undefined, a)).data[0].title, 'Private task');
  assert.deepEqual((await request('/tasks', undefined, b)).data, []);
  assert.equal((await request('/logout', {}, a)).status, 200);
  assert.equal((await request('/tasks', undefined, a)).status, 401);
  db.exec('UPDATE sessions SET expires = 0');
  assert.equal((await request('/tasks', undefined, b)).status, 401);
});
```


Ejecuta node --test app.test.cjs. El caso recorre registro, duplicado, contraseña incorrecta, acceso sin token, aislamiento, revocación y expiración. La prueba crea una base en memoria y un puerto disponible, así que no toca auth-demo.db.

El detalle más importante está en la petición que intenta mandar user_id: 2 con el token de Alice. La API debe ignorar ese valor y asociar la tarea con Alice. Bob obtiene una lista vacía. Este tipo de prueba detecta errores de autorización que las pruebas de inicio de sesión por sí solas no encontrarían.

## 7. Preparar una arquitectura de producción

No confundas un ejercicio local con autenticación completa para clientes reales. Protege el registro e inicio de sesión contra abuso distribuido, limita operaciones costosas antes de scrypt, implementa verificación de correo, restablecimiento seguro, MFA cuando corresponda y un proceso para revocar todas las sesiones después de un incidente. Monitoriza intentos fallidos sin registrar contraseñas ni tokens.

Para aplicaciones web considera cookies HttpOnly, Secure y SameSite junto con protección CSRF apropiada cuando el navegador envía credenciales automáticamente. Este tutorial usa Authorization para clientes de API; no es una recomendación de guardar tokens en localStorage. Una plataforma de identidad mantenida puede ser una buena elección cuando gestionar estas funciones no es el negocio principal.

SQLite simplifica el laboratorio. Si ejecutas varias instancias, necesitas almacenamiento de sesiones compartido, políticas de vencimiento y tareas de limpieza que no dependan de un nuevo inicio de sesión. Las contraseñas derivadas tampoco son inmutables: una evolución de parámetros requiere guardar la versión del algoritmo y migrar gradualmente al autenticar cuentas.

## 8. Solución de problemas

- Si node:sqlite no existe, revisa la versión instalada de Node.
- Si ves 409 al registrarte, la cuenta ya existe en el archivo local.
- Si recibes 401 después de una hora o de cerrar sesión, inicia una sesión nueva.
- Si las pruebas no terminan, comprueba que los servidores y conexiones se cierren y que las respuestas se consuman.

## Conclusión

La seguridad de una API no se consigue solamente añadiendo un endpoint de login. El valor está en vincular la identidad validada a las operaciones de datos, rechazar credenciales inválidas y hacer que los límites puedan probarse. Hemos construido una base local reproducible y distinguido lo que todavía necesitaría una implementación de producción.

## Referencias

- [Node.js: crypto](https://nodejs.org/api/crypto.html)
- [Node.js: SQLite](https://nodejs.org/api/sqlite.html)
- [OWASP: Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP: Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
