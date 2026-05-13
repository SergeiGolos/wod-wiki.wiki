# Analytics Pipeline Unification — Implementation Plan

> **For Hermes:** Use subagent-driven-development skill to implement this plan task-by-task.

**Goal:** Collapse the two-pipeline analytics system (enrichment + projections) into a single `AnalyticsEngine` driven by a unified `IAnalyticsStage` interface with `enrich` and `project` phases, deleting the glue class `ProjectionSyncProcess`.

**Architecture:** Define `IAnalyticsStage` in `src/core/analytics/`. Refactor `AnalyticsEngine` to dispatch `enrich()` per segment and `project()` on finalize. Migrate all existing engines to the new interface. Simplify registration in `useWorkbenchRuntime.ts`.

**Tech Stack:** TypeScript, Bun (tests via `bun test`), React hooks, existing `IOutputStatement` / `IMetric` / `ProjectionResult` types.

---

## Prerequisite: How it works today

```
Pipeline A (enrichment):
  AnalyticsEngine.run(output) → IAnalyticsProcess.process(output)
    PaceEnrichmentProcess.process()
    PowerEnrichmentProcess.process()
    ProjectionSyncProcess.process()   ← bridges to Pipeline B
      └─ AnalysisService.runWorkoutProjections() + runAllProjectionsFromFragments()

  AnalyticsEngine.finalize() → IAnalyticsProcess.finalize()
    ProjectionSyncProcess.finalize()  ← returns IOutputStatement[] wrapping ProjectionResult[]

Pipeline B (projections) — called only via ProjectionSyncProcess:
  AnalysisService → IProjectionEngine
    RepProjectionEngine.calculateFromWorkout()
    DistanceProjectionEngine.calculateFromWorkout()
    VolumeProjectionEngine.calculateFromFragments() + calculateFromWorkout()
    SessionLoadProjectionEngine.calculateFromWorkout()
    MetMinuteProjectionEngine.calculateFromWorkout()
```

**`VolumeProjectionEngine` note:** It is the only engine that implements `calculateFromFragments` (per-exercise). This feeds through `AnalysisService.runAllProjectionsFromFragments()` which groups metrics by exercise via `Effort` metrics. This per-exercise path must survive in the new design.

**`IAnalyticsProcess.finalize()` note:** Currently declared in the implementations but NOT in the `IAnalyticsProcess` interface. Only `IAnalyticsEngine.finalize()` is on the interface. Task 1 will explicitly add it to `IAnalyticsStage`.

---

## Task 1: Define `IAnalyticsStage` interface and `ProjectionResult` re-export

**Objective:** Create the unified interface and move `ProjectionResult` to `src/core/analytics/` so all stages can reference it without cross-layer imports.

**Files:**
- Create: `src/core/analytics/IAnalyticsStage.ts`
- Create: `src/core/analytics/ProjectionResult.ts` (re-export from original location for now)

**Step 1: Create `IAnalyticsStage`**

```ts
// src/core/analytics/IAnalyticsStage.ts
import type { IOutputStatement } from '../models/OutputStatement';
import type { ProjectionResult } from './ProjectionResult';

/**
 * Unified analytics stage interface.
 *
 * A stage may implement one or both phases:
 * - enrich: per-segment metric derivation (called after each output)
 * - project: multi-segment aggregation (called on finalize with all outputs)
 *
 * Stages that implement neither are useless. An invariant check at
 * registration time will catch this in development.
 */
export interface IAnalyticsStage {
  readonly id: string;
  /** Per-segment enrichment. Called for every output statement. */
  enrich?(output: IOutputStatement): IOutputStatement;
  /** Multi-segment projection. Called on finalize with accumulated outputs. */
  project?(outputs: IOutputStatement[]): ProjectionResult[];
}
```

**Step 2: Create core-level `ProjectionResult` re-export**

```ts
// src/core/analytics/ProjectionResult.ts
/**
 * Re-exported from timeline for backward compatibility.
 * Future: move the canonical definition here.
 */
export type { ProjectionResult } from '../../timeline/analytics/analytics/ProjectionResult';
```

**Step 3: Verify TypeScript**

```bash
cd /home/serge/projects/wod-wiki/wod-wiki && bun x tsc --noEmit 2>&1 | head -30
```
Expected: same errors as before (no new ones).

