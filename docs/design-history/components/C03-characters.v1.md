# C03 — Characters (version 1)

Written 2026-11-03 (phase 2 of the component reorganisation, D86), from the index `components/_index/classification.md` (C03 table and its secondary list), `conflicts-found.md`, `unclassified.md`, the sources each row names, and the owner answers D81–D85. Paths are relative to `docs/design-history/`. This is the baseline; later owner changes go into `C03-characters.draft.md` first.

## Purpose

Characters are the people of the world who think for themselves: each has its own model calls, a memory file, a presence profile and its own goals. This component defines how a character remembers (memory notes, reflection, EVENTs), what it can look up, where it plausibly appears, how the player gets to know it (names, "known", contacts), how unnamed NPCs relate to full characters, and what disabling a character means.

**Related components:** [C01 principles](C01-principles.v1.md) · [C02 Narrator](C02-narrator.v1.md) (bringing characters in, leave requests, NPCs voiced by the Narrator, name registration tools) · [C04 chat](C04-chat.v1.md) (DMs, groups, RECAP, contacts in the frontend) · [C05 tasks and Scheduler](C05-tasks-scheduler.v1.md) (presence refresh, tasks of a character) · [C07 map and places](C07-map-places.v1.md) (places characters may name) · [C08 compaction](C08-compaction.v1.md) (background compaction, NPC lines, disabling at compaction) · [C09 rewind and interruption](C09-rewind-interruption.v1.md) (reflection jobs at a rewind, the interruption-context invariant) · [C10 GM, MCP, plugins, world creation](C10-gm-mcp-plugins-world.v1.md) · [C11 settings and frontend](C11-settings-models-frontend.v1.md) · [C12 tool design rules](C12-tool-design-rules.v1.md).

## Terms used in this document

- **Character.** A full character: its own model calls, memory file, presence profile and goals. Opposite: an **NPC**, an unnamed person who only serves a scene and whom the Narrator voices itself (C02); the word "NPC" is used in code and documents, never shown to the player.
- **Functional character.** A character who works at a functional place (for example the clerk of an estate agency) and handles the player's business there. Its institution (the agency) is a separate thing that can send mail (C04).
- **Memory file.** A character's main long-term memory document. **Memory note.** A short note a character adds in chat to keep something until its next reflection.
- **Reflection.** The background job in which a character, after an event (leaving a scene, a compaction), reads what it witnessed and rewrites its memory and presence profile.
- **EVENT.** The stretch of play one reflection covers for one character (its "reflection segment"). The Narrator's own summary is the "scene summary", not an EVENT.
- **Horizon (视界).** What a given character could see or know; a character never receives anything outside it.
- **Presence profile.** A character's own record of where it lives, works and usually goes; the engine's **presence refresh** (part of the Scheduler, older name CRON) places characters from it.
- **Known / unknown.** The engine-level relation between a character and the player: whether the player has learned its real name in a scene.
- **Started / Ready.** The start and the take-effect moment of the Narrator's background compaction (C08).
- **Consent window.** A frontend window that asks the player to agree to something.

## Current decisions

### Memory

**C03-01 — Memory is add-only; reflection consolidates.** `ruled`
A character cannot delete a memory, only add (a corrected memory is added as a new copy). A successful reflection turns every memory note not yet reflected, plus what the character witnessed, into the memory file. [W108 (surviving part), OPEN-19]

**C03-02 — Memory notes exist only in chat; there is no chat reflection.** `ruled`
In chat (DMs and groups) the add-memory-note tool is the only way for a character to keep something before its next reflection. Characters in a scene get no such tool: their reflection writes what matters. Chat itself never triggers a reflection, and there is no chat idle timer. [W117, W108, OPEN-19, W256]

**C03-03 — Characters who only chat are an accepted V1 trade-off.** `ruled`
RECAP (the per-conversation chat summary) and the history query carry them; their memory file changes only when they reflect after a scene. [W121]

**C03-04 — A new memory file restarts the character's chat.** `ruled`
After a scene reflection gives a character a new memory file, its next chat restarts from the last 20 messages plus each conversation's newest RECAP plus the new memory file. [W201, W117]

