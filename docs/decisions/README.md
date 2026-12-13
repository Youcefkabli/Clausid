# Architectural decisions

## Native Rivet migration

The maintainer approved these design choices on 2026-12-12. The
[migration tracker](../rivet-migration-tracker.md) records implementation and qualification separately.

- [ADR-0001 — Native self-hosted Rivet](ADR-0001-native-rivet.md)
- [ADR-0002 — React views and LiveStore removal](ADR-0002-react-views.md)
- [ADR-0003 — Yjs collaboration](ADR-0003-retain-yjs.md)
- [ADR-0004 — Read grants and gateway authority](ADR-0004-gateway-authority.md)
- [ADR-0005 — Fresh synthetic stores and retirement](ADR-0005-fresh-stores.md)

## Recording decisions

Add `ADR-NNNN-short-name.md` when a change makes a consequential choice about persistence,
authorization, signing artifacts, deployment compatibility or a new dependency. Record status,
context, decision, alternatives, consequences, owning issue/spec and verification implications.

Do not invent historical approval. Existing choices are described in [architecture](../architecture.md)
and [dependency notes](../dependencies.md); new accepted decisions should link to their evidence.
