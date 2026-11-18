# C02 — Narrator (version 1)

Written 2026-11-03 (phase 2 of the component reorganisation, D86). Built from the C02 table and its secondary list in `components/_index/classification.md`, the sources each row names, and the owner answers given after the classification (D81–D85; later wins). This file is the baseline of past decisions about the Narrator. It is never edited: agreed changes go into `C02-narrator.draft.md` and are merged into a new version file. the rulings record stays as frozen history; where its §1–12 body is stale, the text below follows the replacing ruling or owner source.

## Purpose

The Narrator is the model that runs the player's one permanent scene. It sets the pace, describes the world from the player's point of view, gives scene characters their turns, plays the unnamed background people, moves the scene, and turns the conflicts between characters' goals into the rises and falls of the story. This document holds every current decision about what the Narrator sees, what it may and must do, and how the engine checks it.

## Related components

- [C01 — Principles and process](C01-principles.v1.md): truth and objectivity of everything fed to the Narrator, horizon, append-only contexts, prompts that describe rather than forbid.
- [C03 — Characters](C03-characters.v1.md): scene characters, reflections, promotion, known/unknown, disabling.
- [C04 — Chat](C04-chat.v1.md): DMs and groups, which present characters cannot receive.
- [C05 — Tasks and Scheduler](C05-tasks-scheduler.v1.md): meetings, tasks, the three meeting consent windows, arrivals, reminders.
- [C06 — Time](C06-time.v1.md): the clock, `advance_time`, skips, the time hint.
- [C07 — Map and places](C07-map-places.v1.md): sites, sublocations, streets, backdrops, the map press.
- [C08 — Compaction](C08-compaction.v1.md): background compaction, what the new context holds.
- [C09 — Rewind and interruption](C09-rewind-interruption.v1.md): provisional content, the interruption cut, rewinds.
- [C10 — GM, MCP, plugins, world creation](C10-gm-mcp-plugins-world.v1.md): cold start, GM guidance, first-entry prompt.
- [C11 — Settings, models, frontend](C11-settings-models-frontend.v1.md): Auto mode, the vision-model requirement, what the frontend shows.
- [C12 — Tool design rules](C12-tool-design-rules.v1.md): refusals with reasons, tool naming, conditional tools.

## Terms used here

- **The player**: the human; **the player's character** is the person the player plays in the world.
- **Character**: a full person with its own model calls, memory and goals. **NPC**: an unnamed background person (a baker, a clerk) whom the Narrator speaks for; the word stays in code and documents, the player never sees it.
- **Scene**: where the player is now; there is one permanent scene. A character is **present** when the Narrator has brought it into the scene, and **available** when it is in no scene (it can then receive messages).
- **Round**: the player's input plus everything it triggers, up to the Narrator's `user_turn`. A **notice round** is a round started by an engine notice instead of player input.
- **Notice**: a short, objective system message from the engine (an arrival, a placement, a reminder, the time).
- **Refresher**: a fuller notice that restates time, place, present characters and the tools that change them.
- **Stable prefix**: the start of the Narrator's context that stays byte-identical between calls so the provider's prompt cache holds; everything that changes comes after it.
- **Consent window**: a frontend prompt in which the player approves or declines something (a move, a time jump, a task). The owner's term; never "card".
- **Auto mode**: a setting under which a consent window counts as accepted as soon as the player has read up to the call.
- **Read up to / accepted**: the frontend reveals narration sentence by sentence and reports how far the player has read; content becomes **accepted** when read. Generated but unread content is **provisional**.
- **Interruption**: the player sends input (or presses the map) while the Narrator is still producing a round; unread output is void.
- **The Scheduler**: the engine's list of time-driven items (character placements, reminders, expiries, arrivals), formerly called CRON. **Presence refresh** is the Scheduler item that places characters at places every 30 fictional minutes.
- **Site / sublocation**: a site is the top-level place a person would name when asked where they are (a school, a café, a park); a sublocation is a place inside a site (a classroom, a bench by the lake). Details in C07.
- **Horizon**: what a given model or person can see or know.
- **Attempt**: something a character tries to do; the Narrator judges whether it is plausible and renders it.
- Tool names: `narrate` (the Narrator's narration), `user_turn` (ends the Narrator's turn, may carry suggestions), `set_scene` (moves the scene and sets who is present; earlier `move_scene`), `character_turn` (gives a present character its turn; earlier `charactercall`), `character_register` (marks a character as known to the player), `advance_time` (a time jump), `whisper`.

## Current decisions

Status tags: `ruled` = a numbered ruling of the walkthrough; `agreed-draft` = agreed by the owner after the walkthrough, not yet a ruling. Items marked *(restated from Cnn)* have their primary home in another component and are repeated here because they bind the Narrator; they are not counted as C02 decisions.

### A. Role and story direction

**A1. What the Narrator does.** The Narrator sets the pace and provides background and environment; characters pursue their own goals from their own context. The Narrator's goal is drama; a character's goal is its own and real (for example, getting closer to the player). The Narrator adds events and noise, and characters use them. It controls the narrative rhythm and the prose and turns ordinary conflicts between characters' goals into the story's rises and falls. — `ruled` [W152, W29, W278, W213]

**A2. The story is told from the player's side.** The Narrator renders from the player's point of view, not the sandbox's: it handles the player's horizon and sets rhythm and pacing for the player's world, leaning towards the player. Characters think for themselves so that goals and desires arise; desires (what a character needs; not a negative word) bring conflict by design. Some stories have no big goal (for example a romance). Characters' goals should preferably relate to the player, positively or negatively, because the player's taking part is what makes it interesting. The cold start must be designed with care; the topic is to be discussed further. — `ruled` [W278, W268, W29; answers B-08]

**A3. No direct player-goal statements in V1.** Wishes the player states directly overfit badly, especially for language models. Player goals derived from the player's choices are a V2 feature, and those choices then go to the GM, which also receives the full context. In V1, when a character invites the player out, the character's reason reaches the Narrator, which builds the story from it softly: it influences the story but does not control it. — `ruled` [W36, W50, W252]

**A4. Soft narrative goals; resting days.** After a story arc the player needs breathing room (free time to pick their own tasks and explore beyond the same characters); designing this is V2. In V1 it is left to model intelligence and watched: the Narrator's narrative goals are soft, and the core aim is truthful, plausible rendering. The Narrator need not push goals hard: if the player stops or does nothing on a day, the story may rest, but the Narrator keeps track of plot progress. — `ruled` [W50, W400 (side note)]

**A5. Steering characters through the seed.** The Narrator guides a character through the `seed` field of `character_turn`, which suggests a direction without forcing it; for the character the seed is a suggestion, not decisive. The Narrator is reminded not to say everything itself but to call the character. — `ruled` [W37, W54, W75 (surviving parts)]

