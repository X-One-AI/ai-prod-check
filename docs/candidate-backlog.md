# Candidate Backlog

## Rule Candidates

| Candidate | Destination | Evidence Needed | Status |
|---|---|---|---|
| Agent PR lacks verification evidence | `agent-pr-evidence` | PR fixture with missing test output | Absorb |
| MCP config exposes broad filesystem path | `mcp-audit` | MCP config fixture | Absorb |
| Agent workflow writes logs with credential-shaped output | `agent-failure-packet` | Redacted log fixture | Absorb |
| AI feature has no rollback note | Article or `agent-pr-evidence` | PR/release example | Watch |
| Model/tool dependency is not pinned | `mcp-audit` | Config and command fixture | Absorb |

## Article Candidates

| Candidate | Audience | Evidence Needed | Status |
|---|---|---|---|
| Why AI production readiness should start with agent permissions | CTO / Platform | examples from `mcp-audit` | Ready after rule examples |
| Evidence-before-merge for agent-generated PRs | DevTools / Security | examples from `agent-pr-evidence` | Ready after feedback |
| Failure packets as safer support artifacts | Maintainers | examples from `agent-failure-packet` | Ready after feedback |

## Rejected For Now

| Candidate | Reason |
|---|---|
| Overall AI readiness score | Too generic and easy to overclaim |
| Hosted readiness dashboard | Not needed before repeated user pull |
| Broad governance checklist | Weak connection to Agentic DevSecOps |
