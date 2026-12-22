# Software development

For the full workflow, copy all seven folders listed below as siblings and invoke `$product-build`. Each specialist can also run independently.

## Try it

> $product-build Build appointment reminders in this app. Start with the current booking flow. Compare two ways to integrate WhatsApp, explain the page count, sketch the winning flow, then implement and test with a fake provider. Keep real sending off.

> $workflow-design Rethink this screenshot. Show the current path and two structurally different alternatives. Decide what to remove, move and keep. Plan only.

> $interface-system Audit the customer and invoice screens. Reuse existing controls, cut filler and fix mismatches. Check narrow and wide layouts.

## Choose a starting point

| Skill | Main decision |
| --- | --- |
| [product-build](product-build/SKILL.md) | Which work is needed from idea through verification? |
| [product-discovery](product-discovery/SKILL.md) | Whose problem matters and what would prove the solution works? |
| [workflow-design](workflow-design/SKILL.md) | Where do actions belong and how many screens earn their place? |
| [interface-system](interface-system/SKILL.md) | Which components, tokens and words make this coherent? |
| [software-architecture](software-architecture/SKILL.md) | How should this fit the language, data and repository? |
| [secure-delivery](secure-delivery/SKILL.md) | Who can do what and how do we prove isolation? |
| [product-verification](product-verification/SKILL.md) | What actually works and what could still fail? |

Use the coordinator for broad requests or invoke a specialist directly. For consistent routing in a team, optionally add this sentence to your existing AGENTS.md.

> For new products, substantial features and structural redesigns, follow .agents/skills/product-build/SKILL.md through the requested endpoint.

See the [worked WhatsApp decision](workflow-design/references/reminders.md) and [research notes](PRODUCT-RESEARCH.md). These instructions guide agent decisions. Actual enforcement depends on your tests, review and CI.
