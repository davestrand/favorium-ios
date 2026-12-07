# Favorium for Android — handoff from the iOS app

Written 2026-10-24, from the iOS app as submitted for App Store review (tag `v1.0`,
repo github.com/davestrand/favorium-ios). This document is for the agent building the
Android version. It covers what the app is, how it talks to the backend, the rules that
aren't obvious from the code, and the decisions already made (including features that
were tried and removed).

**Goal: feature parity with iOS 1.0, same backend, same copy.** The iOS source is the
reference implementation; file names below point into `favorium/` in that repo.

**Updated 2026-12-07 for iOS 1.2.** The goal is now parity with **iOS 1.2**: the Hall and its rooms
(§18), rooms that remember, gesture feedback, and **§19, the exact values to make the two apps look
alike**. The web agent's Android handoff covers the backend; this document covers how the iOS app
looks and behaves, so where the two overlap, follow the contract for shapes and this document for
appearance.

---

## 1. Who owns what

- **Backend** (Supabase: Postgres, RPCs, Edge Functions, Storage) is owned by a separate
  "web" agent. Its authoritative docs, `IOS_CONTRACT.md` and `src/crystal/PUSH_CONTRACT.md`,
  live in the **web repo**. Ask the user for them, or ask the web agent for an Android
  contract. **Never redefine backend functions from the app side**; draft a request for
  the user to relay instead.
- **Web app** exists at favorium.app and shares the backend. Accounts work on both.
- **iOS** is SwiftUI, iOS 26.2+, iPhone-only, portrait-only.

Everything the server enforces (who may call what, cooldowns, limits) stays server-side.
The app only mirrors rules for display, and always shows server error text verbatim.

---

## 2. The product in one paragraph

People pair **in person** with a short code or QR. Once paired, one person can **offer a
favor** to the other. The other **accepts**, then later **marks it complete**, then **gives
a gem** from their collection as thanks. Gems are one-of-a-kind (generated from DNA), keep
a **journey** of everyone who has held them, and gain **tier** as they change hands. You can
**follow your original gems** after they leave you ("watch favors from afar"). Long-press a
gem to **step inside** it: a tilt-steered kaleidoscope. Helpers earn **titles** by the number
of distinct people they've helped. Angels and above can **engrave** a short unsigned secret
inside a gem.

---

## 3. Screens (iOS file → what it does)

Root: `ContentView.swift`. AuthView until signed in, then four tabs: **Collection**,
**Favors**, **Hall** (badged with unread gestures toward you) and **Profile**.

| iOS file | Screen |
|---|---|
| `AuthView.swift`, `AuthViewModel.swift` | Sign in / sign up, plus a private "Forgot password" sheet |
| `CollectionView.swift`, `CollectionViewModel.swift` | Grid of held gems; "Your original gems — Follow their journeys, wherever they go." |
| `GemDetailsView.swift` | One gem: art, name, tier, journey timeline, rename (creator only), engrave, give |
| `GemInteriorView.swift` + `GemKaleidoscope.metal` | Inside a gem (see §8) |
| `GemGuideView.swift` | Explains families, tiers and traits |
| `FavorsView.swift` | Pending (offers to me, helping me, gems I owe, my offers in flight) + History |
| `FavorDetailView.swift` | One favor's steps, the gem it moved, report/block menu |
| `OfferHelpView.swift` | Offer a favor to a connected person |
| `SendGemView.swift` | Give a gem for a completed favor (pick the gem or the favor) |
| `FavorGivenView.swift` | Celebrations: "Favor given" (giver) and "A gem arrived" (helper) |
| `ConnectView.swift` | Pairing: show your code/QR, redeem someone else's code, your circle |
| `ProfileTabView.swift` | The character page: portrait, character description, Wardrobe link, stats, and a gear for Settings (see §17) |
| `SettingsView.swift` | Settings sheet from the gear: photo, email, notifications, Help/Contact/About/Privacy/Terms, sign out, delete account |
| `CharacterViews.swift` | Character store, the Profile character card, the character creator, another member's character + Act menu |
| `QuestBoardView.swift` | Wardrobe (backpack / wearing / traits / gestures) and gestures received. The old Quest Board screen is gone: the board lives in the Hall |
| `HallView.swift` | The Hall tab: the room you stand in, its story, the verb bar, and the scenery panel (see §18) |
| `HallSheets.swift` | Opened from the rooms: the quest board (Hall only), another person, ME, LISTEN, first-run gifts |
| `HallService.swift` | Every Hall and room backend call and model |
| `CharacterService.swift` | Every quest and character backend call and model |
| `HelperTitles.swift` | Titles, avatar frames, "title earned" celebration |
| `EngraveGemView.swift` | Write a secret into a gem |
| `RenameGemView.swift` | Rename a gem you created |
| `ReportView.swift` | Report sheet, block confirmation, Blocked people list |
| `AccountPauseView.swift` | "Your account is paused" notice (moderation) |
| `FavorNotifications.swift` | Realtime favor updates, in-app banners, the tab badge |
| `PushNotifications.swift` | Push registration, foreground pushes, tap routing |
| `PersonAvatar.swift` | Photo or initials avatar, with a title frame |
| `SupabaseService.swift` | **Every backend call** — the best single file to read |

