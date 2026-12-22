# Screen states and recovery

For each relevant route, panel and mutation, record the trigger, what stays visible, user-facing message, next action and proof of recovery. Use one shared pattern per behavior. Omit impossible states. A local synchronous demo needs no artificial wait.

## Choose the smallest affected area

| Condition | Treatment | Exit or recovery |
| --- | --- | --- |
| Initial fetch with predictable layout | Skeleton matching the actual rows, text or media footprint. Keep the heading and available controls real. | Replace regions as data arrives. Resolve to content, confirmed empty or actionable failure. |
| Background refresh | Keep authorized content and scroll position. Mark stale information if consequential. | Update in place or show “Couldn’t refresh” with a scoped retry. Clear sensitive content on context or access change. |
| Button action pending | Keep button width stable, label the operation and prevent duplicate submission. | Confirm the actual outcome, show correction or reconcile uncertainty. |
| Long operation | Use measured progress when known. Otherwise explain the current step. | Offer supported cancel, leave and resume, or check status. Never invent percentages or deadlines. |
| First use | Explain what belongs here and offer a permitted first action. | After creation show the resulting object. |
| No matches | Preserve the query and filters. State what was searched. | Clear filters or change the query. Avoid suggesting creation unless appropriate. |
| Invalid input | Place a specific correction by the field. For multiple errors focus a linked summary and associate each message with its control. | Keep valid entries, correct and resubmit. |
| Partial failure | Keep healthy regions interactive. Identify the affected panel or failed rows. | Retry just the failed reads. For bulk operations identify successes before retrying individual failures. |
| Offline or timed out | Describe what is known about connectivity, saved work and freshness. | Restore drafts where safe. Reconcile uncertain writes before resending. Never imply offline queuing without durable support. |
| Stale edit or conflict | Preserve the draft separately from the latest version. | Compare changes and reapply deliberately. Avoid silently overwriting another edit. |
| Broken asset | Reserve dimensions, use suitable fallback content and retain the accessible name. | Allow the main task to continue. |

## Design route-level screens

Keep a safe navigation path. Set a meaningful document title and heading. On client-side navigation orient keyboard and screen-reader users to the new screen. Avoid dead-end illustrations, raw exceptions and a lone Back button on direct entry.

- **Unknown URL or missing record (404).** Name the missing object only when safe. Example — “We couldn’t find this rule.” Offer “View all rules” using a valid destination. Do not infer deletion from absence. Distinguish a missing record from a failed lookup.
- **Expired session (401).** Explain that sign-in is required. Preserve permitted draft data, return to a validated internal destination and recheck access. Never automatically repeat the last write.
- **Access denied (403).** Show a genuine request-access path or a safe workspace switch where disclosure is allowed. Follow the service's concealment policy for private resources. Never expose a restricted title in breadcrumbs or metadata.
- **Rate limit (429).** Explain when the user can try again if known. Honor server retry instructions and avoid retry storms.
- **Unexpected failure (500) or render crash.** Isolate the failing subtree. Offer a working reset or safe destination. Show a safe support reference if available. Keep fallback rendering independent of the dependency that failed.
- **Unavailable service (503) or maintenance.** Describe what is unavailable and whether work was saved if known. Show a verified return time or working status link when available. Provide a lightweight fallback if the normal app shell cannot load.

## Loading and accessibility

Reserve the final layout at each breakpoint. Keep placeholders decorative, outside the tab order and hidden from assistive technology. Provide a single meaningful loading status when needed, separate from any busy subtree. Clear busy state on success, cancellation and failure. Avoid moving focus for background changes. Respect reduced motion and avoid flashing placeholders during fast loads. Stop indefinite skeletons with a bounded delay policy, useful waiting feedback and a recovery path. Never delay a real response to exhibit the skeleton.

## Worked example · automation editor

Opening a saved rule loads its fields and delivery history independently. If history fails, show “History unavailable” and “Retry history” in that region. Keep the editor and draft intact. If the rule lookup returns a confirmed 404, replace the editor with “Rule not found” and “View all rules”. If saving times out, keep the draft and offer “Check saved version”. Verify the server version before offering another save.
