---
name: adversarial-pr-review
description: >-
  Ensure PRs receive adversarial code reviews from fresh-context subagents,
  then empirically validate and fix all real findings. Use when the user asks
  to adversarially review one or all PRs, run fresh-context subagent PR
  reviews, red-team pull requests, or empirically resolve PR review findings.
---

# Adversarial PR Review

Ensure every target PR receives an independent, adversarial code review from a fresh-context subagent, then empirically validate and resolve every real finding before concluding.

**Goal-driven loop:** Discover target PR(s) -> Spawn fresh-context adversarial review subagent(s) -> Empirically validate every finding -> Fix confirmed issues with tests & local verification -> Re-review changed PRs with fresh subagents until clean.

## Principles

- **Fresh context is mandatory.** Never perform the adversarial review in the same conversation context that authored, edited, or discussed the PR. Always spawn a new subagent with no prior author context or rationalizations.
- **Adversarial, correctness-first mindset.** Actively try to break the change—bugs, races, security holes, data loss, broken contracts, and missing tests—rather than rubber-stamping or bikeshedding style.
- **Empirical validation before action.** Never blindly apply or blindly dismiss a finding. Verify every claim against actual source code, callers/callees, invariants, and runnable tests or reproductions.
- **No silent drops.** Every finding ends with an explicit disposition: `fixed`, `false positive` (with concrete evidence), or `needs decision`.

## Prerequisites

- `git` repository with a reachable base branch (e.g., `origin/main` or `origin/master`).
- Authenticated GitHub CLI (`gh`) when operating on GitHub PRs. If `gh` is unavailable or no PR exists, fall back to local branch diffs.

## Step 1: Discover Target PRs and Review State

1. Identify target scope:
   - **Current branch PR:**
     ```bash
     gh pr view --json number,title,url,headRefName,headRefOid,baseRefName,state
     ```
   - **All open PRs:**
     ```bash
     gh pr list --state open --json number,title,url,headRefName,headRefOid,baseRefName,isDraft
     ```
   - **Local branch fallback (no PR):** Diff `origin/<base>...HEAD` and include uncommitted changes (`git diff HEAD`) if present.
2. Check review currency for each PR:
   - Inspect existing PR comments/reviews for a recorded `Reviewed commit: <sha>` marker.
   - Any PR without an adversarial review, or whose current `headRefOid` differs from its last reviewed SHA, requires review.
3. Isolate multi-PR work:
   - Check `git status -sb` to confirm a clean working tree before switching branches.
   - For multiple PRs, use `git worktree` (preferred) or clean sequential branch checkouts so edits never bleed across PRs.

## Step 2: Run Fresh-Context Adversarial Reviews via Subagents

Spawn **one new fresh-context subagent per PR** (use a read-only/research subagent type when the harness supports it). For multiple independent PRs, launch them in parallel.

### Subagent Brief

Provide only unbiased, factual context—**omit author explanations, rationalizations, or prior conclusions**:

- Repository path
- PR number, title, body, and linked issue (if any)
- Base ref and head ref / `headRefOid`
- Explicit instruction to inspect the full diff **and** surrounding files, callers, callees, tests, and any project guidelines (`AGENTS.md`, `CLAUDE.md`, etc., if present)

### Adversarial Checklist

Instruct the subagent to actively try to break the change across:

1. **Logic & edge cases:** Off-by-one errors, nil/empty/boundary inputs, partial failures, idempotency, repeated events.
2. **Concurrency, state & lifecycle:** Races, TOCTOU, deadlocks, stale caches or non-unique keys, resource/timer/process leaks, missing cleanup paths.
3. **Security & data integrity:** Authn/authz bypasses, untrusted input handling, injection, leaked secrets, unsafe migrations, silent data loss or corruption.
4. **Contracts & regressions:** Broken callers, API/schema incompatibilities, false assumptions about callee behavior (read callee source directly rather than guessing).
5. **Error handling & failure modes:** Swallowed errors, unhandled exceptions or crashes, missing rollbacks or compensation on failure.
6. **Test adequacy:** Missing coverage on risky paths, tautological assertions, or over-mocked tests that bypass the changed behavior.

