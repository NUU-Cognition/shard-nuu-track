---
description: "Complete reference for the track CLI — every command, every flag, common flows, and troubleshooting"
---

# Knowledge: `track` CLI

Complete catalogue of the `track` CLI commands. The CLI is a thin wrapper over the Convex backend at `apps/nuu-track/convex/`; every command corresponds to one or more Convex queries/mutations. See [[dev-knw-trk-data_model]] for the underlying schema.

Source: `apps/track-cli` (`@nuucognition/track-cli`) in the NUU monorepo. Binaries: `track` (prod), `track-dev` (dev).

## Install & Activate

```bash
# From the monorepo
ndv use track dev       # dev Convex deployment (unique-sardine-303.convex.cloud)
ndv use track prod      # prod deployment

# Verify
which track
track --help
```

`ndv use track <mode>` updates the shim — switch freely between dev and prod without reinstalling. The dev binary picks up `NEXT_PUBLIC_CONVEX_URL` from `apps/nuu-track/.env.local` at both build time (baked) and runtime (loaded by `bin/track.js`), so it follows whichever Convex deployment `npx convex dev` is running.

## Authentication

Clerk PKCE device flow via `@nuucognition/cli-core`.

| Command | Purpose |
|---------|---------|
| `track login` | Start the device-flow login |
| `track logout` | Clear local credentials |
| `track whoami` | Show authenticated identity (cli-core view — auth metadata) |
| `track me` | Show the Convex-side user row (`users.getCurrentUser`) |

`whoami` reflects what cli-core knows; `me` reflects the actual Track user row that auth created via `upsertUser`. After `login`, both should agree.

## Output Conventions

All commands accept `--json` to emit machine-readable JSON instead of a table. When `--json` is set, the **full raw response** is printed as compact (single-line) JSON — no truncation, no synthetic wrapping. This is the agent-friendly form.

List commands accept `--limit <n>` (default 25) and `--all` (disable cap):

| Behavior | Default | `--limit 50` | `--all` |
|----------|---------|--------------|---------|
| Rows returned | 25 | 50 | unbounded |
| Where the cap applies | server-side (where the Convex query takes `limit:`) or client-side `slice` | same | omitted entirely |

Server-side limited queries (`opinions.listPublic`, `topics.listPublic`, `feed.publicOpinions`) pass `limit` directly to Convex; everything else slices the full response client-side.

### Capturing IDs from JSON output

When chaining commands in a script, every effect mutation that produces a new version returns it under the same key: **`newVersionId`**. The full return shape per command:

| Command | Returns |
|---------|---------|
| `track opinions create` | `{opinionId, versionId, eventId, effectId}` |
| `track effects create` | `{id}` (single effect ID) |
| `track effects causal` | `{newVersionId, effectId}` |
| `track effects new-event` (modifier) | `{newEventId, effectId}` |
| `track effects new-event --causal` | `{newEventId, effectId, newVersionId}` |
| `track effects outbound` | `{id}` |
| `track effects outbound-new-event` | `{newEventId, effectId}` |
| `track effects bridge` | `{newVersionId, outboundId, inboundId}` |
| `track effects bridge-new-event` | `{newEventId, newVersionId, outboundId, inboundId}` |

For any version-producing call, parse with `jq -r '.newVersionId'` — it's the same key everywhere. (Historical note: `effects new-event --causal` previously returned `resultVersionId`; this was normalized in Task 057.)

## Global Flags

| Flag | Effect |
|------|--------|
| `--json` | Emit JSON (compact). Available on every command. |
| `--limit <n>` | List commands only. Default 25. |
| `--all` | List commands only. Disable the row cap. |

## Command Catalogue

### `track me`

```bash
track me [--json]
```

Show the current Track user (Convex-side). Prints name, email, userId, clerkUserId, createdAt. Returns `null` (text: `not signed in`) if no auth identity.

---

### `track opinions`

#### `track opinions list`
```bash
track opinions list \
  [--status held|retired|merged-into] \
  [--visibility private|public] \
  [--search <query>] \
  [--limit <n>] [--all] [--json]
```
Lists your opinions (with latest version body for preview). Filters and search are all optional; combine freely. Sorted by `updatedAt` desc.

