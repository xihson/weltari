# C09 — Rewind and interruption (version 1)

Written 2026-11-03 (phase 2 of the component reorganisation, D86), from the index `components/_index/classification.md` (C09 table and its secondary list), `conflicts-found.md`, `unclassified.md`, the sources each row names, and the owner answers D81–D85. Paths are relative to `docs/design-history/`. This is the baseline; later owner changes go into `C09-rewind-interruption.draft.md` first.

## Purpose

A **rewind** (回溯) takes the player back to an earlier moment of the story; an **interruption** is the player cutting into output that is still being shown. Both rest on one idea: only what the player has actually seen is real, and the append-only **ledger** (the event log every world is rebuilt from) decides what counts. This component defines what a rewind creates, where it lands, what survives it, how running work is treated, and how an interruption cuts the Narrator's and the characters' output.

**Related components:** [C01 principles](C01-principles.v1.md) (append-only ledger, causal pointers) · [C02 Narrator](C02-narrator.v1.md) (`set_scene` waiting for the reader, leave requests, notices) · [C03 characters](C03-characters.v1.md) (reflections, memory versions) · [C04 chat](C04-chat.v1.md) (DMs and groups under a cut) · [C05 tasks and Scheduler](C05-tasks-scheduler.v1.md) (time-driven items across a rewind) · [C06 time](C06-time.v1.md) (clock, pause, crash) · [C07 map and places](C07-map-places.v1.md) (places and images after a rewind) · [C08 compaction](C08-compaction.v1.md) (background compaction, Started and Ready) · [C10 GM, MCP, plugins](C10-gm-mcp-plugins-world.v1.md) (GM search, plugin rules) · [C11 settings and frontend](C11-settings-models-frontend.v1.md) (confirmation screen, history window, settings) · [C12 tool design rules](C12-tool-design-rules.v1.md) (refusals).

## Terms used in this document

