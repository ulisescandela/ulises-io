---
title: "Secure REST API Authentication with Node.js and SQLite: A Complete Tutorial"
category: "Programming"
date: "2026-11-26"
excerpt: "Build registration, scrypt password verification, revocable sessions and isolated user tasks with complete Node.js code and integration tests."
published: true
tags: ["Node.js", "SQLite", "Backend", "Security", "Tutorial"]
sourceSlug: "autenticacion-api-rest-nodejs-sqlite"
---

An API that creates tasks is useful, but if any client can read everyone else's records, it is not yet a foundation for a multi-user SaaS. We need to identify the user and carry that identity into each query. In chapter four of Backend Engineering from Scratch, we'll build a local application with registration, login, revocable sessions and private tasks.

The [previous chapter](/en/test-rest-api-nodejs-sqlite) covered integration tests through real HTTP requests. We'll reuse that technique to verify security boundaries. You don't need the previous source files: this project is completely standalone.

## 1. Identity, permission and session

Authentication determines who is making a request; authorization determines what that identity can do. A session connects subsequent requests with an identity that previously supplied valid credentials. These are separate problems. Checking a password at login is not enough if the server later trusts a user identifier supplied by the client.

| Operation | Input | Result |
|---|---|---|
| Registration | Email and password | Account with a derived credential |
| Login | Email and password | Random one-hour token |
| List tasks | Token | Only the owner's records |
| Logout | Token | Server-side revocation |

A session token is a temporary credential. Whoever obtains it can present it until it expires or is revoked. Keep tokens out of logs, URLs and errors, and require HTTPS when transporting them outside the local development environment.

## 2. Why passwords are not stored directly

A fast hash such as SHA-256 has legitimate uses, but it is not designed for human passwords. An attacker who acquires the database can test guesses offline without calling our API. An intentionally expensive key derivation function makes each guess more costly. A random salt ensures that identical passwords generate different derived values and prevents reuse of precomputed guesses between accounts.

OWASP prefers Argon2id and recommends scrypt when that is unavailable. We'll use scrypt because it is built into Node.js. N=32768, r=8 and p=3 are one of the documented OWASP trade-off configurations; benchmark them and revisit the guidance before going live. SHA-256 is appropriate for our session token digest instead because the token contains 256 random bits, rather than a human-selected password.

We're not encrypting passwords for later recovery. At login, the server derives a key again using the stored salt and compares fixed-length buffers.

## 3. Set up the project

Install Node.js 24 with node:sqlite available and check node --version. Create an empty auth-demo directory containing app.cjs and app.test.cjs. The .cjs extension selects CommonJS regardless of your package.json configuration. There are no npm dependencies.

The server binds exclusively to 127.0.0.1. This lab is not a public-ready identity provider: abuse controls, account recovery and email verification are deliberately outside its scope. Use fictional accounts and demo passwords.

## 4. Implement the server

Save the following complete file as app.cjs.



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


The createApp factory lets tests select a temporary database and manual experiments use a persistent file. Foreign keys prevent a session or task from referring to an account that does not exist. We enable foreign-key checks explicitly on the connection.

Registration validates a basic email shape and password length, generates a salt and derives the key. A UNIQUE constraint protects against duplicate accounts even when requests race. The example returns 409 for an existing address; a public service may need indistinguishable responses and an email verification flow to reduce account enumeration.

Login performs a scrypt calculation even when the address is missing. This reduces a major difference in computational work, though it cannot guarantee identical end-to-end timing. timingSafeEqual requires buffers of the same length. When credentials match, the server creates 32 random bytes, stores their digest alone and records an expiration.

The identify function does not trust a user_id included in JSON. It resolves the owner from a valid token. Every SELECT and INSERT for tasks binds that owner. When adding PATCH or DELETE, include user_id in the WHERE condition in addition to the resource ID; otherwise one user might change another user's data despite successful authentication.

Cache-Control: no-store helps keep sensitive responses out of caches. The body limit constrains retained memory, although the implementation still consumes the received body. A public deployment should enforce request size, time and connection limits at its gateway too.

## 5. Test the complete flow manually

Start the server in one terminal; use Bash in a second terminal for the remaining commands. Replace TOKEN with the actual value returned by login.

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

On a fresh database, registration returns 201 and login returns 200 with a token. The list request returns the task you just created. After logout the final request should return 401: forgetting the token on the client isn't enough; the server must reject it. Accounts survive a restart because auth-demo.db is stored on disk, and unexpired sessions do as well. Stop the process with Ctrl+C. Use a new fictional account if you repeat the registration exercise.

## 6. Verify the boundaries automatically

Save this file as app.test.cjs.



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


Run node --test app.test.cjs. The integration case exercises registration, duplicate registration, wrong passwords, missing tokens, isolation, revocation and expiration. It uses an in-memory database and an allocated port, so it never touches auth-demo.db.

A particularly important assertion sends user_id: 2 in a request made with Alice's token. The API must ignore that supplied ID and create the record for Alice. Bob then receives an empty list. Such tests detect authorization failures that login-only tests would miss.

## 7. Preparing for production

Do not confuse a local exercise with complete authentication for real customers. Protect registration and login against distributed abuse, bound expensive work before initiating scrypt, implement email verification, secure recovery, MFA where appropriate and a mechanism to revoke all sessions after an incident. Monitor failed attempts without recording passwords or tokens.

For browser applications, consider HttpOnly, Secure and SameSite cookies along with suitable CSRF defenses when the browser sends credentials automatically. This tutorial uses Authorization for API clients; it is not a recommendation to store tokens in localStorage. A maintained identity provider can be preferable when operating these features is not your core business.

SQLite simplifies the lab. Multiple server instances need shared session storage, expiration policies and cleanup that does not depend on someone logging in again. Password derivation settings also evolve: record algorithm versions and gradually rehash during successful authentication when parameters change.

## 8. Troubleshooting

- If node:sqlite is unavailable, check the installed Node version.
- If registration returns 409, the local database already contains that account.
- If requests return 401 after logout or an hour, start a new session.
- If tests hang, check that servers and connections close and response bodies are consumed.

## Conclusion

API security isn't achieved simply by adding a login endpoint. The important work is connecting a verified identity to data operations, rejecting invalid credentials and making those boundaries testable. We have built a reproducible local implementation and identified what a production identity system would still require.

## References

- [Node.js crypto](https://nodejs.org/api/crypto.html)
- [Node.js SQLite](https://nodejs.org/api/sqlite.html)
- [OWASP Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
