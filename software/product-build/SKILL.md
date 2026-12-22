---
name: product-build
description: Coordinate a new software product, major feature or redesign from a loose idea through planning, design, implementation and verification. Respect plan-only or prototype scope.
---

# Product build

Read repository instructions and inspect the existing product, routes, sample data, tests and design assets first. State the requested endpoint. Carry one real scenario through the following sibling files, opening each when relevant. Resolve conflicts in favor of the user's scope and project constraints. Work inline for small changes.

For existing work, read the latest accepted decisions and inspect the diff. Identify what must stay stable. Keep the following decisions proportional to the request. Skip unrelated phases for a narrow fix.

1. [Discover](../product-discovery/SKILL.md) the smallest useful outcome. Record assumptions and evidence.
2. [Map the experience](../workflow-design/SKILL.md) before styling. Compare structural alternatives. In the handoff state the count of new routes, including zero, and name reused surfaces. For a rethink, reconstruct the current flow first.
   - When the structure is uncertain or a redesign keeps repeating, [compare prototypes](../prototype-testing/SKILL.md) using the same task and data.
   - For optional providers or automation, [design the integration lifecycle](../integration-design/SKILL.md) before choosing extension points.
3. [Check engineering feasibility](../software-architecture/SKILL.md) and [risk](../secure-delivery/SKILL.md) early. Feed permission, latency, offline and provider constraints back into the flow.
4. For new visual work or a design critique, [choose a visual direction](../visual-direction/SKILL.md) grounded in the product and task. [Define the UI system](../interface-system/SKILL.md) on one representative task before multiplying screens. For routed or asynchronous UI, include applicable loading, empty, missing, denied and failed states in the plan. Build the recovery paths with the primary view and exercise them before handoff. Prototype the highest uncertainty first. For planning, finish with a concrete sketch, states, build order and acceptance checks. For prototypes, label simulated behavior.
5. For builds, implement one working path through storage and UI, then complete remaining requested paths. Run [verification](../product-verification/SKILL.md) against the original scenario after each meaningful slice. Fix failures at the stage that caused them.

6. For production changes, [assess release readiness](../release-readiness/SKILL.md) and define how to detect and contain harm.

Maintain a compact decision record in the response or existing project docs. Use one row per outcome with actor, trigger, surface, action, state change, failure recovery and proof. Update dependent rows when a choice changes. Flag orphan requirements and screens without a job. Reuse settled decisions across turns unless evidence changes.

Ask only about material forks you cannot resolve from context. Proceed with visible reversible assumptions. End at the requested deliverable with evidence, limitations and any pending decisions. A build request includes implementation. Deployment and real outbound actions need their own authorization.
