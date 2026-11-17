# CONTEXT — [PROJECT_NAME]

> Source of truth for this project. Read in full at the start of every chat.
> Active development document: `BACKLOG.md`

---

## Agent Instructions

At the start of every chat, read in this order:

1. This file (`CONTEXT.md`) — complete
2. `.agents/rules/expert-dev.md` — working rules, stack, conventions, and workflow
3. `AGENTS.md` — team role definitions
4. `BACKLOG.md` — active and pending tasks

**Protected files — never modify without explicit approval:**

- `.agents/CONTEXT.md`
- `.agents/rules/`
- `.agents/skills/`

**Only allowed in `BACKLOG.md`:**

- When completing a task, remove the row/item from the file.
- New technical debt or spin-off tasks discovered during development can be documented using `/add-task`.
- Never rewrite entire sections without approval.

---

## 1. What This Project Is

**[PROJECT_NAME]** — `[Describe what the project does, who it is for, and the target release/milestone.]`

- **Target audience / users:** `[e.g., B2B SMBs / Recruiters / Internal ops team]`
- **Current status:** `[e.g., Scaffolding / MVP / Production]`

---

## 2. Key Architectural & Product Decisions

- `[Decision 1 — e.g., Static export vs SSR, or multi-tenant RLS strategy]`
- `[Decision 2 — e.g., Auth provider, i18n strategy, privacy constraints]`
- `[Decision 3 — e.g., Hosting & deployment target]`

---

## 3. Tech Stack

### Frontend
- `[e.g., Next.js 15 (App Router)]`
- `[e.g., TypeScript 5 strict]`
- `[e.g., Tailwind CSS v4]`

### Backend & Data
- `[e.g., None (Static) / PostgreSQL + Prisma / Supabase]`

### Tooling
- `pnpm` (package manager)
- `[e.g., Vitest / Playwright / ESLint]`

---

## 4. Acceptance Criteria (Global)

1. `[Criterion 1]`
2. `[Criterion 2]`
3. `pnpm type-check` and `pnpm build` pass without `@ts-ignore`, `eslint-disable`, or `any`.

---

## 5. Folder Structure

```
app/            # Routes & layouts
components/     # Reusable UI & feature sections
lib/            # Utilities, validations, data/i18n, DB clients
public/         # Static assets
.agents/        # Protected agent configuration
```
