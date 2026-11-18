# C06 — Time: draft of changes for the next version

This file collects changes to the time component (the world clock, pausing, time jumps, the calendar) that the owner has agreed but that are not yet merged into a version file. The current baseline is `C06-time.v1.md`. Each entry gives the date, the change in plain self-contained sentences, its status, its source (the owner's verbatim `-source.md` file or the decision that agreed it) and which v1 decision (section letter and number) it adds to or replaces. Answers to the open questions and conflicts listed in v1 are entered here first. At the next merge the entries are folded into a new version file (`C06-time.v2.md`, then v3, …); `C06-time.v1.md` and every earlier version stay unchanged.

## Entries

(none yet)

### 2026-11-06 — Coding harness: what changes for time (source: D89, parts 2, 7)

`ruled` = the owner said it; **[reading]** = a reading of what the owner said.

| Rule | Change | Mark |
|---|---|---|
| A1, B2, B5 | The clock stops when quit is pressed, not when the model call in flight ends. The pause event is written at the press. | `ruled` (D89 30) |
| B5; C1 | The compaction and reflections run at quitting take no story time: they belong to the activity they cover. | `ruled` (D89 30) |
| B5 | The call in flight at the press is still finished and stored, stamped at the paused time. | **[reading]** |
| C1 | "Compaction never advances time" also covers a chat character's reflection. | **[reading]** (D89 20) |
| A5 | Stands. Until the player has read a `set_scene`, a character it removes is still present. | `ruled` (H13) |
| B1 | A character's run started by a notice counts as activity, like a running chat call. | **[reading]** |

Open (time is with SP42; not settled here):

- **Stamps of runs side by side.** Case: A's say is generated at 20:40:05 while the player reads a sentence stamped 20:40:01. "In time order" needs one meaning for what a character receives.
- **Runs during a pause.** Case: the player presses ESC while A's run is going. A's say arrives with the clock stopped. Does it wake the Narrator? No rule covers this: only time-driven items stop with the clock.
- **The idle pause.** B1 counts generating as activity, so runs that wake each other can hold the pause off (see `C02-narrator.draft.md`).

### 2026-11-13 — The settled harness: the idle pause, time tools, and what waits for the reader (sources: D89, part 9 continued 2026-11-13; SP42, section 5)

Adds to the entry above, which stays. Where a row below differs from it, the row wins. Marks: `agreed-draft` = the owner said or agreed it in D89 (the entry of 2026-11-06 wrote `ruled` for this kind); **[reading]** = a reading of the owner's words, which the owner may correct; **[SP42]** = a fix from the specialist review SP42 that needs no owner decision and that no owner answer changes. A **run** is one model's tool loop, from its start until it stops calling tools.

**Decided here in full**

| Rule it changes | What holds now | A case where it helps | Status, D89 place |
|---|---|---|---|
| B1; the 2026-11-06 row on B1, which is reversed; answers the open point "The idle pause" | The idle timer is restarted only by the player's own activity and by runs the player started. A run started by a notice does not restart it. The engine needs no new field for this: every run is recorded with what started it, and the cause pointer (C12 rule 9) leads back to the player's input or to a notice. | The player leaves the game open at 22:00 and goes to bed. Calendar notices start a run of Mia's every four minutes. Five minutes after the player's last action the clock pauses; the notices no longer hold it off, and no paid runs go on through the night. | `agreed-draft` · part 9 continued 2026-11-13, question B (option 2) |
| B1 | Activity is: typing, clicking, scrolling, every revealed sentence, and, newly, mouse movement and every key press. The frontend does not filter keys; the owner left this choice open, and the simpler code was chosen. | The player reads a long passage without clicking and moves the mouse now and then. The world does not pause under them. | `agreed-draft` · question B |
| B3 | B3 stands. Once paused, the world resumes only through "Continue" or ESC. A mouse movement keeps a running world running; it never wakes a paused one. | The player comes back and nudges the mouse. The pause menu stays until they press "Continue". | **[reading]** · question B |
| A5; C03's travel-time tool | Characters may call time tools that read or calculate. This agrees with A5: a tool that only reads the time returns at once. Tools that move time, such as `advance_time`, stay with the Narrator. The skill text says objectively when to use them: to work out a time or a distance. The calculating tool returns the current time together with its result, so a character need not ask the time first. Such calls are expected to be rare in V1. | In a DM Mia wants to propose "in forty minutes". She calls the calculating tool once and gets the current time and the time forty minutes on. | `agreed-draft` · part 9 continued 2026-11-13, fourth answer; in full in C03 v4 |
| A5 | A5 is the existing statement of "takes effect when read" (读到才生效) for `set_scene` and for every tool that moves time: the model's generation stops at the call, and the result returns, with its effect, only when the player has read up to it. The definition of the three kinds is in `C09-rewind-interruption.draft.md`. A5's text does not change. | The Narrator calls `advance_time` to 23:30 while the player is two sentences behind. The clock jumps when the player reaches the call, not before. | `agreed-draft` · part 9 continued 2026-11-13, fourth answer (the correction to the definition table) |

**How each kind of run counts for the idle timer**

| What started the run | Restarts the idle timer? |
|---|---|
| The Narrator's round after the player's input, and the `character_turn` calls inside it | Yes |
| A character's reply to the player's DM | Yes |
| A group series that the player's message began | Yes |
| A run started by a notice: a calendar notice, an arrival, a reminder, a check-in | No |
| The Narrator woken by the line of a character whose run a notice started | No: the cause pointer leads back to the notice. **[reading]** |

**Fixes from SP42 that no owner answer changes**

| Rule it changes | What holds now | A case where it helps | Source |
|---|---|---|---|
| A1, B5; answers the open point "Runs during a pause" | While the clock stands, work that is already running finishes at the frozen time and is kept; nothing new starts. Notices that would wake the Narrator or start a run wait for "Continue" or for the next entry into the world. | The player presses ESC during Mia's run. Her line is stored with the frozen time and shown after "Continue"; it wakes nobody meanwhile. | **[SP42]** finding 9. The owner states the same for the idle pause: a run already going when the pause comes finishes and is kept (question B) |
| A2; answers the open point "Stamps of runs side by side" | What a character receives is ordered by the reading order, not by stamp. A present character's group message is stamped at its release, when its waiting result returns. | Mia's line is generated at 20:40:05 while the player reads a sentence stamped 20:40:01. Its place is the one recorded in the reading order. | **[SP42]** findings 1 and 4 |
| A4 | Chat reads the clock at once, with one exception: a present character's group message waits until the player has read the last item delivered to her. | Mia, sitting with the player, posts in a group about something the player has not read yet. The post appears when the player gets there. | **[SP42]** finding 4; H18; in full in C04 v4 |
| C10 | Notices fired by one time jump reach a character together, in the order they fired, after the jump's result. | A twelve-hour sleep passes three notices for Mia: one run, not three. | **[SP42]** finding 16 |

**Open**

| Question | Case | Recommendation |
|---|---|---|
| B5 and A1 say "crash". The owner asks for "unplanned exit" as the word for the case. | "After a crash the clock restarts paused at the last stamp." | Use "unplanned exit" in the next version; the rule does not change. See `C09-rewind-interruption.draft.md`. |