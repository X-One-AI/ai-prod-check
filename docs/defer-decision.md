# Defer Decision

## Status

Accepted for v0.1.0.

## Decision

Do not build `ai-prod-check` as a standalone product now.

Use this repository as a decision log and intake backlog for production-readiness ideas that may become:

- `mcp-audit` rules
- `agent-pr-evidence` checks
- Safe Agent Operations articles
- future product scope if repeated user evidence appears

## Why

A generic AI production-readiness checker is easy to understand but weak as a market signal. It risks becoming a shallow checklist that overlaps with existing platform, security, and observability guidance.

The stronger X-One signal is narrower:

> teams can safely adopt AI agents and MCP tools in developer workflows.

Readiness ideas should therefore attach to concrete agent/MCP workflows before becoming shipped product behavior.

## Absorb Criteria

Move a candidate into `mcp-audit` or `agent-pr-evidence` when all are true:

- It checks a concrete file, command, configuration, report, or PR artifact.
- It produces an actionable finding with evidence.
- It avoids broad maturity scoring.
- It has at least one fixture or real-world example.
- It improves Safe Agent Operations rather than generic AI governance.

## Article Criteria

Move a candidate into an article when:

- The idea is useful but not mechanically checkable yet.
- The evidence is mostly narrative or operational.
- It helps target users understand agent/MCP adoption risk.
- It does not need a standalone tool to create value.

## Reopen Criteria

Reconsider standalone `ai-prod-check` only if at least three of these happen:

- 5 or more target users ask for a readiness checker that is not covered by `mcp-audit`.
- Multiple teams share real readiness failures that do not fit MCP config, PR evidence, or failure packets.
- A concrete data contract emerges for readiness evidence.
- A narrow CLI can produce findings that are not a generic scorecard.
- A distribution channel exists beyond articles and X-One rule packs.

## Non-Goals

- No maturity score.
- No broad AI governance questionnaire.
- No runtime safety claim.
- No hosted dashboard.
- No vague checklist that cannot be verified.
