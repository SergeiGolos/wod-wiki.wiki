# Parser Module Separation: Syntax vs Semantics

**Status**: Planned (WOD-330)  
**Date**: 2026-05-13  
**Related**: [[domain-model]]

## Objective

Separate the parser module (`src/parser/lezer-mapper.ts`) into two focused concerns:
- **Syntax Facts** — what text structure exists  
- **Semantic Classification** — what that structure means in the domain

## Problem

The current `lezer-mapper.ts` conflates syntax and semantics in one module:

### What It Currently Does

1. Tree walking and metadata extraction (syntax)
2. Statement structure computation (syntax)
3. Metric type classification — deciding `100m` is distance vs quantity vs resistance (semantic)
4. Fragment merging logic (semantic)
5. Behavior hint generation (semantic)
6. Group semantics for child blocks (semantic)

### Why This is Shallow

Callers must accept many **domain-loaded decisions** that aren't really syntax decisions:

- Is `100m` a distance metric or a quantity pair?
- Does bare `lb` or `kg` imply resistance immediately?
- Should a `*` on a timer become a behavior hint at parse time?
- Should adjacent effort fragments merge before dialect interpretation?
- Should rounds expand into rep metrics now or later?

### Ripple Effects

If this complexity isn't cleaned up at the parser boundary, it leaks into:
- Dialect modules (must compensate for parser assumptions)
- Override and promotion rules (must decode parser decisions)
- Label generation (must reverse-engineer semantics)

**By the deletion test**: If `lezer-mapper.ts` is removed, the complexity doesn't vanish—it reappears across dialects and strategies. That means it's real value to preserve, but it should be concentrated behind clearer seams.

## Desired State

### Module 1: Syntax Facts Extractor

**File**: `src/parser/syntax-parser.ts`

**Responsibility**: Answer purely structural questions

**Input**: `EditorState` (Lezer tree)

**Output**: `SyntaxFacts` containing:
- Statement boundaries and metadata
- Primitive tokens (raw spans with types)
- Nesting relationships from indentation
- **No domain interpretation**

**Example SyntaxFacts shape**:
```typescript
type SyntaxFacts = {
  statements: SyntaxStatement[];
}

type SyntaxStatement = {
  id: number;
  line: number;
  meta: CodeMetadata;
  parentId?: number;
  primitives: SyntaxPrimitive[];
  childIds: number[];
}

type SyntaxPrimitive = {
  kind: 'number' | 'timer' | 'identifier' | 'quantity' | 'action' | 'text' | 'comment' | 'group_marker';
  raw: string;
  meta: CodeMetadata;
  extra?: Record<string, any>;  // e.g., { numberValue, rawUnit } for quantity
}
```

### Module 2: Semantic Classifier

**File**: `src/parser/semantic-classifier.ts`

**Responsibility**: Classify syntax into domain metrics

**Input**: `SyntaxFacts` (only, never `EditorState`)

**Output**: `ParsedCodeStatement[]` (same as current)

**Logic**:
- `quantity` primitive + unit token → RepMetric | ResistanceMetric | DistanceMetric based on unit or `@` marker
- `timer` primitive → DurationMetric with required/forced-count hints
- `action`, `text` primitives → corresponding metric types
- Merge adjacent effort fragments
- Map group markers to child grouping semantics

### Module 3: Stable Public API

`MdTimerRuntime.read()` remains unchanged:

```typescript
read(inputText: string): IScript {
  const state = EditorState.create({ doc, extensions });
  const facts = extractSyntaxFacts(state);
  const statements = classifyStatements(facts);
  return new WhiteboardScript(inputText, statements, []);
}
```

## Migration Path

### Phase 1: Extract Syntax Facts  
Extract tree-walking logic into `syntax-parser.ts` with `SyntaxFacts` types. No API changes yet.

### Phase 2: Move Classification Logic  
Create `semantic-classifier.ts` and move metric construction there. Test independently.

### Phase 3: Verify & Cleanup  
Ensure output is identical, verify no regressions, prepare for dialect work.

## Testing Strategy

### Syntax Facts Seam Tests
- Statement boundaries and nesting (various indentation patterns)
- Primitive token capture (position, raw text, type)
- No assertions about metric types

### Semantic Classification Seam Tests
- Number + unit → metric type decisions
- Behavior hint generation
- Fragment merging
- No assertions about grammar or indentation

### Integration Tests (Preserved)
- `extractStatements()` end-to-end (unchanged output)
- `MdTimerRuntime.read()` round-trip (byte-for-byte identical)

## Why This Unblocks Dialects

Once syntax facts are separated:

1. **Dialect modules** can consume normalized `SyntaxFacts` directly
2. **Unit parsing** can be configurable (don't parse unit semantics in parser; let dialect decide)
3. **Compositions** are possible without undoing parser assumptions
4. **Overrides** can operate on a clean interface

## Risks & Mitigations

| Risk | Mitigation |
|------|-----------|
| `SyntaxFacts` becomes too clever | Keep it durable; test at seam; avoid exposing parser details |
| Classification doesn't fully separate | Strict constraint: classifier takes only `SyntaxFacts`, never `EditorState` |
| Behavioral regression during refactor | Verify output byte-for-byte identical; use diff tests |
| Merging logic sits on border | Place all merges in classifier layer only; test there |

## Success Criteria

- [ ] `syntax-parser.ts` and `semantic-classifier.ts` are fully decoupled
- [ ] Classifier does not import grammar terms or `EditorState`
- [ ] `extractStatements()` output identical before/after
- [ ] Both modules have dedicated seam-based tests
- [ ] No new circular dependencies
- [ ] Architecture regression checks pass

## Effort Estimate

- **Phase 1** (syntax extraction): ~3 heartbeats
- **Phase 2** (classification): ~2 heartbeats
- **Phase 3** (stability + cleanup): ~1 heartbeat

**Total**: ~6 heartbeats for dialect-ready state.

---

See also: [[domain-model]], [[testing-architecture-plan]]
