# ADR-0001 — Run native Rivet Actors on self-hosted infrastructure

Status: Accepted for the migration design on 2026-12-12
Owner: Clausid maintainer
Issue: Not created. Direction approved in the migration request.
Verified against: `9ab9f21` for current behavior. [Implementation evidence](../rivet-migration-tracker.md) is pending.

The VPS binds workerd to one application volume. The Cloudflare adapter binds the same
domain to managed Durable Objects. Maintaining both and adding a third permanent deployment
would leave three runtime and recovery paths. A compatibility layer would retain the Durable
Object interface and its assumptions about storage and alarms.

Use one native RivetKit implementation on Node.js for development and self-hosted staging.
The target has no Rivet Cloud or OpenOrange dependency. A private Better Auth service keeps
SQLite, verified sessions and SMTP. Account, Workspace, Contract, Presence and Workflow actors
have separate responsibilities in the [target architecture](../architecture.md#native-rivet-target).
Account indexes never grant access. The Contract actor owns editing through signing.

[Actions can interleave](https://rivet.dev/docs/actors/actions/). Serialize each contract's
mutations through one command path. Use [actor SQLite transactions](https://rivet.dev/docs/actors/sqlite/)
for atomic writes, including receipts. Keep network calls outside transactions. Persist an
outbox entry with the originating change, then let a workflow process it. Handle a crash
between commit and dispatch by draining outstanding entries on wake and scheduled retry.

**Proof.** M001 exercises concurrency, restart and payload limits. M002–M006 and M008–M010
establish actor behavior. M012 and M013 control retirement under [ADR-0005](ADR-0005-fresh-stores.md).
Keep both original runtimes available until those gates permit removal.

[Migration requirements and milestones](../rivet-migration-plan.md)
