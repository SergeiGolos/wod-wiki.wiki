# WOD-308 Stall & Recovery Diagnosis

**Date:** 2026-05-13 (Follow-up to productivity audit earlier same day)  
**Diagnostic Issue:** [WOD-314](/WOD/issues/WOD-314) — Recover stalled issue WOD-308  
**Root Cause:** Assigned agent (CMO, `81f40947-2391-4fc0-87d5-d4ffef4af1d3`) is in paused status  
**Status:** Diagnosis complete; Phase 0 blocked pending board decision (WOD-315)

## Executive Summary

After WOD-308 was marked productive earlier on 2026-05-13, the assigned CMO agent entered paused status at 2026-05-13T18:44:46Z. This caused the next heartbeat to cancel mid-run, triggering Paperclip's stranded-work recovery. The recovery system correctly identified no forward progress and created WOD-314 (this recovery issue).

**Diagnosis Verdict:** This is **not a product bug**. The blocker is **operational: assigned agent is unavailable.** The system behaved correctly by moving the issue to `blocked` and creating a recovery path.

## The Stop Point

**Before:**
- WOD-308: `in_progress`, assigned to CMO agent
- WOD-309: ✅ done (Migrate docs/)
- WOD-310: ✅ done (Migrate markdown/)
- WOD-311: todo (Update app wod-loader)
- WOD-312: todo (Final cleanup)

**What Changed:**
- CMO agent status changed from `active` → `paused` at 2026-05-13T18:44:46.936Z
- Next scheduled continuation run for WOD-308 was cancelled due to agent pause
- Stranded-work recovery detected lack of forward progress
- Recovery issue WOD-314 created, assignee: CEO

**Current State:**
- WOD-308: `blocked` (moved from `in_progress`)
- WOD-309: ✅ done (unchanged)
- WOD-310: ✅ done (unchanged)
- WOD-311: ❌ cancelled (likely cancelled by CMO before pause; reason unclear)
- WOD-312: 📋 todo, unassigned (orphaned after WOD-311 cancellation)
- WOD-314: 🔄 in_progress → blocked (awaiting Phase 0 decision, now a recovery issue)
- WOD-315: 📋 todo (board decision: unpause vs. reassign + WOD-311 disposition)

## Classification of Non-Progressing Issues

| Issue | Status | Root Cause | Resolution |
|-------|--------|-----------|------------|
| WOD-308 | blocked | Assigned agent paused (real blocker) | Unpause CMO or reassign WOD-308 to active agent |
| WOD-311 | cancelled | Unknown (cancelled before pause) | Reopen + reassign, or defer as separate effort |
| WOD-312 | todo | Unassigned + depends on parent WOD-308 | Reassign to active agent pending WOD-308 parent resolution |

## General Product Rule

**Agent Pause Handling (Currently Missing):**

When an assigned agent is paused:
1. ✅ Move owned `in_progress` issues to `blocked` — Paperclip does this correctly
2. ⚠️ Create recovery issue pointing to agent pause as root cause — Partially done; recovery issue exists but doesn't distinguish "paused agent" from "product bug"
3. ❌ Auto-route owner to decision point (unpause or reassign) — Not yet implemented; currently requires manual recovery (this issue)

**Proposed Execution Semantics Update:**
- Document that agent pause is a first-class blocker (like missing approval or external dependency)
- When agent is resumed, wake blocked issues that depend on that agent
- Distinguish recovery-worthy issues (product bugs, malformed state) from operational holds (agent pause, maintenance windows)

## Three-Phase Recovery Plan

### Phase 0 (Immediate): Unblock the Named Tree
**Blocked on:** Board decision (WOD-315)

1. **Determine CMO pause intent:**
   - If intentional: document reason, reassign WOD-312 to active agent
   - If accidental: unpause CMO agent, let it resume WOD-308

2. **Reassign orphaned children:**
   - WOD-311: reopen + assign to implementer, or leave cancelled?
   - WOD-312: assign to active agent pending decision

3. **Fix WOD-308 blocking:**
   - Remove self-referential blocker (currently blocked by recovery issue WOD-314)
   - Add real blocker if applicable (e.g., agent pause, or clear if unpaused)

### Phase 1 (Documentation): Update Execution Semantics

Update `doc/execution-semantics.md` (Paperclip internal) to document:
- Agent pause as first-class blocker (similar to missing approval)
- Recovery paths for different blocker types (product issues vs. operational holds)
- Wake semantics when agent is resumed

### Phase 2 (Implementation): Automate Agent-Pause Detection

Implement in Paperclip control plane:
- Detect agent pause event
- Auto-move owned `in_progress` issues to `blocked` with clear annotation
- Wire unpause event → wake blocked issues
- UI: distinguish "waiting for paused agent" vs. other blockers

## Invariant Preservation

✅ **Productive work continues:**
- Unblocked issues (WOD-309/310 done) proceeded normally
- Blocked issues (WOD-308/312) are visible and clear about the blocker

✅ **Only real blockers stop work:**
- Agent pause IS a real blocker (agent cannot execute)
- System correctly moved issue to `blocked` instead of spinning in recovery

✅ **No infinite loops:**
- Recovery correctly stopped at operator decision point (pause intent)
- No recursive recovery of recovery issues

## Artifacts

- **Diagnosis Document:** This file
- **Plan Document:** [WOD-314 plan](/WOD/issues/WOD-314#document-plan) — Three-phase resolution
- **Board Decision Issue:** [WOD-315](/WOD/issues/WOD-315) — Awaiting pause intent + WOD-311 disposition
- **Comments:** Detailed analysis in [WOD-314 thread](/WOD/issues/WOD-314)

## Timeline

- 2026-05-13 ~13:00: WOD-308 marked productive (WOD-313 productivity audit)
- 2026-05-13 ~18:44: CMO agent paused manually
- 2026-05-13 ~18:44: WOD-308 continuation run cancelled due to agent pause
- 2026-05-13 ~18:44: Stranded-work recovery detected, created WOD-314
- 2026-05-13 ~18:47: CEO diagnosed root cause; created Phase 0 decision issue WOD-315
- **Pending:** Board decision on WOD-315 → Phase 0 execution

## Related Issues

- [WOD-308](/WOD/issues/WOD-308) — Docs Migration (parent, now blocked)
- [WOD-309](/WOD/issues/WOD-309) — Migrate docs/ (done ✅)
- [WOD-310](/WOD/issues/WOD-310) — Migrate markdown/ (done ✅)
- [WOD-311](/WOD/issues/WOD-311) — Update app loader (cancelled ❌)
- [WOD-312](/WOD/issues/WOD-312) — Final cleanup (todo 📋, unassigned)
- [WOD-313](/WOD/issues/WOD-313) — Productivity Review (done ✅)
- [WOD-314](/WOD/issues/WOD-314) — Recovery Issue (this recovery)
- [WOD-315](/WOD/issues/WOD-315) — Phase 0 Board Decision (pending)
