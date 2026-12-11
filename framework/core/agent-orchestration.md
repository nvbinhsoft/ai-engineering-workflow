# Agent Orchestration — Decide, Delegate, Coordinate

> **Purpose:** Help the main agent choose the smallest useful team, coordinate delegated work and return trustworthy results to the main workflow. This is a **playbook**, not orchestration software. See [decision authority](decision-authority.md), [quality gates](quality-gates.md) and the [orchestration diagram](agent-orchestration.mmd).

## 1. One owner for the engineering outcome

- **Main agent (coordinator):** owns requirements, the approved plan and shared contracts, the strategy, dependencies, checks of delegated work, integration and accurate reporting.
- **Subagent (optional):** owns one delegated task with agreed inputs, limits and evidence to return. It cannot change the shared contract or grant itself permissions.
- **User / authorized reviewer:** decides anything outside the approved scope and grants permissions.

**Use one agent by default.** Stages are not agent roles, and a skill is a procedure, **not** an agent.

### Where this playbook stops

The main [engineering workflow](workflow.mmd) owns **final integration, G4, delivery and release decisions**. This playbook coordinates execution, checks each delegated outcome and **returns results** to it. A subagent's report is never final verification of the feature.

## 2. Decide whether delegation helps

Ask:

1. Are there truly independent work items, or would a separate investigation or review add evidence?
2. Are requirements and shared API/data contracts clear enough for each task?
3. Does **this session** expose the subagent tools with suitable permissions? Check with the [Runtime Capability Check](runtime-capability-check.md); installed files or an earlier session prove nothing.
4. Can file ownership and workspaces avoid conflicting edits?
5. Is the gain in quality or time worth the coordination and token cost?

**Use one implementation agent** for small, tightly connected or unclear work, or when subagents are unsupported or unhelpful. **Consider parallel writers** only for independent components with agreed contracts and verified isolation or non-overlapping files. A reviewer after integration is a verification choice (§3, *Independent reviewer*), not a reason to split implementation. There is no fixed agent count; a subagent does **not** get its own worktree or credentials automatically. Record the reason for the choice briefly; do not ask the user for an agent count unless it matters.

**Before plan approval** only bounded read-only discovery or planning workers may run, with real safe permissions; no implementation or writing workers. Record proposed roles separately from launches. **After approval**, recheck scope, baseline, dependencies and permissions, then pass each worker the approved version, business context, rules, edge cases, criteria, owner decisions and repository test policies. Workers never settle unapproved business choices; contradictions go back to the coordinator, and affected plan sections and tests are revised (and re-approved when material). Allocation may adapt within approved scope.

