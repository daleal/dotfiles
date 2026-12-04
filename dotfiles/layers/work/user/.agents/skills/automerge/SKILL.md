---
name: automerge
description: Load when the user asks to auto-merge multiple PRs (independent PRs, a stack, or multiple stacks)—e.g. "automerge", "auto-merge", "babysit y merge", "mergear el stack", "mergear estas PRs".
---

# Automerge

## Objective

Given a set of PRs (independent PRs, one stack, or multiple stacks), walk their dependency graph with maximum parallelism: babysit each unblocked PR, trigger `fin merge` if it is labeled `risk:low`, wait for `bors` to merge it, then rebase and continue with newly unblocked downstream PRs. Stop any branch that reaches a non-`risk:low` PR so a human can review it.

## How `risk:low` and `fin merge` Work

- `risk:low` PRs do not require human approval: once `babysit-pr` finishes (all non-ignored checks green, `fin-review` LGTM on the latest SHA, PR ready for review), commenting `fin merge` is enough to merge them.
- Commenting `fin merge` enqueues the PR in `bors` (the merge queue). Merging can take a while.
- When `bors` merges a PR, GitHub typically shows the PR state as `CLOSED` rather than `MERGED` (bors merges via a batch commit to the default branch and closes the PR). Always confirm the merge via `bors` comments/status or the commit landing on the default branch—never assume `CLOSED` alone means merged, and never assume `CLOSED` means abandoned.

## Rules

- **Maximize parallelism.** Process all currently unblocked PRs (independent PRs and independent branches of the dependency graph) concurrently. Use isolated git worktrees when rebasing or fixing multiple PRs in parallel so branch operations never interfere with each other.
- **Always use `babysit-pr`.** Load and follow the `babysit-pr` skill for every unblocked PR before checking its risk label or merging.
- **Rebase newly unblocked PRs first.** When a parent PR merges, ensure each newly unblocked child PR targets the default branch (`gh pr edit <pr> --base <default-branch>` if GitHub did not retarget it automatically), rebase its branch onto the latest default branch, push with `--force-with-lease`, and then run `babysit-pr`.
- **Gate strictly on `risk:low`.** After `babysit-pr` succeeds, re-read the PR's labels (pushes during babysitting can change the risk label):
  - If the PR has `risk:low`: comment `fin merge` (`gh pr comment <pr> --body 'fin merge'`) and wait for `bors` to merge it.
  - If the PR has any other `risk:*` label (or lacks `risk:low`): **stop advancing that branch/stack**. Do not comment `fin merge` and do not touch its downstream PRs—leave it ready for human review. Keep progressing all other unaffected branches/stacks in parallel.
- **Never bypass the merge queue.** Always merge by commenting `fin merge`, never via `gh pr merge`.
- **Handle bors rejections safely.** If `bors` kicks a PR out of the queue:
  - Conflict or branch-caused failure: rebase/fix, re-run `babysit-pr`, re-verify `risk:low`, and comment `fin merge` again.
  - Transient batch failure caused by another PR in the queue: re-comment `fin merge` once safe.
  - Persistent or unclear failure: stop that branch and report it while continuing unaffected branches.
- **Isolate roadblocks.** A non-trivial rebase conflict, a `babysit-pr` roadblock, or a non-`risk:low` label stops only that branch/stack—never halt unrelated PRs or sibling branches.

## Output

Report a concise summary once all branches finish or reach a stop condition:

- **Merged** — PR `#number` / URL for each PR merged by `bors`.
- **Ready for human review (stopped by risk label)** — PR `#number` / URL, its `risk:*` label, and any downstream PRs still blocked behind it.
- **Blocked / needs attention** (if any) — PR `#number` / URL, concrete roadblock, and downstream PRs affected.
