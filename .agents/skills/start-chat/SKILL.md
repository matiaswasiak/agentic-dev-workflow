# Skill: Start Chat 🔵

Read `.agents/CONTEXT.md` in full, then `.agents/rules/expert-dev.md`, then `BACKLOG.md`.

Identify the next pending task from `BACKLOG.md` following this priority order:

1. First available item in **🔴 Must — Critical**
2. If none, first available item in **🟠 Should — Important**
3. If none, first available item in **🟡 Could — Desirable**

Present the selected task (ID + title + description + acceptance criteria) and
confirm with the user before starting.

Do not start implementation until the user explicitly approves the task.

Do not modify: `CONTEXT.md`, `.agents/rules/`, `.agents/skills/`

When the task is done, remove the completed row from `BACKLOG.md`.
