---
description: "Open-ended workflow for interacting with NUU Track via the track CLI — read, write, edit, browse"
---

Run `flint shard start-dev trk` if you haven't already.

# Workflow: Interact

Open-ended interaction with NUU Track. The user describes what they want to do — capture an event, log a new opinion, browse the feed, repoint an effect, anything — and the agent executes it via the `track` CLI.

# Input

- A request from the user, in any form: capture this realization, what's in my feed, did I ever stake a position on X, link this event to that opinion, retire this opinion, etc.
- (Optional) IDs of relevant opinions/versions/events the request references

# Actions

## Stage 1: Ground

1. **Confirm the CLI is ready.** Run `track me`.
   - If it returns a user row: continue
   - If it returns `not signed in`: tell the user to run `track login`, then retry
   - If it errors with a Convex/network failure: surface the error and stop
2. **Read the data model and CLI reference if not already in context.** [[dev-knw-trk-data_model]] and [[dev-knw-trk-cli_reference]] are the source of truth — do not guess command shapes or invariants.
3. **Restate what the user is asking for in one sentence**, then identify the right command(s) from [[dev-knw-trk-cli_reference]]. If the request is ambiguous (e.g. "log this realization" — modifier or causal? new event or existing?), ask one clarifying question.

Once you've established what to run, progress to the next stage.

## Stage 2: Execute

1. **Look up any IDs the request needs.** If the user names an opinion/event by title rather than ID, run a `list` command with `--json --limit <small>` and `--search` to find it. Show them the matches and confirm if there's any ambiguity.
2. **Prefer atomic helpers.** When a request implies multiple writes (new event + new version, etc.), pick the matching atomic mutation (`effects new-event`, `effects bridge-new-event`, `opinions create`) instead of stitching primitives — partial failure leaves the data clean. See [[dev-knw-trk-data_model]] § Atomic Helpers.
3. **Watch the `--version` flag.** Any subcommand that takes `--version <id>` is currently shadowed by the parent program's `--version` flag — pass it as `--version=<id>` (equals form). See [[dev-knw-trk-cli_reference]] § Troubleshooting.
4. **Back-date v1 at creation.** When `track opinions create` is recording a position the user already holds, pass `--created-at <founding-event-date>` so v1's timeline placement is correct without a follow-up `versions update`.
3. **Run the command(s).** Default to the human table view; pass `--json` only when piping into another tool or returning raw data to an agent caller.
4. **Surface the result.** Show the user the IDs of new entities, the effect direction/role, the new version body for causal moves, etc. Don't summarize what they could read off the table.

If a command fails:
- Read the error message — most are direct (see [[dev-knw-trk-cli_reference]] § Troubleshooting)
- Common cases: causal-on-non-latest, deleting-something-still-referenced, missing auth
- Surface the error to the user with the *next action* (e.g. "this is a cause effect — use `opinions delete-version <vid> --mode rollup` instead"), don't just relay the error

Once the operation is complete, progress to the next stage.

## Stage 3: Confirm

1. **Show the user what changed.** A one-line summary plus the IDs that matter (new opinion ID, new version ID, etc.).
2. **Offer the obvious follow-up if there is one.** Examples:
   - After `opinions create`: offer to add a second event, or invite them to a topic
   - After `effects causal`: offer to view the now-latest version
   - After `topics invite`: confirm the invitee shows up in `topics get <id>`
   Only offer follow-ups that are clearly next from the conversation — don't fish for more work.
3. **Wait for the user.** They may want to keep going (loop back to Stage 1 with a new request) or be done.

# Output

- The CLI mutation(s) executed
- IDs of any new entities surfaced to the user
- A clear next-step prompt if one is obvious

# Notes on style

- This is a chat-pace workflow, not a batch job. Run one command at a time when the user is iterating, not a sweep.
- When the user is doing exploratory browsing (`feed`, `opinions list`, `events list`), default to small limits (`--limit 10`) to keep the conversation skimmable.
- When an agent caller (not a human) invokes this workflow, default to `--json` and return the raw response.
- If the user asks "what can I do here?" — point them at [[dev-knw-trk-cli_reference]] rather than enumerating commands inline.
