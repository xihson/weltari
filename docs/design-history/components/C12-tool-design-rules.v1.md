# C12 — Tool design rules (version 1)

Written 2026-11-03 (phase 2 of the component reorganisation, D86) from `components/_index/classification.md` (C12 table and its 47 secondary references), `conflicts-found.md`, `unclassified.md`, the open requirements list, the rulings sections the rows name, and the owner answers D81–D85 given after the classification. This file is the baseline of past decisions on how tools are designed. Later owner updates go first into `C12-tool-design-rules.draft.md` and are merged into a new version file; this file is never edited. Paths are relative to `docs/design-history/`.

**Status tags.** `ruled` = a numbered ruling (W id) or a requirement registered with it, still in force. `agreed-draft` = the owner agreed but it was never turned into a W ruling. `ruled + agreed-draft` = a ruling whose current form includes later agreed changes. Sources are in brackets at the end of each decision.

**Why this document is short.** Most rules about tools were made while deciding a particular tool, so their primary home is the component that owns that tool. This document holds the general rules that have no other home, and lists every tool rule that lives elsewhere in the cross-reference table at the end, so that someone designing a new tool (or a plugin tool) can find them all from here.

---

## Purpose

Rules every tool must follow, whoever offers it (the engine, a plugin, the GM): how tools refuse, how they report results, how they are named and listed, how slash commands are routed, and what a harness says about itself. A **tool** here is a function a model can call (for example the Narrator's `set_scene`, a character's `send_message`). A **harness** is one model-driven module with its own prompt and tools (the Narrator, a character in chat, the GM).

## Related components

- [C01 principles](C01-principles.v1.md): horizon, "prompts describe, they rarely forbid", true and objective input.
- [C02 Narrator](C02-narrator.v1.md): the Narrator's tools (`set_scene`, `user_turn`, `narrate`, `character_turn`), notices, the tool-call cap.
- [C03 characters](C03-characters.v1.md): characters' tools, must-call reflection tools.
- [C04 chat](C04-chat.v1.md): chat tools (`send_message`, RECAP).
- [C06 time](C06-time.v1.md): time tools and how they report time.
- [C08 compaction](C08-compaction.v1.md): manual compaction, compaction tools.
- [C09 rewind and interruption](C09-rewind-interruption.v1.md): refusals as interruptions, causal pointers.
- [C10 GM, MCP, plugins, world creation](C10-gm-mcp-plugins-world.v1.md): plugin tools, the GM manual.
- [C11 settings, models, frontend](C11-settings-models-frontend.v1.md): settings that change tool lists, model switches.

## Terms used in this document

- **Refusal**: a tool result that says the call was not carried out, with the reason. The player declining a consent window also counts as a refusal (decision 6).
- **Consent window**: a frontend prompt the player must answer (approve or decline).
- **Stable prefix**: the start of a model's prompt that must stay byte-for-byte the same between calls so the provider's prompt cache and kept thinking stay valid. The list of tools is part of it.
- **Model session**: the stretch of one model's conversation between two compactions (or between start and the first compaction).
- **Must-call tool**: a tool a harness must call in a given step, where "no change" may be a valid answer (for example the presence tool in every reflection). An **optional tool** may be called or not.
- **Ledger**: the append-only record of everything that happened; its order is the "ledger position".

---

## Current decisions

### Refusals

**1. Every tool declares its refusals and never fails silently.** Each tool, plugin tools included, defines which of its results count as a refusal or an error. Every refusal states its reason and what to do next, never a silent failure (an agentic-harness rule). Example: a consent window the player answered by typing returns "the player declined; they may give a reason or new instructions next". The engine counts only declared refusals: after a small number of consecutive refusals (about 3) it ends the run itself with a clean close of the unit (the round). Tools that legitimately need several calls in a row do not count as refused. `ruled` [REQ-12; W279 (3), (4); R18]

**2. Every refusal is a refusal, handled as an interruption.** Anything that blocked the player and was not answered counts as refused, including consent windows still pending at a rewind target, with a clear reason ("the player declined; a reason or instructions may follow"). All player refusals are in essence interruptions and are handled the same way; every tool answers a refusal in this one unified form. This replaces an earlier research recommendation that such items are "void, not refused". `ruled` [W307; unifies W279 (2)]

### Tool lists

