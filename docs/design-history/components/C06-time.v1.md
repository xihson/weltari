# C06 — Time (version 1)

Written 2026-11-03 (phase 2 of the component reorganisation, D86) from the index `components/_index/classification.md` (C06 table and its secondary list), `conflicts-found.md`, `unclassified.md`, the sources each row names, and the owner answers given after the index (D81–D85). This file is the **baseline of past decisions** for this component. Later owner changes go first into `C06-time.draft.md` and are merged into a new version file; this file is then kept unchanged.

**Status tags.** `ruled` = a numbered ruling (W id) still in force as written. `agreed-draft` = agreed by the owner but not yet a numbered ruling (D61 drafts, owner answers D62–D85), or a ruling whose current text comes from such a later source.

**Sources in brackets.** "rulings" = the rulings record (W ids; its §1–12 body is stale since round 37, so the text below follows the newest source); "D61" = the consolidated A06 draft on sites, backdrops and meetings (D-A04-… ids); "Dnn" = the owner's verbatim answers of round Dnn; "FE" = the frontend notes; D65/D66 = research reports.

---

## Purpose

Time covers the **world clock** of each world (when it runs, when it stops, how fast it runs), how **fictional time** moves forward (the running clock, travel, the Narrator's time jumps, the player's skips and sleep), the **calendar** the clock uses, and how times are stamped and reported to the models and the player. Tasks and all time-driven engine actions run on this clock through the Scheduler (C05).

## Related components

- [C01 principles](C01-principles.v1.md): append-only ledger; fictional time as the ruling clock.
- [C02 Narrator](C02-narrator.v1.md): `set_scene` and its extra-time field, the time hint and refreshers, notice rounds, waiting for the reader.
- [C04 chat](C04-chat.v1.md): time in DMs and groups.
- [C05 tasks and Scheduler](C05-tasks-scheduler.v1.md): the chain of wake-ups, tasks passed by a jump, rules counted in fictional time.
- [C07 map and places](C07-map-places.v1.md): travel time between places, home as a functional place, time-band images.
- [C08 compaction](C08-compaction.v1.md): compaction never moves time.
- [C09 rewind and interruption](C09-rewind-interruption.v1.md): rewind targets, atomic skips, freezing after a rewind, crash recovery.
- [C10 GM, MCP, plugins, world creation](C10-gm-mcp-plugins-world.v1.md): the start date at world creation; plugins never touch the clock.
- [C11 settings, models, frontend](C11-settings-models-frontend.v1.md): the clock display, the pause menu, flow-rate and idle settings.
- [C12 tool design rules](C12-tool-design-rules.v1.md): ordering by ledger or fictional time; truthful refusals.

## Terms used in this document