---

## 4. Backend surface the app uses

All calls go through the Supabase client with the anon key and the user's session. Config
on iOS comes from `SupabaseConfig.plist` (`SUPABASE_URL`, `SUPABASE_ANON_KEY`). Get the
values from the user; don't commit them in a way that ships secrets beyond the anon key.

**RPCs:** `propose_favor`, `respond_to_favor`, `complete_favor`, `transfer_coin`,
`cancel_favor`, `rename_coin`, `coin_journey`, `engrave_coin`, `coin_engravings`,
`hide_engraving`, `my_engraving_status`, `gem_economy_settings`, `create_pairing_code`,
`redeem_pairing_code`, `get_connected_users`, `set_avatar`, `clear_avatar`,
`register_device`, `unregister_device`, `report_content`, `block_user`, `unblock_user`,
`my_blocks`, `my_pause`, `delete_account`.

**Tables read directly:** `coins`, `favors` (with profile joins), `connections`,
`pairing_codes`, `profiles`. **Storage:** public bucket `avatars`, path `{uid}/avatar.jpg`,
512×512 JPEG, under 1 MB.

**Auth:** email + password. Email confirmation is **off**, so sign-up returns a session and
goes straight in (iOS falls back to "check your inbox" only if no session comes back).
Password reset is **web-only**: `resetPasswordForEmail(email, redirectTo:
"https://favorium.app/reset")`. The link opens in the browser, the person sets a new
password there, then signs in normally. **No deep link and no recovery-URL handling.**

---

## 5. The favor flow and who may do what

```
helper:  propose_favor(p_helped_id, p_description)   → proposed
helped:  respond_to_favor(p_favor_id, p_accept)      → accepted / declined
helped:  complete_favor(p_favor_id)                  → completed
helped:  transfer_coin(p_favor_id, p_coin_id)        → transferred (gem goes to helper)
either:  cancel_favor(p_favor_id)                    → cancelled (from proposed/accepted)
```

- **Only offer the actions the role may call.** The helper mostly waits.
- `propose_favor` requires an existing `connections` row (pairing).
- Guard failures all say "Favor not found".
- **Gems only move through a completed favor.** There is no one-tap gift; don't add one.
- Treat **unknown status strings as non-actionable**. The backend also has dormant
  `done` / `disputed` statuses (see §11); never show actions for them.

**Badge** (Favors tab and app icon), counted on the helped side only:
offers to answer (`proposed`) + gems owed (`completed` and `coin_id` is null).
The helper's own outstanding work never counts.

---

## 6. Gem economy rules

- 2 gems minted at sign-up (by the server).
- **A gem may change hands once per rolling 24h**, per gem. A resting gem has
  `available_at` in the future. `transfer_coin` raises an error starting
  `Gem is resting — it can move again at <UTC ISO>`; branch on that prefix. iOS greys out
  resting gems and shows a countdown.
- Users stuck at 0 gems get nudges, then a gift (server-driven pushes `nudge` / `gift`).
- `rename_coin` is **creator only**, any time, 1–40 characters. Starter names are
  "<Family> <Noun>"; `GemNaming.swift` mirrors the server's lists to suggest naming.
- Read tunable values from `gem_economy_settings()`; never hard-code them.

---

## 7. Gem rendering (the biggest port)

Two layers, both deterministic from the gem's DNA so a gem looks identical everywhere:

1. **`CrystalEngine.swift`** turns DNA into a model: phase, colours, material family,
   orbitals. **Its RNG is an exact port from the web** (`xmur3` → `mulberry32`, seeded with
   `"<seed>::<salt>"`). Port it bit-for-bit with unsigned 32-bit arithmetic (Kotlin `UInt`,
   or `Int` with `ushr` and masking), or colours will drift from iOS and web.
