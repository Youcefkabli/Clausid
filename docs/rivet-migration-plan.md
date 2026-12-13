# Native Rivet migration and LiveStore removal

Status: Design accepted on 2026-12-12. Implementation planned.
Owner: Clausid maintainer
Issue: Not created. Scope approved in chat.
Verified against: `main` at `9ab9f21a6c0aa2ddcb02c4e9332b2f31bac6c57e` for the starting implementation

[Tracker and handoff](rivet-migration-tracker.md) · [Current prompt](rivet-migration-prompt.md) ·
[Decisions](decisions/README.md#native-rivet-migration) · [Target architecture](architecture.md#native-rivet-target)

## Outcome

A user on a self-hosted installation can open a workspace, collaborate, negotiate a PDF,
freeze exactly what they reviewed, sign and recover the evidence after a restart. Native
Rivet replaces both Durable Object runtimes after qualification. React reads authorized
views without LiveStore. Tiptap and Yjs retain document editing and named carets. The
Node.js gateway keeps Better Auth, all user writes and artifact delivery under server control.

Start with **fresh synthetic data only**. Leave existing installations, secrets, volumes,
buckets, accounts and documents untouched. No import, dual writing, customer cutover,
Rivet Cloud, OpenOrange, product redesign, new signing process or production release.
Maintain the current runtimes as comparison targets until M013. Leave the website independent.

## Acceptance map

Each row links a requirement to its owning design, the tasks that demonstrate it and
the evidence to collect. The [tracker](rivet-migration-tracker.md#task-state) owns results.
A linked test is a starting point. Run its relevant scenarios against the Rivet path.

| Requirement            | Decision and contract                                                                                                                    | Tasks            | Evidence required                                                                                                                                              |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RIV-001 Runtime        | [ADR-0001](decisions/ADR-0001-native-rivet.md), [actor ownership](architecture.md#native-rivet-target)                                   | M001, M002       | Pinned build, isolated boot, actor keys, sleep and restart results, capacity measurements                                                                      |
| RIV-002 Access         | [ADR-0004](decisions/ADR-0004-gateway-authority.md), [identity](identity-and-access.md)                                                  | M001, M003, M004 | [Account](../tests/account.spec.ts) and [workspace](workspace-lifecycle.md) cases, rejected grants, cross-account denial, revocation                           |
| RIV-003 Storage        | [ADR-0001](decisions/ADR-0001-native-rivet.md), [command transactions](contracts.md#rivet-command-and-storage-boundary)                  | M001, M004, M005 | [Stored records](../tests/records.test.ts), interrupted initialization, conflict, commit and replay traces                                                     |
| RIV-004 Collaboration  | [ADR-0003](decisions/ADR-0003-retain-yjs.md), [review and presence](collaboration-and-review.md)                                         | M001, M006       | [Connection](../tests/connection.test.ts), [presence](../tests/presence.spec.ts), two-client convergence and reload                                            |
| RIV-005 Browser views  | [ADR-0002](decisions/ADR-0002-react-views.md), [read channel](contracts.md#rivet-read-channel)                                           | M003, M007       | [Boundary fixtures](../tests/boundaries.test.ts), subscription ordering, rendered parity and dependency audit                                                  |
| RIV-006 Review and PDF | [ADR-0003](decisions/ADR-0003-retain-yjs.md), [PDF negotiation](pdf-negotiation.md)                                                      | M001, M008       | [Canvas](../tests/canvas.spec.ts), [anchors](../tests/review-anchors.test.ts), [rewrite corpus](../packages/pdf-engine/tests/rewrite.rs), real Wasm round trip |
| RIV-007 Signing        | [ADR-0004](decisions/ADR-0004-gateway-authority.md), [signing](signing-and-evidence.md)                                                  | M009, M011, M012 | [Workflow](../tests/workflow.spec.ts), independent preview, frozen, evidence and restored PDF hashes                                                           |
| RIV-008 Delivery       | [ADR-0001](decisions/ADR-0001-native-rivet.md), [invitation lifecycle](identity-and-access.md#invitation-lifecycle-and-failure-behavior) | M010             | Outbox and SMTP failure, replay, expiry, duplicate delivery and cleanup fixtures                                                                               |
| RIV-009 Recovery       | [ADR-0005](decisions/ADR-0005-fresh-stores.md), [recovery](persistence-and-recovery.md)                                                  | M011, M012       | [Persistence](../tests/persistence.spec.ts), paired inventory and isolated restore with independent witness                                                    |
| RIV-010 Deployment     | [ADR-0005](decisions/ADR-0005-fresh-stores.md), [qualification](runbooks/release-qualification.md)                                       | M002, M012, M013 | Local and CI results, staging failover record, maintainer decision, replacement gate comparison                                                                |

## Execution rules

One owner works on the first unfinished task. Each task requires its immediate predecessor
to be verified. Prepare only that task's execution prompt, with exact paths, fixtures and
commands appropriate to the then-current tree. Keep later tasks planned. If a check fails
or a dependency is unavailable, record the failure, retain the task and document recovery.

Apply these checks to every task in addition to the specific proof below.

- Run `pnpm check:local` and `pnpm check:changed`. Run every reported integration profile.
  Application changes require `pnpm check`, `pnpm test` and `pnpm build` through
  `pnpm verify`. Add `pnpm verify:pdf` for Rust/Wasm and `pnpm verify:ops` for operations.
  Shared tooling, protected dependencies and final qualification require `pnpm verify:all`.
  Use [the existing catalogue](enforcement.md). A narrower passing run cannot replace a required profile.
- Run new Rivet scenarios against a real isolated engine. Label runtime, revision, fixture,
  expected result and observed outcome. Until the shared gate exercises Rivet, provide
  separate reproducible commands and results. Keep browser suites serial with
  [isolated resources](runbooks/local-development.md). Include rendered UI and error-state evidence.
- Retain [server and client boundaries](contracts.md), shared Zod contracts, strict
  TypeScript and dependency rationale. Protected manifests, lockfiles, checks, instructions
  and CI changes require their own explicit scope and operator-enabled session under
  [agent policy](agent-hooks.md). Never set the approval switch from an agent.
- On failure isolate the candidate, stop only owned resources and keep evidence. Use
  the preceding verified build with its own fixtures. Never repoint a legacy runtime
  at Rivet storage. Before advancement record revision, results, rollback and remaining
  external checks in the tracker. These rules also apply to each task below.

## Task goals

### M001

**Prove feasibility on one machine.** Use the [M001 prompt](rivet-migration-prompt.md).
Compare disposable synthetic workerd and Rivet workloads. Pin compatible versions in the
experiment, prove commit ordering, grants, replay, real PDF processing and payload bounds.
Record thresholds before measuring Rivet. A failed mandatory case blocks M002.
Discard only the isolated experiment environment after preserving reproducible evidence.

### M002

**Boot the self-hosted stack.** Add the native registry, Node gateway, private auth and SMTP
wiring, isolated launch and stop commands, configuration validation and health checks.
Keep existing development defaults intact. Pin verified versions and document platform costs.
Test clean boot, restart with the same actor data, missing secrets, unavailable storage and
port collisions. Preserve the established startup gate. Stop the candidate on bootstrap failure.

### M003

**Establish the read and command boundary.** Implement the grant endpoint, private service
identity and schemas in the [read contract](contracts.md#rivet-read-channel). Use fixtures
until M004 supplies real membership. Test login, verification, reset, session expiry, exact
origin, refresh, unauthorized subscription, revoked access and denied direct commands.
If a view cannot be isolated, disable issuance and keep the migration blocked.

### M004

**Create and share workspaces.** Split account indexes and workspace ownership from
[Directory](../apps/worker/src/index.ts). Preserve server-generated IDs, same-request
reservation, pending visibility, owner checks and invitations. Model the first-document
reference now and connect it to M005 and M008 before exposing PDF setup. Inject failure
between reservation and readiness. Retry to one workspace and reject conflicting owners
or source digests. Keep incomplete reservations hidden and resumable.

### M005

**Persist a native Contract actor.** Port private records, draft creation, permissions,
serialized command execution and receipt tables. Stage updates, check draft validity and
commit bytes, revision, receipt and preview invalidation together. Test racing writes,
invalid bytes, duplicate IDs, storage failure and restart after commit before acknowledgement.
Rehydrate from SQLite and verify no uncommitted candidate reached the live document.

### M006

**Restore live editing and presence.** Route Yjs and cursors through the existing authenticated
gateway socket. Aggregate transient workspace activity in Presence and deliver authorized
rosters by subscription. Preserve activity leases, multi-tab behavior and private title
redaction. Test concurrent editing, lost acknowledgements, revoked access, stale sockets
and a protocol failure followed by a delayed retry handshake. Keep editing disabled during
that handshake. Ordinary disconnects still queue local edits. A failed recovery keeps local
text and pending IDs visible, with no false Saved status.

### M007

**Replace both LiveStore consumers.** Move the dashboard and contract page to validated
React SDK snapshots and events. Keep the public UI and current navigation. Verify
reconnection, malformed data, late responses, sign-out, role changes and same-revision
updates. Use recorded view fixtures for later signing states, then repeat with M009.
Remove LiveStore imports, bootstrap, packages and unused lockfile entries. Audit the web
bundle and dependency graph. Until M013, keep a React adapter for the original HTTP and
socket snapshots so the existing runtimes still pass their browser suites. Choose the
adapter once per deployment. Never switch backends after an error or reuse another
account's cached view.

### M008

**Restore review and PDF negotiation.** Integrate the existing Rust/Wasm engine and native
passage approval in the Contract actor. Exercise PDF setup, negotiated bytes, drawings,
partial multiline retries, stale digests and unsupported edits. Bind dirty comments to
their original passage across dismissal and reselection. Use one resolver for hover and
history, including multiline and ambiguous quotes. Test formatted native replacements and
the actual PDF output. A failed approval keeps the last artifact and open decision intact.

### M009

**Freeze, sign and verify evidence.** Keep privileged operations on the gateway and
revalidate them in Contract. Preserve the 15-minute preview and ten-minute fresh sign-in
rules. Race edits with freeze, replay signatures and reject outdated previews, mismatched
digests, wrong roles and missing consent. Check both native and imported contracts.
Compare preview, frozen and evidence PDF bytes, signer bindings and final status after
restart. Failed transitions leave the preceding authoritative state intact.

### M010

**Recover background work.** Use [Rivet Workflows](https://rivet.dev/docs/actors/workflows/)
and persisted outboxes for existing invitations and cleanup. Identify jobs by originating
operation and effect. Resume after crashes before dispatch and after SMTP acceptance.
Allow possible repeat mail without duplicating membership or signatures. Skip revoked or
expired invitations. Record attempts, bounded retry delays and operator recovery for
exhausted work. A blocked relay must leave inspectable pending work outside the write path.

### M011

**Rehearse coordinated recovery.** Quiesce synthetic writes, sockets and jobs, capture a
matched Better Auth database and actor inventory at one recovery point and restore into a
second empty installation. Include receipts, outboxes, drafts, negotiated and frozen bytes.
Reject missing actors, mismatched archives and digest drift. Recheck ownership, login,
pending edits, invitation retries and independent evidence hashes. Keep ingress closed
on failure. Document the new procedure without relying on Cloudflare bookmarks.

### M012

**Qualify a named self-hosted candidate.** Run `pnpm verify:all` and inspect CI at the
same revision. Use a separately authorized staging rehearsal with three control-plane
instances on independent hosts and disks, a shared bucket and at least two application
nodes. Fail one application node, then one control-plane instance in separate trials.
Measure reconnect, commit latency, memory and recovery against the recorded workload and
thresholds. Repeat the two-account workflow, external mail and M011 restore. Verify Better
Auth recovery independently. Require zero lost acknowledged edits, duplicate signatures,
unauthorized disclosures or changed frozen bytes. Record each failure and recovery in a
[named qualification record](templates/qualification.md). Keep M013 blocked by any
unresolved criterion or missing maintainer acceptance.

### M013

**Retire both Durable Object runtimes.** Require the signed-off M012 evidence and separately
authorized policy changes. Demonstrate equivalent Rivet browser, deployment dry-run,
auth schema, real Wasm round-trip and paired recovery checks alongside their predecessors.
Prove negative fixtures still fail. Only then remove workerd, Worker and Durable Object
bindings, Wrangler/D1 deployment paths and unused dependencies from active builds,
development, tests and CI. Preserve the maintained gate names, historical references and
old installations. Rerun `pnpm verify:all`, inspect CI and repeat candidate qualification
on the retirement revision before closure. Restore the previous software and gates if
coverage or behavior regresses. No production switch or data cleanup is part of this task.
