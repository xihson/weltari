# C11 — Settings, models and frontend (draft for the next version)

This file collects changes to the settings, models and frontend component that the owner has agreed but that are not yet merged into a version file. The current baseline is `C11-settings-models-frontend.v1.md`, which is never edited. Each entry here gives the date, the change in plain sentences, and its owner source (the decision id of the owner's own words); at the next merge all entries are folded into a new file `C11-settings-models-frontend.v2.md` and this draft starts empty again.

## Agreed changes not yet merged

(none yet)

### 2026-11-06 — One context per character (owner; full text in D89)

D89 is the base for this component. Where this component or an entry above differs, D89 wins, except the points D89 lists as open.

### 2026-11-06 — Cache time in model configuration (owner asked; offer below is a proposal until the owner confirms it; checked in the providers' docs)

The engine estimates whether a cache is live: last call plus the model's cache time. The player sets the cache time when configuring a model. Proposal: one field, 缓存时长, filled by route.

| Route | The field offers | What the engine sends |
|---|---|---|
| Anthropic API; Anthropic models on OpenRouter | 5 minutes / 1 hour | `cache_control` without `ttl`, or with `"ttl": "1h"` |
| OpenAI GPT-5.6 and later, direct or on OpenRouter | 30 minutes / 12 hours | `prompt_cache_options.ttl` |
| Kimi direct | 5 minutes / 1 hour | `prompt_cache_options.ttl` |
| DeepSeek, Gemini; Kimi on OpenRouter; any other | A number the player may change | Nothing: the number serves the estimate only |

OpenRouter's sticky routing ends after 10 minutes of inactivity, so a 1-hour or 12-hour cache may miss after a longer gap when the next request lands on another provider. Sending `session_id` starts stickiness at once but does not lengthen it; `provider.order` turns it off and fixes the order (holding a provider this way is an inference, untested). OpenRouter responses carry `usage.cost` and cached tokens on every call; Anthropic's `count_tokens` is free but an estimate.

### 2026-11-06 — Coding harness: what changes in settings and quitting (source: D89, parts 2, 4, 5, 7)

Adds to the two entries above, which stay. `ruled` = the owner said it; **[reading]** = a reading of what the owner said.

| Rule | Change | Mark |
|---|---|---|
| D4 | "Nothing else changes" is replaced: pressing quit pauses the clock at once, the Narrator compacts and the characters in the scene reflect, then the program exits. | `ruled` (D89 30, 31) |
| D4 | The first time, the frontend tells the player 「退出会先压缩节省冷启动费用」 and that settings can turn this off. | `ruled` (D89 31) |
| D4 | Only those whose cache has not expired take part. Failures: `C08-compaction.draft.md`. | `ruled` (D89 32, 33) |
| D4 | Exit to main menu and exit to desktop behave alike. If the program is gone, nothing runs. | **[reading]** (D89 35) |
| D4 | The call in flight is still finished and stored, but the clock no longer runs until it ends. | `ruled` (D89 30); the first half **[reading]** |
| Cache-time entry above | The rule is settled: the engine estimates from the last call plus the model's cache time, and the player sets it in model configuration. The table by route stays a proposal until the owner confirms it. | `ruled` (part 4 A) |
| C4 | Where a provider's API gives free token and cost counts, those are used first. | `ruled` (part 4 F) |
| C5 | Its reason, "the end-of-turn summary is mandatory", falls away with RECAP. Keeping thinking stands. | **[reading]** |
| E2 | Options the player has not seen are replaced by new content. | `ruled` (H9) |
| G4 | A message to a present character keeps one tick until the character leaves. | `ruled` (part 5) |
| K5; A-section hot rule | A setting that changes a character's tool list waits for that character's next compaction. | **[reading]** (D89 6, kept repair) |
| Register, recent-messages row | Its uses at chat restart, scene entry and the chat-to-scene handoff fall away. | `ruled` (D89 2) |

Settings register, new or changed rows:

| Setting | Default | Range | Mark |
|---|---|---|---|
| Messages kept after a compaction (x) | 30 | The player may change it; range not decided | `ruled` (D89 24, part 4 G) |
| In-scene warning / forced line | 200K / 250K | Not decided | `ruled` (part 4 F) |
| Chat warning / forced line | 60K / 80K | Not decided | Numbers `ruled`; being a setting **[reading]** |
| Compact before quitting | On | On/off | Switch `ruled` (D89 31); default on **[reading]** |
| Group chat round cap (was 2) | 3 | Maximum 20 | `ruled` (H11) |
| "No reply" in a row before the engine refuses it | 10 | Not decided | `ruled` (H12) |
| Cache time, per model | By route | See the entry above | `ruled` (part 4 A); the offer is a proposal |

Open:

- **Closing the window or tab.** D4 counts it as a proper exit, D89 35 names only the two exit choices, and FE-T-09 says closing starts no new reflection. Case: the player closes the tab with the backend still running. Does the quit compaction run, and when does the first-time notice appear?
- **A cache time nobody entered.** Case: a Gemini model configured with the field left as it came. The table gives no starting number, and a wrong number means a skipped reflection or a cold one.
- **x and the recent-messages window.** The owner calls 30 an existing setting; the register says 20. See `C08-compaction.draft.md`.
- **A small model.** Case: a 128K model never reaches a 200K line. Waiting on the owner: the hand-over list of 2026-11-06, item 16.

### 2026-11-13 — The settled harness: settings, quitting and cache time (source: D89, parts 7, 9 and 10)

Adds to the entries above, which stay. Where a row below differs from an earlier entry, the row wins. Marks: `agreed-draft` = the owner said or agreed it in D89 (the entry of 2026-11-06 wrote `ruled` for this kind); **[reading]** = a reading of the owner's words, which the owner may correct. A **run** is one model's tool loop, from its start until it stops calling tools.

**Settings register: every setting this round touched**

| Setting | Default | What holds now | Changes | Status, D89 place |
|---|---|---|---|---|
| Messages kept after a compaction (x) | 30 | Counted in the context owner's own tool calls: the last 30 of them are kept, with everything that lies between them. It is the same setting as the register's "recent-messages window", whose default therefore becomes 30 and whose older uses have fallen away. If it is set so high that the kept part alone is over the line, the engine warns that the number should be lowered to avoid compaction loops. Range not decided. | Register row "recent-messages window" (20); the 2026-11-06 row on x; answers the open point "x and the recent-messages window" | `agreed-draft` · part 10, first to third answer. "Same setting" is the recommendation on record, not objected to |
| Run limit | 50 tool calls | The Narrator may make 50 tool calls since the player's last input; the player's interaction clears the count, a Scheduler notice does not. A character's run has the same limit of 50. | C02 E3's "per round" | `agreed-draft` · part 9, items 4 and 5; part 10, second answer (6a) |
| "No reply" in a row before the engine reminds and refuses | 10 | Counted separately for each place: the scene, each DM, each group. It can be changed and can be turned off. | The 2026-11-06 register row | `agreed-draft` · part 9, item 1 |
| Group round cap | 3, maximum 20 | Unchanged since 2026-11-06. | Register row (was 2) | `agreed-draft` · H11 |
| Idle pause | 5 real minutes | The number is unchanged. What restarts the timer changed: only the player's own activity and runs the player started; a run started by a notice does not. Activity now includes mouse movement and every key. Details in `C06-time.draft.md`. | D7 (the list of activity) | `agreed-draft` · part 9 continued 2026-11-13, question B |
| In-scene warning line (200K) and forced line (250K); chat lines (60K, 80K) | as 2026-11-06 | The warning line is counted over what the player has read, plus the tool calls. The picked line is never above the model's allowed window. **[reading]** The engine keeps it below the window minus the fixed part and the room for the reply, worked out when the model is configured. | C4; answers the open point "A small model" | `agreed-draft` · part 9 continued 2026-11-13, third answer; part 10, first answer (item 16) |
| The quit choice | shown at every exit | Two choices: "compact and leave" or "leave directly". Each time the engine recommends one of them from the current context size. This replaces the on/off switch "compact before quitting". | D4; the 2026-11-06 register row "compact before quitting" | `agreed-draft` · part 9 continued 2026-11-12, second answer; 2026-11-13, third answer (point 3) |
| Auto-choose at quitting | not stated | When on, the engine takes its own recommendation at each exit. **[reading]** The choice window is then not shown. | New | `agreed-draft` · part 9 continued 2026-11-13, third answer (point 3) |
| API price reminder | off | When on, the quit window shows two prices worked out by the engine: what compacting now costs, and what a cold start costs if the player does not compact and the cache has expired at the return. It is off by default, because no player wants to read at every exit that leaving or coming back costs money. | New | `agreed-draft` · part 9 continued 2026-11-13, fourth answer (point 3) |
| Cache time, per model | by route | The table by route of 2026-11-06 is confirmed. The player can always change the time. Where the provider's API has a time, the box is filled in with it beforehand. **[reading]** Where it has none, the box starts at 5 minutes (the recommendation on record, not objected to). | The 2026-11-06 cache-time entry ("a proposal"); answers the open point "A cache time nobody entered" | `agreed-draft` · part 10, fourth answer (L1, L2) |

**Decided here in full**

| Rule it changes | What holds now | A case where it helps | Status, D89 place |
|---|---|---|---|
| D4; the 2026-11-06 rows on D4 | Quitting, in order: (1) the player presses quit, and the clock stops at once; (2) the quit window shows the two choices and the engine's recommendation, and the two prices if the price reminder is on; (3) with "compact and leave", the exit is treated as an interruption at the player's reading position, the Narrator compacts and the characters present reflect from there, then the program exits; with "leave directly", nothing is compacted; (4) tool results that are waiting for the player to read on are not worked out; they return after the player has come back and read on. Who takes part and what a failure does: `C08-compaction.draft.md`. | The player quits with 30K of context: a cold start at the return costs little, and the engine recommends "leave directly". At 190K it recommends "compact and leave", since the whole 190K would otherwise be paid again in full once the cache has expired. | `agreed-draft` · part 9 continued 2026-11-12, second answer; 2026-11-13, third and fourth answer. The two figures in the case are illustrations, not rules |
| D4, D3 (4); FE-T-09; answers the open point "Closing the window or tab" | Closing the tab or window counts as quitting where the engine can detect it, and a prompt appears at closing. **[reading]** A browser shows only its own short question at closing, so the backend does the quitting work; a page reload also looks like a disconnect, so the backend waits out D3's short grace period before it treats a disconnect as quitting. | The player closes the tab in the middle of a scene. After the grace period the backend treats it as an exit. | `agreed-draft` · part 9, item 12 |
**One sentence here, written in full elsewhere**

| Rule here | What holds now | In full | Status, D89 place |
|---|---|---|---|
| D5 | A forced compaction ends with a "continue" button and leaves the text box open; a failed one shows the real reason and a retry. | `C08-compaction.draft.md`; `architecture/frontend-notes.md` FE-N-29 | `agreed-draft` · part 10, first answer |
| D5 | When a character is called and her reflection is not written, or a run was ended after three refusals for calling a tool in the wrong place, the frontend shows a notice with retry and offers a rewind. | C03 v4; `C12-tool-design-rules.draft.md`; FE-N-30, FE-N-31 | `agreed-draft` · part 10, second answer |
| A3, K5 | Installing a plugin brings the suggestion to compact now. | `C10-gm-mcp-plugins-world.draft.md`; FE-N-32 | `agreed-draft` · part 10, second answer (14a) |
| G4, G12 | A disabled character keeps her contact entry and her history; the player's messages to her stop at one tick. | C03 v4 | `agreed-draft` · part 10, third answer (item 17) |

**Open**

| Question | Case | Recommendation |
|---|---|---|
| The default of auto-choose is not stated. | A new player quits for the first time. | Off: the owner says the choice appears at every exit. A player who tires of it turns auto-choose on. |
| How does the engine form its recommendation? The owner names only "the current context size". | 30K of context against 190K. | Recommend "compact and leave" when the context is large enough that a cold start would cost clearly more than compacting; use the two prices the engine already works out for the price reminder. Thresholds to be set with real prices. |
| The first-time notice 「退出会先压缩节省冷启动费用」 (2026-11-06) was written for a single flow with a switch. | The first exit now shows a window with two choices. | Drop the separate notice and put its sentence into the window as the explanation of "compact and leave". |
| Which choice applies when the tab is closed? No window of ours can be shown there. | The player closes the tab at 180K. | With auto-choose on, the engine's recommendation. With it off, "leave directly": nothing is paid for and no memory is shortened without the player's choice. |
| The third answer lets the player leave the price reminder on "Auto"; the fourth says it is off by default and does not say what "Auto" would do. | The settings page for the price reminder. | A plain on/off switch, default off. Ask the owner whether "Auto" is still wanted. |
| What does the contact list show for a disabled character? Decided here, not yet answered. | Mia has died in the story and is disabled. | Keep her entry in place, greyed, with one objective line that she is disabled; no new messages are delivered (one tick). |