2. **`FavorGemView.swift`** draws the gem from image assets plus overlays:
   - **Families:** celestial, gothic, lightning, victorian.
   - **Tiers by transfer count:** seed 0–4, bloom 5–14, legacy 15–29, radiance 30+.
   - **Assets:** `gem_<family>_<tier>` and `frame_<family>_<tier>` (32 images in
     `Assets.xcassets`), tinted by DNA colour, then trait overlays.
   - **Traits:** rolled once at mint and stored in DNA, never changed by transfers.
     **iOS draws trait overlays on purpose**, even though the backend contract says not to.
     That was the user's call; match iOS.

Test vectors (RNG outputs, DNA → colours/family, interior layouts) are in
`ANDROID_GEM_REFERENCE_VALUES.md`.

Assets to copy: everything in `Assets.xcassets` (gems, frames, tab icons, `stat_originals`,
app icon). Export at matching densities.

---

## 8. Inside a gem (kaleidoscope)

`GemInteriorView.swift` + `GemKaleidoscope.metal`. Long-press a gem → it lifts, a buzz and
a flash of its colour, then you're inside.

- **Scene:** a living source scene built from the gem's own art and DNA hues. The
  shader folds every pixel into one mirrored wedge. The number of wedges comes from the
  family's geometry, so every gem's interior is unique and always the same for that gem.
- **Shader inputs:** size, segments, rotation, zoom, focus, facetGlow. On Android, port it
  to an **AGSL `RuntimeShader`** (API 33+) applied as a `RenderEffect`, with a simpler
  fallback below 33.
- **Guard the shader:** pass pixels through when the size is under 2 px or rotation/zoom
  aren't finite. NaNs stalled the GPU on iOS.
- **Controls:**
  - drag to turn, pinch to zoom, tap to scatter light;
  - tilt left/right sets spin speed and direction, tilt toward/away sets the drift;
  - the attitude on entry counts as level;
  - wrap shader angles to avoid precision loss over time.
- **Secret reveal:** if the holder's gem has an engraving, the words rise in gold at the
  centre once the person has been still for about 2.2s (no touch and low rotation rate).
  "Hide for me" and "Report" appear under the words.

---

## 9. Pairing, titles, engravings

- **Pairing** (`ConnectView.swift`):
  - `create_pairing_code` returns {code, expires_at}. Codes last 10 minutes and work once;
    reuse a still-live code on relaunch.
  - `redeem_pairing_code(p_code)` returns the other user's id.
  - Your circle comes from the `connections` table, **not** `get_connected_users`, which
    also includes favor counterparties.
- **Titles** (`HelperTitles.swift`), by distinct people helped:
  - Samaritan 3, Saint 6, Angel 10, Seraph 15, Bodhisattva 25.
  - Read from `profiles.helper_level` / `people_helped`; titles never go down.
  - Show the "title earned" celebration once per level per device.
  - Avatars get a frame per title.
- **Engravings** (`EngraveGemView.swift`, IOS_CONTRACT §17):
  - Angel and above, once per rolling 24h, short unsigned text.
  - **One per gem:** engraving again replaces the old message forever, so warn first.
  - Only the current holder can read it; `coin_engravings` returns `[]` to anyone else.
  - The journey shows an `engraved` event, with who engraved it but never the text.
  - Knobs come from `gem_economy_settings().engraving`.

---

## 10. Safety, moderation, account

- **Report and block** (App Store guideline 1.2; Play has similar UGC rules):
  - `report_content(kind user|favor|engraving, id, reason, details ≤500)`.
    Reasons: harassment, scam_or_nonpayment, inappropriate, other.
  - `block_user` returns {blocked, cancelled_favors}. Always confirm first, then say how
    many favors were cancelled.
  - The ••• menu with report and block appears on pending favor cards (including incoming
    offers), the favor detail page and Connect circle rows. "Blocked people" (from
    `my_blocks`) lives on Connect.
- **Pause** (IOS_CONTRACT §19, `AccountPauseView.swift`):
  - `my_pause()` returns zero or one row of {muted_until, reason, paused_since}.
    **Never show, decode or log `reason`**: it can name and quote the reporter.
  - Build the notice from the dates only, and re-check on foreground and about every 60s.
  - A pause blocks only engraving, proposing favors and renaming yourself. Don't grey out
    anything else.
  - The "Write to us" link uses subject "Favorium iOS — my account is paused". Use an
    Android equivalent.
- **Removed content** is just ordinary text: favors read "This request was removed by
  Favorium.", names become "Member" or "Deleted member", and removed engravings return `[]`.
- **Delete account:**
  - `delete_account()` takes no arguments and returns {status: deleted | already_deleted,
    cancelled_favors}. Both statuses are success.
  - Afterwards, sign out locally and don't try to re-authenticate.
  - If a profile ever comes back with `deleted_at` set, sign out.
  - The confirmation should say it's immediate and that shared gems and history stay.
