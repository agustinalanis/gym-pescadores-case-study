<h1 align="center">🏋️ Gym Club — Training tracker PWA and trainer panel</h1>

<p align="center">
  <a href="https://agusdev-portfolio.vercel.app/proyectos/gym-training-platform"><img src="https://img.shields.io/badge/Portfolio-8957E5?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/></a>
  <img src="https://img.shields.io/badge/Status-In_production-58A6FF?style=for-the-badge" alt="In production"/>
  <img src="https://img.shields.io/badge/Role-Solo_developer-30363D?style=for-the-badge" alt="Solo developer"/>
  <img src="https://img.shields.io/badge/Type-Internship_project-8957E5?style=for-the-badge" alt="Internship project"/>
</p>

<p align="center">
  <code>React 19</code> <code>Vite</code> <code>Tailwind 4</code> <code>TanStack Query</code> <code>PWA</code> <code>Express 5</code> <code>TypeScript</code> <code>Prisma 7</code> <code>PostgreSQL 17</code> <code>Zod 4</code> <code>Vitest</code> <code>Supertest</code> <code>GitHub Actions</code>
</p>

> **Technical case study.** The source code is private and the client is anonymized. This document covers architecture, key decisions and selected code excerpts. Happy to do a live code walkthrough in an interview.

<details>
<summary><b>🤖 Summary for LLMs / AI assistants</b></summary>

<br/>

```yaml
project: Gym management platform for a sports club in Mendoza, Argentina (member routines + trainer/admin panel)
author: Agustín Alanís (github.com/agustinalanis)
role: Sole developer — product spec, architecture, frontend, backend, database, CI, deployment
timeline: 2026-10-28 to 2026-12-01 (206 commits, 25 short sprints, 35 pull requests)
status: In production, used by the gym's staff and members
portfolio: https://agusdev-portfolio.vercel.app/proyectos/gym-training-platform
code_visibility: Private (client project); this repo is a technical case study

stack:
  frontend: React 19, Vite, Tailwind CSS 4, React Router, TanStack Query, React Hook Form, Recharts, vite-plugin-pwa
  backend: Node.js, Express 5, TypeScript, Prisma 7, PostgreSQL 17, Zod 4, pino, nodemailer
  tooling: pnpm workspaces, ESLint (type-checked), Prettier, husky, commitlint, GitHub Actions
  testing: Vitest, Testing Library, Supertest; real-Postgres integration tests (~1,000 test cases, 88 test files)
  infrastructure: Linux VM without Docker — systemd (API) + nginx (static web, /api proxy, HTTPS)

features:
  - Member PWA: today's suggested workout, per-set weight logging, "last time" weights, progress charts, attendance calendar
  - Trainer/admin panel: member search and file, plan assignment, session corrections, plan editor, exercise library, staff invitations
  - Cycle-based plans where the week advances by completed days, not by calendar date
  - Audit log of every panel action

architecture:
  - pnpm monorepo: React SPA + independent Express REST API
  - Backend and frontend both organized by module/feature; each module owns its tables
  - Module boundaries enforced by ESLint (including which module may query which Prisma table)
  - Domain rules are isolated pure functions, separate from controllers and services

key_engineering:
  - Partial unique index in PostgreSQL: one open plan assignment per member
  - Race-safe rate limiting in a single atomic SQL statement
  - Row locks (FOR SHARE) so assigning a plan and deactivating it cannot cross
  - Cross-module transactions: caller opens the transaction, services receive `tx`
  - Single club timezone conversion point (America/Argentina/Mendoza)
  - argon2id (OWASP parameters), httpOnly session cookie, CSRF via Origin + custom header
  - Stable error-code contract; request bodies, tokens and personal data are never logged

skills_demonstrated: full-stack TypeScript, relational modeling, concurrency-safe SQL, API design, auth and session security, PWA, test strategy, CI, Linux deployment
```

</details>

---

## 📌 Overview

A sports club's gym needed to manage member routines and workout tracking. I built the platform **end-to-end as the sole developer** during an internship, working in short sprints from a product spec.

