# ADR-0003 — Keep Yjs for collaborative native documents

Status: Accepted for the migration design on 2026-12-12
Owner: Clausid maintainer
Issue: Not created. Direction approved in the migration request.
Verified against: `9ab9f21` for current behavior. [Implementation evidence](../rivet-migration-tracker.md) is pending.

Tiptap uses a Y.Doc, relative positions and Awareness for edits, passage anchors and named
cursors. Replacing them with ordered text snapshots would require a new merge and anchoring
algorithm. Rivet supplies execution and durable storage. Yjs continues to merge concurrent
document updates, consistent with the [Rivet collaborative editor guide](https://rivet.dev/guides/collaborative-text-editor/).

Use the authenticated gateway socket for draft snapshots, updates, acknowledgements and
cursors. The Contract actor validates on a disposable document, commits bytes, revision,
receipt and preview invalidation together, then updates memory and acknowledges. Rebuild
the live document from committed bytes on wake. Awareness stays transient. Imported PDF
annotations continue through their own revision and digest checks.

**Proof.** M001 and M006 demonstrate replay after an interrupted acknowledgement, concurrent
editing, explicit protocol recovery and access loss. M008 checks stale quotes and formatting
through approval. M009 verifies that freeze preserves the reviewed bytes.
See [collaboration](../collaboration-and-review.md) and [PDF negotiation](../pdf-negotiation.md).

[Migration requirements and milestones](../rivet-migration-plan.md)
