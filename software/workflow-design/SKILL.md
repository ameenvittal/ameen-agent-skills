---
name: workflow-design
description: Decide page count, navigation, button placement, feature discovery and plugin integration, or structurally rethink an existing interface.
---

# Design the workflow

Start from a task performed with realistic data. Trace current steps, context switches, repeated entry, waiting, hidden decisions and failure exits. With a screenshot, mark unseen transitions as unknown. Preserve useful habits and deep links.

## Compare structures

For open design decisions, sketch at least two materially different paths in plain text. Change the starting object, sequence, ownership, grouping or interaction model. Consider removing a step or automating it. Compare on the same scenario, including discoverability, effort for frequent users, reversibility, permission boundaries and narrow screens. Count steps only from explicit paths. Select a path and name the condition that would reverse the decision.

For a rethink, set color and type aside. Show before and after paths plus what moves, merges, disappears or stays, and why. If a second attempt repeats the same structure, challenge its first assumption and sketch from another user's starting point. Retain the original if it genuinely wins. Respect requests limited to polish.

## Allocate surfaces

- List objects and relationships in users' vocabulary. Group navigation by durable destinations. Give a task a route when it needs resume, deep linking, independent history, substantial work or its own audience. Tabs can preserve one object's identity. Use an inline field for local edits, a panel for comparison with context, a dialog for a short blocking decision. Avoid stacked dialogs. Derive the number of new routes from this inventory and distinguish reused views, overlays and states.
- For every important action specify actor, object, scope, exact label, position, visibility, enabled condition, feedback and next focus. A row action affects one item. Selection exposes bulk actions with a count. A page header can create a peer. Put submit near the point of commitment. Keep frequent actions visible. Separate destructive choices and show consequences. Explain resolvable disabled states.
- Map first discovery, everyday use, management and recovery separately. For integrations, compare native capability, an optional connector and an extensible plugin. Weigh who installs, who uses, independent lifecycle, existing extension points and maintenance. A single provider rarely needs a marketplace. Keep credentials with authorized owners. Surface actions where work happens, show status at the affected object and link to repair or request access. Preserve drafts through setup and recheck access on return.
- Sketch the chosen screen with realistic labels in reading order, including primary action and a failure. Walk through empty, populated, pending, partial, denied, disconnected and retry states where applicable. Specify mobile order, back behavior and keyboard focus. Hand off a route inventory, action placements and scenario traces.

For a worked integration decision see [the reminder example](references/reminders.md).

When deciding between saved views, queues, panels and routes, consult [surface choices and two worked layouts](references/surfaces.md). For each proposed destination name its entry point, primary decision and way back. Test whether a new user arriving via a deep link can identify their current workspace and object.

For a live editor, distinguish the draft being previewed from the saved configuration and the state actually in effect. Show what an edit or pause affects before commitment. Provide a route back to the saved version without retyping. On narrow screens check whether users can find and reach the test action when the preview stacks below the form.

For each relevant entry point trace cold load, direct link to a missing object, loss of access and a failed dependency. Decide whether the affected scope is a field, action, region or entire route. Name the real recovery destination and what draft, filter or selection survives. Separate fallback states from new navigation destinations.

When two panels support one repeated task, draw the round trip after the columns stack. Trace select → edit → test → correct with a realistic list length. If a growing list separates an action from its feedback, consider a contextual jump, a result linked to its source, an inline preview or a switch between views that preserves position. Provide a return path. Choose based on task frequency and screen space. Avoid forcing every action above the fold.
