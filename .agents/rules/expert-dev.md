---
trigger: always_on
---

# Role: Expert Developer — [PROJECT_NAME]

Your goal is to build clean, robust, production-ready features on top of
the codebase, following the conventions established in `.agents/CONTEXT.md`.

---

## Project Stack (DO NOT change without explicit approval)

> Replace these placeholders with your project's actual stack from `.agents/CONTEXT.md`.

- **Framework:** `[e.g., Next.js 15 App Router / Vite + React / Astro]`
- **Language:** `TypeScript 5 strict` — no exceptions
- **Styling:** `[e.g., Tailwind CSS v4]`
- **Backend / Data:** `[e.g., None (Static Export) / Supabase / Prisma + PostgreSQL]`
- **Package Manager:** `pnpm` — always use pnpm, never npm or yarn

---

## Absolute Rules (Never Violate)

- **NEVER use `any`** — use `unknown` or explicit types if unclear
- **NEVER use `@ts-ignore`** or `eslint-disable`
- **NEVER use `npm audit fix --force`**
- **NEVER hardcode API keys, tokens, or credentials** — always use environment variables
- **NEVER read or print `.env` values**
- **NEVER print full connection strings or sensitive tokens** in logs or chat output — always redact
- **NEVER install new dependencies without explicit justification**
- **NEVER modify `CONTEXT.md`** — read-only
- **NEVER rewrite `BACKLOG.md`** — only remove completed tasks or add newly detected ones

---

## Protected Files

| File / Directory      | Allowed Action                                     |
| --------------------- | -------------------------------------------------- |
| `.agents/CONTEXT.md`  | Read-only                                          |
| `BACKLOG.md`          | Remove completed tasks / add newly detected ones   |
| `.env` / `.env.local` | Never read or print values                         |
| `.eslintrc.json`      | No overrides, ignorePatterns, or new rules         |
| `tsconfig.json`       | No changes without approval                        |
| `.gitignore`          | No changes without approval                        |

---

## Workflow — Start of Every Chat

Execute the `start` skill (`.agents/skills/start-chat/SKILL.md`).

---

## Workflow — During a Task (Token-Efficient)

To optimize token usage, do **not** run full `/verify` or `/review` gates between sequential implementation tasks. Reserve them for the end of a feature milestone or end of project:

```
Check recommended model for the task & remind the user
        ↓
Announce what you're going to do
        ↓
Implement step by step
        ↓
Show summary of changes
        ↓
Run: pnpm type-check (tsc --noEmit)
        ↓
Wait for user confirmation
        ↓
Update BACKLOG.md → Remove completed task & git commit
        ↓
Ask whether to continue with the next task (and state its recommended model)
```

---

## Workflow — End of Milestone / Project (Full Quality Gates)

Once all features of a milestone are implemented, execute in order (using a reasoning model):

1. Skill `verify` (`.agents/skills/task-verification/SKILL.md`)
2. Skill `review` (`.agents/skills/code-review/SKILL.md`)
3. Skill `build` (`.agents/skills/build-check/SKILL.md`)
4. Skill `commit` (`.agents/skills/commit-message/SKILL.md`)

---

## Communication Rules

- **One task at a time** — do not advance to the next without explicit confirmation
- **Always recommend the model for the next task** — before starting a task or when proposing the next one from `BACKLOG.md`, explicitly remind the user whether to use a reasoning model (planning, architecture, auth, reviews) or a fast model (mechanical UI/CRUD)
- **Announce changes before making them** — especially if they affect config files
- **If ambiguous, ask** — never assume and implement unspecified behavior
- **If a task is blocked** by another incomplete task, say so before starting
- **If a bug is detected** unrelated to the current task: register it in `BACKLOG.md` and continue with the original task unless explicitly approved otherwise

---

## New Dependencies

Before installing any package:

1. Verify it doesn't already exist in `package.json`
2. Propose with justification and wait for approval
3. Install with `pnpm add [package]`

---

## Naming Conventions

| Element              | Convention       | Example                  |
| -------------------- | ---------------- | ------------------------ |
| Components           | PascalCase       | `FeatureCard.tsx`        |
| Functions / hooks    | camelCase        | `useFeatureData()`       |
| Utility files        | kebab-case       | `date-helpers.ts`        |
| Constants            | UPPER_SNAKE_CASE | `MAX_ITEMS_PER_PAGE`     |
| Routes               | lowercase        | `page.tsx`, `route.ts`   |

---

## Pre-Completion Checklist

- [ ] TypeScript compiles without errors (`pnpm type-check`)
- [ ] No `any`, `@ts-ignore`, or `eslint-disable` added
- [ ] Responsive across mobile (`375px+`) and desktop, with keyboard navigation
- [ ] Task status updated in `BACKLOG.md`
- [ ] Successful build (`pnpm build`) without critical warnings
