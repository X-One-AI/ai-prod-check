# Governance Contract

`ai-prod-check` is a deferred decision repository. Its job is to keep production-readiness ideas honest until they are absorbed, published as writing, watched with evidence, or rejected.

## Portfolio Role

This repository must strengthen Safe Agent Operations without becoming a generic AI readiness checklist.

Allowed output:

- candidate rules for `mcp-audit`
- review checks for `agent-pr-evidence`
- failure evidence patterns for `agent-failure-packet`
- article outlines that explain non-checkable readiness lessons
- explicit reject decisions that prevent portfolio drift

Disallowed output:

- standalone CLI behavior
- maturity scores
- broad AI governance questionnaires
- hosted dashboard concepts
- claims that X-One verifies production safety end to end

## Absorption Contract

Move a candidate out of this repository when it satisfies the destination criteria.

| Destination | Required Evidence | Exit Artifact |
|---|---|---|
| `mcp-audit` | a concrete MCP/client config, command, env, filesystem, network, or package example | issue, fixture, rule proposal, or PR in `mcp-audit` |
| `agent-pr-evidence` | a PR artifact where the check can be stated as reviewer evidence | fixture, checklist update, schema field, or docs PR |
| `agent-failure-packet` | a failed run, redacted log, handoff note, or reproducible support packet | fixture, packet field, or rendering requirement |
| Article | useful lesson that is not mechanically checkable yet | outline with target audience and evidence examples |

Do not keep absorbed items as open-ended backlog entries here after a destination issue or PR exists. Replace them with a link and a decision note.

## Rejection Contract

Reject or delete a candidate when any are true:

- it requires private customer data before the value can be explained
- it produces a broad readiness score
- it cannot point to a reviewable artifact
- it duplicates existing security, compliance, or observability guidance without an agent/MCP-specific angle
- it makes the X-One portfolio harder to explain

Rejected ideas should keep a one-line reason only when the reason is likely to prevent repeat proposals.

## Review Cadence

Run this governance review:

- before every `mcp-audit`, `agent-pr-evidence`, or `agent-failure-packet` release
- after every batch of real-user or open-source sample feedback
- whenever a new candidate would require a standalone command, package, or dashboard

Review questions:

1. Which candidates have enough evidence to absorb now?
2. Which candidates are still watch-only, and what exact evidence is missing?
3. Which candidates are noise and should be removed?
4. Did any local constraint or skill become useful enough to strengthen?
5. Did any local constraint or skill create confusion and need deletion or rewrite?

## Reopen Gate

Reopen the standalone product decision only when the criteria in `docs/defer-decision.md` are met and the new PRD proves a narrow evidence-backed checker can be more valuable than routing candidates into existing X-One tools.

Until then, this repository ships governance, not product behavior.
