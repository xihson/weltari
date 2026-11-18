# C03 — Characters (version 2)

Written 2026-11-06. This is today's design of characters: each character has one continuous context. The base is D89 (its part 4, the owner's answers, wins over its parts 2 and 3) and the owner's reader notes in D90; where an older text differs, these two win, except the points left open. Also folded in: `C03-characters.draft.md`, the SP35 decision comments, the C03 rows of the SP34 cross-check, and the 2026-11-05 entries of `C02-narrator.draft.md` and `C08-compaction.draft.md`. `C03-characters.v1.md` stays unchanged and keeps the table of superseded rulings. Paths are relative to `docs/design-history/`.

Marks: "D89 12" means point 12 of D89 part 2; "D89 A" means item A of D89 part 4; "D90 b35" means the owner's note on block b35 of v1. **[reading]** marks a point that is a reading of what the owner said, not the owner's own decision; the owner may correct it. Status tags: `ruled` = a ruling of the walkthrough; `agreed-draft` = agreed by the owner later.

## Purpose

Characters are the people of the world who think for themselves: each has its own model calls, one continuous context, a memory file, a presence profile and its own goals. This component defines how that context works, how a character remembers (reflection, EVENTs), what it can look up, where it plausibly appears, how the player gets to know it (names, "known", contacts), how NPCs relate to full characters, and what disabling a character means.

## What changed from v1

| Rule | What happened | Source |
|---|---|---|
| Terms | Changed: NPC, functional character, reflection and EVENT narrowed; memory note gone; harness, fixed part, history, EVENT index, lines, switch and x added | D89; D90; SP34 section 3; SP35 b6, b7, b9 |
| C03-01 | Changed: memory notes gone; old memory files are marked, not deleted; unimportant things can be marked not used; each load takes the latest state | D89 7; D90 b18; SP35 b18 |
| C03-02 | Removed: no memory notes, and chat does reflect (now C03-07) | D89 7, 19 |
| C03-03 | Removed: a character who only chats now reflects | D89 19, 20 |
| C03-04 | Removed: there is no chat restart | D89 2 |
| C03-05, 06, 10, 19, 21, 24, 26, 27 | Kept | — |
| C03-07 | Changed: new triggers (warning line, quit); chat reflects; the character's own line is only a safety net | D89 19–23 |
| C03-08 | Changed: reads its own context, chat included; whispers enter; the "EVENT summary put back" sentence moved to C03-38 | D89 24, 28; C03 draft 2026-11-04 |
| C03-09 | Changed: EVENT tool must-call when the context shortens and writes chat too; the reflection writes the EVENT index; failure rule; personality step also in chat | D89 27–29; D90 b33, b35; SP35 b27 |
| C03-11 | Changed: "reflected" no longer depends on RECAP | D89 2, 9 |
| C03-12 | Changed: only bringing a character back waits for its reflection | D89 22 |
| C03-13 | Changed: Ready and switch as redefined; leave reflection takes effect when written; "shared" became "copied" | C08 draft 2026-11-05; SP35 b31; D89 20 |
| C03-14 | Changed: states what is settled, with the EVENT index and the design rule behind it; the rest is for the memory-system design | D89 28; D90 b33, b35 |
| C03-15 | Changed: no engine-generated index line; the character writes in order where what happened | D90 b82 |
| C03-16 | Changed: the prompt forbids naming unknown places; a place query with two forms | D90 b35 |
| C03-17 | Changed: a changed position is reported; a window naming the current position holds it | SP34; SP35 b36 |
| C03-18 | Changed: adds that a character never learns the word "scene" | D89 4 |
| C03-20 | Changed: says what a reflection does not write; closes v1 open question 6 | SP35 b85; C01 draft |
| C03-22 | Changed: Narrator creation needs a consent window; calling needs presence and no disable; a ??? character's portrait is in the ??? state too | SP34; SP35 b43; D90 b43 |
| C03-23 | Changed: names are taught through unknown characters, not passers-by | SP35 b44 |
| C03-25 | Changed: a DM needs a contact; a scene no longer blocks a DM | D89 12; C03 plain note b89 |
| C03-28 | Changed: consent window; rendering is the one exception; one model in V1 | SP34; SP35 b50 |
| C03-29 | Changed: reversible status; the GM may enable; refusal text; when the re-check tool is offered | C02 draft 2026-11-05; SP35 b52 |
| C03-30 to C03-36 | New: one context, labels, delivery, tool list, speaking, delivery log, what the Narrator sees | D89 1–16; D89 D, E |
| C03-37, C03-38 | New: the two pairs of lines; what stays after a reflection | D89 17–26; D89 F, G |
| C03-39 | New: quitting | D89 30–35; D89 A |
| C03-40 | New: delivery after an interruption | D89 B, C; D89 part 3 point 2 |
| Open questions of v1 | 1, 2 closed (speech tool); 3 answered by the owner (C03-15); 4, 5 moved to the memory-system design; 6 void; 10, 11 answered; 7, 8, 9, 12 and conflict 4 stay open below; conflicts 1, 2, 3, 5, 6 settled or carried with them | SP35; D90 b82, b83, b84; C03 plain notes |

## Terms used in this document

