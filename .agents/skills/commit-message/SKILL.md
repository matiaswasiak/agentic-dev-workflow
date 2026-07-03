# Skill: Commit Message (`/commit`) ⚫

Generate a Git commit message in English based on everything done in this chat.

Follow this exact structure:

---

## Title (first line)

Use the Conventional Commits format:

```
type(scope): short description
```

- **Types**: `feat`, `fix`, `refactor`, `chore`, `docs`, `style`, `test`
- **Max 72 characters**
- **Imperative mood**: "add", "fix", "update" — not "added" or "adding"

---

## Body (after a blank line)

- Bullet points (`-`) summarizing every relevant change made in this chat
- Cover all modifications, additions, deletions, and fixes
- Include only changes that are ready to stage
- Do not include speculative work, rejected changes, or temporary experiments
- Be specific and concise per bullet

---

## Output Rules

Only output the commit message. No explanations, no extra text.

---

## Example

```
feat(tasks): add priority filtering to task list

- Add priority filter dropdown to TasksTable toolbar
- Update getPaginatedTasks server action to accept priority param
- Add Zod validation for priority filter input
- Update BACKLOG.md: remove B-12
```
