# C05 — Tasks and the Scheduler (version 1)

Written 2026-11-03 (phase 2 of the component reorganisation, D86) from the index `components/_index/classification.md` (C05 table and its secondary list), `conflicts-found.md`, `unclassified.md`, the sources each row names, and the owner answers given after the index (D81–D85). This file is the **baseline of past decisions** for this component. Later owner changes go first into `C05-tasks-scheduler.draft.md` and are merged into a new version file; this file is then kept unchanged.

**Status tags.** `ruled` = a numbered ruling (W id) still in force as written. `agreed-draft` = agreed by the owner but not yet a numbered ruling (D61 drafts, owner answers D62–D85), or a ruling whose current text comes from such a later source. Where a text is a reading that the owner never confirmed, it says so.

**Sources in brackets.** "rulings" = the rulings record (W ids; its §1–12 body is stale since round 37, so the text below follows the newest source); "D61" = the consolidated A06 decisions on sites, backdrops and meetings (D-A06-…, D-A05-…, D-A04-… ids); "Dnn" = the owner's verbatim answers under that id; "FE" = `architecture/frontend-notes.md`; "SET" = the settings register; D65/D66 = research reports.

---

## Purpose

The task system holds the **appointments** between the player's character and other characters, and the engine rules that run them: who may create or end a task, the consent windows the player answers, what happens at the meeting time, and what each side is told. The **Scheduler** is the engine's single timer mechanism: every time-driven engine action (presence refresh, reminders, expiries, arrivals, notifications) is a scheduled item on it.

## Related components

- [C01 principles](C01-principles.v1.md): append-only ledger, horizon, vocabulary.
- [C02 Narrator](C02-narrator.v1.md): the Narrator's task tool and void tool, `set_scene`, notices to the Narrator, waiting for the reader.
- [C03 characters](C03-characters.v1.md): presence profiles, reflection, disabled characters, leave requests.
- [C04 chat](C04-chat.v1.md): DMs and groups where meeting calls happen, check-in prompts, alert bars, the chat-to-scene handoff.
- [C06 time](C06-time.v1.md): the world clock, flow rate, pauses, `advance_time`, skips and long jumps.
- [C07 map and places](C07-map-places.v1.md): sites, sublocations, streets, travel time, where presence refresh may place characters.
- [C08 compaction](C08-compaction.v1.md): registered items in the Narrator's compaction, disabling by compaction.
- [C09 rewind and interruption](C09-rewind-interruption.v1.md): what scheduled items do at a rewind or an interruption.
- [C10 GM, MCP, plugins, world creation](C10-gm-mcp-plugins-world.v1.md): GM/MCP tasks, plugin scheduled items.
- [C11 settings, models, frontend](C11-settings-models-frontend.v1.md): the task list, notifications, settings.
- [C12 tool design rules](C12-tool-design-rules.v1.md): refusals with reasons, conditional tools.

## Terms used in this document

- **Task**: one appointment between the player's character and a character, kept by the engine. The owner renamed "meeting" (约会) to "task" (任务) because that is what the engine actually keeps (D63); the older word "meeting" is kept below where the source rules speak of meeting calls and meeting times.
- **Meeting tool**: the tool a character uses in chat to propose meeting the player. **Narrator task tool / void tool**: the Narrator's tools to register or end a task in a scene.
- **Consent window**: a frontend element in which the player accepts or declines something (owner rule D82: never call it a "card" or an "address card"). Older sources say "card".
- **Pending** task: called but not yet accepted by the player. **Active** task: accepted, not yet ended.
- **Meeting time T**: the time at which the meeting is due (defined in C1 below).
- **Meeting wait**: the setting (default 30 fictional minutes) used both for the expiry after T and for the length of the same-site window.
- **Same-site window** (见面窗口): the period in which a character registered at the meeting site and the player at the same site can still meet (C6 below).
- **Ending words.** **Met** (已见面, task completed); **expired** (已过期, nobody came within the meeting wait); **dropped** (作废, closed by the same-site window rule); **cancelled** (已取消, ended by a character in chat or voided by the Narrator with consent). Distinct from **voided** (content cut away by an interruption or a rewind) and **suppressed** (a scheduled item held back by a condition), see E4.
- **Calendar notice** (日历提醒): a time-stamped engine notice to a character about its meeting time.
- **Site / sublocation / street**: a site (场所) is a top-level place and the unit of "address"; a sublocation is a place inside a site; a street is a place kind outside every site (C07).
- **Presence refresh** (人物分布刷新): the scheduled item that places characters at positions on the map. **Presence profile**: a character's own record of where it works and usually appears (C03).
- **Auto mode**: the player's switch under which consent windows of the Narrator are accepted when the player has read up to them.
- **Fictional time**: the world clock's time (C06); "fictional minutes/hours" below always mean world-clock time.

---

## Current decisions

### A. What the task system is and who creates or ends tasks

**A1 — The V1 task system holds appointments only.** In V1 a task is an appointment between the player's character and a character: the player invites a character, or a character invites the player. Loose talk such as "see you tomorrow" that nobody firmly agreed stays in the Narrator's context, its compaction and the running clock; it does not become a task. Tasks come from three sources: a character's meeting tool in chat, the Narrator's task tool in a scene, and the GM/MCP. There is one task system for all of them. `agreed-draft` [D69 C; D70 T2; W396 (2); D-A06-07 part]

**A2 — No fixed world tasks in V1.** There are no recurring world tasks such as a lamplighter's rounds; the frontend has nothing that shows them, and the old fixture world tasks are retired. Explorable spots on the map are placed by the discovery-spots item (E5). `ruled` [W420]

**A3 — In chat the character registers the task.** In a DM or a group, the character registers an appointment itself with the meeting tool, and calls it only when the meeting is agreed, that is, when the player's character has clearly agreed to come. The tool description and the character's instructions both say so. Every call is first **pending** and shows the player a consent window (B2). `agreed-draft` [W264 (1); D70 T2; D-A06-03]

**A4 — In scenes only the Narrator registers and voids tasks.** Characters have no task tool in scenes. In a scene the Narrator registers a task only when the character and the player have **100 % agreed** on it, and may void a task only when both sides have 100 % called it off; the Narrator's skill text must say "100 % certain". Registering and voiding both need the player's consent in a consent window; in Auto mode the window counts as accepted when the player has read up to it. The Narrator may also void a task that a character registered in chat. `agreed-draft` [D70 T1, T2; D71 V1, V2; D67 D; D81 P04]

**A5 — Characters in scenes need not know that tasks are registered.** A scene character is never told that task registration exists or that it could register; it keeps receiving its tasks as usual (D3), and it leaves a scene with its normal leave tool. There is no task step at a character's leave. `agreed-draft` [D81 P04; D70 T1]

**A6 — How the Narrator is prompted to register.** The Narrator's skill text tells it what the task tool is for and to register as soon as an appointment is agreed, not only when the character leaves (a character can leave at once). In addition, when a `set_scene` makes a character leave, its tool result carries a hint to the Narrator to register any appointment agreed in the scene. If the Narrator still misses one, V1 accepts that. `agreed-draft` [D67 C; D69 C; D69-C-nudge]

