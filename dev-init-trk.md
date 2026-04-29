---
required-reading:
  - knowledge/dev-knw-trk-data_model.md
  - knowledge/dev-knw-trk-cli_reference.md
---

# NUU Track

Interact with NUU Track from the Flint workspace via the `track` CLI. Track is a personal opinion-tracker — it lets you record positions you hold, capture events that affect them, and link those events as causal or modifier effects on specific versions of those positions. This shard is the cognitive scaffolding around the CLI: it gives an agent a complete picture of the data model and every command available.

## Prerequisite

The `track` CLI must be installed and authenticated before any work in this shard:

```bash
# from the NUU monorepo
ndv use track dev      # or `ndv use track prod`
track me               # confirms you're signed in; prompts to login if not
```

If `track me` errors with a Convex auth failure, run `track login`. The CLI uses Clerk PKCE device flow.

Source: `apps/track-cli` in the NUU monorepo. Binary: `track` (prod) / `track-dev` (dev). See [[dev-knw-trk-cli_reference]] § Install & Activate for details.

## The Track Data Model

Track is built on six entities. The narrative engine is **Effects** — opinions don't drift in a vacuum, they shift because of events, and that shift is auditable.

```
User ── owns ──→ Topic (folder)
                   │
                   ▼ filed under
User ── owns ──→ Opinion ── has many ──→ Version (chronological body snapshots)
                                            ▲
                                            │
                                          Effect ── links to ──→ Event
                                       (direction, role)
```

| Entity | What it is |
|--------|-----------|
| **User** | Clerk-authenticated account |
| **Topic** | Folder grouping opinions. Private (owner + invited) or public. |
| **Opinion** | A position you hold. `held` → `retired` → `merged-into`. |
| **Version** | Chronological body snapshot of an opinion. Append-only by convention. |
| **Event** | A real-world thing (date, title, body, tags). Stand-alone — does not belong to an opinion. |
| **Effect** | The link between an event and a version. Two axes: direction × role. |

### The Effect Matrix

| | **modifier** (annotation) | **cause** (produces a new version) |
|---|---|---|
| **inbound** (event → version) | "this event affected my view at v3" | "this event caused v4 to exist" — `versionId=v3, resultVersionId=v4` |
| **outbound** (version → event) | "my view at v3 led me to do X" | (not allowed — outbounds are always modifiers) |
| **founding** | special inbound: `versionId=undefined, resultVersionId=v1`. The origin of the opinion. |

A **bridge** is the atomic combo: outbound on v_n → new event → new v_{n+1} with inbound causal. The full "I acted on a belief, the world responded, my belief updated" cycle. See [[dev-knw-trk-data_model]] § Atomic Helpers.

## Lifecycle

Opinions have explicit status; everything else is implicit.

```
held ─→ retired
   ↓
merged-into ─→ (set mergedInto = otherOpinion)
```

| Status | Meaning |
|--------|---------|
| `held` | Active position |
| `retired` | No longer held; kept for history |
| `merged-into` | Folded into another opinion (set `mergedInto`) |

## Storage

All Track data lives in the Convex backend. **No artifacts in the Flint workspace.** This shard is read/write through the CLI only — no markdown files to manage, no dashboards.

If a future use case needs offline drafting (e.g. composing a long opinion body before pushing), introduce a `(Reflection)` or `(Stake)` artifact type in a follow-up task.

## Rules

1. **Never create tags.** Do not pass `--tags`, `--event-tags`, or `--founding-event-tags` on any command. Tags are user-curated taxonomy and an agent inventing them pollutes the vocabulary. If the user explicitly hands you tags, pass them through verbatim — otherwise omit the flag.
2. **Every opinion has at least one version, founding event, and founding effect.** `track opinions create` is atomic across all four — never mint them piecewise.
3. **Versions are append-only by convention.** Use `versions update` for polish; use a causal effect (`effects causal` or `effects new-event --causal`) for narrative shifts.
4. **A causal effect always points at the *previous* version and produces the *new* version.** `versionId=v_n, resultVersionId=v_{n+1}`. The chain is linear — no branching.
5. **Outbounds are always modifiers.** They record decisions, not state changes. Use a bridge to combine an outbound + new version.
6. **`removeWithEvent` only works on modifier effects.** Cause effects anchor a version — delete the version (with `--mode rollup` or `rolldown`) instead.
7. **Public opinions in private topics stay hidden.** The folder carries the cohort. Same for the public feed and `userProfile`.

## Related

- [[dev-knw-trk-data_model]] — full data model, every table, every helper
- [[dev-knw-trk-cli_reference]] — every CLI command + flag + example
- [[dev-wkfl-trk-interact]] — open-ended interaction workflow
- [[(Task) 055 Build Track CLI with Full CRUD Surface]] — CLI bootstrap task
