# Agentic Dev Workflow

A production-tested template for **structured, agentic software development** —
where AI coding agents are directed with precision instead of prompted freely.

This repository demonstrates the methodology used across multiple real-world SaaS
projects. The example project inside is **TaskFlow**, a fictional task-management
app used purely for illustration.

---

## Why This Exists

Most developers use AI coding assistants reactively: they describe a problem in
chat and hope for a good answer. This works for isolated snippets, but breaks
down in production codebases where:

- The agent doesn't know the architectural decisions already made
- The agent doesn't know what it's allowed to touch and what it isn't
- There's no systematic way to verify the output before committing
- Different types of tasks require fundamentally different models

This repository is a **proof-of-concept for directing agents**, not just
prompting them. The methodology emerged from sustained use in production
projects.

---

## Model Assignment Strategy

One of the core ideas of this workflow is that **not all tasks should go to the
same model**. Different task types have different risk/cost profiles.

### The Four Task Categories

| Task Type | Recommended Profile | Reasoning |
| --------- | ------------------- | --------- |
| **Mechanical** | Fast, cheap model (e.g., Sonnet, Flash) | Boilerplate, CRUD scaffolding, renaming, formatting, writing `.env.example`. The output is deterministic and easy to verify. Wasting a reasoning-heavy model here is pure cost with no quality gain. |
| **Business Logic** | Mid-tier model (e.g., Claude Sonnet, GPT-4o) | Pricing rules, multi-tenant data isolation, state machine transitions, permission checks. Mistakes here cause silent bugs that compound. Needs a model that can reason about side effects. |
| **Security** | Best available model (e.g., Claude Opus, o3) | Auth flows, RLS policies, webhook validation, secret handling, rate limiting. The cost of a mistake is a breach. Use the most capable model available, period. |
| **Hard Bugs** | Best available model with extended thinking | Multi-step reproduction, race conditions, cross-service data corruption. Cheap models will confidently produce plausible-looking wrong answers. Reserve your best model for this. |

### Why This Division Works

The key insight is **asymmetric failure cost**:

- A bad CRUD scaffold is caught immediately by TypeScript and `type-check`.
- A bad auth check may go undetected for months and result in a data breach.
- A wrong pricing rule silently undercharges customers until an audit.

Matching model capability to failure cost keeps costs low where risk is low and
maximizes quality where it matters most.

> **Practical tip**: Most of your day-to-day work is in the Mechanical and
> Business Logic tiers. Reserve the top-tier model slot for security reviews
> and debugging sessions where you know something is deeply wrong.

---

## Quality Gates: The `/verify → /review → /build → /commit` Pipeline

Every task goes through the same four gates before a commit is generated.
Each gate has a single, clearly scoped responsibility.

```
Implementation complete
        ↓
   /verify  — Did we actually build what was specified?
        ↓
   /review  — Is the code good? (quality, bugs, security, performance)
        ↓
   /build   — Does it compile? Does type-check pass? No shortcuts.
        ↓
   /commit  — Generate a conventional commit message for everything done.
```

### `/verify` — Prove It, Don't Assert It

The agent is instructed to **prove** each acceptance criterion with a real code
snippet from the repository, not to say "yes, this is done." Each criterion
gets a `PASS / PARTIAL / FAIL` status with the exact file and line range.

This prevents the most common failure mode of agentic coding: the agent
convinces itself the work is done when it's only partially done.

### `/review` — Structured Code Review

A systematic review across five categories:

1. **Quality & conventions** — naming, redundancy, readability
2. **Bugs & edge cases** — logic errors, unhandled states
3. **Security** — auth checks, multi-tenant isolation, secret leakage
4. **Performance** — unnecessary re-renders, N+1 queries
5. **Completeness** — missing loading/error/empty states, TODOs

The agent is in review-only mode: it reports findings, it does not fix them.
This separation prevents the agent from silently changing things while reviewing.

### `/build` — Zero Tolerance for Shortcuts

Runs `pnpm type-check` and `pnpm build`. For every error:

1. **Identify** — what and where
2. **Explain** — why it's a problem
3. **Fix** — properly, no `@ts-ignore`, no `eslint-disable`, no `as any`

If a type is wrong, fix the type. If an import is unused, remove it.
The rule is: every fix must leave the code in a better state, not just passing.

### `/commit` — Conventional Commits, Every Time

