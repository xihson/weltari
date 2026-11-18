# C10 — GM, MCP, plugins and world creation (version 1)

Written 2026-11-03 (phase 2 of the component reorganisation, D86). Source index: `components/_index/classification.md` § C10 (60 rows) and its secondary list (61 ids), plus the owner answers D81–D85. This file is the baseline of past decisions for this component. New owner decisions go first into `C10-gm-mcp-plugins-world.draft.md` and are merged later as version 2; this file is never edited.

Paths in brackets are relative to `docs/design-history/`. "rulings" = the rulings record (frozen; its §1–12 body is stale since round 37, so the text below follows the newest source).

## Purpose

This component covers the parts of Weltari that stand outside the story: the **GM** (the game-master assistant the player talks to about the world, not a character in it), the player's own outside agents connected through **MCP** (Model Context Protocol, the standard way an external AI agent calls Weltari's tools), **plugins** (installable add-ons that extend the engine), and **world creation** (the first build of a world, its cold start and the tutorial). It says what each may read and change, when the player must agree, and which plugin rules are decided versus only recommended.

**Related components:** [C01 principles](C01-principles.v1.md) (horizon, append-only, "taking part, not manipulating") · [C02 Narrator](C02-narrator.v1.md) (story seed, first-entry prompt, tool list) · [C03 characters](C03-characters.v1.md) (new characters, disabling, personality lock) · [C05 tasks and Scheduler](C05-tasks-scheduler.v1.md) (presence data, plugin timed items) · [C07 map and places](C07-map-places.v1.md) (who may add sites and edit the map) · [C08 compaction](C08-compaction.v1.md) (manual `/compact`, GM passes at compaction) · [C09 rewind and interruption](C09-rewind-interruption.v1.md) (GM rewind search, plugin rewind rules) · [C11 settings, models, frontend](C11-settings-models-frontend.v1.md) (Auto switches, plugin settings and folders) · [C12 tool design rules](C12-tool-design-rules.v1.md) (plugin tool names, prompt surface, conditional tools).

## Terms used here

- **Harness:** one model-driven role with its own prompt and tools (the Narrator, a character, the GM, the map agent …).
- **Horizon:** what a given person or character can know. "Beyond the player's horizon" = something the player has not seen or learned.
- **Ledger:** the world's append-only event log; everything else is rebuilt from it.
- **Consent window:** a prompt in the frontend that waits for the player to agree or decline (owner rule D82: never call these "cards").
- **Auto:** a per-harness switch that makes the engine accept that harness's consent requests by itself once the player has read up to them.
- **Scheduler:** the engine's timer system for fictional-time jobs (presence refresh, check-ins, meeting times).
- **Rewind unit:** a stretch of activity that a rewind can cut or keep as a whole (a scene round, a DM turn …).

## Current decisions

### A. The GM

**A1. The GM is all-powerful, with consent.** The GM can read and change all content and use every function, but every change it makes needs the player's agreement. For anything it cannot do itself, it says so and tells the player how to do it; for example, it cannot start a compaction, but it explains where `/compact` is and how it works. This includes version updates: the GM can look up what changed, read it and relay it. The GM has a user manual it can query, updated with every engine version. Engine-level slash commands such as `/compact` are handled by the engine itself and are never sent to a model as text. `ruled` (W218, REQ-10, REQ-11; rulings §10.1 l.452, §5.4 l.300)

**A2. Which GM changes need consent.** Only changes to **world data** need the player's consent; a full list of the GM's scope will be written later. `agreed-draft` (owner note of 2026-10-30, D39-owner-note-1; D39-A06-delta §6; primary in C11 — see conflict K1 for how this meets later consent rules)

**A3. One Auto switch per harness.** The engine has three separate Auto switches: Narrator, GM and Chat. The Chat switch exists in the engine, but the V1 frontend offers no Auto mode for chat (chat stays manual). `agreed-draft` (owner note of 2026-10-30, D39-owner-note-4; primary in C11)

**A4. The GM is global.** There is one GM across all worlds, but it knows which world it is currently in and which world that one was rewound from (a rewind copies the world into a new one). Where worlds are related this way, the GMs know it too. `ruled` (W309; rulings §13 l.1036)