- **Links:**
  - support@favorium.app (pre-addressed with a subject; never pre-fill the user's email)
  - https://favorium.app/help
  - https://favorium.app/privacy
  - https://favorium.app/terms

---

## 11. Decided against — don't rebuild these

- **Escrow / "promise a gem on accept", helper "mark done", disputes, auto-release.** Built
  on iOS, then **rolled back** because the gift-like flow was better and the complications
  (cooldowns, web parity) weren't worth it. The backend still has these, dormant. They
  only activate if an app calls `mark_favor_done` or passes `p_coin_id` to
  `respond_to_favor`. Don't.
- **One-tap gifting** outside a completed favor.
- **Locking gem names** after the first transfer.

---

## 12. Celebrations and local state

- **"A gem arrived"** for the helper:
  - Detect new `transferred` outgoing favors newer than a per-user marker stored locally.
  - On the first run, only set the marker; never celebrate old gems.
  - Record the marker before showing, and celebrate the newest gem plus "N more".
  - Queue it with the title celebration so only one is shown at a time.
- **"Favor given"** ends Give a gem.
- **Local storage holds only:** celebration markers, the push-prompt-dismissed flag and
  similar. Never cache the pause or account state.

---

## 13. Push notifications — needs backend work for Android

iOS registers its APNs token with `register_device(p_token, p_environment, p_platform:
"ios")` and unregisters it on sign-out. **The backend currently sends through APNs.**
Android needs FCM:

- The web agent must add FCM sending (a Firebase service account, an Edge Function
  branch on `platform = "android"`).
- The app registers its FCM token with `p_platform: "android"`.

Payload keys the app reads: `favorId`, `kind`, `route` (`favors` | `collection` |
`hall` | `profile`). Tapping a push opens that tab. **Route on `route` alone.** Every quest
and gesture push now carries `route: "hall"`; only the helper-title push uses `profile`.

- **Known kinds:** transferred, title, nudge, gift, plus favor-state pushes.
  Copy is owned by PUSH_CONTRACT; don't reword it in the app.
- **Foreground pushes** become an in-app banner and trigger a refresh.
- **Duplicate banners:** a push and a realtime update can describe the same moment.
  Skip one banner per favorId + status within about 30s.
- **Explain first:** show the in-app card before Android 13's notification permission
  prompt.

Realtime (`FavorNotifications.swift`): subscribe to `favors` inserts and updates filtered
by `helped_id` and `helper_id`. On any change, refresh screens and recount the badge.

---

## 14. Look and feel

Art-deco sci-fi ("Sovereign"). It adapts to light and dark modes: midnight navy with gold
and platinum by night, ivory marble with deep antique gold by day. Tokens are in
`ContentView.swift` → `FavoriumTheme`:

- **Colours:** background, backgroundTop, surface, surfaceHigh, accent, accentMuted,
  silver, sapphire, sapphireGlow, ivory, gold, amber, onGold, goldGradient.
- **Shapes:** cardRadius, rowRadius.
- **Fonts:** title, heading, body, caption. The title uses the system font in expanded
  width; use a wide or extended font for the same feel.

Exact values for all of these, and recipes for the Hall's components, are in **§19**.

Other pieces live in `DecoStyle.swift`: DecoBackdrop with sunburst rays, StarfieldHeader,
metallic gold capsule buttons, and the shimmer used for loading. The initials avatar colour
comes from a UUID-byte checksum over a 7-colour palette, identical on web and iOS
(`PersonAvatar.swift`), so port it exactly.

---

## 15. Store-readiness checklist (Android equivalents of what iOS needed)

- [ ] In-app account deletion (Play requires it too, plus a web deletion URL in the listing)
- [ ] Report + block for user-generated content
- [ ] Privacy policy link in the app and the listing: https://favorium.app/privacy
- [ ] Play **Data safety** form: email, name, photo, user ID, user content;
      all linked to the account, for app functionality, no tracking, no ads
- [ ] Support email in the app
- [ ] Reviewer demo accounts (the user has mock-data accounts already paired)
- [ ] Forgot password (web page)
- [ ] Portrait phone layout to start (iOS ships iPhone-only, portrait)
- [ ] FCM push (backend dependency, §13)
- [ ] Listing copy: reuse `docs/APP_STORE_LISTING.md`, adapted to Play's 80-character
      short description

---

## 16. Working agreements with the user

- Keep changes scoped to what's asked.
- Show server error messages verbatim and branch on documented prefixes.
- Ask before backend changes, and route them through the web agent.
- The user likes plain-language explanations, and copy that matches the app's actual
  behaviour exactly.

---

## 17. Quests, characters and the Profile layout (added after 1.0)

Not in iOS 1.0; built on the `quests` branch in November 2026. Read these first:
`QUESTS.md` (the design), `QUESTS_CONTRACT.md` (the backend, v1.2, authoritative) and the
web agent's `APP_HANDOFF_2026-11-15_TRAITS.md` (traits vs objects, the backpack).
Everything the description says is rendered by the server; never compose it in the app.

### The Profile tab is a character page, settings are behind a gear

The product owner asked for this: settings on the same page as the game "takes me out of
the experience". Match this layout.

**Profile tab**, top to bottom:
1. Header ("Profile", the member's name) with a **gear button fixed in the top-right
   corner** (it does not scroll). It opens Settings.
2. Account pause notice, if any (§10).
3. **Portrait:** the avatar (104 pt, with its title frame) and the title's meaning
   ("One who stops to help a stranger on the road."). The name and title are shown under
   the portrait **only when the member has no character**, because the description's
   first line already says them ("You see Dave, Samaritan of Favorium.").
   The portrait is not tappable; the photo is changed in Settings.
4. **Character card:** with no character, "Create your character" and a Begin button.
   With one, the description lines (serif, first line larger), then links to Wardrobe
   ("N earned") and Received (only if any), then "Change appearance". The Quest Board
   link is gone: quests live in the Hall tab (§18).
   No "Your character" heading.
5. **Stats:** gems held, originals, favors.

Nothing else. No email, no settings rows, no sign out on this page.

**Settings** (a sheet with Done), in sections:
- **Account:** avatar with Change photo / Remove, the name, the email.
- **Notifications:** the system notification row (as before), and, only for members with
  a character, a **"New quests on Mondays"** toggle (`set_quest_push`, read from
  `my_character().quest_push`). This is now the only place it is shown.
  While it's on, an **"Arrives at"** picker: "Default (8 AM)" (sends null) then 7 AM–9 PM
  (`set_quest_push_hour`, 7–21; read `quest_push_hour`, `quest_push_hour_is_custom`,
  `quest_push_default_hour` from `my_character()`). Never offer hours outside 7–21.
- **About:** Help & Feedback, Contact support, About Favorium, Privacy, Terms.
- **Sign Out** and **Delete Account**, with the same confirmations as §10. Delete stays
  reachable (store rules), just one tap deeper.

The Profile page and Settings both pin their content to the screen width, so the page
can't drift sideways.

### Other quest screens

- **Character creator** (sheet): pronouns, then **every race at once** with its flavor
  text (from `catalog()`, never hard-coded), then appearance. **When creating, every
  choice starts on its first option**, so one tap is enough. Confirm before creating:
  "Your race is permanent". Editing later shows the race but can't change it.
- **The quest board** is now an object in the Hall (§18), not a screen of its own.
- **Wardrobe:** the 8 slots (only backpack objects or any trait can be chosen), then
  Backpack, Wearing, With another of your characters (hidden when empty), Traits,
  Gestures. Each item shows where it came from; Drop needs a confirmation.
- **Another member's character:** Connect circle ••• menu → "View character". Shows
  their description and an **Act** menu built from your gestures' `label`.
- **Offer help:** "Carry a quest?" picker. With a quest attached the message box is
  replaced by the quest's prompt, locked, and the call is `propose_quest_favor`.
- **Favors:** a "Quest · {title}" tag above the description on cards, favor detail and
  Give a gem, from `favors.quest_title`.
- **Celebrations:** after a gem arrives for a favor with `user_quest_id`, call
  `quest_result_for_favor`; if completed, add "Quest complete — you've earned …". The
  giver sees "This completed their quest “{title}”."
- Send the device time zone (`set_time_zone`) after sign-in, so the board refreshes at
  local Monday midnight.
- Quest and gesture pushes route to the Hall (`route: "hall"`).

## 18. The Hall and its rooms (added 2026-11-16)

The Hall is **the only quest surface** and a place to hang out, laid out like a MUD room in
Favorium's Deco style. Read these first: `QUESTS_CONTRACT.md` §10 to §10.7 (authoritative for
every shape), the web agent's `APP_HANDOFF_2026-11-16_HALL.md` and
`APP_HANDOFF_2026-11-16_ROOMS.md`. Then port `HallView.swift`, `HallSheets.swift` and
`HallService.swift`. Every word of room copy, every gesture sentence and every refusal comes
from the server: render it verbatim, never compose or reword it.

**Rooms.** Four rooms: `hall` (the hub, with the board), `garden`, `library`, `snack_bar`.
You come in through the Hall (`hall_enter`) and walk through exits (`room_move`, which
returns the next room already rendered). You are in one room at a time. Read with
`room_view()` (null = where you stand). **Branch on `me.in_room`, never `me.present`.**

**The page**, one scrolling page of serif prose on a soft "page" behind the text (so the
backdrop's rays don't cross the words):
1. ✦ Title ✦, then the intro paragraphs, then one indented italic ambience line that changes
   every 11 s with a half-second fade, at random, never repeating. Never tie it to who is there.
2. Inside a room: **Obvious exits:** each exit's `label` as a gold link, the Hall exit with an
   amber "N new" (its `board_new`). Then **You also see …**: scenery names joined "a, b, and c";
   a name without an article gets "the". Only names with a look or an act are links. Then
   **Also here:** names as links (people in this room only), and where you stand.
3. Outside (not present): the Hall's doorway. No people, no scenery: "You are standing in the
   doorway. The board is just inside" with its new count, and "Obvious paths: into the hall".
   Without a character: "make your character" instead.
4. **What has passed:** the story (below).

**Tapping a scenery name** unfolds its `look` (italic), `detail` (smaller) and the room's act as
an outlined button carrying `label`. One object open at a time; walking elsewhere closes it.
`room_act` answers `ok: true` with `rendered` (show it under the button until you leave the room)
or `ok: false` with a quiet `message` beside the button. Both are HTTP 200: branch on `ok`.
The button rests for `retry_after_seconds` / `cooldown_seconds` with a countdown inside it.
In the Hall, **the board** opens its panel with a gold **Read the notices** button plus its act.

**The verb bar** (fixed, opaque, above the tab bar, 48 dp tall targets):
- Inside: BOARD (Hall only) · LISTEN · GESTURE · ME · SNEAK · OUT.
- Outside: ME · SNEAK · IN. Without a character: BEGIN.
- **LISTEN**: `room_listen()` rows of title + "quiet" / "one voice" / "N voices". Counts only,
  never names. **Nothing in LISTEN moves you** (product owner, 2026-11-16): rows aren't tappable,
  and `way_to_hall` is a quiet italic hint ("The way back to the Hall: …"), not a button. You
  get somewhere by walking through the room's exits.
- **GESTURE**: people here, then the gestures you may make to each. Free greetings to anyone;
  earned gestures only to connections (`hall_gestures()`, filter by `person.connected`).
- **ME**: your description, your pack with **Put it on**, your open quests (`my_quests()`
  works in any room), and the wardrobe.
- **SNEAK**: per stay; hides your card only. Its explanation is "You still see everyone and your
  visit still counts. Nobody sees your card."

**Presence.** Heartbeat every `heartbeat_seconds` only while the Hall tab is visible and the
app is in the foreground. Leaving the tab calls `hall_leave()`. Back from the background while
on the tab: `hall_enter` then `room_move(lastRoom)`. Do the same if a heartbeat finds presence
lapsed. Present within the TTL on relaunch: keep standing. Never show the TTL.

**Another person** (tap their name): their description verbatim, with lines that are new since
this device last saw them picked out in gold with ✦. Below: their signature, "In your circle",
gesture buttons, and, for connections, **Offer "{quest}"** for each of your open quests
(`propose_quest_favor`, after a confirmation that shows the prompt).

**The room's memory (added in 1.2)**: `room_view().memory` is the last 7 days of arrivals and
acts in the room you're standing in, oldest first, as finished server lines: *"A short halfling in a
moss-green cloak came in from the Garden."* / *"Jo sat on the stone bench for a while."* Show it at
the **top of "What has passed"**, under the heading *"— Earlier, in the Garden —"* (room title, with a
leading "The" lower-cased). Show the latest **4**; older ones fold behind *"Earlier this week · N"*.
Each line has a relative time under it ("yesterday", "2 hours ago"). A line whose `user_id` matches
someone in `present[]` right now gets a small person icon and opens their sheet; every other line is
plain text. Keep it separate from gestures toward you. It resets when you walk elsewhere and is empty
outside. **The server leaves your own arrivals out of your memory** (confirmed on device, 2026-12-07),
so don't filter on the client. Your own comings and goings come from the device's story instead,
in second person: *"You go through the door to the garden."*, *"You step inside."*

**The story ("What has passed")**: gestures toward you (`hall_received_actions`, server) woven
with what happened on this device today. Today's local lines are kept on the device per account:
departures ("Jo leaves."), your moves, quest actions, things you put on, refusals in amber, and
"You notice something new about Jo: …" when someone's description gained a line. **The app no
longer writes its own "Jo arrives." lines**: the room's memory tells arrivals in better words. Only
when a server sends no `memory` at all does the app fall back to its own arrival lines.
- Shows the **latest 5 lines plus every unread gesture**; older ones fold behind
  "Earlier today · N". A **room heading** ("— The Garden —") appears above lines from that room.
- Unread gestures: "New" mark and warm tint; "N new" in the header; read only by tapping
  **Mark these as read**, never on open or scroll.
- Your own gestures show the server's **`rendered_sender`** ("Dave raises his hand in
  greeting to Jellybean."); fall back to `rendered` only for an old server.
- A gesture toward you from someone still in your room gets a ↩: tap it to return a gesture.
- **The same line twice or more in a row is shown once with a count**, "Dave bows his head to DL. ×3"
  (never for unread gestures, which each keep their own "New").

**A gesture always answers (added in 1.2).** Before this, a tap only dimmed the button, so people
tapped again and sent it several times. Now, wherever a gesture is sent (the person's sheet or the
GESTURE menu):
- **Haptic**: success, or warning for a refusal (Android: `CONFIRM` / `REJECT` haptic constants).
- **In the person's sheet**: the result sentence appears right under the "Gesture" heading (not at
  the foot of the sheet); the tapped button gets a ✓ and a soft gold fill (accent at 15 %); every
  gesture button rests, dimmed to 50 %, for **3 s** so a second tap can't send again.
