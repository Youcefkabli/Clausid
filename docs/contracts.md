# Clausid contract surface

Status: Living reference with a separately identified migration target
Owner: Clausid maintainer
Verified against: `9ab9f21` for existing boundaries. Rivet interfaces are planned.

The [shared module](../packages/contracts/src/index.ts) owns public schemas. Parse external
JSON before relying on these types. A type argument on `response.json<T>()` is not a parser.
The [engineering record](clausid-engineering-tracker.md) covers existing checks.
The [migration tracker](rivet-migration-tracker.md) owns evidence for the new contracts below.

## Rivet read channel

**Target for M001, M003 and M007.** These interfaces are planned. The existing application
still uses LiveStore. See [ADR-0002](decisions/ADR-0002-react-views.md) and
[ADR-0004](decisions/ADR-0004-gateway-authority.md).

1. The browser requests `POST /api/actor-grants` at the Clausid origin. The discriminated
   body selects `dashboard` without an account ID, `workspace` or `presence` with a
   `workspaceId`, or `contract` with a `contractId`. Use existing UUID rules. Derive
   identity from the verified Better Auth session. Check exact origin, current membership
   and resource existence. Never create an actor on behalf of this read.
2. Return a non-cacheable response containing `actorId`, `token` and `expiresAt` (epoch
   milliseconds). Limit the grant to the authenticated subject and requested actor and
   view. Start with the current socket refresh bound of 120 seconds or the remaining
   session lifetime, whichever is shorter. Keep credentials in
   memory, out of URLs, logs and projections. Resolve the endpoint from deployment config.
   Require a verified actor-side identity binding. A client parameter claiming a role or
   account ID has no authority. M001 must prove the binding with the pinned SDK.
3. The React SDK subscribes to `viewChanged` invalidations before fetching `getView`.
   The event carries only the granted view kind. Read results pair the kind with the
   existing summaries and workspace lists for the dashboard, workspace details and
   parties for a workspace, a filtered contract view or the participants snapshot.
   Define shared Zod unions and derive public types from them. Keep private rows and
   service credentials server-side. Emit only after commit for durable changes.
4. For each grant, allow one read in flight. Coalesce invalidations during a read and
   refetch before publishing a superseded response. Discard late results after any
   account, grant or resource change. Resnapshot on reconnect and after successful
   commands. Keep the existing dashboard refresh as a fallback until M007 proves
   cross-actor invalidation for access and listing changes. On the Rivet path, poll
   through the same scoped read if a refresh is needed.
5. Reject lower contract revisions and regressions from frozen or terminal states.
   Changes to signer progress or membership can share a draft revision. Refresh them
   from the current authorized snapshot. Keep Yjs bytes, pending IDs and edit acks
   on the gateway channel alone. An SDK event can never mark draft text as saved.

For each connection, action and outbound delivery, check the subject, allowed view, expiry
and current resource access. Filter signer views and participant documents separately per
recipient. Reject all browser actor writes and administrative operations, including attempts
to invoke gateway commands directly. On expiry stop delivery and obtain a fresh grant.
On revocation unsubscribe, clear sensitive view state and surface access loss. Preserve the
existing unsaved-text recovery behavior for a still-open editor. Sign-out disposes the
session's subscriptions and client state.

Preserve missing, ready and invalid view outcomes. Malformed successes and unknown events
must not update a view. Show a protocol error and require an explicit retry. Keep HTTP
status errors and cancellations distinct. Use the existing 401, 403 and concealed 404
semantics. Validate SDK and internal actor results as well as public HTTP responses.

## Rivet command and storage boundary

Preserve the user-facing HTTP command and artifact routes, request schemas, origin checks,
error categories and socket frames documented below. Use the gateway for all user writes,
including workspace activity, document updates, cursor messages and privileged decisions.
Only authenticated backend callers can invoke internal mutation actions. Recheck identity,
membership, provider authority and fresh signing eligibility at the owning boundary.

Serialize mutations per contract across asynchronous validation and recheck revision and
digest witnesses at commit. Write each edit's bytes, receipt, revision and invalidation in
one transaction before publishing or acknowledging. Recover a lost acknowledgement by
replaying the same ID. Keep account-scoped review receipts and reject conflicting payloads.
During explicit retry, keep the editor read-only until the new writable state is validated.
Ordinary brief disconnects retain the existing tab-local queue.

