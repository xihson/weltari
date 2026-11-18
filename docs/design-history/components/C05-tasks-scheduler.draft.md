# C05 — Tasks and the Scheduler: draft of changes for the next version

This file collects changes to the task system and the Scheduler that the owner has agreed but that are not yet merged into a version file. The current baseline is `C05-tasks-scheduler.v1.md`. Each entry gives the date, the change in plain self-contained sentences, its status, its source (the owner's verbatim `-source.md` file or the decision that agreed it) and which v1 decision (section letter and number) it adds to or replaces. Answers to the open questions and conflicts listed in v1 are entered here first. At the next merge the entries are folded into a new version file (`C05-tasks-scheduler.v2.md`, then v3, …); `C05-tasks-scheduler.v1.md` and every earlier version stay unchanged.

## Entries

(none yet)

### 2026-11-06 — Coding harness: what changes for tasks and the Scheduler (source: D89, parts 2, 5, 7, 8)

H numbers are D89's. `ruled` = the owner said it; **[reading]** = a reading of what the owner said.

| Rule | Change | Mark |
|---|---|---|
| E4 (1), (5) | Being present no longer holds a Scheduler item back: it goes to the character, who may answer "no reply". | `ruled` (H10) |
| E5 | H10 covers the items addressed to a character: (5) window expiry outcomes and (6) the missed-meeting reminder. Items that act on the map or the player stay as they are: (1), (2), (3), (7), (8), (9). | **[reading]** |
| E5 (10) | A held player message stays held until the leave. | `ruled` (H7) |
| D2; C4 | "Next tool result if present, next call if in chat" becomes one rule: a notice enters after the latest tool result of a running character, and starts a run if none is running, present or not. | `ruled` (H2, H3) |
| D1 | A consent-window outcome reaches a present character like any notice ("chat only, never into the scene" no longer holds). | **[reading]** |
| E5 (4), check-ins | A check-in calls the character's own harness to write. | `ruled` (D89 16) |
| E4 (3); G5's re-evaluation | Now applies only to items that are still held. | **[reading]** |
| D3 | The triggers tied to a fresh chat session (restart at the threshold, cold cache) fall away with the chat restart. | `ruled` (D89 2) |
| A4 | "No task tool in scenes" stands: the meeting tool stays in the one tool list and is refused while the character is present. | **[reading]** (D89 6, part 8) |

Open:

- **Check-ins to a present character.** D89 part 8 lists this as open: with DMs refused the only answer is "no reply"; the pick there is to keep them held. Case: A is present for an hour of story time. If the check-in reaches it, A pays for a run of up to 250K tokens to say nothing, and at the no-reply limit it can neither reply nor decline (see `C12-tool-design-rules.draft.md`).
- **Open meetings in a new context.** With no chat restart, D3 has lost most of its moments for giving the full list. Case: a meeting notice falls outside the last 30 messages after a compaction, and A forgets the meeting. Waiting on the owner: the hand-over list of 2026-11-06, item 13.

### 2026-11-13 — The settled harness: tasks, mail and the Scheduler (sources: D89, parts 8, 9 and 10; SP42, section 5)

Adds to the entry above, which stays. Where a row below differs from it, the row wins. Marks: `agreed-draft` = the owner said or agreed it in D89 (the entry of 2026-11-06 wrote `ruled` for this kind); **[reading]** = the reading on record of the owner's words, which the owner may correct; **[SP42]** = a fix from the specialist review SP42 that needs no owner decision and that no owner answer changes. A **functional character** is a character bound to a place's function, such as the clerk of an estate agency. A **check-in** is the Scheduler item that asks a character to write to the player first.

**Who registers a task, by situation**

| Who, where | What happens when she or it wants to register a task | Status, D89 place |
|---|---|---|
| A character in chat (DM or group) | Works. She registers the meeting herself with the task tool, which is described to her in objective words. A3 stands, with its consent window. | `agreed-draft` · part 10, second answer (item 13) |
| A character present with the player | Refused. The task tool is in her one tool list, but while she is present the call is refused and reminds her to use attempt with the details of what she wants to arrange. This replaces A4's "characters have no task tool in scenes" and A5's "never told that registration exists". | `agreed-draft` · part 10, second answer (item 13) |
| The Narrator, for a character who is present | Works, when it is one hundred per cent certain that both sides agreed (A4 stands). It writes the reason field in objective words, and the registration is valid only once the player has read up to the call. Wording and case: `C02-narrator.draft.md`. | `agreed-draft` · part 9, item 10; part 10, second answer (item 29) |
| The Narrator, for a character who is not in the scene | Nothing is registered: she has not agreed. | **[reading]** · part 10, "What is settled" |
| An ordinary character who wants a timed item of her own | Not in V1. She cannot register Scheduler items to message the player or a group later, and she cannot post to the Feed herself. Both are perhaps V2. | `agreed-draft` · part 10, fourth answer (items 24, 27b) |

**Decided here in full**

| Rule it changes | What holds now | A case where it helps | Status, D89 place |
|---|---|---|---|
| D3; open question 8 of v1 | A task that the Narrator registers in a character's own scene reaches her at her leave, not as a notice while she is present. She was there when it was agreed, so it is already in her context. | Saturday's meeting is registered at 20:15 while Mia sits with the player. Mia gets no notice then. When she leaves at 21:00, her new context lists the meeting. | `agreed-draft` · part 9, item 10 |
| D3; answers the open point "Open meetings in a new context" of 2026-11-06 | Every new context of a character holds her open tasks in full: after each of her reflections or compactions, and after a rewind. The moments D3 tied to a fresh chat session fall away. Inside a running context nothing is inserted; changes reach her as the notices of D1 and D2, except in the case of the row above. | The notice of Saturday's meeting lies outside Mia's last 30 kept messages after a compaction. Her new context lists the meeting anyway, so she does not forget it. | `agreed-draft` · part 10, first answer (item 13) |
| New: mail of institutions; E5 | A functional character sends her institution's mail through the Scheduler. Order of events: (1) the business scene ends and she leaves; (2) her leave reflection is written; (3) she receives the leave notice below and may register a Scheduler item for the mail; (4) when the item falls due, the Scheduler triggers her and she writes the mail then, from her context at that moment. The Narrator does not write or register mail and knows only that functional characters can send it. Inside the scene no mail is needed: she says it in person. | 14:00, the player applies for a flat at the estate agency. The clerk leaves the scene and registers "answer the application at 18:00". At 18:00 she writes the answer, knowing also what reached her since 14:00. | `agreed-draft` · part 10, fourth and fifth answer (items 23, 24) |
| New: who can look mail up | The Narrator, the functional characters of that institution, the GM and MCP can look an institution's mail up. The GM and MCP tools reach the world's data (C10). | The player asks the clerk's colleague about the application; she can find the mail her institution sent. | `agreed-draft` · part 10, fourth answer (item 25) |
| New: leave notice of a functional character | When a functional character has left a scene and her leave reflection is written, she receives one in-world notice that the visit is over. It starts a run in which she may register Scheduler items for mail. The notice requires no answer. | Without it nothing would start the clerk's run after the player walks out, and the application would never be answered. | `agreed-draft` · part 10, fifth answer |
| E5 (4) | Functional characters never get check-ins. | The estate clerk does not write 「在吗？」 to the player on a quiet evening. | `agreed-draft` · part 10, fifth answer (item 26) |
| E4 (1), (5); E5 (4); the 2026-11-06 row on E4; answers the open point "Check-ins to a present character" | Check-ins stay held while a character is present and are judged again at her leave. Calendar notices and every other Scheduler notice reach her while present. **[reading]** A check-in is a notice: it requires no answer and is not counted as a "no reply". **[SP42]** Several check-ins held during one stay give one prompt at the leave. | Mia is with the player from 19:00 to 21:00 and two check-ins fall due. Neither starts a run that could only say nothing. At 21:00 the engine judges once whether she should write. | `agreed-draft` · H19; H20 for the reading; SP42 finding 18 |
| New: a character whose reflection is not written | While a leave reflection or a quit reflection of a character is unwritten, she cannot be called, and Scheduler notices and reminders addressed to her wait until it is written and are delivered then. Because they pile up, the engine suggests that the player act early (retry or rewind). | Mia's leave reflection was cut off by an unplanned exit. Her 15:00 calendar notice waits; it reaches her after the reflection is written at the next start. | `agreed-draft` · part 10, second answer; in full in C03 v4 and `C08-compaction.draft.md` |
| New, V1.5 | A simple setting lets the Scheduler ask functional characters to send in-world advertising mail. Not in V1. | A shop the player visited writes about its weekend offer; the world feels lived in and the mail can push the story on. | `agreed-draft` (idea for V1.5) · part 10, fifth answer |

**One sentence here, written in full elsewhere**

| Rule here | What holds now | In full | Status, D89 place |
|---|---|---|---|
| C13 | A mail is written when the Scheduler asks, so after a rewind to a point between its registration and its due time it is written again in the new world and may differ. | `C09-rewind-interruption.draft.md` | `agreed-draft` · part 10, fifth answer; the rewind consequence is a **[reading]** |
| E2 | A run that a Scheduler notice starts does not restart the idle timer, so notices cannot keep the clock running while the player is away. | `C06-time.draft.md` | `agreed-draft` · part 9, question B |
| D1, D2 | A notice requires no tool call from the character who receives it, present or not. | C03 v4 | `agreed-draft` · H20 |
| A4 | The Narrator's registration is one of the calls that take effect when read (读到才生效). | `C09-rewind-interruption.draft.md`, `C12-tool-design-rules.draft.md` | `agreed-draft` · part 10, "What is settled" |

**Fixes from SP42 that no owner answer changes**

| Rule it changes | What holds now | A case where it helps | Source |
|---|---|---|---|
| C4, D2; C06 C10 | Notices fired by one `processDue` or one time jump reach a character together, in the order they fired, after the jump's result: one run, not one run per notice. | A twelve-hour sleep passes three notices for Mia. She gets them in one run instead of three runs that each see a half-finished jump. | **[SP42]** finding 16 |
| C13 | A notice that has fired and whose delivery was cut by an interruption or a rewind is queued and delivered once more. It is never fired twice in one world. | A calendar notice fires at 15:00; Mia's answer is unread when the player interrupts at 15:02. The same notice, stamp 15:00, is delivered again. | **[SP42]** findings 6 and invariant 5; agrees with "notices are real" (part 9 continued 2026-11-12) |

**Open**

| Question | Case | Recommendation |
|---|---|---|
| The Scheduler item a functional character registers for mail has no kind name in E5's list. | The clerk's "answer at 18:00" item. | Name it in the naming round; treat it like E5's other items (stored due time, fired once per world). |
| The wording of the refusal that reminds a present character to use attempt. | Mia calls the task tool while sitting with the player. | Written with C03 v4's refusal texts; in-world, without the word "scene". |
