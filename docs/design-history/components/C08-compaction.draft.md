# C08 — Compaction: draft of changes for the next version

This file collects changes to the compaction component that the owner has agreed but that are not yet merged. Each entry gives the change, its status and its source (the owner's verbatim `-source.md` file or the decision that agreed it). At the next merge the entries are folded into a new version file (`C08-compaction.v2.md`, then v3, …); `C08-compaction.v1.md` and every earlier version stay unchanged. Open questions and conflicts listed in the current version are answered here first.

## Entries

(none yet)

### 2026-11-05 — Ready redefined; the switch is its own moment (owner, in conversation; checked against every use of Ready in C02, C03, C08, C09, C11, C12)

Replaces the Ready term, B5, B6, B7 and the owner's note on C02-b81 (world documents valid only once the new context is in use). Forced compaction is unchanged: everything takes effect at once.

- **Ready:** the moment a background compaction is formally finished: the Narrator has called all its compaction tools and every reflection the compaction started is written. This closes X7 and matches C09's and G1's use of Ready for the rewind point.
- **At Ready, results take effect:** new memory files, public documents, passer-by short memories. A chat uses the new memory from its next call; a running call keeps what it has. The frontend's notice comes here.
- **Switch (切换):** at the first Narrator call of the next round after Ready, whether the round was started by input or a notice, the Narrator and the characters in the scene change to the new context together. A running round finishes on the old context, because a running tool loop cannot change context. Wherever the documents mean this change of context, read "switch" for "Ready": Q1, Q2, E14, the re-check tool joining (X6, C12 K1), plugin tool changes (C12 K2), and Q5's recommendation (engine facts are filled at the switch).
- **The window:** the Started–Ready window stays the time between Started and Ready (C2's queue, B8). The new context holds the summary plus every turn played after Started up to the switch.
- **Exception, a disable:** it stays pending at Ready and is decided by the re-check after the switch, against what was played after Started.
- **Failure:** if any part is unwritten there is no Ready, and nothing takes effect.
- **Rewind:** a rewind before Started has none of this compaction. Between Started and Ready the results are copied by range and take effect at landing; the switch comes at the next round, and an open round at the landing finishes first (replaces "end of the first turn", 2026-11-04).
- **Exit:** exit waits for Ready; the switch comes at the next entry.

### 2026-11-05 — A character's line starts a compaction; hitting a line during a compaction (owner: the engine decides what fits; no effect on play)

- **A character reaches its line, no compaction running:** the engine starts a background compaction, with Started at the last read position as usual. The character's reflection is its compaction reflection and must write EVENT memory. Only that character's call waits, for this reflection; it then switches early. The Narrator and the others go on and switch as usual. There is no separate line reflection.
- **A character reaches its line during a compaction:** no second compaction. Its call waits for its compaction reflection, or goes on at once if that is written, and it switches early (2026-11-04).
- **The Narrator reaches the forced line during a background compaction:** B8 stands: play stops and waits. At Ready the switch happens at once, between two calls, without waiting for the next round. If the background compaction fails, the engine runs a forced compaction there; that failing is an error with retry.
- **The Narrator reaches the forced line after Ready, before the switch:** the switch happens at once.
- **A failed reflection of a character at its line:** an error with retry for that reflection; the compaction has no Ready until it is written.

Correction to the entry above: "a running tool loop cannot change context" is too strong. A running call cannot change context; between two calls the context can be rebuilt. Waiting for the next round is a choice, keeping the old end-of-turn behaviour; the forced line is the exception.

### 2026-11-06 — One context per character (owner; full text in D89)

D89 is the base for this component. Where this component or an entry above differs, D89 wins, except the points D89 lists as open.

### 2026-11-06 — Coding harness: what changes in compaction (source: D89, parts 2, 4, 7, 8)

Adds to the entry above, which stays. `ruled` = the owner said it; **[reading]** = a reading of what the owner said.

| Rule | Change | Mark |
|---|---|---|
| E3; X3 | Replaced: every compaction, the Narrator's included, keeps the last x messages (setting, default 30, no token cap). Thinking is not kept. Earlier EVENTs stay. | `ruled` (D89 24, part 4 G) |
| 2026-11-05 "the window" | A character's new context is the fixed part, memory, EVENTs, the last x and anything delivered after Started, with labels as delivered. | **[reading]** (D89 25) |
| New: which x | A character's x are its last x across all its conversations; quiet conversations get nothing extra. | `ruled` (D89 26) |
| New: whispers | Each character's last x hold only what was delivered to it, so a whisper stays with its receiver. | **[reading]** (H15) |
| A1, for characters | Two pairs of lines: outside a scene 60K warning, 80K forced; in a scene 200K, 250K. The process is identical. "The Narrator's line + 40K" is dropped. | `ruled` (D89 17, part 4 F) |
| A1, counting | Lines do not count the fixed part. A provider's free token and cost counts are used first. | `ruled` (part 4 F) |
| A2 | The room kept for the scene-entry chat package and the folding of RECAPs fall away. | `ruled` (D89 2) |
| New: chat compacts | At its warning line a background reflection runs; at its forced line that character's call waits. There is no Narrator part; Ready means its reflection is written. | `ruled` (D89 19, 20) |
| 2026-11-05 "a character reaches its line" | During a background compaction a character can still be called and answers on its latest context. "Only that character's call waits" now holds only at the forced line, and for a bring-back after a leave. | `ruled` (D89 22) |
| Same entry | A character's line starting a scene compaction stays only as a safety net. | **[reading]** (D89 23) |
| New: reflection steps | Every reflection keeps the personality step, chat reflections included. | `ruled` (D89 27); chat part **[reading]** |
| New: EVENT | The EVENT tool also writes what happened in chat, with a field saying where. Details wait for the memory-system design. | `ruled` (D89 28) |
| Same | The EVENT step is must-call whenever the context shortens. | **[reading]** (D89 29) |
| E8 and reflections | Each compaction updates the memory and world files. | `ruled` (H14) |
| Same | A Narrator compaction does both (E8 plus reflections); a chat character's compaction updates its memory only, having no Narrator part. | **[reading]** |
| 2026-11-05 "Exit" | Replaced: quitting compacts the Narrator and reflects the characters in the scene, then exits; after it they get the last x messages. A setting turns this off. | `ruled` (D89 31) |
| Same | A background compaction running at the press finishes first, no second one starts, and the switch comes at the next entry. | **[reading]** |
| New: who takes part | Only those whose cache has not expired. Characters outside the scene take no part. With nothing new since the last reflection there is nothing to do. | `ruled` (D89 32); the rest **[reading]** (D89 34) |
| New: failures at quitting | A failure tries once more; two failures do not stop the exit; a failure followed by an expired cache stops at once; a crash does nothing. | `ruled` (D89 33) |

Open:

- **How x counts.** Case: one message with four tool calls around it. Is that one or five? And is x the same setting as C11's recent-messages window, default 20? Waiting on the owner: the hand-over list of 2026-11-06, item 6.
- **The cache check away from quitting.** D89 32 says every start of a reflection or compaction checks the cache, but the owner said it while discussing quitting. Case: a chat character passes 60K on its first message after a night away, with its cache cold. Does the reflection run or is it skipped?
- **Narrator cold, characters warm at quitting.** C1 has reflections share the compaction's prefix. Case: the Narrator's cache expired and A's has not. Does A reflect alone?
- **Part of a quit fails.** Case: the Narrator's part is written and one reflection fails twice. Waiting on the owner: the hand-over list of 2026-11-06, item 10.
- **The switch and characters' own runs.** The 2026-11-05 entry changes context at the next Narrator call. Case: after Ready, a notice starts A's run before that call. Old context or new?
- **The Narrator's own lines (Q8).** Part 4 settled the character lines only. Case: a Narrator line above 200K makes a character reach its line first, so the safety net above would be the normal path.
- **Leaving at 150K.** Case: A leaves a scene at 150K, above the chat line of 80K. Waiting on the owner: the hand-over list of 2026-11-06, item 12.

### 2026-11-13 — The settled harness: compaction as a whole (sources: D89, part 9 continued 2026-11-12 and 2026-11-13, part 10; SP42, section 5)

Adds to the entries above, which stay. Where a row below differs from an earlier entry, the row wins. Marks: `agreed-draft` = the owner said or agreed it in D89 (the entry of 2026-11-06 wrote `ruled` for this kind); **[reading]** = a reading of the owner's words, which the owner may correct; **[SP42]** = a fix from the specialist review SP42 that needs no owner decision and that no owner answer changes.

Words used here. **Background compaction:** the one that starts at the warning line and runs while play goes on. **Forced compaction:** the one at the forced line, during which the player waits (v1 says "blocking compaction" and "hard cap"). **Quiet reflection:** a character's background reflection at her own warning line. **x:** the number of messages kept after a compaction. **Read:** the player has revealed the content on screen. **Pre-generated content:** content the models wrote ahead of the player's reading.

**Decided here in full**

| Rule it changes | What holds now | A case where it helps | Status, D89 place |
|---|---|---|---|
| A1 (what is counted); B3 | The warning line is counted over what the player has read, plus the tool calls, not over pre-generated content. The line itself is a setting (200K in a scene). A background compaction therefore never holds unread content: an interruption before it changes nothing in it, and a rewind to a point before it works the count out again from there. The fixed part stays uncounted (2026-11-06). **[reading]** "Plus the tool calls" means the tool calls and results that belong to the read part. | The player has read 180K; the Narrator and Mia have written 30K ahead. No background compaction starts yet. It starts when the player's reading passes 200K, and Started is that reading position. | `agreed-draft` · part 9 continued 2026-11-13, third answer (point 2) |
| B2, B8 (second sentence) | Background compactions never overlap. While one is running, no second one starts. A finished one switches over after a player round, as the 2026-11-05 entry says. | The warning line is crossed again during the Started–Ready window of a running compaction: nothing new starts. | `agreed-draft` · part 10, first answer (6c) |
| B8; the 2026-11-05 row "the Narrator reaches the forced line during a background compaction" | Forced compaction has priority over background compaction, for the engine's stability. A background compaction is built only from what the player has read. If the context that is really sent to the model, pre-generated content included, meets a limit first (the forced line, or the model's own window), the background compaction is given up and the forced compaction runs, with the player waiting a little. This is expected to be rare. **[reading]** This replaces B8's "play stops and waits for the background compaction to finish". | The player stopped reading at 150K. The models have generated ahead to the model's window. No background compaction could start, since reading never passed 200K. The engine runs the forced compaction now. | `agreed-draft` · part 9 continued 2026-11-13, fourth answer (point 2) |
| D1, D2 | A forced compaction stops the Narrator's response and compacts first; then play goes on with what there is. It does not resume by itself: it waits for the player to press "continue", and the text box is left open. Steps below. **[reading]** It is the same process as a background compaction: it too summarises only what the player has read and carries the unread rest into the new context; only the waiting differs. This replaces D1's "it starts only when all earlier output has been accepted". | The forced line is met in the middle of a long round. The Narrator stops, the screen shows 「故事整理中…」, then a "continue" button. The player presses it and the Narrator goes on from where the story stood. | `agreed-draft` · part 10, first answer (6c); the reading is from part 9 continued 2026-11-13, fourth answer |
| E3; the 2026-11-06 row on E3; answers the open point "How x counts" | x is counted in the context owner's own tool calls: the last x of them are kept, with everything that lies between them (the player's messages, delivered text, notices), which is not counted. Default 30. It is the same setting as C11's recent-messages number. The compaction system itself does not depend on x. | Mia's last 30 tool calls are 22 says, 5 attempts and 3 DMs. Her new context keeps them and the Narrator's sentences, the player's lines and the two notices that lie between them. | `agreed-draft` · part 10, first to third answer (6a), "What is settled". "Same setting as C11's" was proposed and not objected to |
| New: a guard against compaction loops | After a compaction the next one starts only when something new has arrived. If the kept messages alone are already over the line, the engine does not compact again and again; it warns the player that there is too much context and that the number of kept messages should be lowered to avoid compaction loops. | The player sets x to 400. After a compaction the kept part is still above the line. The engine warns once and waits for new content instead of compacting in a loop. | `agreed-draft` · part 10, second answer (point 2) |
| The 2026-11-06 rows on the two pairs of lines; answers the open point "Leaving at 150K" | Raised lines stay raised until a compaction or reflection is written. A character who leaves a scene keeps the in-scene lines until her leave reflection is written; the chat lines apply to her only after it. | Mia leaves at 150K, above the chat forced line of 80K. She is not forced to compact at the door: her leave reflection runs as usual, and after it her context is short again. | `agreed-draft` · part 10, first answer (item 12) |
| B5, B6; the 2026-11-05 "window" and "switch" entries; answers the open point "The switch and characters' own runs" (C04's Q15) | A background compaction replaces the past part of a context with its summary. Everything after that point, notices included, enters the context normally. A run that happens in between uses the old context. **[SP42]** A character switches only between runs, and for a character Started is her last complete step at or before the reading position. | After Ready, a calendar notice starts Mia's run before the Narrator's next call. The run uses her old context; she switches when it has ended. | `agreed-draft` · part 10, second answer (Q15); SP42 finding 11 |
| E10; open question Q6 | A minor character (a person the Narrator speaks for, with no memory file of her own) has her memory in the place's document. At compaction the model updates there what that person knows about the player and about other characters. This is one record, which answers Q6. | The baker has seen the player five mornings. After the next compaction the bakery's document says that the baker knows the player by sight; next time the Narrator lets her say 「又是你呀」. | `agreed-draft` · part 10, third answer (item 18) |
| The 2026-11-05 "Exit" entry; the 2026-11-06 rows on quitting | Quitting offers two choices at every exit: "compact and leave" or "leave directly". Compact and leave is treated as an interruption at the player's reading position, and the compaction starts from there. Leave directly compacts nothing. The single on/off switch of 2026-11-06 is replaced by this choice. The window, its recommendation and its settings are in `C11-settings-models-frontend.draft.md`. | The player quits while 20 sentences are unread. With "compact and leave", the unread sentences are void as at any interruption and the summary covers what was read. | `agreed-draft` · part 9 continued 2026-11-12, second answer; 2026-11-13, third answer (point 3) |
| New: results that wait for the reader, at quitting | A tool result that is waiting for the player to read on is not worked out at exit. When the player comes back, the engine goes on as normal and the result returns once the player has read up to the call. | Mia's group message is waiting for the player to read three more sentences. The player quits. Nothing is sent; after the return, the message goes out when the player has read them. | `agreed-draft` · part 9 continued 2026-11-12, second answer |
| The 2026-11-06 row "who takes part"; answers the open point "The cache check away from quitting" | The check whether a cache has expired is made only at quitting. Away from quitting, a chat character reflects as usual when she reaches her line, cache warm or cold (V1 design). | Mia passes 60K on her first message after a night away. Her reflection runs. | `agreed-draft` · part 9, item 12 |

**Failures: what is cancelled and what must finish**

| What fails | What happens | Rule it changes | Status, D89 place |
|---|---|---|---|
| A background compaction | It is cancelled. No error is shown and play goes on until the forced line or a manual `/compact`. | B2: agrees; see the open point on B2's one retry | `agreed-draft` · part 10, first and second answer (item 11, point 3) |
| A quiet reflection at a character's warning line | It is cancelled in the same way and waits for the forced line or a manual compaction. | The 2026-11-05 row "a failed reflection of a character at its line" now holds only at the forced line | `agreed-draft` · part 10, first answer (item 11) |
| A forced compaction | It must exist and must finish. A failure shows the real reason and a retry; play waits. **[reading]** B10's fallback (the engine assembles a simple state and play continues) no longer applies. | B10; D1 | `agreed-draft` · part 10, second answer (point 3) |
| A leave reflection | It must finish. Until it is written the character cannot be called, and Scheduler notices and reminders to her wait. The frontend's notice with retry or rewind appears only when she is actually called, by the scene or the Scheduler, and is not ready. The rewind it offers points to a time before the reflection was triggered. **[reading]** After an unplanned exit the engine retries an unfinished leave reflection by itself at the next start. | C2; the 2026-11-06 row "failures at quitting" ("a crash does nothing" does not cover leave reflections) | `agreed-draft` · part 10, second answer |
| A reflection or the Narrator's part at "compact and leave" | It must finish in the same sense: each finished part stands, and what is unwritten is owed. At the next entry the world does not go on with a failed reflection: the player retries or rewinds. **[reading]** The exit itself is still not held back by two failures (D89 point 33). | The 2026-11-06 row "failures at quitting" | `agreed-draft` · part 10, first answer (item 10) |

**A forced compaction, step by step**

1. The engine finds, before a call, that the context meets the forced line or the model's own window. It stops the Narrator's response.
2. The Narrator's model writes the compaction. **[reading]** It summarises what the player has read; the unread rest is carried into the new context.
3. The frontend shows that the story is being organised (D2's 「故事整理中…」). The text box stays open.
4. When the compaction is written, everyone switches at once (2026-11-05: forced compaction takes effect at once).
5. The player presses "continue". The Narrator goes on with what there is.

**One sentence here, written in full elsewhere**

| Rule here | What holds now | In full | Status, D89 place |
|---|---|---|---|
| A1 | The line a player picks is never above the model's allowed window. | `C11-settings-models-frontend.draft.md` | `agreed-draft` · part 10, first answer (item 16) |
| E6 | Every new context of a character holds her open tasks in full. | `C05-tasks-scheduler.draft.md` | `agreed-draft` · part 10, first answer (item 13) |
| F3; C12 decision 3 | When a plugin is installed, the engine suggests compacting now, so that the new tools reach the models. | `C10-gm-mcp-plugins-world.draft.md` | `agreed-draft` · part 10, second answer (14a) |
| C1, C2 | A character whose leave or quit reflection is unwritten is unavailable; what reaches her side is in C03 v4. | C03 v4 | `agreed-draft` · part 10, second answer |
| G1 | The rewind offered when a reflection keeps failing is an ordinary rewind target. | `C09-rewind-interruption.draft.md` | **[reading]** · part 10, "What is settled" |

**Open**

| Question | Case | Recommendation |
|---|---|---|
| B2 lets the engine try a failed background compaction once more before giving up. The owner says a failed background compaction "is simply cancelled". Does the one silent retry stay? | The provider returns an error once at the warning line. | Keep the single silent retry, then cancel. D89 records the owner's answer as agreeing with B2, and a retry costs the player no wait. |
| B10 is not withdrawn in the owner's words; "a forced compaction must run" speaks against it. | The forced compaction fails three times in a row. | Drop B10: show the reason and the retry (FE-M-03) and keep play waiting. A world running on an engine-made state would have no memory or world files updated. |
| Which count does the forced line use: what the player has read, or the context that is really sent? | Read 150K, sent 260K, forced line 250K. | The context really sent. The forced line protects the model's window; the read-based count is for the warning line only. |
| D2 refuses a scene message while a blocking compaction runs and keeps the text in the box. The owner now says the text box is left to the player. | The player types during 「故事整理中…」 and presses send. | Keep D2 while the compaction runs (the text stays in the box). After it, a sent message counts as the player's input in place of pressing "continue". |
| The background compaction is given up when a limit is met first. What if it is seconds from Ready? | Background compaction started at 200K read; the models then generate ahead to the forced line. | Follow the owner's words: give it up and run the forced compaction. Simpler, and rare. Ask the owner whether a nearly finished one may be awaited instead, as B8 did. |

Still open from the entry of 2026-11-06 and not answered by the owner: "Narrator cold, characters warm at quitting" and "The Narrator's own lines (Q8)".