**Step 4: Commit**

```bash
git add src/core/analytics/IAnalyticsStage.ts src/core/analytics/ProjectionResult.ts
git commit -m "feat: add IAnalyticsStage unified interface and core ProjectionResult re-export"
```

---

## Task 2: Refactor `AnalyticsEngine` to be the unified engine

**Objective:** Replace `IAnalyticsProcess`-based dispatch with `IAnalyticsStage`-based dispatch. `run()` calls `enrich()` then fires projection stages on accumulated history and pushes results to the tracker so metric cards update live after every segment. `finalize()` does a final projection pass and returns `IOutputStatement[]` for the completion summary.

**Live update design:** After each segment is processed by `enrich()` stages, the engine immediately runs all `project()` stages over the accumulated output history and calls `tracker.recordMetric()` for each `ProjectionResult`. This preserves the behavior of `ProjectionSyncProcess` — tracker cards update as each new segment completes.

**Files:**
- Modify: `src/core/analytics/AnalyticsEngine.ts`
- Modify: `src/core/contracts/IAnalyticsEngine.ts` — update engine interface

**Step 1: Update `IAnalyticsEngine` contract**

Clean break — drop `IAnalyticsProcess` entirely. Any file still importing it will fail the type-check in Step 3, which is the signal to fix it before moving on.

```ts
// src/core/contracts/IAnalyticsEngine.ts
import { IOutputStatement } from '../models/OutputStatement';
import { IAnalyticsStage } from '../analytics/IAnalyticsStage';
import { RuntimeStackTracker } from '../../runtime/contracts/IRuntimeOptions';

export interface IAnalyticsEngine {
  /** Register a unified stage */
  addStage(stage: IAnalyticsStage): void;
  /** Attach tracker for live per-segment card updates */
  setTracker(tracker: RuntimeStackTracker): void;
  /** Run enrichment on a single output, then fire live projection update */
  run(output: IOutputStatement): IOutputStatement;
  /** Final projection pass — returns analytics output statements for summary */
  finalize(): IOutputStatement[];
}
```

Also delete `src/core/contracts/IEnrichmentProcess.ts` — it was an alias for the now-deleted `IAnalyticsProcess`.

**Step 2: Rewrite `AnalyticsEngine`**

```ts
// src/core/analytics/AnalyticsEngine.ts
import { IAnalyticsEngine } from '../contracts/IAnalyticsEngine';
import { IAnalyticsStage } from './IAnalyticsStage';
import { IOutputStatement, OutputStatement } from '../models/OutputStatement';
import { MetricType } from '../models/Metric';
import { MetricContainer } from '../models/MetricContainer';
import { TimeSpan } from '../../runtime/models/TimeSpan';
import { RuntimeStackTracker } from '../../runtime/contracts/IRuntimeOptions';
import { ProjectionResult } from './ProjectionResult';

export class AnalyticsEngine implements IAnalyticsEngine {
  private stages: IAnalyticsStage[] = [];
  private outputHistory: IOutputStatement[] = [];
  private tracker?: RuntimeStackTracker;

  setTracker(tracker: RuntimeStackTracker): void {
    this.tracker = tracker;
  }

  addStage(stage: IAnalyticsStage): void {
    if (!stage.enrich && !stage.project) {
      console.warn(`[AnalyticsEngine] Stage '${stage.id}' implements neither enrich nor project — skipping.`);
      return;
    }
    this.stages.push(stage);
  }

  run(output: IOutputStatement): IOutputStatement {
    // Phase 1: enrich — per-segment metric derivation
    let current = output;
    for (const stage of this.stages) {
      if (stage.enrich) {
        try {
          current = stage.enrich(current);
        } catch (err) {
          console.error(`[AnalyticsEngine] enrich error in '${stage.id}':`, err);
        }
      }
    }

    // Accumulate segment outputs for projection
    if (current.outputType === 'segment') {
      this.outputHistory.push(current);

      // Phase 2: live projection update — runs after every new segment
      if (this.tracker?.recordMetric) {
        const projections = this._runProjections();
        for (const p of projections) {
          this.tracker.recordMetric('session-totals', p.name, p.value, p.unit);
        }
      }
    }

    return current;
  }

  finalize(): IOutputStatement[] {
    const projections = this._runProjections();
    const now = Date.now();

    const results: IOutputStatement[] = projections.map(p => {
      const metrics = MetricContainer.empty(`projection-${p.name}`).add(
        {
          type: MetricType.Label,
          image: p.name,
          value: p.name,
          origin: 'analyzed',
          timestamp: new Date(now),
        },
        {
          type: (p.metricType as MetricType) || MetricType.Metric,
          image: `${p.value} ${p.unit}`,
          value: p.value,
          unit: p.unit,
          origin: 'analyzed',
          timestamp: new Date(now),
        }
      );
      return new OutputStatement({
        outputType: 'analytics',
        timeSpan: new TimeSpan(now, now),
        sourceBlockKey: 'analytics-summary',
        stackLevel: 0,
        metrics,
      });
    });

    return results;
  }

  /** Run all project() stages over current output history. */
  private _runProjections(): ProjectionResult[] {
    const results: ProjectionResult[] = [];
    for (const stage of this.stages) {
      if (stage.project) {
        try {
          results.push(...stage.project(this.outputHistory));
        } catch (err) {
          console.error(`[AnalyticsEngine] project error in '${stage.id}':`, err);
        }
      }
    }
    return results;
  }
}
```

