# ADR-0005 — Qualify fresh synthetic stores before runtime retirement

Status: Accepted for the migration design on 2026-12-12
Owner: Clausid maintainer
Issue: Not created. Direction approved in the migration request.
Verified against: `9ab9f21` for current behavior. [Implementation evidence](../rivet-migration-tracker.md) is pending.

This is an application migration with a fresh data boundary. Importing legacy installations
or running parallel writers would introduce identity, reconciliation and rollback obligations
outside the approved scope. Use new synthetic accounts and documents, independent origins,
credentials, namespaces, buckets, auth databases, queues and service ports. Never mount,
export, modify or delete existing stores. No customer cutover is authorized.

Use one server for development. Require three independent control-plane instances, one
persistent disk per instance, a shared S3-compatible bucket and multiple application nodes
for the single-region [self-hosted staging rehearsal](https://rivet.dev/docs/deploy/self-host/control-plane/).
Keep bounded PDF artifacts in Contract SQLite. The bucket belongs to Rivet storage.
Replication does not establish backup recovery or Better Auth availability.

**Proof.** M011 restores coordinated synthetic auth and actor data into a second empty
environment. M012 proves node loss, reconnect, independent auth recovery and known artifact
digests on staging. M013 requires recorded acceptance and equivalent replacement checks
before removing workerd and Cloudflare code. Preserve historical procedures. Revert a failed
retirement by restoring the previous software and checks against isolated fixtures. Never
point legacy software at Rivet data or discard newly acknowledged writes.

[Migration requirements and milestones](../rivet-migration-plan.md)
