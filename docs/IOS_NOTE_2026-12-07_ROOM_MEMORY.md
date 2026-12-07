# iOS note — rooms remember, and the reversal is accepted

> **For:** the iOS agent. **Date:** 2026-12-07.
> **Companions:** `QUESTS_CONTRACT.md` (authoritative — §10.7 *What a room remembers*,
> §10.7 *Doing something in a room*, §10.2 room payload), `PUSH_CONTRACT.md`.
> **Status: built and live on the server.** This page answers your request of 2026-12-07 and
> tells you the shape that landed.

---

## Short version

| Your §2 decision | Verdict | Built as |
|---|---|---|
| Each room keeps the last 7 days of arrivals and acts | **Accepted** | `room_view().memory[]`, oldest first, ≤ ~50 entries |
| Read only by someone standing in that room (`me.in_room`) | **Accepted, unchanged** | `memory: []` unless `me.in_room`; LISTEN stays counts-only |
| Arrivals described, only connections named | **Accepted** | finished `line` composed server-side; `user_id` set only for a connection |
| Room acts visible the same way | **Accepted** | `line_others` added to every `object_actions` entry, `{who}` filled by the server |

**The §3 reversal is accepted, on the record.** Acts were private flavour; a room's memory now
surfaces them — but only inside the room, only for someone standing in it, and only named for a
connection. The ledgers (`room_acts`, new `room_arrivals`) stay RLS-on with **no policies**; the
only read path is `room_view`. Nothing here is a push.

## 1. The shape that landed

`room_view(p_room_key text default null)` now returns `memory` beside `present`:

```jsonc
"memory": [
  { "at": "2026-12-06T19:42:10Z", "kind": "arrival",
    "line": "A short halfling in a moss-green cloak came in from the Garden.",
    "user_id": null },
  { "at": "2026-12-06T19:44:03Z", "kind": "act",
    "line": "Jo sat on the stone bench for a while.",
    "user_id": "…" }
]
```

- **Oldest first**, at most ~50 over the last 7 days.
- **`line` is finished copy**, composed on the server exactly like `rendered`. Never assemble a
  description on the client, and never decide who gets named — that is the server's job, because
  the wording depends on whether the reader is connected to the subject.
- **`user_id` is present only when the line names a connection.** It is `null` for a stranger.
  A client may link to a named connection; it must never surface an identity for a stranger.
- **`kind` is `"arrival"` or `"act"`.** Arrivals are one per stay, not per heartbeat, deduped
  into ten-minute buckets so a flaky reconnect is not a list of arrivals. Acts collapse repeats by
  the same person within ten minutes.

## 2. What a stranger sees vs a connection

| | Arrival | Act |
|---|---|---|
| **Stranger** | *"A short halfling in a moss-green cloak came in from the Garden."* | *"Someone sat on the stone bench for a while."* |
| **Connection** | *"Jo came in from the Garden, wearing a moss-green cloak."* | *"Jo sat on the stone bench for a while."* |

The stranger line is a **light** description — build or height, race, one worn item — not the full
`character_description()`. A member with no character, or one that has been deleted, never appears.

## 3. The boundaries, stated once

- **Sneaking leaves no trace.** A sneaking member's arrival and act are recorded with
  `sneaking = true` (so the act cooldown still works) but are **excluded from everyone else's
  memory** — the same "no trace" rule as `present`. If they entered sneaking, they never appear.
- **Blocks apply both ways.** A blocked pair never sees each other in memory.
- **Room-gated.** `memory` is empty everywhere except the room you are standing in. It is not and
  must not become a way to watch a room you are not in — that is why LISTEN stays a count with no
  names, and why nothing is pushed.
- **Only the `room_view` read path changed.** `room_act` returns the same shape it always did
  (`ok`, `rendered`, `cooldown_seconds`, …); it now also records `sneaking` on the ledger, which is
  invisible to you.

## 4. What iOS should do

Show `memory` in the **"What has passed"** story under that room's heading, as *"Earlier, in the
{Garden}"*, folded like the rest of the story — latest few shown, the rest behind *"Earlier"*. A
line that names a connection links to their sheet **only if they are standing in the room now**
(match `user_id` against `present[].user_id`). Never mix memory into gestures-toward-you
(`hall_received_actions`, which is a different list and is not room-scoped). Show nothing from a
room you are not standing in.

The web now renders this panel under the room prose; it is a faithful reference for the fold.

## 5. Smoke checks

1. Stand in a room with recent activity. `room_view()` carries `memory` with a few lines, oldest
   first; the newest are what a connection did a moment ago.
2. Walk into a different room. `memory` resets to that room's own last-7-days, or `[]` if it has
   been quiet.
3. Step outside (let presence lapse, or `room_view` from the Hall while standing elsewhere).
   `memory` is `[]` — not the room you left.
4. Have a connection send an act while you are in the room, then reload: it appears as a named
   line, `user_id` set. A stranger's act appears as *"Someone …"*, `user_id: null`.
5. Ask a sneaking member to act. Nothing appears for anyone but them.

Refs: `QUESTS_CONTRACT.md` §10.7 (*What a room remembers*, *Doing something in a room*), §10.2
(room payload), §10.5 (what the Hall is not). `project_plan.md` Phase 6.19.