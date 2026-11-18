# C03 — Characters (version 4)

Written 2026-11-13. This is today's design of characters: each character has one continuous context and one full set of tools, and runs as a tool loop, like a coding agent. The base is D89 up to its part 10. Inside D89 a later part wins: part 8 over part 7, part 9 over part 8, each "Part 9 continued" block over the ones before it, part 10 over everything, and inside part 10 "The owner's fifth answer" over "What is settled". Where the owner has not said otherwise, two specialist reviews are used: SP42 (its sections 5 and 6) and SP45 (option 1 plus the hint, chosen by the owner). The owner's reader notes in D90 stand as in version 3. This version starts from `C03-characters.v3.md` and replaces it for the reader; v3, v2 and v1 stay unchanged. The tables "What changed from v1" and "What changed from v2" are in v3, and v1 keeps the table of superseded rulings. Paths are relative to `docs/design-history/`.

Marks. "D89 12" means point 12 of D89 part 2. "D89 A" means item A of D89 part 4. "D89 H5" means item H5 of D89 parts 7 to 9 (H20 and H21 are in part 9). "D89 part 9, item 6" means the owner's numbered answer of 2026-11-06 in part 9; "D89 part 9, second answer" (third, fourth) means the block of that name under "Part 9 continued", and "D89 part 9 (2026-11-07)" the block of that date. "D89 part 10, item 13" means the owner's answer in part 10 to item 13 of the list of 2026-11-06 (the hand-over list of 2026-11-06, section 3); "D89 part 10, settled" means the list "What is settled" there. "D90 b35" means the owner's note on block b35 of v1. "SP42 finding 2" and "SP42 W1" mean rows of SP42's tables of findings and of whispers. **[reading]** marks a point that is a reading of what the owner said, not the owner's own decision; the owner may correct it. Status tags: `ruled` = a ruling of the walkthrough; `agreed-draft` = agreed by the owner later.

How this document is laid out. Each section opens with a table that has one row per rule and says what the rule decides. A rule that needs more has its own block below that table: a table of its parts, a numbered list of steps, or a case. Section 2 holds one matrix of every tool in every situation. A paragraph that starts with "Case." is a concrete example of the rule above it. Every rule id of v3 still exists; the next table says where each one is.

## Purpose

Characters are the people of the world who think for themselves: each has her own model calls, one continuous context, one full tool list, a memory file, a presence profile and her own goals. This component defines how that context works, how a run of a character works, which tool works in which situation, what happens to her side when the player has not yet read what she has read, how a character remembers (reflection, EVENTs), what she can look up, where she plausibly appears, how the player gets to know her (names, "known", contacts), how NPCs relate to full characters, and what disabling a character means.

## Where each rule is

| Rule | Subject | Section | In this version |
|---|---|---|---|
| C03-01 | Memory is add-only; reflection consolidates | 5 Memory | Kept |
| C03-02, C03-03, C03-04 | Memory notes; chat without reflection; chat restart | None | Removed in version 2; the ids are not reused (see the tables in v3) |
| C03-05 | No freezing; goals never locked; personality lock | 5 Memory | Kept |
| C03-06 | No diary in V1 | 5 Memory | Kept |
| C03-07 | When a character reflects; how she leaves | 6 Lines and reflection | Changed |
| C03-08 | What a reflection covers: the EVENT | 6 Lines and reflection | Changed |
| C03-09 | How a reflection writes | 6 Lines and reflection | Changed |
| C03-10 | The character states her view first | 6 Lines and reflection | Kept |
| C03-11 | "Reflected" messages | 6 Lines and reflection | Kept |
| C03-12 | What waits for a running reflection | 6 Lines and reflection | Changed |
| C03-13 | Reflections during a background compaction | 6 Lines and reflection | Changed |
| C03-14 | EVENT memory access and the reach of queries | 8 What a character can know | Kept |
| C03-15 | Places known from her own horizon | 8 What a character can know | Kept |
| C03-16 | Naming places; the place query | 8 What a character can know | Changed |
| C03-17 | Where she is, and travel time | 8 What a character can know | Kept |
| C03-18 | Nothing out of character in her context | 8 What a character can know | Changed |
| C03-19, C03-20, C03-21 | Presence profile | 9 Presence profile | Kept |
| C03-22 | Known and unknown characters; ids | 10 Names, "known" and contacts | Changed |
| C03-23 | The engine registers a name by itself | 10 Names, "known" and contacts | Changed |
| C03-24 | Registering by hand; auto-reveal; introductions | 10 Names, "known" and contacts | Kept |
| C03-25 | What "known" unlocks; new contacts | 10 Names, "known" and contacts | Kept |
| C03-26 | Functional characters | 10 Names, "known" and contacts | Changed |
| C03-27 | NPC short memory | 11 NPCs and promotion | Changed |
| C03-28 | Promotion | 11 NPCs and promotion | Kept |
| C03-29 | Disabling; a dead character | 12 Disabling | Changed |
| C03-30 | One harness, one context, one full tool list | 1 The harness and the run | Changed |
| C03-31 | Every item states its source | 3 What reaches a character | Changed |
| C03-32 | What a run of a present character delivers | 3 What reaches a character | Changed |
| C03-33 | One full tool list | 2 Tools | Changed |
| C03-34 | Which tool works where (the matrix) | 2 Tools | Changed |
| C03-35 | The delivery log and rebuilding | 3 What reaches a character | Changed |
| C03-36 | The Narrator does not see DMs and groups | 3 What reaches a character | Changed |
| C03-37 | Two pairs of lines, one process | 6 Lines and reflection | Changed |
| C03-38 | What a character has after a reflection | 6 Lines and reflection | Changed |
| C03-39 | Quitting | 7 Quitting | Changed |
| C03-40 | Interruption | 4 Unread content and interruption | Changed |
| C03-41 | A run is a tool loop | 1 The harness and the run | Changed |
| C03-42 | What starts a run and what reaches a running model | 1 The harness and the run | Changed |
| C03-43 | Messages to a present character wait until her leave | 3 What reaches a character | Changed |
| C03-44 | The no-reply count | 1 The harness and the run | Changed |
| C03-45 | Notices to a present character | 3 What reaches a character | Changed |
| C03-46 | Whispers | 2 Tools | Changed |
| C03-47 | A present character's group message | 2 Tools | Changed; stated in full in C04 |
| C03-48 | What must be answered | 1 The harness and the run | New |
| C03-49 | Unread content; a tool call that waits for the player; case A | 4 Unread content and interruption | New |
| C03-50 | Refusals of two kinds; three wrong-place refusals end the run | 2 Tools | New |
| C03-51 | Time tools | 8 What a character can know | New |
| C03-52 | Reflections that must finish, and the unavailable character | 6 Lines and reflection | New |
| C03-53 | Looking up her own past | 8 What a character can know | New |

## What changed from v3

