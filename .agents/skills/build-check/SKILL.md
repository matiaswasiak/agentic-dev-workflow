# Skill: Build Check & Fix (`/build`) 🔴

Run `pnpm build` and `pnpm type-check` on the current codebase and list every
warning and error that appears. Show the full terminal output first.

Then fix all of them following these rules.

---

## For Every Warning/Error Found

1. **Identify** — What it is and where it appears (file, line, component)
2. **Explain** — Why it's happening and why it's a problem
3. **Fix** — Resolve it using the best practice for the technology involved

---

## Rules for Fixes

- No shortcuts, no silencing warnings with comments or config flags
- Zero `eslint-disable`, zero `@ts-ignore`, zero `as any`
- If a type is wrong, fix the type — don't cast
- If an import is unused, remove it
- If a dependency is missing, add it properly
- Every fix must leave the code in a better state, not just "passing"

---

## Project-Specific Rules

- Package manager is pnpm — never use npm or yarn
- Never use `any` — use `unknown` if the type is unclear
- Never hardcode credentials — always use environment variables
- Never edit files in `lib/db/generated/` — re-run `pnpm prisma generate` instead

---

## After All Fixes

- Run `pnpm type-check` again
- Confirm that it passes with zero warnings and zero errors
- Show the final terminal output
- List a summary of all changes made, grouped by file
- Explicitly mention any behavior changes introduced by the fixes
