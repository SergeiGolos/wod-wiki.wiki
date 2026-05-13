# WOD-331 — Build triage

Date: 2026-05-13
Source issue: [[WOD-331 Build Issues]]
Related PR: GitHub PR #592 (`wod-329-github-actions-delivery-flow`)

## Summary

The failing PR verification on PR #592 is not caused by the workflow changes in that branch.
The branch diff only touches GitHub Actions workflow files plus `playwright.preview.config.ts`, but the failing checks come from existing application/test regressions in the repo codebase.

## Evidence

I inspected GitHub Actions run `25824403975` for the `verify / verify` job referenced from the PR comment.

Observed failing surfaces:

1. **Unit test + coverage regression**
   - File: `src/timeline/analytics/analytics/engines/VolumeProjectionEngine.test.ts`
   - Failure: expected `bench-press Volume`, received `Total Volume`
   - This fails in both `bun run test` and `bun run test:coverage`

2. **Unit-test module export regression**
   - File under test: `src/components/Editor/extensions/__tests__/markdown-syntax-hiding.test.ts`
   - Runtime error: `Export named 'workbenchEventBus' not found in module '/src/hooks/useBrowserServices.ts'`
   - This indicates an import/export contract mismatch in the browser-services boundary used by editor extension tests.

3. **Storybook indexing regression**
   - Storybook test run fails while indexing `./stories/catalog/templates/TrackViewShell.stories.tsx`
   - Error: `SyntaxError: Unexpected token (18:22)`
   - This is a source-story parsing issue, not a workflow orchestration issue.

## Architectural read

WOD-329 simplified workflow orchestration correctly enough to expose the real problem: the repo baseline is not green.

That means WOD-331 should not try to weaken the workflow gate. The right fix path is:

- keep PR verification strict
- repair the broken unit/storybook surfaces in the application codebase
- rerun PR verification after code regressions are cleared

## Execution split

This work should be delegated as child implementation issues with the exact failing surfaces and validation commands captured.

Recommended validation path for the implementation owner:

- `bun run test`
- `bun run test:storybook`
- `bun run test:coverage`
- rerun PR #592 verification after fixes merge/rebase

## Delegated implementation issues

- [[WOD-336 Fix unit + coverage regressions blocking PR verification]]
- [[WOD-337 Fix Storybook indexing regression blocking PR verification]]

## Notes

The local Paperclip workspace currently contains many unrelated dirty changes, so WOD-331 should avoid ad hoc repo edits here and instead route the exact failing implementation work to a clean execution issue/workspace.
