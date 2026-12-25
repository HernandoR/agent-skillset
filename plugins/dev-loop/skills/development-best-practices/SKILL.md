---
name: development-best-practices
description: Use when writing or changing code, or when starting or organizing development work that may involve design decisions, external APIs, typed public surfaces, Python tooling, repeatable commands, verification, or commits.
---

# Development Best Practices

## Overview

This is the router for the repository's development workflow skills. Keep the
main context small by loading the focused skill that matches the immediate
problem.

## Baseline Checklist

- Resolve design uncertainty before editing behavior.
- Draft an RFC for proposals that need discussion; create an ADR once a
  decision is settled.
- Use Context7 through a subagent when an external API is unknown or lacks a
  local example.
- Treat public interfaces as typed contracts.
- Prefer `uv` for Python projects and scripts.
- Prefer existing `just` recipes for repeatable workflows.
- Verify each logical step before committing it.
- Commit small, reviewed increments instead of batching unrelated work.

## Leading-Underscore Helpers

A leading-underscore function is usually a method that does not have a class yet.

Count the module-level `_helper()` functions before you add one. If the module
already has more than two, ask this question first: do these functions, and the
state that they pass to each other as arguments, belong in a class? If the
answer is yes, make the functions methods of a class that owns that state.

This rule is not a ban. A stateless one-line function, such as a formatter or a
predicate, can stay private. The trigger is a cluster of functions that pass the
same parameters to each other. Those parameters are the state that a constructor
would hold.

## Focused Skills

- `adr-driven-development`: use to propose a design (RFC phase) or record a settled decision (ADR phase).
- `context7-docs-first`: use before implementing against unknown external APIs.
- `typed-interfaces`: use when editing public Python, TypeScript, Rust, or Go
  interfaces.
- `uv-python-workflow`: use when adding or running Python tooling.
- `justfile-workflow`: use when a project has or needs repeatable commands.
- `decision-grilling`: use when open questions can change the implementation.
- `using-git-worktrees`: use before isolated feature work or parallel branches.
- `git-workflow-and-versioning`: use for code changes, commits, and branches.
- `tdd-checkbox-plans`: use to implement an accepted ADR as red-test-then-implement steps.
- `shrink-tests`: use when a green branch added tests that now only restate the code.
- `verification-before-completion`: use before claiming completion or committing.
- `finishing-a-development-branch`: use after verified implementation work.

## Common Mistakes

- Loading this umbrella skill and skipping the focused skill.
- Adding one more `_helper()` to a cluster that passes the same state around.
- Treating "best practice" as vague advice instead of concrete gates.
- Committing work without naming the verification that supports the commit.

