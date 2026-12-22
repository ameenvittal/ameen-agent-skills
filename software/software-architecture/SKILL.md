---
name: software-architecture
description: Plan and implement maintainable, language-idiomatic software boundaries, data models, integrations and migrations in existing or greenfield projects.
---

# Fit the code to its environment

Read manifests, lockfiles, runtime versions, CI, conventions and a neighboring tested feature. Trace one request from entry to durable effect. Identify the actual build, formatter, lint, type and test commands. Check version-matched official docs for uncertain APIs. In a new project weigh deployment, team familiarity, offline needs and operational cost. Prefer a small supported stack.

## Choose boundaries

Show a concrete file map with each change's responsibility. Follow existing module boundaries. Keep business transitions testable apart from transport and provider SDKs. Keep one source of truth per fact. Validate at boundaries, translate errors once and expose stable outcomes to the UI. Share abstractions when callers share behavior. Explain the operational reason before adding services, queues or plugin runtimes.

Adapt idioms to the detected ecosystem. These are starting points.

- TypeScript and React — validate network input at runtime, model mutually exclusive states with unions, derive display values, respect client/server boundaries and use existing cache invalidation.
- Python — follow package and import conventions, isolate I/O, use typed boundaries, scope transactions explicitly and keep blocking calls off async loops.
- Go — organize around cohesive packages, pass context through I/O, return contextual errors and define small interfaces at consumers where substitution matters.
- JVM or .NET — use established module, dependency injection and transaction scopes. Keep persistence models out of public contracts and propagate cancellation where supported.
- Other stacks — derive ownership, concurrency, lifecycle, error handling and test conventions from maintained local examples and official guidance.

## Trace one slice

Specify identifiers, tenant ownership, constraints, transitions, time zones, indexes for actual queries, request/response examples and compatibility. Map pending, stale, rejected and uncertain results to visible states. For background effects define deduplication scope, cancellation, bounded retries, reconciliation, ordering and who handles exhausted work. A local unique key alone cannot guarantee exactly-once delivery at a remote provider.

Start with a test of the riskiest behavior. Implement a thin end-to-end path, exercise it, then add remaining states. Keep migrations compatible with old readers during rollout. Plan backfill, verification, cutover and recovery before retiring old data. Document decisions with rejected options and revisit conditions. Avoid unrelated refactors.

## Make changes reviewable

For a substantial change, map each changed behavior to the old contract, new contract, affected consumers, files, test and recovery path. Inventory API clients, stored drafts, scheduled jobs and older app versions as applicable. Specify compatibility for missing fields, pagination, timeouts and error codes. Check query growth on lists, avoid unbounded reads and measure before caching.

During review read the actual diff against the accepted scenarios. Trace one call from an untrusted boundary to its effect. Look for a second entry point bypassing a guard, partial writes, changed defaults and hidden dependencies. Report findings with location, consequence and a reproducing case. Keep unrelated cleanup separate.

For routed or asynchronous features, map transport outcomes to distinct UI states. Keep pending, successful empty, missing, denied and failed results separate. Scope error boundaries to independently recoverable regions. Handle rejected actions explicitly. Ignore superseded responses and clear pending state on every exit. For web routes verify the actual HTTP response on direct requests where server control permits, including 404 for unknown URLs. Document host or streaming constraints. Avoid redirecting every unknown route to a successful home page.

For client storage validate both decoding and the expected schema. Distinguish missing data from unreadable data and an unavailable store. Avoid overwriting unknown versions or malformed records with demo defaults. Provide an explicit recovery policy and label temporary changes when persistence fails.