**A7 — Who can end an active task.** (1) In chat, the character may cancel an active task with the cancel tool; the **reason is required** (it is for the character's own memory); the character may also insist on the meeting (W175). A character may cancel a task the Narrator registered. (2) In a scene, only the Narrator voids, under A4. (3) The player cannot cancel an active task in the task list; the list shows a hint such as "contact the character to cancel", and the player cancels by talking to the character, which knows the task because it is inside its horizon. (4) The rules of section C end tasks by themselves (met, expired, dropped). The task list shows a cancelled task as 已取消 (recommendation, not confirmed: without the reason; the character says the reason in its own words). `agreed-draft` [D-A06-06; D69 C; D71 V2; W175; FE-A06-12; FE-A06-23; D81 P04; D-A06-20 part]

**A8 — Tasks survive compaction; no task tool during compaction.** An agreed task must survive the Narrator's compaction, so the Narrator still knows it afterwards; the Narrator receives the registered items at every compaction (C08). The compaction itself offers no optional task-registration tool, because compaction is non-interactive and cannot ask the player's consent. A missed meeting stays a registered item for the Narrator's compaction. `agreed-draft` [D63; W341; W344; D-A06-05]

**A9 — GM/MCP tasks.** The GM or an MCP client may create tasks in the same task system. Whether such a task needs the player's consent is open (C10). `ruled` for the existence of GM/MCP tasks [W396 (2)]; consent: see Open questions.

### B. Meeting calls in chat and the three consent windows

**B1 — Three kinds of consent window, chosen at the call.** Every meeting call in chat shows one of three consent windows, each with **accept** and **decline**: (a) **comes to you** (她来找你): the character travels to the player's current site; (b) **go now** (立即前往): the player goes to another site now; (c) **add to tasks** (添加到任务): a meeting at a later time. The kind is computed **at the call** from the player's current site: a meeting place in that site (the site itself or a sublocation of it) at once gives "comes to you"; a place in another site gives "go now"; a later time gives "add to tasks". A player standing on a street is in no site, so "comes to you" cannot arise there. The same site comparison is used for the kind, for the comes-to-you expiry on leaving (B4), for the same-site window (C6) and for the expiry check (C8). Every accepted window becomes a task. `agreed-draft` [D-A06-02 (1); D-A06-17 (1); D84 context; D82; D61-T14]

**B2 — Pending, active, declined.** Every meeting call registers a **pending** task and shows its consent window. The player's press of accept makes it **active**: the character's trip to the player (comes to you), the player's trip (go now) or a later task (add to tasks). A decline or an expiry voids the pending task together with its window. Without an accepted window a character cannot travel to the player on its own decision; after a void it may ask again, and the kind is computed afresh at the new call. After acceptance the window cannot expire. `agreed-draft` [D-A06-03; D-A06-02 (5)]

**B3 — The alert bar and declining.** If the player keeps chatting without pressing, an unanswered consent window of any kind becomes an **alert bar** at the top of that conversation; the player can still reply. Bars stack: the newest shows, the rest fold into "x more", each in its kind's colour. A bar disappears when its window expires and leaves no gap; the greyed window stays in the history. **Closing a bar is a decline**, confirmed by a popup or tooltip. Typing, in chat or in the scene, never refuses a chat consent window (only the Narrator's consent windows treat typing as a refusal). `agreed-draft` [D-A06-02 (2)–(4)]

**B4 — Expiry of an unanswered consent window.** (1) Go now and add to tasks: an unanswered window expires after the **consent-window expiry** setting, default **2 fictional hours**, later-time requests included. (2) Comes to you: its own setting, default **5 fictional minutes** (the settings page advises against changing it); it also expires **at once** when a committed move takes the player out of the window's site. Moving between sublocations of the same site does not expire it; stepping onto a street, the site's own front street included, does. Both endings give the character the same notice, 「提醒：你问{玩家角色名}要不要过去{地点}，{玩家角色名}没有回答。你可以再问问{玩家角色名}，也可以选择不发送新的消息。」, delivered at the window's normal expiry moment (call + 5 minutes), never at the moment of the move, so the character learns nothing outside its horizon. For the player the window disappears at once (bar gone, greyed window marked 未回答); coming back within the 5 minutes does not revive it. Because 5 minutes is short and the player is often in a scene, the frontend also shows a pending comes-to-you window in the scene view with its buttons and a countdown. (3) No window expires while the world is paused, since fictional time stands. A rewind to before the move rebuilds the window. `agreed-draft` [D-A06-02 (5); W273 part; FE-A06-37; D61-T14]

**B5 — The go-now press.** Pressing accept on a go-now window is the player's move request and approval **for that place** at once, like a `user_turn` travel option: the `set_scene` that follows shows no second consent window if it goes to that place (another place needs the normal move consent window); time counts from the press. A press while the Narrator is narrating interrupts at the sentence the player saw, like a map press; the Narrator may then only call `set_scene`. Because nothing unread precedes that `set_scene`, it returns at once. The `set_scene` carries the destination; the inviting character is part of the move: if its travel time has passed, the `set_scene` makes it present, and the engine refuses one that leaves it out, with that reason; otherwise it shows as 正在赶来 and appears when its travel time has passed. Who else goes along is the Narrator's choice. The character's chat turn started by the press runs to its end even if it becomes present meanwhile; anything later queues. `agreed-draft` [D-A06-01; W404; W424; W373]

**B6 — Travel for the two "now" windows; the 2-hour cap.** (1) For comes to you and go now, the character's travel time counts from the press; accepting comes to you does not move the player and adds no time. The character appears when its travel time has passed: the engine sends the Narrator the arrival notice and the Narrator brings it in with `set_scene`. The player may skip to the arrival in the frontend or by asking the Narrator. (2) **The 2-hour cap applies to both "now" windows:** if the character's fictional travel time from where it is to the meeting place exceeds 2 hours, the engine refuses the meeting call and returns the real travel time. The character then answers along the lines of 「我现在很远，要不以后见？」 ("I'm far away right now; shall we meet later?"). (3) If the player then says "we'll wait for you", the character registers an add-to-tasks meeting at the player's current place at **now + its travel time**, so it is offered to the player as an appointment. This path needs special tests in the code. `agreed-draft` [W264 (3); D-A06-17 (3)–(4); D82 item 2; D83; D84 item 1]

**B7 — Characters in DMs know where they are and how far it is.** A character in a DM can see where it currently is and has a tool that computes travel time, so it can check before proposing a time. The final meeting call still refuses over 2 hours with the real travel time (B6). For a later meeting the character chooses a reasonable time with its own judgement. `agreed-draft` [D82 item 3; D84 item 1]

**B8 — Which places a task may name.** In V1 a task's place is always a **site** or a sublocation inside a site, never a street. Characters are encouraged to name sites; in talk they may mention any known place. The meeting tool accepts only an **existing** site or sublocation (stub sites included), never a street, a potential (not yet created) place or an unknown place; such a call is refused at once (the call is void) with the reason and a hint to query places. The engine checks only that the place exists, not whether the character could know it (V1 leaves this to the model). Characters never create places. The tool takes an optional free-text **note phrased as a suggestion** (e.g. 「在天台」); the Narrator decides on arrival what fits. There is no "wherever the player is" value: the tool needs a concrete place. `agreed-draft` [D67 (tasks only at sites, encourage sites, A); D-A05-S13; D-A06-17 (6); D63 Q6 part; D61-T13]

