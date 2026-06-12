# Review Runbook

Use this runbook when a new `ai-prod-check` idea appears.

## Intake Questions

1. Does the idea involve AI agents, MCP tools, agent-generated PRs, or failed agent runs?
2. Can the idea be checked from a concrete artifact?
3. Would the output be evidence-backed rather than a broad score?
4. Does it fit an existing X-One project?
5. What user evidence would make the idea worth keeping?

## Decision Outcomes

- `absorb`: move to `mcp-audit`, `agent-pr-evidence`, or `agent-failure-packet`.
- `article`: explain the pattern publicly without building software.
- `watch`: keep until repeated evidence appears.
- `reject`: remove or document why it weakens the portfolio signal.

## Quality Bar

- Every kept idea needs an evidence requirement.
- Every absorbed idea needs an owner project.
- Every article candidate needs a target audience.
- Anything that cannot be tied to Safe Agent Operations should be removed.
