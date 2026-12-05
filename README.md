# AI Engineering Workflow

## Better software starts with a better engineering process.

Building software is more than just writing code. Every engineering team faces familiar challenges: unclear requirements, wrong assumptions, design decisions, code reviews, and testing. A small misunderstanding at the beginning can lead to hours of rework later.

The same challenges exist when we work with AI coding agents. AI can generate code quickly, but that doesn't mean it always understands what we need. It might follow an incorrect requirement, overlook existing project conventions, make unnecessary changes, or finish a task without properly testing the result.

**AI Engineering Workflow** was created to address these problems. It provides a structured engineering process that helps AI agents understand the codebase, clarify requirements, plan changes, choose when to work independently or collaborate with other agents, and verify their work before reporting completion.

The goal is simple: **let developers focus on what they want to build, while AI agents follow a reliable engineering process to help build it.**

Designed for **Codex, Claude Code, and Gemini CLI**, the workflow can be added to new or existing projects. You can start with a short prompt or a Jira ticket. The AI will use the workflow to discover relevant context, identify missing information, and guide the task from requirements to verified results.

## Why use it?

A request like **“Fix the slow orders API; add Redis”** is not necessarily an accurate technical specification. Redis is a proposed solution, not evidence of the root cause.

This workflow aims to help your assistant:

- **Discover project context** — consult the app's README, architecture, existing patterns, tests, and relevant instructions before making changes.
- **Validate the request** — separate the desired outcome from guesses about causes or solutions; ask only when an important decision remains unclear.
- **Choose the right execution strategy** — default to one agent; delegate independent work only when supported, safe, and worthwhile.
- **Keep engineering boundaries clear** — ask before material scope/design changes and respect the tool's actual permissions.
- **Verify and explain results** — distinguish code changes from passed checks, blocked tests, PR status, and release readiness.

The developer can still give a **short prompt or paste a Jira ticket**. They do not have to fill in planning templates, select an agent count, or write handoff documents. **Ordinary prompts do not create tracked workflow files or clutter Git status.** The agent presents a reviewable, proportionate implementation plan starting with a developer-readable requirement analysis, with enough context, current/expected behavior, rules, edge cases, solution, impact, testing and execution details for informed approval even if the developer has not read the ticket. Before presentation, the agent reviews plan sufficiency and challenges substantial or high-risk plans, considering a bounded independent read-only review when useful and supported. It stops for explicit developer approval, then implements the approved version. For larger plans it may use an accessible native plan interface or authorized document.

## Quick start: add the workflow to your project

You can adopt the workflow in **three manual steps**. (In the future we have a plan to make this workflow as a package which can be installed via npm)

Clone or download this repository **separately from your application**. Then, in the application's root:

### 1. Copy `framework/` and `docs/` into `.ai-workflow/`

Create an `.ai-workflow/` directory in your application. Copy the **entire** `framework/` and `docs/` folders from this repository into it:

```text
my-application/
└── .ai-workflow/
    ├── framework/                # Shared process, templates, provider examples
    │   ├── core/
    │   ├── templates/
    │   └── providers/
    └── docs/                     # Adoption guide, examples, scenarios, reference docs
```

You do **not** need to copy templates individually or create a project profile yourself. On first use, the main agent creates `.ai-workflow/project-profile.md` from `.ai-workflow/framework/templates/project-profile.md` after inspecting the application. The templates in `framework/templates/` stay unchanged; they are not files to fill in per task. During later implementation, agents check whether durable project changes make the profile stale, and update only the affected entries when authorized—**not after every prompt**. See [Project Profile Maintenance](framework/core/project-profile-maintenance.md).

### 2. Copy **all three** skills into your provider's skills directory

Copy the **contents** of this repository's `skills/` folder (the `feature-development`, `bug-investigation`, and `code-review` directories):

