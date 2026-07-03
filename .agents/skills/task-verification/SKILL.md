# Skill: Task Verification (`/verify`) 🟢

Verify point by point that the task was correctly implemented. Do not tell me
it's done — prove it with real code from the repository.

For each acceptance criterion, use this exact format:

- **Criterion**
- **Status**: PASS / PARTIAL / FAIL
- **File**: path/to/file.ts (line range if relevant)
- **Evidence**: exact code snippet (no pseudocode, no `...` unless the omitted lines are explicitly irrelevant)
- **Why this proves it**: one-sentence explanation

---

## Requirements

- Do not use pseudocode
- Do not use `...` unless the omitted lines are explicitly irrelevant
- If something is only partially satisfied, mark it as PARTIAL and explain what's missing
- If you find issues, report them — do not fix them in this mode
- Verification mode only: do not edit any files

---

## Security Checks

Include a dedicated section at the end:

- **Environment variables**: no `process.env` access in client components
- **Multi-tenant isolation**: all database queries filter by `workspaceId` from session
- **Auth guards**: all new routes are protected by middleware
- **Secret exposure**: no credentials, tokens, or API keys in source files

---

## Type Safety Check

Include the full literal output of `pnpm type-check`. If it fails, list each
error with file and line number.

---

Do not touch `.agents/` or `CONTEXT.md`.
