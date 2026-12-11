# Quality Gates — Proof Before Progress

> **Purpose:** The evidence needed before work moves on. A gate is a **decision**, not a meeting, an extra agent or a security control. Keep checks proportional to risk. Permissions: [`decision-authority.md`](decision-authority.md). Delegation and review: [`agent-orchestration.md`](agent-orchestration.md). Reporting: [`communication-standard.md`](communication-standard.md).

## 1. Principles

1. **Evidence, not claims.** "The agent finished" proves nothing.
2. **Risk-based checking.** A docs typo and a payment migration need different evidence.
3. **Keep results distinct:** what passed, failed or was not run, and in which environment.
4. **Never silently bypass a required check.** Blocked stays blocked; a documented exception is not a pass.
5. **One owner for final verification.** The coordinator verifies delegated tasks; the **main workflow** owns integration and G4.
6. **Publication is not release.** A PR, green CI, merge approval and deployment are separate events and permissions.

## 2. Gates by workflow stage

| Gate | Before moving forward, confirm… | Evidence to keep | If not satisfied… |
|---|---|---|---|
| **G1 — Ready to explore** | The goal is clear enough for **safe investigation**; reported facts, proposed fixes and unknowns are not treated as requirements | Request, initial success criteria, unknowns | Clarify or state safe assumptions; read-only exploration may continue; never implement an unapproved behavior choice |
| **G2 — Ready to execute** | Claims checked against evidence; requirement analysis presented before the solution; criteria reflect approved intent; risks, approach and test strategy assessed; material contracts and Level B decisions settled; **explicit approval of the presented plan version** | The plan (analysis, solution, impact, testing, execution), the approving message and version, criteria, contracts, scenario map as applicable | Present or revise the plan and stop; only safe discovery or already-approved independent work continues |
| **G3 — Safe execution** | Tool permissions, environment, Git state, dependencies and delegated ownership fit each action | Commands and side effects, environment checks, handoffs | Stop the unsafe action; never infer permission from a document |
| **G4 — Integrated result verified** | Required criteria checked against the **combined result**; tests, review and diff checks done; limits and risks explicit | Commands, results and environment; diff; criteria evidence; review findings; checks not run | Diagnose, correct within authority, recheck. If a **required** check cannot run: **Partly done / Blocked**, not verified |
| **G5 — Authorized delivery and release** | **PR:** that remote action is authorized and its target safe. **Merge/release:** required CI, review, owner approvals, policy and protections passed | Requested action, branch/PR IDs, CI and review status, approvals, rollback steps where required | Hand off locally or report the PR as pending; PR creation or green CI never implies merge or release permission |
| **G6 — Improve** | Status and limits reported accurately; a reusable lesson noted if warranted | Short evaluation or candidate framework change | No new process files or skills without evidence of repeated need |

**Profile freshness:** during the G4 diff review apply [Project Profile Maintenance](project-profile-maintenance.md): update only affected entries when authorized, or report the documentation gap. Never regenerate the profile for routine tasks; read-only work never edits it. This check never turns an unrun test into a pass or grants permissions.

**Applicability:** for read-only work, plan approval does not apply and G4 means the conclusion rests on inspected evidence with uncertainty stated. A small docs edit may need only a reviewed diff and a format check. G5 applies only when a remote action is requested.

