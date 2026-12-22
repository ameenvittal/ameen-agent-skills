---
name: integration-design
description: Design an optional integration, plugin or automated provider action across installation, daily use, permissions, delivery, disconnection and removal.
---

# Design an integration from both sides

State who installs, who configures rules, who acts, who receives the effect and who can repair failures. Check the existing provider model, plan entitlements, tenant boundaries and official API version before committing to capabilities.

## Choose the smallest boundary

| Situation | Candidate | Cost to check |
| --- | --- | --- |
| One essential first-party action | Native action | Can the product work during provider failure? |
| Optional external account with its own lifecycle | Connector with adapter | Who owns tokens, support and removal? |
| Existing extension contract or independent publishers | Plugin using declared capabilities and extension points | How are versions, review, isolation and removal handled? |
| Similar providers with divergent semantics | Shared intent and explicit capability checks | Which actions lose meaning if generalized? |

Separate UX packaging from code loading. A user can install an optional connector without executing third-party code. For actual third-party code prefer an established sandbox, scoped APIs and revocable permissions. Avoid granting host process access.

## Place the controls

Map discovery → setup → first success → repeat use → recovery → removal. At the moment of need show what connection unlocks. Retain the draft and a safe internal return target. If the user lacks rights, offer a request path where supported. Keep account management with owners. Put the actual action on the relevant object or workflow. Show which account will act before commitment. Route replies or exceptions to an owner.

Separate three state machines. A connected installation can have a paused rule and an uncertain past delivery.

| Scope | Example transitions | User consequence |
| --- | --- | --- |
| Installation | Absent → authorizing → connected → revoked or suspended → reconnected or removed | Identify affected workspaces and rules. Revalidate permissions on return. |
| Rule | Draft → validated → enabled → paused → retired | Preserve edits, show why activation is blocked, preview impact before resuming. |
| Execution | Scheduled → claimed → accepted → confirmed, failed or unknown | Distinguish provider acceptance from the actual outcome. Expose a safe next step. |

Define each transition's actor, server guard, durable record and visible feedback. State what happens if a user changes accounts during setup. Prevent old jobs from silently moving to a new account.

## Prove safe recovery

Use the provider's documented limits for deduplication, event ordering, retry windows and status lookup. Scope identifiers to tenant, installation and logical operation. Recheck authority immediately before execution. On an ambiguous outcome, reconcile before retry. If reconciliation is impossible, surface uncertainty for review. Do not promise recall for work already accepted.

Test two tenants, expired connection mid-draft, a late callback after removal, repeat clicks, cancellation while queued and a provider timeout after acceptance. On uninstall stop future dispatch, invalidate access, clean up subscriptions, explain retained records and apply the agreed deletion policy. Reconnection must expose pending work and let authorized users decide whether stale work remains valid.

## Explain why a rule fired

For configurable triggers, define a positive example, a close non-match and an ambiguous case before implementing. Make the match policy visible beside the input. A keyword “open” may match “OPEN?” yet accidentally fire on “unopened” with substring matching. Pick semantics suited to the task and languages. Consider punctuation, phrases, overlapping conditions and multiple matches. Show which condition fired or why execution was skipped. Use the same evaluator for preview and execution when both exist. Label any approximations.

When more than one rule can match, test a single input containing both a broad and a specific intent. Explain the winner and how ties resolve. Decide whether specificity, explicit priority, clarification or multiple actions best fits the risk. Avoid silently using incidental list order. After a rule changes, distinguish historical results from current predictions and make retesting easy.

Exercise the priority decision with a broad cue and a task-specific cue in both orders. Disable the winning rule while its result is still visible. Verify that the UI distinguishes that historical result from what would happen now. A highlighted word explains the chosen match but cannot prove the priority policy fits the user's goal.