| Rule | What happened | Source |
|---|---|---|
| Whole document | Laid out anew: a table of rules at the top of each section, a tool matrix, numbered steps, cases. Section order and every rule id are kept; the section "One context" of v3 is split into sections 1 to 4 | SP50 |
| Terms | Added: present, reading position, reading order, the three kinds, must-finish reflection, unplanned exit, functional place, check-in. Changed: scene tools (a whisper goes to the player only), notice (it requires no answer), x (it counts her own tool calls), NPC (her memory is in the place's document) | D89 parts 9 and 10 |
| C03-30 | Changed: one full tool list; the owner's design goal is stated | D89 part 9, third answer; D89 part 10, second answer |
| C03-31 | Changed: every scene call carries the hint on which tool is for speech and which for actions | SP45; D89 part 9 |
| C03-41 | Changed: "every run calls at least one scene tool or chat tool" is gone (now C03-48); a run has a limit of 50 tool calls; a stop button per character | D89 H20; D89 part 9, item 5; D89 part 9 (2026-11-07) |
| C03-42 | Changed: the Narrator's call waits for her answer; messages enter one after another; notices of one time jump arrive together | D89 part 9 (2026-11-07), item 6; D89 part 10, item 4; SP42 finding 16 |
| C03-48 | New: what must be answered follows from what arrived; the reminder; a notice requires nothing | D89 H20, H21 |
| C03-44 | Changed: one count per place; it can be turned off; notices and check-ins do not count; what still passes at the limit | D89 part 9, items 1 and 11; SP42 section 1 row 1 |
| C03-33 | Changed: the list is full from her first call, scene tools included; the engine suggests compacting when a plugin is installed | SP45; D89 part 9; D89 part 10, items 14a and 13 |
| C03-34 | Changed: written as a matrix; the task tool, the time tools and the tools she does not have are added; a whisper goes to the player only; she has no leave tool | D89 part 9; D89 part 9, second answer; D89 part 10, second answer |
| C03-50 | New: refusals of two kinds; three wrong-place refusals end the run (v3's recommendation not to count them was declined) | D89 part 9, third answer; D89 part 10, item 14b |
| C03-46 | Changed: in V1 a character whispers only to the player; the whisper and its plain line are one item | D89 part 9; SP42 W1, W2, W7 |
| C03-47 | Changed: her group message goes out when the player has read the last item delivered to her, and the tool's result waits until then (v3: when what the player has read "equals" her horizon). Stated in full in C04 | D89 part 9, item 8; D89 part 9, second answer |
| C03-32 | Changed: any run of a present character delivers what is due, a run started by a notice included (v3: scene calls only); the order is the reading order | Hand-over list of 2026-11-07, section 5; SP42 section 1 row 3, finding 1 |
| C03-45 | Changed: a run started by a notice receives everything inside her horizon that she has not yet received; a notice requires no answer; a task from her own scene reaches her at her leave | Hand-over list of 2026-11-07, section 5; D89 H20; D89 part 9, item 10 |
| C03-43 | Changed: waiting messages are handed over one after another (v3: together); the sentence "void content is always at the end" is gone | D89 part 10, item 4; SP42 finding 2 |
| C03-35 | Changed: delivery records name recipients and are kept per model call; a rewind keeps what was delivered and read | SP42 W5, findings 14 and 17 |
| C03-36 | Changed: the Narrator's search stays, by keyword (v3 open question 13) | D89 part 10, items 5 and 22 |
| C03-49 | New: the rule for unread content; which tool calls wait for the player; case A | D89 part 9 (2026-11-12), second, third and fourth answers |
| C03-40 | Changed: stated as the general rule for unread content; the cut starts at the first void entry and runs to the end, and what is still valid after it is delivered again; "void is always at the end" and its test are gone | D89 part 9 (2026-11-12); SP42 findings 2, 5, 6 |
| C03-37 | Changed: raised lines stay raised until a reflection is written; the line never exceeds the model's window; the line counts what the player has read | D89 part 10, items 12 and 16; D89 part 9, third answer |
| C03-07 | Changed: a character has no leave request of her own; she leaves through attempt and the Narrator's `set_scene` | D89 part 9, second answer |
| C03-08 | Changed: a reflection first receives what is due; its input holds no unread content and no open tool call | SP42 finding 15, invariant 18 |
| C03-09 | Changed: what a failure does depends on the kind of reflection (C03-52) | D89 part 10, items 10 and 11 |
| C03-12 | Changed: a notice during a leave reflection now waits (v3: it did not) | D89 part 10, second answer |
| C03-13 | Changed: a run between Ready and the switch uses the old context (C04 Q15 closed); a character switches between runs | D89 part 10, Q15; SP42 finding 11 |
| C03-38 | Changed: x counts her own tool calls; open tasks go in full into every new context; a very high x gets a warning | D89 part 10, items 6 and 13 |
| C03-52 | New: a leave reflection, a quit reflection and a reflection at the forced line must finish; until then she cannot be called and notices wait; "unplanned exit" | D89 part 10, items 10 and 11, second answer |
| C03-39 | Changed: two choices at every exit; the cache check is only at quitting; results still waiting are not worked out at exit. Stated in full in the C11 and C08 drafts | D89 part 9, item 12, second, third and fourth answers |
| C03-16 | Changed: the place query has three forms; she asks for a missing place with attempt | D89 part 10, item 15; D89 part 9 |
| C03-51 | New: time tools that read or calculate are hers; tools that move time are the Narrator's | D89 part 9, fourth answer |
| C03-53 | New: she looks up only her past | D89 part 10, item 21a |
| C03-18 | Changed: adds the confirmed rule that her context names people as they are in the world, and the wording "take part" | D89 part 10, item 21b; D89 part 9 (2026-11-07), item 6 |
| C03-22 | Changed: the answer to the Narrator's call is that call's result (v3 open question 19); a functional character is known when first met | D89 part 9 (2026-11-07), item 6; D89 part 10, item 19 |
| C03-23 | Changed: the plain line of a whisper never registers a name | SP42 W7 |
| C03-26 | Changed: her name shows when she is first met; she writes her institution's mail when the Scheduler asks; no check-ins | D89 part 10, items 19, 24, 26; fifth answer |
| C03-27 | Changed: an NPC's short memory is in the place's document and is updated at compaction | D89 part 10, item 18 |
| C03-29 | Changed: adds what disabling does elsewhere, and the dead character with the setting off | D89 part 10, items 17, 20, 28 |
| C03-01, 05, 06, 10, 11, 14, 15, 17, 19, 20, 21, 24, 25, 28 | Kept | — |
| Open questions of v3 | 1 to 5, 7, 8 and 12 to 20 are closed, and so are the five shared with C04 (Q15 to Q19); 21 to 25 are new | D89 parts 9 and 10 |

## Terms used in this document

| Term | Meaning |
|---|---|
| Character | A full character: her own model calls, context, tool list, memory file, presence profile and goals. |
| NPC (passer-by) | A person with no name who exists because a third person was needed. The Narrator voices her; she has no model call and in V1 one grey portrait, and the Narrator does not encourage asking her name. The word "NPC" is used in code and documents, never shown to the player. D89 part 10 also calls these people minor characters. |
| Functional character | A character with a name and her own model calls who works at a functional place (for example the clerk of an estate agency) and handles the player's business there. Her institution (the agency) is a separate thing whose mail she writes (C03-26). |
| Functional place | A place that changes the gameplay, such as an estate agency. A bakery where the player buys bread does not. The Narrator decides, and may promote a place (C07). |
| Harness | One model-driven role with its own prompt and tools (C10). The engine is designed around two: the Narrator's and the character's. |
| Run, call | A run is one tool loop of a character: she calls tools, receives results and goes on until she stops calling tools. A call is one request to the model inside a run. That the Narrator "calls" a character means `character_turn`; a scene call is one `character_turn`. |
| Present | The Narrator has brought the character into the scene, and no `set_scene` that removes her has taken effect yet. |
| Scene tools, chat tools | Scene tools: say, attempt and whisper (in V1 a whisper goes to the player only). Chat tools: the DM tool and the group tool. |
| Notice | A short item the engine hands to a model outside any conversation: for a character a Scheduler item (a calendar notice, a meeting reminder, a check-in), a consent-window outcome or a meeting notice; for the Narrator also a character's speech and attempts. A notice is a real event and requires no answer. |
| Check-in | A Scheduler item that asks a character, from time to time, whether she wants to write to the player first (C04 section G). |
| Read, unread (accepted, provisional) | Read content is what the player has read; older texts say accepted. Unread content is generated but not yet read; older texts say provisional (C09). |
| Reading order, reading position | The reading order is the one recorded order in which the player meets everything in the scene: sentences, a character's lines, whispers. The reading position is how far along it the player has read. |
| The three kinds | Pre-generated content: runs ahead of the player and has not happened until read. Takes effect when read (读到才生效): a call whose effect happens only when the player has read up to it. Real event: never removed, sent again after an interruption. Stated in full in the C09 and C12 drafts. |
| Context, fixed part, history | A character's context is everything sent to her model. The fixed part starts it: tool list, prompts, memory file, EVENT summaries. History is everything after that. |
| Memory file | A character's main long-term memory document. |
| World files | **[reading]** The public documents a compaction updates: each place the player passed, the "what everybody knows" document and the player's appearance (C08-E8). |
| Reflection | The character's compaction: she reads her own context, rewrites her memory and presence profile, writes an EVENT, and her context is then shortened. |
| Must-finish reflection | A reflection the world cannot go on without: a leave reflection, a quit reflection, and a reflection at the forced line (C03-52). |
| EVENT, EVENT index | An EVENT is what one reflection writes about the stretch it covers for one character, in a scene or in chat. The Narrator's own summary is the "scene summary", not an EVENT. The EVENT index is the brief summary of an EVENT, also written by the reflection. |
| Warning line, forced line | At the warning line a background reflection starts; at the forced line the character's call waits for it. |
| Started, Ready, switch | Started: a background compaction begins. Ready: it is formally finished, all its tools called and all its reflections written; results take effect. Switch: the moment the context actually changes (C08). |
| x | The number of her own most recent tool calls that are kept, with everything between them, after a reflection or compaction (C03-38). |
| Horizon (视界) | What a given character could see or know; a character never receives anything outside it. |
| Presence profile | A character's own record of where she lives, works and usually goes; the engine's presence refresh (part of the Scheduler) places characters from it. |
| Known, unknown | The engine-level relation between a character and the player: whether the player has learned her real name in a scene. |
| Consent window | A frontend window that asks the player to agree to something. |
| Unplanned exit | The program stops without the player quitting through the quit choice, whatever the reason. The case is described on the software side, not by what happened to the device. |

## Current decisions

### 1. The harness and the run

| Rule | What it decides | Status | Source |
| :---: | :---: | :---: | :---: |
| C03-30 | Each character has one harness, one continuous context and one full tool list. The Narrator and every character are tool loops, like a coding agent, and each compaction updates the memory and world files. | `agreed-draft` | D89 1, 2, 16; D89 part 7; D89 part 9, third answer; D89 part 10, second answer |
| C03-41 | A character's run is a tool loop: she calls tools, receives results and goes on until she stops calling tools. She has one run at a time, and a run has at most 50 tool calls. | `agreed-draft` | D89 H1; D89 part 9, item 5 |
| C03-42 | A notice, a message to a character who is not present, or the Narrator's call starts a run when none is running. Whatever arrives during a run enters after her latest tool result. | `agreed-draft` | D89 H2, H3, H4; D89 part 9 (2026-11-07); D89 part 10, item 4 |
| C03-48 | Only what arrived can require an answer: the Narrator's call needs a scene tool, a DM the DM tool, a group message the group tool, and a notice needs nothing. Whatever is required gets an answer, if only "no reply". | `agreed-draft` | D89 H20, H21 |
| C03-44 | "No reply" is counted separately for each place. At the setting's number, default 10, the engine tells her and refuses further "no reply" there. | `agreed-draft` | D89 H12; D89 part 9, items 1 and 11 |

#### C03-30 — One harness, one context, one full tool list

| Part | What holds |
|---|---|
| The architecture in one line | A coding harness. The Narrator and every character are tool loops; each compaction updates the memory and world files. The Narrator's harness and the character harness are the two things the engine is designed around. |
| One context | DMs, groups, the place she is in and everything else she receives go into her one context. There is no RECAP, no chat restart, no scene-entry package and no rolling chat summary; entering a scene is a message like any other. |
| One full tool list | She has every tool from her first call. A tool that does not fit her situation is refused, never removed (C03-33, C03-34). The horizon principle stands. |
| The Scheduler | It can call her harness too, so that she writes (check-ins, and a functional character's mail). |
| The design goal, in the owner's words | A minimalistic architecture that at the same time gets the most out of the model's intelligence; characters plan and decide for real. The one harness was chosen for this reason. |
| No tool with a real effect of its own | By the three kinds, the character harness has no tool that takes real effect by itself: what she does in a scene is an attempt, and the Narrator resolves it. **[reading]** Her group message while present is the one tool whose effect leaves the place, and it waits for the player (C03-47). |

#### C03-41 — A run is a tool loop

A run, step by step:

1. The engine starts the run because something arrived (C03-42).
2. The engine delivers what is due to her (C03-32), then the item that started the run, each with its label (C03-31).
3. She calls a tool. The engine returns the result, a refusal (C03-50), or holds the result until the player has read on (C03-49).
4. Anything that arrives meanwhile enters after her latest tool result (C03-42). She goes on calling tools.
5. She stops calling tools, and the run ends. If something that required an answer is still unanswered, the engine reminds her first (C03-48).

| Part | What holds |
|---|---|
| No tool ends a run | **[reading]** The tool loop replaces the single reply tool of C04 v2 that ended the turn; the owner did not object when this was explained (D89 part 10, fifth answer). |
| One run at a time | One context can run only one model call at a time (C04-E1). |
| The limit | A character's run has the same limit as the Narrator: 50 tool calls. The Narrator's 50 count from the player's last input (C02). What happens when a character reaches 50 is open question 22. |
| A reflection | **[reading]** A reflection is a run with its own must-call tools (C03-09); C03-48 does not apply to it. |
| The stop buttons | The scene's stop button stops the Narrator's calls; characters are still called unless the stop is forced. A stop button for one character stops only her generation: her thinking is dropped, the tool calls she already made stay valid, and later notices still reach her. Stated in full in C04 section D and `architecture/frontend-notes.md` FE-N-27. |

Case. You DM Noa 「市场几点开门？」. Her run starts: she calls the place query, receives the result, calls the DM tool with her answer and stops calling tools. The run has ended with three steps and one answer.

#### C03-42 — What starts a run and what reaches a running model

| What arrives | No run is running | A run is running |
|---|---|---|
| A notice (a calendar notice, a reminder, a meeting notice, a consent-window outcome) | It starts a run, whether she is present or not. It waits only while a must-finish reflection of hers is unwritten (C03-52). | It enters after her latest tool result. |
| A DM or group message, and she is not present | It starts a run. | It enters after her latest tool result. Messages reach her one after another: the next one waits and enters after her tool call or after she has finished, as Scheduler items do (stated in full in C04 section E). |
| A DM or group message, and she is present | It waits until her leave (C03-43). | It waits until her leave (C03-43). |
| The Narrator's call (`character_turn`) | It starts a run. | It enters after her latest tool result. |
| A check-in | It starts a run if she is not present; while she is present it stays held (C03-45). | It enters after her latest tool result if she is not present. |

| Part | What holds |
|---|---|
| The Narrator waits for her answer | A `character_turn` returns only when she has answered it with a scene tool; the result holds her id, her name and the content (C03-22). What she does on her own, and anything she adds later in the same run, reaches the Narrator as a notice. Stated in full in the C02 draft. |
| Her output on the Narrator's side | Her speech and attempts reach the Narrator as notices after its most recent tool call, `narrate` included; if the Narrator's run has ended, the notice wakes it. A whisper to the player reaches the Narrator the same way (SP42 W3). |
| Side by side | The Narrator and a character generate at the same time. The Narrator may go on until its round ends or the player interrupts; its prompt tells it to mind the pacing, to render the world instead of calling on and on, and to encourage the player's character to take part (C02 draft). |
| Notices that fall due together | Notices fired by one time jump reach her together, in the order they fired, after the jump's result: one run (SP42 finding 16). |
| An item that comes too late for a run | **[reading]** If the run has made its last step when an item arrives, the item starts a new run. |

Case. Noa is in a place query when your second DM arrives: it enters after that result, and she answers both in the same run. In the café, Mia's 15:00 reminder starts a run and she says she has to go soon; the Narrator, in the middle of its round, gets this after its latest `narrate` and works it in.

#### C03-48 — What must be answered

| What arrived | What it requires | Which tool answers it |
|---|---|---|
| The Narrator's call (`character_turn`) | An answer. | A scene tool. Say with the value "not speaking" and attempt with the value "doing nothing" are answers. **[reading]** A whisper is an answer too. |
| A DM | An answer. | The DM tool, with a message or with "no reply". |
| A group message | An answer. | The group tool, with a message or with "no reply". |
| A notice | Nothing. She knows it and need not call any tool, in a scene or elsewhere. | **[reading]** A run started by a notice may end with no tool call at all. |
| A check-in | **[reading]** Nothing: it is a notice, an opportunity and not a duty. | The DM tool, if she wants to write. |

When a run leaves something required unanswered:

1. The run ends, and one item that required an answer has none.
2. The engine reminds her and names what is unanswered.
3. She calls that tool, with a real answer or with "no reply". A "no reply" given after the reminder counts towards the no-reply count (C03-44).
4. **[reading]** If she ignores the reminder, the engine records a "no reply" for her and counts it. A waiting `character_turn` then returns to the Narrator saying truthfully that she did not answer, so that the Narrator does not wait for ever (SP42 finding 12).

This replaces v3's "every run calls at least one scene tool or chat tool". Ticks, read marks and the end of a group round rest on these answers; that side is stated in full in C04 sections B, E and F.

Case. Mia sits with you in the café. Her 15:00 reminder arrives: she reads it and her run ends with no tool call, which is allowed. A minute later the Narrator calls her: this she must answer with a scene tool, and "not speaking" is an answer. At home, Noa's run receives your DM and a group message; she answers the DM and stops. The engine reminds her of the group message, and she calls the group tool with "no reply".

#### C03-44 — The no-reply count

| Part | What holds |
|---|---|
| One count per place | The count is kept separately for the scene, for each DM and for each group. |
| What counts in the scene | An answer to the Narrator's call in which every scene tool call carried a no-reply value ("not speaking", "doing nothing"). |
| What counts in a DM or a group | A "no reply" on that conversation's chat tool, the ones given after a reminder included (C03-48). The chat side is stated in full in C04 section F. |
| What does not count | Notices and **[reading]** check-ins: they require nothing (C03-48). Calls that were voided do not count either. |
| The number | A setting, default **10**. It can be changed and it can be turned off. |
| At the number | The engine tells her that she has not answered ten times in a row there. **[reading]** It also refuses further "no reply" in that place; this stays from D89 part 7, while the owner's later answer mentions only the telling. |
| What still passes at the limit | Only the literal no-reply values are refused. A real line, a real attempt (for a sleeping or hiding character, an attempt such as keeping still), a whisper or a group message always passes (SP42 section 1 row 1, invariant 13). |
| Back to zero | A real answer in that place sets its count back to zero (SP42 section 1 row 1). |
| Where the number lives | It is computed on the spot from the record and never stored, so a rewind gives the right value. The setting itself is not rewound. |

Case. Noa has answered your DMs with "no reply" ten times in a row. The engine tells her so, and her next "no reply" in that DM is refused: she has to write something. Her silence in the weekend group is counted by itself and stands at two. A rewind to just after her seventh "no reply" gives seven.

### 2. Tools

| Rule | What it decides | Status | Source |
|---|---|---|---|
| C03-33 | One full tool list serves chat, the scene and reflection. It holds every tool from her first call and is fixed between two compactions of that character. | `agreed-draft` | D89 6; SP45; D89 part 9; D89 part 10, second answer and item 14a |
| C03-34 | Which tool works depends on her situation at the moment of the call. The matrix below gives every tool in every situation. | `agreed-draft` | D89 8, 11; D89 D; D89 parts 8, 9 and 10 |
| C03-50 | A refusal with a real cause gives the real reason; a refusal that is a limitation gives a reason that makes sense in the world. Three wrong-place refusals end the run. | `agreed-draft` | D89 part 9, third answer; D89 part 10, item 14b |
| C03-46 | In V1 a character whispers only to the player. Everyone present sees that a whisper happened, not what was said. | `agreed-draft` (stated for the Narrator's side in the C02 draft) | D89 H15 as narrowed in part 9; H16; H17 |
| C03-47 | A present character's group message goes out only when the player has read the last item delivered to her; until then the tool's result waits, and an interruption before that makes the call void. | `agreed-draft` (stated in full in C04-B15) | D89 H18; D89 part 9, item 8; D89 part 9, second answer |

#### C03-33 — One full tool list

| Part | What holds |
|---|---|
| One list | One combined list serves chat, the scene and reflection. It is fixed for the stretch between two compactions of that character and identical in the reflection, so that the reflection reads the cache. |
| Full from the start | The scene tools are in the list from her first call, before she has ever been in a scene. Their descriptions say what each is for, so that she does not use them for messages. Every scene call carries the hint on which tool is for speech and which for actions (C03-31). |
| Refused, never removed | A tool that does not fit her situation stays in the list and is refused when called (C03-34, C03-50). |
| Changes to the list | Plugin and setting changes wait for that character's next compaction. When a plugin is installed, the engine suggests compacting now; it can also notice during play that the tool lists differ and suggest it (stated in full in the C10 draft). **[reading]** A setting that only changes the engine's checks or a tool's results applies at once (C12 decision 3). |

Why the list never changes between compactions: a changed list loses the whole cache and, on some providers, fails every kept thinking block, and one of the supported routes has no way to add a tool later (SP45).

Case. You install a plugin with a new chat tool while Noa is at 10K of history. The engine suggests compacting now. If you agree, she has the tool after that compaction; if you do not, she gets it at her next compaction.

#### C03-34 — Which tool works where

Her situation is judged at the moment of the tool call (SP42 finding 19). The column "present, a change that removes her is unread" is case A (C03-49).

| Tool | She is not present | She is present | She is present, and a `set_scene` that removes her is ahead of the player's reading position |
|---|---|---|---|
| Say (speak aloud; value "not speaking") | Refused: the real reason, that she is not with them and they cannot hear her, with a reminder to send a message instead. | Works at once. The line is pre-generated content: it has not happened until the player reads it. | Waits: until the player has read up to that `set_scene`. If she has left by then, refused with the cause, the change in which she left (C03-49). |
| Attempt (do something; value "doing nothing") | Refused: the real reason, that she is not there, with the same reminder. | Works at once, as pre-generated content; the Narrator resolves it. It is also how she asks to leave, asks for a place she needs (C03-16) and gives the details of a meeting agreed face to face. | Waits, then works or is refused, as say. |
| Whisper (to the player only) | Refused: the real reason, as say. | Works at once, as pre-generated content; everyone present sees that it happened (C03-46). | Waits, then works or is refused, as say. |
| DM tool (to the player; a message, several, or "no reply") | Works. It may carry the hoped reply (C04-B10). | Refused: a limitation, with 「你现在和他们在一起，当面说就好」. **[reading]** Its "no reply" value still works, so that a DM delivered before she came in can be closed (C03-48). | Refused, as when present. |
| Group tool (to a group she belongs to; a message or "no reply") | Works. | Waits: until the player has read the last item delivered to her; void if the player interrupts first (C03-47). There is rarely a need, and its description says what it is for. | Waits, as when present. |
| Task tool (register a meeting) | Works. It is described to her in objective words; the meeting rules are in C05. | Refused, with a reminder to use attempt and give the details there (place, time, who). In a scene only the Narrator registers a task. | Refused, as when present. |
| Time tools that read or calculate, travel time, where she is (C03-51, C03-17) | Work at once. | Work at once. | Work at once. |
| Place query; queries of her memory, her EVENTs and her chat records (C03-14, C03-16, C03-53) | Work at once. | Work at once. | Work at once. |
| Reflection tools (the view tool, the presence tool, the EVENT tool, writing memory; C03-09) | Refused outside a reflection, with the real reason. | Refused outside a reflection, with the real reason. | Refused outside a reflection, with the real reason. |

Tools a character does not have in V1:

| What | What holds instead |
|---|---|
| A leave tool | She has none. She says with attempt that she wants to go; the permission is the Narrator's `set_scene` (C03-07). |
| Tools that move time or change the scene (`advance_time`, `set_scene`) | They are the Narrator's (C03-51). |
| A message to another character | V1 characters cannot message each other directly: the DM tool goes to the player, the group tool to a group she belongs to. |
| A whisper to another character | Out of V1 (C03-46). |
| Registering a Scheduler item so that she writes to the player or a group later | Not in V1, perhaps V2. The one exception is a functional character's item for her institution's mail (C03-26). Stated in full in the C05 draft. |
| Posting to the Feed herself | Not in V1, perhaps V2. |
| A selfie tool | Open question 21: the owner gave no version. |
| Creating a place | Never; the Narrator creates places (C03-16). |
| A memory-note tool, deleting a memory | Gone and never (C03-01). |

Other points of the tools: scene speech goes through a tool, one rule for chat and scene. The hoped reply stays on the DM tool only (C04-B10). A group message does trigger replies; the round cap is a setting, default **3**, maximum **20** (C04 section D). The wording of the tool descriptions and refusals is set at the naming round; SP45 holds drafts.

Case. At home, Noa calls say; it is refused with the real reason and a reminder to send a message, and she calls the DM tool. In the café, Mia calls the DM tool; it is refused with 「你现在和他们在一起，当面说就好」, and she calls say. In a DM, Noa and you agree to meet on Saturday, and she registers it with the task tool. In the café, Mia and you agree on Saturday; her task tool is refused, she states the plan with attempt, and the Narrator registers it once both of you are certain.

#### C03-50 — Refusals of two kinds; three wrong-place refusals end the run

| Kind | When | What she gets | Example |
|---|---|---|---|
| A refusal with a real cause | Something in the world makes the call impossible. | The real reason. Where the engine cannot put a reason into words, it shows what caused the refusal. Either way she can plan around it. | Say while she is elsewhere: she is not with them. Case A: the change in which she left. |
| A limitation | The engine does not allow the call in this situation, as a design choice. | A reason that makes sense in the world and is not out of character. | The DM tool while present: 「你现在和他们在一起，当面说就好」. |

| Part | What holds |
|---|---|
| Every refusal | It says what to do next (C12 decision 1) and never uses the word "scene" (C03-18). |
| Three wrong-place refusals | After three refusals for a tool used in the wrong place, the engine ends the run: a model does not normally receive three of these. The frontend shows retry and offers a rewind. C12 decision 1, which counts refusals in a row, stands for these refusals. |
| What ends | The character's run, never the Narrator's round (SP42 finding 12). A `character_turn` that waited on that run returns saying that she did not answer. |

The general rule for all tools is stated in the C12 draft.

Case. At home, Noa calls say three times in a row and is refused each time. The engine ends her run. Your DM shows the failure mark with a retry button, and a rewind is offered.

#### C03-46 — Whispers

| Part | What holds |
|---|---|
| Who | In V1 a character whispers only to the player, and she may whisper first. Whispers between two characters are out of V1; the owner's design for them is kept as a V1-as-research note in `components/C01-principles.draft.md`. |
| The tool | A scene tool. **[reading]** It is a separate tool, not a field on say: a forgotten field would be spoken aloud. A run may call say and whisper together. |
| Who receives the content | The player, and the Narrator: the whisper enters the Narrator's context as usual, and the engine filters it so that no other character receives it. **[reading]** The text a character sees does not tell her what the Narrator sees. |
| A whisper is seen | Everyone present sees that a whisper happened, not what was said, the player and the characters alike. This holds for the player's `/whisper` too. The whisper tool's description says so, in the owner's words: 「如果你使用悄悄话工具，虽然大家不会知道你们说的什么，但大家会看到你们说了悄悄话。」 |
| The plain line | **[reading]** The engine adds a plain line to the horizon of everyone present, such as 「Mia 对{玩家角色名}说了悄悄话」, with no Narrator call, and the frontend shows it to the player. |
| One item | The whisper and its plain line are one item in the reading order: they are read, voided and rewound together (SP42 W1). The plain line is content of the place, not a notice: it reaches another present character with her next run and starts no run (SP42 W2). It shows 「？？？」 for a character the player does not know, and it never registers a name (SP42 W7). |
| Its kind | A whisper to the player is pre-generated content: it goes at once and has not happened until the player reads it. |
| Answering a whisper | A character may answer the player's `/whisper` aloud or with a whisper; she chooses. The player's whisper reaches her through the Narrator's `whisper` call, which she answers as she answers a `character_turn` (SP42 W8; C02 draft). |
| Names | **[reading]** A whisper the player has read registers a name like a spoken line (C03-23). |

This changes C02-K1.

Case. Mia whispers 「别信他」 to you and says 「今天天气不错」 aloud in the same run. You read both. Ren receives her spoken line and a plain line that she whispered to you. You may ask her about it aloud, and she may answer aloud.

#### C03-47 — A present character's group message

It is the one character tool whose effect leaves the place she is in, so it takes effect when read (读到才生效): the message goes out, to the player and the other members, when the player has read the last item delivered to her; the tool's result returns only then, and her run stops there meanwhile; if the player interrupts first, the call is void and nobody ever sees the message. Replies to it wait for her leave (C03-43). The rule, its stamps and its ticks are stated in full in C04-B15.

Case. Mia's reminder starts a run while you are at sentence 3 of a round, and her context holds sentences 4 to 6. She writes 「刚才的话对不起」 in the weekend group. The call waits. When you have read sentence 6, the message goes out and her run goes on; Ren's answer waits until she leaves. If you interrupt at sentence 3, the call is void.

### 3. What reaches a character, and when

| Rule | What it decides | Status | Source |
|---|---|---|---|
| C03-31 | Everything a character receives is labelled with who, where and by what. Each item is its own entry and ends with a short in-world line saying where she is and who hears her. | `agreed-draft` | D89 3, 5; D89 E; D89 H2; SP45; D89 part 9 |
| C03-32 | Every run of a present character first delivers everything inside her horizon that she has not yet received, in reading order, then the item that started the run. | `agreed-draft` | D89 13, 14; hand-over list of 2026-11-07, section 5; SP42 section 1 row 3 |
| C03-45 | A notice to a present character is not held: it starts a run, she receives what is due and the notice, and she need not answer. Check-ins stay held while she is present. | `agreed-draft` (the chat side is C04-E7) | D89 H3, H10, H19, H20; D89 part 9, item 10 |
| C03-43 | A DM or group message to a present character waits until her leave and reaches her after her leave reflection is written. | `agreed-draft` | D89 part 5; D89 H7; D89 part 10, item 4; C02-K2 |
| C03-35 | The engine records what each model call delivered to each character and rebuilds a character's context from these records. | `agreed-draft` | D89 9, 10; SP42 W5, findings 14 and 17 |
| C03-36 | The Narrator does not see DMs and groups. It calls a character normally and adapts to what comes back. | `agreed-draft` | D89 15; D89 H2; D89 part 10, items 5 and 22 |

#### C03-31 — Every item states its source

| Part | What holds |
|---|---|
| The label | Every item says who, where and by what, for example 「xx在yy/用zz给你发送了：…」. This covers DMs, groups and third-party plugins. Labels are never out of character and name people as they are in the world (C03-18). |
| The hint on a DM | A DM carries an in-world hint such as 「通讯设备发送来的私聊，用 xx 工具回复」. |
| The hint on scene content | Scene content has its own prefix. Every scene call carries the hint: use xx tool for what you say, use attempt for what you do. It is on every call, not only the first, so the engine needs no record of whether she has been in a scene before (SP45). |
| One entry per item | **[reading]** A run can receive items of several conversations (C03-42). There is no folding: each item stays its own entry, with its own label and a short in-world closing line saying where she is and who hears her (C04-A15). This line and the labels are one mechanism. |

#### C03-32 — What a run of a present character delivers

| Part | What holds |
|---|---|
| When | A present character receives what is inside her horizon only when a run of hers starts or goes on: at the Narrator's call, at a notice (C03-45), and before her reflection reads (C03-08; SP42 finding 15). |
| What | Everything inside her horizon that she has not yet received, whether the player has read it or not, then the item that started the run. |
| The order | The reading order: the order in which the player meets things (SP42 finding 1; the C02 and C09 drafts). |
| What is never part of it | A message from the player or a group (C03-43). |
| Why unread content may reach her | She may run ahead of the player. What keeps this safe is the cut at an interruption (C03-40) and the wait of the two tool calls whose outcome depends on unread content (C03-49), not a limit on what she receives. |

Case. Mia last spoke at 18:02 in your café. At 18:10 the Narrator calls her: she receives what was said since 18:02, in order, then the Narrator's content, and she answers with a scene tool.

#### C03-45 — Notices to a present character

| Part | What holds |
|---|---|
| Not held | A calendar notice or other notice to a present character starts a run if none is running, or enters her running one. This changes C02-G5. |
| What the run receives | Everything inside her horizon that she has not yet received (C03-32), then the notice. v3's "the notice alone" is gone. |
| No answer needed | A notice requires nothing (C03-48). She may act on it with a scene tool, or let it pass. |
| Check-ins | Scheduler items that ask a character to write first stay held while she is present and are judged again at her leave; several held occurrences give one prompt at the leave (SP42 finding 18). Functional characters never get check-ins (C03-26). |
| A task from her own scene | A task the Narrator registers in the scene she is in reaches her as a notice at her leave: it is already in her context. Stated in full in the C05 draft. |
| Outcomes and meeting notices | **[reading]** Consent-window outcomes and meeting notices go the same way as other notices (C04-E7). |
| Items that act on her | **[reading]** Scheduler items that move her instead of speaking to her, presence refresh for example, stay held while she is present. |
| Messages | **[reading]** Messages held by C03-43 stay held; they are not notices. |

Case. The Narrator has written six sentences and you have read three when Mia's 15:00 reminder starts a run. She receives sentences 4 to 6 and then the reminder, so she knows what was just said, and she says 「我一会儿得走了」. Her line takes its place after sentence 6, and you meet it there. Her check-in, due at the same time, waits until she has left. If you interrupt at sentence 3 instead, C03-40 applies.

#### C03-43 — Messages to a present character wait until her leave

| Part | What holds |
|---|---|
| The wait | A DM or group message from the player to a present character is not delivered until she has left, and she receives it after her leave reflection is written: C02-K2 stands. It shows one tick while it waits. |
| Other senders | **[reading]** The same holds for a group message from another member, and for a message not yet delivered when she is brought in. |
| The hand-over | The waiting messages reach her one after another, oldest first, each with its own time and label: the first starts her run, the next enters after her tool call or after she has finished (stated in full in C04 section E). She decides then whether to answer. |
| While the reflection is unwritten | They go on waiting, also when that reflection has failed and is retried (C03-52). **[reading]** A message sent during the leave reflection waits behind them, so that their order stays. |
| A bring-back in between | **[reading]** If a `set_scene` is already waiting to bring her back, she re-enters first and the messages wait for her next leave. |
| At a rewind | C09-15 applies: messages already waiting stay waiting, and an unanswered DM waits like any other if she is present in the copy. |
| Upgrade path, not V1 | SP41's "wait for the reader" changes only the moment of release. |

Case. Mia sits in your café and you DM her at 18:05; it shows one tick. She leaves at 18:40, her reflection is written at 18:43, and her run then starts with your DM and its 18:05 time.

#### C03-35 — The delivery log and rebuilding

| Part | What holds |
|---|---|
| The record | The engine records a delivery event per character per model call. A record names its recipients, so a whisper stays with the one it was said to (SP42 W5). A run is a unit of its own in the ledger, with a start and a close (SP42 finding 14). |
| Rebuilding | A character's context is rebuilt from these records, not from commit order. |
| After a rewind | The rebuilt context holds what was delivered to her and read by the player at or before the chosen time (SP42 finding 17; stated in full in the C09 draft). |
| After an edit | A player's edit to a character rebuilds her context on her next call; **[reading]** an edit by the GM or an MCP agent too. |
| New memory | It arrives through the compaction switch or as an appended entry. |

#### C03-36 — The Narrator does not see DMs and groups

| Part | What holds |
|---|---|
| Nothing is pushed | The Narrator gets no arrival note and no chat content. It calls a character normally and adapts to what comes back; the meeting's reason stays as it is. |
| The prompt | **[reading]** To avoid describing an attitude the character then contradicts, the Narrator's prompt says to call the character before describing how she behaves. |
| A present character's group messages | **[reading]** They do not reach the Narrator either: only her scene tools do (C03-42). |
| The Narrator's search | The Narrator keeps its keyword search over conversations, for the case that a factual error could result. A character who remembers something differently from the record is within her horizon and is not corrected, and characters may lie. Stated in full, with its four skill-text lines, in the C02 draft. |

Case. You quarrelled with Mia in a DM, she still agreed to come, and she arrives at 18:10. The Narrator knows only the meeting's reason; it calls Mia, she answers coldly, and it writes on from there.

### 4. Unread content and interruption

Everything a model produces is one of three kinds: pre-generated content, a call that takes effect when read (读到才生效), or a real event. The three kinds, the one test that tells them apart and the relationship between tool calls and content are stated in full in the C09 and C12 drafts; this section is the character's side.

| Rule | What it decides | Status | Source |
|---|---|---|---|
| C03-49 | A character may run ahead of the player; what the player has not read has not happened yet. Say, attempt and whisper always go at once. A tool call waits for the player only when its outcome depends on something unread. | `agreed-draft` | D89 part 9 (2026-11-12), second, third and fourth answers |
| C03-40 | When the player interrupts, everything unread and everything a character made from it is cut from her context, from the first such entry to the end. Notices are real: they stay and are sent again. | `agreed-draft` (the chat side is C04-E6) | D89 H8; D89 part 9 (2026-11-12); SP42 findings 2, 5, 6 |

What a character meets, by kind:

| Kind | On a character's side | What an interruption does to it |
|---|---|---|
| Pre-generated content | Narration delivered to her that the player has not read; her own say, attempt and whisper. | Removed if unread, with everything made from it. |
| Takes effect when read | Her group message while present (C03-47); the Narrator's `set_scene`, her removal by it included. | Void if the player has not read up to it: the call was never made. |
| Real event | A notice to her; a message from the player. | Stays. A notice is sent again; a waiting message goes on waiting. |

#### C03-49 — Unread content, and a tool call that waits for the player

| Part | What holds |
|---|---|
| Running ahead | A character may generate ahead of the player. Content the player has not read has not happened yet. |
| What goes at once | Say, attempt and whisper change no document state, so they are always sent at once, as pre-generated content. |
| What waits | A tool call waits only when its outcome depends on something unread. **[reading]** There are two such cases: a present character's group message (C03-47), and a scene tool called while a `set_scene` that removes her is ahead of the player's reading position (case A). |
| How the wait works | The call's result returns only when the player has read the last content that was delivered to her; in the frontend that is pressing "next sentence" on the last sentence. Her run stops at the call meanwhile. |
| A quit during the wait | With "leave directly" the result is not worked out at exit. When the player comes back, the engine goes on as normal, and **[reading]** the result reaches her once the player has read on. With "compact and leave" the quit is treated as an interruption (C03-39). |
| A refusal after the wait | If the unread change has made the call impossible, the call is refused and shows its cause (C03-50). |

Case A, step by step. The Narrator has written Mia leaving; you have not read that far.

1. The Narrator writes six sentences, the last ones describing Mia getting up to go, and calls a `set_scene` that no longer names her. The Narrator's run stops at that call (C06 A5). You are at sentence 3. Mia is still present, because the `set_scene` has not taken effect.
2. Mia's 15:00 reminder, a real event, starts a run. She receives sentences 4 to 6, then the reminder.
3. Mia calls say with 「我得走了」. The outcome of this call depends on the unread `set_scene`, so the call waits and her run stops there.
4. If you read on to the `set_scene`: it takes effect and Mia has left. Her say is refused, and the refusal shows the cause: the change in which she left. You never see the line. She is elsewhere now and can plan around that.
5. If you interrupt before you reach the `set_scene`, for example with 「等等！」 at sentence 4: the sentences after your reading position, the `set_scene` and her waiting call are cut from her context (C03-40). The `set_scene` was never made and she is still present. The reminder is sent to her again; if she says 「我得走了」 now, the line goes at once, and the Narrator decides what follows.
6. If you read up to the `set_scene` and decline it in its consent window: open question 23.

#### C03-40 — Interruption

An interruption, step by step:

1. The player interrupts at a reading position, by sending input or by a press that interrupts. A click that declines a consent window is a result, not an interruption (SP42 finding 13).
2. For each present character, the engine finds the first entry in her delivery record that is void: content the player had not read at that position, or anything she made from it.
3. The engine cuts her context from that entry to its end. It never removes something from the middle.
4. Entries behind the cut that are still valid are delivered to her again as new input: content the player had read, and notices.
5. What she herself wrote in the cut part is gone and is never sent again to anyone. She is given the current state and generates anew.
6. What happens in the scene after the interruption reaches her normally, with her next run.

| What was in her context | What happens to it |
|---|---|
| Narration and lines the player had not read | Removed. |
| Her own say, attempt or whisper that the player had not read | Removed with the thinking around it, and never sent again (SP42 finding 5). |
| Her own line that the player had read | It stays. If the same model step also holds an unread part, the step leaves her history and the read part returns as plain labelled text (SP42 W6; C09-37). |
| A notice that had fired | Sent again: the same firing, a new delivery, with its stamp and text unchanged; this is not a second firing (C05-E4). It is not sent again if a line of the run it started was read, since it then stays delivered, or if what caused the notice is itself void (SP42 finding 6). |
| A message from the player that waits for her | Not touched (C03-43). |
| Her group message whose result is waiting | Void (C03-47). |
| Her scene tool call that waits in case A | Void, together with the unread `set_scene` (C03-49). |
| An unread `set_scene` that removes her | It was never made; she is still present. |
| A whisper and its plain line | Voided together, in every context that holds them (C03-46). |

Why the cut runs to the end: a provider rejects a request whose earlier part has changed while thinking is kept, so a context may change only by appending or by a cut from its end. This replaces v3's statement that void content is always at the end, which does not hold when runs go side by side. For the tests (SP42 section 6): after a cut a context holds no void entry and every valid entry once; every notice has one firing and at most one delivery in a live context; a character's output is never sent again after it was voided.

Case. You are reading sentence 3 of a round. Mia has already received sentences 4 to 6 and written a line on them, and her 15:00 reminder has reached her. You interrupt at sentence 3. Her context goes back to sentence 3, her line is dropped, and the reminder is sent to her again.

Case. Mia received the round up to sentence 6 and said a line, which took its place in the reading order after sentence 8. A later run delivered sentences 7 and 8 to her, so her context holds 6, her line, 7, 8, while you read 6, 7, 8, her line. You interrupt at sentence 7. Her line is void, though sentence 7 behind it is valid. The engine cuts her line and sentences 7 and 8, and delivers sentence 7 again.

### 5. Memory

| Rule | What it decides | Status | Source |
|---|---|---|---|
| C03-01 | A character cannot delete a memory, only add. A successful reflection turns what she witnessed into the memory file. | `ruled` + `agreed-draft` | W108 (surviving part), OPEN-19; D89 7; D90 b18; the decision log of 2026-11-04 |
| C03-05 | An edit never freezes a character, goals are never locked, and the personality lock is a setting, default **off**. | `ruled` | W62, W199, W265, REQ-09 |
| C03-06 | There is no diary in V1: promises go only into the task system. | `ruled` | W196, W64 (surviving part) |

#### C03-01 — Memory is add-only; reflection consolidates

| Part | What holds |
|---|---|
| Add only | A corrected memory is added as a new copy; nothing is deleted by the character. |
| No memory notes | The memory-note tool is gone, since reflection reads the raw text. |
| Forgetting | Unimportant things can still be forgotten: the memory system may mark them not used, without deleting them. |
| Loading | Each load of the memory takes the latest state, and that state points to the files it needs. |
| Old files | An old memory file is marked no longer in use, not deleted. The GM, an MCP agent or a local agent can read it and can delete it; deleting warns that a rewind to before that point will lack this file. |

#### C03-05 — No freezing; goals are never locked; the personality lock

| Part | What holds |
|---|---|
| Edits | An edit to a character becomes the new baseline, and later experiences can change it. |
| Goals | They are never locked; they update dynamically (high priority for development). |
| The personality lock | A setting, default **off**. When it is on, reflection cannot change the personality, while the player and the GM or MCP agents still can. Development must test that the default is off. Settings are not rewound. |

#### C03-06 — No diary in V1

A promise without a time is not necessarily real; if a character finds it important (the reflection gives the real context), she remembers it by herself, so there is no hard constraint. The memory format as a whole is still to be discussed. V2 idea: a reflection tool that schedules a message to the player for a fictional time (at most 96 hours after the call), later seen by the character as her own sent message.

### 6. Lines and reflection

| Rule | What it decides | Status | Source |
|---|---|---|---|
| C03-37 | There are two pairs of lines, one for a character outside a scene and a higher one for a present character. The process behind them is identical. | `agreed-draft` | D89 17, 19, 23; D89 F; D89 part 9, third answer; D89 part 10, items 12 and 16 |
| C03-07 | A reflection is the character's compaction. She reflects at her warning line, at the scene's background compaction, at her leave, and at a quit with compaction. She has no leave tool: her leave is the Narrator's `set_scene`. | `ruled` + `agreed-draft` | D89 19, 20, 21; D89 H13, H14; D89 part 9 (2026-11-12) and second answer |
| C03-08 | Each reflection reads her own context from the previous trigger to this one, scene and chat alike; that stretch is one EVENT. | `ruled` + `agreed-draft` | W156, W411, W351; D89 28; D89 H16; SP42 finding 15 |
| C03-09 | A reflection re-reads the memory file, reviews what changed in her, and writes the stretch with its EVENT index. The presence tool is must-call, and the EVENT tool whenever the context shortens. | `ruled` + `agreed-draft` | W157, W158, W35, W86, W150; D89 27, 28, 29; D90 b27, b33 |
| C03-10 | Before writing personality changes, the character states her own view of what happened, through a tool that has no effect. | `ruled` (wording to research) | W204 |
| C03-11 | A message counts as reflected when it lies in the ledger range of a reflection of that character. | `ruled` + `agreed-draft` | W129; D89 2, 9; SP36 section 7 |
| C03-12 | During a background reflection she can still be called. During a leave reflection everything addressed to her waits; only work that changes her position does not. | `agreed-draft` | D89 19, 22; D89 part 5; D89 part 10, second answer |
| C03-13 | A compaction's reflections start at Started and take effect at Ready; until the switch a present character uses her old context. | `agreed-draft` (stated in full in C08) | D75 P3, D76 Q3, Q6, D83 items 2–3; D89 20; D89 part 10, Q15 |
| C03-38 | After every reflection or compaction she keeps her last x tool calls with everything between them, default 30, and receives the full list of her open tasks. | `agreed-draft` | D89 24, 25, 26; D89 G; D89 part 10, items 6 and 13 |
| C03-52 | A background reflection that fails is cancelled. A leave reflection, a quit reflection and a reflection at the forced line must finish; until then she cannot be called, and notices to her wait. | `agreed-draft` | D89 part 10, items 10 and 11, second answer |

#### C03-37 — Two pairs of lines, one process

| Where the character is | Warning line (a background reflection starts) | Forced line (her call waits for the reflection) |
|---|---|---|
| Outside a scene | **60K** | **80K** |
| Present in a scene | **200K** (a setting) | **250K** (a setting) |

| Part | What holds |
|---|---|
| What is counted | The numbers do not count the fixed part. Where a provider's API gives free token and cost counts, those are used first. The line counts what the player has read plus the tool calls that belong to it, never pre-generated content, so a reflection never holds unread content (stated in full in the C08 draft). |
| One process | Only the numbers differ; the harness and the background process are identical. |
| Which pair counts | The pair for where she is. Raised lines stay raised until a compaction or reflection is written: a character who leaves at 150K is measured against 200K and 250K until her leave reflection is written, not against 80K. |
| A smaller model | The line is always lower than or equal to what the model's window allows. **[reading]** The engine keeps it below the window minus the fixed part and room for the reply, worked out when the model is configured. |
| The safety net in a scene | **[reading]** The in-scene line is set so that the Narrator normally reaches its own line first. If a character gets there first, she starts a background compaction of the scene, her reflection is her compaction reflection, only her own call waits, and she switches early. |
| No overlap | While a background compaction is running, no second one starts. |

#### C03-07 — When a character reflects, and how she leaves

| Trigger | Who reflects | What kind |
|---|---|---|
| Her warning line, outside a scene | That character. The same background process runs, with no Narrator part. | Background (C03-52) |
| Her forced line | That character; her call waits. | Must finish |
| The scene's background compaction | Everyone present, at Started (C03-13). | Background |
| Her leave | That character. Every leave starts a reflection. | Must finish |
| A quit with "compact and leave" | The characters in the scene whose cache has not expired (C03-39). | Must finish |

| Part | What holds |
|---|---|
| What a reflection updates | Each compaction updates the memory and world files: a reflection updates that character's memory file, presence profile, EVENTs and location memories, and **[reading]** the Narrator's compaction updates the world files (C08-E8). |
| How often | One reflection per character per round (C09). |
| After a time skip | The Narrator decides who leaves, with `set_scene`, and those leaves reflect. |

A leave, step by step (stated in full in the C02 draft):

1. The character wants to go. She has no leave tool: she says so with attempt, and the Narrator is told. The Narrator may also decide by itself that she goes, or steer her through the seed (C02 A5).
2. The Narrator writes her leaving and calls `set_scene`. Every `set_scene` names every character who is in the scene after it; her name is no longer among them.
3. The Narrator's run stops at that call. She is still present. A scene tool she calls now waits (C03-49).
4. The player reads up to the call, or approves the move that carries it: the leave takes effect. If the player interrupts before that, for example with 「等等！」, the call is void, no reflection is paid for, and the Narrator decides what follows. If the player declines the change, the Narrator goes on and sends new messages to the characters, using the player's reason if one was given. In manual mode the player can use `/system` to tell the Narrator that a tool call was wrong.
5. From the moment the leave takes effect: her leave reflection starts, she becomes eligible for presence refresh, and the "new contact" hint may appear (C03-25).
6. When the reflection is written, what waited for her reaches her: messages (C03-43), notices (C03-12), held check-ins and the task from her own scene (C03-45), and for a functional character her leave notice (C03-26).

#### C03-08 — What a reflection covers: the EVENT

| Part | What holds |
|---|---|
| The stretch | Each reflection reads the character's own context from the previous trigger (or from the start of her context) up to this trigger, scene and chat alike. That stretch is one EVENT. |
| Its inputs | They are pinned by ledger position (`as_of`), not by fictional time, and are everything inside her horizon. |
| What is due comes first | Every reflection first delivers what is inside her horizon and not yet received, up to its trigger. A character who sat in a scene for an hour without being called still has that hour in her memory (SP42 finding 15). |
| What is never in it | Content the player has not read, voided content, and an open tool call (SP42 invariant 18). |
| Whispers | A whisper is inside the horizon of the one who said it and the one it was said to, so it is part of their input like any other content; others see only that it happened (C03-46). |
| Querying an EVENT | A character cannot query the full content of an EVENT (it would overflow her context): the reflection writes the important content, and later queries return only those memories. |

#### C03-09 — How a reflection writes

A reflection, step by step:

1. The character re-reads her main memory file. The file is capped at 40K tokens, a setting; a file over the cap makes the reflection fail.
2. The tool prompt invites her to change what is unreasonable or needs improving, and what this stretch changed in her: thoughts, personality, relationships. The skill text must state what kinds of events change a personality. Every reflection keeps this step, chat reflections too (**[reading]** SP37's "personality changes stay with scene reflections" is not adopted). C03-10 is part of this step.
3. She writes the stretch's content within her horizon: what she did, how far things got, the important events, and the EVENT index (C03-14).

| Part | What holds |
|---|---|
| Must-call tools | Some tool calls in a reflection are must-call, the rest optional. The presence tool is must-call and may answer "no change". **[reading]** The EVENT tool is must-call whenever the reflection shortens the context. |
| The EVENT tool | It also writes what happened in chat; the tool and its introduction require a field saying where it happened. |
| What is written | Only the important content; what counts as important is for the memory-system design. |
| The budget | The reflection's token budget is derived from the selected model like the other budgets (C08); the frontend shows each budget item as a bar. |
| A failure | What follows depends on the kind of reflection (C03-52). |

#### C03-10 — The character states her view first

Before writing personality changes, the character calls a tool that only states her own view of what happened: her feelings, whether the event affected her much, and how. The tool has no effect: it is logged, never used for rewind or anything else, and void if the reflection is void. Its result then prompts her to write the personality changes from this view and from her personality before these experiences; she reads her memory first, then writes. Relationships are read and rewritten too. Later a dedicated page lets the owner polish every prompt sent to characters and compare orders and wordings (A/B tests).

#### C03-11 — "Reflected" messages

**[reading]** A message counts as reflected when it lies in the ledger range of a reflection of that character. A message not yet delivered to a character counts as not processed by any reflection; it becomes "reflected" only when it actually entered one. At a rewind this follows the general cut (C09).

#### C03-12 — What waits for a running reflection

| What comes for her | While a background reflection or compaction runs | While her leave reflection is unwritten |
|---|---|---|
| The Narrator's call | She is called and answers on her latest context. A call at her forced line waits (C03-37). | A `set_scene` that brings her back waits for this reflection only. The Narrator gets no "queued" notice, and she re-enters with her new reflection, even if nothing changed. |
| A DM or group message | Delivered as usual if she is not present; waiting for her leave if she is (C03-43). | It waits, **[reading]** behind the messages that waited while she was present, so that their order stays. |
| A notice or reminder from the Scheduler | Delivered as usual. | It waits until the reflection is written. v3 said it did not wait; the owner decided otherwise. |
| Work that only changes her position (registering her at a meeting place, presence refresh) | Never waits; it fires on time. | Never waits; it fires on time. |

Case. Mia leaves your scene at 17:58 and reflects until 18:02. Her 18:00 meeting registers her at the harbour at 18:00. The reminder for that meeting reaches her at 18:02, a DM you send at 18:01 reaches her at 18:02 as well, and a `set_scene` bringing her back at 18:01 returns at 18:02.

#### C03-13 — Reflections during a background compaction

| Part | What holds |
|---|---|
| Started to Ready | A compaction's reflections start at Started. Until Ready, every character keeps using her old context and memory. At Ready the results take effect; if any part is unwritten there is no Ready and nothing takes effect. |
| What the compaction replaces | A background compaction replaces the past part of the context with its summary. Everything after that point, notices included, enters the context normally. |
| The switch | The Narrator and the characters in the scene change context together at the switch, the first Narrator call of the next round after Ready; a forced compaction takes effect at once. A run of a present character between Ready and the switch uses the old context. A character switches only between two runs, never inside one (SP42 finding 11). |
| A character at her forced line | She does not wait for the switch: she switches early, once her own reflection is written. |
| Outside a scene | For a character reflecting outside a scene, Ready means her reflection is written; **[reading]** she changes context at her next run after that. |
| A leave between Started and Ready | Her leave reflection queues behind her compaction reflection. The two are not merged, and the latest reflection's result is used, because it is the newest and has seen all the context. The leave reflection takes effect when it is written, with no wait for Ready. |
| A rewind | A rewind copies the world, so the reflections before the chosen time are in the copy (C09). |

Case. A background compaction reaches Ready at 14:06, and the switch comes with the next round at 14:09. At 14:07 a meeting notice reaches Mia, who is in the scene. Her run at 14:07 uses her old context; the notice is in her new context too, because it came after Started.

#### C03-38 — What a character has after a reflection

| Part | What holds |
|---|---|
| What x counts | After every compaction or reflection, the Narrator's included, the last **x** of the context owner's own tool calls are kept, with everything that lies between them: the player's messages, delivered text, notices. What lies between is kept and not counted. |
| The setting | Default **30**; the player may lower it. It is the same setting as C11's "recent messages" number. There is no token cap: the owner declined one. |
| Across conversations | A character's x are her last x across everything she does; a quiet conversation gets nothing extra. |
| The new context | **[reading]** The fixed part with the new memory and EVENTs, the full list of her open tasks, the last x with what lies between them, and anything delivered after Started. Labels stay as delivered. Earlier EVENTs stay. Thinking is not kept. |
| Open tasks | The full list of her open meetings and tasks goes into every new context (C04-H6; the C05 draft). |
| A very high x | After a compaction the next one starts only when something new has arrived. The engine warns that there is too much context and that the number should be lowered to avoid compaction loops (the C08 and C11 drafts). |

Case. Noa has only ever chatted with you. At 60K of history her background reflection starts while you go on chatting. When it is written, her next run uses the new context: her last 30 tool calls with your messages between them, word for word, and what you sent after Started. A meeting she agreed to three days ago lies far outside those 30; it is in the list of open tasks at the top.

#### C03-52 — Reflections that must finish, and the unavailable character

| Reflection | If it fails | Meanwhile |
|---|---|---|
| A background reflection: at her warning line, or in the scene's background compaction | It is cancelled, and play goes on until the forced line or a manual compaction. **[reading]** The one further try of C08 B2 comes before the cancelling; D89 says that this agrees with C08 B2. | She is called as usual and answers on her old context. |
| A reflection at her forced line | It must finish. | Her call waits. |
| A leave reflection | It must finish. | She cannot be called. A bring-back, messages, and Scheduler notices and reminders to her wait (C03-12). |
| A quit reflection | It must finish. A failure does not stop the exit (C03-39). | At the next entry she cannot be called until it is written. |

| Part | What holds |
|---|---|
| While it runs | Nothing is shown; what is addressed to her waits. |
| When it has failed | The frontend shows a notice with retry or rewind, and only when she is actually called, by the scene or by the Scheduler, and is not ready. On the system side the reflection can be run again. |
| The rewind it offers | It points to a time before the reflection was triggered. **[reading]** That is an ordinary rewind target (C09-05: a story time plus a ledger position), not a second kind of target. |
| Waiting items pile up | What waits for her grows with every hour of the story, so the engine suggests that the player act early. |
| After an unplanned exit | **[reading]** The engine retries an unfinished leave reflection by itself at the next open. A quit reflection cut short this way is open question 25. |

Case. Mia leaves at 18:00, and at 18:01 the program stops in an unplanned exit, her reflection unfinished. At the next open the engine runs the reflection again. Until it is written, her 18:30 reminder and your DM wait. If it keeps failing and the Narrator tries to bring her back at 19:00, the frontend shows the notice: retry, or rewind to a time before 18:00.

### 7. Quitting

| Rule | What it decides | Status | Source |
|---|---|---|---|
| C03-39 | At every exit the player chooses "compact and leave" or "leave directly". With compaction, the quit is treated as an interruption at the player's reading position, and the characters in the scene whose cache has not expired reflect before the program exits. | `agreed-draft` (stated in full in the C11 and C08 drafts) | D89 30–35; D89 A; D89 part 9, item 12, second, third and fourth answers |

#### C03-39 — Quitting

A quit, step by step, on the characters' side:

1. The player presses quit, or closes the tab where that can be detected. The clock pauses at once: reflection and compaction belong to the activity they cover and take no story time.
2. The frontend shows the two choices with the engine's recommendation, which rests on the current context size. If auto-choose is on, the engine picks.
3. With "leave directly", nothing reflects and the program exits.
4. With "compact and leave", the quit is treated as an interruption at the player's reading position (C03-40), and the compaction starts from there: the Narrator compacts and the characters in the scene reflect.
5. Before each reflection or compaction starts, the engine checks that this model's cache has not expired; only those whose cache is still warm take part.
6. A failure is tried once more. Two failures do not stop the exit, and a failure followed by an expired cache stops at once. Each finished part stands by itself.
7. The program exits. Those who reflected have their last x (C03-38). A quit reflection that failed must still finish before that character is called again (C03-52).

| Part | What holds |
|---|---|
| The cache estimate | The engine estimates it: the last call plus the cache time of that model, which the player chooses or enters when configuring the model (C11). |
| The cache check is only for quitting | A character who only chats reflects as usual, and a leave reflection during play runs whatever the cache. |
| Who takes no part | **[reading]** Characters who are not in the scene: they keep their own lines, and with no new content since the last reflection there is nothing to do. |
| A quit is not a leave | **[reading]** The characters stay present at the next entry, and messages waiting for them keep waiting. |
| Reflections already running | They finish first. |
| Tool results still waiting | With "leave directly", a result that waits for the player (C03-49) is not worked out at exit and reaches her after the return, once the player has read on. **[reading]** With "compact and leave", the waiting call is void like any unread content at an interruption. |
| Both exits | **[reading]** This applies to exit to main menu and exit to desktop alike; if the program is gone, nothing runs. |
| What replaced the first-time notice | v3's notice at the first quit (「退出会先压缩节省冷启动费用」) and its switch give way to the choice shown at every exit, the auto-choose setting and the optional API price reminder, which is off by default (the C11 draft). |

### 8. What a character can know and look up

| Rule | What it decides | Status | Source |
|---|---|---|---|
| C03-14 | A character has her last five EVENTs in her context and can query their details; of older EVENTs she sees only the EVENT index. | `ruled` + `agreed-draft` | W361 (surviving part), D-A06-18, SET-query-older; D89 28; D90 b33, b35 |
| C03-53 | A character looks up only her past; her present is in her context. | `agreed-draft` | D89 part 10, item 21a |
| C03-15 | A character knows places from what she experienced there: reflection writes one location memory per place. | `ruled` + `agreed-draft` | W151, W200; D90 b82 |
| C03-16 | A character may name any place she knows, and the engine does not check her knowledge. For a place she does not know she uses the place query, which has three forms. | `agreed-draft` | D63 Q6 (surviving part), D67 A; D90 b35; D89 part 9; D89 part 10, item 15 |
| C03-17 | In DMs a character can see where she is and work out her travel time before she proposes or accepts a meeting. | `agreed-draft` | D82 item 3, D84 item 1; D88 b73; SP34 section 3 |
| C03-51 | Time tools that read or calculate are hers; tools that move time are the Narrator's. | `agreed-draft` | D89 part 9, fourth answer; C06 A5 |
| C03-18 | Nothing in a character's context is out of character: no help is announced, the word "scene" never appears, and people are named as they are in the world. | `agreed-draft` | D83 (answer to R4); D89 4; D89 part 10, item 21b |

#### C03-14 — EVENT memory access and the reach of queries

| Part | What holds |
|---|---|
| The last five EVENTs | She knows what happened in her last five EVENTs (put into her context), and for those five she can query details. Whether the tool returns keywords, semantic matches or an LLM search is to be designed. |
| Older EVENTs | She sees only the EVENT index and cannot query details. So every reflection writes the EVENT index, and the index says in order in which places she did what. |
| Ranking | Results beyond the limit are ranked by keyword hits, newer first on ties. |
| Chat records | She can always query her chat records in the original text, within her horizon, and can see and query the place-related fields of EVENTs. |
| The setting | "Characters may query details of older scenes", default **off**, extends the EVENT query to every EVENT of her own, with the same cap and ranking. The tool and its description stay the same, only the reach changes, so the setting can change during play. |
| The design rule behind it | "Making every token worth it". |
| How long this stands | Until the memory-system design, which decides how it changes now that EVENTs also record chat. |

#### C03-53 — Looking up her own past

A character looks up only her past, because her present is already in her context. Memories are made only at compactions and reflections, and those read only valid content that the player has read (C03-08), so nothing she looks up can be unread or void. **[reading]** The marks "read" and "unread" of the legacy item REG-M-12 are therefore not needed. How the look-up tool works in detail belongs to the memory-system design.

#### C03-15 — Places known from her own horizon

| Part | What holds |
|---|---|
| Location memories | Reflection writes a memory for every location the character passed through, from what she experienced there: one location memory per place, rewritten as a whole on each visit. The newest counts; older versions are kept for rewind. |
| No engine index line | An engine could hardly match each place to what happened there. The character herself writes, in order, where what happened, and reads this again, so it enters her context by meaning (**[reading]** this is the EVENT index of C03-14). |
| Reading it | A tool lets her read what she remembers of a location; queries about other locations return only the public map content ("what everyone knows"). |

#### C03-16 — Naming places, and the place query

| Part | What holds |
|---|---|
| Naming a place | In talk, a character may name any place she knows. V1 leaves this to the model: it does not detect a wrongly named place or check whether she really knows it. Her memory usually holds her important places. |
| The prompt | It says clearly that she may not name a place she does not know: if a place comes up or she needs one, she uses the place query, and if the result has nothing, there is no such place. |
| The place query | Three forms: an area gives all its registered sites; a site gives its sublocations; and nearby places (also in the C07 draft). |
| Knowing is not going | She may know those places, but to go somewhere she still uses attempt. |
| A place she needs | Her prompt tells her that, when she is with others, she can use attempt to ask for a place she needs; if the place query does not return it, the Narrator weighs the request. **[reading]** The wording she sees stays in-world. |
| Creating places | Characters never create places; the Narrator does. |
| Places for tasks | A separate, stricter rule: tasks only at sites (C05, C07). |

Case. In a DM, Mia wants to know whether there is a bakery near the school: she calls the place query for nearby places. In the café she wants somewhere quiet to talk; no such place comes back, so she asks for one with attempt, and the Narrator weighs it.

#### C03-17 — Where she is, and travel time

In DMs a character can first look at where she currently is and use a travel-time tool to work out how long she needs to reach a place, before she proposes or accepts a meeting. The final meeting call still checks the real travel time and refuses with that time when the "now" limit is exceeded (C05). If the place last told to her has changed by the time of the meeting call, the result says so. While a meeting consent window names her current position, presence refresh does not move her, until the window ends.

#### C03-51 — Time tools

| Part | What holds |
|---|---|
| Hers | Tools that read the time or calculate with it: the current time, a calculation of a time, the travel time (C03-17). They return at once (C06 A5), in chat and when she is present. |
| Not hers | Tools that move time, such as `advance_time`, and `set_scene` stay with the Narrator. |
| No need to ask the time first | The calculate tool returns the current time together with its result. |
| When she uses them | Rarely in V1. The skill text says objectively when: to work out a distance or a time. Every delivered message already carries its time (C04-A10). |

Case. In a DM at 14:20, Mia wants to propose meeting in an hour and a half. She calls the calculate tool once; it returns the current time, 14:20, and the result, 15:50, and she writes 「三点五十在码头见？」.

#### C03-18 — Nothing out of character in her context

| Part | What holds |
|---|---|
| Never fake | A character must never feel even a little fake. Help the engine gives behind the scenes is not announced in her context. Example: presence refresh places a character with an upcoming task only where she can still arrive in time, but no line such as "the engine gets you there on time" is added to her task list. |
| The word "scene" | A character never learns the concept "scene": no text she sees may use the word, whether tool descriptions, refusals, prefixes, plain lines, notices, reflection prompts or field names. Use in-world words such as the place and who is there. |
| People | Her context names people as they are in the world, never "the User" and never labels such as human or AI. Whether a neutral context reduces favouritism towards the player stays a research item. |
| "Take part" | Where a text tells a present character what she can do, the wording is that she takes part (参与), not that the player's character is already there (the C02 draft). |

### 9. Presence profile

| Rule | What it decides | Status | Source |
|---|---|---|---|
| C03-19 | Where a character lives, works and plausibly appears lives in her own presence profile, not in the sublocation documents. | `ruled` | W24 (surviving part), W197, W162 |
| C03-20 | Every reflection calls the presence tool, because her plausible places may have changed. | `ruled` + `agreed-draft` | W31, W35, W86, W157, D67 B; D87; C05 F3 |
| C03-21 | A character moving her haunts towards the player, or changing her own job, is intended: this is part of the story; nothing limits it. | `ruled` | W34 |

#### C03-19 — The presence profile

| Part | What holds |
|---|---|
| Content | Home is part of the profile. The format is a split into fixed anchors and usual haunts, used as a data format only (without the original proposal's checks). The profile is replaced whole on each write. |
| Who has one | Every character writes a presence profile, since every character can be placed by presence refresh. |
| At world creation | The world-creating agent (named GM, but not the real GM harness) or the player's MCP agents write the initial presence data. |

#### C03-20 — The presence tool in every reflection

The presence tool is must-call, and "no change" is a valid answer; every position must stay plausible. A V1 reflection does not write "where I go next": it only writes or updates usual places, and presence refresh places the character from them. Presence refresh skips a character bound to a task, so a reflection cannot move a character away from a meeting.

#### C03-21 — Moving towards the player is intended

It is a strength of the design, not a failure. (Note for a later Weltari 3: this behaviour may be usable there.)

### 10. Names, "known" and contacts

| Rule | What it decides | Status | Source |
|---|---|---|---|
| C03-22 | Each character is known or unknown to the player. Until the player learns her real name in a scene she appears as 「？？？」. Every character has a short id. | `ruled` + `agreed-draft` | W255 (1)–(3), W288, W293, W296, W314; D88 b77, b92; D90 b43 |
| C03-23 | The engine registers a name by itself, whenever content the player has read in a scene holds the full real name of a present, unknown character. | `ruled` + `agreed-draft` | W310, W312 (2)–(4), W316, W317, W318, W320; D88 b88; SP42 W7 |
| C03-24 | The Narrator can register a name by hand, and each character has an auto-reveal switch, default on. | `ruled` | W267, W310, W330, W331 |
| C03-25 | Only known characters can be invited to a group, and a DM needs a contact. A known character becomes a contact when she leaves the scene for the first time. | `ruled` + `agreed-draft` | W255 (4)–(5), W331, W337, W419; D89 part 5 |
| C03-26 | A functional character shows her name when first met, becomes a contact by appearing, never writes to the player first, and writes her institution's mail when the Scheduler asks. | `agreed-draft` | D81 P06, D73, D69 G2; D89 part 10, items 19, 24, 26; fifth answer |

#### C03-22 — Known and unknown characters; ids

| Part | What holds |
|---|---|
| The starting state | A character created by the player, the GM or an MCP agent starts known. One created by the Narrator starts unknown. A functional character is known when first met (C03-26). |
| A Narrator creation | It goes through a consent window (Auto may accept), which never shows an unknown character's real name. After the player clicks "?" on a chance encounter no second window appears. |
| A chance encounter | A person met through a chance encounter on the map (a grey portrait with "?") is a full character of her own. Until she introduces herself she appears as 「？？？」, and her portrait is in the matching ??? state too. |
| What is displayed | The Narrator always addresses characters by id and real name; the frontend decides from the relation whether to show the name or "???" (custom frontends may change this display). |
| Ids | Every character has an id, as short as possible, because names can collide. A `character_turn` result holds id, name and content; it is the character's answer to that call, and the Narrator waits for it (C03-42). |
| Calling a character | Calling a character that does not exist fails with "create it first". Calling an existing but unknown character works if she is in the scene and not disabled. Each other case gets its own refusal: not present, at the place but not brought in, disabled. |

#### C03-23 — The engine registers a name by itself

Whenever content is read in a scene (narration, the `narrate` tool included, or a character's line), the engine checks it for the real name of every character the player does not know yet, every time, as long as the character is unknown. A name counts only when all four conditions hold:

| Condition | What holds |
|---|---|
| She is present | The character is present in the scene at that moment; otherwise the Narrator gets a one-time hint instead. |
| It is seen in a scene | A name seen in chat, the Gamebook or map documents does not count: "known" means met in a scene and knowing the name. |
| The content was read | Unread narration never registers. |
| It is the formal name | The character's one formal, full real name; other forms of address do not count. Watch encoding pitfalls such as Unicode normalisation. |

| Part | What holds |
|---|---|
| Very short names | A character with a very short name (for example one Chinese character) falls back to a one-time hint to the Narrator. |
| The player's own input | It never registers a name. Tools may refuse with a reason, for example a `user_turn` suggestion containing an unknown character's real name. |
| The plain line of a whisper | It never registers a name, and shows 「？？？」 for an unknown character (C03-46). |
| Irreversible | "Known" is irreversible within a world; a rewind to before the registration makes the character unknown again. There is no separate alias field ("known_as") in V1. |
| Teaching the player | The first story after the cold start must teach the player this, through unknown characters; the Narrator does not lead the player to ask a passer-by's name. |

#### C03-24 — Registering by hand; the auto-reveal switch; introductions

`character_register` is the Narrator's manual tool for what the engine cannot see (nicknames, titles, names given indirectly); it may also register important characters itself. Each character has an auto-reveal switch, default on; the Narrator or the GM turns it off for hidden-identity characters and registers by hand at the reveal. The Narrator's prompt says that for an important character it either introduces the real full name right away or registers it directly; a descriptor for an unknown character is not a registration.

#### C03-25 — What "known" unlocks; new contacts

| Part | What holds |
|---|---|
| Groups and DMs | Only known characters can be invited to a group (an invitation starts a group series, C04), and a DM needs a contact. |
| Becoming a contact | "New contact" appears when a known character leaves the scene for the first time, from the moment the player has read that leave. A compaction does not count as leaving. |
| Never leaving | A known character that never leaves never becomes a contact, though she still has her own memory and reflections. |
| A contact in a scene | A message to a contact who is present waits until she leaves (C03-43). |
| The tutorial exception | The first one or two scenes after the cold start must teach the player what a contact is, so there the Narrator is required to make the character leave (these scenes use their own tutorial seed). |

#### C03-26 — Functional characters

| Part | What holds |
|---|---|
| Her name | A functional character shows her name when first met: she is "functional" because she matters to the gameplay. So the contact list shows her real name, and "only known characters can be messaged" needs no exception. |
| A contact by appearing | She is added to the player's contacts automatically once she has appeared in a scene with the player at her place; appearing counts. The frontend shows a "new contact" notice. |
| Business by DM | The player may DM her to do business. She never contacts the player first and never gets check-ins. |
| Her leave notice | After she leaves a scene and her leave reflection is written, she receives one in-world notice that the visit is over. It starts the run in which she may plan what follows. |
| Her institution's mail | In that run she can register a Scheduler item for a mail of her institution. When the item falls due, the Scheduler asks her, and she writes the mail then, from her context at that moment. Inside the scene no mail is needed. The Narrator does not do this; it knows only that functional characters can send mail. Stated in full in the C05 draft and C04 section J, with who can look the mail up. |
| A V1.5 idea | A simple setting that lets the Scheduler ask functional characters to send in-world advertising mail of their fictional institutions. |
| Her reflection | Its design is still open (see "For the memory-system design"). Until then she runs the same process as every character. |

Case. The agency clerk serves you and you never ask her name; your contact list shows her real name after the visit. You applied for a flat at 14:00. When you have left and her reflection is written, she gets the notice that the visit is over and registers a mail for 18:00. At 18:00 the Scheduler asks her, and she writes the agency's answer from what she knows then.

### 11. NPCs and promotion

| Rule | What it decides | Status | Source |
|---|---|---|---|
| C03-27 | An NPC has no memory file and no personality file. Her short memory is a line in the place's document, updated by the Narrator's compaction. | `ruled` + `agreed-draft` | W254, W73, W198 (surviving part), W287, D81 P12; D89 part 10, item 18 |
| C03-28 | An NPC becomes a character when the player asks her name: the Narrator promotes her with the character-creation tool. | `ruled` + `agreed-draft` | W26, W21 (promotion part), W277 (3), W287; D88 b92; the decision log of 2026-11-04 |

#### C03-27 — NPC short memory

| Part | What holds |
|---|---|
| Where it is | In the document of the place where she is met. The full memory structure belongs to characters only. |
| What it holds | A one-line current state per NPC, without a name, in objective words: what that person knows about the player or about other characters. Position numbers ("bank counter 1") are replaced by descriptions. |
| Who writes it | The Narrator's normal compaction: at compaction the model updates it. |
| In play | The Narrator may let an NPC say 「你常来吗？」 as usual. Meeting the same NPC again within one compaction stretch without a memory is accepted for V1. |
| At promotion | The short memory is an input to her first reflection (C03-28). |

Case. You buy bread in the morning. At the next compaction the bakery's document gets a line that the woman at the counter has served you once. When you come back the next day, the Narrator reads it, and she says 「又是你呀」.

#### C03-28 — Promotion

| Part | What holds |
|---|---|
| The trigger | When the player asks an NPC's name, the Narrator promotes her by calling the character-creation tool and filling in what the context gives. |
| Known at once | The creation tool also registers the character as known (the player asked her name), so no separate `character_register` call is needed. |
| Consent | It goes through the same consent window as a Narrator creation (Auto may accept); after a refusal she stays a passer-by and the tool result says why. |
| What follows | Promotion triggers the character's rendering and no other special job. Her first reflection runs at the normal time, is told to write her content (personality, memory) for the first time, and runs on the characters' model (V1 has one model for all characters). |

### 12. Disabling

| Rule | What it decides | Status | Source |
|---|---|---|---|
| C03-29 | "Disabled" is how the engine handles a character who has died in the story. It is a reversible status that only the Narrator's compaction sets, behind a setting that is **off** by default. | `agreed-draft` | D81 P15, D84 item 2, D85; D63; D88 b219; C02 draft 2026-11-05; C08 draft 2026-11-05; D89 part 10, items 17, 20, 28 |

#### C03-29 — Disabling; a dead character

| Part | What holds |
|---|---|
| Who disables | In V1 only the Narrator's compaction, and only when the death is confirmed, not when the character has merely disappeared for the plot and should return later; the Narrator keeps narrative threads, so this judgment is left to it. |
| The setting | Whether compaction may disable characters is a setting, default **off**. |
| The re-check | A disable stays pending at Ready, and the Narrator re-checks it after the switch, against what was played after Started. The confirming tool joins its list in the clean context after the compaction, stays until the next compaction, and refuses with a reason once the check is done. Confirming disables; cancelling or giving no answer keeps the character. V1.5: ask the player's consent. |
| Reversible | Disabling is a reversible status; the latest record wins. The GM may enable a character with the player's consent: skipped tasks stay skipped, DMs sent meanwhile arrive with their own times, and the Narrator gets an objective notice. |
| The Narrator's call | A `character_turn` on a disabled character is refused with 「Mia 已禁用（故事中死亡）；玩家可以让 Game Master 启用」. The Narrator's prompt says what the Game Master is for and that it is not in the scene. |
| A dead character while the setting is off | She is not disabled. One line in the Narrator's skill text says that a character who has died is not brought into a scene again. She still answers DMs and her meetings still fire: a V1 trade-off, to be judged in play. |

What disabling does elsewhere:

| Where | What happens to a disabled character |
|---|---|
| Contact entry and chat history | They stay. What the contact list shows on her is decided in C11. |
| The player's messages to her | They stop at one tick and wait undelivered. If she is enabled again, they arrive with their own times. |
| Groups | She stays a member and is never called. |
| Reflection and lines | She is never called, so she never reflects and no line applies to her. |
| Presence refresh | It skips her. |
| Tasks and meetings | Her tasks are not deleted: each one still fires, is judged and skipped. The player's reminders fire, her side is skipped, and a meeting ends as expired. |
| An open consent window | It ends at its deadline. |

## Open questions

All points below wait for the owner. Each has a case and a recommendation. Numbers continue v3's; every open question of v3 is closed (next table).

| # | Point | Case | Recommendation |
|---|---|---|---|
| 21 | Is the selfie tool in V1? (D89 part 10, fourth answer; the owner gave no version) | Mia is at the harbour and wants to send you a picture of herself there. With a selfie tool she would write the prompt for the image model, which makes a picture of her and the place; the same way she could make Feed content. The owner named this as an advantage of the one harness. | Not in V1's own tool list: a character posting to the Feed is already out of V1, and C04-A1 leaves "sending images" to plugin chat tools. Build it after V1 as a plugin tool on the V1 image system. |
| 22 | What happens when a character's run reaches 50 tool calls (D89 part 9, item 5) | Noa receives your DM and calls the place query fifty times without answering. The owner set the number; no source says what happens at it, or whether a character's count ever runs across several runs. | Count per run. At the limit the engine ends the run as it does after three wrong-place refusals (C03-50): the frontend shows retry and offers a rewind. |
| 23 | Case A when the player declines the change (D89 part 9, second answer; SP42 finding 13) | Mia's 「我得走了」 waits behind the unread `set_scene` that removes her. You read up to it and decline it in its consent window, so she has not left. The sources say the Narrator goes on, using your reason; they do not say what her waiting call returns. | A decline is a result, not an interruption, so nothing is cut. Her say succeeds and takes its place after the declined change, and the Narrator goes on from both. |
| 24 | A run in flight when her leave takes effect (C03-49; C03-52; SP42 finding 11) | In case A Mia's say is refused because she has left. In the same run she then wants to DM you 「我先走了，改天聊」. Her leave reflection has just been triggered, a reflection needs a context with no open tool call, and until it is written she cannot be called. | Follow SP42 finding 11: the reflection reads up to her last complete step at the reading position; the run in flight finishes on the old context, her DM goes out because she is no longer present, and those steps are kept as delivered after Started. "Cannot be called" then means that no new run starts. |
| 25 | A quit reflection cut short by an unplanned exit (D89 33 against D89 part 10, items 10 and 11) | You choose "compact and leave", and the program is killed while Mia's quit reflection is running. D89 33 says a crash does nothing; part 10 lists the quit reflection among those that must finish, and the owner's words there are about a reflection that failed, not one that was cut short. | One rule for every must-finish reflection: the engine retries it at the next open, and if it fails, the notice with retry or rewind appears when she is called. Her context is whole either way, so dropping it would be safe too. |

### Closed in this version

| # | Point | How it closed |
|---|---|---|
| 1 | What disabling does elsewhere | D89 part 10, item 17: v3's recommendation is adopted, now the second table of C03-29. What the contact list shows on her is decided in C11 (item 28). |
| 2 | NPC short memory and the line in the place document | D89 part 10, item 18: it is in the place's document, and the compaction updates what that person knows (C03-27). |
| 3 | Functional characters and "known" | D89 part 10, item 19: a functional character shows her name when first met (C03-26). This also closes C04's conflict K2. |
| 4 | A dead character with the setting off | D89 part 10, item 20: one line in the Narrator's skill text; her DM replies stay a V1 trade-off (C03-29). |
| 5 | The two legacy items REG-M-12 and REG-M-16 | D89 part 10, items 21a and 21b: she looks up only her past and the marks are not needed (C03-53); her context names people as they are in the world (C03-18). |
| 7 | Quitting when one part fails | D89 part 10, item 10: each finished part stands; the world does not go on with a failed reflection, so at the next entry the player retries or rewinds (C03-39, C03-52). |
| 8 | An unfinished leave reflection after the program stopped | D89 part 10, item 11 and second answer: a leave reflection must finish; until then she cannot be called and notices wait; the case is called an unplanned exit (C03-52). The quit reflection in the same situation is open question 25. |
| 12 | Open tasks in the new context | D89 part 10, item 13: the full list goes into every new context (C03-38). |
| 13 | The Narrator's search over all conversations | D89 part 10, items 5 and 22, third answer: it stays, by keyword, with four lines in the Narrator's skill text; the reader agent is V2 (C03-36; the C02 draft). |
| 14 | What x counts, and which setting it is | D89 part 10, item 6 and third answer: x counts the context owner's own tool calls, default 30, and is C11's "recent messages" setting; the run limit of 50 is a second, separate setting (C03-38, C03-41). |
| 15 | Details of the fixed tool list | D89 part 10, items 14a and 14b: the engine suggests compacting when a plugin is installed; three wrong-place refusals do end the run, so v3's recommendation was declined (C03-33, C03-50). |
| 16 | The place query: two forms or three modes | D89 part 10, item 15: three forms (C03-16). |
| 17 | The lines on a model with a smaller window | D89 part 10, item 16: the line is always lower than or equal to the model's window (C03-37). |
| 18 | Whether a notice run of a present character receives the scene | It does: everything inside her horizon that she has not yet received, six sentences in the owner's example (C03-45; hand-over list of 2026-11-07, section 5; SP42 section 1 row 3). |
| 19 | How the answer to a `character_turn` reaches the Narrator | D89 part 9 (2026-11-07), item 6: the call waits for her answer, which is its result (C03-42, C03-22). |
| 20 | When a whisper reaches a character | D89 part 9: in V1 a character whispers only to the player, so the case is gone (C03-46). |
| C04 Q15 | A present character between Ready and the switch | D89 part 10, Q15: her run uses the old context (C03-13). |
| C04 Q16 | The no-reply count against group silence, notices and presence | D89 part 9, item 1: one count per place; notices do not count (C03-44). |
| C04 Q17 | A run that leaves a conversation unanswered | D89 H21: the engine reminds her, and she must answer with "no reply", which counts (C03-48). |
| C04 Q18 | A new player message in a running series | D89 part 9 (2026-11-07), item 9: nothing is cancelled; the stop buttons are the way to stop (C04 section D). |
| C04 Q19 | A task registered in her own scene | D89 part 9, item 10: it reaches her at her leave (C03-45). |

## For the memory-system design

Deferred by the owner (D89 28). What is settled is in the rules above; these details wait.

- How the "last five EVENTs" rule changes now that EVENTs also record chat.
- What happens as the 40K memory cap fills faster.
- The EVENT fields: the name of the field saying where, and which fields a character can query.
- The memory format as a whole (C03-06), and how marking something not used works (C03-01).
- How a reflection writes in detail (D90 b27, b83): what counts as important, what kinds of events change a personality, and the wording and order of reflection prompts (W157, W158, OPEN-02, W204, A01-C24).
- How a character's look-up of her past works in detail (C03-53; the legacy item REG-M-12).
- Functional characters' reflection (D69 G2; D90 b84): until it is designed, they run the same process as every character.

## Research items

- Private content surfacing in groups: the who-hears-you line and C04-D12 are the rules in place; a leak test, proposed in SP36, is planned.
- Scene tools before a character's first scene: whether a character calls say in a DM has not been measured. SP45 proposes a small test with a real provider once the tool names exist; it does not block the decision in C03-33.
- Whispers between two characters: out of V1, kept as a V1-as-research note in `components/C01-principles.draft.md`.
- Whether a neutral context (people named as they are in the world) reduces favouritism towards the player (C03-18).
- One uniform rule for conditional tool availability (D85, primary C12); with one full list this is a rule for when a tool refuses.
- Backend questions such as "the latest reflection wins" may also be put to another model (D83 item 3).

## Related components

"Draft" means that component's `.draft.md` file, where the entries dated 2026-11-13 state the points this document only points to.

| Component | What it shares with C03 | Where the shared points are stated in full |
|---|---|---|
| [C01 principles](C01-principles.v1.md) | Horizon; reflection inputs pinned by ledger position | The V1-as-research note on whispers between two characters is in its draft |
| [C02 Narrator](C02-narrator.v1.md) | Bringing characters in, leaves, NPCs, name tools, whispers | Its draft: leaving through attempt and `set_scene`, which names every character; `/system`; `character_turn` waits; `user_turn` "nothing new"; the Narrator's search; task registration in a scene. K2 stands (C03-43); G5 and K1 change (C03-45, C03-46) |
| [C04 chat](C04-chat.v4.md) | DMs, groups, ticks, contacts, institutions' mail | C04 v4: a present character's group message (B15), delivery one after another, no cancel on a new message, the stop buttons, the chat side of what must be answered and of the no-reply count, section J |
| [C05 tasks and Scheduler](C05-tasks-scheduler.v1.md) | Presence refresh, tasks of a character, check-ins | Its draft: who registers a task and where; a task from her own scene; open tasks in a new context; institutions' mail; the leave notice of functional characters; what is not in V1 |
| [C06 time](C06-time.v1.md) | The clock at quit, time tools | Its draft: the idle pause; A5 as the statement of "takes effect when read" for `set_scene` and tools that move time (C03-51 agrees with it) |
| [C07 map and places](C07-map-places.v1.md) | Places characters may name, the place query | Its draft: the three forms of the place query; functional places |
| [C08 compaction](C08-compaction.v1.md) | Background compaction, Ready, switch | Its draft: the line counts what the player has read; background against forced compaction; failures of two kinds; x and the warning against loops; Q15 |
| [C09 rewind and interruption](C09-rewind-interruption.v1.md) | Reflection jobs, the rewind cut | Its draft: the three kinds and the one test; the rule for unread content; the relationship between tool calls and content; the rewind offered when a reflection keeps failing |
| [C10 GM, MCP, plugins, world creation](C10-gm-mcp-plugins-world.v1.md) | Character creation, enabling | Its draft: the limit for a plugin's calls to an outside service; the suggestion to compact when a plugin is installed |
| [C11 settings and frontend](C11-settings-models-frontend.v1.md) | Settings, the "???" display | Its draft: the quit choice, auto-choose, the price reminder, closing the tab; the settings x, the run limit, the no-reply number, the group round cap, the cache time; what the contact list shows on a disabled character |
| [C12 tool design rules](C12-tool-design-rules.v1.md) | Must-call tools, the full list, refusals | Its draft: refusals of two kinds; three wrong-place refusals end the run; one full list with refusals by situation; "takes effect when read" as a property every tool declares |

