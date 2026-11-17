# BACKLOG — [PROJECT_NAME]

**Next available ID**: T-04

> This file is the active task registry. Agents may only:
> - Remove rows for completed tasks
> - Add newly detected tasks at the end of the relevant section
> Never rewrite or restructure this file without user approval.

---

## 🔴 Must — Critical

| ID | Title | Area | Recommended Model | Description | Acceptance Criteria |
| --- | ----- | ---- | ----------------- | ----------- | ------------------- |
| **T-01** | **Project scaffolding & core architecture** | Core | **Reasoning Model** | Initialize project stack, strict TypeScript config, and core routing/data architecture defined in `CONTEXT.md`. | → `pnpm type-check` and `pnpm build` pass; → Core folder structure matches `CONTEXT.md` |

---

## 🟠 Should — Important

| ID | Title | Area | Recommended Model | Description | Acceptance Criteria |
| --- | ----- | ---- | ----------------- | ----------- | ------------------- |
| **T-02** | **Implement primary UI / feature module** | UI | **Fast Model** | Build responsive UI components and wire them to typed data/endpoints. | → Responsive from `375px` to desktop; → Zero `any` or `@ts-ignore` |
| **T-03** | **Milestone QA & Security Audit (`verify → review → build`)** | QA & Security | **Reasoning Model** + `@security` & `@qa` | Run single-pass verification of all acceptance criteria at the end of the milestone. | → All acceptance criteria PASS with code evidence |

---

## 🟡 Could — Desirable

| ID | Title | Area | Recommended Model | Description |
| --- | ----- | ---- | ----------------- | ----------- |
| *(Add nice-to-have improvements here)* | | | | |

---

## ✅ Completed

*(Tasks are removed from above sections when complete. History tracked via git.)*
