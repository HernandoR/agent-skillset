# ADR-0018: Worktrunk and Underscore-Helper Rules in dev-loop

- Status: Accepted
- Date: 2026-12-25

## Context

The owner kept two development rules in a personal, global `AGENTS.md`. Only
agents that read that file followed them. The first rule says to use Worktrunk
(`wt`) and never raw `git worktree`. The `using-git-worktrees` skill
contradicted it: the skill told agents to run `git worktree add`. The second
rule says when a cluster of `_helper()` functions needs a class. No skill
contained it.

## Decision

- `using-git-worktrees` uses `wt` for every worktree operation. `wt` calculates
  the path, so the skill no longer selects a directory. If `wt` is not
  installed, the agent stops and asks. It does not use `git worktree`.
- `git-workflow-and-versioning` and `finishing-a-development-branch` point to
  `wt` where they create or remove worktrees.
- The underscore-helper rule goes in `development-best-practices`. Its
  `description` now also names writing or changing code, so that an agent loads
  the skill at that time.
- **Versions.** `dev-loop` goes 0.5.0 → 0.6.0 (minor: behavioural change). The
  marketplace and `package.json` go 0.17.0 → 0.18.0.

## Consequences

- Worktree work with `dev-loop` now requires Worktrunk.
- `development-best-practices` loads more frequently.
- The owner can remove both sections from the global file after the release.