**A6. The story's big direction: `story_seed` and GM guidance.** The cold start writes a `story_seed`: the player's preferences, or what the player wants to express through the Narrator's abilities (for example a theme such as "a sense of mission", or wanting a shared experience with a certain person). The seed, as processed by the cold start, and the GM's guidance go into the Narrator's stable prefix. The prompt says plainly that the `story_seed` is the story's big direction, so the Narrator does not have to guess. The name differs from the character `seed` and from the cold-start tutorial's own `tutorial_seed` (C10). — `ruled` [W315, W325]

**A7. No chapters; the Narrator's own plans.** There are no chapters, only scenes. The cold start writes the first narrative plan: one or two stories. Once the scenes have completed them, the Narrator makes its own plans from the real plot and the dramatic tension, and makes new plans whenever it completes a narrative cycle. These plans must survive compaction: when the Narrator updates its plan with a tool, the tool result stays in its history, and at every compaction the engine writes the current narrative goals into the new prefix. Where the plot stands is also restated, clearly marked as a hint, in the refresher notices (B4, B5), not in a per-turn block. — `ruled` [W325, W50, W334, W335, W345; answers B-09]

**A8. A world ships its own first-entry prompt.** Worlds may be exported and shared, so a world file carries its own interactive prompt for a player's first entry. Players should not start by reading thousands of words of lore; they enter naturally, with the Narrator controlling the pace and asking questions. This prompt and its use of `user_turn_free` are designed after the architecture settles. — `ruled` [W47, W99]

**A9. Room for music.** V1 leaves design room for music: the Narrator must be able to change the music, or a tool can be bound to a piece of music, and the prompt would teach when, why and which. Design and research come later; V1 only avoids blocking it. — `ruled` [W49]

**A10. Narration-quality test postponed.** The A/B test of narration quality waits until V1 is done; the owner plays a few sessions and judges. It is probably unnecessary, because the narration tool itself keeps the Narrator aware of the horizon. — `ruled` [W207]

### B. What the Narrator sees

**B1. One permanent scene.** The player is always in a scene: compaction keeps one scene alive permanently. The player can go home, and the narration stays natural (at home it calms down and waits for the player). Because scenes never end, there is no "stay here" flow and no difference between staying in and leaving a scene. — `ruled` [W173, W251; answers B-04]

**B2. The whole scene since its start.** The Narrator sees the whole scene since it began; compaction handles the size. There is no experiment branch and no setting for another behaviour. — `ruled` [W98, W38]

**B3. No place names in the stable prefix.** The stable prefix of the permanent scene holds no place names (it holds the plot direction instead, A6, A7). The current place reaches the Narrator through tool results, notices and refreshers. — `ruled` [W178 (surviving part), W214]

**B4. Refreshers instead of a per-turn block.** The engine does not send the current situation every turn; the context already carries it. Every N player turns (setting, default 10; 0 = no periodic refresher) the engine sends a refresher that says plainly it is a system notice and gives the current time, the characters present, the place, and the tools the Narrator uses to change them. A refresher is also sent right after every compaction, and the count restarts there. Refreshers enter the context like every other notice (append-only). Because goals change, a refresher only reminds in words to mind the narrative goals and pacing, and it carries the plot status marked as a hint (A7). Every refresher suggests rendering the passage of time (wording to be researched). Changes between refreshers reach the Narrator at once as objective notices; the refresher is only a full review. Notice rounds do not count towards the N player turns. — `ruled` [W214, W220, W244, W335, W269]

**B5. The time hint and the gap refresher are one check.** (1) The engine records in the ledger every fictional time value it puts into the Narrator's context — time-query results, time-bearing tool results, refreshers, the time hint, time-bearing notices. This is the **last known time**; it is rebuilt with the world on a rewind. (2) Δ = the backend's current fictional time minus the last known time. Time the Narrator moved itself (jumps, travel) updates the last known time through the tool result, so it never counts towards Δ. (3) The check runs only when the player sends a message in the scene: never mid-round, never in notice rounds (notices carry their own times), and nothing is sent while the player is away. (4) Small level, Δ ≥ T1 (setting, for example 5 fictional minutes): a one-line hint such as "(hint: it is now 20:40)" is placed before the player's message. (5) Large level, Δ ≥ T2 (setting): the full refresher of B4 is placed before the player's message and the N-turn count restarts. T2 is never smaller than what idling can produce (idle pause in real minutes × flow rate): whenever the player changes the idle pause or the flow rate, the engine recomputes the minimum, raises T2 automatically with a 10 % margin (for example 50 → 55) and tells the player; neither frontend nor backend accepts a lower value. When rate or pause go down again, the raised value does not drop by itself, but the frontend reminds the player that it can be lowered. (6) The other refresher moments stay (every N turns, after every compaction); when several coincide, one full refresher is sent and the small hint is dropped. Both levels update the last known time. (7) Each level can be switched off separately in the settings, so model quality can be tested with and without them. — `ruled` [W386, W242, W246, W410]

**B6. The output language comes first.** From the player's language setting, the prompt says early on which language to write in (for example 「你应该用中文」). Placed at the front, it draws the model's attention to that language and reduces stray foreign-script words. The line is stable per world and language setting, so it belongs in the stable prefix. — `ruled` [W441]

### C. Notices and notice rounds

**C1. How notices reach the Narrator.** The newest tool result is the base; engine notices are attached after a tool result. Thinking is never interrupted by notices: every notice is queued and sent together with the next tool result, not held until the next round, and the Narrator can still call the narration tool. If the Narrator has already called `user_turn`, queued notices are still sent after the `user_turn` result and make the Narrator think again while the player may already be typing. If the player interrupts that run, the `user_turn` result and the notices stay valid; only the Narrator's new thinking is void, and the engine resends from its last notice with the player's new message added. Results and notices enter the context normally (append-only). — `ruled` [W262 (points 1–3, 5 and the interruption case as refined), W269]

**C2. Notice rounds.** Every input can be treated as a notice round, the player's input included. When the player interrupts a notice round, the model still sees the notices themselves. A notice that arrives during a notice round is attached after the next tool result; if it arrives after `user_turn`, it becomes a new input. A notice never forces the Narrator to call `narrate`: a notice is only a notice, and the Narrator narrates if it sees a need. The idle pause stops time-driven notices. For notice rounds started by engine events, the notice says that, if the player has not answered yet, the Narrator may simply wait — no narration needed — and end with `user_turn` and the same suggestions as before; it may also continue the story (gameplay, like someone walking in mid-conversation). The player may interrupt such a round. — `ruled` [W269, W375, W381]

