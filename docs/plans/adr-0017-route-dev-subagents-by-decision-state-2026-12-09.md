# ADR-0017: Route Dev Subagents by Decision State

- Status: Accepted
- Date: 2026-12-09
- Amends: [ADR-0016](adr-0016-four-subagent-tiers-2026-10-23.md) (the agent descriptions only; the four tiers stay)

## Update for subagents 0.4.0

The bundle now offers only one development agent, `sonnet-dev`. The parent
agent resolves open design decisions before it delegates implementation.
Opus remains available for read-only review. This update supersedes the
development routing rules below and the four-role model in ADR-0016.

## Context

ADR-0016 selects a dev agent by one question: who decides what to change?
The parent agent reads only the agent `description` when it routes. The
ADR-0016 descriptions did not prevent a second signal: task size.

An audit of 79 unique `opus-highlevel-dev` briefs from one user's sessions
(2026-10 to 2026-12) found:

| Label | Count |
|---|---|
| Brief already stated the files, the expected behavior, and the check | 44 (56%) |
| Mostly stated, with one open decision | 20 (25%) |
| Diagnosis, design, or audit (opus needed) | 15 (19%) |

The mis-routed briefs were mostly: implementation of a plan unit, ADR, or RFC;
application of review findings that were already listed; and mechanical
removals, renames, and test ports. Many briefs were 5,000 to 9,000 characters
and said "decided design, do not re-litigate". The parent selected opus because
the task was large, not because a decision was open.

## Decision

- The `sonnet-dev` description says that it is the default dev agent. It names
  the mis-routed task kinds. It says that size, file count, and brief length do
  not move a task to opus. It says that a task with one small open choice stays
  on `sonnet-dev` when the brief states that choice.
- The `opus-highlevel-dev` description says "use only when" the agent must find
  the cause or choose the approach. It names the same task kinds as excluded.
- The `sonnet-dev` body lets the agent make the small choices that the brief
  leaves open and report each one. It still stops on a larger design decision.
- The bundle goes 0.3.0 → 0.3.1. The marketplace and `package.json` go
  0.16.0 → 0.16.1 (patch: description text only, no agent added or removed).

## Consequences

- More delegated implementation runs on sonnet, which costs less.
- A brief that leaves a large decision open still goes to `opus-highlevel-dev`.
  If the parent sends it to `sonnet-dev` by mistake, `sonnet-dev` stops and
  reports.
- A user's instruction file can still override the routing. The descriptions do
  not depend on that file.
