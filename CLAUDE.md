# CLAUDE.md

Small Express REST API (users + health check) backed by an in-memory store.

## Commands
- `npm run dev` — start the API with auto-reload on http://localhost:3000
- `npm test` — run the tests (Node's built-in `node --test`)
- `npm run lint` — ESLint; must pass with no errors before committing

## Conventions
- Use CommonJS (`require` / `module.exports`), not ES modules (`import` / `export`).
- Write tests with `node:test` + `node:assert` + `supertest`, not Jest or Mocha. Put them in `tests/<resource>.test.js`.
- Routes never touch data directly: read and write through functions in `db/store.js`; add a new store function if one is missing.
- Errors are JSON with a status code: `res.status(4xx).json({ error: "message" })`.
- Never read or edit `.env`; document new config keys in `.env.example` instead.

## Architecture
- `server.js` — entry point: builds the Express app, mounts routers, exports `app`. It only calls `listen()` when run directly, so tests import `app` without opening a port.
- `routes/` — one `express.Router` file per resource (`users.js`, `health.js`), mounted in `server.js` as `/users`, `/health`.
- `db/store.js` — in-memory data helper standing in for a database; data resets on every restart.
- `tests/` — API tests calling `app` through supertest.
- CI (`.github/workflows/ci.yml`) runs `npm install`, `npm run lint`, `npm test` on every push and PR.
