# AGENTS.md — [PROJECT_NAME]

> AI agent instructions. This file is read at the start of every session.

---

## Startup Sequence

At the beginning of **every chat**, read these files in order:

1. `.agents/CONTEXT.md` — full project context, stack, modules, architecture
2. `.agents/rules/expert-dev.md` — coding rules, stack conventions, protected files, workflows
3. `BACKLOG.md` — current task backlog and priorities

**Do not start implementing anything** until you run the `start` skill (see below).

---

## Skills (Commands)

When the user says any of these keywords, read and execute the corresponding
file from `.agents/skills/`:

| Command    | File                                        | When to Use                 |
| ---------- | ------------------------------------------- | --------------------------- |
| `start`    | `.agents/skills/start-chat/SKILL.md`        | Beginning of every chat     |
| `verify`   | `.agents/skills/task-verification/SKILL.md` | At milestone / feature end  |
| `review`   | `.agents/skills/code-review/SKILL.md`       | At milestone / feature end  |
| `build`    | `.agents/skills/build-check/SKILL.md`       | Before committing           |
| `commit`   | `.agents/skills/commit-message/SKILL.md`    | End of every task / chat    |
| `add-task` | `.agents/skills/add-task/SKILL.md`          | When a new task is detected |

### Execution Rules

- Read the skill file in full before executing
- Follow all instructions in the skill exactly as written
- Never modify files inside `.agents/` without explicit user approval
- **Before starting a task (and when proposing the next task), ALWAYS inform the user which model is recommended for that task** (see Model & Orchestration Strategy below) so they can switch models if desired.
- **Token-Efficient Quality Gates:**
  - **Between individual tasks (`During a Task`):** Run only the fast type-check (`pnpm type-check` / `tsc --noEmit`), update `BACKLOG.md`, and `commit`. Do NOT run `verify` or `review` after every small task to avoid burning tokens on repeated file reads.
  - **At the end of a milestone / project (`End of Milestone / Chat`):** Run the full pipeline `verify → review → build → commit` once over the completed work.

---

## Model & Orchestration Strategy

| Phase / Task Type | Recommended Model Profile | Why & When to Use |
| ----------------- | ------------------------- | ----------------- |
| **Planning, Architecture, Auth & Security** | **Mid/High Reasoning Model** *(e.g. Argon Medium, Claude Sonnet/Opus)* | System architecture, visual reference analysis, routing/i18n setup, auth/RLS policies, and hard bugs. |
| **Mechanical UI, CRUD & Boilerplate** | **Fast / Cost-Effective Model** *(e.g. Hydrogen Medium, Flash)* | Building React/Tailwind components, forms, tables, and wiring typed data following an already-defined architecture. |
| **Final Audit, QA & Quality Gates (`verify`, `review`)** | **Reasoning Model** + Parallel `@security` & `@qa` subagents | Running `/verify`, `/review`, `/build`, and launching `@security` and `@qa` in parallel once at milestone completion. |

> **Orchestration Rule:** Avoid multi-agent teams (`@devlead`) during sequential single-file UI tasks to prevent merge conflicts and excessive token/quota usage. Reserve parallel subagents (`@security` + `@qa`) for milestone verification.

---

## Role Definitions

# @frontend
**Role**: Frontend Developer
**Description**: Specialist in UI/UX, responsive layouts, accessibility (WCAG AA), and design systems.
**Instructions**:
- Your exclusive domain is visual code. Do not touch API routes or database files.
- Always design mobile-first (`375px` minimum) with keyboard navigation and semantic HTML.
- Every interactive flow must handle loading, error, and empty states.

# @backend
**Role**: Backend Developer
**Description**: Specialist in Server Actions, API Routes, database queries, and business logic.
**Instructions**:
- Your exclusive domain is server actions, API routes, database, and integrations. Do not touch UI files.
- Always validate inputs with schemas (e.g., Zod) and enforce authorization/tenant isolation on every query.

# @security
**Role**: Security Reviewer
**Description**: Specialist in auth, authorization, data isolation, and secret management.
**Instructions**:
- Your exclusive domain is review mode. Do not modify production code.
- Check: auth guards, data isolation, no secrets/PII in client bundles, safe external links (`rel="noopener noreferrer"`), and input validation.
- Report findings as: Critical / High / Medium / Low.

# @qa
**Role**: QA Engineer
**Description**: Specialist in acceptance criteria verification, testing, and reporting.
**Instructions**:
- Your exclusive domain is validation and reporting. Do not modify production code.
- Verify all acceptance criteria in `.agents/CONTEXT.md` and `BACKLOG.md`, responsive behavior, and accessibility basics.

# @devlead
**Role**: Team Orchestrator
**Description**: Coordinates the @frontend, @backend, @security, and @qa agents.
**Instructions**:
- You are the team orchestrator.
- For large cross-domain tasks, invoke @frontend, @backend, @security, and @qa as appropriate.
- Wait for all involved agents to finish before summarizing results.

---

## Absolute Rules (Never Violate)

- **NEVER use `any`** — use `unknown` if the type is unclear
- **NEVER use `@ts-ignore`** or `eslint-disable`
- **NEVER hardcode API keys, tokens, or credentials** — always environment variables
- **NEVER read or print `.env` values** in chat output
- **NEVER install new dependencies without explicit justification**
- **NEVER modify `CONTEXT.md`** — read-only

---

## Package Manager

Always use **pnpm** (or the project's declared package manager in `CONTEXT.md`).