**A5. Spoiler guard.** The GM may read everything; architecturally it can reach almost all data. Every tool that reads beyond the player's horizon (for example a character's memory) returns a reminder inside its result: if the player does not know this, do not spoil it. The same reminder is part of the plugin design rules and of the prompts. `ruled` (W160, W164; rulings §10.1 l.453)

**A6. Steering the story towards what the player wants goes through the GM or MCP.** A player who wants, say, more mystery tells the GM (or an external MCP agent). It writes guidance that lets the Narrator adjust the story's direction; ideally this is set up at world creation. The MCP instructions and the GM's prompt must name the spoiler risk and ask agents to work without spoiling as far as possible. Deeper research on narrative and player intent is V2. `ruled` (W100; W36 surviving part; TO-07; rulings §10.1 l.454)

**A7. Importing a character from an old world.** The GM or an MCP agent reconciles an imported character with the new world. For a deliberate "crossing over" (the character keeps its memories of the old world) it changes nothing. If the player says nothing, the default is a soft, prompt-level question (asked, never forced) and keeping the new world consistent. `ruled` (W30, W22 surviving part; rulings §10.1 l.456)

**A8. The Gamebook-writing GM (later idea).** A GM run at compaction time may write a player-facing Gamebook (the readable world wiki). That compaction-time GM has reading tools only, unlike the normal GM and MCP agents. `ruled` (W210; rulings §10.1 l.458; the Gamebook itself is in C11)

**A9. Every harness says who it is.** Each harness reports its own identity; the GM can explain each engine module to the player, and plugins add their own descriptions for it. `ruled` (RES-34; primary elsewhere, listed here as a reference)

### B. World creation, cold start and the tutorial

**B1. `create_world` is a required tool.** World creation must call the formal tool `create_world`, and the engine makes the other creation tools depend on it (an engine-enforced prerequisite). Until it has been called, the frontend stays on the creation screen. `ruled` (W55; rulings §9 l.437, §10.2 l.463)

**B2. Who writes the starting data.** The agent that creates a world (called "GM" in the rulings, but not the real GM harness) or the player's own MCP agents write each character's presence data at world creation: where it works and where it plausibly appears, which the Scheduler later uses to place it. Creating a whole map at once is to be tested (C07). `ruled` (W24 and W91 surviving parts; W31, W93; rulings §10.2; primary in C05 and C07)

**B3. Three ways a new character comes into being.** (1) The chat panel's "new character or group" entry, where the player brings their own; (2) the GM or an MCP agent (also the player's own); (3) a chance encounter on the map, shown as a portrait with a question mark, which creates nothing until the player clicks it. The Narrator can also create NPCs (minor characters it plays itself). `ruled` (W32, W27 surviving part; primary in C03)

**B4. Cold start creates deliberately conflicting goals.** When a world starts, its characters must be given goals that conflict with each other on purpose. The conflicts may be subtle and may ferment slowly through the Narrator's storytelling. Reason (owner): characters cannot create places; their reasoning goes into pursuing their goals, so the goals must create friction. `agreed-draft` (owner D63)

**B5. The tutorial.** For a first-time player, the first 10 fictional days of the sample world, and of the player's first own world, guide the player through Weltari's features; asking a stranger's name and promoting them to a known character is one of them. `ruled` (round-4 note; rulings §4.2 l.196)

**B6. The tutorial has its own seed.** The cold-start tutorial uses its own seed, `tutorial_seed`, separate from the story's `story_seed` (the starting idea the Narrator builds the story from). `ruled` (W415; rulings §13 l.1197; story seed in C02)

### C. Plugins — decided rules

**C1. Plugins never carry or change facts.** An installed plugin changes only how documents are produced, never what is true in the world. Plugins may declare relationships between tools, such as prerequisites. `ruled` (W15; rulings §10.3 l.469)