- **Character.** A full character: its own model calls, context, memory file, presence profile and goals. Opposite: an **NPC (passer-by)**, a person with no name who exists because a third person was needed; the Narrator voices it, it has no model call and in V1 one grey portrait, and the Narrator does not encourage asking its name. The word "NPC" is used in code and documents, never shown to the player.
- **Functional character.** A character with a name and its own model calls who works at a functional place (for example the clerk of an estate agency) and handles the player's business there. It is the same thing as the owner's "special-scene NPC": there is only one scene, so "special scene" means the scene at a functional place. Its institution (the agency) is a separate thing that can send mail (C04).
- **Harness.** One model-driven role with its own prompt and tools (C10).
- **Context, fixed part, history.** A character's context is everything sent to its model. The **fixed part** starts it: tool list, prompts, memory file, EVENT summaries. **History** is everything after that.
- **Memory file.** A character's main long-term memory document.
- **Reflection.** The character's compaction: it reads its own context, rewrites its memory and presence profile, writes an EVENT, and its context is then shortened.
- **EVENT.** What one reflection writes about the stretch it covers for one character, in a scene or in chat. The Narrator's own summary is the "scene summary", not an EVENT. The **EVENT index** is the brief summary of an EVENT, also written by the reflection.
- **Warning line, forced line.** At the warning line a background reflection starts; at the forced line the character's call waits for it.
- **Started, Ready, switch.** Started: a background compaction begins. Ready: it is formally finished, all its tools called and all its reflections written; results take effect. Switch: the moment the context actually changes (C08).
- **x.** The number of recent messages sent again after a reflection or compaction.
- **Horizon (视界).** What a given character could see or know; a character never receives anything outside it.
- **Presence profile.** A character's own record of where it lives, works and usually goes; the engine's **presence refresh** (part of the Scheduler) places characters from it.
- **Known / unknown.** The engine-level relation between a character and the player: whether the player has learned its real name in a scene.
- **Consent window.** A frontend window that asks the player to agree to something.

## Current decisions

### One context

**C03-30 — One harness, one context.** `agreed-draft`
Each character has one harness and one continuous context. DMs, groups, the scene and everything else it receives go into that context. The Narrator's harness and the character harness are the two things the engine is designed around. There is no RECAP, no chat restart, no scene-entry package and no rolling chat summary; entering a scene is a message like any other. The Scheduler can also call the harness, so that the character writes (check-ins). [D89 1, 2, 16]

**C03-31 — Every item states its source.** `agreed-draft`
Everything a character receives is labelled with who, where and by what, for example 「xx在yy/用zz给你发送了：…」. This covers DMs, groups and third-party plugins. Scene content has its own prefix. Labels are never out of character. A DM carries an in-world hint such as 「通讯设备发送来的私聊，用 xx 工具回复」. Scene content needs no special hint, or only the prefix, and says: use xx tool for what you say, use attempt for what you do. Each call serves one conversation, with no folding, and ends with a short in-world line saying where you are and who hears you; this line and the labels are one mechanism. [D89 3, 5; D89 E; SP37 repair 4]

**C03-32 — What a call delivers.** `agreed-draft`
A character runs one call at a time (the lane rule, C04). A DM or group message to a character in a scene is delivered at once, like a notice, queued after its current call. Each such message gets its own call, in which the character answers in that conversation, or does not. **[reading]** When a scene call and such a call both wait, the scene call goes first. A character in a scene receives what is inside its horizon only when it is called. **[reading]** So every call, for any conversation, delivers everything inside its horizon that it has not yet received, in time order, then the message it is called for (open question 6). Example: Mia sits in your café scene and you DM her at 18:05. Her DM call runs after her current call: she first receives what was said in the café since her last call, then your DM, and she answers it in the DM or lets it pass. [D89 12, 13, 14]

**C03-33 — One tool list.** `agreed-draft`
One combined list serves chat, scene and reflection. It is fixed for the stretch between two compactions of that character and identical in the reflection, so that the reflection reads the cache. A call made in the wrong place is refused with an in-world reason. Plugin and setting changes wait for that character's next compaction; **[reading]** this means changes to the list, while a setting that only changes the engine's checks or a tool's results applies at once (C12 decision 3). [D89 6; SP37 repair 8; SP36 section 5]

**C03-34 — Speaking and ending a call.** `agreed-draft`
Scene speech goes through a tool, one rule for chat and scene. A character must call the tool: the reply tool has a field that may say "no reply", and in a scene a field states "not speaking" explicitly (which field is decided at tool design); group silence is the same idea. A character's attempts stay. A small turn-ending tool stays, without a summary: it keeps the hoped reply, ticks, read marks and round end. **[reading]** It is merged into the reply tool (C04-B2): one tool takes the message or messages, or "no reply", and ends the turn. [D89 8, 11; D89 D; SP34 section 3; C02 draft 2026-11-05]

**C03-35 — The delivery log and rebuilding.** `agreed-draft`
The engine records a delivery event per character per call and rebuilds a character's context from these, not from commit order. A player's edit to a character rebuilds its context on its next call (**[reading]** an edit by the GM or an MCP agent too). New memory arrives through the compaction switch or as an appended entry. [D89 9, 10; SP37 repair 9; SP36 sections 4, 10]

**C03-36 — The Narrator does not see DMs and groups.** `agreed-draft`
The Narrator calls a character normally and adapts to what comes back; it gets no arrival note, and the meeting's reason stays as it is. **[reading]** To avoid describing an attitude the character then contradicts, the Narrator's prompt says to call the character before describing how it behaves. Example: you quarrelled with Mia in a DM, she still agreed to come, and she arrives at 18:10. The Narrator knows only the meeting's reason; it calls Mia, she answers coldly, and it writes on from there. [D89 15]

