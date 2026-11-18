# C02 — Narrator: draft of changes (after version 1)

This file collects changes to the Narrator component that the owner has agreed but that are not yet merged into a version file. Each entry gives the date, the owner's source file and the new or changed text. At the next merge, the entries are written into a new version file (`C02-narrator.v2.md`) and the earlier version stays unchanged; nothing in `C02-narrator.v1.md` is edited, deleted or added to.

## Entries

(none yet)

### 2026-11-05 — owner's review of C02 (source: D88)

Decisions of 2026-11-04 and 2026-11-05 that touch C02 are in the decision log and in the owner's margin notes; they are merged at the next version. Points still open with the owner are listed separately once the cross-check (SP34) is back.

**Settled drafts.** H2, L2, M2, N1, O1, O2, P1, P2, P3, P4, P5, Q1, Q2. Conditions:
- H2: the frontend reads the live portraits, so a character who leaves disappears at once. Note for tool design: tools such as `user_turn` depend on each other, so their conditions and results should be designed as one module.
- O1: a character's place updates when it leaves or reflects. When a task is about to start, the Narrator need not make the character leave; it may switch straight away, by its own pacing, and may suggest the tool.
- O2: the reminder is a soft hint, not a requirement; the wording says so.
- P1: the Narrator says what it needs and the map tool returns the matching picture. Details in tool design and map design.
- P2: the prompt states the effect of time on a place objectively, for example "注意时间对地方的影响".
- P3: the tool call gives the real reason.

**Entries changed.**
- A4: prompts stay simple, so they are easy to replace and for plugins to change.
- A5 and X2: seeds stay (the note on b215 replaces the earlier note on b40). W439 means the Narrator may not change a character's words after they are said. A seed is written from the character's point of view, in the same person as the character's prompt ("我" or "你", decided with the prompts), so it reads as context rather than a command.
- B1: a scene is the one thread running inside the player's horizon. There is no other scene.
- B5: the wording is "现在时间：20:40", never "提示：现在是 20:40": calling it a hint makes the Narrator overuse the time.
- G6: `character_turn` does not work for every character. A disabled character is reported as disabled, with how to enable it. A character not in the scene cannot be called, including one at the place who has not entered the scene; each case gets its own message.

**Open questions of version 1, outcomes.**
1. `startscene`: void.
2. Theme image and special scene image: two tools. In V1 the special scene image is only pushed: the frontend shows it and the player can close it. An interruption voids it. It does not affect the Narrator; the scene and background go on underneath (frontend note FE-N-02).
3. Narrative plan tool: settled in the decision log of 2026-11-05. Name waits for the naming round.
4. Passer-by speech tool name: naming round.
5. Characters in a scene speak through one tool; a field must state "not speaking" explicitly (field discussed later). Flow: the Narrator calls the character, the character outputs a tool call, the frontend shows it and it goes to the Narrator. The instruction to answer a character's attempt with `narrate` sits early in the Narrator's prompt, not in every attempt. To be studied in V1.
6. Reminding the Narrator that the scene changed: V1 is the research; probably not needed.
7. REG-S-15: kept. The player cannot say "let A be here"; that is out of character. Early in its prompt, the Narrator is told to point this out through `narrate` and steer the player to private chat.
8. Which place lets the Narrator bring a character in: the same venue, see X4.

**Research items, outcomes.** b205 as recommended. b206, b208, b212: prompt wording round. b207: as written above, wording later. b209: naming round. b210: stays a research item. b211: the place tools return all venues and the Narrator looks up a venue itself; a successful move into a new place returns the sublocation names and says which tool gives more. Pictures work the same way.

**Conflicts of version 1, outcomes.**
- X2: see A5 above.
- X4: bringing a character into the scene always means the same venue, chance encounters included. The notice gives the exact position; the Narrator decides whether they meet.
- X6: the disable review tool is offered only in the clean context after a compaction.
- X7: passer-by speech is the fourth item in D1's list.
- X1, X5: pending the cross-check.

