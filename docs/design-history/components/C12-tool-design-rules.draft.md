# C12 — Tool design rules: draft changes (after version 1)

This file collects changes to the general tool design rules that the owner has agreed but that are not yet merged into a version file. The current baseline is `C12-tool-design-rules.v1.md`; when the changes below are merged, they become `C12-tool-design-rules.v2.md` (version files are never edited, and this draft is then started afresh). Each entry gives the date, the rule in plain self-contained sentences, the owner source file it comes from, and which v1 decision it adds to or replaces. The owner's research on one general rule for conditional tool availability (D85) is expected to land here first.

---

*(No entries yet.)*

### 2026-11-06 — One context per character (owner; full text in D89)

D89 is the base for this component. Where this component or an entry above differs, D89 wins, except the points D89 lists as open.

### 2026-11-06 — Coding harness: what changes in tool rules (source: D89, parts 2, 4, 7, 8)

Adds to the entry above, which stays. H numbers are D89's. `ruled` = the owner said it; **[reading]** = a reading of what the owner said. Tool names wait for the naming round.

| Rule | Change | Mark |
|---|---|---|
| New: tool loop | A character's run works like a coding agent's: it calls tools, receives results and goes on until it stops calling tools. | `ruled` (H1, part 7 headline) |
| Same | This replaces "one reply tool that ends the turn". | **[reading]** (H1) |
| New: two groups of tools | Scene tools: say, attempt, whisper. Chat tools: DM, group. | `ruled` (H5, H15) |
| New: must call | Every run calls at least one of them; "no reply" counts. A `character_turn` must be answered with a scene tool, whose values include "not speaking" and "doing nothing". | `ruled` (H4, H5) |
| Same | A run that ends with none gets one reminder. | **[reading]** (H5) |
| New: whisper tool | A scene tool for a character, to the player or to a present character. A run may call say and whisper together. | `ruled` (H15) |
| Same | It is a separate tool, not a field on say: a forgotten field would be spoken aloud. | **[reading]** (H15) |
| Same | One person only; a chosen person who is not present is refused with the reason, as for the player's `/whisper`. | **[reading]** (C02 K1) |
| Decision 3; K2 | "Fixed for a model session" becomes, for a character, one combined list for chat, scene and reflection, fixed between two compactions of that character and identical in the reflection. Plugin and setting changes wait for its next compaction. | **[reading]** (D89 6, kept repair) |
| K1 | For a character, "keep the tool listed and refuse it" is the answer: wrong place is a refusal, never a removal. | **[reading]** (D89 6) |
| Decision 1: wrong place, not present | Scene tools are refused with the true reason and a reminder to use the chat tools. | `ruled` (H6) |
| Decision 1: wrong place, present | The DM tool is refused and the character is told to talk to those around it; group messages are allowed. This replaces H6's "chat tools work". | `ruled` (part 8) |
| Same | Refusals stay in-world, without the word "scene", though the owner's own example used it. | **[reading]** (part 8) |
| New: no-reply refusal | After the setting's number of "no reply" in a row (default 10), the engine tells the character and refuses further "no reply" calls. | `ruled` (H12) |
| Decision 8 | No text a character sees uses the word "scene": tool descriptions, refusals, prefixes, reflection prompts, field names. | `ruled` (D89 4) |
| New: labels and hints | Every incoming item is labelled with its source. A DM carries an in-world hint naming the reply tool; scene content says which tool is for speech and which for attempts. | `ruled` (D89 3, part 4 E) |
| Cross-reference on chat tools | RECAP's tool and the memory-note tool go. "Send nothing" becomes the "no reply" value. | RECAP `ruled` (D89 2); the rest **[reading]** (D89 7, part 4 D) |

Open:

- **What counts towards the no-reply limit.** Case: A answers "not speaking" nine times in a scene, then "no reply" once in a group. Is that ten? Is the count per conversation or across all, and does a message elsewhere reset it? If "not speaking" counts, a quiet character is forced to speak.
- **No way out for a present character.** Case: at the limit, a notice reaches present A. "No reply" is refused, the DM tool is refused, and decision 1 ends the run after about 3 refusals. Does "no reply" stay allowed for a present character, and through which tool, since DM is refused?
- **A run that ignores the reminder.** Case: A's run ends with no tool, gets the reminder, and ends with none again. Does the engine record "no reply", show its text as flagged, or fail the call?
- **The turn-ending tool.** D89 8 keeps a small one for the hoped reply, ticks, read marks and round end; H1's reading removes the tool that ends a turn. Where do these live? C04 v3 is writing this.
- **A limit on a character's run.** The 50-call limit is the Narrator's. Case: A keeps calling a query tool. Nothing stops it but decision 1, and query results are not refusals.
- **Wrong-place refusals and decision 1.** Case: a chat-only character tries say three times. Does the run end? Waiting on the owner: the hand-over list of 2026-11-06, item 14.

