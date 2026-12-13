# Native Rivet migration tracker and handoff

Status: Planned. M001 is the next assignment.
Owner: Clausid maintainer. One execution owner at a time.
Issue: Not created. Migration design approved in chat on 2026-12-12.
Verified against: `main` at `9ab9f21a6c0aa2ddcb02c4e9332b2f31bac6c57e` for the baseline

[Plan and requirements](rivet-migration-plan.md#acceptance-map) · [Decisions](decisions/README.md) ·
[Current execution prompt](rivet-migration-prompt.md)

## Task state

Each row depends on the preceding row. The first unfinished task owns the execution
slot, including preparation and blocked periods. Use planned, in-progress, blocked or
verified. Keep later rows planned and create no successor prompt until the current task
has verified evidence. Task links include scope, negative cases and recovery behavior.

| Task                                 | State   | Goal                                                   | Evidence |
| ------------------------------------ | ------- | ------------------------------------------------------ | -------- |
| [M001](rivet-migration-plan.md#m001) | planned | Establish baseline and native feasibility              | NOT RUN  |
| [M002](rivet-migration-plan.md#m002) | planned | Start isolated self-hosted Rivet and gateway           | NOT RUN  |
| [M003](rivet-migration-plan.md#m003) | planned | Bind identity, grants and private commands             | NOT RUN  |
| [M004](rivet-migration-plan.md#m004) | planned | Reserve and share workspaces                           | NOT RUN  |
| [M005](rivet-migration-plan.md#m005) | planned | Commit contract changes and receipts                   | NOT RUN  |
| [M006](rivet-migration-plan.md#m006) | planned | Restore Yjs collaboration and transient presence       | NOT RUN  |
| [M007](rivet-migration-plan.md#m007) | planned | Switch to direct authorized views and remove LiveStore | NOT RUN  |
| [M008](rivet-migration-plan.md#m008) | planned | Restore native review and PDF negotiation              | NOT RUN  |
| [M009](rivet-migration-plan.md#m009) | planned | Preserve freeze, signing and evidence                  | NOT RUN  |
| [M010](rivet-migration-plan.md#m010) | planned | Recover delivery and cleanup workflows                 | NOT RUN  |
| [M011](rivet-migration-plan.md#m011) | planned | Restore paired synthetic data independently            | NOT RUN  |
| [M012](rivet-migration-plan.md#m012) | planned | Qualify the self-hosted staging cluster                | NOT RUN  |
| [M013](rivet-migration-plan.md#m013) | planned | Retire both previous runtimes and requalify            | NOT RUN  |

## Starting evidence

- `600514c` delivered engineering adoption. `bc54f3d` delivered Canvas and presence.
  `9ab9f21` recorded delivery. [CI on the baseline](https://github.com/Youcefkabli/Clausid/actions/runs/44766310415)
  passed the application, PDF and operations jobs. The [Canvas record](canvas-design-tracker.md)
  identifies the local implementation run. None of these runs exercised native Rivet.
- [Current hosting](architecture.md#current-implementation) uses workerd or Cloudflare.
  [LiveStore](../apps/web/src/store.ts) still materializes dashboard and contract views.
  There is no Rivet candidate, staging qualification or retirement approval.
- Carry forward three regression cases from the review at `9ab9f21`. M006 must cover input
  between explicit retry and a writable handshake. M008 must cover dismissal and reselection
  with a dirty comment, plus inconsistent multiline and ambiguous PDF navigation. These are
  open cases despite a passing baseline suite.

## Evidence log

### 2026-12-12 — Documentation preparation

Working tree based on `9ab9f21`. Documentation only, uncommitted. Node 24.11.1 and pnpm
10.33.0 on macOS. Git hooks reported active via `pnpm hooks:status`. No test services,
storage or ports allocated.

| Check                                       | Result  | Scope                                                                                                                            |
| ------------------------------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `pnpm check:changed`                        | PASS    | Documentation links, anchors, metadata and existing tracker rules                                                                |
| `pnpm check:local`                          | PASS    | Docs, policy, formatting, TypeScript, lint and 84 unit tests in 17 files                                                         |
| `git diff --check`                          | PASS    | Tracked changes                                                                                                                  |
| One-off Node assertion check                | PASS    | M001–M013 ordered identically in plan and tracker, all planned, ten mapped requirements, five decisions and a single M001 prompt |
| `pnpm verify:all`, Rivet trials and staging | NOT RUN | Outside documentation preparation                                                                                                |

The repository's tracker-specific checker targets the prior engineering program. The
one-off comparison above supplements that check for this handoff. It adds no permanent gate.

### Evidence format

Append a dated entry for each attempt. Record task and requirement IDs, owner, exact
revision and dirty paths, target, tool versions, resource ownership, redacted fixture
identity, commands, exit results, measurements, predeclared thresholds, evidence links,
failure cause, rollback and cleanup. Record PASS, FAIL, BLOCKED or NOT RUN per check.
Keep local, CI, staging, restore and maintainer acceptance separate. Link the entry from
the task row. Never include credentials, invitation tokens, private archives or document bodies.

## Next action

Read the [M001 assignment](rivet-migration-prompt.md) and reverify the base before starting.
First measure the isolated synthetic workerd baseline and register thresholds. No legacy
data migration, production deployment or runtime retirement is authorized by this handoff.