**Notes for later rounds.** A2: a lab test comparing a story written by the Narrator with one that comes from several characters, merged for the owner to read; to discuss later.

### 2026-11-05 — after the cross-check (source: SP34, sections 2 and 3)

Changes to other components are listed in SP34 section 3 and are applied when each component is reviewed. Rows marked "after Q1" or "after Q2" wait for the owner.

- G2 and I2: the Narrator's character creation becomes a player-consent tool (P0, Auto may accept), replacing G2's "needs no consent". Promotion uses the same tool; a refusal keeps the passer-by. After the player clicks "?" on a chance encounter no second window appears.
- G2: at the press the Narrator gets a soft hint: the player asked for this, it is not a scene event, carry on; `user_turn` may offer a time skip, which is the player's own skip and needs no second window. The arrival notice adds "bring in at once if the scene allows". 角色正在赶来 needs no new field (C05 B1, B10).
- G2: while a meeting window names the character's current position, the presence refresh does not move that character. 卡片 in the owner's note means this 确认窗口. If the position told to a character has changed at the meeting call, the result says so.
- G10: a `set_scene` result says when a place is a first visit, so the Narrator describes what is nearby from the player's view. C08 E8's must-call tool covers registration; "no change" is not valid for a first visit. Results take effect at the first Narrator call on the new context; a blocking compaction takes effect at once. The frontend gives a notice.
- J1: limited to characters. The Narrator does not lead the player to ask a passer-by's name.
- I1: one grey portrait in V1.
- C3: the note on b56 is covered by C09-37 and W262 (4). No `narrate` yet: that step's thinking is dropped. Thinking is stored as the provider gave it, copied with the world and sent back after a rewind where the model accepts it.
- L10 (b111): settled by the 2026-11-04 decision on the travel option.
- X1: the owner allows `/system` typed by the player, recognised anywhere in the message. The test becomes: `/system` from any other source never counts. The engine frame stays an implementation guard.
- X5: the index row is wrong; W390 was not replaced by D-A04-02 (6). C3 keeps its full text, with (3) items due at or before the pick count as fired, later ones fire when due, voided output is generated again; (4) the example becomes a voided name registration; (5) reads "after a rewind". History row: "W390 | D-A04-03 (3), via W385 | part".

### 2026-11-05 — owner's answers after the cross-check (replaces C1 and C2 where they differ)

- **Notices.** Notices are of two kinds: those that wake the Narrator at once and those that do not. Every notice wakes it, except repeats of the arrival notice: the arrival wakes it once, and later reminders ride on its next tool result. The owner's C1 note of 11-03 is replaced. In V1 a waking notice softly tells the Narrator that it may hold and keep waiting; it need not call `narrate` or `user_turn`, and it may also render a line or two or go on. If the player interrupts mid-call, the horizon decides, what follows is dropped, and that run's thinking is dropped (C1, C09-37).
- **Round end.** E4's reminder and D1's repair call apply only to rounds started by the player (sent input, or a chosen `user_turn` option) in which the Narrator produced no `narrate`. A notice round gets neither: free text stays in the trail, and a round ending without `user_turn` keeps the options on screen.
- **`user_turn` options.** They disappear only when the player sends input or clicks one. A new `user_turn` replaces the old options. No rule requires `user_turn` within a number of rounds.
- **Arrival and a map move.** If a character arrives and the player leaves by map, the Narrator receives both normally and need not bring the character in; the arrival is only a notice. The task ends by the existing rules (C05 C6, C8).
- **Disabled character.** Refusal: 「Mia 已禁用（故事中死亡）；玩家可以让 Game Master 启用」. The Narrator's prompt says what the Game Master is for and that it is not in the scene. Enabling is a GM change under C10 A1, with player consent: disabling becomes a reversible status, latest record wins; skipped tasks stay skipped; DMs sent meanwhile arrive with their own times; the Narrator gets an objective notice. This replaces "V1 cannot revive" in C03-29, C05 C14, C10 C7, and answers C10 open questions 6 and 10 and the revive half of 13.
- **`/system`.** A message containing `/system` is out of character as a whole; a V1 trade-off. Nothing in it reaches the characters as story.
- **Names.** The special-scene NPC and the functional character are one thing, merged. The baker is a passer-by.