**Step 3: Type-check**

```bash
cd /home/serge/projects/wod-wiki/wod-wiki && bun x tsc --noEmit 2>&1 | head -30
```

**Step 4: Commit**

```bash
git add src/core/analytics/AnalyticsEngine.ts src/core/contracts/IAnalyticsEngine.ts
git commit -m "refactor: unified AnalyticsEngine with live per-segment tracker updates via IAnalyticsStage"
```

---

## Task 3: Migrate `PaceEnrichmentProcess` to `IAnalyticsStage`

**Objective:** Implement `enrich()` instead of `process()`. No `finalize()` needed.

**Files:**
- Modify: `src/core/analytics/PaceEnrichmentProcess.ts`

**Step 1: Rename `process()` → `enrich()`, drop `finalize()`**

The logic is unchanged — only the interface surface changes.

```ts
// src/core/analytics/PaceEnrichmentProcess.ts
import { IAnalyticsStage } from './IAnalyticsStage';
import { IOutputStatement } from '../models/OutputStatement';
import { MetricType } from '../models/Metric';

export class PaceEnrichmentProcess implements IAnalyticsStage {
  public readonly id = 'pace-enrichment';

  enrich(output: IOutputStatement): IOutputStatement {
    // ... same logic as current process() method, unchanged ...
    if (output.outputType !== 'segment' || !output.isLeaf) return output;
    // [copy existing pace calculation body here verbatim]
    return output;
  }
}
```

> Copy the body of `process()` into `enrich()` verbatim. Remove `finalize()`.

**Step 2: Type-check + test**

```bash
cd /home/serge/projects/wod-wiki/wod-wiki && bun x tsc --noEmit 2>&1 | head -20
bun test --testPathPattern='PaceEnrichment|analytics' 2>&1 | tail -20
```

**Step 3: Commit**

```bash
git add src/core/analytics/PaceEnrichmentProcess.ts
git commit -m "refactor: PaceEnrichmentProcess implements IAnalyticsStage.enrich()"
```

---

## Task 4: Migrate `PowerEnrichmentProcess` to `IAnalyticsStage`

**Objective:** Same pattern as Task 3 for the power enrichment.

**Files:**
- Modify: `src/core/analytics/PowerEnrichmentProcess.ts`

**Step 1: Rename `process()` → `enrich()`, drop `finalize()`**

```ts
import { IAnalyticsStage } from './IAnalyticsStage';
// ... same interface as PaceEnrichmentProcess above
export class PowerEnrichmentProcess implements IAnalyticsStage {
  public readonly id = 'power-enrichment';
  enrich(output: IOutputStatement): IOutputStatement {
    // [copy body of current process() verbatim]
    return output;
  }
}
```

**Step 2: Type-check**

```bash
cd /home/serge/projects/wod-wiki/wod-wiki && bun x tsc --noEmit 2>&1 | head -20
```

**Step 3: Commit**