**C2. Plugins cannot open rewind units or move the clock.** A plugin's effects belong to the engine's own unit in which they happen (a plugin tool called in scene round 5 belongs to round 5). Fictional time moves only through engine tools. Plugin state is derived from the ledger, or rebuilt when the engine announces a rewind. Plugins never open top-level units, but they may declare child units inside an engine unit, and pinned jobs (background jobs tied to the moment that triggered them). The design must check logic, ledger and rewind consistency. A rewind interrupts everything at its target, and plugins must follow that same rule as a design requirement. The 12 plugin rules of research report R20 are the draft specification, to be studied in detail in the plugin round. `ruled` (W153, W302, W295; rulings §10.3 l.470, §13 l.1017, l.1029)

**C3. Plugins are bound by the same rules as the engine.** What a plugin feeds the Narrator must be true and objective. Reads beyond the player's horizon carry the spoiler reminder (A5). A plugin declares which of its tools must be called and which are optional, and its rewind units. Plugins may use slash commands and add tool descriptions. `ruled` (W160, W171, W73, W144 surviving part, W231, RES-34; rulings §10.3 l.472)

**C4. Plugins may bring their own timed entries.** A plugin can provide its own Scheduler entries: a location, what to generate, and who may update which content or the entry itself. The detailed shape is decided in the plugin round. `ruled in part` (W28; the part naming the removed World Agent as an updater is void, W151; rulings §10.3 l.471)

**C5. Plugin tools always need the player's consent at first use.** Plugin tools are never accepted automatically, not even in Auto mode. Every plugin needs the player's manual consent the first time it is used. In manual mode, the consent window offers an option "always allow from now on". How a rewind handles these consents: whatever suits the engine best (owner has no preference). `agreed-draft` (owner D71 V2)

**C6. Plugin questions wait for a plugin round.** The owner deferred all plugin design questions to a dedicated plugin discussion ("先存起来", keep them for now). The D66 risk list and its five questions are stored for that round. `open` (owner D67; see Open questions)

**C7. Disabled characters and plugins.** V1 cannot bring a disabled character back, but a player-written plugin may. A disabled character's tasks stay, and are judged and skipped when they come due, never deleted. Disabling itself is now defined as an in-story death that the compaction decides only once the death is confirmed (a temporary disappearance that the story will bring back is not a death); a setting decides whether compaction may disable characters at all, **default off**; V1.5 considers asking the player. `agreed-draft` (owner D63; owner D81 P15; primary in C03)

### D. References whose primary lives in another component

These rules shape GM, MCP, plugin or world-creation behaviour; their full text is in the named component.

