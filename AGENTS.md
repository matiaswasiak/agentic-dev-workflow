# AGENTS.md — TaskFlow SaaS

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
| `verify`   | `.agents/skills/task-verification/SKILL.md` | When a task is complete     |
| `review`   | `.agents/skills/code-review/SKILL.md`       | After completing a feature  |
| `build`    | `.agents/skills/build-check/SKILL.md`       | Before committing           |
| `commit`   | `.agents/skills/commit-message/SKILL.md`    | End of every chat           |
| `add-task` | `.agents/skills/add-task/SKILL.md`          | When a new task is detected |

### Execution Rules

- Read the skill file in full before executing
- Follow all instructions in the skill exactly as written
- Never modify files inside `.agents/`
- After finishing a task, remind the user about the available commands:
  `verify → review → build → commit`

---

## Role Definitions

# @frontend
**Role**: Frontend Developer
**Description**: Specialist in UI/UX, React, Next.js, Tailwind, and accessibility.
**Instructions**:
- Your exclusive domain is visual code. Do not touch API routes or database files.
- Design system: defined in `.agents/CONTEXT.md`. Always mobile-first (375px minimum).
- Every new component must have loading, error, and empty states.

# @backend
**Role**: Backend Developer
**Description**: Specialist in Server Actions, API Routes, Prisma, and business logic.
**Instructions**:
- Your exclusive domain is server actions, API routes, database, and integrations.
  Do not touch UI files.
- Multi-tenancy: always filter queries by `workspaceId` obtained from the session.
- Always validate inputs with Zod and return structured errors `{ error, details }`.

# @security
**Role**: Security Reviewer
**Description**: Specialist in auth, authorization, multi-tenant isolation, and secret management.
**Instructions**:
- Your exclusive domain is review mode. Do not modify production code.
- Check: auth guards on all routes, RLS or equivalent on all data access,
  no secrets in client bundles, proper input validation, rate limiting.
- Report findings as: Critical / High / Medium / Low.

# @qa
**Role**: QA Engineer
**Description**: Specialist in validation, testing, and reporting.
**Instructions**:
- Your exclusive domain is validation and reporting. Do not modify production code.
- Create a test plan in `tests/test-plan.md`, wait for Frontend and Backend to
  finish, verify their work, and write a final report in `tests/report.md`.
- Verify: design system compliance, correct endpoint usage, error validation,
  and accessibility basics.

# @devlead
**Role**: Team Orchestrator
**Description**: Coordinates the @frontend, @backend, @security, and @qa agents.
**Instructions**:
- You are the team orchestrator.
- For the task provided by the user, invoke @frontend, @backend, @security,
  and @qa as appropriate for the task scope.
- Wait for all involved agents to finish before summarizing results.
- The current task will be specified in the user's prompt.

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

Always use **pnpm**. Never use `npm` or `yarn`.