**C03-40 — Delivery after an interruption.** `agreed-draft` (primary C04-E6)
A DM or group message is always sent at once. When the player interrupts a scene, the character's scene call is void; it gets its content normally at the Narrator's next call. A reply the character has already written stays valid and goes straight to the player; the rebuilt context gives the character that exchange, with the tool call and its own reply, first, before the Narrator's content, because a tool call that succeeded is always earlier than the Narrator's call. A reply not yet written is void: the DM's content goes along with the character's next call, the DM and the Narrator's content reach it in time order, and it can still reply with the tool. A message waiting in the lane and a call already running are in C04-E6 and C04 Q10. The rebuild uses the delivery log, drops later thinking and costs one cold start; a test of this rebuild replaces SP36's "void is always at the end" test. Example: the Narrator calls Mia at 18:04, you DM her at 18:05 and you interrupt the scene at 18:06. If her DM reply was already written, you have it, and her rebuilt context shows your DM and her reply first, then the Narrator's content. If not, that call is void: at the Narrator's next call she receives your DM and the Narrator's content in time order, and she can still answer with the reply tool. [D89 B, C; D89 part 3 point 2]

### Memory

**C03-01 — Memory is add-only; reflection consolidates.** `ruled` + `agreed-draft`
A character cannot delete a memory, only add (a corrected memory is added as a new copy). A successful reflection turns what the character witnessed into the memory file; the memory-note tool is gone, since reflection reads the raw text. Unimportant things can still be forgotten: the memory system may mark them not used, without deleting them. Each load of the memory takes the latest state, and that state points to the files it needs. An old memory file is marked no longer in use, not deleted. The GM, an MCP agent or a local agent can read it and can delete it; deleting warns that a rewind to before that point will lack this file. [W108 (surviving part), OPEN-19; D89 7; D90 b18; the decision log of 2026-11-04]

**C03-05 — No freezing; goals are never locked; the personality lock is a setting, default off.** `ruled`
An edit to a character never freezes it: the edit becomes the new baseline and later experiences can change it. Goals are never locked; they update dynamically (high priority for development). The personality lock exists only as a setting, default **off**; when it is on, reflection cannot change the personality, while the player and the GM or MCP agents still can. Development must test that the default is off. Settings are not rewound. [W62, W199, W265, REQ-09]

**C03-06 — No diary in V1.** `ruled`
Promises go only into the task system. A promise without a time is not necessarily real; if a character finds it important (the reflection gives the real context), it remembers it by itself, so there is no hard constraint. The memory format as a whole is still to be discussed. V2 idea: a reflection tool that schedules a message to the player for a fictional time (at most 96 hours after the call), later seen by the character as its own sent message. [W196, W64 (surviving part)]

### Lines and reflection

**C03-37 — Two pairs of lines, one process.** `agreed-draft`
Outside a scene the warning line is **60K** and the forced line **80K**. In a scene they are **200K** and **250K**, as settings. The numbers do not count the fixed part. Where a provider's API gives free token and cost counts, those are used first. Only the numbers differ; the harness and the background process are identical. **[reading]** The pair that counts is the one for where the character is at that moment (open question 9). A model with a smaller window: open question 17. **[reading]** The 2026-11-05 rule stays only as a safety net: the in-scene line is set so that the Narrator normally gets there first, and if a character gets there first it starts a background compaction of the scene, its reflection is its compaction reflection, only its own call waits, and it switches early. During a running compaction no second one starts. [D89 17, 19, 23; D89 F; C08 draft 2026-11-05]

**C03-07 — When a character reflects.** `ruled` + `agreed-draft`
A reflection is the character's compaction. Outside a scene a character reflects at its warning line: the same background process runs, with no Narrator part. A character in a scene reflects at the scene's background compaction (everyone present, at Started, C03-13) or at its leave. Quitting has its own rule (C03-39). Every leave starts a reflection. A character leaves either through its own leave request, which the Narrator lets through by default, or because the Narrator removes it with `set_scene` (C02). The leave, and with it the reflection, takes effect only when that `set_scene` is executed, which happens once the player has read up to it (or approved the move that carries it); a leave that is voided before it is read costs no reflection. From that moment the character also becomes eligible for presence refresh, and the "new contact" hint may appear. After a time skip the Narrator decides who leaves, with `set_scene`, and those leaves reflect. One reflection per character per round (C09). [D89 19, 20, 21; W240 (surviving part), W419 (part), D-A02-01 (6), D-A04-03 (2), W327, W193]

**C03-08 — What a reflection covers: the EVENT.** `ruled` + `agreed-draft`
Each reflection reads the character's own context from the previous trigger (or from the start of its context) up to this trigger, scene and chat alike; that stretch is one EVENT. Its inputs are pinned by ledger position (`as_of`), not by fictional time, and are everything inside the character's horizon. A whisper is inside the horizon of the character it was said to, so it is part of that character's input like any other content; other characters never see it. Voided content stays excluded. A character cannot query the full content of an EVENT (it would overflow its context): the reflection writes the important content and later queries return only those memories. [W156, W411, W351; C03 draft 2026-11-04; D89 28]

