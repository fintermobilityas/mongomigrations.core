# Repository guidelines

A .NET library for typed MongoDB schema and data migrations: each migration is a numbered C# class, and a runner applies the missing ones at app startup, safely when several servers start at once. Used by youpark.no.

Build, test and release instructions: `README.md`.

## Claude review

Claude reviews every pull request through `.github/workflows/claude-review.yml`, with at most 5 completed rounds per PR. Never request Copilot or another bot reviewer. This rule replaces the Copilot reviewer steps in the shared company procedure for this repository.

- Round 1 runs automatically when a ready PR from a branch of this repository opens. A pull request from a fork gets a review only after a maintainer has examined its diff and added the `claude-review` label. Its summary comment ends with `<!-- claude-review head=<sha> findings=<n> -->` and covers only that head.
- Fix or answer every finding on the same PR and push. Wait until `gh api repos/fintermobilityas/mongomigrations.core/pulls/<n> -q .head.sha` shows the new head, then add the `claude-review` label (`gh pr edit <n> --add-label claude-review`). That runs the next round, up to round 5, and the job removes the label when it finishes. Evidence-only corrections may be reviewed again on the same head.
- At most five completed rounds are allowed. Merge requires the latest successful current-head summary to report `findings=0`, no unresolved feedback, green CI and the required merge authorization. If round 5 still reports findings, report the blocker; do not request round 6 or merge on green CI alone.
- `.github/review-instructions.md` sets what the review reports. Put review rules there, not in a reviewer-specific file.

<!-- company-products:begin -->
## Company and products

`mongomigrations.core` is one of Finter Mobility's repositories. Before changing anything that another repo depends on, read the shared map in the private `fintermobilityas/company` repo, checked out beside this one as `../company`:

- What every repo does and how they connect: `../company/docs/products.md` (machine-readable: `../company/docs/products.json`).
- This repo's page: `../company/docs/products/mongomigrations.core.md`.
- Shared maintenance rules (Dependabot, .NET, MongoDB, PRs, native packages, rollout order): `../company/AGENTS.md`.

Companions of `mongomigrations.core`:

- Uses: `company` (shared maintenance procedures).
- Used by: `youpark.no` (MongoMigrations.Core).

When you change a contract shared with a companion (API, package, model files, fixtures, deploy order), check that repo too and update `../company/docs/products.json` if the link itself changes.
<!-- company-products:end -->

## Worktrees and cleanup

Follow [Task cleanup](https://github.com/fintermobilityas/company/blob/main/AGENTS.md#task-cleanup) in the company instructions. An agent always cleans up after itself: a task is not complete while its worktree, its build output or a process that it started remains.

- Make a task worktree from a freshly fetched default branch in `../mongomigrations.core-wt/<task>` beside the checkout, unless this file names another place. Do not change the shared checkout, and do not put a worktree in a scratchpad, `/tmp` or `/var/tmp`.
- When the pull request merges, or the task ends without one, remove the worktree with `git worktree remove` (without `--force`), its build output (`bin/`, `obj/`, `build/`) and the local branch, in the same run. First check that the work is merged or pushed and that no build, app or check still uses it.
- Before you hand back, run `git worktree list` and `git worktree prune`, and remove each of your worktrees that is done.
- Stop each process that you started: a dev server, a browser, a test container or a local service.
- Ask the person before you delete anything that holds data, such as a database volume or a cache with real data.
