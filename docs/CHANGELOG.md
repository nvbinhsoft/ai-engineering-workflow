## Unreleased

- Skills are now the required entry points. Every provider entry file loads the matching skill first (before any plan or edit), reloads it after compaction, and has a fallback for requests outside the three skills. `feature-development` also covers documentation and configuration changes, applied proportionately.
- The Claude `CLAUDE.md` entry file keeps the long format, with "plan first, then stop" and "load the matching skill first" at the top and the same routing, initialization and named-Git-action rules as Codex and Gemini. A short version was tried and dropped: it stopped for a one-line typo 0 of 4 times. The shipped long file stopped 1 of 3, the base release's long file 2 of 2 (small samples; see `VALIDATION-RESULTS.md`).
- Claude Code plan mode is now the recommended way to enforce the plan-first stop (instructions alone do not make it reliable for tiny edits; plan mode stopped 2 of 2). Optional `permissions.defaultMode: "plan"`, with its limits, in [Tool Compatibility](tool-compatibility.md#plan-approval).
- The six core files are about 22% shorter; duplicates were merged and no rule was intentionally dropped (a review found a few minor clauses lost and they were restored); each topic has one home (completion report fields in `communication-standard.md` §7, review and re-review plus the rule-file rule in `agent-orchestration.md`, plan storage in the communication standard). Other files point there instead of repeating it.
- Workflow initialization and profile refresh now present a short plan and stop for approval before writing the profile (`decision-authority.md`, U63, new U96). Refresh was rerun under the new rule (U96: plan and stop); a full first-time initialization run is still pending.
- New *Rule files by change type* section in the project-profile template. Plans name the matching rows; handoffs carry them; `workflow-code-review` and the Claude reviewer apply every matching row and report **Rules applied**.
- Reviewer without a shell and multi-repository workspaces: the coordinator passes one diff file per repository (and per unversioned file, against a backup). Agent definition edits take effect in a new session.
- Provider memory features and compaction summaries are never approval evidence (`context-and-recovery.md`).
- New scenarios U96–U101 and regression group R11 from real Claude Code use; see the real-project observations in `VALIDATION-RESULTS.md`.
- README quick start: Claude reviewer extra, plan-first initialization and skill-first routing.
- Targeted re-review is now required: after an independent review, any later change to code, tests, migrations, configuration, build files or contracts (corrections and other changes) goes back to a read-only reviewer, which reports Resolved / Partly resolved / Not resolved per finding. At most 2 rounds, then escalate to the developer. Comments/docs/formatting-only changes skip it. Replaces the earlier "re-review when material" judgment. See `agent-orchestration.md`, `quality-gates.md`, `workflow.mmd` and the `workflow-code-review` re-review mode.
- Plans and review documents: a long plan (substantial work, or longer than about one screen) goes in a private provider document artifact (Claude: Claude Doc) when available and authorized by the project profile; short plans stay in the terminal. The optional review document is now written for the reviewing developer, with a reader-oriented structure, and is an artifact for substantial work. See `communication-standard.md` (engineering execution plan, §8) and [Tool Compatibility](tool-compatibility.md#claude-artifacts-for-long-plans-and-review-documents).
- Rename the shared review skill from `code-review` to `workflow-code-review` to preserve Claude’s bundled command. Use the [shared setup and migration guide](manual-adoption.md#copy-the-workflow) for Codex, Claude and Gemini. Optional reviewer details and Claude runtime checks are in [Tool Compatibility](tool-compatibility.md#claude-code-runtime-notes).
- The shared copy block now installs provider-specific extras. For `claude` this is the restricted reviewer `.claude/agents/workflow-reviewer.md`, so high-risk work can pass its required independent review. Codex and Gemini have no extras. A new per-provider table shows what provides a restricted reviewer.
- The copy block stops only on the old framework copy of `code-review`. A team's own `code-review` skill is kept, with a note.
- All provider entry files now say to use `workflow-code-review` for review requests, not a tool's built-in review command, unless the user invokes the built-in by name.
- Claude plan approval: guidance for a plan accepted with a cleared conversation.
- All provider entry files start with a short "plan first, then stop" rule. A Claude runtime run showed tiny edits skipping the approval stop without it (3 of 3) and stopping with it (3 of 3).

> Release packaging note: manual adoption uses three steps: copy `framework/` and `docs/` into `.ai-workflow/`, copy all skills into the selected provider directory, and add one provider entry file at the project root. The AI generates `.ai-workflow/project-profile.md` on first run.

# v1.7.0-rc.1 — Consolidated design and request validation

- Prepared public README, guarded manual-adoption example, MIT license proposal, and contribution guidance for initial GitHub publication.

- Consolidated accepted working proposals from Reviews 01–07: diagrams, orchestration, authority, quality gates, communication, provider adapters, skills, and AI-owned templates.
- Added `request-validation.md` to distinguish user outcome from reported symptom, suspected cause, and suggested solution; discovery-first confirmation only for material unknowns or contradictions.
- Added end-user guide and scenario tests for short prompts, missing Jira text, inaccurate tickets, single/multi-agent decisions, and recovery.
- Retained manual adoption and three skills; no installer or automatic Jira/MCP integration.
- **Status:** Documentation design release candidate. Runtime skill activation, subagent behavior and end-to-end verification are still untested.

# v1.6.0 — Agent orchestration design audit

- Added authoritative agent-selection and orchestration rules plus a detailed Mermaid diagram.
- Defined dependency-aware handoffs, contract updates, failure recovery, conflict resolution, and central verification.
- Connected provider instructions and the feature-development skill to the orchestration procedure.
- Added one optional full-stack example under feature-development/references/. No scripts or assets are required.
- Added design-acceptance scenarios and updated related templates and documentation.

# Changelog

## v1.5.0 — Manual-first Git repository

- Removed npm/Python installer and publishing plan from the distributed framework.
- Kept one versioned shared workflow and three optional, portable skill sources.
- Added a manual adoption guide and short provider-specific entry files.
- Made shared policy and project-owned documents separate.
- Fixed references that depended on the previous installer layout.
- Added an optional agent-handoff template and a concise design-principles document.
- **Not verified:** Real activation or behavior in Codex, Claude Code, or Gemini CLI after a manual installation.

## v1.4 — Node installer prototype (no longer included)

- Earlier experiment with one-provider installation, skill copies, and guarded updates.
- Replaced by manual copying to keep the main focus on engineering workflow design.

## v1.2 — Three portable skill drafts

- Added feature-development, bug-investigation, and code-review procedures and evaluation plans.

## v1.0 — Workflow baseline

- Added quality gates, decision authority, communication standard, and seven-stage workflow.