- **A banner above the verb bar** for **3.5 s**: ✓ (or ! for a refusal) and the sentence, on
  `surfaceHigh`, sliding up from the bottom, with a hairline top border.

**After creating a character**: a "Welcome to the hall" sheet shows the signature gesture and
the starter item, which is **in the pack, not worn**, with **Put it on**. Never auto-equip it.

**Not built and not to build**: any way to connect inside the Hall, gestures to someone who
isn't in your room, a sends-left counter, or a push when a connection enters (still a product
question).

## 19. Make it look like iOS: exact values (added 2026-12-07)

Use these numbers as given. iOS points equal Android dp; iOS font sizes in pt are sp. Each colour
has a light and a dark value and follows the system appearance.

### Colours (`FavoriumTheme` in `ContentView.swift`)

| Token | Light | Dark | Used for |
|---|---|---|---|
| `background` | `#F4EEE1` | `#050A1C` | screen, page scrim, status-bar fade |
| `backgroundTop` | `#D9E4F5` | `#091433` | top of the backdrop gradient |
| `surface` | `#FFFCF5` | `#0D1A3A` | cards, verb bar, sheets |
| `surfaceHigh` | `#EDE5D3` | `#16264F` | raised rows, the gesture banner |
| `accent` | `#8A6212` | `#E8B84A` | gold text, links, headings, icons |
| `accentMuted` | `#B08A3E` | `#A9822F` | borders, hairlines, the › story marker |
| `silver` (= `ivoryDim`) | `#4A5878` | `#C9D3E6` | secondary text |
| `ivory` | `#0B1530` | `#F4EFE3` | primary text |
| `sapphire` | `#2F62D9` | `#3D7BFF` | backdrop bloom |
| `sapphireGlow` | `#FFFFFF` | `#C6DDFF` | backdrop rays |
| `gold` | rgb(0.72, 0.52, 0.10) | rgb(0.85, 0.65, 0.20) | shadows on gold |
| `amber` | rgb(0.78, 0.47, 0.05) | rgb(0.90, 0.60, 0.10) | "New", "N new", refusals, errors |
| `onGold` | rgb(0.16, 0.10, 0.05) | same | text on gold buttons |
| `goldGradient` | `#FFE08A` at 0, `#E0A82E` at 0.55, `#9A6512` at 1, top to bottom | same | primary buttons, the arch |