**C03-05 — No freezing; goals are never locked; the personality lock is a setting, default off.** `ruled`
An edit to a character never freezes it: the edit becomes the new baseline and later experiences can change it. Goals are never locked; they update dynamically (high priority for development). The personality lock exists only as a setting, default **off**; when it is on, reflection cannot change the personality, while the player and the GM or MCP agents still can. Development must test that the default is off. Settings are not rewound. [W62, W199, W265, REQ-09]

**C03-06 — No diary in V1.** `ruled`
Promises go only into the task system. A promise without a time is not necessarily real; if a character finds it important (the reflection gives the real context), it remembers it by itself, so there is no hard constraint. The memory format as a whole is still to be discussed. V2 idea: a reflection tool that schedules a message to the player for a fictional time (at most 96 hours after the call), later seen by the character as its own sent message. [W196, W64 (surviving part)]

### Reflection

**C03-07 — When a character reflects.** `ruled` + `agreed-draft`
Every leave starts a reflection. A character leaves either through its own leave request, which the Narrator lets through by default, or because the Narrator removes it with `set_scene` (C02). The leave, and with it the reflection, takes effect only when that `set_scene` is executed, which happens once the player has read up to it (or approved the move that carries it); a leave that is voided before it is read costs no reflection. From that moment the character also becomes eligible for presence refresh and chat, and the "new contact" hint may appear. A compaction starts the reflections of everyone present (under background compaction they start at Started, C03-13). After a time skip the Narrator decides who leaves, with `set_scene`, and those leaves reflect. One reflection per character per round (C09). [W240 (surviving part), W419 (part), D-A02-01 (6), D-A04-03 (2), W327, W193]

**C03-08 — What a reflection covers: the EVENT.** `ruled`
Each reflection reads from the previous trigger (or from the moment the character became present) up to this trigger; that stretch is one EVENT. Its inputs are pinned by ledger position (`as_of`), not by fictional time, and are everything inside the character's horizon from the moment it became present; `/whisper` content and voided content are never included. A character cannot query the full content of an EVENT (it would overflow its context): the reflection writes the important content and later queries return only those memories. After a compaction the newest EVENT summary is put back into the character's context as a short summary of the preceding plot. [W156, W411, W351]

**C03-09 — How a reflection writes.** `ruled`
Some tool calls in a reflection are must-call, the rest optional: only the presence tool is must-call (it may answer "no change"); writing to the EVENT memory is optional. Steps: (1) re-read the main memory file (capped at 40K tokens, a setting); (2) the tool prompt invites the character to change what is unreasonable or needs improving, and what this scene changed (thoughts, personality, relationships); the skill text must state what kinds of events change a personality; (3) write the scene's content within the character's horizon: what it did, how far things got, the important events. The reflection writes only the important content; what counts as important is a research item. The reflection's token budget is derived from the selected model like the other budgets (C08); the frontend shows each budget item as a bar. [W157, W158, W35, W86, W150]

**C03-10 — Reflection direction: the character states its view first.** `ruled` (wording to research)
Before writing personality changes, the character calls a tool that only states its own view of what happened: its feelings, whether the event affected it much, and how. The tool has no effect: it is logged, never used for rewind or anything else, and void if the reflection is void. Its result then prompts the character to write the personality changes from this view and from its personality before these experiences; the character reads its memory first, then writes. Relationships are read and rewritten too. Later a dedicated page lets the owner polish every prompt sent to characters and compare orders and wordings (A/B tests). [W204]

**C03-11 — "Reflected" messages.** `ruled`
Chat messages covered by a RECAP that entered a reflection count as reflected; the engine records which messages each RECAP covers, so coverage can be confirmed. A message still queued for a character counts as not processed by any reflection; it becomes "reflected" only when it actually entered one. At a rewind this follows the general cut (C09). [W142, W129; see Conflicts, item 5]

**C03-12 — Reflection first: what waits for a running reflection.** `agreed-draft`
A character's reflection has top priority for everything that needs the character's memory file: such work waits until the reflection ends, so nothing uses a reflection's result before it is written. The Narrator may call or bring in a character whose reflection is still running; the `set_scene` that brings it in simply waits, and the Narrator gets no "queued" notice. When the reflection ends, the engine sends the character its context, the relevant content and the narration, and returns the Narrator's result. A character that left and comes back re-enters with its new reflection, even if nothing changed. Work that only changes a position does **not** wait: a scheduled item such as registering the character at a meeting place, or a presence refresh, fires on time. Example: Mia leaves your scene at 17:58 and reflects until 18:02; her 18:00 meeting registers her at the harbour at 18:00. [D-A02-02, D62 Q7, D61 test "bring-in of a reflecting character waits", W156, W360, A05-C09 sub 3 (softened)]

