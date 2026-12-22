---
name: product-verification
description: Verify product behavior before handoff or release through task walkthroughs, UI and accessibility checks, automated tests and rollback planning.
---

# Verify from the user's starting point

Build a matrix of scenario, fixture, expected visible result, durable effect, forbidden effect and evidence. Use realistic synthetic data. Trace each requested outcome to at least one check. Mark planned, passed, failed and blocked separately.

1. Start at the normal entry point without a deep link. Find the action by its label, complete it, refresh, return and confirm persistence. Switch roles. Try cancellation, back, repeated submit, timeout and recovery. Check for duplicate effects. Distinguish evaluator walkthroughs from real user testing.
2. Run project-native checks including focused domain tests, integration tests at storage and provider boundaries and an end-to-end critical path when available. Use controlled clocks for schedules. Exercise concurrent edits and late responses. Compare baseline failures before attributing regressions.
3. Render narrow and wide screens with empty, crowded and failed data. Inspect screenshots for clipped text, obscured actions, shifting layout, inconsistent components and accidental filler. Verify tab order, visible focus, dialog return, accessible names, error announcement, zoom, contrast and non-color signals against [WCAG 2.2](https://www.w3.org/TR/WCAG22/). Automated checks cover only part of this.
4. Check relevant performance on representative data, query counts and degraded networks. Compare against project budgets or report measured baselines. For releases identify rollout scope, migration compatibility, failure indicators, owner, pause mechanism and recovery. Include queued work and irreversible external effects.
5. Fix scoped defects and rerun affected checks. Report commands, actual results, evidence paths, outstanding risks and a release recommendation. Treat data exposure, lost work and unintended sends as blockers. A passing build cannot establish usability. If execution is unavailable provide reproducible checks and state what remains unverified.

## Check the second visit

Repeat the task with existing records, stale tabs and a different permission level. Exercise direct URLs, Back, refresh, interrupted setup and return after session expiry. Verify empty, filtered-empty and permission-denied results lead to distinct next steps. For web automation use isolated fixtures, accessible role/name locators and observable results. Avoid fixed sleeps. Confirm that visible success matches durable state and that retries cannot hide intermittent failures.

For a reported defect, reproduce it first where possible, isolate the smallest failing case, add a regression check and verify adjacent paths after the fix. Record any inability to reproduce instead of guessing at a cause.

For interactive previews, test a near-miss as well as a match. Change the rule with the sample still present, check the explanation, discard, save a different state and reload. At maximum permitted input length, confirm the result remains readable and the next action stays reachable without traversing the entire output. Check vertical displacement as well as horizontal overflow. For offline demos, verify that simulated actions produce no external requests.

## Exercise fallback states

Use deterministic fixtures or local request interception on affected routes. Delay the first read, resolve to data and then to zero results in separate runs. Fail a refresh with content visible, fail one panel, and navigate away before a delayed response arrives. Confirm stale responses cannot replace newer data. Check skeleton geometry, reduced motion, focus, status announcements and removal of busy indicators on every exit.

Open an unknown URL and a missing record directly and through navigation. Check title, heading, HTTP status where applicable and a working exit without browser history. Exercise expired sessions, denied access, offline, rate limiting, conflicts and server failures where supported. Trigger the actual recovery control and verify preserved drafts, restored content and absence of duplicate writes. Record which transitions ran and which were simulated or untested.

For state coverage requests classify each case as reachable in the build, simulated at a named boundary, inapplicable with a reason or still untested. If asked to demonstrate unreachable service states in a standalone prototype, isolate clearly labeled fixtures from normal data. Verify entry, visible consequence, accessible recovery and preserved work. A fixture that dismisses a banner cannot prove server recovery.

For editable collections remove the first and last items, then check remaining identities, selection, focus and the empty-state action. With browser persistence try unavailable storage, malformed JSON, valid JSON with the wrong shape and a rejected write. Verify failures are visible and the original unreadable data survives. Reopen and compare actual persistence with the UI promise.

For design comparisons capture untouched first views, then repeat with equivalent content at the same viewport and scroll origin. Check intermediate widths on both sides of layout changes. Measure the document position of the key control (bounding rectangle plus scroll offset), count clipped meaningful labels and follow a keyboard round trip. A page can fit horizontally while its main workflow becomes harder to reach. Distinguish measured results from predictions about users.
