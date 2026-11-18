# C11 — Settings, models and frontend (version 1)

Written 2026-11-03 (phase 2 of the component reorganisation, D86). Source index: `components/_index/classification.md` § C11 (131 rows) and its secondary list (152 ids), plus the owner answers D81–D85 and the matching lines of the decision log. This file is the baseline of past decisions for this component. New owner decisions go first into `C11-settings-models-frontend.draft.md` and are merged later as version 2; this file is never edited.

Paths in brackets are relative to `docs/design-history/`. "rulings" = the rulings record (frozen; its §1–12 body is stale since round 37, so the text below follows the newest source). "D61" = the D61 consolidation of A06 sites, backdrops and meetings. "FE" = the frontend notes. "SET" = the settings register.

## Purpose

This component covers three things the player touches directly: the **in-app settings** (what a setting is, when a change takes effect, what is stored, what a rewind does to settings, and the list of settings with their defaults); the **models** (which model runs which role, the vision requirement, how thinking and model switches are handled); and the **frontend** (the app window, tabs, quitting, failures, the clock display, chat ticks and alerts, the task list and notifications, the map's site preview and backdrops, the Gamebook, and the wording rules). Engine behaviour behind a frontend item lives in the component named next to it.

**Related components:** [C01 principles](C01-principles.v1.md) (append-only, horizon) · [C02 Narrator](C02-narrator.v1.md) (what the Narrator shows, `user_turn`, `/system`, Auto for moves) · [C03 characters](C03-characters.v1.md) (disabling, personality lock, contacts) · [C04 chat](C04-chat.v1.md) (DMs, groups, consent windows in chat, check-ins) · [C05 tasks and Scheduler](C05-tasks-scheduler.v1.md) (meeting times, reminders, expiry) · [C06 time](C06-time.v1.md) (clock, idle pause, flow rate) · [C07 map and places](C07-map-places.v1.md) (map entry, backdrops, sublocation depth) · [C08 compaction](C08-compaction.v1.md) (per-model trigger, Gamebook updates) · [C09 rewind and interruption](C09-rewind-interruption.v1.md) (settings at a rewind, quitting, provisional content) · [C10 GM, MCP, plugins, world creation](C10-gm-mcp-plugins-world.v1.md) (Auto switches, plugin consent, plugin folders) · [C12 tool design rules](C12-tool-design-rules.v1.md) (fixed tool list, conditional tools).

## Terms used here

- **Setting:** a value the player can change inside the app. In the owner's answers the word "ENV" means such an in-app setting, not an operating-system environment variable.
- **Hot change:** a setting change that takes effect while the world runs, without a restart.
- **Stored value:** a value computed from a setting (a deadline, an expiry time, a notification time) and saved with the item it belongs to.
- **Role (model role):** one job a model does: the Narrator, characters, the map agent, the rewind-summary agent, and so on.
- **Vision model:** a model that accepts pictures as input.
- **Consent window:** a frontend prompt that waits for the player to agree or decline. The owner rule (D82) is to never call these "cards". Older ids below say "card"; the text says consent window.
- **The three meeting consent windows** (shown in chat when a character proposes a meeting): **"she comes to you"** (她来找你; the character travels to the player's current place; formerly the "same-address card"), **立即前往** ("go now"; the player goes to the character's place now), **添加到任务** ("add to tasks"; a meeting at a later time). Each becomes a task when accepted.
- **Alert bar:** the strip at the top of a conversation that an unanswered meeting consent window turns into.
- **Ticks:** the delivery marks under a player message (one tick, grey double ticks, blue double ticks, failure mark).
- **Auto:** a per-harness switch with which the engine accepts that harness's consent requests by itself once the player has read up to them.
- **SSE:** the server-sent event stream through which the server pushes state to the frontend.
- **Fictional time / real time:** time in the story vs time on the player's clock. V1 is designed for a flow rate of 1 (one fictional minute per real minute).

## Current decisions

### A. Settings: general rules

**A1. Settings live in the app; secrets stay in environment variables.** Every value the owner called "ENV" is a setting the player can change in the app. Real secrets (API keys and similar) stay in operating-system environment variables, read in one place only (`boundary/config/env.ts`). This needs a settings layer and a settings page in the frontend. `agreed-draft` (D-A06-25 (1), (6); SET-hot-rule, SET l.3; OPEN-12 surviving part; D61 §2.1 l.66-67)

**A2. One global default, each world may override.** A setting has one global default, and each world can adjust it; the frontend settings design has room for that. This applies to the flow rate and by default to the other adjustable values. The documentation must say which settings and files are global and which are per world (not yet written; see Open questions). `ruled` (W87 surviving part, W12; rulings §11.1 l.480)

**A3. Hot change wherever safe.** A setting changes while the world runs wherever the engine can apply it safely. A setting that only changes the engine's checks or a tool's results applies at once; where a model needs to know the setting's state, the state is stated in the dynamic part of its prompt (the part after the cached, unchanging prefix). A setting that changes a character's (or the Narrator's) tool list takes effect at that agent's next call, or at its next session boundary if a change in the middle of a session would break the byte-stable prompt prefix. `agreed-draft` (D-A06-25 (2); SET-hot-rule; W280 part; see conflict K5)

**A4. Values derived from a setting are stored with their item.** A value derived from a setting — a deadline, an expiry time, a notification time, a window's end — is computed when its item is created or its window starts, and stored with that item. A later change of the setting applies only to items computed after the change; items already stored keep their value ("content carries the settings of its time", owner). The code must have a test that a stored deadline or expiry does not move when the setting changes later. `agreed-draft` (D-A06-25 (3); SET-stored-values, SET l.42; D61-T7; owner D53 M2)

**A5. Settings are not rewound.** Settings, including the flow rate, the idle pause, the gap threshold and per-world overrides, are not rewound: after a rewind they stay as they are now. A setting change never alters facts that happened before it. After a rewind, items that exist at the landing point keep their stored values; items computed anew in the new line use the settings current then. At a rewind the engine checks everything model-related and builds from the world state at the target plus the current configuration. `ruled` (W265, W276, W363, W364 (4); D-A06-25 (4))

**A6. Dependent settings are available only while their parent switch is on.** A setting whose meaning depends on another switch can be changed only while that switch is on; the settings page greys it out otherwise. Example: the check-in pause threshold and "characters must write when asked" both need "the engine asks characters to write to you" switched on. `agreed-draft` (D-A06-25 (5); FE-A06-49)

**A7. The engine enforces a minimum and a maximum for adjustable settings.** Every adjustable number has a range that the engine checks; values outside it are refused. Only some ranges are decided (see the register in B and the open question on ranges). `agreed-draft` (owner D62 Q8 "引擎能够允许一个最大数吗", D63 context; SET-ranges partly)

**A8. The settings page.** It lists every setting with a plain help text. Settings that depend on another switch are greyed out while that switch is off (A6). The coming-up lead time and the idle-pause minutes are adjustable. The meeting wait is listed. The help text says that a change applies to items scheduled after it (A4). The "she comes to you" expiry is listed with a short "keep the default" advice (e.g. 「建议保持默认。…」, final text in the i18n catalogue), and its help text states the real length at the current flow rate. `agreed-draft` (FE-A06-49, FE-A06-38; owner D49, R5-4)

### B. The settings register

All defaults below are decided unless the status says otherwise. "Fict." = fictional minutes. "Primary" = the component that owns the rule behind the setting. The register follows SET and D61 §4 with all later owner answers applied.

| Setting | Default | Range / depends on | Status | Primary | Sources |
|---|---|---|---|---|---|
| Characters must reply to every message (the same switch as "characters may stay silent", seen from the other side) | off (silence allowed) | on/off | agreed-draft | C04 | D-A06-10; SET-silent; FE-A06-27 |
| The engine asks characters to write to you from time to time (check-in prompts) | on | on/off; parent of the next three | agreed-draft | C04 | D-A06-15 (3); SET-checkin-on |
| Check-in cadence (interval between check-in prompts; code name `WELTARI_CRON_DM_GAME_MINUTES` until renamed) | existing value | only while check-ins are on | ruled (existing) | C05 | SET-checkin-cadence |
| Characters must write when asked (no silent check-in) | off | only while check-ins are on | agreed-draft | C04 | D-A06-15 (3); SET-checkin-force |
| Check-in pause after N unanswered check-in DMs in a row (until the player writes in that DM) | N = 3 | minimum 1; maximum not decided; only while check-ins are on | agreed-draft | C04 | D-A06-15 (4); SET-checkin-pause |
| Group chat round cap (rounds of replies per player message) | 2 | hard maximum 20; the input refuses more | agreed-draft | C04 | D-A06-23; SET-group-cap; FE-A06-18 |
| Characters may query details of older scenes | off | on/off | agreed-draft | C03 | D-A06-18; SET-query-older |
| Expiry of an unanswered 立即前往 / 添加到任务 consent window | 2 fict. hours | not decided | agreed-draft | C04 | D-A06-02; SET-card-expiry; FE-A06-33 |
| Expiry of an unanswered "she comes to you" consent window (also expires at once when the player leaves that site) | 5 fict. min | not decided; settings page advises keeping it | agreed-draft | C04 | FE-A06-37, FE-A06-38; SET-sameaddr-expiry |
| Meeting wait: one setting for both the reminder-and-expiry after the meeting time and the length of the same-site meeting window | 30 fict. min | not decided (D61 recommendation 10–120, not confirmed) | agreed-draft | C05 | owner D62 Q3; SET-meeting-wait, SET-window; D-A06-19, D-A06-28 |
| Coming-up lead time (when the "coming up" notification appears before a 添加到任务 meeting) | 30 fict. min | maximum 1 year; minimum not decided | agreed-draft | C05 | owner D49, D63 Q8; the decision log of 2026-11-02, "D78 done" line; see conflict K1 |
| Idle pause (the world pauses after N real minutes without activity) | 5 real min | not decided (D61 recommendation 1–60, not confirmed) | ruled (default), agreed-draft (adjustable) | C06 | W391, D-A04-02; SET-idle |
| Flow rate | 1× | V1 designed for 1× | ruled | C06 | W384; SET-flow-rate |
| Narrator Auto switch (accepts on reading: moves, in-scene task consent windows, new image generation) | existing | on/off | ruled | C02 | W368/W407, D-A06-16 (2), D67 D, D67 E; SET-auto |
| Backdrop generation (off → no new images; existing images stay usable; places without an image show DEFAULT) | on | on/off; when on, each new image is asked about in a consent window unless Narrator Auto is on | agreed-draft | C07 | owner D62 Q4, D63, D67 E; SET-generation; see conflict K2 |
| A new image for each time band, generated on first encounter (off → the day image only) | on | on/off | agreed-draft | C07 | D-A05-B03; SET-bands |
| Site uses one general image (an uploaded site image serves all its inner places; off → new inner places are generated from the upload) | off | on/off, one global switch | agreed-draft | C07 | D-A05-B05; SET-site-general-image |
| Image spending cap | none in V1 | — (the render shows the price) | agreed-draft | C07 | owner D62 Q9 |
| Narrator model (constraint) | — | vision models only | agreed-draft | C02 | D-A05-S11 (4); SET-vision |
| Sublocation depth (how many levels of places may nest under a site; the site itself is level 0) | 3 | not decided; the place tool checks the latest value | agreed-draft | C07 | owner D81 A03, D82 item 4, D83 |
| Compaction may disable characters (record a confirmed in-story death as "disabled") | off | on/off | agreed-draft | C03 / C08 | owner D81 P15 |
| Personality lock (reflection cannot change a character's personality) | off | on/off; must be tested | ruled | C03 | W265, W199, REQ-09 |
| Recent-messages window (one value for chat start, restart, missed messages, catch-up, scene entry, chat-to-scene handoff) and "max read at once" | 20 and 100 | — | ruled in part | C04 | W146 (part superseded by D-A06-21) |
| Time hints to the Narrator: small hint and large refresher, each switchable | on | on/off each | ruled | C02 | W410 |
| Rewind-summary agent's model | DeepSeek V4.1 Flash 1017 | any model | ruled | C09 | W354 |

### C. Models

**C1. Models are the player's choice, per role.** There is no built-in default model. On first launch, before any world exists, the player configures the API provider and picks a model for each role; the frontend explains what each model does and how to choose. A default chosen on a (future) frontend world page never overrides a world's own model choice. Tests use Opus 5.5 by default, and Opus 5.5 is the recommended model. `ruled` (W92, W95 surviving parts; rulings §11.2 l.486; narrowed by C2 and C3)

**C2. The Narrator must be a vision model.** The Narrator places new places by picking buildings from a text list plus a map picture labelled with the buildings' names, so it must read pictures. At first launch a model that cannot read pictures is refused for the Narrator (not just warned about), and the Narrator model picker offers only vision-capable models. V2 will likely refuse too, since by then every model is expected to read pictures (owner). `agreed-draft` (D-A05-S11 (4); A05-C01-note; A05-C03-s2; FE-A07-02; SET-vision; owner D53 S2)

**C3. The map agent is its own role in the model list.** The first-launch model list has a separate role for the map agent, and its model must read pictures. How the map work is split into agents (planner, area agents, painter) is decided with the map design (owner D81 B02). `agreed-draft` (A05-C02-s2; C-07 part)

**C4. A per-model profile drives the compaction trigger.** Each model has a profile: context window, quality cap, output reserve including thinking, token-counting mode, injection budget. The compaction trigger is computed from the selected model's profile before every call. `ruled` (REQ-04, W150; rulings §5.1 l.271; detail in C08)

**C5. Thinking is kept and sent back exactly as produced.** The engine always uses tools (the end-of-turn summary is mandatory), so it keeps all of a model's thinking, following each model's trained default (some providers require it with tools), and accepts the more frequent compaction this causes. What is sent back to the model is exactly what it produced before, so the prompt cache holds and the chain of thought is not broken. A readable summary of the thinking may exist only for developer mode. Thinking is never shown to the player; the frontend shows only tool output (the narration tool in scenes); developer mode shows everything, thinking included. An interrupted step is never replayed but re-run. OpenAI-compatible providers must be supported later. `ruled` (W258; W128 surviving points (1), (3), (5); B-21; rulings §9 l.443, §13 l.935)

**C6. Switching models inside a world is allowed.** The engine sends everything the new model can accept and restores as much context as possible; if the new model cannot accept the old thinking, it falls back to history without thinking (dropping the old thinking and rebuilding the cache once), and the frontend warns the player. If the new model's window is smaller, the engine compacts at once. The code has a check point for this. `ruled` (W275, W276, W128 point (4), REQ-14; rulings §13 l.976-977)

### D. The app window: packaging, tabs, quitting, failures

**D1. Desktop packaging is an open architecture question.** The owner wants V1 to feel like a game: download, double-click, play (for example a Tauri executable). This reopens the stack decision's packaging row; research R10 compares Tauri with a Node sidecar, Electron, and an archive with a launcher. `ruled` as an open question (W105; rulings §11.3 l.490; see Open questions)

**D2. Memory budget for a local desktop run: 512 MB.** `ruled` (W107; rulings §11.3 l.491)

**D3. One active tab, held by the server.** (1) The server holds the controller lease; commands from other tabs are refused; there is no live sync between tabs. (2) The newest tab takes over automatically; the old tab offers "use here". (3) Inactive tabs show a static notice only. (4) After a reload or a brief disconnect there is a short grace period (a few seconds, set by the architecture) before "app closed ⇒ stop generation"; a takeover is not a disconnect. (5) Wiki, map and feed pages opened in a new tab are view-only. (6) The unsent input moves with the takeover; a send refused in a displaced tab is kept as a draft. (8) A takeover is not recorded in the ledger, only in diagnostics. (9) Several worlds in parallel tabs: not in V1. `ruled` (W106, W107; rulings §11.3 l.492)

**D4. Quitting = pausing at that point.** A proper exit — the frontend's quit, closing the app window, or closing the browser tab (the browser shows a leave prompt) — pauses the world like an idle pause; nothing else changes. Quitting offers **exit to main menu** or **exit to desktop**. If the program is still running, only the **one model call in flight** is finished and stored; tool calls it requested are not executed and no new call starts; the clock keeps running until that call ends, then pauses; the window shows 「正在退出…」. DM turns in flight are treated the same way. Generated but unread content is kept and revealed normally on return, from the sentence where the player stopped. On return the engine first executes the stored pending tool calls, then continues the run. If the program is gone (crash, kill), the call in flight is discarded and redone on return. Every pause and resume is a durable ledger event. **Coding check (owner):** the resume path must be specifically tested — pending tool calls after a quit run exactly once, in order, and the run continues as if uninterrupted. For a remote server with a local frontend (V2, if built), quitting = the idle pause or an explicit quit signal. `ruled` (W427, W428, W435 surviving parts; D-A04-02 (2); rulings §13 l.1215-1223)

**D5. Generation failures are reported, not hidden.** An API without credit, a network loss or another provider error is a generation failure, not a quit. The frontend reports the error as the provider gave it; after reconnecting the player can retry, and a retry keeps everything already complete. A failed chat call is retried once automatically with a visible "retrying" state, then shows a failure mark and a retry button. The narration is shown while it streams. When the engine ends a failed round, the frontend leaves the `user_turn` suggestion area empty. `ruled` / `agreed-draft` for the chat auto-retry (W429 surviving part, W432, W336; D-A06-09 (4), FE-A06-08)

**D6. The world clock shows engine time.** The frontend shows a normal clock that moves every second (date and time to the second) and never keeps its own time. The server sends a clock-state event on the SSE stream at every change (start, idle pause, ESC pause and resume, quit, rate change, every jump, rewind landing, freeze and release, reconnect), carrying the fictional time, the real time, the rate, the state (running / paused / frozen) and the reason. While running, the display interpolates from the last event; while paused or frozen it stands still. It re-syncs on every event, every incoming record's time stamp, reconnect and when the tab becomes visible again. Skips, sleep, travel and an approved time advance make it jump forward at commit; only a rewind makes it jump back, to the landing time, then frozen until the player's first input. At the idle pause it stops at the same moment as the server; a sub-second correction is held, never shown as a step back. The clock and the time-band backdrop follow engine time, which may run slightly ahead of the passage being read (accepted). `agreed-draft` (FE-A04-01; D43 §3; owner R4-10, R5-2)

**D7. The idle pause opens the pause menu by itself.** When the server pauses for inactivity, the frontend opens the same menu as ESC, says why (e.g. 「已暂停：5 分钟没有操作」) and shows the frozen fictional time; the world resumes only through "Continue" or ESC. The frontend reports activity (typing, clicking, scrolling, sentence reveal); the server decides. `agreed-draft` (FE-A04-02, D-A04-02; primary C06)

### E. What the player sees of the Narrator

**E1. Only tool output is shown.** In a scene the player sees only the narration tool's output; thinking is shown only in developer mode (C5). `ruled` (W128, W258, W439; primary C02)

**E2. When the `user_turn` suggestions appear.** The suggested player options from the Narrator's `user_turn` appear only when both conditions hold: the Narrator's turn has ended, and the player has read the last sentence. A `set_scene` call does not end the turn, so no suggestions appear after it. The Narrator may also stop abruptly. In V1, switching `user_turn` suggestions off only hides them in the frontend; the Narrator still writes them. `agreed-draft` (owner D63, D67 F; D63-user-turn-display, D67-F)

**E3. Reading reports and Auto.** The frontend reports promptly how far the player has read, up to each `set_scene` and time-tool call; in Auto mode it sends the acceptance on reading. Scene transitions and clock jumps happen when the engine returns. There is no "where you stopped last time" marker. `agreed-draft` (FE-A04-03; owner D49, D54; primary C02 / C06)

**E4. Unknown characters show as "???".** The Narrator addresses characters by id and real name; the frontend shows "???" for a character the player does not know yet. Custom frontends may change this display (the frontend is modular); this belongs in the frontend design guidelines. `ruled` (W314, W296)

**E5. `/system` is marked as out of character.** In the scene input a `/system` line (the player's out-of-character instruction to the Narrator) is marked as such. The first time, a hint explains that it is an instruction to the Narrator, that it may ask for any of the Narrator's tools (e.g. redraw the picture just made), and that in V1 it is a soft instruction. `agreed-draft` (FE-A07-01; D-A07-01; primary C02)

**E6. One move consent window that shows what changed.** A move needs one consent window only. The frontend works out what the move changes and shows it in that one window: the travel time, any extra time the Narrator adds, and the commitments (tasks) that this time passes. `agreed-draft` (owner D81 P11; D83/D84 readings; primary C02 / C06)

### F. Wording rules

**F1. Neutral wording for player decisions.** Not "Approve? / Allow?", but e.g. "Move to scene xxx · Go / Cancel", "Characters changed". `ruled` (W377; rulings §13 l.1141)

**F2. Consent windows are never called cards.** In owner-facing text, UI text and documents, a frontend prompt that waits for the player's agreement is a consent window, never a "card" or 「地址卡」. `agreed-draft` (owner D82 item 2)

**F3. Out-of-character and spoiler warnings.** Every action with an out-of-character or spoiler risk is marked with a warning where possible (e.g. rejecting a time advance). `ruled` (W174; rulings §11.4)

**F4. Names, never 对方, and every string is translatable.** Every chat history line for a consent-window outcome, every reminder and every notice names the people involved (the character's and the player character's names), in DMs and groups alike. All these texts are i18n strings (catalogue keys, Chinese and English). `agreed-draft` (FE-A06-30; owner R4-9)

### G. Chat in the frontend

**G1. An unanswered meeting consent window becomes an alert bar.** If the player keeps chatting without answering a meeting consent window, it becomes an alert bar at the top of that conversation; the player can still reply. Closing an alert bar declines the meeting, after a confirmation (popup or tooltip). Typing never declines a chat consent window. `agreed-draft` (FE-A06-02; FE-A06-03, FE-A06-06 primary C04)

**G2. Alert bars stack.** With more than one, the newest is shown and the rest are folded into "x more", each in the colour of its kind (one colour per consent-window kind). `agreed-draft` (FE-A06-04)

**G3. An expired alert bar leaves no gap.** When its consent window expires, the bar disappears and the others move up; the greyed consent window stays in the chat history. `agreed-draft` (FE-A06-05; W273, W264)

**G4. Ticks.** One tick = sent but not yet handed to the character (queued, waiting behind a call in another conversation, or the character is Disabled). Grey double ticks plus "typing…" = a call is running. Blue double ticks = the character's turn has ended, whether it replied or not. A failure mark with a retry button = the call failed. Every message's ticks follow its own conversation's call. In a group the player's message turns blue once every **available** member has received it; available = a current member that is not Disabled; a member in a scene counts once it has caught up. A per-member "who has read it" view is V2. `agreed-draft` (FE-A06-07 surviving part, FE-A06-34; D-A06-09 (2)–(3); FE-A06-44)

**G5. "Chose not to reply" looks different from "not delivered".** A character that chose not to reply shows blue ticks and no message; an undelivered message shows the failure mark. `agreed-draft` (FE-A06-09)

**G6. The "no reply" explainer.** When a character has left more than 3 of the player's messages in a row unanswered, the frontend shows, once, a persistent alert explaining that characters may choose not to reply, with a "More" link; its close button fades in after 3 seconds, so the explanation is read once. It shows only while "characters must reply" is off. The check-in pause itself (which keeps a character from writing into silence) shows no hint anywhere. `agreed-draft` (FE-A06-25, FE-A06-10 surviving part; D-A06-10; FE-A06-35 primary C04)

**G7. "Characters are still talking" and the group stop button.** While a group's series of reply rounds runs, the group shows that characters are still talking, until the series ends (a round with no reply, the round cap, a stop or an interruption). Next to it a stop button cancels every reply still being written at once (detail in C04). The round-cap input refuses values above 20. `agreed-draft` (FE-A06-17, FE-A06-18; FE-A06-36 primary C04)

**G8. No decision model in V1.** There is no setup choice for a group "decision model" and no hint text for it; kept for later together with the recipients filter. `agreed-draft` (FE-A06-20; D-A06-13)

**G9. The chat settings.** Four switches, all hot: "characters must reply to every message" (off), "the engine asks characters to write to you from time to time" (on), "characters must write when asked" (off), "characters may query details of older scenes" (off). `agreed-draft` (FE-A06-27)

**G10. Seen means actually seen.** A message counts as seen by the player only once it has been rendered in the visible part of an open chat panel while the window had focus. Delivery, a notification or an open but hidden panel does not count. A message that arrives as the player closes the chat panel or switches away is unread, and the unread indicator shows — also inside a scene, e.g. as a badge on the chat entry point — until the player has really seen it. When in doubt the frontend shows the indicator. (Player-side "seen" is separate from the ticks, which show the character side.) `agreed-draft` (FE-A06-28, FE-A06-29; D43-src-6-unread, owner R4-6)

**G11. The "she comes to you" consent window names the exact place.** It names the exact place the character asked for (e.g. 「学校」 while the player is in 「3A 教室」). Because its expiry is short (5 fictional minutes) and the player is often in a scene, a pending one is also shown in the scene view with its two buttons and a visible countdown. On expiry the greyed window in the history reads 「未回答」. `agreed-draft` (FE-A06-39, FE-A06-37; primary C04)

**G12. "New contact" notice.** When a functional character (a character bound to a place's function, such as an estate-agency clerk) has appeared in a scene with the player, it becomes a contact automatically, and the frontend shows a "new contact" (新增联系人) notice. `agreed-draft` (owner D81 P06; primary C03 / C04)

### H. Tasks and notifications in the frontend

**H1. Schedule reminders and the "expired" hint in the task list.** The task list has the player's schedule reminders, and an expired task gets an "expired" hint in the style of the "new contact" hint. `ruled` (FE-A06-13; W396 (3), W399 (1))

**H2. 角色正在赶来 / 角色已到达 (the character is on its way / has arrived).** For the "she comes to you" and 立即前往 meetings, "角色正在赶来" shows from the moment the player accepts the consent window, never from the character's call; "角色已到达" shows once the Narrator makes the character present in the scene, and the item completes. `agreed-draft` (FE-A06-32; FE-A06-11, FE-A06-21 surviving parts; primary C05)

**H3. 添加到任务 meetings: "coming up" and a reminder, never "on its way".** For a 添加到任务 meeting the frontend does not show that the character is on its way. The task list shows the task with its time and place; from the lead time before it, it marks the task as coming up (e.g. 「即将开始 · 18:00 港口 · Mia」); at the time itself it shows a reminder (e.g. 「现在：和 Mia 在港口见面」). Both are fired by the engine on the Scheduler and arrive over SSE, so they wait while the world is paused and follow the flow rate. `agreed-draft` (FE-A06-41; lead-time default per B; primary C05)

**H4. The persistent top-right notification.** At the lead time before a 添加到任务 meeting, a notification flies in at the top right of the app window (macOS style), e.g. 「即将开始 · 18:00 · 港口 · 和 Mia 见面」. It never disappears by itself. Closing it only dismisses it; it does not decline or cancel the meeting. Clicking it opens the task in the task list. It never appears while the world is paused, follows the flow rate, and shows in every view, the scene view included. At the meeting time the open notification changes in place to 「现在：和 {角色} 在 {地点} 见面」; if the player had closed it, a new one flies in; if the meeting completes at that moment because the two are together, the line reads 「已见面」 instead. After a rewind, notifications for tasks that do not exist at the landing point are removed. `agreed-draft` (FE-A06-43, FE-A06-48; D46-§2.3-notification-details; W399 (2); stacking: research item)

**H5. Meeting outcomes with time stamps.** The task list and the chat history show each meeting's end as one objective line with names and the fictional date and time: 「已见面 · 你们当时在一起」 when the character was in the player's scene at the meeting time (the task completes); 「没有见上」 when the same-site window ran out; 「已过期」 at the meeting time plus the meeting wait; 「已取消」 with the character's reason. `agreed-draft` (FE-A06-47; primary C05)

### I. Map, site preview and backdrops in the frontend

**I1. The map is V1's main entry point.** `agreed-draft` (FE-A05-01 surviving part; owner D51 Q1). Pressing a site opens a preview first (I2); the 前往 ("go") button in the preview moves the player. Streets have no panel in V1. (owner D67 Q3; D67-street-panel-cut, primary C07; see conflict K3)

**I2. The site preview.** As in familiar web maps, pressing a site zooms to it and opens a preview showing: the name, the backdrop image, a gallery of its sublocations' images, its kind, its address, the travel time, an "add to stars" control, and a description. It does not show "visited": an unvisited place simply reads 「待探索」 ("to explore"). Comments come in V1.5. `agreed-draft` (owner D69 S2; D69-S2-site-preview)

**I3. Visited places are marked on the map.** A place the player has been to shows as discovered. `agreed-draft` (FE-A05-03; owner D50 C09-1)

**I4. Arriving at a closed place.** The normal transition plays and the player is at that place; the Narrator narrates that it is closed and may offer moves. There is no refusal popup and no "did not move" state. `agreed-draft` (FE-A05-04; owner D52 N3, D54 P1)

**I5. The DEFAULT backdrop.** A blurred gradient made from the game's theme colours, shown for a place without an image while generation is off (or when the player chose "use default"). The player may upload or generate their own DEFAULT. `agreed-draft` (FE-A05-05; D-A05-B04)

**I6. While a time-band image is generated.** The day image is shown blurred and dimmed with a spinner, and replaced when the new image is ready. With "a new image for each time band" off, the day image is shown as is. `agreed-draft` (FE-A05-06; D-A05-B03)

**I7. Image uploads.** The player may upload shared images (labelled with the area they are shared in) and site images; there is no upload for a sublocation inside a site. The global switch "site uses one general image" sits on the settings page. `agreed-draft` (FE-A05-07; D-A05-B05)

**I8. The per-image generation consent window.** When the Narrator asks for a new backdrop and generation is on, the frontend asks each time with two choices, 「生成」 (generate) and 「使用默认」 (use the default). The choice is reported truthfully to the Narrator (e.g. "the player chose …, you may continue"), and "use default" is recorded as "no new image". Asking every time is an accepted game trade-off; a player who does not want it changes the setting. In Auto mode new images are generated without asking; with generation off, Auto gives DEFAULT. The render shows the price; there is no spending cap in V1. `agreed-draft` (owner D62 Q9, D63, D67 E; primary C07)

### J. The Gamebook and the truth view

**J1. The Gamebook.** V1 ships a Gamebook in the frontend for reading the world wiki. It is in essence "the world the player can see": with the horizon rules it holds descriptive content, treating the player as a character too. It may carry spoiler risk (warn the player not to browse it, or let it become notes); V2 may restructure it. There is no refresh button. The frontend shows how long ago a page was last updated and warns — for the player only — that it may have changed when the player is in a scene there, or had a scene there that is not yet compacted (wording to be researched). `ruled` (W209, W219, W96 surviving part, W210; rulings §11.4 l.497)

**J2. Only the pages being written are locked.** While a compaction writes Gamebook pages, only those pages are locked. A player edit in progress is kept as a draft, and the player decides after the page unlocks. In V1 the frontend has a save button that cannot be pressed while the page is locked. `ruled` (W347; rulings §13 l.1093)

**J3. Player edits and notes are separate.** Player edits of public documents are a fallback only and only for discovered places; the player never edits "what they know". The frontend separates the horizon hint (written by the GM, read-only for the player) from the player's own notes. `ruled` (W217, W230 surviving part; primary C01 / C07)

### K. Not a decision

**K0. SEC-12.** The owner answered SEC-12 before the question was fully explained; an explanation was requested. Recorded so nobody reads it as a decision. `ruled` as "not a decision" (W78; rulings §11.4 l.502)

### L. References whose primary lives in another component

| Topic | What it says (short) | Primary | Ids |
|---|---|---|---|
| Suggested options and hoped reply | Suggestions shown by default; `user_turn` replaces `end_turn`; optional hoped-reply field in DMs | C02 / C04 | W48, W66, W77, W110, W323 |
| Narrator output | The Narrator's only channel is `narrate`; output language stated first; whispers; "NPC" wording; journey consent window | C02 | W439, W441, W324, W326, W329, W322, W333 |
| Moves and Auto | Moves are consent tools; Auto accepts them on reading; `set_scene` and time tools wait for the reader; the map move interrupts | C02 | W368, W407, D-A04-03, W270 |
| Chat engine rules behind G | Queued DMs, ticks, silence, check-ins, group stop, consent-window outcomes, no delivery through another conversation | C04 | D-A06-09, D-A06-10, D-A06-13, D-A06-15, D-A06-16, D-A06-23, D61-T19, FE-A06-01, -03, -06, -08, -22, -26, -31, -35, -36, -37, -44, SP22-rec-ruling-changes, W52, W146 |
| Meetings behind H | Three consent-window kinds, address = site, meeting time and expiry, registration at the meeting time, cancel only by talking to the character | C05 | D-A06-02, D-A06-06, D-A06-17, D-A06-19, D-A06-26, D61-N1, D61-V-player-reminder, FE-A06-12, FE-A06-23, FE-A06-40, D67-D, W396, D65-RT-65 |
| Clock and pause | Idle pause, reading never triggers it, sentence reveal counts as activity, 72× edge case, clock display | C06 | D-A04-02, FE-A04-02, W12, W174, W247, W374, W379, W380, W391, D43-§3.3-clock-display |
| Map and backdrops behind I | Map entry, positions, time bands, generation switch, uploads, MapLibre questions, image consistency, map markers | C07 | D-A05-S11, D-A05-S12, D-A05-B03, D-A05-B04, D-A05-B05, D62-Q4, D62-Q9, D63-ask-each-time, D67-E, D67-stack-q, D63-maplibre-levels, D64-Q3, D64-rec-click, D69-S1-street-click, D37-Q4-star-wording, A05-C04-note, A05-C06, A05-C19, C-07, D61-Q4, D61-T21, W18, W230, W413, W414, SP24-Q8, SP24 Q8 uploads V1.5, SP25-rec-fts5, SP25-rec-map-crop |
| Compaction | Compaction window, the player waits only at the hard cap, `/compact` shows its cost, messages during a blocking compaction refused | C08 | W150, W338, W340, W348, W352, W353 |
| Rewinds | Exact-time rewind, rewind calendar, settings at a rewind, rewind summary and introduction, history after a rewind, provisional output, partial narration, world id on every frontend report, notification close as ledger events, rewind invariants | C09 | W79, W161, W179, W195, W225, W260, W286, W292, W294, W297, W300, W313, W354, W359, W362, W363, W401, W416, D65-INV, D65-RT-09,81, D65-RT-38,78 |
| Characters | Reflection writing, goals never locked, acquaintance and registration, personality lock, one formal name | C03 | W157, W199, W255, W265, W317, REQ-09 |
| Principles | Append-only contexts; taking part, not manipulating | C01 | W211, W217, W237 |
| Plugins | Plugin consent, folders, failure containment, frontend slots, settings, versioning, per-world enabling, engine downgrade | C10 | D71-plugin-consent, D66-PC-05, -07, -23, -frontend, -imports, -settings, -versioning, D66-Q1, D66-Q5, D66-R-6, -7, -9 |
| Tool rules | Refusal definitions per tool, fixed tool list, model-switch check point, cause pointers | C12 | REQ-12..REQ-15 |
| Gamebook writer | Gamebook-writing GM, truth view | C10 | W210 |
| Engine constant | `WELTARI_GROUP_TURN_BUDGET` (code) became the round-cap setting | C04 | `WELTARI_GROUP_TURN_BUDGET` |

## History

| Superseded item | Replaced by | Whole / part | Note |
|---|---|---|---|
| W84 no built-in default model, World Agent | W92, W95, W151 | whole | Restated in C1; World Agent removed. |
| W87 global default with world overrides | D-A06-25 | part | "ENV" now means an in-app setting; the per-world override survives (A2). |
| W92 models are the player's free choice per role | D-A05-S11 (4) | part | The Narrator must be a vision model (C2); a map-agent role was added (C3). |
| W95 same as W92 | W151 | part | The World Agent "naturally uses the Narrator's model" is void. |
| W96 Gamebook refresh button | W209 | part | Refresh button cancelled; manual `/compact` stays. |
| W128 keeping thinking | W258 | part | Point (6) "thinking is stored as the readable summary" replaced by "send back exactly as produced". |
| B-21 stored thinking (question) | W258 | whole | Answered. |
| W427 quitting = idling | D-A04-02 | part | Pause and resume are durable ledger events; quitting otherwise as D4. |
| W428 quitting finishes the generation | W435 | part | Only the one model call in flight is finished. |
| W429 generation failures | D-A06-09 (4) | part | Chat calls auto-retry once with a visible state. |
| R13-asked-quit "Quit game" keeping the state | W427 | whole | Answered by W427. |
| OPEN-12 which settings are ENV-only | D-A06-25 | part | All owner "ENV" items are in-app settings; secrets stay env; the settings layer is still to build. |
| C-06 ENV-only vs in-app settings | D-A06-10, D-A06-25 | part | Same as OPEN-12. |
| C-05 task-system frontend | D-A06-09 | whole | Carried by the chat and task frontend items. |
| C-21 Gamebook write lock and player edits | W347 | whole | Only pages being written are locked. |
| FE-A06-07 tick states | FE-A06-34 | part | Group blue counts available members. |
| FE-A06-10 "no reply" explainer, which "three" | FE-A06-25 | part | The character's silences, more than 3 in a row. |
| FE-A06-11 正在赶来 / 已到达 | FE-A06-32 | part | Starts at the player's acceptance. |
| FE-A06-14 chat settings | FE-A06-27 | whole | Final four switches. |
| FE-A06-15 decision-model choice at setup | FE-A06-20 | whole | No decision model in V1. |
| FE-A06-16 stop control lets running calls finish | FE-A06-36 | whole | Stop cancels at once. |
| FE-A06-19 ticks for a group message delivered in a DM | FE-A06-44 | whole | No delivery through another conversation. |
| FE-A06-21 正在赶来 from the call | FE-A06-32 | part | From the acceptance. |
| FE-A06-24 reminder and expiry settings | FE-A06-33 | part | Then changed again by FE-A06-47 / meeting wait. |
| FE-A06-33 consent-window expiry 2 h, reminder from arrival | FE-A06-47 | part | Meeting expiry is now meeting time + meeting wait; the 2 h expiry for unanswered 立即前往 / 添加到任务 windows stays. |
| FE-A06-45 「已作废 · 当时你们在一起」 | FE-A06-47 | whole | Together at the meeting time = met. |
| FE-A06-46 missed meeting waits 2 h | FE-A06-47 | part | Expires at meeting time + meeting wait. |
| FE-A06-43 recommendation "现在…" at the meeting time | FE-A06-48 | part | Confirmed by the owner (only the "recommendation" mark changed). |
| FE-A05-01 a site press = move request + approval | owner D67 Q3 | part | A site press opens a preview; 前往 moves (see K3). |
| Settings register "backdrop images on/off" | D-A05-B04 → D62 Q4 | part | A generation switch; existing images stay. |
| SET-backdrops-onoff | SET-generation | whole | Same change. |
| SET-meeting-reminder (30 min after arrival) | SET-meeting-wait | whole | Reminder = expiry after the meeting time, one setting. |
| SET-lead-time (fixed 30) | owner D49, D63 Q8 | part | Adjustable, maximum 1 year; default stays 30 (see K1). |
| D61-Q8 setting ranges | owner D62 Q8, D63 Q8 | part | Engine enforces min/max; lead time max 1 year; other ranges open. |
| D61-Q3 one or two meeting-wait settings | owner D62 Q3 | whole | One setting. |
| "Same-address card" (name) | "she comes to you" consent window | whole (name only) | Owner D82: no "card" wording. |

## Open questions

Each entry: what is asked, any recommendation on record (whose), and the points from `architecture/research-considerations.md` the answer must cover.

1. **Explanation of SEC-12.** The owner asked for the SEC-12 question to be explained, since it was answered before it was fully explained. No recommendation on record. Points: what the player sees. (C-03, W78)
2. **Desktop packaging: ship an Electron app and also keep the web version?** The server is the same in both; the web version would serve the browser and devices on the local network such as phones. Research R10 compares Tauri + Node sidecar, Electron, archive + launcher. No pick on record. Points: complexity, security. (C-09, W105, W107)
3. **Truth view in V1 or later?** The frontend may show both the world truth and "what you currently know"; it needs a spoiler warning. No recommendation on record. Points: horizon, what the player sees. (C-20, W210)
4. **Further values at the paused resume.** After a rewind the world starts frozen at the landing time until the player's first input; the frontend "may need to report further values" — what they are was left to a chat discussion and is not on file. Points: rewind, time. (W300-asked)
5. **A calendar view of each day's happenings.** An owner idea, not decided; it could share the rewind calendar. Points: what the player sees, rewind. (D45-src-7-calendar-view; FE-A06-42)
6. **Ranges of the adjustable settings.** Decided: the engine enforces min and max; check-in pause minimum 1; round cap maximum 20; lead time maximum 1 year. Open: the other minima and maxima. Recommendation on record (D61 review): check-in pause 1–10; lead time 0–240 fictional minutes (overtaken by the 1-year maximum); meeting wait 10–120 fictional minutes; idle pause 1–60 real minutes. New settings since then also need ranges: sublocation depth, the two consent-window expiries. Points: settings, LLM weaknesses (for depth). (SET-ranges, D61-Q8)
7. **Is MapLibre the map stack?** MapLibre 6.16.0 is not yet a project dependency (only the test kit). Moving the map plugin from Canvas 2D to MapLibre needs a `docs/dependencies.md` entry and a decision on how the zero-import map plugin loads it. The owner asked "is our stack MapLibre / GeoJSON?" — not confirmed. Left to the map design. Points: plugins, complexity. (D64-rec-maplibre-dep; D67-stack-q)
8. **Which settings are global and which per world?** A2 says each world may override the global default and that the docs must say which is which; no list exists, and the newer settings (B) do not say. Recommendation: none on record. My recommendation: write a "scope" column into the settings register (global / per world / both) at the next merge. Points: settings, rewind. (W87, W12)
9. **What the frontend shows for a disabled character.** Owner D81 P15 defines disabling as a confirmed in-story death decided by compaction (setting default off), and says "the rest as recommended"; the recommended list of effects (chat entry, ticks, contacts, group membership) was given in the discussion and is not on record. Only "one tick" for a Disabled recipient and "Disabled members do not count for group blue" are written (G4). Points: what the player sees, immersion, horizon. (owner D81 P15; FE-A06-07, FE-A06-34)
10. **Legacy items that touch this component.** The owner accepted the recommendations for the 18 legacy items (D81 opening line), but the recommendations are not on record. Items here: REG-U-04 (a model selector and a reasoning-effort selector in the chat UI, default MEDIUM — may clash with C1's per-role choice at first launch), DN-W-04 (local ComfyUI image generation in the future, behind a backend contract), REG-L-12 (a minimap at the top left with the player's location; the map reachable from the scene page; status was only "candidate"). Ask: write down the accepted outcome of each. (`components/_index/unclassified.md` part 1)
11. **Is the Chat Auto switch still needed?** See C10 conflict K2 (plugin tools are never auto-accepted, which removes the only stated purpose of the Chat switch). Points: consent and Auto. (D39-owner-note-4, D-A06-16 (1), owner D71 V2)

## Research items

- Licence of images the player uploads, when a world is exported. (D61-R14; SP24 Q8, owner D49 item 6)
- Notifications stack at the top right, newest on top, up to three visible, the rest folded into 「还有 x 条」; they have no unread state. Recommendation from the D46 review, never confirmed. (D46-§2.3-stack-rec)
- Once-only explainers and first-use hints (e.g. the "no reply" explainer, the `/system` hint) are install-level, not world state, and never rewound. (D65-RT-52)
- Cost records are global, carry the world id and are never rewound; the cost display groups them by world line, so the player can see what a rewind cost. (D65-RT-68)
- A soft cross-fade of about 3 seconds only for time-of-day changes at the same place, a hard cut on moves, respecting the system's reduced-motion setting. Not carried by any decision (I6 covers only the generating state). (SP25-rec-crossfade)
- A calendar view of each day's happenings (also open question 5). (FE-A06-42)
- Owner research item: one uniform rule for **when a tool is offered**. Settings are one source of conditions (a setting that adds or removes a tool, A3). Primary C12. (owner D85)

## Conflicts found while writing

- **K1 — Lead-time default: 30 or 240?** Ids: owner D62 Q8 (「提前量设240，但引擎能够允许一个最大数吗？」), D61 Q8 recommendation (lead time range 0–240), the decision log of 2026-11-02, "D78 done" line (recommendation on record: "lead-time default stays 30, max 1 year; 240 was only a proposed max"), owner D63 Q8 (「能不能放到1年？」), index rows D62-Q8, SET-lead-time, FE-A06-41, FE-A06-43, D-A06-26 (which say "default 240"). Example: a meeting on Saturday at 18:00; with 30 the notification flies in at 17:30, with 240 at 14:00. *My recommendation:* default 30, maximum 1 year, as read in the decision log and stated in D86; the owner's literal words support either reading, so confirm once with the owner, and correct the index gist at the next index revision.
- **K2 — Backdrop generation: one switch, or three states?** Ids: owner D62 Q4 (one switch, generation only), the proposal on record in the D63 discussion (three states: off / ask each time (default) / auto), owner D63 (「每次都再问一遍是游戏取舍。你的流程是对的。」), owner D67 E (Auto generates; generation off + Auto = DEFAULT), SET-generation (lists both). Example: a player who never wants to be asked but does not want the Narrator's Auto for moves either: with three states they pick "auto" for images only; with one switch plus Narrator Auto they cannot. *My recommendation:* keep one on/off switch (D62 Q4, the owner's own words) and let the Narrator Auto switch decide "ask or generate", as written in B and I8; ask the owner whether an image-only "always generate" state is wanted.
- **K3 — A site press: move at once, or preview first?** Ids: FE-A05-01 and D-A05-S12 (a press is the move request and approval at once; W270, W424), owner D67 Q3 (a site press opens a preview in the style of familiar web maps; 前往 moves), D69 S2 (preview contents); note B09. Example: the player presses 「港口」 on the map; under FE-A05-01 the scene changes at once, under D67 a preview opens. *My recommendation:* D67 wins (later owner text); the move request and its approval move to the 前往 press. C07 owns the rule; confirm there.
- **K4 — The player's exact position on a street.** Ids: FE-A05-02 (a street click shows a blue arrow at the clicked spot and the Narrator moves the player onto that street), owner D67 (street panel cut), owner D69 S1 (a street click does nothing; a searched street name goes to the road's midpoint; whether the player may stand on streets is for the map work); note B10. Not registered as a current decision here. *My recommendation:* keep FE-A05-02 out of the frontend until the map work decides street presence.
- **K5 — Hot tool-list changes vs conditional tools vs a fixed tool list.** Ids: D-A06-25 (2) (a setting that changes a tool list takes effect at the next call, or at the session boundary if a mid-session change breaks the byte-stable prefix), SET-hot-rule (says only "at its next call"), W280 / REQ-13 (the tool list stays fixed), owner D85 (the Narrator gets the disable re-check tool only when a disable is pending). Example: the player switches "compaction may disable characters" on in the middle of a Narrator session. Is the Narrator's tool list changed at its next call (cache broken) or at the next compaction? And the disable re-check tool appears only when needed. *My recommendation:* follow D-A06-25 (2)'s full text (session boundary when the prefix would break), and note for the D85 research that the disable re-check happens at Ready, which is already a session boundary for the Narrator (the context swap after compaction), so offering that tool there does not break the prefix. Let C12 own the general rule.
- **K6 — Chat Auto switch.** One-line pointer: the switch's only stated purpose (future plugin chat tools) is removed by "plugin tools are never auto-accepted"; details in C10 conflict K2.