### Required Output Format

Require each finding to include:

- **ID** (e.g., `F1`, `F2`)
- **Severity:** `Blocker` (wrong behavior, crash, data loss, security issue, broken build/test), `Major` (likely real-world bug, risky behavior without tests, contract violation), or `Minor` (small correctness/robustness gap or meaningful maintainability bug). Omit pure style nits unless they conceal a bug.
- **Location:** `path:line`
- **Failure scenario:** Concrete trigger and resulting impact
- **Evidence:** Observed code references (callers, callees, invariants)
- **Suggested verification:** How to reproduce or test the claim

If no findings are identified, require the subagent to list the high-risk paths and invariants it audited.

## Step 3: Empirically Validate Every Finding

Evaluate every finding returned by the subagent before changing code:

1. Open and read the referenced file, surrounding code, callers, callees, types/schemas, and tests.
2. Prove or disprove the claim empirically: trace real invariants and execution paths, and whenever feasible write or run a minimal reproduction, test, or command to observe the behavior directly.
3. Classify strictly as:
   - **Confirmed:** Reproducible via test/command or proven by concrete code, type, or contract evidence.
   - **False positive:** Disproven by an invariant, caller contract, type/framework guarantee, or passing test. Record exact `file:line` or command evidence.
   - **Needs decision:** Real issue whose fix depends on an unspecified product, API, or architectural trade-off. Do not guess—escalate to the user.

## Step 4: Address Confirmed Findings and Verify Locally

1. Work on the PR's branch (or its dedicated worktree). Never commit directly to `main` or `master`.
2. Fix each confirmed finding at its root cause without unrelated refactors or scope creep.
3. Add or update regression tests for every confirmed `Blocker` and `Major` finding (and any behavioral `Minor` bug). Confirm the test catches the bug (fails without the fix when practical) and passes with the fix.
4. Run the repository's relevant tests, compiler/typechecker, and linter/formatter locally until passing. Do not commit or push untested edits.
5. Commit with a clear summary of the addressed findings. When operating on remote PRs, push to the PR branch unless the user asked for local-only changes (avoid force-pushing unless explicitly requested).

## Step 5: Fresh-Context Re-Review and Stopping Rules

1. After pushing or committing fixes for a PR, spawn a **new** fresh-context subagent to adversarially review the updated `HEAD_SHA`.
   - Pass the diff since the previously reviewed SHA plus the prior findings list so it verifies each fix empirically and hunts for regressions introduced by the fixes.
   - Repeat Steps 3–4 for any new confirmed findings.
2. **Exit conditions:**
   - **Clean:** The latest fresh-context review reports zero confirmed `Blocker` or `Major` findings, all prior confirmed `Minor` findings are resolved, and local verification passes.
   - **Max rounds:** Run at most **2 fix-and-re-review rounds** per PR (3 total review passes). If confirmed `Blocker` or `Major` findings remain afterward, stop and escalate with full context.
   - **Immediate stop & escalate:** Merge conflicts, auth/permission errors, or any `Needs decision` item requiring user input.

## Step 6: Final Report and PR Audit Trail

Provide a concise report per PR:

- **PR:** `#<number>` / URL, branch, initial SHA -> final SHA, rounds run, final status (`clean` | `blocked` | `needs decision`)
- **Findings disposition table:**

  | # | Severity | Finding (`file:line`) | Empirical Verdict | Action / Evidence |
  |---|----------|-----------------------|-------------------|-------------------|
  | F1 | Major | ... | confirmed | fixed in `<sha>`, test `<path>` |
  | F2 | Minor | ... | false positive | guarded by `<file:line>` |

Include `Reviewed commit: <sha>` in the summary so future runs can track review currency. For GitHub PRs, offer to post (or post when explicitly requested) the summary and disposition table as a PR comment via `gh pr comment --body-file -`.