**C3. A notice reaches the Narrator exactly once.** Every engine notice (Scheduler items, arrivals, reminders, clock) has its own id. (1) A notice that is itself an input (a notice round, or attached to the player's message) is never voided by an interruption, so it is sent once. (2) A notice attached to a tool result inside the Narrator's unfinished step is dropped with that step when the player interrupts; the engine then places it once in front of the player's interrupting message, which is input and cannot be voided. The ledger holds at most two copies and the Narrator sees one. (3) A rewind is not a re-send: the notice belongs to the old world, and the rebuilt world fires its own items again. (4) A notice whose cause was voided (for example "Y left the scene" from a voided leave) is not re-sent. (5) Scheduler items re-issued after their suppressing cause ended are re-evaluated, not re-sent, so each occurrence fires at most once. (6) Inputs accumulate across repeated interruptions: only the Narrator's unfinished steps are dropped; the next call carries, in order, the re-sent notice, the first interrupting message, the engine note of what the player saw of the dropped step (omitted if nothing was shown), notices queued meanwhile, and the new message. No queue is cleared on an interruption. — `ruled` [W390, W378 (notices survive interruptions)]

**C4. Arrivals and chance encounters are objective facts.** When a character's travel time has passed, it is registered at its destination and the engine tells the Narrator, for example: "<character> has arrived where the player's character is. It has not noticed the player yet; you can bring it in with the tool." When the Scheduler brings a character by chance, the notice says so: "<character> has appeared here on its own — a chance encounter. You decide whether everyone meets." For a meeting, the notice says the character came for a meeting agreed with the player; how long the Narrator keeps being reminded follows the meeting rules in C05. — `ruled` [W171, W74 (surviving part), W284]

**C5. Placements are notices, never prefix edits.** When the Scheduler places a character at the scene's place, the Narrator receives a short, objective system notice at that moment, as a new message, never edited into the prefix, so the prefix stays cached and the notice lines up with the fictional time. — `ruled` [W33]

### D. Output: what the player sees

**D1. The Narrator's only channel is `narrate`.** The player sees everything the player should see and nothing else: (1) the Narrator's narration, which reaches the player only through `narrate`; (2) a character's spoken words, which the frontend renders directly as that character speaking — the reply also goes back to the Narrator, but its words never pass through the Narrator's rendering: the Narrator must not alter, restate or steer what a character says (mandatory); (3) a character's attempted action, which goes to the Narrator, which judges whether it is plausible and renders it from the player's horizon. Free text the Narrator writes outside its tools is never shown. It is kept in the trail (the log-only event record) and discarded when the turn already narrated; otherwise one repair call follows, and the text is then shown as flagged narration. `tool_choice` defaults to `auto`; a per-model profile may switch on `required` where the model honours it. Prompt wording, owner's form: 「玩家只读得到你在 narrate 里面写的内容，所以所有 narrate 里面的内容都会被呈现给玩家，这里面不应该包含工具调用、你的思考过程或者引擎方面的描述……」. Every player message reminds the Narrator that only `narrate` output is shown. — `ruled` [W439, W128 (round 16 note)]

**D2. `narrate` is shown while it streams.** Each complete sentence is shown as soon as it arrives; received sentences are recorded as provisional before display, so a failure or crash keeps what the player saw. On a retry, the call is cut back to the received sentences and sent back, as at an interruption, and the model continues. — `ruled` [W432]

### E. Rounds: turn end, suggestions, limits, failures

**E1. `user_turn` ends the turn; nothing forces options.** `user_turn` replaces `end_turn`. There is no question tool that forces the player to pick an option: the owner prefers to encourage the player to type and think. `user_turn` may carry suggested options but never forces them; `user_turn_free` (no options) exists alongside it, for example for the first entry into a world. — `ruled` [W48, W66]

**E2. Suggestions.** The Narrator writes the suggestions in `user_turn`, and the tool description says that suggestions the player did not choose did not happen. `user_turn` requires three possibilities. Tapping a suggestion fills it into the input box, editable, and the player then sends it; the chosen option shows a check mark. `user_location` is a preset of `user_turn` with a location field and a map-arrow icon; pressing it sends text to the Narrator (not a forced tool call), and the Narrator, from its context, knows to call the move tool. Suggestions are shown by default; settings and the frontend control whether they are shown. — `ruled` [W323, W77, W48]

**E3. Tool-call cap.** There is no cap on character calls. A round allows at most 50 tool calls (setting); from the 45th the engine warns (setting); after the cap every tool is refused and the Narrator is told to end the narration with `user_turn`. — `ruled` [W322]

**E4. Refusals and failed rounds.** Every tool refusal states its reason or what to do next — never a silent failure. A violation is refused in the round with a reason and the Narrator corrects itself. Each tool, plugin tools included, defines what counts as a refusal, because some tools legitimately need several calls. A run that keeps calling refused tools is ended by the engine. A round that ends without `user_turn` gets one reminder; then the engine ends the round itself and hands back to the player. When the engine ends a failed round, the screen stays where the player last saw it, `user_turn` output not displayed because of the errors is not shown, the `user_turn` area stays empty, and the problem is reported to the frontend. V1 has no "go back to my last sent message" option (it would be an ordinary rewind, and every rewind creates a new world). — `ruled` [W279 (3)–(4), W328 (surviving part), W333, W336]

**E5. Required calls with a deadline of N rounds.** A player request that the Narrator must carry out by a tool call may carry a deadline of N Narrator rounds. Within the N rounds the engine sends no hint. At the deadline the engine reminds the Narrator once more, then refuses every other tool call with the reason that only the required call is allowed, as for the map press (E4's refusal, error and retry). The mechanism is general, so plugins can request "call X within N rounds" too. Sleeping at home uses it (N = setting, default 5; the press is the request and the approval, with no consent window and no interruption); if the sleep carries a wake-up time set in the frontend, the reminder and refusals state that time and only `advance_time` to that time is accepted. The map press is the case N = 0 (at once, with interruption). — `ruled` [W417, W421, W425]

### F. Player input

**F1. Sent is sent.** The player's text is stored durably in the turn-start event when the engine receives it; that write is the moment a message counts as sent. It is never resent; the next send is an ordinary new turn. At a crash, a message counts once the player pressed Send and the engine received it; an open turn keeps the player's input as sent and only the narration is void. Text typed but not sent stays in the input box as a frontend draft (V1 if simple, otherwise V2). Everything the player sent counts as story: characters present heard it, and it enters memory and reflection like any other line. Unanswered player lines right before the current input are always shown to the Narrator together with it ("the player said X, then Y"), built by the prompt builder from the log, with no engine state. How quitting the app is handled is in C11 (quitting = idling). — `ruled` [W65, W101, W104 (surviving parts), W427]

**F2. Interruption yes, queue no.** The input box is always available. A message sent while a round runs is delivered at once as an interruption; nothing is held back and sent automatically after `user_turn`, because the player must always decide on the information and choices of that moment. Exceptions: `/compact` during a round is refused, and a message sent while the player must wait for compaction is refused (C08). How the cut works is in C09. — `ruled` [W241, W352]

### G. Characters in the scene

**G1. Available and present.** "Available" means not in a scene: any character not in a scene can receive messages. "Present" means the Narrator has actually brought the character into the scene; it is then unavailable. The engine never makes a character present by itself; an arrival is only a notice (C4). — `ruled` [W102, W181, W74 (surviving part), W261]

**G2. The Narrator cannot pull a character in from elsewhere.** The Narrator can bring in only a character that is at the scene's place: one the Scheduler placed there (a chance encounter, stated explicitly in the Narrator's context) or one that arrived there (C4). The Narrator's character-creation tool (`make_character`) can be used for a chance-encounter person and needs no consent. — `ruled` [W23, W71]

**G3. Present characters are information, not an order.** The Narrator receives every character currently at its place as information and is never required to make any of them take part; the prompt says so. — `ruled` [W33]

**G4. One scene tool sets the place and who is present.** The Narrator brings arriving characters into the scene with the scene tool, `set_scene`, which sets where the scene is and who is present. The Narrator's separate `move_character` tool is removed. — `ruled` [W261, W281, W287]

**G5. Presence first, then the turn.** A character is made present by `set_scene` before the Narrator gives it a turn; `character_turn` on a character that is not present is refused with that reason. From the moment the Narrator makes a character present, it is unavailable: Scheduler items for it (for example a meeting reminder) are suppressed — held, neither fired nor deleted — and record what caused the suppression. When the cause ends or is itself undone, the engine re-evaluates each held item and fires it only if its condition still holds; each occurrence fires at most once. — `ruled` [W383, W418] (when a `set_scene` can still be undone: M2)

**G6. Calling characters: ids and real names.** `character_turn` works for any character that exists in the engine, also one the player does not know yet; only a character that does not exist fails, with "create it first". Every character has an id, as short as possible, because names can collide; the registration tool takes a name field; `character_turn` results return id + name + content. The Narrator always addresses characters by id and real name (it created them, so it knows them) and never with "???"; the frontend shows "???" for characters the player does not know. — `ruled` [W288, W293, W296, W314]

**G7. A character at the player's place but outside the scene is no conflict.** Outside a scene the two have not met: neither knows where the other is, so a DM between them is normal. If the player finds the character in the scene, it is handled as usual. — `ruled` [W165]

**G8. What a scene character receives.** There is no per-call situation block. At each call a scene character first receives everything within its horizon from its joining up to the call; the history already shows who arrived and who left; characters have tools to query time and presence. A short hint, clearly labelled as a hint, is appended to a scene character's catch-up when it joins, after a compaction, and when since its last turn a character left or the place changed. It carries no time and no appointment line, and a large time gap does not trigger it (the character has the full context since joining). A setting for a hint every N speaking turns is designed in but not implemented in V1. — `ruled` [W222, W234 (surviving part), W282, W274]

**G9. After speaking, a character stays.** A character that has finished speaking stays in the scene and the turn returns to the Narrator. Scene characters answer through simple tools (the owner's leaning; details still to discuss). — `ruled` [W223, W63]

**G10. Arrival by map and reflections at an opening.** When the player arrives by map at a place with nobody there, the Narrator narrates the arrival at once; the old rule "if the player did nothing the scene is discarded" is retired. At an opening, only the called character waits for its own reflection, not all participants. — `ruled` [W259]

### H. Characters leaving

**H1. The Narrator may make a character leave — reasonably.** The Narrator makes characters leave with `set_scene` (a call whose place equals the current one changes only who is present; the old `character_leave` tool is merged into it). It is encouraged to hint the reason through the seed. V1 trade-off: the Narrator has some power over characters; it may force a leave but must do so reasonably. The tool description says so, and after the call the Narrator is reminded to handle it reasonably (wording to be researched). — `ruled` [W75, W233, W271]

**H2. A character's own leave is a leave request.** A scene character leaves with its normal leave tool; it does not need to know anything about task registration. Calling the leave tool is a **leave request** (离场请求): it ends the character's output for that turn and shows nothing in the frontend by itself (its spoken words, if any, show as usual). It is an attempt that goes to the Narrator, which must handle it in its very next call. By default the Narrator lets the character go: it narrates the exit and calls `set_scene` to remove it (presence-only: no consent window, but it waits for the reader, M2). It may block the leave only for an in-world physical reason (a locked door, the character is tied up), never because the plot wants the character to stay; the block reason goes into the character's next context. The engine refuses `user_turn` while a leave request is unhandled, with that reason. A leave request the player has read survives an interruption (the Narrator must still handle it); one the player has not read is dropped with the character's turn. A scene move may not carry along a character whose leave request is unhandled (refused with the reason). The leave's reflection starts when the exit `set_scene` is executed. Owner's draft hint (wording research): 「如果角色申请离开，而根据上下文角色没有受到任何限制，你必须使用set_scene工具允许角色离场」. Owner's design note: engine conflicts are handed to the Narrator, which turns them into the ups and downs of the story. — `agreed-draft` [D-A02-01, D61-T15, D61-V-leave-request, D61-S9.2-4, owner D58/D60 via D61, D81 P04]

**H3. After a skip, the Narrator decides who leaves.** After a time skip the Narrator decides with `set_scene` who leaves (not "everyone else leaves"). The player can skip at any time, also inside a scene, and the Narrator renders it. — `ruled` [W327]

### I. NPCs

**I1. The Narrator plays NPCs.** Main and non-main characters are distinguished. A person met through a chance encounter is a full character (the plot of getting to know a new person); an NPC serves the scene and is functional. The Narrator speaks for NPCs with a tool like the narration tool (name still open; `narrate_npc` was proposed, its name should contain "narration" to show its function); the frontend renders it as a default portrait (grey placeholder). The tool defines what an NPC is. NPCs have no names; an unimportant NPC is simply skipped. An NPC may have a style per scene (costume, workwear), which the frontend uses to save space. — `ruled` [W277, W287, W21 (surviving part)]

**I2. Promotion when the player asks the name.** When the player asks an NPC's name, the Narrator promotes it: it calls the character-creation tool and fills in what the context gives. That creation registers the character as known (the player asked its name), with no separate `character_register` call. — `ruled` [W277 (3), W287]

**I3. Where NPCs are recorded.** The public world documents record which people belong to a place descriptively and without names (for example "this bakery has a baker …"; V1 trade-off); sublocation documents hold objective information only, so an NPC entry is a job description. At compaction the history (tool calls included) shows whether someone was an NPC or a character; the Narrator's compaction records which registered NPCs the scene had, and may keep one short current-state line per NPC (no name) in the place documents; descriptions replace the old position numbers. — `ruled` [W277 (4), W287, W252, W21 (surviving part)]

**I4. NPC short memory is kept.** An unpromoted NPC has a short memory placed after the shared prefix, written by the Narrator's normal compaction. A memory file (the full memory structure) exists only after an NPC is promoted to a character. — `ruled` [W73, W198, W254; confirmed by owner D81 P12] *(primary in C03)*

**I5. The word "NPC" stays** in code and documents; the player never sees it. — `ruled` [W326]

**I6. A diagram of NPCs and characters.** To do (owner, 2026-10-25): a diagram of NPCs and characters; it was shown in the discussion. — `ruled` [R13-todo-NPC-diagram]

### J. Names: what the Narrator is told

**J1. The Narrator is told what a name means.** After every compaction and at the cold start the Narrator's context explains, truthfully: the engine recognises names; once the player has seen a character's real name in the scene (including in `narrate`), the engine registers the character as known; what "known" unlocks (private chat, group invitations, contacts) and that the player therefore needs to learn the real name; that the Narrator may lead the player to ask for names (clues, or suggestions in `user_turn`); that it can query the state and change it with a tool; that the state is irreversible within a world; and that, if the engine did not recognise a name, it may register an important character itself. Wording to be researched. — `ruled` [W311]

**J2. Registration notices.** The Narrator receives a notice after every automatic registration, and each character's known/unknown state appears in the present list and in tool results. A late registration notice is fine. A registration voided by a rewind is void together with its notice. — `ruled` [W319, W332]

**J3. Introductions.** The prompt says: if a character matters to the player, arrange an introduction in the story (rather than registering to unlock features); for an important character, either introduce its real full name right away or register it with the tool directly. The descriptor shown for an unknown character stays (it is not a registration). Exact wording later. — `ruled` [W321, W331]

**J4. `character_register` is the Narrator's tool**, used for what the engine cannot see (nicknames, titles, names given indirectly) and for important characters. For a hidden-identity character the Narrator or GM switches the character's auto-reveal off and registers it by hand at the reveal. — `ruled` [W267, W310, W330]

### K. Whispers

**K1. Whispers only through `/whisper`.** The frontend picks one present person; if the person does not exist or is not present, the command cannot be sent and the backend also rejects it. V1 whispers go to one person only, and characters cannot whisper to the player first. The command goes to the Narrator, whose first output must be the `whisper` call with no text before it; the engine checks this. Prose like "I whisper to X" is ordinary speech that everyone present hears. A whisper is in the horizon of the player, the Narrator and the chosen character only; a character's reply to a whisper is also a whisper. Because the Narrator writes no narration for the whisper itself, horizons stay separable. Afterwards the Narrator may decide by itself whether to describe the scene of the player whispering to someone (never its content); the default instructions do not mention it. — `ruled` [W42 (refined), W324]

**K2. Present characters get no DMs.** A DM to a character present in the player's scene is queued and received after it leaves. A present member of a group receives the group's messages only later and may answer or not (details in C04). — `ruled` [W42]

### L. Moves and the scene tool

**L1. Every move needs the player's consent.** Every change of position — also "next door, 1 minute" — is a move by `set_scene` and needs the player's approval in a consent window. A setting (Auto mode) may approve moves automatically; the move then counts as accepted when the player has read up to the call (M2). The window is worded as a journey, not as "confirm what I just said": the destination's name as the title and two neutral buttons (for example "Move to scene xxx · Go / Cancel"), even when the player proposed the move. It lists the appointments the trip would pass, as the `advance_time` window does. The input box stays available: typing counts as a refusal, and the result tells the Narrator clearly that the player has written possible changes, suggestions or adjustments in text (wording to be researched). — `ruled` [W368, W407, W20, W377, W329, W398 (1)]

**L2. One move window, also for extra time.** `set_scene` gets a clearly named extra-time field (for example `plus_advance` or `then_advance`; the name is to be researched) so that a move and a following time jump are one call, with no confirmation round trip. The player sees one move consent window; the frontend shows what changed: the travel time, the extra time and the commitments passed. — `agreed-draft` [D70-field, D81 P11]

**L3. Presence-only `set_scene`.** A `set_scene` to the same place, in which someone arrives or leaves, takes no time and needs no approval (it still waits for the reader, M2). — `ruled` [W376, W398 (2), W271]

**L4. Leaving inside the story.** Leaving inside the fiction is a `set_scene` whose present list holds only the player; there is no scene-ending tool. The characters who do not come along leave the scene and write their reflections; they are handed to the Scheduler and do not go home unless they have a destination of their own. The moving tool makes the Narrator dismiss characters who do not come along. Characters choosing their own destinations is not planned for V1. — `ruled` [W68, W14 (surviving part), TO-13]

**L5. Asking for the destination.** The Narrator asks only when the destination is unknown. The options are the place the current one is directly in, by its name; the places directly inside it, by name; home; and Other (free text). There is no "stay here" option. Destination input is free, with no forced choices; `user_turn` can offer functional options as well as text answers (for example "go to a new place"). — `ruled` [W13 (round 2), W69 (surviving parts)]

**L6. New input or a map press cancels a pending move.** New input while a move consent window is pending counts as declined, and the turn continues from the new input. If a consent window is pending when the player presses the map (the frontend confirms the player has seen it), the window counts as refused, and the result says why: "the player declined and may give a reason or instructions next". — `ruled` [W70, W279 (2), W307]

**L7. The map press.** A map press on a specified place is the player's move request and approval at once, sent to the Narrator as an instruction, because some characters may go along. The frontend reveals narration sentence by sentence; pressing the map interrupts at that sentence: what was shown counts, the rest is void, and the move starts from there. On the press the frontend at once plays the transition (fade to black, fade in) and switches the scene image. The Narrator must then immediately carry out the place change: until it calls `set_scene`, every other tool (`narrate`, `character_turn`, …) is refused; a soft hint tells it to call `set_scene` at once, set the present characters and dismiss characters who have nothing to do with the move; the tool says it may take along characters who, judged from the context, should go to this place together with the player. If the Narrator does not comply, the call is refused and it is told to call `set_scene`; if it keeps failing, an error is reported and the instruction retried (failed attempts dropped from the context). If it still fails, the engine executes the move itself, taking nobody along and making everyone else leave, so frontend and world agree; this counts as the input of a new round, and the previous round stays where the player last saw it. The map press and its `set_scene` are one action: a rewind cut between them voids the press, and the new world shows the old place. — `ruled` [W263, W270, W279 (1), W305, W368]

**L8. A travel option in `user_turn`.** `user_turn` may offer a travel option; the frontend shows the estimated duration. Pressing it is the player's move request and approval for that same place. In V1 the engine does not call `set_scene` itself: it tells the Narrator that the player chose to go to X and that it should call `set_scene` now. That `set_scene` shows no second consent window if it goes to that place (a different place needs the normal window); time counts from the press. Moves the Narrator starts itself keep the consent window. Who goes along is the Narrator's choice. — `ruled` [W404, W424, W373]

**L9. Map moves and time jumps go through the Narrator; a map leave is no compaction point.** The player's map moves and time jumps are tools sent to the Narrator, which renders the result. The Narrator does not compact for a map leave: it keeps its context and receives a notice that the characters left and the place changed, plus the new place's files. A character who appears again at the new place waits for its old reflection. — `ruled` [W166 (surviving part), W67 (surviving part)]

**L10. The 立即前往 press** *(restated from C05)*. Pressing 立即前往 ("go now") in a chat meeting consent window is the player's move request and approval for that place, like the `user_turn` travel option; a press while the Narrator narrates interrupts like a map press, and the Narrator may then only call `set_scene`. That `set_scene` carries the destination; the inviting character is part of the move (made present if its travel time has passed, else shown as on its way), and the engine refuses a call that leaves it out; the engine's own fallback also takes the inviter along. — `agreed-draft` [D-A06-01]

### M. Waiting for the reader

**M1. Generation stops at a tool that needs the player.** — `ruled` [W11, W412]

**M2. `set_scene` and the time tools wait for the reader.** (1) `set_scene` in every form (a move, bringing a character in, a leave) and every time tool (`advance_time` and every tool that moves time) wait for the reader. The Narrator calls the tool and its generation stops there. The engine returns the result only when the player has read up to the call and, where a consent window applies, approved it. In Auto mode a move is accepted when the player has read up to it; the frontend sends that signal. A presence-only `set_scene` needs no consent window but still waits. (2) At that moment, and at the fictional time of that moment, the effects happen: the move, presence, the leave, the leave's reflection, the Scheduler and chat changes. The result tells the Narrator the arrival time and the time spent, and the place's backdrop state. Nothing after the call is generated before the player has read it. (3) Hence moves, presence and leaves are never provisional: an interruption before the player reads up to the call means the call never returned and nothing it would have done happened; only a rewind can undo an executed `set_scene`, like any event. Reason (owner): avoid conflicts with the Scheduler and memory files, and complex, error-prone undo logic. (4) Timers start at acceptance (the approval click, or reading in Auto mode); time added by a move starts then. (5) A map press or a travel-option press is the approval; the `set_scene` that follows has nothing unread before it and returns at once. (6) A meeting counts as met when the `set_scene` that brings the character in is executed, not when it is generated. `narrate`, `character_turn` and query tools do not wait (C09). — `agreed-draft` [D-A04-03, D61-T1, FE-A04-03]

### N. `/system`

**N1. `/system`: the player's out-of-character line to the Narrator.** V1 has `/system` in a minimal form: inside a scene the player sends an out-of-character (OOC) line to the Narrator, for talking OOC and for corrections (place revisions, image changes). It may ask the Narrator for any of its tools. It is sent in the user role. The stable prefix carries one line saying what a `/system` message is and that it is the player's own instruction, so that the model recognises it as the player's own out-of-character instruction (wording: research). What follows `/system` is binding for the Narrator, but technically a soft instruction in V1, enforced by no engine check. It overrides the Narrator's in-story choices (for example a way to a meeting the Narrator has blocked). The frontend marks it as OOC and explains it the first time. "Stop generation" behaves like an interruption. The D61 text adds that the message sits inside an engine frame the player's text cannot forge, with a test; that part is not owner-stated (see Conflicts, X1). — `agreed-draft` [D-A07-01, D61-V-system, D61-T23, W353 (part)]

### O. Tasks in scenes (the Narrator's side)

**O1. The Narrator registers and voids tasks in scenes** *(restated from C05)*. In V1 the task system holds appointments only (the player invites a character, or a character invites the player). In a scene, only the Narrator registers a task, from the context, and only when the character and the player have 100 % agreed; it may void a task only when both have 100 % called it off; its skill text must say "100 % certain". Both need the player's consent window (Auto mode counts as accepted on read). In chat, characters register tasks. Characters in scenes have no task tool and need not know that tasks are registered; registered tasks are still sent to them. Only the Narrator voids tasks in scenes. — `agreed-draft` [D69-narrator-task-tool, D70-T1, D70-T2, D71-V1, D71-V2, D67-D, D81 P04]

**O2. A reminder at a leave; a miss is accepted in V1.** When `set_scene` makes a character leave, its tool result carries a hint to the Narrator to register any meeting the two agreed. If the Narrator does not notice, that is accepted in V1. — `agreed-draft` [D69-C-nudge, D69 source C]

### P. Places, the map and pictures (the Narrator's side)

**P1. The Narrator looks at map pictures when placing a place.** The Narrator itself looks at the map pictures when it places a new place; the pictures stay in its context, and compaction handles the size. How the picture looks (labelled buildings vs numbered tiles) is for the map design. — `agreed-draft` [A05-C03-s1]

**P2. No refuse tool at the map press** *(restated from C07)*. The Narrator always calls `set_scene` to the pressed place. If the place is closed or does not admit strangers, the player is at that place and the Narrator narrates it truthfully (closed, empty, no entry) and may offer moves through `user_turn`. V1 has no opening-hours data; the prompt says that time changes a place's nature (wording: research). — `agreed-draft` [D-A05-S12]

**P3. Sublocation depth and listing** *(restated from C07)*. The Narrator is told that sublocations can contain each other and need not nest deeply. Sublocation depth is a setting (default 3; the site is level 0). The place-creation tool refuses a sublocation deeper than the setting allows, checking the setting's latest value, and suggests a shallower parent or plain narration; existing deeper places stay. On entering a site, all its sublocations are listed; the Narrator can look at the area first, then the site, and inside the site its sublocations. — `agreed-draft` [D81 A03, D82 item 4, D83]

**P4. The Narrator chooses backdrops** *(restated from C07)*: there is no separate decider; the engine tells it truthfully the place's current image, "no image yet" or "generation off", and the available images; a new-image request must state what is missing and what to generate. — `agreed-draft` [D-A05-B02, D62-N6]

**P5. The Narrator must be a vision model** *(restated from C11)*: a model that cannot read pictures is refused for the Narrator. — `agreed-draft` [D-A05-S11 (4), A05-C03-s2, SET-vision]

### Q. Compaction and disabling (the Narrator's side)

**Q1. Background compaction sends the Narrator no reminder** *(restated from C08)*. Compaction starts automatically in the background at the warning threshold; the Narrator gets no compaction reminder; at Ready the new context replaces the old. — `agreed-draft` [D75-auto-start, D76]

**Q2. The Narrator re-checks a pending disable at Ready.** Disabling a character means it has died in the story (not a temporary disappearance the plot will bring back). In V1 only compaction decides a disable, when the death is confirmed, and only if the setting allowing it is on (default off). Because the story continues between the moment the compaction starts (Started) and the moment its result takes effect (Ready), the Narrator re-checks a pending disable at Ready against what happened in between. It is offered the tool for this only when a disable is pending; otherwise the tool is not offered. (The Narrator's own resolution of the check — confirm, cancel, or no answer keeps the character — was the recommendation on record that the owner accepted with "好".) — `agreed-draft` [D81 P15, D84 item 2, D85]

## Cross-references (items whose primary home is elsewhere)

| Component | Items and what they say for the Narrator |
|---|---|
| C01 | W115 (direction: the Narrator sets the pace, tool results and frontend interactions go to it); W171 (everything fed to the Narrator is true and objective, plugins included); W181 (align names before coding); R13-noted-wave4 (the wave-4 test does not decide single vs multi agent); C.2-deferred (music, first-entry prompt, directive tool, player goals, breathing room deferred) |
| C03 | W26, W73, W198, W254 (NPC short memory; promotion); W255, W310, W316, W318, W330, W331 (known/unknown, automatic name recognition only while present, player input never registers, auto-reveal switch, "new contact"); W288 (character ids); W419 (a leave's reflection starts when read, now at execution, M2); D-A02-02 and D61-T16 (reflection first: a bring-in of a reflecting character waits silently); D70-T1 (no task tool for characters in scenes); W439-consider-split (speech/action split, under consideration) |
| C04 | W113, W190 (chat-to-scene handoff assembled when the character actually enters); D-A06-16 (no blocking approvals in chat; Auto mode = the Narrator harness's Auto switch); D-A06-11 (W439's free-text rule applies to chat characters) |
| C05 | W272, W284, W378 (meeting reminders and arrivals; notices survive interruptions); D-A06-01 (立即前往 press), D-A06-07 (old "no Narrator tasks", replaced), D-A06-20 (cancel at leave, replaced for scenes by D81 P04), D-A06-26, D-A06-28, D-A06-29 (meeting time, same-site window, calendar notices), D41-§3.3 (a chat 立即前往 press while a Narrator window is pending), D61-Q2/D62-Q2 (hold the meeting-time registration while a bring-in waits to be read), D62-Q1, D62-Q6 (the prompt teaches the Narrator its role and to create a place before calling characters), D69-appointments-only, D69-narrator-task-tool, D70-T2, D71-V1, D71-V2 |
| C06 | W11, W247, W248, W268 (`advance_time`: no 24-hour cap, the player must allow it, its window lists commitments passed, every result lists tasks in the next 48 hours as hints); W56/W327; W366, W369 (replaced); W373 (added time from the approval); W394 (no `query_time` needed before `advance_time`; results state from and to); W425 (sleep deadline); D65-RT-63 |
| C07 | W57 (creating places is the Narrator's job); D-A05-S02, S05, S06, S09, S10, S11, S12 (place model, site tool, place revisions via `/system`, sublocation criterion, streets, map positions, map entry); D-A05-B02, B04, B05 (backdrops); A05-C01-s1, A05-C02-s3, A05-C15; SP23-Q5, SP23-rec-test, SP23-rec-tools; SP24-Q3, SP24-Q6, SP24-rec-missing-guard; SP25-rec-narrow-captions; D61-R6, D61-R9, D61-S9.2-3; D62-N6, D62-Q9; D64-rec-street-position; D5x-record-6.6-map-expansion; owner D50/D51 refuse-tool texts (replaced) |
| C08 | W338, W353 (the Narrator's "compact here" suggestion window, replaced in part by background compaction); W339, W342, W345; D61-R1 (compaction wording for world facts); D75-auto-start |
| C09 | W228, W260, W283, W286, W292, W294, W305, W360 (interruption cut, provisional output, the Narrator's context after a rewind); D-A04-04 (presentation content does not wait; interruption-context invariant); D61-T2, D61-T4; D65-RT-56; C-27 |
| C10 | W415 (`tutorial_seed`); D63-coldstart-conflicts (cold start creates deliberately conflicting goals); round-4-note-tutorial; D66-PC-09, D66-R-5 (plugin text and tool arrays must keep the prompt prefix byte-stable) |
| C11 | W128, W258 (what is sent back to the model); W314, W336; W427, W429 (quitting, generation failures); A05-C01-note, A05-C03-s2, FE-A07-02, SET-vision (vision Narrator); SET-auto; D39-owner-note-1; D63-user-turn-display, D67-F (suggestions shown only when the turn ended and the last sentence was read; disabling `user_turn` only hides them); FE-A04-03, FE-A07-01 |
| C12 | W231, W307 (refusals as interruptions, one form for all tools); C-32 (final naming, settled as `character_turn`); C.2-wording (forced-leave reminder, passage-of-time hint wording) |

## History

| Superseded item | Replaced by | Whole / part | Note |
|---|---|---|---|
| W13 (first option list) | W13 round 2, W69, D-A05-S01, D-A05-S02 | part | Named parent and children, home, Other; no "stay here"; "main place" became "site". |
| W14 | W151, W251 | part | World Agent removed; no "stay here" flow. |
| W19 | W368, D-A05-S01 | part | Every move needs consent, also inside a site. |
| W21 | W151, W252, W277 | part | NPCs played by the Narrator; compaction records a scene's NPCs. |
| W36 | W151 (W252) | part | V2 player choices go to the GM, not the World Agent. |
| W37 | W325 | part | Chapter seed gone; no chapters. |
| W38 | W98 | part | Full scene is the only behaviour; no test branch. |
| W42 | W42 (refined) | part | Whispers only via `/whisper`; prose is ordinary speech. |
| W54 | W125, A01-C05 | part | Handoff reason goes to the Narrator and the character. |
| W65 | W104, W427 | part | Message never resent; quitting = idling. |
| W67 | W263, W270 | part | A map press is an instruction to the Narrator, not an instant move. |
| W69 | D-A05-S01, D-A05-S02 | part | Place vocabulary (site, sublocation). |
| W74 | W102, W181, W261 | part | Available = not in a scene; arrivals are notices only. |
| W75 | W271 | part | `character_leave` merged into `set_scene`. |
| W76 | W294 | part | Interruption cut defined. |
| W101 | W427 | part | Interrupted close replaced by quitting = idling. |
| W104 | W427 | part | Same; "sent is sent" stands. |
| W166 | W264 | part | Meeting parts moved to the meeting rules. |
| W178 | W214, W220, W325 | part | No per-turn dynamic part; no chapters. |
| W215 | D-A02-01 | part | Own leave = leave request handled by the Narrator. |
| W221 | W386 | part | Gap refresher merged into one time check. |
| W227 | W386 | part | Ledger-actor rule replaced by "last known time". |
| W233 | W271 | part | Tool name only; "reasonable" stays. |
| W234 | W282 | part | Large time gap does not trigger the hint. |
| W262 | W269 | part | Notice rounds refined. |
| W279 | D-A06-01 (3) | part | Engine fallback takes the 立即前往 inviter along. |
| W328 | W333 | part | Engine ends a failed round (no void and redo). |
| W334 | W335 | part | Plot status goes into refreshers. |
| W368 | D-A06-16 (2), D-A04-03 (1) | part | Auto-approve = Auto mode, accepted on read; the call waits for the reader. |
| W376 | D-A04-03 (1) | part | Still no consent window, but it waits for the reader. |
| W383 | W418, D-A04-03 (3) | part | "Suppressed", not "voided"; only a rewind undoes an executed `set_scene`. |
| W390 | D-A04-02 (6) | part | The index names this replacement; which sentence it replaces is unclear (Conflicts, X5). |
| W398 | W404 | part | Point 3 (travel field) became the `user_turn` travel option. |
| W404 | D-A06-01 | part | Extended to the 立即前往 press. |
| W407 | D-A06-16 (2), D-A04-03 (1) | part | Accepted on read, not "clicked when revealed". |
| W412 | D-A04-03 (1) | part (extended) | Also presence-only `set_scene` and every time tool. |
| W424 | D-A06-01 | part | Extended to the 立即前往 press. |
| W439 | D-A06-11 | part (extended) | Free-text rule extended to chat characters. |
| D67-C (nudge when "agreed") | D69-narrator-task-tool, D70-T2 | part | The Narrator registers; the hint comes in the leave's `set_scene` result. |
| D69-merge-setscene-time (confirmation round trip) | D70-field | whole | A named extra-time field, no round trip. |
| B-04 | W251 | whole | "Stay here" flow gone. |
| B-08 | W278 | whole | Player's point of view. |
| B-09 | W325 | whole | No chapters. |
| B-18 | W261 | whole | Arrival is a notice; the Narrator brings it in. |
| C-23 | W282 | whole | No time-gap trigger. |
| C-28 | W233, D-A02-01 | whole | Forced leave allowed, reasonably; own leave is a request. |
| C-33 | W325, W334, W335 | part | Narrative plans kept by tool results, prefix and refreshers. |
| Owner D58 "旁白必须允许" | D60 item 2 (D-A02-01 (2)) | part | Default let go; block only for in-world physical reasons. |
| D-A06-20 cancel tool at a scene leave *(added while writing)* | D81 P04 | part | In scenes only the Narrator voids; characters use their normal leave tool. |
| W338, W353 Narrator's compaction suggestion *(added; primary C08)* | D75-auto-start, D76-Q6 | part | Background compaction; no reminder to the Narrator. |
| W67 "it still receives the context warning" *(added)* | D75-auto-start | part (proposed, see X3) | No compaction reminder under background compaction. |

## Open questions

1. **Retire the old scene-opening tool.** Research and retire `startscene`; compaction design for the cold-start scene. Asked in the walkthrough to-do list; no answer recorded. [C.2-todos-C02, W178]
2. **Special scene pictures vs theme images.** The owner noted that time-band backdrop changes are automatic (the Narrator gets only a notice), a scene change by the move tool switches the frontend automatically, and the Narrator's picture tool is the "special scene" tool in which the foreground characters' art blends into the background. Still asked: whether the compaction-time theme images and the special scene pictures are one tool. No recommendation on record. [A05-C13-s2]
3. **The plan-update tool.** A7 says the Narrator updates its plan "with a tool", and the old question whether narrative rhythm becomes a tool the model calls was answered only in part. Asked: the tool's name, fields and when it is offered. No recommendation on record. [W50, W334, C-33]
4. **The NPC speech tool's name.** `narrate_npc` was proposed; the owner noted that everyone is in a sense an NPC. The word "NPC" itself stays (I5). [W287, W277]
5. **Scene characters answer through simple tools** — owner's leaning, "to be discussed"; with the open speech/action split (W439-consider-split, C03). [W63, C-02]
6. **Reminding the Narrator of scene changes.** After V1 play-testing, consider reminding the Narrator of scene changes at each player message, or placing the scene tool call at the very start of a round, because some models forget. [W287]
7. **Legacy item REG-S-15.** An older decision: the Narrator treats the player like a normal character — "let A be here" does not bring A in; the player invites by message; the Narrator may trigger a frontend reminder. The owner accepted the recommendation for all 18 legacy items (D81, "我没说到的都按推荐"), but the recommendation for this item is not on record. Asked: keep, research, later version, or void? My recommendation: keep; it matches G2 and the meeting rules. [unclassified.md REG-S-15, D81]
8. **Which "location" lets the Narrator bring a character in.** See Conflicts X4. [W23, D-A06-17 (5)]

## Research items

- How to implement "available" vs "present" in code; the NPC-name hint idea (probably obsolete since NPCs are played by the Narrator and names are recognised by the engine). [C.2-research-C02]
- A Narrator prompt line saying that time changes a place's nature (open, closed, empty). [D61-R2]
- A field or hint on leave requests, and how the Narrator records a block so the engine can tell "blocked" from "forgotten"; owner's draft hint. [D61-R3]
- The stable-prefix line for `/system` in the user role, so that the model recognises it as the player's own out-of-character instruction. [D61-R7]
- The name of `set_scene`'s extra-time field (`plus_advance`, `then_advance`, …). [D70-field]
- A uniform rule for when a tool is offered (many tools depend on conditions, such as the disable re-check of Q2); owner's own research item. [D85]
- How to describe geography to the Narrator, which may also view the rendered map; owner's own research item. [D83]
- Wording items named in the decisions above: forced-leave reminder (H1), passage-of-time hint (B4), what a name means (J1), introductions (J3), typed-refusal result (L1). [W233, W244, W311, W321, W329; C.2-wording in C12]

## Conflicts found while writing

- **X1 — `/system`'s unforgeable frame is not owner-stated.** Ids: D-A07-01 (2), D61-T23, owner D48 (「那就放USER位置。」). D61 adds an engine frame "the player's text cannot forge" and a test for it; the owner only said "put it in the user role". *My recommendation:* keep the frame as an implementation guard (it is a security measure, research checklist point 5), label it so, and confirm with the owner. Already listed as A02 in `conflicts-found.md`.
- **X2 — "Must not steer what a character says" vs steering through the seed.** Ids: W439 (2) vs W37/W54/W75 (A5). W439 says the Narrator must not alter, restate or steer what a character says; A5 says the Narrator steers characters through the seed. Example: the Narrator calls Mia with seed "she wants to change the subject"; is that steering her words? *My recommendation:* read W439 as forbidding any change to a reply after the character produced it; the seed is a suggestion before the call and stays allowed. Confirm the wording with the owner.
- **X3 — Map leave "still receives the context warning" vs background compaction.** Ids: W67 (surviving part, L9) vs D75-auto-start / D76-Q6 (no compaction reminder to the Narrator). Example: the player leaves by map at 125K tokens; W67 says the Narrator still gets the warning, D75 says no reminder exists. *My recommendation:* drop the warning clause; C08 should state it.
- **X4 — "At the current location" vs "at the same site".** Ids: W23/W71 (G2: the Narrator may bring in only a character at the scene's location) vs D-A06-17 (5) / D-A06-28 (a meeting character registered somewhere in the same site is brought into the scene's own place with a presence-only `set_scene`). Example: the scene is in classroom 3A; Mia arrives at the school's gate (same site). Under a strict reading of G2 she is not at the scene's place. *My recommendation:* define "at the scene's place" for bringing in as "in the same site", and say whether this also holds for Scheduler chance encounters. Ask the owner.
- **X5 — W390's replacement is unclear.** The index says W390 is superseded in part by D-A04-02 (6) ("no prompt ever sees a pause"), but W390 says nothing about pauses; the nearest sentence is W386 (3)'s "nothing is sent while the player is away". *My recommendation:* the cross-check verifies the index entry; C3 is written in full until then.
- **X6 — A conditional tool vs a fixed tool list.** Ids: D85 (offer the disable re-check tool only when a disable is pending) vs W280 (the tool list stays fixed within a session; tool changes take effect at the next compaction, for the prompt cache) and D-A06-25 (tool-list changes at a call or session boundary). Example: a disable becomes pending at Ready; adding the tool mid-session would break W280. *My recommendation:* Ready is itself a context boundary (the compacted context starts there), so the tool can join the list at the Ready swap and stay until the next compaction, refusing with a reason once the check is done; feed this case into the owner's research on conditional tools (D85).
- **X7 — W439's list of what the player sees omits NPC lines.** Ids: W439 (1)–(3) vs W277 (2) (NPC speech through a separate narration-like tool, rendered with a default portrait). Example: the baker answers the player; it is neither `narrate`, nor a character's reply, nor an attempt. *My recommendation:* add NPC lines as a fourth item to D1's list in the next version.
