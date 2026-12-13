# Initiatives

Cross-repository work that no single repository owns. Work with one clear owner
starts in that repository instead — see
[`standards/work-routing.md`](../standards/work-routing.md).

Each active initiative is a contract file plus a directory of durable state
beside it. The contract states the goal and gates; `state.yaml` records progress.

## Completed

| Initiative | Completed | Outcome |
| --- | --- | --- |
| Gas City | 2026-10-15 | Complete. Deployment and operational documentation belong to [devbox](../universe/repositories.yaml); no initiative work remains here. |
| [AI Portal](../docs/evidence/ai-portal/2026-10-07-closeout.md) | 2026-10-07 | Portal/chat work item closed by operator direction; outstanding verification remains in the application issue record. Scratch remains planned. |
| [`architecture-bootstrap`](./active/architecture-bootstrap.md) | 2026-08-23 | Established this repository as the governance layer and brought twelve repositories into conformance. State in [`active/architecture-bootstrap/`](./active/architecture-bootstrap/); start from its [`handoff.md`](./active/architecture-bootstrap/handoff.md). |

Completed initiatives stay under `active/` when moving them would break a
resume path that something still references. `architecture-bootstrap` is the
case: its `handoff.md` is linked from this repository's `AGENTS.md`, its
`state.yaml` records the exceptions the audit still reads back, and its
`evidence/` is cited from `standards/`. Its status lives in `state.yaml`.

## Active

None.

## Planned

| Initiative | Status |
| --- | --- |
| [`scratch-hub`](./planned/scratch-hub/README.md) | Follows portal/chat; independent manual Scratch release. |
| [`scratch-ai`](./planned/scratch-ai/README.md) | Follows Scratch hub; independent controlled AI-edit release. |

Withdrawn 2026-12-13: `build-feedback-loop` moved to the operator's private planning,
together with the related lab workflow design. Its last published version is at
[`e913e36`](https://github.com/hannosirkel/architecture/blob/e913e36e81298ad6471fd837915b839c14c8bbbc/initiatives/planned/build-feedback-loop/README.md).

## Starting one

```bash
cp -r templates/initiative initiatives/active/<name>
# write initiatives/active/<name>.md as the contract
```

[`templates/initiative/README.md`](../templates/initiative/README.md) describes
what belongs in each file.
