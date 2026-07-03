# BACKLOG — TaskFlow SaaS

**Next available ID**: T-07

> This file is the active task registry. Agents may only:
> - Remove rows for completed tasks
> - Add newly detected tasks at the end of the relevant section
> Never rewrite or restructure this file without user approval.

---

## 🔴 Must — Critical

| ID | Title | Area | Description | Acceptance Criteria |
| --- | ----- | ---- | ----------- | ------------------- |
| **T-01** | **Fix billing webhook idempotency** | Billing | Payment processor webhooks can trigger duplicate subscription upgrades when retried. No idempotency key check exists. | → Duplicate webhook events do not create duplicate subscription records; → Idempotency key stored and checked before processing |
| **T-02** | **Add rate limiting to auth endpoints** | Auth | `/api/auth/login` and `/api/auth/register` have no rate limiting. Vulnerable to brute force and enumeration attacks. | → Max 10 requests/minute per IP on login; → Max 5 requests/minute per IP on register; → Returns 429 with `Retry-After` header |

---

## 🟠 Should — Important

| ID | Title | Area | Description | Acceptance Criteria |
| --- | ----- | ---- | ----------- | ------------------- |
| **T-03** | **Add real-time notifications** | Notifications | Current notification system requires page refresh. Users miss important updates. | → New task assignments appear without refresh; → Badge count updates in real-time; → Uses existing notification model |
| **T-04** | **Task bulk actions** | Tasks | Users can only act on one task at a time. Power users with large task lists need batch operations. | → Checkbox selection on task list; → Bulk: assign, change status, change priority, delete; → Confirmation modal before bulk delete |
| **T-05** | **Export tasks to CSV** | Tasks | Teams need to export task data for external reporting tools. | → Export button in task list toolbar; → Exports all tasks matching current filters; → CSV includes: ID, title, assignee, status, priority, deadline, project |

---

## 🟡 Could — Desirable

| ID | Title | Area | Description |
| --- | ----- | ---- | ----------- |
| **T-06** | **Dark mode support** | UI | Add a dark/light theme toggle. Currently hard-coded to light mode. |

---

## ✅ Completed

*(Tasks are removed from above sections when complete. History tracked via git.)*
