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

The seven folders combine one coordinator with six independently useful decisions. Structural redesign belongs with workflow design because both allocate tasks to surfaces. Copy and component review belong together because both express intent. Security shapes the plan before code, while verification checks the result. No third-party suite is required.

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