- **Fictional time**: the time on a world's clock, inside the story. **Real time**: wall-clock time of the player.
- **Flow rate**: how many fictional seconds pass per real second (1× = the same speed).
- **Stamp**: the fictional time written on a ledger record when it is appended.
- **Ledger**: the append-only record of everything that happened in a world (C01).
- **Idle pause**: the automatic stop of the clock when the player has done nothing for a while.
- **Time jump**: a forward move of the clock in one step (the Narrator's `advance_time`, a player skip, sleep, travel).
- **Consent window**: a frontend element in which the player accepts or declines (owner rule: never "card").
- **Waiting for the reader**: a tool whose result the engine returns only after the player has read up to the call (C02).
- **The Scheduler**: the engine's timer chain (C05).

---

## Current decisions

### A. The world clock

**A1 — One clock per world, running only while the player plays it.** While the player plays a world, its clock runs with real time × the flow rate and jumps forward at skips, sleep, travel and approved time jumps. It stops at the **idle pause**, at **ESC**, when the player **quits** (once the model call in flight has ended), and after a **rewind** until the player's first input; after a crash it restarts paused at the last stamp. No page pauses it (map, settings and chat alike). Other worlds never move: a world's clock runs only while the player plays that world. While a world's clock stands, nothing time-driven fires in it. This replaces, for V1, the July 2026 rule "the world clock never advances without user action". `agreed-draft` [D-A04-01; W391 (2)–(3); W384; W427; W435; W426]

**A2 — Stamps.** There is no time ledger and no step that estimates durations: fictional stamps are written when an event is appended to the ledger and never changed, and what the clock says is what happened (no catch-up check). Every record stores its stamp in **milliseconds** (an integer, written once). The official frontend shows seconds, and time-bearing tool results for the Narrator and characters state the time to the second. Records with equal stamps are ordered by ledger position. Models write clock times in prose only from tool values and need not repeat the seconds. `ruled` [W7; W10; W388; W393; W145]

**A3 — V1 uses the single-line clock.** V1 has one background clock (real time × flow rate, idle pause, frozen after a rewind); every record is stamped when written. The residual drift between generation and reading (reading lag × rate) is accepted. The "stable state" design (the clock waits until the player has read everything, effects happen at acceptance, narrated beats take story time) is kept as **V2 design**, not V1. `ruled` [W384] — its sentence "effects of tool calls take effect at generation as provisional" is replaced by A5.

**A4 — Chat reads the clock directly.** There is one clock for the whole world; time in DMs and groups is the current clock time at once, never waiting for the scene to be read. Characters' knowledge and memory are their own understanding, never "out of date". `ruled` [W371]

**A5 — Time-changing tools wait for the reader; time-reading tools do not.** `set_scene` in every form and every tool that moves time (`advance_time` and any other) stop the Narrator's generation; the engine returns the result only when the player has read up to the call and, where a consent window applies, approved it (in Auto mode, reading counts as approval). The time change and every other effect happen at that moment, at the fictional time of that moment, and the result states the arrival time and the time spent. Nothing after the call is generated before the player has read it, so moves and time changes are never provisional. A tool that only reads the time returns the current clock time at once. `agreed-draft` [D-A04-03 (owned by C02); W384 part; FE-A04-03]

**A6 — Time added by a move or jump starts at acceptance.** The added time of a move or jump counts from the moment the player approves (the approval click, or reading in Auto mode). `ruled` [W373; D-A04-03 (4)]

**A7 — Flow rate.** The default flow rate is **1×**. The player may change it (a setting, 0.1× to 10× in the official frontend). At other rates time still only moves forward: what happened, its order and every time rule stay the same; only the real length of a fictional span changes (a 30-minute wait lasts about 33 real minutes at 0.9×). Rules counted in fictional time stay in fictional time at every rate, and the setting states the effect plainly. Rates far above 10× (e.g. 72×) are an edge case the engine handles only reasonably; mismatches between backdrop and text, and consent windows expiring while being read at high rates, are accepted. A flow-rate change cancels and recomputes the Scheduler's wake-up at once. `ruled` [W82; W408; W379; W392; W423]

**A8 — Settings: one global default, each world may override.** Time settings such as the flow rate are one default that each world can adjust; later docs must say which settings are global and which per world. Settings are not rewound. `ruled` [W87; W12 part; W265]

### B. Pausing

**B1 — The idle pause, decided by the server.** The frontend reports activity (typing, clicking, scrolling, every revealed sentence), throttled; the server decides the idle pause. Reading and automatic sentence reveal count as activity and reset the idle timer; so do the Narrator still generating and a running chat call or group series. The threshold is a user setting, **default 5 real minutes**, adjustable. `agreed-draft` [D-A04-02 (1), (5); W82; W374; W380; W391 (1); W422]

**B2 — Every pause and resume is a ledger event.** Idle pause (actor: engine), ESC (player), quit (player, after the call in flight), restart after a crash (engine, reason `restart`) and the post-rewind freeze each write a durable event with the reason, the frozen fictional time and the real time; a resume records who and how (`continue`, `esc`, `first_input`). Two events, never an update; the clock state is derived from the latest. At the idle pause the engine sends the clock state `{fictional_ms, at, rate, state: paused, reason: idle, idle_threshold}` and the Scheduler's wake-up is cancelled. `agreed-draft` [D-A04-02 (2)–(3)]

**B3 — The pause menu.** ESC opens a pause menu, and an idle pause opens the same menu by itself, saying why (e.g. "已暂停：5 分钟没有操作") and showing the frozen fictional time, so the player always sees a clear pause signal. After a reconnect the menu opens from the caught-up clock state. The world resumes **only** through the menu's "Continue" button or ESC, never from a stray mouse move. `agreed-draft` [D-A04-02 (4); W391 (2); FE-A04-02]

**B4 — No prompt ever sees a pause; no "where you stopped" marker.** Pause and resume events are engine-only and are never read by any prompt builder; a pause is not a unit and never moves a rewind landing point. There is no "where you stopped last time" rewind marker, because players press ESC often. `agreed-draft` [D-A04-02 (6)–(7); D61-T20; D61-S9.2-5]

**B5 — Quitting and crashes.** A proper exit (the frontend's quit, closing the app window or browser tab) pauses the world like an idle pause; the model call in flight is finished and stored, its requested tool calls run on return, and the clock keeps running until that call ends. After a crash the clock restarts paused at the last stamp, so stamps never go backwards. Details are in C09 and C11. `ruled` [W427; W435; W426]

**B6 — The frontend clock shows engine time.** The frontend shows a clock that moves every second (date and time to the second) and never keeps its own time: the server sends a clock-state event on every change (start, idle pause, ESC pause or resume, quit, rate change, every jump, rewind landing, freeze and its release, reconnect); while running, the display interpolates from the last anchor; it re-syncs on every anchor, every incoming stamp, on reconnect and when the tab becomes visible. Jumps forward show at commit; only a rewind makes it jump back, to the landing time, then frozen until the first input. At the idle pause it stops with the server; a sub-second correction is never shown as a step back. The clock and the time-band backdrop follow engine time, which may run slightly ahead of the passage being read. `agreed-draft` [D43 §3.3 (owner confirmed the clock reading); FE-A04-01]

### C. How fictional time moves forward

**C1 — The ways time moves.** Fictional time moves only through: the running clock; moves (`set_scene` with a place; travel time is computed from the place difference); the Narrator's time jumps; the player's skips and sleep. **Compaction never advances time.** There is no "jump to the next scene" button. `ruled` [W83 part; W250]

**C2 — The engine supplies only the minimum; the Narrator adds the rest.** Real play time is the floor: time always runs while the player plays. Extra time is added by the Narrator with `advance_time`; the Narrator does not fill a per-turn elapsed value (step-by-step bookkeeping would cost creativity), and its prompt tells it to use `advance_time` freely. `advance_time` has **no cap** per call or per compaction window. There is no minimum duration per round. `ruled` [W8 part; W81; W247; W393]

**C3 — `advance_time` needs the player's consent.** The frontend replaces the text box with options; allowing is the normal case; rejecting needs two presses (「确认拒绝？」), so that it is not done by mistake, and hovering the reject button shows an out-of-character warning ("OOC Warning. Use only when you do not demand to."). On a reject the Narrator gets the real reason: the player rejected it, possibly for an out-of-character reason; the tool's capability is advancing time; continue the narration normally from the current scene. A message typed while the consent window waits counts as a refusal: the result tells the Narrator that the player wrote a change, suggestion or adjustment. `ruled` [W168; W174; W247; W394 (2)]

**C4 — What a time jump returns.** The Narrator need not query the time before `advance_time`. Its result states the jump from and to (e.g. "from 20:00 to 23:30"), as does every result that changes the place; every time a tool returns is the full time with the date. Background changes caused by the clock arrive as Scheduler notices. `ruled` [W394 (1); W430]

**C5 — Commitments passed by a jump.** The Narrator's time-jump consent window shows the commitments (tasks) the jump would pass and their times; if the player rejects, the Narrator renders it naturally (e.g. a character: "something came up, I can't go after all"). After **every** time jump, including the player's own skips, the tool result lists every task in the next **48 fictional hours**, clearly marked as hints, so the Narrator controls the pacing for the player's world. `ruled` [W248; W268; W11 part]

**C6 — One move consent window covers travel and extra time.** `set_scene` gets a clearly named extra-time field (names under study, e.g. `plus_advance` / `then_advance`), so a move and an added stretch of time are one call with no confirmation round trip. The player sees **one** move consent window; the frontend shows whatever the call changes: the travel time, the extra time and the commitments the trip would pass. `agreed-draft` [D69 C; D70 (field); D81 P11; W398 (1)] — the field itself is owned by C02.

**C7 — Player-caused time needs no further permission.** Time advances the player causes directly (the go-now press, a map move, a player skip) need no consent window; only the Narrator's own time jumps ask. A player skip that would pass an appointment shows a one-line non-blocking note ("this skip passes: meeting with X at 18:00"), then skips. A player skip is capped at **48 fictional hours**. Pressing skip while the Narrator is still narrating interrupts like a map press: what was shown counts, then the skip. After a skip the Narrator decides with `set_scene` who leaves the scene (not "everyone else leaves"); the player may skip at any time, also inside a scene, and the Narrator renders it. `ruled` [W176; W396 (1); W395 (2)–(3); W327; W56 part]

**C8 — Sleeping at home.** Sleeping at home is a tool call of the functional place "home", pressed by the player like a map press. It is a required call with a deadline of N Narrator rounds (setting, default 5): within the N rounds the engine sends no hint; at the deadline it reminds the Narrator once more, then refuses every tool call with the reason that only the time skip is allowed. If the player's sleep carries a wake-up time set in the frontend, the hint and the refusals state it and only `advance_time` to that time is accepted. The press is the approval: no consent window and no interruption. `ruled` [W395 (1) as answered by W417; W425; W253]

**C9 — A time target already in the past.** If a time tool's target is earlier than the current time when the call is executed (e.g. a wake-up time already passed at a high rate), the tool reports truthfully that the time has passed and gives the current time; nothing jumps. `ruled` [W430]

**C10 — Long jumps.** The effects of one jump reach the Narrator as notices ordered by fictional time, ties by ledger order, after the jump's result. In a long jump, expiries and reminders each fire in time order, and presence is refreshed **once at the end**. What counts as a long jump is a setting threshold. `ruled` [W397 (1)–(3); W58; W420 part]

**C11 — Every rule states its ordering.** For every tool and rule the design states whether it orders by ledger position, by fictional time, or both (e.g. who proposed first = ledger; task expiry = fictional time; rewind target = both). `ruled` [W188; REQ-08]

**C12 — Time in chat.** Every delivered chat message carries a short fictional time; a player's message needs no extra system note of the current time; there are no "3 hours later" separators. `ruled` [W402] — owned by C04.

### D. The calendar and how time is written for models

**D1 — A real calendar structure.** V1 uses the real calendar structure: 12 months of their normal lengths, 24-hour days, no daylight saving time, so weekdays exist. Leap years follow the real rules (divisible by 4, except century years, which are leap years only when divisible by 400). There is no special "a new year has begun" notice. `ruled` [W431 part; W433]

**D2 — Stories start in Year 1.** There is no field to choose the start date: every story starts in **Year 1**. The world's lore may name its era as a display label, but time tools return "Year N" (第 N 年) and never the era's words, to avoid semantic conflicts. The calendar structure applies to Year N directly (weekdays and leap years follow the real rules for year N). `ruled` [W436]

**D3 — The start moment within Year 1 comes from the story.** The cold start sets the month, day and hour from the world's narrative needs (autumn if the story needs autumn); any date in Year 1 is acceptable. The player does not choose it. `ruled` [W438]

**D4 — Full times, absolute stamps.** Time tools such as `advance_time` return the full date and time to the second. All relative times are computed by the engine and appear only where the engine reports them (e.g. query tools give the approximate age of older content); the engine adds no special relative-time reminders or markers, and models get absolute stamps. In chat history sent to models, messages carry their real stamps; no day separators or gap markers. `ruled` [W430; W431; W437]

**D5 — The format models read and write was sent to a specialist.** Leaving years out risks cross-year confusion in memory and chat; including them may lower output quality; game days ("Day 37") would need a weekday rule. The calendar structure stands; D2–D4 answer parts of the format question. `ruled` [W434] — see Open questions.

### E. Tests the code must have

`agreed-draft` unless marked.
- Pause and resume events are never read by any prompt builder. [D61-T20]
- Stamps never go backwards: after a crash the clock restarts paused at the last stamp. `ruled` [W426]
- `set_scene` and time tools return only after the player has read up to them (and approved where needed); their effects are stamped with the time of reading. [D61 §6, D-A04-03]

---

## History

| Superseded item | Replaced by | Whole / part | Note |
|---|---|---|---|
| W8 (no per-turn elapsed value; `advance_time` max 24 h per call) | W247, W394 | part | Cap removed; no `query_time` needed first. "No per-turn value" kept (C2). |
| W11 (a separate engine commitment check; generation held at a tool that needs the user) | W248, D-A04-03 (1) | part | Commitments shown in the consent window (C5); waiting covered by A5. |
| W12 (idle pause default; "ENV settings are global") | W87, W82 | part | Global default, per-world override (A8); 5 minutes (B1). |
| W45 (chat idle timeout on fictional time) | W256 | whole | No chat idle timer. |
| W56 (a skip makes every other character leave) | W327 | part | The Narrator decides who leaves (C7); 48-hour skip cap kept. |
| W83 ("time moves through … and compaction") | W250 | part | Compaction never moves time (C1). |
| W180 (when an arranged time arrives the engine injects it and can bring the character in) | W261, D-A06-19 (4) | part | The engine only notifies; no hint at T (C05). |
| W365 (background clock; knowing the time waits for the stable state) | W384 | whole | V2 design. |
| W366 (the Narrator's time query as an auto-approved consent tool) | W384 | whole | V2 design. |
| W367 (characters and the stable state) | W384 | whole | V2 design; W371 kept for chat. |
| W369 (every player input is a stable state; time hint at input) | W386 | whole | Merged into one time-hint check (C02). |
| W370 (effects at acceptance) | W384 | whole | V2 design; V1 now uses A5. |
| W372 (narrated content takes story time) | W384 | whole | V2 design. |
| W382 (beat durations as a lower bound) | W384 | whole | V2 design. |
| W384 sentence "effects of tool calls take effect at generation as provisional" | D-A04-03 | part | `set_scene` and time tools wait for the reader (A5). |
| W391 (when the clock runs) | D-A04-02 | part | Server decides; pause events; menu; no marker. (2)–(3) kept (A1, B3). |
| W392 sub 1 note (heartbeat page pick) | W422 | part | Wake-up chain adopted (C05). Fictional-time rule kept (A7). |
| W395 (1) (sleep "required within N rounds", asked) | W417 | part | Answered by the deadline mechanism (C8). |
| W397 (2) clause "fixed world tasks run once per crossing" | W420 | part | No fixed world tasks in V1. |
| W431 (start date chosen at cold start; era words) | W436 | part | Year 1, start not chosen; structure kept (D1). |
| R13 open "one world clock" (R22/R23) | W384 | whole | |
| R13 open "contradictions between time-fired events and unread text" | W378, W379, W380 | whole | |
| R13 open "single-line clock vs stable state" | W384 | whole | |
| R13 still asked (sleep vs map method; void vs suppressed; leave split; world tasks) | W417, W418, W419, W420 | whole | |
| B-01 (`advance_time` 24-hour limit per call vs per window) | W247 | whole | |
| B-03 (commitment check vs `advance_time` permission) | W248 | whole | |
| B-26 (compaction moving time) | W250 | whole | |
| D-A04-02 marker rec (D45 Q-F / D46 §6: "where you stopped" marker) | D-A04-02 (7) | whole | Owner D49 rejected it. |
| July 2026 "the world clock never advances without user action" | D-A04-01 | whole | Runs while the player plays (A1). |
| D69 proposal (merge `set_scene` with the time tool, confirmation in the result) | D70 (field), D81 P11 | whole | A named field, one consent window (C6). |
| W414 bands (day, noon, sunset, night) | D62 Q5 | part | Bands are morning, noon (= day, the reference), dusk, night (owned by C07). |

## Open questions

1. **"Story day N" in time results** (R27, rulings §13). Should time results add "story day N"? *Rec (on record):* no; the date already implies it.
2. **What else of the calendar-format study is adopted** (W434, SP20 → R27). W436–W438 answered the year and start; the rest of the study (for example whether models see the weekday) is not recorded as ruled. *No recommendation on record beyond R27's own.*
3. **Does `advance_time` stay a separate tool after the `set_scene` extra-time field?** D69/D70 add time to `set_scene`; W425 (sleep) and W394 still speak of `advance_time`. *Rec (mine):* keep `advance_time` for time passing without a move (sleep, waiting), with its consent rules; the field covers move + time in one call.
4. **Does the merged move window keep `advance_time`'s reject rules?** (conflicts P11). When the one move consent window carries extra time, does rejecting still take two presses with the OOC warning? *Rec (D78):* the move window shows both durations and the commitments passed, with one approval; *my addition:* the two-press reject applies to it as to `advance_time`.
5. **Moving between sublocations: 1 fictional minute?** A legacy rule (REG-T-14) says moving between inner places of one place costs 1 fictional minute; W398 (2) says a presence-only `set_scene` takes no time. The owner said legacy items follow the recommendation on record (D81), but that recommendation is not on record. *Rec (mine):* a move between sublocations takes the engine-computed travel time (C07); a presence-only `set_scene` takes none. Check what was applied.
6. **The long-jump threshold value** (W397 (3)). It is a setting, but no default is recorded. *No recommendation on record.*
7. **Setting ranges** (D61 Q8, partly answered). Idle pause range still open. *Rec (D61):* 1–60 real minutes.
8. Cross-referenced items owned elsewhere: D65 Q1 (grace at a rewind landing just before a deadline, C09), A05-C05 (map scale, C07).

## Research items

- **R-T1 — The time values given to the Narrator, recorded with each append**, so the time hint's reference ("last known time") is derived from the new world's ledger after a rewind. [D65 RT-63]
- **R-T2 — The name of `set_scene`'s extra-time field** (e.g. `plus_advance` / `then_advance`). [D70]
- **R-T3 — Rewind landing at an exact time and labels using acceptance stamps.** [D65 RT-03, RT-04] (C09)
- **R-T4 — Building the new world at a rewind**: pause and close the old world, cancel its wake-up chain, build under a flag, commit by one event; a second rewind while building is refused. [D65 RT-07, RT-08, RT-11] (C09)
- **R-T5 — Kinds of time behaviour at a rewind** (not rewound, queued, time-triggered, external, stored derived values, count-triggered, player-facing). [D65 kinds; D63] (C09)
- **R-T6 — Rewind invariants**: one clock never back-dated, among 17 proposed. [D65 §4] (C09)
- **R-T7 — Plugins never get the clock**: the plugin API never exposes the sink, event log, database, clock or raw model client. [D66 PC-17, PC-18] (C10)
- **R-T8 — Time-band backdrop follows engine time, not the shown content's stamp** (recommendation never confirmed). [D43 §3.3 rec] (C07)

## Conflicts found while writing

- **T1 — The extra-time field vs `advance_time`'s consent rules** (D70 field, D81 P11 vs W168, W174, W248, W394). D81 settled "one move consent window, the frontend shows what changed", but not whether its reject keeps the two-press OOC rule or whether a typed message refuses it. Example: `set_scene` to the station with 3 hours extra; the player types "wait, first the bakery". *My recommendation:* the merged window behaves like the `advance_time` window (two-press reject, typed message = refusal with the player's text). Open question 4.
- **T2 — "Time tools return at once" (W384) vs "time tools wait for the reader" (D-A04-03).** Example: the Narrator asks the current time while the player is two sentences behind. *My recommendation:* read W384's "return at once" as tools that only read the time, and D-A04-03 as tools that change it (written so in A5). Confirm.
- **T3 — Legacy "1 minute between inner places" (REG-T-14) vs W398 (2) "a presence-only `set_scene` takes no time".** Example: the player walks from the café's front room to its terrace. *My recommendation:* see Open question 5.
- **T4 — Old rulings name `advance_time` where the extra-time field may now apply.** W425 (sleep accepts only `advance_time` to the wake-up time) and W394 predate D70. Not a clash today, but a renaming or merge must update both. *My recommendation:* settle Open question 3 first.

## Cross-references (items whose primary component is elsewhere)

| Topic | Items | Primary |
|---|---|---|
| Rewind targets, atomic skips, resume paused, look-back | W145, W167, W205, W299, W300, D63 rewind kinds, D65 INV, D65 RT-03/04, RT-07/08/11, D65 kinds | C09 |
| Time hint, refreshers, notice rounds, travel options, `set_scene` waits | W214, W220, W221, W227, W242, W244, W246, W269, W335, W386, W398, W404, D-A04-03, D69 merge, D70 field | C02 |
| The Scheduler; appointments; meeting times | W387, W422, W396, D-A06-19, D61 N2 | C05 |
| Home, time bands, map scale | W253, W414, D62 Q5, D61 Q5, D61 time band, D-A05-B03, SP24 tint rec, D43 backdrop rec, A05-C05 | C07 |
| Chat time | W402 | C04 |
| Crash, quit, frontend clock, settings | W426, W427, FE-A04-01, FE-A04-03, FE-A06-21, SET bands, SET flow rate, SET idle, D61 Q8 | C11 |
| Plugins and the clock | D66 PC-17, PC-18 | C10 |
| Ordering rule | REQ-08 | C12 |
