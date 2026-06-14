# ai-prod-check

Languages: English | [中文](./README.zh-CN.md)

> This is a decision repository, not an active product build. It exists to absorb, reject, or route ideas back into the released Safe Agent Operations tools.

AI application production-readiness checks, kept as a deferred source for rules and articles.

## Status

`v0.1.0` - deferred decision and candidate-routing repository.

## Purpose

Keep useful readiness ideas without creating a shallow generic checklist product.

## First Production Surface

Decision log and candidate rule backlog feeding `mcp-audit`, `agent-pr-evidence`, `agent-failure-packet`, or articles.

This repository is intentionally not a standalone CLI in v0.1.0.

## Required Evidence

- rule candidates
- article candidates
- defer/merge decisions
- evidence requirements

## Decision

`ai-prod-check` should not become a standalone product unless repeated user evidence proves a narrow, evidence-backed checker is needed. Until then, candidates are routed through [Defer Decision](./docs/defer-decision.md), [Candidate Backlog](./docs/candidate-backlog.md), and [Review Runbook](./docs/review-runbook.md).

New ideas should be classified as `absorb`, `article`, `watch`, or `reject`.

## Non-Goals

- not a standalone checklist product now
- not a broad AI platform scanner
- not a shallow scorecard

## OPT Operating Model

This project references the shared One Person Team workflow through [ops/opt-overlay.md](./ops/opt-overlay.md). Project-specific constraints live under [ops/constraints](./ops/constraints), and evolvable local skills live under [ops/skills](./ops/skills).

## Blocked Inputs

Inputs that require user or real-world data are recorded in `../x-one-skipped-inputs.md` and should not block foundation work.

## Docs

- [Product Foundation](./docs/product-foundation.md)
- [Defer Decision](./docs/defer-decision.md)
- [Governance Contract](./docs/governance-contract.md)
- [Candidate Backlog](./docs/candidate-backlog.md)
- [Review Runbook](./docs/review-runbook.md)
- [OPT Overlay](./ops/opt-overlay.md)
- [Production Constraints](./ops/constraints/production.md)
- [Main Entry Constraints](./ops/constraints/main-entry.md)
- [Skill Evolution](./ops/skills/evolution.md)
