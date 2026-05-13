# Paperclip Agent Structure Audit

## Scope

This audit reviews the current Paperclip agent structure for the WOD Wiki company and proposes a smaller-company operating model.

It is based on the live Paperclip instance plus the current instruction files under `.paperclip/instances/default/companies/<company-id>/agents/`.

## Current structure observed

| Role | Current state | Notes |
|---|---|---|
| CEO | Partial four-file model | Strong strategy/delegation rules, but a few operational rules are mixed into the standing orders. |
| CTO | Single-file only | Has broad architecture guidance, but lacks a normalized heartbeat/soul/tools split. |
| Architect | Single-file only | Duplicates CTO responsibilities; should be merged into CTO. |
| Software Engineer | Single-file only | Good implementation contract, but no separate support files. |
| Test Engineer | Four-file model present | Best-structured role today; strong TDD contract. |
| Playwright / Dogfood testing | Single-file only | Browser validation exists, but the role boundary is unclear. |
| CMO | Single-file only | Clear role, but needs the same operational scaffolding as the other agents. |
| Designer | Single-file only | Clear design ownership, but needs heartbeat and support files. |
| Librarian | Single-file only | Good knowledge-steward scope, missing the full support-file model. |

## What is working already

- CEO already acts as a triage and delegation point.
- Test Engineer already has the strongest TDD / coverage contract.
- Librarian already has a clean knowledge-steward scope.
- The company already separates code, design, marketing, and documentation intent well enough to formalize.

## What should change

### 1) Collapse architecture into CTO

The standalone Architect role is redundant for a team this size.

**Target state:** CTO owns architecture, ADRs, technical decomposition, and technical leadership.

### 2) Normalize the role model

Every role should have the same four-file shape:

- `AGENTS.md` — role contract and boundaries
- `SOUL.md` — principles and tone
- `HEARTBEAT.md` — wake-cycle procedure
- `TOOLS.md` — tool guidance and usage notes

### 3) Standardize reporting and handoffs

Every heartbeat should end with the same visible state:

- what changed
- what remains
- who owns the next step
- what is blocked, if anything

Handoffs should be explicit and durable. No invisible progress.

### 4) Clarify product vs technical ownership

- **CEO**: triage, prioritization, PRD ownership
- **CTO**: architecture, ADRs, technical decomposition
- **Software Engineer**: implementation
- **Test Engineer**: unit tests and Storybook validation
- **Playwright Engineer**: browser regression and proof of completion
- **CMO**: recruiting and marketing branch
- **Designer**: UX / visual design branch
- **Librarian**: documentation and knowledge stewardship

## Target operating model

### CEO -> PRD

The CEO should convert incoming work into a PRD or a scoped decision, not into implementation detail.

### CTO -> ADR + decomposition

The CTO should turn PRDs into ADRs and into testable, deliverable units of work.

### Software Engineer -> build

The Software Engineer should implement the scoped work and hand off concrete behavior changes.

### Test Engineer -> unit / storybook tests

The Test Engineer should own red-phase tests, unit coverage, and Storybook-level validation.

### Playwright Engineer -> browser regression

The Playwright Engineer should own browser-level regression, proof-of-done, and broader validation suites.

### CMO / Designer -> parallel branch

Marketing and design should be parallel branches, not subordinates to engineering. They report to the CEO and hand off to technical teams when needed.

## Handoff behavior standard

Use the same handoff schema everywhere:

- Objective
- Owner
- Acceptance criteria
- Current blocker
- Next action
- Evidence links

## Proposed file layout

The draft role files were written under:

`~/wiki/wod-wiki/agents/<agent-name>/`

with one subdirectory per role name.

## Recommended next steps

1. Review the draft role files for tone and accuracy.
2. Decide whether the Playwright role should remain distinct or be merged with dogfood/QA.
3. If approved, mirror the same structure into the live Paperclip instruction directories.
4. Retire the standalone Architect role by folding its duties into CTO.
5. Keep the CEO focused on PRDs and delegation, not execution.
