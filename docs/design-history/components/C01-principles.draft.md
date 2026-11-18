# C01 — Principles and process: draft of changes (after version 1)

This file collects changes to the principles-and-process component that the owner has agreed but that are not yet merged into a version file. Each entry gives the date, the owner's source file and the new or changed text. At the next merge, the entries are written into a new version file (`C01-principles.v2.md`) and the earlier version stays unchanged; nothing in `C01-principles.v1.md` is edited, deleted or added to.

## Entries

(none yet)

### 2026-11-03 — owner review of version 1 (source: D87)

**Settled.** All eight `agreed-draft` decisions are now `ruled` by the owner's review: A9, B5, B6, B7, C1, C2, C4, C5. Conditions and comments that go with them:
- **B6 (second opinions):** especially for engine questions.
- **C1 (add only, never delete):** "marking" an old item is done only in new files (history tables, as C2 says); old files are never edited (resolves conflict Y3).

**Comments on ruled items (no change of status).**
- **A11 / Narrator and plot:** the Narrator does not push the plot on the characters' behalf and gives them enough context to decide for themselves; its narrative plans stay (C02 A6/A7 unchanged). The prompt wording stays as it is for now and is polished in the prompt-research pass. Owner's draft wording kept for that pass: 「你不负责推进剧情，尽量提供给角色足够的上下文，就像给用户提供一样，让角色自己决定要做什么，该做什么。」 → affects C02.
- **B1:** the owner highlighted "find the rules behind the tools first, then design the tools from them" (C12).
- **B2:** the dossier process may be out of date; the latest requirements and situation win.
- **B4:** the stale-research note (R01/R04) is out of date; keep as history.
- **C6:** the one-off publishing authorisation is out of date; keep as a record.

**New principle (from conflict Y4).** Some research items are answered by building V1 and playing it ("V1 itself is research"). Such items are marked as *V1-as-research*: build the simplest version, play it, judge from the effect. "The Narrator sets the pace" (A7) is one of them and stays a direction, not a rule.

**New principle (from conflict Y5).** "Prompts describe, rarely forbid" means writing fewer limits, not none. Limits that must hold are written as absolute; "must" and "do not" in those places shape the model's play rather than restrict it.

**Why component documents (owner, on conflict Y3).** Decisions change daily; the component documents exist so the owner and everyone working on the project always know the current state. Record decisions as they are made, and fold related decisions into the newest component document.

**Open questions of version 1, outcomes.**
1. *V1 trade-off list and name alignment:* written after the V1 decisions and design are finished, before coding starts; the owner will raise it.
2. *Deferred designs:*
   - image consistency: **V1** (part of the image-generation system) → affects C07 1.6 and C11;
   - music: V1 keeps the option; music comes as an **official plugin** → C10;
   - first entry into a world: it is a story; **V1**, designed later → C02/C10;
   - plugin timed events: **V1**, designed in the plugin round → C05/C10;
   - GM fourth-wall storylines: used first in the **V1 sample world**; the general GM feature is **V1.5** → C10;
   - frontend directive tool: probably not needed (the player can say it, or the Narrator suggests through `user_turn`);
   - map editing by selecting an area: **V1**, replacing C07 4.7's "V2" → C07 (see conflict note below);
   - where characters go after leaving: the Narrator calls the leave tool; V1 reflection does not write "where I go next", it only writes or updates frequented places → C02/C03;
   - the items above are discussed in detail after all component documents are reviewed;
   - all other deferred items (scheduled message from reflection, daily summary and deeper GM search, player goals from choices, breathing room, the Weltari 3 note) are discussed in V2.
3. *Decision-board leftovers:* RJ-05 void (chat reflection and the chat idle timer were cancelled); M-19's tool-name question answered (names that sound like operating a program are to be avoided, owner 2026-10-23, OPEN-18).
4. *Empty owner items:* all three void (D49 item 5, D52 item 3, D52 N4); backdrops and settings follow the newest decisions.
5. *Legacy backlog REG-A-07:* answered by `_index/unclassified-outcomes.md` (later versions).

**Conflicts of version 1, outcomes.**
- Y1: Q-f is superseded (whole) by D79 Z2 / D80 Y1.
- Y2: the architecture overview page is idle; the owner will say explicitly if it should be used again, with clear instructions.
- Y3: resolved as in C1 above.
- Y4: A7 stays a direction (V1-as-research).
- Y5: the owner's must-wordings stay; see the new principle above.
- Y6: W16 stays split (principle here, reflection inputs in C03/C09).

**Conflict raised for the cross-check.** Selecting an area on the map and modifying it is now V1 (owner, D87 Q2). This replaces C07 4.7's "V1 drops only the frontend's select-an-area-and-modify (V2, probably with a map creator)" and the V2 map creator in C01 open question 2. The map design must reflect this.

### 2026-11-06 — Coding harness (source: D89, parts 2, 7)

`ruled` = the owner said it; **[reading]** = a reading of what the owner said.

| Rule | Change | Mark |
|---|---|---|
| A1 | The engine is designed around two harnesses, the Narrator's and the character's. Both are tool loops like a coding agent; each compaction updates the memory and world files. | `ruled` (D89 1, part 7) |
| Outcome 3 of the 2026-11-03 entry | Its reason for voiding RJ-05, "chat reflection was cancelled", no longer holds: chat reflects again. | `ruled` (D89 19) |
| Same | The chat idle timer stays cancelled. | **[reading]** |
| Index row C04 | "RECAP per conversation" falls away. | `ruled` (D89 2) |

## 2026-11-06 — V1-as-research note: whispers between two characters

V1 is designed so that a character can whisper only to the player. The owner's design for whispers between two characters is kept here for after V1, to judge from play: the whisper is sent at once; the Narrator can see it, and the characters do not know that; the player cannot see it; the Narrator may steer the story by it; at most 5 rounds, a setting (the owner calls this a trade-off). Characters lean towards the player anyway, so this should be rare. Source: D89 part 9.