### 2026-11-05 — Ready redefined

Replaces the G10 line above on when results take effect. See `C08-compaction.draft.md`: results take effect at Ready, the Narrator's context changes at the switch, a disable waits for the re-check.

### 2026-11-06 — Coding harness: what changes for the Narrator (source: D89, parts 2, 5, 7, 8)

H numbers are D89's. `ruled` = the owner said it; **[reading]** = a reading of what the owner said. Earlier entries stay; a row names the one it replaces.

| Rule | Change | Mark |
|---|---|---|
| D1 (2), (3); C1 | A character's speech and attempts reach the Narrator as notices after its latest tool call, `narrate` included. If its run has ended, the notice wakes it. Speech still goes straight to the frontend. | `ruled` (H2) |
| "Round end", 2026-11-05 entry | A round woken by a character's notice is a notice round: no reminder, no repair call. | **[reading]** |
| New: runs side by side | A notice to a character starts a run if none is running, present or not. Narrator and characters generate at the same time; the Narrator may go on until its round ends or the player interrupts. | `ruled` (H3) |
| New: prompt on pacing | The Narrator's prompt tells it to mind the pacing and let the player speak. | `ruled` (H3) |
| New: prompt on attitude | The prompt says to call a character before describing how it behaves. | **[reading]** (D89 15) |
| New: chat stays out of sight | The Narrator does not see DMs and groups and gets no arrival note; it adapts to what comes back. The meeting's reason stays. | `ruled` (D89 15) |
| G5 first half; G9 | A `character_turn` reaching a running character enters after its latest tool result and must be answered with a scene tool. The character may also act on its own, and its run goes on until it stops calling tools. "Presence first" and G6's refusals stand. | `ruled` (H1 **[reading]**, H4) |
| Open question 5, 2026-11-05 entry | "One tool" is replaced. The scene tools are say, attempt and whisper; say has the value "not speaking", attempt "doing nothing". | `ruled` (H4, H5, H15) |
| G5 second half | Replaced: Scheduler items for a present character are no longer held; they go to the character, who may answer "no reply". Check-ins are open, see below. | `ruled` (H10) |
| G1 | "Unavailable" now means only that the player's messages wait (K2). | **[reading]** |
| K2 | Stands: a player's DM or group message to a present character queues until its leave, after its leave reflection, with one tick. | `ruled` (part 5, H7) |
| New: a present character writing out | Its DM tool is refused; group messages are allowed. | `ruled` (part 8) |
| K1 | "Characters cannot whisper to the player first" is replaced: a character may whisper first, to the player or to a present character. It may call say and whisper in the same run. | `ruled` (H15) |
| K1, the horizon | A character's whisper enters the Narrator's context; the engine filters it so that only the chosen person receives it. | `ruled` (H15) |
| K1, the rest | One person only, prose is ordinary speech, and the player's `/whisper` path all stand. The rule that the Narrator never narrates a whisper's content covers characters' whispers too. | **[reading]** |
| E2; "`user_turn` options", 2026-11-05 entry | Narrowed: options the player has not seen are not shown if new content comes in; new content replaces them. Options already seen keep the 2026-11-05 rule. | `ruled` (H9) |
| M2; G10 line of 2026-11-05 | Stands, with one addition: until the player has read a `set_scene`, a character it removes is still present. The player can say 「等等！」 and the Narrator decides what follows. | `ruled` (H13) |
| G8 | Receiving the horizon at a call holds for scene calls. | `ruled` (D89 13, part 5) |
| G8 | "No per-call situation block" is replaced: each call ends with a short in-world line saying where you are and who hears you. | **[reading]** (D89 5, kept repair) |
| G8 hint and all text a character sees | The word "scene" never appears. | `ruled` (D89 4) |