| Topic | What it says (short) | Primary | Ids |
|---|---|---|---|
| GM and rewinds | The player can ask the GM to find a rewind target and to recover their own edits; the rewind confirmation | C09 | W79, W161, W164, W236 |
| Character import / later characters | Places and characters that first appeared after the rewind target: a player choice when rewinding | C09 | W90, W22 |
| GM passes at compaction | The GM's player-notes pass runs at compaction | C08 | W208 |
| Manual compaction | `/compact` stays, engine-level, shows estimated cost; the GM cannot trigger it | C08 | W216 |
| World Agent removed | Its leftover duties are re-assigned (public documents → Narrator's full compaction; places → characters' location memories) | C08 / C03 | W252 |
| Document versions | One version rule for all documents, no exceptions in V1 | C09 | W313 |
| Story seed, story direction | Story seed; the story's direction; first-entry prompt shipped with the world | C02 | W315, W325, W47, W99 |
| Contacts at cold start | A known character that never leaves never becomes a contact | C03 | W337 |
| Calendar start | Stories start in Year 1; the start moment comes from the story | C06 | W431, W436, W438 |
| Objective notices | Everything fed to the Narrator is true and objective | C01 / C12 | W171 |
| Fixed tool list | The tool list stays fixed per session (hot setting changes at the next call or session boundary) | C12 / C11 | W280, D-A06-25 (2) |
| Required calls | Required calls with a deadline of N rounds | C12 | W417 |
| Auto-reveal | Per-character auto-reveal switch, default on | C03 | W330 |
| Narrator's point of view | The Narrator renders from the player's point of view | C02 | W278 |
| Who adds sites and edits the map | Only the Narrator and GM/MCP add sites (one site tool, search first); GM/MCP may edit the map with consent; the map shows only what it really looks like now; all map data carries ids so GM/MCP/painter can edit later | C07 | D-A05-S05, SP23-Q5, A05-C01-s2, A05-C16, B-14, D67-ids, D67-map-edit-rule, D64-rec-street-id |
| Site structure | Gated compound = one site; sites are events and versions; streets are not sites, V1 has no stations; a later official plugin may add transit | C07 | D-A05-S03, D-A05-S07, D-A05-S08 |
| Map agent | One map role in the model list (the split into agents is decided with the map design, owner D81 B02) | C07 / C11 | A05-C02-s1 |
| Cold-start map | Who marks potential places, start map size, whether cold start writes documents for unexplored places; cold start registers sites only (name + one line); paint on first entry | C07 | A05-C07, C-25, SP23-rec-cold-start, SP23-rec-creation, SP24-rec-first-entry, D61-R4, D61-R15 |
| Mistaken site | Fixed by the player's `/system` instruction and a merge, not by a GM alias | C07 | SP23-Q6 → D-A05-S06 |
| Functional places | Place + bound tools vs functional character; which must exist in every V1 world; plugins adding them | C07 / C04 | A05-C12 |
| Consent rules | Only world-data changes need consent; one Auto switch per harness | C11 | D39-owner-note-1, D39-owner-note-4 |
| Disabled characters' tasks | Judged and skipped, never deleted | C05 / C03 | D63-disabled-tasks |
| Running calls at a rewind | Option C (cancel running calls, reuse finished results whose inputs lie before the target) is the working rule; timing still to be studied | C09 | D65-Q7 |
| World id on every call | Every frontend report and every GM/MCP call carries the world id; writes to a closed world are refused | C09 | D65-RT-09,81 |
| Deferred items | Image consistency, music, first-entry prompt, plugin timed entries, GM fourth wall, directive tool, scheduled message, daily summary agent, player goals; plugin rewind consistency; table of every must-call and optional tool | C01 / C09 / C12 | C.2-deferred, C.2-todos-C09, C.2-todos-C12 |
| Reader agent | Whether the reader agent is V1 or V2 | C12 | C-14 |

## History

| Superseded item | Replaced by | Whole / part | Note |
|---|---|---|---|
| W28 plugin timed entries | W151 | part | Only the World Agent as a possible updater is void (World Agent removed); the rest stands (C4). |
| W36 player goals via GM/MCP | W151 | part | V2 player choices "recorded by the World Agent": the V2 feature stays, who records is unclear. |
| W22 later characters / import | W90, W238, TO-01 | part | Import reconciliation (A7) survives; rewind choice lives in C09. |
| W24 world-creating agent writes presence data | W31 | part | Presence data now lives in each character's own presence profile. |
| W27 chance encounters | W32 | part | Encounters create nothing until the player clicks. |
| W91 map editing at cold start | W93 | part | GM/MCP map edits need consent. |
| W144 plugins bound by rules / landing point | W295 | part | The rewind-landing part is replaced; the "plugins bound by the same rules" part stands (C3). |
| W161 GM rewind search | W179 | part | Rewind-point part moved to C09. |
| SP23-Q6 GM marks an alias for a mistaken site | D-A05-S06 | whole | The player fixes it through `/system`; the place is merged. |
| P15 recommendation "only the player disables" (D78 round) | owner D81 P15 | whole | Disabling = confirmed in-story death decided by compaction; setting default off. |

## Open questions

Each entry: what is asked, any recommendation on record (whose), and the checklist points from `architecture/research-considerations.md` that the answer must cover.

