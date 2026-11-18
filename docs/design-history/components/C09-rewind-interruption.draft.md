# C09 — Rewind and interruption (draft for the next version)

This file collects changes to the rewind and interruption component that the owner has agreed but that are not yet merged into a version file. The current baseline is `C09-rewind-interruption.v1.md`; that file is never edited. Each agreed change is added here with its date and its owner source (the decision id of the owner's own words), and at the next merge all entries are folded into a new version file (`C09-rewind-interruption.v2.md`), after which this draft starts empty again.

## Agreed changes not yet merged

(none yet)

### 2026-11-05 — Ready redefined

Terms: Ready is the moment a compaction's tools and reflections are all done; the change of context is the switch. See `C08-compaction.draft.md`. The rewind point stays at Started, offered once Ready.

### 2026-11-06 — One context per character (owner; full text in D89)

D89 is the base for this component. Where this component or an entry above differs, D89 wins, except the points D89 lists as open.

### 2026-11-06 — Coding harness: what changes for rewind and interruption (source: D89, parts 2, 5, 7, 8)

Adds to the entry above, which stays. H numbers are D89's. `ruled` = the owner said it; **[reading]** = a reading of what the owner said. SP42 is studying conflicts here; nothing below settles them.

| Rule | Change | Mark |
|---|---|---|
| C09-08, C09-38 | At an interruption, a character's context goes back to what the player accepted and is inside its horizon. Everything built on voided content is dropped, its own tool calls included. | `ruled` (H8) |
| C09-38 | Notices that are valid or already fired are sent again, as in a normal call. | `ruled` (H8) |
| Same | A notice whose cause was voided is not sent again (C02 C3 (4)). | **[reading]** |
| New: delivery records | The engine records a delivery event per character per call and rebuilds a character's context from these, not from commit order. | **[reading]** (D89 9, kept repair) |
| New: no-reply count | No stored counter: the number is computed on the spot from the record. | `ruled` (H12) |
| Same | Voided "no reply" calls do not count. | **[reading]** |
| C09-15, C09-16, C09-29 | The clauses on RECAP and catch-up RECAPs fall away. | `ruled` (D89 2) |
| C09-12 | Stands. A `set_scene` not yet read has no effect, a character it removes is still present, and after 「等等！」 the Narrator decides. | `ruled` (H13) |
| C09-35, C09-36 | A character's say, attempt and whisper are provisional like other output, also in a run started by a notice. | **[reading]** |
| D89 part 4 B and C | Not used for a present character: the player's messages queue until the leave, and a present character's DM is refused, so no DM sits among provisional content. | `ruled` (part 5, part 8) |
| C09-17 | A quit compaction is a Narrator compaction, so it is a rewind point. A chat character's reflection is not. | **[reading]** |

Open (for SP42):

- **A present character's group message.** It cannot be taken back and reaches other characters' contexts, so "void is always at the end" is at risk. Case: A reads unread sentences 4 to 6 and posts in a group; the player interrupts at sentence 3. D89 part 8 lists this as open with a pick.
- **Notices at a rewind.** H8 speaks of interruption; C09-38 covers rewinds too, while C02 C3 (3) says a rewind is not a re-send. Case: a reminder fired before the target and A's run was cut by the rewind. Sent again or not?
- **Speech shown ahead of the reading point.** Case: the player is at sentence 3 and A's say, built on sentences 4 to 6, reaches the screen. If it is read first it counts as accepted while built on content later voided. `frontend-notes.md` FE-N-12 gives a reading.

### 2026-11-13 — The settled harness: three kinds of output, unread content, tool calls and content (sources: D89, part 9 continued 2026-11-12 and 2026-11-13, part 10; SP42, sections 5 and 6; the decision log of 2026-11-04)

Adds to the entries above, which stay. Where a row below differs from an earlier entry, the row wins. Marks: `agreed-draft` = the owner said or agreed it (the entry of 2026-11-06 wrote `ruled` for this kind); **[reading]** = a reading of the owner's words, which the owner may correct; **[SP42]** = a fix from the specialist review SP42 that needs no owner decision and that no owner answer changes.

Words used here. **Read:** the player has revealed the content on screen; the frontend reports it sentence by sentence (C09-34). **Unread content:** anything generated that the player has not read yet. **Run:** one model's tool loop, from its start until it stops calling tools. **Reading order:** the one recorded order in which the player meets everything in the scene.

**The three kinds (new; they sort what C09-12, C09-35 and C09-36 already rule)**

One test decides the kind of a tool call: if the player interrupts right after this call, can the engine undo it just by cutting away the unread content?

| Kind | The test | What holds | Members |
|---|---|---|---|
| Pre-generated content | Yes: cutting is enough. | It runs ahead of the player and has not happened until it is read. An interruption removes it and everything that was generated from it. | `narrate`; a character's say and attempt; a character's whisper to the player; `user_turn` options the player has not seen |
| Takes effect when read (读到才生效) | No: its effect leaves the scene, or changes the scene's frame (who is present, the place, the time). | The call keeps its place in the text. That model's run stops at the call. The result returns, and the effect happens, only when the player has read up to that place (and approved, where a consent window applies). If the player interrupts first, the call was never made. | `set_scene` in every form, a character's leaving included; every tool that moves time (C06 A5); a present character's group message, which waits until the player has read the last item delivered to her; the Narrator's registration of a task in a scene. **[reading]** A plugin tool that calls an outside service (`C10-gm-mcp-plugins-world.draft.md`) |
| Real events | Not a call that can be undone: it happened. | Never removed. After an interruption it is sent again with the rebuilt prompt. | Notices; the player's own messages |

Status: `agreed-draft` (the owner: "i think your definition is ok"), D89 part 9 continued 2026-11-12, second answer; the sentence "that model's run stops at the call, and the result returns only when the player has read up to it" is the correction of 2026-11-13, fourth answer, and agrees with C06 A5. Every tool declares its kind: `C12-tool-design-rules.draft.md`.

**Decided here in full**

| Rule it changes | What holds now | A case where it helps | Status, D89 place |
|---|---|---|---|
| C09-08, C09-36, C09-38; the 2026-11-06 rows on them | One rule for unread content. Characters may generate ahead of the player. Content the player has not seen has not happened yet. At an interruption all unread content is removed, whatever was generated from it is removed with it, and the prompt is sent again with every instruction that was given. Notices are real: they stay and are sent again. **[SP42]** A character's own output is never sent again after it was voided. | The player is at sentence 3. Mia has received sentences 4 to 6 and said a line. The player interrupts. Sentences 4 to 6 and Mia's line are gone from every context; the calendar notice that started Mia's run reaches her again. | `agreed-draft` · part 9 continued 2026-11-12, first answer; H8 |
| C09-36; new | Say and attempt change no state outside the text, so they are always sent at once. A character's tool call waits for the player only when its outcome depends on something unread. There are two such cases: her group message while she is present, and a scene tool she calls while an unread `set_scene` that removes her lies ahead. | Mia speaks five lines while the player is still reading: none of them waits. Her group post does. | `agreed-draft` · part 9 continued 2026-11-13, third answer (option b); in full in C03 v4 and C04 v4 |
| C09-08; C12 rule 9 | The relationship between tool calls and content: content and state never stand alone. Each piece belongs to exactly one tool call's entry in the record and is valid only while that call is valid. The one limit is what has left the engine, which no cut can take back (`C10-gm-mcp-plugins-world.draft.md`). The mechanism already exists as a rule: C09-08 finds what depends on voided content through the pointers of C12 rule 9 (`cause_id`, `as_of`). The cause pointers are built before this mechanism. | A plugin's HP tool writes a new value in the same step as a `narrate` the player never reads. The value belongs to that call's entry; when the entry is void, the value is void, with no separate undo. | **[reading]** (the owner built on this sentence without objecting) · part 9 continued 2026-11-13, third and fourth answer |
| C09-05, C09-17 | When a character's reflection keeps failing, the frontend offers retry or rewind. That rewind is an ordinary target (C09-05: a story time plus a ledger position) that lies before the reflection was triggered. It is not a second kind of rewind unit. The owner's suggestion for the point: the player's last round before the trigger. | Mia left at 21:00 and her leave reflection fails again and again. The offered target is the player's last input before the `set_scene` that let her go. In the new world she is still at the table. | The offer and "before the trigger": `agreed-draft` · part 10, first and second answer (item 10). "An ordinary target" is a **[reading]** |
| C09-07, C09-43; C06 A1, B5 (wording only) | The case is called an **unplanned exit** (or accidental exit): the program stopped without a proper exit. The documents no longer say "crash" or "power cut" for it, so that the case is described on the software side. The rules do not change. | "After an unplanned exit, recovery writes an abort for a run left open." | `agreed-draft` · part 10, second answer |
| C09-42; C05 C13 | The mail of an institution is written when the Scheduler asks, not when it is registered. For a rewind: a target after the registration and before the due time keeps the Scheduler item; when the new world's clock reaches the due time, the functional character writes the mail anew from her context then, and it may differ from the old world's. A target before the registration has no item; she may register one again. | Application at 14:00, answer due at 18:00. The player rewinds to 15:00 and insults the clerk. At 18:00 the answer is written with that in mind. | "Written when the Scheduler asks": `agreed-draft` · part 10, fifth answer (item 23). The rewind consequence is a **[reading]**; the owner chose this knowing the other case |

**Fixes that no later owner answer changes**

| Rule it changes | What holds now | A case where it helps | Source |
|---|---|---|---|
| C09-08, C09-38; answers the open point "A present character's group message"; replaces "void is always at the end" | A cut starts at the first void entry of a context and runs to the end of that context. Entries after it that are still valid are delivered again as new input. A context therefore changes only by appending or by a cut from its end. | Mia's context holds: sentence 6, her line L, sentences 7 and 8. The player has read up to 7, and L was placed after 8. L is void but 7 is not. The engine cuts L, 7 and 8, then delivers 7 again. | **[SP42]** finding 2; invariant 3 |
| C09-24, C09-38 | After a rewind a context holds what was delivered at or before the target and also accepted at or before the target, cut by the rule above. "Exactly what it saw then" becomes "what it saw then, less what was unread at the target". | Target 14:50. Mia received a sentence at 14:49 that the player read at 14:51. It is not in her new-world context. | **[SP42]** finding 17 |
| C09 "Unit"; C09-07 | A character's run is a unit with its own start and its own close or abort. `as_of` is recorded per step (one model call inside a run), not per run. An unplanned exit writes an abort; a notice inside the aborted step is queued. | A notice-started run is open at the rewind target: it is closed there like any unit. | **[SP42]** finding 14 |
| C09-34, C09-35; FE-N-12; answers the open point "Speech shown ahead of the reading point" | Reading reports follow the recorded reading order. A character's line takes its place at the Narrator's next tool boundary, so it never shows ahead of sentences it was built on. An item with nothing to read (a "not speaking", for example) is accepted when the reading position passes its place. | Mia answers "not speaking". The player sees nothing, yet the answer counts as accepted once the player reads past its place, so a later rewind keeps it. | **[SP42]** findings 1 and 10 |
| C09-37 | The cut of a `narrate` call applies to a character's say and whisper too. A step with any unread part leaves the history; its read part returns as plain labelled text. | Mia calls say and whisper in one step; the say was read, the whisper was not. Her next context has the say as labelled text and no whisper. | **[SP42]** finding W6 |
| C09-15; the 2026-11-06 row on C09-15 | A present character's group message counts at its release, when the waiting result returns. A sent message rests only on what the player had read, so C09-08 never reaches it. | The post went out at 15:00 after the player read on. A rewind to 15:01 keeps it; a rewind to 14:59 has none, and none of the replies. | **[SP42]** finding 4, timeline 9; with the waiting result of part 9 continued 2026-11-12 |
| C09-38; C02 C3 (3); answers the open point "Notices at a rewind" | A notice that fired at or before the target and whose delivery was cut is queued in the new world and delivered once after the first input. It is the same fire with its old stamp, not a second fire. | The reminder fired at 15:00; target 15:00:30. In the new world Mia gets it after the player's first input. | **[SP42]** finding 6, timeline 2 |
| C09-09, C09-11, C09-13 | The clock of the new world equals the picked time, also inside a time jump. A tool call the player had read up to is asked again with the player's permission; one the player never read up to was never made. Going by map reopens in the same way. | Sleep 20:00 to 08:00, pick 02:00: the world lands at 02:00 and the sleep call is shown again for the player to allow or refuse. | `agreed-draft` · owner, the decision log of 2026-11-04; brought in on SP42's advice |
| C09-32, C09-33 | A rewind needs an exit, and an exit waits for running work, so no call is running at a rewind and nothing has to be cancelled. Finished results whose inputs lie before the target are still reused. | The player wants to rewind during a background compaction: the exit waits for it first. | `agreed-draft` · owner, the decision log of 2026-11-04; SP42 section 5 |
| C09-39; C12 decision 2 | The clause on consent windows pending at a rewind target is dropped: unread means never made, read means asked again. A decline by click is a result of the call, not a cut. | Mia's line waits behind a consent window and the player clicks decline. The line is not voided by the click. | **[SP42]** finding 13; the decision log of 2026-11-04 |
| C09-30 | "A character's next call waits for its reflection" holds only for bringing back a character who has left, and at her forced line. During a background compaction she answers on her latest context. | Mia is called in the scene while the background compaction's reflection of her is still being written: she answers. | `agreed-draft` · D89 point 22; SP42 section 5 |

**Open**

| Question | Case | Recommendation |
|---|---|---|
| C09-17 and the quit choice: is every "compact and leave" a rewind point, also when nothing new happened since the last compaction? | The player opens the world, reads nothing new and leaves with "compact and leave". | No new point when nothing new was read since the last compaction (SP42 finding 22). The engine's recommendation should then be "leave directly" anyway. |
| The offered rewind and a quit reflection: "before the reflection was triggered" is clear for a leave. For a reflection at "compact and leave" the trigger is the exit itself. | Mia's reflection fails at the player's exit at 23:00. | Offer the player's last round before the exit, as for a leave. Retry stays the first choice. |