Compaction and quitting: see `C08-compaction.draft.md`. Interruption: see `C09-rewind-interruption.draft.md`.

Open:

- **What `character_turn` returns (for SP42).** G6 says the result holds the content; H2 says speech comes as a notice. Case: the Narrator calls A, then `narrate`. Does `narrate` wait for A's answer, or can it describe the room before A has spoken?
- **What a notice-started run receives (for SP42).** D89 13 gives a present character its horizon "when called". Case: a meeting reminder starts A's run after the Narrator wrote six sentences and the player has read three. Does the run receive none, three or six?
- **Runs feeding each other.** Case: A's say wakes the Narrator, it calls B, B's say wakes it again. Each is a new round, so the 50-call limit never applies; only the prompt on pacing stops it, and generating keeps the idle pause away (C06 B1). The player may have stepped away while this costs money.
- **A notice during a `set_scene` wait (for SP42).** M2 stops the Narrator, so it has no new tool result. Case: A, removed by a `set_scene` not yet read, says a line. When does the Narrator get it, and where is it on screen?
- **A whisper to a character.** Case: A whispers to B. Is that a notice that starts B's run, and can the two whisper back and forth with no limit? Does a whisper to the player wake a Narrator whose run has ended?
- **Check-ins and group messages of present characters.** Listed as open in D89 part 8.

### 2026-11-06 — Whispers are seen, and may be answered aloud (source: D89, part 8 continued)

Adds to the entry above, which stays; a row names what it replaces there. `ruled` = the owner said it; **[reading]** = a reading of what the owner said.

| Rule | Change | Mark |
|---|---|---|
| K1 | Everyone present sees that a whisper happened, not what was said. This holds for the player's `/whisper`, a character's whisper and a whisper between two characters. | `ruled` (H16) |
| K1 | The engine adds a plain line to the horizon of everyone present, with no Narrator call. | **[reading]** (H16) |
| K1, last sentence | The Narrator may still describe the whispering (never its content), but others now know of it whether or not it does. | **[reading]** |
| K1 | "A character's reply to a whisper is also a whisper" goes: a character may answer aloud or with a whisper, as it chooses. | `ruled` (H17) |
| H11 | Whispers between two present characters are allowed. | `ruled` (H16) |
| H11 | "No direct messages between characters" then covers chat only. | **[reading]** |
| "A present character writing out", entry above | The refusal of the DM tool reads 「你现在和他们在一起，当面说就好」. | `ruled` (part 8 continued) |

Open:

- **The plain line and runs (for SP42).** Case: A whispers to B while C stands by. Does the line start C's run as a notice, or wait for C's next call? And if the whisper is unread and voided at an interruption, is the line void with it, even in a context that already received it?

### 2026-11-13 — The settled harness: what changes for the Narrator (sources: D89, parts 9 and 10; SP42, section 5)

Adds to the entries above, which stay. Where a row below differs from an earlier entry, the row wins. Marks: `agreed-draft` = the owner said or agreed it in D89 (the entries of 2026-11-06 wrote `ruled` for this kind); **[reading]** = a reading of the owner's words, which the owner may correct; **[SP42]** = a fix from the specialist review SP42 that needs no owner decision and that no owner answer changes. A **run** is one model's tool loop, from its start until it stops calling tools.

**Decided here in full**

