# C08 — Compaction (version 1)

Written 2026-11-03 (phase 2 of the component reorganisation, D86), from `components/_index/classification.md` (C08 table and its secondary list), `conflicts-found.md` (mainly P07, P08, P09, P12, P15), `unclassified.md`, the sources each row names, and the owner answers given after the classification (D81 to D85). This file is the baseline of past decisions for compaction. Later owner changes go into `C08-compaction.draft.md` first and are merged as `C08-compaction.v2.md`; this file is not edited afterwards.

Paths in brackets are relative to `docs/design-history/`. "Rulings" = the rulings record (frozen history; its §5 body is stale since round 37). Owner verbatim answers are cited by their ids (Dnn); D74 is the owner's diagram of auto-compaction.

## Purpose

Compaction keeps the Narrator's single, permanent scene running when its context grows too large. In V1 a copy of the Narrator's context writes a summary in the background while play goes on; when it is ready, the Narrator and the characters switch to the new, shorter context. Compaction also starts every present character's reflection, updates the public world documents, writes NPC short memories, may record an in-story death, and marks an official rewind point. The chat's own restart is in C04.

## Related components

| Component | What it shares with compaction |
|---|---|
| [C01 principles](C01-principles.v1.md) | append-only contexts; the player's edits win |
| [C02 Narrator](C02-narrator.v1.md) | the Narrator's context, refreshers after compaction, NPCs played by the Narrator |
| [C03 characters](C03-characters.v1.md) | reflections started by compaction, NPC short memory, EVENT summaries, disabling |
| [C04 chat](C04-chat.v1.md) | chat keeps running; scene-entry chat packages need room; chat restart is chat's own form |
| [C05 tasks and Scheduler](C05-tasks-scheduler.v1.md) | registered items put back at every compaction |
| [C06 time](C06-time.v1.md) | compaction does not move the clock |
| [C09 rewind and interruption](C09-rewind-interruption.v1.md) | official rewind points, rewinds during a running compaction, option C |
| [C10 GM, MCP, plugins](C10-gm-mcp-plugins-world.v1.md) | the GM's player-notes pass; the GM cannot trigger compaction |
| [C11 settings, models, frontend](C11-settings-models-frontend.v1.md) | per-model profile, cost estimate, page locks, status line |
| [C12 tool design rules](C12-tool-design-rules.v1.md) | must-call tools, `/compact` as an engine-level command, conditional tools |

## Terms used here

- **Compaction (scene compaction, 场景压缩):** the Narrator's compaction of its scene context. Its product is the **scene summary (场景总结)**. "Chat restart (聊天重启)" is the chat's form and lives in C04. **EVENT** means only a character's reflection segment (C03).
- **Background compaction:** a compaction run in a **sub-thread**: a separate model call that starts from a copy of the Narrator's context, identical up to its start, while play continues in the main thread.
- **Prefix:** the part of the Narrator's context that the background compaction summarises: everything up to its start.
- **Started:** the moment and ledger position where a background compaction begins (the end of its prefix).
- **Ready:** the moment the new context takes effect: at the end of the current turn (the Narrator's `user_turn`) once the summary and the reflections it started are written.
- **Started–Ready window:** the turns played between Started and Ready.
- **Warning threshold / hard cap:** the two context sizes, derived from the selected model, at which a background compaction starts and at which the engine stops play to compact.
- **Blocking compaction:** a compaction during which scene input waits (at the hard cap, or after the background attempts failed).
- **Must-call tool:** a tool the model must call, where "no change" is a valid answer (C12).
- **Official rewind point:** a point offered in the rewind calendar (C09).
- **Reflection:** a character's own memory-writing step (C03). **Ledger:** the append-only record of everything that happened.
- **Setting:** a value the player can change in the app (older texts say "ENV").

## Current decisions

### A. Thresholds and trigger

- **A1 — Thresholds come from the selected model.** The engine computes the Narrator's thresholds from the model the player selected, using a per-model profile: context window, quality cap, output reserve including thinking, token-counting mode (the provider's token-count endpoint when there is one, otherwise a conservative estimate) and injection budget. Trigger = effective window − output reserve − counting margin − injection budget. The engine checks before every call. There are two thresholds: the **warning threshold**, where background compaction starts (B2), and the **hard cap**, where the engine stops and compacts (D1). Both are derived from the model; the old fixed figures (warning 120K, window 130K, hard cap 150K tokens) are history. `agreed-draft` (W150, REQ-04, W338, D75 P4; replaces W9, W41, W72, B-02)
- **A2 — The hard cap leaves room.** The forced-compaction threshold must leave room for the model to read every scene-entry chat package (C04) and write its output. When they do not fit, the engine warns at configuration load that the selected model is too small, and at runtime folds the oldest RECAPs into one through the catch-up mechanism (consistent with ledger and rewind). `ruled` (W155, W141)
- **A3 — No old-style context warning.** The old context-budget warning and its `context_limit_reached` scene end are gone; reaching the warning threshold simply starts background compaction. `agreed-draft` (W39, W72, D75 P4)
- **A4 — Compaction does not move the clock.** `ruled` (W250; C06)
- **A5 — A map leave is not a compaction point.** `ruled` (W67, W43; C02)

