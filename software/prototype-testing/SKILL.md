---
name: prototype-testing
description: Compare competing screen structures or test a proposed user journey before committing to implementation. Use for navigation uncertainty, repeated redesign loops and usability study plans.
---

# Test the interaction before polishing it

Name the decision and the evidence that would change it. Example — can a dispatcher reassign a late delivery from the queue without missing an access warning? If the problem is purely visual, use a visual comparison instead.

## Hold the task constant

1. Reconstruct the current experience as a baseline. Mark actual observations, inferred steps and unknowns. Record the starting screen, role, realistic fixture, intended outcome, costly mistake and recovery.
2. Vary a structural choice. Compare a queue with inline assignment against a detail workspace with next-item navigation. Keep typography, colors, data and available capabilities comparable. For each, draw the first viewport and the state after the decisive action. Show the selected record, primary action, secondary path and interruption handling.
3. Pick fidelity by uncertainty. Test labels and hierarchy with text or wireframes. Test focus, scrolling, back navigation and state persistence in an interactive prototype when scope permits. Use local fixtures and resettable state. Never send real messages or collect participant secrets. For a plan, include the sketches and procedure inline.
4. Write a neutral task without hinting at controls. “Mira called in sick. Make sure someone else covers her 3 pm stop and verify who owns it.” Avoid “Click Reassign”. Include a second task with an ineligible replacement or stale record.

## Compare evidence

For each path record first action, outcome, mistakes, backtracking, context lost, recovery and observed time if measured. Use the same starting conditions and alternate ordering across participants when possible. Keep user observations, automated checks and expert predictions in separate columns. Never fabricate participant reactions, timings or numerical confidence.

A destructive mistake outweighs a saved click. Among safe paths prefer clear discovery and low repeat effort. Check narrow screens and keyboard operation separately. If evidence is inconclusive, choose the reversible option and name the next observation needed. For a build request continue with the best supported choice unless a material decision requires input.

## Break a redesign loop

Compare the sequence of objects, decisions and actions before and after. If unchanged after a request to rethink, remove the current navigation from the sketch and start with the user's goal. Try moving the decision earlier, eliminating a handoff, deferring a rare question or changing the unit of work. Identify what disappears. If the pain actually comes from latency, missing data or business policy, address that cause instead of moving controls again.
