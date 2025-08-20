# NestJS Coding Guidelines

> **Purpose**\
> Provide a concise, opinion‑ated baseline for writing, documenting, testing and reviewing NestJS back‑ends. Feel free to tailor any rule to your team’s needs.

---

## 1 — Language & Standards

- **Target runtime:** Node 18 LTS or later.
- **TypeScript:** Always use the latest stable compiler supported by NestJS.
- **ECMAScript features:** Prefer modern syntax (`??`, `?.`, `Array.at`, `for…of`). Replace *legacy* constructs (`var`, nested callbacks, `require`) with modern equivalents (`let`/`const`, `async/await`, `import`).
- **Strict mode:** Keep `"strict": true` (and related flags) in *tsconfig.json*.
- **SOLID principles:** Design modules and classes to honour **S**ingle‑responsibility, **O**pen‑closed, **L**iskov, **I**nterface‑segregation and **D**ependency‑inversion.
- **Persistence layer:** Only **repositories** may access the DB. Services depend on repositories, not on raw ORM/query logic.

---

## 2 — Naming Conventions

| Element             | Style                    | Example                        |
| ------------------- | ------------------------ | ------------------------------ |
| Variables           | **camelCase**            | `totalCost`, `userEmail`       |
| Functions / Methods | **camelCase**            | `calculateTax()`, `findById()` |
| Classes & Enums     | **PascalCase**           | `UserService`, `OrderStatus`   |
| Constants           | **UPPER\_SNAKE\_CASE**   | `DEFAULT_TIMEOUT_MS`           |
| Interfaces & DTOs   | **PascalCase** + suffix  | `CreateUserDto`                |
| Files               | **kebab‑case**           | `user.controller.ts`           |
| Directories         | **kebab‑case (English)** | `personal-progress/`           |

### General Rules

1. **English only.** Identifiers, comments and commit messages in clear English.
2. **Be descriptive but concise.** E.g. `currentExchangeRate`, not `cer`.
3. **Boolean names** start with `is`, `has`, `can`, `should`.
4. **Fix typos & Spanish folder names** during reviews. Example: `acance-persolan` → `personal-progress`.

### Enumerations

- Prefer \*\*TypeScript \*\*\`\` (or `const enum` / literal unions) instead of hard‑coded strings.
  ```ts
  export enum OrderStatus {
    PENDING   = 'PENDING',
    SHIPPED   = 'SHIPPED',
    DELIVERED = 'DELIVERED',
  }
  ```
- Accept external strings only at the API boundary; convert them to enums immediately.

---

## 3 — Project Structure

```
src/
├── app.module.ts        # Root module
├── <feature>/           # One folder per bounded context
│   ├── dto/
│   ├── <feature>.controller.ts
│   ├── <feature>.service.ts
│   └── <feature>.module.ts
├── common/              # Shared code (guards, pipes…)
└── main.ts              # Bootstrap
```

- Organise **by feature first**, then by artifact type.
- No feature code in `common/`. Shared utilities only.

---

## 4 — Comments & Documentation

- Document **every exported symbol** with **TSDoc/JSDoc**.
- Start with a one‑sentence summary → blank line → params, returns, examples.
- Keep inline comments minimal—only when intent is non‑obvious.

```ts
/**
 * Calculates the gross amount including tax.
 *
 * @param netAmount - Amount before tax, in cents.
 * @param taxRate   - Tax rate as a fraction (e.g. 0.19 = 19 %).
 * @returns Gross amount in cents.
 */
export function addTax(netAmount: number, taxRate: number): number {
  return Math.round(netAmount * (1 + taxRate));
}
```

---

## 5 — Error Handling

- Throw **typed NestJS exceptions** (`BadRequestException`, etc.).
- Map low‑level errors to domain‑specific ones at module boundaries.
- Never swallow errors; log via NestJS `Logger` or **pino**.
- Replace magic strings with enums/literal types to avoid typos.

---

## 6 — Asynchronous Code

- Prefer `async/await` over `.then()` chains.
- Use `Promise.allSettled()` for parallel tasks where partial failure is OK.

---

## 7 — Testing Strategy

| Layer       | Tool(s)                  | Goal                                    |
| ----------- | ------------------------ | --------------------------------------- |
| Unit        | Jest + `@nestjs/testing` | ≥ 90 % branch coverage per class        |
| Integration | Supertest                | Spin up in‑memory server (`app.init()`) |
| E2E         | Bruno / Postman          | Define flows in `tests/e2e/`            |

> **Tip:** Use a dedicated test DB; reset state between suites.

---

## 8 — Linting & Formatting

- **ESLint** (`@typescript-eslint`, `eslint-plugin-nestjs`).
- **Prettier** enforced via `.prettierrc` + `lint-staged` pre‑commit hook.
- CI fails on any lint/format error.

---

## 9 — Git Workflow

1. **Conventional Commits** (`feat:`, `fix:`, `docs:` …).
2. Short‑lived feature branches off `develop`.
3. PR requires **≥1 approval** + green CI.

**Commit skeleton**

```
<type>(scope): <subject>

<body>

<footer>
BREAKING CHANGE: <details>
Refs: <ticket-id>
```

---

## 10 — CI / CD

- Pipeline: `npm ci` → `npm run lint` → `npm run test`.
- Auto‑deploy to **staging**; production deploys require manual approval.

---

## 11 — Dependency Management

- Pin versions with caret (`^`); lockfile committed.
- Run `npm audit --production` weekly.

---

## 12 — Performance

- Offload CPU‑heavy tasks to Worker Threads / external queues.
- Cache expensive lookups with NestJS cache manager or Redis.
- Profile with **clinic.js** before optimising.

---

## 13 — Security Checklist

| Area        | Recommendation                     |
| ----------- | ---------------------------------- |
| Validation  | DTO + `class-validator`; fail fast |
| AuthN/AuthZ | Passport strategies; role guards   |
| HTTPS       | Enforce in production              |
| Headers     | Enable **Helmet**                  |
| Rate limit  | `@nestjs/throttler` or ingress     |
| Secrets     | Never log secrets; use env stores  |

---

## 14 — Code Review Checklist

- **Functionality:** Meets acceptance criteria; edge cases covered.
- **Readability:** Clear naming; small, focused functions.
- **SOLID:** Single responsibility, proper abstractions, DI.
- **Legacy cleanup:** Any `var`/callback usage replaced with modern constructs.
- **Folder names:** English, typo‑free (e.g. `acance-persolan` → `personal-progress`).
- **Testing:** Sufficient unit/integration coverage; tests pass.
- **Error handling:** Typed exceptions; no silent failures.
- **Performance & Security:** No obvious bottlenecks; input validated; secrets safe.

---

**Last updated:** 2025‑06‑16

*Keep this document alive—update as the team evolves.*

