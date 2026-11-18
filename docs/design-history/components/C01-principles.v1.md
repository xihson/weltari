# C01 — Principles and process (version 1)

Written 2026-11-03 (phase 2 of the component reorganisation, D86). Built from the C01 table and its secondary list in `components/_index/classification.md`, the sources each row names, and the owner answers given after the classification (D79–D85; later wins). This file is the baseline of past decisions on Weltari's design principles and on how decisions are made and recorded. It is never edited: agreed changes go into `C01-principles.draft.md` and are merged into a new version file. the rulings record stays as frozen history.

## Purpose

C01 holds the rules that apply to every part of Weltari: what the multi-agent design is for, what every model may see, how contexts grow, how prompts are written, and how the project records, replaces and reorganises its decisions. Component documents C02–C12 apply these rules; where a principle has a concrete form in one component, that component holds the detail.

## Related components

- [C02 — Narrator](C02-narrator.v1.md): the main user of the truth, horizon and "describe, don't forbid" principles.
- [C03 — Characters](C03-characters.v1.md): characters' own goals and memory; reflection inputs pinned by ledger position.
- [C09 — Rewind and interruption](C09-rewind-interruption.v1.md): causal pointers, no branches, the state-classification map.
- [C10 — GM, MCP, plugins, world creation](C10-gm-mcp-plugins-world.v1.md): plugin rules that follow from these principles.
- [C11 — Settings, models, frontend](C11-settings-models-frontend.v1.md): what is sent back to a model; settings are not rewound.
- [C12 — Tool design rules](C12-tool-design-rules.v1.md): finding the underlying rules of tools; refusals with reasons.
- All other component documents (C04–C08) apply the principles below.

## Terms used here

- **Narrator**: the model that runs the player's scene and calls characters. **Character**: a person with its own model calls, memory and goals. **NPC**: an unnamed background person the Narrator speaks for. **GM**: the game-master agent outside the story; **MCP**: the external-agent interface.
- **Horizon** (视界): what a given model or person can see or know.
- **Ledger**: the append-only record of every event; nothing in it is ever updated or deleted.
- **Fictional time**: the world's own clock; **real time**: the wall clock.
- **Stable prefix**: the start of a model's context that stays byte-identical between calls so the provider's prompt cache holds.
- **W id**: a numbered ruling of the 2026-10 walkthrough (the rulings record, now frozen). **D id**: a later decision or owner answer.
- **Component document**: one of the twelve files `components/Cnn-….vN.md`; its **draft file** collects agreed changes not yet merged.
- **Consent window**: a frontend prompt in which the player approves or declines something.

## Current decisions

Status tags: `ruled` = a numbered ruling or an unnumbered decision of the walkthrough; `agreed-draft` = agreed by the owner after the walkthrough, not yet a ruling. Items marked *(restated from Cnn)* have their primary home elsewhere and are not counted as C01 decisions.

### A. Design principles

**A1. What the multi-agent design is for.** Characters do not store the plot; they store their own memories, their own understanding within their horizon, their goals and so on. The Narrator handles pacing, drama, realism, the orchestration of several characters and of the plot, horizon control and analysis, and tells the story clearly from the player's side. Every character and NPC pursues its own goals; the goals conflict; the Narrator's horizon control turns those conflicts into rises and falls, and that is what makes the story good. The agents are not asked to write a story or simulate an event: every person, NPCs included, is alive. Everything Weltari builds is a true harness that limits the characters as little as possible and renders a real, vivid horizon from what they do. — `ruled` [W213]

**A2. Everything fed to the Narrator is true and objective**, including what plugins feed it. Notices about arrivals, chance encounters and changes are worded as objective facts (details in C02). — `ruled` [W171]

**A3. Fictional time is the ruling clock.** All content carries the world's fictional time. The real-time stamp in the append-only log stays, but rules use fictional time. Timestamps are a universal concept and very important: they let a model judge conflicts intelligently. (Which inputs a reflection reads is no longer decided by fictional time but by ledger position: see C03/C09.) — `ruled` [W16 (surviving part), W50]

**A4. Horizon.** Every model sees its own thinking and never what is outside its horizon, in chat and in scenes. — `ruled` [W112 (surviving part)]

**A5. Model contexts are append-only.** What was sent to a model is kept in its history exactly as sent: never edited, only appended. Updates reach a running conversation as appended notices, never as edits. What is sent back to a model is, as far as possible, exactly what it produced before, so the cache holds and its chain of thought is not broken (detail in C11). — `ruled` [W211, W119, W33, W258]