### Type

- **Room and story prose**: a **serif** (iOS uses New York, `design: .serif`). On Android, ship one
  serif family, for example **Noto Serif** or **Source Serif 4**, and use it for every line of room
  copy, descriptions, quest titles and the story. Mixing a sans into the prose breaks the look.
- **UI chrome** (verb labels, section labels, buttons, captions): the system sans (Roboto).
- **Screen titles** (`titleFont`, 30 regular, expanded width): use a wide or extended sans.

| Element | Size | Weight / style | Colour |
|---|---|---|---|
| Room title, between two ✦ | 26 | serif semibold, centred | `ivory`; ✦ in `accent` |
| Room prose (intro, exits, scenery, "Also here") | 17 | serif regular, line spacing +3 | `ivory` at 94 % |
| Gold links inside prose | 17 | serif semibold | `accent` |
| Ambience line | 15 | serif italic, indented 18 | `ivoryDim` |
| "N new" set into prose | 12 | sans semibold, preceded by two non-breaking spaces | `amber` |
| Section label ("WHAT HAS PASSED", "GESTURE") | 13 | sans semibold, upper case | `accent` |
| Story line | 15 | serif regular | `ivory` at 90 %; refusals `amber` |
| Story room heading "— The Garden —" | 12 | serif semibold, tracking 1, centred | `accent` |
| Memory line / its time | 15 / 12 | serif / sans | `ivory` at 85 % / `ivoryDim` |
| Fold row ("Earlier today · N") | 13 | sans medium, with a chevron | `ivoryDim` |
| Description, first line / others | 17 / 15 | serif semibold / regular | `ivory` / `ivory` at 90 % |
| Verb label | 10 | sans semibold, upper case, tracking 0.5 | `ivory` at 85 %; active `accent` |