**Scenario and test ownership.** The main agent owns the integrated scenario map ([Quality Gates](quality-gates.md#scenario-driven-testing-g2--g4)). Each handoff carries its scenario IDs, expected outcomes, test boundaries, planned test changes, coverage metric/scope/threshold, baseline or gaps, and commands. Workers return real assertion references, level, method, environment, status, test changes, measured coverage and deviations; they may propose coverage or report gaps but never drop or redefine required scenarios. For large plans, assign groups and stable IDs instead of copying the whole plan. The coordinator keeps one map, resolves overlaps without double-counting, reconciles coverage on the combined result (never averaging worker percentages) and runs the cross-component integration and E2E checks. Each implementation owner verifies its component against repository rules, coverage and regressions and records gaps and policy conflicts. Separate green suites do not prove integrated correctness. No dedicated testing agent or fixed test level is implied.

**Before delegation**, validate the intended outcome and material assumptions ([request validation](request-validation.md)). A subagent may investigate an uncertainty but must not decide business behavior, redesign a public contract or expand permissions. Hand over confirmed decisions and flagged hypotheses.

**Visibility.** Publish the [strategy checkpoint](communication-standard.md#required-visibility-checkpoints-for-substantial-work) before implementation. Report each real launch and handoff (identity, role, state, outcome) and meaningful changes or blockers. Reading a skill is not a launch, a handoff is not Verified, and a planned count is not an actual count. At delivery, state actual counts and responsibilities, including cancelled or failed agents; count unique launched subagents.

Use [Context Engineering and Session Recovery](context-and-recovery.md) for scoped context. The main agent owns any checkpoint; workers return handoffs. After an interruption, reconcile real worker state and ownership before relaunching or treating dependencies as Verified.

## 3. Plan and track delegated tasks

For work worth delegating, make a small **dependency graph**. Each task has:

`ID · goal · responsible agent · approved inputs/contract · dependencies · file ownership · allowed actions/tools · acceptance criteria · evidence to return · stop conditions`

Use the [agent-handoff template](../templates/agent-handoff-template.md) when useful; no large document for a small review.

| State | Meaning |
|---|---|
| **Planned** | Defined; prerequisites may be missing |
| **Ready** | Dependencies Verified, handoff clear, approvals in place |
| **Running** | An agent is doing the authorized task |
| **Reported** | The agent returned results or a blocker; claims not yet verified |
| **Verified** | The main agent checked the result against its contract and evidence |
| **Blocked** | Cannot safely progress; record the blocker and affected dependents |
| **Cancelled / superseded** | No longer needed or replaced after an approved change; never counted as verified |

Typical route: `Planned → Ready → Running → Reported → Verified`. A Blocked task returns to Ready only after the blocker is resolved and authorization and dependencies are rechecked. An incomplete or wrong report goes back for a targeted correction; "done" alone never makes a task Verified.

### Full-stack example

The main workflow first approves the API contract (**T1**). Then **T2** (backend endpoint and tests) and **T3** (frontend form and tests) both depend on T1 and **may** run together. Once checked, they **return to the main workflow**, which integrates the feature (**T4**), runs the required checks and may delegate an independent review (**T5**). T4 and T5 are not prerequisites for returning the T2/T3 graph. A reviewer returns findings, not approval or fixes.

### Independent reviewer after integration

A reviewer is a **separate read-only review pass**, ideally a fresh subagent running `workflow-code-review`. **When:** medium-risk behavioral changes get one by default when safe subagents exist; high-risk changes require one for G4 (see the [risk table](quality-gates.md#3-choose-checks-by-change-risk)).

**Handoff:** the approved goal and criteria, the real integrated diff or exact baseline, related code and tests, shared contracts, the scenario map and test evidence, the expected focus (correctness, risk, missing scenarios, weak assertions), and the **project rule files that apply** from the profile's *Rule files by change type*. **Rule-file rule (single home):** the reviewer applies every matching row of that table, even one the handoff missed, and returns a **Rules applied** list naming the files it actually read (and any matching file it could not check, with the reason). Other files point here.

- **No shell, or no single Git repository:** when the reviewer cannot run `git diff`, or the workspace has several repositories or unversioned instruction files, the coordinator writes one diff per repository (and per unversioned file, against a backup taken before editing) to a readable file and passes the paths.
- Check runtime support, read-only permissions and access; **skills do not spawn agents**. Without safe delegation, use a separately authorized review session where practical, or report the review gap.
- Reviewers inspect sources and may run authorized non-mutating checks; they never edit, stage, commit, or approve publication, release or policy exceptions.
- The coordinator verifies each finding, gives it a short ID and impact, announces the decision and correction owner, directs the fix and reruns affected checks. A read-only reviewer never applies the correction.
- **Targeted re-review (a rule, not a judgment call).** After an independent review, any later change to production code, tests, migrations, configuration, build files or API contracts (fixes **and** any other change after the reviewed baseline) goes back to a read-only reviewer before G4 passes. It is skipped only when every change since the last review is comments, documentation or formatting; say so and show it from the diff. The author of a fix never decides alone that it is too small to re-review.
    1. Handoff: earlier findings with IDs, the coordinator's disposition of each, the diff since the last reviewed baseline, the checks rerun and their results.
    2. The reviewer returns **Resolved / Partly resolved / Not resolved** per earlier finding, with evidence, and reviews the new diff (new findings get new IDs).
    3. Correct and repeat for anything not resolved or newly material. **At most 2 re-review rounds** after the first review; every re-review pass counts as a round, whatever caused the change (finding, failed check, CI). Check the count before each re-review. If issues remain after round 2, or a later change would need another re-review, stop, deliver **Partly done** with the open findings or unreviewed changes and the options (one more round, defer, replan), and wait for the developer.
    4. Prefer the **same** reviewer (for Claude: `SendMessage`, if the session exposes it); otherwise start a fresh read-only reviewer with the full re-review handoff.
    5. A finding deferred with the developer's agreement is not re-reviewed or counted as unresolved; list it as **Deferred** with owner and reason.
    6. With no safe reviewer, report the re-review as **Not run** with the reason; the result is **Partly done**, not Done.
- Record reviewer state and result separately from implementation verification. **Not run** is not **Passed**.

## 4. Before starting an agent

1. Inspect Git status; preserve unrelated or staged work.
2. Check tool capability, permissions, credentials and real access limits. Instructions do not enforce permissions.
3. Supply the approved requirements, current shared contract, the rule files that apply (profile: *Rule files by change type*) and the handoff. A subagent does not inherit the main agent's skill or conversation.
4. One owner per shared contract and file area. For parallel writers, verify separate workspaces or non-overlapping edits, and avoid simultaneous Git operations on a shared checkout or index.
5. State permitted tools, test environment, stop conditions and the exact evidence to return.

If an approval is missing, **pause the affected action**; unrelated safe work may continue.

## 5. Schedule tasks and coordinate changes

1. A task is **Ready** only when its dependencies are **Verified**, approvals exist and the handoff is usable. Start only Ready tasks; parallel running is optional, and writing tasks run sequentially when ownership or isolation is uncertain.
2. Before marking **Verified**, check the task's criteria, real changed files, checks run and open risks. Then look for newly Ready dependents. Continue until every task is Verified, Blocked or Cancelled.
3. If nothing is Ready, check for Running tasks and wait through the tool's supported mechanism. If none is running and work remains, name the missing dependency, approval or cycle. An empty queue is not success.

**Shared contract change:** the agent proposes it to the main agent; pause affected work; get approval if material; update the authoritative contract; notify affected agents; recheck outdated results and dependencies. Unaffected safe work continues.

**Disagreement:** compare evidence with code, approved requirements and test results; never decide by vote or confidence.

## 6. Check returned tasks; then hand back to the main workflow

Before returning: every required task is **Verified**, or Blocked and unverified tasks are reported; changed files are checked against the handoff criteria (a message is a claim, not proof); conflicts, contract revisions, tests run and tests not run are recorded. Then hand outcomes and limits to the **main workflow** for **integration and G4**. Two agents can each pass their unit tests while the combined feature fails on mismatched request shapes; integrated checks catch that.

## 7. Recover from failures without blind retries

For a failed agent, failing test, tool outage, conflicting result or contract change:

1. Capture the failure and evidence; classify it as **code, test, environment, requirement, external dependency or coordination**.
2. Mark affected tasks **Blocked** or **Reported but unverified**; pause dependents; unrelated safe work continues.
3. Form a **new hypothesis or targeted correction**; recheck scope, approvals, contracts and ownership first.
4. Rerun the work and its checks; notify affected agents and recheck dependents if the task changed.
5. Escalate when a material decision is needed, the environment is unsafe, or retries add no evidence. Never launch unlimited agents at an unclear blocker.

**Examples:** a backend agent finds the API needs a new required field: it reports; the main agent checks requirements, gets approval if needed, updates the contract, notifies the frontend agent and rechecks work built on the old contract. A test fails because the registry is down: report an environment blocker; do not rewrite correct code.

## 8. Return a concise handoff

For substantial delegated work, return: **execution choice** and why; **task outcomes** (actual agents and counts, responsibilities, Verified / Blocked / cancelled / unverified tasks, material findings, correction owners, post-fix verification); **shared contracts and changes** (versions, paths, changed areas); **evidence** (scenario IDs, assertion references, levels and methods, retained vs one-time checks, test changes vs plan, coverage gates and reports, checks run, statuses, review findings, environment); **risks** (missing verification, conflicts, open decisions); **next step** for the main workflow and any approval still needed. Keep short tasks short ([communication standard](communication-standard.md)).

**Limit:** these instructions cannot spawn agents, isolate workspaces or enforce permissions. Validate those in the selected tool and project.
