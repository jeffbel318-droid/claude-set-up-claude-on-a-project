# NOTES

## What's in CLAUDE.md, and what I left out
I kept four short parts: a one-line description, the three commands I actually run (`dev`, `test`, `lint`), five conventions written as "use X, not Y" rules (CommonJS not ESM, `node:test` + supertest not Jest, data only through `db/store.js`, JSON error shape, never touch `.env`), and a few lines of architecture (entry point, one router per resource, the in-memory store, CI).

I deliberately left out anything Claude can see by reading the code (the full list of endpoints, the sample users, dependency versions), one-off notes about this course task, and anything sensitive (no secrets, no values from `.env`). Every line is something Claude would otherwise have to guess or ask about, so the file stays short and gets loaded every session without wasting context.

## Permission rules
- **allow**: `npm test`, `npm run lint`, `git status`, `git diff` — safe, read-only or local checks I run all the time, so Claude shouldn't stop to ask.
- **ask**: `git push` and `npm install` — they change something outside my working copy (the remote, or the dependency tree), so I want to confirm each time.
- **deny**: reading or editing `.env`, `git push --force` / `-f`, and `rm -rf`.

Without the deny rules, Claude could read `.env` and copy real secrets into its context, a commit or a log; a force-push could overwrite teammates' history on the remote; and `rm -rf` could wipe files with no undo. The deny rules block these even if I approve something by mistake.

`.claude/settings.json` is committed so the rules are shared; personal overrides go in `.claude/settings.local.json`, which is git-ignored.

## Verification
- [x] `npm test` (4 passing) and `npm run lint` (clean) both pass.
- [x] `.claude/settings.json` is valid JSON.
- [x] `claude --version` runs; Claude Code is installed and signed in.
- [x] In a fresh session, `/memory` shows this project's `CLAUDE.md` as loaded.
- [x] `/permissions` lists the allow, ask and deny rules above.
- [x] Asking "How do I run the tests here?" gets `npm test` straight from CLAUDE.md.