**A6. Taking part, not manipulating.** The player always takes part in the world rather than manipulating it. Player edits of documents are a fallback only, and the player is responsible for their own out-of-character edits. — `ruled` [W217, W237]

**A7. The Narrator sets the pace (a direction).** Because the Narrator sets the pace, tool results and frontend interactions go to the Narrator, with compaction handling the size. This applies to all tools in principle. It was recorded as a direction, not yet a rule, to be discussed under the tool and settings areas (see Conflicts, Y4). — `ruled` [W115]

**A8. Prompts describe; they rarely forbid.** This applies to every model-facing prompt, narrative prompts first. A prompt describes the model's role, what it sees and what it can do, from where the player stands (for example "you stand in the player's view and render the story for them"), so that the wanted behaviour reads as the sensible thing to do rather than as a rule. Avoid restrictions and "do not …" lists wherever a description carries the same meaning: restrictions weaken narrative creativity to some degree. Necessary limits may still be stated plainly, and in a refusing tone where needed. Limits that must hold are enforced by the engine (what is shown, schema and state checks, refusals with a reason), not by prompt wording alone. Existing style "avoid" lists stay for now and are revisited when the prompts are polished. — `ruled` [W440]

**A9. Every limit carries its reason, kept short** *(restated from C07)*. For every agent prompt, say the reason behind each limit or requirement so the agent can weigh conflicts itself, and keep it short, because everything in the context sways judgement. — `agreed-draft` [D-A05-S09 (4), owner D50]

**A10. Align names before coding.** Every function and tool name must be aligned across the documents before code is written, to avoid drift and misunderstanding. — `ruled` [W181]

**A11. The wave-4 test does not decide single vs multi agent.** The wave-4 test asked models to produce specified content; its tool calls only checked that agents can produce output. It did not test what the engine's Narrator actually needs — adapting on the fly ("见风使舵") to each character's real reply and the player's real input. The two are different abilities, so the test's quality findings do not decide between a single agent and several. No new test for now. — `ruled` [R13-noted-wave4]

### B. How decisions are made

**B1. Design an architecture, not item by item.** Many open items repeat across places and are really architecture problems. One architecture overview lists, per area, everything the owner must handle (must-call tools, memory files, conflicts, documents to write), with research summaries, plus a separate tool-design page. Specialists come after the architecture and its questions are summarised, so they do not work from stale information. The owner also wants the underlying rules of the tools found and the tools designed from them (detail in C12). — `ruled` [W97]

**B2. The architecture overview process.** The overview is one self-built page with two tabs ("architecture overview" and "tool design"). Ten dossiers are drafted (nine areas plus tool design), with research on the web and in the documentation. Each decision gets one primary area; other areas carry a cross-reference only. The overview page is designed from the dossiers. — `ruled` [W103] (see Conflicts, Y2)

**B3. The research queue.** Skipping a research card only means the owner cannot answer it yet; every research question stays and must continue, except Q-20 (TypeSafe "Jev") and the single-Narrator line (Q-19, Q-24), which are paused. — `ruled` [round 7 note]

**B4. Stale research.** R01 and R04 were read from an old checkout (af0480d), not 9de14e6; their findings count only as re-checked in R07. — `ruled` [round 10 correction]

**B5. Rulings are written only after the decisions are settled.** — `agreed-draft` [D49 item 7]

**B6. Second opinions.** Backend questions may later also be put to another model. — `agreed-draft` [D83 W3, D75]