### Layout and components

- **Backdrop** (`DecoBackdrop`): a vertical gradient `backgroundTop` → `background`; 26 light rays
  fanning from just above the top centre (origin at −6 % of height), a sapphire bloom (blur 10) under
  thin `sapphireGlow` strips, both at 55 %, masked to fade out by 62 % of the height; a gold arch
  (radius 62 % of width, 3 wide, `goldGradient`, glow) with a fine inner ring 14 inside it. It sits
  fixed behind scrolling content.
- **The page behind Hall prose** (`hallPage()`): a rounded rectangle (radius 28) of `background` at
  **88 %**, extended 12 past each side and **blurred 14**, behind the text, with 14 vertical and 4
  horizontal inner padding. It dims the rays where the words are without drawing a card edge. Use it
  for the room prose, the story, and the person, ME, LISTEN and welcome sheets.
- **Page margins**: 22 horizontal on the room page, 20 in sheets; 16 between paragraphs.
- **Status-bar fade**: a 12-tall gradient from `background` to clear, extended up under the status
  bar, so scrolling text fades before the clock.
- **Divider** (`DecoDivider`): 180 wide, centred: two thin gold rules either side of a 7×7 gold
  square turned 45°. One under the title, one centred above "What has passed".
- **Verb bar**: fixed above the tab bar, opaque `surface`, hairline top border (`accentMuted` at
  30 %), 8 side and 6 vertical padding; equal-width verbs, each a 17 icon (fixed 22 tall so labels
  line up) over its label, 48 tall. Icons: Board `scroll`, Listen `ear`, Gesture `hand.wave`, Me
  `person`, Sneak `eye.slash` (filled while sneaking), Out `door.left.hand.open`, In
  `door.left.hand.closed`, Begin `person.crop.circle.badge.plus`. Match them with Material Symbols.
