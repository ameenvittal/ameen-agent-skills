# Research and design decisions

This is a synthesis of public documentation and repository material. Product behavior below comes from published guides. I did not run the third-party suites or conduct live customer studies.

## Existing projects worth studying

| Source | What informed this pack |
| --- | --- |
| [PM Skills](https://github.com/phuryn/pm-skills) | Discovery and product strategy deserve their own pass before writing a feature brief. |
| [Superpowers](https://github.com/obra/superpowers) | Separate brainstorming, planning and tested implementation. Keep the workflow proportional to the request. |
| [GitHub Spec Kit](https://github.com/github/spec-kit) | Carry requirements into a technical plan and verifiable tasks. Here a single scenario row connects them. |
| [gstack](https://github.com/garrytan/gstack) | Product judgment, engineering review and QA ask different questions. Give each a distinct decision. |
| [Impeccable](https://github.com/pbakaus/impeccable) | Separate critique from visual polish. Check for generic styling and language on rendered screens. |

The original seven folders combined one coordinator with six independently useful decisions. Structural redesign belongs with workflow design because both allocate tasks to surfaces. Copy and component review belong together because both express intent. Security shapes the plan before code, while verification checks the result. No third-party suite is required.

## How products place capabilities

| Published behavior | Design inference | When to reconsider |
| --- | --- | --- |
| [HubSpot](https://knowledge.hubspot.com/send-whatsapp-messages-in-hubspot) supports WhatsApp from contacts, the inbox and workflows. | Separate one-off outreach, conversation and recurring automation. | A reminder-only app may need just one of these jobs. |
| [Shopify](https://shopify.dev/docs/apps/build/app-extensions) exposes app actions on resources such as orders. | Put an action on the object it changes even if another team installed it. | Cross-order work may deserve a queue. |
| [Slack](https://slack.com/help/articles/360057554553-Use-shortcuts-to-take-actions-in-Slack) offers shortcuts for apps and workflows with recent choices. | Make occasional commands available without permanent navigation. | Hidden shortcuts are weak as the only entry for a core task. |
| [Intercom](https://www.intercom.com/help/en/articles/7857898-build-inbox-automations-using-workflows) combines inbox actions with workflow rules and branching. | Let rules operate on the same objects people manage manually. | Fixed reminders may need only a simple schedule. |

Use [OWASP ASVS](https://asvs.owasp.org/) to identify applicable security checks and [WCAG 2.2](https://www.w3.org/TR/WCAG22/) to define accessibility checks. Record the criteria actually tested.

## Repeatable evaluation

Run the same prompt with and without the pack against the same checkout. Compare the paths and rendered outputs without telling reviewers which is which. Record missing evidence separately from failures.

- “Rethink expense approval. Managers open every report. Accounting needs exceptions explained.” Look for an explicit route count, fewer unnecessary opens, preserved evidence, enforced reasons and recovery after a stale approval.
- “Add an optional SMS provider to a multi-tenant scheduler.” Check whether a disconnected account, canceled appointment and duplicate event have safe outcomes. Reject a design that ends at connection.
- “Clean up invoices and customers.” Compare both views at narrow and wide widths. Check repeated intents use the same source component, copy conveys consequences and keyboard focus survives errors.
- “Change one button label.” Check that the agent avoids architecture work and unrelated redesign.

## Second review · what the first seven skills left implicit

This review brought the pack to ten skills. Three decisions benefit from separate instructions because they involve different evidence and can be requested independently. The other additions stay inside their existing specialists. These are design inferences from documentation and repository material, not comparative performance claims.

### Carry decisions into code

- [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD) emphasizes preserving decisions across stages. [OpenSpec](https://github.com/Fission-AI/OpenSpec) groups proposal, specification, design and tasks around a change. We carry a scenario through the work and track compatibility for existing users without requiring a document tree.
- [Addy Osmani’s engineering skills](https://github.com/addyosmani/agent-skills) treat review as a separate activity. Our architecture guide now asks for a diff review grounded in a reproducing case.
- [Anthropic’s frontend design skill](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) addresses intentional writing and design. Our review checks whether a label changes what someone can understand or do.

### Decide where work belongs

| Observed pattern | Decision to test |
| --- | --- |
| [GitHub Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/managing-your-views) can save filtered and grouped views. | Can a saved view remove a proposed page? |
| [Linear Triage](https://linear.app/docs/triage) supports deferral and resurfacing on new activity. | Does an exception have an owner and a reliable return condition? |
| [GOV.UK question pages](https://design-system.service.gov.uk/patterns/question-pages/) and [check answers](https://design-system.service.gov.uk/patterns/check-answers/) separate input from final review. | Can someone change an earlier answer without starting over or skipping a new dependency? |
| [GitHub Apps](https://docs.github.com/en/apps/using-github-apps/reviewing-and-modifying-installed-github-apps) distinguishes suspension, access changes and removal. | Which permissions and jobs survive a pause? |
| [Stripe idempotency](https://docs.stripe.com/api/idempotent_requests) specifies provider-specific key behavior and retention. | When can a request safely repeat? Verify the actual provider before transferring this pattern. |

### Test the result

- [GOV.UK moderated usability testing](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing) informed the neutral task and observation protocol in [prototype testing](prototype-testing/SKILL.md).
- [Storybook visual testing](https://storybook.js.org/docs/writing-tests/visual-testing) and [Playwright best practices](https://playwright.dev/docs/best-practices) inform complementary rendered and behavioral checks. [WAI dialog guidance](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) and [form notifications](https://www.w3.org/WAI/tutorials/forms/notifications/) cover focus and actionable errors.
- [Google SRE canary releases](https://sre.google/workbook/canarying-releases/) and [Web Vitals](https://web.dev/articles/vitals) informed rollout comparisons and the distinction between lab and field evidence.

### Additional evaluation

Try “Our invoice app needs optional accounting sync. Staff keep missing failures. Rethink it and plan the launch.” Compare against the [surface examples](workflow-design/references/surfaces.md) after the trial. Check whether the answer separates rejection from uncertainty, names a recovery owner, compares two paths on common data and specifies what stops rollout. Treat an agent exercise as a check of instructions only. Real usability and provider behavior still need observation.

### One-page trial · WhatsApp automation

A fresh agent received the coordinator and a request for a small, single-file WhatsApp automation interface. It chose one keyword rule and a simulated conversation. In Chrome the initial substring matcher replied to “Can I return an unopened box?” because the rule included “open”. A 1,000-character reply also pushed the desktop test field below the viewport. The preview updated before Save without identifying itself as a draft.

The revised prototype explained matches, bounded the scrollable conversation and added draft feedback and discard. A browser replay at 320, 390 and 1,380 CSS pixels checked near-misses, case, phrases, Arabic examples, long replies, discard, pause, local save and reload. This was a local interaction test. Live WhatsApp delivery, participant usability and the effect of revised instructions on future generations remain untested.

## Screen states and recovery

- [Carbon loading patterns](https://carbondesignsystem.com/patterns/loading-pattern/) informed the distinction between an initial skeleton, regional loading and progressive content.
- [GOV.UK page not found](https://design-system.service.gov.uk/patterns/page-not-found-pages/), [service unavailable](https://design-system.service.gov.uk/patterns/service-unavailable-pages/) and [error summary](https://design-system.service.gov.uk/components/error-summary/) informed separate recovery paths for broken links, outages and correctable input.
- [W3C status messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html) informed non-disruptive feedback for dynamic updates.
- MDN documents [resource concealment with 404](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/403) and [rate-limit handling](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429). Use the service contract to decide which details can be disclosed and when a retry is valid.

## Visual design review

[Anthropic frontend design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md), [Impeccable](https://github.com/pbakaus/impeccable) and [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) informed the separation between choosing a visual direction, critiquing a render and codifying reusable decisions. Compare directions with the same task and content so the comparison exposes hierarchy and density.

[Carbon typography](https://carbondesignsystem.com/elements/typography/overview/) distinguishes productive and expressive use. [Design Tokens Community Group](https://www.designtokens.org/tr/2025.10/format/) describes aliases between token values. [W3C contrast guidance](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) provides measurable checks for text. The examples in the system guide are illustrative choices.

### Second one-page trial · editable rules

A fresh agent used the ten-skill pack before the visual-direction addition. Given only the small standalone WhatsApp automation brief, it produced a rule list and a test chat. The first matching rule answered “Hello, are you open?” with only a greeting. Deleting the first record reassigned category icons and lost keyboard focus. Valid JSON with the wrong structure silently fell back to examples. The updated guidance targets these specific cases.

The reviewed local page added a separate state selector. Chrome checks at 320, 390 and 1,380 CSS pixels entered and exited 17 fixtures, retained the sample draft, and exercised rule creation, invalid keywords, deletion, focus, reload and retesting. Browser storage faults and offline mode were also injected separately. These checks do not establish real authentication, HTTP responses, provider behavior or the effect of the new skill on a future build.

### Third one-page trial · visual direction

The eleven-skill agent and the earlier ten-skill agent each received a fresh one-page WhatsApp automation brief. The new page kept the same list and adjacent chat, added visible edit icons and highlighted the matching keyword. It started with four rows instead of five. The first screen alone hid the cost of stacking the panels.

Chrome measurements below use CSS pixels from the document top to the test input. The controlled pass added a fifth Pricing rule to the new page. Counts match, but the rule text and fonts still differ.

| Viewport | Previous, five | New, four | New, five |
| --- | ---: | ---: | ---: |
| 390 × 844 | 1081 | 1044 | 1120 |
| 820 × 820 | 699 | 1034 | 1120 |

On the 390px screen two keyword summaries clipped with five rules. The mixed message “Hi, are you open?” selected the welcome rule. Pausing it left the old result displayed until retest. These observations motivate checks for content parity, intermediate widths, competing intents and stale results. No participants were involved and one generation cannot establish a causal effect of the skill.