- **World A / world B.** The world the player rewinds from (A) and the new world the rewind creates (B).
- **Target.** The point the player picks: a fictional time plus a ledger position.
- **Unit.** A complete piece of play that a module defines, with an explicit start and close event: a scene round (the player's input plus everything it triggered), a notice round, a group series, a DM turn.
- **Cut.** Closing every open unit at the target, as if the player had interrupted it there.
- **Provisional / accepted.** Output is written to the ledger at once as provisional; it becomes accepted when the frontend reports that the player has read it (or approved it, where approval applies).
- **Run-ahead.** The Narrator and characters generating output before the player has read the earlier output.
- **Pinned job.** A background job (a reflection, a catch-up RECAP) tied to the event that triggered it, and reading only input up to that event's ledger position (`as_of`).
- **Fingerprint.** A record of a job's exact inputs (including the model and relevant settings), used to recognise an identical job.
- **Background compaction, Started, Ready.** The Narrator's compaction runs in a background sub-thread with the identical context. **Started** = the moment it begins; **Ready** = the moment its summary and the reflections it started take effect (the end of the current `user_turn`). Details in C08.
- **Consent window.** A frontend window that asks the player to agree to something (a move, a time jump, a meeting).

## Current decisions

### What a rewind is

**C09-01 — Every rewind creates a new world.** `ruled`
A rewind never changes the old world. It creates a new world with a new world id, so more copies can always be made from the old one; the frontend labels the copy and asks the player to name it. There is no branch concept: a rewind copies a new world. (Interruptions are a different matter and are frequent, because the engine runs ahead and allows exact rewinds.) [W3, TO-01; owner D76]

**C09-02 — Manual saves are cancelled.** `ruled`
Turn-level rewind makes manual saves unnecessary. [W4]

**C09-03 — The old world stays playable.** `ruled`
After a rewind the old world remains an ordinary world that can be opened and played. The confirmation screen preselects the clean rewind (only what existed at the target). [W401]

**C09-04 — Rewinding keeps the target action; an interruption replaces it.** `agreed-draft`
Rewinding to a point X keeps X itself: the player in effect sends X again. An interruption that is followed by a new action does not keep the interrupted remainder: the new action takes its place. What the player had already read before the interruption is kept (C09-37). [owner D75 P1, D76 Q1]

### Targets and the cut

**C09-05 — A target is a fictional time plus a ledger position.** `ruled`
Messages with the same fictional time are ordered by the ledger, which always has an order. All three ways of choosing a target (rewind points, exact time, asking the GM) produce the same kind of target for the same landing rule. [W145, W79, W164]

**C09-06 — A rewind interrupts everything at the target.** `ruled`
Every unit still open at the target is closed there, as if the player had interrupted it: finished items stay, generation still in progress is void, and shown content counts as accepted. "Shown" means accepted as recorded in the ledger: only acceptance events at or before the target count, and the frontend reports every revealed sentence (not in batches). There is no search back for a quiet moment and no cascade of landing points. Background jobs stay pinned to their trigger (C09-29). Plugins must follow the same rule as a design specification. [W295, W297, W283; replaces the older landing-point search]

**C09-07 — An interruption closes the unit.** `ruled`
When the player interrupts (or stops generation), the interruption point closes the unit and is itself a valid landing point. Every unit has an explicit close or abort event; after a crash, recovery writes an abort for a unit left open, so it can never block a rewind. [W283, REQ-06, W353 note]

**C09-08 — Output that depends on voided content is void.** `ruled`
On any cut, by a rewind or an ordinary interruption, every output that depends on voided content is void too; for example, a character's tool call made after the cut point is invalid. Characters may receive provisional narration, which is why this dependency rule is needed. The engine finds dependencies through causal pointers: every event carries a globally unique `event_id`, its ledger position, `unit_id` and `parent_unit_id`, `cause_id` (its one direct trigger) and, for model calls and jobs, `as_of` (the ledger position its input was built from). [W304, W306, REQ-15]

**C09-09 — Time skips, sleep and travel are atomic.** `ruled`
A skip, a sleep or a travel is one indivisible event. A target inside its span cuts just before that event: the round is cut there ("you lie down…" stays, the sleep is void) and everything after it in the ledger is void. Example: with a 12-hour sleep from 20:00, a character's group message stamped 08:00 after the sleep is void, a message stamped 20:00 before it stays. The frontend says "nothing happened between X and Y; landing at X". The code must test this specially. [W299]

**C09-10 — No look-back limit.** `ruled`
There is no 24-hour look-back limit; a stretch with no activity is shown by the frontend message of C09-09. [W357; replaces W167]

**C09-11 — A map press and its `set_scene` are one action.** `ruled`
A cut that falls between the player's map press and the Narrator's `set_scene` voids the press: the new world shows the old place and the player presses again. [W305]

**C09-12 — Moves, presence and leaves are never provisional.** `agreed-draft`
`set_scene` (every form: a move, bringing a character in, a leave) and every time tool wait for the reader (rule in C02): their result returns, and their effects happen, only when the player has read up to the call and approved it where a consent window applies. So an interruption before the player reads up to such a call leaves no trace of it: no move, no presence change, no leave, no reflection, no Scheduler change. A rewind to a point before an executed `set_scene` undoes it like any other event. [D-A04-03 (3), D61 test "interruption before a pending `set_scene` is read leaves no trace"]

**C09-13 — After the landing, the world resumes paused.** `ruled`
World B starts at the fictional time of the last kept event and stays frozen until the player's first input; then items that fell due fire in a fixed order. The confirmation screen shows the actual landing time. Pause, rewind and the post-rewind freeze cancel and recompute the engine's wake-up chain (C05, C06). [W300 as restated by W405; W387, W423]

**C09-14 — Queued items are delivered when the state allows.** `ruled`
Items still queued at the landing (usually because the character was not present) are sent once the state permits, under the normal queue rules. [W291]

**C09-15 — DMs under the cut.** `ruled`
Messages a character already sent stay; a missing RECAP (the turn-ending chat summary) keeps the previous one. The player's DMs count as answered if an accepted reply exists at or before the target; otherwise they are re-queued once. Messages already queued stay queued. DMs are not round-based. [W301, W289 (DM part)]

**C09-16 — Groups under the cut.** `ruled` (group unit restated, `agreed-draft`)
In a group, the unit is the player's message plus the rounds of replies it triggers. Members that finished are kept; a member that sent its message but not its RECAP keeps its previous RECAP; members still generating are void; the series closes and it is the player's turn. The player's group inputs between the landing and the target are only shown back for reference, never counted as sent or resent. (The older "the decider is not re-run" clause is moot: the group decider is not in V1.) [W298, W289; D-A06-12 (8)]

### Rewind points and choosing a target

**C09-17 — Official rewind points are scene compactions, placed at Started.** `ruled` + `agreed-draft`
The only official rewind points offered in the rewind calendar are the Narrator's scene compactions (at a compaction everyone present reflects, and the compaction names and describes the segment, the "scene"). A character's own reflection, for example on leaving, is not a rewind point. Under background compaction the point sits at **Started**: rewinding to it loads the context as it was at Started, and nothing that happened after Started is kept. A point is offered only once its compaction has reached **Ready** (its summary and every reflection it started are written), so jumping from the calendar never re-runs a reflection. A compaction starts only at the last position the player has read, never over provisional content. Each point is labelled with its start time and the content of the segment that compaction summarised, not as a range. If a round was still open at that point, it is cut (C09-06). [W195, W343, W350 (part); owner D75 P3, D81/D82 point 1, D83 item 1]

**C09-18 — The rewind calendar and exact-time rewind.** `ruled`
Compaction points are sparse on purpose. The calendar shows which days have rewind points; normally the player picks a calendar day and a compaction point. V1 also has an exact-time rewind: the frontend offers the rewind points and, in blue text, 「未展示出？或想精确跳到某一点？」 ("not shown? or jump to an exact moment?"), with options and a clock. An exact-time rewind into the current, not yet compacted segment is labelled "current scene" plus place and time. [W179, W161 (surviving part), W343]

**C09-19 — Asking the GM.** `ruled`
The frontend offers "ask the GM which time to rewind to". In V1 the GM reads the Narrator's scene summaries, proposes candidates and asks the player questions to narrow the time range; if it finds nothing it says so honestly and gives suggestions. The GM may use information beyond the player's horizon to locate the point, without saying why; the preview shows only content the player has already seen. V2: a daily summary agent and a deeper GM search. [W79, W161, W164]

**C09-20 — The rewind confirmation.** `ruled`
The confirmation shows the scene title plus the landing turn (the last player input and its fictional time) and the actual landing time (C09-13). [W79, W300]

### After landing

**C09-21 — No replay; an optional rewind summary; the history window.** `ruled`
Nothing is replayed after any kind of rewind. Instead, an agent reads the history and writes a plot summary for the player "as a time traveller" (presentation only, never part of any model's transcript); it must contain enough for the player to know what to do next. For a calendar point the agent reads that rewind point, the previous four scenes' descriptions and the previous scene's full context; for an exact-time rewind it reads the current scene's context. The documents it uses are those valid at the rewound time. After a rewind the frontend asks whether the player wants this introduction (default yes). The model of this summary agent is a setting, default DeepSeek V4.1 Flash 1017. The frontend's scene history (a floating "Open history" window that starts at the last message and scrolls upward) stays as it is; after a rewind the frontend adds a hint that the player can open it. Voided content never appears in the history. [W405, W359, W362, W354, W350, W416; replaces W2's replay]

**C09-22 — The rewind briefing knows only the past.** `ruled`
The summary is written only from the world's state and the player's horizon as known at that time; it never says how things differ from the abandoned future. [W5, W80]

**C09-23 — The player's inputs between the landing and the target are shown back.** `ruled`
So the player knows what happened and does not have to act out of character, the player's own inputs between the landing and the target are shown back. They are not resent. [W169, W289; see Conflicts, item 4]

**C09-24 — After a rewind the Narrator sees exactly what it saw then.** `ruled`
The Narrator's context is what it normally had at that moment (for example the post-compaction context plus the rounds played before the landing), unchanged, up to the cut. A character that left (its leave triggers a reflection) and comes back must wait for that reflection to finish and re-enters with the result, even if nothing changed. [W360]

**C09-25 — Settings at a rewind.** `ruled`
Settings are not rewound: they stay as they are now. At a rewind the engine checks everything model-related and builds the new world from the state at that time plus the current configuration; every other place with a similar potential conflict is checked the same way. A configuration change never changes facts that happened before it. [W265, W276, W363, W364 (4)]

### Places, characters and documents that appeared later

**C09-26 — Keeping later places and characters is the player's choice, all or nothing.** `ruled`
Some players rewind precisely to meet someone again. At the rewind the player chooses: keep everything explored later, or only what existed at the target (the preselected clean rewind). Kept characters did not exist at the target, so they come **without memory and do not know the player**: profile, appearance and presence data only; the Narrator knows they exist and may use them when planning at compaction. Kept places count as visited and come with their latest public documents, map drawing and renders (the named exception to the document rule of C09-27); their notes and stars follow them; the map's fog keeps their rendering. Painter output follows the same choice: kept → existing renders are used; not kept → not. Without keeping, a later character or place does not exist in the new world and meeting the same person again is not guaranteed. The only other route: the GM or an MCP agent reads the old world and writes a new one with the old tools, where the player may carry only names; that is a different world, not the official game experience. [W90, TO-01, W238, W229, W400, W308, W22 (surviving part), W57 (part); A05-C18 restates these]

**C09-27 — Document versions: one rule.** `ruled`
Every read gets the newest version committed at or before the reader's `as_of` position. A version already in a model's context is never replaced silently (updates arrive through notices or query tools). After a rewind only versions committed at or before the landing exist; later versions stay in the old world. This covers memory files, location memories, public world documents, the Gamebook, the map drawing, notes and stars, world settings (GM edits included) and plugin documents, but not user settings. Compaction writes documents atomically. Player edits of public documents rewind with the world: an edit is an instantaneous ledger change, and an edit made just before the landing stands. A running scene keeps its context (append-only); after an edit its query tools return the newest version; the player is not warned. The GM can recover a lost edit: it knows which world this one was rewound from, queries that ledger, finds the edit, applies it in the current world and waits for the player's consent. [W313, W228, W236, W225 (part), W309]

**C09-28 — Images rendered before the target are reused.** `ruled`
A scene image whose render was triggered before the target is reused in the new world when its inputs are identical (same fingerprint). [W355, W340 (rewind part)]

### Background jobs, running calls and reuse

**C09-29 — Background jobs are pinned, not blocking.** `ruled`
A reflection is the engine's product of an event that already happened. Background jobs (reflections, catch-up RECAPs, including batched catch-up RECAPs) are pinned to their trigger and read only input up to its `as_of` position; a running job never blocks a rewind; a job whose trigger lies before the target but whose result lies after it is run again once in the new world (see C09-32 for the working rule on finished results). [W163 (option 2), W191, W303, W411]

**C09-30 — Job order and reflection range.** `ruled`
Per character, jobs run in order (leave reflection, then catch-up RECAP); different characters' reflections may run at the same time, each with its own queue. A character's next call waits for its reflection, so nothing uses a reflection's result before it is written. One reflection per character per round (a guard and an invariant test). A reflection's range is the character's horizon from the moment it became present; within that, from the previous trigger to this trigger. With triggers as ledger events, segments neither overlap nor leave gaps after a rewind; a segment starts at the previous reflection's trigger, not when its result was written. [W202, W193, W194, W156]

**C09-31 — Every background job records a fingerprint.** `ruled`
Every background job records an input fingerprint and its read position (`as_of`). The fingerprint includes the model and the relevant settings. Illustrations and map renders are reused when the fingerprint matches. [W364 (1), (2), (4)]

**C09-32 — Option C: cancel running calls, reuse finished results.** `agreed-draft` (working rule; timing still to be studied)
At a rewind, every model call still running is cancelled. A result that has finished and whose inputs lie entirely before the target is reused in the new world, recognised by its fingerprint, as backgrounds are. The owner picked this explicitly for a rewind that falls inside a running background compaction; it is the working rule for rewinds in general, but whether it causes timing conflicts is an open research item (Research items; Conflicts, item 2). [owner D77, D83 item 4; D65 Q7; brief D86]

**C09-33 — Summaries and reflections over a shared prefix are shared.** `agreed-draft`
A compaction summary of a ledger prefix is reused by every world that contains that prefix; the same holds for the reflections that compaction started. A rewind whose target lies after the prefix keeps a running compaction running, and its result is shared when written; a rewind whose target lies inside the prefix cancels it, and the cancellation is recorded in the ledger. (How this fits option C is in Conflicts, item 2.) [owner D74 diagram, D75, D76 Q5, Q6]

### Interruption

**C09-34 — The frontend reports reading by sentence.** `ruled`
Accepted content is recorded once: the frontend reports "read up to sentence N" and the engine records acceptance up to sentence N, by sentence number, not by time. [W260 (1), W297]

**C09-35 — Provisional output in the ledger, strictly separated.** `ruled`
Everything generated is written to the ledger at once, marked provisional; each "read up to sentence N" report appends an "accepted up to sentence N" event. The ledger stays append-only and a crash loses nothing; after a restart the frontend continues from sentence N+1. Rebuilds and rewinds treat provisional content that was never accepted as never having happened. Provisional and accepted content are kept strictly apart: in storage, in every model's history and in what characters receive. [W292]

**C09-36 — "Provisional" is content only.** `agreed-draft`
`narrate`, `character_turn` and query tools do not wait: their output is stored at once as provisional and becomes accepted when read (for queries and `character_turn`, being read is enough). `character_turn` may run during run-ahead, before any `set_scene`. An interruption cuts at the last sentence the player saw; unread content is void with everything that depends on it. "Provisional" exists only for crash-safe run-ahead and a clean cut. [D-A04-04 (1)–(3), D61 test "`character_turn` during run-ahead"]

**C09-37 — Cutting the narration call.** `ruled`
When the player interrupts, the engine cuts the `narrate` call's argument back to the last complete sentence the player saw, drops that step's thinking, and the player's new message carries an engine "user interrupted" note. The model cuts nothing itself; the engine builds the next request. The Narrator's half step does not enter its history; the next round begins with an engine note of what the player saw before the interruption (text and tool effects). Fallbacks per provider: a plain-text replacement or engine note where the cut call is not accepted, then the full call with a "not shown, did not happen" result. One small live test per provider when this is coded. [W294, W260 (2), W286 (direction, settled by W294)]

**C09-38 — The interruption-context invariant.** `agreed-draft`
After an interruption or a rewind, a character's next context is exactly the accepted content up to the cut point (what the player saw) plus the interruption note: nothing discarded appears in it, nothing accepted is missing, and its own conversation is cut at the same point. The context given is the one at the cut, never an earlier one. This is a code invariant with a test. [D-A04-04 (4), D61 test "interruption-context invariant"]

**C09-39 — Refusals are interruptions.** `ruled` (primary in C12)
Anything that blocked the player and was not answered, consent windows still pending at a rewind target included, counts as refused, with a clear reason ("the player declined; a reason or instructions may follow"). [W307; see Conflicts, item 3]

### Time-driven items across a rewind

**C09-40 — Three kinds of item must be kept apart.** `agreed-draft` (owner's frame; the full list is research)
At a rewind the engine must keep three kinds of item apart: items that are not re-run, queued items, and time-triggered items. [owner D63]

**C09-41 — A once-only window across a rewind.** `agreed-draft`
For the 30-minute same-site meeting window (C05): a rewind to before the window's start removes it and does not use up its "once"; a rewind into it keeps the stored deadline; leaving and re-entering the site never opens a second window. [D61 test "once-only window across rewind"]

**C09-42 — A reminder or expiry after the target fires again only if still due.** `ruled` (primary C05)
A reminder or expiry that was due after the rewind target does not exist in the new world; if the new clock reaches that time and it is still due, it fires again with content generated anew. [W399 (2)]

### Crash, plugins and tests

**C09-43 — A crash restores to the last complete step.** `ruled`
An incomplete step (for example a tool call half written) is discarded and its effects never apply. Atomic events (a skip, travel, a rewind building the new world, a compaction) are either fully written or absent; the scheduled-item processing and jobs are idempotent per key, so nothing fires twice on restart. The clock restarts paused at the last stamp, so stamps never go backwards; that restart is itself a durable pause and resume event pair in the ledger (C06). [W426 (part), W422, D-A04-02 (2)]

**C09-44 — Plugins follow the same cut.** `ruled` (primary C10)
Plugins never open top-level units, but may declare child units inside a core unit, and pinned jobs; they must follow the cut rule of C09-06. [W295, W302, W153]

**C09-45 — Rewind invariant tests.** `ruled`
The code must test (from R15 §5): quiescence, maximality, monotonicity, rebuild equivalence, zero external calls during rebuild, exact DM re-queue, job pinning, no knowledge leak, crash liveness, plugin containment, determinism and boundary off-by-one, among others. [REQ-07]

## History

| Superseded item | Replaced by | Whole / part | Note |
|---|---|---|---|
| W1 (landing point L = last completed round) | W295 | part | No search for a quiet moment; everything open is cut at the target. |
| W2 (replay two rounds after a rewind) | W405, W359 | whole | No replay at all; an optional rewind summary instead. |
| W6 (reflection valid if created before the point) | W16, then W411 | whole | Validity by trigger, now by ledger position. |
| W17 (snap forward over skips and running jobs) | W159, W205, later W299 | whole | Skips are atomic; running jobs are pinned. |
| W22 (a later character never exists in the new world) | W90, W238, TO-01 | part | Now the player's choice; GM/MCP extraction survives. |
| W132 (chat harness replays the stored session) | D-A06-14 (3) | part | Chat restarts from the last 20 messages plus the newest RECAP as of the landing. |
| W133 (group content up to the newest RECAP) | W289 | whole | Replaced by the group cut. |
| W138, W143 (group rounds; all output lands at the group-round start) | W298 | part | Groups under the cut. |
| W144 (landing point to discuss) | W290, then W295 | part | Confirmed, then replaced by the cut. |
| W149 (oversize catch-up is one unit) | W303 | part | Batched RECAPs are pinned background jobs. |
| W159, W163 first form (running reflection is an open unit) | W163 option 2 | part | Jobs pinned and re-run, never blocking. |
| W161 (blue text 「想具体回到某个时间点吗？」) | W179 | part | New wording 「未展示出？或想精确跳到某一点？」. |
| W167 (24-hour look-back limit) | W357 | whole | No look-back limit. |
| W195 (rewind point reached when compaction and reflections written) | D82 (Started) | part | Point now sits at Started, offered once Ready. |
| W205 (target in a skip lands before the round) | W299 | part | Skips are atomic; cut just before the skip event. |
| W225 (a place absent at L is gone; listing lost edits) | W238, W236 | part | Player choice; GM recovers lost edits. |
| W249 (typing blocked during replay) | W405 | whole | No replay. |
| W289 (group sentences) | W298 | part | Group cut. |
| W290 (landing point rule) | W295 | part | Cut instead of landing search. |
| W298 (unit and decider clause) | D-A06-12 (8) | part | Unit = player message plus its rounds; no decider in V1. |
| W300 ("frozen through the replay") | W405 | part | Frozen until the player's first input. |
| W350 (lands where the last reflection was written; rounds in between kept) | D82 | part | Lands at Started; nothing after Started kept. |
| W364 (3) (reflections and AI replies always re-run) | option C (D77, D83) | part, under review | See Conflicts, item 2. |
| W426 (crash restores to last step; clock restart) | D-A04-02 | part | Restart recorded as pause/resume events. |
| Round-28 note (carry-over proposal) | W364, later option C | part | Re-run vs reuse. |
| REQ-02 ("to discuss") | W295 | part | Settled. |
| Open "cascading landing points" | W295 | whole | No cascade. |
| Open "reusing results whose input is identical" | W364 | whole | Fingerprints. |
| B-05 (which reflections are valid after a rewind) | W364, D76 Q6 | part | Fingerprints; prefix sharing. |
| B-12 (group content after a rewind) | W289 | whole | |
| B-20 (typing during the replay) | W249, W405 | whole | |
| B-23 (is W144 confirmed?) | W290 | whole | |
| C-08 (what kept characters remember) | W400 | whole | Without memory. |
| C-12, C-13 (W133 vs W1; last complete round) | W289, W290, W295 | whole | |
| C-22 (notice to a running scene after an edit) | W313 | part | No silent replacement; updates via notices or queries; whether a notice is sent stays open. |
| C-27 (how an interruption is handled) | W260, W294 | whole | |
| C-30 (carry over finished reflections) | W364 | whole, reopened | Reopened by option C (D77). |

## Open questions

| # | Item | What is asked | Recommendation on record | Checklist points |
|---|---|---|---|---|
| 1 | Option C timing (D77-optionC; D83 item 4) | Does "cancel running calls, reuse finished results by fingerprint" cause time conflicts? Specialist after the cleanup. | Recommendation on record (the decision log of 2026-11-02): watch knock-on effects on presence draws, landing near the compaction hard cap, reflection segment edges. | 7, 8, 10, 14 |
| 2 | Model calls running at a rewind (D65-Q7) | Finish or cancel? | D65 review: cancel and discard (unlike quitting). Owner in passing (D76 Q5): 「回溯时取消了所有调用」. Option C agrees. | 7, 14, 15 |
| 3 | "Started context" (D82 point 1) | Does "load the context at Started" mean the compacted context (summary plus the reflections started at Started) or the raw pre-compaction context the Narrator had at Started? | Mine: the compacted context, because the point is offered only once Ready, which only matters if the summary is used. | 4, 7, 10 |
| 4 | Grace before a stored deadline (D65-Q1) | When a rewind lands just before a stored deadline (a meeting window), is there grace? | D65 review: no grace; the stored deadline is the truth, the world is paused until the first input. | 7, 8, 9 |
| 5 | Images generated after the target (D65-Q5; SP24-Q10) | May world B reuse an image generated after the target, and do image jobs in flight finish? Does a place keep its picture after a rewind? | D65 review: yes, finish, store unreferenced, reuse on the same fingerprint. SP24: the place's pointer follows the rewind rules. | 7, 15 |
| 6 | Queued and reflected state across the system (C.2-todos-C09) | List how time and rewind handle "queued" and "reflected" states everywhere; plugin rewind consistency check. | None. | 2, 7 |
| 7 | State-classification map (R13-todo-state-map) | One diagram of every piece of state: computed live, restored on rewind, per world, queued. | None (owner to-do). | 7, 14 |
| 8 | Notice to a running scene after a player edit (C-22, remainder) | Does a running scene get a notice when the player edits a public document? | None. | 1, 4 |
| 9 | Legacy REG-T-05 (D81: "follow the recommendations") | World list with each world's id and current time; a "rewound" flag only the GM and the player see; the GM can request a rewind that the player confirms. The owner accepted the recommendation for all legacy items, but that recommendation is not on record. | Unknown; please confirm keep / later / void. | 16 |
| 10 | Frontend values at the paused resume (W300-asked, primary C11) | Which further values the frontend must report when the world resumes after a rewind. | Asked in the discussion; none on record. | 16 |

## Research items

- R15's recommendation to show the player the landing point and what will be lost before confirming (not ruled); paused questions Q-19, Q-20, Q-24. — rulings App. C.2 (C.2-research-C09)
- The three kinds of item at a rewind, extended by the D65 review to seven (K1 not rewound, K2 queued, K3 time-triggered, K4 external and real-time, K5 derived values stored with a record, K6 count-triggered, K7 player-facing presentation state). — owner D63; D65 §2
- 17 proposed rewind invariants (one clock never back-dated; due list is B's own; at most one fire per world with world-scoped keys; fired after the cut = never fired; derived values travel with their record; unread = never happened; fixed same-instant order; fire and delivery events per notice; the interruption-context invariant for rewinds; world-scoped jobs; presentation = projection; real-world things never rewind; world id everywhere; acceptance-stamp mapping; counts as ledger folds; disabled items never deleted; rebuild equivalence). — D65 §4
- Exact-time mapping: a time-only target maps to the gap after the last event stamped at or before it; labels and mapping use acceptance stamps for provisional content. — D65 RT-03, RT-04
- The rewind operation itself: first pause and close world A and cancel its wake-up chain; build B under a "building" flag committed by one `rewind_committed` event (redo from A after a crash); refuse a second rewind while B builds. — D65 RT-07, RT-08, RT-11
- Every frontend report (read-up-to, approvals, Auto signal, notification close) and every GM/MCP call carries the world id; writes to a closed world are refused. — D65 RT-09, RT-81
- Model calls in flight at a rewind (→ open question 2). — D65 RT-10
- Job keys include the world id; B derives its due list from its own ledger; the resume path uses one processing entry point with per-kind catch-up caps. — D65 RT-13, RT-20
- Held outcomes resolve at the landing, stamped with B's landing time; a notification whose time is already past at creation fires once at creation; never back-dated. — D65 RT-25, RT-32, RT-37
- Landing just before a stored deadline (→ open question 4). — D65 RT-33
- Player notification fire, update and close, and Inbox read marks, are ledger events (close actor = player); B shows exactly what was open at the target. — D65 RT-38, RT-78
- Every notice has a fire and a delivery event (fired but not delivered = queued in B); a notice in a voided step of a character is placed once in that character's next call. — D65 RT-40, RT-41
- A leave request with an acceptance event at or before the target survives a rewind; one without is dropped with the turn. — D65 RT-56
- Image jobs in flight and reuse of images generated after the target (→ open question 5). — D65 RT-69, RT-70
- Option C's timing, studied by a specialist after the component cleanup. — owner D77; the hand-over list of 2026-11-03
- Whether the interruption-as-landing-point pattern keeps the prompt cache. — W283
- How the compaction prompt tells the background sub-thread that unread content after Started and the player's coming content will also be sent (look at opencode's prompts). — owner D83 item 1 (primary C08)

## Conflicts found while writing

1. **Rewind point at Started vs W195 and W350.** Ids: W195, W350, D82 point 1, D81 P08. W350 lands "where the last of its reflections was written (rounds played in between are kept)"; D82 lands at Started and keeps nothing after Started. Example: compaction starts at 14:00, Ready at 14:06, two rounds played between; W350 keeps the two rounds, D82 drops them. The later owner text wins, so this document writes D82 and marks W350 part-superseded. What remains unclear is which context "Started context" means (open question 3). *Recommendation (mine):* confirm open question 3; W360 ("the Narrator sees exactly what it saw then") then reads "the compacted context at Started".
2. **Re-run vs reuse at a rewind.** Ids: W163 (2), W364 (3), W195 (exact-time rewind re-runs an unfinished reflection), D76 Q5, D77, D83 item 4, D65 Q7. W364 (3) says reflections and other AI replies always re-run in V1; option C reuses finished results whose inputs lie before the target. D76 Q5 keeps a running compaction running when the target lies after its prefix, while option C cancels every running call. Example: you rewind ten minutes while a background compaction of an earlier prefix is still running; D76 Q5 lets it finish and shares it, option C cancels it and the new world starts the compaction again. *Recommendation (mine):* keep option C as the working rule (as the brief states), mark W364 (3) "under review", and ask the option-C specialist to decide explicitly whether a background compaction whose prefix lies wholly before the target is the one exception that keeps running (D76 Q5), since its inputs never change.
3. **Pending consent windows at a rewind: refused or void?** Ids: W307 (ruled) vs the D65 invariant INV-06 and RT-72 (research: "unapproved at t = never happened; void is not refused"). Example: a travel consent window is open and unanswered at the target; W307 gives the Narrator a "player declined" result in world B, INV-06 drops the call as if it never happened. *Recommendation (mine):* W307 stands for windows the player had seen; content the player had not read is void (C09-12, C09-35); reword INV-06 accordingly when the research becomes a rule.
4. **Inputs shown back vs "voided content never appears in the history".** Ids: W169, W289 vs W416. The player's own inputs between the landing and the target are void in world B, yet W169 shows them back. Example: you rewind past your last two messages; are they in the history window? *Recommendation (mine):* show them in a separate "your earlier inputs" area after the rewind, never inside the scene history, so W416 holds.
5. **Images: triggered before the target vs fingerprint match.** Ids: W355 ("render triggered before the target is reused"), W364 (2) (reuse on fingerprint match), D65 Q5 (also reuse images generated after the target). Example: the café's night image was painted after the target; W355 does not reuse it, W364 (2) read alone would. *Recommendation (mine):* settle with open question 5; until then write W355's narrower rule, as this document does.
6. **Interpretation note on D83.** The D83 context line lists the five items put to the owner as "Started only at the last read position; leave reflection queues; at Ready re-check a disable; option C; second threshold waits", but the owner's third answer (「不合并。使用最后的反思内容」) is about reflections, and the decision log records it as "not merged, the latest reflection wins"; the disable re-check was answered later (D84, D85). I follow the decision log. *Recommendation (mine):* no action unless the owner reads it differently.

## Cross-references (primary elsewhere)

- **C01 principles:** reflection pinned by ledger position (W16 → W411).
- **C02 Narrator:** "sent is sent" and quitting (W65, W101, W104); clarification after an interruption (W76); input during a round (W241); notice rounds (W269); map move interrupts (W270, W279); presence first and `character_turn` (W383); notices reach the Narrator once, inputs accumulate across repeated interruptions (W390); `set_scene` and time tools wait for the reader (D-A04-03, D61-T1); leave requests (D-A02-01, D61-T15).
- **C03 characters:** job order and reflection range (W156, W411); the personality lock and settings not rewound (W265); name registration undone by a rewind (W312 (3)).
- **C04 chat:** chat state at a rewind (W119, C-11, D-A06-14); groups (D-A06-12, D-A06-23, D61-T18, C-29, SP22-Q-AB1); per-conversation sequence numbers (REQ-01); check-in pause (D65-RT-51); Inbox (D65-RT-77, D65-Q8, D71-mailboxes).
- **C05 tasks and Scheduler:** voided triggers and "suppressed" (W385, W418); wake-up chain (W387, W422); meeting timers (W399, W406); open meetings (D-A06-05); held drop and T registration (D-A06-28, D61-T5, D61-Q2, D62-Q2); together at T (D-A06-26); "dropped" (D61-V-dropped); notification details incl. removal at a rewind (D46 §2.3); same-instant order (D65-RT-02,15); repeatable draws (D65-RT-14,18, D65-Q2); presence profile versions (D65-RT-59).
- **C06 time:** single-line clock (W384); effects at acceptance (W370, superseded); idle pause events (D-A04-02, D61-T20); no "where you stopped" marker (D61-S9.2-5); last known time (D65-RT-63).
- **C07 map and places:** place register in ledger events (A05-C04-s1); painting a new place (A05-C02-s3); image catalogue (D-A05-B01); site corrections and stubs (D-A05-S06, D-A05-S07); per-image consent window at a rewind (D65-RT-72); assignment event fields (SP24-rec-ledger-fields); later places (W57).
- **C08 compaction:** compaction prompt states the next step (W192); player waits for compaction (W340); scene segments (W343, B-19); forced compaction and acceptance (W409); background compaction (D74, D76-Q5, D76-Q6); compaction is atomic (D65-RT-61); summaries carry their ledger range (REQ-05).
- **C10 GM, MCP, plugins:** plugins (W153, W302, D66-PC-01, D66-PC-16, D66-PC-core, D66-PC-lifecycle, D66-R-10, D66-R-2, D66-Q2); plugin consent (D71-plugin-consent); the GM is global (W309); the GM's player notes at a rewind (C-19).
- **C11 settings and frontend:** model switch (W275, W276); quitting (W435); settings stored with records (D-A06-25, SET-stored-values, D61-T7); install-level hints (D65-RT-52); cost records (D65-RT-68); calendar view idea (D45-src-7-calendar-view, FE-A06-42); resume values (W300-asked).
- **C12 tool design rules:** refusals as interruptions (W307); REQ-12 to REQ-15.
