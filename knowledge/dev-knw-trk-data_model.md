---
description: "Complete reference for the NUU Track data model — entities, fields, indexes, the effect direction × role matrix, atomic helpers, and access rules"
---

# Knowledge: Track Data Model

The full Convex schema for NUU Track and the semantics each table carries. Source: `apps/nuu-track/convex/schema.ts` and the per-table function modules. Use this when you need to reason about what a CLI call actually mutates, what an invariant guarantees, or how an atomic helper composes simpler operations.

## Entity Map

```
users
  │
  ├── owns ──→ topics ─── invitedIds[users]
  │              │
  │              └── filed under ─── opinions
  │                                    │
  │                                    ├── has many ──→ opinion_versions
  │                                    │                    ▲
  │                                    │                    │ versionId | resultVersionId
  │                                    │                    │
  │                                    └── owns many ──→ effects ── eventId ──→ events
```

Six tables. `users`, `topics`, `opinions`, `opinion_versions`, `events`, `effects`. Every table has `userId` ownership; effects also carry a denormalized `opinionId` for the index path.

## Tables

### users

| Field | Type | Notes |
|-------|------|-------|
| `clerkUserId` | string | Clerk subject — primary external key |
| `email` | string | Lowercased; canonical lookup key |
| `name` | optional string | Display name from Clerk |
| `pictureUrl` | optional string | Avatar URL from Clerk |
| `createdAt` | number | Epoch ms |

**Indexes:** `by_clerkUserId`. **Auth path:** `requireIdentity → upsertUser → users` row. The CLI's `track me` reads via `getCurrentUser`.

### topics

Folders that group opinions. Owner-only invitable.

| Field | Type | Notes |
|-------|------|-------|
| `ownerId` | id("users") | Owner — immutable |
| `title` | string | Required, trimmed |
| `description` | optional string | |
| `visibility` | "private" \| "public" | Public topics are world-readable |
| `invitedIds` | array id("users") | Members of a private topic |
| `createdAt`, `updatedAt` | number | Epoch ms |

**Indexes:** `by_ownerId`, `by_visibility`. **Delete semantics:** *break-link*. On topic delete, every linked opinion has its `topicId` cleared — opinions survive.

### opinions

A position you hold. Body lives in `opinion_versions`, not on the opinion row.

| Field | Type | Notes |
|-------|------|-------|
| `userId` | id("users") | Owner |
| `title` | string | Required |
| `description` | string | Short blurb (NOT the body) |
| `status` | "held" \| "retired" \| "merged-into" | |
| `visibility` | "private" \| "public" | |
| `mergedInto` | optional id("opinions") | Set when `status="merged-into"` |
| `tags` | array string | Normalized via `normalizeTags` |
| `topicId` | optional id("topics") | Nullable — opinions can be un-filed |
| `dayOverrides` | optional array `{date, order: id("effects")[]}` | Sparse per-day reorder. Only present if user manually reordered. |
| `createdAt`, `updatedAt` | number | |

**Indexes:** `by_userId`, `by_userId_status`, `by_userId_visibility`, `by_visibility`, `by_topicId`.

**Cardinality invariant:** every opinion has *at least one* version (the founding v1) and a corresponding founding effect. `track opinions create` (= `opinions.create` mutation) is atomic across opinion + v1 + founding event + founding effect.

### opinion_versions

Chronological body snapshots of an opinion.

| Field | Type | Notes |
|-------|------|-------|
| `userId` | id("users") | Owner |
| `opinionId` | id("opinions") | Parent |
| `body` | string | The actual text content |
| `note` | optional string | Annotation about the version itself |
| `createdAt` | number | Used for ordering. Founding v1 inherits opinion's `createdAt` |
| `updatedAt` | number | |

**Indexes:** `by_opinionId`, `by_userId`. **Sort:** `createdAt` ascending = chronological (v1 first). The "latest" version is the row with max `createdAt`.

### events

Stand-alone real-world things. Not owned by any opinion.

| Field | Type | Notes |
|-------|------|-------|
| `userId` | id("users") | Owner |
| `title` | string | Required |
| `body` | string | |
| `visibility` | "private" \| "public" | Defaults to "private" on `create` |
| `date` | number | When the event happened. **Floored to UTC day-start via `toDayStart`** |
| `tags` | array string | |
| `createdAt`, `updatedAt` | number | |

**Indexes:** `by_userId`, `by_userId_date`, `by_visibility`. **Delete:** rejects if any effect references it. **Update:** if `date` moves to a new day, the event's effects are scrubbed from any per-opinion `dayOverrides` for the old date.

### effects

The narrative layer. Every effect is a row connecting one event to an opinion (and usually to a version of that opinion).