**C03-13 — Reflections during a background compaction.** `agreed-draft` (primary C08)
A compaction's reflections start at Started. Until Ready, every character keeps using its old context and memory; the reflection results and the Narrator's summary take effect together at Ready, after which everyone continues from the reflected context plus the turns played since Started. If a character leaves between Started and Ready, its leave reflection queues behind its compaction reflection; the two are not merged, and the latest reflection's result is used, because it is the newest and has seen all the context. Reflections over a ledger prefix are shared by every world that contains that prefix (C09). [owner D75 P3, D76 Q3, Q6, D83 items 2–3]

### What a character can know and look up

**C03-14 — EVENT memory access and the reach of queries.** `ruled` + `agreed-draft`
A character knows what happened in its last five EVENTs (put into its context); for those five it can query details (whether the tool returns keywords, semantic matches or an LLM search is to be designed). For older EVENTs it sees only the index (brief summaries) and cannot query details. Results beyond the limit are ranked by keyword hits, newer first on ties. A character can always query its chat records in the original text, within its horizon. A setting "characters may query details of older scenes", default **off**, extends the EVENT query to every EVENT of the character's own (only scenes it was present in), with the same cap and ranking; the tool and its description stay the same, only the reach changes, so the setting can change during play. [W361 (surviving part), D-A06-18, SET-query-older]

**C03-15 — Characters know places from their own horizon.** `ruled`
Reflection writes a memory for every location the character passed through, from what it experienced there: one location memory per place, rewritten as a whole on each visit (the newest counts; older versions are kept for rewind). The engine generates a one-line index of visited locations in the main memory file from these location memories, using a real in-world place name or an id that is not out of character. A tool lets the character read what it remembers of a location; queries about other locations return only the public map content ("what everyone knows"). [W151, W200]

**C03-16 — Characters may mention any known place; the engine does not check their knowledge.** `agreed-draft`
In talk, a character may name any place it knows; V1 leaves it to the model which places the character knows and does not detect a wrongly named place. Characters never create places (the Narrator does). Places for tasks are a separate, stricter rule (tasks only at sites; C05, C07). [D63 Q6 (surviving part), D67 A, D63-no-character-places]

**C03-17 — In DMs a character can see where it is and compute travel time.** `agreed-draft`
In DMs a character can first look at where it currently is and use a travel-time tool to work out how long it needs to reach a place, before it proposes or accepts a meeting. The final meeting call still checks the real travel time and refuses with that time when the "now" limit is exceeded (C05). [owner D82 item 3, D84 item 1]

**C03-18 — Nothing out of character in a character's context.** `agreed-draft`
A character must never feel even a little fake. Help the engine gives behind the scenes is not announced in the character's context. Example: presence refresh places a character with an upcoming task only where it can still arrive in time, but no line such as "the engine gets you there on time" is added to its task list. [owner D83 (answer to R4); research-considerations point 9]

### Presence profile