| Rule it changes | What holds now | A case where it helps | Status, D89 place |
|---|---|---|---|
| H2 (a character's own leave); the 2026-11-06 row on G5 and G9 | A character has no leave tool in V1. She shows that she wants to go through attempt, like anything else she tries. The Narrator's `set_scene` is the permission: to let her go, the Narrator narrates the exit and calls `set_scene` without her name. The Narrator may also steer her through the seed of `character_turn` (A5), which stays a suggestion. | 20:40. Mia calls attempt: she picks up her bag and walks to the door. The Narrator narrates her leaving and calls `set_scene` naming the player's character and Ren. | `agreed-draft` · part 9 continued 2026-11-12, second answer |
| G4, H1, L3 | `set_scene` names every character who is present, on every call. A character the call does not name leaves. | Mia and Ren are present. The Narrator moves to the harbour and names the player's character and Mia. Ren stays behind, and the list shows that the Narrator meant it. | `agreed-draft` · part 9 continued 2026-11-12, first answer |
| M2; the 2026-11-06 row on M2 | A leave takes effect when the player reads it (读到才生效), like every `set_scene`: the Narrator's generation stops at the call and the result returns when the player has read up to it. Until then the character is still present. If the player interrupts first, with 「等等！」 or any other input, the call was never made; the Narrator goes on and sends the characters new messages, using the player's reason if one was given. | The player reads "Mia stands up" and types 「等等，先别走」. The unread `set_scene` is void and Mia is still at the table. The Narrator's next `character_turn` gives Mia what the player said. | `agreed-draft` · H13; part 9 continued 2026-11-12, first and second answer |
| N1 | `/system` is also the player's way to correct a wrong tool call. With Auto mode off, the player can write a `/system` line telling the Narrator what a call got wrong. N1 itself stands. | The Narrator's `set_scene` left out Ren, so Ren would leave. The player types `/system Ren 还在这里`; the Narrator calls `set_scene` again with all three names. | `agreed-draft` · part 9 continued 2026-11-12, first answer. "Manual mode" = Auto mode off is a **[reading]** |
| G5, G6; answers the open point "What `character_turn` returns" of 2026-11-06 | `character_turn` waits for the character's answer. It returns when she has answered with a scene tool (say, attempt, or a whisper to the player); the result holds her id, her name and what she said or tried. What she does later in the same run reaches the Narrator as a notice after its latest tool result. If her run ends without an answer, the engine reminds her once; if she still gives none, it records a "no reply" and the result says truthfully that she did not answer. | The Narrator calls Mia and wants to describe the room next. It receives Mia's line first and describes the room knowing what she said. | `agreed-draft` · part 9 continued 2026-11-07, item 6; H21. The moment of return and the content of the result are **[SP42]** (section 1, row 2) |
| G8's hint; the text of `character_turn` | The text that hands a character her turn asks her to take part (owner's wording: 参与场景). It does not say that the player's character is already there (not: 用户角色已经在场景里面了). **[reading]** In text the character reads, this is said in in-world words, without the word "scene". | Mia is brought in while Ren argues with the baker. Asked to take part, she may answer Ren; she is not pushed to turn to the player's character. | `agreed-draft` · part 9 continued 2026-11-07, item 6 |
| E1, E2, C2; the "Notices" and "Round end" entries of 2026-11-05 | `user_turn` gets a value that means "nothing new". After a notice that needs no narration, the Narrator may end its run with it. It ends the run, keeps the options that are on screen, clears no earlier `user_turn` result and marks nothing as read. The skill text must say exactly this: the call brings nothing new and does not clear what an earlier `user_turn` gave. Ending a run with no tool at all stays allowed; the value exists because small models handle an explicit call better than an empty ending. The field's name is set in C02's next version. | 21:10. The player is weighing three options. A calendar notice wakes the Narrator; nothing in the room changes. It calls `user_turn` with "nothing new" and the three options stay as they are. | `agreed-draft` · part 10, second, third and fourth answer |
| New; restates C04-C2 for the Narrator's skill text | The Narrator keeps its search over conversations and searches by keyword, as a coding agent searches a code base; it does not read conversations in bulk. Four lines in its skill text: (1) search only when a factual error could otherwise result; (2) a character who remembers something differently from the record is inside her horizon and is not corrected; (3) what is found in a private conversation is never narrated to people who were not in it; (4) when a character states something you do not recall, you may look it up first, and characters may lie. The reader agent (a small model that reads long conversations and returns extracts) is V2. | In the café Mia says the player promised her a trip to the coast. The Narrator does not recall it, searches "海边", finds the promise in their DM and goes on, without telling Ren where it was said. | `agreed-draft` · part 10, second and third answer (items 5 and 22) |
| O1 | O1 stands: in a scene only the Narrator registers a task, and only when it is one hundred per cent certain that the character and the player both agreed. Added: (1) the Narrator writes the reason field in objective words, because the reason is read later as a reminder; (2) the registration takes effect when read: it is valid only once the player has read up to the call, and an interruption before that leaves no task. **[reading]** O1's consent window stays; the owner said the reading rule applies "also". **[reading]** For a character who is not in the scene the Narrator registers nothing, because she has not agreed. | Mia and the player agree on Saturday 15:00 at the harbour. The Narrator registers it with the reason 「Mia 和 {玩家角色名} 约好周六一起逛港口集市」. The player interrupts two sentences before the call: no task exists. | `agreed-draft` · part 9, item 10; part 10, second answer (item 29) |
| E3; answers the open point "Runs feeding each other" of 2026-11-06 | The Narrator's 50 tool calls (a setting) count from the player's last input, across every notice round in between. The player's interaction sets the count back to zero; a Scheduler notice does not. **[SP42]** At the limit E3's refusal applies, and after it nothing wakes the Narrator until the player acts. | The player steps away. Mia's line wakes the Narrator, it calls Ren, Ren's line wakes it again. After 50 calls the chain stops and waits for the player. | `agreed-draft` · part 9, item 4; part 10, second answer (6a) |
| A1, A2; the "prompt on pacing" row of 2026-11-06 | Two prompt lines are added. The Narrator is told (1) to render the world and not to keep calling, and (2) to encourage the player's character to take part. Owner's words: 「旁白会被指示渲染，不用继续调用玩家，且应该鼓励用户的角色参与」. | After a notice the Narrator describes the rain starting and stops there, instead of calling each character once more. | `agreed-draft` · part 9, item 4 |
| N1, last part | The stop button stops the Narrator's calls. Characters are still called unless the stop is forced. A second button per character (frontend to-do, FE-N-27) stops only that character's generation: her thinking is dropped, the tool calls she already made stay valid, and later notices still reach her. | The Narrator runs on too long and the player presses stop. Mia's line, already sent, stays on screen. | `agreed-draft` · part 9 continued 2026-11-07 |