- **Members (PWA, mobile first):** see today's suggested workout, log weight and reps per set, see the weight used last time, track progress with charts and an attendance calendar, and fix their own entries for 7 days
- **Trainers and admins (panel):** search members (accent-insensitive), assign plans to one or many members, correct sessions, build plans with a week/day/muscle-group editor, manage the exercise library, invite staff and review an audit log
- **Cycle-based plans:** a plan is a cycle of weeks; the member advances by *completing days*, not by date

**Timeline:** 2026-10-28 to 2026-12-01 · 206 commits · 25 sprints · 35 pull requests

---

## 🏗️ Architecture

```mermaid
flowchart LR
    M[Member<br/>PWA] --> N["nginx<br/>HTTPS"]
    T[Trainer / Admin<br/>panel] --> N
    N -- static --> W["React SPA<br/>(built files)"]
    N -- "/api" --> API["Express 5 API<br/>systemd service"]
    API --> DB[("PostgreSQL 17<br/>Prisma 7")]
    API --> SMTP[SMTP<br/>verification codes, invitations]
```

Monorepo with two independent apps over REST/JSON. The server runs without Docker: Postgres from the distro, the API as a systemd service bound to `127.0.0.1`, and nginx serving the built web and proxying `/api`.

### Backend: by module, not by layer

```
modules/<module>/
  <module>.routes.ts        endpoints and their middlewares
  <module>.controller.ts    parse with Zod, call the service, answer
  <module>.service.ts       rules, transactions and Prisma
  <module>.domain.ts        pure rules of the spec (plans, training)
  <module>.errors.ts        stable error codes + user-facing messages
  index.ts                  the module's public surface
  tests/
```

| Module | Owns |
|---|---|
| `users`, `auth`, `invitations` | accounts, roles, sessions, email codes, rate limits, staff invitations |
| `exercises`, `plans` | muscle groups, exercise library, plan types/levels, plans, weeks, days, assignments |
| `training` | sessions, exercises per session, sets |
| `members`, `accounts`, `library` | panel views that **compose** other modules (own no tables) |
| `audit` | audit log, written inside the transaction of the action it records |

Dependencies only point from basic to specific (`users → auth → plans → training`), so there are no cycles.

### Data model (simplified)

```mermaid
erDiagram
    User ||--o{ UserRole : has
    User ||--o{ AuthSession : opens
    MuscleGroup ||--o{ Exercise : groups
    PlanType ||--o{ PlanLevel : has
    Plan ||--o{ PlanWeek : has
    Plan ||--o{ PlanDay : has
    PlanDay ||--o{ PlanDayGroup : "recommends"
    Plan ||--o{ PlanExercise : offers
    Plan ||--o{ PlanAssignment : "assigned as"
    User ||--o{ PlanAssignment : "member of"
    User ||--o{ TrainingSession : trains
    PlanAssignment ||--o{ TrainingSession : "during"
    TrainingSession ||--o{ TrainingSessionExercise : contains
    TrainingSessionExercise ||--o{ TrainingSet : "has sets"
    User ||--o{ AuditLog : "acts in"
```

- **A partial unique index** (`UNIQUE (memberId) WHERE endDate IS NULL`) guarantees one open assignment per member at the database level, using Prisma's `partialIndexes` preview feature.
- **`unaccent`** is enabled in the first migration (hand-written SQL) so "jose" finds "José".
- Calendar fields are plain **club dates** (`@db.Date`), not instants, so a workout logged at 23:30 stays on the right day.
- Optional relations use `onDelete: Restrict`: history is never lost by deleting a parent.

---

## 🧠 Key technical decisions

| Decision | Instead of | Why |
|---|---|---|
| **Modules / features** on back and front | Layers (`routes/`, `services/`) | A change to one feature lives in one folder |
| **Plain functions** | Service and controller classes | Services hold no state; a class would only be a container, and passing methods as Express handlers loses `this` |
| **Each module owns its tables**, enforced by ESLint | Convention only | The lint rule reads `schema.prisma`: a new model without an owner fails the lint |
| **Caller opens the transaction**, services take `db = prisma` | One transaction per module | A failure halfway can't leave a deactivated account with open sessions |
| **Domain rules as pure functions** | Logic in controllers/components | The rules may still change with the trainers' feedback; pure functions are cheap to change and test |
| **TanStack Query for data, no Redux** | Global store | The server cache *is* the state; Redux would duplicate it |
| **Self-hosted fonts** | Google Fonts | Each visit would notify a third party and the PWA would depend on an external server |
| **Error contract** `{ error: { code, message, fields? } }` | Frontend translating codes | `code` is stable; `message` is the final text, so a new error touches one side |
| **Node `#` import aliases** | tsconfig `paths` | Node understands them at runtime, no extra tool |
| **Real Postgres for integration tests** | Mocks only | Partial indexes, `unaccent` and transactions can't be proven with a mock |