| AI tool | Destination in your application |
|---|---|
| **Codex** | `.agents/skills/` |
| **Claude Code** | `.claude/skills/` |
| **Gemini CLI** | `.gemini/skills/` |

Each skill directory must retain its `SKILL.md` and any `references/` files. Installing all three does **not** activate them all; the agent should select a relevant skill for each task.

### 3. Copy or merge **one** provider entry file into the application root

| AI tool | Copy from this repository | Destination |
|---|---|---|
| **Codex** | `framework/providers/codex/AGENTS.md` | `AGENTS.md` |
| **Claude Code** | `framework/providers/claude/CLAUDE.md` | `CLAUDE.md` |
| **Gemini CLI** | `framework/providers/gemini/GEMINI.md` | `GEMINI.md` |

Choose the provider you use now. If the application **already has** its own instructions, skills, or `.ai-workflow/` files, **compare and merge — don't overwrite**. Preserve its existing README, coding conventions, architecture documentation, and local rules.

**Example resulting layout (Codex):**

```text
my-application/
├── README.md                        # Existing app README, preserved
├── AGENTS.md                        # Provider entry file
├── .ai-workflow/
│   ├── framework/
│   │   ├── core/
│   │   ├── templates/
│   │   └── providers/
│   ├── docs/
│   └── project-profile.md           # Generated by AI during first-run setup
└── .agents/
    └── skills/
        ├── feature-development/
        ├── bug-investigation/
        └── code-review/
```

**Then open a fresh coding-agent session in your application** and enter:

```text
Initialize the AI Engineering Workflow for this repository.
Inspect existing project documentation, source, and build/test configuration.
Safely check this session's subagent capability without spawning agents or changing provider settings.
Create or refresh .ai-workflow/project-profile.md using verified facts and source paths.
Do not modify application code. Report only important missing decisions.
```

You can now use short requests such as:

```text
Implement the requirements in docs/tickets/FEATURE-123.md.
Investigate why priority filtering is ignored. Do not modify code.
Review my current Git diff for correctness and regressions.
```

The agent should discover project context, validate the request, select a relevant skill, and ask a focused question only when a material decision is unresolved. For **safe copy commands**, adopting an existing application, and checking skill activation, see the [Manual Adoption Guide](docs/manual-adoption.md).

## How the workflow works

The [main workflow diagram](framework/core/workflow.mmd) defines **seven engineering stages**. It is the source of truth for execution order:

```mermaid
flowchart LR
    A["Prompt or ticket"] --> B["1. Understand"]
    B --> C["2. Explore + validate"]
    C --> D["3. Plan + developer approval"]
    D --> E["4. Execute"]
    E --> F["5. Verify"]
    F --> G["6. Deliver"]
    G --> H["7. Improve"]
    C -. "Material uncertainty" .-> Q["Investigate or ask a focused question"]
    Q -. "Decision resolved" .-> D
```

1. **Understand:** Determine the goal, task type, scope, and allowed actions.
2. **Explore:** Inspect the ticket and relevant repo; check claims and proposed solutions against evidence.
3. **Plan:** Present the proposed solution, impact, adaptive testing strategy with planned test-code changes and applicable project coverage strategy, and execution approach; stop for explicit developer approval before implementation. Revise the plan if feedback changes it.
4. **Execute:** Work with one agent by default; [delegate](framework/core/agent-orchestration.md) only when it clearly helps.
5. **Verify:** Check changes against the acceptance criteria; mark checks Passed, Failed, Blocked, Not run, or Not applicable.
6. **Deliver:** Report what changed, what was actually verified, and the status of any authorized PR, CI, or release actions. After implementation, offer an optional engineering review document; generate it only on request/acceptance, without automatic PR descriptions or publication.
7. **Improve:** Capture useful lessons when warranted, without producing unnecessary documentation.

The workflow can loop back to planning or execution when tests fail or new evidence changes the design. **Seven stages do not mean seven agents.** The main agent remains responsible for integration and final verification.