```bash
git add src/core/analytics/PowerEnrichmentProcess.ts
git commit -m "refactor: PowerEnrichmentProcess implements IAnalyticsStage.enrich()"
```

---

## Task 5: Migrate projection engines to `IAnalyticsStage.project()`

**Objective:** Each projection engine implements `project(outputs: IOutputStatement[]): ProjectionResult[]`. They currently work on `IMetric[]` — extract metrics from outputs inside the stage, or pass a helper. Use a shared helper `extractMetrics(outputs)`.

**Files:**
- Create: `src/core/analytics/extractMetrics.ts`
- Modify: `src/timeline/analytics/analytics/engines/RepProjectionEngine.ts`
- Modify: `src/timeline/analytics/analytics/engines/DistanceProjectionEngine.ts`
- Modify: `src/timeline/analytics/analytics/engines/SessionLoadProjectionEngine.ts`
- Modify: `src/timeline/analytics/analytics/engines/MetMinuteProjectionEngine.ts`
- Modify: `src/timeline/analytics/analytics/engines/VolumeProjectionEngine.ts`

**Step 1: Create `extractMetrics` helper**

```ts
// src/core/analytics/extractMetrics.ts
import type { IOutputStatement } from '../models/OutputStatement';
import type { IMetric } from '../models/Metric';

/**
 * Flatten all metrics from a collection of output statements into a single array.
 * Preserves order. Used by projection stages to replicate the metric stream
 * that AnalysisService previously received from ProjectionSyncProcess.
 */
export function extractMetrics(outputs: IOutputStatement[]): IMetric[] {
  return outputs.flatMap(o => o.metrics?.resolve() ?? []);
}
```

**Step 2: Migrate `RepProjectionEngine`**

Add `IAnalyticsStage` import, implement `project()`, keep `calculateFromWorkout()` as the internal logic (called from `project()`):

```ts
// src/timeline/analytics/analytics/engines/RepProjectionEngine.ts
import { IAnalyticsStage } from '../../../../core/analytics/IAnalyticsStage';
import { extractMetrics } from '../../../../core/analytics/extractMetrics';
import { IOutputStatement } from '../../../../core/models/OutputStatement';
// ... existing imports ...

export class RepProjectionEngine implements IAnalyticsStage {
  public readonly id = 'rep-projection';      // NEW: IAnalyticsStage requires id
  public readonly name = 'RepProjectionEngine'; // keep for any existing references

  project(outputs: IOutputStatement[]): ProjectionResult[] {
    return this.calculateFromWorkout(extractMetrics(outputs));
  }

  calculateFromWorkout(metrics: IMetric[]): ProjectionResult[] {
    // ... existing logic unchanged ...
  }
}
```

**Step 3: Migrate `DistanceProjectionEngine`** — same pattern as Step 2.

**Step 4: Migrate `SessionLoadProjectionEngine`** — same pattern.

**Step 5: Migrate `MetMinuteProjectionEngine`** — same pattern.

**Step 6: Migrate `VolumeProjectionEngine`**

Volume has both `calculateFromWorkout` and `calculateFromFragments`. The `project()` implementation must run both paths and deduplicate (or prefer per-exercise when available):

```ts
project(outputs: IOutputStatement[]): ProjectionResult[] {
  const allMetrics = extractMetrics(outputs);
  const workoutResults = this.calculateFromWorkout(allMetrics);
  
  // Per-exercise path: VolumeProjectionEngine is the only engine needing this.
  // The AnalysisService groupByExercise logic must be inlined here.
  // See: AnalysisService.groupFragmentsByExercise() — copy that logic here.
  const exerciseResults = this._runPerExercise(allMetrics);
  
  // Prefer exercise-level results when available; fall back to workout-level
  return exerciseResults.length > 0 ? exerciseResults : workoutResults;
}

private _runPerExercise(metrics: IMetric[]): ProjectionResult[] {
  // Inline the groupFragmentsByExercise logic from AnalysisService:
  const grouped = new Map<string, IMetric[]>();
  let currentExerciseId: string | null = null;

  for (const metric of metrics) {
    if (metric.type === MetricType.Effort && typeof metric.value === 'string') {
      currentExerciseId = metric.value;
      if (!grouped.has(currentExerciseId)) grouped.set(currentExerciseId, []);
      continue;
    }
    if (currentExerciseId) grouped.get(currentExerciseId)!.push(metric);
  }

  const results: ProjectionResult[] = [];
  for (const [exerciseId, frags] of grouped.entries()) {
    // VolumeProjectionEngine.calculateFromFragments needs an Exercise definition.
    // Without exerciseService here, pass a minimal stub for the name.
    // The metadata.exerciseName is cosmetic — use exerciseId as fallback.
    const stubExercise = { name: exerciseId } as any;
    results.push(...this.calculateFromFragments(frags, exerciseId, stubExercise));
  }
  return results;
}
```

