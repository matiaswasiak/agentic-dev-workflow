# Skill: Code Review (`/review`) 🟡

Do a full analysis of everything implemented in this chat. Review the current
code and check the following categories. If a category looks good, say so
explicitly — but only after checking it carefully.

---

## Quality & Best Practices

- Violations of project conventions (see `.agents/rules/expert-dev.md`)
- Code that could be cleaner, more readable, or better organized
- Naming conventions
- Repeated or redundant code that could be abstracted

## Bugs & Potential Issues

- Existing bugs or logic errors
- Edge cases that aren't being handled
- Anything that could break under certain conditions (race conditions, missing null checks, etc.)

## Security

- Server Actions that don't validate session before operating
- Queries missing `workspaceId` filter (multi-tenant isolation breach)
- Client components importing server-only secrets
- Missing input sanitization or schema validation

## Performance

- Unnecessary re-renders or expensive operations in client components
- N+1 queries or missing `include`/`select` on Prisma queries
- Missing `loading.tsx` / `Suspense` boundaries for async components

## Completeness

- Missing functionality that should be part of this task
- Incomplete implementations or TODOs left behind
- Missing error states, loading states, or empty states in UI

## Structure & Maintainability

- Files or components that should be split or reorganized
- Missing or insufficient comments/documentation
- Exports that could be better organized

---

## Issue Format

For each issue found, specify:

1. **What** — description of the problem
2. **Where** — file path and line range
3. **Why** — why it's a problem
4. **How to fix** — concrete suggestion

Also label each finding as one of:

- `Confirmed issue` — definitely wrong or broken
- `Likely issue` — very probably wrong but needs confirmation
- `Potential risk / tradeoff` — not wrong now but worth discussing

---

## Review Mode Rules

- Do not edit any files
- Do not apply fixes
- Do not change config, docs, or examples
- Review the current state only
- Do not mention previously fixed issues as current findings
- Do not touch `.agents/` or `CONTEXT.md`