**C03-19 — Where a character appears lives in its own presence profile.** `ruled`
Where a character lives, works and plausibly appears lives in its own presence profile, not in the sublocation documents. Home is part of the profile. The format is a split into fixed anchors and usual haunts, used as a data format only (without the original proposal's checks); the profile is replaced whole on each write. Every character writes a presence profile, since every character can be placed by presence refresh. At world creation, the world-creating agent (named GM, but not the real GM harness) or the player's MCP agents write the initial presence data. [W24 (surviving part), W197, W162]

**C03-20 — The character updates its own presence profile in every reflection.** `ruled` + `agreed-draft`
Every reflection calls the presence tool (must-call; "no change" is a valid answer), because a character that leaves a scene may have changed where it plausibly appears, and every position must stay plausible. So at each leave the character updates its usual places, and presence refresh places it from them. [W31, W35, W86, W157, D67 B]

**C03-21 — A character moving towards the player is intended.** `ruled`
Characters moving their haunts towards the player or changing their own job is intended, a strength of the design, not a failure: this is part of the story, and nothing limits it. (Note for a later Weltari 3: this behaviour may be usable there.) [W34]

### Names, "known" and contacts

**C03-22 — Known and unknown characters; ids.** `ruled`
Each character has an engine-level relation to the player: **known** or **unknown**. A character created by the player or by the GM or an MCP agent starts known; one created by the Narrator starts unknown. A person met through a chance encounter on the map (a grey portrait with "?") is a full character of its own; until it introduces itself it appears as 「？？？」. The Narrator always addresses characters by id and real name; the frontend decides from the relation whether to show the name or "???" (custom frontends may change this display). Every character has an id, as short as possible, because names can collide; `character_turn` results return id, name and content. Calling a character that does not exist fails with "create it first"; calling an existing but unknown character works. [W255 (1)–(3), W288, W293, W296, W314]

**C03-23 — The engine registers a name by itself.** `ruled`
Whenever content is accepted in a scene (narration, the `narrate` tool included, or a character's line), the engine checks it for the real name of every character the player does not know yet, every time, as long as the character is unknown. A name counts only when: the character is present in the scene at that moment (otherwise the Narrator gets a one-time hint instead); it is seen in a scene (a name seen in chat, the Gamebook or map documents does not count: "known" means met in a scene and knowing the name); the content was accepted (unaccepted narration never registers); and it is the character's one formal, full real name (other forms of address do not count; watch encoding pitfalls such as Unicode normalisation). Characters with very short names (for example one Chinese character) fall back to a one-time hint to the Narrator. The player's own input never registers a name; tools may refuse with a reason (for example a `user_turn` suggestion containing an unknown character's real name). "Known" is irreversible within a world; a rewind to before the registration makes the character unknown again. There is no separate alias field ("known_as") in V1. The first story after the cold start must teach the player this. [W310, W312 (2)–(4), W316, W317, W318, W320]

**C03-24 — Registering by hand; the auto-reveal switch; introductions.** `ruled`
`character_register` is the Narrator's manual tool for what the engine cannot see (nicknames, titles, names given indirectly); it may also register important characters itself. Each character has an auto-reveal switch, default on; the Narrator or the GM turns it off for hidden-identity characters and registers by hand at the reveal. The Narrator's prompt says that for an important character it either introduces the real full name right away or registers it directly; a descriptor for an unknown character is not a registration. [W267, W310, W330, W331]

**C03-25 — What "known" unlocks; new contacts.** `ruled`
Only known characters can be messaged privately and invited to a group (an invitation starts a group series, C04). "New contact" appears when a known character leaves the scene for the first time (from the moment the player has read that leave); a compaction does not count as leaving. A known character that never leaves never becomes a contact, though it still has its own memory and reflections. Exception: the first one or two scenes after the cold start must teach the player what a contact is, so there the Narrator is required to make the character leave (these scenes use their own tutorial seed). [W255 (4)–(5), W331, W337, W419]

**C03-26 — Functional characters become contacts when they appear.** `agreed-draft`
A functional character is added to the player's contacts automatically once it has appeared in a scene with the player at its place; appearing counts. The frontend shows a "new contact" notice. The player may DM it to do business; it never contacts the player first and sends no mail (its institution does). Its reflection design is still open. [owner D81 P06, D73, D69 G2; see Conflicts, item 1]

### NPCs and promotion

**C03-27 — NPC short memory.** `ruled` + `agreed-draft`
An NPC has no memory file and no personality file; the full memory structure belongs to characters only. An NPC does get a short memory, written by the Narrator's normal compaction (owner: keep it, written as compaction normally does). Position numbers for NPCs ("bank counter 1") are replaced by descriptions; compaction may keep a one-line current state per NPC, without a name, in the place documents. Meeting the same NPC again within one compaction stretch without a memory is accepted for V1. [W254, W73, W198 (surviving part), W287, owner D81 P12; see Open questions, item 8]

**C03-28 — Promotion: an NPC becomes a character when the player asks its name.** `ruled`
When the player asks an NPC's name, the Narrator promotes it by calling the character-creation tool and filling in what the context gives; the creation tool also registers the character as known (the player asked its name), so no separate `character_register` call is needed. Promotion triggers no special job: the first reflection after promotion runs at the normal time, is told to write the character's content (personality, memory) for the first time, and runs on the character's own model; the NPC's short memory is an input to it. [W26, W21 (promotion part), W277 (3), W287]

### Disabling

**C03-29 — Disabling a character means it has died in the story.** `agreed-draft`
"Disabled" is how the engine handles a character that has died in the story. In V1 only the Narrator's compaction disables a character, and only when the death is confirmed, not when the character has merely disappeared for the plot and should return later (the Narrator keeps narrative threads, so this judgment is left to it). Whether compaction may disable characters is a setting, default **off**. Because a compaction runs in the background, the Narrator re-checks a pending disable at Ready against the content played between Started and Ready: it gets a pending item in its first call after Ready, and the confirming tool is offered **only when a disable is pending**; confirming disables, cancelling or giving no answer keeps the character. V1.5: ask the player's consent. A disabled character's tasks are not deleted: each one still fires, is judged and skipped. V1 cannot bring a disabled character back (plugins might). [owner D81 P15, D84 item 2, D85; D63 (disabled tasks)]

## History

| Superseded item | Replaced by | Whole / part | Note |
|---|---|---|---|
| W24 (World Agent or the character updates the presence profile, undecided) | W31 | part | The character updates it itself. |
| W25 (NPC memory: probably none) | W73, W198 | whole | A short NPC memory written at compaction. |
| W44 (a pending chat reflection merges into the scene reflection) | W256 | part | No chat reflection exists. |
| W64 (whether to have diaries) | W196 | part | No diary; "memory format to discuss" survives. |
| W108 (memory-note tool also in scenes) | W117 | part | Memory notes only in chat. |
| W198 (NPC position numbers) | W287 | part | Descriptions instead of numbers. |
| W240 (every leave starts a reflection at once) | W419, then D-A04-03 | part | Starts when the exit `set_scene` is executed after reading. |
| W255 (6) per-call registration hint; (1) who calls the tool; (4) group invitation triggers the decider | W310, W267, D-A06-12 (7) | part | Engine registers by itself; the tool is the Narrator's; an invitation starts a group series. |
| W312 (1) (name counts if present or met before) | W316 | part | Only while present. |
| W361 (no query of older EVENTs, fixed) | D-A06-18 (3) | part | A setting extends the query reach. |
| W419 (unavailable at generation; reflection on reading) | D-A04-03 | part | Leaves are never provisional; effects when the `set_scene` executes. |
| D63 Q6 (characters may name any known place, tasks included) | D67 (tasks only at sites; encourage sites) | part | Talk may still name any known place. |
| D-A02-02 (everything waits for a reflection) | D62 Q7 | part | Only memory-file work waits; position items fire on time. |
| D61 Q7 (do position-only items wait?) | D62 Q7 | whole | They do not. |
| A05-C09 sub 3 (the Scheduler may not place a reflecting character) | D62 Q7 | part | Position items do not wait. |
| B-07 (NPC short memory vs memory file) | W254 | whole | Both exist; memory file only after promotion. |
| B-10 (rulings that assume a chat reflection) | W256 | whole | No chat reflection, no idle timer. |
| B-15 (what "EVENT" names) | W351 | whole | Only a character's reflection segment. |
| B-16 (freezing vs personality lock) | W265 | whole | No freezing; lock is a setting. |
| B-27 (chance-encounter person: NPC or character) | W255 | whole | A full character. |
| C-18 (A01-C23 / C24 on a separate page) | W361 | part (C23) | C24 still open. |
| C-31 (idle timer vs auto-pause) | W256 | whole | No idle timer. |
| W16 (reflection validity by fictional time; primary C01) | W411 | part | Pinned by ledger position. |

## Open questions

| # | Item | What is asked | Recommendation on record | Checklist points |
|---|---|---|---|---|
| 1 | Speech and action split (W439, under consideration) | Split a character's reply into speech and action, either may be blank; the engine tells the Narrator truthfully that the character chose silence or to do nothing. | None (owner's idea, not ruled). | 3, 9, 16 |
| 2 | "Tool calls in chats as in scenes" (C-02, W63) | Is it the same as the older M-18 item? Scene characters answering through simple tools ("discuss later"). | None. | 12 |
| 3 | The location index line (C-17, W200) | Details of the engine-generated one-line index of visited locations (in-world name or a non-OOC id). | None. | 4, 9 |
| 4 | A01-C24 (C-18 remainder) | The reflection-direction page item C24, moved to a separate reflection page. | None. | 3 |
| 5 | Functional characters' reflection (D69 G2) | How functional characters reflect; to be designed with compaction and reflection. | Owner: later. | 1, 3, 10 |
| 6 | Reflection and a bound meeting (D65-Q6) | Can a reflection move a character away from a meeting it is bound to? | D65 review: no; a reflection writes a new position only while the character is not bound; stamped at commit, never back-dated. | 7, 8 |
| 7 | What disabling does elsewhere (P15 remainder; D65-Q3, D66-Q4 in C05/C10) | Beyond tasks being skipped: what happens to the character's DMs (one tick), contacts, group memberships, presence refresh and open consent windows; is the state reversible in data? | The P15 recommendation listed effects, but that list is not on record; D65 review (Q3): player notices still fire, character-side items skipped, task closes as expired; D66 review: model disabling as a reversible status fold. | 1, 2, 7, 16 |
| 8 | Where the NPC short memory lives (P12 follow-up) | Is the NPC short memory the same record as the per-NPC one-line current state in the place documents, and who reads it now that the Narrator voices NPCs? | Mine: treat them as one record in the place documents, read by the Narrator. | 4, 10, 18 |
| 9 | Functional characters and "known" (P06 follow-up) | Does a functional character also need to be "known" by name before a DM, or does appearing suffice? | Owner D81: appearing adds it to contacts; mine: appearing suffices, the name rule does not apply to functional characters. | 1, 16 |
| 10 | Known but never left (W26 vs W337) | A promoted, known character that never leaves never becomes a contact; can the player DM it at all? | None. | 16 |
| 11 | A leave reflection queued in the Started–Ready window | When does it take effect (at its own end, or only at the next Ready)? Does a bring-in of that character wait for it? | None; see Conflicts, item 3. | 7, 10 |
| 12 | Legacy items REG-M-12 and REG-M-16 (D81: "follow the recommendations") | REG-M-12: two-stage retrieval of one's own history (compact candidates, then open), results marked read/unread, tool latency rendered in-world ("let me check"). REG-M-16: character-facing context names in-world participants, never "the User" or human/AI labels; whether neutral context reduces favouritism is to be evaluated. The owner accepted the recommendations, but they are not on record. | Unknown; please confirm keep / research / later / void. | 3, 9 |