### 2026-11-06 — Whisper tool and refusal wording (source: D89, part 8 continued)

Adds to the entry above, which stays; a row names what it replaces there. `ruled` = the owner said it; **[reading]** = a reading of what the owner said.

| Rule | Change | Mark |
|---|---|---|
| Whisper tool, description | It says that others will not know what was said but will see that a whisper happened. | `ruled` (H16) |
| Whisper tool, who | Whispers between two characters are allowed. | `ruled` (H16) |
| Answering a whisper | No rule forces a whisper back: a character may answer aloud or with a whisper. | `ruled` (H17) |
| Same | Either one counts as the scene tool a `character_turn` needs. | **[reading]** |
| Decision 1: wrong place, present | The DM refusal reads 「你现在和他们在一起，当面说就好」. This settles the wording row above: the owner agreed to drop the word "scene" from the refusal. | `ruled` (part 8 continued) |

### 2026-11-13 — The settled harness: refusals, one tool list, and what every tool declares (sources: D89, parts 9 and 10; SP42, section 5; SP45)

Adds to the entries above, which stay. Where a row below differs from an earlier entry, the row wins. Marks: `agreed-draft` = the owner said or agreed it in D89 (the entries of 2026-11-06 wrote `ruled` for this kind); **[reading]** = the reading on record of the owner's words, which the owner may correct; **[SP42]** = a fix from the specialist review SP42 that needs no owner decision and that no owner answer changes. A **run** is one model's tool loop, from its start until it stops calling tools. **Present** means the character is with the player in the scene. Tool names wait for the naming round.

**Decided here in full**

| Rule it changes | What holds now | A case where it helps | Status, D89 place |
|---|---|---|---|
| Decision 1 (sharpened) | A refusal is one of two kinds. (1) A refusal with a real cause returns the real reason. Where the engine cannot put the reason into words, it shows what caused the refusal, so that the model can plan around it. (2) A limitation, something the design simply does not allow in this situation, gets a reason that makes sense in the world and is not out of character. Every tool declares its refusals with their kind. No refusal is ever without a reason. | Kind 1: Mia calls say after the `set_scene` in which she left was read; the refusal shows her that change. Kind 2: Mia, sitting with the player, calls the DM tool and reads 「你现在和他们在一起，当面说就好」. | `agreed-draft` · part 9 continued 2026-11-13, third answer (point 5) |
| Decision 1; K3; answers the open point "Wrong-place refusals and decision 1" of 2026-11-06 | Three refusals for calling a tool in the wrong place end the run: decision 1 stands for them. A model does not normally receive three such refusals, so something is wrong and the engine stops. The frontend shows it with a retry and offers a rewind. **[SP42]** The engine ends the run of the model that was refused, never the Narrator's round; the player's own declines in a consent window do not count. | Lin, who is at home, calls say three times in a row. The engine ends her run; the player sees a notice with retry. The Narrator's round in the scene is not touched. | `agreed-draft` · part 10, second answer (item 14b); SP42 finding 12 and section 5 |
| Decision 3; K1; the 2026-11-06 rows on them | One full tool list. A model has all its tools from the start to the end of the stretch between two of its compactions, in every situation. A tool is refused where it does not fit; it is never taken out of the list. Which situation holds is judged at the moment of the call. The horizon principle stands: what a tool returns is still limited to what that model may know. The matrix below shows the rule for a character's tools. | Mia has the task tool in chat and with the player alike. In chat it registers a meeting; with the player it is refused and reminds her to use attempt. Her prompt prefix never changes, so her cache holds. | `agreed-draft` · part 10, second answer (item 13) |
| Decision 3 (its reason) | A character has the scene tools in her list from the start, also before she has ever been with the player. They are described as not for DMs, and every delivery of scene content carries the short hint which tool is for speech and which for attempts. | Lin has only ever written DMs. Her list already holds say and attempt; a wrong call is refused in in-world words and she retries with the DM tool. When she first meets the player nothing in her prefix changes. | `agreed-draft` · part 9 (SP45, option 1 plus the hint) |
| New: every tool declares its kind | Every tool, plugin tools included, declares which of the three kinds its output is: pre-generated content, takes effect when read (读到才生效), or a real event. The definition and the test are in `C09-rewind-interruption.draft.md`. A tool of the kind "takes effect when read" stops its model's run at the call and returns its result only when the player has read up to it. | A plugin adds a tool that moves the player's money. Its author must declare it "takes effect when read"; then an interruption before the player reads the call leaves the money untouched. | `agreed-draft` · part 9 continued 2026-11-12, second answer; 2026-11-13, fourth answer |
| Decision 9 | Decision 9's cause pointers are the mechanism behind all of this. `cause_id` and `as_of` let the engine find everything that was built on voided content, so that content and state are void together with the tool call they belong to. **[SP42]** `as_of` is recorded per step (one model call inside a run), and delivery records name their recipients. Cause pointers are built before this mechanism. | A whisper to the player is cut at an interruption. The delivery record names the player and the sender as its recipients, so the rebuild removes it from exactly those contexts. | Mechanism: **[reading]** (the owner built on it without objecting) · part 9 continued 2026-11-13, third and fourth answer; SP42 finding 14, W5 |
| Decision 2; C09-39 | The clause on consent windows pending at a rewind target is dropped: a call the player never read up to was never made, and one the player had read is asked again. A decline by click is a result of the call, not an interruption. | The player clicks decline on a move window while Mia's line waits behind it. The line stays. | **[SP42]** finding 13; the decision log of 2026-11-04 |

