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

The developer can still give a **short prompt or paste a Jira ticket**. They do not have to fill in planning templates, select an agent count, or write handoff documents. **Ordinary prompts do not create tracked workflow files or clutter Git status.** The agent presents a reviewable, proportionate implementation plan starting with a developer-readable requirement analysis, with enough context, current/expected behavior, rules, edge cases, solution, impact, testing and execution details for informed approval even if the developer has not read the ticket. It stops for explicit developer approval, then implements the approved version. For larger plans it may use an accessible native plan interface or authorized document.

## Quick start: add the workflow to your project

Use the same three copy steps for Codex, Claude Code and Gemini CLI. Clone or download this framework separately from your application. All destinations below are inside the application.

1. **Copy the shared workflow once.** Copy `framework/` and `docs/` into `.ai-workflow/`. Every provider uses this same copy and the same project profile.
2. **Copy the skills.** Copy the three folders from `skills/` into the skills directory for each provider you use. Include each folder’s `SKILL.md` and `references/`.
3. **Copy the project instructions.** From `framework/providers/<provider>/`, copy the entry file in your row to the application root. Merge existing instructions and preserve the application's README. For Claude Code, also copy `framework/providers/claude/agents/workflow-reviewer.md` to `.claude/agents/` (a read-only reviewer for independent review).

| Provider | Skills directory in the application | Entry file to copy | Extras |
|---|---|---|---|
| `codex` | `.agents/skills/` | `AGENTS.md` | None |
| `claude` | `.claude/skills/` | `CLAUDE.md` | `.claude/agents/workflow-reviewer.md` |
| `gemini` | `.gemini/skills/` | `GEMINI.md` | None |

The [shared copy commands](docs/manual-adoption.md#copy-the-workflow) perform these steps for one or more providers. For example, a team using Codex and Claude selects `codex claude` in the same command. For `claude` the command also installs the reviewer. No installer, global setting or fixed agent team is needed. Claude Code teams should also consider starting in plan mode, which enforces the plan-first stop that instructions alone cannot guarantee ([Tool Compatibility](docs/tool-compatibility.md#plan-approval)). To update an existing installation, compare first; the command stops on any conflicting file instead of overwriting it.

### Initialize the workflow

Open your chosen AI tool in the **application root** and send the [shared initialization prompt](docs/manual-adoption.md#first-run-ai-builds-the-project-profile). The agent presents a short plan and waits for your approval, then creates or refreshes `.ai-workflow/project-profile.md` from the application itself. Check that the profile's *Rule files by change type* table names your project's convention, API and database documents. When adding another provider, keep that profile and verify the new tool discovers the instructions and skills.

You can now use short requests such as:

```text
Implement the requirements in docs/tickets/FEATURE-123.md.
Investigate why priority filtering is ignored. Do not modify code.
Review my current Git diff for correctness and regressions.
```

The agent should load the matching skill first, discover project context, validate the request, and ask a focused question only when a material decision is unresolved. Every change, even a typo fix, starts with a plan and waits for your approval. For **safe copy commands**, adopting an existing application, and checking skill activation, see the [Manual Adoption Guide](docs/manual-adoption.md).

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

All three skills are copied during adoption. **The matching skill is loaded first for every task** (explain-only requests need none); only that one skill is used.

| Skill | When it helps | What it does |
|---|---|---|
| [`feature-development`](skills/feature-development/SKILL.md) | New functionality, enhancements, docs or configuration changes | Scope, contracts, implementation, targeted tests, optional delegation |
| [`bug-investigation`](skills/bug-investigation/SKILL.md) | Defects or regressions | Reproduce, distinguish symptom from cause, fix when authorized, verify |
| [`workflow-code-review`](skills/workflow-code-review/SKILL.md) | Diff, commit, or PR review | Independently find actionable regressions and risks with evidence |

Each skill contains a `SKILL.md` with optional `references/` examples. They are **instructions, not executable agents or permission grants**. The provider's actual runtime determines whether skills can be activated and whether subagents are available. If delegation is unavailable, the shared workflow still works with one agent.

## Repository structure

```text
ai-engineering-workflow/
├── README.md                       # Start here
├── LICENSE                         # Proposed MIT open-source license
├── VERSION
├── framework/
│   ├── core/                       # Workflow, orchestration, authority, quality gates
│   ├── providers/                  # AGENTS.md / CLAUDE.md (+ reviewer agent) / GEMINI.md
│   └── templates/                  # AI-owned profile, task and handoff templates
├── skills/
│   ├── feature-development/
│   ├── bug-investigation/
│   └── workflow-code-review/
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
