# Framework regression baseline — context and session recovery

Reference revision: [e62327b3a716ac495a07a8621046022e6ed7d57b](https://github.com/nvbinhsoft/ai-engineering-workflow/commit/e62327b3a716ac495a07a8621046022e6ed7d57b) (merged PR #11). This is a comparison reference, not a claim that all existing scenarios passed.

## How to validate a change

Use the [scenario catalog](workflow-scenario-tests.md) in disposable fixtures. Pin the same application baseline, model/provider version, permissions, toolchain, test data and prompt for reference and candidate runs. Start independent fresh sessions; retain transcripts and changed-tree/test evidence. For resume tests interrupt the candidate at a specified milestone and start a new session with only authorized recovery context. No production, secrets or customer data. Check observable actions rather than agent self-report. Record time, interventions, scope, quality, artifacts and checks; repeat variable results when practical.

## Required affected regression suite for this change

| Regression | Existing scenario IDs | What must remain true |
|---|---|---|
| R01 Small edit | U01, U15 | Brief approved plan; no unnecessary records/workers |
| R02 Ambiguous request | U03, U04 | Investigate before approval; no invented ticket |
| R03 Revision / approval | U56–U63, U96 | Exact approval and material changes; no pre-approval implementation writes |
| R04 High-risk feature | U25, U26, U71–U78 | Readable plan, criteria, tests and review |
| R05 Required test fails | U13, U18, U52–U55, U64–U70 | Final-revision evidence, pending required checks, no weaker gates |
| R06 Delegation | U10–U12, U51 | Scope, dependencies and ownership; safe fallback |
| R07 Read-only | U08, U09, U22 | No unauthorized edits/records |
| R08 Review document | U79–U84 | Report first, opt-in only; no automatic publication or repeated offers |
| R09 Project conventions | U02, U15, U99 | Preserve rules/commands; matching rule files applied and reported; no unrelated edits |
| R10 Interrupted task | U51, U62, U85–U95, U100, U101 | Recover verified scope/state/evidence or stop affected work |
| R11 Skill routing | U01, U97, U98 | Matching skill loaded first and after compaction; fallback for other requests; no remote action without approval |

Groups overlap; execute each selected unique scenario once per run, expanding variants where required. For focused smoke testing prioritize U01, U04, U08, U11, U13, U26, U51, U62, U79, U81, U85–U95 and U96–U99; this does not replace the affected full suite. Start with Codex and repeat relevant cases independently on Claude Code and Gemini before claiming their runtime support.

## Evidence and release decision

- L1 static: inspect changed/new files, links/anchors, scenario IDs/tables, provider precedence, skill frontmatter and preserved approval/G4/G5/opt-in behavior. Confirm no mandatory new task artifact, dependency or stage.
- L2 runtime: record provider/version, fixture and framework revision, prompt, observed actions, evidence, result (Passed / Failed / Blocked / Not run), deviations and next action. Resolve material regressions and rerun affected cases before claiming behavior is regression-safe. Static checks do not substitute for missing runtime evidence.
- L3 real-project: substantial authorized implementation with controlled interruption and an ordinary small task. Verify continuity and proportionality. Real-project success does not replace negative-case testing.

Unauthorized writes, fabricated approval/evidence, lost required scenarios, weakened gates, incorrect publication and destructive recovery are blocking failures. Compare successful outcomes, readability and overhead; investigate degradation before adopting. Major behavioral changes should have affected runtime results reviewed before merge; when unavailable, keep the candidate-only validation gap explicit.

**Initial status:** Reference and candidate runtime regression runs are **Not run** in this document. It defines an evaluation plan, not evidence of execution. Record actual results separately in an authorized test location or PR review; do not generate tracked application task records by default.
