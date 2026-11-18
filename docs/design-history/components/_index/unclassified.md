# D78 — Unclassified items

Owner instruction: items that cannot be placed go into a separate file. Two parts: items that are in no classified source (part 1), and items placed in `classification.md` with low confidence (part 2, listed for review, already counted there).

## 1. Older decision files: decisions found nowhere in the current sources (18)

`weltari-decisions-2026-10-17.md`, `weltari-decisions-2026-10-18.md`, `weltari-design-notes.md` and `weltari-gap-register.md` each carry a "merged into weltari-decisions.md on 2026-10-21" banner. The gap register holds code gaps (G-01…G-23), not decisions. The check therefore covered the 160 entries of `weltari-decisions.md` (REG) and the W-01…W-17 sections of `weltari-design-notes.md` (DN). Superseded entries were skipped, for example World Agent W-01…W-07 → W151, S-12 300K → W72, U-05 → W92/W95. Each item below is an older-file decision with no trace in the rulings, D61, the owner answers or the settings/frontend files. **The owner should confirm whether it is still valid.** "Possible trace" names the closest current item.

| Id | Source | Gist | Why unplaced | Best guess |
|---|---|---|---|---|
| REG-A-04 | `weltari-decisions.md` l.135-141 | Tool registry per role; a "list/search tools" tool plus one index line in the skill file; MCP as the route for players' agents and community packages (research direction) | Older file; not carried. Possible trace: rulings §10.3, W231, D66 | C10 (sec. C12) |
| REG-A-07 | `weltari-decisions.md` l.156-162 | Imported 2026-07-21 backlog. V1.5: GM profiling consumption, minted-character art sets, user Feed posting, config panel for env-only knobs. V2: backpacks/`transfer_object`, multiplayer, resolve loop, FEL/DES/Director, object nesting, group fan-out. "Review wiki writes" toggle deferred; `interact_object` stays | Mixed backlog with no single owner component; not carried. Possible trace: W439 attempt split | C01 backlog (sec. C10, C04) |
| REG-T-05 | `weltari-decisions.md` l.211-217 | World-list grid with each world's id and current time. A rewound world carries a "rewound" flag that only the GM and the player see. The GM can request a rewind, which the player confirms | Not carried. Possible trace: W161/W164, W401 | C09 (sec. C11, C10) |
| REG-T-08 | `weltari-decisions.md` l.233-239 | A future MCP skill tells agents that earlier revisions are recoverable from the ledger | Not carried. Possible trace: W313 | C10 |
| REG-T-13 | `weltari-decisions.md` l.270-276 | Deterministic calculate-travel tool (start, destination → time and travel time); the Narrator is not forced to move; the engine adds travel time at a move and notifies | Not carried. Possible trace: D-A05-S05 (2a), W373, D-A04-03 | C07 (sec. C06) |
| REG-T-14 | `weltari-decisions.md` l.277-283 | Moving between inner places of one place costs 1 fictional minute | Not carried; W398 (2) says a presence-only `set_scene` takes no time, which may conflict | C06 (sec. C07) |
| REG-S-15 | `weltari-decisions.md` l.457-464 | The Narrator treats the player as a normal character: "let A be here" does not bring A in. The player invites by message. The Narrator may trigger a frontend reminder | Not carried. Possible trace: W261, W278 | C02 |
| REG-M-12 | `weltari-decisions.md` l.597-604 | Two-stage retrieval of own history (compact candidates, then open). Results show read/unread. Tool latency may be rendered in-world ("let me check") | Not carried. Possible trace: W111, W119, D-A06-18 | C03 (sec. C12) |
| REG-M-14 | `weltari-decisions.md` l.612-618 (M-13 l.605-611) | Player card filled at world creation (background, appearance), editable later with a conflict warning. Characters read only the appearance, within their horizon, and keep their own understanding of the player | Not carried. Possible trace: W346, W18, W210 | C10 (sec. C03, C11) |
| REG-M-16 | `weltari-decisions.md` l.626-632 | Character-facing context names in-world participants, never "the User" or human/AI labels. Whether neutral context reduces favouritism is still to be evaluated (Q-22) | Not carried. Possible trace: W61 | C03 (sec. C12) |
| REG-M-21 | `weltari-decisions.md` l.662-668 | V1 characters cannot message other characters on their own or act for the user. A scene character may ask the player to contact someone. Inter-agent communication is V2 | Not carried. Possible trace: D-A06-12 | C04 |
| REG-L-01 | `weltari-decisions.md` l.877-883 | Familiar map-product conventions. A long avenue may use one background. No 360° images and no 3D in V1. Keep a semantic-map path to 3D open. Local ComfyUI later | Not carried. Possible trace: D-A05-S10 (5), D-A05-B01, D64 | C07 |
| REG-L-03 | `weltari-decisions.md` l.892-898 | V2/V3: height on the map (contours), viewpoint images such as "the city from the hilltop", perhaps via a 3D blockout | No trace | C07 |
| REG-L-12 | `weltari-decisions.md` l.956-962 (Candidate) | Top-left minimap with the player's location; the map is reachable from the scene page | Status was only "Candidate". Possible trace: D-A05-S12 | C11 (sec. C07) |
| REG-U-04 | `weltari-decisions.md` l.1040-1046 | Chat UI has a model selector and a reasoning-effort selector, default MEDIUM | May conflict with W92/W95 (models chosen per role at first launch) | C11 |
| DN-W-04 | `weltari-design-notes.md` l.112-125 | Local ComfyUI media generation in the future (not V1), behind a backend contract | No trace | C11 (sec. C07) |
| DN-W-05 | `weltari-design-notes.md` l.127-140 | Characters query relevant Feed activity when responding and reflecting (read-only; access ≠ awareness ≠ permission to disclose) | Not carried. Possible trace: D-A06-15 (Feed), D-A06-18 | C04 (sec. C03) |
| DN-W-11 | `weltari-design-notes.md` l.244-257 | Every meaningful drawn map feature has an identity. Blank regions ignore clicks. Selection uses feature geometry, not a vision model. A road may have a parent identity with enterable segments | Partly overtaken by D64 and D67 (2). Possible trace: D-A05-S10 | C07 |

## 2. Placed with low confidence (in `classification.md`; review when writing phase 2)

| Item(s) | Placed in | Why uncertain | Alternative |
|---|---|---|---|
| Institutions: D70-I2, D71-V3-institutions, D73, D71-mailboxes, D63-inbox-v1 | C04 (Inbox, mail, DMs) | Institutions are also places (D70: "each place may belong to an institution") and functional characters (C03) | C07 for the place–institution field; C03 for functional characters |
| Cold-start and tutorial items: W315 `story_seed`, W325, W337, W415 `tutorial_seed`, D63-coldstart-conflicts, round-4-note-tutorial | W315/W325/W337 in C02 or C03; W415, D63 and round-4 note in C10 | The component table puts world creation in C10, but these are Narrator inputs | Keep the split; cross-reference both ways (secondaries set) |
| D-A04-03 (set_scene and time tools wait for the reader), D-A04-04 | C02 / C09 | Equally a Time (C06) and Rewind/interruption (C09) rule | C09 primary for both |
| W16 (fictional time rules; reflection trigger timing) | C01 | It mixes a principle with reflection/rewind mechanics, and W411 superseded the reflection part | C09 for the surviving rewind part |
| W128 (keeping thinking), W258, W275 | C11 (models) | Also Narrator (C02) and append-only principle (C01) | C01 |
| D69-merge-setscene-time / D70-field (extra-time field on `set_scene`) | C02 | It also changes C06's `advance_time` rules (see conflict P11) | C06 |
