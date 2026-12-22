---
name: release-readiness
description: Plan safe rollout, operational recovery and post-launch measurement for production changes, migrations or automated side effects. Use for launch readiness and release decisions.
---

# Prepare a release decision

Identify the change, affected population, owner, irreversible effects and last known good version. Inspect existing deployment, monitoring and incident procedures. Scale to impact. A local prototype needs no rollout machinery. A release plan grants no permission to deploy.

## Build the decision table

For each signal specify source, eligible population, time window, comparison group or baseline, minimum evidence, stop condition, owner and action. Use existing service objectives. Mark missing thresholds or owners as unresolved. Do not invent healthy numbers. A quiet dashboard with no eligible traffic is inconclusive.

- Product outcome — count distinct eligible tasks successfully completed divided by eligible tasks. Include abandoned starts. State exclusions and lag. A button click alone cannot establish completion.
- Harm — monitor duplicate effects, unauthorized actions, lost edits, accessibility regressions or complaints. For high consequence failures define an immediate containment path independent of aggregate rates.
- Service — compare errors, latency, saturation and queue age across comparable cohorts. Segment by client version or role where useful. Keep personal data and secrets out of events. Distinguish lab checks from real-user observations.
- Cost — estimate third-party calls per task, retry amplification and backlog drain time. Establish a bound or pause control for expensive effects.

## Rehearse recovery

1. Verify backups and restoration procedure for data changes. Check old and new readers against mixed versions. Separate additive changes from destructive cleanup.
2. Exercise the smallest useful cohort or a synthetic dry run. Compare against the previous version on equivalent traffic. Expand only after the relevant delayed effects can be observed. State when a flag can be retired.
3. Rehearse disabling new work, pausing consumers, isolating queued items, reconciling in-flight effects and restoring compatible code. Name what requires repair or a forward fix. Rolling back code cannot unsend a message.
4. Return a go, hold or conditional recommendation with tested evidence, unknowns and the next decision point. For a live issue prioritize containment and preserve diagnostic evidence. Keep external communications and production changes within explicit authorization.

Example — reminder delivery may look healthy while duplicates increase. Compare unique confirmed occurrences with eligible bookings after the delivery window. Track repeated sends separately. On confirmed duplicates pause dispatch, preserve pending records and reconcile provider receipts before any replay.