## Research items

- What counts as important in a reflection; reflection prompt wording and order (the reflection-direction tool). — rulings App. C.2 (C.2-research-C03; W157, W158, OPEN-02, W204)
- A reflection committing a new position while a meeting registration for the same character fires (→ open question 6). — D65 RT-60
- One uniform rule for conditional tool availability (for example the disable re-check tool offered only when a disable is pending); owner to study. — owner D85 (primary C12)
- Backend questions such as "the latest reflection wins" may also be put to another model. — owner D83 item 3

## Conflicts found while writing

1. **Functional characters become contacts on appearing, vs the name and leave rules.** Ids: D81 P06, D73 vs W255 (4), W331, W337. The general rule needs a known name and a first leave before "new contact"; the owner's later rule makes a functional character a contact once it has appeared. Example: you enter the estate agency, the clerk serves you and you never learn her name; under W331 she is no contact, under D81 she is. *Recommendation (mine):* write D81 as an explicit exception for functional characters (this document does) and confirm open question 9.
2. **NPC short memory vs "the Narrator plays NPCs".** Ids: W73 ("placed after the shared prefix", written by a must-call compaction tool), W198, W254 vs W277, W287, D81 P12. W73 was written when NPCs had their own model call; now the Narrator voices them, and W287 adds a per-NPC line in the place documents. Example: the bank clerk met twice in one day: is the memory a block in the Narrator's context or a line in the bank's document? *Recommendation (mine):* one record, the place-document line (open question 8).
3. **A leave in the Started–Ready window vs "reflection first".** Ids: D83 items 2–3, D76 Q3 vs D-A02-02, W360. D76 Q3 says reflection results take effect at Ready; D83 queues a leave reflection behind the compaction reflection; D-A02-02 makes a bring-in wait for a running reflection. Example: Mia leaves at 14:02 during a compaction started at 14:00 (Ready at 14:06), and the Narrator wants her back at 14:04: does the bring-in wait until her leave reflection ends, or until Ready? *Recommendation (mine):* the bring-in waits for her queued reflection to end, and she re-enters with it (the latest reflection wins); ask the owner (open question 11).
4. **Disabling: setting default off, "V1 cannot revive", and a reversible status.** Ids: D81 P15 (setting default off), D63 (no revival in V1), D66 PC-12/13 and D66 Q4 (research: model disabling as a reversible status). Example: with the default setting, a character who dies in the story is never disabled, so its DMs and tasks keep running as if alive. *Recommendation (mine):* keep the default off as ruled, store disabling as a reversible status in the ledger (it costs nothing and helps plugins), and state in the Narrator's skill text what to do with a dead character when the setting is off.
5. **Stale wording: "rewind still selects by fictional time".** Ids: W142 (body text) vs W411. W411 pins reflection inputs by ledger position. *Recommendation (mine):* read W142's clause as superseded by W411 (this document does, C03-11).
6. **Promotion "can receive DMs" vs contacts only after a first leave.** Ids: W26 ("after the first promotion the character counts as a full character and can receive DMs") vs W331, W337. Example: the baker is promoted when you ask her name but never leaves the bakery scene: W26 says you can DM her, W337 says she never becomes a contact. *Recommendation (mine):* ask (open question 10); my reading is that DMs need a contact, so W26's clause is narrowed by W337.

