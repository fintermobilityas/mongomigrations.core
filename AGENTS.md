# Repository guidelines

A .NET library for typed MongoDB schema and data migrations: each migration is a numbered C# class, and a runner applies the missing ones at app startup, safely when several servers start at once. Used by youpark.no.

Build, test and release workflow: `.github/workflows/dotnet-core.yml` and `build.ps1` (see `docs/nuget-publishing.md` for NuGet publishing). Library usage examples: `README.md`.

## Self-review and PR review

Follow [Self-review and PR review](https://github.com/fintermobilityas/company/blob/main/AGENTS.md#self-review-and-pr-review) and the [PR review gate](https://github.com/fintermobilityas/company/blob/main/docs/pull-requests.md#pr-review-gate). `.github/review-instructions.md` sets what the shared review reports. Put repository instructions in this file.

<!-- company-products:begin -->
## Company and products

`mongomigrations.core` is one of the repositories of Finter AS. Before changing anything that another repo depends on, read the shared map in the private `fintermobilityas/company` repo, checked out beside this one as `../company`:

- What every repo does and how they connect: `../company/docs/products.md` (machine-readable: `../company/docs/products.json`).
- This repo's page: `../company/docs/products/mongomigrations.core.md`.
- Shared maintenance rules (Dependabot, .NET, MongoDB, PRs, native packages, rollout order): `../company/AGENTS.md`.

Companions of `mongomigrations.core`:

- Uses: `company` (shared maintenance procedures); `review` (shared PR review workflow (claude-review.yml)).
- Used by: `youpark.no` (MongoMigrations.Core).
- Siblings: `mongo` (MongoDB update procedure).

When you change a contract shared with a companion (API, package, model files, fixtures, deploy order), check that repo too and update `../company/docs/products.json` if the link itself changes.
<!-- company-products:end -->

## Worktrees and cleanup

Follow [Task cleanup](https://github.com/fintermobilityas/company/blob/main/AGENTS.md#task-cleanup).

- Task worktrees: `../mongomigrations.core-wt/<task>`.
- Build output: `bin/`, `obj/`, `build/`, `nupkgs/`.
