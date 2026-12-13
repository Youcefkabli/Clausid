# ADR-0002 — Replace LiveStore with authorized React views

Status: Accepted for the migration design on 2026-12-12
Owner: Clausid maintainer
Issue: Not created. Direction approved in the migration request.
Verified against: `9ab9f21` for current behavior. [Implementation evidence](../rivet-migration-tracker.md) is pending.

The [browser store](../../apps/web/src/store.ts) currently serializes the dashboard and
contract view into an in-memory, client-only SQLite projection. Keeping this second copy
would require coordinating its lifetime with the new subscriptions. Durable offline browsing
and a separate local sync engine are outside this migration.

Use [Rivet React](https://rivet.dev/docs/sdks/react/) for read subscriptions. Keep the latest
validated snapshot in account-scoped React state. Preserve explicit missing, ready and invalid
outcomes, and surface transport errors separately. Refresh after reconnect, discard stale
responses and clear data on account switch or access loss. Keep Yjs pending edits separate.

M007 removes `@livestore/adapter-web` and `@livestore/livestore`, their unused dependency
closure, the store bootstrap and client-only materializers. Retain validation and the Astryx
layout. No browser database export is required.

**Proof.** Exercise the [view contract](../contracts.md#rivet-read-channel) with malformed
responses, late snapshots, same-revision signing changes, reconnect and sign-out. Confirm
read-only SDK behavior, dependency removal and rendered dashboard and Canvas parity.

[Migration requirements and milestones](../rivet-migration-plan.md)