**A character's tools by situation**

This shows the one-list rule on the tools D89 names. C03 v4 holds the full statement for characters and wins on detail.

| Tool | She is present with the player | She is not present (chat) |
|---|---|---|
| say, attempt | Works, and is sent at once. Waits only while an unread `set_scene` that removes her lies ahead; refused with that cause if she has left. | Refused: the real reason, with a reminder to use the chat tools. |
| whisper (V1: to the player only) | Works. Everyone present sees that a whisper happened, not what was said. | Refused like the other scene tools. **[reading]** |
| DM | Refused: a limitation, in in-world words: 「你现在和他们在一起，当面说就好」. | Works. |
| group message | Waits: the result returns when the player has read the last item delivered to her. Void if the player interrupts first. | Works. |
| task tool | Refused, with a reminder to use attempt with the details. | Works; the player gets a consent window. |
| time tools that read or calculate | Works. | Works. |
| place query | Works, read-only. | Works, read-only. |

**One sentence here, written in full elsewhere**

| Rule here | What holds now | In full | Status, D89 place |
|---|---|---|---|
| The 2026-11-06 rows "must call" | "Every run calls at least one tool" is replaced. A requirement comes only from what arrived: a `character_turn` is answered with a scene tool, a DM with the DM tool, a group message with the group tool; a notice requires nothing. What is required and left unanswered gets one reminder, then the engine records a "no reply". This answers the open point "A run that ignores the reminder". | C03 v4; C04 v4 | `agreed-draft` · H20, H21; the recorded "no reply" is a **[reading]** |
| The 2026-11-06 row "no-reply refusal"; answers the open points "What counts towards the no-reply limit" and "No way out for a present character" | The count is kept for each place separately: the scene, each DM, each group. At the limit only the literal "no reply" values are refused; a real say, attempt, whisper or message always passes. The number can be changed and turned off. | C03 v4; C04 v4 | `agreed-draft` · part 9, item 1; the way out is **[SP42]** (section 1, row 1) |
| Answers the open point "A limit on a character's run" | A character's run may make 50 tool calls, the same number as the Narrator's limit. | C03 v4 | `agreed-draft` · part 9, item 5 |
| The 2026-11-06 rows on the whisper tool | In V1 a character whispers only to the player; whispers between two characters are out of V1. | C03 v4 | `agreed-draft` · part 9 |
| Cross-reference row on time tools (C06) | Characters may call time tools that read or calculate; tools that move time stay with the Narrator. | C03 v4; `C06-time.draft.md` | `agreed-draft` · part 9 continued 2026-11-13, fourth answer |
| Decision 3, on plugin tools; decision 7 | When a plugin is installed the engine suggests compacting now. A plugin tool that calls an outside service declares itself "takes effect when read". | `C10-gm-mcp-plugins-world.draft.md` | `agreed-draft` · part 10 (14a); part 9 continued 2026-11-13, fourth answer |
| Cross-reference row on the leave tool (C02, C03) | A character has no leave tool in V1; leaving is an attempt, and the Narrator's `set_scene` is the permission. | `C02-narrator.draft.md`; C03 v4 | `agreed-draft` · part 9 continued 2026-11-12, second answer |
| R2 (query tools share one shape) | The Narrator's search over conversations stays, by keyword; the reader agent is V2. | `C02-narrator.draft.md` | `agreed-draft` · part 10 (items 5, 22) |

**Open**

| Question | Case | Recommendation |
|---|---|---|
| Does decision 1's count of "about 3" become exactly three for every declared refusal, or only for wrong-place refusals? | The Narrator calls a place tool with a name that does not exist four times. | One number for all declared refusals, three, as a setting; the owner's "three runs" was said about wrong-place refusals only. |
| Do the three wrong-place refusals have to be in a row? | Lin calls say, is refused, sends a DM, and calls say again later in the same run. | In a row within one run, as decision 1 says ("consecutive"). A correct call in between shows the model has understood. |
| The turn-ending tool of the entry of 2026-11-06 is still open here. | Where the hoped reply, ticks and read marks live. | Take it from C04 v4. |