**B9 — The exact place travels with the character.** The character goes to the exact sublocation it named; on arrival it is registered there, and the Narrator's notice names that place and how it relates to the scene's place (e.g. "{角色} has arrived for the meeting agreed with the player. It is at 学校 (the site of the scene's place 3A 教室); it has not seen the player yet."). Bringing it into the scene's own place is a presence-only `set_scene`: no time, no consent window, but it still waits for the reader. `agreed-draft` [D-A06-17 (5); W284; W398 (2)]

**B10 — Task-list states before the meeting.** Before acceptance a meeting appears only as its consent window or alert bar. For comes to you and go now, the task list shows **角色正在赶来** from the press until the Narrator makes the character present, then **角色已到达**, and the task completes. An add-to-tasks task never shows 正在赶来: it shows its time and place, then "coming up" (D6), then the due notification. `agreed-draft` [D-A06-17 (2); FE-A06-32; FE-A06-41]

**B11 — A go-now press while a Narrator consent window is pending.** Pressing a chat go-now window while one of the Narrator's consent windows is pending counts as a map-like press and refuses that scene window; accepting a move window elsewhere leaves a chat window pending until its expiry. `agreed-draft` (derived from the rulings, never confirmed by the owner) [D41 §3.3; W279 (2); W273]

**B12 — Group meetings.** (1) Whoever calls the meeting tool first in a group, by ledger order, creates the proposal; a later call proposing something else is refused with a result like "someone else has already proposed a meeting; if you agree, use this tool to agree; if you object, say so". Characters call the tool only when fully decided, as a closing action. (2) A new proposal reaches every member who has not yet stated a position; if the group's round cap is reached first, one extra round runs, delivered only to those members (C04). (3) Members interrupted while stating their position are not forced: their unfinished output is dropped and in their next turn they decide from the current context, with a soft engine suggestion that a proposal is open. (4) The group consent window becomes pressable only when every member called in that round has finished (a member stopped by the player counts as finished); it then shows the final participants. (5) Arrivals of a group meeting are reported to the Narrator one by one; if the player says "let's wait for everyone", the Narrator may skip time to the last arrival. (6) Each participating member gets a notice when the player accepts (D1). `ruled` for (1), (3), (5) [W183; W188; W189; W185]; `agreed-draft` for (2), (4), (6) [W184 part; D-A06-12 (9); D-A06-08; D-A06-04]

### C. At and after the meeting time

**C1 — The meeting time T.** For add to tasks, T is the task's time. For comes to you and go now, T is the character's arrival: the press plus its travel time. `agreed-draft` [D-A06-19 (1)]

**C2 — At T the character is registered at the meeting place.** One rule for all kinds: at T the engine **registers** the character at the exact place named in the task (a scheduled arrival item). Registered is not present: only the Narrator makes a character present, and only being present counts as having met. For add to tasks there is **no travel and no departure item**: before T the character is wherever presence refresh or its last scene left it; at T it is registered at the meeting place, wherever it was. From T until the task ends, presence refresh skips it. Reason (owner): a departure at "T − travel time" has no fixed starting point, because presence refresh may move the character at any time. `agreed-draft` [D-A06-26 (1); A05-C09-s2; D82 item 3; D61-T9]

**C3 — The T registration is held while a bring-in waits to be read.** If at T a `set_scene` that brings this character into the player's scene has been generated but not yet read, the T registration is held, like the held drop (C7): read → the character is present → together at T (C4); interrupted → it is registered at the meeting place at the moment of the interruption. The Narrator keeps receiving its notices normally meanwhile. `agreed-draft` [D62 Q2; D61 §9 Q2]

**C4 — Together at T counts as met.** If at T the character is **present in the player's scene**, it is not moved and the task **counts as met: it completes**. The character receives a time-stamped calendar notice in its next tool result, proposed text 「【日历提醒 · {日期} {时间}】你和{玩家角色名}约在{地点}见面的时间到了。你们现在已经在一起，这次见面算是完成了。要不要一起去{地点}，由你根据现在的情况决定。」; the Narrator is told too. The character decides in the scene whether to suggest going there together (through the Narrator's usual move path) or to stay. `agreed-draft` [D-A06-26 (2); D51 Q-a; D61-S9.2-1; D61-T8]

**C5 — Meeting by chance before the end also counts.** A task also counts as met when the character is made present in the player's scene after T but before the task has expired or been dropped (for example brought in by chance ten fictional minutes after T). `agreed-draft` [D81 A05] — whether a calendar notice is sent in that case: Open questions.

