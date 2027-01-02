---
name: reviewers
description: "Multi-agent code review with dynamic personas and confidence-scored findings. Spawns 2-4 reviewers tailored to the diff, then a verifier that runs unsettled checks in an isolated environment, and a defender/consolidator (Fable) that verifies each finding against source and explains every adoption and rejection decision."
argument-hint: "[path or file filter]"
user-invocable: true
allowed-tools: "Agent Bash Read Glob Grep"
---

# Multi-Agent Review

Perform a thorough multi-agent code review on the current branch using
dynamic personas tailored to the actual diff content.

## Dynamic Context

Base branch:

```!
git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@' || echo "main"
```

Changed files:

```!
git diff $(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@' || echo main)...HEAD --name-only 2>/dev/null || echo "(no changes)"
```

Recent commits:

```!
git log $(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@' || echo main)...HEAD --oneline 2>/dev/null || echo "(no commits)"
```

Diff stat (for focus analysis):

```!
git diff $(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@' || echo main)...HEAD --stat 2>/dev/null || echo "(no changes)"
```

Diff preview for focus analysis (first 200 lines):

```!
git diff $(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@' || echo main)...HEAD -- "$ARGUMENTS" 2>/dev/null | head -200 || echo "(no diff)"
```

## Instructions

Follow these steps exactly. Emit the step header before each step so the user
can track progress.

### Model assignment

Use model aliases (not dated IDs) so each step automatically tracks the
latest model in its tier:

| Step | Agent(s)       | Model    | Why                                                        |
|------|----------------|----------|------------------------------------------------------------|
| 1    | focus-analyzer | `opus`   | Personas and scenarios decide what the whole review can find |
| 2    | reviewers ×N   | `opus`   | Strongest code-review precision and recall for the finding stage |
| 3    | verifier       | `opus`   | Must keep the environment isolated and tell a real reproduction from a setup failure |
| 4    | consolidator   | `fable`  | Verification/defense is the quality gate — use the most capable model |

---

### Step 1: Focus Analysis

Emit: `### Step 1/4 — Focus Analysis`

Read `agents/focus-analyzer.md` and `examples/output-format.md` before
launching this agent.

Launch **1 agent** (model: opus) with:
- The prompt from `agents/focus-analyzer.md`
- The diff stat output shown above
- The recent commits shown above
- The diff preview shown above (first 200 lines — for scope analysis only)

Wait for the result. Then display the personas as the table shown in
`examples/output-format.md`, keeping the stance, fear, and scenario. The table,
rationale, and any coverage warning must be shown to the user BEFORE proceeding to Step 2.

If the agent fails or returns no personas, abort and output:
```
Step 1 failed — could not determine review focus. Re-run the review.
```

---

### Step 2: Parallel Review

Emit: `### Step 2/4 — Parallel Review`

Read `agents/reviewer.md`, `rules/checklist.md`, and `examples/output-format.md`
before launching reviewers.

Determine N = the number of personas from Step 1 (minimum 2, maximum 4).

Launch **N pr-reviewer agents in a single message** (parallel execution,
model: opus).

Each reviewer receives:
- The base prompt from `agents/reviewer.md`
- Their specific persona definition (injected into the `[PERSONA INJECTED BY ORCHESTRATOR]` placeholder)
- The cross-cutting checklist from `rules/checklist.md`
- The output format reference from `examples/output-format.md`
- The **full diff** (run fresh — do NOT reuse the truncated preview):
  `git diff BASE...HEAD -- "$ARGUMENTS"`
  where BASE is the detected base branch from Dynamic Context above

Reviewers work independently and do not see each other's results.

After all reviewers complete, display the Individual Verdicts table:

```
#### Individual Verdicts

| Reviewer   | Verdict | Findings | Top Concern |
|------------|---------|----------|-------------|
| R1 [Name]  | ...     | N        | ...         |
| R2 [Name]  | ...     | N        | ...         |
...
```

Do not show full findings here — only the summary. Full findings appear in
Step 4 after defense verification.

**Partial failure handling**: If a reviewer fails or returns malformed output,
mark them as FAILED in the table and add a degraded coverage warning blockquote.
Minimum 2 successful reviewers required to proceed. If fewer than 2 succeed:

```
## Multi-Agent Review

ABORT — Only N/N reviewers succeeded (minimum 2 required). Re-run the review.
```

---

### Step 3: Verification

Emit: `### Step 3/4 — Verification`

Collect the findings that have a **Check**. Skip this step, and say why in one
line, if:
- No finding has a Check
- The change comes from a fork or from an author who is not a collaborator on
  the repository, or you cannot tell. Running it would execute untrusted code
  on this machine. Run it only if the user has explicitly agreed.

Otherwise, read `agents/verifier.md` and launch **1 general-purpose agent**
(model: opus) with:
- The prompt from `agents/verifier.md`
- The collected findings with their Checks, labeled by reviewer (e.g. R1#2)
- The full SHA of the reviewed commit and the original repository path

Use one verifier, not one per finding: parallel runs would compete for ports
and repeat the same setup.

Display the results as the table shown in `examples/output-format.md`. If
cleanup is incomplete, tell the user what remains. If the verifier fails,
check for a leftover worktree or containers, tell the user, and continue to
Step 4 with those findings marked as not run.

---

### Step 4: Defense & Consolidation

Emit: `### Step 4/4 — Consolidated Review`

Read `agents/consolidator.md` and `examples/output-format.md` before launching.

Launch **1 general-purpose agent** (model: fable) with:
- The prompt from `agents/consolidator.md`
- The output format from `examples/output-format.md`
- All reviewer results from Step 2
- The verifier's full results from Step 3, or the reason it was skipped
- The changed files list from Dynamic Context above
- The detected base branch (so it can run `git diff` if needed for verification)

The consolidator will:
1. Verify each finding against source and the verifier's evidence (defense step)
2. Merge and deduplicate findings
3. Assign confidence scores based on what it confirmed
4. Output findings with Source + Defense notes
5. Include a `<details>` block with Adopted/Rejected reasoning

Display the consolidator's full output directly to the user. This is the final
review.