**Before G2**, apply [request validation](request-validation.md) and the plan-sufficiency check ([communication standard](communication-standard.md#engineering-execution-plan-and-approval)). Do not ask approval for unknown scope or an inaccessible plan. A proposed fix without evidence ("add a cache, the database is slow") is investigated first; a remaining material contradiction is confirmed before the disputed change.

## 3. Choose checks by change risk

Defaults, not a substitute for project policy or the task's criteria. Escalate when failure costs more.

| Risk | Typical work | Minimum useful verification | Add more when |
|---|---|---|---|
| **Low** | Docs, private refactor with no behavior change, narrow config edit | Inspect the diff and scope; relevant lint/format or targeted check if safe | A real behavior or config path changed |
| **Medium** | New endpoint or UI behavior, routine bug fix, internal integration | Positive and negative scenarios, focused tests and build, self-review, **and a separate read-only review by default when safe subagents exist** | Integration, browser or contract checks; disclose an unavailable review |
| **High** | Auth, payments, personal data, persistent migrations, permissions, production operations, major public contracts | Risk-based tests, integration/contract checks, production-like parity where relevant, self-review **and a required independent review** | Release rehearsal, rollback, load/security checks, owner sign-off per policy |

**Review strategy.** The implementer always self-reviews diff, failure paths, tests and criteria. Low-risk changes normally need no separate reviewer. If a required high-risk review is unavailable, record it **Not run / Blocked** and keep full verification pending unless project policy allows a specifically approved exception. Independence means a genuinely separate pass with access to the evidence, never the same agent declaring its work independent, and a skill is not an agent. Once an independent review has run, the targeted re-review rule applies (home: [Agent Orchestration](agent-orchestration.md#independent-reviewer-after-integration)); until it passes, the result is **Partly done**. Passing tests after a fix do not replace the re-review. A gap the developer accepts is a risk exception (§4), never a passed re-review.

**Parity example:** 55 tests passing on H2 prove H2 behavior, not PostgreSQL timestamps or migrations. Test on PostgreSQL where criteria or risk require it, or report the gap.

### Scenario-driven testing (G2 → G4)

**Before implementation,** derive a risk-appropriate testing strategy for the plan. Inspect each affected repository's instructions, test tooling, existing assertions, coverage policy, behavior and dependencies. Keep three things apart: code coverage (honor existing thresholds and commands; never invent one), requirement coverage and risk/regression coverage. Choose levels (unit, component, API, integration, contract, E2E, concurrency, security, performance, migration…) by impact, not by file type or a fixed pyramid, and explain material inclusions and exclusions, especially integration and E2E. Name environments, real vs mocked dependencies, data, isolation, commands, permissions, required vs optional checks and known gaps. Respect each repository's own policy; flag conflicts or inaccessible repositories instead of guessing.

For substantial behavioral work, the plan submitted for approval contains an inspectable **scenario map** ([TEST PLAN]) with stable short IDs (reuse existing ones). Every material criterion gets one or more scenarios, covering success, invalid/boundary, failure/recovery, persistence, compatibility, concurrency or security cases as the risk requires; optional hardening is marked separately. Each scenario has:

- **ID and requirement:** the criterion or regression risk it covers.
- **Scenario and expected outcome:** preconditions or input, action, and the observable result (including unchanged state or side effects where important), in a useful format: Given/When/Then, table, parameterized cases, state transition, reproduction steps, checklist. Project-mandated formats apply; otherwise BDD is optional. A list of topics is not a scenario.
- **Level and method:** the test level, automated or manual, and durable test or one-time check, with the boundary when not obvious, linked to the planned test change.

Use the smallest reliable level that proves the behavior. Classify by real scope, not name or tool: unit = isolated logic; integration/component = real interaction between chosen parts; E2E = a complete flow through the running system (a browser is one possible interface). A mocked HTTP call does not prove a running integration; a build is not a behavioral assertion. Prefer repeatable automated regression tests for important behavior; never require every level, a browser, a new framework or a testing agent.

### Concrete test implementation and coverage plan

For substantial behavioral work, the approved [TEST PLAN] also shows, by repository/module and suite, what will change in test code, tied to scenario IDs:

- **Test implementation:** the production components; existing tests to reuse or extend; proposed locations for new tests (or the nearest suite and the open choice); per scenario or group the action (reuse, extend, create, one-time check), key assertions, boundary, fixtures and real vs mocked collaborators; the gaps closed, including error paths and branches. If no test change is needed, cite the existing assertion and why. These are intentions; method names need not be fixed before approval.
- **Policy and baseline:** for every applicable coverage gate, its source, metric (line, branch…), threshold, scope (module, aggregate, changed code), contributing suites, command and environment, from real instructions, build config and CI. Keep measurement apart from enforcement and flag inconsistent policies instead of picking the weaker. Use an available baseline or measure safely when authorized, with its revision and limits; if unavailable or stale, say so and plan how to get a comparable one. No unauthorized setup, edits or service access to get it.
- **Coverage strategy:** map changed and uncovered production paths to the planned tests; explain which suites feed the measured metric and how required unit, integration and E2E checks are each met. If the baseline already fails, separate the existing gap from this work and ask before material remediation. Never invent a baseline, predict an exact percentage or promise a pass. With no project threshold, plan meaningful behavior and risk coverage and invent none.
- **Ownership:** who owns test changes and verification per component and for the integrated result; writing workers start only after approval. Routine naming changes within scope need no new approval.

Small tasks need only the relevant check and policy; read-only work reports evidence and recommendations. Existing test infrastructure by default; no fixed percentage, framework, distribution, testing agent or new dependency.

### Large scenario plans: preserve detail, summarize presentation

When single scenarios would flood the terminal, group by behavior, criterion or risk (no fixed threshold). Every material criterion still maps to detailed scenarios. Use parameterized cases for equivalent behavior with concrete inputs, expected outcomes and stable case IDs where results differ; never merge cases with different outcomes or risks to cut the count. Before implementation, the complete plan must be available to the developer and workers in a real, accessible place; how to present the summary and where the plan may live are in the [communication standard](communication-standard.md#large-plans-summarize-without-losing-traceability). Keep one authoritative map and update it visibly. After compaction, preserve or rebuild the map and evidence before claiming verification ([recovery](context-and-recovery.md)); rebuilt evidence is labeled and never proves an earlier checkpoint or approval.

**At execution and G4.** Reuse tests whose real assertions cover a scenario; add focused tests for material gaps when authorized. Keep IDs stable and update the visible plan when evidence, approved scope or findings add or change scenarios; material plan changes need re-approval, routine extra verification does not. Never drop a required scenario or rewrite its expected outcome to fit a failing implementation. For each material scenario record the assertion or check, real level, method, test or check reference, command, environment and **Passed / Failed / Blocked / Not run / Not applicable** with reasons. A scenario passes only when its evidence demonstrates the expected behavior; partial evidence is labeled partial. A required unverified scenario keeps G4 pending (§4); optional or inapplicable ones do not block. A suite count, a test name, code reading alone for a required runtime check, or a worker's claim never replaces this mapping.

**Coverage verification at G4.** Reconcile planned and actual test changes (retained tests and one-time checks, with deviations). Run applicable coverage commands on the final relevant revision in the approved environment and report per gate: metric, scope, threshold, comparable baseline, final value, report reference, status; mark unavailable, incomparable and not-applicable results as such. Never average incompatible metrics or claim a suite contributes unless configured to. On a failed required gate, inspect uncovered paths, add meaningful tests within scope and rerun; otherwise report the shortfall and the decision needed. Never add assertion-free tests, weaken expectations, remove tests, lower thresholds, widen exclusions or change scope to turn a gate green; real policy changes need their own approval. A green functional suite or a pre-existing failure does not make a required gate pass. CI-only checks follow the draft-PR exception in §5.

**Retained vs one-time.** Distinguish durable automated tests kept in the project (state committed or not, if known) from temporary scripts and manual checks. If an important regression is verified only once, explain why and whether a durable test is warranted; add it when in scope or report the decision needed. Temporary automation is not a regression suite.

**Keep proportional.** Small changes: a brief check, no matrix. Read-only work: an evidence plan; report missing tests without editing or running unauthorized checks. BDD is optional; no mandatory Gherkin, Cucumber, naming, TDD, framework, dependency, percentage or task documents. Project requirements still apply. The scenario map lives in working context or authorized ignored scratch; a durable project record only on request or policy, with authorized edits. Reporting: [communication standard](communication-standard.md#required-visibility-checkpoints-for-substantial-work).

## 4. What counts as a passed, failed, or blocked check?

- **Passed:** the required check ran in the stated environment and met its condition.
- **Failed:** it ran and exposed a defect or unmet condition. Capture the failure before correcting and rerunning.
- **Blocked:** it could not run safely or completely (sandbox, missing dependency, unavailable service, permission). Neither a code failure nor a pass.
- **Not applicable:** it does not address this task's risk; say why if it might be expected.
- **Not run:** not attempted; say why when it matters for completion.

A static compile or a test subset is **partial evidence**, not a substitute for a required full build or test. If a required check is blocked or not run, G4 is **not satisfied**: hand off as **Partly done** or **Blocked**, never **fully verified**.

**Risk exception:** an authorized owner may accept a documented gap when project policy allows. Record the missing check, effect, reason, approver and the permitted next state. It is **risk acceptance, not a G4 pass**, and cannot bypass enforced CI, protected branches, missing credentials or other technical controls.

## 5. Delivery sequence and gate G5

1. **Local implementation and G4:** verify the combined result and report limits; run the completion self-audit below before any authorized remote action and before the final handoff. Name blocked checks before publication.
2. **PR (only if requested and authorized):** check repository, branch, tool access and scope. A PR may open **before CI and review finish**. **CI-only exception:** if required G4 verification can only run in PR CI, an explicitly authorized **draft PR** may be opened when policy permits; G4 stays **pending/blocked**, missing checks and risk are labeled, merge and release are prohibited, and CI results re-evaluate G4. A draft PR is not a waiver or proof of correctness.
3. **PR checks:** report CI and review status accurately (passed, failed, pending, unknown). Failures re-enter the correction loop.
4. **Merge or release:** **a new authorization boundary** with project approval and enforced checks. A PR or green CI is never permission.

### Completion self-audit (existing G4 / Deliver)

**The main agent does this automatically before delivering any engineering task, including partial or blocked handoffs.** For substantial work, reopen the relevant parts of this file and the [completion report](communication-standard.md#7-suggested-completion-report-adapt-to-task-size), and compare them with the real task state and evidence, not a draft summary or memory. Check G4/G5 before an authorized remote action and refresh the delivery state after it. It is part of the existing gates, not a new one.

- **Resumed work:** reconcile context or checkpoint with the live workspace, real approval, task and worker state and final-tree evidence ([resume safely](context-and-recovery.md#4-resume-safely)). Recovered status never satisfies a gate on its own.
- **Scope and intent:** criteria, changes, assumptions, unrelated edits, deferred decisions; the requirement analysis and plan sufficiency, plan version and real approval before implementation, revision approvals, and the original scenario plan with IDs, added cases and gaps. A missing required approval is a workflow violation: stop further affected implementation and publication, preserve the user's changes, disclose it and ask for a decision; never claim compliance (later approval cannot make earlier work compliant). An omitted pre-implementation checkpoint is acknowledged; a reconstructed plan is not evidence it existed before edits.
- **Final evidence:** assertions, commands, environments and retained vs one-time evidence per material scenario, applying to the final working tree or reviewed revision; rerun checks affected by later changes (timestamps or an earlier green run do not prove equivalence; unaffected evidence may be reused with a reason). Reconcile planned vs actual tests and every coverage gate; look for unsupported coverage claims or weakened tests and disclose deviations.
- **Review and ownership:** actual agents, responsibilities, handoffs, findings, dispositions, correction owners and re-review status. Self-review never counts as independence. If any non-docs change came after the last (re-)review, the re-review is still required; only when no safe reviewer exists, report it **Not run** and the result Partly done.
- **Report and delivery:** compare the draft with every applicable field of the completion report; fill gaps from real evidence, keep the scenario-to-evidence map, state limits, verify the real local/PR/CI/review/release state and the next decision. After an implementation handoff, make the [optional review-document offer](communication-standard.md#8-optional-engineering-review-document-after-implementation), separate from the report and gates.

Respect read-only scope. If evidence is missing, do only safe, authorized, proportionate checks or fixes and re-audit; never run commands with unauthorized side effects or edit files just to complete a report. A required check still failed, blocked, not run or unverified keeps G4 pending: report Partly done / Blocked with the gap and next action. Never claim a missing checkpoint happened, invent evidence, widen scope or retry without new evidence.

Small tasks need only a brief scope, evidence and status check. Keep the audit in working context: no files, skill, agent, printed checklist or approval ritual. Workers audit only their own handoff; the main agent audits the integrated result. The evidence and an accurate report, not a claim that an audit ran, show compliance.

## 6. Minimum completion report

Use the [completion report](communication-standard.md#7-suggested-completion-report-adapt-to-task-size) in the communication standard; it is the single home of the report fields. For substantial behavioral work the evidence is the scenario-to-evidence map (§3), with failed, blocked, not-run and uncovered material scenarios listed individually; never drop a required scenario to keep the report short. Never call a result **release-ready** while required checks, permissions or approvals are unknown or failed. The main agent owns this report even when subagents did the tasks.
