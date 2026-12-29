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
2. Check review currency and collect existing review feedback for each PR:
   - Fetch existing PR comments, reviews, and inline review threads (human reviewers, Bugbot, and CI review bots):
     ```bash
     gh pr view <number> --json comments,reviews
     gh api repos/{owner}/{repo}/pulls/<number>/comments
     ```
   - Check for a recorded `Reviewed commit: <sha>` marker. Any PR without an adversarial review, or whose current `headRefOid` differs from its last reviewed SHA, requires review.
   - Treat unresolved or partially-addressed existing comments/reviews as factual inputs for Step 2 and verify each empirically (no blind acceptance, no silent drops).
   - **Live telemetry feedback loop:** When a PR touches hot runtime paths (sync loops, ETS/caches, LiveView handlers/templates, SQLite queries, canisters, chain monitors), note any relevant findings from `scripts/live_audit` / `diode-drive-live-review` to cross-check against the diff.
3. Isolate multi-PR work:
   - Check `git status -sb` to confirm a clean working tree before switching branches.
   - For multiple PRs, use `git worktree` (preferred) or clean sequential branch checkouts so edits never bleed across PRs.

## Step 2: Run Fresh-Context Adversarial Reviews via Subagents

Spawn **one new fresh-context subagent per PR** (use a read-only/research subagent type when the harness supports it). For multiple independent PRs, launch them in parallel.

### Risk-Triggered Dual-Lens Review

For high-risk PRs — **>200 changed LOC** or touching **sync/state machines, ETS/caches, SQLite queries/migrations, LiveView/templates, or concurrency/pools** — spawn **2 parallel fresh-context subagents** on the PR:

- **Lens A — Correctness, Concurrency, Lifecycle & Security:** Focus on checklist items 1–6 (logic/edge cases, races/cleanup, authz/data integrity, contracts, error handling, test adequacy).
- **Lens B — Scale, Convergence, Query Plans & Runtime Performance:** Focus on checklist items 6–9 (caller amplification, non-terminating retries/dirty legacy state, `EXPLAIN QUERY PLAN`/indexes, resource fan-out, UI-thread blocking I/O, and production-cardinality tests).

Deduplicate overlapping findings before Step 3 validation.

### Subagent Brief

Provide only unbiased, factual context—**omit author explanations, rationalizations, or prior conclusions**:

- Repository path
- PR number, title, body, and linked issue (if any)
- Base ref and head ref / `headRefOid`
- Existing PR comments, reviews, and inline review threads (human reviewers, Bugbot, and CI review bots) — presented as factual input to verify, build on, and check for unresolved or partially-addressed issues (strip any author rationalizations or "won't fix" excuses)
- Explicit instruction to inspect the full diff **and** surrounding files, callers, callees, tests, and any project guidelines (`AGENTS.md`, `CLAUDE.md`, etc., if present)

### Adversarial Checklist

Instruct the subagent to actively try to break the change across:

1. **Logic & edge cases:** Off-by-one errors, nil/empty/boundary inputs, partial failures, idempotency, repeated events.
2. **Concurrency, state & lifecycle:** Races, TOCTOU, deadlocks, stale caches or non-unique keys, resource/timer/process leaks, missing cleanup paths.
3. **Security & data integrity:** Authn/authz bypasses, untrusted input handling, injection, leaked secrets, unsafe migrations, silent data loss or corruption.
4. **Contracts & regressions:** Broken callers, API/schema incompatibilities, false assumptions about callee behavior (read callee source directly rather than guessing).
5. **Error handling & failure modes:** Swallowed errors, unhandled exceptions or crashes, missing rollbacks or compensation on failure.
6. **Test adequacy:** Missing coverage on risky paths, tautological assertions, or over-mocked tests that bypass the changed behavior.
7. **Performance, complexity & caller amplification:** Whenever a PR changes the time or memory complexity of a function (e.g., O(1) -> O(N), full ETS/DB scan, map/list copy), **grep ALL callers across the repo** and inspect loops, `Enum.map`, LiveView `render`/`handle_info`, and hot GenServers. Check state and socket assign sizes at realistic production cardinality (e.g., 3,000 peers, 50,000 files, 40 zones).
8. **Retry, poll & sync convergence (non-termination) & dirty legacy state:** For every periodic, debounced, or event-driven worker path returning `:ok` (no-op), `false`, or `{:error, _}`, trace the next tick and prove that persisted state advances, bounded backoff/max-retry applies, or failure is terminal. Explicitly test split sources of truth (index/listing vs. payload/disk) and pre-existing dirty/legacy state (dual-case files on case-sensitive OS, malformed legacy rows).
9. **Query plans, resource fan-out & UI-thread blocking I/O:** Require `EXPLAIN QUERY PLAN` / covering index checks for new or modified SQL on growing tables (no full `SCAN` on `IN (SELECT ...)`, `JOIN`, or `WHERE` expressions). Flag unbounded per-item fan-out (`Task.start`, `Debouncer.immediate`, HTTP/RPC) into shared pools (Finch, DB, rate-limited RPCs). Trace helpers invoked from templates, `render`, `mount`, or event handlers for hidden synchronous DB, ETS-scan, disk, or network I/O.

### Required Output Format

Require each finding to include:

- **ID** (e.g., `F1`, `F2`)
- **Severity:** `Blocker` (wrong behavior, crash, data loss, security issue, broken build/test), `Major` (likely real-world bug, risky behavior without tests, contract violation), or `Minor` (small correctness/robustness gap or meaningful maintainability bug). Omit pure style nits unless they conceal a bug.
- **Location:** `path:line`
- **Failure scenario:** Concrete trigger and resulting impact
- **Evidence:** Observed code references (callers, callees, invariants)
- **Suggested verification:** How to reproduce or test the claim

**Mandatory Proof-of-Audit Evidence Ledger** (required in every review, **even when reporting zero findings**):

- **(a) Modified public functions whose cost or semantics changed:** list each function -> all callers grepped & max loop/hot-path nesting checked.
- **(b) Retry / poll / early-return branches:** list each `:ok` / `false` / `{:error, _}` branch -> exact convergence mechanism (state advance, bounded backoff/cap, or terminal state).
- **(c) New or modified SQL:** list each query -> index / `EXPLAIN QUERY PLAN` verified (or `N/A`).
- **(d) UI / template helpers touched:** list each helper reachable from templates/`render`/`mount`/`handle_event` -> verified zero synchronous DB/ETS-scan/disk/network I/O (or `N/A`).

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
   - **Production-cardinality & dirty-state tests:** For performance, fan-out, query-plan, and sync-loop fixes, write realistic scale or dirty-state fixtures (e.g., thousands of ETS rows, 40+ batched items, dual-case files on disk/DB, malformed legacy rows, stale listing vs. older decrypted payload) rather than 2-item happy-path mocks.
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

- **Post-merge live telemetry feedback loop:** When fixes target hot paths, sync loops, or UI stalls observed in production/local nodes, re-run `scripts/live_audit --target <prefix>` (per `diode-drive-live-review`) once deployed to verify the real-world red flags drop.
