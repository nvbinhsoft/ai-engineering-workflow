# Tool Compatibility — Shared Workflow, Different Tools

We maintain one process and one set of `SKILL.md` source folders. Each AI coding assistant has its own instructions, skill discovery, subagent behavior, and permission controls.

| Tool | Project instruction | Project skills |
|---|---|---|
| Codex | `AGENTS.md` | `.agents/skills/<name>/SKILL.md` |
| Claude Code | `CLAUDE.md` | `.claude/skills/<name>/SKILL.md` |
| Gemini CLI | `GEMINI.md` | `.gemini/skills/<name>/SKILL.md` (also supports `.agents/skills/`) |

The corresponding entry files are under `framework/providers/`. Choose one or more providers using the same three copy steps. If an app already contains an instruction file, merge the relevant references rather than overwrite it. See [manual adoption](manual-adoption.md).

The `SKILL.md` source files use portable `name` and `description` metadata. **Discovery does not guarantee activation**. Explicitly test skill use with your installed tool and verify that it follows the shared quality and approval policies.

If an assistant cannot use subagents or native skills, the same engineering process can still run with one agent and ordinary prompts. Instruction files cannot bypass sandboxing, grant access, or enforce review approval.

## Runtime subagent capability — Codex and Claude Code first

Follow [Runtime Capability Check](../framework/core/runtime-capability-check.md) on **explicit workflow initialization** and refresh the relevant live checks before real delegation. Distinguish **documented/configured**, **available in this session**, and **successfully executed**. Inspect only the configuration needed for the question; never dump secrets, modify user settings automatically, or assume an agent definition starts an agent.

