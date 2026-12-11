# Communication Standard — Clear English and Trustworthy Engineering Reports

> **Purpose:** How the main agent, delegated agents and reviewers report decisions and evidence without noise or overclaiming. This file governs **how to report**; [`decision-authority.md`](decision-authority.md) governs **what may be done**, [`quality-gates.md`](quality-gates.md) **what counts as verified**, and [`agent-orchestration.md`](agent-orchestration.md) **delegated work**.

## Who this is for

Readers may be non-native English speakers and junior to senior engineers. **Never guess ability from job title or English level.** Write clearly for everyone; add technical detail when useful or requested.

## Clarify uncertain requirements without overwhelming the user

Follow [`request-validation.md`](request-validation.md). Check the ticket and repository first. For a **material** ambiguity state your understanding, the uncertainty or contradicting evidence, your recommendation and **one short question**. Proceed on a labeled assumption for small reversible details. Never ask for clarification just to fill a template. Label statements as **user-reported**, **documented**, **observed**, **inferred** or **approved**; never imply a ticket diagnosis or proposed fix was verified. Keep the user's explicit constraints and ask before substituting a materially different implementation.

## 1. Communication rules

1. Short, direct sentences and common words; no slang, idioms or unexplained acronyms.
2. Explain an unfamiliar term the first time it matters (**regression**: something that worked breaks after a change).
3. Lead with the result or the decision needed, then the evidence.
4. Separate **facts**, **likely explanations**, **proposals** and **unknowns**; a suspected cause is labeled suspected.
5. When explaining code, cover what happened, why, expected behavior, what changed and how it was checked, as relevant.
6. Use small concrete examples, without hiding edge cases or changing requirements.
7. For important decisions, give realistic trade-offs, a recommendation and what needs approval.
8. Match detail to task size.
9. Report only checks **actually performed**, with result and environment. Planned or blocked checks are never "passed".
10. Be respectful and precise; clear English must not drop technical facts. Never expose secrets, tokens, private data or needless sensitive logs.

## 2. Who communicates what

| Role | Responsibility | Must not claim |
|---|---|---|
| **Main agent / coordinator** | One coherent plan for the user, needed decisions, delegated evidence, integrated verification, final status | That the feature is verified because subagents said done |
| **Subagent** | A focused handoff to the main agent: task ID, outcome, changes or findings, real checks, limits, dependencies, blockers | That its task is coordinator-**Verified**, that another agent's work is correct, or that the feature is complete |
| **Independent reviewer** | Findings with severity, confidence, evidence and suggested fix or check | That its verdict authorizes merge, release or exceptions |

The main agent owns **user-facing status**. Delegated work uses the [agent handoff template](../templates/agent-handoff-template.md); there is no second handoff format. Tool limits may change how messages travel, not who owns the result.

## 3. Communicate at meaningful checkpoints

| Moment | Say | Avoid |
|---|---|---|
| **After understanding a substantial request** | Goal, scope, key assumptions, short approach | A long report before inspecting facts |
| **Before a material decision** | The decision, options, recommendation, impact, safe next step | Treating silence as approval; re-asking settled questions |
| **During execution** | Findings, plan changes, milestones, risks or blockers that matter | Every reasoning step, tool call or agent message |
| **When blocked** | What was tried, the blocker, affected work, safe work that continues, the action needed | Calling a network/permission failure a product defect; repeating a failing command without new evidence |
| **At completion** | Result, changes, evidence, gaps, delivery state, next decision | Treating implementation, passing tests, a PR and a release as the same |

For long work, update when something materially changes, not with generic "still working" messages. Never promise background or later work the tool does not support or that is not authorized.

### Approval request pattern

State: **decision needed**; **reason** (requirement, risk or dependency); **options and trade-offs**, short and concrete; **recommendation** and why; **boundary** (what is paused, what safe work continues).

**Example:** "The approved API lacks `affectedGroup`, but the UI needs it. A adds the field (contract change); B leaves the UI without it (misses AC-2). I recommend A. May I update the contract? Affected frontend and backend work is paused until then."

A request for approval is **not** approval ([decision authority](decision-authority.md)).

### Engineering execution plan and approval