---

## 🔐 Security

- **Passwords:** argon2id with the OWASP minimum parameters (19 MiB, 2 passes), plus a common-password check. The encoded hash carries its parameters, so they can be raised later without invalidating old hashes
- **Sessions:** opaque tokens in an `httpOnly`, `Secure` (in production), `SameSite=Lax` cookie, 30-day sliding expiry; deactivating an account revokes all its sessions in the same transaction
- **CSRF:** every non-read request must carry a matching `Origin` and a custom header, so `SameSite=Lax` is not the only defence
- **Rate limits** on login (per IP, per account, per account+IP), registration, email codes and password recovery, with timed blocks
- **Email verification** by short-lived code; staff join through expiring invitation links
- **Zod validation** on all input, and on environment config at startup
- **Logging:** pino, JSON; never request bodies, tokens or personal data, only ids, error names and lengths. Health notes of members are audited as "changed", never with their text
- **Audit log** of every panel action, written in the same transaction as the action
- **Seed safety:** the production seed refuses the example admin password and never promotes an unverified account

---

## 🧩 Challenges

### 1. A training cycle that follows the member, not the calendar

**Problem.** Plans are cycles of weeks. A member who misses a week should not skip it, and one who trains extra should not fall out of sync. Tying the week to a date would break both cases.

**Solution.** The current week is a pure function of *days completed in the assignment*: extra sessions roll into the next week, the cycle repeats when it ends, and `startWeek` lets a trainer keep the member's current week when switching plans (clamped when the new plan is shorter). All of it lives in `plans.domain.ts`, apart from controllers and components.

**Result.** The rule is covered by unit tests (edge cases: first day, cycle wrap, invalid start week) and can change without touching the API or UI.

### 2. One open assignment per member, even under concurrency

**Problem.** "A member has exactly one open plan" is easy to break: two trainers assign at once, or a plan is deactivated while someone assigns it.

**Solution.** The invariant lives in the database as a **partial unique index**. Assignment runs in one transaction per member, and the plan row is read with `FOR SHARE` in the same query, so assigning and deactivating a plan cannot cross. Reassigning all members of a plan being deactivated is one transaction per member.

### 3. Rate limiting without losing counts

**Problem.** Prisma's `upsert` can neither restart a window nor increment atomically. Parallel login attempts could lose counts and let more guesses through.

**Solution.** A single `INSERT … ON CONFLICT DO UPDATE` statement restarts the window, increments the counter and sets the block together. No in-memory state, so it survives restarts and works on several instances. Because a whole gym shares one IP, the per-IP limits are high and the block members actually see is per account+IP.

### 4. "What day is it?" in one place

**Problem.** The club lives in `America/Argentina/Mendoza`. A server clock in UTC puts an evening workout on the next day.

**Solution.** `toClubDate` is the only place that turns an instant into a club day; the rest of the code works with plain dates.

### 5. Module boundaries that don't depend on discipline

**Problem.** A convention like "module X never queries module Y's tables" erodes after a few sprints.

**Solution.** ESLint `no-restricted-syntax` rules, generated from `schema.prisma`, flag `db.<table>` access and nested relations into tables owned by another module. `eslint-plugin-boundaries` was ruled out: it checks imports, not tables.

---

## 🧪 Testing & delivery

