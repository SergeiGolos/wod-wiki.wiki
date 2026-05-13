# GitHub Actions Delivery Flow

**Date:** 2026-05-13
**Status:** Implemented
**Issue:** [WOD-329](/WOD/issues/WOD-329)
**Area:** `.github/workflows/`, `playwright.preview.config.ts`

---

## Context

The repo had delivery behavior split across many shallow workflow files:

- dev push verification and preview dispatches lived in separate entrypoints
- PR reporting was split from the primary delivery flows
- main pushes and tag pushes jointly controlled release behavior
- coverage/reporting logic was duplicated across multiple workflows
- preview publication was fire-and-forget, so the repo did not own preview acceptance end to end

That made the delivery contract hard to explain and hard to change safely.

## Decision

Adopt **three explicit workflow entrypoints** backed by **three reusable delivery modules**:

### Entry points

1. `dev.yml`
   - trigger: push to `dev` (or manual dispatch)
   - flow: `verify -> publish preview -> preview E2E`

2. `pull-request.yml`
   - trigger: pull requests
   - flow: `verify -> PR summary comment`

3. `main.yml`
   - trigger: push to `main` (or manual dispatch)
   - flow: `verify -> release`

### Reusable modules

1. `_verify.yml`
   - owns unit tests, story tests, coverage artifact upload, optional Codecov upload, and playground build
   - emits per-step outcomes for PR summary/reporting
   - gates downstream preview/release work on required verification success

2. `_preview-delivery.yml`
   - dispatches the companion `wod-wiki-preview` workflow
   - waits for the companion deployment to finish
   - waits for the published preview route to answer
   - runs Playwright smoke coverage against the **published** preview using `playwright.preview.config.ts`

3. `_release.yml`
   - validates release version semantics from `package.json`
   - builds playground + library
   - deploys GitHub Pages
   - creates or updates the GitHub release for the current package version tag
   - fails fast if `main` receives a commit whose package version tag already points at a different SHA

## Release rule

`main` is now the only production release entrypoint.

Release identity comes from `package.json#version`.

If that version tag already exists on another commit, the release workflow fails and forces a deliberate version bump before another main release can ship. This replaces the previous ambiguous tag-trigger split with one explicit rule.

## Consequences

### Positive

- The delivery interface is easy to explain from six files instead of a web of dispatch/report/build helpers.
- `dev` preview publication is now gated by verification success.
- Preview acceptance is attached to the published preview surface, not only Storybook/local infrastructure.
- PR feedback is centralized around one reusable verification module.
- Coverage duplication is removed.
- Release semantics are explicit and version-guarded.

### Trade-offs

- Preview delivery still depends on the companion `wod-wiki-preview` repo.
- The preview dispatcher identifies the triggered companion run by recency, which is acceptable for the current low-concurrency preview lane but should be revisited if preview dispatch volume grows.
- Preview smoke is intentionally bounded to deployed-playground boot/render coverage rather than the full live-app regression suite.

## File map

### Added
- `.github/workflows/_verify.yml`
- `.github/workflows/_preview-delivery.yml`
- `.github/workflows/_release.yml`
- `.github/workflows/pull-request.yml`
- `playwright.preview.config.ts`

### Rewritten
- `.github/workflows/dev.yml`
- `.github/workflows/main.yml`

### Removed
- `.github/workflows/_build-bun.yml`
- `.github/workflows/_calc-variables.yml`
- `.github/workflows/_code_quality.yml`
- `.github/workflows/_create-release.yml`
- `.github/workflows/_deploy.yml`
- `.github/workflows/_test-report.yml`
- `.github/workflows/coverage.yml`
- `.github/workflows/preview-dispatch.yml`
- `.github/workflows/storybook-dispatch.yml`

## Validation path

1. `bunx prettier --parser yaml --check .github/workflows/dev.yml .github/workflows/main.yml .github/workflows/pull-request.yml .github/workflows/_verify.yml .github/workflows/_preview-delivery.yml .github/workflows/_release.yml`
2. `bun x playwright test --config playwright.preview.config.ts --list`
3. Push to a branch / open PR and verify the PR summary comment is updated.
4. Push to `dev` and verify the preview companion run completes before preview smoke starts.
5. Push to `main` with a fresh `package.json` version and verify Pages deploy + GitHub release creation.