| Field | Type | Notes |
|-------|------|-------|
| `userId` | id("users") | Owner |
| `eventId` | id("events") | The event this links from/to |
| `opinionId` | id("opinions") | Denormalized — every effect belongs to exactly one opinion |
| `direction` | "inbound" \| "outbound" | See § Effect Matrix |
| `versionId` | optional id("opinion_versions") | The version the effect attaches to |
| `resultVersionId` | optional id("opinion_versions") | If set, effect is **causal** — produces this new version |
| `note` | string | Required text describing the effect |
| `createdAt`, `updatedAt` | number | |

**Indexes:** `by_userId`, `by_eventId`, `by_versionId`, `by_resultVersionId`, `by_opinionId`.

## The Effect Matrix

Two axes: **direction** (which way the influence runs) × **role** (modifier vs cause).

|   | **modifier** (`resultVersionId` undefined) | **cause** (`resultVersionId` set) |
|---|---|---|
| **inbound** (`direction="inbound"`) | event affected version (`versionId` set, no new version produced) | event caused new version (`versionId=v_n, resultVersionId=v_{n+1}`) |
| **outbound** (`direction="outbound"`) | version led to event (`versionId` set, no new version) | **not allowed** — outbounds never produce versions |
| **founding** (special inbound) | n/a | `versionId=undefined, resultVersionId=v_1` — the origin of the opinion |

### Founding effect invariant

Every opinion's first version (`v1`) has a founding effect. Detect with: `direction="inbound" && versionId=undefined && resultVersionId=v1`. The activity feed (`feed.activity`) skips founding effects because they are implicit in the `opinion_created` event.

### Bridge

A "bridge" is **two effects on the same event** for the same opinion:
- outbound effect on `v_n` ("my view at v_n led me to do X")
- inbound *causal* effect on `v_n` ("doing X made me update to v_{n+1}")

Both share the same `eventId`. The atomic mutations `effects.createBridge` and `effects.createBridgeWithNewEvent` mint both effects + the new version in one transaction.

## Atomic Helpers

These mutations bundle multiple inserts into a single transaction. **Always prefer them over piecewise calls** — partial failure leaves the data clean instead of half-built.

| Mutation | What it creates | When to use |
|----------|-----------------|-------------|
| `opinions.create` | opinion + v1 + founding event + founding effect | New opinion. The CLI's `track opinions create` covers this. |
| `effects.create` | one inbound modifier effect | Link an existing event as annotation to a specific version |
| `effects.createCausal` | inbound causal effect + new version | Existing event caused a narrative shift; need a new version |
| `effects.createWithNewEvent` | new event + inbound effect (modifier OR causal) | Quick-add from an opinion's page. Use `causal: true` + `newBody` for shift; otherwise modifier. **Causal only valid on the latest version.** |
| `effects.createOutbound` | one outbound modifier effect | Existing event was led to by a version (decision, action) |
| `effects.createOutboundWithNewEvent` | new event + outbound modifier | "I just did X because of my view at v_n" |
| `effects.createBridge` | new version + outbound effect on v_n + inbound causal on v_n→v_{n+1} | Existing event closed a loop on an opinion |
| `effects.createBridgeWithNewEvent` | new event + bridge pair + new version | Full action loop in one shot |

### Causal latest-only rule

`createWithNewEvent` with `causal: true` requires `versionId === latest`. The new version is appended to the end of the chain — inserting one mid-stream would break the linear timeline. The CLI surfaces this as `"Causal events can only be added to the latest version"`.

## Version Delete Modes (rollup vs rolldown)

`opinions.deleteVersion` takes `mode: "rollup" | "rolldown"`.

Both modes:
- reject deleting the only version of an opinion
- reject deleting v1 (founding-version removal not yet implemented)
- delete the target version row

| Concern | `rollup` (preserve history) | `rolldown` (discard) |
|---------|-----------------------------|----------------------|
| Modifier effects on target | re-parented to prior version | deleted (events left alone) |
| Cause-of-target effect (the one that produced target) | demoted to modifier on prior version | deleted |
| Cause-of-next-version (target was its `versionId`) | rewired to prior version | rewired to prior version (same as rollup) |
| `dayOverrides` cleanup | not needed | scrubbed for each deleted effect |

Returns `{mode, rolledEvents, deletedEvents, newLatestVersionId}`.

## Day Overrides

`opinions.dayOverrides` lets a user manually reorder effects within a single day on a single opinion. The schema is sparse:

```ts
dayOverrides?: Array<{
  date: number;       // UTC day-start
  order: Id<"effects">[];
}>
```