**3. The tool list is fixed for a model session.** No tools are added to or removed from a model's list in the middle of a session, because a change invalidates kept thinking and the prompt cache (provider behaviour noted in research R18). Refusals go through tool results, never by removing a tool. Plugin tool changes take effect at the next compaction; the frontend also offers "compact now". A user setting that changes a character's tool list takes effect at that character's next call or session boundary, whichever does not break the byte-stable prefix; a setting that only changes the engine's checks or a tool's results applies at once, and its state is stated in the part of the prompt that changes per call where the model needs it. `ruled + agreed-draft` [W280, REQ-13; D-A06-25 (2) (D61 draft, owner-confirmed D43 R4-8 and D49/D53/D54)] — see conflict K1 on tools offered only under a condition.

### Ordering

**4. Every tool and rule states how it is ordered.** For every tool and rule the design states whether it orders by ledger position, by fictional time, or both. Examples: who proposed a meeting first = ledger order; meeting expiry and no-show = fictional time; a rewind target = both. `ruled` [REQ-08; W188]

### Slash commands

**5. Two kinds of slash command, one registry.** Engine-level commands (for example `/compact`) are handled by the engine and never reach a model as text (a regression elsewhere once sent `/compact` to the model as a prompt). Model-level commands become a message to the Narrator: `/goto` (an idea) sends something like "the user wants to go to: …" (wording to polish; the text after `/goto` is usually plain language) and urges the location-change tool, with no other effect. One registry holds both kinds, and plugins may add commands. The GM cannot trigger compaction but tells the user how. `ruled` [W231, REQ-11; W216] — see open question Q2 on `/goto` next to `/system`.

### Harnesses and plugins

**6. Every harness reports who it is.** Each harness can say what it is, so the GM can explain every module to the player; plugins add their own descriptions. `ruled` [RES-34]

**7. Plugins are bound by the same rules.** What a plugin feeds the Narrator must be true and objective; anything it reads beyond a character's or the player's horizon carries the spoiler reminder; it declares which of its tools are must-call and which optional, and its units for rewind; it may use slash commands and add tool descriptions. `ruled` [W231 (surviving part, rulings §10.3); W171, W160, W73, W144, RES-34]

### Words used in tools

**8. No single neutral channel term.** The engine uses technical channel types (DM, group, scene and so on) in code; narration and model-facing text use each world's own description of how people communicate. There is no one in-world neutral word for "channel". `ruled` [W61]

### Records every tool call leaves

**9. Causal pointers on every event.** Every event carries a globally unique `event_id` (stable when copied into another world), its ledger position (per world), `unit_id` and `parent_unit_id`, `cause_id` (one direct trigger; further inputs are covered by `as_of`) and, for model calls and background jobs, `as_of` (the ledger position its input was built from). The append function requires them in its type; a test checks that every write site supplies a cause. `ruled` [REQ-15; W306; R20]

**10. Switching models inside a world is allowed; the code has one check point for it.** The engine sends everything the new model can accept and restores as much of the context as possible (thinking included where valid). If the new model cannot accept the old thinking, it falls back to history without thinking and rebuilds the cache once. If the new model's context window is smaller, it compacts at once. `ruled` [REQ-14; W275]

---

## History

| Superseded item | Replaced by | Whole / part | Note |
|---|---|---|---|
| W280 "no tools are added or removed mid-session" as the only rule for setting changes | D-A06-25 (2) | part | Settings that change a tool list apply at the next call or session boundary. |
| C-32 final tool naming (`charactercall` → e.g. `character_turn`) | W383 | whole | Named `character_turn`. |
| R20 "pending items at a rewind target are void, not refused" | W307 | whole | Every refusal is a refusal, handled as an interruption. |
| W279 (2) a pending consent window is refused when the player presses the map | W307 | part | Unified into the general refusal rule; the map-move part is further changed by D-A06-01 (3) (C02). |
| W328 "void and redo" after repeated tool errors | W333 | part | The engine ends the round (C02); consistent with decision 1. |

---

## Open questions