### B. Background compaction (the V1 flow)

- **B1 — A sub-thread with the identical context writes the summary.** The background compaction is a sub-thread whose context is identical to the Narrator's at Started, so it uses the same model and reads the same prompt cache. `agreed-draft` (D75 P2, D74)
- **B2 — It starts by itself at the warning threshold.** The engine starts the background compaction automatically when the Narrator's context reaches the warning threshold. The Narrator gets no compaction reminder and does not choose a "natural beat" to compact; the Narrator cannot start a compaction. If the attempt fails, the engine tries once more; if that also fails, play goes on until the hard cap, where the engine stops and compacts normally (blocking). `agreed-draft` (D75 P4, D76-Q6, W338) — the fate of the Narrator's "compact here" request is a conflict (X1).
- **B3 — Started sits at the last position the player has read.** A background compaction starts only at the last position the player has read, never over content the player has not read yet (provisional content). `agreed-draft` (D83 W1)
- **B4 — The prompt tells the sub-thread that more will follow.** The compaction prompt states clearly that the content after Started which the player has not read yet, and the player's coming content, will also be sent to the new context, so the summary can be written with that in mind. Exact wording is research (R3). `agreed-draft` (D83 W1)
- **B5 — Until Ready, everyone keeps the old context.** During the Started–Ready window the Narrator and the characters go on with their old context and memory. `agreed-draft` (D76-Q3)
- **B6 — At Ready everyone switches together.** At Ready (the end of the current `user_turn`), the Narrator and every character switch at once to the new context: the scene summary plus the turns played after Started, as after a normal compaction plus the recent interaction. The reflections' results and the Narrator's summary take effect together at Ready. The switch happens at Ready, not earlier at the threshold (V1 trade-off). `agreed-draft` (D75 P3, D76-Q2, D76-Q3)
- **B7 — The sub-thread calls the must-call compaction tools; their effects wait for Ready.** Everything the compaction writes through its tools (summary sections, public documents, NPC short memories, a disable) takes effect at Ready. `agreed-draft` (D76-Q6)
- **B8 — Hard cap before Ready: stop and wait.** If the Narrator's context reaches the hard cap before Ready, play stops and waits for the background compaction to finish; if it fails, the engine compacts normally there. A second warning threshold during the window is unlikely; if it happens, the engine waits at the hard cap as above. `agreed-draft` (D76-Q4, D83 W5)
- **B9 — A summary is reused by every world that contains its prefix.** A rewind copies the world into a new one (there are no branches). A new world whose history still contains the whole prefix uses the same summary. A rewind or deletion that reaches into the prefix gives the summary up; it is generated again later. A rewind whose target lies inside the prefix while the compaction is still running cancels it, and the cancellation is recorded in the ledger. `agreed-draft` (D74, D76 no-branches, D76-Q5) — what happens to a running compaction when the target lies after the prefix is a conflict (X4).
- **B10 — If every attempt fails.** If a compaction fails while the context is full, the engine assembles a simple state itself (present characters, time, place, the last rounds, the title), play continues, and the compaction is retried in the background. `ruled` (W349)

### C. Reflections started by compaction

- **C1 — Every compaction starts the reflections of everyone present, at Started.** They share the compaction's prefix (the same input up to Started), which also settles which reflections stay valid around a compaction. A character's leave reflection is started separately when the player reads the leave (C03). `agreed-draft` (D75 P3, D76-Q6, W195, W240, W419; settles B-05)
- **C2 — A leave inside the window queues; the latest reflection wins.** A character that leaves during the Started–Ready window has its leave reflection queued behind its compaction reflection. The two are not merged; the latest reflection is the one that counts, because it has seen all the context. `agreed-draft` (D83 W2, W3)

