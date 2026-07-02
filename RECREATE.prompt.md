# Prompt — Recreate the Enterprise Backend Scaffold

> Paste the block below into Lovable (or Gemini Pro / Claude Code) as a **single prompt**. It will regenerate the exact `backend/` scaffold described in `ARCHITECTURE.llm.md` — a vendor-neutral, standalone Node.js + Express + PostgreSQL + Prisma API with zero Lovable / Supabase / Firebase / Vercel / Netlify coupling.
>
> Also attach / paste `backend/ARCHITECTURE.llm.md` alongside this prompt as the source of truth. This prompt is the *build plan*; that file is the *spec*.

---

## PROMPT (copy everything below this line)

You are acting as a **Principal Software Architect + Enterprise Backend Engineer**.

Your job: generate a **production-grade, vendor-neutral Node.js backend** inside a folder named `backend/` at the repository root. The scaffold MUST be a fully standalone project — clone it, `cp .env.example .env`, `docker compose up`, and it runs anywhere (VPS, Docker, K8s, AWS, Azure, GCP, DigitalOcean, Railway, Render).

### Non-negotiable rules (apply to every task below)

1. **Zero vendor lock-in.** No Lovable, Supabase, Firebase, Vercel, Netlify, Auth0, Clerk, or managed BaaS SDKs anywhere in `backend/`. Lovable is only a prototyping surface — the generated code must survive Lovable being deleted.
2. **All secrets via env vars**, validated once in `src/config/env.js` with Zod. Never read `process.env` anywhere else except `src/integrations/index.js#loadConfig`.
3. **Strict layering:** `routes → controllers → services → repositories → prisma`. Controllers do HTTP only. Services do business logic only. Repositories do Prisma only. Integrations sit behind interfaces.
4. **Multi-tenant by `organizationId`** on every business table.
5. **API base `/api/v1`.** Standard response envelope: `{ success, message, data }` or `{ success:false, message, error:{ code, details } }`.
6. **Every new endpoint = full vertical slice:** validator + repository + service + controller + route + permission check + audit log (if mutating).
7. **Errors:** throw `ApiError.<helper>()` from services. Responses via `utils/response.js`. Never hand-roll the envelope.
8. **Integrations:** interface first, concrete provider second, registered in `src/integrations/index.js`. Business code calls `integrations.get('crm')` — never `new HubspotProvider()`.
9. **Batch parallel file writes.** Do not create files one at a time when they are independent.
10. If any requested feature would violate rules 1–8, **push back and propose a portable alternative** before writing code.

---

### Execution loop

Work through the tasks below **in order**. For each task, before writing any file, emit this exact block so the human (and any collaborating agent) can audit the decision:

```
## Task: <task name>
## Decision: <one-line outcome>
## Why: <2–3 lines max — the rule / trade-off driving it>
## Files affected: <comma-separated paths under backend/>
```

Then perform the writes for that task (in parallel where possible), then move to the next task. Do not skip the header block. Do not merge tasks.

---

### Tasks

**Task 1 — Project skeleton & tooling**
Create `backend/package.json` (Express 4, Prisma, Zod, Pino, Helmet, CORS, compression, hpp, bcrypt, jsonwebtoken, express-rate-limit, xss, dotenv; devDeps: eslint, prettier, husky, lint-staged, nodemon). Add `.eslintrc.json`, `.prettierrc`, `.gitignore`, `.dockerignore`, `.husky/pre-commit`, `.env.example`.

**Task 2 — Config seam**
Create `src/config/env.js` — Zod-validated env loader. Fail-fast on boot. This is the **single** place `process.env` is read for app config.

**Task 3 — Bootstrap**
Create `src/server.js` (bootstrap + graceful shutdown on SIGINT/SIGTERM) and `src/app.js` (Express pipeline: helmet, cors allowlist from env, compression, hpp, requestId, pino-http, json+urlencoded limits, xss sanitize, global rate limiter, `/api/v1` mount, notFound, errorHandler).

**Task 4 — Prisma schema (multi-tenant)**
Create `prisma/schema.prisma` with models: `Organization`, `User`, `Role`, `Permission`, `UserRole`, `RolePermission`, `RefreshToken` (hashed, rotatable), `ApiKey` (hashed + prefix), `AuditLog` (indexed by org/user/action), `Setting` (`(organizationId, key)` unique, JSON value). Every business entity has `organizationId` FK + `@@index([organizationId])`. Also create `prisma/seed.js` seeding default roles + permissions and `src/database/prisma.js` (singleton client).