Generates a commit message in [Conventional Commits](https://www.conventionalcommits.org/)
format covering everything done in the chat. No manual formatting required.

---

## Multi-Agent Orchestration

For larger features, this workflow supports **specialized agents working in parallel**,
coordinated by an orchestrator. This is defined in `AGENTS.md` and goes beyond the
standard single-agent pipeline.

### Role System

| Role | Alias | Responsibility | Scope |
| ---- | ----- | -------------- | ----- |
| **Team Lead** | `@devlead` | Orchestrates all other agents for the task | Coordination only — no code |
| **Frontend** | `@frontend` | UI components, layouts, accessibility, design system | Visual code only — no API or DB |
| **Backend** | `@backend` | Server Actions, API routes, database queries, integrations | Server code only — no UI |
| **Security** | `@security` | Auth guards, multi-tenant isolation, secret handling, rate limiting | Review mode only — no code changes |
| **QA** | `@qa` | Test plans, verification reports, edge case analysis | Review mode only — no code changes |

### How Orchestration Works

When the user invokes `@devlead` for a complex task:

```
User: "@devlead implement task bulk actions"
        ↓
@devlead breaks the task into domain-specific subtasks
        ↓
@frontend  ←── implements the UI (checkboxes, toolbar, confirmation modal)
@backend   ←── implements the server action (bulk update, validation, auth)
        ↓
@security reviews the implementation (are all actions authorized? tenant isolation?)
@qa       creates a test plan and verifies acceptance criteria
        ↓
@devlead summarizes all results
```

### Why Separate Roles?

The same reasoning as model assignment applies to role assignment:

- **Cognitive isolation**: a frontend agent doesn't drift into touching the DB;
  a backend agent doesn't get distracted by CSS. Smaller scope → fewer mistakes.
- **Parallel specialization**: in tools that support it (OpenCode, Claude Code teams),
  multiple agents can work simultaneously on non-overlapping parts of the codebase.
- **Security as a first-class role**: `@security` is never the implementer.
  Reviewers catch things implementers miss — especially in their own code.
- **Review-only mode enforced by instruction**: `@security` and `@qa` are explicitly
  told they cannot modify production code. This is a constraint that prevents the
  common failure mode of a "reviewer" silently patching things instead of reporting them.

> **Note**: role-based invocation syntax (e.g., `@frontend`) is supported natively
> by OpenCode's subagent system and Claude Code's Agent Teams. In single-agent
> tools (Cursor, Copilot), the role definitions in `AGENTS.md` still serve as
> context — the single agent knows which "hat" to wear based on the task description.

---

## Repository Structure

```
agentic-dev-workflow/
│
├── .agents/                    # Agent configuration (protected — read-only for agents)
│   ├── CONTEXT.md              # Source of truth: project description, stack, modules
│   ├── rules/
│   │   └── expert-dev.md       # Always-on rule: role, conventions, workflow, forbidden actions
│   └── skills/                 # Reusable skills triggered by slash commands
│       ├── start-chat/         # /start — reads context, proposes next task
│       │   └── SKILL.md
│       ├── task-verification/  # /verify — proves implementation with code evidence
│       │   └── SKILL.md
│       ├── code-review/        # /review — structured review (quality, security, bugs)
│       │   └── SKILL.md
│       ├── build-check/        # /build — type-check, build, fix without shortcuts
│       │   └── SKILL.md
│       ├── commit-message/     # /commit — conventional commit generation
│       │   └── SKILL.md
│       └── add-task/           # /add-task — manages backlog during development
│           └── SKILL.md
│
├── AGENTS.md                   # Root agent file: startup sequence, role definitions
├── BACKLOG.md                  # Active task registry (MoSCoW priority)
├── opencode.json               # OpenCode permission config (deny rm -rf, curl|bash, etc.)
├── .env.example                # Environment variable template (no real values)
├── .gitignore
├── LICENSE
└── README.md                   # This file
```

---

## How It Works: The Full Session Flow

### 1. Start of Every Chat

The agent reads, in order:
1. `.agents/CONTEXT.md` — project description, stack, current module status
2. `.agents/rules/expert-dev.md` — what the agent can do, what it can't, how to work
3. `BACKLOG.md` — current tasks prioritized by MoSCoW

Then it identifies the highest-priority pending task and **asks for confirmation
before starting**. It never starts implementing without explicit approval.

### 2. During a Task

```
Announce what it's going to do
        ↓
Implement step by step
        ↓
Show a summary of all changes
        ↓
Run pnpm type-check
        ↓
Wait for user confirmation
        ↓
Update BACKLOG.md (remove completed task)
        ↓
Ask whether to continue to the next task
```

If a new task is discovered during implementation (a spin-off, a related bug,
or a task that's too large), the `/add-task` skill handles it without
interrupting the current work.

### 3. End of Every Chat

```
/verify → /review → /build → /commit
```

---

## How to Adopt This in Your Own Project

### Step 1: Copy the `.agents/` directory

Drop `.agents/` into your project root. This gives you:
- The CONTEXT.md template (fill it with your actual project info)
- The rules file (adapt the stack section)
- All six skills (they're generic and work without modification)

### Step 2: Update `.agents/CONTEXT.md`

Replace the TaskFlow-specific content with your project:
- What the project is and who it's for
- Your actual tech stack (don't change the format, just the values)
- Your module status table
- Your folder structure
- Your required environment variables

### Step 3: Update `.agents/rules/expert-dev.md`

The structure stays the same. Change:
- The stack section to match yours
- Any project-specific absolute rules (e.g., "never call the Gemini API from the client")
- The pre-completion checklist (add or remove items as needed)

### Step 4: Create your `BACKLOG.md`

Use the three-tier MoSCoW format:
- 🔴 **Must** — blocks shipping or security
- 🟠 **Should** — important for quality or UX
- 🟡 **Could** — desirable without urgency

Each item needs: ID, title, area, description, and acceptance criteria (for
Must/Should items).

### Step 5: Add `AGENTS.md` at the project root

This is the root-level file that most AI tools (Claude Code, OpenCode,
Copilot Workspace, etc.) read first. It contains:
- The startup sequence
- The skill command map
- Role definitions for multi-agent setups

### Step 6: Configure `opencode.json` (if using OpenCode)

The permission config prevents destructive commands (`rm -rf`, `curl | bash`)
and auto-runs the linter after every file edit.

### Step 7: Adapt the role definitions in `AGENTS.md` (optional)

The multi-agent roles (`@frontend`, `@backend`, `@security`, `@qa`, `@devlead`)
are defined in `AGENTS.md`. You can add, remove, or rename roles to match your
team's actual structure. Some paths referenced by roles (like `tests/test-plan.md`
and `tests/report.md` used by `@qa`) are **generated on first use** — the agent
creates them when it runs. They don't need to exist in advance.

---

## Key Principles

1. **Context is explicit, not implicit.** The agent knows your stack, your
   conventions, and your current task list because it reads them at the start
   of every chat — not because it guesses.

2. **Skills replace repeated prompting.** Instead of re-explaining how you want
   code reviewed every time, you define it once in `/review` and invoke it by
   name.

3. **The backlog is the source of truth for prioritization.** The agent always
   works the highest-priority item. You don't need to remember what's next.

4. **Verification is evidence-based, not assertion-based.** "Done" means
   showing the actual code that satisfies each acceptance criterion.

5. **Different tasks need different models.** Cost and quality are optimized
   by matching model capability to task risk — not by using the same model
   for everything.

6. **Protected files stay protected.** The agent knows it cannot modify
   `CONTEXT.md`, `.agents/rules/`, or `.agents/skills/`. These files are
   your contract with the agent.

7. **Specialized roles outperform a generalist.** A frontend agent constrained
   to visual code makes fewer DB mistakes. A security reviewer that cannot touch
   production code catches more issues than one that can silently patch them.
   Role constraints are a feature, not a limitation.

---

## Compatibility

The `.agents/` structure and `AGENTS.md` file are designed to work with:

- **[OpenCode](https://opencode.ai)** — reads `AGENTS.md` and `opencode.json`
- **[Claude Code](https://claude.ai/code)** — reads `AGENTS.md`
- **[Antigravity (AGY)](https://antigravity.dev)** — reads `AGENTS.md` and `.agents/`
- **[Cursor](https://cursor.sh)** — supports `AGENTS.md` as a simpler alternative to its native `.cursor/rules/` format
- Any LLM-based tool that accepts a system prompt or project-level instructions

The skills system is tool-agnostic: a skill is just a markdown file with
instructions. Any agent that can read files can execute a skill.

---

## License

MIT — see [LICENSE](./LICENSE)