**One sentence here, written in full elsewhere**

| Rule here | What holds now | In full | Status, D89 place |
|---|---|---|---|
| M2 (2) | "Nothing after the call is generated before the player has read it" holds for the Narrator only. Characters may still generate; a character whom an unread `set_scene` removes waits with her scene tool calls, and is refused with the cause if she has left. | C03 v4 | `agreed-draft` · part 9 continued 2026-11-13, third and fourth answer |
| D1, M2, O1 | Everything the Narrator's tools produce is one of three kinds: pre-generated content (`narrate`, `user_turn` options not yet seen), takes effect when read (`set_scene`, tools that move time, the task registration), or a real event (notices, the player's own messages). | `C09-rewind-interruption.draft.md`, `C12-tool-design-rules.draft.md` | `agreed-draft` · part 9 continued 2026-11-12 and 2026-11-13 |
| G5, second half; the 2026-11-06 row on it | Check-ins stay held while a character is present and are judged again at her leave; calendar notices and other notices reach her. | `C05-tasks-scheduler.draft.md` | `agreed-draft` · H19 |
| K1; the 2026-11-06 rows on whispers | In V1 a character whispers only to the player. The rows on whispers between two characters are out of V1. A whisper is still seen by everyone present. | C03 v4 | `agreed-draft` · part 9 |
| G8; answers the open point "What a notice-started run receives" | A run started by a notice receives everything inside the character's horizon that she has not yet received, read by the player or not: six sentences in the owner's example. | C03 v4 | `agreed-draft` · part 6 example; SP42 section 1, row 3 |
| "Chat stays out of sight", 2026-11-06 | A present character's group message goes out when the player has read the last item delivered to her. The Narrator still does not see it. | C04 v4 | `agreed-draft` · H18; part 9 continued 2026-11-12, second answer |
| E4 | Three refusals for calling a tool in the wrong place end a character's run. They never end the Narrator's round. | `C12-tool-design-rules.draft.md` | `agreed-draft` · part 10 (item 14b); "never the round" is **[SP42]** |
| Q1 | A forced compaction stops the Narrator's response, compacts, and waits for the player's "continue". | `C08-compaction.draft.md` | `agreed-draft` · part 10, first answer |
| O1, O2 | A task from a character's own scene reaches her at her leave. The Narrator knows that functional characters can send mail; it neither writes nor registers that mail. | `C05-tasks-scheduler.draft.md` | `agreed-draft` · part 9, item 10; part 10 (items 24, 25) |
| I1 to I4; the "Disabled character" and "Names" entries of 2026-11-05 | A minor character may say 「你常来吗？」 as usual, and what she knows is updated at compaction. A functional character shows her name when first met. With the disable setting off, one line in the skill text says that a character who has died is not brought into a scene again. | C03 v4; `C08-compaction.draft.md` | `agreed-draft` · part 10, third answer (items 18, 19, 20) |
| C2 | A round woken by a notice does not restart the idle timer. | `C06-time.draft.md` | `agreed-draft` · part 9, question B |