**Task 5 — Utilities**
Create `src/utils/ApiError.js` (with `.badRequest/.unauthorized/.forbidden/.notFound/.conflict/.unprocessable/.internal` helpers), `src/utils/response.js` (`ok`, `created`, envelope), `src/utils/logger.js` (Pino with redaction of `authorization`, `cookie`, `x-api-key`, `password*`, `token*`), `src/utils/crypto.js` (AES-256-GCM encrypt/decrypt using `ENCRYPTION_KEY`).

**Task 6 — Middleware**
Create `src/middleware/`: `requestId.js`, `sanitize.js` (xss), `rateLimiter.js` (global + stricter auth limiter), `validate.js` (Zod for body/query/params → 422 with `flatten()`), `auth.js` (`authenticate`, `authenticateApiKey`, `requireRole`, `requirePermission`), `auditLog.js`, `notFound.js`, `errorHandler.js` (maps `ApiError` + Prisma `P2002`→409, `P2025`→404; never leaks stack traces).

**Task 7 — Auth vertical slice**
Full slice for `/auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout`, `/auth/me`. JWT access (short TTL) + opaque refresh token stored as sha256 hash, rotated per refresh, revocable per user. bcrypt with rounds from env. Files: `validators/auth.validator.js`, `repositories/user.repository.js`, `repositories/refreshToken.repository.js`, `services/auth.service.js`, `controllers/auth.controller.js`, `routes/v1/auth.routes.js`.

**Task 8 — Users, Organizations, API Keys, Audit slices**
Repeat the vertical-slice pattern for: `users` (list/get/update/delete, RBAC scoped by org), `organizations` (`GET /organizations/current`), `api-keys` (create returns plaintext exactly once; list shows prefix + hash metadata only; revoke), `audit-logs` (paginated query).

**Task 9 — Integration abstraction layer**
Create `src/integrations/base.provider.js` (abstract) and interfaces: `crm/crm.interface.js`, `accounting/accounting.interface.js`, `payments/payments.interface.js`, `banking/banking.interface.js`, `erp/erp.interface.js`. Add stub providers throwing `NotImplementedError`: `crm/{hubspot,salesforce,zoho}.provider.js`, `accounting/{quickbooks,xero}.provider.js`, `payments/stripe.provider.js`. Create `src/integrations/index.js` — provider registry with `get(kind, name?)` and a private `loadConfig(kind, key)` that is the ONLY other place `process.env` may be read.

**Task 10 — Routes index & versioning**
Create `src/routes/index.js` that mounts every v1 router under `/api/v1`. Add a `/health` route returning `{ success:true, uptime, timestamp }`.

**Task 11 — Jobs placeholder**
Create `src/jobs/README.md` documenting the BullMQ/agenda seam (interface stays synchronous from the caller's POV; no Redis dependency yet).

**Task 12 — DevOps**
Create `Dockerfile` (multi-stage, non-root user, `tini` as PID 1) and `docker-compose.yml` (Postgres 16 + api service; api runs `npx prisma migrate deploy && node src/server.js`).

**Task 13 — Documentation**
Create `backend/README.md` (local dev, Docker, env setup, `openssl rand -hex 32` for `ENCRYPTION_KEY`, endpoint inventory) and `backend/ARCHITECTURE.llm.md` (the dense LLM-optimized brief — mirror the structure of the reference file: TL;DR, Hard Rules, Directory Map, Layering Rules, Request Lifecycle, Data Model, Auth Model, API Standards, Integration Layer, Security Baseline, DevOps, LLM Working Rules, Anti-patterns, Roadmap Hooks, one-paragraph summary).

**Task 14 — Self-audit (final task, do not skip)**
Emit a final `## Task: Self-audit` block. Verify:
- no import of `supabase`, `firebase`, `@vercel/*`, `@netlify/*`, `lovable*` anywhere in `backend/`
- `process.env` appears only in `src/config/env.js` and `src/integrations/index.js`
- every route file uses `validate`, `authenticate`/`authenticateApiKey` (unless intentionally public), and `auditLog` on mutating routes
- every business model in `schema.prisma` has `organizationId` + index
- every controller is thin (no Prisma imports, no business branching)
- response envelope is consistent across all endpoints

List any violation found and fix it in the same turn before finishing.

---

### Output contract

- Use the `## Task / ## Decision / ## Why / ## Files affected` header **before every task**, without exception.
- Write files in parallel batches per task.
- Do not add features not listed here. Do not install packages not needed by the listed tasks.
- When done, print a single closing line: `Scaffold ready — cd backend && cp .env.example .env && docker compose up --build`.

Begin with **Task 1**.