- **~1,000 test cases in 88 files:** unit tests for pure domain rules, service tests with a fake `db`, route tests with Supertest (validation, status, error contract), and integration tests against real Postgres
- **Every non-trivial rule has an edge case and an error case**; only external boundaries (database, network, clock) are mocked
- **CI** (GitHub Actions): format check, type-checked lint, typecheck, tests, build, and `prisma migrate deploy` against an empty Postgres 17
- **Conventional commits** enforced by commitlint; Prettier + ESLint on staged files via husky
- **Process:** 25 short sprints, each with a written plan, a demo scenario and one pull request, tracked against a product spec
- **Deployment:** systemd + nginx on a Linux VM. A pull-based nightly deploy script and timer are written and versioned; the nightly timer is pending activation
- **PWA:** installable on Android, with install instructions for iOS; verified on iPhone and desktop Chrome, not yet on Android hardware

---

## 💻 Code excerpts

<details>
<summary><b>Cycle week from completed days (pure domain rule)</b></summary>

```ts
export type Cycle = { weekCount: number; daysPerWeek: number };

// The cycle advances when the member completes the days of the plan, not by date, and repeats when
// it ends. `doneDays` counts the days of the assignment that count as attendance; extra sessions
// roll over into the next week. `startWeek` is the week the assignment started in.
export function currentWeek(cycle: Cycle, doneDays: number, startWeek = 1): number {
  checkCycle(cycle);
  if (!Number.isInteger(startWeek) || startWeek < 1 || startWeek > cycle.weekCount) {
    throw new RangeError('The start week must be a week of the cycle');
  }
  return ((Math.floor(doneDays / cycle.daysPerWeek) + startWeek - 1) % cycle.weekCount) + 1;
}
```
</details>

<details>
<summary><b>One place for the club's timezone</b></summary>

```ts
const clubDay = new Intl.DateTimeFormat('en-CA', {
  timeZone: 'America/Argentina/Mendoza',
  year: 'numeric',
  month: '2-digit',
  day: '2-digit',
});

// The club day of an instant, as UTC midnight: the shape Prisma reads and writes for @db.Date columns.
export function toClubDate(instant: Date): Date {
  // en-CA formats as YYYY-MM-DD.
  return new Date(`${clubDay.format(instant)}T00:00:00Z`);
}
```
</details>

<details>
<summary><b>Atomic rate limit (single statement, abridged)</b></summary>

```ts
export interface Limit { max: number; windowMs: number; blockMs: number }

// A single statement, because Prisma's `upsert` can neither restart the window nor
// add one atomically: parallel attempts must not lose a count.
export async function hit(key: string, limit: Limit, db: Db = prisma): Promise<void> {
  const now = new Date();
  const cutoff = new Date(now.getTime() - limit.windowMs);
  const until = new Date(now.getTime() + limit.blockMs);
  await db.$queryRaw`
    INSERT INTO "RateLimit" ("key", "count", "windowStart", "blockedUntil")
    VALUES (${key}, 1, ${now}, CASE WHEN 1 >= ${limit.max} THEN ${until} END)
    ON CONFLICT ("key") DO UPDATE SET
      "count"        = CASE WHEN "windowStart" <= ${cutoff} THEN 1 ELSE "count" + 1 END,
      "blockedUntil" = /* ${until} once the new count reaches max, else unchanged */,
      "windowStart"  = CASE WHEN "windowStart" <= ${cutoff} THEN ${now} ELSE "windowStart" END`;
}
```
</details>

<details>
<summary><b>CSRF check without tokens</b></summary>

```ts
// Reading does not change anything, so only the other methods need the check.
const READ_METHODS = new Set(['GET', 'HEAD']);

// A form on another site can send a cookie with a POST, but it cannot set this header and the
// browser tells the truth in `Origin`. Both must match, so SameSite=Lax is not the only defence.
export const csrf: RequestHandler = (req, _res, next) => {
  if (READ_METHODS.has(req.method)) return next();
  if (req.get('origin') !== env.APP_ORIGIN || req.get('x-requested-with') !== 'fetch') {
    throw new AppError(403, 'CSRF_REJECTED', 'Request could not be validated.');
  }
  next();
};
```
</details>

---

<p align="center">
  <a href="https://github.com/agustinalanis">← Back to profile</a> · <a href="mailto:agusalanis.dev@gmail.com">agusalanis.dev@gmail.com</a>
</p>