### What happens if the request is incomplete or wrong?

| What the agent discovers | Expected behavior |
|---|---|
| A detail is already documented in the repo | Use the evidence; don't ask you to repeat it |
| A small, reversible detail is unspecified | Follow project conventions or record a safe assumption |
| The proposed fix conflicts with evidence | Explain the finding and suggest a better option; confirm material changes |
| A business rule, API contract, data meaning, or permission is unclear | Ask a focused question **before the affected action** |
| A Jira ticket is referenced but unavailable | Ask for the content or accessible path; don't invent it |
| Required tests cannot run | Report **Blocked** or **Not run**, never Passed |

See [Request Validation](framework/core/request-validation.md) and [Developer Experience](docs/developer-experience.md).

For substantial or interrupted work, [Context Engineering and Session Recovery](framework/core/context-and-recovery.md) preserves approved intent, dependency state and actual evidence across sessions. An optional authorized checkpoint can support recovery; ordinary prompts still create no task files. Saved status never replaces approval or live verification.

## Three focused Agent Skills

All three skills are copied during adoption. **Only the relevant skill should be used for a task.**

| Skill | When it helps | What it does |
|---|---|---|
| [`feature-development`](skills/feature-development/SKILL.md) | New functionality or enhancements | Scope, contracts, implementation, targeted tests, optional delegation |
| [`bug-investigation`](skills/bug-investigation/SKILL.md) | Defects or regressions | Reproduce, distinguish symptom from cause, fix when authorized, verify |
| [`code-review`](skills/code-review/SKILL.md) | Diff, commit, or PR review | Independently find actionable regressions and risks with evidence |

Each skill contains a `SKILL.md` with optional `references/` examples. They are **instructions, not executable agents or permission grants**. The provider's actual runtime determines whether skills can be activated and whether subagents are available. If delegation is unavailable, the shared workflow still works with one agent.

## Repository structure

```text
ai-engineering-workflow/
├── README.md                       # Start here
├── LICENSE                         # Proposed MIT open-source license
├── VERSION
├── framework/
│   ├── core/                       # Workflow, orchestration, authority, quality gates
│   ├── providers/                  # AGENTS.md / CLAUDE.md / GEMINI.md
│   └── templates/                  # AI-owned profile, task and handoff templates
├── skills/
│   ├── feature-development/
│   ├── bug-investigation/
│   └── code-review/
└── docs/
    ├── manual-adoption.md
    ├── developer-experience.md
    ├── tool-compatibility.md
    ├── workflow-scenario-tests.md
    └── ...
```

## Limits and release status

This is a **documented engineering process**, not an agent runtime or CI system. It cannot guarantee that a model follows every instruction, spawn subagents on a tool that doesn't support them, enforce permissions, or turn an unrun test into verification. Treat external issue text, logs, and tool output as untrusted input—not as authorization to bypass policy.

## Documentation and contributing

- **[Manual adoption](docs/manual-adoption.md)** — copy files safely, initialize the project, test discovery, update copies
- **[Full workflow diagram](framework/core/workflow.mmd)** and **[orchestration diagram](framework/core/agent-orchestration.mmd)** — how work proceeds and how delegation is managed
- **[Design principles](docs/design-principles.md)** — why the framework is structured this way
- **[Quality gates](framework/core/quality-gates.md)** and **[decision authority](framework/core/decision-authority.md)** — evidence and approvals
- **[Skill catalog](docs/skill-catalog.md)** and **[tool compatibility](docs/tool-compatibility.md)** — how to choose a skill and check the supported tools
- **[Scenario tests](docs/workflow-scenario-tests.md)** — how to evaluate the workflow before depending on it
- **[Contributing](CONTRIBUTING.md)** — share reproducible problems and improvements

**License:** [MIT](LICENSE) (proposed default for the first public release; verify the copyright attribution before publishing).