**C6 — The same-site window.** (1) **Opens** when the character is registered at the meeting site (the site or a sublocation of it), is not present, and the player is at the **same site**. From then the Narrator is notified (the arrival notice, naming the exact place and its relation to the scene's place), and these notices continue until the Narrator brings the character in or the window ends. (2) **Start** = the later of T and the player's arrival at the meeting site by an accepted move (approval click, or reading in Auto mode); "arrival" is the clock reading after the accepted move's time has been added. For comes to you the player is already at the site, so the window starts at the character's arrival. (3) **Length** = the **meeting wait** setting (one setting for both uses), default **30 fictional minutes**. The deadline is computed and stored when the window starts; a later change of the setting does not move it. (4) **Once only.** Leaving the site does not restart the window and coming back does not open a new one. A rewind to before the window's start means it never existed and does not use up "once"; a rewind into it keeps the stored deadline. (5) **Met:** the Narrator brings the character in with `set_scene`, executed when the player reads it; the task completes and the notices stop. (6) **Dropped:** the deadline passes without a meeting → the task is dropped (作废). The character gets a neutral calendar notice, proposed 「【日历提醒 · {日期} {时间}】你和{玩家角色名}约在{地点}的见面，这次没有见上。你现在在{角色所在地点}。你可以给{玩家角色名}发消息，也可以选择不发。」, never "the other side did not come"; the Narrator's notices stop; the character is released (C10). (7) The window **replaces** the expiry at T + wait when it starts before it. (8) Only a rewind can undo a window, since a `set_scene` is never executed unread. `agreed-draft` [D-A06-28; D62 Q3; D62 N2; D61-T6; D61-T10]

**C7 — The held drop.** If at the window's deadline a `set_scene` that brings this character in, **called before the deadline**, still waits for the player to read it, the drop is held: read → met; interrupted or rewound before it is read → dropped at the moment of the interruption, with the notice stamped then. A `set_scene` called after the deadline is an ordinary encounter, not a meeting. `agreed-draft` [D-A06-28 (7); D61-T5]

**C8 — Expiry at T + the meeting wait.** If the task has not been met and no same-site window has started (the player has not arrived at the meeting site) by **T + the meeting wait**, the task **expires** at that moment. The character receives **one** calendar notice that is both the reminder and the expiry, proposed 「【日历提醒 · {日期} {时间}】你和{玩家角色名}约在{地点}、{约定时间}的见面已经过了{N}分钟，你们没有见到，这次见面已经结束。你现在在{角色所在地点}。你可以给{玩家角色名}发消息，也可以选择不发。」; it may message the player or not. The Narrator receives a system hint at the same moment, marked as only a hint. The task closes as expired and the character is released. There is no separate later expiry. If the player still wants to meet, they arrange it again in chat. Example: T 15:00, the player arrives at 15:20 → window 15:20–15:50, no 15:30 expiry. `agreed-draft` [D-A06-19 (2)–(3); W264 (4) part; D61-S9.2-2; D61-T10]

**C9 — No hint at T.** Neither the character nor the Narrator gets a hint at T itself, except the calendar notice when they are already together (C4). The player's own coming-up and due notifications are separate (D6). `agreed-draft` [D-A06-19 (4); FE-A06-40 part; W274 part]

**C10 — Release.** When a task is dropped or expires, the character is released: it stays registered where it is until the **next presence refresh**, which includes it again and places it from its presence profile. `agreed-draft` [D-A06-26 (5)]

**C11 — A way blocked in the story.** The Narrator may, for in-world reasons, make the meeting place unreachable (closed, no entry); that is game design. Only the player's `/system` channel overrides it. The character will usually ask the player what happened; V1 handles nothing more. `agreed-draft` [D-A06-26 (6)]

**C12 — When a task counts as met.** There is only one scene, so once the character has been made present in the player's scene (the bringing-in `set_scene` executed, i.e. read), the two have met: the task completes and its reminders end. If the character is at the same place but the Narrator has not brought it in, they have not met. `agreed-draft` [W272; W406 part; D-A04-03 (6)]

**C13 — Ledger and rewind.** The T registration, "met at T", "completed", expiry and drop are engine events with a `cause_id`. A rewind to before T undoes them like any event. A reminder or expiry due after the rewind target does not exist in the new world; if the new clock reaches its time and it is still due, it fires again with content written anew. `agreed-draft` [D-A06-26 (7); W399 (2)]

**C14 — Tasks of a disabled character.** A disabled character (in V1: a character the compaction has recorded as dead in the story, see C03/C08) keeps its tasks: they are **not deleted**; when one of its scheduled items fires, it is judged on the spot and skipped. V1 cannot revive characters; a plugin might. What the player's notifications and the task's ending do in that case is open (Open questions). `agreed-draft` [D63 Q8; D81 P15]

### D. What characters, the Narrator and the player are told

**D1 — Every consent-window outcome reaches the character as one notice.** Each outcome reaches the character as one engine notice; it may reply or not (unless "must reply" is on, C04). The wording is neutral and true and names the people involved (the player's character by name, never 对方). All notice strings, history lines and reminder texts are i18n strings (zh and en). Proposed zh texts (final wording is research item R-C1): accepted comes to you 「{玩家角色名}确认了见面：你现在动身前往{地点}，{玩家角色名}在那里等你。」; accepted go now 「{玩家角色名}已经接受，现在动身前往{地点}。」; accepted add to tasks 「{玩家角色名}已经接受：{时间}在{地点}见面。」; declined 「{玩家角色名}拒绝了这次见面。你可以询问{玩家角色名}，也可以选择不发送新的消息。」; unanswered go now / add to tasks expired 「提醒：你和{玩家角色名}的见面（{时间}，{地点}）过期了。你可以询问{玩家角色名}相关内容，也可以选择不发送新的消息。」; unanswered comes to you: the text in B4; in a group, to each participating member 「{玩家角色名}已经接受了{发起角色名}在「{群名}」提出的见面。」. These outcome notices queue like a DM when the character is present or busy, and go to **chat only**, never into the scene. The old hardcoded "the user wasn't there" memory entry stays replaced. `agreed-draft` [D-A06-04 (1)–(2); D61-S9.2-6]

**D2 — Calendar notices.** The meeting-time notices (together at T, expired, dropped) are calendar notices. Each **always carries its fictional date and time**, e.g. 「【日历提醒 · 周三 15:00】…」. It goes into the character's **next tool result** if the character is present in a scene, or its **next call** if it is in chat (where it starts a call like other notices), the same way the Narrator receives engine notices. It sits in the dynamic part of the prompt or a tool result, never in the stable prefix, and is never memory. It is truthful and objective and is never held back by the check-in pause. `agreed-draft` [D-A06-29; D-A06-04 (2); D61-T11]

**D3 — The task list given to characters.** The engine keeps each character's open tasks with the player: pending (unexpired windows) and active (not yet met, cancelled, dropped or expired), whoever registered them. The **full list** is supplied (1) whenever a chat session starts fresh (first start, a restart at the threshold, cold cache or new memory file, after a rewind) and (2) whenever the Narrator brings the character into a scene. It is never inserted into the middle of a running chat session (prompt cache, append-only contexts). Inside a running session, a task registered or changed elsewhere (for example by the Narrator in a scene) reaches the character as a calendar notice. Each entry states its state, the current fictional time and the time the call first appeared (absolute stamps). The prompt says exactly what the list holds (e.g. "your open meetings with {player character}: …"). After a rewind the set is recomputed as of the landing point. A task leaves the set when it is met, cancelled, dropped or expired. `agreed-draft` [D-A06-05; D-A06-21; D70 T2; D81 P03 (recommendation followed)]

**D4 — Notices to the Narrator.** The Narrator receives: the arrival notice, which says the character came for a meeting agreed with the player, names the exact place and continues until the Narrator brings the character in or the same-site window ends (C6); a system hint, marked as only a hint, when a task expires (C8); the notice when they are together at T (C4); group arrivals one by one (B12). `agreed-draft` [W284 part; D-A06-28 (1); W264 (4) part; D-A06-19 (2); D-A06-26 (2)]

**D5 — Engine notices survive interruptions.** When the player interrupts the Narrator, engine notices are never overwritten by tool calls; they are still delivered (the code must check this). `ruled` [W378 sentence 2]

**D6 — The player's own notifications for add-to-tasks meetings.** (1) A **coming-up** notification flies in at the top right of the app window **lead time** before T (setting, default **30 fictional minutes**, maximum **1 year**, adjustable, hot), e.g. "即将开始 · 18:00 · 港口 · 和 Mia 见面" (i18n, names never 对方). It never disappears by itself and stays until closed; closing it does not decline or cancel. (2) At T the same notification changes in place to "现在：和 {角色} 在 {地点} 见面"; if the player had closed it, a new one flies in; if the task completes at that moment because they are together, the line reads "已见面". If the task ends earlier, an open notification updates its line. (3) The notifications are fired by the Scheduler as SSE events, so they wait while the world is paused and follow the flow rate. (4) Further details, not confirmed by the owner: clicking a notification opens the task in the task list; notifications show in every view, the scene included; after a rewind, notifications of tasks that do not exist at the landing point are removed and fire again if reached. (5) When plain real time passes an appointment, the task list shows an "expired" hint in the style of the "new contact" hint; if such a hint would otherwise be lost, the frontend shows it again rather than drop it. `agreed-draft` [D-A06-26 (3); FE-A06-41; FE-A06-43; FE-A06-48; D46 §2.3; W396 (3); FE-A06-13; D62 Q8 / D63 Q8 as read in the decision log (see Conflicts K1)]

**D7 — Outcome lines in the task list and chat history.** Each task's end shows as one objective line with names and the fictional date and time: **"已见面 · 你们当时在一起"** (together at T), **"没有见上"** (window ran out), **"已过期"** (T + meeting wait), **"已取消"** (cancelled). i18n; names never 对方. `agreed-draft` [FE-A06-47]

**D8 — Skips and time jumps list the tasks they pass.** The Narrator's time-jump consent window and the move consent window list the appointments the jump or trip would pass; a player's own skip that passes an appointment shows a one-line non-blocking note, then skips; after every time jump the Narrator's tool result lists every task in the next 48 fictional hours as hints. These rules live in C06. `ruled` / `agreed-draft` [W248; W268; W396 (1); W398 (1); D81 P11] — see C06.

### E. The Scheduler

**E1 — Names.** "The Scheduler" (定时任务) is the engine's chain of wake-ups and everything on it; one entry is a **scheduled item** (定时项). New text never writes "CRON"; ruling texts and owner verbatim answers keep their wording, and code names (e.g. `WELTARI_CRON_DM_GAME_MINUTES`) stay until a code rename. The kind names are listed in E5. `agreed-draft` [D61 §8 vocabulary; D46 §1; W387 family wording]

**E2 — A chain of wake-ups.** Every record carries its fictional stamp. The engine keeps **one list of due items keyed by fictional time** (presence refreshes, reminders, consent-window expiries, arrivals, notifications, timers), derived from the ledger and rebuilt with the world on a rewind. It converts only the earliest item to a real-time moment at the current flow rate and wakes then; on waking it processes every item now due, writing each to the ledger with its fictional stamp, and sets the next wake-up. Pause, idle pause, a flow-rate change, a rewind or the post-rewind freeze cancel and recompute the wake-up at once. There is one entry point, `processDue(world, T)`, used by wake-ups, skips, travel and the post-rewind resume, and the chain is recomputed after every committed write. Guards: a capped re-arm with a check when firing, and an activity-clamped monotonic clock (a machine sleep or hibernation moves the world at most idle threshold × rate). A capped, write-free safety wake is allowed although it polls; otherwise no polling and no empty heartbeat records. No checkpoint row: after a crash the world is rebuilt from the ledger as of its last write and incomplete overdue items fire once, in the fixed order. While a world's clock stands, nothing time-driven fires in it. `ruled` [W387; W422; W423; D-A04-01]

**E3 — Rules counted in fictional time stay in fictional time** at every flow rate (meeting waits, the 30-minute presence refresh, the 48-hour cooldown). The flow-rate setting states the effect plainly (e.g. at 10× a 30-minute meeting wait lasts 3 real minutes). `ruled` [W392 part; W408]

**E4 — Suppressed, voided, dropped.** (1) **Suppressed**: a scheduled item is held, neither fired nor deleted, because a condition blocks it (e.g. the character is present in the scene). It records the event that caused it (`suppressed_by`). When the cause ends, or the cause itself is voided, the engine re-evaluates the item's condition and fires it only if the condition still holds; an occurrence fires at most once. (2) **Voided** means only content cut away by an interruption or a rewind, gone with everything that depends on it. A suppressed item is never "voided" merely because it was held. (3) Since `set_scene` and time tools take effect only when read (C02, C06), an interruption cannot undo an executed move or presence; the re-evaluation of suppressed items therefore applies to rewinds. (4) **Dropped** is a task closed for good by a rule (the same-site window), distinct from both. (5) A character made present is unavailable to the Scheduler: its scheduled items are suppressed or queued according to their conditions. `ruled` for (1), (2), (5) [W418; W383 as amended; W387]; `agreed-draft` for (3), (4) [D-A04-03 (3); D61 §8]

**E5 — The kinds of scheduled item.** (1) **presence refresh** (人物分布刷新), section F; (2) **discovery spots** (探索点投放): explorable spots on unexplored places; (3) **chance events** (随机事件): random events in known places; (4) **check-in prompt** (主动联络提示) and its **check-in pause** (联络暂停), owned by C04; (5) **consent-window expiry** (B4); (6) **missed-meeting reminder** (见面提醒) at T + meeting wait, now also the task's expiry (C8); (7) **arrival** (到达): registers a character at a place, after travel for the "now" windows or at T for add to tasks (C2); (8) **window close** (见面窗口截止): the stored deadline of the same-site window (C6); (9) **player reminder** (日程提醒): the player's coming-up and due notifications (D6); (10) **held message** (待送消息): a message held until it may be delivered. The former "departure / 出发" item is withdrawn. `agreed-draft` [D61 §8; D46 §1]

**E6 — Values derived from settings are stored with their item.** A deadline, an expiry time, a notification time or a window's end is computed when its item is created (or its window starts) and stored with that record. A later change of the setting applies only to items computed after it. Settings themselves are not rewound. `agreed-draft` [D-A06-25 (3)–(4); D61-T7]

**E7 — Long jumps and ordering.** In a long time jump, expiries and reminders fire in time order and reach the Narrator as notices ordered by fictional time (ties by ledger order) after the jump's result; presence is refreshed once at the end. What counts as a long jump is a setting. Every tool and rule states whether it orders by ledger position, by fictional time or both. These rules live in C06. `ruled` [W58; W397 (1)–(3); W188] — see C06.

### F. Presence refresh and encounters

**F1 — Presence refresh.** Every character is a candidate for presence refresh; each run, every **30 fictional minutes**, places only a random subset of characters on the map, so not every character appears. The same character is not placed again within a **48-hour cooldown**. A background setting can place every character on the map (default off; costly); the frontend must handle the crowding. `ruled` [W162; W358]

**F2 — Positions only, never scenes or streets.** Presence refresh places characters at positions (sites and sublocations), never into scenes and never on streets; only the Narrator makes a character present. A character that has never been placed is **at home**; V1 does not handle whether the player knows where that home is; places the player has visited are marked on the map. `agreed-draft` [D-A05-S14 (1)–(2); A05-C09-s1; D61-T12]

**F3 — Who presence refresh skips.** It skips a character that is travelling or bound to an active task; for add to tasks the binding starts at T (before T it may place the character anywhere allowed by F4). `agreed-draft` [W177 part; D-A05-S14 (3); D-A06-26 (1)]

**F4 — Only within reach of an upcoming task.** Presence refresh places a character that has an upcoming task only at positions from which it can still reach the task's place by T. The character's context gets **no** hint text about this (such a line would be out of character; a character must never feel even a little fake). `agreed-draft` [D83 (R4 accepted, hint rejected); D82 item 3]

**F5 — Where presence refresh draws from.** When a character leaves a scene, its reflection updates its own presence profile (its usual places); presence refresh draws the character's position from that profile. Position-only scheduled items (a presence refresh, a T registration) do not wait for a running reflection; only work that needs the character's memory file waits. `agreed-draft` [D67 B; D62 Q7; W31; W35; W197 — owned by C03]

**F6 — Unknown persons appear as "?" until clicked.** Presence refresh may show a person the player has not met as a portrait with a question mark; no profile is written before the player clicks. Clicking generates the person and a short premise (reason, goal) for the Narrator only; in the encounter the name is unknown ("???") and the Narrator builds events so the player gets to know the character. The older "!" encounter pins merge into the "?" portrait. `ruled` [W32; W27 part; W59]

**F7 — The Scheduler map rules are restated, not new, in the A05 info card.** `ruled` [A05-C17]

### G. Tests the code must have (from the decisions above)

`agreed-draft` unless marked. [D61 §6; D82; W378]
- Held drop: deadline passes while a bring-in `set_scene` called before it waits → read → met; interrupted → dropped at the interruption, stamped then; a call after the deadline is not a meeting.
- Once-only window across a rewind; a rewind into it keeps the stored deadline; re-entering the site never opens a second window.
- Stored deadlines and expiry times do not move when the setting changes later.
- Together at T: not moved, task completes, time-stamped calendar notice delivered.
- Add to tasks registers the character at the meeting place at T, never into a scene; no departure item exists.
- Expiry at T + wait fires only if no window has started.
- Every calendar notice carries a fictional date and time and reaches a present character in its next tool result.
- Presence refresh never places into a scene or on a street; skips characters bound to an active task from T.
- The meeting tool refuses a street, a potential place or an unknown place at once, with a reason and a query hint.
- Kind of consent window = site comparison at the call; no comes-to-you window on a street; leaving the site (front street included) expires it; 未回答 arrives at call + 5 minutes.
- The "we'll wait for you" path after a 2-hour refusal (B6 (3)): special tests (owner D82).
- Engine notices survive an interruption of the Narrator (W378, `ruled`).

---

## History

Superseded items and what replaced them. "Part" means the item's surviving part is still in force and is written above.

| Superseded item | Replaced by | Whole / part | Note |
|---|---|---|---|
| W27 (location encounters) | W32 | part | "Nothing is created until the player clicks" kept (F6). |
| W51 (chat to-dos live only in the task system) | W114, then W264 | whole | Folded into one task system. |
| W114 (an invitation counts as registered at the call; its time is its expiry) | W264, D-A06-03 | whole / part | Calls are pending until the player accepts. |
| W172 (one meeting tool; the frontend decides from fields; 2-hour expiry only for go now) | W264, D-A06-17 (1), D-A05-S01 | part | Kind computed from site comparison at the call. |
| W175 (meetings are soft; character may cancel or insist; Narrator reminded) | W264, D-A06-20, D81 P04 | part | Cancel in chat survives (A7); reminders replaced by C6/C8. |
| W177 (CRON skips travelling characters) | D-A06-26 (1), D-A05-S14 | part | Binding for add to tasks starts at T (F3). |
| W184 (a new group proposal triggers every member who has not stated a position) | D-A06-12 (9) | part | Extra round past the cap (B12). |
| W264 (meetings, four points) | D-A06-02, D-A06-17, D-A06-19, D-A06-28, D84 | part | (1) agreed-only and (3) 2-hour cap survive; (2), (4) timing replaced. |
| W272 open question ("what if the Narrator never brings the character in") | D-A06-28 | part | Answered: dropped at the window's deadline. |
| W273 (unpressed windows expire after 2 h) | D-A06-02 (5) | part | Comes to you: 5 minutes and on leaving the site. |
| W274 (appointments handled semantically; no appointment line) | D-A06-05, D-A06-21 | whole | The open-task list is supplied at session start and scene entry. |
| W284 (reminders continue until bring-in or cancel) | D-A06-28 (1) | part | … or until the same-site window ends. |
| W285 ("not seen yet" at the 2-hour check) | D-A06-28 | part | Same-site case is the window; the drop notice says 「这次没有见上」. |
| W378 sentence 1 (a reminder for an unread meeting is correct; "two hours is a long window") | W406, then D-A04-03 (6), D-A06-19 | part | Sentence 2 (notices survive interruptions) kept (D5). |
| W385 (re-issue after a voided trigger, interruption case) | D-A04-03 (3) | part | Re-issue applies to rewinds. |
| W396 (2) (task sources: meeting tool + GM/MCP) | D69 C, D70 T2 | part | The Narrator's task tool added. |
| W399 (one 2-hour setting for card expiry, "not seen" reminder, reminder after start) | D-A06-19, D-A06-02 (5) | part | Consent-window expiry 2 h kept; reminder = expiry at T + 30. (2) rewind rule kept (C13). |
| W403 (timer mechanism goes to a specialist) | W422 | whole | SP19 adopted. |
| W406 ("generated, even unread, counts as met") | D-A04-03 (6), D-A06-28 (7) | part | Met when executed (read); hold covers the deadline. |
| W418 clause on "voided" in W383's CRON sentence | D-A06-28 (6) | part | "Dropped" added as a third word (E4). |
| OPEN-05/06, LATER-11/12 (round-10 invitation details: meet now / later, 2 h expiry, greyed button, reflection records) | W264, W399, D-A06-02, D-A06-19 | part | Superseded in detail; nothing distinct survives except that a task completes when both are present together (C12). |
| B-11 (invitation expiry vs no-show window) | W399, D-A06-19 | whole / part | |
| C-15 (no-show notice wording) | D-A06-19, D61 R8 | part | Wording still research (R-C1). |
| C-34 ("CRON respects registered invitations and tasks first") | D-A05-S14 | part | Presence refresh skips bound characters (F3), within reach (F4). |
| D-A06-07 (no Narrator tasks in V1) | D69 C, D70 T2 | part | The Narrator now registers in scenes (A4). |
| D-A06-27 (character registers an agreed follow-up at its leave, with skip field) | D70 T1, T2, D81 P04 | whole | No task step at a leave. |
| D-A06-20 (a leaving character may cancel with the cancel tool) | D81 P04, D70 T1 | part | In scenes only the Narrator voids; cancel with reason survives in chat (A7). |
| D61 §9 Q1 (leave step), D62 Q1 (in-scene event or Inbox) | D63, D70 T1, T2 | whole | |
| D61 §9 Q2 (hold the T registration) | D62 Q2 | whole | Accepted (C3). |
| D61 §9 Q3 (one or two settings) | D62 Q3 | whole | One setting (C6). |
| D61 N2 (window start reading) | D62 N2 | whole | Confirmed (C6 (2)). |
| D62 Q6 / D63 (meetings and tasks may be on streets) | D67 (tasks only at sites) | part | Settled as the owner's own proposal (conflicts P05). |
| D63 (task tool is a character's normal tool, called on the spot in scenes) | D70 T1 | part | Survives: tasks survive compaction; no task tool during compaction (A8). |
| D67 C (Narrator skill nudges when agreed; asks whether the Narrator should register) | D69 C, D70 T2 | part | The Narrator registers; the nudge survives (A6). |
| D-A06-17 (4) rec (2-hour cap also for the comes-to-you window) | D82 (extension void), then D84 | whole | D84 applies the cap to both "now" windows (B6). |
| D-A06-26 (2) set-out at T − travel, "travelling" state | D-A06-26 (1) | part | Add to tasks has no travel. |
| D-A06-26 (2) "CRON keeps it away from the meeting place's scene" | D-A05-S14 | part | Presence refresh places positions, never scenes. |
| D-A06-26 (5) D46 (departure while in a scene → dropped) | D-A06-26 (2) | whole | Together at T = met. |
| D-A06-26 (6) D46 (wait at the place until T + 2 h) | D-A06-19 (2), D-A06-28, D-A06-26 (5) | part | |
| Owner D48 addendum 1, first half (drop when [T − travel, T] contains now while in a scene) | D-A06-26 (2) | part | |
| Owner D48 item 2 (reminder 2 h after the agreed time) | D-A06-19 (2) | whole | |
| D46 §5 Q2 rec (expires at T + 2 h) | D-A06-19 (2) | whole | |
| D-A06-19 (1)–(2) D43–D45 (reminder "may message", expiry separate) | D-A06-19 (2) | part | One notice. |
| D-A06-05 rec D46 (leaves the list at T + 2 h) | D-A06-05 | part | |
| D-A06-04 (2) "chat only, never into the scene" for all notices | D-A06-04 (2), D-A06-29 | part | Calendar notices reach present characters. |
| D-A06-17 (1) "top-level parent" | D-A06-17 (1), D-A05-S01, D-A05-S10 | part | Address = site. |
| D-A06-20 (leave = character's own act at generation) | D-A06-20, D-A02-01, D-A04-03 | part | Then D81 P04 (above). |
| D42 §3 Q6 rec (same-address meeting active at the call, no window) | D-A06-03 | whole | |
| D43 §4 Q4 rec (window stays pressable after leaving) | D-A06-02 (5) | whole | |
| D44 rec "parent = one level up" | D-A06-17 (1), D-A05-S01 | whole | |
| Scheduler kind 8 "departure / 出发" | D-A06-26 (1) | whole | Becomes the arrival at T. |
| Scheduler kind 6 "missed-meeting reminder" (reminder only) | D-A06-19 (2) | part | Now also the expiry. |
| "CRON" wording in W383, W385, W390, W162, W358, W360, W59, W420, W28 | D61 §8 vocabulary | part (wording only) | E1. |
| D61 vocabulary "card", "same-address card", "card expiry / 卡片过期", "card outcomes" | owner D82 rule | part (wording only) | Now "consent window", "comes to you"; zh label open (Conflicts K5). |
| FE-A06-40 (no meeting-start hint; rec 正在赶来 at set-out) | FE-A06-41 | part | No hint at T stays, except the together-at-T notice (C9). |
| FE-A06-11, FE-A06-21 (正在赶来 from the call) | FE-A06-32 | part | From the press (B10). |
| FE-A06-24, FE-A06-33 (reminder and expiry settings) | FE-A06-47, SET meeting wait | part | |
| FE-A06-45 ("已作废 · 当时你们在一起"), FE-A06-46 (waits until T + 2 h) | FE-A06-47 | whole / part | |
| July 2026 week-11 code rules (freeze notice, ×1/×2/×4 backoff, hardcoded "user wasn't there" entry) | D-A06-15 (4), D-A06-04 | whole | |
| SET meeting reminder 30 min after arrival | SET meeting wait | whole | |
| SET lead time (and D62 Q8 as indexed: default 240) | D63 Q8, a later correction | part | Default 30, maximum 1 year (Conflicts K1). |

## Open questions

Each: what is asked, and any recommendation already on record (whose).

1. **Same-site window for all three kinds** (D61 N3, D62 N3). D61 applied the window to all three consent-window kinds; the owner asked what the window is, it was explained in the discussion (D63 context), and the owner has not confirmed. *Rec (D61):* all three kinds; for the "now" windows it ends at the same moment the expiry would.
2. **Together at T = met** (D61 N1, conflicts A01). The owner wrote both 「…则活动作废」 and then 「算见到，任务完成」 (D51 Q-a); D61 uses "met". *Rec (D78 review):* keep "met" and confirm, because FE-A06-47's wording depends on it. My note: D81 A05 (met by chance counts as met) points the same way.
3. **Calendar notice when met by chance after T** (D81 A05 follow-up). The owner said a chance meeting after T counts as met; whether the character also gets a time-stamped notice was not answered. *No recommendation on record.*
4. **Narrator notice only when the player is in the same site** (D62 Q2 sub-question; conflicts P13 (d)). The recommendation on record in the D63 context was "same site"; the owner never confirmed. *Rec (on record):* same site.
5. **A disabled character's task** (D65 Q3, RT-75). Do the player's notifications still fire, and how does the task end? *Rec (D65):* the player's own notifications fire; character-side items are judged and skipped; the task closes at T + wait as expired; an open window ends at its stored deadline. Now that disabling means an in-story death decided by compaction (D81 P15), the owner should re-check this.
6. **Repeatable draws at a rewind** (D65 Q2). Do presence refresh and chance events draw the same way again in the new world? *Rec (D65):* yes, seeded by world-line origin and occurrence time.
7. **The Narrator's task: which rules apply at T?** The sources say who registers in scenes (A4) but not which kind of task results. *Rec (mine):* a Narrator-registered task follows the add-to-tasks rules (registration at T, same-site window, expiry, player notifications), and its place follows B8.
8. **Outcome notices for the Narrator's in-scene consent windows.** D1 sends consent-window outcomes "to chat only, never into the scene", and characters in scenes need not know about registration (A5). Does a character get any notice when the player accepts or declines a Narrator task window? *Rec (mine):* no outcome notice in the scene; the character receives the task in its next task list or as a calendar notice in a running chat (D3).
9. **The form of the 2-hour refusal** (D82, D84). Is 「我现在很远，要不以后见？」 the text of the tool result, a suggested reply, or what the character must say? *No recommendation on record.*
10. **Which positions count as "within reach" for presence refresh** (D83 R4). With several upcoming tasks, or none reachable in the presence profile, what happens? *Rec (mine):* use the earliest active task; if no reachable position exists, leave the character where it is for that run.
11. **GM/MCP tasks** (D39 Q4, owned by C10). Do they need the player's consent, and are they also limited to appointments (A1)? *No recommendation on record.*
12. **Ranges of the task settings** (D61 Q8, partly answered). Lead time: maximum 1 year (D63); the engine enforces a minimum and maximum (D63 context). Still open: ranges of the meeting wait and the check-in pause threshold. *Rec (D61):* meeting wait 10–120 fictional minutes; check-in pause threshold 1–10.
13. **A go-now press while a Narrator consent window is pending** (B11). Derived from the rulings; confirm.
14. **Notification details** (D6 (4), D46 §2.3): click opens the task, shown in every view, removed after a rewind and fired again if reached. Not yet confirmed by the owner; confirm.
15. Cross-referenced open items owned elsewhere: D65 Q1 (no grace before a stored deadline at a rewind landing, C09), D65 Q6 (may a reflection move a character away from a task it is bound to, C03; *rec D65:* no), A05-C08 and A05-C10 (map markers, which homes and placed characters show, C07), D45 calendar-view idea (C11).

## Research items

- **R-C1 — Notice wording** (D61 R8): calendar notices, 「这次没有见上」, the expiry notice, the together-at-T notice; neutral and true. [D61 §7 R8; C-15]
- **R-C2 — Cancel reason wording tested with real models** (D61 R12). The leave-step part is moot after D70 T1 / D81 P04; the cancel reason in chat remains. [D61 §7 R12]
- **R-C3 — One fixed order for items due at the same instant**: registrations and arrivals → meeting checks → deadlines → notices → presence refresh → check-ins, Feed, chance events; ties by due time, then the creating event's ledger position. [D65 RT-02, RT-15]
- **R-C4 — Repeatable draws** for presence refresh and chance events at a rewind. [D65 RT-14, RT-18; Open question 6]
- **R-C5 — Each presence refresh reads the presence-profile version committed at its own ledger position**; divergence after a re-run reflection accepted. [D65 RT-59]
- **R-C6 — A per-kind table in the Scheduler design: "stored at creation" vs "read at fire".** [D65 RT-65]
- **R-C7 — A disabled character's task and the player's notices.** [D65 RT-75; Open question 5]
- **R-C8 — A notification whose time is already past at creation** fires once at creation, never back-dated; common now that the lead time may reach 1 year. Held outcomes resolve at a rewind landing stamped with the new world's landing time. [D65 RT-25, RT-32, RT-37]
- **R-C9 — Fire and delivery are separate events** for every notice (fired but not delivered = queued in the new world). [D65 RT-40, RT-41]
- **R-C10 — Scheduler job keys carry the world id** (world id + creating event id + due time); the new world derives its due list from its own ledger. [D65 RT-13, RT-20]
- **R-C11 — The comes-to-you "未回答" item** is created with the window (due = call + 5 minutes, stored); leaving only closes the window for the player. [D65 RT-35]
- **R-C12 — Inbox deliveries as scheduled items** with a stored due time. [D65 RT-77]
- **R-C13 — Plugin scheduled items**: ledger-derived, keyed per world, namespaced `plugin:<name>:…`; a missing plugin's items parked; items whose owner is missing judged and skipped. [D65 RT-79; D66 PC-14, PC-15]
- **R-C14 — Rewind invariants** for the Scheduler (one clock never back-dated; the due list is the new world's own projection; fire at most once per world; derived values travel with their record). [D65 §4 invariants]
- **R-C15 — Notification stacking**: newest on top, up to three visible, the rest folded into "还有 x 条". [D46 §2.3 rec]
- **R-C16 — Streets in V1** (D64): tasks stay at sites; whether the player may stand on streets is with the map session. [D64; D69 S1]
- **R-C17 — One general rule for when a tool is offered** (owner research item): the Narrator's task and void tools, the disable re-check tool and others depend on conditions; the owner will study a uniform rule. [D85]

## Conflicts found while writing

- **K1 — Lead-time default: 30 or 240?** Ids: D62 Q8, D63 Q8, SET lead time, FE-A06-41, FE-A06-43, conflicts B08, the D78 line of the decision log. The owner wrote 「提前量设240，但引擎能够允许一个最大数吗？」 (D62) and then 「Q8能不能放到1年？」 (D63). The index rows read D62 as "default 240"; this was later corrected to "default stays 30, maximum 1 year; 240 was only a proposed maximum". Example: a meeting at 18:00 shows "即将开始" at 17:30 (default 30) or at 14:00 (default 240). *My recommendation:* write 30 / 1 year as corrected (done above), and confirm with the owner once, because the D62 sentence can also be read as setting the default to 240.
- **K2 — What "same address" means for consent windows.** Ids: D-A06-17 (1) (address = site), D63 (same street = same address), D67-same-address (same street within the same area), D67 (task places only at sites). Example: the player stands on 中山路 and Mia proposes coming to them. Under D-A06-17 no comes-to-you window can arise (no site); under D67-same-address the street within the area is an address. *My recommendation:* since task places are sites only, consent windows compare **sites** (as written in B1); keep D67's street-based address for the map and address display (C07). Confirm.
- **K3 — "Appointments only" vs the Narrator registering "see you Saturday".** Ids: D69 C (「明天见」 should not go to the task system) vs D69 C (later in the same answer) and D70 T2 (the Narrator registers 「周六见」 when 100 % agreed). Example: in the café Mia says "see you Saturday, maybe". *My recommendation:* the line is firmness: a firm, agreed time and place becomes a task (A4), a vague one stays in context (A1). Confirm.
- **K4 — When the Narrator is nudged.** D67 C: the skill nudges "as soon as agreed, not at the leave"; D69 C: an engine hint in the `set_scene` result when a character leaves. Not exclusive. *My recommendation:* both, as written in A6.
- **K5 — "Card" vocabulary.** D61's vocabulary and notices use "card", "same-address card", "card expiry / 卡片过期", "card outcomes"; owner D82 forbids "address card" and "card" for these frontend windows. Example: the settings page label "卡片过期". *My recommendation:* "consent window", "comes to you (她来找你)", "consent-window expiry"; the zh label for the expiry setting needs the owner's choice.
- **K6 — The 2-hour cap for comes to you: void (D82) or applied (D84)?** D82 declared the "extension to the same-address card" void; D83/D84 then clarified that comes to you also involves the character's travel, and the owner accepted the cap for both "now" windows. *My recommendation:* the later D84 wins (written in B6); D82's "void" concerned the earlier, mistaken framing.
- **K7 — FE-A06-40 "no hint at a meeting's start" vs the calendar notice at T** (conflicts B07). Example: at 15:00 Mia, in the player's scene, receives 「【日历提醒 · 周三 15:00】…」. *Recommendation (D78 review, which I share):* FE-A06-40's first sentence holds with one exception, the together-at-T notice (C9).
- **K8 — The rulings body still says "two hours".** W392's example ("2-hour meetings"), W264 (3)–(4) and §8.6 speak of a 2-hour reminder; the current wait is 30 fictional minutes (C8). Only the travel cap and the consent-window expiry are still 2 hours. *My recommendation:* read every older "2-hour reminder" as replaced; no owner question needed.

## Cross-references (items whose primary component is elsewhere)

| Topic | Items | Primary |
|---|---|---|
| Time jumps list tasks; consent for time; player skips | W11, W168, W174, W176, W248, W268, B-03, W392, W397, W58, W188, D-A04-01 | C06 |
| Presence profiles, reflection, positions | W24, W31, W34, W35, W86, W157, W197, A05-C09-s3, D62 Q7, D67 B, D65 Q6, D65 RT-60 | C03 |
| Chat handoff and open tasks at scene entry | W113, W125, W140, W141, W146, W190, D-A06-21 | C04 |
| Meeting tool in chat, groups, check-ins | W46, W256, D-A06-08, D-A06-12, D-A06-12 (9) rec, D-A06-15, A06-C10 sub 2, C-16, round-26 note, D61 vocabulary (check-in), FE-A06-37, D65 RT-35, D65 RT-77 | C04 |
| Narrator: notices, presence first, waiting for the reader, nudges | W33, W36, W50, W166, W173, W180, W383, W390, D-A04-03, D67 C, D69 C nudge | C02 |
| Registered items in compaction | W341, W344 | C08 |
| Sites, streets, places characters may name | W59, D-A05-S01, D-A05-S10, D-A05-S13, D-A05-S14, D61 Q6, D61-T12, D63 Q6, D63 same street, D64 keep streets, D67 encourage sites, D67 same address, A05-C08, A05-C10 | C07 |
| Rewind: invariants, keys, held outcomes, grace | D61-T6, D65 INV, D65 Q1, D65 RT-13/20, RT-25/32/37, RT-33, RT-40/41, D65 kinds | C09 |
| GM/MCP and plugins | W28, D39 Q4, D65 RT-76, RT-79, D66 PC-14/15 | C10 |
| Task list, notifications, settings | C-05, D45 calendar view, D46 §2.3 stacking, D61 Q8, D61-T7, D62 Q3, D62 Q8, D63 Q8, FE-A06-11, -13, -21, -24, -32, -33, -41, -43, -45, -46, -47, -48, -49, SET check-in cadence, SET check-in on, SET lead time, SET meeting reminder, SET meeting wait, SET stored values, SET window | C11 |
| Old wording and still-asked items | R13 still-asked (sleep vs map, void vs suppressed, leave split, world tasks: answered by W417–W420) | C06 |
