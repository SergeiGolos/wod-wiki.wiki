# WOD-332 Phase 1 — Syntax Facts Extraction (2026-05-13)

Implemented a syntax seam in `src/parser/` to extract structure-only parse output from CodeMirror/Lezer without runtime/domain metric mapping.

## Code artifacts

- `src/parser/syntax-facts.ts`
  - Added pure type definitions:
    - `SyntaxFacts`
    - `SyntaxStatement`
    - `SyntaxPrimitive`
    - `SyntaxMeta`
- `src/parser/syntax-parser.ts`
  - Added `extractSyntaxFacts(state: EditorState): SyntaxFacts`
  - Maps grammar terms to structural primitive kinds:
    - `Duration -> timer`
    - `Quantity -> quantity` (`extra.numberValue`, `extra.rawUnit`)
    - `Action -> action`
    - `Text -> text`
    - `Lap -> group_marker`
  - Preserves source metadata (`line`, `columnStart`, `columnEnd`, offsets, `raw`)
  - Extracts indentation nesting via parent stack and emits `childIds`
  - Preserves existing nesting behavior where descendants appear in ancestor child lists
- `src/parser/syntax-parser.test.ts`
  - Added seam-focused tests for primitive mapping + metadata
  - Added nesting behavior test for `childIds` and `parentId`

## Validation run

- `bun test ./src/parser/syntax-parser.test.ts --preload ./tests/unit-setup.ts` ✅
- `bun run check:architecture-regressions` ✅ (as part of `check:architecture` chain)
- `bun run check:architecture` ❌ in this workspace due pre-existing `check:unused-exports` baseline drift (`+32` over allowed baseline), not caused by this slice specifically.