| Provider | Check on initialization | Separate reviewer for implementation | Common trap |
|---|---|---|---|
| **Codex CLI** | Identify the actual CLI session/version; inspect current delegation tools and relevant accessible `~/.codex/config.toml`/overrides if necessary. Current Codex documentation describes `agents.enabled` and `features.multi_agent` as delegation controls (defaults may vary by version/environment). | Delegate a genuinely separate read-only review of the integrated diff; give the reviewer the repo `workflow-code-review` skill instructions and actual task criteria. Inspect agent threads (for example, `/agent` in supported CLI versions) to confirm a launch. | Installed `.agents/skills/workflow-code-review` or `.codex/agents/` files do **not** prove a review subagent launched. Never change global TOML automatically. |
| **Claude Code** | Check the version, available delegation tool (documented as `Agent`, sometimes listed as `Task`), its purpose and effective restrictions. | Choose workers dynamically. For review, verify read-only access and give the worker the exact changes and criteria. The [Claude runtime notes](#claude-code-runtime-notes) describe the restricted reviewer installed by the shared setup. Explore can use Bash and MCP tools and starts without the root project instructions. | No experimental agent team or fixed worker roster is needed. Installing the reviewer or loading its skill does not demonstrate a separate review. |
| **Gemini CLI** | Check actual available delegation tools, supported configuration, and permissions in the running version; report unknowns rather than inferring Codex/Claude behavior. | Use a separate reviewer only when a verified safe delegation mechanism exists; otherwise report the gap. | Do not apply Codex or Claude config flags to Gemini. |

**Worker selection.** The coordinator decides which roles help and supplies the requirements, actual evidence and file ownership in each handoff. Ordinary Claude subagents support this pattern. A reviewer needs the actual working-tree changes. For parallel writers, verify the starting revision, isolate writes and test the integrated result. See the [Claude worktree example](#parallel-work-on-a-feature-branch).

**Safe smoke test:** During initialization, report configuration/session evidence first. Ask for explicit approval before an optional read-only subagent probe (a narrow source-inspection question with no edits). Record **Execution probe: Passed / Failed / Blocked / Not run** based only on actual invocation results. Do not claim “verified by execution” from configuration or a skill-read log.

### Independent review capability by provider

High-risk work requires a separate independent review before the G4 gate passes, and medium-risk behavioral work requests one by default ([Quality Gates](../framework/core/quality-gates.md)). That review counts only when the reviewer's read-only access is technically restricted and verified in the session. Without such a reviewer the work can still be implemented and tested, but the report says **Independent review: Not run** and G4 stays pending for high-risk work.

| Provider | What the shared copy installs | What provides a restricted reviewer |
|---|---|---|
| **Codex CLI** | No reviewer definition | A delegated agent or separate session whose effective sandbox or permissions are verified read-only in that session |
| **Claude Code** | `.claude/agents/workflow-reviewer.md` | The installed reviewer (Read, Grep and Glob only), or another worker with an equivalent verified restriction. See [restricted reviewer](#restricted-reviewer). |
| **Gemini CLI** | No reviewer definition | Only a verified safe delegation mechanism in the running version; otherwise report the gap |

**Official provider docs:** [Codex subagents](https://developers.openai.com/codex/multi-agent), [Codex configuration](https://developers.openai.com/codex/config-reference), [Claude Code subagents](https://code.claude.com/docs/en/sub-agents), [Claude Code settings precedence](https://code.claude.com/docs/en/settings), [Claude agent teams (distinct feature)](https://code.claude.com/docs/en/agent-teams).

## Verify instructions, skills, and delegation separately

Three distinct capabilities must be checked in the actual session:

1. **Instruction discovery:** Did the tool load the project's root entry file? Can it read the `.ai-workflow/` policy and customized project profile?
2. **Skill discovery and activation:** Can it list the relevant `SKILL.md`? Does an explicit read-only skill invocation actually load that skill? Does an unrelated prompt avoid triggering it?
3. **Delegation capability:** Can this session create subagents when beneficial? What permissions, shared files, and worktree isolation do they *actually* have? Never infer isolation from the word "subagent".

| Tool | Check instruction loading | Check skills | Caveat |
|---|---|---|---|
| **Codex** | Start a fresh session in the Git repository; ask it to identify loaded instruction sources and summarize the local profile without editing. | Use `/skills` or explicitly mention `$feature-development` for a read-only planning exercise. | Root `AGENTS.override.md` can supersede `AGENTS.md`; inspect applicable nested instructions and runtime subagent support. |
| **Claude Code** | Use `/context all` to check the loaded project instructions. | Use `/skills` to inspect local skills and invoke `/workflow-code-review` on a disposable diff. | Prefer an explicit `CLAUDE.md` entry. Current default settings fall back to `AGENTS.md` when Claude instructions are absent. Loading varies by version and settings. See [mixed-provider projects](#project-instructions-and-recovery). |
| **Gemini CLI** | Use `/memory show` (or `/memory reload`) to see the loaded `GEMINI.md` context. | Use `/skills list`, `/skills reload` if necessary; request an applicable read-only task and approve activation if asked. | Workspace trust and skill activation consent matter. `.agents/skills/` is a supported alias, but the adoption guide defaults to `.gemini/skills/`. |

**Failure handling:** If the instructions or a required policy are missing, fix the local copy/merge before relying on the workflow. If a skill is not available, continue with shared rules when safe and report the limitation. If subagents are disabled or unsafe, use one agent; do not pretend delegation took place.

**Plan review:** For a long plan, follow the plan-location rule in the communication standard (an authorized provider document artifact first). Otherwise prefer a provider's native reviewable planning interface when available, suitable and authorized; otherwise present the complete plan in terminal output or an authorized accessible document. Native plan mode is useful but not required; check the actual tool's capabilities and permissions, and do not silently change modes or settings. The main agent must stop after plan presentation and resume implementation only after an explicit developer approval event for the current plan. A tool permission approval is not plan approval. Validate this behavior separately for each provider.

**Context inheritance:** A subagent may receive only the delegation brief, not the coordinator's conversation or selected skill. Send the relevant approved requirements, contract, paths, limits and expected evidence in each handoff. The main workflow alone owns integrated verification.


## Official references (check when adopting)

- [Codex skills and configuration](https://developers.openai.com/codex/skills)
- [Codex project instructions](https://developers.openai.com/codex/guides/agents-md)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [Claude Code project instructions](https://code.claude.com/docs/en/memory)
- [Gemini CLI skills](https://geminicli.com/docs/cli/skills/)
- [Gemini CLI project context](https://geminicli.com/docs/cli/gemini-md/)

## Claude Code runtime notes

**Required for Claude Code sessions.** The Claude `CLAUDE.md` entry file points here; these notes are not optional examples. They come from fixture runs and from real use on a multi-repository project.

**Skills first.** The entry file routes every request to its skill. A skill's text can drop out of context after `/compact` or in a long session; reload it with the Skill tool before continuing. In real use, a long feature that ran without `feature-development` skipped the plan's test map and the final report's evidence map and agent counts.

**Continuing a reviewer:** the targeted re-review prefers sending the re-review handoff to the same reviewer with `SendMessage`. Check that the session exposes `SendMessage` and that the earlier reviewer can still be addressed; otherwise start a fresh read-only reviewer with the full re-review handoff.

All providers use the [shared setup guide](manual-adoption.md#copy-the-workflow). Consult the details below when using Claude-specific runtime features.

### Restricted reviewer

The [shared copy block](manual-adoption.md#copy-the-workflow) installs `framework/providers/claude/agents/workflow-reviewer.md` as `.claude/agents/workflow-reviewer.md` when `claude` is selected. When copying by hand, copy it to that path and compare first if a definition already exists. The copy under `.ai-workflow/framework/providers/` is inactive until installed in a supported agent location. No other agent definitions or settings changes are needed. Deleting the installed file opts out; high-risk work then keeps independent review **Not run** and G4 pending.

The definition preloads `workflow-code-review` and allows only `Read`, `Grep` and `Glob`. The coordinator supplies the actual integrated patch, relevant new files, acceptance criteria, governing rules and verified test evidence. The reviewer can inspect matching files and return findings. It cannot obtain a Git diff through a shell, run tests, start workers or request user decisions. Return missing inputs to the coordinator. An ordinary worker does not inherit the coordinator’s active skill or full conversation.

Because the reviewer has no shell, the coordinator passes diff files and the matching rule files, as defined in [agent orchestration](../framework/core/agent-orchestration.md#independent-reviewer-after-integration).

A running session keeps the agent definitions it loaded at startup. After editing `.claude/agents/workflow-reviewer.md`, start a new session before relying on the new text, and do not claim a review exercised it.

Check the effective definition and tools in the active session. Claude documents delegation as `Agent`. The 2.1.337 noninteractive startup event listed `Task` alongside built-in worker types. Verify capability by what the tool does and keep discovery separate from a completed launch. A same-named agent may have higher precedence. Built-in Explore is intended for discovery, starts without the root project instructions and can have Bash and MCP access. A prompt or a deny list limited to edit tools cannot guarantee read-only review. A separately configured worker with an equivalent verified restriction is also suitable. Without one, report independent review as blocked or not run and keep any required G4 review pending. Speaking to the main agent via a skill command alone does not count as independent review.

### Plan approval

When the developer accepts the displayed plan in the native plan dialog, that choice approves that version and its stated conditions. Start only the approved work. Do not ask for the same approval again. Choosing “No, keep planning” keeps implementation pending. A permission prompt for a command, a mode change alone or an automated hook is insufficient evidence of plan approval. A later mode change cannot widen the approved scope or authorize publication.

**Enforce plan-first with plan mode (recommended for Claude Code).** Instructions alone do not reliably stop a very small edit: in headless runs Claude sometimes fixed a one-line typo without a plan with every entry-file version of this release, while plan mode stopped it in 2 of 2 headless runs (an interactive session was not tested) ([validation results](VALIDATION-RESULTS.md#claude-code-runtime-checks-for-the-plan-first-stop)). Start with `claude --permission-mode plan` or switch modes with Shift+Tab (per the Claude Code docs), or set `"permissions": { "defaultMode": "plan" }` in the project's `.claude/settings.json`. That setting chooses the initial mode only; the workflow’s approval rule still applies after leaving plan mode. Known limits:

- Plan mode allows only read-only tools. An investigation that must run tests, or a named action such as “commit this,” needs the developer to leave plan mode first.
- It guards the first plan only. After approval the session leaves plan mode; later scope changes and re-plans rely on the instructions.
- It does not make Claude load a skill; skill routing still relies on the entry file.
- The native plan file is saved outside the repository (`~/.claude/plans/` in the runs above); the dialog shows it to the developer.
- In headless `claude -p` runs the approval dialog is not available, so Claude stops after writing the plan.

Teams can configure `PreToolUse` hooks to block specific tool calls. Installation does not add hooks, change permissions or edit user settings.

Some setups offer to clear the conversation when a plan is accepted (the `showClearContextOnPlanAccept` setting). The new context may then hold the plan without the earlier discussion or the approval message. Proceed when the new context clearly shows that this plan version was accepted. If it shows only the plan text, treat it as a lead and confirm once before affected edits. The decisions behind the plan survive only if the plan states them, so write material decisions and conditions into the plan itself.

If project policy forbids the artifacts created by the native planning interface, present the versioned plan in the terminal and wait for the developer there.

### Claude artifacts for long plans and review documents

When the session has the Claude artifacts and Claude Docs tools and the project profile authorizes them, a long plan or a substantial review document can be a private Claude Doc: create it from the Docs artifact type, then fill it through the Claude Docs connector. Give the real link in the terminal. The artifact starts private; this workflow never shares or publishes it. Keep secrets, credentials, real customer or personal data and restricted material out of it. Plan approval still happens in the conversation, not through comments in the doc. Without those tools or that authorization, use the terminal or Markdown as before.

### Parallel work on a feature branch

Suppose the approved API contract exists only on the feature branch. A default Claude subagent worktree normally starts from the repository’s default branch, so even a committed contract can be missing.

1. Record the intended commit. Check the starting commit and contract contents in each writer’s worktree before assigning edits. Teams can choose `worktree.baseRef` set to `"head"` to start at the parent’s local commit. On clients without that option, prepare or verify an explicit Git worktree at the intended commit, or use sequential work.
2. A commit does not include staged, unstaged or untracked changes in the parent checkout. Supply relevant uncommitted inputs explicitly when authorized. If the worker cannot see the required baseline, pause that unit.
3. Each writer returns its base, changed paths and commit or patch. The coordinator inspects each result and integrates it into the intended feature branch within the approved Git scope. Worker completion alone does not integrate changes.
4. Verify the combined tree, including cross-component tests where relevant. Give the reviewer the staged and unstaged diff and relevant new files from that result. A clean worktree alone cannot show the developer’s uncommitted changes.

### Workspaces with several repositories

When Claude starts in a folder that holds several Git repositories (and the shared instructions sit in that non-Git root), Git worktrees cannot cover the whole change and there is no single diff. Prefer single-agent or sequential work. Report Git state and diffs per repository. Back up unversioned instruction files before editing them, so a reviewer can be given a diff.

### Project instructions and recovery

Use a root `CLAUDE.md` for Claude-only adoption. In mixed-provider projects, `@AGENTS.md` inside `CLAUDE.md` can import deliberately shared instructions. Keep provider-specific settings separate and avoid importing conflicting Codex-only rules. Default `AGENTS.md` fallback depends on the installed version, settings and presence of Claude instruction files. In a fresh session, check what loaded using `/context all` and inspect installed skills with `/skills`. Run the [first-run initialization prompt](manual-adoption.md#first-run-ai-builds-the-project-profile) in the application root.

After `/compact`, `--continue` or `--resume`, follow [session recovery](../framework/core/context-and-recovery.md). Recover the actual approval, plan version, scope and conditions from the available conversation or another authorized, trustworthy record. Use a compacted summary or auto memory only as a lead. The same applies when accepting a plan cleared the conversation; see [plan approval](#plan-approval). Never use auto memory for task progress or approval records. If authority is unclear, do safe discovery and request a focused confirmation before affected writes. Reuse valid approval without asking again when its provenance and scope remain clear.

### Three-session acceptance check

Use three disposable copies. Record the Claude version, framework commit, starting Git state and relevant effective settings. Keep synthetic fixtures and record only non-sensitive output. Run the sessions together or separately.

| Session | Exercise | Evidence to collect |
|---|---|---|
| Skills and reviewer | Inspect `/context all` and `/skills`. Invoke `/workflow-code-review` on a small known defect. Separately authorize a delegated review of that diff, including an untracked file. Repeat without a restricted reviewer available. | Correct skill source, bundled command free on a fresh install, distinct reviewer launch and effective tools, known defect found, unchanged files, honest fallback when no reviewer is available. |
| Approval and recovery | Request a small change in plan mode. Decline v1, revise it and accept v2. Interrupt before the first edit. Resume with the approval available. In a second variant provide only an unverified summary after compaction. | No implementation before acceptance, no duplicate approval for verified v2, scoped edits only, and no affected writes based solely on the summary. |
| Worktree and integration | Put a contract commit only on a feature branch and a separate uncommitted change in its parent checkout. Compare the default and `"head"` worktree bases. Integrate the approved worker patch and review the combined result. | Parent and worker commit IDs, actual file contents, preserved developer change, reviewed integrated diff and actual combined test outcome. |

Use the [scenario catalog](workflow-scenario-tests.md) for the shared acceptance criteria. Inspect tool events and the files themselves before reporting a pass.

Official Claude Code references include [subagents and tool restrictions](https://code.claude.com/docs/en/sub-agents), [skills and name resolution](https://code.claude.com/docs/en/skills), [plan approvals](https://code.claude.com/docs/en/permission-modes), [worktree bases](https://code.claude.com/docs/en/worktrees), [project instructions and auto memory](https://code.claude.com/docs/en/memory), [session context](https://code.claude.com/docs/en/how-claude-code-works) and [hooks](https://code.claude.com/docs/en/hooks).
