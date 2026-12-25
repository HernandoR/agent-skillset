# Architecture Decision Records

This directory holds ADRs — settled design decisions recorded for future
reference. Each ADR captures context, the decision made, and its consequences.

ADRs use the template at `skills/adr-driven-development/references/adr-template.md`.

For proposals that are still under discussion, see `docs/rfc/`.

## File Naming

```text
adr-{id}-{kebab-case-title}-{YYYY-MM-DD}.md
```

- `id` is a zero-padded four-digit sequence, independent from RFC IDs.
- `kebab-case-title` is a short slug; prefer six words or fewer.
- `YYYY-MM-DD` is the draft date.

## Current Records

| ID | Title | Status |
|---|---|---|
| [ADR-0001](adr-0001-initial-skill-layout-2026-05-22.md) | Initial Skill Layout | Accepted |
| [ADR-0002](adr-0002-centralized-path-config-2026-06-03.md) | Centralized Path Config Skill | Accepted |
| [ADR-0003](adr-0003-pydantic-config-tree-2026-06-03.md) | Pydantic Config Tree Skill | Accepted |
| [ADR-0004](adr-0004-loguru-first-logging-2026-06-03.md) | Loguru-First Logging Skill | Accepted |
| [ADR-0005](adr-0005-agent-spec-convention-2026-06-03.md) | Agent Spec Convention Skill | Accepted |
| [ADR-0006](adr-0006-tdd-checkbox-plans-2026-06-03.md) | TDD Checkbox Plans Skill (Advisory) | Accepted |
| [ADR-0007](adr-0007-plugin-manifest-commit-hook-skill-merge-2026-06-20.md) | Plugin Manifest, Commit Hook, Skill Merge | Accepted (commit hook superseded by ADR-0010) |
| [ADR-0008](adr-0008-english-only-artifacts-2026-08-05.md) | English-Only Written Artifacts | Accepted |
| [ADR-0009](adr-0009-multi-harness-plugin-compatibility-2026-08-05.md) | Multi-Harness Plugin Compatibility (Codex and Pi) | Accepted |
| [ADR-0010](adr-0010-remove-commit-reminder-hook-2026-08-07.md) | Remove the Commit-Reminder Hook | Accepted |
| [ADR-0011](adr-0011-agent-plugins-compatibility-2026-08-09.md) | Agent Plugins Compatibility | Accepted |
| [ADR-0012](adr-0012-model-tiered-subagents-bundle-2026-09-07.md) | Model-Tiered Subagents Bundle | Accepted (agent set amended by ADR-0016) |
| [ADR-0013](adr-0013-ste-register-for-english-artifacts-2026-09-10.md) | STE Register for English Artifacts | Accepted |
| [ADR-0014](adr-0014-shrink-tests-skill-2026-09-20.md) | Shrink-Tests Skill | Accepted |
| [ADR-0015](adr-0015-skill-bodies-use-strict-ste-2026-09-20.md) | Skill Bodies Use Strict STE | Accepted |
| [ADR-0016](adr-0016-four-subagent-tiers-2026-10-23.md) | Four Subagent Tiers | Accepted (descriptions amended by ADR-0017) |
| [ADR-0017](adr-0017-route-dev-subagents-by-decision-state-2026-12-09.md) | Route Dev Subagents by Decision State | Accepted |
| [ADR-0018](adr-0018-worktrunk-and-underscore-helper-rules-2026-12-25.md) | Worktrunk and Underscore-Helper Rules in dev-loop | Accepted |

## Process

- Proposals that need discussion belong in `docs/rfc/` — use `skills/adr-driven-development` (RFC phase).
- Once a decision is settled, create an ADR here — use `skills/adr-driven-development` (ADR phase).
- Existing records are historical artifacts and are not updated only to match
  later template changes.
