# Note Authoring Workflow Report

**Project:** wod-wiki  
**Date:** 2026-05-11  
**Focus:** Treat journal and playground note authoring as one workflow, while preserving the different execution scopes and list-view surfaces.

---

## Executive Summary

The current design already moves in the right direction:

- `JournalPage` and `PlaygroundNotePage` both use the same `NoteTemplate` / `Note Workspace` shell.
- `JournalPageShell` provides the inline journal execution/review flow.
- Playground notes currently route execution out to Tracker, which makes them feel like a separate authoring mode.
- Journals are date-keyed and visible in the journal list; playground notes are user-created scratchpads but are not first-class list-view citizens.

The main gap is not editor capability. It is **workflow consistency**:

1. authors need one mental model for "write a block here, run it there",
2. execution should adapt to page scope rather than forcing the user to decide too early,
3. playground notes and their results should be discoverable in list views alongside journals.

---

## What the Current System Already Does Well

### Shared note authoring surface
Both journal and playground notes already funnel through the same note-workspace layer:

- same editor pattern
- same content persistence layer in IndexedDB
- same execution/review primitives
- same section navigation patterns

That means the UX split is mostly in **routing and result handling**, not the core authoring surface.

### Journal already has the “append and run” idea
The journal workflow already supports writing a note for a date and storing workout content there. The helper `appendWorkoutToJournal()` shows the shape of a useful “add this to today” flow.

### Result linkage exists
Results already carry a `noteId`, and the journal list already groups results by date. So there is a foundation for surfacing more note types if the list layer is expanded.

---

## The Desired Workflow, Reframed

What you described can be modeled as a **single authoring workflow with execution routing rules**:

### 1. Journal and playground are equivalent authoring surfaces
They should both allow:

- drafting blocks
- running blocks
- reviewing results
- moving content into a dated journal when needed

The difference is not “what can I do here?” but “where should the resulting run live?”

### 2. Execution follows scope rules
A block should be executed according to where it lives and whether it can run in-place:

- **Runs within page scope** → execute directly in the current note context
- **Cannot run in page scope** → offer a fallback:
  - run in a new playground, or
  - append to today’s journal note to be run there
- **Future-dated blocks** → should not stay inert; they should be runnable directly in a new playground, since they are not meant to be bound to today’s journal session yet

### 3. The user should not have to decide too early
A good workflow lets users author first and choose persistence/execution destination at the edge:

- write
- click run
- system proposes the right container
- user can override when needed

That is much closer to a note authoring assistant than a rigid form workflow.

---

## Recommended Workflow Model

I think the cleanest model is to treat every authored block as having two dimensions:

### A. Ownership
Where does this content belong?

- `journal` — date-bound session log
- `playground` — ad hoc scratchpad / experimentation
- future categories later, if needed

### B. Execution scope
Where can the block actually run?

- `inline` — can run inside the current page
- `deferred` — must be moved or copied into a runnable container
- `future` — date is in the future; should be staged in a playground instead of being buried in today’s journal

This gives you a simple rule engine:

| Situation | Recommended action |
|---|---|
| Block runs fine in current page | Run here |
| Block cannot run in current page | Offer “Run in Playground” or “Add to Today’s Note” |
| Block is from a future date | Open/create a new playground and run there |
| User wants permanence | Add to today’s journal note |

---

## Suggested UX Flows

### Flow 1: Normal inline run
1. Author block in journal or playground.
2. Click run.
3. If it is executable in place, run immediately.
4. Show results in the same workflow.

### Flow 2: Block needs a different scope
1. User runs a block.
2. App detects it cannot run in the current page scope.
3. Present two primary options:
   - **Run in Playground**
   - **Add to Today’s Note**

This is the most important decision point in your request.

### Flow 3: Future-dated block
1. Block is encountered in a future date context.
2. Do not force it into today’s journal immediately.
3. Create or open a playground dedicated to that future block.
4. Let the user run it there, optionally promoting it later into today’s note.

That keeps future work exploratory instead of accidentally polluting the present-day log.

---

## How Playground Notes and Results Should Appear in List Views

You called out a missing filter option here, and I agree this needs explicit design.

### Problem
Right now, list views appear to be optimized around:

- journal dates / results
- collections
- global search

But playground notes are an important authoring artifact and should be filterable as a class of note, not hidden behind generic search.

### Recommendation: make playground a first-class filter dimension
List views should support at least these item categories:

- Journal notes
- Playground notes
- Results
- Collections / workouts

### Suggested filter affordance
Use a small segmented filter or chip row in the list query organism:

- `All`
- `Journal`
- `Playground`
- `Results`
- `Collections`

If you want to preserve the current URL-driven model, this can be encoded as:

- `?type=playground`
- `?type=journal`
- `?type=result`
- `?type=collection`

Or, if you want richer composability:

- `?types=journal,playground,result`

### Why this matters
Without this, playground notes remain second-class and hard to discover. With it, the authoring workflow becomes inspectable:

- “Show me all scratchpad notes I created this week.”
- “Show me all notes that actually produced results.”
- “Show me playground work that might belong in today’s journal.”

That is exactly the kind of workflow alignment you asked for.

---

## Data/Model Implications

### 1. Normalized note identity
Today there is already a composite `category/name` pattern in IndexedDB. That is good. The next step is to make the list layer treat category as a first-class discriminator, not just storage metadata.

### 2. Result-to-note linkage
Results should continue to point back to the originating note, but the list layer should understand whether the origin was:

- a journal note
- a playground note
- a collection/workout source

### 3. Playground results as list items
If playground notes are filterable, their results should also be filterable by origin category. That avoids the current mismatch where results are visible, but the note that produced them is not surfaced as a distinct list object.

---

## Practical Product Recommendation

If I were simplifying this into a concrete product direction, I’d make three moves:

### Move 1: unify journal/playground authoring semantics
Treat them as the same editor, same block model, same action bar.

### Move 2: add an execution destination chooser only when needed
The chooser should appear only when a block cannot execute in-place or when the user is working with a future date.

### Move 3: introduce a note-type filter in list views
Make playground notes, journal notes, and results filterable first-class items.

That gets you to a much more coherent wiki-style editing workflow without adding unnecessary UI surface.

---

## Open Questions

These are the questions I’d resolve before implementation:

1. Should a playground note always be ephemeral, or can it be promoted into a journal note?
2. Should “Add to Today’s Note” copy the block, or move it?
3. Should future-dated blocks create a new playground automatically, or prompt first?
4. In list views, should playground notes appear in a separate section or as a filterable mixed feed?
5. Should results be tied only to origin note type, or also to the execution destination?

---

## Bottom Line

The user workflow you want is less about adding new editing power and more about **making note scope explicit**:

- journal = dated record
- playground = flexible execution staging area
- list views = discoverability layer for both
- future blocks = playground first, not dead-ended in today’s journal

That is the alignment point for a streamlined wiki-style editing experience.