**B7. A checklist before a proposal is called done.** Before a design proposal is called done, walk through the checklist in `architecture/research-considerations.md` (horizon, plugins, model weaknesses, context, security, complexity, rewind and interruption, time, immersion, compaction, consent and Auto mode, when a tool is offered, settings, durability, cost, what the player sees, conflicts as story, data ids, tests) and say what each point means for the proposal. New points are appended, never deleted. — `agreed-draft` [`architecture/research-considerations.md`, started at the owner's request 2026-11-03]

### C. How decisions are recorded

**C1. Add only, never delete.** Old items are never deleted: they are marked as pointing to the new ones, and the new ones are recorded. — `agreed-draft` [D51 last paragraph] (see Conflicts, Y3)

**C2. Superseded items go into a table in a new file.** Superseded decision items are recorded in a new file with a table in the style of the rulings' Appendix A (superseded item, replaced by, whole or part, note). — `agreed-draft` [D52 item 1]

**C3. Rulings stay separate from the register** until the walkthrough is finished; then they go into a new version of the register (a copy; the current register stays as history). — `ruled` [Q-f] (see Conflicts, Y1)

**C4. One document per component.** All decisions are reorganised into one document per component (for example one for chat, one for the Narrator), so that nobody has to read one huge decision file any more; the consolidation flags conflicts and problems it finds. The plan, as accepted: (1) twelve components plus an index; classification comes first; items that cannot be placed go into a file of their own. (2) The component documents become the baseline of past decisions; the rulings record is frozen as history (no delete, no edit, no additions), and the planned step of writing new numbered rulings is replaced by the component documents. (3) Later owner updates go first into the component's draft file and are merged later; a merge creates a new version file (vN+1) and the old version is kept, never deleted, never edited and never added to. The owner's verbatim answer files stay. (4) The documents are in English, in `docs/design-review/components/`; after the cross-check, full Chinese translations marked as drafts go into `components/zh/` for the owner to read. (5) The map document is written now; the map design's files are folded in later. (6) Phases: classification, then writing (two documents at a time), then one cross-check. (7) The classification is checked, and only unclassified items and conflicts are brought to the owner. (8) Each component document ends with an open-questions section. — `agreed-draft` [D77, D79 Z1–Z5, D80 Y1–Y5]

**C5. Name consent windows precisely.** A frontend prompt that asks the player to interact or agree is a window, not a card: call it a consent window (or by what it does) and never "card" or "地址卡", which sounds like a physical card. — `agreed-draft` [D82 item 2]

**C6. Publishing on the owner's behalf (2026-10-25).** The A03 refresh could be published at once, and A04 and further page updates without waiting for the owner, who reviewed them afterwards. A one-off authorisation, kept as a record. — `ruled` [W356]

**C7. Record-keeping checks.** (1) LATER-11, cited both for invitations and for the tool-design logic, is one owner note that covers both topics. (2) The question Q-p / OPEN-09 is fully answered: W88/W89 in part, W91 part 1 (hidden until visited), W92 part 2 (models). (3) Id W389 is withdrawn and never reused. — `ruled` [B-24, B-28, W389]

## Cross-references (items whose primary home is elsewhere)

| Component | Items and what they add to the principles |
|---|---|
| C02 | W33 (updates as appended notices, never prefix edits); W50 (fictional time; the Narrator's narrative plans); W278 (the Narrator renders from the player's point of view); D-A02-01 (8) (engine conflicts are handed to the Narrator as story beats) |
| C03 | W411 (reflection inputs pinned by ledger position, not fictional time; replaces part of W16) |
| C04 | W119 (the chat harness is append-only; RECAP per conversation) |
| C05 | D61-V-Scheduler and the "CRON" wording family (W383, W385, W390, W162, W358, W360, W59, W420, W28): new text says "the Scheduler"; rulings and code names unchanged until a code rename |
| C07 | W57 (to-do: list all V1 trade-offs; creating places is the Narrator's job); D-A05-S09 (sublocation criterion; the "reason behind each limit" rule, A9); Rev 4 glossary and §6 (replaced by site / sublocation, free nesting); SP24-rec-rev4-text; D64-rec-street-id and owner D67 (2): every piece of data carries a stable id so the GM, MCP and painter can edit it later |
| C09 | W306 (causal pointers on every event); D76-no-branches (no branch concept: a rewind copies a new world; interruptions are frequent); R13-todo-state-map (to-do: a map of every piece of state — live, restored on rewind, per world, queued); C.2-research-C09 |
| C10 | D66-R-3 (plugins ask, the engine writes), D66-R-11 and D66-PC-verifier (checks key on declared capabilities, not hard-coded lists) |
| C11 | W258 (what is sent back to a model is exactly what came before); D-A06-25 (settings are in-app; derived values stored with their record; settings are not rewound) |
| C12 | W97 (find the underlying tool rules); D85 (owner research: one uniform rule for when a tool is offered) |

## History

| Superseded item | Replaced by | Whole / part | Note |
|---|---|---|---|
| W16 (reflection validity and memory versions by fictional time) | W411 | part | Reflection inputs pinned by ledger position; "fictional time is the ruling clock" stays. |
| W112 (restart a chat "after the player goes elsewhere") | D-A06-14 (1) | part | No such restart; the horizon principle stays. |
| W389 | — | withdrawn | Id not reused. |
| C-04 (decision-board synthesis points: S-09 "stay here") | W251 | part | "Stay here" flow gone; RJ-05 and M-19 points still open. |
| C-35 (remaining Appendix B items) | rulings section 13 answers (W247–W266 and later) | whole | Each answered item is listed under its own component. |

## Open questions

1. **List all V1 trade-offs in one place; align names before coding.** Walkthrough to-dos, never done. Names still open include `set_scene`'s extra-time field, the NPC speech tool and the Narrator's plan tool (C02). No recommendation on record. [C.2-todos-C01, W57, W181]
2. **Deferred designs.** Image consistency; music; the first-entry prompt; plugin Scheduler entries; GM "fourth wall" storylines; a frontend directive tool; a V2 scheduled message from reflection; a V2 daily summary agent and deeper GM search; V2 player goals from choices; V2 breathing room; a V2 map creator; characters choosing their own destinations; the "Weltari 3" note. Asked: when each is taken up; some may have moved (plugins are parked until a plugin round, D66). No recommendation on record. [C.2-deferred]
3. **Remaining decision-board points.** RJ-05 was recorded as superseded although the owner answered "agree"; M-19's tool-name examples were read as names to avoid. Asked: which reading is right. [C-04]
4. **Empty owner items.** D49 item 5, D52 item 3 and D52 N4 were left empty; nothing was derived from them. Asked: whether the owner meant to answer them. [D61-N4]
5. **Legacy backlog REG-A-07.** An older backlog (V1.5: GM profiling, art sets for minted characters, the player posting to the Feed, a configuration panel for settings that exist only as environment variables; V2: backpacks and `transfer_object`, multiplayer, a resolve loop, FEL/DES/Director, object nesting, group fan-out; the "review wiki writes" toggle deferred; `interact_object` stays) was placed here with low confidence. The owner accepted the recommendation for all 18 legacy items (D81), but that recommendation is not on record. Asked: keep, research, later version, or void, item by item. [unclassified.md REG-A-07, D81]

## Research items

No C01 row has the status `research`. Related owner research items live elsewhere: one uniform rule for when a tool is offered (D85, C12/C02); how to describe geography to the Narrator (D83, C02/C07).

## Conflicts found while writing

- **Y1 — "A new register version" vs component documents.** Ids: Q-f (C3) vs D79 Z2, D80 Y1. Q-f says the rulings go into a new version of the register after the walkthrough; the owner later decided that the component documents become the baseline and `rulings-current.md` is frozen, replacing the ruling step. Example: anyone following Q-f would now write `weltari-decisions` v2 from the rulings instead of updating a component draft. *My recommendation:* record Q-f as superseded (whole) by D79 Z2 / D80 Y1 in the next version.
- **Y2 — The architecture-overview process vs the component documents.** Ids: W103 (B2) vs D77/D79 (C4). W103's overview (one page, ten dossiers, one primary area per decision) was the earlier way to organise decisions; the component documents now carry that role. Example: should a new decision still be added to the overview page? *My recommendation:* mark W103 as completed history (its "one primary area, cross-reference only" rule lives on in the component index) and ask the owner whether the overview page is still maintained.
- **Y3 — "Mark old items" vs "never edit old files".** Ids: D51 (C1: mark old items as pointing to new ones) vs D79 Z2 (old versions: no delete, no edit, no additions) and D52 item 1 (C2: record supersessions in a new file). Example: when a component version is superseded, nobody may add a "see v2" line to v1. *My recommendation:* read C1's "mark" as done only in new files (history tables, as C2 says); confirm with the owner.
- **Y4 — A direction tagged as ruled.** Id: W115 (A7) says "direction, not yet a rule, to be discussed under A09 and A10"; the index tags it `ruled`. No later item records that discussion, although several rules apply it (map moves are instructions to the Narrator, refusals go through tool results). Example: a plugin designer cannot tell whether a plugin's frontend interaction must be routed to the Narrator. *My recommendation:* ask the owner whether A7 is now a rule; until then treat it as a direction.
- **Y5 — "Describe, don't forbid" vs must-wordings in owner draft hints.** Ids: W440 (A8) vs the owner's draft hint 「…你必须使用set_scene工具允许角色离场」 (D-A02-01 (7)) and D71's "the Narrator's skill must say 100 % certain". Example: a prompt polisher applying A8 strictly would rewrite the owner's own hint. *My recommendation:* these are "necessary limits stated plainly", which A8 allows; leave them as drafts and revisit them in the prompt-polishing pass.
- **Y6 — Placement of W16.** The index placed W16 in C01 with low confidence; its principle part (fictional time rules) is here, its reflection part was replaced by W411 (C03/C09). *My recommendation:* keep this split; the cross-check confirms that C03/C09 carry W411.
