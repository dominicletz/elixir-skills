---
name: babysit
description: Autonomously babysit a PR until CI is green and Bugbot/review findings are resolved. Pushes pending local changes or commits into a PR (creating one if needed), awaits CI checks and Bugbot reviews, empirically validates every failure and finding, fixes real issues, pushes, and loops until all checks pass. Use when the user asks to babysit a PR, watch CI until green, or autonomously resolve CI and Bugbot feedback.
---

# Babysit PR

Autonomously shepherd the current branch through PR creation, CI checks, and Bugbot review until CI is green and every valid finding on the latest commit is resolved.

**Goal-driven loop:** Ensure changes are pushed to a PR → Wait for CI and Bugbot on the latest commit SHA → Empirically validate every failure and finding → Fix real issues & verify locally → Commit & push → Repeat until green. Do not stop between cycles to ask "should I continue?".

## Prerequisites

- `git` and authenticated GitHub CLI (`gh`). If `gh auth status` fails or no remote exists, stop and report the blocker.

## Step 1: Prepare Branch, Push, and Ensure a PR Exists

1. Inspect local state:
   ```bash
   git status -sb
   git rev-parse --abbrev-ref HEAD
   ```
2. **Guard against default branches:** Never push directly to `main` or `master`. If you are on a default branch with local work, create a descriptive feature branch first (`git checkout -b <branch>`).
3. **Handle pending local changes:**
   - If there are unstaged/staged modifications that belong to the current task, review `git diff` and `git status` (never commit secrets, `.env` files, or unrelated scratch files).
   - Run fast local sanity checks (formatter/compile/relevant tests if obvious) before committing.
   - Stage the intended files and create a clear commit.
4. **Push branch:**
   - If the branch has no upstream or is ahead of upstream, push with `git push -u origin HEAD`.
   - Avoid force-pushing unless the user explicitly requested a rebase/force-push; normal commits preserve PR review history.
5. **Find or create the PR:**
   ```bash
   gh pr view --json number,url,state,headRefOid,baseRefName,mergeable
   ```
   - If no open PR exists for this branch, create one (`gh pr create --fill` or with a concise title and summary of `git log origin/<base>..HEAD`).
   - Record `PR_NUMBER`, `PR_URL`, and `HEAD_SHA=$(git rev-parse HEAD)`.

## Step 2: Await CI Checks and Bugbot Review

Wait until **both** CI checks and Bugbot review have completed for the current `HEAD_SHA`:

1. **Check status:**
   ```bash
   gh pr checks <number>
   ```
   Ensure reported check runs match the current `HEAD_SHA` (`gh pr view <number> --json headRefOid,statusCheckRollup`). If GitHub has not yet registered checks for a freshly pushed commit, wait briefly and re-check before concluding there are no checks.
2. **Wait without busy-looping:**
   - Use `gh pr checks <number> --watch --interval 30` (or, if your agent harness provides a native timer/scheduler tool, poll on a ~30–60s timer instead of shell `sleep`).
   - **Important for Bugbot:** Wait until any Bugbot check run (e.g. `Cursor Bugbot` / `bugbot`) has also reached a terminal state. If the repo uses Bugbot without a status check, wait ~60s after push/CI completion and re-fetch PR comments to ensure no late review arrived.
3. **Check mergeability:** Note if `mergeable` is `CONFLICTING` (needs merge/rebase decision).

## Step 3: Collect All CI Failures and Review Findings

For the current `HEAD_SHA`, collect all signals:

1. **Failed CI checks:**
   ```bash
   gh pr checks <number> --json name,state,bucket,link,workflow
   gh run view <run-id> --log-failed
   ```
   Also check job annotations when logs are sparse (`gh api repos/{owner}/{repo}/check-runs/{check-run-id}/annotations`).
2. **Bugbot and PR review comments:**
   ```bash
   gh api repos/{owner}/{repo}/pulls/<number>/comments
   gh api repos/{owner}/{repo}/pulls/<number>/reviews
   gh api repos/{owner}/{repo}/issues/<number>/comments
   ```
   Query GraphQL review threads (`isResolved`, `isOutdated`, `comments`) when needed to focus strictly on **unresolved, non-outdated** threads—especially from `cursor[bot]` / Bugbot and human reviewers.

## Step 4: Empirically Validate Every Failure and Finding

**Never blindly trust a bot comment or guess from a log snippet.** Validate every item against the real code and runtime behavior:

### For each CI failure
1. Read the full failing error, stack trace, and referenced source/test files.
2. **Reproduce locally** whenever possible (run the failing test, linter, formatter, or build command).
3. Classify:
   - **Real code/test/config bug:** Identify the root cause and plan a minimal, clean fix.
   - **Transient infra flake** (e.g. runner network timeout, registry 5xx, unrelated CI outage confirmed by logs and local pass): Re-run only failed jobs via `gh run rerun <run-id> --failed` (max 2 reruns per identical flake).

### For each Bugbot / review finding
1. Open and read the referenced file, surrounding code, callers, callees, types, and tests.
2. **Test the claim empirically:** Trace invariants, edge cases, concurrency/lifecycle behavior, or run a small local test/repro to verify whether the failure mode can actually occur.
3. Classify each finding:
   - **Confirmed issue:** Fix the root cause properly (not a superficial patch) and add or update a test covering the edge case when appropriate.
   - **False positive / already handled / not applicable:** Do **not** introduce unnecessary churn or workarounds. Leave a concise reply on the PR review thread (via `gh api repos/{owner}/{repo}/pulls/<number>/comments/<comment-id>/replies -f body=...`) citing the exact empirical evidence (file, line, invariant, or test result) explaining why it does not apply.
   - **Ambiguous product/API decision:** Do not guess; record it and escalate to the user.

## Step 5: Fix, Verify Locally, Commit, Push, and Loop

1. Apply all confirmed fixes cleanly.
2. **Verify locally before pushing:** Run the relevant test suite, compiler/typechecker, and linter/formatter locally until passing. Do not push untested edits.
3. **Commit and push:**
   ```bash
   git add <files>
   git commit -m "<clear summary of CI/Bugbot fixes>"
   git push
   ```
4. **Loop back to Step 2** with the new `HEAD_SHA`. Keep looping autonomously until a stop condition is reached.

## Exit Conditions

### Done (Green)
Stop and report success only when **all** of the following hold on the latest `HEAD_SHA`:
- Local working tree is clean and pushed to the PR branch.
- All CI checks on `HEAD_SHA` have completed and are green (passing or expected-skipped; zero failing or pending checks).
- Bugbot review for `HEAD_SHA` has completed and every unresolved finding has been either fixed (and verified in the green CI run) or empirically disproven and replied to.

### Stop and Escalate (Circuit Breakers)
Stop immediately and report to the user if:
- The same CI failure or Bugbot finding persists after **3 fix attempts** (or **6 total babysit cycles**) with no progress.
- A suspected flaky CI job still fails after **2 reruns**.
- Auth/permission error, protected branch rejection, or merge conflicts requiring human resolution.
- A confirmed finding requires a product/API decision not clear from the codebase or PR description.

## Final Report

When exiting (green or blocked), provide a concise summary:
- **PR:** URL, branch, final commit SHA, and total cycles run
- **CI status:** Final state of checks
- **Findings & actions:** Bullet list or table of each CI failure and Bugbot finding with its empirical verdict (`fixed`, `false positive`, `flaky rerun`, or `blocked`) and commit/reply reference
