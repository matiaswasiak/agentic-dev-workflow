# Skill: Add Task to Backlog (`/add-task`)

Use this skill when, during implementation of a task, one of the following
scenarios occurs.

---

## Scenario A — Spin-off (Related Task Discovered)

A problem or improvement related to the current task is discovered, but it
**does not block** completion of the current task.

**Rules:**

1. Do not interrupt the current task — finish it first.
2. Assign the next available ID (see `**Next available ID**` in the `BACKLOG.md`
   header and update it).
3. Determine the correct MoSCoW priority:
   - **Must**: blocks security or core functionality.
   - **Should**: significantly impacts DX/UX.
   - **Could**: desirable improvement without urgency.
4. Add the new row at the **end** of the corresponding section.
5. In the description, add `Detected during T-XX.` if the context is useful.
6. For Must/Should: include acceptance criteria with `→`.
7. Inform the user of the new item before continuing.

**Format for Must/Should:**

```
| **T-XX** | **Item title** | Area | Brief description. Detected during T-YY. | → Criterion 1; → Criterion 2 |
```

**Format for Could:**

```
| **T-XX** | **Item title** | Area | Brief description. Detected during T-YY. |
```

---

## Scenario B — Splitting (Task Too Large)

The current task turns out to be too large to complete in a single session,
or its scope grew significantly.

**Rules:**

1. Define the **minimum scope** completable in the current session (part 1).
2. Create a new `T-XX` item with the remaining work (part 2):
   - Same priority as the original item, unless context has changed.
   - Add `Depends on: T-YY (part 1)` in the description.
3. **Remove** the original row from the backlog.
4. Add the two new rows: part 1 in the original item's position, part 2 at
   the end of its section.
5. Inform the user of the split before continuing.

---

## Scenario C — Priority Escalation

During the task, a **Could** item is discovered to actually block
functionality or security.

**Rules:**

1. Move the item to the Must or Should section accordingly.
2. Add acceptance criteria if it didn't have them.
3. Inform the user of the priority change with justification.

---

## Reminder: Update the BACKLOG.md Header

Each time a new item is added, update the line:

```
**Next available ID**: T-XX
```

with the number following the most recently assigned ID.
