# ai-prod-check Product Foundation

## Intake

- Priority: P3
- Status: v0.1.0 deferred decision and candidate-routing repository
- Positioning: AI application production-readiness checks, kept as a deferred source for rules and articles.
- Primary route: Product -> Architecture -> Expert/Security -> QA -> Implementation -> Completion readiness

## PRD

### Problem

Keep useful readiness ideas without creating a shallow generic checklist product.

### Users

- Developers adopting AI agents or MCP tools
- Platform, DevTools, Security, and AI infrastructure teams
- Maintainers who need reviewable evidence rather than vague AI automation claims

### Goals

- rule candidates
- article candidates
- defer/merge decisions
- evidence requirements

### Non-Goals

- not a standalone checklist product now
- not a broad AI platform scanner
- not a shallow scorecard

### Acceptance Criteria

- The project can explain its place in Safe Agent Operations in one sentence.
- The first production surface is local-first or review-first, not a hosted dashboard by default.
- Reports, packets, indexes, or labs must be redaction-safe by design.
- Every risky claim links to evidence, rule logic, or an explicit limitation.
- The repository has an explicit defer decision explaining why no standalone CLI ships now.
- Candidate readiness ideas have destination, evidence requirement, and status.
- Governance defines how candidates are absorbed, rejected, watched, or converted into article outlines.

## Architecture Brief

### Boundaries

- Keep shared workflow knowledge in OPT; keep project-specific decisions in this repository.
- Keep the main entrypoint small and explicit.
- Prefer file-based artifacts over hidden services for the first production surface.

### Data Flow

```text
readiness idea -> intake questions -> absorb / article / watch / reject
```

### Risks

- Overclaiming safety guarantees.
- Creating generic tooling that weakens the Agentic DevSecOps signal.
- Accepting real secrets or private user data into fixtures.

## QA Plan

- Verify every kept candidate has evidence requirements and a destination.
- Verify the README does not imply a standalone product exists.
- Verify deferred scope remains aligned with Safe Agent Operations.
- Keep bilingual README guidance aligned.

## Implementation Plan

1. Keep this as a decision repository until reopen criteria are met.
2. Route concrete candidates into existing X-One projects before adding standalone behavior.
3. Run the governance contract before each related core-tool release.
4. Use feature branches named `docs/<scope>`.
5. Use Conventional/Angular commits such as `docs: clarify deferred scope`.
6. Never push directly to `main`; open a pull request from the feature branch.

## Skipped Inputs

- clear signal that users need a standalone readiness checker