#### `track opinions get`
```bash
track opinions get <id> [--with-version] [--json]
```
Fetch a single opinion. `--with-version` includes the latest version body + `versionCount`.

#### `track opinions list-public`
```bash
track opinions list-public [--limit <n>] [--all] [--json]
```
Cross-user public opinions (server-side limit). Public opinions in private topics are filtered out.

#### `track opinions create`
```bash
track opinions create \
  --title <t> --description <d> \
  [--visibility private|public] \
  [--topic <topicId>] \
  [--tags <csv>] \
  --first-version-body <body> [--first-version-note <note>] \
  [--created-at <date>] \
  --founding-event-title <t> [--founding-event-body <b>] \
  [--founding-event-tags <csv>] [--founding-event-date <date>] \
  [--founding-note <note>] \
  [--json]
```
Atomic: creates opinion + v1 + founding event + founding effect. Returns `{opinionId, versionId, eventId, effectId}`. `--visibility` defaults to `private`. The founding event is required — it's the origin story of the opinion.

**Tip — pass `--created-at` to back-date v1 in one call.** Both `opinion.createdAt` and `v1.createdAt` come from `args.createdAt ?? now`. If you're recording an opinion you've held for a while, pass `--created-at <founding-event-date>` so v1 sorts at the right point in the timeline (otherwise it gets stamped with `now` and you'll need a follow-up `versions update <v1-id> --created-at <date>` to fix the order).

#### `track opinions update`
```bash
track opinions update <id> \
  [--title <t>] [--description <d>] \
  [--visibility <v>] [--status <s>] [--tags <csv>] \
  [--merged-into <opinionId>] \
  [--topic <topicId|null>] \
  [--created-at <date>] \
  [--json]
```
Update opinion metadata. `--topic null` (string `"null"`) unlinks. Body content lives in versions — use `track versions update` for body edits.

#### `track opinions link`
```bash
track opinions link <id> --topic <topicId|null> [--json]
```
Convenience: link/unlink an opinion to a topic. Same as `update --topic`.

#### `track opinions reorder-day`
```bash
track opinions reorder-day <id> --date <iso> --order <id1,id2,...> [--json]
```
Override the per-day effect order on an opinion. `--order` is comma-separated effect IDs. Length-≤1 clears the override (single-effect days have implicit order).

#### `track opinions delete-version`
```bash
track opinions delete-version <versionId> --mode rollup|rolldown [--json]
```
Delete a version with rollup (preserve modifier effects on prior version) or rolldown (delete them) semantics. Rejects deleting v1. See [[dev-knw-trk-data_model]] § Version Delete Modes.

#### `track opinions remove`
```bash
track opinions remove <id> [--json]
```
Delete an opinion entity. **Fails if any versions remain** — delete versions first (or the whole opinion's effect/version chain via `delete-version` cascades).

---

### `track topics`

#### `track topics list`
```bash
track topics list [--mine|--invited|--public] [--limit <n>] [--all] [--json]
```
`--mine` (default) lists topics you own. `--invited` lists private topics you're a member of. `--public` lists public topics across users (server-side limit).

#### `track topics get`
```bash
track topics get <id> [--json]
```
Fetch a topic. Includes `owner`, `invited[]` (only if you're the owner), and `isOwner` flag.

#### `track topics opinions`
```bash
track topics opinions <id> [--limit <n>] [--all] [--json]
```
List opinions filed in a topic, scoped to your view access per opinion.

#### `track topics create`
```bash
track topics create --title <t> [--description <d>] [--visibility private|public] [--json]
```
Default visibility is `private`. Returns the topic ID.

#### `track topics update`
```bash
track topics update <id> [--title <t>] [--description <d>] [--visibility <v>] [--json]
```
Owner-only.

#### `track topics remove`
```bash
track topics remove <id> [--json]
```
Owner-only. **Break-link semantics:** opinions filed under this topic survive; their `topicId` is cleared.

#### `track topics invite`
```bash
track topics invite <id> --email <email> [--json]
```
Invite a user to a private topic. The invitee must already have a Track account (signed in at least once). Returns `{alreadyInvited, userId}`.

#### `track topics uninvite`
```bash
track topics uninvite <id> --user <userId> [--json]
```
Remove an invited user. Owner-only.

---

### `track events`

#### `track events list`
```bash
track events list [--search <q>] [--limit <n>] [--all] [--json]
```
Your events, sorted by event `date` desc. Each row includes `effectCount`. `--search` matches title/body/tags case-insensitive.

#### `track events get`
```bash
track events get <id> [--json]
```
Fetch a single event. Includes `isOwner`. Non-owner can only fetch public events.

#### `track events create`
```bash
track events create \
  --title <t> --body <b> --date <date> \
  [--visibility private|public] [--tags <csv>] [--json]
```
Default visibility is `private`. `--date` accepts ISO or epoch; floored to UTC day-start.

#### `track events update`
```bash
track events update <id> \
  [--title <t>] [--body <b>] [--date <d>] \
  [--visibility <v>] [--tags <csv>] [--json]
```
If `--date` moves to a new day, the event's effects are scrubbed from per-opinion `dayOverrides` for the old date.

#### `track events remove`
```bash
track events remove <id> [--json]
```
**Fails if any effects reference this event.** Detach effects first (`effects remove`) or use `effects remove <id> --with-event` if you want to delete both.

---

### `track versions`

#### `track versions list`
```bash
track versions list <opinionId> [--limit <n>] [--all] [--json]
```
List versions of an opinion, sorted by `createdAt` ascending (oldest first / chronological).

#### `track versions get`
```bash
track versions get <id> [--json]
```
Fetch a version with its parent opinion.

#### `track versions create`
```bash
track versions create <opinionId> --body <text> [--note <text>] [--created-at <date>] [--json]
```
**Append a version with no narrative justification** — bypasses the effect system. Prefer `effects causal` or `effects new-event --causal` when the new version is the result of an event. Use `versions create` only when you're back-filling history or writing a manual snapshot that doesn't tie to any specific event.

#### `track versions update`
```bash
track versions update <id> [--body <t>] [--note <t>] [--created-at <date>] [--json]
```
Polish in place — no new version. Use this for typo fixes / wording changes; use a causal effect for narrative shifts.

#### `track versions remove`
```bash
track versions remove <id> [--json]
```
**Fails if any effects reference this version** (as `versionId` or `resultVersionId`). Use `opinions delete-version` for the rollup/rolldown variants that handle effects automatically.

---

### `track effects`

The most flexible group — covers every shape of event-version linkage.

#### `track effects list`
```bash
track effects list (--opinion <id> | --version <id> | --event <id>) \
  [--limit <n>] [--all] [--json]
```
Exactly one scope flag is required. Each list-scope reads via a different Convex query:
- `--opinion`: all effects on any version of the opinion (uses `by_opinionId` index)
- `--version`: effects pointing at a specific version (archaeological view)
- `--event`: effects produced from / linking to an event (cross-opinion)

#### `track effects create` — inbound modifier
```bash
track effects create --event <id> --version <id> --note <text> [--json]
```
Existing event annotates an existing version. No new version produced.

#### `track effects causal` — inbound causal
```bash
track effects causal \
  --event <id> --version <id> --note <text> \
  --new-body <text> [--new-note <text>] [--json]
```
Existing event caused a narrative shift on the named version → mints a new version with `--new-body`. The new version's predecessor is `--version`.

#### `track effects new-event` — atomic event + inbound effect
```bash
track effects new-event \
  --opinion <id> [--version <id>] \
  --event-title <t> --event-body <t> --event-date <date> [--event-tags <csv>] \
  --note <text> \
  [--causal --new-body <text> [--new-note <text>]] \
  [--json]
```
Quick-add from an opinion: creates an event and attaches it via inbound effect. Defaults `--version` to the latest. With `--causal`, also mints a new version (`--new-body` required); causal is **only valid when `--version` is the latest**.

#### `track effects outbound` — outbound modifier
```bash
track effects outbound --event <id> --version <id> --note <text> [--json]
```
Existing event was led to by the named version. "My view at v_n caused me to do X."

#### `track effects outbound-new-event` — atomic event + outbound modifier
```bash
track effects outbound-new-event \
  --version <id> \
  --event-title <t> --event-body <t> --event-date <date> [--event-tags <csv>] \
  --note <text> [--json]
```
Records a fresh decision/action that flowed from a version. No new version produced.

#### `track effects bridge` — outbound + new version + inbound causal
```bash
track effects bridge \
  --event <id> --version <id> \
  --outbound-note <t> --inbound-note <t> \
  --new-body <t> [--new-note <t>] [--json]
```
The full action loop on an existing event. Atomically: outbound effect on `--version`, new version with `--new-body`, inbound causal effect tying `--version` → new version.

#### `track effects bridge-new-event` — atomic event + bridge
```bash
track effects bridge-new-event \
  --opinion <id> --version <id> \
  --event-title <t> --event-body <t> --event-date <date> [--event-tags <csv>] \
  --outbound-note <t> --inbound-note <t> \
  --new-body <t> [--new-note <t>] [--json]
```
Same as `bridge` but mints the event first.

#### `track effects update`
```bash
track effects update <id> --note <text> [--json]
```
Edits the effect's note only. Other fields are immutable through this path; use `set-cause` / `unset-cause` / `repoint` to change the linkage shape.

#### `track effects set-cause`
```bash
track effects set-cause <effectId> --version <targetVersionId> [--json]
```
Promote an effect to be the cause of a target version. Demotes whatever effect currently causes the target back to a modifier on it. Works for any effect in the same opinion (modifier or cause of a different version).

#### `track effects unset-cause`
```bash
track effects unset-cause <effectId> [--json]
```
Demote a cause effect back to a modifier on the version it used to cause.

#### `track effects repoint`
```bash
track effects repoint <effectId> --version <newVersionId> [--json]
```
Move an effect to a different version of the **same opinion**. Rejects:
- founding effects (no `versionId` to move)
- causal effects whose `resultVersionId` would land before/at the new target

#### `track effects remove`
```bash
track effects remove <effectId> [--with-event] [--json]
```
Delete an effect. Without `--with-event`, the underlying event is left alone (it may still be referenced from another opinion). With `--with-event`:
- the event is also deleted **iff** no other effects reference it
- **rejects cause effects** — delete the version (`opinions delete-version`) instead

---

### `track feed`

#### `track feed`
```bash
track feed [--limit <n>] [--all] [--json]
```
Cross-user public opinions feed. Server-side limit. Excludes public opinions filed under private topics.

#### `track profile`
```bash
track profile <userId> [--json]
```
Public profile for a user: their public topics + visible opinions. Returns `null` if user not found. JSON output by default for non-`--json` calls (no human table view yet).

#### `track resolve`
```bash
track resolve <handle> [--json]
```
Resolve a handle to a user record. **MVP:** `handle == userId` — there is no separate handle field yet. Returns `null` if not found.

## Common Flows

### Create a new opinion in one command

```bash
track opinions create \
  --title "Climate adaptation > mitigation" \
  --description "Short blurb" \
  --visibility public \
  --first-version-body "Adaptation strategies have higher leverage in 2026 because mitigation has slipped past key thresholds…" \
  --first-version-note "Initial framing" \
  --founding-event-title "Read IPCC AR7 SPM" \
  --founding-event-body "The new SPM updates the carbon budget downward again." \
  --founding-event-date 2026-04-15 \
  --founding-note "This was the moment the position crystallized."
```

### Quick-add a modifier event from an opinion

```bash
track effects new-event \
  --opinion <opinionId> \
  --event-title "Conversation with X" \
  --event-body "X argued that mitigation still wins on policy timeframes." \
  --event-date 2026-04-25 \
  --note "Sharpened the timeline distinction in my framing — no body change yet."
```

### Cause a narrative shift from a fresh event

```bash
track effects new-event \
  --opinion <opinionId> \
  --event-title "Read meta-analysis on adaptation ROI" \
  --event-body "..." --event-date 2026-04-26 \
  --note "Decisive new evidence" \
  --causal \
  --new-body "Adaptation > mitigation, *especially* in coastal infrastructure where ROI is now 4-8x…"
```

### Close an action loop with a bridge

```bash
track effects bridge-new-event \
  --opinion <opinionId> --version <latest> \
  --event-title "Funded an adaptation pilot" \
  --event-body "Wrote a $50k check to coastal-resilience nonprofit." \
  --event-date 2026-04-27 \
  --outbound-note "My view at v3 led me to put money down" \
  --inbound-note "Doing the funding diligence taught me adaptation wins are bottlenecked on local capacity, not capital" \
  --new-body "Adaptation > mitigation, AND the binding constraint is local capacity not capital…"
```

### Browse and JSON-pipe to an agent

```bash
# Get the 10 most recent opinions as JSON
track opinions list --limit 10 --json | jq '.[] | {id: ._id, title}'

# Full opinion + latest version
track opinions get <id> --with-version --json
```

## Troubleshooting

| Symptom | Cause / Fix |
|---------|-------------|
| Subcommand silently exits 0 after printing `0.1.0 [dev]` when you pass `--version <id>` | **Known bug.** The parent program registers `--version` (via `formatVersion`/Commander's `.version()`) and shadows the subcommand's `--version <id>` flag — Commander prints the program version and exits before the subcommand action runs. **Workaround:** use the equals form: `--version=<id>`. (Real fix lives in `apps/track-cli/src/index.ts` — rename the program-level flag, e.g. `program.version(…, '-V, --cli-version')`.) |
| `Cannot find package 'cfonts'` | cli-core marks `cfonts` external in its tsup config. Make sure `apps/track-cli/package.json` has `cfonts: ^3.3.1` in `dependencies`. Rebuild. |
| Login succeeds but `track me` returns `null` | The user row hasn't been created. The CLI auto-upserts on first authenticated mutation; calling `track opinions list` once will trigger it. |
| `Causal events can only be added to the latest version` | `effects new-event --causal` was called with `--version <not-latest>`. Causal effects must extend the chain — use `effects causal` against the latest version, or use `set-cause` to promote an existing modifier. |
| `Cannot delete a cause event — delete the version instead` | Triggered by `effects remove --with-event` on a cause effect. Use `opinions delete-version <versionId> --mode rollup|rolldown` instead. |
| `Cannot delete an opinion that still has versions` | Versions remain — delete the version chain first (`opinions delete-version`), or delete each version manually after removing referencing effects. |
| `Cannot delete an event with effects attached` | Detach effects first (`effects remove <effId>`) or use `effects remove <effId> --with-event`. |
| `Cannot re-point a founding effect` | Founding effects have `versionId=undefined` by definition; they cannot be moved. The CLI surfaces this directly. |
| `Cannot re-point a causal effect to a version newer than its result` | The chain would invert. Pick a version older than the cause's `resultVersionId`. |
| `Cannot delete the only version of an opinion` / `Cannot delete v1 — founding version removal is not supported yet` | Two distinct guards in `opinions.deleteVersion`. v1 removal will require special handling for the founding-effect invariant. |
| Build picks up the wrong Convex URL | The dev build bakes `NEXT_PUBLIC_CONVEX_URL` from `apps/nuu-track/.env.local` at compile time. `npx convex dev` rewrites `.env.local`, so re-run `pnpm --filter @nuucognition/track-cli build:dev` after switching deployments. |
| `ndv build track dev` builds the Vercel app | Don't add `nuu-track: workspace:*` as a track-cli dep — turbo cascades and triggers `next build`. The CLI does not import any of the Next-side code. |

## URLs

| Mode | Convex deployment | Web (if relevant) |
|------|-------------------|-------------------|
| `dev` | `https://unique-sardine-303.convex.cloud` | `http://localhost:3014` (next dev port — not used by CLI) |
| `prod` | (TBD — set via `NEXT_PUBLIC_CONVEX_URL` in prod env) | (TBD) |

Override per-shell via `TRACK_CONVEX_URL` (CLI-specific) or `NEXT_PUBLIC_CONVEX_URL` (shared with the Next app).