> **Note on ExerciseDefinitionService:** The full Exercise definition (muscles, level, etc.) was used for `metadata.exerciseName` only. The calculation itself only uses metrics. The stub approach is safe.

**Step 7: Type-check + tests**

```bash
cd /home/serge/projects/wod-wiki/wod-wiki && bun x tsc --noEmit 2>&1 | head -30
bun test 2>&1 | tail -20
```
Expected: existing tests pass, no new type errors.

**Step 8: Commit**

```bash
git add src/core/analytics/extractMetrics.ts src/timeline/analytics/analytics/engines/
git commit -m "refactor: projection engines implement IAnalyticsStage.project()"
```

---

## Task 6: Update `useWorkbenchRuntime.ts` to use unified registration

**Objective:** Replace the two-pipeline construction block with a single `createAnalyticsEngine()` factory call. Delete all `AnalysisService` and `ProjectionSyncProcess` imports.

**Files:**
- Modify: `src/components/workbench/useWorkbenchRuntime.ts`

**Step 1: Replace the analytics setup block**

Remove:
```ts
import { ProjectionSyncProcess } from '../../core/analytics/ProjectionSyncProcess';
import { AnalysisService } from '../../timeline/analytics/analytics/AnalysisService';
import { VolumeProjectionEngine } ...
import { RepProjectionEngine } ...
import { DistanceProjectionEngine } ...
import { SessionLoadProjectionEngine } ...
import { MetMinuteProjectionEngine } ...
```

And this block:
```ts
// Pipeline B: projection engines ...
const projectionService = new AnalysisService();
projectionService.registerEngine(new RepProjectionEngine());
...
engine.addProcess(new ProjectionSyncProcess(projectionService, runtime.tracker));
```

Replace with:
```ts
import { RepProjectionEngine } from '../../timeline/analytics/analytics/engines/RepProjectionEngine';
import { DistanceProjectionEngine } from '../../timeline/analytics/analytics/engines/DistanceProjectionEngine';
import { VolumeProjectionEngine } from '../../timeline/analytics/analytics/engines/VolumeProjectionEngine';
import { SessionLoadProjectionEngine } from '../../timeline/analytics/analytics/engines/SessionLoadProjectionEngine';
import { MetMinuteProjectionEngine } from '../../timeline/analytics/analytics/engines/MetMinuteProjectionEngine';
```ts
// --- in the effect body: ---
const engine = new AnalyticsEngine();

// Wire tracker for live per-segment metric card updates
if (runtime.tracker) {
  engine.setTracker(runtime.tracker);
}

engine.addStage(new PaceEnrichmentProcess());
engine.addStage(new PowerEnrichmentProcess());
engine.addStage(new RepProjectionEngine());
engine.addStage(new DistanceProjectionEngine());
engine.addStage(new VolumeProjectionEngine());
engine.addStage(new SessionLoadProjectionEngine());
engine.addStage(new MetMinuteProjectionEngine());