**Fixes from SP42 that no owner answer changes**

| Rule it changes | What holds now | A case where it helps | Source |
|---|---|---|---|
| C1 | A `user_turn` result stays valid through an interruption only when everything before it was read. Otherwise it is void like all unread content. | The options were generated but the player interrupts three sentences earlier: the options never show. | **[SP42]** finding 21; agrees with H9 |
| C3 | C3 covers engine notices only. A character's say or attempt is not an engine notice: unread, it is void and never sent again; read, it stays. C3 (3) becomes: a notice that fired at or before the rewind point and whose delivery was cut is queued in the new world and delivered once after the first input; items due after the point fire when due. | Mia's line wakes the Narrator and the player interrupts before reading it. The line does not reach the Narrator again as a fact. | **[SP42]** findings 5 and 6; agrees with the rule for unread content (part 9 continued 2026-11-12) |
| D1; FE-N-12 | Everything in the scene has one recorded place in the reading order. A character's output is written at once and takes its place at the Narrator's next tool boundary, or at once if the Narrator's run has ended. D1's list gains a character's whisper to the player and the plain line that says a whisper happened. | The Narrator streams sentences 7 and 8 while Mia's line arrives. The line is placed after sentence 8, not inside the paragraph. | **[SP42]** finding 1, W10 |
| K1 | A whisper and its plain line are one item in the reading order: reading the line accepts the whisper. The player's `/whisper` is input, so the engine writes the plain line when it receives the command. | The player interrupts before the plain line: the whisper is void with it. | **[SP42]** W1, W8 |

**Open**

| Question | Case | Recommendation |
|---|---|---|
| H2 makes the engine refuse `user_turn` while a leave request is unhandled. With no leave tool the engine cannot tell a leave from any other attempt. Does the check go? | Mia's attempt says she heads for the door; the Narrator ends the round with `user_turn` and never answers it. | Drop the engine check. Keep the owner's prompt line (a character who asks to leave and is not held back must be let go with `set_scene`) and H2's rule that only an in-world physical reason may block her. |
| What is a "forced" stop? The owner says characters are still called unless the stop is forced; no control is named. | The player presses stop while the Narrator has just called Mia. | Decide it in the frontend design. Until then: the main button stops the Narrator only, and the per-character button (FE-N-27) is the way to stop a character. |