## Cross-references (primary elsewhere)

- **C01 principles:** reflection timing and fictional time (W16).
- **C02 Narrator:** NPCs voiced by the Narrator and the NPC/character diagram (W277, W287, R13-todo-NPC-diagram, C.2-research-C02); the Narrator cannot pull a character into a scene; available vs present (W23, W71, W74, W102, W165, W261); scene characters' tools and hints (W63, W222, W234, W282); leaving (W75, W215, W223, W233, D-A02-01, D61-V-leave-request); name registration tools and notices (W21, W267, W293, W296, W311, W319, W321); what the player sees and the attempt (W439); rendering from the player's view (W278); arrivals (W259).
- **C04 chat:** RECAP and what reflection reads from chat (W60, W109, W118, W119, W120, W122, W123, W124, W126, W134, W137, W148, W186, W206, W110); scene entry from chat (W125, W141, W257, D-A06-21); one chat lane per character (D-A06-22, SP22-R1-R2-R4-R5-R6); no chat idle timer (W256); functional characters, institutions and mail (D70-I2, D71-mailboxes, D73, D69-G2-inbox-sources).
- **C05 tasks and Scheduler:** presence refresh and chance encounters (W32, W162); tasks: who registers (D70-T1, D70-T2, D63-task-tool-onscene, D-A06-27, D61-Q1, D61-R12), cancelling at a leave (D-A06-20), open meetings and notices (D-A06-04, D-A06-05, D-A06-29, D61-T11, D61-V-calendar-notice, W274), "not seen yet" (W285); disabled characters' tasks (D63-disabled-tasks, D65-Q3, D65-RT-75); presence profile versions (D65-RT-59).
- **C06 time:** chat idle timeout (W45); skips and leaves (W56); characters and time (W367).
- **C07 map and places:** places characters may name (A05-C11-s1, D-A05-S13, D67-encourage-sites, D63-no-character-places); where characters are when not in a scene (D-A05-S14); who adds sites (D-A05-S05).
- **C08 compaction:** names (W351); budgets (W150); background compaction and reflections (D75-started-ready, D76-Q3, D76-Q6); summaries carry their range (REQ-05).
- **C09 rewind and interruption:** reflection jobs at a rewind (W149, W159, W163, W191, W193, W194, W195, W202, W6, B-05, C-30, W364, D77-optionC, D65-Q7, D65-RT-10); characters and provisional narration (W304, D-A04-04, D61-T3); notices across a cut (D65-RT-40,41); after a rewind (W360, W400).
- **C10 GM, MCP, plugins, world creation:** cold-start conflicting goals (D63-coldstart-conflicts); plugin revival of disabled characters (D65-Q4, D65-RT-76, D66-PC-gates, D66-Q4).
- **C11 settings and frontend:** the "???" display (W314); query reach setting (SET-query-older).