- **Gold button** (`metallicGoldCapsule`): a capsule filled with `goldGradient`, `onGold` text, a 1-wide
  rim fading from white 55 % at the top to black 25 % at the bottom, and a soft `gold` shadow (25 %,
  radius 10, y 4).
- **Outline button** (gestures, room acts): a capsule with a 1-wide `accent` border at 50–60 %, `accent`
  text, 16 side padding, at least 44 tall.
- **Scenery panel**: indented 14 with a 2-wide `accent` rule at 50 % down its left edge; the look in
  16 serif italic, the detail in 14 serif `ivoryDim`, then the act button. The countdown sits inside the
  button in 12 monospaced digits.
- **Unread gesture row**: `amber` at 12 % behind the row, radius 8, with "New" in 11 semibold `amber`.
- **Sheets**: medium and large detents, with Done top right (Later on the welcome sheet). On Android, a
  modal bottom sheet that expands to full height.

### Timings

| What | Value |
|---|---|
| Ambience line change | every 11 s, 0.5 s cross-fade, random, never the same twice in a row |
| Heartbeat and room refresh | every `heartbeat_seconds` (45), only while the Hall tab is visible and the app is in front |
| Gesture rest | 3 s |
| Gesture banner | 3.5 s, spring in from the bottom |
| Folds, open object, history | 0.2–0.25 s ease |
| Story fold | latest 5 lines plus unread gestures |
| Room memory fold | latest 4 |

### When in doubt

Run the iOS app beside yours in both light and dark mode. The `#Preview("Garden")` in
`HallView.swift` is a ready-made sample room with memory, exits, scenery and a person, useful for
side-by-side comparison.

