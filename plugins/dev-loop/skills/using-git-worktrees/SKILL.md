---
name: using-git-worktrees
description: Use when starting isolated feature work, parallel development, risky experiments, implementation plans, or any task that should not disturb the current working tree.
---

# Using Git Worktrees

## Overview

Git worktrees isolate branches without switching the current checkout. Use them
when work should proceed independently from the current workspace.

## Required Tool

Use Worktrunk (`wt`) for all worktree operations. Never use raw `git worktree`.

| Operation | Command |
|---|---|
| Create a branch and its worktree | `wt switch --create <branch>` |
| Open a worktree for an existing branch | `wt switch <branch>` |
| List worktrees | `wt list` |
| Remove a worktree | `wt remove <branch>` |

If `wt` is not installed, stop. Ask the user to install Worktrunk. Do not use
`git worktree` as a fallback.

On Windows, `wt` can be the Windows Terminal command. If it is, use `git-wt`.

## Worktree Location

`wt` calculates the path from the user's `worktree-path` template. Do not select
a directory yourself. Do not ask the user for one.

If a repo instruction names a worktree directory, add
`--path <directory>/<branch>` to the create command. `--path` is the path of the
worktree itself, not of its parent directory.

If the new worktree is inside the repo, make sure that git ignores its
directory:

```bash
git check-ignore -q <directory>
```

If git does not ignore the directory, add it to `.gitignore`. Then commit that
change.

## Creation Workflow

1. Name the branch with a short purpose: `feat/<name>`, `fix/<name>`,
   `chore/<name>`, or `refactor/<name>`.
2. Create the worktree:

   ```bash
   wt switch --create <branch>
   ```

   The new branch starts from the default branch. To use a different base, add
   `--base <base-branch>`.

3. Go to the path that `wt` prints. `wt` cannot change the directory of a shell
   that has no Worktrunk shell integration. Agent shells frequently have none.
4. Run project setup. Prefer existing `just` recipes such as `just install`.
   If there are none, detect the project toolchain.
5. Run a baseline verification command before editing. Prefer `just ci`,
   `just test`, or the narrow project test command.
6. If the baseline fails, report the failure and ask whether to investigate or
   proceed.

## Tool Detection

- `Justfile`: run `just --list`, then choose the setup/test recipe.
- `pyproject.toml`: use `uv sync` or existing project instructions.
- `Cargo.toml`: use `cargo check` or `cargo test`.
- `package.json`: use the repo's package manager lockfile to choose install and
  test commands.
- `go.mod`: use `go test ./...`.

## Removal

`wt remove <branch>` removes the worktree. It also deletes the branch if the
branch is merged into the default branch. To keep the branch, add
`--no-delete-branch`.

If the branch is merged into a different base, `wt remove` keeps the branch. Make
sure that the merge is complete. Then delete the branch with `git branch -d`
from a checkout of that base.

Do not add `--force` or `--force-delete` without confirmation from the user.
`--force` deletes uncommitted changes. `--force-delete` deletes an unmerged
branch.

## Common Mistakes

- Using raw `git worktree` instead of `wt`.
- Editing files in the original checkout because the shell did not change
  directory after `wt switch`.
- Creating a project-local worktree directory that is not ignored.
- Skipping baseline verification and later confusing old failures with new
  regressions.
- Reusing a broad branch for unrelated tasks.

