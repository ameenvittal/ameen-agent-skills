---
name: secure-delivery
description: Model product security and privacy risks, design access controls and verify sensitive features such as multi-tenant data, messaging, webhooks and third-party integrations.
---

# Build controls into the flow

Trace sensitive data from collection through storage, processing, logs, backups and deletion. Identify actors, assets and trust boundaries. For each material risk record the invariant, enforcement location, negative test and residual risk. Consult applicable [OWASP ASVS](https://asvs.owasp.org/) requirements and current official provider guidance. Do not claim compliance from a checklist.

- Create an actor × action × resource matrix including other tenants, anonymous callers and revoked members. Enforce trusted identity, membership and object access server-side on reads, writes, exports and background work. Scope caches and files too. Verify denied operations have no side effects.
- Use maintained authentication and secret management facilities. Limit scopes, isolate credentials from clients and logs, support rotation and revocation. Apply session, CSRF, output encoding, parameterized query, upload and outbound destination controls where those boundaries exist.
- For OAuth bind authorization to the initiating session and intended workspace using the provider's supported flow. For callbacks verify authenticity using the official SDK or documented procedure before trusting input. Bind the event to the registered account, deduplicate and handle late events. Bound payload size, work and retries.
- For messaging, verify current provider rules and applicable consent requirements. Recheck eligibility, suppression, connection and cancellation at execution. Limit volume and cost. Record actor, outcome and safe correlation ID. Minimize content and identifiers in diagnostics. Define retention and deletion ownership.
- Test locally with synthetic identities and provider doubles. Cover revoked access, duplicate callbacks, malformed data and isolation between two workspaces. Inspect dependency changes and run available defensive checks. Document what still needs a sandbox or specialist review. Keep real messages, credential changes and production mutations outside tests.

## Include indirect access

Check sensitive fields in search results, counts, exports, notifications, error reports and analytics. Verify isolation after account switching and role removal, including cached screens and stale links. For integrations distinguish the installing admin, acting user and service identity. Record who owns active rules when the installer leaves. Verify that revoked credentials cannot be silently replaced with a broader identity.