Commit review decisions together with the artifact they affect. Freeze copies the reviewed
PDF. Persist the frozen version, signer set and invitation outbox atomically. Deliver outside
the transaction. Preserve all existing input and artifact limits. The new runtime uses
fresh synthetic stores under [ADR-0005](decisions/ADR-0005-fresh-stores.md). Existing
deployment backup and migration instructions apply only to their named runtimes.

## Representation rules

- Workspace/contract request IDs are UUIDs. Better Auth account IDs are opaque strings, not UUIDs.
- Request emails normalize to lowercase. Response emails are validated without changing casing.
- JSON omission and explicit `null` are different representations. Older workspaces can omit
  metadata; document/project/first-contract fields also have legitimate nullable variants.
- Numeric revisions/times are finite nonnegative integers. Times such as createdAt are epoch
  milliseconds; signedAt/frozenAt/decision times are producer timestamp strings.
- SHA-256 values are 64 lowercase hex characters. Base64 is checked before binary decoding.
- Output objects accept additional fields but return only the declared consumed shape. Output
  parsing does not trim, coerce or add invented defaults. Unknown message kinds are rejected.
- Schema validation establishes representation, not membership, authorization or atomicity.

## Identity and access

The public Worker obtains `{id,email,name,createdAt,expires}` from the private session service.
The actor checks current membership for its own operation. Contract roles are owner/editor/signer;
workspace roles are owner/member. The provider is the workspace creator. These role spaces are
not interchangeable. See [identity and access](identity-and-access.md), requirements ACCESS-001–004.

A verified account may still lack access. Missing object/member operations deliberately return
unavailable responses. HTTP 401 means no valid verified session; 403 is an explicit forbidden
operation; 404 may hide an unavailable object. Signing can return 428 for an old sign-in.

## Workspace requests and responses

| Surface                  | Input / result                                                     | Important rules                                                                             |
| ------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| `setupWorkspace`         | requestId, name, optional slug/project/document, description, team | Name 1–160; description ≤500; team 1–39, deduplicated; creator cannot invite self           |
| `workspaceDocument`      | name, base64 data                                                  | `.pdf` name ≤255; decoded application upload ≤1 MiB                                         |
| `workspaceSchema`        | id/name/description plus optional metadata                         | Preserve nullable slug/project/documentName/firstContractId; role/timestamps can be omitted |
| `workspacesSchema`       | workspace array                                                    | Each item is parsed; no new pagination or undocumented list-size limit                      |
| `customizeWorkspace`     | nonempty partial selection of explicit supported fields            | Assignee must be a current party; labels capped at 20 by the actor                          |
| `workspacePartiesSchema` | role, parties, invitations                                         | Party IDs are opaque account IDs; invitations are emails                                    |
| `workspaceAccessSchema`  | optional workspaceId, canManage                                    | UI capability is advisory; route/actor rechecks authority                                   |
| `invitationAckSchema`    | email                                                              | Manual invitation success is JSON, not an unvalidated void result                           |

Producer: public `route` and `workspaceSharing`; consumers: main dashboard, setup wizard,
workspace customization and parties dialog. Initialization reserves identity before exposing a
ready workspace; retries keep the same identity and source digest. See [workspace protocol](workspace-lifecycle.md).

Valid older workspace:

```json
{ "id": "a558c04c-a055-4c69-8a49-b7226e141416", "name": "Services", "description": "", "project": null, "firstContractId": null }
```

A response with `firstContractId: 3` is invalid. Absence of `createdAt` is not invalid simply
because newly created workspaces now emit it. Changing a workspace display status does not freeze
or sign a contract.

## Contract view and listing

`summarySchema` requires id, title, status and role. Optional fields are workspaceId, owner,
assignee, team, createdAt, updatedAt and hasSignatures. The listing is `summariesSchema`.
`partySchema` is `{id,email}`. The owner/editor/signer filtering in `Contract.#view` is authoritative.

`contractViewSchema` extends the summary with:

| Field             | Shape                             | Absence/null meaning                             |
| ----------------- | --------------------------------- | ------------------------------------------------ |
| revision          | nonnegative integer               | Required                                         |
| sourcePdf         | name, positive page count, digest | Omitted for native drafts                        |
| negotiatedPdf     | digest                            | Omitted until a negotiated artifact exists       |
| threads           | native thread array               | May be omitted, including filtered signer views  |
| outline           | outline correction array          | May be omitted                                   |
| annotations       | PDF annotation array              | May be omitted, including filtered signer views  |
| editors / invites | party arrays                      | Required; filtered views may return empty arrays |
| version           | id, digest, canSign, signers      | Required nullable; null means no frozen version  |
| version.signers   | email, signedAt                   | signedAt is nullable until that signer signs     |

A Draft with `version: null` is valid. Missing version, wrong status/role or a numeric editor
email is invalid. Do not manufacture an empty version to make a response parse.
Producer: `Contract.#view`; HTTP mutation/read routes and socket state share that view. Consumers:
contract page, dashboard listings, current capability/permission rendering and projections.

## Native edit and review protocol

Native drafts additionally support `link` marks with an absolute HTTP/HTTPS/mailto `href` and
`textStyle` marks with an optional/null `color` from the fixed [Canvas palette](canvas-design-plan.md).
The browser and Worker use the same palette and URL rules. Worker draft validation checks mark
attributes on a disposable document before persistence and acknowledgement. Existing unmarked
drafts retain their representation. These marks travel in existing Yjs updates, without a new
HTTP endpoint. Private PDF parsing retains the attributes for color and URI-annotation export.

The [Canvas assignments](canvas-design-prompts.md) and [tracker](canvas-design-tracker.md) own
selection-toolbar, inline-comment and rendered qualification evidence. Comment payloads continue
to use the native anchor or PDF quote/location/displayed-digest contracts below.

`clientMessage` is an edit or presence discriminated union. An edit carries UUID id and base64
update (≤350,000 characters). Presence carries uint32 clientId/clock and nullable JSON cursor.
The actor additionally bounds the envelope (360,000 characters), cursor JSON (1,200 characters)
and accepted encoded draft (524,288 bytes). These are different representations and limits.

`reviewRequest` is `{requestId,change}`. Changes include add/reply/decide/outline. A native
anchor contains start/end Yjs relative-position base64 (≤256 characters each) and a quote
(1–800 characters). Replacement text is ≤800. Source text must still match on approval.
Limits are 120 threads, 240 total native replies and 500 outline corrections.

The account-scoped receipt binds request ID and payload digest. Same ID/same payload returns
current state; same ID/different payload is 409. Bytes, receipt, revision and preview invalidation
commit together. See [collaboration](collaboration-and-review.md), COLLAB-001–004.

## Server messages

| Discriminator | Required fields                              | Interpretation                                     |
| ------------- | -------------------------------------------- | -------------------------------------------------- |
| state         | contract; optional base64 draft              | Authorized workflow view and native state snapshot |
| edit          | id, revision, base64 update                  | Accepted update, not an arbitrary UI command       |
| ack           | id, revision                                 | Durable receipt for a pending update               |
| presence      | uint32 clientId/clock; nullable object state | Transient awareness                                |
| error         | message                                      | Operating failure                                  |

Producer: `Contract.#send/#broadcast/#publish`. Consumer: `connectContract`. Unknown discriminators,
wrong field shapes and invalid binary updates must not reach the live document. The pilot validates
an entire state message and stages its binary update before publishing either part.

A valid ack is `{"type":"ack","id":"opaque-update-id","revision":4}`. A string revision or
unknown type is a protocol failure. Output IDs mirror current producer representations; request
validation still requires the original UUID input rules. Do not replace endpoint-specific inputs
with the looser output compatibility schema.

## PDF proposal protocol

`pdfTextBlockSchema` contains zero-based page/block, text, a two-number baseline and optional
font_size from Rust. `pdfTextBlocksSchema` is its array. The public query page is one-based.

`pdfAnnotationAction` is add/visibility/reply/decide. Add can contain text, replacement or markup;
it may carry quote/location/displayedDigest/requestId. Markup has a tool and 2–256 normalized
points. A replacement identifies block, expected nonempty text and replacement (both ≤800).
The persisted edit adds zero-based page and Unicode scalar offset; the actor computes the offset
from exact source text, not a browser's UTF-16 selection index.
The optional display `location` instead records PDF baseline x/y and a UTF-16 text-layer offset
for locating the visible quote. It is a presentation witness, not a persisted rewrite offset.

