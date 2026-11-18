# C04 — Chat (version 4)

Written 2026-11-13. This is the current design of chat: direct messages (DMs), group chats, the Inbox and the mail of institutions as chat sees them. It replaces `C04-chat.v3.md` for the reader. The base is D89 up to its part 10. Inside D89 a later part wins: part 8 over part 7, part 9 over part 8, each "Part 9 continued" block over the ones before it, part 10 over everything, and inside part 10 "The owner's fifth answer" over "What is settled". This version starts from `C04-chat.v3.md`; `C04-chat.v1.md`, `C04-chat.v2.md` and `C04-chat.v3.md` stay unchanged, and the tables of what changed from v1 to v2 and from v2 to v3 are in v3. Both entries of `C04-chat.draft.md` (2026-11-04, 2026-11-06) are merged here; later owner changes go into that draft file first. Paths are relative to `docs/design-history/`.

The form follows SP50: each section opens with a table of what it decides, parallel rules share one table, what each tool does in each situation is one matrix (section B), sequences are numbered steps, and a concrete case follows the rule it explains. The lettered sections and every rule id of v3 are kept.

## How to read the marks

| Mark | Meaning |
|---|---|
| `ruled` | Ruled in the walkthrough, or decided by the owner in D89 before its part 9. |
| `agreed-draft` | Agreed by the owner later, or a repair that the owner did not object to. Everything from D89 part 9 and part 10 is of this kind. |
| **[reading]** | A reading of what the owner said. It is not the owner's wording, and the owner may correct it. The mark stands in front of the sentence it covers. |
| "SP42 finding 2" and the like | A fix from the specialist review SP42. It is used where the owner has not said otherwise; it is not the owner's wording. |
| **Case** | A concrete example of the rule above it: a time, who does what, what the player sees. |

| Source form | Meaning |
|---|---|
| "D89 12" | Point 12 of D89 part 2. |
| "D89 4C" | Letter C of D89 part 4. |
| "D89 H5" | Item H5 of D89: H1 to H14 are in part 7, H15 to H19 in part 8, H20 and H21 in part 9. |
| "D89 part 9 (2026-11-07)" | The block of part 9 with that date; the four answers of 2026-11-12 and 2026-11-13 are named "second answer", "third answer", "fourth answer". |
| "D89 part 10 item 4" | The owner's answer in part 10 to item 4 of the hand-over list of 2026-11-06, section 3. |
| A bare "H1" to "H8" | A rule of this document, section H. D89's items are always written with "D89" in front. |

## Purpose

Chat is how the player and characters talk by message: DMs between the player and one character, and group chats. Chat is not a separate model conversation. Each character has one harness and one continuous context, and DMs, groups and the scene all go into it. This document covers what belongs to chat in that design: how messages are labelled and delivered, how a run works and what it must answer, which tool works in which situation, group rounds, the one lane per character, ticks, check-ins, meetings as chat sees them, the Inbox with the mail of institutions, and what a compaction means for chat.

## Sections

| Section | What it decides |
|---|---|
| A. One harness, one context | What chat is, the one context, labels and hints, the tool list, delivery records, chat after a rewind. |
| B. How a run works | The tool loop, the chat tools, what starts a run, what must be answered, which tool works where (the matrix), a present character's group message. |
| C. History and queries | What a character and the Narrator can look up. |
| D. Groups | Rounds, silence, a new player message during a series, the round cap, the group stop button. |
| E. One lane per character, and delivery | One run at a time, delivery one after another, messages to a present character, what a run delivers, interruption, notices, the stop button for one character. |
| F. Ticks, silence and "must reply" | What the ticks mean, the setting "must reply", the no-reply count per DM and per group. |
| G. Check-ins | Who may write first, the check-in settings, the check-in pause, what is not in V1. |
| H. Meetings as seen from chat | The meeting tool in chat, its consent windows, who registers a meeting and where, open tasks. |
| I. From chat into a scene | What entering a scene means for chat. |
| J. Inbox, institutions and functional characters | The Inbox, who writes an institution's mail and when, who can look it up. |
| L. Compaction of a character's context | One statement per rule for chat, with the document that states it in full. Letter K is used for the conflicts. |

## Rule ids

Every id of v3 keeps its section and its meaning. No rule was merged or moved. A rule that fell away keeps its id and is not reused.

| Ids | Where they are now |
|---|---|
| A1 to A5, A7 to A18 | Section A, in the table. A8's sequence is the step list under it. |
| A19 | New in this version, section A. |
| B2, B10, B11, B13, B14, B16 | Section B, in the table. B14 also has the table "What arrives, and what it does". |
| B15 | Section B: its row in the table, the matrix "Which tool works where" and the steps "A present character's group message". |
| B17 | New in this version, section B. |
| C1, C2 | Section C. |
| D1 to D14 | Section D. D1's sequence is the step list; D7's eight points are the table "What the group stop button does". |
| E1 to E7 | Section E. E4's sequence is the step list. |
| E8 | New in this version, section E. |
| F1 to F4 | Section F. F1 is also the table of ticks; F4 the table of what counts. |
| G1 to G4 | Section G. |
| G5 | New in this version, section G. |
| H1 to H7 | Section H. |
| H8 | New in this version, section H. |
| I4 | Section I. |
| J1 to J6 | Section J. |
| J7, J8, J9 | New in this version, section J. |
| L1 to L9 | Section L. |
| A6, B1, B3 to B9, B12, I1 to I3 | Removed in v2 (RECAP, the chat restart and the scene-entry package went); see the tables in v3. |
| Q1 to Q19, K1 to K7 | "Closed questions and conflicts"; all are closed. |
| Q20 to Q28 | "Open questions"; new in this version. |
| R1 to R11 | "Research items". |

## What changed from v3