Rules:
- Only present after the first manual reorder
- Day key is `toDayStart(date)` so picker-derived timestamps line up
- Stale effect IDs in `order` are tolerated (read path falls back to `createdAt`)
- Cleared on:
  - effect delete (`scrubEffectFromOpinion`)
  - event-date change (date moves day, effect IDs scrubbed from old day's override)
  - version delete (`rolldown` mode)

Set via `track opinions reorder-day <opinionId> --date <iso> --order <id1,id2,...>`. Length-≤1 arrays clear the entry (single-effect days have implicit order).

## Access Rules

Defined in `convex/lib/access.ts`. The CLI inherits these — the Convex backend is the enforcement layer.

| Resource | Visibility logic |
|----------|------------------|
| `topic` | owner OR invited (private) OR everyone (public) |
| `opinion` | owner (always) OR everyone (public AND topic-public-or-null) |
| `event` | owner (always) OR everyone (public). Effect listings substitute a **`isPrivatePlaceholder`** stub for events the viewer can't see. |
| Public opinion in private topic | **hidden** — feed/profile filters this out. The folder cohort wins. |

**Linking permission:** `assertCanLinkTopic` lets owner / invited / public-topic users link an opinion to a topic. Private topics by non-owners require an invite.

## Activity Feed

`feed.activity` synthesizes a unified stream from existing rows (no separate activity log). Item kinds:

- `topic_created`
- `opinion_created`
- `version_created` (skips v1 — that's `opinion_created`)
- `effect_added` (skips founding effect)
- `event_created` (only for events with no effect linkage)

Cursor: `before` (timestamp), order `desc`/`asc`, optional `kinds[]` filter. Returns `{items, nextCursor, total}`.

## CLI ↔ Backend Map

| CLI command | Convex function | File |
|-------------|-----------------|------|
| `track opinions list/get/create/update/...` | `opinions.list/get/create/update/linkToTopic/reorderDay/deleteVersion/remove` | `convex/opinions.ts` |
| `track opinions list-public` | `opinions.listPublic` | `convex/opinions.ts` |
| `track topics list[...]` | `topics.listMine/listInvited/listPublic` | `convex/topics.ts` |
| `track topics get/opinions/create/update/remove/invite/uninvite` | `topics.get/opinionsInTopic/create/update/remove/invite/uninvite` | `convex/topics.ts` |
| `track events list/get/create/update/remove` | `events.list/get/create/update/remove` | `convex/events.ts` |
| `track versions list/get/create/update/remove` | `versions.listForOpinion/get/create/update/remove` | `convex/versions.ts` |
| `track effects list --opinion/--version/--event` | `effects.listForOpinion/listForVersion/listForEvent` | `convex/effects.ts` |
| `track effects create/causal/new-event/outbound/outbound-new-event/bridge/bridge-new-event` | `effects.create/createCausal/createWithNewEvent/createOutbound/createOutboundWithNewEvent/createBridge/createBridgeWithNewEvent` | `convex/effects.ts` |
| `track effects update/set-cause/unset-cause/repoint/remove [--with-event]` | `effects.update/setCause/unsetCause/repoint/remove/removeWithEvent` | `convex/effects.ts` |
| `track feed` | `feed.publicOpinions` | `convex/feed.ts` |
| `track profile <userId>` | `feed.userProfile` | `convex/feed.ts` |
| `track resolve <handle>` | `feed.resolveHandle` | `convex/feed.ts` |
| `track me` | `users.getCurrentUser` | `convex/users.ts` |

## Common Modeling Patterns

### "I just had a realization" → modifier effect

```bash
# Did the realization tie to an existing event?
track effects create --event <id> --version <v_n> --note "..."

# Or did it come with a new event observation?
track effects new-event --opinion <id> --version <v_n> \
  --event-title "..." --event-body "..." --event-date 2026-04-28 \
  --note "..."
```

### "My view changed because of X" → causal effect

```bash
# Existing event:
track effects causal --event <id> --version <latest> --note "..." \
  --new-body "the updated position..."

# New event:
track effects new-event --opinion <id> \
  --event-title "..." --event-body "..." --event-date 2026-04-28 \
  --note "..." --causal --new-body "the updated position..."
```

### "I acted on this view, then it shifted" → bridge

```bash
# Existing event:
track effects bridge --event <id> --version <latest> \
  --outbound-note "I did X" --inbound-note "doing X taught me Y" \
  --new-body "the updated position..."

# New event:
track effects bridge-new-event --opinion <id> --version <latest> \
  --event-title "..." --event-body "..." --event-date 2026-04-28 \
  --outbound-note "..." --inbound-note "..." \
  --new-body "the updated position..."
```

### "Promote a modifier to be the cause" → setCause

```bash
track effects set-cause <effectId> --version <targetVersionId>
```

Demotes whatever effect currently causes `targetVersionId` to a modifier, then wires the named effect as the new cause (with `versionId = previous version in chain order`).

## Invariants — Quick Reference

1. Every opinion has ≥1 version. v1 has a founding effect.
2. Founding effect: `direction="inbound", versionId=undefined, resultVersionId=v1`.
3. Causal effect: `resultVersionId` set. The new version's `versionId` predecessor is the value in `versionId`.
4. Outbounds are always modifiers (`resultVersionId` undefined).
5. The version chain is linear — causal effects can only attach to the latest version.
6. Events have no effects ⇒ deletable. Versions have no effects ⇒ deletable. Topic delete clears `topicId` on its opinions instead of cascading.
7. Public opinions in private topics are hidden from feed and profile.
8. `dayOverrides` is per-opinion and per-day; clears on effect/event/version mutations that invalidate it.