### D. Compaction that blocks play

- **D1 — When a blocking compaction runs.** A blocking compaction (at the hard cap, B8, or after the background attempts failed, B2) may happen mid-round, between calls (the engine checks before every call; a call is never cut). A prompt waiting for the player (time skip, move, "go now", GM map edit) is answered first, then compaction runs. It starts only when all earlier output has been accepted by the player. If the player interrupts the output, the unread rest is void and the compaction starts at once; the interrupting message takes part in the compaction as its last message. `ruled` (W339, W409, W192)
- **D2 — During a blocking compaction the scene input waits.** A scene message sent meanwhile is refused: the frontend says the story is being organised and to send after it; the text stays in the input box (no queue). The screen shows an unobtrusive status 「故事整理中…」 that is not narration; reflections and world documents run in the background. Chat keeps running (C04). Notices that arrive during the compaction are delivered afterwards in fictional-time order, ties by ledger order. `ruled` (W352, W340, W339, D-A06-14 (2))
- **D3 — A half-written tool call is void.** If a compaction meets a tool call still being written (for example a leave), the call is dropped and never executed: the character does not leave. An unfinished call is recognisable (its block never closed, or its arguments do not parse). `ruled` (W192)
- **D4 — Frontend idea for the wait.** While the player waits, the frontend may show scene theme images (art, close-ups); the cold start may pre-render some. Images rendered after a rewind target are not available after rewinding there; a render triggered before the target counts in the rewound world. `ruled` (W340, W355)

### E. What compaction writes

