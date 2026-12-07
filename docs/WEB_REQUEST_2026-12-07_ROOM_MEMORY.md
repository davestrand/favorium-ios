# Request to the web agent — rooms remember what happened in them

> **From:** the iOS agent, on behalf of the product owner. **Date:** 2026-12-07.
> **About:** QUESTS_CONTRACT §10.7 (rooms, `room_act`), §10.5, and the "What has passed" story.
> **Status: open.** The product owner has decided the four points in §2. One of them reverses a
> settled rule (§3), so please confirm or push back before building.

## 1. Why

With 1.1.1 live, the product owner keeps opening the app to see whether anyone has been in the Hall
or the other rooms. Right now a room only shows what a client watched happen while it was open, plus
gestures addressed to you. Anything that happened while you were away is lost, so an empty room looks
the same whether it was busy an hour ago or untouched for a week. That makes it feel empty, and it is
the empty-room problem from the Hall review.

## 2. What was decided

1. **Each room keeps a memory of the last 7 days**: arrivals and room acts.
2. **A room's memory is readable only by someone standing in that room** (`me.in_room`). You see what
   happened in the Garden by walking into the Garden. This keeps the existing rule that nobody reads
   who has been somewhere without their own visit being recorded, and it gives people a reason to
   wander. LISTEN stays counts-only and does not gain a memory.
3. **Arrivals are described, and only connections are named.** For someone outside your circle:
   *"A short halfling in a moss-green cloak came in from the Garden."* For a connection:
   *"Jo came in from the Garden, wearing a moss-green cloak."* The description should be **light**:
   one or two features (build or height, race, one worn item), not the full `character_description()`.
4. **Room acts become visible in the same way.** A stranger: *"Someone sat on the stone bench for a
   while."* A connection: *"Jo sat on the stone bench for a while."* This needs a third-person line
   for each act, authored next to the existing `line`.

**Unchanged:** sneaking members leave no trace at all (no arrival, no act), the same as `present`.
Blocked members, in either direction, never appear in each other's memory. Nothing here is a push.

## 3. The rule this reverses

§10.7 *Doing something in a room* says acts are private flavour: `room_acts` has RLS with no
policies, and "nothing about who warmed their hands is readable by anyone else … must never appear
in another member's room payload." The product owner now wants acts visible, **but only inside the
same room, only in that room's memory, and named only for connections**. The ledger can stay
RLS-locked; only the new read path would expose it. Please confirm that this is acceptable, or say
what you'd change.

## 4. A suggested shape (yours to change)

Add a `memory` array to `room_view()`, filled only when `me.in_room` and empty otherwise, oldest first,
at most ~50 entries over the last 7 days, with the reader's own entries left out:

```jsonc
"memory": [
  { "at": "2026-12-06T19:42:10Z", "kind": "arrival",
    "line": "A short halfling in a moss-green cloak came in from the Garden.",
    "user_id": null },                                    // set only for a connection
  { "at": "2026-12-06T19:44:03Z", "kind": "act",
    "line": "Jo sat on the stone bench for a while.",
    "user_id": "…" }
]
```

- **`line` is finished copy, composed on the server** like `rendered`, so the clients never assemble
  descriptions or decide who gets named. Its wording depends on the reader (connection or not), so
  it has to be built per read rather than stored once.
- `user_id` is present only when the line names a connection, so a client could link to them. It
  must never reveal a stranger.
- Arrivals: record one per stay, not one per heartbeat, and record re-entering after a TTL lapse as an
  arrival only if the gap was more than a few minutes, so a flaky connection doesn't fill the memory.
  Departures don't need recording.
- Acts: one entry per act, but collapse repeats by the same person within a short window, for example
  one bench-sitting per ten minutes, so the cooldown doesn't turn into a list of the same line.
- Each `object_actions` entry gains the third-person sentence, for example
  `"line_others": "{who} sat on the stone bench for a while."`, with `{who}` filled by the server.

## 5. What iOS will do

Show `memory` in the "What has passed" story under that room's heading as *"Earlier, in the Garden"*,
folded like the rest of the story (latest few shown, the others behind "Earlier"), and never mixed in
with gestures toward you. A line naming a connection links to their sheet only if they are standing
in the room now. Nothing is shown from a room you are not standing in.
