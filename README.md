# Ameen’s agent skills

Copy selected skill folders into `~/.codex/skills/` for personal use or into `.agents/skills/` in your project for repository use.

## Product development

For the full workflow, copy all seven folders listed below as siblings and invoke `$product-build`. Each specialist can also run independently.

### Try it

> $product-build Build appointment reminders in this app. Start with the current booking flow. Compare two ways to integrate WhatsApp, explain the page count, sketch the winning flow, then implement and test with a fake provider. Keep real sending off.

> $workflow-design Rethink this screenshot. Show the current path and two structurally different alternatives. Decide what to remove, move and keep. Plan only.

> $interface-system Audit the customer and invoice screens. Reuse existing controls, cut filler and fix mismatches. Check narrow and wide layouts.

### Choose a starting point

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

## Content creation

| Skill | Example request |
| --- | --- |
| [Research](content-research-strategy/SKILL.md) | Find three questions event organizers keep asking. |
| [Scriptwriting](content-scriptwriting/SKILL.md) | Turn today's work notes into a 45-second voice-over. |
| [Production](content-video-production/SKILL.md) | Plan the iPhone shots for this voice-over. |
| [Distribution](content-distribution-growth/SKILL.md) | Plan a week of releases across platforms. |
| [LinkedIn](linkedin-growth/SKILL.md) | Use $linkedin-growth to turn my notes into a founder post and a 30-second demo. |
| [X / Twitter](twitter-growth/SKILL.md) | Use $twitter-growth to write a standalone tweet and test whether a thread adds value. |

## Research behind the platform skills

The three supplied transcripts informed these workflows. The original transcripts stay outside the repository. Creator results are anecdotes, and example metrics and rehearsals are illustrative.

- [Lara Acosta on storytelling](https://www.youtube.com/watch?v=0ZVUVa4IFTw) informed the story and problem structures and the four-post experiment.
- [Lara Acosta’s positioning workshop](https://www.youtube.com/watch?v=L7a694gzKG4) informed the reader questions, proof selection and distinction between buyers and referrers.
- [Atif Hussain on X growth](https://www.youtube.com/watch?v=x8XZHd5OSP8) informed the account-relative comparisons, original post bank and profile review.

## GitHub skills reviewed

- [Content strategy](https://github.com/coreyhaines31/marketingskills/blob/main/skills/content-strategy/SKILL.md) and [social](https://github.com/coreyhaines31/marketingskills/blob/main/skills/social/SKILL.md) informed the distinction between search and sharing, and the reuse of one recording across platforms.
- [LinkedIn post writer](https://github.com/sergebulaev/linkedin-skills/blob/main/skills/linkedin-post-writer/SKILL.md) informed the separation of voice samples, firsthand stories and sourced facts.

## Example workflow

Ask $content-research-strategy to choose a question from real feedback. Use $content-scriptwriting and $content-video-production to prepare a rehearsal. Once the footage is available, ask $linkedin-growth for an organizer checklist and $twitter-growth for a developer test case. Use $content-distribution-growth to compare each release against its own goal.

## Platform guidance

- Consult [LinkedIn document help](https://www.linkedin.com/help/linkedin/answer/a519831) for upload requirements. The [X engagement playbook](https://business.x.com/content/dam/business-twitter/en/resources/downloadables/objective-playbooks/objective-playbook-engagement.pdf#page=12) offers copywriting guidance for ads. Test its brevity principle separately on organic posts.
