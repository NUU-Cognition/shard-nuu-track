# NUU Track Shard

Interact with NUU Track (opinions, events, effects) from the Flint workspace via the `track` CLI.

## Structure

```
(Dev Local) NUU Track/
├── shard.yaml
├── dev-init-trk.md            # entry point — domain concepts, prerequisites
├── knowledge/
│   ├── dev-knw-trk-data_model.md       # full data model reference
│   └── dev-knw-trk-cli_reference.md    # every CLI command, every flag
├── workflows/
│   └── dev-wkfl-trk-interact.md        # open-ended interaction workflow
└── README.md
```

## Quick Start

```bash
# Activate (from monorepo root)
ndv use track dev

# Authenticate
track login
track me

# Browse
track opinions list
track topics list --mine
track feed
```

See [[dev-init-trk]] for full domain context and [[dev-knw-trk-cli_reference]] for the complete command catalogue.

## What's NOT Here

This shard does not manage local artifacts. Track data lives entirely in the Convex backend (`apps/nuu-track`). There are no `(Opinion)` or `(Event)` markdown files in the Mesh — interaction is CLI-only. If a future use case needs offline drafting, introduce a typed artifact in a follow-up task.

## Source

- CLI: `apps/track-cli` (`@nuucognition/track-cli`) in the NUU monorepo
- Backend: `apps/nuu-track/convex/` — Convex deployment `unique-sardine-303`
- CLI bootstrap task: [[(Task) 055 Build Track CLI with Full CRUD Surface]]
- Shard bootstrap task: [[(Task) 056 Build NUU Track Shard]]
