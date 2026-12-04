---
name: multiple-prs
description: Splits changes into many very small, maximally independent Pull Requests, creates a new Linear issue for each, and uploads them using the pr skill. Load ONLY when the user explicitly asks to upload changes as multiple PRs, decompose/split work into PRs, or create small PRs (e.g. "varias PRs", "descomponer en PRs", "PRs chicas", "split into PRs").
---

# Multiple PRs

## Objective

Decompose a set of changes into as many very small, maximally independent Pull Requests as needed, create a new Linear issue for each PR, and upload every PR using the `pr` skill.

## Decomposition Rules

- **Optimize for very small PRs, regardless of count.** Do not cap the number of PRs—if clean decomposition produces 20 or 30 PRs, make 20 or 30 PRs. Never bundle separable changes just to keep the count low.
- **Maximize independence.** Default to branching every PR directly off the repository's default branch so PRs can be reviewed, tested, and merged in any order.
- **Centralize unavoidable dependencies.** When multiple PRs share prerequisites (shared types, schemas, migrations, interfaces, helpers, refactors, scaffolding), consolidate those shared dependencies into the smallest possible number of foundational "unlock" PRs (ideally 1–2). Aim for a shallow fan-out graph (`foundation -> many independent PRs`) rather than deep sequential chains, so merging the foundational PR(s) immediately unblocks everything else.
- **Keep every PR self-contained and valid.** Each PR must compile, typecheck, and include the unit tests for the code it introduces or modifies on top of its base branch. Do not leave broken imports, half-wired references, or orphaned tests.
- **Preserve the full diff.** Do not change the intended behavior of the original changes; the union of all PRs must account for every intended change without silently dropping hunks.

## Linear & PR Creation

- **Load and use the `pr` skill** for every PR.
- **Create a new Linear issue for every PR** (never reuse one Linear issue across multiple PRs). If the user referenced an existing issue for the broader work, still create a new issue per PR and link it as a sub-issue or related issue when appropriate.
- **Target the right base branch:** independent and foundational PRs target the default branch; dependent PRs target their prerequisite PR's branch (`--base <prerequisite-branch>`) and note the prerequisite PR in `Consideraciones`.

## Output

Report the result in this exact order:

1. **Visual PR dependency tree.**
   - If there are dependencies between PRs, render a visual ASCII tree of the created PRs showing the full dependency structure (whether a single tree with branches, multiple independent trees, etc., plus any standalone PRs). Label each node with **only** the PR `#number` and its Linear issue ID (e.g. `#4781 [ONB-4932]`)—no titles or URLs in the tree so lines stay compact and never wrap.
   - If all PRs are completely independent directly against the default branch, do not draw a tree—simply state that all PRs are independent directly against `main` (or the default branch).
2. **PRs to start with.**
   - List the "base" PRs that have no upstream PR dependencies (ready to review and merge first—both foundational PRs that unblock downstream ones and standalone independent PRs), with their PR URL, Linear ID, and short description (indicating which ones unblock other PRs).