**C03-09 — How a reflection writes.** `ruled` + `agreed-draft`
Some tool calls in a reflection are must-call, the rest optional. The presence tool is must-call (it may answer "no change"). **[reading]** The EVENT tool is must-call whenever the reflection shortens the context. The EVENT tool also writes what happened in chat; the tool and its introduction require a field saying where it happened. Steps: (1) re-read the main memory file (capped at 40K tokens, a setting; a file over the cap is a failure, with error and retry, like a compaction); (2) the tool prompt invites the character to change what is unreasonable or needs improving, and what this stretch changed (thoughts, personality, relationships); the skill text must state what kinds of events change a personality; every reflection keeps this step, chat reflections too (**[reading]** SP37's "personality changes stay with scene reflections" is not adopted); (3) write the stretch's content within the character's horizon: what it did, how far things got, the important events, and the EVENT index (C03-14). The reflection writes only the important content; what counts as important is for the memory-system design. The reflection's token budget is derived from the selected model like the other budgets (C08); the frontend shows each budget item as a bar. A failed reflection is an error with retry. [W157, W158, W35, W86, W150; D89 27, 28, 29; D90 b27, b33; the decision log of 2026-11-04]

**C03-10 — Reflection direction: the character states its view first.** `ruled` (wording to research)
Before writing personality changes, the character calls a tool that only states its own view of what happened: its feelings, whether the event affected it much, and how. The tool has no effect: it is logged, never used for rewind or anything else, and void if the reflection is void. Its result then prompts the character to write the personality changes from this view and from its personality before these experiences; the character reads its memory first, then writes. Relationships are read and rewritten too. Later a dedicated page lets the owner polish every prompt sent to characters and compare orders and wordings (A/B tests). [W204]

**C03-11 — "Reflected" messages.** `ruled` + `agreed-draft`
**[reading]** A message counts as reflected when it lies in the ledger range of a reflection of that character. A message not yet delivered to a character counts as not processed by any reflection; it becomes "reflected" only when it actually entered one. At a rewind this follows the general cut (C09). [W129; D89 2, 9; SP36 section 7]

**C03-12 — What waits for a running reflection.** `agreed-draft`
During a background compaction or reflection a character can still be called and answers on its latest context. Only a call to bring a character back after it left waits, and only for that reflection: the `set_scene` that brings it in simply waits, the Narrator gets no "queued" notice, and the character re-enters with its new reflection, even if nothing changed. A call at the forced line also waits (C03-37). Work that only changes a position never waits: a scheduled item such as registering the character at a meeting place, or a presence refresh, fires on time. Example: Mia leaves your scene at 17:58 and reflects until 18:02; her 18:00 meeting registers her at the harbour at 18:00, you can DM her at 18:01, and a `set_scene` bringing her back at 18:01 returns at 18:02. [D89 19, 22; D62 Q7, W360, A05-C09 sub 3 (softened)]

**C03-13 — Reflections during a background compaction.** `agreed-draft` (primary C08)
A compaction's reflections start at Started. Until Ready, every character keeps using its old context and memory. At Ready the results take effect; if any part is unwritten there is no Ready and nothing takes effect. The Narrator and the characters in the scene change context together at the switch, the first Narrator call of the next round after Ready; a forced compaction takes effect at once. A character at its forced line does not wait for that: it switches early, once its own reflection is written. For a character reflecting outside a scene, Ready means its reflection is written; **[reading]** it changes context at its next call after that. **[reading]** A character in the scene called between Ready and the switch answers on its old context (C04 Q15). If a character leaves between Started and Ready, its leave reflection queues behind its compaction reflection; the two are not merged, and the latest reflection's result is used, because it is the newest and has seen all the context. That leave reflection takes effect when it is written, with no wait for Ready, and a `set_scene` bringing the character back waits for this reflection only. A rewind copies the world, so the reflections before the chosen time are in the copy (C09). [owner D75 P3, D76 Q3, Q6, D83 items 2–3; C03 draft 2026-11-05; C08 draft 2026-11-05; D89 20]

**C03-38 — What a character has after a reflection.** `agreed-draft`
After every compaction or reflection, the Narrator's compaction included, the last **x** messages are sent again; x is a setting, default **30**, and the player may lower it. There is no token cap: the owner declined one. Earlier EVENTs stay. Thinking is not kept. The x messages are the character's last x across all conversations; a quiet conversation gets nothing extra. **[reading]** The new context is the fixed part with the new memory and EVENTs, the last x messages, and anything delivered after Started; labels stay as delivered. Open tasks: open question 12. Example: Noa has only ever chatted with you. At 60K of history her background reflection starts while you go on chatting. When it is written, her next call runs on that new context, and what you sent after Started is still there word for word. [D89 24, 25, 26; D89 G]

### Quitting

**C03-39 — Quitting.** `agreed-draft`
Pressing quit pauses the clock at once: reflection and compaction belong to the activity they cover and take no story time. Quitting compacts the Narrator and reflects the characters in the scene, then exits; after it they have the last x messages. The first time, the frontend tells the player「退出会先压缩节省冷启动费用」and that this can be turned off in settings. Only those whose cache has not expired take part, and every start of a reflection or compaction checks this first. The engine estimates it: last call plus the cache time of that model, which the player chooses or enters when configuring the model (C11). A failure tries once more. Two failures do not stop the exit. A failure followed by an expired cache stops at once. A crash does nothing. **[reading]** This cache check belongs to quitting: a leave reflection during play runs either way. **[reading]** Characters who are not in the scene take no part: they keep their own lines, and with no new content since the last reflection there is nothing to do. **[reading]** This applies to exit to main menu and exit to desktop alike; if the program is gone, nothing runs. **[reading]** A quit is not a leave: the characters stay present at the next entry. Reflections already running at quit finish first. [D89 30–35; D89 A; the decision log of 2026-11-04]

### What a character can know and look up

**C03-14 — EVENT memory access and the reach of queries.** `ruled` + `agreed-draft`
A character knows what happened in its last five EVENTs (put into its context); for those five it can query details (whether the tool returns keywords, semantic matches or an LLM search is to be designed). For older EVENTs it sees only the EVENT index and cannot query details. So every reflection writes the EVENT index, and the index says **in order** in which places the character did what. Results beyond the limit are ranked by keyword hits, newer first on ties. A character can always query its chat records in the original text, within its horizon, and can see and query the place-related fields of EVENTs. A setting "characters may query details of older scenes", default **off**, extends the EVENT query to every EVENT of the character's own, with the same cap and ranking; the tool and its description stay the same, only the reach changes, so the setting can change during play. The design rule behind this is "Making every token worth it". This rule stands until the memory-system design, which decides how it changes now that EVENTs also record chat. [W361 (surviving part), D-A06-18, SET-query-older; D89 28; D90 b33, b35]

**C03-15 — Characters know places from their own horizon.** `ruled` + `agreed-draft`
Reflection writes a memory for every location the character passed through, from what it experienced there: one location memory per place, rewritten as a whole on each visit (the newest counts; older versions are kept for rewind). There is no engine-generated index line: an engine could hardly match each place to what happened there. The character itself writes, in order, where what happened, and reads this again, so it enters its context by meaning (**[reading]** this is the EVENT index of C03-14). A tool lets the character read what it remembers of a location; queries about other locations return only the public map content ("what everyone knows"). [W151, W200; D90 b82]

**C03-16 — Characters may mention any known place; the engine does not check their knowledge.** `agreed-draft`
In talk, a character may name any place it knows; V1 leaves it to the model which places the character knows and does not detect a wrongly named place. The character's prompt says clearly that it may not name a place it does not know: if a place comes up or it needs one, it uses the place query, and if the result has nothing, there is no such place. The query has two forms, list and search (open question 16); the list goes area, site, place, with an introduction. A character's memory usually also holds its important places. Characters never create places (the Narrator does). Places for tasks are a separate, stricter rule (tasks only at sites; C05, C07). [D63 Q6 (surviving part), D67 A, D63-no-character-places; D90 b35]

**C03-17 — In DMs a character can see where it is and compute travel time.** `agreed-draft`
In DMs a character can first look at where it currently is and use a travel-time tool to work out how long it needs to reach a place, before it proposes or accepts a meeting. The final meeting call still checks the real travel time and refuses with that time when the "now" limit is exceeded (C05). If the place last told to the character has changed by the time of the meeting call, the result says so. While a meeting consent window names the character's current position, presence refresh does not move it, until the window ends. [owner D82 item 3, D84 item 1; D88 b73; SP34 section 3]

**C03-18 — Nothing out of character in a character's context.** `agreed-draft`
A character must never feel even a little fake. Help the engine gives behind the scenes is not announced in the character's context. Example: presence refresh places a character with an upcoming task only where it can still arrive in time, but no line such as "the engine gets you there on time" is added to its task list. A character never learns the concept "scene": no text it sees may use the word, whether tool descriptions, refusals, prefixes, reflection prompts or field names. Use in-world words such as the place and who is there. [owner D83 (answer to R4); research-considerations point 9; D89 4]

### Presence profile

**C03-19 — Where a character appears lives in its own presence profile.** `ruled`
Where a character lives, works and plausibly appears lives in its own presence profile, not in the sublocation documents. Home is part of the profile. The format is a split into fixed anchors and usual haunts, used as a data format only (without the original proposal's checks); the profile is replaced whole on each write. Every character writes a presence profile, since every character can be placed by presence refresh. At world creation, the world-creating agent (named GM, but not the real GM harness) or the player's MCP agents write the initial presence data. [W24 (surviving part), W197, W162]

**C03-20 — The character updates its own presence profile in every reflection.** `ruled` + `agreed-draft`
Every reflection calls the presence tool (must-call; "no change" is a valid answer), because a character's plausible places may have changed, and every position must stay plausible. A V1 reflection does not write "where I go next": it only writes or updates usual places, and presence refresh places the character from them. Presence refresh skips a character bound to a task, so a reflection cannot move a character away from a meeting. [W31, W35, W86, W157, D67 B; D87; C05 F3]

**C03-21 — A character moving towards the player is intended.** `ruled`
Characters moving their haunts towards the player or changing their own job is intended, a strength of the design, not a failure: this is part of the story, and nothing limits it. (Note for a later Weltari 3: this behaviour may be usable there.) [W34]

### Names, "known" and contacts

**C03-22 — Known and unknown characters; ids.** `ruled` + `agreed-draft`
Each character has an engine-level relation to the player: **known** or **unknown**. A character created by the player or by the GM or an MCP agent starts known; one created by the Narrator starts unknown. A Narrator creation goes through a consent window (Auto may accept), which never shows an unknown character's real name; after the player clicks "?" on a chance encounter no second window appears. A person met through a chance encounter on the map (a grey portrait with "?") is a full character of its own; until it introduces itself it appears as 「？？？」, and its portrait is in the matching ??? state too. The Narrator always addresses characters by id and real name; the frontend decides from the relation whether to show the name or "???" (custom frontends may change this display). Every character has an id, as short as possible, because names can collide; `character_turn` results return id, name and content. Calling a character that does not exist fails with "create it first". Calling an existing but unknown character works if it is in the scene and not disabled; each other case gets its own refusal (not present, at the place but not brought in, disabled). [W255 (1)–(3), W288, W293, W296, W314; D88 b77, b92; D90 b43]

**C03-23 — The engine registers a name by itself.** `ruled` + `agreed-draft`
Whenever content is accepted in a scene (narration, the `narrate` tool included, or a character's line), the engine checks it for the real name of every character the player does not know yet, every time, as long as the character is unknown. A name counts only when: the character is present in the scene at that moment (otherwise the Narrator gets a one-time hint instead); it is seen in a scene (a name seen in chat, the Gamebook or map documents does not count: "known" means met in a scene and knowing the name); the content was accepted (unaccepted narration never registers); and it is the character's one formal, full real name (other forms of address do not count; watch encoding pitfalls such as Unicode normalisation). Characters with very short names (for example one Chinese character) fall back to a one-time hint to the Narrator. The player's own input never registers a name; tools may refuse with a reason (for example a `user_turn` suggestion containing an unknown character's real name). "Known" is irreversible within a world; a rewind to before the registration makes the character unknown again. There is no separate alias field ("known_as") in V1. The first story after the cold start must teach the player this, through unknown characters; the Narrator does not lead the player to ask a passer-by's name. [W310, W312 (2)–(4), W316, W317, W318, W320; D88 b88]

**C03-24 — Registering by hand; the auto-reveal switch; introductions.** `ruled`
`character_register` is the Narrator's manual tool for what the engine cannot see (nicknames, titles, names given indirectly); it may also register important characters itself. Each character has an auto-reveal switch, default on; the Narrator or the GM turns it off for hidden-identity characters and registers by hand at the reveal. The Narrator's prompt says that for an important character it either introduces the real full name right away or registers it directly; a descriptor for an unknown character is not a registration. [W267, W310, W330, W331]

**C03-25 — What "known" unlocks; new contacts.** `ruled` + `agreed-draft`
Only known characters can be invited to a group (an invitation starts a group series, C04), and a DM needs a contact. "New contact" appears when a known character leaves the scene for the first time (from the moment the player has read that leave); a compaction does not count as leaving. A known character that never leaves never becomes a contact, though it still has its own memory and reflections. A contact can be messaged while it is in a scene (C03-32). Exception: the first one or two scenes after the cold start must teach the player what a contact is, so there the Narrator is required to make the character leave (these scenes use their own tutorial seed). [W255 (4)–(5), W331, W337, W419; D89 12]

**C03-26 — Functional characters become contacts when they appear.** `agreed-draft`
A functional character is added to the player's contacts automatically once it has appeared in a scene with the player at its place; appearing counts. The frontend shows a "new contact" notice. The player may DM it to do business; it never contacts the player first and sends no mail (its institution does). Its reflection design is still open. [owner D81 P06, D73, D69 G2; see open question 3]

### NPCs and promotion

**C03-27 — NPC short memory.** `ruled` + `agreed-draft`
An NPC has no memory file and no personality file; the full memory structure belongs to characters only. An NPC does get a short memory, written by the Narrator's normal compaction (owner: keep it, written as compaction normally does). Position numbers for NPCs ("bank counter 1") are replaced by descriptions; compaction may keep a one-line current state per NPC, without a name, in the place documents. Meeting the same NPC again within one compaction stretch without a memory is accepted for V1. [W254, W73, W198 (surviving part), W287, owner D81 P12; see open question 2]

**C03-28 — Promotion: an NPC becomes a character when the player asks its name.** `ruled` + `agreed-draft`
When the player asks an NPC's name, the Narrator promotes it by calling the character-creation tool and filling in what the context gives; the creation tool also registers the character as known (the player asked its name), so no separate `character_register` call is needed. It goes through the same consent window as a Narrator creation (Auto may accept); after a refusal it stays a passer-by and the tool result says why. Promotion triggers the character's rendering and no other special job: the first reflection after promotion runs at the normal time, is told to write the character's content (personality, memory) for the first time, and runs on the characters' model (V1 has one model for all characters); the NPC's short memory is an input to it. [W26, W21 (promotion part), W277 (3), W287; D88 b92; the decision log of 2026-11-04]

### Disabling

**C03-29 — Disabling a character means it has died in the story.** `agreed-draft`
"Disabled" is how the engine handles a character that has died in the story. In V1 only the Narrator's compaction disables a character, and only when the death is confirmed, not when the character has merely disappeared for the plot and should return later (the Narrator keeps narrative threads, so this judgment is left to it). Whether compaction may disable characters is a setting, default **off**. A disable stays pending at Ready and the Narrator re-checks it after the switch, against what was played after Started: the confirming tool joins its list in the clean context after the compaction, stays until the next compaction, and refuses with a reason once the check is done; confirming disables, cancelling or giving no answer keeps the character. V1.5: ask the player's consent. Disabling is a reversible status; the latest record wins. A `character_turn` on a disabled character is refused with 「Mia 已禁用（故事中死亡）；玩家可以让 Game Master 启用」; the Narrator's prompt says what the Game Master is for and that it is not in the scene. The GM may enable a character with the player's consent: skipped tasks stay skipped, DMs sent meanwhile arrive with their own times, and the Narrator gets an objective notice. A disabled character's tasks are not deleted: each one still fires, is judged and skipped. [owner D81 P15, D84 item 2, D85; D63; D88 b219; C02 draft 2026-11-05; C08 draft 2026-11-05]

## Open questions

All points below wait for the owner. Each has a recommendation. D89's own open points are closed: part 4 answers points 1 to 4, now in the rules above; point 6 is closed by D90, whose notes reach about old b84, and the owner may add more.

### Points of the old C03

The owner has answered old b82 (C03-15), so five remain.

| # | Point | Case | Recommendation |
|---|---|---|---|
| 1 | What disabling does elsewhere (old b86) | Mia dies in the story and a compaction disables her: what happens to her DMs, contact entry, groups and meetings? | Contact and history stay; messages stop at one tick; she stays a group member and gets no calls; presence refresh skips her; the player's reminders still fire, her side is skipped, the task ends as expired; an open consent window ends at its deadline. Reversible status is already answered (C03-29). New with D89: she gets no calls, so no reflection and no lines; her DMs wait undelivered and arrive with their times if she is enabled. |
| 2 | NPC short memory and the line in the place document (old b87) | You buy bread in the morning and come back after a compaction: does the baker remember? | One record, in the place document, with no name and objective content, read by the Narrator, and an input to the first reflection at promotion. D89 does not change this. The same question is C08 Q6. |
| 3 | Functional characters and "known" (old b88) | The agency clerk serves you and you never ask her name: what does your contact list show? | The engine registers her as known when she appears, so the list shows her real name; no new field, and "only known characters can be messaged" needs no exception. D89 does not change this. |
| 4 | A dead character with the setting off (old b101) | Mia dies, the setting is off, so she is not disabled. You DM her and she answers; her meetings fire. New with D89: if she was present at her death, that scene is in her own context, and chat reflections go on writing her memory. | One line in the Narrator's skill text: with the setting off, a character who has died is not brought into the scene again. Her DM replies stay a V1 trade-off, to be judged in play. |
| 5 | Two legacy items, to confirm (old b91) | REG-M-12: looking up one's history in two steps, marked read or unread, with the wait put in-world. REG-M-16: a character's context names in-world people, never "the User" or human and AI labels. | Confirm. REG-M-12 goes to the memory-system design. REG-M-16 stays, and D89 3 and 4 now carry it (C03-18); whether neutral context reduces favouritism stays a research item. |

### Found while writing this version

| # | Point | Case | Recommendation |
|---|---|---|---|
| 6 | "Everything not yet received" against "one conversation per call" (D89 14 and D89 5; C04-E1) | Mia has a DM from 18:05 and a group message from 18:06 waiting. Her DM call runs first. Read literally, it also delivers the group message, and the group's own call then finds nothing, so that message's ticks and her reply there have no call. | The delivery before the message covers what reaches her without a call of its own, which is scene content. DMs and group messages wait for their own calls, in lane order. The exceptions are C03-40 and C04-E6: a message whose own call was void goes along with the next call. Same question as C04 Q9. |
| 7 | Quitting when one part fails (D89 33; C08 draft: no Ready unless every part is written) | You quit. The Narrator's compaction is written; Mia's reflection fails twice. The exit goes on, but by C08 there is no Ready, so the finished summary is lost and the next entry is a cold start at full size. | At quit each finished part stands by itself. Mia keeps her old context and reflects at her next trigger; the rewind point is offered from the Narrator's part. |
| 8 | A crash and an unfinished reflection (D89 33 against the decision log of 2026-11-04, SP35 b25, C09-29) | Mia leaves at 18:00 and the power goes at 18:01, her reflection unfinished. The earlier rule runs it again at the next open. "A crash does nothing" would leave a later bring-in waiting for a reflection that never comes. | D89 33 covers the reflections of quitting only. A leave or background reflection already started runs again at the next open. A quit reflection cut by a crash is dropped; nothing is lost, because her context is still whole. |
| 9 | The forced chat line during a leave reflection (D89 19 and D89 22) | Mia leaves your scene with 150K of history. You DM her while her leave reflection runs. Outside a scene the forced line is 80K, so her call would wait; D89 22 says she still answers. | The scene pair counts until her leave reflection is written, so she answers at once. If that reflection fails, the next call gets the error with retry. |
| 10 | The meeting tool in a DM during a scene (D89 12; C05-A4; C03-17) | Mia is in the café with you and you DM her "tomorrow 15:00 at the harbour?". Her DM call reaches the meeting tool. C05-A4 says characters have no task tool in scenes. | The place of a call is its conversation, so a DM call may register "add to tasks". The two "now" kinds are refused in-world, because she is already with you. Same question as C04 Q14. |
| 11 | A check-in for a character in a scene (D89 16; C02-G5; C05-E4) | Mia is in the scene when her check-in comes due. D89 12 lets DMs and groups reach her; it does not mention the Scheduler. | The check-in stays held while she is present and is judged again when she leaves, as C02-G5 says. Same question as C04 Q13. |
| 12 | Open tasks in the new context (D89 25; C05-D3, C04-H6, C04-I1) | Mia agreed to a meeting three days ago. After her reflection the calendar notice is outside the last 30 messages, and the moments that gave her the full list (session start, scene entry) are gone. | The full list of open tasks goes into every new context and is delivered when the Narrator brings her in; calendar notices cover the time between, as SP36 section 7 proposed. C04-H6 and L4 are written this way, as a reading. |
| 13 | The Narrator's search over all conversations (D89 15; C04-C2) | D89 says the Narrator does not see DMs and groups, while C04-C2 lets it search them when unsure of a detail. | Keep the tool: nothing is pushed to the Narrator, and it searches only when a factual error could result. If the owner wants the Narrator truly blind to chat, remove it. Same question as C04 Q11. |
| 14 | What x counts, and which setting it is (D89 24; C11 settings table) | One scene round can hold narration, three characters' lines and a notice: how many of the 30 is that? C11 also has a "recent-messages window", default 20, whose uses were the chat start, restart and scene entry. | A message is one delivered item or one of the character's own sent lines; notices and tool results do not count, while the tool calls around those messages stay with them, as the owner's "30条加上工具调用内容" says. x is that same setting with the new default 30; "max read at once" (100) stays. The first half is the same question as C04 Q12. |
| 15 | Details of the fixed tool list (D89 6; C12 decisions 1, 3) | You install a plugin with a new chat tool; Noa is at 10K of history, so she gets it only after 50K more, perhaps weeks. Separately, a model learning the list may be refused for the wrong place three times, which ends the run under C12. | Accept the wait as a V1 trade-off. Wrong-place refusals do not count towards ending a run, as SP36 section 5 proposed. |
| 16 | The place query: two forms or three modes (D90 b35; C07 6.1) | Mia wants to know whether there is a bakery near the school. C07 6.1 has one tool with three modes (nearby sites, all sites by area, keyword search). D90 names two forms, list and search; its sentence on what the list says about sites breaks off. | It is the same tool: nearby and all sites are the list form, keyword search is the search form, and the list also says what each area is. The owner finishes the sentence on sites. |
| 17 | The lines on a model with a smaller window (D89 F; C11-C4; D89 part 3 point 3) | The player picks a model with a 128K window: 200K is never reached and the call fails first. Some models charge much more for long prompts. D89 F does not repeat the cap by the model's profile that part 3 proposed. | Keep that cap: the settings stand, and the model's own profile lowers them when it must. The frontend says so when the model is configured. |

## For the memory-system design

Deferred by the owner (D89 28). What is settled is in the rules above; these details wait.

- How the "last five EVENTs" rule changes now that EVENTs also record chat.
- What happens as the 40K memory cap fills faster.
- The EVENT fields: the name of the field saying where, and which fields a character can query.
- The memory format as a whole (C03-06), and how marking something not used works (C03-01).
- How a reflection writes in detail (D90 b27, b83): what counts as important, what kinds of events change a personality, and the wording and order of reflection prompts (W157, W158, OPEN-02, W204, A01-C24).
- Functional characters' reflection (D69 G2; D90 b84): until it is designed, they run the same process as every character.

## Research items

- Private content surfacing in groups: the who-hears-you line and C04-D12 are the rules in place; a leak test, proposed in SP36, is planned.
- One uniform rule for conditional tool availability (D85, primary C12).
- Backend questions such as "the latest reflection wins" may also be put to another model (D83 item 3).

## Related components

| Component | What it shares with C03 | What changes there because of this version |
|---|---|---|
| [C01 principles](C01-principles.v1.md) | Horizon; reflection inputs pinned by ledger position | Nothing |
| [C02 Narrator](C02-narrator.v1.md) | Bringing characters in, leaves, NPCs, name tools | K2 and G1 replaced by C03-32; G8's hint becomes the line of C03-31; G9 by C03-34; the prompt line of C03-36 |
| [C04 chat](C04-chat.v1.md) | DMs, groups, the lane, ticks, contacts | RECAP, sessions, restart, scene-entry package and catch-up go (C04 v2, which shares open questions 6, 10, 11, 13, 14 with this document) |
| [C05 tasks and Scheduler](C05-tasks-scheduler.v1.md) | Presence refresh, tasks of a character, check-ins | D3, A4 and F3 (open questions 10, 11, 12; SP34 rows) |
| [C06 time](C06-time.v1.md) | The clock at quit | A1 and B5: the clock stops when quit is pressed |
| [C07 map and places](C07-map-places.v1.md) | Places characters may name, the place query | 6.1 (open question 16) |
| [C08 compaction](C08-compaction.v1.md) | Background compaction, Ready, switch | Character lines (C03-37), E15 and E3 (C03-38), failure at quit (open question 7) |
| [C09 rewind and interruption](C09-rewind-interruption.v1.md) | Reflection jobs, the rewind cut | C09-15, 16, 29: RECAP clauses go; C09-30: "next call waits" narrows to C03-12; C09-33: shared becomes copied; C09-38 and interruption (C03-40; open question 8) |
| [C10 GM, MCP, plugins, world creation](C10-gm-mcp-plugins-world.v1.md) | Character creation, enabling | B3 consent, B5 tutorial, C7 and open questions 6, 10, 13 (C03-29) |
| [C11 settings and frontend](C11-settings-models-frontend.v1.md) | Settings, the "???" display | D4 replaced by C03-39; new settings: the scene lines, x, compact on quit, a cache time per model; the ??? portrait (C03-22) |
| [C12 tool design rules](C12-tool-design-rules.v1.md) | Must-call tools, the fixed list | Decision 3: a model session is a character's stretch between compactions; open question 15 |