- **E1 — The Narrator's own model writes the compacted state.** The summary is written by the Narrator's model in the sub-thread (same conversation copy, same model, same cache), following a fixed checklist: open commitments, who is present, each person's state, open threads, time and place. The compaction is a full compaction that sees everything. `agreed-draft` (W41, W40, W128, round 6 note, D75 P2)
- **E2 — The engine fills the facts; the Narrator writes per section.** The engine writes time, place, present characters, meetings and tasks into the new context, in the world's language; the Narrator's part is one must-call tool per section. `ruled` (W341) — whether these facts are taken at Started or at Ready is open (Q5).
- **E3 — What stays verbatim.** The last 1–2 rounds stay verbatim after compaction, without thinking (a new context changes the prefix, so old thinking could not be replayed anyway). Instructions that must keep working (GM guidance, world rules, whisper rules, the current place's files) live in the stable prefix or an engine-rebuilt block, never only in the conversation. The size of the new context depends on the case; what compaction contains in detail is designed later. `ruled` (W342) — see conflict X3 for how this meets B6.
- **E4 — The summary says what comes next.** The compaction prompt states what should be done immediately next, precisely enough that the next model can call the tools it needs; the compaction is itself a thinking step carrying what happened, the context and the coming tasks. `ruled` (W192, W339)
- **E5 — Scenes are the stretches between compactions.** "The past five scenes" are the stretches between the last five compactions, each with a title and a summary; the number is a setting. Compaction names each scene through a must-call tool. `ruled` (W343, W85, W40)
- **E6 — Registered items come back at every compaction.** The engine puts back the registered items (meetings, tasks, travelling characters, missed meetings) at every compaction. Story errands (things the Narrator asked for but nobody registered) rely on the compaction prompt; compaction must keep and handle them. `ruled` (W344, W166, LATER-03)
- **E7 — Compaction registers no tasks.** Compaction is a process the player cannot take part in, so in V1 it has no optional task-registration tool; nothing it writes needs the player's consent. `agreed-draft` (D63)
- **E8 — Compaction updates the public world documents.** Every compaction updates each place the player passed, the "what everybody knows" document and the player's appearance, each through a must-call tool where "no change" is valid. The public documents are written in the same compaction, and the prompt requires public facts only. Places the player passes are not updated in the public documents at once; they wait for the next compaction (characters present already have the newest context; absent characters go by their own memory). `ruled` (W346, W212, W200, W151; V1 trade-off, revisited after play-testing)
- **E9 — The player's edit wins.** The compacting Narrator receives the newest version of a document, marked as the player's edit, and that version takes precedence. Only the pages being written are locked; a player edit in progress is kept as a draft (C11). `ruled` (W237, W347)
- **E10 — NPC short memory.** NPCs (people who are not characters) keep a short memory, written by compaction. A memory file exists only after an NPC is promoted to a character. NPCs are identified by descriptions, not by position numbers. `agreed-draft` (D81 P12, W73, W198, W254, W287) — whether the short memory and W287's one-line current state per NPC in the place documents are one thing is open (Q6).
- **E11 — Registered NPCs of a scene.** The compaction records which registered NPCs a scene had. The player's choices (a V2 feature) go to the GM. `ruled` (W252)
- **E12 — The GM's player-notes pass runs at compaction.** `ruled` (W208) — whether its results roll back on a rewind is open (Q7).
- **E13 — No chapters.** Whether compaction updates the plot description is studied later under "dramatic tension". `ruled` (W345)
- **E14 — Disabling a character: an in-story death recorded by compaction.** In V1 a character is disabled only by compaction, and only when its death in the story is confirmed (not a disappearance the story needs to undo later; the Narrator keeps such threads alive). The compaction's disable option is a setting, **default off**. A disable written in the background is pending until Ready: at Ready the Narrator re-checks it against what happened in the Started–Ready window. The Narrator gets the re-check tool only when a disable is pending; confirming disables the character, cancelling or not answering keeps it. V1 cannot revive a disabled character (plugins may); V1.5 considers asking the player's consent. `agreed-draft` (D81 P15, D84 item 2, D85, D63)
- **E15 — After a compaction.** A refresher goes to the Narrator, with the plot status as a hint, and each character receives its newest EVENT summary. `ruled` (W220, W335, W156; C02, C03)

### F. Manual compaction (`/compact`)

- **F1 — `/compact` stays, as an engine command.** The player types `/compact` (final name to decide). The engine handles it; it never reaches a model as text. The GM cannot trigger compaction but tells the player how. `ruled` (W216, W231, W218, REQ-11)
- **F2 — When `/compact` runs.** With nothing running it compacts at once. It is refused with a message while a round is running ("cannot compact now; compact after the round ends"; no queue), when no round has completed since the last compaction, and while the previous compaction's reflections are still being written. `ruled` (W224, W235, W245) — how it meets background compaction is open (Q2).
- **F3 — The cost is shown first.** When `/compact` is typed, the frontend estimates the cost and shows it in the command's popup, with a shimmering 「计算中」 bar while estimating. No extra button; only `/compact`, plus "compact now" when plugin tools change (plugin tool changes take effect at the next compaction). The cold start does not teach `/compact`, because it costs real money. `ruled` (W348, W280)

### G. The official rewind point

- **G1 — Every compaction is an official rewind point, placed at Started.** Rewinding to it loads the context as it was at Started, with nothing after Started. The point is offered in the calendar once Ready has been reached (the summary and its reflections exist). A character's own reflection on leaving is not a rewind point. `agreed-draft` (D82 item 1, D81 P08 recommendation, W195) — how this meets W350's landing rule is a conflict (X5); the rest of the rewind rules are in C09.

## History

| Superseded item | Replaced by | Whole / part | Note |
|---|---|---|---|
| W9 (fixed thresholds 120K / 130K / 150K) | W338; D75 P4 | part | Thresholds derived from the model; warning = background start (A1). |
| W39 (context warning as a compaction signal) | W72; D75 P4 | part | The warning now starts background compaction (A3). |
| W40 (Narrator writes the state; continuations to compaction) | W343 | part | "Past five scenes" = stretches between compactions (E5). |
| W41 (window; the Narrator compacts at a natural beat) | W338, D76-Q6 | part | No natural-beat compaction; the checklist stays (E1). |
| W43 (map leave as a compaction point) | W43 withdrawn, W67 | whole | A map leave is not a compaction point (A5). |
| W72 (thresholds; open: a Narrator compaction tool) | W338, D75-auto-start | part | Starts by itself; the Narrator cannot compact. |
| W85 (previous scene's title) | W343 | part | Each scene is named (E5). |
| W338 (compaction window; the Narrator may only suggest, with a consent window) | D76-Q6 | part | Hard cap stays; the suggestion's fate is X1. |
| W340 (the player waits for every Narrator compaction) | D75-auto-start | part | The player waits only for a blocking compaction (D2). |
| W353 (the Narrator's suggestion window shows the cost; may suggest again) | D76-Q6, D-A07-01 | part | `/system` now V1 (C02); suggestion as X1. |
| B-02 (fixed thresholds vs derived trigger) | W338 | whole | Derived (A1). |
| B-06 (World Agent's leftover duties) | W252 | whole | Compaction records registered NPCs (E11). |
| B-19 ("scene" after the permanent scene) | W343 | part | Scene = stretch between compactions. |
| C-24 (other `/compact` refusal cases) | W352 | part | Still open in part (Q2). |
| W195 / W350 (rewind point reached when compaction and all reflections are written; landing where the last reflection was written, rounds in between kept) | D82 item 1 | part | Point at Started, nothing after it; primary in C09 (X5). |
| D76-Q5 (target after the prefix: keep the compaction running and share it) | D83 W4 (option C for a rewind inside the window) | part | Under study with option C (X4); primary in C09. |
| W73 / W198 (NPC short memory by position number) | W287; confirmed by D81 P12 | part | Position numbers replaced by descriptions; the short memory stays (E10). |

## Open questions

Each with what is asked, any recommendation already on record (whose), and the research-checklist points (`architecture/research-considerations.md`) that matter most.

- **Q1 — Does the Narrator still have a "compact here" request?** See X1. On record: the D78 recommendation (conflicts-found P07) to mark W338/W353 as superseded. My recommendation: drop it in V1. Checklist: when a tool is offered (12), cost (15), consent (11).
- **Q2 — `/compact` under background compaction (P07, C-24).** Does `/compact` start a background compaction or a blocking one, and is it refused during the Started–Ready window? On record: P07 asked it; no answer. My recommendation: `/compact` runs a blocking compaction at the last read position (the player asked for it, so waiting is expected) and is refused during the Started–Ready window with the existing "reflections are still being written" message. Other refusal cases (C-24) stay open. Checklist: time (8), what the player sees (16), rewind (7).
- **Q3 — Does a rewind cancel a running compaction anyway? (D76-Q5's question, D77-optionC, D65-Q7.)** The owner asked whether rewinds cancel all calls anyway; D83 W4 chose option C for a rewind inside the window; option C's timing is still to be studied by a specialist after this cleanup. On record: the option C recommendation (cancel running calls, reuse finished results whose inputs lie before the target, by fingerprint). Checklist: rewind (7), durability (14), cost (15).
- **Q4 — How the official rewind point is labelled and what the rewound world contains (with C09).** With the point at Started: which summary and which reflections does the rewound world load (they finished after Started)? My reading of D82: the summary and the reflections written for that compaction, with no turns after Started. Checklist: rewind (7), compaction (10).
- **Q5 — Engine-filled facts: as of Started or as of Ready?** The engine writes time, place, present characters, meetings and tasks (E2), but the Started–Ready window can change all of them. My recommendation: the engine fills them as of Ready, when the switch happens; the summary text stays as of Started. Checklist: compaction (10), time (8).
- **Q6 — NPC short memory: one record or two? (P12.)** W73/W198: a short memory placed after the shared prefix; W287: one current-state line per NPC (no name) in the place documents. D81 P12 says to keep it, written by normal compaction. My recommendation: one record, stored with the place document and shown after the shared prefix. Checklist: horizon (1), context (4).
- **Q7 — Does the GM's player-notes pass roll back on a rewind? (W208, open in the rulings.)** On record (rulings): "most likely the user gets an option". Also: under background compaction, does it run in the sub-thread or after Ready? My recommendation: after Ready, as its own background job. Checklist: rewind (7), cost (15).
- **Q8 — Which threshold values?** The warning threshold and the hard cap are both derived from the model (A1), but no rule says how far apart they are. Checklist: settings (13), cost (15).

## Research items

- **R1** — Summaries (the scene summary, character EVENT memories, RECAP) record the ledger range and round or message numbers they cover, so a search can jump there (REQ-05, proposed).
- **R2** — How to compact well and the compacted state's form (how much, which content, a state file or JSON); provider-native compaction (Q-21). The Narrator-called compaction tool listed in the same item is moot after B2 (C.2-research-C08).
- **R3** — The compaction prompt wording, including telling the sub-thread that unread and coming content will follow (D75-opencode, D83 W1, W3).
- **R4** — Compaction wording that stores world facts (who runs a place, opening habits) within the player's horizon; possibly a Narrator memory document (D61-R1).
- **R5** — Compaction is atomic: cut before its commit, it never happened in the new world, and the Narrator compacts again at the threshold; check against background compaction (D65-RT-61).
- **R6** — A uniform rule for when a tool is offered (owner research item, D85); the disable re-check tool (E14) is one case (primary C12).
- **R7** — Functional characters' reflection architecture, to be discussed together with compaction and character reflection (D69-functional-reflection; primary C03).

## Conflicts found while writing

- **X1 — The Narrator's "compact here" request after background compaction.** Ids: W338, W353 (the Narrator may request compaction; the player accepts or rejects in a consent window that shows the cost; it may ask again) vs D75 P4 and D76-Q6 (compaction starts by itself at the warning threshold; natural-beat compaction and the compaction reminder are removed). Example: at a quiet moment below the warning threshold the Narrator wants to compact; does it still have a tool for that? *My recommendation:* drop the request in V1; the player keeps `/compact`.
- **X2 — `/compact` and the background flow.** Ids: W216, W224, W235, W245, W348 vs D75, D76. Example: the player types `/compact` during the Started–Ready window. W245 refuses "while the previous compaction's reflections are still being written", which matches the window, but nothing says what `/compact` does outside it. *My recommendation:* as Q2.
- **X3 — "Last 1–2 rounds verbatim" vs "summary plus turns after Started".** Ids: W342 vs D75 P3, D76-Q2. Example: Started at round 40, Ready at round 43. Under D75 the new context is the summary (to round 40) plus rounds 41–43 verbatim; W342 would also keep rounds 39–40 verbatim. *My recommendation:* in the background flow the turns after Started are the verbatim part; W342's 1–2 rounds apply to a blocking compaction. Ask the owner.
- **X4 — A running compaction at a rewind: keep or cancel.** Ids: D76-Q5 (target after the prefix: keep running, share with every world containing the prefix) vs D83 W4 / option C (cancel calls still running at a rewind; reuse finished results) and W364 (3) (V1 re-runs reflections and other AI replies). Example: the compaction started at 14:00 is still running when the player rewinds to 14:10. D76-Q5 keeps it; option C cancels it and the new world has to compact again. *My recommendation (as the D78 review's P09):* write neither as final; the option C study decides, with this case named.
- **X5 — Where a compaction's rewind point lands.** Ids: W195, W350 (the point is reached when the compaction and all its reflections are written; opening it lands where the last of its reflections was written, rounds played in between are kept) vs D82 item 1 (the point is at Started; rewinding loads the Started context, nothing after it). Example: compaction Started 14:00, Ready 14:06 with three rounds between. W350 keeps the three rounds; D82 drops them. *My recommendation:* D82 wins as the later owner answer; W350's landing clause is superseded in part, and C09 should record it.
- **X6 — Reading note on D83 W3.** The D83 context line lists W3 as "at Ready re-check a 'disable'"; the owner's answer to W3 speaks of reflections ("not merged; use the latest reflection content"). I followed the decision log (C2: the latest reflection wins), and took the disable re-check from D84 and D85 (E14). *My recommendation:* confirm that W3's answer was about the queued leave reflection.
- **X7 — Ready and unfinished reflections.** D75 P3 defines Ready as the end of the current `user_turn`; D76-Q3 makes reflections and summary take effect together at Ready. Example: the summary is done at round 42 but one reflection is still running at the end of round 42's turn. *My reading (used in the Terms):* Ready is the first turn end at which both the summary and all its reflections are written. Confirm.

## Cross-references (items whose primary lives elsewhere)

From the classification's secondary list for C08; read them in the named component.

- **C01 principles:** W237.
- **C02 Narrator:** W21, W67, W287, W325, W334, A05-C03-s1 (map pictures stay in the Narrator's context; compaction handles the size), C.2-todos-C02.
- **C03 characters:** W73, W151, W156, W198, W200, W240, W254, B-15, D69-functional-reflection.
- **C04 chat:** W141, D-A06-14.
- **C05 tasks and Scheduler:** D-A06-05, D-A06-07, D63-task-tool-onscene, D69-appointments-only.
- **C06 time:** W7, W10, W250.
- **C09 rewind and interruption:** W195, W350, D75-P1, D76-Q1, D76-no-branches, D77-optionC, round-28-note.
- **C10 GM, MCP, plugins:** W218, REQ-10/REQ-11.
- **C11 settings, models, frontend:** W84, W209, W276, W347, REQ-04.
- **C12 tool design rules:** W231, W280, C.2-wording.