runtime.setAnalyticsEngine(engine);
```

> **Live tracker:** `setTracker()` wires the tracker into the engine. After each new segment, the engine runs all `project()` stages over accumulated history and calls `tracker.recordMetric('session-totals', ...)` for each result. Tracker cards above the timer update in real time as segments complete — same behavior as the deleted `ProjectionSyncProcess`.

**Step 2: Type-check**

```bash
cd /home/serge/projects/wod-wiki/wod-wiki && bun x tsc --noEmit 2>&1 | head -30
```

**Step 3: Commit**

```bash
git add src/components/workbench/useWorkbenchRuntime.ts
git commit -m "refactor: useWorkbenchRuntime uses unified AnalyticsEngine registration"
```

---

## Task 7: Delete dead code

**Objective:** Remove files that are no longer referenced.

**Files to delete:**
- `src/core/analytics/ProjectionSyncProcess.ts`
- `src/core/contracts/IEnrichmentProcess.ts` ← alias for the deleted `IAnalyticsProcess`
- `src/timeline/analytics/analytics/AnalysisService.ts`
- `src/timeline/analytics/analytics/AnalysisService.test.ts`
- `src/timeline/analytics/analytics/IProjectionEngine.ts`
- Update: `src/timeline/analytics/analytics/index.ts` — remove `AnalysisService` and `IProjectionEngine` exports

**Step 1: Verify no remaining imports**

```bash
grep -r 'ProjectionSyncProcess\|AnalysisService\|IProjectionEngine' \
  /home/serge/projects/wod-wiki/wod-wiki/src --include='*.ts' --include='*.tsx' -l
```
Expected: empty output (only the files being deleted).

**Step 2: Delete files**

```bash
cd /home/serge/projects/wod-wiki/wod-wiki
rm src/core/analytics/ProjectionSyncProcess.ts
rm src/core/contracts/IEnrichmentProcess.ts
rm src/timeline/analytics/analytics/AnalysisService.ts
rm src/timeline/analytics/analytics/AnalysisService.test.ts
rm src/timeline/analytics/analytics/IProjectionEngine.ts
```

**Step 3: Update `index.ts`**

Remove `AnalysisService` and `IProjectionEngine` exports from `src/timeline/analytics/analytics/index.ts`. Add `IAnalyticsStage` re-export from core:

```ts
// src/timeline/analytics/analytics/index.ts
export type { ProjectionResult } from './ProjectionResult';
export { VolumeProjectionEngine } from './engines/VolumeProjectionEngine';
export { RepProjectionEngine } from './engines/RepProjectionEngine';
export { DistanceProjectionEngine } from './engines/DistanceProjectionEngine';
export { SessionLoadProjectionEngine } from './engines/SessionLoadProjectionEngine';
export { MetMinuteProjectionEngine } from './engines/MetMinuteProjectionEngine';
```

**Step 4: Type-check + full test run**

```bash
cd /home/serge/projects/wod-wiki/wod-wiki && bun x tsc --noEmit 2>&1 | head -30
bun test 2>&1 | tail -30
```
Expected: no type errors, all remaining tests pass.

**Step 5: Commit**

```bash
git add -A
git commit -m "chore: delete ProjectionSyncProcess, AnalysisService, IProjectionEngine — pipeline unification complete"
```

---

## Task 8: Validate and update doctrine status

**Objective:** Mark the doctrine as `implemented`, verify the final file structure matches the plan.

**Step 1: Verify final file layout**

```bash
find /home/serge/projects/wod-wiki/wod-wiki/src/core/analytics \
     /home/serge/projects/wod-wiki/wod-wiki/src/timeline/analytics -type f | sort
```

Expected structure:
```
src/core/analytics/
  AnalyticsEngine.ts
  extractMetrics.ts
  IAnalyticsStage.ts
  PaceEnrichmentProcess.ts
  PowerEnrichmentProcess.ts
  ProjectionResult.ts

src/timeline/analytics/analytics/
  engines/
    DistanceProjectionEngine.ts
    MetMinuteProjectionEngine.ts
    RepProjectionEngine.ts
    SessionLoadProjectionEngine.ts
    VolumeProjectionEngine.ts
    VolumeProjectionEngine.test.ts
  index.ts
  ProjectionResult.ts
```

**Step 2: Update doctrine frontmatter**

In `~/Documents/captains-log/captains-log/Projects/wod-wiki/doctrine-analytics-pipeline-unification.md` change:
```yaml
status: proposed
```
to:
```yaml
status: implemented
```

**Step 3: Final build check**

```bash
cd /home/serge/projects/wod-wiki/wod-wiki && bun x tsc --noEmit
bun test 2>&1 | tail -10
```

---

## Notes

- No open questions. Clean break — `IAnalyticsProcess`, `IEnrichmentProcess`, `AnalysisService`, `ProjectionSyncProcess`, and `IProjectionEngine` are all deleted. Type-check after Task 2 will surface any stale references.
