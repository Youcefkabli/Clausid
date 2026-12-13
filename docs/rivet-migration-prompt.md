# M001 — Verify native Rivet feasibility

Status: Prepared for M001 only. Execution pending.
Owner: One implementing engineer or coding agent
Issue: Not created. See the [tracker](rivet-migration-tracker.md).
Verified against: `9ab9f21` for the starting code and test surfaces

## Task

Execute [M001](rivet-migration-plan.md#m001) only. Deliver a reproducible isolated
experiment, measurements and a pass or blocked decision for RIV-001 through RIV-004 and
RIV-006. The experiment proves technical feasibility. Later tasks own application
integration. Leave the working product, existing installations and deployment targets alone.

## Read and reverify

Read [root instructions](../AGENTS.md), [documentation index](index.md),
[architecture](architecture.md), [code map](codebase.md), applicable scoped instructions,
[contracts](contracts.md), [engineering tracker](clausid-engineering-tracker.md) and
[prior prompt routing](prompt.md). Follow the [migration decisions](decisions/README.md),
[plan and gate rules](rivet-migration-plan.md#execution-rules),
[development workflow](development.md), [coding standards](coding-standards.md),
[dependency decisions](dependencies.md) and [local resource guide](runbooks/local-development.md).

Run `git status --short --branch`, `git rev-parse HEAD`, `pnpm hooks:status`,
`node --version`, `pnpm --version` and `pnpm verify:all --plan`. Check the tracker still
names M001 as the first unfinished task. Record the actual head, uncommitted inputs,
toolchain, architecture, machine capacity and resource owners. Do not rely on historical
logs for today's results. Preserve unrelated changes.

## Boundaries

- Own only the isolated feasibility harness, synthetic fixtures, reproducibility notes,
  results and handoff. Use a disposable directory and private per-run credentials. Preserve
  the harness source, exact dependency pins, lockfile digest and reproduction commands
  as restricted evidence. Keep product manifests and runtime entry points unchanged.
- Give each runtime separate test storage, origins, ports and mail sinks. Use only
  synthetic identities, texts, PDFs and signing records. Never open, export, mount,
  overwrite or compare against an existing installation. Keep suites serial and check
  fixed Mailpit and persistence endpoints before starting services.
- Do not provision staging, publish, commit, migrate data, change checks or start M002.
  If the experiment needs protected changes, stop and record the precise dependency.

## Experiment

1. **Establish a comparison.** Run the current application on fresh workerd fixtures.
   Record exact inputs and trial counts for single-writer, two-writer, idle-connected,
   reconnect and restart cases. Measure edit-to-durable-ack p50/p95/p99, committed
   edits per second, memory at idle and under load, and time to the first successful
   post-restart read and edit. Include failures in the sample record. Capture hardware,
   warm-up, duration, client counts, bytes per update and the measuring commands.
2. **Register thresholds before the Rivet trial.** Record the workerd measurements,
   justified numeric ceilings for latency, memory and recovery and a floor for throughput
   in a dated tracker entry. Reuse identical workloads and accounting boundaries. Keep
   single-server measurements distinct from later cluster results. No lost acknowledged
   edits, unauthorized data or mutations, duplicate effects or digest changes are allowed.
   If the comparison is unreliable, block and report why. Never adjust a failed threshold
   after measuring the candidate.
3. **Pin the candidate.** Verify compatible released versions of Rivet Engine, `rivetkit`
   and `@rivetkit/react` against the runtime in use. Record package versions, engine
   image digest or binary checksum and platform prerequisites. Start one self-hosted
   engine with new persistent storage and a local application node. Prove the same key
   restores its own SQLite data after a full restart and a second key cannot see it.
4. **Exercise the trust boundary.** Use a real React SDK subscriber, two verified test
   accounts and a private backend caller. Test the [grant protocol](contracts.md#rivet-read-channel),
   initial snapshot, event-triggered refresh, expired grant, membership revocation while
   connected, wrong actor and direct command denial. Confirm service credentials never
   reach the browser. Prove actor checks work independently of hidden UI controls.
5. **Exercise commit ordering.** Use actual Yjs bytes and the authenticated gateway socket.
   Race two edits and a freeze witness. Inject validation failure, transaction rollback
   and interruption after commit before ack. Replay the original ID. Verify one committed
   change per accepted edit, one receipt, exact reloaded text, preview invalidation and
   no ack for failed writes. Test a delayed reconnect handshake and retained pending IDs.
   Record existing baseline defects separately from candidate failures.
6. **Exercise the full payload path.** Check valid near-limit and over-limit inputs at
   the gateway, actor and browser. The edit update limit is 350,000 base64 characters,
   the envelope 360,000 characters, the encoded draft 524,288 bytes, the decoded upload
   1 MiB and the negotiated PDF 1,900,000 bytes. Include base64 and JSON overhead and
   full state snapshots. Check [Rivet transport limits](https://rivet.dev/docs/actors/limits/)
   against the pinned version. Record explicit transport settings or bounded streaming
   behavior. No lowering application limits, truncation or accepting partial writes.
7. **Run real Wasm.** Load the fresh Rust/Wasm build through the candidate Node runtime.
   Apply a supported PDF replacement, reject an unsupported one and preserve the prior
   artifact. Compare independent SHA-256 values for the reviewed, stored and retrieved
   bytes after restart. Include native rendering with bundled fonts. Capture only sanitized
   digests and fixture references in Git.

## Gates and handoff

Run `pnpm check:local`, `pnpm check:changed` and `pnpm verify:all` on the isolated
baseline with prerequisites in place. Record the actual harness install, launch, failure
injection, measurement and comparison commands separately. A green workerd suite cannot
establish Rivet compatibility. Stop owned services, verify ports are released and retain
sanitized evidence references.

Append each result to the [tracker](rivet-migration-tracker.md#evidence-log) with revision,
environment, observed values, thresholds, commands and outstanding checks. Missing pins,
unsupported access controls, failed durability or size tests, unresolved gate failures
or absent required evidence keep M001 blocked. Record the smallest reproducer and next
action. Only after every required result passes may the owner mark M001 verified, preserve
its prompt with its evidence and prepare the M002 prompt. Do not execute a successor here.
