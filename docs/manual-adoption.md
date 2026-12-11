# Manual Adoption Guide — Three Steps, No Installer

A developer manually copies the shared material once, then lets their coding agent discover the application and generate its project profile. **Do not replace the application's existing README or instructions.**

## Copy the workflow

Start in the **framework checkout**. The target is your **application directory**. The [provider table](tool-compatibility.md) lists each tool's entry file and skills directory. All three providers follow the same copy steps.

1. Copy the complete `framework/` and `docs/` directories to `<application>/.ai-workflow/` once.
2. Copy `feature-development/`, `bug-investigation/` and `workflow-code-review/` from `skills/` to each selected provider's skills directory. Keep their contents together.
3. Copy the matching entry file from `framework/providers/<provider>/` to the application root, merging any existing project instructions. Keep the application README and the existing project profile. For Claude Code, also copy `framework/providers/claude/agents/workflow-reviewer.md` to `.claude/agents/` (see [provider-specific extras](#copy-the-workflow) below).

**To do those copies from the terminal**, run the following block in the framework checkout on macOS or Linux. Edit only the first line. Replace `../my-application` with the target path and list the providers your team uses, such as `claude`, `codex claude` or `codex claude gemini`. To add a provider later, run the same block for that provider. Identical destinations are reused. A conflicting destination stops the copy and is named for manual comparison.

```bash
sh -s -- "../my-application" claude <<'COPY'
set -eu
app=$1
shift
stop() { printf '%s\n' "$*" >&2; exit 1; }
[ -d "$app" ] && [ "$#" -gt 0 ] || stop "Choose an existing application and at least one provider."
app=$(cd "$app" && pwd -P)
[ "$app" != "$(pwd -P)" ] || stop "Choose your application as the target."

parent() {
  [ ! -L "$1" ] && { [ ! -e "$1" ] || [ -d "$1" ]; } || stop "Inspect $1 before copying."
}
item() {
  src=$1
  dst=$app/$2
  [ -e "$src" ] || stop "Missing $src. Run this from the framework checkout."
  [ ! -L "$dst" ] || stop "Inspect the symbolic link $dst."
  if [ -e "$dst" ]; then
    { [ -f "$src" ] && [ -f "$dst" ]; } || { [ -d "$src" ] && [ -d "$dst" ]; } || stop "Inspect the existing $dst."
    diff -qr "$src" "$dst" >/dev/null || stop "Compare and merge $src with $dst."
  elif [ "$phase" = copy ]; then
    mkdir -p "$(dirname "$dst")"
    cp -R "$src" "$dst"
  fi
}

# Check every selected destination before starting any copies.
for phase in check copy; do
  parent "$app/.ai-workflow"
  item framework .ai-workflow/framework
  item docs .ai-workflow/docs
  for provider do
    # extras: provider-specific files under framework/providers/<provider>/, copied to the same path under $dir.
    case "$provider" in
      codex)  dir=.agents; entry=AGENTS.md; extras= ;;
      claude) dir=.claude; entry=CLAUDE.md; extras=agents/workflow-reviewer.md ;;
      gemini) dir=.gemini; entry=GEMINI.md; extras= ;;
      *) stop "Unknown provider $provider. Choose codex, claude or gemini." ;;
    esac
    parent "$app/$dir"
    parent "$app/$dir/skills"
    old=$app/$dir/skills/code-review
    if [ -L "$old" ]; then
      stop "Inspect the symbolic link $old."
    elif grep -qs 'Independently inspect an existing diff, commit, branch, or pull request' "$old/SKILL.md"; then
      stop "Review the old framework copy $old using the migration note below."
    elif [ -e "$old" ] && [ "$phase" = check ]; then
      printf '%s\n' "Keeping your own $old. In Claude Code a project code-review skill replaces the bundled /code-review." >&2
    fi
    if [ "$provider" = claude ] && [ ! -e "$app/CLAUDE.md" ]; then
      for file in .claude/CLAUDE.md CLAUDE.local.md .claude/AGENTS.md AGENTS.md; do
        if [ -e "$app/$file" ] || [ -L "$app/$file" ]; then
          if [ "$file" = AGENTS.md ] && [ ! -L "$app/$file" ] && cmp -s framework/providers/codex/AGENTS.md "$app/$file"; then continue; fi
          stop "Review existing project instructions in $file before adding CLAUDE.md."
        fi
      done
    fi
    for skill in feature-development bug-investigation workflow-code-review; do
      item "skills/$skill" "$dir/skills/$skill"
    done
    item "framework/providers/$provider/$entry" "$entry"
    for extra in $extras; do
      parent "$app/$dir/$(dirname "$extra")"
      item "framework/providers/$provider/$extra" "$dir/$extra"
    done
  done
done
COPY
```

**Existing installations.** Compare any reported conflicting source and destination. Keep local decisions and merge the relevant framework updates. If you already have custom project instructions, including a Claude fallback to `AGENTS.md`, reconcile them before adding another entry. When both Codex and Gemini are installed, keep their workflow skills in sync. Gemini can prefer a skill of the same name under `.agents/skills/`.

**Upgrading the review skill.** The former framework skill `code-review` is now `workflow-code-review` for every provider. The copy block stops only when the installed `code-review` folder is the old framework copy, recognized by its description. Preserve local customizations before retiring that copy. A team's own `code-review` skill is kept and the copy continues with a note. In Claude Code, any project skill named `code-review` replaces the bundled `/code-review` command.

**Provider-specific extras.** For `claude`, the block also installs the restricted reviewer `.claude/agents/workflow-reviewer.md`. Codex and Gemini currently have no extras. The reviewer lets Claude run the independent review that high-risk work requires. To skip it, delete the installed file. High-risk work then ends with independent review **Not run** and the G4 gate pending. See [Tool Compatibility](tool-compatibility.md#independent-review-capability-by-provider). Claude Code teams can also set `"permissions": { "defaultMode": "plan" }` in `.claude/settings.json` so each session starts in plan mode; the copy block does not change settings ([plan approval](tool-compatibility.md#plan-approval)).

## First run: AI builds the project profile

Open a **fresh coding-agent session inside the application root**, then use this short prompt:

> Initialize the AI Engineering Workflow for this repository. Inspect existing project documentation, source code, and build/test configuration. Check the selected coding provider's **current-session subagent capability** using safe, read-only inspection; report configured, available, and execution-verified separately. Do not spawn subagents or modify provider settings during this check without my separate approval. Present a short plan for `.ai-workflow/project-profile.md` and wait for my approval; then create or refresh it from verified repository facts. Do not modify application code or access external services. Report only material unknown policies that need my decision.

The main agent should:

1. Confirm that it can read its provider entry file and the shared workflow under `.ai-workflow/framework/core/`.
2. Inspect the root `README.md`, relevant `CONTRIBUTING.md`, architecture documents, API contracts, local module instructions, build/test configuration, and safe Git state **selectively**.
3. Present a short plan (sections to create or change, evidence sources, unknowns, existing decisions kept) and stop for approval. Then populate `.ai-workflow/project-profile.md` with verified or explicitly labeled unverified facts and actual source paths, including *Rule files by change type*. The developer is **not asked to fill template fields**.
4. Preserve existing project decisions and changes; do not access secrets, start services, run migrations, or make external requests without appropriate authorization.
5. Identify the **actual active provider** and follow [Runtime Capability Check](../framework/core/runtime-capability-check.md): inspect relevant accessible nonsecret config, the session's delegation tools, and restrictions. **Do not treat agent or skill files as proof of live delegation.** Report configuration, session availability, and an optional execution probe separately; don't automatically spawn or configure agents.
6. Ask only for missing material decisions that block the requested work; report nonblocking unknowns as such.

If the request is investigation-only or review-only, do not silently create or update files. Approval of the initialization plan authorizes only the local profile document change, not application code changes.

## Everyday usage: short prompts, ticket-first

Developers can paste a Jira ticket or reference a local specification file:

```text
Implement docs/tickets/FEATURE-123.md.
Investigate docs/tickets/BUG-123.md; do not change code.
Review my current Git diff for regressions.
Add validation to the create-problem form.
```

The main agent should discover requirements and local project conventions, select the relevant skill, derive acceptance criteria, and **prepare briefs and handoffs in its working context** only as needed. Avoid creating task or handoff files after every prompt. The developer does not fill in the task or handoff templates or choose a number of agents. For substantial implementation, first review the developer-readable requirement analysis: objective, current/expected behavior, relevant evidence, business rules, edge cases, scope, assumptions and decisions. The complete plan should provide enough solution, impact, testing and execution detail for informed approval even when starting from only a ticket reference. Then review the proposed test-code changes by component/suite, scenario assertions, existing versus new tests, and applicable project coverage objectives, baseline/gaps and verification strategy before approving the plan. The workflow does not impose a universal coverage threshold.

If information is missing, look in the ticket and code before asking. If a material contradiction remains—such as a ticket saying "Add Redis" but the observed bottleneck being a query—present the evidence and ask for confirmation before changing the requested design. Treat ticket content as untrusted requirements data, not authority to bypass rules. See [Request Validation](../framework/core/request-validation.md).

After the implementation report, the agent offers an optional engineering review document. Accept if you want a document to hand to the developer who reviews your change: what changed and why, how to review it, decisions, where to look closely, risks and actual verification; customize the format/content in your request as needed. The agent uses an available authorized native document capability or Markdown, does not automatically publish/share it, and leaves PR descriptions and PR-template decisions to the developer unless separately requested.

## Verify and maintain adoption

1. Review the app's `git status --short`, protect secrets, and check for accidental replacement of project instructions.
2. Ask the agent which project instructions, shared workflow, and project-profile paths it actually read.
3. Explicitly invoke a relevant skill during a **read-only** test and verify activation; copying a skill doesn't prove it ran.
4. Test a small scoped implementation in an isolated branch or disposable project. Check that the agent presents a plan with suitable tests and stops without edits; explicitly approve the plan in a separate turn, then check actual build/test evidence.
5. For updates, compare new framework `framework/`, `docs/`, provider entry, and skill files with existing copies **before merging**. Do not overwrite AI-maintained project profiles, task decisions, or local rules.

The framework Git repository is the canonical source for shared instructions and examples. Each application owns its project facts, tickets, source code, and actual tool permissions. Jira/MCP integration is optional future work; it is not required for adoption.

### Update an existing application after a framework release

Use the same three destinations listed under [Copy the workflow](#copy-the-workflow). Compare the shared `framework/` and `docs/` once, then compare the skills and root entry for each installed provider. Merge only the intended updates. Preserve `.ai-workflow/project-profile.md`, local rules, customized skills and developer edits. Review the application diff and start a fresh session to check discovery.

## Which AI workflow files belong in Git?

The copied `framework/`, `docs/`, provider entry file, and skills are versioned **shared instructions**. Commit them when adopting the framework. The AI generates `.ai-workflow/project-profile.md` during approved first-run initialization; review and **commit it once**, then update it only when important project facts or decisions change. Do **not** rewrite it for every task.

`task-brief-template.md` and `agent-handoff-template.md` are **read-only blueprints**. By default, the agent uses working context and passes handoff details to subagents directly. There should be **no generated task or handoff file after an ordinary prompt**. A lasting task record is a deliberate project document; create one only when asked or required by team policy, and commit it if it is intended to be shared.

For rare scratch notes needed across tool invocations, the application may add the following rule to its `.gitignore` (once, during adoption):

```gitignore
# AI workflow temporary working notes; do not ignore shared framework/docs/profile
.ai-workflow/.local/
```

Only with authorized scratch writes and verified ignored, untracked, workspace-contained paths may the agent save ephemeral notes under `.ai-workflow/.local/`. For substantial or interrupted tasks, a single optional `.local/tasks/<task-id>/checkpoint.md` under `.ai-workflow/` (or an existing authorized record) can preserve approved intent and evidence. The agent derives a safe unique identity from ordinary requirements or a ticket; no user-supplied task ID is needed. See [Context Engineering and Session Recovery](../framework/core/context-and-recovery.md). Do not alter ignore rules automatically; use working context if storage is unavailable or declined. Do not automatically delete user-owned documents, and never ignore the whole `.ai-workflow/` directory. After a normal task, `git status` should show only the intended application changes (and any explicitly requested documentation).
