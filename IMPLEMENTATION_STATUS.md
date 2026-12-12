# Implementation Status

Last updated: 2026-12-12. Status values: Not started / Partial / Done (a feature is Done only when backend, data, permissions and tests all work).

## Phase 1: Foundation

| Feature | Backend | Frontend | Database | Tests | Status / issues |
|---|---|---|---|---|---|
| Deny-by-default policy engine (RBAC + ABAC) | Done | n/a | n/a | 17 unit tests pass | Done. Not yet wired into any module route (no modules exist yet). |
| Tenant isolation | Done (policy) | n/a | `institutionId` on all tenant tables | Policy tests pass | Partial: no DB-level integration test and no Postgres row-level security yet. |
| Super Admin cannot read institutional data | Done (policy) | n/a | n/a | Pass | Partial: needs API/direct-URL tests once routes exist. |
| Password hashing (scrypt) | Done | n/a | `User.passwordHash` | Pass | Done |
| Sessions (hashed token, HttpOnly, 8h expiry) | Done | n/a | `Session` | Token test only | Partial: DB flow untested (no Postgres here). |
| Login, lockout, audit of attempts | Done | Basic login page | `LoginAttempt`, `User` | Lockout logic tests pass | Partial: no IP rate limiting; no end-to-end test. |
| MFA | Not started | Not started | Fields only | None | **Open.** Login currently ignores `mfaEnabled`. Must be done before any real user. |
| Password reset | Not started | Not started | None | None | Open |
| Hash-chained audit log | Done | Not started | `AuditLog` | Chain/tamper tests pass | Partial: DB write path untested; no viewer screen. Insert-only DB grants not configured. |
| Institution, department, programme master data | Schema only | Not started | Schema | None | Not started |
| Document management | Schema only | Not started | `Document` | None | Not started: no storage adapter or signed URLs. |
| Consent records | Schema only | Not started | `ConsentRecord` | None | Not started |
| Seed (institution, roles, first admin from env) | Done | n/a | n/a | Not run | Partial: not run against a database. |

## Known issues
- `prisma validate` and `prisma generate` could not run in the build sandbox (Prisma engine download blocked). **The schema is unvalidated and `tsc` fails until `npm run db:generate` succeeds.** First action on a normal machine: `npm install && npx prisma validate && npm run db:generate && npm run typecheck`.
- `AuditLog @@unique([institutionId, seq])` does not enforce uniqueness for platform events (NULL institutionId) in Postgres. Fix before relying on the chain for platform events.
- Tailwind, Redis, object storage, background jobs and CI are not set up yet.

## Phases 2 to 9
Not started.