| Rule | What happened | Source |
|---|---|---|
| A3 | Added: characters whisper only to the player in V1. | D89 part 9 |
| A4 | Changed: a run may end with no tool; an unanswered message is repaired by B17. The last resort of v3 (hidden text shown as a flagged message) is Q20. | D89 H20, H21 |
| A8 | Changed: the rebuild keeps what was delivered and read by the chosen time; a cut starts at the first void entry and runs to the end; valid entries after it are delivered again. "Void is always at the end" and "cut by delivery position" are out. | SP42 findings 2 and 17; D89 part 9 (2026-11-12) |
| A9, E1, E4 | Changed: delivery one after another. | D89 part 10 item 4 |
| A10 | Added: one sentence on the time tools. | D89 part 9 (fourth answer) |
| A13, A14 | Added: the hint is on every scene call; text for a character also never says "the User", "human" or "AI". | SP45; D89 part 9; D89 part 10 item 21b |
| A16 | Changed: one full list with refusals by situation; refusals of two kinds; three wrong-place refusals end the run; the engine suggests compacting when a plugin is installed. The example of a leave tool is gone: there is none in V1. | D89 part 9 (second and third answer); D89 part 10 item 14 |
| A19 | New: the three kinds of content, in one sentence with a pointer. | D89 part 9 (second to fourth answer) |
| B2 | Changed: "every run calls at least one scene tool or chat tool" falls away; a run has a limit of 50 tool calls. | D89 H20; D89 part 9 |
| B14 | Changed: a notice requires nothing; a `character_turn` waits for the answer; the table of what arrives. | D89 H20; D89 part 9 (2026-11-07) |
| B15 | Changed: the matrix; the group tool's result waits and her run stops there; what happens at an interruption and at quitting; the message counts at its release. "The tool returns at once" is out. | D89 part 9 (H18 worded; second, third and fourth answer) |
| B16 | Shrunk to one statement with a pointer: V1 whispers go only to the player. | D89 part 9 |
| B17 | New: what must be answered in chat, and the reminder. | D89 H20, H21 |
| C1 | Added: a character looks up only her past. | D89 part 10 item 21a |
| C2 | Confirmed: the Narrator's search stays, by keyword, with four lines in its skill text. | D89 part 10 items 5 and 22, third answer |
| D1 | Changed: a "no reply" recorded by the engine also finishes a member's part in a round. | D89 H21 |
| D2 | Changed: group silence counts towards that group's no-reply count. | D89 part 9 item 1 |
| D3 | Replaced: a new player message cancels nothing. | D89 part 9 (2026-11-07) item 9 |
| D4 | Added: the waiting messages reach her one after another; she decides whether to answer. | D89 part 10 item 4 |
| D7 | Changed in wording: point (4) names the stopped model call; the group stop is the stop of E8 applied to one series. | D89 part 9 (2026-11-07) |
| E2 | Changed: a conversation left unanswered is closed by B17. | D89 H21 |
| E5 | Changed: a run started by a notice receives everything inside her horizon that she has not yet received. | D89 part 6 (the owner's example); the hand-over list of 2026-11-07, section 5; SP42 section 1 row 3 |
| E6 | Shrunk to one statement with a pointer and what it means for chat. "Void content stays at the end" is out. | D89 part 9 (2026-11-12) |
| E7 | Changed: a notice requires nothing; a task from her own scene reaches her at her leave; notices wait while a reflection that must finish is unfinished. | D89 H20; D89 part 9; D89 part 10 |
| E8 | New: the stop button for one character. | D89 part 9 (2026-11-07) |
| F1 | Changed: blue ticks also follow a "no reply" recorded by the engine; one tick while a reflection that must finish is unfinished. | D89 H21; D89 part 10 |
| F2, G2 | Changed: **[reading]** the setting "must reply to every message" covers only what must be answered; with "must write when asked" on, a check-in is a required item. | D89 H20 |
| F4 | Changed: one count for each DM and each group; group silence counts; notices and check-ins do not; the number can be turned off. | D89 part 9 item 1; D89 H20, H21 |
| G3 | Added: "answered" reads the moment the player sent. | SP42 finding 18 |
| G4 | Changed: a check-in requires nothing and is not counted; several held check-ins give one prompt. | D89 H20; SP42 section 5 |
| G5 | New: what is not in V1. | D89 part 10 items 24 and 27b |
| H1 | Changed in wording: the meeting tool is what D89 part 10 calls the task tool. | D89 part 10 item 13 |
| H6 | Changed: the full list in every new context is confirmed; a task from her own scene reaches her at her leave. | D89 part 10 item 13; D89 part 9 item 10 |
| H8 | New: who registers a meeting, and where. | D89 part 10 items 13 and 29 |
| I4 | Added: one sentence on the scene call. | D89 part 9 (2026-11-07) item 6 |
| J2, J3, J5 | Changed: a mail has a due time on the Scheduler; the functional character writes it; the institution is its sender. | D89 part 10 item 24, fifth answer |
| J6 | Confirmed: a functional character shows her name when first met. | D89 part 10 item 19 |
| J7, J8, J9 | New: the mail is written when the Scheduler asks; who can look it up; no check-ins for functional characters. | D89 part 10 items 24 to 26, fifth answer |
| L1 to L9 | Rewritten as one statement each with a pointer. Changed in content: a failed background reflection is cancelled (L2); notices also wait for a leave reflection (L3); x counts her own tool calls (L4); the notice with retry or rewind (L5); quitting with two choices (L8). | D89 part 9 (second to fourth answer); D89 part 10 |
| Q2 to Q7, Q11, Q12, Q15 to Q19 | Closed. | D89 part 9; D89 part 10 |
| K2, K4, K5, K6 | Closed. | D89 part 10 items 19, 17, 28, 29 and L3 |
| Q20 to Q28 | New open questions. | Found while writing |
| R8 | Settled in principle. R4 and R7 changed; R10 and R11 are new. | D89 part 10 |

Unchanged from v3: A1, A2, A5, A7, A11, A12, A15, A17, A18, B10, B11, B13, D5, D6, D8 to D14, E3, F3, G1, H2 to H5, H7, J1, J4.

## Related components

| Component | What it shares with chat |
|---|---|
| [C01 principles](C01-principles.v1.md) | Append-only model contexts, the horizon (视界), "prompts describe". Its draft holds the note on whispers between two characters. |
| [C02 Narrator](C02-narrator.v1.md) and its draft | The scene call and that it waits, the scene tools, `set_scene`, the Narrator's search, the Narrator's task registration, the scene's stop button, `/system`. |
| [C03 characters](C03-characters.v4.md) | The one context, the run, interruption on the character's side, whispers, reflection, lines, "known" and contacts, disabled and functional characters. |
| [C05 tasks and Scheduler](C05-tasks-scheduler.v1.md) and its draft | The meeting tool and its three consent windows, meeting notices, the open-task list, check-ins, the Scheduler item for an institution's mail. |
| [C06 time](C06-time.v1.md) and its draft | Fictional time stamps on messages, the time tools, the idle pause. |
| [C07 map and places](C07-map-places.v1.md) and its draft | Sites and addresses for meetings, institutions attached to places, the place query. |
| [C08 compaction](C08-compaction.v1.md) and its draft | The background process, Ready and the switch, background against forced compaction, failures. |
| [C09 rewind and interruption](C09-rewind-interruption.v1.md) and its draft | The three kinds of content, the rule for unread content, the cut, chat after a rewind. |
| [C10 GM, MCP, plugins](C10-gm-mcp-plugins-world.v1.md) and its draft | Plugin chat tools, the suggestion to compact at install, the GM's and MCP's access to mail. |
| [C11 settings, models, frontend](C11-settings-models-frontend.v1.md) and its draft | Chat settings, ticks, unread markers, alert bars, quitting. |
| [C12 tool design rules](C12-tool-design-rules.v1.md) and its draft | Tool names, refusals of two kinds, the full tool list, "takes effect when read" as a property of a tool. |

## Terms used here

| Term | Meaning |
|---|---|
| Conversation | One DM (the player and one character) or one group chat. The player is a member of every conversation. |
| Harness | The way a model is called: its prompts, its tools and the rules around the call. The engine is designed around two, the Narrator's and the character's. Both are tool loops. |
| Context, fixed part, history | A character's context is her one continuous model conversation. The fixed part starts it: tool list, prompts, memory file, EVENT summaries. History is everything after the fixed part. |
| Run, model call, scene call | A run is one stretch of a character's work: she calls tools, receives results and goes on until she stops calling tools. A model call (also "step") is one request to the model; a run is made of several. A scene call is a `character_turn` from the Narrator. |
| Present | The Narrator has brought the character into the scene. A `set_scene` that removes her takes effect when the player has read it; until then she is still present. |
| Active member | A current member of a group who is not disabled. |
| Label, hint, closing line | The label is the in-world wording on every incoming item that says who, where and by what. The hint is the in-world wording that says what to do with an item, for example which tool answers a DM. The closing line is the short in-world line at the end of what a character receives that says where she is and who hears her. |
| Scene tools, chat tools | Scene tools: say, attempt and whisper, with the values "not speaking" and "doing nothing". Chat tools: the DM tool and the group tool, each with a message or messages, or the value "no reply". The names wait for the naming round. |
| Notice | An item the engine sends to a character, not a message from a person: a check-in, a meeting notice, the outcome of a consent window, a calendar notice or reminder from the Scheduler, the leave notice of a functional character. A notice is real: it is never removed by an interruption. |
| Required item | Something that arrived and must be answered with its own tool: a player's DM, a group message, a `character_turn`. A notice is not one. |
| Place (for the no-reply count) | The scene, one DM or one group. Each has its own count (F4). |
| Delivery, delivery record | A delivery is an item entering a character's context, at the start of a run or after a tool result. The delivery record is the engine's record of what one model call delivered to one character. |
| Lane | The rule that a character has only one run at a time (E1). |
| Reading order, read position | The reading order is the one recorded order in which the player meets everything in the scene. The read position is how far along it the player has read (SP42). |
| Pre-generated content, takes effect when read (读到才生效), real event | The three kinds of everything a model produces or receives (A19). |
| Interruption | The player acts in the scene while content generated ahead of them is still unread. A message sent after the player has read everything is not an interruption. |
| Reflection, EVENT | A reflection is a character's compaction: she reads her own context, rewrites her memory and writes EVENT memory, and her context is then rebuilt shorter. An EVENT is the product of a reflection. |
| Warning line, forced line | The context sizes at which a background reflection starts and at which a character's next call waits for it. |
| Started, Ready, switch | A compaction begins; its results are written and take effect; the model moves to the new context (C08). |
| x | The setting for how much recent material is sent again after a compaction or reflection, default 30, counted in the context owner's own tool calls (L4). |
| Cold call | A call whose context is no longer in the provider's cache, so all of it is paid at the full price. |
| Series, round | The player's group message starts a series; each round delivers new messages to the members, who reply in parallel. |
| Check-in (主动联络提示), check-in pause (联络暂停) | A check-in is the Scheduler asking a character, from time to time, whether she wants to write to the player. The check-in pause is the Scheduler stopping this for one character after the player has left several such DMs unanswered. |
| Scheduler (定时任务) | The engine's chain of timed wake-ups (C05). |
| Consent window | A frontend prompt that asks the player to accept or decline. The three meeting consent windows are "she comes to you" (她来找你), "go now" (立即前往) and "add to tasks" (添加到任务). |
| Alert bar | The bar at the top of a conversation that shows a consent window the player has not answered. |
| Fictional time, ledger, ledger order | The world's clock; the append-only record of everything that happened; the order of commits in it. |
| Setting | A value the player can change in the app. |
| Functional character, institution | A functional character serves a functional place, for example the clerk of an estate agency. An institution is the body such a place belongs to; it is the sender of mail. |
| Unplanned exit | The program stops without the player quitting. The case is described on the software side, whatever happened to the device. |

## Current decisions

### A. One harness, one context

| Id | What holds | Status | Source |
|---|---|---|---|
| A1 | **Chat is a tool-using harness.** A character speaks in chat only through the chat tools (B13). She may send several messages in one run. A malformed call is an error the frontend shows. Plugins can add further chat tools later, for example for sending images. | `ruled` | W46, OPEN-07, W109, D89 H1 |
| A2 | **Chat is only talk.** Characters cannot change world facts in chat; what really happens is resolved in scenes. Tasks and memory are story and character records, not world data. The engine checks this (A16). | `ruled` | W180, LATER-03, D-A06-16 |
| A3 | **No private conversations without the player.** The player is a member of every DM and every group. V1 characters cannot message each other directly, and in V1 a character whispers only to the player (B16). | `ruled` | W140; D89 H11; D89 part 9 |
| A4 | **Text outside the tools is hidden.** Text a character writes outside her tools is not shown to the player. This is the same rule as for the Narrator's text outside `narrate`; scene speech also goes through a tool, so chat and scene share one rule. A run may end with no tool at all when nothing that arrived requires an answer (B17). When a message that requires an answer is left without its tool call, B17 is the repair. Whether hidden text is then also shown as a flagged message, as v3 said, is Q20; until the owner answers, that last resort stays as v3 wrote it. | `agreed-draft` | D-A06-11, W439, D89 11, H20, H21 |
| A5 | **One continuous context.** Each character has one harness and one context. DMs, groups and the scene all go into it, with her own thinking, tool calls and tool results. It starts at her first call and grows run by run until her next compaction (section L). There is no session per conversation and no chat restart: going elsewhere, closing the chat panel, a long pause or a lapsed cache change nothing; a cold call simply costs more. | `ruled` | D89 1, 2 |
| A7 | **Chat keeps running during the Narrator's compaction.** Only scene input waits, and only while a compaction blocks the scene (C08). | `agreed-draft` | D-A06-14 (2), W352, W409 |
| A8 | **Chat after a rewind.** A rewind rebuilds each character's context from her delivery records (A17). An entry stays only if it was delivered at or before the chosen time and the player had read it by then; **[reading]** the second condition applies to what stands in the scene's reading order, since chat messages and notices are real events. A context changes only by appending or by a cut from its end: the cut starts at the first void entry and runs to the end, and an entry after that point that is still valid is delivered again as new input. Void content can therefore lie in the middle of what was delivered; it never stays in a context. What follows the cut goes with its thinking, and the first call after it is a cold call. The steps and two cases are below. | `agreed-draft` | D89 9; SP42 findings 2 and 17, invariants 3 and 4; D89 part 9 (2026-11-12) |
| A9 | **Messages to a busy or a present character.** A player message sent during a character's run enters that run after her next tool result, or starts a new run if she has finished (E1). A message from the player or a group to a present character waits, with one tick, until she has left and her leave reflection is written (E4). The waiting messages of one DM are handed over together, oldest first, each with its fictional time, and she answers them once, with a message or with "no reply" (B17). | `ruled` | W127, W42, D-A06-09 (1), D-A06-22 (2), D89 part 5, H2, H7; D89 part 10 item 4 |
| A10 | **Time in chat.** Every delivered message carries a short fictional time stamp, and models get absolute stamps. A player message needs no extra note of the current time, since every message shows its send time. There are no "3 hours later" separators or other relative-time markers. A time query in chat returns the current fictional time at once (C06). A character may call the time tools that read or calculate; that rule is stated in full in C03 v4. | `ruled` | W402, W437, W371; D89 part 9 (fourth answer) |
| A11 | **A failed model call in chat is retried once, visibly.** The engine retries it once automatically and the frontend shows "retrying". If the retry fails too, the message shows a failure mark and a retry button. A retry keeps everything already complete. | `agreed-draft` | D-A06-09 (4), FE-A06-08, W429 |
| A12 | **No Telegram in V1.** The external-notification question is void; the Telegram engine code is disabled, and deleting it is allowed if it gets in the way. | `ruled` | W170 |
| A13 | **Every incoming item is labelled.** Each item says who, where and by what: 「xx在yy/用zz给你发送了：…」. This covers DMs, groups and third-party plugins. The send tools and the messages state the source: 这是私聊信息、这是群聊信息、这是在场的信息. A DM carries an in-world hint such as 「通讯设备发送来的私聊，用 xx 工具回复」. What reaches her where she is present needs only a prefix, and every such call says: use xx tool for what you say, use attempt for what you do. Labels and hints are never out of character. **[reading]** A group message carries the same kind of hint as a DM, and the "by what" comes from the world's own description of how people communicate (C12 decision 8). | `ruled` | D89 3, 4E; SP45 question 2; D89 part 9 |
| A14 | **A character never learns the word "scene".** No text a character sees may use it: tool descriptions, refusals, prefixes, reminders, reflection prompts, field names. Such text also never says "the User", "human" or "AI": it names people as they are in the world, and it uses in-world words such as the place and who is there. | `ruled` | D89 4; D89 part 10 item 21b |
| A15 | **Each item keeps its conversation, with a closing line.** A run can receive items of several conversations (B14). **[reading]** There is no folding: each item stays its own entry with its own label and ends with a short in-world line saying where she is and who hears her. This line and the labels are one mechanism. | `agreed-draft` | D89 5, H2 |
| A16 | **One full tool list; a tool is refused where it does not fit.** One list serves chat, the scene and reflection. It is fixed for the stretch between two compactions of that character and identical in the reflection, so that the reflection reads the cache. The scene tools are in it from her first call, described as not for DMs. Which call works depends on her situation at the moment of the call; the matrix in section B shows it. A refusal is one of two kinds, a real cause or a limitation, and three wrong-place refusals end the run, which the frontend shows with retry and an offered rewind; these rules are stated in full in C03 v4 (C03-33, C03-34) and in the C12 draft (2026-11-13). Changes to the list by a plugin or a setting wait for that character's next compaction, and when a plugin is installed the engine suggests compacting now (C10 draft). The memory-note tool is gone: reflection reads the raw text. | `agreed-draft` | D89 6, 7; SP45; D89 part 9 (third answer); D89 part 10 item 14 |
| A17 | **Delivery records.** The engine records a delivery event per character per model call, and rebuilds a character's context from these, not from commit order. | `agreed-draft` | D89 9 |
| A18 | **A player's edit.** A player's edit to a character rebuilds her context on her next call. New memory arrives through the compaction switch or as an appended entry. | `agreed-draft` | D89 10 |
| A19 | **The three kinds of content.** Everything a model produces or receives is pre-generated content (it has not happened until the player has read it), a call that takes effect when read, or a real event (never removed, sent again after an interruption). For chat: the player's messages and all notices are real events, a present character's group message takes effect when read (B15), and no chat tool takes a real effect ahead of the player. The definition, its one test and the relationship between tool calls and content are stated in full in the C09 and C12 drafts (2026-11-13). | `agreed-draft` | D89 part 9 (second to fourth answer) |

**How a rewind rebuilds a character's context (A8)**

1. The engine takes the character's delivery records up to the chosen time.
2. The engine finds the first void entry: scene content that the player had not read by the chosen time, or anything generated from such content, her own tool calls included.
3. The engine cuts her context from that entry to its end. Nothing in the middle of a context is ever changed, so every provider only sees a context that got shorter at its end.
4. The engine delivers again, as new input, every entry behind the cut point that is still valid: a sentence the player had read, a notice that had fired, a message that had been delivered. In the new world no model call starts before the player's first input (SP42 invariant 11), so this happens after it.
5. The character's thinking after the cut is gone, and her first call is a cold call.

The same cut is made at an interruption (E6).

**Case (A8), void in the middle.** Mia has received the Narrator's sentences up to 6 and says a line. In the reading order her line takes its place after sentence 8. A scene call then delivers sentences 7 and 8 to her. Her context reads 6, her line, 7, 8; the player's reading order is 6, 7, 8, her line. The player rewinds to the moment they had read sentence 7. Her line is void, but sentence 7, which is valid, sits behind it. The engine cuts her line, 7 and 8, and delivers sentence 7 again.

**Case (A8), delivered but not yet read.** The player rewinds to 14:50. Mia received a sentence at 14:49 that the player read only at 14:51. A cut "by delivery position" would keep it. It is not in her rebuilt context, because the player had not read it by 14:50.

### B. How a run works

| Id | What holds | Status | Source |
|---|---|---|---|
| B2 | **A run is a tool loop.** A character's run works like a coding agent's: she calls tools, receives results and goes on until she stops calling tools. No tool ends a run. What a run must answer follows only from what arrived (B17); **[reading]** a run started by a notice may end with no tool at all. A run is limited to 50 tool calls, like the Narrator's. The run as a whole is stated in full in C03 v4 (C03-41). The tools' names must not look out of character (not `user_turn`); they are named with the tool-design rules (C12). | `ruled` | D89 H1, H20; D89 part 9 (limits); D89 4D; W109, W206 |
| B10 | **The optional "hoped reply" (DMs only).** In a DM, the DM tool may carry what the character hopes the player's character does next. The frontend shows it as a suggestion above the chat input; a tap fills it into the input, where it can be edited. There is no double-space shortcut. The group tool carries no hoped reply (V1 trade-off). | `ruled` | W110, W137, W206, D89 8 |
| B11 | **Positive wording, no messenger note.** The chat prompt does not say "you are in a chat app and cannot change the world". The reflection and EVENT tool descriptions say, in a positive way, "record the actual content of the conversation, not the features of the chat interface" (exact wording later, C12). A note about the messenger harness must never enter memory. | `ruled` | W186, LATER-03 |
| B13 | **The chat tools.** There are two: the DM tool and the group tool. Each takes a message or messages, or the value "no reply". Neither writes a summary and neither ends the run. Ticks, read marks and the end of a round rest on them (F1, E2, D1). The DM tool goes to the player, the group tool to a group the character belongs to; V1 characters cannot message each other directly. Who may write first is in G1. | `ruled` | D89 H5, H11, 4D |
| B14 | **What starts a run and what enters it.** An item that reaches a character with no run starts one; an item that reaches a running character enters after her next tool result. The table "What arrives, and what it does" gives each kind. The Narrator and a character generate at the same time. A `character_turn` waits for the character's answer and must be answered with a scene tool; she may also act on her own in that run (C03 v4 and the C02 draft state this in full). **[reading]** An item that arrives when her run has made its last step, with no tool result left to follow, starts a new run. **[reading]** If a run ends with a `character_turn` unanswered after the reminder, the engine records "not speaking" and "doing nothing", so that the Narrator does not wait for ever. | `ruled` | D89 H2, H3, H4, H20, H21; D89 part 9 (2026-11-07) item 6 |
| B15 | **Which tools work where.** Where the character is at the moment of the tool call decides. The matrix "Which tool works where" gives each tool in each situation. Say, attempt and the chat tools of a character who is not present are sent at once. On a character's side only two calls wait for the player: a present character's group message (the steps below), and a scene tool called while an unread `set_scene` that removes her is ahead (C03 v4 states that case in full). | `ruled` | D89 part 8, H18; D89 part 9 (H18 worded; second, third and fourth answer) |
| B16 | **Whispers by characters.** In V1 a character can whisper only to the player. A whisper is a scene tool of its own, everyone present sees that it happened and not what was said, and it is not chat: it has no ticks. The rule is stated in full in C03 v4 (C03-46). Whispers between two characters are a V1-as-research note in `components/C01-principles.draft.md`. | `ruled` | D89 H15, H16, H17; D89 part 9 |
| B17 | **What must be answered in chat.** A requirement comes only from what arrived. A DM from the player must be answered with the DM tool, a group message with the group tool; the answer is a message or "no reply". Every such message carries the hint that names its tool (A13). A notice requires nothing: she knows it and need not call any tool, in chat or where she is present. **[reading]** A check-in is a notice, so it requires nothing. **[reading]** The requirement is one answer for each conversation in each delivery, not one for each message. If a run leaves a required conversation unanswered, the engine reminds her and she must call that tool with "no reply"; this counts towards that conversation's no-reply count (F4). **[reading]** The reminder names the conversation in in-world words. **[reading]** If she ignores the reminder, the engine records "no reply" for that conversation and counts it; the messages then count as read (E2) and her part in a round is finished (D1). What a `character_turn` requires, and the run as a whole, is in C03 v4. | `agreed-draft` | D89 H20, H21 |

**What arrives, and what it does (B14)**

| What arrives | If she is not present | If she is present | What it requires of her |
|---|---|---|---|
| A DM from the player | It starts a run, or enters her running run after her next tool result. | It waits until she has left and her leave reflection is written (E4). | The DM tool, with a message or "no reply" (B17). |
| A group message, from the player or handed over with a round | It starts a run, or enters her running run after her next tool result. | It waits until she has left and her leave reflection is written (E4, D4). | The group tool, with a message or "no reply" (B17). |
| A reply of another member inside the same round | It does not enter her running run; it is handed over with the next round (D1). | It waits until she has left (D4). | The group tool, when it is handed over. |
| A notice other than a check-in: the outcome of a consent window, a meeting notice, a calendar notice, a reminder | It starts a run, or enters her running run after her next tool result. | The same: it is not held (E7). | Nothing. |
| A check-in | It starts a run, or enters her running run after her next tool result. | It stays held and is judged again at her leave (G4). | Nothing, unless the setting "characters must write when asked" is on (G2). |
| A `character_turn` from the Narrator | It cannot arrive: the Narrator can call only a present character (C02). | It starts a run, or enters her running run after her next tool result; the Narrator waits for her answer. | A scene tool; "not speaking" and "doing nothing" count (C03 v4). |

**A run of a character who is not present, step by step (B2, B14, B17)**

1. The player sends Mia a DM at 18:05. It shows one tick.
2. The engine delivers it with its label, its hint, its time and the closing line, and starts her run. The message shows grey double ticks and "typing…".
3. Mia calls tools as she needs them, for example the chat history query, and receives each result.
4. The engine lets whatever has arrived meanwhile enter after that tool result: a second DM, a group message, a notice.
5. Mia calls the DM tool with her message or with "no reply". Her message is shown to the player at once, and the DM's ticks turn blue.
6. Mia stops calling tools. The run ends.
7. If a required conversation is still unanswered, the engine reminds her once; she calls that tool with "no reply", or the engine records it (B17).

**Case (B17).** The player's DM of 18:05 starts Mia's run; a group message of 18:06 enters it after her first tool result. She answers the DM and stops. The engine reminds her that the group's message is still open. She calls the group tool with "no reply": the group message's ticks turn blue for her, her part in the round is finished, and her count in that group goes up by one. Had a meeting notice entered the same run, nothing would be asked of her for it.

**Which tool works where (B15)**

"Works" means the call succeeds and its result returns at once. A refusal never uses the word "scene" (A14).

| Tool | She is not present | She is present, and the player has read everything delivered to her | She is present, and something delivered to her is still unread by the player |
|---|---|---|---|
| DM tool, with a message | Works: the message is shown to the player at once. | Refused. This is a limitation, so the reason is one that makes sense in the world: 「你现在和他们在一起，当面说就好」. | Refused, with the same sentence. |
| DM tool, with "no reply" | Works. | **[reading]** Works, so that a DM which entered her run before she became present can be closed (Q22). | **[reading]** Works. |
| Group tool, with a message | Works: the message goes out at once, into the group's open series or as the start of a new one (E3). | Works: the message goes out at once. There is rarely a need, and the tool's description says what it is for. | Waits: the result returns when the player has read the last item delivered to her, and her run stops there meanwhile. It is void if the player interrupts first (steps below). |
| Group tool, with "no reply" | Works. | **[reading]** Works; it sends nothing. | **[reading]** Works; it sends nothing. |
| Say, attempt | Refused with the real reason and a reminder to use the chat tools. Draft wording: 「你现在不在他们身边，他们听不到。要联系他们，用 xx 工具发消息。」 | Works: sent at once. | Works: sent at once. They never wait for the player, with one exception: if an unread `set_scene` that removes her is ahead, the call waits, and it is refused with its cause if she has left (C03 v4). |
| Whisper (in V1 only to the player) | Refused like say. | Works (C03 v4, C03-46). | Works like say (C03 v4). |
| Meeting tool (H1, H8) | Works: it returns at once and the consent window is shown. | Refused, with a reminder to use attempt and to give the details there. | Refused in the same way. |
| Look-up tools: the chat history query, the place query, the time tools that read or calculate, the travel-time tool | Works. | **[reading]** Works; these tools only read (C03 v4). | **[reading]** Works. |
| Mail tools of a functional character (J7) | Works in the run that her leave notice starts, to register the item, and when the Scheduler asks, to write the mail. | Not settled (Q26). | Not settled (Q26). |
| Reflection tools | Refused outside a reflection, with the reason. | Refused outside a reflection, with the reason. | Refused outside a reflection, with the reason. |

**A present character's group message, step by step (B15)**

1. The player is reading sentence 3 of a round. At 15:00 Mia's reminder, a notice, starts her run; the run delivers sentences 4 to 6, which are inside her horizon (E5).
2. Mia calls the group tool with 「刚才的话对不起」 for the weekend group.
3. The engine keeps the call in its place but does not return its result. Mia's run stops there. Nobody sees the message: not the player, not the other members. **[reading]** A `character_turn` that reaches her now enters after that result, so the Narrator waits with her.
4. If the player reads sentence 6, the last item delivered to her: the result returns and her run goes on. The message goes out to the player and to the other members, and it counts from this moment, for its time stamp and for a rewind (SP42 finding 4). It triggers replies like any group message. Ren's reply waits for Mia until she has left (E4): **[reading]** her own message releases nothing that waits for her.
5. If the player interrupts at sentence 3 instead: the call is void and is cut with the end of her context (E6, A8). Nobody ever sees the message, and Mia does not know she wrote it.
6. If the player quits before reading on: the result is not worked out at the exit. With "leave directly", the engine goes on as normal when the player is back, and the result returns once they have read sentence 6. **[reading]** With "compact and leave", the quit is treated as an interruption at the player's reading position (L8), so the call is void as in step 5.

With nothing unread ahead of her, step 3 does not happen: the result returns at once and the message goes out at once.

### C. History and queries

| Id | What holds | Status | Source |
|---|---|---|---|
| C1 | **The chat history query.** A character can search, by keywords, the conversations she took part in (a group only for the time she was a member). She may search several words. Up to 20 results are returned, ranked by the number of keywords matched, newest first on ties, each with its fictional time; she may page on, up to the shared setting "max read at once" (default 100). The result says that "not found" is a fine answer. Results stay in her context until her next compaction and do not become memory unless a reflection writes them. They are not stored again as ledger entries. **[reading]** The delivery record keeps them, because a rebuild must be exact. A character can always query her chat records in their original text, within her horizon. She looks up only her past: her present is in her context, and memories are made only from valid content. **[reading]** A query does not return a message that still waits for her (E4). Character prompts say, in substance: "if you do not know, look it up instead of inventing". | `ruled` | W111, W146, W124, W130, D-A06-18 (1); D89 part 10 item 21a |
| C2 | **The Narrator may search all conversations.** The Narrator's query tool covers every conversation, with a result cap. It searches by keyword, as a coding agent does, never in bulk, and only when a factual error could result. The four lines of its skill text are stated in full in the C02 draft (2026-11-13). Nothing from chat is pushed to the Narrator (I4). The reader agent, a small fast model that would read for it, is V2. | `ruled` | W147, W140; D89 part 10 items 5 and 22, third answer |

### D. Groups: delivery in rounds, silence and the stop button

| Id | What holds | Status | Source |
|---|---|---|---|
| D1 | **"Send to all" in rounds.** The player's group message goes to every active member who is not present, and their replies are handed on round by round until a round brings no reply or the round cap is reached. The steps are below. **[reading]** A reply of a round does not enter another member's running run (B14): it is handed over with the next round, because the cap counts rounds. | `agreed-draft` | D-A06-12 (1)–(3), SP22-rec-B2, SP22-Q-AB1, D89 part 5, H11, H21 |
| D2 | **Each character decides herself whether to reply.** Members know who is in the group. Replying and not replying are both the group tool; silence is its "no reply" value. A member who stays silent counts as having read the messages. Her silence counts towards her no-reply count in that group (F4). | `agreed-draft` | W154, D-A06-10, D-A06-12 (4), W203, D89 4D; D89 part 9 item 1 |
| D3 | **A new player message cancels nothing.** When the player sends another message into a group while members are still writing, every running run goes on and its answer goes out. The new message enters each running run after her next tool result and reaches every other active member who is not present at once. Only the order of arrival differs; this is part of the game. **[reading]** The owner said this for the scene, where the Narrator calls `character_turn` as usual after the player's turn; it is applied to a group here. **[reading]** The new message starts a new series, so the round count starts again (Q28). The ways to stop are the group stop button (D7) and the stop button for one character (E8). | `agreed-draft` | D89 part 9 (2026-11-07) item 9 |
| D4 | **A present member catches up after her leave.** A present member receives the group's messages after her leave, once her leave reflection is written (E4), one conversation after another (E1), and she decides then whether to answer. Rounds do not wait for her and she is not called in them. A returning member's reply opens a new series under the same cap. A stop (D7) is not a mute: a member returning from a scene still catches up. | `ruled` | D89 part 5, H7, D-A06-12 (6), D-A06-23 (9), W52, W42, W139; D89 part 10 item 4 |
| D5 | **Unread messages and the backlog.** The engine records, for each member, what has been delivered to her. Messages a member has not received at the cap, the last round's replies for example, wait for her next run; no run is started only for them. Messages waiting for a present member do start a run, after her leave reflection (E4). **[reading]** A backlog larger than "max read at once" (100), for example after a long scene or when a disabled member is enabled, is delivered up to that number; older messages are marked skipped and stay reachable by the query. | `agreed-draft` | W136, W139, D-A06-21, SP36 section 7, D89 part 5 |
| D6 | **A group invitation starts a series.** When the player invites a known character into a group, a series starts. | `agreed-draft` | D-A06-12 (7), W255 (4) |
| D7 | **The round cap and the group stop button.** The round cap is a setting, default 3, hard maximum 20. While a series runs, the frontend shows that characters are still talking, with a stop button next to that indicator. The stop ends every run started for that series and starts no new round. The table "What the group stop button does" gives each effect. | `agreed-draft` | D89 H11, D-A06-23, FE-A06-36, FE-A06-17, FE-A06-18, D61-T18, SP22-rec-B2 |
| D8 | **Group prompts and the recipients filter.** The fixed part holds one descriptive paragraph on group etiquette, for example "in a group, usually one or two people answer a message; when it is meant for someone else, or you have nothing to add, letting it pass is natural". **[reading]** The member list is in the closing line, not in the fixed part, because one fixed part serves every conversation. A group call also carries one truthful line: the message reached N members at the same moment, and their answers, if any, appear after yours. The delivery code keeps a "recipients" filter with the default "every active member", so that a name-mention filter or a decider can be added later without changing the round loop. | `agreed-draft` | D-A06-24, SP22-rec-etiquette-filter, SP36 section 7 |
| D9 | **A new meeting proposal gets its answers.** If a series reaches the cap while some members have not stated a position on a meeting proposal made in that series, one extra round runs past the cap, delivered only to those of them who are not present; they may join, decline with a reason, or stay silent. The limit "at most one extra round per series" is research item R1. | `agreed-draft` | D-A06-12 (9), W184 |
| D10 | **The group meeting consent window.** The group's meeting consent window can be pressed only once every member called in that round has finished; a member whose run was stopped counts as finished. It then shows the final participants (an instant hover list on 「参与」). | `agreed-draft` | D-A06-08; C05 |
| D11 | **No group decider in V1.** The group decider (a fast model that picked who should answer), its setup choice and hint text, the forced send after 5 misses and the miss counter for each member are not in V1. They move to a later version as candidates for the recipients filter (D8). Recorded upgrade paths: "A+" (the decider may answer "the player" and pick at most K others, starved members first) or a code-only name-mention filter. | `agreed-draft` | D-A06-13, W182, W266, W154, W135, SP22-rec-A-plus |
| D12 | **DM content in groups.** The group prompt carries a horizon line, for example "what you discussed in DMs is private between you and {player character}; you decide yourself whether to say it in the group". | `ruled` | W131 |
| D13 | **Group notifications.** New group messages raise a notification and the frontend shows unread markers. Typing status is shown only when the panel is open. A view of who has read a message, member by member, is V2. | `agreed-draft` | W52, D-A06-09 (3) |
| D14 | **Group replies voided by a rewind are triggered again.** A member whose reply or silence is stamped after the chosen time is void and is triggered again after the player's first input, under the same round cap. A reply or silence stamped at or before the chosen time stays, and that member is not triggered again. If the first input is a message in that group, it starts a new series (D3) and the void members receive it there. Silence is a tool call and a record with its own time (D2). This corrects C09-16. | `ruled` | C04 draft 2026-11-04 |

**A series, step by step (D1)**

1. The player sends a group message, or invites a known character into the group (D6). A series starts.
2. Round 1: the engine delivers the message at once to every active member who is not present. They run in parallel, and each sees only the messages before the round. The call carries the line of D8.
3. Each member answers with the group tool: a message or "no reply". A member's part in the round is finished when she has called the group tool, when the engine has recorded "no reply" for her (B17), when her run has ended, or when it was stopped (D7).
4. The round ends when every member called in it has finished.
5. Round k+1: the engine calls again every such member who has at least one new message that is not her own. She receives all replies of round k at once, in ledger order, each with its time. Replies that arrive at the same moment are shown and passed on in ledger order.
6. The series ends when a round brings no reply, or at the round cap (D7), with at most the one extra round of D9.
7. A present member is not called in any round; she catches up after her leave (D4).

**Case (D3).** In the weekend group Lin is writing an answer when the player sends 「等等，我说错了」. Lin's answer goes out as she wrote it. The new message enters her run after her next tool result; she sees it then and may answer again. Nothing was cancelled. To stop Lin, the player presses the group's stop button or Lin's own.

**What the group stop button does (D7)**

| Point | What happens |
|---|---|
| (1) Cap and indicator | The round cap is a setting, default 3, hard maximum 20. While a series runs, the frontend shows that characters are still talking, with the stop button next to that indicator. |
| (2) What stops | The stop ends every run started for this group's series at once. Runs already finished are kept. No new round starts, and the extra meeting round (D9) does not run. **[reading]** A DM that had entered a stopped run and was not yet answered counts as undelivered and starts its own run (E5). A run that something else started and that this series' message entered goes on, but the group tool is refused in it for this series. Scene calls are not touched. **[reading]** For each stopped run this is the stop of E8. |
| (3) Kept and discarded | Kept: every message and tool call committed before the stop, for example a meeting proposal and its consent window. Discarded: everything uncommitted (thinking, text, a half-written tool call); it never enters any model's history, the chat history or memory, and is kept only in diagnostics with its cost. |
| (4) The next run | **[reading]** What the stopped model call carried stays undelivered (E5); what earlier steps of that run delivered and answered stays. The member's next run in this group carries one neutral line: 「你在这个群里的上一轮发言在结束前被停止了；下面这些消息你还没有回复。」 (i18n). |
| (5) The lane afterwards | The lane runs on: a DM that was in a stopped run starts its own run; check-ins and engine notices continue as usual. |
| (6) What the player sees | "Typing…" and "still talking" disappear at once. A stop is not a failure, so there is no failure mark. Half-written messages are removed. If the stop catches round 1, the player's message shows one tick for the stopped members until they have answered in this group again. |
| (7) The meeting consent window | A stopped member counts as finished for the group meeting consent window (D10). |
| (8) The ledger | The ledger gets one stop event (actor: the player; group, series, round). Each stopped run closes as "cancelled by the stop" with the stop as its cause. The stop point is a landing point for a rewind (C09). |

### E. One lane per character, and delivery

| Id | What holds | Status | Source |
|---|---|---|---|
| E1 | **One run at a time, and delivery one after another.** A character has at most one run at a time across everything she does: DMs, groups, check-ins, notices and scene calls, because one context can run only one model call at a time. Delivery is one after another: an item reaches her, and the next one enters after her tool call, or starts a new run after she has finished, as Scheduler items do. So nothing waits for a whole run to end, and no kind of call goes first. **[reading]** The unit is one conversation's waiting messages: they are handed over together (A9), and the next conversation follows; the oldest waiting message decides which conversation is first (Q21). A running background reflection does not hold the lane (L3). Accepted cost: a DM or a scene call may wait about one model call for the next tool result; a DM shows one tick until it enters. | `agreed-draft` | D-A06-22 (1)–(3), (7), SP22-R1-R2-R4-R5-R6, SP22-Q-AB2, D61-T17, FE-A06-44, D89 22, H2, H3, H4; D89 part 10 item 4 |
| E2 | **Read means "that conversation has been answered".** A conversation's messages count as read when the character has called a chat tool for it, with a message or with "no reply", or when the engine has recorded "no reply" for it (B17). | `agreed-draft` | D-A06-22 (5), D89 H5, H21, 4D |
| E3 | **Posting into another conversation.** The DM tool goes to the DM with the player; the group tool has a `conversation` field, which names the group. **[reading]** A character may post into a group in any run; no chat tool ends the run. A post into a group from another conversation is an ordinary group message in that group's open series, or opens a new series under the cap. A present character's post follows B15. | `agreed-draft` | D-A06-22 (6), SP22-rec-conversation-field, SP36 section 7, D89 H1 |
| E4 | **A message to a present character waits until her leave.** A DM or a group message from the player or a group to a present character is queued; she receives it after she has left and her leave reflection is written, and it shows one tick while it waits. To anyone else a message is sent at once (B14). The Narrator does not see the message (I4). At her leave the waiting conversations reach her one after another (E1), each item with its own label and time (A15), and she decides for each whether to answer with a message or with "no reply". **[reading]** A message sent during the leave reflection waits with them, so that nothing overtakes the older ones. **[reading]** A message not yet delivered when she becomes present waits; one already in her running run stays there. A notice is not such a message (E7). The steps are below. Upgrade path, not V1: SP41's "wait for the reader" changes only the moment of release. | `ruled` | D89 part 5, H7, C02 K2; D89 part 10 item 4 |
| E5 | **What a run delivers.** A present character receives what is inside her horizon only when she is called or when a notice starts her run. Every scene call, and every run started by a notice, delivers everything inside her horizon that she has not yet received, in reading order, whether the player has read it or not, and then what the call or the notice itself carries. Messages that wait for her leave (E4) are not part of it. A cancelled or failed model call delivers nothing; what it carried goes with the next run. | `ruled` | D89 13, 14; D89 part 6 (the owner's example); SP42 section 1 row 3; the hand-over list of 2026-11-07, section 5 |
| E6 | **After an interruption.** When the player interrupts a scene, everything they have not read is removed from a present character's context together with everything generated from it, her own tool calls included; notices are real and are sent again; the scene's content reaches her again at the Narrator's next call. This is stated in full in C03 v4 (C03-40) and in the C09 draft (2026-11-13). For chat it means four things. Her own group message whose result still waits is void (B15). Messages waiting for her leave are not touched (E4). Nothing a present character sent to chat is ever taken back, because her DM tool is refused and her group message waits for the reader. The cut runs from the first void entry to the end of her context (A8). A new player message that is not an interruption cuts nothing (D3). | `ruled` | D89 H8; D89 part 9 (2026-11-12, second and third answer) |
| E7 | **Notices reach a present character.** A calendar notice or other notice to a present character is not held: it starts a run if none is running, and it requires nothing of her (B17). She may act on it with a scene tool or the group tool, or let it pass. Check-ins stay held while she is present and are judged again at her leave (G4). **[reading]** The outcomes of consent windows and meeting notices go the same way as other notices, as chat items, never as scene content. **[reading]** Scheduler items that act on a character instead of speaking to her, presence refresh for example, stay held as in C02 G5, because they would move someone the player is sitting with. A task that the Narrator registers in the scene she is in brings no notice then: it is already in her context, and it reaches her at her leave (H6). While a reflection of hers that must finish is unfinished, notices to her wait (L3). | `ruled` | D89 H3, H10, H19, H20; D89 part 9 item 10; D89 part 10 |
| E8 | **The stop button for one character.** The frontend gets a stop button for one character (a to-do, FE-N-27). It stops only that character's generation, as interrupting the Narrator does: her thinking and the unfinished step are dropped, tool calls she already made stay valid, so a message already sent stays sent, and later notices and messages still reach her and start runs as usual. It is not a mute and not a failure. The scene's own stop button stops the Narrator's calls, and characters are still called unless the stop is forced (C02 draft 2026-11-13). **[reading]** What the stopped step carried and she had not answered stays unanswered at one tick, and nothing restarts by itself (Q23). | `agreed-draft` | D89 part 9 (2026-11-07) |

**From a DM to a present character to its delivery, step by step (E4)**

1. At 18:05 the player sends Mia a DM while she sits with them in the café. The frontend shows one tick and a hint such as 「她现在和你在一起，离开后才会看到」 (FE-N-11).
2. The engine queues the message. Mia does not receive it and the Narrator does not see it.
3. At 18:20 the player sends a second DM, and at 18:30 Ren posts in the weekend group. Both wait in the same way.
4. At 18:40 the player reads the `set_scene` that removes Mia. Her leave takes effect (C03 v4).
5. The engine runs her leave reflection. It must finish: until it is written she cannot be called, and messages and notices to her wait (L3).
6. At 18:43 the reflection is written and she has her new context (L4). The engine delivers the two DMs together, oldest first, each with its time, and her run starts. The ticks turn grey.
7. Mia answers the DM with the DM tool: a message or "no reply".
8. After that tool call the engine lets the group's waiting messages enter. She answers them with the group tool, a message or "no reply"; a message of hers opens a new series (D4).

**Case (E5).** The Narrator has written six sentences and the player has read three when Mia's 15:00 reminder starts a run. She receives sentences 4 to 6 and then the reminder, and she says 「我得走了」 knowing what was just said. If the player interrupts at sentence 3, sentences 4 to 6 and her line are cut from her context, and the reminder is sent to her again (E6).

**Case (E8).** The player asks Mia in a DM where she is, and she starts on a long answer after looking up the place. The player presses her stop button. Her look-up stays in her context; the half-written answer is dropped and never shown. At 19:00 a meeting notice reaches her and starts a run as usual.

### F. Ticks, silence and "must reply"

| Id | What holds | Status | Source |
|---|---|---|---|
| F1 | **Ticks.** In DMs and groups the ticks on the player's message say how far it has got; the table "What the ticks mean" gives each state. In a group, the player's message turns blue once every active member has answered; a present member counts once she has caught up; a member disabled while the message waits stops counting. A message to a disabled character stays at one tick and arrives with its own time if she is enabled again (C03 v4 states disabling in full). The engine uses one positively written predicate for "counts for the group tick". | `agreed-draft` | D-A06-09 (2)–(3), FE-A06-34, D89 part 5, H5, H21, 4D; D89 part 10 item 17 |
| F2 | **Characters may leave messages unanswered.** Not replying is the chat tools' "no reply" value. The setting "characters must reply to every message" is off by default. When it is on, the engine refuses "no reply" with a reason wherever an answer is required: for the player's messages and for messages that waited. **[reading]** v3 also listed the outcomes of consent windows and meeting notices; since a notice requires nothing (B17), the setting no longer covers them (Q27). When a character has left more than 3 of the player's messages in a row unanswered, the frontend shows an explainer once (a persistent alert that characters may choose not to reply, with "More"; the close button fades in after 3 s, so that the explanation is read once); only while the setting is off. | `agreed-draft` | D-A06-10, FE-A06-25; D89 H20 |
| F3 | **A message is "seen" only when actually seen.** A message counts as seen only when it was shown in an open, focused chat panel; one that arrives as the panel closes stays unread, and the unread indicator shows inside a scene too (C11). | `agreed-draft` | D43-src-6-unread, FE-A06-28, FE-A06-29 |
| F4 | **The no-reply count.** The engine counts "no reply" in a row separately for each place: the scene, each DM, each group. The number is one setting, default **10**; the player can change it and can turn it off. When a character reaches it in one place, the engine tells her, and **[reading]** it refuses her further "no reply" calls there, as D89 part 7 said (the owner's later answer names only the reminder). The count is computed on the spot from the record and never stored, so a rewind gives the right value. At the limit a real message is always accepted. The table "What counts" gives the DM and the group; the scene's count is stated in C03 v4 (C03-44). | `agreed-draft` | D89 H12; D89 part 9 item 1; D89 H20, H21; SP42 invariants 12 and 13 |

**What the ticks mean (F1)**

| What the player sees | What it means |
|---|---|
| One tick | The message is not yet handed to the character. Either it waits for the next tool result of her run, or she is at her forced line and her reflection is being written, or she is present and the message waits for her leave, or a reflection of hers that must finish is unfinished (L3), or she is disabled. |
| Grey double ticks and "typing…" | The message has entered a run. |
| Blue double ticks | The character has answered that conversation with a chat tool, with or without a message, or the engine has recorded "no reply" for it (B17). |
| A failure mark with a retry button | The run failed (A11). |
| Back to one tick | The run that held the message was stopped, cancelled or void. |

**What counts towards the no-reply count (F4)**

| Place | What adds one | What sets it back to zero | What does not count |
|---|---|---|---|
| One DM | Each time she answers the player's messages in that DM with "no reply": her own call, the call after the reminder, or the "no reply" the engine records (B17). | **[reading]** A message she sends in that DM. | A check-in she lets pass, and every other notice: they require nothing. |
| One group | **[reading]** Each time she is called for that group, in round 1 or a later round, and answers "no reply"; one for each call, not one for each message handed over. | **[reading]** A message she posts in that group, from whatever run. | Notices about that group's meetings. Rounds she was not called in because she was present. |
| The scene | Stated in C03 v4: scene tool calls that are all "no reply". | Stated in C03 v4. | Stated in C03 v4. |

**Case (F4).** Mia is in a group of five where usually one or two answer (D8). She lets ten calls in a row pass with "no reply". At the tenth the engine tells her so. At her next call in that group "no reply" is refused, and she has to post something; her count there is then zero again. Her count in the DM with the player is not touched. A rewind to just after her seventh silence gives seven. If the player finds this too talkative, they raise the number or turn it off.

### G. Check-ins and the check-in pause

| Id | What holds | Status | Source |
|---|---|---|---|
| G1 | **Who may write first.** Only characters the player knows may DM the player first or appear in the Feed (the "known" relation, C03). A DM of her own is an opportunity for the character, not a duty. Functional characters never contact the player first (J5). | `agreed-draft` | D-A06-15 (1)–(2), D69-G2 |
| G2 | **The check-in settings.** "The engine asks characters to write to you from time to time" (check-ins), default **on**, with its interval as the check-in cadence setting. "Characters must write when asked", default **off**, available only while check-ins are on; when it is on, the engine refuses "no reply" on a check-in with a reason. **[reading]** With that setting on, a check-in is a required item like a DM (Q27). | `agreed-draft` | D-A06-15 (3), D61-V-check-in-prompt |
| G3 | **The check-in pause.** When a character's DMs written after check-ins have gone unanswered by the player N times in a row (a setting, default 3, minimum 1, available only while check-ins are on), the Scheduler stops giving that character check-ins until the player writes to her in that DM, so that she does not keep writing into silence. "Answered" and "lifts the pause" read the moment the player sent the message, not the moment it is delivered to her (SP42 finding 18). The table "The check-in pause in detail" gives the six points. After a group stop, check-ins run as usual. | `agreed-draft` | D-A06-15 (4)–(5), FE-A06-35, D61-T19, D61-V-check-in-pause; SP42 section 5 |
| G4 | **Check-ins go through the character's harness.** The Scheduler calls the character's own harness. **[reading]** A check-in is a notice in the DM with the player: it starts a run or enters the running one (B14), and it requires nothing: she may write with the DM tool or let it pass, and letting it pass is not counted (B17, F4). Its wording stays in her context like any entry, so it must read in character (A13, A14). It is often a cold call. While she is present the check-in stays held and is judged again at her leave; several check-ins held in that time give one prompt (SP42 section 5). Functional characters get none (J9). | `ruled` | D89 16, H3, H19, H20; D89 part 10, fifth answer |
| G5 | **Not in V1.** An ordinary character cannot register a Scheduler item to message the player or a group later, and a character cannot post to the Feed herself; both are perhaps V2. Whether a selfie tool is V1 is open in C03 v4. | `agreed-draft` | D89 part 10 items 24 and 27b |

**The check-in pause in detail (G3)**

| Point | What holds |
|---|---|
| (a) What counts | Only DMs she wrote after a check-in count. A message after a meeting notice, after the outcome of a consent window or after any other engine notice never counts. |
| (b) What lifts it | Only a player message in that DM lifts the pause. A group message or a meeting in a scene does not. |
| (c) No steps | There is no slowing down before the pause. |
| (d) No hint | The player gets no hint anywhere. The player may ask, and the character answers in character from her own unanswered messages. |
| (e) What it holds back | Only check-ins: never presence refresh or other Scheduler items, never an engine notice to the character. |
| (f) In the ledger | The pause is a durable ledger event, rebuilt with the world on a rewind. |

**Case (G3).** Mia writes to the player at 14:00 after a check-in. At 14:05 the Narrator brings her into the scene. At 14:06 the player answers her DM; the answer waits for her leave (E4). For the pause it counts as answered at 14:06.

### H. Meetings as seen from chat (the meeting rules live in C05)

| Id | What holds | Status | Source |
|---|---|---|---|
| H1 | **Nothing in chat blocks a character's turn for approval.** The meeting tool returns at once ("the consent window is shown; you will be told the outcome"), the run goes on as usual, and the outcome arrives later as a notice (B14, E7). **[reading]** The meeting tool is the tool D89 part 10 calls the task tool; its name waits for the naming round. The Chat approval switch is kept only for future plugin chat tools that change world data. Auto-approval of moves is the Narrator harness's Auto switch (C02, C11). | `agreed-draft` | D-A06-16; D89 part 10 item 13 |
| H2 | **The meeting consent windows in a conversation.** Every meeting call in chat shows one of three consent windows with accept and decline: "she comes to you", "go now" or "add to tasks" (which one is computed in C05). If the player keeps chatting without answering, the window becomes an alert bar at the top of that conversation; the player can still reply. Closing an alert bar means declining, confirmed by a popup or a tooltip. Typing, in chat or in the scene, never refuses a chat consent window; only the Narrator's consent windows in the scene treat typing as a refusal. | `agreed-draft` | FE-A06-01, FE-A06-03, FE-A06-06; D-A06-02 |
| H3 | **The "she comes to you" window.** It offers the character's trip to the player's current site, with a suggested text like 「{角色名} 想过来找你（{地点}，约 {N} 分钟）· 好 / 不用了」 (final text in the i18n catalogue) and its own colour in the alert bars. Pressing it does not move the player and adds no time; the character sets out at the press. It expires after its own setting (default 5 fictional minutes) and at once when the player's committed move leaves the window's site; the greyed window in the history shows 「未回答」, never "you left". Because 5 minutes is short, the frontend also shows a pending "she comes to you" window in the scene view, with a countdown. | `agreed-draft` | FE-A06-31, FE-A06-37; D-A06-02 (5) |
| H4 | **Every outcome leaves a line, and the character is told.** Each outcome (accepted, declined, expired, unanswered) leaves a short objective line in the chat history with names and the fictional date and time. The character receives her own notice, which names the people involved (never 对方) and which the player does not see. | `agreed-draft` | FE-A06-22, FE-A06-30, D-A06-04; D89 part 10 (L3) |
| H5 | **Where the character is, and how far it is.** In DMs a character can see where she currently is and has a travel-time tool, so she can check before proposing a meeting. Both "now" windows ("she comes to you" and "go now") are refused when the travel takes more than 2 fictional hours; the meeting tool then returns the real travel time, and the character says in her own words something like 「我现在很远，要不以后见？」. If the player answers "we'll wait for you", the character registers an "add to tasks" meeting at the player's current place at now + travel time. This path needs special tests. | `agreed-draft` | D84 item 1, D82 item 2–3, D83; C05 |
| H6 | **Open tasks in a running context.** A character receives the full list of her open meetings and tasks with the player at her first call and in every new context after a compaction or reflection (L4). **[reading]** She also receives it when she enters a scene, as an entry in that message; the list is never inserted at any other time. Tasks the Narrator registered are in the list like her own. A task registered later, outside a scene she is in, reaches her as a calendar notice in her next run. A task the Narrator registers in the scene she is in brings no notice then: it is already in her context, and it reaches her at her leave, **[reading]** with the full list in the new context after her leave reflection. A rewind needs no new list, because the rebuilt context holds what was delivered. | `agreed-draft` | D-A06-05, D70-T2, D81 P03, SP36 section 7; D89 part 10 item 13; D89 part 9 item 10 |
| H7 | **No chat idle timer.** There is no idle countdown in chat: a chat reflection starts at a line (L2), never at a timer. The state "invitation sent, not yet accepted" lives in the chat history. | `ruled` | W256, W108, D89 19 |
| H8 | **Who registers a meeting, and where.** In chat the character registers it herself with the meeting tool, which is described to her in objective words. Where she is present, that tool is refused and reminds her to use attempt and to give the details there; only the Narrator registers then, when it is one hundred per cent certain that both sides agreed, and it writes the reason field in objective words, since it is a reminder. The Narrator's registration is valid only once the player has read up to it. **[reading]** For a character who is not there the Narrator registers nothing: she has not agreed. The reason a character later arrives with is the reason field of the task that brought her, whoever registered it. The rule is stated in full in the C05 and C02 drafts (2026-11-13). | `agreed-draft` | D89 part 10 items 13 and 29 |

**Case (H8, H6).** In the café Mia and the player agree on Saturday 15:00 at the harbour. Mia calls her meeting tool; it is refused and reminds her to use attempt with the place and the time. She does. The Narrator, certain that both agreed, registers the meeting with the reason "they agreed to walk along the harbour". The registration counts once the player has read up to it. Mia gets no notice now, because the agreement is already in her context; the meeting is in her full list after her leave reflection.

### I. From chat into a scene

| Id | What holds | Status | Source |
|---|---|---|---|
| I4 | **Entering a scene is a message like any other.** There is no scene-entry package: the character's chat is already in her context, and nothing is assembled or summarised at entry. The Narrator does not see DMs and groups; it gets no chat note at arrival, and what it can look up is in C2. It calls a character normally, waits for her answer and adapts to what comes back (the C02 draft states the scene call in full, with its wording "take part"). The meeting's reason stays as it is (H8). **[reading]** To avoid describing an attitude the character then contradicts, the Narrator's prompt says to call the character before describing how she behaves (C02). | `ruled` | D89 2, 15; D89 part 9 (2026-11-07) item 6 |

### J. Inbox, institutions and functional characters

| Id | What holds | Status | Source |
|---|---|---|---|
| J1 | **The Inbox is in V1.** The Inbox is the channel for feedback from functional scenes (the scene at a functional place) and from the engine: consequences of scene interactions that are not immediate. Meetings never go to the Inbox. | `agreed-draft` | D63-inbox-v1, SP34 section 3 |
| J2 | **V1 mail is all "noreply".** The player cannot answer Inbox mail in V1. V1.5 will consider Inbox mail that triggers new tasks, possibly an Inbox tool for the Narrator, and the in-world advertising mail of J9. | `agreed-draft` | D67-G; D89 part 10, fifth answer |
| J3 | **Inbox sources in V1.** Mail from institutions (updates, information), for example from an address like `noreply@cityestate.welnet`; and engine mail, for example an image-generation failure from `noreply@weltari.engine`. Replies to the player's map comments come in V1.5. V1 has no mail that repeats on a timer: a mail comes because something happened, and an institution's mail has one due time that its functional character registered (J7). | `agreed-draft` | D69-G2, D73, D63-inbox-v1, D70-I1, D71-V3; D89 part 10 item 24 |
| J4 | **Institutions.** A functional character or a functional place can act as an institution; each place may belong to an institution (like a headquarters). V1 has a minimal institution table; the places' institution field exists but may stay empty, and can be filled (registered) later. | `agreed-draft` | D70-I2, D71-V3-institutions |
| J5 | **Who has a mailbox, who can be messaged.** Ordinary characters have no mailbox in V1; they write DMs. The player can DM a functional character (for business). An institution's mail is written by its functional character (J7); **[reading]** it goes out under the institution's address, so for the player the sender is the institution. Functional characters never contact the player first. The player cannot DM or mail an institution. | `agreed-draft` | D73, D71-mailboxes, D69-G2; D89 part 10 item 24 |
| J6 | **Functional characters become contacts by appearing.** A functional character is added to the player's contacts once she has appeared in a scene with the player at her place; the frontend shows a "new contact" notice. She shows her name when first met, which is what makes her "functional": she matters to the gameplay. So she is known from that moment, and "only known characters can be messaged" needs no exception. | `agreed-draft` | D81 P06; D89 part 10 item 19 |
| J7 | **An institution's mail is written when the Scheduler asks.** After a business scene the functional character gets one in-world notice that the visit is over, once her leave reflection is written. In the run that this leave notice starts she may register a Scheduler item for a mail, with its due time. When the item falls due, the Scheduler triggers her and she writes the mail then, from her context at that moment; the engine puts it into the player's Inbox. Nothing is written at registration: her context can change, and she can always decide anew when the mail is asked of her. Inside the scene no mail is needed. The Narrator does not register mail; it knows that functional characters can send mail, not that they register it. **[reading]** After a rewind to a point between the registration and the due time, the mail is written again in the new world and may differ. The steps are below; the C05 draft (2026-11-13) states the Scheduler side in full. | `agreed-draft` | D89 part 10 item 24, fifth answer |
| J8 | **Who can look an institution's mail up.** The Narrator, the functional characters of that institution, the GM and MCP. The GM and MCP tools reach the world's data (C10). | `agreed-draft` | D89 part 10 item 25 |
| J9 | **Functional characters get no check-ins.** The Scheduler never gives a functional character a check-in; **[reading]** this is an engine check, not a prompt rule. A V1.5 idea, not V1: a simple setting that lets the Scheduler ask functional characters to send in-world advertising mail from their institution. | `agreed-draft` | D89 part 10 item 26, fifth answer |

**An institution's mail, step by step (J7)**

1. At 14:00 the player applies for a flat at the agency. The clerk, a functional character, handles it in the scene.
2. At 14:20 the player leaves; the clerk's leave takes effect and her leave reflection runs.
3. At 14:22 the reflection is written. The engine sends her the leave notice, in in-world words: the visit is over. It starts a run.
4. In that run the clerk registers a Scheduler item: a mail to the applicant, due at 18:00. She writes no mail text now.
5. At 18:00 the Scheduler triggers her. She writes the mail from what she knows at 18:00, for example 「您的申请已通过…」.
6. The engine delivers it to the player's Inbox from `noreply@cityestate.welnet`. The player cannot answer it (J2).

**Case (J7), a rewind.** The player rewinds to 15:00. The registration of 14:22 lies before that time and stays. At 18:00 of the new world the Scheduler triggers the clerk again, and she writes the mail from her context there. If the player went back to the agency at 16:00 and withdrew the application, the mail she writes at 18:00 can say something else than it did in the old world.

### L. Compaction of a character's context

Letter K stays for the conflicts. Each row says what holds for chat; the column "Stated in full in" names the document that carries the whole rule. L5 is chat's own rule.

| Id | What holds for chat | Stated in full in | Status | Source |
|---|---|---|---|---|
| L1 | **Two pairs of lines, one process.** Outside a scene the warning line is **60K** and the forced line **80K**; in a scene they are **200K** and **250K**, as settings. The numbers do not count the fixed part, and where a provider's API gives free token and cost counts, those are used first. A line counts what the player has read plus the tool calls of that part, never content generated ahead. A raised line stays raised until a compaction or reflection is written, so a character who has just left counts by the scene pair until her leave reflection is written. A line never exceeds the model's window. | C03 v4 (C03-37); C08 draft 2026-11-13 | `ruled` | D89 17, 4F; D89 part 9 (third answer); D89 part 10 items 12 and 16 |
| L2 | **Chat compacts too.** At her warning line a background reflection runs while chat goes on; at her forced line that character's call waits until her reflection is written. For a chat character the same background process runs with no Narrator part, and Ready means her reflection is written. Background compactions never overlap. A background reflection that fails, after the one retry of C08 B2, is cancelled: chat goes on until the forced line or a manual compaction. A forced reflection must finish (L5). **[reading]** The new context takes over at her next run after Ready; a running run keeps what it has. | C03 v4 (C03-07, C03-13); C08 draft 2026-11-13 | `ruled` | D89 19, 20; D89 part 10 (first and second answer) |
| L3 | **Calls during a compaction.** During a background compaction a character can still be called and answers on her old context; the compaction replaces the past part of the context with its summary, and everything after that point, notices included, enters normally. A leave reflection, a forced reflection and a quit reflection must finish: until then that character cannot be called, and messages (E4), notices and reminders to her all wait. v3's reading that a notice does not wait for a leave reflection is withdrawn. Work that only changes her position is C03's. | C03 v4 (C03-12); C08 draft 2026-11-13 | `ruled` | D89 22, part 5; D89 part 10 ("Failures: two kinds", Q15) |
| L4 | **What the new context holds.** After every compaction or reflection, the Narrator's included, the last **x** are sent again. x is a setting, default **30**, and the player may lower it; it is counted in the context owner's own tool calls, and whatever lies between them (the player's messages, delivered text, notices) stays and is not counted. There is no token cap. The new context is the fixed part with the new memory and the EVENTs, the full list of open tasks (H6), the last x, and anything delivered after Started. For a character the last x run across all her conversations; a quiet conversation gets nothing extra, and its older words are reached with the query (C1). Earlier EVENTs stay, labels stay as delivered, thinking is not kept. With a very high x the next compaction starts only when something new has arrived, and the engine warns that the number should be lowered to avoid compaction loops. | C03 v4 (C03-38); C08 draft 2026-11-13 | `ruled` | D89 24, 25, 26, 4G; D89 part 10 (items 6 and 13) |
| L5 | **What the player sees.** **[reading]** Only states that already exist. At the warning line: nothing; ticks run as usual and the character answers at her usual speed. At the forced line: the message stays at one tick until the reflection is written and the call starts; other characters are not affected; in a group that member's wait keeps the round open and the stop button works as usual. If a reflection that must finish fails, the frontend shows a notice with retry or rewind when the character is actually called and is not ready; the rewind it offers points to a time before the reflection was triggered. **[reading]** A waiting message of the player then shows the failure mark and the retry button of F1, and a retry runs the reflection again (Q24). There is no notice that a chat compaction happened; the frontend notice at Ready stays for the Narrator's compaction. | This document; the notice is in `architecture/frontend-notes.md` (2026-11-13) | `agreed-draft` | D89 19, 22; D89 part 10 (second answer); C08 draft |
| L6 | **Reflection in chat.** A chat reflection keeps every step of a reflection, the personality step included. The EVENT also records what happened in chat, with a field saying where, and the EVENT step is must-call whenever the context shortens. Characters can see and query chat content and the place-related fields of EVENTs. Details wait for the memory-system design. | C03 v4 (C03-08, C03-09) | `ruled` | D89 27, 28, 29 |
| L7 | **A character in a scene.** She reflects at the scene's background compaction or at her leave; the chat lines do not apply. Every leave starts a reflection, and it must finish before anything reaches her (L3, E4). **[reading]** After an unplanned exit the engine retries an unfinished leave reflection by itself at the next open. **[reading]** "A character reaching her line starts a scene compaction" stays only as a safety net: the line in a scene is set so that the Narrator normally gets there first. | C03 v4 (C03-07, C03-37); C08 draft 2026-11-13 | `ruled` | D89 21, 23; D89 part 10 (second answer) |
| L8 | **Quitting, seen from chat.** Pressing quit pauses the clock at once, so no check-in fires. At every exit the player chooses "compact and leave" or "leave directly"; with "compact and leave" the Narrator compacts and the characters in the scene reflect, and the quit is treated as an interruption at the player's reading position. A group message of a present character whose result still waits is handled as in B15, step 6. Closing the tab counts as quitting where it can be detected. **[reading]** Characters who are not in the scene take no part and keep their own lines. **[reading]** A run in flight stops after its model call, a background chat reflection already running finishes while the program runs, and waiting messages stay waiting until the player returns. | C11 and C08 drafts 2026-11-13; C03 v4 (C03-39) | `ruled` | D89 30 to 35, 4A; D89 part 9 (item 12; second and third answer) |
| L9 | **Every compaction updates the memory and world files.** Each compaction, a character's reflection included, updates the memory and world files. The architecture in one line: a coding harness; the Narrator and every character are tool loops. | C03 v4 (C03-07); C08 | `ruled` | D89 H14 |

## Open questions

All are new in this version: gaps or disagreements between sources found while writing. Each waits for the owner. Where a rule above had to say something, it carries the recommendation as a **[reading]**.

| # | Question | Case | Recommendation |
|---|---|---|---|
| Q20 | Is hidden text still shown as a flagged message when a required answer is missing after the reminder? v3 A4 says so (D-A06-11, W439); the reading under D89 H21 records "no reply" and counts it. | The player's DM starts Mia's run. She writes her answer as plain text, without the DM tool, and stops; after the reminder she does the same. Under v3 the player sees that text with a flag. Under H21 the engine records a silence. Doing both shows an answer and counts a silence. | Record "no reply" and count it; keep the text in diagnostics only; the flagged message falls away. In a tool loop a model often writes text between tool calls, and with several conversations in one run the engine cannot tell which one the text was meant for. |
| Q21 | What is the unit of "delivery one after another": one message, or one conversation's waiting messages? D89 part 10 item 4 says a message reaches her and the next one follows her tool call; A9 (ruled, W127) hands the waiting messages of one DM over together. | Mia leaves at 18:40. The player's DMs of 18:05 and 18:20 and four group messages from 18:30 wait. Read message by message, she answers the 18:05 DM without having seen the one of 18:20. | One conversation's waiting messages are the unit, and the conversation with the oldest waiting message comes first. E1, E4 and the steps under E are written this way. |
| Q22 | A DM that is in her run, unanswered, when she becomes present: what closes it? | The player's DM of 18:05 is in Mia's running run. At 18:06 the player reads the sentence that brings her in. At 18:07 her DM tool call is refused with 「你现在和他们在一起，当面说就好」. B17 still asks for an answer: a message is refused, and if her count in that DM is at the limit, "no reply" is refused as well. | The refusal itself settles the DM: it counts as read, she answers face to face, nothing is recorded as "no reply" and nothing is counted. Until the owner answers, the reading in B15's matrix stands: "no reply" on the DM tool works while she is present. |
| Q23 | After the stop button for one character, does the player's unanswered DM start a new run by itself? D7 (5) says so for a DM caught in a group stop. | The player asks Mia in a DM where she is, she starts a long answer, and the player presses her stop button. If D7 (5) applied, she would start writing again at once, against the press. | Nothing restarts by itself. The DM stays at one tick; her next run, started by the player's next message or by a notice, carries it with the neutral line of D7 (4). D7 (5) stays for a DM caught in a group stop. E8 is written this way. |
| Q24 | Is a player's DM a "call" that shows the notice with retry or rewind when a reflection that must finish has failed? D89 part 10 names calls by the scene and by the Scheduler. | Mia leaves at 18:40 and her leave reflection fails. At 18:45 the player sends her a DM. Without an answer to this question the DM shows one tick with no reason, for as long as nobody else calls her. | Yes: the DM shows the failure mark and the retry button, a retry runs the reflection again, and the same notice with retry or rewind is shown. L5 is written this way. |
| Q25 | At the no-reply limit, what happens to a run that still sends nothing? | Mia is at ten in the weekend group. At her next call she answers "no reply", which is refused, and she ends her run without posting. The reminder of B17 asks for "no reply", which is refused too. | The engine records the "no reply" itself, so that the round can close, and writes a diagnostics note. The count goes on, and at her next call "no reply" is refused again. No run is repeated only for this. |
| Q26 | A mail item that falls due while its functional character is present: does it reach her, and may she write the mail there? | The clerk registered a mail due at 18:00. At 17:50 the player walks back into the agency; at 18:00 she is present. The owner said that inside the scene no mail is needed; nothing says what the due item does. | The item stays held while she is present and is judged again at her leave, like a check-in (G4). She can say it face to face, and at her leave she decides from her context whether a mail is still needed. |
| Q27 | Do the two "must" settings still reach notices? D89 H20 says a notice requires nothing; v3 F2 covered the outcomes of consent windows and meeting notices, and G2 covers check-ins. | Case A: "characters must reply to every message" is on and the outcome "declined" reaches Mia. v3 made her send a message; under H20 she may let it pass. Case B: "characters must write when asked" is on and a check-in reaches her. | F2's setting covers only what B17 requires: the player's DMs and group messages. G2's setting is the one exception, named by its own setting: with it on, a check-in must be answered with a DM, and the engine reminds her and refuses "no reply". F2 and G2 are written this way. |
| Q28 | Does a new player message in a running series start a new series or join the running one? D89 part 9 item 9 settles that nothing is cancelled; it does not name the series. | Round 2 of a series is running under a cap of 3 when the player sends 「等等，我说错了」. In the same series only one round is left for everyone to react. In a new series three rounds follow, and a player who writes often keeps the group talking. | A new series, as D14 already assumes. The old series ends when its running runs have ended, and their replies are handed over with the new series' next round. The round cap and the stop buttons stay the brake. D3 is written this way. |

## Closed questions and conflicts

| # | What it asked | How it closed | Source |
|---|---|---|---|
| Q1 | Sequence numbers in each conversation (REQ-01). | Closed in v2: they were for RECAP citations, and RECAP is gone. Models see labels and time stamps; the ledger keeps its own order. | D89 2 |
| Q2 | The reader agent: V1 or V2? | V2. In V1 the Narrator is taught to search by keyword, as a coding agent does (C2). | D89 part 10 item 22 |
| Q3 | Is the consequence that an Inbox mail carries fixed at the cause or at delivery? | Neither is stored ahead: the mail is written when the Scheduler asks, from the functional character's context at that moment (J7). After a rewind to a point between registration and due time it is written again and may differ. | D89 part 10 item 23, fifth answer |
| Q4 | Who writes the text of an institution's mail in V1? | Its functional character, when the Scheduler asks; she registered that item herself in the run her leave notice started (J7). | D89 part 10 item 24, fifth answer |
| Q5 | Who can look up an institution's mail? | The Narrator, that institution's functional characters, the GM and MCP (J8). | D89 part 10 item 25 |
| Q6 | Do functional characters get check-ins? | Never (J9). | D89 part 10 item 26, fifth answer |
| Q7 | Two legacy items: REG-M-21 and DN-W-05. | REG-M-21 is confirmed in both halves: V1 characters cannot message each other (B13), and a character in a scene may ask the player to contact someone. DN-W-05 goes to the memory-system design (R10). | D89 H11; D89 part 10 item 27a |
| Q8 | The receiver of the scene-entry package. | Closed in v2: there is no package. | D89 2 |
| Q9 | Does a chat call carry messages of another conversation? | Closed in v3: a second conversation's message enters the running run after her next tool result, and she answers each with its own tool (B14, E1). | D89 H2 |
| Q10 | A Narrator's call that arrives while a DM run is going. | Closed in v3: the `character_turn` enters her running run after her next tool result and she answers it with a scene tool. Added now: the Narrator waits for that answer. | D89 H4; D89 part 9 (2026-11-07) item 6 |
| Q11 | The Narrator's search against "the Narrator does not see DMs". | The tool stays (C2). Nothing is pushed to the Narrator; it searches by keyword only when a factual error could result, under the four lines of its skill text. | D89 part 10 item 5, third answer |
| Q12 | What counts as one "message" for x, and what if x is set high? | x is counted in the context owner's own tool calls; what lies between them stays and is not counted. With a very high x the next compaction starts only when something new has arrived, and the engine warns (L4). | D89 part 10 item 6 |
| Q13 | A check-in for a character in a scene. | Closed in v3: it stays held while she is present and is judged again at her leave (G4). | D89 H19 |
| Q14 | The meeting tool during a scene. | Closed in v3 and confirmed: the tool is refused while she is present and reminds her to use attempt with the details (H8). | D89 part 5; D89 part 10 item 13 |
| Q15 | A character in a scene between Ready and the switch. | She runs on her old context. The background compaction replaces the past part with its summary; what comes after that point, notices included, enters normally (L3). | D89 part 10 (Q15) |
| Q16 | How the no-reply count meets group silence, notices and presence. | One count for each place (F4). Group silence counts in that group. **[reading]** A check-in and every other notice require nothing and are not counted, so a present character is never forced to say "no reply" to a notice. Two narrow cases remain: Q22 and Q25. | D89 part 9 item 1; D89 H20, H21 |
| Q17 | A run that leaves a conversation unanswered. | Everything required gets an answer: the engine reminds her, she must call the tool with "no reply", and it counts (B17). | D89 H21 |
| Q18 | A new player message in a running series. | Nothing is cancelled (D3). Which series the message belongs to is Q28. | D89 part 9 (2026-11-07) item 9 |
| Q19 | A calendar notice for a task registered in her own scene. | It reaches her at her leave; the Narrator registers only when both are one hundred per cent sure, and it is already in her context (H6, E7). | D89 part 9 item 10 |
| K1 | Two meanings of "available". | Closed in v3: chat says "active member" and "present"; "available" keeps the rulings' meaning in C02 and C05. | D89 part 5 |
| K2 | Functional characters become contacts on appearance, ordinary characters on their first leave. | A functional character shows her name when first met, so she is known and a contact from her appearance (J6). | D89 part 10 item 19 |
| K3 | Who receives the scene-entry package. | Closed in v2 with Q8. | D89 2 |
| K4 | Ticks and messages for a disabled character. | Her contact entry and history stay; the player's messages stop at one tick; she stays a group member, is never called and never reflects; if she is enabled again, the waiting DMs arrive with their times (F1; C03 v4). What the contact list shows is decided in C11. | D89 part 10 items 17 and 28 |
| K5 | "Invitation" against the meeting consent windows: which reason does a scene start from? | The reason field of the task that brought her, whoever registered it; the Narrator writes it in objective words when it registers (H8). | D89 part 10 item 29 |
| K6 | An example text in FE-A06-22 uses 对方. | That example is outdated; notices name the people (H4). | D89 part 10 (L3) |
| K7 | The wording of D-A06-14 (2) assumes a compaction during which the scene waits. | No clash in substance; A7 says "only while a compaction blocks the scene". No action. | — |

## Research items

| # | Item |
|---|---|
| R1 | At most one extra round per series for meeting proposals (cap + 1), even if the extra round brings another proposal; a D43 recommendation never asked (D-A06-12 (9)-rec; D61 §2.1). The owner's D81 "unmentioned items follow the recommendations" may cover it; the relayed recommendation is not on file. |
| R2 | The "unanswered" item of the "she comes to you" window is created with the window (due = call + 5 min, stored); leaving only closes it for the player (D65-RT-35). |
| R3 | A kept check-in pause after a rewind stands until the player writes; the current threshold applies at the next evaluation (D65-RT-51). |
| R4 | Narrower: that an Inbox delivery is a Scheduler item with a stored due time is settled for institutions' mail (J7). Still open: read marks as ledger events (D65-RT-77). |
| R5 | Upgrade paths if larger groups need them: the "A+" decider or a code-only name-mention filter (SP22-rec-A-plus, SP22 §2.1, §5). |
| R6 | A measurement run with a real provider (reply and silence rate in each round) to check that send-to-all with cap 3 stays readable; planned (SP22-rec-measure). With F4 it should also measure how often the no-reply limit is reached in a group. |
| R7 | Wording that must not read out of character (primary C12): the labels, the hints, the closing line, the chat tools, the refusals in B15's matrix, the reminder of B17, the telling and the refusal of F4, the check-in, the leave notice of J7 and the stop line in D7 (4). |
| R8 | Settled in principle: the uniform rule for when a tool is offered (D85) is "one full tool list; a tool is refused where it does not fit" (A16; D89 part 10). The detail is in the C12 draft. |
| R9 | The leak test: private facts in DMs, checked in group replies, with the closing line on (SP36 section 1, SP37 section 8). Planned. D12 stays as it is; a character repeating a DM in a group is her own choice. |
| R10 | DN-W-05: characters query relevant Feed activity when responding and reflecting; access is not awareness or permission to disclose. Kept for the memory-system design (from Q7). |
| R11 | SP45's small test with a real provider: how often a character calls a scene tool in a DM when the scene tools are in the list from the start, and whether a refusal is repeated. Planned for when tool names exist (SP45 question 1). |

## What other components must change

The settled points go into the other components' drafts in this same round (SP49). This table lists what chat needs from them, row by row.

| Component | Rule | Change |
|---|---|---|
| C02 | K1, G5, G6, H2, C2's tool | Characters whisper only to the player in V1 (B16). A `character_turn` waits for the answer (B14). There is no leave tool. The Narrator's search stays with four skill-text lines (C2). The scene's stop button against the stop for one character (E8). The Narrator registers a meeting only when certain, with an objective reason, valid once read (H8). |
| C03 | C03-32, C03-40 to C03-47, C03-12, C03-37, C03-38 | States in full what this document points to: the run and its limit, interruption and the waiting scene tool, whispers, the scene's no-reply count, lines and reflections. Chat states in full: B15's group message, B17, D3, E1, E8, F4 for DMs and groups, G, H and J. Q20 to Q25 touch C03-41, C03-43 and C03-44. |
| C05 | D1, D3, E4, E5 | Outcome notices require nothing (E7). Open tasks as in H6. Check-ins: none for functional characters, several held ones give one prompt (G4, J9). The Scheduler item for an institution's mail and the leave notice of functional characters (J7); Q26. Notices wait while a reflection that must finish is unfinished (L3). |
| C06 | A2, A4 | A present character's group message is stamped at its release, and it is the one message that is not sent at once (B15). |
| C08 | B2, E3, the drafts | A failed background reflection is cancelled; a leave, forced or quit reflection must finish (L2, L3); x counts own tool calls (L4); Q24. |
| C09 | C09-08, C09-15, C09-16, C09-24, C09-38 | The cut from the first void entry, with valid entries delivered again (A8); a message counts at its release (B15); D14; rebuild keeps what was delivered and read (A8); the no-reply counts come from the record, one for each place (F4). |
| C10 | Plugins | The engine suggests compacting when a plugin adds a chat tool (A16). The GM and MCP can look up every mail (J8). |
| C11 | Settings table, D4, G4 | The no-reply number can be turned off (F4). "Characters must reply to every message" covers only required items (F2, Q27). The stop button for one character (E8, FE-N-27). The hint on a DM to a present character (FE-N-11). What the contact list shows for a disabled character (K4). "Available" becomes "active". |
| C12 | Decisions 1, 3, 9 | Three wrong-place refusals end the run; v3's request not to count them is withdrawn (A16). Refusals of two kinds, with the DM tool while present as the example of a limitation (B15). The group tool of a present character declares "takes effect when read" (A19). Delivery records name recipients (SP42 section 5). |