1. **GM fourth-wall storylines** (e.g. the GM framing the cost of a rewind in-story) are to be designed later. No recommendation. Points: immersion, horizon. (round-4 note, rulings §10.1 l.457)
2. **All plugin questions parked** until the plugin round (owner D67). Points: plugins, rewind, security. (D67-plugins-parked)
3. **What the GM's player notes do at a rewind.** No recommendation on record. Points: rewind, compaction. (C-19, rulings App. C.1)
4. **Do tasks created by the GM or an MCP agent need the player's consent?** Waits for the list of the GM's scope (A2). Note: since D69–D71, tasks registered by the Narrator in a scene need consent (Auto counts as consent), and characters register in chat through consent windows. My recommendation: GM/MCP tasks use the same consent window as Narrator-registered tasks; the GM's Auto switch would accept it on read. Points: consent and Auto, horizon. (D39-Q4-GM-task-consent)
5. **Other-world settings and the map.** Owner comment: for a non-modern or fantasy world, first reason how the world view changes the rules for laying out a settlement's built fabric (street and block patterns), write those rules down as project files, then draw — after the first map calibration. The map synthesis question 6.2 is formally unanswered. Points: complexity, LLM weaknesses. (D5x-record-6.2-other-worlds; D50–D60 record §1)
6. **What a revived character missed.** Recommendation on record (D65 review, also D66-Q4): occurrences that came due and were skipped while disabled stay skipped; the player's DMs sent while it was disabled are delivered at revival with their own time stamps; tasks still ahead run normally. Points: rewind, time, plugins. (D65-Q4)
7. **Plugins per process or per world?** Recommendation on record (D66 review): install once per process in `data/plugins/`, enable per world as a ledger event, so a world's ledger shows which plugins it relied on. Deferred by owner (D67). Points: plugins, context (prompt cache), rewind. (D66-Q1)
8. **A world whose plugin is missing.** Recommendation (D66 review): the world still opens; the plugin's ledger rows stay unread; places it created stay as ordinary sites (the engine minted them); its pending jobs and Scheduler items are judged and skipped; the configuration page shows "this world used X, now missing". Deferred (D67). Points: durability, plugins. (D66-Q2)
9. **How far may plugins "modify engine tools"?** The owner said official plugins (transit, stations) may need to modify engine tools (D48 item 5, D61 R10). Recommendation (D66 review): never edit an engine tool; plugins add their own tools and use named extension points (register kinds, add refusals but never remove one, add a description paragraph in a fixed slot, be the single provider of one computation the player selects). Deferred (D67). Points: plugins, tool availability. (D66-Q3)
10. **Disabled character as a reversible state from V1?** Recommendation (D66 review): yes — a latest-wins active/disabled status in the ledger; V1 only offers "disable"; no code assumes "disabled = forever" (no memory deletion, no id or name reuse); tasks skipped while disabled stay skipped after revival. Owner D81 P15 has since defined disabling as a confirmed in-story death decided by compaction (default off). Deferred (D67). Points: rewind, plugins, data ids. (D66-Q4)
11. **May an older engine run against a log written by a newer one?** Recommendation (D66 review): no in V1; record the highest protocol version that ever wrote to the database and refuse to start with a clear message. Deferred (D67). Points: durability. (D66-Q5)
12. **Is the GM's Auto switch offered in the V1 frontend?** A3 says three switches exist and only chat Auto is hidden in V1; nothing says whether the GM's Auto is shown. No recommendation on record. My recommendation: hidden in V1 too, because GM changes are world-data changes and V1 has no GM scope list yet. Points: consent and Auto, what the player sees. (new, from A2/A3)
13. **Who besides compaction may disable or revive a character?** Owner D81 P15 lets compaction disable (setting default off); the GM is "all-powerful with consent" (A1), and plugins may revive (owner D63). Not stated: may the player, through the GM, disable or revive a character? No recommendation on record. Points: horizon, rewind, immersion. (new, from D81 P15 + W218)
14. **Where is "always allow from now on" for a plugin stored, and is it rewound?** Owner D71: "whatever suits the engine". My recommendation: store it as an install-level consent (like a setting), not rewound, listed per plugin on the settings page. Points: rewind, settings, security. (new, from C5)
15. **Legacy items from the older decision files that touch this component.** The owner said to treat the 18 legacy items "as recommended" (D81 opening line), but the recommendations themselves (keep / research / later version / void per item) are not on record. Items: REG-A-04 (tool registry per role, a "list/search tools" tool, MCP as the route for players' agents and community packages), REG-T-08 (a future MCP skill tells agents that earlier revisions are recoverable from the ledger), REG-M-14 (a player profile filled at world creation, editable later with a conflict warning; characters read only the appearance), REG-T-05 (world list with ids and current time; a "rewound" flag only the GM and player see; the GM can request a rewind that the player confirms; primary C09), REG-A-07 (imported backlog: V1.5 use of the GM's player notes, V2 multiplayer, …). Ask: write down the accepted outcome of each. (`components/_index/unclassified.md` part 1)