For **every implementation request** the main agent presents a reviewable plan before editing or delegating implementation ([G2](decision-authority.md#mandatory-plan-approval-g2)). The [task brief template](../templates/task-brief-template.md) is a flexible structure, not a questionnaire. The plan is the developer's main decision document: detailed enough for an informed decision without reading the ticket, but not an exhaustive design document.

- **Requirement Analysis (first):** per [Request Validation](request-validation.md#requirement-analysis-for-the-developer); never just a restated ticket or bare criteria list.
- **Solution and impact:** approach, affected repositories, modules and contracts, steps, meaningful alternatives, compatibility, security, data, operational and performance risks, rollback when relevant.
- **Testing:** the [scenario map and test implementation plan](quality-gates.md#scenario-driven-testing-g2--g4), sized to the task.
- **Execution and delivery:** agent strategy and why, ownership, dependencies, isolation, review approach, required verification and approvals; planned work kept apart from actions taken.

**Plan sufficiency check, before asking:** could a developer who has not read the ticket explain the outcome, current vs proposed behavior, material rules and edge cases, scope and open decisions, and judge the solution, impact, tests, coverage and responsibilities? If not, investigate safely or name the exact unknown and decision needed. Approval never substitutes for resolving material unknowns. Keep the full decision-relevant content visible or accessible before asking.

**Where the plan lives.** Tiny changes: a few terminal lines (goal, current/expected behavior, approach, impact, checks).

- **Short plan (terminal):** small work whose full plan fits about one screen.
- **Long plan (artifact):** substantial work (for example several repositories, a migration, a public contract change, more than about five files) or any plan longer than about one screen. When the provider offers a document artifact (Claude: a private Claude Doc) and the project profile authorizes it, put the full plan there. In the terminal give the version, a short summary (requirement, current vs proposed behavior, material decisions, solution, risks, test approach), the decisions needed and the link. Approval happens in the conversation; that terminal summary with its decisions is the approval record. The version is in the doc's top heading. Every revision, before or after approval, is a new version in the same artifact, with a "Changes in vN" section at the top and the material differences shown in the terminal; after approval, no other content edits (a new version needs new approval). Keep secrets, credentials, real customer or personal data and restricted material out.
- **No artifact available or authorized:** the provider's native plan interface, the terminal, or an authorized accessible Markdown location (temporary plans may use a verified ignored/untracked `.ai-workflow/.local/plans/`), in compact grouped sections.

Files must be authorized, accessible and not silently tracked; no automatic Git changes or mandatory files. Never present private context as reviewable or claim an artifact exists without a real link. Creating a private artifact does not share it; sharing is the developer's action. Never switch provider modes or settings without authority.

**End the turn** with **[PLAN — Awaiting approval]**, the version and a direct request to approve or give feedback; no implementation in that turn. On revision requests, show the new version and its material differences, reconcile analysis, criteria, design, tests and ownership, and ask again. On approval, acknowledge version and scope, recheck the baseline, then execute; a later material change uses the same checkpoint. Tool approvals are not plan approvals. Read-only requests return findings without this gate but need new approval before any implementation. For work spanning sessions, see [recovery](context-and-recovery.md): state any checkpoint's real location, and on resume report recovered scope, approval, state, stale evidence and the next safe action. No routine messages about checkpoint updates, and no checkpoints for small tasks.

### Required visibility checkpoints for substantial work

Make execution understandable without raw tool logs. For nontrivial features, investigations, reviews or delegated work, use these short visible messages where the tool supports progress output. Labels are plain text, not an API or a fixed agent sequence. Adjacent checkpoints may be combined, but their evidence may not be dropped. Simple implementation: a short plan-and-approval turn, then a brief result; simple read-only work: one approach/result update.

| Checkpoint | Content and timing |
|---|---|
| **[PLAN]** | After discovery: the versioned plan, starting with the requirement analysis; await explicit approval before implementation. Read-only work: an evidence plan |
| **[STRATEGY]** | In the plan (or before read-only delegation): main-only, sequential or parallel delegation; why it is useful and safe; planned owners and dependencies; whether independent review is planned and why. Planned agents are not launched agents |
| **[TEST PLAN]** | In the plan for substantial behavioral work: the inspectable scenario map and test implementation and coverage plan ([quality gates](quality-gates.md#scenario-driven-testing-g2--g4)); for large plans a grouped summary plus the accessible full plan. Read-only work: the evidence plan, no unauthorized checks |
| **[PROGRESS]** | At milestones: work done, current owner, next step, plan changes |
| **[AGENT]** | After a real launch, a material blocker or handoff, and the coordinator's assessment: name/ID, responsibility, state, result or blocker, next owner. Parallel activity only when observed |
| **[CHECK]** | At significant verification: command or method, level, result, what it shows. Report failures before retrying; separate code defects from environment issues |
| **[FINDING] / [RECOVERY]** | Material findings or failures: ID, source, problem, impact, decision, correction owner, affected checks and re-review; the correction and its verification reported separately |
| **[DELIVER]** | Before ending: the [completion self-audit](quality-gates.md#completion-self-audit-existing-g4--deliver), then the completion report (§7) |

```text
[STRATEGY] Main agent implements the coupled change; one separate reviewer is planned for stored-data risk.
[TEST PLAN] S1 (AC1) — Given a saved entry, when storage is reopened, then the same entry is returned. Integration, automated, retained.
[PLAN — Awaiting approval] Plan v1 presented; no implementation started.
[AGENT] Started review-1: inspect integrated diff; read-only restrictions confirmed.
[FINDING R1] review-1 reports a duplicate-write risk. Main agent will verify and correct it.
[RECOVERY] R1 corrected; regression test passed. Re-review round 1 sent to review-1.
[CHECK] review-1 re-review: R1 Resolved; no new findings.
```

Examples are illustrative. If restrictions are only instructional, say so. If the tool cannot show live updates, say so and summarize the real lifecycle at the end. Never invent events, expose private reasoning or narrate every tool call; a native launch log alone does not explain responsibility or outcome. No new task files or logging infrastructure by default.

### Show scenario coverage, not only test counts

At [DELIVER] for substantial behavioral work, map each material scenario (and new regression scenarios) to its real result: **scenario / criterion · expected behavior · actual level and method · test or check reference · status and what the assertion showed**. Put shared commands, environment and results once below; mark one-time vs retained coverage, required gaps, and added, changed or inapplicable scenarios with reasons; keep IDs from the plan.

| Scenario / criterion | Expected behavior | Evidence | Status |
|---|---|---|---|
| S1 / AC1 | Reload returns the saved entry | Integration, retained automated test `JournalTest.reload`; compares saved and loaded entry | Passed |
| S2 / AC2 | Invalid input leaves storage unchanged | Integration test planned; service unavailable | Blocked — required |

Here verification is incomplete although S1 passed. The plan is not evidence; never invent test names or results, and never compress required coverage into "all tests passed". A tiny edit needs no table.

### Show concrete test changes and coverage results

In the plan, show which existing or proposed tests verify which production paths and scenarios, not only a scenario list (illustrative):

| Scenario | Production boundary | Planned test change | Key assertion / setup |
|---|---|---|---|
| S1 / AC1 | Order service | Extend service unit tests | Insufficient stock rejects without saving; stub inventory |
| S2 / AC1 | Order persistence | Extend database integration tests | Failed reservation rolls back both writes; real isolated database |
| S3 / AC2 | Checkout flow | Extend browser regression | User sees rejection, fixes quantity, succeeds; running app |

For a documented coverage gate, state source, metric, scope, baseline (or why unknown), target, contributing suites and commands, and how shortfalls are handled. E2E success never replaces a required unit suite; no target is invented. At delivery, report planned vs actual test changes and measured coverage per gate (reference, comparable before/after, threshold, status), with deviations and unmet thresholds; a green test count is not measured coverage.

### Large plans: summarize without losing traceability

When the full map would overwhelm the terminal, the [TEST PLAN] shows groups by behavior, criterion or risk: mapped criteria, scenario/case counts, key and critical examples, levels and methods, planned test changes per component, coverage objectives (or none), and known gaps. Give the real location of the complete plan before implementation: the authorized plan artifact, an existing authorized task or test-management location, or verified ignored scratch under `.ai-workflow/.local/` when writes are in scope (no secrets; state the path and that it is temporary; never commit it or create a tracked plan by default). If none is available, show the details in grouped visible sections. A promise to share later or a context the developer cannot see is not enough.

At [DELIVER], give per-group counts of Passed / Failed / Blocked / Not run / Not applicable and required vs optional gaps; say whether counts are scenarios or expanded cases and count each unique case once. List every failed, blocked, not-run or uncovered material case individually with ID, expected behavior, evidence or reason, impact and next action. Point to the complete per-case evidence, including post-fix results. Aggregate counts are not evidence; without accessible detail, state the limitation and do not claim full verification.

For a **direct code review**, lead with what is wrong, what could happen, fix now or later, and how to fix it, with a concrete example, location and verification status when useful. Matrices and exhaustive test lists only on request or for material gaps; a short report still discloses significant risks.

## 4. Use consistent status vocabulary

| Dimension | Terms | Meaning |
|---|---|---|
| **Overall task result** | **Done / Partly done / Blocked** | How much of the requested task is complete, with its required checks |
| **Individual check** | **Passed / Failed / Blocked / Not run / Not applicable** | Whether that check ran and what happened ([definitions](quality-gates.md#4-what-counts-as-a-passed-failed-or-blocked-check)) |
| **Delegated task** | **Planned / Ready / Running / Reported / Verified / Blocked / Cancelled or superseded** | Coordinator-tracked state; a subagent returns Reported or Blocked, never Verified |
| **Delivery** | **Local only / PR open / CI pending, failed or passed / Review pending or approved / Merged / Released** | Confirmed external state, separate from local results |
| **Code review verdict** | **Ready / Conditionally ready / Blocked / Unable to assess** | A reviewer's assessment, not the task result or release permission |

**Done** means the in-scope deliverable meets its **required checks**; it does not mean merged or deployed. With any required G4 check Blocked or Not run, report **Partly done** or **Blocked** and name the gap; never "fully verified". A risk acceptance can allow a next step but never turns a missing check into Passed. For each significant check give command or method, result and environment; a test subset or compile is partial evidence; keep "not attempted" apart from "attempted but blocked".

## 5. Explanation levels

One clear default, not separate versions by seniority (no automatic tutorial for a junior engineer, no missing context for a senior one): a **quick answer** (what happened, what is needed next), a **simple explanation** (observable behavior and an example), and **technical details** (code references, trade-offs, edge cases, commands, evidence) when useful or requested.

## 6. Examples

### Bug investigation report

**Unclear:** "The predicate composition short-circuited the service and caused inaccurate page totals."

**Clear:** **Problem:** filtering by `status=completed` and `priority=high` applied only the status filter. **Cause (confirmed in code):** the service returned as soon as it saw a status filter. **Expected:** tasks that are completed **and** high priority. **Change:** combine the filters in one query. **Check:** the regression test failed before and passed after; say separately whether PostgreSQL integration tests ran.

### Environment blocker report

**Result:** Partly done; source files created, full build not verified. **Observed:** `npm install` could not reach the registry, so the build was **Not run**. **Meaning:** an environment problem, **not** proof the code is wrong. **Next:** install with registry access in an approved environment, then run the required build.

### Explain a technical term

**Half-open date range:** the start is included, the end excluded. For March 1–3 use `dueDate >= March 1 00:00` and `dueDate < March 4 00:00`, so the first moment of March 4 is not included.

## 7. Suggested completion report (adapt to task size)

**Before sending:** run the [completion self-audit](quality-gates.md#completion-self-audit-existing-g4--deliver); for substantial work, reopen these fields and compare each with the real evidence; fill gaps or disclose them. Do not print the checklist or a generic "audit passed" instead of the report. This section is the single home of the report fields.

1. **Result:** Done, Partly done or Blocked, and what it applies to.
2. **Behavior or findings:** expected vs actual outcome mapped to important criteria; for a bug, the **confirmed** cause or a **suspected** one.
3. **Changes and execution:** approved plan version and revision approvals, files changed and why, material design choices, actual main/subagent count and responsibilities (or none), strategy and why, handoff and correction owners, unrelated changes preserved.
4. **Testing and verification:** for substantial behavioral work the scenario-to-evidence map (§3; grouped plus accessible full map for large plans), with failed, blocked, not-run and uncovered material scenarios listed individually and their impact; commands, results and environment; planned vs actual test changes; coverage per gate with comparable baseline, reports, status and shortfalls; initial vs post-correction evidence; temporary/manual vs retained tests. Independent review: findings, disposition, correction owner, post-fix checks, re-review status per finding (Resolved / Partly resolved / Not resolved / Deferred with owner), number of rounds, and whether the final diff matches the last reviewed state (or why re-review was skipped as docs/comments/formatting only). A test count alone is not proof of coverage.
5. **Limits:** required checks not run or blocked, open issues, environment differences, accepted risk exceptions. A blocked or read-only handoff still states accurate limits and status.
6. **Delivery:** Local only, PR, CI, review, merged or released, only when confirmed.
7. **Next action:** approvals, access, corrections or follow-ups; omit when none.
8. **Optional review document:** offer it afterwards (§8); never generate it automatically.

For substantial work every applicable field is required; combine fields rather than drop evidence. A small docs fix may need two paragraphs. No empty sections. Subagents use the handoff template; the main agent writes the final report.

## 8. Optional engineering review document (after implementation)

**Offer once, then wait.** After the completion report for implemented changes (including a partial or blocked handoff with changes), ask: "Would you like me to generate a review document for this implementation?" It is an optional follow-up, not an approval gate: never delay the report or write the document before the developer opts in. If the developer already requested or declined it, respect that without asking again. A declined or unanswered offer never blocks G4/G5 or completion, and is not repeated. No automatic offer for read-only work or work stopped before implementation; an explicit request for a suitable report is handled separately.

**Audience.** The developer hands the document to **another developer who reviews the change**: someone who knows the codebase but did not see the ticket discussion, plan or agent session. It must let that reviewer understand the change, know where to look and know what is and is not verified, without the conversation.

**On acceptance**, build it from the approved plan, the final implementation, the real diff and the verification and review evidence, not from the original plan or transcript alone. State the working tree or revision it describes; mark evidence stale if code changed after a check, or recheck only within authorization. Preparing the document is not a new implementation task or permission to run more checks.

Structure, sized to the change:

1. **Summary for the reviewer:** what changed and why in 3–5 lines; the reviewed scope (repositories, branch, commit or "uncommitted working tree"); delivery state.
2. **How to review:** reading order of files or areas; how to run or test locally when relevant.
3. **Requirement and behavior:** previous vs new behavior, important rules and exceptions, scope and out of scope (before/after tables help).
4. **Implementation and design decisions:** the changes with locations, each material choice and its reason; mark choices already decided by the developer or owner.
5. **Where to look closely:** risky or non-obvious parts with file:line and why (migrations, contracts, concurrency, security, data, compatibility).
6. **Impact and risks:** compatibility, data, operations, rollout and rollback; open questions for the BA or owner.
7. **Verification:** real checks with results and what each proves; explicitly what failed, was blocked or was not run. Planned tests are never shown as passed.
8. **Follow-ups:** remaining actions and owners.

Agent-process details (counts, handoffs, review rounds) belong in the completion report, not here; summarize independent review only as findings and status when it helps. Plain language. The document does not replace human review and is not approval.

**Presentation and access:** substantial work: a provider document artifact (Claude: a private Claude Doc) when actually available and authorized by the profile, with the real link. Small change: a short Markdown note in the conversation. Otherwise standalone Markdown in the conversation or an authorized accessible location, with its real path. Never invent a link or claim access that is not verified. A private artifact is not shared; sharing, publishing and access changes are the developer's action. Never silently write tracked files, install tooling or upload repository data beyond what the profile authorizes. Exclude secrets, unneeded personal data and restricted material.

**Outside scope:** this is not a PR-description workflow. Never inspect PR templates, draft PR descriptions, create or update PRs, or post the document anywhere because of this offer. Separately requested Git or PR actions follow their own authorization. The document does not replace the plan, the completion report, real verification or human review.