There are 60 annotations and 120 total PDF replies. Source range overlap with an approved edit
is 409; stale displayed digest is 409; ambiguous/unsupported target is 422. Failed approval does
not commit a decision or overwrite negotiated bytes. See [PDF negotiation](pdf-negotiation.md), PDF-001–005.

## Preview, freeze and signature protocol

`previewContract` carries revision and 1–20 unique normalized signer emails. It returns
`previewSchema: {id,digest}`. It stores exact selected bytes, signer set and a 15-minute expiry.
`freezeContract` carries previewId and must match the current unexpired revision-bound preview.

`signContract` requires versionId, 64-hex digest, name (1–120 trimmed), consent true and consent
version `1`. The actor supplies account/email/time itself. `signatureSchema` records those values
with the frozen version. A repeated matching signature does not append another record. Freshness
is ten minutes. See [signing](signing-and-evidence.md), SIGN-001–005.

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Draft: edit / review / preview
  Draft --> Awaiting_signatures: freeze reviewed bytes
  Awaiting_signatures --> Awaiting_signatures: eligible signature
  Awaiting_signatures --> Signed: final required signature
  Awaiting_signatures --> Voided: owner void
```

The wire spelling is `Awaiting signatures`. The diagram identifier does not define an alternate
status value. Frozen content is not editable as a draft. A signed record cannot be draft-deleted.

## HTTP result categories and private data

Application API helpers require a schema for both used and intentionally ignored results. Successful
204 operations use an explicit empty schema. JSON successes must match the route's result schema.
An HTTP failure retains its status and a parsed `{error}` message or safe fallback. Malformed
successful data is a protocol error and cannot publish a new projection. Aborts remain cancellation.

Private persisted actor records, socket attachments and internal service payloads are parsed beside
their backend owner. Their schema is not a public response API. Preserve legitimate legacy fields
and stored bytes; malformed recovery input must not trigger an automatic destructive reset.

## Evidence and review

[Boundary fixtures](../tests/validation.test.ts), [workflow](../tests/workflow.spec.ts),
[account](../tests/account.spec.ts), [persistence](../tests/persistence.spec.ts),
[PDF corpus](../packages/pdf-engine/tests/rewrite.rs) and [operations](../packages/ops/src/main.rs)
are complemented by [HTTP/projection fixtures](../tests/boundaries.test.ts),
[WebSocket recovery](../tests/connection.test.ts) and [private-record compatibility](../tests/records.test.ts).
The tracker records the exact local tree and completed integration results. A source link or a document checker pass does not prove
semantic correctness. New wire fields must update producer, consumer, fixture and this reference.

## Participant presence

`partySchema` accepts an optional display `name` (up to 80 characters). Legacy parties without it
remain valid. `state.self` is an optional canonical `{id,email,name,color}` identity. Account colors
are deterministic, six-digit lowercase hex; names are supplied from verified sessions, never client
presence claims. `workspaceAccessSchema.canViewParticipants` reports current roster availability.

`GET /api/workspaces/:id/socket` uses verified authentication, exact-origin enforcement and current
workspace membership. Client activity is `{type:'activity',status,contractId}`: status is Online,
Editing or Away and contractId is a UUID or null. Its JSON envelope is limited to 1,024 characters.
The server verifies document ownership/workspace linkage and current sender access; read-only/PDF
activity cannot advertise native editing. Server messages are participants snapshots or an error.
Each participant carries canonical identity, Online/Editing/Away/Offline, a working flag, and
`documents: [{id,title}]` filtered by that recipient's current Contract access. No unauthorized
private document identifier is sent. Multiple tab sessions share one account row.

Native presence cursor is null or `{anchor,head}` with validated Yjs relative-position structures.
Legacy server users can omit account ID. Existing null cursors, optional relative-position fields,
client IDs/clocks and 1,200-character cursor bound remain supported. Invalid presence cannot mutate
live document bytes or clear pending edit receipts. Old socket attachment cursors that do not match
the supported structure are sent as null rather than published to Tiptap.
