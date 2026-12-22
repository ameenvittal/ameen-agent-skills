---
name: interface-system
description: Create or extend a design system, implement cohesive UI, remove generic AI styling and filler copy, or review component consistency.
---

# Establish the visual language

When creating or extending a design system, follow [the system contract](references/system.md) for concrete foundations, semantic roles, component behaviors and proof on a real screen.

Inspect adjacent screens, component imports, tokens, accessible primitives and brand assets. Identify what to reuse and where the same intent has drifted. For a new product, choose a direction grounded in its audience, working conditions and content. A queue for dispatchers needs scan density and stable columns. A first booking needs a readable sequence and clear commitments.

1. Compose the hardest representative view in grayscale with realistic longest values. Establish reading order, alignment grid, density, grouping, whitespace and dominant task. Test what remains visible at the smallest supported width. Reserve emphasis for decisions. On a public website establish the offer, actual product evidence and next action in the visitor's question order.
2. Define a small semantic token map using the project's mechanism. Cover surface, text, border, action, danger, focus, typography roles, spacing, radius and motion where needed. Record actual values or existing aliases. Test foreground/background pairs and reduced motion. Avoid introducing parallel theme systems.
3. Map each repeated intent to a canonical component and source path. Record variants, sizes, content limits and interaction states. Reuse native semantics. Extend a shared variant only when the behavior generalizes. Compare the same control side by side across screens. Match label, icon, height, padding, focus and loading behavior. Preserve form values on errors.
4. Write copy as a task. Replace “Unlock seamless communication” with “Send a reminder”. Replace “Something went wrong” with the known outcome and next safe action. Never assert a send failed when its status is unknown. Remove explanations that repeat headings, internal jargon, invented statistics and ornamental labels.
5. Challenge every status dot, pill, nested card, gradient, decorative icon, eyebrow, oversized heading and repeated CTA. State the information or hierarchy it adds or remove it. Use text for status even when color helps. Group with alignment and space before adding containers. Keep distinctive details that serve this product.
6. Render a representative flow with sparse, dense, error and loading data before scaling out. Inspect screenshots for clipping, competing emphasis and visual drift. Test keyboard, zoom, touch, long translations and relevant themes. Fix shared defects at the source and recheck consumers. Report unrendered states honestly.

## Detect drift before handoff

For an existing UI, produce a short comparison of the same intent across screens. Record component path, variant, token overrides and behavioral differences. A Save button that looks identical but allows repeated submissions is still inconsistent. Consolidate the shared behavior and preserve intentional differences. If the project has stories or a component gallery, add the missing high-risk examples there. Otherwise exercise actual screens.

Compare rendered states at identical viewport, font loading, theme, clock and fixture. Inspect changed regions before accepting a new baseline. Test long names, zero versus unknown amounts, localized dates, RTL when supported and focus after a modal closes. A screenshot cannot show whether the correct element received focus.

## Design beyond the populated screen

For asynchronous views, forms and routed screens, use [screen states and recovery](references/screen-states.md). Implement applicable skeletons, empty states, field and panel failures, not-found pages and service fallbacks alongside the primary view. Reuse the product's components and recovery actions. Render representative transitions, including how the user gets back to work.