- **Q1 — A table of every must-call and optional tool.** The rulings ask for one table listing, per harness, each tool and whether it is must-call or optional, because plugins must declare the same for theirs. Not yet written. *On record:* no recommendation. *My rec:* build it together with the owner's research on conditional tools (research item R1), so each row also states when the tool is offered. [C.2-todos-C12; W35, W73]
- **Q2 — Does `/goto` still exist next to `/system`?** `/goto` was an idea for a model-level command that sends the Narrator a move request. Since then `/system` became the player's general out-of-character channel to the Narrator in V1 (D-A07-01), and the map press, the `user_turn` travel option and the site preview's 前往 all carry move requests with the player's approval. *My rec:* ask whether `/goto` is still wanted; if yes, decide whether it carries the player's approval for the named place like a map press (then the following `set_scene` needs no consent window) or is only a message. [W231, REQ-11, D-A07-01, W404/W424]
- **Q3 — How far may plugins change engine tools?** *On record:* D66 rec (research review): never edit, only extension points (registries, add-only refusal hooks, observers, description slots, single providers); parked until the plugin round (owner D67). [D66-Q3, D66-R-4, D61-R10]

## Research items

- **R1 — One rule for conditional tool availability (owner's own research item).** Many tools depend on a condition (for example the Narrator gets the disable re-check tool at Ready only when a compaction has marked a character as disabled; settings can switch a tool off). The owner wants one general rule instead of "a condition here, a condition there", and says the engine must be built around tool calls. [owner `D85-…-source.md`; `research-considerations.md` point 12]
- **R2 — Query tools share one shape (proposed).** A question goes in; extracts come out with message numbers or source ids; "not found" is an allowed answer. This keeps the door open for a reader agent later without changing prompts or schemas. [REQ-03; W147]
- **R3 — Wording to research or decide:** the forced-leave reminder (W233); the "passage of time" refresher hint (W244); the Gamebook "may have changed" warning (W209); RECAP and memory-note positive wording (W186); the meeting-proposal rejection text (W183); the `/goto` message (W231); the `/compact` name (W216); the personality-change prompt (W204). [C.2-wording]
- **R4 — Field names say what they mean.** The owner's rule for the extra-time field on `set_scene`: name it so its meaning is clear (for example `plus_advance` or `then_advance`); the exact name is to be researched. *My note:* this reads as a general rule for all tool fields, but the owner said it about this one field; confirm before applying it generally. [owner D70 ("字段名说清楚意思"); D70-field, primary C02]

## Conflicts found while writing

- **K1 — A fixed tool list vs tools offered only under a condition.** Decision 3 says no tool is added or removed in the middle of a model session (cache and kept thinking). Owner D85 says the Narrator gets the disable re-check tool only when a disable is pending, and D81 P15 makes compaction's disable option a setting (default off). *Example:* a background compaction confirms that Mia died; at Ready the Narrator's first call must offer the re-check tool, which was not in its list a moment earlier. *My rec:* this fits decision 3 if conditional tools change only at a point where the prompt is rebuilt anyway. Ready is such a point: the context switches to the compacted one there, so the tool list can change at Ready at no extra cache cost. Where no such point exists, the alternative is to keep the tool in the list always and have it refuse with a reason when nothing is pending. Hand both options to the owner's research item R1. [W280, REQ-13, D-A06-25 (2), D85, D81 P15]
- **K2 — "Takes effect at the next compaction" under background compaction.** Decision 3 says plugin tool changes take effect at the next compaction. Compaction now runs in the background: it starts at the warning threshold ("Started") and the swap to the compacted context happens at "Ready" (C08). *Example:* the player enables a plugin while a background compaction is running: does its tool appear at Ready of that compaction, or only at the next one, because the compaction's sub-thread started with the old tool list? *My rec:* the tool list changes at Ready, when the stable prefix is rebuilt; the running compaction's own sub-thread keeps the list it started with. Ask the owner. [W280, REQ-13, D75, D76]
- **K3 — Which refusals count towards ending a run?** Decision 1 lets the engine end a run after about 3 consecutive declared refusals. Decision 2 makes every player refusal (a declined consent window) a refusal too. *Example:* the Narrator proposes three moves in a row and the player declines each consent window: by the letter of both rules the engine would end the Narrator's run, although nothing went wrong. *My rec:* count only refusals the engine gives to invalid or not-allowed calls (schema and state gates, a non-existent place, a tool-call cap), not the player's declines, which are interruptions handled as in decision 2. Ask the owner. [REQ-12, W279 (4), W307]

---

## Cross-references (primary in other components)

Tool rules whose home is another component. Anyone designing a tool should check them.

| Rule | Items | Component |
|---|---|---|
| Find the underlying rules: design tools from a "harness → harness tool" logic, e.g. time-related tools always return time, scene-related tools return scene facts; design an architecture rather than item by item | W97, LATER-11 | C01 |
| Every state-changing tool result states the complete new state ("it is now day 3, 21:40", not "+2 hours"); every time a tool returns is the full time, date included; a time target already past is reported truthfully and nothing jumps | W220, W430 | C02, C06 |
| Everything fed to the Narrator is true and objective; beyond-horizon reads carry the spoiler reminder | W171, W160 | C01, C10 |
| Prompts describe; they rarely forbid; limits that must hold are enforced by the engine (what is shown, schema and state gates, refusals with a reason), not by wording alone | W440 | C01 |
| State the reason behind every limit, and keep it short | D-A05-S09 (4) | C07 |
| Tool names look real; no names with out-of-character risk; align names before coding | OPEN-18, W109, W188, W181 | C01, C04, C06 |
| Renames: `end_turn` → `user_turn` (no option-forcing question tool; suggested options shown by default); `charactercall` → `character_turn` (presence first, then the turn; a turn for a character that is not present is refused with the reason) | W48, W383 | C02 |
| Must-call and optional tools (the presence tool in every reflection; NPC short memory) | W35, W73 | C03 |
| Engine-enforced prerequisites (the Narrator's first call after `/whisper` must be `whisper`; `create_world` enforces the other creation tools) | W42, W55 | C02, C10 |
| A half-written tool call is never executed (schema gate) | W192 | C08 |
| Engine notices follow the coding-agent pattern: attached after the next tool result, never interrupting thinking; a notice never forces the narration tool | W262, W269 | C02 |
| The Narrator sets the pace; tool results go to it (a direction) | W115 | C01 |
| No cap on character calls; at most 50 tool calls per round (warning from the 45th), then every tool is refused and the Narrator is told to end with `user_turn`; after repeated tool errors the engine ends the round | W322, W328, W333 | C02 |
| Required calls with a deadline of N rounds: no hint within N rounds, then enforced as for the map press (hint, other tools refused, error and retry); general, so plugins can request "call X within N rounds" | W417 | C10 |
| A map press and pending consent windows: the engine executes the place change itself if the Narrator keeps failing | W279 | C02 |
| Keeping thinking with tools; stored as the readable summary; a model switch that cannot carry thinking restarts the conversation | W128, W112, W116 | C11, C04 |
| GM user manual queryable per version; engine-level slash commands | REQ-10/REQ-11 | C10 |
| Manual compaction `/compact` | W216 | C08 |
| Chat: not sending is a tool call; "must reply" setting refuses "send nothing"; text outside the tools is hidden, one repair call; group etiquette in the stable prefix and a recipients filter slot; an optional `conversation` field on `send_message` and RECAP | D-A06-10, D-A06-11, D-A06-24, SP22-rec-conversation-field, SP22-rec-etiquette-filter | C04 |
| A character's leave tool is a leave request (an attempt) the Narrator must handle in its next call; how the Narrator records a block | D-A02-01, D61-R3 | C02, C03 |
| The leave-step registration by characters (superseded: in scenes only the Narrator registers and voids tasks) | D-A06-27 | C05 |
| A named place that does not exist is refused at once, with the reason and a hint to query places | A05-C11-s2 | C07 |
| One site tool and a three-mode place query | SP23-rec-tools | C07 |
| A new-picture request must say what is missing and what to generate; backdrop tool wording | D62-N6, SP24-rec-missing-guard, D61-R5 | C07 |
| Plugin tools: namespaced names (`<plugin>__<tool>`, `/<plugin>:<cmd>`, duplicates refused); a deterministic prompt surface frozen per session with plugin text in a fixed slot and a byte test over the tool list; "extend, never patch" engine tools | D66-PC-09, D66-PC-11, D66-PC-names, D66-R-1, D66-R-4, D66-R-5, D66-Q3 | C10 |
| Plugin tools are never auto-accepted in Auto mode; manual consent on first use with "always allow later" | D71 (plugin consent) | C10, C11 |
| Older item: character-facing context names in-world participants, never "the User" or human/AI labels (outcome of the legacy review not recorded) | REG-M-16 (`unclassified.md`) | C03 |
| Older item: a tool registry per role, a "list/search tools" tool, MCP as the route for players' agents (outcome of the legacy review not recorded) | REG-A-04 (`unclassified.md`) | C10 |
