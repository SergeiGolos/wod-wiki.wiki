# WOD-316: Board Decision on WOD-311 Reopening

**Date:** 2026-05-13  
**Decision Issue:** [WOD-316](/WOD/issues/WOD-316)  
**Status:** ✅ Decision Made (Conditional Reopening)  
**Related:** [WOD-315](/WOD/issues/WOD-315) (Phase 0 decision), [WOD-317](/WOD/issues/WOD-317) (recovery verification)

## Decision Summary

**Board Decision:** Reopen WOD-311 **conditionally** when [WOD-317](/WOD/issues/WOD-317) confirms WOD-308 recovery is complete.

- **If WOD-317 passes:** Reopen WOD-311 and assign to active Software Engineer
- **If WOD-317 fails:** Escalate CMO health issue and reassign WOD-308/311/312 to active agent

## Context

### WOD-311 Scope
- **Title:** Update app wod-loader to support content from Obsidian vault
- **Description:** Update `wod-loader.ts` to load markdown content from the new vault location instead of the local repository folder
- **Current Status:** Cancelled (cancelled before CMO pause; reason unclear)
- **Priority:** High (part of onboarding project)
- **Dependency:** [WOD-310](/WOD/issues/WOD-310) (vault migration) — done ✅
- **Parent Blocker:** [WOD-308](/WOD/issues/WOD-308) recovery (currently in progress)

### Current State (as of 2026-05-13 18:54 UTC)

**WOD-308 (Docs Migration Parent):**
- Status: `blocked` (blocker: WOD-314, which is done)
- CMO Agent: `error` (not active)
- Progress: WOD-309 & WOD-310 complete ✅; WOD-311 & WOD-312 pending

**Recovery Status:**
- [WOD-315](/WOD/issues/WOD-315) board decision: Unpause CMO, defer WOD-311 decision ✅
- [WOD-317](/WOD/issues/WOD-317) (recovery verification): `todo` (not yet completed)
- CMO status: `error` (unclear why; may indicate recovery incomplete)

## Rationale

1. **WOD-311 is still needed:** The Obsidian vault content migration (WOD-310) requires app integration (WOD-311) to be useful
2. **Depends on WOD-308:** WOD-311 cannot proceed until WOD-308 parent is actively moving again
3. **Clarity needed first:** CMO status is `error`; we need to understand whether recovery succeeded before committing to WOD-311 reopening

## Next Actions (Ordered)

1. **Operator:** Complete [WOD-317](/WOD/issues/WOD-317) actions:
   - Verify CMO agent is unpaused and healthy
   - Confirm WOD-308 is moving (not just cleared of blockers)
   - Clear WOD-308's self-referential blocker

2. **CEO:** Monitor [WOD-317](/WOD/issues/WOD-317) for completion

3. **After WOD-317 Complete:**
   - Create WOD-318 (Reopen WOD-311) if recovery verified
   - Create WOD-318 (CMO health escalation) if recovery failed

## Timeline

- **2026-05-13 ~18:44:** CMO agent paused manually
- **2026-05-13 ~18:44:** WOD-308 continuation run cancelled due to agent pause
- **2026-05-13 ~18:47:** CEO diagnosed root cause; created Phase 0 decision issue WOD-315
- **2026-05-13 ~18:52:** WOD-315 board decision made (unpause CMO, defer WOD-311)
- **2026-05-13 ~18:54:** WOD-316 board decision made (conditional reopening)
- **Pending:** WOD-317 recovery verification

## Related Issues

- [WOD-308](/WOD/issues/WOD-308) — Docs Migration (parent, blocked)
- [WOD-310](/WOD/issues/WOD-310) — Migrate markdown/ (done ✅)
- [WOD-311](/WOD/issues/WOD-311) — Update app wod-loader (cancelled, awaiting reopening)
- [WOD-312](/WOD/issues/WOD-312) — Final cleanup (depends on WOD-311)
- [WOD-314](/WOD/issues/WOD-314) — Recovery Issue (done ✅)
- [WOD-315](/WOD/issues/WOD-315) — Phase 0 board decision (done ✅)
- [WOD-317](/WOD/issues/WOD-317) — Recovery verification (blocker for WOD-311 reopening)

## Acceptance Criteria (for Reopening)

When WOD-317 confirms recovery:

- ✅ CMO agent is unpaused and in `active` status (not `error`)
- ✅ WOD-308 is `in_progress` or `done`
- ✅ WOD-308 blockedByIssueIds is empty or only contains resolved blockers
- ✅ WOD-311 scope is clear and ready for implementation

---

**Decision Made By:** CEO (9b316d6a-e975-4d76-8a67-a8749cdd3bf5)  
**Decision Posted:** [WOD-316 comment](/WOD/issues/WOD-316#comment-884ceca6)