## Research items

Every item below is a recommendation from a report, not a decision. Most come from the D66 plugin-conflict report ("PC" = plugin conflict risk, "R" = proposed rule).

- Official plugins (transit, stations) may need to modify engine-provided tools. (D61-R10; owner D48 item 5)
- List potential conflicts between today's code and future plugins, "best if there are none" (owner D63) → done as the D66 report. (D63-plugin-conflicts)
- A plugin revival: what the revived character missed → open question 6. (D65-RT-76)
- Plugin timed items are Scheduler items derived from the ledger, keyed per world, in the engine's due-order rule; to be stated in the plugin specification. (D65-RT-79)
- High: a plugin event type or extra key makes the closed event schema throw and the whole world unreadable; reserve `plugin.<name>.<kind>` with a generic plugin event schema that engine rebuilds ignore. (D66-PC-01)
- High: a self-update starts without the user's plugins (plugin folder inside the version folder or the Docker image); official plugins per version, user plugins in `data/plugins/`, name-collision rules. (D66-PC-05)
- High: a plugin's content hash covers every file, the manifest included, and skips OS junk files (`.DS_Store`), so the map plugin is not refused for them; symlinks are refused; a versioned hash rule. (D66-PC-07)
- High: plugin tools and text change every cached prompt prefix and depend on load order; engine tools first, plugin tools sorted after them in a fixed slot, tool-list hash at session start and compaction, byte-stability test extended to tool arrays. (D66-PC-09)
- High: plugins "modifying engine tools" collide with every engine change and can relax refusals; "extend, never patch". (D66-PC-11)
- High: plugin events cannot be cut by a rewind before cause pointers exist on every event; pointers first, plugin state as a ledger rebuild. (D66-PC-16)
- High: a failing plugin is disabled, never the engine: plugin `register()` is awaited with a timeout, every plugin call is wrapped, a plugin that errors is disabled; manifest `requires`/`conflicts`. (D66-PC-23)
- Medium/low: strict wire schemas vs additive change; `PLUGIN_API_VERSION` plus a manifest range; `manifest_version` and "manifest too new"; the update check lists plugins a new version would refuse. (D66-PC-02, 03, 04, 06)
- Medium: plugin backends may import only the plugin SDK, `node:*` and their own files; a plugin update means a restart. (D66-PC-08)
- Medium/low: plugin tool names `<plugin>__<tool>`, plugin slash commands `/<plugin>:<cmd>`, duplicates refused with `name_conflict` (provider name limits unverified). (D66-PC-10, 26)
- Medium: one engine-owned availability query used by engine and plugin paths; disabling modelled as a reversible latest-wins status, with no code assuming permanence. (D66-PC-12, 13)
- Medium/low: plugin job types, groups and Scheduler kinds namespaced `plugin:<name>:…`; a missing plugin's jobs parked as `plugin_absent`; items with a missing owner judged and skipped. (D66-PC-14, 15)
- Medium: the plugin API never exposes the event sink, event log, database, clock or raw model client; no SQL for plugins in V1. (D66-PC-17, 18)
- Low: plugin settings as namespaced setting events declared in the manifest; not rewound. (D66-PC-19)
- Medium: explicit frontend slots with one provider per slot; namespaced element and style-token names; the host re-broadcasts validated events so plugins open no event stream of their own (browsers allow only six connections per site over HTTP/1.1). (D66-PC-20, 21)
- Medium: the engine mints all place ids; plugin map features and layers are namespaced. (D66-PC-22)
- Low: plugin lifecycle events written only on change; decide where process-level facts live. (D66-PC-24)
- Medium: verifier and invariant rules key on declared capabilities (actor `plugin:<name>`), not hard-coded lists. (D66-PC-25)
- R-1 Namespace everything a plugin can name; the engine never uses those prefixes; `wl-` names are reserved for official plugins. (D66-R-1)
- R-2 Unknown is skipped, never fatal (plugin rows ignored; a missing plugin's items judged and skipped); unknown engine types stay corruption. (D66-R-2)
- R-3 Plugins ask, the engine writes: a capability-scoped API; every world change is an engine command with the same checks; the engine mints ids. (D66-R-3)
- R-4 Extend, never patch engine tools (registries, add-only refusals, observers, description slots, single providers). (D66-R-4)
- R-5 The prompt surface is deterministic and frozen per session; plugin text in one fixed `<external>` slot; the byte-stability test covers the tool list. (D66-R-5)
- R-6 Versioned contracts (API version, manifest range, manifest version, read-tolerant schemas, the plugin surface listed and diffed). (D66-R-6)
- R-7 Plugin folders are read-only; user plugins in `data/plugins/`; a versioned hash rule that skips OS junk and refuses symlinks. (D66-R-7)
- R-8 Plugin imports limited to the plugin SDK, `node:*` and own files. (D66-R-8)
- R-9 Contain plugin failure: awaited register with a timeout, wrapped calls, the plugin disabled, never process-fatal. (D66-R-9)
- R-10 Rewind-ready before plugins write: cause pointers on every event, plugin state as a ledger rebuild, plugin containment in the rewind invariants. (D66-R-10)
- R-11 Checks key on declarations, not lists. (D66-R-11)
- Owner research item: one uniform rule for **when a tool is offered** (many tools depend on conditions; the engine must be built around tool calls). Plugin tools are one case. Primary C12. (owner D85)

## Conflicts found while writing

- **K1 — "Only world-data changes need consent" vs later consent rules for tasks.** Ids: D39-owner-note-1 (2026-10-30), D-A06-16 (1) ("tasks, RECAP and memory notes are story and character records, not world data"), D69 (the Narrator's task tool "also needs the player's consent"), D71 V1 (the Narrator's voiding of a task needs consent). Example: the Narrator registers "Saturday 10:00 at the harbour with Mia" in a scene; under the note read literally no consent is needed (a task is not world data); under D69 a consent window appears. *My recommendation:* the later owner sources win for tasks; read note 1 as "world-data changes always need consent; other records need it only where a rule says so", and let C05 own the task consent rule. Confirm with the owner when the GM's scope list is written.
- **K2 — The Chat Auto switch has no remaining purpose.** Ids: D39-owner-note-4 (three Auto switches, chat Auto not offered in V1), D-A06-16 (1) (the Chat approval switch "is kept for future plugin chat tools that change world data"), D71 V2 (plugin tools are never auto-accepted in Auto; per-plugin "always allow" instead). Example: a future plugin adds a chat tool `send_gift`; D-A06-16 says the Chat Auto switch would approve it, D71 says Auto never approves plugin tools. *My recommendation:* keep the engine switch (cheap, owner note 4), but state that no Auto switch ever covers plugin tools; the plugin path is the per-plugin "always allow". Ask the owner whether the Chat switch should then be dropped.
- **K3 — Disabling: "only the player" vs "compaction decides".** Ids: D78 recommendation P15 (only the player disables), D66-PC-12/13 and D66-Q4 (reversible status), D63 (plugins may revive), owner D81 P15 (compaction disables on a confirmed death, setting default off). Example: Mara dies in a scene; with the setting on, the next compaction disables her; a revival plugin later brings her back. Nothing clashes with the reversible-status recommendation, but "a confirmed death" plus "a plugin may revive" means a revival contradicts an in-story fact unless the plugin also narrates it. *My recommendation:* keep the reversible status (D66-Q4) and require that a revival plugin's change goes through an engine command that the Narrator is told about as an objective notice (C3, W171). Owner to confirm in the plugin round.
- **K4 — `create_world` prerequisites vs the coming rule for conditional tools.** Ids: W55 (create_world enforces the other creation tools), W42 (first call after `/whisper` must be `whisper`), owner D85 (find one uniform rule for conditional tool availability). Not a contradiction yet, but W55 is an instance of the rule D85 wants to unify: either the other creation tools are absent until `create_world` is called, or present and refused with a reason. *My recommendation:* record W55 as one of the cases the D85 research must cover; do not implement a separate mechanism for it.
