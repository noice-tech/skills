---
name: merge
description: Carry out the intention to merge the current branch's pull request — wait for checks if present, run local gates such as signoff, fix genuine failures, rerun flakes, resolve conflicts, then merge once it is green. Explicit user invocation only.
disable-model-invocation: true
license: MIT
---

# Merge

Invoking this skill is the user's intention to merge: see the pull request through to merged, not merge blindly right now. Use Git and GitHub CLI. If the user names a PR, use it; otherwise use the open PR for the current branch.

Long waits are expected. Run watches in the background when the agent supports it, and keep the user posted on state changes rather than every poll.

## Preconditions

Stop and report, without merging, when:

- There is no open PR, or it is a draft.
- The worktree has uncommitted changes, or local commits that are not on the PR head. Never discard, stash, or push work the user has not asked to ship.
- Review blocks the merge: changes requested, required approval missing, or unresolved required conversations. Do not dismiss reviews or approve your own PR.

## Loop

Start again from the top after every push, rerun, or other state change.

1. Read the PR state: `gh pr view --json number,url,state,isDraft,headRefOid,baseRefName,mergeable,mergeStateStatus,reviewDecision,statusCheckRollup`.
2. **Conflicts.** Update the branch from its base the way the repository already does (merge or rebase; check recent history and contributor docs). Resolve conflicts only when the intended result is clear from both sides; otherwise stop and ask. Run relevant local checks, push, and restart. Never force-push over commits you did not create.
3. **Wait for checks.** A check is any entry in `statusCheckRollup`: a CI job or a commit status. If the PR reports no checks and the repository has no workflows that should run, there is nothing to wait for: continue. Otherwise wait with `gh pr checks --watch --interval 30` until no check is pending except local gates (step 4), which never finish on their own; when only those remain, stop watching and handle them.
4. **Local gates.** Some checks are set from a developer machine, not CI: for example a pending `signoff` status whose description says to run a local command. When the repository documents that command (package scripts, contributor docs, or its description), run it, since it is part of merging; never set the status by hand. It may run long and push, so run it in the background and restart when it finishes. If no documented command exists, report the check as a blocker.
5. **Failures.** Read the failed logs (`gh run view <run-id> --log-failed`) before deciding.
   - Genuine failure: fix the cause, run the targeted checks locally, commit following the `pr` skill's conventions if installed, push, and restart.
   - Flake in a test this PR added or changed: treat it as genuine and make the test deterministic.
   - Flake in existing, unrelated code or infrastructure: rerun only the failed jobs (`gh run rerun <run-id> --failed`) and restart. If the same check fails again, treat it as genuine or report it; do not keep rerunning for green.
   - Never skip, disable, or weaken checks or tests to get a pass.
6. **Merge** when every check on the head has passed (skipped and neutral count as passed) and GitHub reports the PR mergeable. Do not rely on GitHub's required-check setting alone: repositories without branch protection mark nothing required.

   ```sh
   gh pr merge "$pr" --<method> --match-head-commit "$sha"
   ```

   `$sha` is the head you watched pass. Choose the method from the repository's documented convention, else the only method it allows (`gh repo view --json squashMergeAllowed,mergeCommitAllowed,rebaseMergeAllowed`), else squash. If the repository uses a merge queue, the command enqueues the PR: keep monitoring until it merges or is ejected, and handle ejection like a failure. Never use `--admin` or bypass branch protection.

7. Confirm `gh pr view "$pr" --json state --jq .state` is `MERGED`.

Stop and report when a fix needs a product decision, the same failure survives two honest fix attempts, or no check has changed state for 30 minutes.

## Report

Report the outcome with PR number, title, and URL: merged, or the exact blocker. Mention fixes pushed and jobs rerun along the way. Do not remove branches or worktrees beyond what the merge command and repository settings already do.
