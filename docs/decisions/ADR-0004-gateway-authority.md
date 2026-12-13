# ADR-0004 — Separate browser reads from privileged operations

Status: Accepted for the migration design on 2026-12-12
Owner: Clausid maintainer
Issue: Not created. Direction approved in the migration request.
Verified against: `9ab9f21` for current behavior. [Implementation evidence](../rivet-migration-tracker.md) is pending.

A single gateway for all traffic would forego direct subscriptions. Unrestricted actor
clients would place write authority in the browser. Use the [two channels](../contracts.md#rivet-read-channel)
with the same verified identity and server-owned permissions.

The Node.js gateway validates Better Auth sessions, origin and request schemas. It issues
short-lived read grants for specific existing resources. Actors authenticate callers
and recheck current access for each read and delivery. A scoped token limits reachability.
[Actor permissions](https://rivet.dev/docs/actors/permissions/) must independently reject
browser commands, including calls made outside the React UI. Keep service credentials private.

Only the gateway accepts user mutations, including collaborative edits, presence activity,
sharing, review decisions, preview, freeze, signatures and artifact requests. The authoritative
actor validates each operation again. Internal workflow calls use a separate service identity
with only the operations they require. No workflow can consent or sign for a person.

**Proof.** M001 and M003 must demonstrate a read grant cannot mutate, create a resource,
access a second account or keep receiving data after revocation. M004–M009 verify current
membership, role filtering, session refresh and signer freshness along both paths.

[Migration requirements and milestones](../rivet-migration-plan.md)
