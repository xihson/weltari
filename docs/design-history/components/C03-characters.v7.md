# C03 — Characters

How a character works: her one context, her tools, her time at your table, her memory, and who she is to you.

Written on 2026-11-15. It holds the owner's decisions up to D89 part 13, message 45. This version, v6 of 2026-11-16, also holds the decisions of D89 part 14 and the owner's eight comments on the page of v5; their rows carry the Id `D89-14.n` or `D89-14.c`. Version v7 of 2026-11-18 also holds the owner's answers of D89 part 15 to the holes of that merge; their rows carry the Id `D89-15.1`. It replaces `C03-characters.v4.md`. To understand a situation, read its first view: the title, the answer, the table, the pictures and the steps. The exact rules, for building, are folded away under each situation.

**The people.** You (the player), the Narrator, the Engine. Mia and Lin are with you. Ren and Noa are elsewhere. Mia, Ren and Noa are members of the weekend group.

## 1 — Characters in one page

```mermaid
flowchart TD
    A["Mia has one context. Everything she receives lands in it, each item with its time and a label"] -->|"The scene"| B["The Narrator calls her, and she answers with say, attempt or whisper"]
    A -->|"Your DM"| C["Elsewhere it starts her run, and she answers with the DM tool. At your table it waits until she has left"]
    A -->|"A group"| D["It reaches her everywhere. At your table she answers in the group before she speaks"]
    A -->|"A notice"| E["A reminder, for example. Elsewhere it starts her run. At your table it comes along with her next run"]
    A -->|"Reflection"| F["When her context has grown long, and every time she leaves a scene, she reads it back, rewrites her memory, and goes on with a shorter context"]
```

A character is one model with one context and one list of tools. She is the same person in the scene and in chat: what you wrote her by DM in the morning, she still knows at the café table in the afternoon.

She works in runs. Something arrives, she calls tools until she stops, and she has one run at a time. Where she is decides what a call does: it works, it waits, or it is refused with a reason.

While she sits with you, the scene goes first and her phone waits. The Narrator and the characters write ahead of you, and what has not been shown to you has not happened yet.

Her memory is made in one way only: she reflects.

## 2 — Find by case

| The question | Where |
|---|---|
| Does Mia still know at the table what I wrote her by DM this morning? | §4.1 |
| Why was her tool call refused? | §5.2, §5.3 |
| I write to Noa again while she is still answering. | §6.3 |
| Noa does not answer my DM. Can she stay silent for ever? | §6.6 |
| Mia whispers to me. Who knows what she said? | §7.4 |
| Mia sits with me and I DM her. When does she get it? | §7.6 |
| A reminder of hers falls due while she sits with me. | §7.7 |
| She said something that I have not read yet. Has it happened? | §8.2 |
| I interrupt in the middle of the Narrator's round. What is lost? | §8.4 |
| I write in the weekend group myself while Mia sits with me. What happens to the scene? | §9.3 |
| Ren writes in the weekend group while Mia sits with me. Does she answer? | §9.6 |
| Why has her group message not gone out yet? | §9.7 |
| Mia has left the café. When does she get what waited for her? | §10.3 |
| When does she reflect, and what does she still have afterwards? | §12.1, §12.5 |
| I quit in the middle of a scene. What do I find when I come back? | §13.3 |
| What does she remember of last week? | §14.1 |
| Where is she when she is not with me? | §15.1 |
| Why does she show as "???", and when can I DM her? | §16.1, §16.6 |
| I ask a passer-by her name. | §18.3 |
| She has died in the story and still answers my DM. | §19.2 |

## 3 — Words you need

| Word | What it means |
|---|---|
| Context | Everything that is sent to her model. She has one, for the scene, her DMs and her groups (§4.1). |
| Label | The line on every item in her context that says who sent it, where and by what (§4.2). |
| Run | One stretch of her work: something arrives, and she calls tools until she stops (§6.1). |
| Notice | A line that the engine hands her, a reminder for example (§7.7). |
| Present | She is with you in the scene, from the moment you have read the change of scene that names her (§7.1). |
| Horizon | What someone can see or know from where she is. Everyone at the table shares yours (§8.2). |
| Read | A sentence is read when its first letter is shown to you (§8.1). |
| Interruption | You act while text is unread. Everything that was not shown to you is cut (§8.4). |
| Takes effect when read | A call that changes a fact is written ahead and counts only when you have read up to it (§8.3). |
| The hold | Her group message goes out only when you have been shown every piece of scene text in her context (§9.7). |
| Leave | The Narrator writes her out of the scene, and you have read up to it (§10.1). |
| Reflection | She reads her context back, rewrites her memory, and goes on with a shorter context (§12.1). |
| Memory entry | What a reflection writes down about one stretch, with one index line. Its code name is EVENT (§12.4). |
| Known, contact | Known: you have met her in a scene and know her name. Contact: a known character who has left your scene once (§16.6). |

## Part I — How every character works

## C03 §4 — One context, and every item has a label

Everything a character receives lands in one context, and each item says who sent it, where and by what.

She is one person: what you wrote her by DM in the morning, she still knows at the café table in the afternoon.

**More people.** Kai is your character in the world, and every label names you so.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 4.1 | She knows at the table what you wrote her by DM | One harness, one context |
| 4.2 | How she tells a DM from a word at the table | The label, the hint, the closing line, the time stamp |
| 4.3 | Words she never reads | Nothing out of character |
| 4.4 | Her context after a rewind or an edit | The delivery record and rebuilding |

### 4.1 She knows at the table what you wrote her by DM

Her context is everything that is sent to her model: DMs, groups, the place she is in and every notice go into this one context, one after the other.

| When | Her context |
|---|---|
| You close the chat panel, wait for a long time, or go elsewhere | Nothing is cut and nothing starts again. Her next call only costs more. |
| It has grown too long | A reflection shortens it, and she goes on with her memory and the most recent part (→ §12). |

| Time | From where | What stands in Mia's context |
|---|---|---|
| Before all | The fixed part | Her tool list, her prompts, her memory file, the summaries of her memory entries |
| 14:05 | DM | Kai: "Are you free today? I have news." |
| 14:06 | Her own call | DM tool: "Yes. The café at three?" |
| 14:30 | Weekend group | Ren: "Who is coming on Saturday?" |
| 14:31 | Her own call | Group tool: "no reply" |
| 15:00 | The café | She comes in. Kai and Lin sit at the table |
| 15:02 | The café | The Narrator's sentences, and Kai's line |
| 15:03 | Her own call | Say: "You wrote that you had news." |

1. 14:05 **You** DM Mia.
   > DM — You: "Are you free today? I have news."
2. **Mia** answers in the DM.
3. 14:30 **Ren** writes in the weekend group, and Mia lets it pass.
4. 15:00 **The Narrator** brings Mia into the café.
   Coming in is one more item in the same context. She gets no summary and no fresh start.
5. **Mia** speaks at the table and knows your DM.
   > Mia says: "You wrote that you had news."

**The rules**

*One of each*

| What holds | Id |
|---|---|
| Each character has one harness, one continuous context and one full tool list. A harness is one model-driven role with its own prompt and tools; the engine is designed around two, the Narrator's and the character's. | `C03-30` |
| The Narrator and every character are tool loops, like a coding agent. Each compaction updates the memory and world files. | `C03-30` |
| The Scheduler can call her harness too, so that she writes: for a check-in, and for a functional character's mail. | `C03-30` |

*What goes in*

| What holds | Id |
|---|---|
| DMs, groups, the place she is in and everything else she receives go into her one context, with her own thinking, tool calls and tool results. | `C03-30` `C04-A5` |
| The context starts at her first call and grows run by run until her next compaction. The fixed part starts it: tool list, prompts, memory file, the summaries of her memory entries (EVENTs). History is everything after that. | `C03-30` `C04-A5` |
| Entering a place where others are is a message like any other. There is no RECAP, no chat restart, no scene-entry package and no rolling chat summary. | `C03-30` `C04-I4` |
| There is no session per conversation. Going elsewhere, closing the chat panel, a long pause or a lapsed cache change nothing; a cold call simply costs more. | `C04-A5` |

*The horizon*

| What holds | Id |
|---|---|
| The horizon principle stands: she never receives anything outside what she could see or know. | `C03-30` |
| Everyone who is together shares the same horizon: the player, the Narrator and the characters who are present. That the engine writes ahead of the player does not change this (→ §8). | `SP59-A1` |

*Why it is built this way*

| What holds | Id |
|---|---|
| The design goal, in the owner's words: a minimalistic architecture that at the same time gets the most out of the model's intelligence; characters plan and decide for real. The one harness was chosen for this reason. | `C03-30` |
| A character is not given restrictions that conflict with each other, because a model that is unsure what to do first writes worse. | `SP59-C22` |
| A suggestion for implementation, not a rule: send every valid piece of content to her context, reminders too when their time has passed. | `SP59-C24` |

**Edges**

| If | Then | Id |
|---|---|---|
| She has never been in a place with others before | Nothing is prepared for it. Her tool list already holds the tools for speaking and acting (→ §5.1). | `C03-30` `C03-33` |
| A plugin hands her an item | It lands in the same context, with a label of its own (→ §4.2). | `C03-31` |

**Not settled.** Nothing.

**Told elsewhere.** Her one tool list → §5 "One tool list, and where each tool works". What a run delivers to her while she is with you → §7 "While she is with the player". How her context is shortened, and what she has afterwards → §12 "Reflection". The Narrator's own context → C02.

**History.** The content is that of v4; the sentence on the shared horizon and the two last rows of "Why it is built this way" came after it.

### 4.2 How she tells a DM from a word at the table

Every item carries its fictional time, a label that says who, where and by what, a hint on the tool that answers it, and a closing line on where she is and who hears her.

| When | The item |
|---|---|
| It reaches her later than it was sent | It keeps the time at which it was sent. Ren's message of 12:05 that reaches her at 19:00 says 12:05. |
| Several items reach her in one run | Each stays an entry of its own, in the order of their times. Nothing is folded together. |

| What arrives | Time and label, in example words | Hint: the tool that answers | Closing line: where she is, who hears her |
|---|---|---|---|
| Your DM, while she is at home | "14:05. Kai sent you a private message on the phone:" | "Answer with the DM tool." | "You are at home, alone." |
| Ren's group message, while she is at home | "14:30. Ren wrote in the weekend group:" | "Answer with the group tool." | "You are at home, alone." |
| Ren's group message, while she sits with you | "15:05. Ren wrote in the weekend group. You are in the café with Kai and Lin:" | "Answer with the group tool." | "Kai and Lin are with you." |
| A sentence at the table | "15:02. In the café:" | "Use say for what you say, attempt for what you do." | "Kai and Lin hear you." |
| A notice | "18:30. A reminder from your calendar:" | None. A notice needs no answer | "You are at home, alone." |

**The rules**

*The label*

| What holds | Id |
|---|---|
| Every item she receives says who, where and by what, in the form "xx sent you, in yy or by zz: …". This covers DMs, groups, what happens where she is, and third-party plugins. | `C03-31` `C04-A13` |
| The send tools and the messages state the source: this is a private message, this is a group message, this is from the place where you are. | `C04-A13` |
| The "by what" comes from the world's own description of how people communicate. | `C04-A13` `reading` |
| Labels and hints are never out of character and name people as they are in the world (→ §4.3). | `C03-31` `C03-18` |

*The hint*

| What holds | Id |
|---|---|
| A DM carries an in-world hint such as "a private message sent from a communication device; answer it with the xx tool". | `C03-31` `C04-A13` |
| A group message carries the same kind of hint, with the group tool. | `C04-A13` `reading` |
| What reaches her in the place where she is with others needs only a prefix. Every call of the Narrator carries the hint: use the xx tool for what you say, use attempt for what you do. | `C03-31` `C04-A13` |
| That hint is on every call, not only the first, so the engine needs no record of whether she has been with others before. | `C03-31` |
| A group message that reaches her while she is with the player says in its label that she is here, with whom, and which tool answers it. | `C03-31` `C04-A13` |

*One entry per item*

| What holds | Id |
|---|---|
| A run can receive items of several conversations. There is no folding: each item stays its own entry, with its own label. | `C03-31` `C04-A15` `reading` |
| Each entry ends with a short in-world closing line that says where she is and who hears her. This line and the labels are one mechanism. | `C03-31` `C04-A15` `reading` |

*Time*

| What holds | Id |
|---|---|
| Every message sent to a character carries its true stamp of fictional time: the time at which it was sent. | `SP59-C13` `C04-A10` |
| Items reach her in the order of fictional time. This holds for a notice and an input alike. | `SP59-C13` |
| A notice that is sent to her again keeps the stamp of its firing. | `SP59-A10` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| A message waited for hours, behind an open round of the Narrator or until her leave | It carries the time at which it was sent, and she is told the current time with it. | `SP59-C13` |
| A third-party plugin sends her an item | It carries a label of the same form. | `C03-31` |

**Not settled.** The exact wording of labels, hints and closing lines is written in the naming round; SP45 holds drafts. Research: whether private content surfaces in groups. The closing line and the rule on DM content in groups (C04 §7) are in place; the leak test proposed in SP36 is planned.

**Told elsewhere.** What a run delivers to her while she is with you, and in which order → §7 "While she is with the player". Which tool answers what → §6.4. The form of the time stamps in chat → C04 §4 "What chat is". A notice whose delivery was cut → §8 "What the player has not read yet".

**History.** Changed since v4: the label of a group message to a character who is with you; true time stamps, and delivery in the order of fictional time.

### 4.3 Words she never reads

Nothing in her context is out of character: she never reads the word "scene", never "the User", and never a line that announces the engine's help.

| The engine means | She never reads | She reads |
|---|---|---|
| The scene | "You are in a scene." | "You are in the café, with Kai and Lin." |
| The player | "the User", "the human" | "Kai" |
| Another character | "the AI" | "Lin" |
| Help behind the curtain | "The engine gets you there on time." | Nothing. She is simply placed where she can still arrive in time |
| What she may do at the table | "Kai is already there." | "You can take part." |

**The rules**

*Never fake*

| What holds | Id |
|---|---|
| A character must never feel even a little fake. Help that the engine gives behind the scenes is not announced in her context. | `C03-18` |
| Example: presence refresh places a character with an upcoming task only where she can still arrive in time. No line such as "the engine gets you there on time" is added to her task list. | `C03-18` |

*The word "scene"*

| What holds | Id |
|---|---|
| A character never learns the concept "scene". No text she sees may use the word: tool descriptions, refusals, prefixes, plain lines, notices, reminders, reflection prompts, field names. | `C03-18` `C04-A14` |
| Such texts use in-world words: the place, and who is there. | `C03-18` `C04-A14` |

*People*

| What holds | Id |
|---|---|
| Her context names people as they are in the world. It never says "the User" and never uses labels such as human or AI. | `C03-18` `C04-A14` |
| The names of her tools must not look out of character: not `user_turn`, for example. They are named with the tool-design rules (C12). | `C04-B2` |

*"Take part"*

| What holds | Id |
|---|---|
| Where a text tells a present character what she can do, the wording is that she takes part, not that the player's character is already there. | `C03-18` |

**Edges**

| If | Then | Id |
|---|---|---|
| A refusal has to tell her that she is not with the others | It says so in in-world words, never with "scene" (→ §5.3). | `C03-50` `C03-18` |
| A check-in asks her whether she wants to write | Its wording stays in her context like any entry, so it reads in character (→ C04 §10). | `C04-G4` |

**Not settled.** Research: whether a neutral context, with people named as they are in the world, reduces favouritism towards the player.

**Told elsewhere.** Labels and hints → §4.2. The reasons a refusal gives → §5.3. How the chat prompt is worded → C04 §4 "What chat is".

**History.** The content is that of v4.

### 4.4 Her context after a rewind or an edit

The engine records what every model call delivered to her, and builds her context again from that record whenever it has to.

| When | Her context |
|---|---|
| You rewind | It is built again from the record: what had been delivered to her and shown to you by the chosen time. |
| You edit her | It is built again at her next call. |
| She gains a memory | It arrives when a reflection switches her context, or as an entry added at the end. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant M as Mia
    P->>E: 14:05 DM "Are you free today?"
    Note over E: the record, a run of Mia starts
    E->>M: your DM, with label and time
    Note over E: the record, this model call delivered the DM to Mia
    M->>E: time tool
    E-->>M: the result
    Note over E: the record, this model call delivered the result to Mia
    M->>P: DM "Yes. The café at three?"
    Note over E: the record, the run of Mia is closed
```

**Another case: you rewind to 14:50.**

| Sentence | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Delivered to Mia by 14:50 | ● | ● | ● | ● | |
| Shown to you by 14:50 | ● | ● | ● | | |
| Mia's context after the rewind | ● | ● | ● | cut | |

Heavy line after sentence 3: you have read to here.

1. 14:49 **The Narrator** writes sentence 4, and Mia receives it with a call.
2. 14:51 **You** read sentence 4.
3. **You** rewind to 14:50.
4. **The Engine** builds Mia's context again from the record.
   Sentence 4 had been delivered to her by 14:50, but it had not been shown to you by then. It is not in her context.

**The rules**

*The record*

| What holds | Id |
|---|---|
| The engine records a delivery event per character per model call: what that call delivered to her. | `C03-35` `C04-A17` |
| A record names its recipients, so a whisper stays with the one it was said to. | `C03-35` |
| A run is a unit of its own in the record, with a start and a close. | `C03-35` |

*Rebuilding*

| What holds | Id |
|---|---|
| A character's context is rebuilt from these records, not from commit order. | `C03-35` `C04-A17` |
| After a rewind the rebuilt context holds what was delivered to her and read by the player at or before the chosen time. | `C03-35` `C04-A8` |
| The second condition, "read by the player", applies to what stands in the reading order of the place she shares with the player. Chat messages and notices are real events. | `C04-A8` `reading` |
| A player's edit to a character rebuilds her context on her next call. | `C03-35` `C04-A18` |
| An edit by the GM or by an MCP agent does the same. | `C03-35` `reading` |

*How a rewind rebuilds it*

| What holds | Id |
|---|---|
| The engine takes her delivery records up to the chosen time and finds the first void entry: content of the place that the player had not read by then, or anything generated from such content, her own tool calls included. | `C04-A8` |
| The engine cuts her context from that entry to its end. A context changes only by appending or by a cut from its end; nothing in the middle is ever changed. | `C04-A8` |
| Every entry behind the cut point that is still valid is delivered again as input: a sentence the player had read, a notice that had fired, a message that had been delivered. | `C04-A8` |
| In the world after a rewind no model call starts before the player's first input, so the entries are delivered again after it. | `C04-A8` |
| Her thinking after the cut is gone, and her first call is a cold call. | `C04-A8` |

*New memory, and what is never stored*

| What holds | Id |
|---|---|
| New memory arrives through the compaction switch or as an appended entry. | `C03-35` `C04-A18` |
| What can be worked out from the record is not stored as a mark: the count of her silences (→ §6.6), and whether she owes a group answer (→ §9.10). A rewind therefore gives the right value. | `C03-44` `SP59-C5` |

**Edges**

| If | Then | Id |
|---|---|---|
| Void content lies in the middle of what was delivered. Mia received the sentences up to 6 and said a line, which takes its place after sentence 8; then she received 7 and 8. You rewind to the moment at which you had read sentence 7 | Her line is void, and sentence 7, which is valid, sits behind it. The engine cuts her line, 7 and 8, and delivers sentence 7 again. | `C04-A8` |
| You interrupt instead of rewinding | The same cut is made at your reading position (→ §8). | `C04-A8` `C03-40` |

**Not settled.** Nothing.

**Told elsewhere.** The cut at an interruption, step by step → §8 "What the player has not read yet". The owed group answer, read from the record → §9.10. The rewind as a whole → C09. What chat shows after a rewind → C04 §14 "Compaction, rewind and quit, as chat shows them".

**History.** The content is that of v4; the steps of the rebuild stood in C04 (A8) and have their home here.

## C03 §5 — One tool list, and where each tool works

She has every tool from her first call, and where she is at the moment of a call decides whether it works, waits or is refused.

A tool that does not fit is refused, never taken away: a list that stays the same keeps the cache, and a refusal tells her something true about where she is.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 5.1 | The tools she has | One full tool list |
| 5.2 | The same tool, at home and at your table | Which tool works where: the matrix |
| 5.3 | What a refusal tells her | Refusals of two kinds; three refusals in a row |
| 5.4 | Things she has no tool for | Tools a character does not have in V1 |
| 5.5 | She cannot change the world by herself | Calls that take effect when read; plugins |

### 5.1 The tools she has

One list serves chat, the place she shares with others, and reflection, and it holds every tool from her first call.

| When | The list |
|---|---|
| She has never been in a place with others | It already holds say, attempt and whisper. |
| A tool does not fit where she is | The tool stays in the list. The call is refused (→ §5.2). |

| Tool | What it is for | Kind |
|---|---|---|
| Say and attempt, one tool with fields | Say: she speaks aloud to those who are with her. Attempt: she does something, and the Narrator says what comes of it. A field may stay empty | Scene tool |
| Whisper, a tool of its own | She says something to you alone | Scene tool |
| DM tool | A message to you | Chat tool |
| Group tool | A message to a group she belongs to | Chat tool |
| Event tools, one for each place | She proposes, joins or leaves a planned meeting, in a DM or in a group | Chat tool |
| Look-up tools | The time, travel time, where she is, places, her memory, her chat records | Read only |
| Reflection tools | Her view, her presence profile, her memory entry, her memory file | Only inside a reflection |

**Another case: you install a plugin that brings a tool for her.**

```mermaid
flowchart TD
    S["Noa has 10K of history. You install a plugin that brings a chat tool"] --> A["The engine suggests compacting at once"]
    A --> B{"Do you agree?"}
    B -->|"Yes"| C["Her context is compacted"]
    C --> D["She has the tool from her next call"]
    B -->|"No"| F["Her list stays as it is"]
    F --> G["She has the tool after her next compaction"]
```

**The rules**

*One list*

| What holds | Id |
|---|---|
| One combined list serves chat, the scene and reflection. | `C03-33` `C04-A16` |
| It is fixed for the stretch between two compactions of that character and identical in the reflection, so that the reflection reads the cache. | `C03-33` `C04-A16` |
| Why it never changes in between: a changed list loses the whole cache and, on some providers, fails every kept thinking block, and one of the supported routes has no way to add a tool later. | `C03-33` |

*Full from the start*

| What holds | Id |
|---|---|
| The scene tools (say, attempt, whisper) are in the list from her first call, before she has ever been with others. Their descriptions say what each is for, so that she does not use them for messages. | `C03-33` |
| Say and attempt are one tool. It has a field for what she says and a field for what she does, and a field may be left empty. "Not speaking" is a field of it that she fills in (→ §6.4). | `D89-14.9` `D89-14.c` |
| Where this document writes "she calls say" or "with attempt", it means this one tool with that field filled. The tool's name is written in the naming round. | `D89-14.9` `reading` |
| Whisper stays a tool of its own (→ §7.4). | `D89-14.13` `C03-46` |
| Every call of the Narrator carries the hint on which tool is for speech and which for actions (→ §4.2). | `C03-33` `C03-31` |
| A tool that does not fit her situation stays in the list and is refused when called. | `C03-33` `C03-34` |
| Speech among people who are together goes through a tool: chat and the table share one rule. | `C03-34` |

*Changes to the list*

| What holds | Id |
|---|---|
| Changes by a plugin or a setting wait for that character's next compaction. | `C03-33` |
| When a plugin is installed, the engine suggests compacting at once. It can also notice during play that the tool lists differ, and suggest it then. | `C03-33` |
| A setting that only changes the engine's checks or a tool's results applies at once. | `C03-33` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| You agree to compact after installing the plugin | She has the tool after that compaction. | `C03-33` |
| You do not agree | She gets the tool at her next compaction. | `C03-33` |

**Not settled.** Whom the suggested compaction after a plugin install reaches is not said: SP59 part E2 (open 9). The wording of the tool descriptions is written in the naming round; SP45 holds drafts. Research: whether a character calls say in a DM has not been measured; SP45 proposes a small test with a real provider once the tool names exist. Research: one uniform rule for when a tool is offered or refused (C12).

**Told elsewhere.** What the DM tool and the group tool carry → C04 §4 "What chat is". The event tools → C04 §11 "Agreeing to meet, in chat". The look-up tools → §14 "What she can know and look up". The reflection tools → §12 "Reflection". The suggestion to compact → C10.

**History.** Changed since v4: the one meeting tool became event tools, each named for its place. Changed 2026-11-16: say and attempt are one tool with fields; whisper stays a tool of its own.

### 5.2 The same tool, at home and at your table

Where she is at the moment of the call decides: speaking aloud works only among people, and a DM only from elsewhere.

| When | What "works" means |
|---|---|
| She speaks, acts or whispers at your table | Her line is written ahead of you. It has happened when you have read it (→ §8). |
| She sends a message from elsewhere | It is shown to you at once. |

| Tool | She is elsewhere | She is with you |
|---|---|---|
| Say and attempt, one tool | refused | ✓ |
| Whisper | refused | ✓ |
| DM tool, a message | ✓ | refused |
| DM tool, "no reply" | ✓ | ✓ |
| Group tool | ✓ | ✓ or waits |
| Group tool, a second answer to the same group in one run | refused | refused |
| Group event tool | ✓ | ✓ or waits |
| Event tool of a DM | ✓ | refused |
| Event tool of the scene | — | the Narrator's: she uses attempt |
| Look-up tools | ✓ | ✓ |
| Reflection tools, outside a reflection | refused | refused |

1. **Noa** is at home and calls say.
   It is refused: she is not with you, and you cannot hear her. The refusal reminds her to send a message.
2. **Noa** calls the DM tool instead.
3. **Mia** sits with you in the café and calls the DM tool.
   It is refused.
   > The refusal says: "You are with them now. Just say it to their face."
4. **Mia** calls say instead.
5. **Noa** agrees by DM to meet you on Saturday, and registers it with the event tool of the DM.
6. **Mia** agrees at the table to meet you on Saturday.
   She states the plan with attempt, and the Narrator registers it once both of you are certain.

**Another case: she is with you, and something else is going on.**

| She is with you, and | Say, attempt, whisper | Group tool, group event tool |
|---|---|---|
| nothing else | ✓ | ✓ |
| a group message to her is unanswered | refused | ✓ |
| her context holds scene text that you have not been shown | ✓ | waits |
| a change that takes her away is written and not yet read by you | waits | as the rows above |

1. **A group message** to Mia is unanswered.
   Her say is refused until she has answered in the group (→ §9.2).
2. **Scene text** in her context is not yet shown to you.
   Her group message is held until you have read on (→ §9.7).
3. **A change** that takes Mia away is written, and you have not read up to it.
   Her line waits until you have. If she has left by then, it is refused, and the refusal names that change (→ §8).

**The rules**

*What decides*

| What holds | Id |
|---|---|
| Which tool works depends on her situation at the moment of the tool call. | `C03-34` `C04-B15` |
| "Works" means that the call succeeds and its result returns at once. | `C04-B15` |
| "Present" means: the Narrator has brought her into the scene, and no `set_scene` that removes her has taken effect yet. | `C03-34` |

*She is not present*

| What holds | Id |
|---|---|
| Say, attempt and whisper are refused with the real reason: she is not with them, and they cannot hear her. The refusal reminds her to send a message instead. | `C03-34` `C04-B15` |
| The DM tool works, with a message, several messages or "no reply". | `C03-34` |
| The group tool works: the message goes out at once. | `C03-34` `C04-B15` |
| The event tools work. The one of a DM returns at once, and the consent window is shown to the player (→ C04 §11). | `C03-34` `C04-B15` |

*She is present*

| What holds | Id |
|---|---|
| Say, attempt and whisper work at once. What they produce is content written ahead: it has not happened until the player has read it (→ §8). | `C03-34` |
| Attempt is also how she asks to leave, asks for a place she needs, and gives the details of a meeting agreed face to face. | `C03-34` |
| The DM tool with a message is refused. This is a limitation, and its reason makes sense in the world: "You are with them now. Just say it to them." She says it directly, or uses the whisper tool. | `C03-34` `SP59-A13` |
| The refusal of the DM tool gives the true, objective reason: she is with the player now, and no DM is sent or answered while the scene with her goes on. | `D89-15.1` |
| The DM tool's "no reply" works and is not counted as a silence, so that a DM delivered before she came in can be closed (→ §7). | `C03-34` `reading` |
| The group tool and the group event tool work under the hold: her call goes out when the player has been shown every piece of scene text that her context holds (→ §9.7). | `C03-34` `C03-47` |
| The event tools are named by where the conversation is: the scene, a DM, a group. She chooses by where the request came from. A call in the wrong place is refused, and the refusal says why. | `D89-13.45` |
| The event tool of a DM is refused, with a reminder to use attempt and to give the details there: place, time, who. Where people are together, only the Narrator registers a meeting. | `C03-34` `D89-13.45` |

*She is present, and something else holds*

| What holds | Id |
|---|---|
| While a group message to her is unanswered, say, attempt and whisper are refused. The refusal asks her to answer in the group first (→ §9.2). | `C03-34` `C03-55` |
| While a `set_scene` that removes her is ahead of the player's reading position, say, attempt and whisper wait until the player has read up to it. If she has left by then, the call is refused with its cause, the change in which she left (→ §8). | `C03-34` `C03-49` |
| In a run that the player's group message started, her first line is shown and read at once. A further line of that run waits in line (→ §9.4). | `C03-34` `C03-59` `D89-14.14` |

*Everywhere*

| What holds | Id |
|---|---|
| Tools that only read work at once everywhere: the time tools that read or calculate, travel time, where she is, the place query, and the queries of her memory, her memory entries and her chat records (→ §14). | `C03-34` `C03-51` |
| The reflection tools are refused outside a reflection, with the real reason: the view tool, the presence tool, the tool for her memory entry (EVENT), and writing memory (→ §12). | `C03-34` |
| The group tool takes one answer for each group in one run. A second call for the same group in that run is refused, and the refusal tells her to wait for replies. In her next run she may write there again, whether a reply came or not. | `D89-14.13` `D89-14.14` |
| One call of the group tool is one message. A new message of the player in that group allows one more answer in the same run (→ C04 §4.2, C04 §7.3). | `D89-15.1` |
| In the scene nothing is refused for being a second call: her skill text encourages her to say and do everything in one call, and a second scene call in a run is accepted (→ §7.3). | `D89-14.13` `D89-14.14` |

**Edges**

| If | Then | Id |
|---|---|---|
| Her situation changes between two calls of one run | Each call is judged by itself, at its own moment. | `C03-34` |
| She becomes present while a run that the player's DM started is still going | From that moment her DM tool with a message is refused, although the two were chatting a second ago. She answers at the table instead (→ §6.3). | `D89-14.c` `D89-15.1` |
| She calls the group tool at the table, and nothing in her context is unshown | Her message goes out at once. | `C03-47` |
| She is a functional character | Her mail tools, and her tool that changes a fact, are told with her (→ §17). | `C03-26` |

**Not settled.** Nothing.

**Told elsewhere.** "Group tool first" → §9.2. The hold on her group message → §9.7. Her line that waits behind an unread change of place → §8 "What the player has not read yet". Whispers → §7 "While she is with the player". Your DM to her while she sits with you → §7. The consent windows of a meeting → C04 §11 "Agreeing to meet, in chat".

**History.** Changed since v4: scene tools are refused while a group message is unanswered; the hold counts only scene text that the player has not been shown; the group event tool works at the table. Changed 2026-11-16: say and attempt are one row, because they are one tool; a second answer to the same group in one run is refused; only her first line after the player's group message is shown at once; a DM answer is refused once she is present, also in a run that the DM started. Changed 2026-11-18: the DM tool's refusal gives the true, objective reason, and the reading on a DM answer once she is present is confirmed; one group call is one message, and a new message of the player allows one more answer.

### 5.3 What a refusal tells her

Every refusal gives her a reason that she can act on, and says what to do next.

| When | She gets |
|---|---|
| Something in the world makes the call impossible | The real reason. |
| The engine does not allow the call here, as a design choice | A reason that makes sense in the world. |
| Three calls in a row are refused in one run | No fourth try: the engine ends her run. |

| Kind of refusal | The call | What she reads, in example words |
|---|---|---|
| A real cause | Say, while she is at home | "You are not with them, and they cannot hear you. To reach them, send a message with the DM tool." |
| A real cause | Say, after the change in which she left | The cause itself: the change of place in which she left |
| A limitation | The DM tool, while she sits with you | "You are with them now. Just say it to their face." |
| A limitation | A second answer to the same group in one run | "You have answered there. Wait for the replies." |
| A limit of her run | Her 26th look-up in one run | The call's result tells her to stop looking things up and to go on with her answer (→ §6.7) |

**Another case: three refusals in a row.**

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant O as Noa
    P->>E: DM "Are you coming on Saturday?"
    E->>O: your DM, her run starts
    O->>E: say
    E-->>O: refused, they cannot hear you, send a message
    O->>E: say
    E-->>O: refused, the same reason
    O->>E: say
    E-->>O: refused, the third refusal in a row
    Note over E,O: the Engine ends her run
    E->>P: your DM shows a failure mark and a retry button, a rewind is offered
```

8: one setting holds the number 3, for refusals of every kind.

**The rules**

*Two kinds*

| What holds | Id |
|---|---|
| A refusal with a real cause: something in the world makes the call impossible. She gets the real reason. | `C03-50` |
| Where the engine cannot put a reason into words, it shows what caused the refusal. Either way she can plan around it. | `C03-50` |
| A limitation: the engine does not allow the call in this situation, as a design choice. She gets a reason that makes sense in the world and is not out of character. | `C03-50` |
| A conflict inside the harness or the engine is shown to her as real, so that she decides for herself. Conflict is part of the play. | `SP59-A1` |

*Every refusal*

| What holds | Id |
|---|---|
| Every refusal says what to do next. | `C03-50` |
| No refusal uses the word "scene" (→ §4.3). | `C03-50` `C03-18` |
| A refusal at a limit of her run carries a suggestion (→ §6.7). | `C03-41` `SP59-C17` |
| That refusal is the result of the refused call. It tells her to stop using that tool and to go on. | `D89-14.c` |
| The refusal of a second answer to the same group in one run tells her to wait for replies (→ §5.2). It counts like any other refusal. | `D89-14.13` `reading` |

*Three in a row*

| What holds | Id |
|---|---|
| Three refusals in a row within one run end the run. One setting holds this number for all refusals. | `C03-50` |
| The refusal that asks her to answer in the group first counts like any other (→ §9.2). | `C03-50` `C03-55` |
| What ends is the character's run, never the Narrator's round. | `C03-50` |
| A `character_turn` that waited on that run returns to the Narrator and says that she did not answer. | `C03-50` |
| The frontend shows retry and offers a rewind. | `C03-50` |

**Edges**

| If | Then | Id |
|---|---|---|
| A call between two refusals succeeds | The count of refusals in a row starts again. | `C03-50` |
| The run that ended was started by your DM | Your DM shows the failure mark with a retry button, and a rewind is offered. | `C03-50` |
| The run that ended was answering a call of the Narrator | The call returns saying that she did not answer, and the Narrator's round goes on. | `C03-50` |

**Not settled.** The wording of the refusals is written in the naming round; SP45 holds drafts.

**Told elsewhere.** The limits of a run → §6.7. The refusal "answer in the group first" → §9.2. The rule on refusals for all tools → C12.

**History.** Changed since v4: three refusals of any kind in a row end the run (v4: three refusals for a tool used in the wrong place), and one setting holds the number. Changed 2026-11-16: the refusal of a second group answer in one run; a refusal at a limit is the call's result and tells her to go on without that tool.

### 5.4 Things she has no tool for

For some things she has no tool: she asks for them with attempt, or they are not part of V1.

| She wants to | How it happens |
|---|---|
| Leave | She says so with attempt. The Narrator lets her go |
| Have a place that the map does not hold | She asks with attempt. Only the Narrator creates places |
| Move time, or change the place | Only the Narrator has these tools |
| Fix a meeting that was agreed face to face | She gives place, time and people with attempt. The Narrator registers it |
| Write to another character directly | Not in V1. Her DM tool reaches you, her group tool a group she is in |
| Whisper to another character | Not in V1 |
| Arrange to write to you later | Not in V1 |
| Post to the Feed, or send a selfie | V1.5 |
| Add a note to her memory, or delete a memory | Never. Her memory is written in a reflection and only grows |

**The rules**

*She asks with attempt*

| What holds | Id |
|---|---|
| She has no leave tool. She says with attempt that she wants to go; the permission is the Narrator's `set_scene` (→ §10). | `C03-34` `C03-07` |
| Tools that move time or change the scene, `advance_time` and `set_scene`, are the Narrator's. | `C03-34` `C03-51` |
| She never creates a place; the Narrator does (→ §14). | `C03-34` `C03-16` |
| Where people are together, only the Narrator registers a meeting; she gives the details with attempt (→ §7). | `C03-34` |

*Not in V1*

| What holds | Id |
|---|---|
| V1 characters cannot message each other directly: the DM tool goes to the player, the group tool to a group she belongs to. | `C03-34` `C04-A3` |
| A whisper to another character is out of V1 (→ §7). | `C03-34` `C03-46` |
| She cannot register a Scheduler item so that she writes to the player or a group later; perhaps V2. The one exception is a functional character's item for her institution's mail (→ §17). | `C03-34` |
| The Feed and the selfie tool are V1.5. The selfie tool comes then as a plugin tool. | `C03-34` |

*Never*

| What holds | Id |
|---|---|
| The memory-note tool is gone, and she never deletes a memory (→ §11). | `C03-34` `C03-01` |

**Edges**

| If | Then | Id |
|---|---|---|
| She needs a place, and the place query returns nothing | She asks for one with attempt, and the Narrator weighs the request (→ §14). | `C03-16` |

**Not settled.** Nothing.

**Told elsewhere.** Her leave → §10 "Her leave". A meeting agreed face to face → §7 "While she is with the player". Everything planned for later versions → sheet S3 "Outside V1".

**History.** Changed since v4: the selfie tool and the Feed are set for V1.5 (v4: the selfie tool open, the Feed "perhaps V2").

### 5.5 She cannot change the world by herself

No tool of hers changes a fact of the world by itself: what she does is an attempt, and the Narrator says what comes of it.

| When | What happens |
|---|---|
| She does something at the table | It is an attempt. The Narrator resolves it. |
| A call would change a fact: the place, the time, a meeting, a value that a plugin keeps | The call is the Narrator's, and it takes effect when you have read up to it. |
| Her own call leaves the table: a group message, a group event | It goes out when you have been shown the scene text that she has (→ §9.7). |

| Sentence | 1 | 2 | 3: the blow hits Mia | Plugin call: Mia's HP goes from 30 to 22 |
|---|---|---|---|---|
| Written (by the Narrator) | ● | ● | ● | waits for you to read |
| Shown to you | ● | | | |
| If you read on to 3 | ● | ● | ● | takes effect |
| If you interrupt at 1 instead | ● | cut | cut | never made |

Heavy line after sentence 1: you have read to here.

1. **The Narrator** writes a fight in sentences 1 to 3.
2. **The Narrator** calls the tool of the combat plugin once, at the end of the exchange.
   Mia has no such tool. What the plugin keeps about her reaches her as information.
3. **You** read sentence 3.
   Her HP changes at that moment, not before.

**Another case: every call that waits for the reader.**

| Call | Whose it is | It takes effect |
|---|---|---|
| `set_scene`: a change of place, someone comes or goes | The Narrator | when you have read up to it |
| A tool that moves time | The Narrator | when you have read up to it |
| Registering a meeting that was agreed at the table | The Narrator | when you have read up to it |
| A plugin tool that changes a fact, visible or hidden | The Narrator | when you have read up to it |
| A functional character's tool that changes a fact | The clerk (→ §17) | when you have read up to it |
| A group message or a group event call from the table | Any character | when you have been shown the scene text that she has |

**The rules**

*No effect of her own*

| What holds | Id |
|---|---|
| The character harness has no tool that takes real effect by itself: what she does in a scene is an attempt, and the Narrator resolves it. | `C03-30` |
| A character cannot change anything by herself. The Narrator resolves, compacts and manages the story. This is why her side is safe in V1. | `SP59-A18` |
| The Narrator may call a character without the player's consent, because a character changes no fact of the world by herself, and the horizons stay the same as long as the player does not interrupt. | `SP59-A1` |
| Her group message and her group event call while present are the two calls whose effect leaves the place. Both follow the hold (→ §9.7). | `C03-30` `C03-47` |

*Takes effect when read*

| What holds | Id |
|---|---|
| A call takes effect when read when its effect happens only once the player has read up to it. | `C03-49` |
| The list of such calls is closed for V1: `set_scene`, the tools that move time, the Narrator's task registration, a functional character's tool that changes a fact, and a plugin tool that changes a fact. | `SP59-A18` |
| Why they wait: an interruption would have to recover every state that the call affected, and what the call triggered may trigger further events. | `SP59-A18` |
| A call whose effect waits while the run goes on is not part of V1. | `SP59-A18` `reading` |

*Plugins*

| What holds | Id |
|---|---|
| A plugin tool that changes world status, visible or hidden, waits for the reader like every other fact. | `SP59-A18` |
| Plugins design tools that change world status for the Narrator, not for a character. A character receives information from plugins. | `SP59-C20` |
| The Narrator's skill text tells it to narrate a whole exchange first and to call a plugin's state-changing tool once at the end (→ C02). | `SP59-A9` |

**Edges**

| If | Then | Id |
|---|---|---|
| You interrupt before you have read up to the call | The call was never made, and the value stays as it was (→ §8). | `C03-40` |
| A functional character changes something while she is with you | Her tool asks the engine, the engine writes one entry, and it takes effect when read (→ §17). | `SP59-A20` |
| She wants to change a value that a plugin keeps | She has no tool for it. She attempts, and the Narrator calls the plugin's tool. | `SP59-C20` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** The kinds of content, and the calls that wait for the reader, step by step → §8 "What the player has not read yet". The hold → §9.7. Chat is only talk → C04 §4 "What chat is". Plugins → C10. The rule that every tool declares whether it takes effect when read → C12.

**History.** Changed since v4: her group event call is a second call whose effect leaves the place; a plugin's value does not change ahead of the reader.

## C03 §6 — A run

A run is one stretch of her work: something arrives, she calls tools until she stops, and she has one run at a time.

She works like a coding agent: no tool ends her run, and what she owes follows only from what arrived.

The situations of this chapter:

*From start to end*

| § | The case | The word a search looks for |
|---|---|---|
| 6.1 | From your DM to her answer | A run is a tool loop |
| 6.2 | What makes her start | What starts a run |
| 6.3 | You write again while she is busy | One run at a time; what enters a running run |

*What she owes*

| § | The case | The word a search looks for |
|---|---|---|
| 6.4 | What she has to answer, and with which tool | What must be answered; the silent value |
| 6.5 | She forgets to answer | The reminder, one more try, the real error |
| 6.6 | How long she may stay silent | The count of silences (the no-reply count) |

*The end*

| § | The case | The word a search looks for |
|---|---|---|
| 6.7 | She goes on and on | The limits of a run: 50 calls, 25 look-ups, three refusals |
| 6.8 | You stop her | The stop button for one character |

### 6.1 From your DM to her answer

She calls tools, gets results and goes on until she stops calling tools; then the run is over.

| When | What happens |
|---|---|
| She writes text outside her tools | You never see it. Only her tool calls reach you. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant O as Noa
    P->>E: DM "When does the market open?"
    E->>O: your DM, with label and time, her run starts
    O->>E: place query, the market
    E-->>O: the result
    O->>P: DM tool, "At eight. Shall we go together?"
    Note over O: she calls no further tool
    Note over E,O: the run is over, three steps and one answer
```

5: no tool ends the run. Her answer is one more tool call, and she could go on after it.

**The rules**

*The loop*

| What holds | Id |
|---|---|
| A character's run is a tool loop: she calls tools, receives results and goes on until she stops calling tools. | `C03-41` `C04-B2` |
| No tool ends a run. The tool loop replaces a single reply tool that ended the turn. | `C03-41` `C04-B2` `reading` |
| For each call the engine returns the result or a refusal (→ §5.3), or holds the result until the player has read on (→ §8). | `C03-41` |

*The steps of a run*

| What holds | Id |
|---|---|
| The engine starts the run because something arrived (→ §6.2). | `C03-41` |
| The engine delivers what is due to her, then the item that started the run, each with its label (→ §4.2). | `C03-41` |
| Anything that arrives meanwhile enters after her latest tool result (→ §6.3). | `C03-41` `C03-42` |
| When she stops calling tools, the run ends. If something that required an answer is unanswered, the engine reminds her first (→ §6.5). | `C03-41` `C03-48` |

*What you see of it*

| What holds | Id |
|---|---|
| Text that she writes outside her tools is not shown to the player. The same rule holds for the Narrator's text outside `narrate`. | `C04-A4` |

*A reflection*

| What holds | Id |
|---|---|
| A reflection is a run with must-call tools of its own. The rule on what must be answered does not apply to it (→ §12). | `C03-41` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| A run of hers is still going when her leave takes effect | It finishes on the old context. No run starts until her leave reflection is written (→ §10). | `SP59-C19` |
| A model call of hers fails | It is retried once, visibly; after that the message shows a failure mark and a retry button (→ C04 §5). | `C04-A11` |

**Not settled.** Nothing.

**Told elsewhere.** The ticks on your DM → C04 §5 "A DM, from sending to answer". A reflection → §12 "Reflection". The Narrator's own run → C02.

**History.** The content is that of v4.

### 6.2 What makes her start

Whatever arrives for her starts a run when none is going.

```mermaid
flowchart TD
    S["Noa is at home. No run of hers is going"] --> A["Something arrives for Noa"]
    A --> L{"Is a leave reflection of hers still unwritten?"}
    L -->|"Yes"| W["It waits until the reflection is written"]
    L -->|"No"| B{"What is it?"}
    B -->|"Your DM"| R["Her run starts"]
    B -->|"A message in one of her groups"| R
    B -->|"A check-in from the Scheduler"| R
    B -->|"A notice, such as a reminder or the outcome of a meeting"| R2["Her run starts at once, in the background"]
    B -->|"A notice whose reason is gone"| X["It is not delivered"]
```

1. 15:00 **Noa's reminder** falls due, for a meeting that you forgot.
   Her run starts at once, although you are not looking at her chat.
2. **Noa** writes to you.
   > DM — Noa: "Are you still coming?"
3. 16:00 **The Scheduler** calls her for a check-in: does she want to write to you?
   Her run starts, and she decides to send nothing.

**Another case: she is with you.**

| What arrives | She is elsewhere | She is with you |
|---|---|---|
| Your DM | starts a run | waits until she has left |
| Your message in her group | starts a run | starts a run, at once |
| Another member's message in her group | starts a run | starts a run when the Narrator has no open round |
| A notice | starts a run | no run; it comes with her next run |
| A check-in | starts a run | skips her |
| A call of the Narrator | cannot arrive | starts a run |

**The rules**

*What starts a run*

| What holds | Id |
|---|---|
| An item that reaches a character with no run starts one. | `C03-42` `C04-B14` |
| For a character who is not present, a DM, a group message, a notice and a check-in start a run. | `C03-42` `C04-B14` |
| A notice is a short item that the engine hands to her outside any conversation: a calendar notice, a meeting reminder, a meeting notice, the outcome of a consent window. | `C03-42` |
| A character who is not present receives her notices at once, in the background, because she has to be able to react to the player. | `SP59-C11` |
| A check-in is an item of the Scheduler that asks her, from time to time, whether she wants to write to the player first. The Scheduler calls her own harness for it (→ C04 §10). | `C03-42` `C04-G4` |

*What starts none*

| What holds | Id |
|---|---|
| A notice whose reason is gone is not delivered: for example the reminder of a meeting with the player, when the two have already met. | `SP59-C11` |
| While a reflection of hers that must finish is unwritten, nothing starts a run of hers: notices and messages wait (→ §10, §12). | `C03-42` `C03-52` |
| The Narrator's call (`character_turn`) cannot reach her: the Narrator can call only a present character. | `C03-42` `C04-B14` |

*She is present*

| What holds | Id |
|---|---|
| Three things start a run of a present character: a call of the Narrator, the player's message in a group she belongs to, and another member's message there (→ §9.1). | `C03-42` `C03-54` |
| A notice starts none, the player's DM waits until she has left, and a check-in skips her (→ §7). | `C03-42` `C03-45` `C03-43` |

**Edges**

| If | Then | Id |
|---|---|---|
| Several notices fall due by one time jump | They reach her together, in the order in which they fired, after the jump's result: one run. | `C03-42` |
| She is a functional character | She gets no check-ins (→ §17). | `C03-26` |
| Her DMs after check-ins went unanswered by the player several times in a row | The check-in pause holds: the Scheduler gives her no check-ins until the player writes to her there (→ C04 §10). | `C04-G3` |

**Not settled.** Which reflections make notices wait is not said for every kind of reflection: SP59 part E2 (open 12).

**Told elsewhere.** What brings her up while she sits with you → §9.1. Your DM, a notice and a check-in while she sits with you → §7 "While she is with the player". The call of the Narrator, and how it waits for her answer → §7. Check-ins and their settings → C04 §10 "Check-ins". The Scheduler → C05.

**History.** Changed since v4: for a character who is with the player a notice starts no run, and a group message does.

### 6.3 You write again while she is busy

She has one run at a time. What arrives during it enters after her next tool result; a second message of yours, while her answer to the first is not out yet, interrupts her.

| When | The item that arrives |
|---|---|
| She has just made her last step | It starts a run of its own. |
| She sits with you, and you write in her group | It does not wait for a tool result: it reaches her at once (→ §9.3). |
| She comes to sit with you while she is still answering your DM | Her DM answer is refused from that moment, and she answers at the table instead. |
| You send a second DM while her answer to the first is not out yet | She is interrupted and gets both DMs together, as two entries with their two times. She keeps what she has looked up; a tool call she is writing is cut. |
| You send a second DM when her answer to the first is out | It enters after her next tool result, or starts a run of its own. She may answer again. |
| She is elsewhere, and you write a second time in her group while her answer there is not out yet | The same: she is interrupted and gets both messages together (→ C04 §7.3). |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant O as Noa
    P->>E: DM "When does the market open?"
    E->>O: your DM, her run starts
    O->>E: place query
    E-->>O: the result of the query
    Note over O: she is writing her answer with the DM tool
    P->>E: a second DM, "And is the bakery next to it?"
    E->>O: interrupts her, the half-written DM tool call is cut
    E->>O: both DMs together, two entries with their two times
    Note over O: she still has the result of her place query
    O->>P: DM tool, she answers both
```

6: she goes on in the same run. No second run starts beside the first, and the cut call was never made.

**Another case: the scene with her starts while she is answering your DM.**

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant N as Narrator
    participant E as Engine
    participant O as Noa
    Note over P,O: Noa is in the café where you sit. The Narrator has not brought her in, so she can be reached by DM
    P->>E: DM "Where are you?"
    E->>O: your DM, her run starts
    O->>E: she looks up where she is
    N->>P: a set_scene that names Noa, and you read it
    Note over O: she is with you now
    E-->>O: the result of the look-up
    O->>E: DM tool, "In the café."
    E-->>O: refused, "You are with them now. Just say it to their face."
    O->>E: say "I'm right here."
```

1: a character who only shares your place can still be reached by DM. That is why your DM started her run.

8: you were chatting a second ago, and still no DM is sent or answered once the scene with her has started.

**The rules**

*One run at a time*

| What holds | Id |
|---|---|
| A character has at most one run at a time across everything she does: DMs, groups, check-ins, notices and calls of the Narrator. One context can run only one model call at a time. | `C03-41` `C04-E1` |
| A running background reflection does not hold her lane (→ §12). | `C04-E1` |

*What enters a running run*

| What holds | Id |
|---|---|
| Whatever arrives during a run enters after her latest tool result. The player's second message while her answer is not out is the exception (the rows below). | `C03-42` `C04-B14` |
| Delivery is one after another: an item reaches her, and the next one enters after her tool call, or starts a run after she has finished. Nothing waits for a whole run to end, and no kind of call goes first. | `C03-42` `C04-E1` |
| If the run has made its last step when an item arrives, with no tool result left to follow, the item starts a run of its own. | `C03-42` `C04-B14` `reading` |
| Accepted cost: a DM or a call of the Narrator may wait about one model call for the next tool result. A DM shows one tick until it enters. | `C04-E1` |
| The player's second DM that arrives while her answer to the first is not out interrupts her: the engine stops her model call and goes on in the same run with the second DM added. She receives both DMs together, as two entries with their two times. | `D89-15.1` `reading` |
| The interruption cuts from where she stands. Every tool call that is complete stays in her context with its result, so she keeps what she has looked up. A tool call that she is writing at that moment is cut, the DM answer or another, and was never made (→ §6.8). | `D89-15.1` `reading` |
| When her answer to the first DM is out, the second DM enters after her next tool result or starts a run of its own, and she may answer again. | `D89-15.1` `reading` |
| For the player's second message in a group while her answer there is not out, the same is the owner's word: she is interrupted and receives both messages together (→ C04 §7.3). | `D89-15.1` |

*While she is with the player*

| What holds | Id |
|---|---|
| The player's message in a group she belongs to does not wait for a tool result: it is delivered at once and cancels the step she is generating (→ §9.3). | `C03-56` |
| Another member's message that arrives while she answers a call of the Narrator does not enter that run (→ §9.6). | `C03-63` |
| A run of hers that another member's message started ends when a run of the Narrator starts (→ §9.8). | `C03-66` |
| Once the scene with her has started, no DM is sent or answered, also when the two were chatting a second ago. A DM tool call with a message that she makes from then on is refused, in a run that the DM started too, and she speaks at the table instead (→ §5.2, §7.6). | `D89-14.c` `D89-15.1` |
| That refusal gives the true, objective reason: she is with the player now. | `D89-15.1` |
| A character who shares the player's place and has not been brought into the scene by the Narrator is not present: she can be reached by DM and answers there. | `D89-14.c` `C03-34` `D89-15.1` |

**Edges**

| If | Then | Id |
|---|---|---|
| She is elsewhere, and another member's reply arrives inside the same round of a group | It does not enter her running run. It is handed over with the next round (→ C04 §7). | `C04-B14` |
| Several things waited for her leave | They come together after her leave reflection, and she decides whom to answer first (→ §10). | `C03-43` |

**Not settled.** Nothing.

**Told elsewhere.** The one tick on a DM that waits → C04 §5 "A DM, from sending to answer". Rounds of a group → C04 §7 "A group message goes round". What waited at her leave → §10 "Her leave".

**History.** Changed since v4: for group messages to a character who is with the player, the rules of §9 take the place of "enters after her latest tool result". Changed 2026-11-16: the case of a scene that starts while she is answering a DM (the owner's comment on this situation). Changed 2026-11-18: the owner confirmed the reading of that comment, and the refusal gives the true, objective reason; your second message while her answer is not out interrupts her and reaches her together with the first (for a group the owner's word, for a DM a reading).

### 6.4 What she has to answer, and with which tool

Only what arrived can require an answer, each kind has its own tool, and staying silent is a tool call too.

| What arrived | Must she answer? | With which tool | Its silent value |
|---|---|---|---|
| A call of the Narrator | yes | a scene tool: the one tool for say and attempt, or whisper | its "not speaking" field; the attempt field left empty |
| Your DM | yes | the DM tool | "no reply" |
| A group message | yes, once for each group, and only once in a run | the group tool | "no reply" |
| A proposal for a meeting in a group | yes | the group event tool | its silent value |
| A check-in | yes | a tool call; the DM tool if she writes | "send nothing" |
| A notice | no | | |

1. **Noa** is at home. Her run receives your DM, a message from the weekend group and a meeting notice.
2. **Noa** answers your DM with the DM tool.
3. **Noa** calls the group tool with "no reply".
   That is her answer to the group.
4. **Noa** calls nothing for the notice.
   She knows it, and that is enough. If it tells of a planned meeting, the Scheduler moves her there.
5. **Mia**, at your table, is called by the Narrator and wants to stay silent.
   She fills in "not speaking", and the Narrator's call returns exactly that, in the language you play in. It never returns empty.
6. **Mia** calls the tool for say and attempt with every field empty.
   It is refused with the reason: she is told to fill a field or to use "not speaking".

**The rules**

*Only what arrived*

| What holds | Id |
|---|---|
| A tool call is required only because something asked for it: a call of the Narrator, a DM, a group message, a check-in. A required call always points to a reason. | `C03-48` `SP59-C14` |
| A plain notice requires nothing. She knows it and need not call any tool, in a scene or elsewhere. | `C03-48` `C04-B17` |
| A run that only a notice started may end with no tool call at all. | `C03-48` `reading` |
| The notice of a planned event requires nothing either: she receives the notice, and the Scheduler moves her (→ C05). | `D89-14.c` `D89-14.6` `reading` |

*The Narrator's call*

| What holds | Id |
|---|---|
| The Narrator's call requires a scene tool. | `C03-48` |
| A whisper is an answer to it too. | `C03-48` `reading` |
| The Narrator receives the true result of its call, the silent value included. | `C03-48` |
| "Not speaking" is a field of the one tool for say and attempt. When she fills it in, the Narrator knows that she is not replying: the call's result says so, in the language that the player has chosen to play in. The call never returns empty. | `D89-14.c` `D89-14.9` |
| A call of the tool for say and attempt with every field empty is refused with the reason. The refusal tells her to fill a field or to use "not speaking". So the Narrator's call never returns empty. | `D89-15.1` |

*Messages and check-ins*

| What holds | Id |
|---|---|
| A DM from the player requires the DM tool, a group message the group tool. Every such message carries the hint that names its tool (→ §4.2). | `C03-48` `C04-B17` |
| She answers every group: she owes one call of the group tool for each group that wrote to her (→ §9.2). | `C03-48` `C04-B17` |
| One call is also the most: a second answer to the same group in one run is refused (→ §5.2). Her answers to a DM and to several groups in one run stay possible. | `D89-14.13` `D89-14.14` `reading` |
| Every member answers a group event with the group event tool, also when she declines (→ §9.9). | `C04-D9` |
| A check-in requires a tool call, whose field may mean that she wants to send nothing. | `C03-48` |

*Silence is a call*

| What holds | Id |
|---|---|
| Staying silent is always a tool call. Every tool that can be required has a silent value: the "not speaking" field on the one tool for say and attempt, "no reply" on the DM tool and the group tool, "send nothing" on a check-in. | `C03-48` `SP59-C14` `D89-14.c` |
| A field of the tool for say and attempt may be left empty: an empty attempt field means that she does nothing. This takes the place of the value "doing nothing". | `D89-14.9` `reading` |
| Her skill text says that silence has its own weight: others notice it, and it may change what they think of her. Too much of it may be a model error. | `SP59-C21` |
| Whether a required call was made is judged when her generation has finished, not by rounds. | `SP59-C15` |

**Edges**

| If | Then | Id |
|---|---|---|
| The player writes again in the same group before she has answered | She is interrupted and receives both messages together, as two entries with their two times. She answers that group once, from its current state (→ §9.2, C04 §7.3). | `C03-48` `C04-B17` `D89-15.1` |
| A message of the player comes into a group while a series of answers is running | A member whose answer is not out is interrupted and receives it together with the message before. A member who has answered may answer again. Each still has to call the tool and answer (→ C04 §7.3). | `SP59-A11` `D89-15.1` |
| The setting "characters must reply to every message" is on | "No reply" is refused, with a reason, wherever an answer is required (→ C04 §6). | `C04-F2` |

**Not settled.** What the setting "characters must reply to every message" covers beyond messages was not asked again (SP59 part E2); it is told in C04 §6.

**Told elsewhere.** "Group tool first" while she sits with you → §9.2. What you see when she does not answer, and the two settings that make her answer → C04 §6 "When she does not answer". The ticks, which rest on these answers → C04 §5 "A DM, from sending to answer". Check-ins → C04 §10 "Check-ins".

**History.** Changed since v4: a check-in requires a tool call (v4: nothing), and the Narrator's call always gets a tool call back. Changed 2026-11-16: say and attempt are one tool, and "not speaking" is a field of it that the Narrator's call returns in the player's language; one answer to a group in a run is the most; the notice of a planned event (the owner's comments on this situation). Changed 2026-11-18: a call with every field empty is refused with the reason; the player's second message in a group interrupts a member whose answer is not out.

### 6.5 She forgets to answer

When she owes a tool call and does not make it, the engine reminds her and runs her once more; if the call is still missing, the run stops and you see the real error.

| When | What happens |
|---|---|
| After the reminder she calls the tool, with a message or with the silent value | The run ends as usual. A silent value given after the reminder counts as a silence. |
| After the reminder the call is still missing | The run stops, and you see the real error. No silence is counted. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant O as Noa
    P->>E: DM "Are you there?"
    E->>O: your DM, her run starts
    O-->>E: plain text, no tool call
    Note over E: her generation has finished, and the DM has no answer
    E->>O: a reminder that names the unanswered DM, one more try
    O-->>E: plain text again, no tool call
    Note over E,O: the run stops
    E->>P: your DM shows the real error
```

6: the engine never writes a "no reply" for her.

**Another case: she answers your DM and forgets the group.**

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant G as Weekend group
    participant E as Engine
    participant O as Noa
    P->>O: DM "Are you free tonight?"
    P->>G: "Who is coming on Saturday?"
    G->>O: your group message, in the same run
    O->>P: DM tool, "Yes, after seven."
    Note over O: she stops calling tools
    E->>O: a reminder, the weekend group is still unanswered
    O->>G: group tool, "no reply"
    Note over E: one silence of hers is counted in that group
```

**The rules**

*The reminder*

| What holds | Id |
|---|---|
| When her generation has finished and something required is unanswered, or she has answered in plain text, the engine reminds her and names what is unanswered. | `C03-48` `SP59-C16` |
| The reminder names the conversation in in-world words. | `C04-B17` `reading` |
| She then calls that tool, with a real answer or with the silent value. A silent value given after the reminder counts towards the count of silences (→ §6.6). | `C03-48` |

*One more try, then the real error*

| What holds | Id |
|---|---|
| The engine reminds her and tries that character once more. If the call is still missing, the run stops, and the player is shown the real error. | `SP59-C16` |
| The engine never records a "no reply" by itself. | `SP59-C16` `C03-48` |
| The frontend always shows the real status. In the owner's words: "We have to always say out loud what our situation is." | `SP59-A1` |

*The Narrator's call*

| What holds | Id |
|---|---|
| If her run stops with a call of the Narrator unanswered, the call returns to the Narrator and says truthfully that she did not answer, so that the Narrator does not wait for ever. | `C03-48` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| She has reached the limit of silences in that place and still sends nothing | The same rule holds: the reminder, one more try, then the real error. | `SP59-C16` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** What the chat shows when a run has failed → C04 §5 "A DM, from sending to answer". What you see when she does not answer → C04 §6 "When she does not answer".

**History.** Changed since v4: the engine records no "no reply" by itself (v4: it did, when she ignored the reminder); after the reminder and one more try the run stops with the real error.

### 6.6 How long she may stay silent

Her silences in a row are counted for each place by itself; at 20 the engine tells her and refuses the next silence there.

| When | The count |
|---|---|
| She sits with you and stays silent in a group | It is neither counted nor refused. The limit comes back when she leaves. |
| She sends nothing on a check-in | That has a count of its own, with a limit of 10. |
| You rewind | The count is read from the record again, so it is right. |
| You find her too talkative, or too silent | You change the number, or turn the limit off. |

```mermaid
stateDiagram-v2
    [*] --> Counting
    Counting --> Counting: Noa gives no reply in your DM, the count goes up by one
    Counting --> Counting: Noa writes to you there, the count is zero again
    Counting --> Limit: her 20th no reply in a row, the Engine tells her
    Limit --> Limit: another no reply is refused
    Limit --> Counting: she writes to you, the count is zero again
```

| Place | What adds one | What sets it back to zero | Limit |
|---|---|---|---|
| The scene | A call of the Narrator that she answers only with silent values | A real line, a real attempt or a whisper | 20 |
| One DM | Each "no reply" to your messages there | A message she sends there | 20 |
| One group | Each time she is asked for that group and gives "no reply" | A message she writes there | 20, and none while she sits with you |
| Check-ins | Each "send nothing" | Not said | 10 |

1. **Noa** has answered your DMs with "no reply" twenty times in a row.
2. **The Engine** tells her so.
3. **Noa** gives "no reply" again.
   It is refused: she has to write something.
4. **Noa** writes to you, and her count in that DM is zero again.
5. **Her silence** in the weekend group is counted by itself and stands at two.

**The rules**

*One count per place*

| What holds | Id |
|---|---|
| "No reply" in a row is counted separately for each place: the scene, each DM, each group. | `C03-44` `C04-F4` |
| In the scene one is added for an answer to the Narrator's call in which every scene tool call carried a silent value. | `C03-44` |
| In a DM one is added each time she answers the player's messages there with "no reply", the call after a reminder included. | `C03-44` `C04-F4` |
| In a group one is added each time she is called for that group, in round 1 or a later round, and answers "no reply": one for each call, not one for each message handed over. | `C04-F4` `reading` |
| A real answer in that place sets its count back to zero. | `C03-44` |

*The number*

| What holds | Id |
|---|---|
| The number is a setting, default **20**. The player can change it and can turn it off. | `C03-44` `C04-F4` |
| It is one number for the scene, each DM and each group. | `C03-44` `reading` |
| At the number the engine tells her that she has not answered that many times in a row there, and refuses the silent value there: it asks her to talk. | `C03-44` |
| Only the literal silent values are refused. A real line, a real attempt (for a sleeping or hiding character, an attempt such as keeping still), a whisper or a group message always passes. | `C03-44` |

*What does not count*

| What holds | Id |
|---|---|
| Notices do not count: they require nothing. | `C03-44` |
| Calls that were made void do not count. | `C03-44` |
| The engine records no "no reply" by itself, so only her own calls are counted. | `SP59-C16` |
| In a group, while she is present, "no reply" is neither counted nor refused. The limit comes back when she leaves (→ §9.2). | `C03-44` `C04-F4` |
| The check of a group starts once she is not inside the scene. The code decides it from her situation at the moment of each call; nothing is switched on or off for her. | `D89-14.c` `D89-15.1` |

*Check-ins*

| What holds | Id |
|---|---|
| "Send nothing" on a check-in is counted against a limit of its own kind, default **10**. A check-in is valid only while she is not present. | `D89-13.31` |
| This count is separate from the count of the DM and works in the same way: after ten "send nothing" in a row the engine tells her and refuses the next. | `D89-13.31` `reading` |

*Read from the record*

| What holds | Id |
|---|---|
| The count is worked out on the spot from the record, never stored, and never taken from what her context holds. A rewind and a background compaction leave it right. | `C03-44` `C04-F4` |
| The setting itself is not rewound. | `C03-44` |

**Edges**

| If | Then | Id |
|---|---|---|
| You rewind to just after her seventh "no reply" | The count is seven. | `C03-44` |
| A check-in falls due while she sits with you | It skips her, and nothing is counted (→ §7). | `D89-13.31` `C03-45` |
| She is at the limit and still sends nothing | The reminder, one more try, then the real error (→ §6.5). | `SP59-C16` `reading` |

**Not settled.** What sets the count of check-ins back to zero is not said (open 20).

**Told elsewhere.** Her silence in a group while she sits with you → §9.2. What you see when she does not answer, and the settings that make her answer → C04 §6 "When she does not answer". Check-ins and the check-in pause → C04 §10 "Check-ins".

**History.** Changed since v4: the number is 20 (v4: 10); a silence in a group while she is with the player is not counted; "send nothing" on a check-in has a count of its own (v4: a check-in never counted). Changed 2026-11-16: the check of a group is decided from her situation at each call (the owner's comment on this situation). Changed 2026-11-18: the owner confirmed that reading; that the refusal at the limit is a setting which can be turned off stands as it was.

### 6.7 She goes on and on

A run has limits: beyond them further calls are refused with a suggestion, and three refusals in a row end the run.

| Limit | Default | Beyond it |
|---|---|---|
| Tool calls in one run | 50 | A call that is not an answer is refused, with a suggestion |
| Look-ups in one run | 25 | A look-up is refused. The refusal is the call's result: it tells her to stop using the tool and to go on |
| Refusals in a row | 3 | The engine ends the run |

| Her skill text, on | What it tells her |
|---|---|
| speaking at the table | Finish your words and your actions in one tool call (→ §7.3). |
| something she is not sure she was told | Was it told to you earlier? If not, and you find it important, search for it first. |
| something of little weight | You might just say that you forget. |
| something that matters for her goal | Go on searching. If the search keeps bringing nothing you need, you likely never knew it. |
| finding out | You may take part in the talk and learn it from the others. You are encouraged to. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant O as Noa
    P->>E: DM "Where shall we meet?"
    E->>O: your DM, her run starts
    Note over O: she calls the place query 25 times
    O->>E: her 26th look-up
    E-->>O: refused, the result says to stop looking things up and to go on
    O->>E: a 27th look-up
    E-->>O: refused
    O->>E: a 28th look-up
    E-->>O: refused, the third refusal in a row
    Note over E,O: the Engine ends her run
    E->>P: your DM shows a failure mark and a retry button
```

3: had she called the DM tool instead, it would have worked. A limit never refuses an answer.

**Another case: every way in which a run ends.**

| What ends her run | What stays of it | Told in |
|---|---|---|
| She stops calling tools, and nothing is owed | Everything | §6.1 |
| Three refusals in a row | Her calls before them | §5.3 |
| A required answer is still missing after the reminder and one more try | Her calls; you see the real error | §6.5 |
| You press her stop button | Her calls; the half-written step is dropped | §6.8 |
| She sits with you, another member's message started the run, and a round of the Narrator starts | A group message that went out | §9.8 |

**The rules**

*The limit of calls*

| What holds | Id |
|---|---|
| A character's run has the same limit as the Narrator's: **50** tool calls. The Narrator's 50 count from the player's last input (→ C02). | `C03-41` |
| Beyond the limit, further calls that are not an answer are refused with a suggestion. | `C03-41` |
| The count of 50 is read from the record. | `C03-41` |
| The limit is a setting of its own, separate from the number of recent tool calls that a reflection keeps (→ §12). | `C03-41` |

*The limit of look-ups*

| What holds | Id |
|---|---|
| A second limit covers every tool that looks information up. It is a setting, default **25**; beyond it such calls return a refusal with a suggestion. | `SP59-C17` |
| The look-ups are counted within one run. | `SP59-C17` `reading` |
| The count must be right after a rewind, or it would block her. If this is hard to code, the look-up limit moves to V1.5. | `SP59-C17` |

*Refusals and stopped steps*

| What holds | Id |
|---|---|
| A refusal at a limit counts like every other refusal: three in a row within one run end it (→ §5.3). | `C03-41` `C03-50` |
| A step that the engine stopped counts for no limit. | `SP59-C18` |
| The refusal at a limit is returned as the result of the refused call. It tells her to go on and to stop using that tool. | `D89-14.c` |

*Her skill text*

| What holds | Id |
|---|---|
| Characters are encouraged to finish their words and actions in one tool call inside the scene (→ §7.3). | `D89-14.c` `D89-14.13` |
| Her skill text can say: is a statement something that was told to you earlier? If not, you can search for it first if you find it important. | `D89-14.c` `reading` |
| It goes on: if it is not that important, you might just say that you forget; if it matters for your goal, you can go on searching; if the search tool keeps answering with nothing you need, it likely means that you simply never knew it. | `D89-14.c` `reading` |
| Its last sentence is "You may participate to find out": she may take part in the talk and learn it from the others. Her skill text encourages her to do so. | `D89-14.c` `D89-15.1` |

**Edges**

| If | Then | Id |
|---|---|---|
| Beyond a limit she calls the tool that answers | It works. | `C03-41` |
| The run that reached a limit was answering a call of the Narrator | The call returns saying that she did not answer, and the Narrator's round goes on (→ §5.3). | `C03-50` |

**Not settled.** Whether the look-up limit is in V1 depends on the coding: its count has to be right after a rewind.

**Told elsewhere.** The three refusals, and what you see → §5.3. A run of hers that ends because the Narrator starts → §9.8. A run of hers at the switch of her context → §9.10. The settings and their numbers → sheet S1 "Numbers and settings".

**History.** Changed since v4: what happens at 50 calls is decided (v4: open); the limit of look-ups is added. Changed 2026-11-16: the refusal at a limit is the call's result and tells her to go on without the tool; three lines for her skill text (the owner's comments on this situation). Changed 2026-11-18: the owner confirmed the reading of "participate to find out", and her skill text encourages it.

### 6.8 You stop her

Her stop button stops only what she is generating at that moment; everything she has already done stays.

| When | What happens |
|---|---|
| She had already sent a message in that run | It stays sent. |
| She was in the middle of writing a tool call | It does not count. A tool call is valid only once it is complete. |
| Something arrives for her later | It reaches her and starts a run as usual. The button is no mute. |
| You press the scene's stop button instead | It stops the Narrator's calls. Characters are still called, unless the stop is forced. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant O as Noa
    P->>E: DM "Where are you?"
    E->>O: your DM, her run starts
    O->>E: she looks up where she is
    E-->>O: the result
    Note over O: she starts on a long answer
    P->>E: you press her stop button
    E--xO: the half-written answer is dropped and never shown
    Note over O: her look-up stays in her context
    Note over P: your DM is back to one tick, and nothing starts again by itself
    E->>O: 19:00 a meeting notice, a run starts as usual
```

**The rules**

*What it stops*

| What holds | Id |
|---|---|
| The stop button for one character stops only her generation, as interrupting the Narrator does. | `C03-41` `C04-E8` |
| Her thinking and the unfinished step are dropped. Tool calls she already made stay valid, so a message already sent stays sent. | `C03-41` `C04-E8` |
| A tool call is valid only once it is complete. A call that the stop cut in the middle was never made. | `D89-14.c` |
| It is not a mute and not a failure. | `C04-E8` |

*Afterwards*

| What holds | Id |
|---|---|
| Later notices and messages still reach her and start runs as usual. | `C03-41` `C04-E8` |
| What the stopped step carried and she had not answered stays unanswered at one tick, and nothing starts again by itself. | `C04-E8` `reading` |

*The scene's stop button*

| What holds | Id |
|---|---|
| The scene's stop button stops the Narrator's calls. Characters are still called unless the stop is forced (→ C02). | `C03-41` `C04-E8` |

**Edges**

| If | Then | Id |
|---|---|---|
| The run that held your message is stopped | The message goes back to one tick (→ C04 §5). | `C04-F1` |

**Not settled.** "Nothing starts again by itself" is a reading of the owner's words "reminders still got sent to characters". The words could also mean the reminder that an answer is missing (SP59 part E1, row 5).

**Told elsewhere.** The stop button of a group → C04 §8 "Stopping a group". The scene's stop button → C02. The button on the screen → C11.

**History.** The content is that of v4; its open question on what starts again is answered by the reading above. Changed 2026-11-16: a tool call is valid only once it is complete (the owner's comment on this situation).

## Part II — She is with the player

## C03 §7 — While she is with the player

A character who sits with you takes part in the scene through the Narrator: it calls her, and she answers with a scene tool.

She is the same character as in chat, with the same context and the same tools. Where she is decides what works: at the table the scene goes first, and her phone waits.

The situations of this chapter:

*At the table*

| § | The case | The word a search looks for |
|---|---|---|
| 7.1 | How she comes to sit with you | Bringing a character in; entering a scene |
| 7.2 | What she knows when the Narrator calls her | What a run of a present character delivers |
| 7.3 | How she speaks and acts | The Narrator's call (`character_turn`); say and attempt |
| 7.4 | She whispers to you | Whispers |
| 7.5 | You agree to meet, face to face | A meeting arranged in the scene |

*Her phone*

| § | The case | The word a search looks for |
|---|---|---|
| 7.6 | Your DM while she sits with you | A DM to a present character |
| 7.7 | A reminder falls due while she sits with you | Notices and check-ins for a present character |
| 7.8 | What the Narrator knows of her chats | The Narrator sees no DMs and no groups |

### 7.1 How she comes to sit with you

The Narrator can bring in only a character who is at your place, so you ask her over or you go to her.

```mermaid
flowchart TD
    S["You sit in the café and want Ren at your table"] --> A{"Is Ren at the café?"}
    A -->|"Yes"| B["The Narrator may bring him in with a set_scene that names him"]
    A -->|"No, he is at home"| C["The Narrator cannot bring him. Its narration tells you how to invite him"]
    C -->|"You DM him and ask him over"| D["He agrees, and the meeting is registered"]
    C -->|"You tell him by DM that you are coming, also when it is right now"| H["He registers it with the event tool of the DM, and you get the button to go there"]
    H --> E["You are at his place, and the Narrator may bring him in there"]
    C -->|"You go to him without telling him"| I["He may have moved on by then. That is your risk"]
    D --> F["At the agreed time the Engine moves him to the café"]
    F --> B
    B --> G["You read up to the set_scene. Ren is with you"]
```

1. **You** sit in the café and want Ren at your table.
   Ren is at home.
2. **The Narrator** cannot bring him.
   Its narration lets you know that you can DM him and ask him over, or go to him.
3. **You** DM Ren.
   > DM — You: "Come to the café?"
4. **Ren** agrees.
   The meeting is registered.
5. **The Engine** moves Ren to the café when the time has come.
6. **The Narrator** sees him at the place and brings him in.
7. **Ren** gets the scene with the Narrator's first call to him, as a message like any other.
   He gets no summary and no fresh start.

**The rules**

*Who can be brought in*

| What holds | Id |
|---|---|
| The Narrator can bring in only a character who is at the place. It has no ability to fetch someone from elsewhere. | `SP59-A19` |
| The Narrator's skill text reminds it to tell the player how to invite a character: the player can DM her and ask her out, or go to her. | `SP59-A19` |
| A character who has left cannot simply be brought back by the Narrator. She has to be at the place. | `SP59-A15` |
| Nobody can be made to be somewhere at will. Communication stays a part of the play. | `SP59-A1` |

*You go to her*

| What holds | Id |
|---|---|
| Her skill text tells her to call the event tool always when the player wants to come to her, also when it is for right now: every plan to meet goes through the tool. The player then has the button to go there (→ C04 §11.1). | `D89-14.9` |
| A player who goes to a character without telling her has no claim that she is still there: the Scheduler may have moved her. That case needs no protection. | `D89-14.10` |
| V1 has no further protection. Freezing her place after she has looked it up for the player is the owner's fallback, for the case that the tool is skipped too often (→ sheet S3). | `D89-14.9` `D89-14.10` `reading` |

*Bringing people together*

| What holds | Id |
|---|---|
| The player may bring two characters together by arranging the same time and place with each of them by DM. The Narrator then sees both at that place; this is intended. | `SP59-A19` |
| When the player comes to a meeting place, the character who waits there and the Narrator receive the context of the meeting. | `SP59-A19` `reading` |

*Entering*

| What holds | Id |
|---|---|
| Every `set_scene` names every character who is in the scene after it. A character is present from the moment a `set_scene` that names her has taken effect: the player has read up to it. | `C03-07` `C03-49` |
| Entering a scene is a message like any other. She gets no entry package, no summary and no restart of her chat: the scene lands in her one context. | `C03-30` `C04-I4` |
| Her first call delivers what is inside her horizon, which is what she can see or know from where she is (→ §7.2). | `C03-32` |

**Edges**

| If | Then | Id |
|---|---|---|
| A DM of the player reached her before she was brought in | It is in her context, and she can react to it at the table (→ §7.6). | `SP59-A13` |
| The Narrator wants her back while her leave reflection is unwritten | The `set_scene` waits for the reflection (→ §10.5). | `C03-12` |
| A "she comes to you" meeting is due and the `set_scene` that brings her in is written and unread | Read means met (→ §9.5). | `C03-62` |

**Told elsewhere.** The Narrator's side of bringing a character in → C02. Asking her out by DM → C04 §11 "Agreeing to meet, in chat". Where she is, and how far → §14 "What she can know and look up". How she leaves again → §10 "Her leave".

**History.** Since v4: the reminder in the Narrator's skill text, and "she has to be there". Changed 2026-11-16: telling her that you are coming goes through her event tool; going without telling her is the player's risk.

### 7.2 What she knows when the Narrator calls her

Every run of hers, which is one stretch of her work, first brings her up to date: she receives everything that happened around her since her last run, also what you have not read yet.

| When | She receives |
|---|---|
| Something was said or done at the table since her last run | All of it, in the order of fictional time, read by you or not. |
| The place or the time has changed, and you have read up to the change | Where the scene moved and how the time changed. |
| A notice fell due meanwhile and still holds | The notice, at its place in time (→ §7.7). |
| Someone whispered to you | Only that a whisper happened (→ §7.4). |
| You sent her a DM meanwhile | Nothing. The DM waits until she has left (→ §7.6). |

| Sentence | 1 | 2 | 3 | 4 | 5 | 6 | The call: the Narrator calls Mia |
|---|---|---|---|---|---|---|---|
| Written | ● | ● | ● | ● | ● | ● | ● |
| Shown to you | ● | ● | ● | | | | |
| Mia has from her last run | ● | ● | | | | | |
| Mia receives with the call | | | ● | ● | ● | ● | ● |

Heavy line after sentence 3: you have read to here.

1. 18:02 **Mia** speaks.
   This is her last run. She has sentences 1 and 2.
2. 18:10 **The Narrator** has written sentences 3 to 6 and calls Mia.
3. **You** have read to sentence 3.
4. **Mia** receives sentences 3 to 6 and then the call, in the order of their times.
   She knows sentences 4 to 6 before you do.
5. **Mia** answers with a scene tool.

**The rules**

*What a run delivers*

| What holds | Id |
|---|---|
| A present character receives what is inside her horizon only when a run of hers starts or goes on, and before her reflection reads. Between runs nothing is delivered to her. | `C03-32` `C04-E5` |
| Every run of hers first delivers everything inside her horizon that she has not yet received, whether the player has read it or not, then the item that started the run. | `C03-32` `C04-E5` |
| At a call of the Narrator she receives everything inside her horizon up to the call. | `C03-32` `reading` |
| Everything reaches her in the order of fictional time. Every item carries its true time stamp. | `C03-32` `SP59-C13` |

*What is part of it*

| What holds | Id |
|---|---|
| Notices that still hold, and group messages that wait for her, are part of it (→ §7.7, §9.1). | `C03-32` `C03-45` |
| The player's DM is never part of it (→ §7.6). | `C03-32` `C03-43` |
| The words of a whisper between the player and another character are not part of it. Its plain line is (→ §7.4). | `C03-46` |

*Place and time*

| What holds | Id |
|---|---|
| Once a `set_scene` or a time tool has taken effect, she is told where the scene moved and how the time changed when she is next called. This lands in her context without calling her. | `SP59-C12` |

*Why unread text may reach her*

| What holds | Id |
|---|---|
| She may run ahead of the player. Two things keep that safe, and neither is a limit on what she receives: the cut at an interruption, and the wait of every call whose outcome depends on unread text (→ §8). | `C03-32` `C03-49` |

**Edges**

| If | Then | Id |
|---|---|---|
| She sat at the table for an hour without being called, and then leaves | Her reflection first delivers what she has not received, so the hour is in her memory (→ §12). | `C03-32` `C03-08` |
| A model call of hers is cancelled or fails | It delivered nothing. What it carried comes with her next run. | `C04-E5` |
| The player interrupts after unread text has reached her | The unread part is cut from her context (→ §8.4). | `C03-40` |

**Told elsewhere.** The label on every item → §4 "One context, and every item has a label". What starts her run → §6 "A run" and §9.1. Running ahead and the cut → §8 "What the player has not read yet".

**History.** Changed since v4: the order is fictional time, not reading order; group messages and notices that still hold come along; a notice starts no run.

### 7.3 How she speaks and acts

The Narrator calls her when it wants her to act, and she answers with a scene tool: one tool carries what she says and what she does, each in a field of its own.

| When | What happens |
|---|---|
| She says a line | It is text that waits in line: you reach it by reading, and until then it has not happened. |
| She attempts something | The Narrator resolves it. She changes no fact of the world by herself. |
| She says something and does something | One call carries both. A field that she does not need stays empty. |
| She wants to stay silent | She still calls the tool and fills in "not speaking". The Narrator's call returns that, in the language you play in; it never returns empty. |
| Her run ends | Only then does the Narrator's call return, with everything she said and did in that run, in order. |
| She calls the scene tool a second time in the same run | It is accepted. Her skill text encourages one call, and nothing enforces it. |
| A group message has reached her and is unanswered | Her scene tool is refused until she has answered in the group (→ §9.2). |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant N as Narrator
    participant E as Engine
    participant M as Mia
    P->>N: you say "What do you think, Mia?"
    N->>E: calls Mia (character_turn)
    E->>M: what happened since her last run, then the call
    M->>E: the tool for say and attempt, say "I think we should go.", attempt empty
    Note over M: she calls no further tool, and her run ends
    E-->>N: the result, with her id, her name and all she said and did in this run, in order
    N->>P: writes on, her line stands in its place
    Note over P: you reach her line by reading. Until then she has not said it
```

2: the Narrator calls her whenever it wants, and it does not ask you first.

5: the call returns only when her run has ended. The Narrator waits until then, so it has every line of hers before it writes on.

| She wants to | She fills in | What follows |
|---|---|---|
| say something | the say field | Her line waits in line. |
| do something | the attempt field | The Narrator resolves it. |
| say and do something | both fields, in one call | The line waits in line, and the Narrator resolves the attempt. |
| leave | the attempt field | The Narrator may write her leaving (→ §10.1). |
| go to a place that does not exist yet | the attempt field | The Narrator creates the place (→ §14). |
| fix a meeting with you | the attempt field, with place, time and who | The Narrator registers it (→ §7.5). |
| tell you something in private | the whisper tool, a tool of its own | Only you get the words (→ §7.4). |
| stay silent | the "not speaking" field | The Narrator's call returns it, in the language you play in. |

**The rules**

*The Narrator's call*

| What holds | Id |
|---|---|
| The Narrator, as director, calls a character whenever it wants, without the player's consent. | `C03-42` `SP59-A3` |
| The reason: a character changes no fact of the world by herself, and the horizons stay the same as long as the player does not interrupt. | `SP59-A1` |
| A `character_turn` returns only when her run has ended: the Narrator waits until she has finished generating, so she has called every tool she needs. The result holds her id, her name and the content. | `C03-42` `D89-14.13` |
| The content is every scene call of that run, in order, as far as the Narrator's horizon holds it. Her group calls are no part of it (→ §7.8). | `D89-14.13` `reading` |
| The same holds for a run of her own: the Narrator gets her lines when that run has ended, all of them in order (→ §9.4). | `D89-14.13` `reading` |
| The call requires a tool call, and the silent value is an answer. The Narrator receives the true result (→ §6). | `C03-48` |
| The silent value is the tool's "not speaking" field. The call's result tells the Narrator that she is not replying, in the language that the player has chosen to play in. The call never returns empty. | `D89-14.c` |

*Her scene tools*

| What holds | Id |
|---|---|
| Scene speech goes through a tool, one rule for chat and scene: say for what she says, attempt for what she does. | `C03-34` |
| Say and attempt are one tool, called once for a response. Each is a field of it, and a field may be left empty. | `D89-14.9` |
| Her skill text encourages her to finish her words and actions in one call of it. The engine does not enforce this in the scene: a second scene call in the same run is accepted, and it reaches the Narrator with the first, when her run has ended. | `D89-14.13` `D89-14.14` `D89-14.c` |
| Whisper is not a field of it. It stays a tool of its own (→ §7.4). | `D89-14.13` `C03-46` |
| Say, attempt and whisper change no state of the world. They go at once, as text that waits in line: it has not happened until the player reads it. | `C03-49` |
| An attempt is resolved by the Narrator. The character harness has no tool that takes real effect by itself. | `C03-30` |
| Attempt is also how she asks to leave, asks for a place she needs, and gives the details of a meeting agreed face to face. | `C03-34` |

*Her answer and the reader*

| What holds | Id |
|---|---|
| Her answer to a call has not been shown to the player yet, so it is not valid yet. It waits in line behind the Narrator's sentences, and an interruption removes it (→ §8.4). | `C03-49` `D89-13.32` |

*The Narrator's side*

| What holds | Id |
|---|---|
| The Narrator's prompt tells it to mind the pacing, to render the world instead of calling on and on, and to encourage the player's character to take part. | `C03-42` |

**Edges**

| If | Then | Id |
|---|---|---|
| She calls a scene tool while a group message that reached her is unanswered | The call is refused, and the refusal asks her to answer in the group first (→ §9.2). | `C03-55` |
| Her run comes to its end without the scene call that the Narrator's call requires | The engine reminds her and tries once more. Then it stops, and the player sees the real error (→ §6). | `C03-48` |
| Three refusals in a row stop her run during a call | Her run stops, never the Narrator's round. The waiting `character_turn` returns and says truthfully that she did not answer. | `C03-50` |
| She calls say and whisper in the same run | Both are accepted (→ §7.4). | `C03-46` |
| The `set_scene` that removes her is written and the player has not read it | No run of hers is still going then, because the Narrator's call returns only when her run has ended. The guard, should a scene call of hers meet it all the same → §8.6. | `C03-49` `D89-15.1` |
| She calls the tool for say and attempt with every field empty | The call is refused with the reason, and she is told to fill a field or to use "not speaking" (→ §6.4). | `D89-15.1` |

**Not settled.** Nothing.

**Told elsewhere.** Which tool works where → §5 "One tool list, and where each tool works". What must be answered, the silent value and its limit → §6 "A run". Her line as her own interruption → §9.4. The Narrator's side → C02.

**History.** Changed since v4: a `character_turn` always gets a tool call back; her lines no longer reach the Narrator as notices beside its own writing. Changed 2026-11-16: say and attempt are one tool with fields; the Narrator's call returns when her run has ended, with all her lines in order, which decides the former open point on a second scene call; "not speaking" is a field, returned in the player's language. Changed 2026-11-18: a call with every field empty is refused; the row on an unread `set_scene` follows the retiring of §8.6.

### 7.4 She whispers to you

A whisper reaches only you and the Narrator; everyone else at the table sees that she whispered, not what she said.

| When | What happens |
|---|---|
| She whispers to you | Only you and the Narrator get the words. |
| You whisper to her with `/whisper` | She answers aloud or with a whisper, as she likes. |
| She wants to tell you something in private at the table | She whispers. Her DM tool is refused there (→ §7.6). |
| She wants to whisper to Lin | She cannot. Whispers between two characters are outside V1. |
| You do not know her name yet | The plain line shows "???" for her. |

| What Mia does | You | The Narrator | Lin |
|---|---|---|---|
| She says "Nice weather today." | the line | the line | the line |
| She whispers "Don't trust him." to you | the words | the words | |
| The plain line "Mia whispered to you", a setting | ✓ | ✓ | ✓ |

1. **The Narrator** calls Mia.
2. **Mia** whispers to you and says a line aloud, in the same run.
   > Mia whispers: "Don't trust him."
   > Mia says: "Nice weather today."
3. **You** read both.
4. **Lin** receives, with her next run, the spoken line and the plain line.
   She knows that Mia whispered to you, not what.
5. **You** ask Mia about it aloud.
   She may answer aloud.

**The rules**

*Who*

| What holds | Id |
|---|---|
| In V1 a character whispers only to the player, and she may whisper first. Whispers between two characters are outside V1. | `C03-46` `C04-B16` |
| The whisper is what she uses in place of a DM while she is with the player. | `C03-46` `SP59-A13` |

*The tool*

| What holds | Id |
|---|---|
| Whisper is a scene tool of its own, not a field on say: a forgotten field would be spoken aloud. A run may call say and whisper together. | `C03-46` `reading` |
| It stays so now that say and attempt are one tool: whispers are kept as they are, and the Narrator gets her whisper with her other scene calls when her run has ended (→ §7.3). | `D89-14.13` `reading` |
| A whisper to the player is text that waits in line: it goes at once, and it has not happened until the player reads it. | `C03-46` `C03-49` |
| "Group tool first" covers the whisper like every scene tool (→ §9.2). | `C03-46` `C03-55` |
| The tool's description tells her: "If you use the whisper tool, the others will not know what you said, but they will see that you whispered." | `C03-46` |

*Who receives what*

| What holds | Id |
|---|---|
| The words reach the player and the Narrator. The engine filters them, so that no other character receives them. | `C03-46` |
| The text a character sees does not tell her what the Narrator sees. | `C03-46` `reading` |
| Everyone present sees that a whisper happened, not what was said, the player and the characters alike. This holds for the player's `/whisper` too. | `C03-46` |

*The plain line*

| What holds | Id |
|---|---|
| The engine adds a plain line to the horizon of everyone present, such as "Mia whispered to {the player character's name}", with no call of the Narrator. The frontend shows it to the player. This is a setting; by default it is on. | `C03-46` `D89-13.45` |
| The whisper and its plain line are one item in the reading order: they are read, made void and rewound together. | `C03-46` |
| The plain line is content of the place, not a notice: it reaches another present character with her next run and starts no run. | `C03-46` |

*Answering*

| What holds | Id |
|---|---|
| The player's `/whisper` reaches her through the Narrator's `whisper` call, which she answers as she answers a `character_turn`. She may answer aloud or with a whisper. | `C03-46` |

**Edges**

| If | Then | Id |
|---|---|---|
| The player does not know the whispering character | The plain line shows "???" for her, and it never registers a name. | `C03-46` |
| The player has read her whisper | It registers her name like a spoken line (→ §16). | `C03-46` `C03-23` `reading` |
| The player interrupts before reading the whisper | The whisper and its plain line are void together, in every context that holds them. | `C03-46` `C03-40` |
| Someone looks for ticks on a whisper | There are none: a whisper is not chat. | `C04-B16` |

**Not settled.** When Lin receives the plain line of a whisper that Mia makes as her own interruption (open 3) → §9.4.

**Told elsewhere.** The record that keeps a whisper with the one it was said to → §4 "One context, and every item has a label". A whisper as her interruption after your group message → §9.4. How a name is registered → §16 "Names, "known" and contacts".

**History.** Changed since v4: "group tool first" covers the whisper. Changed 2026-11-16: confirmed that whisper stays a tool of its own beside the one tool for say and attempt.

### 7.5 You agree to meet, face to face

What you arrange at the table is arranged at the table: she states the plan with attempt, and the Narrator registers the meeting.

| When | Who registers the meeting |
|---|---|
| You agree at the table | The Narrator, from her attempt, at once when everyone in it is fully sure. She registers nothing herself. |
| One of those who agreed has already left the table | The Narrator's call is refused for her. It registers the meeting with those who are there. |
| You want to fix a meeting with someone who is not in the scene | Not the Narrator: its call takes only characters who are in the scene. You agree with her in a DM or a group, and she registers it herself. |
| You agree in a DM | She does, with her own tool (→ C04 §11). |
| A meeting is proposed in a group while she sits with you | She answers with the group event tool (→ §9.9). |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant N as Narrator
    participant M as Mia
    participant E as Engine
    P->>N: you say "Saturday at three, at the pier?"
    N->>M: calls Mia
    M->>N: attempt, she agrees and names place, time and who
    N->>E: registers the meeting, once both of you are certain
    Note over E: it counts when you have read up to it
    Note over M: no notice follows. The meeting is already in her context
    E->>M: at her leave the meeting appears in her list of open tasks
    E->>M: she is called to update her entries of coming tasks
    E->>M: on Saturday the Engine moves her to the pier
```

4: at the table only the Narrator registers a meeting.

6: she already holds entries of coming tasks in her memory. The Engine calls her about this one when she leaves, and no notice is sent before.

**The rules**

*At the table*

| What holds | Id |
|---|---|
| What is arranged in the scene is discussed in the scene. Her skill file says what, where and how. | `C03-34` |
| She gives the details of a meeting agreed face to face with attempt: place, time and who. | `C03-34` |
| In a scene only the Narrator registers a meeting, once both are certain. | `C03-34` `C04-H8` |
| The Narrator registers an event only when every character in it is fully sure. Its skill text says: when an event is 100% determined, call the tool immediately (→ C02). | `D89-14.7` |
| The Narrator's event call is refused for a character who is no longer in the scene: the engine checks who is there at the call. The refusal tells it to register the event with those who are there (→ C02, C05). | `D89-14.7` `reading` |
| The Narrator's event call takes only characters who are in the scene at the call. A meeting with someone who is elsewhere goes through a DM or a group, where she calls the event tool herself. | `D89-14.7` `D89-15.1` `reading` |
| Her skill text says: inside a scene she does not register events; that is handled for her and sent to her later. In a DM and in a group she has to propose or accept with the tool, so that the others on the communication device can see it. | `D89-14.8` |
| "Sent to her later" is the meeting in her list of open tasks when she leaves, not a notice. | `D89-15.1` |
| The Narrator's registration takes effect when the player has read up to it (→ §8.3). | `SP59-A18` |

*After it is registered*

| What holds | Id |
|---|---|
| The meeting is already in her context, so no notice is sent for it. | `C03-45` |
| The meeting appears in her list of open tasks when she leaves. | `C03-45` `C04-H6` `D89-15.1` |
| She already holds entries of coming tasks in her memory. At her leave she is asked to update them, and the engine calls her about it. | `D89-15.1` |
| That call is her leave reflection; the list stands in the fresh context after it (→ §10.2, §12.5). | `D89-15.1` `reading` |
| The engine moves her to the meeting place when the time has come. The rules on expiry and reminders hold as for every meeting. | `SP59-A10` |

**Edges**

| If | Then | Id |
|---|---|---|
| The player interrupts before reading up to the registration | The registration was never made. | `C03-40` `SP59-A18` |
| The reminder for a meeting with the player falls due while the two already sit together | It is not delivered (→ §7.7). | `C03-45` |
| The player tells her at the table to accept a proposal that stands in a group | The Narrator calls her, and she makes the group call in that run (→ §9.9). | `C04-D9` |
| The Narrator lets a character leave and calls the event tool afterwards | The call is refused for her (→ C02). | `D89-14.7` |
| Two characters want to meet without the player | In V1 they cannot DM or whisper each other, so such a meeting comes only from a group, by a member's call, or from a scene, by the Narrator's call. | `D89-14.7` `D89-14.8` |

**Not settled.** Nothing.

**Told elsewhere.** Which of her event tools works at the table → §5 "One tool list, and where each tool works". The meeting tool in chat and its consent windows → C04 §11 "Agreeing to meet, in chat". Deadlines and reminders of a meeting → C05. Her list of open tasks → §12 "Reflection".

**History.** Changed since v4: no notice at her leave for a meeting from her own scene. Changed 2026-11-16: the Narrator registers at once when everyone is fully sure; its call is refused for a character who has left; what her skill text says about meetings at the table, in a DM and in a group. Changed 2026-11-18: a meeting registered at her table appears in her list of open tasks when she leaves, and she is called to update her entries of coming tasks; the Narrator's call takes only characters who are in the scene.

### 7.6 Your DM while she sits with you

A DM to a character who sits with you waits: she receives it after she has left and has written her reflection on the visit.

| When | What happens |
|---|---|
| You DM her at the table | It shows one tick and a hint, and it waits. No run of hers starts. |
| She wants to DM you at the table | Her DM tool is refused: "You are with them now. Just say it to their face." She says it, or whispers. |
| Your DM reached her before she came to you | It is in her context. She may react to it at the table. |
| You write in a group she belongs to | That reaches her at once (→ §9.3). Only the DM waits. |
| You quit while the DM waits | It keeps waiting. A quit is not a leave. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant M as Mia
    participant N as Narrator
    Note over M: she sits with you in the café
    P->>E: 18:05 DM "Are you free tonight?"
    Note over E: the DM waits. One tick, and the hint "She is with you now and will see this after she has left"
    Note over N: the Narrator sees nothing of it
    P->>E: 18:40 you read her leaving
    E->>M: reflect on the visit
    M-->>E: 18:43 the reflection is written
    E->>M: your DM, with its 18:05 time
    M->>P: her answer, or "no reply"
```

**The rules**

*The wait*

| What holds | Id |
|---|---|
| The player's DM to a present character is not delivered until she has left. She receives it after her leave reflection is written. | `C03-43` `C04-E4` `C04-A9` |
| The DM never starts a run of hers while she is present. | `C03-43` |
| While it waits it shows one tick. The Narrator does not see it. | `C03-43` `C03-36` |
| After her leave she decides whether to answer. "No reply" is an answer. | `C03-43` |

*What the player is told*

| What holds | Id |
|---|---|
| The waiting DM carries a hint sentence, such as "She is with you now and will see this after she has left". The owner writes its final wording. | `C04-E4` `SP59-A13` |
| The hint is the one place where the interface says a rule in words. | `SP59-A13` |
| At the first start, when a world is created or played for the first time, the player is walked through every component. Why no DM is needed while together is explained there. | `SP59-A13` |
| A group message reaches her at once and a DM does not. This seam is accepted in V1, because texting someone you are with is very rare. | `SP59-A13` |

*Her own DM tool*

| What holds | Id |
|---|---|
| A present character cannot DM the player's character. Her DM tool is refused as a limitation, with "You are with them now. Just say it to their face." | `C03-34` `SP59-A13` |
| She says it directly, or uses the whisper tool (→ §7.4). | `SP59-A13` |

*A DM from before*

| What holds | Id |
|---|---|
| A DM that was delivered before she became present is in her context. She can react to it in the scene. | `SP59-A13` |
| Her DM tool then tells her that the player's character is present. Nothing is counted as "no reply". | `SP59-A13` |
| The "no reply" value of her DM tool works while she is present, so that such a DM can be closed, and it is not counted. | `C03-34` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| A DM is not yet delivered when she is brought in | It waits until she has left. One that is already in her running run stays there. | `C03-43` `C04-E4` `reading` |
| The player sends another DM while her leave reflection is being written | It waits behind the older ones, so that their order stays. | `C03-12` `reading` |
| Her leave reflection fails | The DMs go on waiting. A waiting DM counts as a call, so the player gets the notice with retry or rewind (→ §10.4). | `C03-52` `SP59-A13` |
| The Narrator brings her back before the reflection is written | She comes in first, and the DMs wait for her next leave (→ §10.5). | `C03-43` `reading` |
| The player quits | A quit is not a leave: she is still present at the next entry, and the DMs keep waiting (→ §13). | `C03-39` `reading` |
| The player rewinds | DMs that waited at the chosen time wait again. An unanswered DM waits like any other if she is present in the copy. | `C03-43` |
| The player interrupts in the scene | A waiting DM is a real event. The cut does not touch it (→ §8.5). | `C03-40` |

**Told elsewhere.** What each tick means → C04 §5 "A DM, from sending to answer". How the waiting DMs are handed over → §10.3. A group message to her → §9 "Groups while she is with the player".

**History.** Changed since v4: only the DM waits; a group message reaches her at the table.

### 7.7 A reminder falls due while she sits with you

A notice, a reminder for example, does not bring her up while she sits with you: it comes along with her next run, or not at all when its reason is gone.

| When | What happens |
|---|---|
| A notice falls due for Mia, who sits with you | No run starts. It comes along with her next run, at its place in time. |
| Its reason is gone by then | It is never delivered. |
| She leaves before any run has brought it | It enters her context before her leave reflection. |
| A notice falls due for Noa, who is at home | She gets it at once, and may write to you. |
| A check-in, the Scheduler's invitation to write to you first, falls due for Mia | It skips her. Nothing is kept for later. |

```mermaid
flowchart TD
    A["Something falls due for a character"] --> B{"What is it?"}
    B -->|"A notice: a calendar notice, a reminder, the outcome of a meeting"| C{"Is she with you?"}
    B -->|"A check-in"| K{"Is she with you?"}
    C -->|"No"| D["She gets it at once. Her run starts"]
    C -->|"Yes"| E["No run starts. The notice waits"]
    E -->|"A run of hers starts"| F{"Does its reason still hold?"}
    E -->|"She leaves first"| I["It enters her context before her leave reflection"]
    F -->|"Yes"| G["It comes along, at its place in time"]
    F -->|"No"| H["It is never delivered"]
    K -->|"No"| L["Her run starts. She writes to you, or sends nothing"]
    K -->|"Yes"| M["It skips her"]
```

1. 14:50 **You** and Mia sit down in the café.
   You agreed by DM to meet there at 15:00.
2. 15:00 **The reminder** for that meeting falls due.
   It is never delivered, because you have met.
3. 15:00 **The calendar notice** for Mia's dinner with Ren at 18:00 falls due.
   Nothing happens.
4. 15:10 **The Narrator** calls Mia.
5. **Mia** receives what happened at the table since her last run, then the 15:00 notice, then the call.
   She may act on the notice, or let it pass.
6. 15:00 **Noa**, at home, has a reminder for a meeting that you forgot.
   She receives it at once and may write to you.

**The rules**

*A notice starts no run*

| What holds | Id |
|---|---|
| A notice never starts a run of a present character in V1: a calendar notice, a meeting reminder, a meeting notice, the outcome of a consent window. | `C03-45` `C04-E7` `SP59-C11` |
| The reason: notices exist because a character may forget. They carry little that she cannot read from the event's entry and the current time. | `C03-45` |
| A notice requires nothing of her. She may act on it with a scene tool, or let it pass. | `C03-45` `C03-48` |
| A character who is not present receives her notices at once, in the background, because she has to be able to react to the player. | `SP59-C11` |

*When it reaches her*

| What holds | Id |
|---|---|
| A notice that still holds reaches her with her next run: a call of the Narrator, or a group message. It stands at its place in fictional time and keeps the stamp of its firing. | `C03-45` `reading` |
| A notice whose reason is gone is not delivered. | `C03-45` |
| A notice that still holds and has not reached her when she leaves enters her context before her leave reflection, so that the reflection has it. | `C03-45` `D89-13.32` |
| The outcome of a meeting, and other meeting notices, go the same way. | `C03-45` `D89-13.31` |
| A notice carries the real reason: it says in in-world words what it is and why she gets it now, also when it reaches her late with her next run (→ C05). | `D89-14.6` `reading` |
| A character gets no reminder before the time of an event. The Scheduler moves her to a planned event (→ C05). | `D89-14.6` `D89-14.c` |

*Check-ins*

| What holds | Id |
|---|---|
| The Scheduler skips a present character for check-ins. A skipped check-in is not kept for her leave. | `C03-45` `C04-G4` |
| A check-in is valid only while she is not present. "Send nothing" on a check-in is counted against a limit of its own kind, default **10** (→ C04 §10). | `D89-13.31` |

*Other work of the Scheduler*

| What holds | Id |
|---|---|
| Scheduler items that would move her, the presence refresh for example, are skipped while she is with the player. Her leave reflection sets her place. | `C03-45` `D89-13.45` |

**Edges**

| If | Then | Id |
|---|---|---|
| An interruption cuts the run in which a notice reached her | The notice is sent again with her next run, with its stamp and text unchanged (→ §8.5). | `C03-40` `C03-45` |
| A meeting was registered in the scene she sits in | No notice is sent: it is already in her context (→ §7.5). | `C03-45` |
| A notice falls due while her leave reflection is being written | It waits until the reflection is written (→ §10.2). | `C03-12` |
| A mail item of a functional character falls due while she is with the player | It is cancelled, and she gets a reminder after her leave reflection (→ §17). | `C03-26` |

**Not settled.** Step 3 of the case, and step 1 of §9.1, tell of a calendar notice that falls due three hours before a dinner of two characters; §10.3 has a reminder and a calendar notice for such a dinner too. Whether such a notice still exists, now that a character gets no reminder before the time, is for C05 to say. The examples stand as they were.

**Told elsewhere.** What starts a run of a present character → §9.1. The check-in settings, the pause and the limit → C04 §10 "Check-ins". Reminders and deadlines of a meeting → C05.

**History.** Changed since v4: a notice started a run, and check-ins were held until her leave. Both are replaced. Changed 2026-11-16: a notice carries the real reason; no reminder before the time of an event.

### 7.8 What the Narrator knows of her chats

The Narrator sees no DMs and no groups: it calls her and adapts to what comes back.

| What | The Narrator | Mia |
|---|---|---|
| Her lines, attempts and whispers at the table | ✓ | ✓ |
| Your DMs with her | | ✓ |
| Her groups | | ✓ |
| The reason of the meeting that brought her here | ✓ | ✓ |
| The Narrator's list of planned events | ✓ | |

1. **You** quarrelled with Mia in a DM.
   She still agreed to come.
2. 18:10 **Mia** arrives.
3. **The Narrator** knows only the reason of the meeting.
   It calls Mia before it describes how she behaves.
4. **Mia** answers coldly.
5. **The Narrator** writes on from there.

**The rules**

*Nothing is pushed*

| What holds | Id |
|---|---|
| The Narrator gets no arrival note about chat and no chat content. It calls a character normally and adapts to what comes back; the meeting's reason stays as it is. | `C03-36` |
| A present character's group messages do not reach the Narrator either. Only her scene tools do. | `C03-36` `reading` |

*What keeps the story consistent*

| What holds | Id |
|---|---|
| The Narrator's prompt says to call the character before describing how she behaves, so that it describes no attitude that she then contradicts. | `C03-36` `reading` |
| The Narrator keeps its keyword search over conversations, for the case that a factual error could result (→ C02). | `C03-36` |
| A character who remembers something differently from the record is within her horizon and is not corrected. Characters may lie. | `C03-36` |

*What she does not see*

| What holds | Id |
|---|---|
| After a compaction the Narrator receives a list of the planned events of the next **48** hours, marked very clearly as planned events. The list must not get into any character's horizon. | `SP59-A19` |
| Each entry of that list names who takes part. | `D89-13.31` |

**Edges**

| If | Then | Id |
|---|---|---|
| The player was writing in a chat while the scene stood still | The Narrator is not told that the player was on the phone (→ §9.5). | `C03-36` |
| She whispers to the player | The Narrator gets the words, like every scene call of hers (→ §7.4). | `C03-46` |

**Told elsewhere.** The Narrator's search and its skill-text lines → C02. What the Narrator can search in chat → C04 §13 "Looking up old chats". The Narrator's look-up of planned events → C02 and C05.

**History.** Unchanged since v4, except the two rows on the list of planned events.

## C03 §8 — What the player has not read yet

The Narrator and the characters write ahead of you, and what has not been shown to you has not happened yet.

Everyone at the table shares one horizon, and it is yours. Writing ahead only saves you waiting.

The situations of this chapter:

*Ahead of you*

| § | The case | The word a search looks for |
|---|---|---|
| 8.1 | When a sentence counts as read | Read means shown; the reading position |
| 8.2 | She knows more than you have read | Running ahead; text that waits in line (pre-generated content) |
| 8.3 | Things that happen only when you have read up to them | A call that takes effect when read; the three kinds of content |

*You interrupt*

| § | The case | The word a search looks for |
|---|---|---|
| 8.4 | You interrupt in the middle of a round | The interruption; the cut |
| 8.5 | What she gets back after the cut | Sent again; a cut that reaches into the middle |
| 8.6 | She wants to speak while her leaving is still unread | Retired on 2026-11-18: the case cannot arise. What is left: the guard for a scene tool that would wait for the player (case A) |

### 8.1 When a sentence counts as read

A sentence is read when its first letter is shown to you.

| When | Is it read? |
|---|---|
| You press, and the first letter of a sentence appears | Yes, from that moment, also when you have not finished it. |
| A sentence is written and not yet shown | No. It has not happened yet. |
| The chat panel covers the scene while a sentence is shown | Yes. The scene's history lets you catch up. |
| A character says a line as her own interruption | Yes, when the Engine pushes it to your screen (→ §9.4). |
| A notification tells you of something in the scene | That decides nothing. Only the scene decides what is read. |

| Sentence | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Written | ● | ● | ● | ● |
| Shown to you | ● | | | |
| After your next press: shown to you | ● | ● | | |

Heavy line after sentence 1: you have read to here.

1. **The Narrator** has written four sentences.
   Sentence 1 is on your screen.
2. **You** press space.
   The first letter of sentence 2 appears.
3. **The scene** counts sentence 2 as read from that moment.
   Sentences 3 and 4 have not happened yet.

**The rules**

*Read means shown*

| What holds | Id |
|---|---|
| A sentence is read when its first letter is shown to the player. That is the press that reveals it, not the press that moves past it. | `SP59-A2` |
| What has been shown is valid. What has not been shown is still hidden. | `SP59-A2` |
| While the Narrator generates, the frontend draws the sentence letter by letter in real time, so the first sentence is usually shown as it is written. | `SP59-A2` |

*Where the player looks*

| What holds | Id |
|---|---|
| Shown counts as read also while the chat panel covers the scene. | `SP59-A2` |
| The scene has a history. It holds everything inside the player's horizon. | `SP59-A16` |
| A notification never decides what counts as read. That is decided in the scene only. | `SP59-A2` |

*The reading position*

| What holds | Id |
|---|---|
| The reading position is the last sentence that has been shown to the player. Every wait and every cut of this chapter is measured against it. | `C03-49` `C03-40` |
| A wait for the reader is over when the sentence in question is shown, not at a later press. | `C03-49` |

**Edges**

| If | Then | Id |
|---|---|---|
| A character's line appears as her own interruption | The engine counts it as read when it pushes the line to the frontend, whether the player looks or not (→ §9.4). | `C03-59` |
| The player's group message is an interruption | It carries the reading position that the player's screen had when it was sent (→ §9.3). | `C03-57` |

**Not settled.** What holds for a sentence that is still arriving at the moment of an interruption: the sources do not say (open 11).

**Told elsewhere.** The notification and its two forms → §9.4. The frontend's side of reading and auto-play → C11.

**History.** Since v4: "read" is fixed as "the first letter is shown"; v4 counted the press on the last sentence.

### 8.2 She knows more than you have read

A character may write ahead of you: she receives text that you have not read and answers it, and none of it has happened until you read it.

| Sentence | 1 | 2 | 3 | 4 | 5 | 6: the Narrator calls Mia | Her line: Mia says "I have to go soon." |
|---|---|---|---|---|---|---|---|
| Written | ● | ● | ● | ● | ● | ● | waits in line |
| Shown to you | ● | ● | ● | | | | |
| Mia's context holds | ● | ● | ● | ● | ● | ● | ● |
| If you read on: shown to you | ● | ● | ● | ● | ● | ● | ● |

Heavy line after sentence 3: you have read to here.

1. **The Narrator** writes six sentences and calls Mia.
2. **You** are at sentence 3.
3. **Mia** receives sentences 4 to 6 with the call and says her line.
   > Mia says: "I have to go soon."
4. **The scene** puts her line behind sentence 6.
   It waits in line there: it is written, and you reach it by reading.
5. **You** read on and meet her line behind sentence 6.
   Only then has she said it.

**The rules**

*Running ahead*

| What holds | Id |
|---|---|
| A character may generate ahead of the player. Content that the player has not read has not happened yet. | `C03-49` |
| Writing ahead is an improvement of the experience on the engine's side. It changes nothing about the horizon that the player, the Narrator and the present characters share. | `SP59-A1` |
| What she receives is not limited to what the player has read (→ §7.2). | `C03-32` |

*What goes at once*

| What holds | Id |
|---|---|
| Say, attempt and whisper change no state of the world, so they are always sent at once, as text that waits in line. | `C03-49` |
| Her line takes its place behind the last written sentence, and the player reaches it by reading. | `C03-49` |

*What keeps it safe*

| What holds | Id |
|---|---|
| Two things keep running ahead safe: the cut at an interruption (→ §8.4), and the wait of every call whose outcome depends on something unread (→ §8.3, and the guard in §8.6). | `C03-49` `C03-32` |
| A character's side is safe in V1 because she can change nothing by herself. The Narrator resolves, compacts and manages the story. | `SP59-A18` |

**Edges**

| If | Then | Id |
|---|---|---|
| Her reflection starts while unread text is in her context | The reflection never holds content that the player has not read, void content, or an open tool call (→ §12). | `C03-08` |
| A line of hers is her own interruption | It does not wait in line: it appears at once (→ §9.4). | `C03-59` |

**Told elsewhere.** What a run delivers to her → §7.2. Her line after another member's group message, which waits in line too → §9.6. Lines and compaction, which count what you have read → §12 "Reflection".

**History.** Unchanged since v4. Changed 2026-11-18: only the pointer to §8.6, which is retired.

### 8.3 Things that happen only when you have read up to them

A few calls change a fact of the world; they are written ahead like text, and they take effect only when you have read up to them.

| What it is | Kind | Until you have read up to it | If you interrupt first |
|---|---|---|---|
| Narration | text | has not happened | cut |
| Her line, her attempt, her whisper | text | has not happened | cut |
| `set_scene`: the place changes, someone comes or leaves | call | waits | never made |
| A tool that moves time | call | waits | never made |
| The Narrator registers a meeting | call | waits | never made |
| A tool of a plugin or of a clerk that changes a fact | call | waits | never made |
| Her group message, her group event call | call | held | void |
| A notice to her, your own message | real event | has happened | stays |

```mermaid
sequenceDiagram
    autonumber
    participant N as Narrator
    participant E as Engine
    participant P as You
    participant M as Mia
    N->>E: writes 5 sentences, then set_scene "the harbour, 19:00"
    Note over N: its run stands at that call
    Note over P,M: you have read 3 sentences. For everyone it is still afternoon, in the café
    P->>E: you read on, the first letter of sentence 5 is shown
    E-->>N: the set_scene takes effect, its result returns
    Note over P,M: it is 19:00, at the harbour
    N->>M: calls her
    E->>M: with the call, where the scene moved and how the time changed
```

1: a call that takes effect when read is written ahead like a sentence, but nothing changes yet.

5: the change lands in her context without a call of its own.

**The rules**

*Three kinds*

| What holds | Id |
|---|---|
| Everything a model produces is one of three kinds: text that waits in line (pre-generated content), a call that takes effect when read, or a real event. | `C03-49` `C04-A19` |
| On a character's side the text is the narration delivered to her and her own say, attempt and whisper. The real events are a notice to her and a message from the player. | `C03-49` `C03-40` |

*What takes effect when read*

| What holds | Id |
|---|---|
| These calls take effect when read: `set_scene`, the tools that move time, the Narrator's registration of a task, a functional character's tool that changes a fact, and a plugin tool that changes a fact. The list is closed for V1. | `SP59-A18` |
| On a character's side two calls take effect when read: her group message while she is present, and her group event call (→ §9.7, §9.9). | `C03-49` `C03-30` `C04-A19` |
| The reason: an interruption would have to recover every state that the call affected, and what the call triggered may trigger further events. | `SP59-A18` |

*How the wait works*

| What holds | Id |
|---|---|
| The result of such a call returns only when the player has read up to it. The run of the one who called stands at that call meanwhile. | `C03-49` |
| A call that the player has not read up to was never made. An interruption makes it void. | `C03-40` `C03-49` |

*Place and time*

| What holds | Id |
|---|---|
| Once a `set_scene` or a time tool has taken effect, a present character is told of it when she is next called (→ §7.2). | `SP59-C12` |

**Edges**

| If | Then | Id |
|---|---|---|
| The unread change has made a waiting call impossible | The call is refused and shows its cause (→ the guard in §8.6). | `C03-49` `C03-50` |
| The player declines a change in its consent window | That is an answer, not an interruption. The change is not made, and nothing is cut (→ §10.1). | `C03-40` |
| A plugin lowers a value, HP for example, with a hit that is two sentences ahead of the player | The value changes only when the player has read up to the hit. The Narrator calls the plugin's tool, once, at the close of the exchange. | `SP59-A18` |

**Told elsewhere.** The three kinds in full, and the test that tells them apart → C09 and C12. Whose tools change a fact, and plugins → §5 "One tool list, and where each tool works". The hold on her group message → §9.7.

**History.** Changed since v4: her group event call is a second call of hers that takes effect when read. Changed 2026-11-18: only the pointer to §8.6, which is retired.

### 8.4 You interrupt in the middle of a round

When you interrupt, everything that had not been shown to you is cut from the Narrator's context and from the context of every character at the table, with everything that was made from it.

| When | Is it an interruption? |
|---|---|
| You type in the scene, or press something that interrupts | Yes. |
| You write in a group, and a member sits with you | Yes, when something is unshown or the Narrator is in the middle of a round (→ §9.3). |
| A character says a line of her own after your group message | Yes, from her side (→ §9.4). |
| You decline a change in its consent window | No. That is your answer, and nothing is cut. |
| You DM someone, or write in a group with nobody at the table | No. |

| Sentence | 1 | 2 | 3 | 4 | 5 | 6: the Narrator calls Mia | Her line: Mia says "I have to go soon." |
|---|---|---|---|---|---|---|---|
| Written | ● | ● | ● | ● | ● | ● | waits in line |
| Shown to you | ● | ● | ● | | | | |
| Mia's context holds | ● | ● | ● | ● | ● | ● | ● |
| After you interrupt at 3: Mia's context | ● | ● | ● | cut | cut | cut | cut |

Heavy line after sentence 3: you have read to here.

1. **The Narrator** writes six sentences and calls Mia.
2. **Mia** receives sentences 4 to 6 and says a line.
3. **You** are at sentence 3 and type in the scene.
   > You say: "Wait!"
4. **The Engine** cuts sentences 4 to 6 and her line, for the Narrator, for Mia and for Lin.
   Every context equals yours.
5. **Mia** never said her line.
   Nobody receives it again, and she does not know that she wrote it.
6. **The Narrator** goes on from your line and may call her.
   She then writes anew, from where you are.

**The rules**

*What an interruption is*

| What holds | Id |
|---|---|
| The player interrupts at a reading position, by sending input in the scene or by a press that interrupts. | `C03-40` |
| The player's message in a group with a present member can cut too, and so can a present character's own line after it (→ §9.3, §9.4). | `C03-40` `C03-57` `C03-59` |
| A click that declines a consent window is a result, not an interruption. | `C03-40` |
| The player's action is a decision made on the player's horizon. Content that was built on what the player has not read or not agreed to is given up. | `SP59-A1` |

*The cut*

| What holds | Id |
|---|---|
| For each present character the engine finds the first entry in her delivery record that is void: content that the player had not read at that position, or anything she made from it. | `C03-40` |
| The engine cuts her context from that entry to its end. It never removes something from the middle. | `C03-40` `C04-E6` |
| The reason: a provider rejects a request whose earlier part has changed while thinking is kept. So a context may change only by appending or by a cut from its end. | `C03-40` |
| The Narrator's context is cut in the same way, so that every context equals the player's. | `C03-40` |

*What is gone*

| What holds | Id |
|---|---|
| Narration and lines that the player had not read are removed. | `C03-40` |
| Her own say, attempt or whisper that the player had not read is removed with the thinking around it. It is never sent again to anyone. | `C03-40` |
| A call that the player had not read up to was never made. An unread `set_scene` that removes her leaves her present. | `C03-40` |

*After the cut*

| What holds | Id |
|---|---|
| She is given the current state and generates anew. | `C03-40` |
| What happens in the scene after the interruption reaches her with her next run. | `C03-40` `C04-E6` |

**Edges**

| If | Then | Id |
|---|---|---|
| A call is still in flight at the interruption: the Narrator's own, or a `character_turn` | It counts as something to cut. | `C03-40` `C03-57` |
| The narration of an attempt was not shown | The attempt did not happen. | `C03-40` |
| A line of hers had been read, and the same model step also holds an unread part | The step leaves her history, and the read part returns as plain labelled text. | `C03-40` |
| A whisper and its plain line were unread | They are void together, in every context that holds them. | `C03-40` `C03-46` |
| The player rewinds | Her context is rebuilt: it holds what was delivered to her and read by the player at or before the chosen time (→ §4). | `C03-35` `C04-A8` |

**Told elsewhere.** What the Narrator does with your input after the cut → C02. The Narrator that stands still after your group message → §9.5. Interruption and rewind in full → C09.

**History.** Changed since v4: the player's group message and a character's own line can cut too.

### 8.5 What she gets back after the cut

What was real stays real: a notice or a message that the cut took away together with the unread text is sent to her again, and her own unread words are not.

| In her context | After your interruption |
|---|---|
| Narration and lines you had not read | removed |
| Her own line, attempt or whisper you had not read | removed, never sent again |
| Her own line you had read | stays |
| A notice that reached her | sent again with her next run, if it still holds |
| Your DM that waits for her | not touched |
| A group message you have answered | stays |
| Another member's group message | sent to her again |
| Her group message that is held | void |
| Her group message that went out | stays, she knows that she sent it |
| An unread `set_scene` that removes her | never made, she is still with you |

| Sentence | 1 | 2 | 3 | 4 | 5 | Notice: dinner with Ren at 18:00 | 6: the Narrator calls Mia | Her line: Mia says "I have to go soon." |
|---|---|---|---|---|---|---|---|---|
| Shown to you | ● | ● | ● | ● | | | | |
| Mia's context holds | ● | ● | ● | ● | ● | ● | ● | ● |
| After you interrupt at 4: Mia's context | ● | ● | ● | ● | cut | sent to her again | cut | cut |

Heavy line after sentence 4: you have read to here.

1. **The Narrator** calls Mia at sentence 6.
   With the call she receives sentences 4 to 6 and, at its place in time, the notice for her dinner with Ren.
2. **Mia** says her line.
3. **You** have read sentence 4 and type in the scene.
4. **The Engine** cuts her context from sentence 5 to its end.
   The notice lies behind sentence 5, so it goes with the rest.
5. **The notice** is real.
   It comes to her again with her next run, with the same time stamp.
6. **Mia** never said her line.
   Nobody receives it again.

**The rules**

*Sent again*

| What holds | Id |
|---|---|
| Entries behind the cut that are still valid are delivered to her again as new input: content that the player had read, notices, and group messages. | `C03-40` |
| They reach her with her next run. | `C03-40` `C04-E6` `SP59-A10` |
| A notice that is sent again is the same firing in a new delivery. Its stamp and its text are unchanged, and it is not a second firing. | `C03-40` |
| A notice counts as delivered only while the context it arrived in is still valid. | `SP59-A10` |

*Not sent again*

| What holds | Id |
|---|---|
| What she herself wrote in the cut part is gone and is never sent again to anyone. | `C03-40` |
| A notice is not sent again when what caused it is itself void, or when its reason is gone (→ §7.7). | `C03-40` `C03-45` |

*What the cut leaves alone*

| What holds | Id |
|---|---|
| A DM of the player that waits for her is not touched. | `C03-40` `C03-43` |
| A group message that the player has answered is something the player has seen. It stays in what she receives (→ §9.3). | `C03-58` |
| A group message of hers that went out stays in her context (→ §9.7). | `C03-64` |
| Nothing that a present character sent to chat is ever taken back: her DM tool is refused, and her group message goes out only when the player has been shown everything in her context. | `C04-E6` `C03-47` |

*What the tests check*

| What holds | Id |
|---|---|
| After a cut a context holds no void entry, and every valid entry once. | `C03-40` |
| Every notice has one firing and at most one delivery in a live context. | `C03-40` |
| A character's output is never sent again after it was made void. | `C03-40` |

**Edges**

| If | Then | Id |
|---|---|---|
| A notice lies in the part of her context that the cut leaves | It stays delivered and is not sent again. | `C03-40` `reading` |
| Her held group answer and the member's message that caused it lie behind the cut | The held call is void, and the member's message is sent to her again (→ §9.7). | `C03-47` `C03-40` |
| An unread `set_scene` that removes her lies behind the cut | It was never made, and she is still with you (→ §8.4). A scene call of hers cannot wait for it any more; if one ever did, by the guard in §8.6, it is void with it. | `C03-40` `C03-49` `D89-15.1` |

**Told elsewhere.** The delivery record that the cut reads → §4 "One context, and every item has a label". Notices for a character who sits with you → §7.7. Her group message at an interruption → §9.3 and §9.7.

**History.** Changed since v4: a notice is sent again with her next run, not at once; group messages can be among what is sent again. Changed 2026-11-18: the last edge follows the retiring of §8.6.

### 8.6 She wants to speak while her leaving is still unread

This case cannot arise since 2026-11-16: the Narrator's call returns only when her run has ended (→ §7.3), so no run of hers is still going when the Narrator writes her leaving.

**The rules**

| What holds | Id |
|---|---|
| The guard: if a scene tool call of hers ever meets a `set_scene` that removes her and that the player has not read, the call waits until the player has read up to it. If she has left by then, it is refused with its cause, the change in which she left. | `C03-49` `C03-50` `D89-15.1` |

**Told elsewhere.** What an interruption does to an unread `set_scene` that removes her → §8.4. The case as it was told, with its picture, steps, rules and edges → backup B2, "Retired on 2026-11-18: §8.6 as it stood in v6".

**History.** Changed since v4: a reminder starts no run of hers, so the case needs a run that is still going; what a declined change does to her line is settled. Changed 2026-11-16: only a "Not settled" line. Changed 2026-11-18: the situation is retired by the owner, with one guard row and the pointer to §8.4; its content is in the backup.

## C03 §9 — Groups while she is with the player

A character who sits with you still gets her group chats.

People who sit together rarely use their phones, so everything in this chapter is rare; it is kept because a player may use it.

The situations of this chapter:

*What brings her up*

| § | The case | The word a search looks for |
|---|---|---|
| 9.1 | What makes her reach for her phone | What starts a run of a present character |
| 9.2 | She answers in the group before she speaks | Group tool first |

*You write*

| § | The case | The word a search looks for |
|---|---|---|
| 9.3 | You write in the group yourself | The player's group message as an interruption |
| 9.4 | She says something aloud after your group message | Her interruption: a line that appears at once |
| 9.5 | The scene stands still until you press | The stopped Narrator |

*Someone else writes*

| § | The case | The word a search looks for |
|---|---|---|
| 9.6 | Ren writes in the group | A message of another member; the open round; a line that waits in line |
| 9.7 | Her message waits until you have read on | The hold; a group message that is not shown to the player yet |
| 9.8 | The story goes on before she has answered Ren | Her run ends when a round of the Narrator starts |

*Special cases*

| § | The case | The word a search looks for |
|---|---|---|
| 9.9 | Ren proposes a meeting in the group | Group events: proposing, accepting, cancelling |
| 9.10 | A compaction, a quit or a rewind in the middle of it | The owed answer, read from the record |

### 9.1 What makes her reach for her phone

Only what demands her answer brings her up.

```mermaid
flowchart TD
    S["Mia sits with you in the café. The Narrator has finished its round, and you have read all of it"] --> A["Something arrives for Mia"]
    A --> B{"What is it?"}
    B -->|"The Narrator calls her"| R["Her run starts"]
    B -->|"You write in one of her groups"| R2["Her run starts at once"]
    B -->|"Another member writes in one of her groups"| C{"Does the Narrator have an open round?"}
    C -->|"No"| R
    C -->|"Yes"| W["It waits for the Narrator's call or the end of the round"]
    B -->|"A notice"| N["No run. It comes along with her next run"]
    B -->|"Your DM"| D["No run. It waits until she has left"]
```

1. 15:00 **The calendar notice** for Mia's dinner with Ren falls due.
   Nothing happens.
2. 15:05 **Ren** writes in the weekend group.
   Mia's run starts.
3. **Mia** receives, in the order of their times: what happened at the table since her last run, the 15:00 notice and Ren's message.
4. **Mia** answers Ren in the group.
5. 15:06 **You** DM her.
   Your DM shows one tick and waits until she has left.

**The rules**

*What starts her run*

| What holds | Id |
|---|---|
| Three things start a run of a present character: a call of the Narrator (`character_turn`), the player's message in a group she belongs to, and another member's message in such a group. | `C03-54` `C03-42` `C04-B14` |
| Only what demands her action brings her up at once. Today that is the group chat, and it stands for every later tool that works the same way. | `C03-54` |
| Two paths carry such a demand to her: the Narrator, inside the scene, and the engine, for the group chat. | `C03-54` |

*What starts none*

| What holds | Id |
|---|---|
| A notice never starts her run in V1. A notice that still holds comes along with her next run. (reading 39) | `C03-54` `C03-45` `C04-E7` |
| The player's DM never starts her run. It waits until she has left and her leave reflection is written. | `C03-43` |

*Group messages and proposals*

| What holds | Id |
|---|---|
| The player's group message is delivered to her at once (→ §9.3). | `C03-56` |
| Another member's message starts her run only when the Narrator has no open round; otherwise it waits (→ §9.6). | `C03-63` |
| A proposal in a group calls on her like a group message, and the player's accepting a proposal counts like the player's message there (→ §9.9). | `C04-D9` |

*What her run delivers*

| What holds | Id |
|---|---|
| A run of hers delivers everything inside her horizon that she has not yet received, read by the player or not, and the notices and group messages that wait for her. (reading 33) | `C03-32` `C04-E5` |
| Everything reaches her in the order of fictional time. Every message carries its true time stamp. | `C03-32` |
| A group message that reaches her while she is present says in its label that she is here, with whom, and which tool answers it. | `C03-31` `C04-A13` |

**Edges**

| If | Then | Id |
|---|---|---|
| The reason of a notice is gone before her next run, for example a reminder of a meeting with the player whom she has already met | The notice is not delivered. | `C03-45` |
| A check-in falls due while she is with the player | It skips her. "Send nothing" on a check-in is counted against a limit of its own kind, default **10**, and only while she is not present. | `C03-45` |
| A world opens, after a restart or a rewind, or a forced compaction has finished | The engine checks whether a present member still owes a group answer, and hands the message to her (→ §9.10). | `C03-67` |

**Not settled.** Nothing.

**Told elsewhere.** Notices and check-ins for a character who is with you → §7 "While she is with the player". What starts a run of a character who is elsewhere → §6 "A run". Your DM to her → §7 "While she is with the player".

**History.** Changed since v4: Backup B1, rows 1 to 3 and 33, and P1.

### 9.2 She answers in the group before she speaks

When a group message has reached her and she has not answered it, she answers it with the group tool before she uses any scene tool; this is "group tool first".

| When | What happens |
|---|---|
| She has answered the group and calls the group tool for it again in the same run | The second answer is refused, and she is told to wait for replies. In her next run she may write there again, and a new message of yours in that group allows one more answer at once. |

```mermaid
sequenceDiagram
    autonumber
    participant N as Narrator
    participant E as Engine
    participant M as Mia
    Note over E,M: Ren's message from the weekend group waits for Mia: "What are we eating tonight?"
    N->>E: calls Mia
    E->>M: the call, with Ren's message
    M->>E: say
    E-->>M: refused, answer in the group first
    M->>E: group tool, "no reply"
    E-->>M: accepted
    M->>E: say, with her line
    E-->>N: her line
```

7: the say is accepted now.

8: you wait a few seconds longer for her line.

**The rules**

*Group tool first*

| What holds | Id |
|---|---|
| Whenever a group message has reached a present character and is not yet answered, she answers it with the group tool before any scene tool. | `C03-55` |
| A scene tool (say, whisper, attempt) called before that is refused. The refusal asks her to answer in the group first. | `C03-55` `C03-34` `C03-46` |
| "No reply" counts as an answer. After her group answer her scene tools work. | `C03-55` |

*Where it holds*

| What holds | Id |
|---|---|
| It is one rule everywhere, also inside a call of the Narrator. She gets no two restrictions that pull against each other, because a model that is unsure what to do first writes worse. | `C03-55` |
| The rule covers every group message delivered to her while she is present, the player's and another member's alike. (reading 52) | `C03-55` |
| She answers every group. She owes one call of the group tool for each group that wrote to her. | `C03-48` `C04-B17` |
| Inside a call of the Narrator her spoken answer comes after her group answer. The few seconds of waiting are accepted in V1. (reading 53) | `C03-55` |

*Engine and skill text*

| What holds | Id |
|---|---|
| The engine enforces the order. Her skill text says the same. | `C03-55` |
| Her skill text leads her slightly towards answering in the group only, from where she is, and towards texting less while she is with someone. Acting in the scene afterwards is not needed and not forbidden. | `C03-55` |
| Her skill text encourages her not to call other tools when she answers a group chat. She may go on discussing later, or not. | `D89-14.13` |

*One answer in a run*

| What holds | Id |
|---|---|
| She answers a group once in a run. The group tool refuses a second answer to the same group in that run and tells her to wait for replies instead. This is a trade-off of V1. | `D89-14.9` `D89-14.13` |
| One call of the group tool is one message. Her skill text asks her to finish her answer in one message, which may be short (→ C04 §4.2). | `D89-15.1` |
| A new message of the player in that group allows one more answer in the same run: a member who has answered may answer again (→ C04 §7.3). | `D89-15.1` |
| The limit holds for one run only. In her next run she can call the tool again, whether a real answer came or not. | `D89-14.13` |
| The reason: her group message is acted on at once, and at the table the Narrator may go on writing while things happen in the group in parallel. | `D89-14.13` `D89-14.14` |
| She keeps the ability to search her group chats and DMs on demand. | `D89-14.13` |

*The count of silences*

| What holds | Id |
|---|---|
| In a group, while she is present, "no reply" is neither counted nor refused. The limit of **20** comes back when she leaves. | `C03-44` `C04-F4` |
| That count is worked out from the record, never from what her context holds, so it stays right through a rewind and a compaction. (reading 27) | `C03-44` `C04-F4` |

**Edges**

| If | Then | Id |
|---|---|---|
| She writes say and the group tool in one model step, say first | The say is refused. She calls again in the right order. | `C03-55` |
| She keeps calling scene tools before the group tool | The refusal counts like any other: **3** refusals in a row end her run. | `C03-55` `C03-50` |
| The player writes again in the same group before she has answered | The newest message is the new truth. She answers that group once, from its current state. | `C03-48` `C04-B17` |
| The player writes in a second group before her call for the first is completed | She receives both messages together and owes one call for each group. | `C03-56` `C03-48` |

**Not settled.** Nothing.

**Told elsewhere.** Which tool works where → §5 "One tool list, and where each tool works". What must be answered, the reminder and the count of silences → §6 "A run". A proposal in a group, which this rule covers too → §9.9.

**History.** Changed since v4: Backup B1, rows 4 to 6. Changed 2026-11-16: one answer to a group in a run, a second one is refused; her skill text on other tools while she answers a group. Changed 2026-11-18: one group call is one message; a new message of the player allows one more answer.

### 9.3 You write in the group yourself

Your message in a group reaches a member who sits with you at once.

| When | Your message |
|---|---|
| Something in the scene is not yet shown to you, or the Narrator is in the middle of a round | It is an interruption: the scene is cut where you are. |
| You have read everything and the Narrator has finished | It cuts nothing. |

| Sentence | 1 | 2 | 3 | 4: Mia says "I have to go." | 5 | `set_scene`: Mia leaves |
|---|---|---|---|---|---|---|
| Written (by the Narrator) | ● | ● | ● | ● | ● | waits for you to read |
| Shown to you | ● | ● | ● | | | |
| After your group message | ● | ● | ● | cut | cut | never made |

Heavy line after sentence 3: you have read to here.

1. **You** write in the weekend group.
   > Weekend group — You: "Who is coming on Saturday?"
2. **The scene** is cut after sentence 3 for the Narrator, Mia and Lin.
   Mia never said sentence 4 and has not left.
3. **Mia** receives your message at once and answers it in the group.
4. **Ren and Noa** receive it at once too.

**Another case: Ren wrote before you, and his message was not shown to you yet.**

| The weekend group on your screen | Before you send | After you send |
|---|---|---|
| 12:05 Ren: "Are you there yet?" | not shown | ● |
| 12:07 You: "Who is coming on Saturday?" | | ● |

1. 12:05 **Ren** writes in the weekend group.
   You have read three of five sentences, so his message is not shown to you (→ §9.7).
2. 12:07 **You** write in the group.
   The scene is cut after sentence 3, and nothing is left unshown.
3. **The group** shows Ren's message above yours, with its time 12:05.
4. **Mia** answers the group once, from its current state.

**The rules**

*Delivery*

| What holds | Id |
|---|---|
| The player's message in a group with a present member is delivered to her at once. It does not wait for her next tool result. | `C03-56` `C04-D3` |
| A step she is generating at that moment is cancelled. She then receives everything that waits for her, in the order of fictional time. (reading 54) | `C03-56` |
| The message carries the reading position that the player's screen had when it was sent. | `C03-57` |

*When it is an interruption*

| What holds | Id |
|---|---|
| The message is an interruption when something in the scene is not yet shown to the player, or when the Narrator has an open round. | `C03-57` `C04-E6` |
| A call still in flight counts as something to cut: the Narrator's own, or a `character_turn`. | `C03-57` |

*What the cut does*

| What holds | Id |
|---|---|
| At the interruption the unshown part is cut for the Narrator and for every present character, so that every context equals the player's. | `C03-57` `C03-40` |
| A line of hers that the player never saw is dropped and never sent to her again. An unread call, a leave for example, was never made. | `C03-40` |
| A group message that the player has answered is something the player has seen. It stays in what she receives at the interruption. | `C03-58` |

*When it cuts nothing*

| What holds | Id |
|---|---|
| When nothing is unshown and the Narrator's round has finished, the message cuts nothing. She has the full context, answers in the group, and may speak or attempt in the scene. | `C03-57` |
| She answers from the aligned context. The player may then go on in the scene, and she knows what the player knows. | `C03-57` |
| A DM, or a message into a group with nobody present, cuts nothing. | `C03-57` `C04-E6` |

*Auto-play*

| What holds | Id |
|---|---|
| In auto-play the message marks how far the player has read. Auto-play stops there at once and stays stopped until the player's next press. | `C03-57` |

**Edges**

| If | Then | Id |
|---|---|---|
| A consent window of the Narrator is open when the player sends the message | The window goes away, and the jump or move is not made. The scene falls back to the last text box. | `C03-57` |
| The interruption leaves no content to show | The same fall-back holds: the last text box. | `C03-57` |
| The narration of an attempt was not shown | The attempt did not happen. | `C03-40` |
| Her reflection is being written when the message comes | The scene is cut as usual. The message shows one tick until the reflection is written. | `C03-57` `C04-F1` |
| Her own answer in that group was held when the player wrote there | The held call is void. She answers the group once, from its current state (→ §9.7). | `C03-47` |
| Another member's message waited for her when the player wrote in the group | The player's message is the interruption, and she receives the waiting group messages with it. | `C03-56` `C03-63` |
| A message of another member in that group was not yet shown to the player when the player wrote there | The player's message is an interruption as before. The cut leaves nothing unshown, so the messages that were kept from the player's view appear above the player's message, with their earlier times (→ §9.7). | `D89-13.42` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** The cut, step by step → §8 "What the player has not read yet". What the Narrator does after the cut → §9.5. What the group shows → C04 §9 "A member of the group sits with you". Why a message of another member is not shown to you yet → §9.7.

**History.** Changed since v4: Backup B1, rows 7 and 8. The message that was not shown yet: D89 part 13, messages 42 and 43.

### 9.4 She says something aloud after your group message

When your group message has brought her up and she then speaks or whispers in the scene, that is an interruption from her side.

| When | What happens |
|---|---|
| She says her first line in that run | It is shown at once, in the place of the sentence on screen. You get one line no matter what, and a notification that she said something. |
| She says a further line in that run | It waits in line: you reach it by reading. |
| Her run ends | The Narrator gets all her lines, in order, and wakes. It may go on writing while things happen in the group in parallel. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant M as Mia
    participant N as Narrator
    P->>E: "Who is coming on Saturday?" in the weekend group
    Note over N: the scene is cut after sentence 3, the Narrator is stopped
    E->>M: your message, at once
    M->>P: "I'm coming." in the group
    M->>E: say "Why don't you just ask me?"
    E->>P: her line replaces sentence 3 and is read at once
    E->>P: a notification, because you are in the chat panel
    M->>E: a second line
    Note over P: the second line waits in line, you reach it by reading
    Note over M: she calls no further tool, and her run ends
    E->>N: both lines, in order, wake the Narrator
    Note over N: it starts to write, also while the group goes on
```

6: the notification says "Mia: Why don't you just ask me?"

**The rules**

*Her interruption*

| What holds | Id |
|---|---|
| When a character whom the player's group message brought up acts in the scene, that is an interruption from her side. | `C03-59` |
| "Her interruption" is a line that appears at once in the place of the sentence on screen. She says or whispers it in a run of her own: a run that the player's group message started. (reading 57) | `C03-59` |
| Her line takes the place of the sentence on screen and is shown at once, without a press. | `C03-59` |
| Only her first scene line of that run is shown at once. A further line of that run waits in line. The player gets one line no matter what, and a notification that she said something. | `D89-14.14` |
| The engine counts it as read at the moment it pushes the line to the frontend, whether the player looks or not. | `C03-59` |

*After the Narrator's call*

| What holds | Id |
|---|---|
| The run is her own until a call of the Narrator enters it. From then on she answers the Narrator, and her lines are ordinary content: text that waits in line until the player reaches it. | `C03-59` |
| Her answer to that call has not been shown to the player yet, so it is not valid yet. It waits in line behind the Narrator's sentences. | `C03-59` `C03-49` |

*Waking the Narrator*

| What holds | Id |
|---|---|
| The Narrator waits until she has finished generating. When her run has ended, all her scene calls of that run are given to it, in order, as far as its horizon holds them, and they wake it, also before the player presses anything. | `C03-60` `C03-42` `D89-14.13` `reading` |
| A second scene call of hers in that run is accepted. It interrupts nothing: the Narrator has not started yet, and it gets both lines together. | `D89-14.13` `D89-14.14` |
| The woken Narrator may go on writing sentences while things happen in the group in parallel. This is the reason why she is to call the group tool only once (→ §9.2). | `D89-14.14` |
| A line of another present character in the same situation, whose run ends after the Narrator has started, interrupts the Narrator as before: what it has written since and the player has not seen is given up, and it answers again with the new line as context. (reading 58) | `C03-60` `reading` |
| Her skill text tells her to finish what she wants to say in one tool call, long or short. She stays free to call again. | `C03-60` `D89-14.13` `D89-14.c` |

*The notification*

| What holds | Id |
|---|---|
| The player must be able to see her interruption wherever the player is. In the chat panel a short notification says who said what, and a click leads to the scene. | `C03-61` |
| The notification has two forms: it shows what is new in the scene, which is the default, or only that something is new. A notification never decides what counts as read. | `C03-61` |

**Edges**

| If | Then | Id |
|---|---|---|
| She calls scene tools several times in a row | Only the first line is shown at once. The others wait in line behind it, so no line is replaced before the player has read it. | `C03-59` `D89-14.14` |
| The player is in the chat panel when her line comes | Her line stands in the scene's text box when the player comes back. (reading 59) | `C03-59` |
| The player missed how the line appeared | The scene's history holds everything inside the player's horizon. | `C03-61` |
| Ordinary scene text waits unrevealed while the player is in the chat panel | The notification says only that there is something new, because that text is not on screen yet. What it shows is a setting; this is the default. | `C03-61` `D89-13.45` |
| Her interruption is a whisper | The notification shows what the scene shows to the player. (reading 61) | `C03-61` `C03-46` |
| She attempts something instead of speaking | The attempt wakes the Narrator like a line, when her run has ended. The player reveals the Narrator's new text with the usual key. | `C03-60` `D89-14.13` |
| The Narrator had written text that the player has not seen when a line of another present character comes | That output is paid for and given up. The new call reads the context again at the cached price; the cost is measured during implementation. | `C03-60` `reading` |
| An interruption, or the player's group message, comes while her answer to the Narrator's call still waits in line | It removes that answer together with the unread sentences (→ §9.3). | `C03-59` `C03-40` |

**Not settled.** When Lin receives the plain line of a whisper that Mia makes as her interruption (open 3). Whether a line of another present character, whose own run ends after the Narrator has started, still interrupts the Narrator: the decisions of 2026-11-16 speak of one character's run, and the earlier rule is kept for this case as a reading. Whether an attempt as her first scene call of that run is "shown at once" in any way is not said either.

**Told elsewhere.** Whispers → §7 "While she is with the player". What the Narrator is told when it wakes → §9.5. How she speaks inside a call of the Narrator → §7 "While she is with the player". Her spoken line when another member's message brought her up → §9.6.

**History.** Changed since v4: Backup B1, rows 9 to 11, and P3. Changed 2026-11-16: only her first line is shown at once and a further line waits in line; the Narrator gets her lines when her run has ended, so her second line no longer interrupts it.

### 9.5 The scene stands still until you press

After your group message has cut the scene, the Narrator is stopped and does not start again by itself.

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Stopped: your group message cuts the scene after sentence 3
    Stopped --> Running: you press the next-sentence button
    Stopped --> Running: a character speaks or attempts
    Stopped --> Stopped: an engine notice arrives and waits
```

1. **You** chat on in the group.
2. 18:10 **Noa** arrives at your place for a "she comes to you" meeting.
   The arrival notice waits.
3. 18:20 **You** press the next-sentence button.
4. **The Narrator** starts with a note on where you stopped, and with the arrival notice.
5. **The Engine** looks at the end of that round whether Noa is in your scene.
   If the Narrator brought her in, you have met. If not, the meeting is dropped then.

**The rules**

*Stopped and started*

| What holds | Id |
|---|---|
| After a cut by the player's group message the Narrator is stopped. The engine does not start it again by itself. (reading 62) | `C03-62` |
| The next-sentence button starts the stopped Narrator. There is no separate "continue" button. | `C03-62` |
| The press is needed in auto-play too. | `C03-62` |
| A character's own line or attempt wakes the Narrator, also before the press, when her run has ended (→ §9.4). The player then reveals the new text with the usual key. | `C03-62` `C03-60` `D89-14.13` |

*What it is told*

| What holds | Id |
|---|---|
| At its start after a cut the Narrator is told where the player stopped, that the rest did not happen, and that the player's last action is not fully answered. It then resolves that action again. | `C03-62` |
| A Narrator that her line woke receives the same note. | `C03-62` |
| In V1 the Narrator is not told that the player was on the phone. It sees nothing of the chat. | `C03-62` `C03-36` |

*Calls made void*

| What holds | Id |
|---|---|
| The Narrator gets true feedback on every tool call. A call that the interruption made void returns no valid result, and the Narrator calls again. | `C03-62` |
| The cancelled call is removed from the Narrator's context by the cut, so it calls her again at its next start. (reading 63) | `C03-62` |

*While it is stopped*

| What holds | Id |
|---|---|
| An engine notice to a stopped Narrator waits. It is handed over when the Narrator starts again, in the order of fictional time. | `C03-62` |
| "Stopped" is worked out from the record each time. It is never stored as a mark. | `C03-62` `C03-67` |
| A stopped Narrator has no open round, so another member's message can start her run meanwhile (→ §9.6). | `C03-63` |

**Edges**

| If | Then | Id |
|---|---|---|
| The deadline of a "she comes to you" meeting passes while the Narrator is stopped | It is not decided then. It is judged at the end of the Narrator's first round after the stop, by whether she is present in the player's scene. | `C03-62` |
| At that moment a `set_scene` that brings her in is written and not yet read | The drop of the meeting stays held until the player has read it: read means met. (reading 64) | `C03-62` |

**Not settled.** Whether a line that waits in line wakes the stopped Narrator (open 5).

**Told elsewhere.** The Narrator's side in full → C02. The meeting windows and their deadlines → C04 §11 "Agreeing to meet, in chat".

**History.** New since v4: Backup B1, row 12. Changed 2026-11-16: her line wakes the Narrator when her run has ended.

### 9.6 Ren writes in the group

A message of another member cuts nothing in the scene.

| When | What happens |
|---|---|
| The Narrator has an open round | The message waits, and the group shows her typing bubble. |
| The Narrator has no open round | The message reaches a member who sits with you. |
| There is unread text, but no open round | The message does not wait: her run starts, and her answer is held instead. |
| There is unread text, with an open round or without | You do not see the message in the group yet, and no typing bubble. It appears when you have read on (→ §9.7). |

```mermaid
sequenceDiagram
    autonumber
    participant R as Ren
    participant E as Engine
    participant N as Narrator
    participant P as You
    participant M as Mia
    N->>P: asks "Skip to the evening?" and waits for your answer
    Note over N,P: the round is open, and you have read everything
    R->>E: 12:05 "Where are you now?" in the weekend group
    E->>P: Ren's message appears in the group at once
    Note over E: no run of Mia starts, the message waits for her. The group shows her typing bubble
    P->>N: you accept
    Note over N: 19:00, the round is over
    E->>M: Ren's message, stamped 12:05, and the note that it is now 19:00
    M->>R: her answer, at 19:00
```

**Another case: her spoken line waits in line.**

| Sentence | 1 | 2 | 3: the Narrator's round ends | Her line: Mia says "Ren is asking where we are." | Group message: Ren writes "Hurry up." |
|---|---|---|---|---|---|
| Written | ● | ● | ● | waits in line | ● |
| Shown to you | ● | ● | ● | | |
| If you press "next sentence": shown to you | ● | ● | ● | ● | ● |
| If you type in the scene instead | ● | ● | ● | cut | ● |

Heavy line after sentence 3: you have read to here.

1. **Ren** writes in the weekend group.
   > Weekend group — Ren: "Where are you now?"
   You see it at once, because you have read everything.
2. **Mia** answers there.
   > Weekend group — Mia: "Almost there."
3. **Mia** then says her line aloud.
   It does not appear by itself.
4. **Ren** writes again in the group.
   > Weekend group — Ren: "Hurry up."
   You do not see it yet, because her line is not shown to you.
5. **You** press the next-sentence button and see her line.
   Ren's second message appears in the group.
6. **You** type in the scene instead of pressing.
   > You say: "Let's go."
   Her waiting line is cut, and Ren's second message appears in the group.
7. **The Narrator** starts and may call her.
   She can speak then, knowing your line.

**The rules**

*What the message does*

| What holds | Id |
|---|---|
| A message of another member cuts nothing in the scene. Only the player's own message is an interruption. | `C03-63` |
| It demands her action like every group message, and so it brings a present character up. (reading 65) | `C03-63` `C03-54` |
| It starts her run only when the Narrator has no open round: the round is completely over, or the Narrator was stopped by a cut. | `C03-63` `C04-D5` |

*The open round*

| What holds | Id |
|---|---|
| A round is open until it is completely over. A Narrator that waits for the player (a consent window, a call that takes effect when read) or for a character has an open round. | `C03-63` |
| While the round is open, the message waits in her queue. It comes with the Narrator's next call to her, or starts her run when the round has ended. | `C03-63` |
| If the Narrator has an input waiting when its round ends, the Narrator goes first, and the group message keeps waiting. (reading 66) | `C03-63` |

*What does not delay it*

| What holds | Id |
|---|---|
| Unread scene text alone does not make the message wait. Her run starts, and her group answer is held (→ §9.7). | `C03-63` `C03-47` |
| Unread scene text delays only what the player sees. With an open round or without, the message is not shown to the player in the group until the player has read on (→ §9.7). | `D89-13.42` |
| A group message does not wait for her leave. Only the player's DM does. | `C03-43` `C04-E4` `C04-D4` |

*It arrives during her run*

| What holds | Id |
|---|---|
| A message that arrives while she answers a call of the Narrator does not enter that run. It waits for the next call or for the round's end. | `C03-63` |
| A message that arrives while she is in a run and the Narrator has no open round follows her next tool result. If no tool result is left to follow, a new run starts. | `C03-63` |

*Her line aloud*

| What holds | Id |
|---|---|
| In a run that another member's message started, a line that she says aloud waits in line: it takes its place after the last written sentence, and the player reaches it by reading. It does not appear at once, and it cuts nothing. | `C03-59` `C03-49` |

**Edges**

| If | Then | Id |
|---|---|---|
| A change of place separates her from the player while the message waits | She is an ordinary chat member again. She gets the message after her leave reflection. | `C03-63` `C03-43` |
| A time jump is accepted while the message waits, and she stays with the player | When the Narrator's round is over, she receives the message and the new time, in the order of fictional time. | `C03-63` |
| The player answers in the group while the message waits | That is the interruption, and she receives the group messages with it (→ §9.3). | `C03-56` |
| The player types in the scene before reaching her waiting line | The cut removes the unread sentences and her waiting line. The Narrator starts and may call her, and she can then speak, knowing the player's line. | `C03-40` `C03-59` |
| The message arrives while the Narrator has an open round and the scene holds text the player has not been shown | It waits for her and is not shown to the player, and the group shows no typing bubble for it. It appears when the player has read on (→ §9.7). | `D89-13.42` `reading` |
| Another member writes while her spoken line waits in line | Her line is unshown text. That message is not shown to the player until the player has reached her line or has interrupted (→ §9.7). | `D89-13.42` `reading` |

**Not settled.** When the Narrator learns of a line of hers that waits in line (open 5).

**Told elsewhere.** How the group's round waits for her, and the typing bubble → C04 §9 "A member of the group sits with you". Her held answer, and when the message is shown to you → §9.7. A round of the Narrator that starts while she is answering → §9.8.

**History.** Changed since v4: Backup B1, rows 13 and 27, and P2. What the player sees of the message: D89 part 13, messages 42 and 43.

### 9.7 Her message waits until you have read on

Her message in a group goes out only when you have been shown every piece of scene text that her context holds; this is the hold, and a message of another member that arrives while you have unread text is likewise shown to you only when you have read on.

| When | What happens |
|---|---|
| Ren writes while you have unread text | Mia and Noa receive his message at once. You do not see it in the group yet, and no typing bubble for Mia. |
| Mia answers before you have read on | Her answer is held, and her run stands still at that call. |
| You read on to the last unshown sentence | Ren's message appears with its true time, and her answer goes out after it. |
| You interrupt first | Ren's message appears at once. Her answer is void, and nobody ever sees it. |
| She leaves, the scene ends, or the world is opened again first | Ren's message appears then: it always appears in the end. |

```mermaid
sequenceDiagram
    autonumber
    participant R as Ren
    participant O as Noa
    participant E as Engine
    participant M as Mia
    participant P as You
    Note over P: you have read 3 of 6 sentences
    R->>E: 12:05 "Are you there yet?" in the weekend group
    E->>M: her run starts with sentences 4 to 6, then Ren's message
    Note over P: the group shows you nothing of it, no message and no typing bubble
    O->>E: 12:06 "I'm still at home." in the group, from home
    M->>E: group tool, "Almost there."
    Note over E,M: held, her run stands at this call
    Note over R,O: the group's round waits for Mia, Ren and Noa are not called again meanwhile
    Note over P: the scene shows Mia on her phone
    P->>E: you read on, the first letter of sentence 6 is shown
    E->>P: the group shows Ren's message, stamped 12:05, then Noa's, stamped 12:06
    E-->>M: the result returns, her run goes on
    E->>R: "Almost there." goes out to you, Ren and Noa
```

1: Ren's message is delivered and recorded at 12:05, and only your view of it waits.

6: the group's unread mark and its notification fire here, not at 12:05.

| Sentence | 1 | 2 | 3 | 4 | 5 | 6: the Narrator's round ends | Group message: Ren writes "Are you there yet?" | Her answer: Mia writes "Almost there." |
|---|---|---|---|---|---|---|---|---|
| Shown to you when Ren writes | ● | ● | ● | | | | not shown | |
| Mia's context holds | ● | ● | ● | ● | ● | ● | ● | held |
| If you read on to 6: shown to you | ● | ● | ● | ● | ● | ● | appears | goes out |
| If you interrupt at 4 instead: shown to you | ● | ● | ● | ● | cut | cut | appears | |
| If you interrupt at 4 instead: Mia's context | ● | ● | ● | ● | cut | cut | sent to her again | void |

Heavy line after sentence 3: you have read to here.

**The rules**

*What holds her message*

| What holds | Id |
|---|---|
| A present character may send group messages. Her message goes out only when the player has been shown every piece of scene text that her context holds. | `C03-47` `C04-B15` |
| The hold counts only text that the player has not been shown. An unanswered call of the Narrator does not hold her message. | `C03-47` |
| Tool calls that the player cannot see, a search for example, do not hold it. | `C03-47` |
| Her own lines that the player has not been shown count as unshown text. (reading 69) | `C03-47` |

*Where the hold occurs*

| What holds | Id |
|---|---|
| The hold can occur in two places: inside a call of the Narrator, and in a run that another member's message started while the player has unread text. (reading 70) | `C03-47` |
| With nothing unshown in her context nothing is held: her message goes out at once. | `C03-47` |

*Held, out or void*

| What holds | Id |
|---|---|
| While the message is held, the tool's result does not return, and her run stands at that call. | `C03-47` `C03-49` |
| When the player has read on, the message goes out to the player and the other members, and her run goes on. | `C03-47` |
| The message counts from the moment it goes out, for its time stamp and for a rewind. | `C04-B15` |
| An interruption before that makes the held call void: nobody ever sees the message. The message of the other member that caused it is sent to her again. | `C03-47` `C03-40` |
| A group message of hers that went out stays in her context. When a cut removes the Narrator's call inside which she wrote it, she still knows that she sent it and does not send it again. | `C03-64` |

*What the player sees of the other member's message*

| What holds | Id |
|---|---|
| In a group with a member who sits with the player, a message of another member is not shown to the player while the scene holds text the player has not been shown. | `D89-13.42` |
| It appears, with its true virtual time, when the player has read on. Her held answer follows it. | `D89-13.42` |
| Everything that follows the message in that group is kept from the player's view with it, an answer of a member who is elsewhere for example. All of it appears in the order of its times. | `D89-13.42` |
| Only the player's view is delayed. The message is delivered and recorded at its true time, and she and the other members receive it as before. The engine's hold on her answer does not change. | `D89-13.42` `D89-13.43` |
| The group's unread mark and its notification fire when the message appears, not when it arrives. | `D89-13.42` `reading` |

*It always appears*

| What holds | Id |
|---|---|
| A message that is kept from the player's view always appears in the end. | `D89-13.43` |
| "Not yet shown to the player" is never stored as a mark. It is worked out from the record each time, like "she still owes an answer". | `D89-13.43` `reading` |
| The message appears at the first of these moments: the player is shown the last unshown sentence; the player interrupts, and the cut leaves nothing unshown; she leaves, or the scene ends; a world opens after a quit, a rewind or a restart; a forced compaction is over. | `D89-13.43` `reading` |

*What the scene and the group show meanwhile*

| What holds | Id |
|---|---|
| While her group tool call runs or is held, the scene shows a picture of her using her phone. Her status is read from her tool calls. | `C03-65` |
| While the message is kept from the player's view, the group shows no typing bubble for her answer. The picture of her on her phone in the scene stays. | `D89-13.42` `reading` |
| The typing bubble stays for a member who is not with the player and has been called. | `D89-13.43` `reading` |
| No character ever sees a typing bubble, and none is called because of one. It is a sign for the player. | `D89-13.43` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| The interruption is the player's own message in that group | She answers the group once, from its current state. | `C03-47` `C04-B17` |
| The player sits in the scene with unread text and does nothing | After **5** minutes the idle pause stops the clock and the game and shows the pause menu. The message stays held through the pause. (reading 71) | `C03-47` |
| The player quits while the message is held | The held call is dropped. At the next open the answer is owed again, and she writes it anew (→ §9.10). | `C03-47` `C03-39` |
| The message of the other member arrived when nothing in the scene was unshown, and scene text is written after it | The message was shown at once and stays shown. Only her answer can be held then. | `D89-13.42` `reading` |
| The player quits, rewinds or restarts while a message is kept from the player's view | When the world opens, the message is shown if the record still holds it (→ §9.10). | `D89-13.43` `reading` |

**Not settled.** Whether she can say a line aloud while her group answer is still held (open 6).

**Told elsewhere.** The other calls that wait for the reader → §8 "What the player has not read yet". The typing bubble for a member who has been called, how the group's round waits for her, and what a group stop does to her held answer → C04 §9 "A member of the group sits with you". Her group event call under the hold → §9.9. Your own message that crosses a message you have not been shown → §9.3. A quit or a rewind in the middle of it → §9.10.

**History.** Changed since v4: Backup B1, rows 14 to 17. The home of this rule moved here from C04. What the player sees of the other member's message: D89 part 13, messages 42 and 43.

### 9.8 The story goes on before she has answered Ren

A run of hers that another member's message started never goes on beside a running Narrator.

```mermaid
sequenceDiagram
    autonumber
    participant R as Ren
    participant E as Engine
    participant M as Mia
    participant P as You
    participant N as Narrator
    Note over P,N: the Narrator has finished, you have read everything
    R->>E: 14:00 "Did you bring an umbrella?" in the weekend group
    E->>M: Ren's message, her run starts
    Note over M: she is still writing
    P->>N: you type "Let's go." in the scene, a round starts
    E--xM: her run ends at once, the half-written step is cancelled
    Note over E: Ren's message waits again, as if her run had never begun
    N->>M: calls her in that round, Ren's message comes with the call, in full
    M->>R: she answers Ren in the group first
    M->>N: then she speaks
```

**The rules**

*Her run ends*

| What holds | Id |
|---|---|
| When a run of the Narrator starts, a run of a present character that another member's message started ends. | `C03-66` `C03-42` |
| A group message of hers that already went out stays. A step that she is writing is cancelled. | `C03-66` `C03-64` |
| A step that the engine stopped counts for no limit. | `C03-41` |

*The answer she owes*

| What holds | Id |
|---|---|
| The answer she still owes waits again. It comes with the Narrator's call to her, or starts her run when the Narrator's round has ended. | `C03-66` |
| A stopped run leaves nothing behind: the message goes back to waiting as if her run had never begun, and she gets it again in full. | `C03-66` |
| Nothing is stored as a mark. "She still owes an answer" is worked out from the record each time: the message is there, and no answer of hers follows it. | `C03-67` |

**Edges**

| If | Then | Id |
|---|---|---|
| Her answer to Ren had already gone out when her run was ended | The answer stays out. The record shows an answer behind the message, so she owes nothing more for it. | `C03-66` `C03-67` |

**Not settled.** Nothing.

**Told elsewhere.** What ends a run in general, and the limits of a run → §6 "A run". The record of what was delivered to her → §4 "One context, and every item has a label".

**History.** New since v4: Backup B1, row 18.

### 9.9 Ren proposes a meeting in the group

A meeting that is discussed in a group, a group event, is handled with the group event tool, also by a member who sits with you.

| When | What happens |
|---|---|
| A proposal is made in the group | It calls on her like a group message: she must answer it with the tool before she speaks. |
| You accept a proposal | That counts like your own message in the group. |
| A meeting is to be cancelled | The members can cancel it among themselves. |
| Another member proposes while you have unread text | You see the proposal when you have read on. If it has expired by then, a character can propose it again. |

```mermaid
sequenceDiagram
    autonumber
    participant R as Ren
    participant G as Weekend group
    participant O as Noa
    participant M as Mia
    participant P as You
    R->>G: proposes "Meet at the pier, Saturday at three?"
    O->>G: at home, group event tool, "no reply"
    M->>G: at your table, group event tool, join
    Note over M,G: held until you have been shown everything her context holds
    P->>G: you read on, her join goes out
    G-->>M: result, she can go on talking about it in the group
```

**Another case: you accept while her join is held.**

```mermaid
sequenceDiagram
    autonumber
    participant R as Ren
    participant G as Weekend group
    participant M as Mia
    participant P as You
    participant N as Narrator
    R->>G: proposes "Meet at the pier, Saturday at three?"
    Note over G,P: you have read everything, so the proposal is shown to you
    Note over P,N: then the Narrator writes a round of 6 sentences, and you have read 3
    M->>G: from the table, group event tool, join
    Note over G,M: held, sentences 4 to 6 are not shown to you
    P->>G: you accept, without reading on
    Note over N: the scene is cut after sentence 3, the Narrator is stopped
    Note over G,M: her held join is void
    G->>M: the proposal again, with your accepting, at once
    M->>G: group event tool, join, at once
    Note over G: the history shows her join
```

**The rules**

*The tool for the place*

| What holds | Id |
|---|---|
| Every event tool is named for the place it belongs to. An event that is discussed in a group is handled with the group event tool. | `C04-H1` `C04-H8` |
| What is arranged in the scene is discussed in the scene. Her skill file says what, where and how. | `C03-34` |

*Her call from the table*

| What holds | Id |
|---|---|
| A present member may propose, join or withdraw with the group event tool. | `C04-D9` `C03-34` |
| Every member must answer a group event with the tool, also when she declines. The silent value is allowed. | `C04-D9` |
| Her group event call follows the hold: it goes out when the player has been shown every piece of scene text in her context (→ §9.7). | `C03-47` `C04-A19` |
| The tool's result reminds her that she can go on discussing the event in the group. | `C04-D9` |

*A proposal calls on her*

| What holds | Id |
|---|---|
| A proposal in a group calls on a present member like a group message (→ §9.1). Another member's proposal waits while the Narrator has an open round, like any message of another member (→ §9.6). | `C04-D9` `C03-54` `C03-63` |
| "Group tool first" covers a proposal: her scene tools are refused until she has answered it with the group event tool (→ §9.2). (reading 73) | `C03-55` |
| A proposal of another member is a group message: the player is not shown it while the scene holds unshown text. A proposal that expired meanwhile can be made again by a character who sees the expiry in the tool's result. | `D89-13.45` |

*When you accept*

| What holds | Id |
|---|---|
| The player's accepting a proposal in a group counts like the player's message there. With a present member it is an interruption under the same conditions (→ §9.3): it is delivered to her at once, and she answers at once. | `C03-56` `C03-57` |
| The player may accept before she has answered. For her the proposal expires **2** fictional hours after it was made if she has not answered; the number is the same as for the player. | `C04-D10` |

*Cancelling an event*

| What holds | Id |
|---|---|
| Members can cancel an event in the group. Every character who takes part has to call the cancel tool and agree. | `C04-H9` |
| The player's consent to a cancel is not needed: the event then goes from the player's frontend, with a notification. Members can register a new event again. | `C04-H9` |

**Edges**

| If | Then | Id |
|---|---|---|
| The player accepts before she has answered | Inside the **2** fictional hours her answer is still taken, and the group's history shows it. | `C04-D10` |
| Her answer is held when the player accepts | The accepting is an interruption, so the held call is void, and she answers again at once (→ §9.3, §9.7). | `C03-47` `C03-57` |
| The outcome of the meeting is announced while she is still with the player | The notice, if it still holds, reaches her with her next run. | `C03-45` |
| A notice that still holds has not reached her when she leaves | It enters her context before her leave reflection, so that the reflection has it. | `C03-45` |
| The player tells her in the scene to accept a proposal, or to answer in the group | The Narrator calls her, and she makes the group call in that run. The hold applies (→ §9.7). | `C03-47` `C04-D9` |

**Not settled.** How a cancel reaches a member who sits with you (open 7).

**Told elsewhere.** The meeting tool, its consent windows and the cancel tool → C04 §11 "Agreeing to meet, in chat". The extra round for a meeting, and the round cap → C04 §8 "Stopping a group". A proposal that a time jump went past → C04 §11 "Agreeing to meet, in chat".

**History.** Changed since v4: Backup B1, rows 19 and 28 to 32.

### 9.10 A compaction, a quit or a rewind in the middle of it

Nothing about an owed group answer, or about a group message that you have not been shown yet, is stored; the engine reads both from the record every time.

| When | What happens |
|---|---|
| After a compaction, a quit or a rewind | The engine looks again: a group message with no answer of hers behind it is handed to her anew. |
| Her message is held when you quit | It does not live through the quit. |
| A message of Ren was not shown to you yet when you quit | It is shown when the world opens again. |

```mermaid
sequenceDiagram
    autonumber
    participant R as Ren
    participant G as Weekend group
    participant M as Mia
    participant E as Engine
    participant P as You
    R->>G: 12:05 "Are you there yet?"
    M->>G: 12:07 "Almost there."
    P->>E: later, you rewind to 12:06
    Note over G: the record now holds Ren's message. Mia's answer is gone
    Note over E: the Engine reads the record. A message to Mia, no answer behind it. The answer is owed
    E->>M: hands Ren's message to her again, when the world opens or with the Narrator's next call
    M->>G: she writes a new answer
```

**Another case: you quit while Ren's message is not shown to you yet.**

```mermaid
sequenceDiagram
    autonumber
    participant R as Ren
    participant G as Weekend group
    participant M as Mia
    participant E as Engine
    participant P as You
    Note over P: you have read 3 of 6 sentences
    R->>G: 12:05 "Are you there yet?"
    Note over P: his message is not shown to you yet
    M->>G: group tool, "Almost there."
    Note over G,M: held
    P->>E: you quit
    Note over G,M: the held call is dropped, her answer never went out
    P->>E: later, you open the world again
    Note over E: the Engine reads the record. A message that you were not shown, and no answer of Mia behind it
    E->>P: the group shows Ren's message, stamped 12:05
    E->>M: hands Ren's message to her again
    M->>G: she writes her answer anew
```

**The rules**

*Read from the record*

| What holds | Id |
|---|---|
| Whether she owes a group answer is worked out from the record each time: the message is there, and no answer of hers follows it. | `C03-67` |
| When a world opens, after a restart or a rewind, the engine checks whether a present member still owes an answer. It checks again when a forced compaction has finished. | `C03-67` |

*During a compaction*

| What holds | Id |
|---|---|
| During a forced compaction nothing starts. | `C03-67` |
| A compaction that starts while a message waits for her does not contain that message, because it was not delivered to her. She gets it afterwards as usual. | `C03-67` |
| A run of hers that such a message started is stopped at the moment her context is switched, so that no run of hers lies across the switch. | `C03-67` `C03-66` |
| Stopping her run never stops her reflection. | `C03-67` |

*After a rewind*

| What holds | Id |
|---|---|
| A rewind to a point between the message and her answer finds the answer owed. The engine hands the message to her when the world opens, or with the Narrator's call. | `C03-67` |

*At a quit*

| What holds | Id |
|---|---|
| A held call is dropped at an exit. At the next open the answer is owed again, and she writes it anew. | `C03-47` `C03-39` |
| A closed tab counts as an exit: the server sees the closed connection, and after about **30** seconds it stops generating and pauses the world. | `C03-39` |

*What the player was not shown*

| What holds | Id |
|---|---|
| Whether a group message is still kept from the player's view is worked out from the record in the same way. Nothing about it is stored (→ §9.7). | `D89-13.43` `reading` |
| When a world opens, after a quit, a rewind or a restart, the engine shows the player every group message that the record holds and that was kept from the player's view. It does the same when a forced compaction has finished. | `D89-13.43` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| Her reflection's summary mentions the message, and the engine hands it to her again | She gets it twice. This leftover is accepted. | `C03-67` |
| A forced compaction is due while her answer is held | The compaction starts only when the player has finished reading, so the answer has gone out by then. (reading 87) | `C03-47` |

**Not settled.** Nothing.

**Told elsewhere.** Reflection and the lines → §12 "Reflection". A quit → §13 "A quit". What chat shows meanwhile → C04 §14 "Compaction, rewind and quit, as chat shows them". What is kept from your view in a group, and when it appears → §9.7.

**History.** Changed since v4: Backup B1, rows 20 and 21. The message that was not shown yet: D89 part 13, messages 42 and 43.

### Left for later versions

| What | Where it stands |
|---|---|
| The picture of her using her phone | In V1 if it costs little, otherwise V1.5. Her status behind it is in V1. |
| The switch between the two forms of the notification | In V1 if it is little work; otherwise only the default form. |
| Telling the Narrator that the player was on the phone | Not in V1; it may come later. |
| The speaking mark | Not built in V1; a candidate for V1.5. |
| Private messaging as a phone on screen | Later, if at all. New scene content would then be shown in the same way. |
| A call whose effect waits while her run goes on | Not part of V1; to be decided after real play. |
| How far the Narrator steers a character, and whether she may interrupt on her own | A research topic of V1. |
| A log of how long the player waits at each held call | A proposal for implementation; no answer on record. |

## C03 §10 — Her leave

She leaves when the Narrator writes her out of the scene and you have read up to it; then she reflects on the visit, and only then does everything that waited reach her.

A reflection is her way of keeping the visit: she reads it once more and writes down what she keeps (→ §12).

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 10.1 | How she leaves | The leave; `set_scene`; no leave tool |
| 10.2 | She reflects before anything else reaches her | The leave reflection; what waits for it |
| 10.3 | Everything that waited reaches her together | The hand-over after the leave reflection |
| 10.4 | Her reflection fails | A reflection that must finish; the unavailable character |
| 10.5 | The Narrator wants her back before she has finished | A bring-back during the leave reflection |

### 10.1 How she leaves

She has no tool for leaving: she says with attempt that she wants to go, the Narrator writes her leaving with a `set_scene`, and the leave counts when you have read up to it.

| When | Her leave |
|---|---|
| You read up to the `set_scene`, or approve the move that carries it | It takes effect, and her reflection starts. |
| You interrupt before that | It was never made. She stays, and no reflection is paid for. |
| You decline the change | She stays. The Narrator goes on, with your reason if you gave one. |
| The Narrator skips time | The Narrator decides who leaves, with the `set_scene`. Everyone who leaves reflects. |

```mermaid
sequenceDiagram
    autonumber
    participant M as Mia
    participant N as Narrator
    participant E as Engine
    participant P as You
    M->>N: attempt "gets up and reaches for her coat"
    N->>E: writes her leaving, then set_scene without her name
    Note over N: its run stands at that call
    Note over M: she is still with you
    P->>E: 18:40 you read up to the set_scene
    E-->>N: the set_scene takes effect
    Note over M: she has left
    E->>M: reflect on the visit
```

1: the Narrator may also decide by itself that she goes.

2: every set_scene names everyone who is in the scene after it.

**The rules**

*No leave tool*

| What holds | Id |
|---|---|
| She has no leave tool. She says with attempt that she wants to go, and the Narrator is told. The permission is the Narrator's `set_scene`. | `C03-07` `C03-34` |
| The Narrator may also decide by itself that she goes, or steer her through the seed (→ C02). | `C03-07` |

*The `set_scene`*

| What holds | Id |
|---|---|
| The Narrator writes her leaving and calls `set_scene`. Every `set_scene` names every character who is in the scene after it, and her name is not among them. | `C03-07` |
| The Narrator's run stands at that call. She is still present. No run of hers is going at that moment, because the Narrator's call returns only when her run has ended; the guard for a scene call that meets the unread `set_scene` all the same → §8.6. | `C03-07` `C03-49` `D89-15.1` |
| The leave takes effect when the player has read up to the call, or has approved the move that carries it. | `C03-07` |

*When it does not happen*

| What holds | Id |
|---|---|
| If the player interrupts before that, the call is void, no reflection is paid for, and the Narrator decides what follows. | `C03-07` `C03-40` |
| If the player declines the change, the Narrator goes on and sends new messages to the characters, with the player's reason if one was given. | `C03-07` |
| In manual mode the player can use `/system` to tell the Narrator that a tool call was wrong. | `C03-07` |

*Time skips and changes of place*

| What holds | Id |
|---|---|
| After a time skip the Narrator decides who leaves, with `set_scene`, and those leaves reflect. | `C03-07` |
| A change of place that separates her from the player is a leave: she is an ordinary chat member again. | `C03-07` `C03-63` |

**Edges**

| If | Then | Id |
|---|---|---|
| A line of hers waits when the player declines the change | No line of hers can wait there since 2026-11-16 (→ §8.6). The rule as it stood, that the line goes through behind the declined change, is in the backup, B2. | `C03-49` `SP59-A15` `D89-15.1` |
| The player writes in a group of hers while the `set_scene` is unread | That is an interruption: the leave was never made (→ §9.3). | `C03-57` `C03-40` |
| The player quits | A quit is not a leave. She is still present at the next entry, and nothing is handed over (→ §13). | `C03-39` `reading` |

**Told elsewhere.** The Narrator's side of a leave, and the seed → C02. The other things that trigger a reflection → §12 "Reflection". The leave notice of a functional character → §17 "Functional characters".

**History.** Unchanged since v4. Changed 2026-11-18: two pointers follow the retiring of §8.6.

### 10.2 She reflects before anything else reaches her

Every leave starts a reflection, the leave reflection, and until it is written she cannot be called and what is addressed to her waits.

| When | What happens |
|---|---|
| A notice fell due while she sat with you, still holds, and never reached her | It enters her context before the reflection, so that the reflection has it. |
| A DM, a group message or a reminder comes while she reflects | It waits until the reflection is written. |
| A meeting of hers begins while she reflects | The Engine puts her at the meeting place on time. Moving her never waits. |
| A run of hers is still going when the leave takes effect | It finishes on her old context. No further run starts until the reflection is written. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant M as Mia
    P->>E: 17:58 you read her leaving
    E->>M: what she has not received yet, with a notice that still holds
    E->>M: reflect on the visit
    Note over M: she cannot be called until it is written
    Note over E: 18:00 her meeting at the harbour begins. She is registered there on time
    Note over E: the 18:00 reminder for that meeting waits
    P->>E: 18:01 DM "Did you get there?"
    Note over E: your DM waits too, with one tick
    M-->>E: 18:02 the reflection is written
    E->>M: the reminder and your DM, each with its own time
```

2: this makes the visit complete for her reflection.

**Another case: a run of hers is still going when she leaves.**

```mermaid
sequenceDiagram
    autonumber
    participant N as Narrator
    participant M as Mia
    participant P as You
    participant E as Engine
    N->>M: calls her, her run is going
    N->>E: writes her leaving, then set_scene without her name
    P->>E: you read up to the set_scene, her leave takes effect
    Note over M: her run finishes on her old context
    Note over E: no further run of hers starts until the reflection is written
    E->>M: after the reflection, what waited
```

**The rules**

*Every leave reflects*

| What holds | Id |
|---|---|
| Every leave starts a reflection of that character. It must finish. | `C03-07` `C03-52` |
| At every leave she writes her reflection, the engine always tells her where she is, and what is owed to her is always sent. | `SP59-A15` |
| The reflection first delivers what is inside her horizon and not yet received. A notice that still holds and has not reached her enters her context before the reflection. | `C03-08` `C03-45` `D89-13.32` |
| She cannot leave without knowing: she reflects with everything she has so far, the reminders and the results of group calls included. | `D89-13.31` |

*From the moment the leave takes effect*

| What holds | Id |
|---|---|
| Her leave reflection starts, she becomes eligible for presence refresh, and the "new contact" hint may appear (→ §15, §16). | `C03-07` |
| The lines of a present character stay in force for her until the leave reflection is written (→ §12). | `C03-37` |

*While it is unwritten*

| What holds | Id |
|---|---|
| She cannot be called. Nothing is shown to the player, and what is addressed to her waits. | `C03-52` `C03-12` |
| A DM or a group message to her waits, behind the messages that waited while she was present, so that their order stays. | `C03-12` `reading` |
| A notice or a reminder from the Scheduler waits until the reflection is written. | `C03-12` |
| Work that only changes her position never waits: registering her at a meeting place, and the presence refresh, fire on time. | `C03-12` |

*A run in flight*

| What holds | Id |
|---|---|
| A run that is still going when her leave takes effect finishes on her old context. No further run starts until the reflection is written. | `SP59-C19` |

**Edges**

| If | Then | Id |
|---|---|---|
| She calls a scene tool in a run that outlives her leave | The call is refused with the real reason: she is not with them (→ §5, §8.6). | `C03-34` `C03-49` |
| The scene's background compaction is between Started and Ready when she leaves | Her leave reflection queues behind her compaction reflection (→ §12). | `C03-13` |
| The player writes in a group of hers while her reflection is being written | The message shows one tick until the reflection is written (→ §9.3). | `C03-57` `C04-F1` |
| The reflection fails, or the program stops before it is written | She stays unreachable until it is written (→ §10.4). | `C03-52` |

**Told elsewhere.** What a reflection reads and writes, and what she has afterwards → §12 "Reflection". Notices for a character who sits with you → §7.7. Where she is after her leave, and the presence refresh → §15 "Where she usually is".

**History.** Changed since v4: a notice from her time at the table enters before the reflection; what a run in flight does is settled.

### 10.3 Everything that waited reaches her together

When the reflection is written, the engine hands her everything that waited, all at once and each item with its own time, and she decides whom to answer first.

| What waited for Mia | When it reaches her |
|---|---|
| Your DMs from her time at the table | after the reflection, together |
| A notice from her time at the table that still holds | before the reflection |
| A group message that could not reach her at the table | after the reflection |
| A DM or a reminder that came during the reflection | after the reflection, behind the older ones |
| A check-in that fell due at the table | never, it was skipped |
| The meeting you agreed on at the table | no notice, it is in her list of open tasks |
| Her place at a meeting that begins meanwhile | on time, it never waits |

1. 18:05 **You** DM Mia, who sits with you.
   At 18:20 you DM her again.
2. 18:30 **The reminder** for her dinner with Ren falls due.
   No run starts.
3. 18:40 **Mia** leaves.
   The 18:30 reminder enters her context before her reflection.
4. 18:41 **A calendar notice** for her falls due.
   It waits.
5. 18:43 **Mia** has written her reflection.
6. **The Engine** hands her both DMs and the 18:41 notice together, each with its own time.
7. **Mia** answers the DMs first, because she wants to, and lets the notice pass.

**The rules**

*The order*

| What holds | Id |
|---|---|
| The order is: leave, reflection, reflection written. Then the queued messages and reminders are sent, each with the fictional time at which it happened. | `C03-43` `SP59-A15` |
| Everything that waited comes together. She calls every tool she needs to call, and decides whom to answer first. | `C03-43` `C04-A9` `C04-E1` |
| The engine clears the queue once. It warns and reminds by situation. | `SP59-A15` |
| Each item keeps its own label and its own time. | `C03-43` `C03-31` |

*What she owes*

| What holds | Id |
|---|---|
| A DM that waited requires an answer like any DM: a message, or "no reply" (→ §6). | `C03-43` `C03-48` |
| A notice requires nothing. | `C03-48` |

*What does not wait for the leave*

| What holds | Id |
|---|---|
| Group messages do not wait for her leave: they reach her while she is present (→ §9). Only one that could not reach her before she left comes after the reflection. | `C03-43` `C03-63` |
| A check-in that fell due while she was present was skipped. None is handed over. | `C03-45` |
| A meeting that was registered in her own scene brings no notice. It stands in the list of open tasks of her new context (→ §12). | `C03-45` `C04-H6` |

*While she is already running*

| What holds | Id |
|---|---|
| A message that arrives while she is already running enters after her tool call, or after she has finished (→ §6). | `C03-42` `SP59-A15` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| A functional character leaves | She also gets her leave notice, and a reminder for a mail item that was cancelled while she was present (→ §17). | `C03-26` |
| The reflection stays unwritten for a long time | What waits for her grows with every hour of the story (→ §10.4). | `C03-52` |
| The player rewinds to a time at which she sat at the table | DMs that waited then wait again (→ §7.6). | `C03-43` |

**Told elsewhere.** What a waiting DM shows meanwhile → C04 §5 "A DM, from sending to answer". Her answer in a group after her leave, and the round cap → C04 §8 "Stopping a group". The list of open tasks → §12 "Reflection".

**History.** Changed since v4: "one after another, oldest first" is replaced by "together, and she chooses"; held check-ins and the task notice are gone.

### 10.4 Her reflection fails

A leave reflection must finish: while it is unwritten she cannot be reached, and you learn of a failure only when something calls her.

| When | What you see |
|---|---|
| The reflection is running | Nothing. What is addressed to her waits. |
| It has failed, and nothing calls her | Still nothing. |
| It has failed, and she is called: by the scene, by the Scheduler, or by your DM | A notice with two choices: retry, or rewind. |
| The program stopped before it was written | Nothing. The Engine tries again by itself at the next open. |

```mermaid
stateDiagram-v2
    [*] --> Present
    Present --> Reflecting: you read her leaving
    Reflecting --> Elsewhere: the reflection is written, what waited reaches her
    Reflecting --> Failed: the reflection fails
    Failed --> Reflecting: you press retry, or the Engine tries again at the next open
    Failed --> Present: you rewind to a time before she left
```

1. 18:00 **Mia** leaves.
2. 18:01 **The program** stops in an unplanned exit.
   Her reflection is unfinished.
3. **The Engine** runs the reflection again at the next open.
   It fails.
4. 18:30 **You** DM Mia.
   The DM waits with one tick.
5. **The Engine** shows the notice, because your DM is a call to her.
   You choose: retry, or rewind to a time before 18:00.

**The rules**

*Must finish*

| What holds | Id |
|---|---|
| A leave reflection must finish. Until it is written she cannot be called: a bring-back, messages, and the Scheduler's notices and reminders to her wait. | `C03-52` `C03-12` |
| In V1 two reflections must finish: the leave reflection, and a reflection at the forced line (→ §12). A quit starts none. | `C03-52` `reading` |

*What the player sees*

| What holds | Id |
|---|---|
| While the reflection runs, nothing is shown. | `C03-52` |
| When it has failed, the frontend shows a notice with retry or rewind, and only when she is actually called and is not ready. | `C03-52` |
| A call by the scene, a call by the Scheduler and the player's DM count as calls. | `C03-52` `SP59-A13` `SP59-A17` |
| On the system side the reflection can be run again. | `C03-52` |

*The rewind it offers*

| What holds | Id |
|---|---|
| The rewind points to a time before the reflection was triggered. It is an ordinary rewind target: a story time plus a position in the record. | `C03-52` `reading` |

*Waiting items pile up*

| What holds | Id |
|---|---|
| What waits for her grows with every hour of the story, so the engine suggests that the player act early. | `C03-52` |

**Edges**

| If | Then | Id |
|---|---|---|
| An unplanned exit cuts the leave reflection short | The engine retries it by itself at the next open. | `C03-52` `reading` |
| The Narrator's `set_scene` wants her back while the reflection keeps failing | That is a call by the scene: the notice appears (→ §10.5). | `C03-52` `C03-12` |

**Told elsewhere.** A background reflection that fails, and the reflection at the forced line → §12 "Reflection". Rewind targets → C09. What a waiting DM shows at a failure → C04 §14 "Compaction, rewind and quit, as chat shows them".

**History.** Changed since v4: no quit reflection exists in V1; the player's DM counts as a call.

### 10.5 The Narrator wants her back before she has finished

A `set_scene` that brings her back waits for her leave reflection, and she comes in with her new context.

| When | What happens |
|---|---|
| She is still at the place | The Narrator may bring her back. The `set_scene` waits until her reflection is written. |
| She has gone elsewhere | The Narrator cannot bring her back (→ §7.1). |
| Your DMs wait for her when she comes back in | She comes in first. The DMs wait for her next leave. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant N as Narrator
    participant E as Engine
    participant M as Mia
    P->>E: 17:58 you read her leaving
    E->>M: reflect on the visit
    P->>N: 18:00 you call after her "Mia, wait!"
    N->>E: 18:01 set_scene that names her again
    Note over N: it waits. The Narrator is not told that it is queued
    P->>E: 18:01 a DM to Mia
    M-->>E: 18:02 the reflection is written
    E-->>N: the set_scene returns
    Note over M: she comes in with her new context. Your DM waits for her next leave
```

**The rules**

*The bring-back*

| What holds | Id |
|---|---|
| A `set_scene` that brings her back waits for the leave reflection only. The Narrator gets no "queued" notice. | `C03-12` |
| She re-enters with her new reflection, even if nothing changed. | `C03-12` |
| A character who has left cannot simply be brought back by the Narrator. She has to be at the place (→ §7.1). | `SP59-A15` |

*What waited for her*

| What holds | Id |
|---|---|
| If a `set_scene` is already waiting to bring her back when the reflection is written, she re-enters first, and the messages that waited go on waiting for her next leave. | `C03-43` `reading` |
| Notices that waited during the reflection reach her with her next run, like every notice for a present character (→ §7.7). | `C03-45` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| The reflection fails while the `set_scene` waits | The frontend shows the notice with retry or rewind (→ §10.4). | `C03-52` |
| The player has not read up to the `set_scene` that brings her back | She is not present yet: read means met (→ §8.3). | `C03-49` |

**Told elsewhere.** Who can be brought in at all → §7.1. How often she may reflect in one round → §12 "Reflection".

**History.** Unchanged since v4, except "she has to be there".

## Part III — How she remembers

## C03 §11 — Memory

A character's memory is a file that she rewrites herself each time she reflects, which means each time she reads back what she has lived through; she can add to it and never delete from it.

Old versions stay, so that a rewind finds the memory she had at that time.

**More people.** The Game Master is the helper agent outside the story. An MCP agent or a local agent is an outside program that you let work on the world.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 11.1 | She was wrong about something, or wants to forget it | Memory is add-only; old memory files |
| 11.2 | You edit her, or you lock her personality | No freezing; goals; the personality lock |
| 11.3 | She promises you something | No diary in V1 |

### 11.1 She was wrong about something, or wants to forget it

She can only add to her memory: a correction is a new copy, and the old one stays.

| When | What happens |
|---|---|
| She finds that a memory of hers was wrong | Her reflection adds the corrected memory as a new copy. |
| Something is unimportant | The memory system may mark it "not used", so that it can be forgotten. It is not deleted. |
| She wants to note something down in the middle of a chat | She cannot: she has no tool for memory notes. Her next reflection reads the full text anyway. |

```mermaid
stateDiagram-v2
    [*] --> Current: a reflection writes her memory file
    Current --> Kept: her next reflection writes a newer version
    Kept --> Kept: a rewind to that time finds it again
    Kept --> Deleted: the Game Master or an outside agent deletes it after a warning
```

1. **Mia** leaves the café and reflects.
   Her memory file says that Ren works at the harbour.
2. **Mia** learns a week later that Ren has left that job, and reflects again.
   The corrected memory is written as a newer version. The older file is marked "no longer in use" and stays.
3. **You** rewind to the evening at the café.
   Mia has the memory of that evening again.
4. **The Game Master** deletes the older file because you ask for it.
   A warning says first that a rewind to before that point will lack this file.

**The rules**

*Only adding*

| What holds | Id |
|---|---|
| A character cannot delete a memory. She can only add. | `C03-01` |
| A corrected memory is added as a new copy. Nothing is deleted by the character. | `C03-01` |
| A successful reflection turns what she witnessed into the memory file. | `C03-01` |
| She has no tool for memory notes, because a reflection reads the raw text of what she lived through. | `C03-01` |

*Forgetting*

| What holds | Id |
|---|---|
| Unimportant things can be forgotten: the memory system may mark them "not used", without deleting them. | `C03-01` |

*Loading and old files*

| What holds | Id |
|---|---|
| Each load of her memory takes the latest state, and that state points to the files it needs. | `C03-01` |
| An old memory file is marked "no longer in use". It is not deleted. | `C03-01` |
| The Game Master, an MCP agent or a local agent can read an old file and can delete it. | `C03-01` |
| Deleting warns that a rewind to before that point will lack this file. | `C03-01` |

**Edges**

| If | Then | Id |
|---|---|---|
| An old file was deleted, and the player rewinds to a time before the deletion | The copy of the world lacks that file. The warning at the deletion said so. | `C03-01` |

**Not settled.** How marking something "not used" works, and the form of the memory as a whole, wait for the memory-system design.

**Told elsewhere.** How a reflection writes the file, and the file's cap → §12.4 "What a reflection writes". What she can look up of her past → §14.1 "What she remembers of earlier days".

**History.** Unchanged since v4.

### 11.2 You edit her, or you lock her personality

An edit to a character becomes her starting point from then on, and what she lives through later can change it again.

| What changes | Her own reflection, lock off | Her own reflection, lock on | You, the Game Master or an MCP agent |
|---|---|---|---|
| Her personality | ✓ | stays as it is | ✓ |
| Her goals | ✓ | ✓ | ✓ |

1. **You** edit Mia's personality: she was careful with strangers, and you make her open with everyone.
   This is her starting point from here on.
2. **Mia** is cheated by a stranger at the market, and reflects.
   The lock is off, which is the default, so her reflection may write that she has grown careful again.
3. **You** switch the personality lock on.
   Her reflections leave her personality as it is. Her goals still change.
4. **You** rewind to a time before step 3.
   The lock stays on: settings are not rewound.

**The rules**

*Edits*

| What holds | Id |
|---|---|
| An edit never freezes a character. It becomes the baseline, and later experiences can change it. | `C03-05` |

*Goals*

| What holds | Id |
|---|---|
| Goals are never locked. They update dynamically; this has high priority for development. | `C03-05` |

*The personality lock*

| What holds | Id |
|---|---|
| The personality lock is a setting, default **off**. | `C03-05` |
| When it is on, a reflection cannot change the personality. The player, the Game Master and MCP agents still can. | `C03-05` |
| Development must test that the default is off. | `C03-05` |
| Settings are not rewound. | `C03-05` |

**Edges**

| If | Then | Id |
|---|---|---|
| The lock is on when she reflects | The reflection runs as usual and leaves only the personality unchanged. | `C03-05` `reading` |

**Not settled.** With the lock on, whether she still states her own view before she writes (→ §12.4) is not said (open 19).

**Told elsewhere.** How a reflection reviews her personality → §12.4 "What a reflection writes".

**History.** Unchanged since v4.

### 11.3 She promises you something

She has no diary: a promise is kept for her only when it is a meeting with a time, and anything else lives in her memory if she finds it important.

```mermaid
flowchart TD
    S["Noa writes to you: I will show you the lighthouse"] --> A{"Does the promise have a time?"}
    A -->|"Yes, Saturday at three"| T["It is registered as a meeting. The task system keeps it"]
    A -->|"No, some day"| B{"Does she find it important when she reflects?"}
    B -->|"Yes"| M["She writes it into her memory herself"]
    B -->|"No"| F["Nothing keeps it. It may be forgotten"]
```

**The rules**

*No diary*

| What holds | Id |
|---|---|
| There is no diary in V1. Promises go only into the task system. | `C03-06` |
| A promise without a time is not necessarily real. If she finds it important, she remembers it by herself; the reflection gives her the real context. | `C03-06` |
| There is no hard constraint on keeping such a promise. | `C03-06` |

**Edges**

| If | Then | Id |
|---|---|---|
| A promise has a time, and no meeting was registered for it | It is like a promise without a time: only her memory can hold it. | `C03-06` `reading` |

**Not settled.** The form of the memory as a whole is still to be discussed; it waits for the memory-system design.

**Told elsewhere.** How a meeting is agreed and registered → C04 §11 "Agreeing to meet, in chat". Her open meetings in her context after a reflection → §12.5 "What she still has afterwards".

**History.** Unchanged since v4.

### Left for later versions

| What | Where it stands |
|---|---|
| A message that a reflection schedules | An idea for V2: a reflection tool schedules a message to the player for a fictional time, at most **96** hours after the call. She later sees it as her own sent message. |

## C03 §12 — Reflection

A reflection is the moment at which a character turns what she has lived through into memory: she reads her own context back, rewrites her memory, and goes on with a shorter context.

It is her compaction, and it is the only moment at which memory is made.

The situations of this chapter:

*When*

| § | The case | The word a search looks for |
|---|---|---|
| 12.1 | When she reflects | The triggers; the warning line and the forced line |
| 12.2 | The scene is compacted while you play | Started, Ready, the switch; a forced compaction |

*What it does*

| § | The case | The word a search looks for |
|---|---|---|
| 12.3 | What a reflection reads | The stretch; the memory entry (EVENT); "reflected" messages |
| 12.4 | What a reflection writes | The three steps; her view first; must-call tools |
| 12.5 | What she still has afterwards | The last x tool calls; the open tasks |

*When it does not go smoothly*

| § | The case | The word a search looks for |
|---|---|---|
| 12.6 | Something comes for her while she reflects | What waits for a running reflection |
| 12.7 | A reflection fails | A cancelled reflection; a reflection that must finish; retry or rewind |

### 12.1 When she reflects

She reflects when her context has grown up to a line, when the scene she sits in is compacted, and every time she leaves a scene.

| When | Who reflects | What you notice |
|---|---|---|
| Her context reaches her warning line | She | Nothing. It runs in the background, and she answers as usual. |
| The scene is compacted in the background | Everyone who is with you | Nothing (→ §12.2). |
| She leaves the scene | She | She cannot be called until it is written (→ §10). |
| Her context reaches her forced line | She | Her next call waits until it is written. |
| You quit | Nobody (→ §13) | Nothing. |

| Where she is | Warning line: a reflection starts in the background | Forced line: her call waits |
|---|---|---|
| Elsewhere | **60K** | **80K** |
| With you | **200K** | **250K** |

1. **Mia** sits with you, and her context has grown to 150K.
   With you her lines are 200K and 250K, so nothing happens.
2. **Mia** leaves the scene, and her leave reflection starts.
   Until it is written she is still measured against 200K and 250K, not against 80K.
3. **Mia** has a short context again when the reflection is written.
   Her lines are 60K and 80K from then on.

**Another case: Noa only chats, and reaches 60K.**

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant O as Noa
    Note over O: Noa is at home. Her context reaches 60K, her warning line
    E->>O: her reflection starts in the background
    P->>O: "Are you free tonight?" in the DM
    O->>P: "Yes. Seven at the pier?" from her old context
    Note over O: the reflection is written
    P->>O: "Seven is fine."
    Note over O: this run starts on her shorter context
    O->>P: she answers
```

2: your message and her answer came after the reflection started, so her shorter context holds them word for word.

**The rules**

*The triggers*

| What holds | Id |
|---|---|
| A reflection is the character's compaction. | `C03-07` |
| She reflects at her warning line, at the scene's compaction, at her forced line and at every leave. | `C03-07` |
| A reflection at her warning line or in the scene's background compaction runs in the background. A reflection at her leave or at her forced line must finish. | `C03-07` `C03-52` |
| At her warning line outside a scene, the same background process runs with no part of the Narrator. | `C03-07` |
| There is one reflection per character per round. | `C03-07` |

*The two pairs of lines*

| What holds | Id |
|---|---|
| Outside a scene her warning line is **60K** and her forced line **80K**. Present in a scene they are **200K** and **250K**, both settings. | `C03-37` |
| Only the numbers differ. The harness and the background process are identical. | `C03-37` |
| The pair for where she is counts. Raised lines stay raised until a compaction or a reflection is written. | `C03-37` |
| While a background compaction is running, no second one starts. | `C03-37` |

*What is counted*

| What holds | Id |
|---|---|
| The numbers do not count the fixed part: tool list, prompts, memory file and the summaries of her memory entries. | `C03-37` |
| Where a provider's API gives free token and cost counts, those are used first. | `C03-37` |
| The warning line counts what the player has read plus the tool calls that belong to it, never text that was written ahead. | `C03-37` |
| The forced line counts the context that is really sent, for a character as for the Narrator. | `C03-37` `reading` |
| The line is always lower than or equal to what the model's window allows. The engine keeps it below the window minus the fixed part and room for the reply, worked out when the model is configured. | `C03-37` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| She leaves at 150K | She is measured against 200K and 250K until her leave reflection is written, not against 80K. | `C03-37` |
| A present character reaches her line before the Narrator reaches its own | She starts a background compaction of the scene, and her reflection is her compaction reflection. Only her own call waits, and she switches early (→ §12.2). | `C03-37` `C03-13` `reading` |
| The Narrator skips time | The Narrator decides who leaves, with `set_scene`, and those leaves reflect. | `C03-07` |

**Not settled.** Nothing.

**Told elsewhere.** Her leave, step by step → §10 "Her leave". The compaction of the scene in full → C08. A quit → §13 "A quit".

**History.** Changed since v4: a quit is no trigger in V1, and the forced line counts what is really sent.

### 12.2 The scene is compacted while you play

Everyone who is with you starts to reflect when the compaction starts, and all of them change to their shorter contexts together, at the Narrator's first call of the next round after everything is written.

| When | What happens |
|---|---|
| One part is not written | There is no Ready. Nothing takes effect, and everyone goes on with the old context. |
| She leaves between Started and Ready | Her leave reflection waits behind the first one, and its result is the one that counts. |
| She reaches her own forced line meanwhile | She does not wait for the others: she changes context as soon as her own reflection is written. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant N as Narrator
    participant M as Mia
    Note over N,M: 14:00 Started. The Narrator's summary begins, and Mia and Lin begin to reflect
    N->>M: 14:03 calls her
    M-->>N: her line, from her old context
    Note over N,M: 14:06 Ready. The summary and both reflections are written
    N->>M: 14:07 calls her again, in the same round
    M-->>N: her line, still from her old context
    P->>N: 14:09 you act, and the next round starts
    Note over N,M: the switch. The Narrator, Mia and Lin change context together
    N->>M: calls her
    M-->>N: her line, from her shorter context
```

7: her shorter context holds everything since 14:00 word for word, because the compaction replaces only what lay before Started.

**Another case: the forced line is reached while you are still reading.**

| Sentence | 1 | 2 | 3 | 4 | 5 | The compaction, with the reflections of Mia and Lin |
|---|---|---|---|---|---|---|
| Written (by the Narrator) | ● | ● | ● | ● | ● | waits for you to read |
| Shown to you | ● | ● | | | | |
| If you read on to 5: shown to you | ● | ● | ● | ● | ● | starts |
| If you interrupt at 3 instead | ● | ● | ● | cut | cut | counted again |

Heavy line after sentence 2: you have read to here.

1. **The Narrator** has written five sentences, and you have read two.
   The context that was really sent reaches the forced line.
2. **The Narrator** stops writing.
3. **You** read on to sentence 5.
4. **The compaction** starts, and Mia and Lin reflect.
   Nothing that you have not read is in it. It takes effect at once.
5. **You** see the notice that the story is being tidied up.
   What you type stays in the input box and cannot be sent until it is done.
6. **You** interrupt at sentence 3 instead.
   Sentences 4 and 5 are cut, and the count is worked out again. The compaction runs only if the line is still met.

**The rules**

*From Started to Ready*

| What holds | Id |
|---|---|
| A compaction's reflections start at Started: the moment the background compaction begins. | `C03-13` |
| Until Ready, every character keeps using her old context and memory. Ready means that every tool of the compaction is called and every reflection is written. | `C03-13` |
| At Ready the results take effect. If any part is unwritten, there is no Ready and nothing takes effect. | `C03-13` |
| A background compaction replaces the past part of the context with its summary. Everything after that point, notices included, enters the context normally. | `C03-13` |

*The switch*

| What holds | Id |
|---|---|
| The Narrator and the characters in the scene change context together at the switch: the Narrator's first call of the next round after Ready. | `C03-13` |
| A run of a present character between Ready and the switch uses the old context. | `C03-13` |
| A character switches only between two runs, never inside one. | `C03-13` |
| A character at her forced line does not wait for the switch. She switches early, once her own reflection is written. | `C03-13` |
| For a character who reflects outside a scene, Ready means that her reflection is written. She changes context at her next run after that. | `C03-13` `reading` |

*A forced compaction*

| What holds | Id |
|---|---|
| When the context really sent meets the forced line or the model's window, the Narrator stops generating first. The compaction starts when the player has finished reading. | `C03-37` |
| So a forced compaction holds no unread content. | `C03-37` `C03-08` `reading` |
| If the player interrupts while reading on, the unread part is cut and the count is worked out again. The compaction runs only if the line is still met. | `C03-37` `reading` |
| A forced compaction takes effect at once. | `C03-13` |
| In a forced compaction of the scene the characters who are present reflect, as in a background one. | `C03-07` `C03-13` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| She leaves between Started and Ready | Her leave reflection queues behind her compaction reflection. The two are not merged. | `C03-13` |
| Both reflections are written | The result of the latest one is used, because it is the newest and has seen all the context. The leave reflection takes effect when it is written, with no wait for Ready. | `C03-13` |
| A notice comes along with her run between Ready and the switch | Her run uses the old context. The notice is in her shorter context too, because it came after Started. | `C03-13` |
| The player rewinds | A rewind copies the world, so the reflections before the chosen time are in the copy. | `C03-13` |

**Not settled.** Nothing.

**Told elsewhere.** A compaction in full, and what a failed forced compaction shows → C08. A group message that waits for her when a compaction starts → §9.10. The blocked input box → C04 §14 "Compaction, rewind and quit, as chat shows them".

**History.** Changed since v4: a forced compaction waits until the player has finished reading. A notice starts no run of a present character, so the case of 14:07 is a call of the Narrator.

### 12.3 What a reflection reads

She reads her own context from her last reflection up to this one, whatever it holds: the table, her DMs, her groups.

| Sentence | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| Written (by the Narrator) | ● | ● | ● | ● | ● | ● |
| Shown to you | ● | ● | ● | ● | | |
| Mia had received | ● | ● | | | | |
| Mia's reflection reads | ● | ● | ● | ● | | |

Heavy line after sentence 4: you have read to here.

1. **Mia** was last called at sentence 2 and has sat silent since.
2. **The Engine** starts her reflection while you are at sentence 4.
   It first hands her sentences 3 and 4, which she had not received.
3. **Mia** reads the whole stretch since her last reflection: her DM with you from the morning, the weekend group, and the table up to sentence 4.
4. **The stretch** becomes one memory entry: what one reflection writes about one stretch of her life.

| In her context since her last reflection | Does her reflection read it? |
|---|---|
| Her DMs and her groups | ✓ |
| A whisper that she said, or that was said to her | ✓ |
| A whisper between two others | only that it happened |
| What an interruption removed | no |
| A tool call that is still open | no |

**The rules**

*The stretch*

| What holds | Id |
|---|---|
| Each reflection reads her own context from the previous trigger, or from the start of her context, up to this trigger, scene and chat alike. | `C03-08` |
| That stretch is one memory entry. Its code name is EVENT. | `C03-08` |
| The inputs are pinned by their position in the record (`as_of`), not by fictional time. They are everything inside her horizon: everything she could see or know. | `C03-08` |
| Every reflection first delivers what is inside her horizon and not yet received, up to its trigger. | `C03-08` |

*What is never in it*

| What holds | Id |
|---|---|
| Content the player has not read, voided content and an open tool call are never part of a reflection. | `C03-08` |
| A whisper is inside the horizon of the one who said it and the one it was said to, so it is part of their input like any other content. Others see only that it happened. | `C03-08` `C03-46` |

*"Reflected"*

| What holds | Id |
|---|---|
| A message counts as reflected when it lies in the range of the record that a reflection of that character covers. | `C03-11` `reading` |
| A message not yet delivered to her counts as not processed by any reflection. It becomes "reflected" only when it actually entered one. | `C03-11` `reading` |
| At a rewind this follows the general cut (C09). | `C03-11` |

*Looking into an entry later*

| What holds | Id |
|---|---|
| She cannot query the full content of a memory entry, because it would overflow her context. The reflection writes the important content, and later queries return only those memories. | `C03-08` |

**Edges**

| If | Then | Id |
|---|---|---|
| She sat in the scene for an hour without being called | That hour is delivered to her before the reflection reads, so it is in her memory. | `C03-08` |
| A message arrives for her after the trigger | It is not part of this reflection. It counts as reflected only when a later reflection has read it. | `C03-08` `C03-11` |
| A notice that still holds has not reached her when she leaves | It enters her context before her leave reflection, so that the reflection has it (→ §9.9). | `C03-45` |

**Not settled.** Nothing.

**Told elsewhere.** What "read" means, and what an interruption removes → §8 "What the player has not read yet". Whispers → §7 "While she is with the player". A run that is still going when her leave takes effect → §10 "Her leave".

**History.** Unchanged since v4.

### 12.4 What a reflection writes

In three steps she reads her memory file again, says and writes what the stretch changed in her, and writes down the stretch itself with one short index line.

| When | What happens |
|---|---|
| Her memory file is over its cap of **40K** tokens | The reflection fails (→ §12.7). |
| The personality lock is on | She does not change her personality (→ §11.2). |

```mermaid
sequenceDiagram
    autonumber
    participant E as Engine
    participant M as Mia
    Note over E,M: Mia has left the café. Her reflection starts
    E->>M: what she had not received yet, then the reflection prompt
    M->>E: reads her memory file
    M->>E: view tool, "The quarrel with Lin hurt me more than I showed."
    E-->>M: write what changed in you, from this view and from who you were before
    M->>E: rewrites her memory with her thoughts, personality and relationships
    M->>E: memory entry tool with what she did, how far things got, where, and one index line
    M->>E: presence tool, "no change"
    Note over E,M: written. Her context is shortened
```

3: this call changes nothing by itself. It is only logged.

6: the index line is all that she sees of this entry once it is older than her last five (→ §14.1).

7: the presence tool must be called in every reflection (→ §15.2).

**The rules**

*The three steps*

| What holds | Id |
|---|---|
| She re-reads her main memory file. The file is capped at **40K** tokens, a setting. A file over the cap makes the reflection fail. | `C03-09` |
| The tool prompt invites her to change what is unreasonable or needs improving, and what this stretch changed in her: thoughts, personality, relationships. | `C03-09` |
| The skill text states what kinds of events change a personality. | `C03-09` |
| Every reflection keeps this step, also a reflection that covers only chat. | `C03-09` `reading` |
| She writes the stretch's content within her horizon: what she did, how far things got, the important events, and the index line of the memory entry. | `C03-09` `C03-14` |

*Her view first*

| What holds | Id |
|---|---|
| Before she writes personality changes, she calls a tool that only states her own view of what happened: her feelings, whether the event affected her much, and how. | `C03-10` |
| The tool has no effect. It is logged, never used for a rewind or anything else, and void if the reflection is void. | `C03-10` |
| Its result prompts her to write the personality changes from this view and from her personality before these experiences. | `C03-10` |
| She reads her memory first, then writes. Relationships are read and rewritten too. | `C03-10` |

*Must-call tools*

| What holds | Id |
|---|---|
| Some tool calls in a reflection are must-call, the rest are optional. | `C03-09` |
| The presence tool is must-call and may answer "no change". | `C03-09` `C03-20` |
| The memory entry tool (code name: the EVENT tool) is must-call whenever the reflection shortens the context. | `C03-09` `reading` |
| The memory entry tool also writes what happened in chat. The tool and its introduction require a field that says where it happened. | `C03-09` |

*What it updates, and its budget*

| What holds | Id |
|---|---|
| A reflection updates that character's memory file, presence profile, memory entries and location memories. | `C03-07` |
| The Narrator's compaction updates the world files: the public documents of the places, of what everybody knows and of the player's appearance. | `C03-07` `reading` |
| Only the important content is written. | `C03-09` |
| The reflection's token budget is derived from the selected model like the other budgets (C08). The frontend shows each budget item as a bar. | `C03-09` |

**Edges**

| If | Then | Id |
|---|---|---|
| The memory file is over its cap | The reflection fails. What follows depends on the kind of reflection (→ §12.7). | `C03-09` `C03-52` |
| The reflection is void | Her stated view is void with it. | `C03-10` |

**Not settled.** These wait for the memory-system design: what counts as important, the wording and the order of the reflection prompts, the fields of a memory entry, and what happens as the cap of 40K fills faster. The wording of the view tool is a research item.

**Told elsewhere.** The reflection tools in her one tool list, and their refusal outside a reflection → §5 "One tool list, and where each tool works". Location memories → §14.2. The presence profile → §15.

**History.** Unchanged since v4.

### 12.5 What she still has afterwards

After a reflection her context starts again with her memory as just written, the full list of her open meetings and tasks, and her last **30** tool calls with everything that lies between them, word for word.

| When | What happens |
|---|---|
| One conversation was quiet lately | It gets nothing extra: the 30 are her last 30 across everything she does. |
| You set the number very high | The engine warns that there is too much context and that the number should be lowered. |

| Her context after a reflection, from the top | What it holds |
|---|---|
| The fixed part | The tool list, the prompts, her memory file as just written, her memory entries |
| Her open meetings and tasks | The full list |
| Her last **30** tool calls | With everything between them: your messages, delivered text, notices |
| What came after the reflection started | All of it |

1. **Noa** has only ever chatted with you, and her reflection at 60K is written.
2. **Noa** starts her next run on the shorter context.
   Her last 30 tool calls are there with your messages between them, word for word.
3. **The meeting** that she agreed to three days ago lies far outside those 30.
   It is in the list of open tasks at the top.
4. **Her thinking** from before the reflection is not kept.

**The rules**

*What x counts*

| What holds | Id |
|---|---|
| After every compaction or reflection, the Narrator's included, the last **x** of the context owner's own tool calls are kept, with everything that lies between them: the player's messages, delivered text, notices. | `C03-38` |
| What lies between is kept and not counted. | `C03-38` |
| The default of x is **30**, and the player may lower it. It is the same setting as C11's "recent messages" number. There is no token cap. | `C03-38` |
| A character's x are her last x across everything she does. A quiet conversation gets nothing extra. | `C03-38` |

*The context she goes on with*

| What holds | Id |
|---|---|
| It holds the fixed part with the memory and the memory entries as just written, the full list of her open tasks, the last x with what lies between them, and anything delivered after Started. | `C03-38` `reading` |
| Labels stay as delivered. Earlier memory entries stay. Thinking is not kept. | `C03-38` `reading` |
| The full list of her open meetings and tasks goes into every such context. | `C03-38` `C04-H6` |

*A very high x*

| What holds | Id |
|---|---|
| After a compaction the next one starts only when something has arrived since. | `C03-38` |
| The engine warns that there is too much context and that the number should be lowered, to avoid compaction loops. | `C03-38` |

**Edges**

| If | Then | Id |
|---|---|---|
| A meeting was agreed at the table, and she leaves | It is in her task list after her leave reflection. No extra notice is sent (→ §7). | `C03-45` `C04-H6` |

**Not settled.** Whether the list of open tasks is also given at the moment she enters a scene and after a rewind is not said (open 8).

**Told elsewhere.** Her last five memory entries, and what she can look up → §14.1. The settings and their numbers → sheet S1.

**History.** Unchanged since v4.

### 12.6 Something comes for her while she reflects

A reflection in the background holds nothing back; only the reflection at her leave makes what is addressed to her wait.

| What comes for her | A background reflection runs | Her leave reflection is not written yet |
|---|---|---|
| A call of the Narrator | she answers, from her old context | waits |
| A DM or a group message | as without a reflection | waits |
| A notice or a reminder | as without a reflection | waits |
| Being moved to a meeting place, or to one of her usual places | on time | on time |

1. 14:00 **Noa** is at home, and her background reflection starts.
2. 14:02 **You** DM her.
   > DM — You: "Are you free tonight?"
3. **Noa** answers at once, from her old context.
4. 14:05 **Her reflection** is written.
   Your DM and her answer came after it started, so her shorter context holds them in full.

**The rules**

*During a background reflection*

| What holds | Id |
|---|---|
| During a background reflection or compaction she can still be called. She answers on her latest context. | `C03-12` |
| A DM, a group message, a notice or a reminder reaches her as it would without the reflection. | `C03-12` |
| A call at her forced line waits for the reflection. | `C03-12` `C03-37` |

*Work that only moves her*

| What holds | Id |
|---|---|
| Work that only changes her position never waits: registering her at a meeting place, and the presence refresh, which places her at one of her usual places. It fires on time. | `C03-12` |
| This holds during a background reflection and during a leave reflection alike. | `C03-12` |

**Edges**

| If | Then | Id |
|---|---|---|
| She is with the player, and the player's DM comes during her background reflection | It waits for her leave, as every DM to a present character does (→ §7). | `C03-12` `C03-43` |
| The player's DM comes while a reflection at her forced line runs | It waits until the reflection is written. If the reflection has failed, the DM counts as a call, and the notice appears (→ §12.7). | `C03-52` |

**Not settled.** Which reflections make a notice wait is not said for a reflection at the forced line; the sources name only the leave reflection (open 12).

**Told elsewhere.** Everything about the wait behind her leave reflection, and how what waited reaches her → §10 "Her leave". Your group message while her reflection is being written → §9.3.

**History.** Changed since v4: a group message reaches a present character; only the player's DM waits for her leave.

### 12.7 A reflection fails

A background reflection that fails is given up without a word; a reflection that must finish keeps her out of play until it is written, and you are told only when someone needs her.

```mermaid
flowchart TD
    S["Mia's reflection fails"] --> A{"Which reflection is it?"}
    A -->|"In the background"| B["One more try, silently"]
    B --> C{"Does it fail again?"}
    C -->|"No"| W["It is written"]
    C -->|"Yes"| D["It is cancelled. She plays on with her old context until the forced line or a manual compaction"]
    A -->|"It must finish: at her leave, or at her forced line"| E["She cannot be called. What is addressed to her waits, and nothing is shown"]
    E --> F{"Does someone call her?"}
    F -->|"Nobody"| G["Nothing is shown"]
    F -->|"The Narrator, the Scheduler, or your DM"| H["You see a notice: retry, or rewind to before the reflection began"]
```

1. 18:00 **Mia** leaves the scene, and her leave reflection starts.
2. 18:01 **The program** stops without your quit.
   Her reflection is unfinished.
3. **The Engine** runs the reflection again by itself when you open the world.
4. 18:20 **You** DM her.
   The DM waits.
5. **The reflection** fails again.
   Your DM counts as a call, so you see the notice: retry, or rewind to a time before 18:00.

**The rules**

*In the background*

| What holds | Id |
|---|---|
| A background reflection that gets a provider error is tried once more, silently. If it fails again it is cancelled. | `C03-52` |
| Play then goes on until the forced line or a manual compaction. | `C03-52` |
| Meanwhile she is called as usual and answers on her old context. | `C03-52` |

*It must finish*

| What holds | Id |
|---|---|
| In V1 two reflections of hers must finish: the one at her leave and the one at her forced line. A quit starts no reflection. | `C03-52` |
| Until a reflection at her forced line is written, her call waits. | `C03-52` `C03-37` |
| Until a leave reflection is written, she cannot be called (→ §10). | `C03-52` |
| While it runs, nothing is shown. What is addressed to her waits. | `C03-52` |

*The notice*

| What holds | Id |
|---|---|
| When it has failed, the frontend shows a notice with retry or rewind, and only when she is actually called and is not ready. | `C03-52` |
| A call by the scene, a call by the Scheduler and the player's DM count as calls. | `C03-52` |
| On the system side the reflection can be run again. | `C03-52` |
| The rewind it offers points to a time before the reflection was triggered. That is an ordinary rewind target, a story time plus a position in the record, not a second kind. | `C03-52` `reading` |
| What waits for her grows with every hour of the story, so the engine suggests that the player act early. | `C03-52` |

**Edges**

| If | Then | Id |
|---|---|---|
| The program stops without the player's quit while her leave reflection is unfinished | The engine retries the reflection by itself at the next open. | `C03-52` `reading` |
| One part of the scene's background compaction is cancelled | There is no Ready, and nothing takes effect (→ §12.2). | `C03-13` |
| A forced compaction of the scene fails | The player gets the real reason and a retry, and play waits (→ C08). | `SP59-A17` |
| The engine stops a run of hers at a context switch | Her reflection is not stopped (→ §9.10). | `C03-67` |

**Not settled.** Nothing.

**Told elsewhere.** What waits behind her leave reflection → §10 "Her leave". The rewind → C09.

**History.** Changed since v4: no reflection at a quit in V1; the one silent retry is confirmed; a call by the Scheduler and the player's DM count as calls.

### Left for later versions

| What | Where it stands |
|---|---|
| A page on which every prompt sent to characters can be polished, and orders and wordings compared | Later. |
| The details of memory: what counts as important, the fields of a memory entry, the look-up | They wait for the memory-system design. |

## C03 §13 — A quit

When you quit, the world stops where it is: nobody reflects, nobody leaves, and you find everyone where they were.

V1 has one way to quit. A second way, which compacts first so that the next start costs less, comes in V1.5.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 13.1 | You quit | "Leave directly"; the clock at a quit |
| 13.2 | You close the tab, or the program stops by itself | The closed connection; the unplanned exit |
| 13.3 | You come back | A quit is not a leave; the cold start |

### 13.1 You quit

The clock stops at once, nothing reflects, and the program exits.

| When | What happens |
|---|---|
| A reflection is already running, Mia's leave reflection for example | It finishes first. |
| You want a smaller context before you go | Nothing does it for you at the quit. The manual compaction stays in V1 (→ C08). |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant M as Mia
    participant O as Noa
    Note over P,M: 18:40 in the café. Mia sits with you, Noa is at home
    P->>E: you press quit
    Note over E: the clock stops at 18:40
    Note over M: no reflection. She stays at the table
    Note over O: no reflection. Her context stays as it is
    E->>P: the program exits
```

1: the exit to the main menu and the exit to the desktop work the same.

**The rules**

*The one quit of V1*

| What holds | Id |
|---|---|
| V1 has one way to quit, "leave directly": nothing reflects, and the program exits. | `C03-39` |
| The frontend shows no quit choice, no recommendation and no price reminder in V1. | `C03-39` |
| The clock pauses at once when the player presses quit. | `C03-39` |
| This holds for the exit to the main menu and the exit to the desktop alike. If the program is gone, nothing runs. | `C03-39` `reading` |
| V1 keeps the cold start and the manual compaction. | `C03-39` |

*Who is touched*

| What holds | Id |
|---|---|
| A quit is no trigger of a reflection in V1. | `C03-07` `C03-52` |
| A reflection that is already running finishes first. | `C03-39` |
| A quit is not a leave: the characters stay present, and messages that wait for them keep waiting. | `C03-39` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| A call of hers waits for the reader when the player quits, her held group answer for example | The held call is dropped (→ §13.3). | `C03-39` `C03-47` |

**Not settled.** Nothing.

**Told elsewhere.** The frontend side of a quit, and the settings → C11. The manual compaction → C08.

**History.** Changed since v4: the choice between "compact and leave" and "leave directly" is not in V1.

### 13.2 You close the tab, or the program stops by itself

A closed tab becomes a quit after about 30 seconds; a program that stops by itself reflects nothing either, and the engine repairs one thing at the next open.

```mermaid
flowchart TD
    S["The session ends without a press on quit"] --> A{"How?"}
    A -->|"You close the tab"| T["The server sees the closed connection"]
    T --> W["After about 30 seconds it stops generating and pauses the world, as at a quit"]
    A -->|"The program stops by itself"| U["Nothing runs any more"]
    U --> R{"Was a leave reflection unfinished?"}
    R -->|"Yes"| X["The Engine runs it again at the next open"]
    R -->|"No"| Y["Nothing to repair"]
```

**The rules**

*A closed tab*

| What holds | Id |
|---|---|
| A closed tab is seen by the server through the closed connection. | `C03-39` |
| After a short wait of about **30** seconds the engine stops generating and pauses the world, as with "leave directly". | `C03-39` |

*An unplanned exit*

| What holds | Id |
|---|---|
| An unplanned exit is the program stopping without the player's quit, whatever the reason. The case is described on the software side, not by what happened to the device. | `C03-52` |
| After an unplanned exit the engine retries an unfinished leave reflection by itself at the next open (→ §12.7). | `C03-52` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| A reflection is already running when the tab is closed | It finishes first, as at a quit. | `C03-39` `reading` |
| The player opens the tab again inside the wait | Nothing was stopped, and play goes on. | `C03-39` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** A reflection that keeps failing after the open → §12.7 "A reflection fails".

**History.** Changed since v4: the closed tab is seen through the closed connection and pauses the world after about 30 seconds.

### 13.3 You come back

You find the world as you left it: the same people at the table, the same time, and what waited still waits.

| What was there when you quit | What you find when you come back |
|---|---|
| Mia at your table | She is still there |
| The time, 18:40 | 18:40 |
| Your DM to Mia, waiting for her leave | It still waits |
| Sentences 4 to 6, written and not shown to you | They still wait for you to read |
| Mia's answer to Ren in the weekend group, held | Dropped. She writes it again |

1. **You** open the world again.
2. **The Engine** reads the record: Ren's message in the weekend group has no answer of Mia behind it.
   It hands the message to her again.
3. **Mia** writes her answer anew.
   It is held again until you have read sentence 6.
4. **The first calls** after your return cost more: every model reads its context from the start again. This is the cold start.

**The rules**

*What stays*

| What holds | Id |
|---|---|
| A quit is not a leave: the characters are present at the next entry, and messages that wait for them keep waiting. | `C03-39` `reading` |
| Scene text that was written and not shown to the player stays written and unread through "leave directly". The player reads on after the return. | `C03-39` `reading` |
| V1 keeps the cold start: nothing is compacted at a quit, so each model reads its whole context again after the return. | `C03-39` `reading` |

*What is dropped*

| What holds | Id |
|---|---|
| A call of hers that waits for the reader is dropped at an exit, whichever tool it is. For her group answer the engine finds the answer owed at the next open, and she writes it anew (→ §9.10). | `C03-39` `C03-47` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| Her leave had taken effect before the exit, and her reflection was not written | She cannot be called until it is written (→ §12.7). | `C03-52` |
| The Narrator was stopped by a cut when the player quit | "Stopped" is worked out from the record again at the open (→ §9.5). | `C03-39` |

**Not settled.** Nothing.

**Told elsewhere.** The owed group answer, read from the record → §9.10. What chat shows after the return → C04 §14 "Compaction, rewind and quit, as chat shows them".

**History.** Changed since v4: a held call is dropped at an exit instead of being kept.

### Left for later versions

| What | Where it stands |
|---|---|
| "Compact and leave": a second way to quit, in which the Narrator compacts and the characters with you reflect before the program exits | V1.5. For then: it is not offered when nothing was read since the last one, a failed one is given up, and one that an unplanned exit cut short may be tried again. |
| The choice at every exit, the engine's recommendation, the auto-choose setting and the price reminder | They come with "compact and leave". |
| The check that a model's cache has not expired before it takes part in a quit | It comes with "compact and leave". The steps of v4 are kept in the backup. |

## Part IV — What she knows, and where she is

## C03 §14 — What she can know and look up

Her present is in her context; everything else she looks up with tools: her own past, places, where she is, and the time.

Every look-up returns only what she could know herself, so nothing she finds is unread by you or void.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 14.1 | What she remembers of earlier days | The last five memory entries (EVENTs); the index; the reach of queries |
| 14.2 | What she knows about a place | Location memories; the public map content |
| 14.3 | She names a place, or needs one | Naming places; the place query |
| 14.4 | Where she is, and how long the way takes | Where she is; travel time |
| 14.5 | What time it is | Time tools |

### 14.1 What she remembers of earlier days

She has her last five memory entries in front of her and can ask for their details; of every older entry she sees one index line.

| When | What happens |
|---|---|
| The setting "Characters may query details of older scenes" is on | Her query reaches every memory entry of her own. The default is off. |
| She looks things up more than **25** times in one run | Further look-ups are refused with a suggestion (→ §5). |

| What | In her context | Can she ask for details? |
|---|---|---|
| What just happened | ✓ | not needed |
| Her last five memory entries | ✓ | ✓ |
| Older memory entries | the index line only | no |
| Her DMs and groups | the recent part | ✓ always, in the original text |

1. **You** ask Noa in a DM about an evening three weeks ago.
   > DM — You: "What did Ren say at the harbour that night?"
2. **Noa** sees only the index line of that entry.
   > Index line: "Harbour, evening. Argued with Ren about the boat."
   The entry is older than her last five, so she cannot ask for its details.
3. **Noa** searches her chat records and finds what she wrote to you the next morning, in the original text.
4. **Noa** answers you from the index line and from what she found.

**The rules**

*What is in front of her*

| What holds | Id |
|---|---|
| A memory entry (code name EVENT) is what one reflection wrote about one stretch of her life. She knows what happened in her last five: they are put into her context. | `C03-14` |
| For those five she can query details. | `C03-14` |
| Of older entries she sees only the index line and cannot query details. | `C03-14` |
| So every reflection writes the index line, and the index says in order in which places she did what. | `C03-14` |
| The design rule behind it: "making every token worth it". | `C03-14` |

*Queries*

| What holds | Id |
|---|---|
| She can always query her chat records in the original text, within her horizon. | `C03-14` |
| She can see and query the place-related fields of her memory entries. | `C03-14` |
| Results beyond the limit are ranked by keyword hits, newer first on ties. | `C03-14` |
| The setting "Characters may query details of older scenes", default **off**, extends the query to every memory entry of her own, with the same cap and ranking. | `C03-14` |
| The tool and its description stay the same; only the reach changes. So the setting can change during play. | `C03-14` |

*Only her past*

| What holds | Id |
|---|---|
| A character looks up only her past, because her present is already in her context. | `C03-53` |
| Memories are made only at compactions and reflections, and those read only valid content that the player has read. So nothing she looks up can be unread or void. | `C03-53` `C03-08` |
| Marks for "read" and "unread" on what she looks up are not needed. | `C03-53` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| The setting is switched while a world is played | It holds from her next query. Her tool list does not change. | `C03-14` |
| She wants the full text of an older scene | She cannot get it: a query returns only what a reflection wrote (→ §12.3). | `C03-08` |
| She reaches the limit for look-ups in one run, default **25** | Further look-ups return a refusal with a suggestion (→ §5). | `SP59-C17` |

**Not settled.** These wait for the memory-system design: whether a query finds by keyword, by meaning or by a model's search; how "the last five" changes since an entry records chat too; which fields she can query; how the look-up tool works in detail. Until then the rules above stand.

**Told elsewhere.** What a reflection reads and writes → §12.3 and §12.4. The limits of a run → §5 "One tool list, and where each tool works" and §6 "A run".

**History.** Unchanged since v4. In running text "memory entry" stands for the code name EVENT.

### 14.2 What she knows about a place

She knows a place from what she lived through there; of a place where she has never been she knows only what everyone knows.

```mermaid
flowchart TD
    S["Mia wants to recall a place"] --> A{"Has she been there?"}
    A -->|"Yes, the café"| B["The tool returns her own memory of the café"]
    A -->|"No, the lighthouse"| C["The tool returns only what everyone knows about it"]
```

1. **Mia** sits in the café with you for the first time.
   Her reflection writes one memory for the café.
2. **Mia** comes to the café again a week later.
   Her reflection rewrites that memory as a whole. The older version is kept for a rewind.
3. **Mia** is asked about the lighthouse, where she has never been.
   Her tool returns only the public content of the map.

**The rules**

*Location memories*

| What holds | Id |
|---|---|
| A reflection writes a memory for every location she passed through, from what she experienced there: one location memory per place. | `C03-15` |
| It is rewritten as a whole on each visit. The newest counts; older versions are kept for a rewind. | `C03-15` |
| A tool lets her read what she remembers of a location. | `C03-15` |
| A query about any other location returns only the public map content, "what everyone knows". | `C03-15` |

*No index by the engine*

| What holds | Id |
|---|---|
| The engine adds no line that matches each place to what happened there; it could hardly do that. | `C03-15` |
| She herself writes, in order, where what happened, and reads it again, so it enters her context by meaning. This is the index line of her memory entries (→ §14.1). | `C03-15` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| The player rewinds to a time before her second visit | She has the older version of that memory. | `C03-15` |

**Not settled.** Nothing.

**Told elsewhere.** How a reflection writes → §12.4. The map and its public content → C07.

**History.** Unchanged since v4.

### 14.3 She names a place, or needs one

She may name any place she knows; for a place she does not know she asks the place query, and what it does not return does not exist.

```mermaid
flowchart TD
    S["A place comes up, or Mia needs one"] --> A{"Does she know it?"}
    A -->|"Yes"| N["She names it. The Engine does not check"]
    A -->|"No"| Q["She calls the place query"]
    Q --> B{"Does it return such a place?"}
    B -->|"Yes"| K["She knows it from here on and may name it"]
    B -->|"No, and she is in a chat"| X["There is no such place"]
    B -->|"No, and she is with others"| T["She asks for one with attempt, and the Narrator weighs it"]
```

| She asks the place query with | She gets |
|---|---|
| An area | All its registered sites |
| A site | Its sublocations |
| "Nearby" | The places near by |
| A name | The places of that name |

1. **Noa** wants to know, in a DM, whether there is a bakery near the school.
   She calls the place query for nearby places.
2. **Mia** sits in the café and wants somewhere quiet to talk.
   The place query returns no such place.
3. **Mia** asks for one with attempt.
4. **The Narrator** weighs the request.
   Only the Narrator creates places.

**The rules**

*Naming a place*

| What holds | Id |
|---|---|
| In talk, a character may name any place she knows. Her memory usually holds her important places. | `C03-16` |
| V1 leaves naming a place to the model: it does not detect a wrongly named place or check whether she really knows it. | `C03-16` |
| Her prompt says clearly that she may not name a place she does not know. If a place comes up or she needs one, she uses the place query; if the result has nothing, there is no such place. | `C03-16` |

*The place query*

| What holds | Id |
|---|---|
| The place query has three forms: an area gives all its registered sites, a site gives its sublocations, and nearby places. | `C03-16` |
| The same tool also searches by name. | `C03-16` |
| She may know those places, but to go somewhere she still uses attempt. | `C03-16` |

*A place she needs*

| What holds | Id |
|---|---|
| Her prompt tells her that, when she is with others, she can use attempt to ask for a place she needs. If the place query does not return it, the Narrator weighs the request. | `C03-16` |
| The wording she sees stays in the world's own words. | `C03-16` `C03-18` `reading` |
| Characters never create places. The Narrator does. | `C03-16` |

**Edges**

| If | Then | Id |
|---|---|---|
| She names a place that does not exist | V1 cannot detect it, and nothing stops her line. | `C03-16` |
| She wants to fix a meeting at a place that is not a site | A separate, stricter rule holds for tasks: only at sites (→ C05, C07). | `C03-16` |

**Not settled.** Nothing.

**Told elsewhere.** Attempt, and how the Narrator resolves it → §7 "While she is with the player". Sites, sublocations and areas → C07.

**History.** Changed since v4: the place query also searches by name.

### 14.4 Where she is, and how long the way takes

Before she proposes or accepts a meeting in a DM, she can look where she is and work out how long she needs to get there.

| When | What happens |
|---|---|
| A consent window for a meeting names where she is | The engine does not move her until the window ends. |
| She is too far away for a meeting "now" | The meeting call is refused and names the real travel time. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant O as Noa
    participant E as Engine
    P->>O: 14:20 "Can you come to the pier now?" in the DM
    O->>E: where am I
    E-->>O: at home
    O->>E: travel time from here to the pier
    E-->>O: 25 minutes
    O->>P: "Give me half an hour."
    O->>E: the meeting call
    E-->>O: the real travel time is checked once more
```

8: if her place has changed since arrow 3, the result says so.

**The rules**

*Before a meeting*

| What holds | Id |
|---|---|
| In DMs a character can first look at where she currently is, and use a travel-time tool to work out how long she needs to reach a place, before she proposes or accepts a meeting. | `C03-17` |
| The final meeting call still checks the real travel time. It refuses with that time when the "now" limit is exceeded (C05). | `C03-17` |
| If the place last told to her has changed by the time of the meeting call, the result says so. | `C03-17` |

*While a window is open*

| What holds | Id |
|---|---|
| While a meeting consent window names her current position, presence refresh does not move her, until the window ends. Presence refresh is the engine's placing of a character at one of her usual places. | `C03-17` |

**Edges**

| If | Then | Id |
|---|---|---|
| The engine has moved her between her look and the meeting call | The result of the meeting call says that her place has changed. | `C03-17` |

**Not settled.** Nothing.

**Told elsewhere.** The meeting tools, their windows and the "now" limit → C04 §11 "Agreeing to meet, in chat" and C05. Where she usually is → §15.

**History.** Unchanged since v4.

### 14.5 What time it is

She can read the time and calculate with it; only the Narrator can move it.

| Tool | Whose | When it returns |
|---|---|---|
| The current time | hers | at once |
| Calculate a time | hers | at once, together with the current time |
| The travel time | hers | at once |
| Move time forward (`advance_time`) | the Narrator's | |
| Change the place and who is there (`set_scene`) | the Narrator's | |

1. 14:20 **Noa** wants to propose, in a DM, to meet in an hour and a half.
2. **Noa** calls the calculate tool once.
   It returns the current time, 14:20, and the result, 15:50.
3. **Noa** writes to you.
   > DM — Noa: "Meet at the pier at ten to four?"

**The rules**

*Hers*

| What holds | Id |
|---|---|
| Tools that read the time or calculate with it are hers: the current time, a calculation of a time, the travel time. | `C03-51` |
| They return at once, in chat and when she is present. | `C03-51` |
| The calculate tool returns the current time together with its result, so she need not ask the time first. | `C03-51` |

*Not hers*

| What holds | Id |
|---|---|
| Tools that move time, such as `advance_time`, and `set_scene` stay with the Narrator. | `C03-51` |

*When she uses them*

| What holds | Id |
|---|---|
| She uses them rarely in V1. The skill text says objectively when: to work out a distance or a time. | `C03-51` |
| Every delivered message already carries its time. | `C03-51` `C04-A10` |

**Edges**

| If | Then | Id |
|---|---|---|
| The Narrator moves the time while she is with the player | She is told how the time changed when she is next called (→ §7). | `SP59-C12` |

**Not settled.** Nothing.

**Told elsewhere.** Which tool works where, as one matrix → §5 "One tool list, and where each tool works". How time moves → C06.

**History.** Unchanged since v4.

## C03 §15 — Where she usually is

Every character keeps her own short record of where she lives, works and usually goes, her presence profile, and the engine places her from it while she is not with you.

She writes it herself, so her places follow her life.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 15.1 | Where she is when she is not with you | The presence profile; presence refresh |
| 15.2 | Her usual places change | The presence tool in every reflection |
| 15.3 | She starts to turn up where you are | Moving towards the player is intended |

### 15.1 Where she is when she is not with you

The engine places her at one of the places in her own profile; no document of a place says who lives or works there.

| Part of Noa's presence profile | What it holds |
|---|---|
| Fixed anchors | Her home over the bakery. Her work at the bookshop |
| Usual haunts | The pier in the evening. The market on Saturdays |

```mermaid
flowchart TD
    S["It is 16:00. Where is Noa?"] --> A{"Is she with you?"}
    A -->|"Yes"| H["She stays. The Engine does not move her"]
    A -->|"No"| B{"Is she bound to a meeting or a task?"}
    B -->|"Yes"| T["Presence refresh skips her. She is brought to the meeting place on time"]
    B -->|"No"| C{"Does a consent window for a meeting name where she is?"}
    C -->|"Yes"| W["She is not moved until the window ends"]
    C -->|"No"| P["Presence refresh places her at a plausible place from her profile"]
```

1. **The world-creating agent** writes Noa's first profile when the world is made.
2. **The Engine** places her at the bookshop on a weekday afternoon.
   This placing is the presence refresh.
3. **You** walk into the bookshop.
   The Narrator can bring her in, because she is there.
4. **Noa** has agreed to meet you at the pier at 18:00.
   Until then she is placed only where she can still reach the pier in time, and the engine brings her there on time.

**The rules**

*The profile*

| What holds | Id |
|---|---|
| Where a character lives, works and plausibly appears is in her own presence profile, not in the documents of the places. | `C03-19` |
| Home is part of the profile. The format is a split into fixed anchors and usual haunts, used as a data format only, without checks. | `C03-19` |
| The profile is replaced whole on each write. | `C03-19` |
| Every character writes a presence profile, since every character can be placed by presence refresh. | `C03-19` |
| At world creation the world-creating agent, or the player's MCP agents, write the first presence data. That agent is named GM and is not the real Game Master harness. | `C03-19` |

*Placing her*

| What holds | Id |
|---|---|
| Presence refresh places a character from her usual places. | `C03-20` |
| Presence refresh skips a character who is bound to a task. | `C03-20` |
| While a meeting consent window names her current position, presence refresh does not move her (→ §14.4). | `C03-17` |
| Scheduler items that would move her, the presence refresh for example, are skipped while she is with the player. Her leave reflection sets her place. | `C03-45` `D89-13.45` |

**Edges**

| If | Then | Id |
|---|---|---|
| She has just left the scene, and her leave reflection is not written yet | Presence refresh may already place her: work that only moves her never waits (→ §12.6). | `C03-12` `C03-07` |
| She has a task coming up | Presence refresh places her only where she can still arrive in time. Nothing in her context says so (→ §4). | `C03-18` |
| She is disabled | Presence refresh skips her (→ §19). | `C03-29` |

**Not settled.** Nothing.

**Told elsewhere.** Presence refresh and the Scheduler in full → C05. Whom the Narrator can bring in → C02. Nothing out of character in her context → §4 "One context, and every item has a label".

**History.** Unchanged since v4.

### 15.2 Her usual places change

At every reflection she must say whether her usual places have changed, and "no change" is a valid answer.

| When | What happens |
|---|---|
| She wants to say where she goes next | She cannot. A reflection only writes or updates her usual places, and the engine places her from them. |
| She has a meeting | No reflection can move her away from it. |

```mermaid
sequenceDiagram
    autonumber
    participant M as Mia
    participant E as Engine
    Note over M: Mia has taken a job at the café. She leaves the scene and reflects
    M->>E: presence tool with her whole profile, work is the café from here on
    E-->>M: the profile is replaced as a whole
    Note over E: presence refresh places her from this profile
    Note over M: a week later she reflects again, and nothing has changed
    M->>E: presence tool, "no change"
```

**The rules**

*In every reflection*

| What holds | Id |
|---|---|
| The presence tool is must-call in every reflection, because her plausible places may have changed. | `C03-20` |
| "No change" is a valid answer. | `C03-20` |
| Every position must stay plausible. | `C03-20` |

*What it cannot do*

| What holds | Id |
|---|---|
| A V1 reflection does not write "where I go next". It only writes or updates usual places, and presence refresh places the character from them. | `C03-20` |
| Presence refresh skips a character bound to a task, so a reflection cannot move a character away from a meeting. | `C03-20` |

**Edges**

| If | Then | Id |
|---|---|---|
| The reflection covers only chat, and she never left home | The presence tool is still called. "No change" answers it. | `C03-20` `C03-09` |

**Not settled.** Nothing.

**Told elsewhere.** The must-call tools of a reflection → §12.4 "What a reflection writes".

**History.** Unchanged since v4.

### 15.3 She starts to turn up where you are

A character who moves her usual places towards you, or changes her own job, does what the design wants, and nothing holds her back.

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant O as Noa
    participant E as Engine
    Note over P,O: you and Noa have met at the pier three evenings in a row
    O->>E: in her reflection, presence tool with the pier in the evening as a usual haunt
    Note over E: part of the story, nothing limits it
    E->>O: presence refresh places her at the pier on the next evenings
    P->>O: you come to the pier, and she is there
```

**The rules**

*Intended*

| What holds | Id |
|---|---|
| A character who moves her haunts towards the player, or changes her own job, is intended. It is a strength of the design, not a failure. | `C03-21` |
| This is part of the story; nothing limits it. | `C03-21` |

**Edges**

| If | Then | Id |
|---|---|---|
| A place she writes into her profile is not plausible for her | She is told that every position must stay plausible. No check of the engine enforces it. | `C03-20` `C03-19` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** How the Narrator brings in a character who is at the place → C02.

**History.** Unchanged since v4.

### Left for later versions

| What | Where it stands |
|---|---|
| She writes where she goes next | Not in V1: a reflection only updates her usual places. |
| Her move towards the player as a feature of its own | A note for a later Weltari 3: this behaviour may be usable there. |

## Part V — Who she is to the player

## C03 §16 — Names, "known" and contacts

Every character is either known or unknown to you, and that decides what you see of her and how you can reach her.

You learn a name in the story, by meeting her: "known" means that you have met her in a scene and know her name.

**More people.** A stranger sits at the next table. Hana Sato is her real name: the Narrator has created her as a character, and you do not know the name yet.

The situations of this chapter:

*Before you know her*

| § | The case | The word a search looks for |
|---|---|---|
| 16.1 | A stranger shows as "???" | Known, unknown, contact: the three states |
| 16.2 | Someone comes into the story for the first time | The starting state; a creation by the Narrator; a chance encounter |
| 16.3 | The Narrator calls a character you do not know | Ids; `character_turn` on an unknown character; the refusals |

*How you learn her name*

| § | The case | The word a search looks for |
|---|---|---|
| 16.4 | You read her name | The engine registers a name by itself |
| 16.5 | She goes by a nickname, or hides who she is | `character_register`; the auto-reveal switch |

*Once you know her*

| § | The case | The word a search looks for |
|---|---|---|
| 16.6 | What you can do once you know her | Group invitation; a DM needs a contact; "New contact" |

### 16.1 A stranger shows as "???"

Until you learn a character's real name in a scene, she is shown to you as "???".

```mermaid
stateDiagram-v2
    [*] --> Unknown: the Narrator creates her
    [*] --> Known: you, the Game Master or an MCP agent create her
    [*] --> Contact: a functional character appears in a scene with you
    Unknown --> Known: you read her full real name in a scene while she is there
    Unknown --> Known: the Narrator registers her name by hand
    Known --> Contact: you read her first leave from your scene
    Known --> Unknown: you rewind to a point before her name was registered
```

1. **The Narrator** creates the stranger at the next table.
   She is shown as "???", and her portrait is in the "???" state too.
2. **You** read the sentence in which she gives her full name.
   She is shown as Hana Sato from that sentence on.
3. **You** read how she leaves the café.
   "New contact" appears.
4. **You** rewind to a point before step 2.
   She is "???" again. Nothing else takes a name back.

**The rules**

*Known and unknown*

| What holds | Id |
|---|---|
| Each character is known or unknown to the player. It is a relation that the engine keeps: whether the player has learned her real name in a scene. | `C03-22` |
| Until the player learns her real name in a scene, she appears as "???", and her portrait is in the matching "???" state. | `C03-22` |
| "Known" is irreversible within a world. | `C03-23` |
| There is no separate alias field ("known_as") in V1. | `C03-23` |

*From known to contact*

| What holds | Id |
|---|---|
| A known character becomes a contact when she leaves the scene for the first time (→ §16.6). | `C03-25` |
| A functional character is known when first met, and a contact by appearing (→ §17.1). | `C03-22` `C03-26` |

**Edges**

| If | Then | Id |
|---|---|---|
| The player rewinds to a point before the registration | The character is unknown again. | `C03-23` |
| The player rewinds to a point after the registration and before her first leave | She is known and not a contact. | `C03-25` `reading` |

**Told elsewhere.** How a name is registered → §16.4 and §16.5. What each state lets you do → §16.6. A functional character → §17 "Functional characters". How the frontend draws "???" → C11.

**History.** Unchanged since v4.

### 16.2 Someone comes into the story for the first time

Who creates a character decides whether you know her from the start.

| When | What happens |
|---|---|
| The Narrator creates a character | You get a consent window: a window that asks you to agree. It never shows the real name of a character you do not know. |
| Auto is on | Auto may accept the window for you. |
| You click the "?" of a chance encounter on the map | No second window appears. |

| Who creates her | She starts as | You see |
|---|---|---|
| You | known | her name |
| The Game Master, the agent outside the story | known | her name |
| An MCP agent, an agent from outside the engine | known | her name |
| The Narrator | unknown | "???" |
| A chance encounter on the map | unknown | a grey portrait with "?", then "???" |
| Anyone, and she is a functional character | known when first met | her name |

1. **The Narrator** wants a woman at the next table and calls the character-creation tool.
   It gives her the real name Hana Sato.
2. **You** get a consent window.
   It does not show her name.
3. **You** accept.
4. **The stranger** is in the story, shown as "???".
   She is a full character of her own from the first moment.

**The rules**

*The starting state*

| What holds | Id |
|---|---|
| A character created by the player, the GM or an MCP agent starts known. | `C03-22` |
| A character created by the Narrator starts unknown. | `C03-22` |
| A functional character is known when first met (→ §17.1). | `C03-22` `C03-26` |

*A creation by the Narrator*

| What holds | Id |
|---|---|
| A creation by the Narrator goes through a consent window. Auto may accept it. | `C03-22` |
| The window never shows an unknown character's real name. | `C03-22` |

*A chance encounter*

| What holds | Id |
|---|---|
| A person met through a chance encounter on the map, a grey portrait with "?", is a full character of her own. | `C03-22` |
| Until she introduces herself she appears as "???", and her portrait is in the matching "???" state too. | `C03-22` |
| After the player clicks "?" on a chance encounter no second window appears. | `C03-22` |

**Edges**

| If | Then | Id |
|---|---|---|
| The Narrator creates her because the player asked a passer-by's name | She is known at once (→ §18.3). | `C03-28` |

**Told elsewhere.** The character-creation tool → C02. Creating characters with the Game Master or an MCP agent → C10. Chance encounters on the map → C07. A passer-by who becomes a character → §18.3.

**History.** Unchanged since v4.

### 16.3 The Narrator calls a character you do not know

The Narrator speaks to every character by her id and her real name, whether you know her or not.

```mermaid
flowchart TD
    A["The Narrator calls a character by her id"] --> B{"What is her state?"}
    B -->|"She does not exist"| R1["Refused: create her first"]
    B -->|"She is somewhere else"| R2["Refused: she is not present"]
    B -->|"She is at the place, and not brought into the scene"| R3["Refused: she is not brought in"]
    B -->|"She is disabled"| R4["Refused: she is disabled"]
    B -->|"She is in the scene, known or not"| OK["The call works. Its result holds her id, her real name and her answer"]
```

1. **The Narrator** calls the stranger at the next table by her id.
2. **The stranger** answers with a line.
   The Narrator receives her id, the name Hana Sato and the line.
3. **You** read her line under "???".

**The rules**

*Ids and names*

| What holds | Id |
|---|---|
| Every character has an id, as short as possible, because names can collide. | `C03-22` |
| The Narrator always addresses characters by id and real name. | `C03-22` |
| The frontend decides from the relation whether to show the name or "???". Custom frontends may change this display. | `C03-22` |

*The call*

| What holds | Id |
|---|---|
| Calling an existing but unknown character works if she is in the scene and not disabled. | `C03-22` |
| A `character_turn` result holds id, name and content. It is the character's answer to that call, and the Narrator waits for it. | `C03-22` `C03-42` |

*The refusals*

| What holds | Id |
|---|---|
| Calling a character that does not exist fails with "create it first". | `C03-22` |
| Each other case gets its own refusal: she is not present, she is at the place but not brought in, she is disabled. | `C03-22` |

**Edges**

| If | Then | Id |
|---|---|---|
| She is disabled | The refusal says why, and that the player can ask the Game Master to enable her (→ §19.3). | `C03-29` |

**Told elsewhere.** How she answers a call of the Narrator → §7 "While she is with the player". Bringing a character into the scene → C02. A disabled character → §19 "A character who has died".

**History.** Unchanged since v4.

### 16.4 You read her name

The engine registers her name by itself at the moment you read her full real name in a scene while she is there.

| When | Her name |
|---|---|
| It stands in a scene sentence that you have read: narration or a character's line | It can be registered. The second picture shows when. |
| It stands in a sentence that is written and not yet shown to you | It is not registered. |
| It stands in a whisper to you that you have read | It is registered like a spoken line. |
| It would stand in the plain line that tells everyone a whisper happened | That line shows "???" and registers nothing. |
| It stands in a chat, the Gamebook or a map document | It is not registered. |
| You type it yourself | It is not registered. |
| It is your first story after the cold start | The story teaches you all this, through characters you do not know. |

| Sentence | 1 | 2 | 3 | 4: the stranger says "I'm Hana Sato." | 5 |
|---|---|---|---|---|---|
| Written (by the Narrator) | ● | ● | ● | ● | ● |
| Shown to you | ● | ● | ● | | |
| If you read on to sentence 4 | ● | ● | ● | name registered | |
| If you interrupt at 3 instead | ● | ● | ● | cut | cut |

Heavy line after sentence 3: you have read to here.

1. **The Narrator** writes five sentences.
   In sentence 4 the stranger gives her name.
2. **You** have read three sentences.
   She is still "???".
3. **You** press the next-sentence button.
   The first letter of sentence 4 is shown.
4. **The Engine** finds her full real name in what you have read and registers it.
   She is shown as Hana Sato.

**Another case: a name that does not count.**

```mermaid
flowchart TD
    S["You have read a scene sentence that holds the name of a character you do not know"] --> A{"Is it her one full real name?"}
    A -->|"No, a nickname, a title or a part of it"| X["Nothing is registered"]
    A -->|"Yes"| D{"Is her auto-reveal switch on?"}
    D -->|"No"| X
    D -->|"Yes, the default"| B{"Is she present in the scene?"}
    B -->|"No"| H["Nothing is registered. The Narrator gets a hint, once"]
    B -->|"Yes"| C{"Is her name very short, one Chinese character for example?"}
    C -->|"Yes"| H
    C -->|"No"| R["Her name is registered. She is known"]
```

1. **Lin** points at the stranger at the next table.
   > Lin says: "That's Hana, from the bookshop."
   Nothing is registered: "Hana" is not her full name.
2. **The stranger** leaves the café.
3. **Mia** speaks of her afterwards.
   > Mia says: "Hana Sato owns that bookshop."
   Nothing is registered, because the stranger is not there. The Narrator gets a hint.

**The rules**

*When the engine looks*

| What holds | Id |
|---|---|
| Whenever content is read in a scene, the engine checks it for the real name of every character the player does not know yet. It does so every time, as long as the character is unknown. | `C03-23` |
| Content is narration, the `narrate` tool included, and a character's line. | `C03-23` |
| A name counts only when all four conditions below hold. | `C03-23` |

*The four conditions*

| What holds | Id |
|---|---|
| She is present: the character is present in the scene at that moment. | `C03-23` |
| It is seen in a scene: a name seen in chat, the Gamebook or map documents does not count. "Known" means met in a scene and knowing the name. | `C03-23` |
| The content was read: unread narration never registers. | `C03-23` |
| It is the formal name: the character's one formal, full real name. Other forms of address do not count. The comparison watches encoding pitfalls such as Unicode normalisation. | `C03-23` |

*The fall-backs*

| What holds | Id |
|---|---|
| When the name is read while she is not present, the Narrator gets a one-time hint instead. | `C03-23` |
| A character with a very short name, one Chinese character for example, falls back to a one-time hint to the Narrator. | `C03-23` |
| With her auto-reveal switch off, the engine registers nothing for her by itself (→ §16.5). | `C03-24` |

*What never registers, and whispers*

| What holds | Id |
|---|---|
| The player's own input never registers a name. | `C03-23` |
| Tools may refuse with a reason: a `user_turn` suggestion that holds an unknown character's real name, for example. | `C03-23` |
| The plain line of a whisper never registers a name, and it shows "???" for an unknown character. | `C03-23` `C03-46` |
| A whisper that the player has read registers a name like a spoken line. | `C03-23` `C03-46` `reading` |

*Teaching the player*

| What holds | Id |
|---|---|
| The first story after the cold start must teach the player this, through unknown characters. | `C03-23` |

**Edges**

| If | Then | Id |
|---|---|---|
| An interruption cuts the sentence with her name before it is shown | Nothing is registered. | `C03-23` `C03-40` |
| Her auto-reveal switch is off and her name is read while she is not present | Nothing is registered, and the Narrator gets no hint. | `C03-24` `reading` |

**Told elsewhere.** When a sentence counts as read, and the cut → §8 "What the player has not read yet". Whispers and their plain line → §7 "While she is with the player". Asking a passer-by's name → §18.3.

**History.** Unchanged since v4.

### 16.5 She goes by a nickname, or hides who she is

What the engine cannot see, the Narrator registers by hand with its tool `character_register`.

| When | What the Narrator does |
|---|---|
| She is called by a nickname or a title, or her name is given indirectly | It registers her name by hand. |
| She is an important character | It introduces her full real name right away, or registers it directly. |
| She hides who she is | It, or the Game Master, turns her auto-reveal switch off and registers her at the reveal. |
| It only describes her: "the woman in the red coat" | That is no registration. She stays "???". |

```mermaid
sequenceDiagram
    autonumber
    participant N as Narrator
    participant E as Engine
    participant P as You
    Note over E: the stranger hides who she is. Her auto-reveal switch is off
    N->>P: narration, a letter on her table is signed "Hana Sato"
    Note over P: you have read her full name, and she is still shown as ???
    N->>P: narration, she admits that the letter is hers
    N->>E: character_register for her
    E->>P: she is shown as Hana Sato
```

**The rules**

*Registering by hand*

| What holds | Id |
|---|---|
| `character_register` is the Narrator's manual tool for what the engine cannot see: nicknames, titles, names given indirectly. | `C03-24` |
| The Narrator may also register important characters itself. | `C03-24` |
| A descriptor for an unknown character is not a registration. | `C03-24` |

*The auto-reveal switch*

| What holds | Id |
|---|---|
| Each character has an auto-reveal switch, default **on**. | `C03-24` |
| The Narrator or the GM turns it off for hidden-identity characters and registers by hand at the reveal. | `C03-24` |

*The Narrator's prompt*

| What holds | Id |
|---|---|
| The Narrator's prompt says that for an important character it either introduces the real full name right away or registers it directly. | `C03-24` |

**Edges**

| If | Then | Id |
|---|---|---|
| The engine gave the Narrator a hint about a name that it could not register (→ §16.4) | The Narrator can register that name by hand. | `C03-23` `C03-24` |

**Not settled.** Whether a `character_register` that the Narrator calls ahead of your reading counts at once or only when you have read up to it (open 13). The sources do not say; the list of calls that take effect when read (→ §8) does not name it. The same question holds for the creation tool that registers a passer-by as known (→ §18.3).

**Told elsewhere.** The Narrator's tools and its prompt → C02.

**History.** Unchanged since v4.

### 16.6 What you can do once you know her

You can invite a known character to a group, and you can DM a contact; a known character becomes a contact when she leaves your scene for the first time.

| When | What follows |
|---|---|
| She never leaves your scene | She never becomes a contact. She still has her own memory and her reflections. |
| Her context is compacted while she sits with you | That is no leave. |
| She is a contact and sits with you again | Your DM to her waits until she has left. A group message reaches her. |
| It is one of your first one or two scenes after the cold start | The Narrator must make her leave, so that you learn what a contact is. |

| She is | You see | Invite her to a group | DM her |
|---|---|---|---|
| Unknown | "???" | no | no |
| Known, and has not left your scene yet | her name | ✓ | no |
| A contact | her name, in your contacts | ✓ | ✓ |

```mermaid
sequenceDiagram
    autonumber
    participant N as Narrator
    participant E as Engine
    participant P as You
    Note over P: Hana Sato sits with you, and you know her name
    N->>E: set_scene, Hana leaves
    Note over E: it waits for you to read
    P->>E: you read up to her leave
    E->>P: "New contact" for Hana Sato
    Note over P: from this moment you can DM her
```

**The rules**

*Groups and DMs*

| What holds | Id |
|---|---|
| Only known characters can be invited to a group. An invitation starts a group series. | `C03-25` |
| A DM needs a contact. | `C03-25` |

*Becoming a contact*

| What holds | Id |
|---|---|
| "New contact" appears when a known character leaves the scene for the first time, from the moment the player has read that leave. | `C03-25` |
| A compaction does not count as leaving. | `C03-25` |
| A known character that never leaves never becomes a contact, though she still has her own memory and reflections. | `C03-25` |

*A contact who is present*

| What holds | Id |
|---|---|
| A DM to a contact who is present waits until she has left. A group message reaches her while she is present. | `C03-25` `C03-43` |

*The first scenes*

| What holds | Id |
|---|---|
| The first one or two scenes after the cold start must teach the player what a contact is, so there the Narrator is required to make the character leave. | `C03-25` |
| These scenes use their own tutorial seed. | `C03-25` |

**Edges**

| If | Then | Id |
|---|---|---|
| She leaves while she is still unknown, and the player learns her name in a later scene | She becomes a contact at her first leave as a known character. | `C03-25` `reading` |
| She is a functional character | She is a contact by appearing; she need not leave first (→ §17.1). | `C03-26` |
| A known character who is present is invited to a group | She learns it with her next run and owes no answer (→ C04 §9). | `C04-D6` |
| She is disabled | Her contact entry stays (→ §19.3). | `C03-29` |

**Not settled.** Whether a character who starts known, created by you, the Game Master or an MCP agent, is a contact from the start (open 14). The rule names only her first leave from a scene, so by the letter you cannot DM her before you have met her.

**Told elsewhere.** Your DM to a character who sits with you → §7 "While she is with the player". A group message to her → §9 "Groups while she is with the player". How she leaves → §10 "Her leave". A group invitation and its series → C04 §7 "A group message goes round". Who may write to you first → C04 §10 "Check-ins".

**History.** Changed since v4: a group message reaches a contact who is present; only your DM waits for her leave.

## C03 §17 — Functional characters

A functional character is a character with a name who works at a place that matters to the gameplay, an estate agency for example, and handles your business there.

She is a full character with her own model calls; what differs is how you come to know her and what she does after your visit.

**More people.** Ms Tan is the clerk at the estate agency: she is a functional character, and the agency is her institution.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 17.1 | You meet the clerk | A functional character: her name, a contact by appearing, business by DM |
| 17.2 | After you have left her office | The leave notice; the mail of her institution |
| 17.3 | You come back before her mail is due | A mail item that falls due while she is present |
| 17.4 | She changes something for you at the counter | A functional character's tool that changes a fact |

### 17.1 You meet the clerk

A functional character shows her name when you first meet her, and she is in your contacts as soon as she has appeared in a scene with you at her place.

| Point | An ordinary character | A functional character |
|---|---|---|
| Her name | by the rules of §16 | shown when you first meet her |
| In your contacts | after her first leave | once she has appeared with you at her place |
| Your DM to her | ✓ | ✓, for your business |
| She writes to you first | she may | never |
| Check-ins | ✓ | none |
| Mail | none | she writes the mail of her institution |

1. **You** walk into the estate agency.
2. **The Narrator** brings Ms Tan into the scene.
   She is shown with her name, though nobody has said it.
3. **The Engine** adds her to your contacts.
   "New contact" appears.
4. **You** leave, and you never asked her name.
   Your contact list shows her real name.
5. **You** DM her the next day about your application.

**The rules**

*Who she is*

| What holds | Id |
|---|---|
| A functional character has a name and her own model calls. She works at a functional place and handles the player's business there. | `C03-26` |
| Her institution, the agency for example, is a separate thing whose mail she writes. | `C03-26` |
| Apart from the rules of this chapter she runs the same process as every character. | `C03-26` |

*Her name*

| What holds | Id |
|---|---|
| A functional character shows her name when first met: she is "functional" because she matters to the gameplay. | `C03-26` `C04-J6` |
| So the contact list shows her real name, and "only known characters can be messaged" needs no exception. | `C03-26` `C04-J6` |

*A contact by appearing*

| What holds | Id |
|---|---|
| She is added to the player's contacts automatically once she has appeared in a scene with the player at her place. Appearing counts. | `C03-26` `C04-J6` |
| The frontend shows a "new contact" notice. | `C03-26` `C04-J6` |

*Business by DM*

| What holds | Id |
|---|---|
| The player may DM her to do business. | `C03-26` |
| She never contacts the player first. | `C03-26` `C04-G1` |
| She never gets check-ins: the Scheduler, the part of the engine that makes things fall due, never asks her to write first. | `C03-26` `C04-J9` |

**Edges**

| If | Then | Id |
|---|---|---|
| The `set_scene` that brings her in is written and the player has not read up to it | She has not appeared yet, and she is no contact yet. | `C03-26` `reading` |
| The player DMs her while she is with the player | The DM waits until she has left, as for every character (→ §7). | `C03-43` |

**Not settled.** How a functional character's reflection is designed: it waits for the memory-system design, and until then she reflects like every character. What holds when you first meet her away from her place: the rule for her contact entry names her place only (open 16).

**Told elsewhere.** Names and contacts of every other character → §16 "Names, 'known' and contacts". Functional places, and who decides that a place is one → C07. Check-ins → C04 §10 "Check-ins". Institutions and the Inbox → C04 §12 "The Inbox and the mail of institutions".

**History.** Unchanged since v4.

### 17.2 After you have left her office

When her visit with you is over and she has written her reflection on it, she gets one notice that says so, and in the run that it starts she may plan a mail of her institution.

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant T as Ms Tan
    participant E as Engine
    P->>T: 14:00 you apply for a flat at her counter
    P->>E: 14:20 you leave the agency
    E->>T: reflect on the visit
    T-->>E: 14:22 written
    E->>T: the notice that the visit is over, her run starts
    T->>E: registers a mail of the agency, due at 18:00
    E->>T: 18:00 the Scheduler calls her for the mail
    T->>E: writes the mail, from what she knows at 18:00
    E->>P: the mail arrives in your Inbox, sent by the agency
```

6: she writes no text at this point, because what she knows can be different at 18:00.

**The rules**

*Her leave notice*

| What holds | Id |
|---|---|
| After she leaves a scene and her leave reflection is written, she receives one in-world notice that the visit is over. | `C03-26` `C04-J7` |
| The notice starts the run in which she may plan what follows. | `C03-26` |

*The mail of her institution*

| What holds | Id |
|---|---|
| In that run she can register a Scheduler item for a mail of her institution. | `C03-26` `C04-J7` |
| When the item falls due, the Scheduler asks her, and she writes the mail then, from her context at that moment. | `C03-26` `C04-J7` |
| Inside the scene no mail is needed. | `C03-26` |
| This item is the one Scheduler item that a character registers in order to write later. | `C03-26` `C03-34` |

*The Narrator's part*

| What holds | Id |
|---|---|
| The Narrator does not register or write this mail. It knows only that functional characters can send mail. | `C03-26` `C04-J7` |

**Edges**

| If | Then | Id |
|---|---|---|
| The player rewinds to a point between the registration and the due time | The registration stays. She writes the mail again when it falls due, and it may differ (→ C04 §12). | `C04-J7` `reading` |

**Told elsewhere.** The mail in full: its sender, the Inbox, who can look it up, and a rewind between registering and sending → C04 §12 "The Inbox and the mail of institutions". The Scheduler's side → C05. Her leave and the reflection that must finish → §10 "Her leave". What starts a run of a character who is elsewhere → §6 "A run".

**History.** Unchanged since v4.

### 17.3 You come back before her mail is due

A mail that falls due while she is with you is cancelled, and she is told the real reason after you have left.

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant T as Ms Tan
    participant E as Engine
    Note over T,E: Ms Tan has registered a mail of the agency, due at 18:00
    P->>T: 17:50 you walk back into the agency
    E--xT: 18:00 the mail falls due and is cancelled, nothing is sent
    P->>E: 18:20 you leave
    E->>T: reflect on the visit
    T-->>E: written
    E->>T: the notice that the visit is over, and a reminder that the mail was not sent because the applicant was with her
```

6: in the run that follows she may register a mail again.

**The rules**

*The mail item while she is present*

| What holds | Id |
|---|---|
| A mail item that falls due while its functional character is present is cancelled. | `C03-26` `C04-J7` `SP59-A20` |
| After her leave reflection she gets a reminder with the real reason. | `C03-26` `C04-J7` `SP59-A20` |

**Edges**

| If | Then | Id |
|---|---|---|
| The mail falls due after she has left and before her leave reflection is written | The Scheduler's ask waits until the reflection is written, like every call to her in that time (→ §10). | `C03-52` `reading` |

**Told elsewhere.** What waits for a character while she is with you → §7 "While she is with the player". How everything that waited reaches her after her leave → §10 "Her leave".

**History.** Changed since v4: v4 did not say what a due mail item does while she is present.

### 17.4 She changes something for you at the counter

A functional character may change a fact of the world while she is in a scene with you, and the change counts only when you have read up to it.

| Sentence | 1 | 2 | 3: Ms Tan says "It is filed." | Her tool: your application is filed |
|---|---|---|---|---|
| Written | ● | ● | ● | waits for you to read |
| Shown to you | ● | ● | | |
| If you read on to the end | ● | ● | ● | takes effect |
| If you interrupt at 2 instead | ● | ● | cut | never made |

Heavy line after sentence 2: you have read to here.

1. **You** ask Ms Tan to file your application for the flat.
2. **Ms Tan** calls her tool.
   The tool asks the Engine, and the Engine writes one entry.
3. **You** read on to the end.
   The application is filed from that moment.
4. **You** type in the scene after sentence 2 instead.
   Nothing is filed.
5. **You** rewind, much later, to a time before step 2.
   The world is as it was before her call.

**The rules**

*Her tool*

| What holds | Id |
|---|---|
| A functional character may change something while she is in a scene. | `SP59-A20` |
| Her tool asks the engine, and the engine writes one entry. | `SP59-A20` |
| The tool takes effect when read: its effect happens only when the player has read up to it. | `SP59-A20` `SP59-A18` |

*A rewind*

| What holds | Id |
|---|---|
| A rewind to before that call finds the state as first registered. | `SP59-A20` |

**Edges**

| If | Then | Id |
|---|---|---|
| The player interrupts before reading up to her call | The call was never made, like every unread call (→ §8). | `C03-40` `SP59-A18` |

**Not settled.** Which tools of this kind a functional character has in V1 (open 15). The sources name the kind, "a functional character's tool that changes a fact", and no single tool; the filed application above is an example.

**Told elsewhere.** The calls that take effect when read, and what a waiting call does to her run → §8 "What the player has not read yet". Which tool works where → §5 "One tool list, and where each tool works". Why every other change of the world is the Narrator's → §5 "One tool list, and where each tool works".

**History.** Since v4: this rule was added.

## C03 §18 — Passers-by, and how one becomes a character

A passer-by is a person without a name whom the Narrator speaks for; she becomes a character when you ask her name.

**More people.** The woman at the bakery counter is a passer-by: she has no name yet. Emi Hara is her name when she becomes a character.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 18.1 | A person without a name | NPC, passer-by |
| 18.2 | She remembers you the next day | NPC short memory; the line in the place's document |
| 18.3 | You ask her name | Promotion |

### 18.1 A person without a name

A passer-by exists because the story needed a third person: the Narrator speaks for her, and she has no name, no model call and no files of her own.

| Point | A passer-by | A character |
|---|---|---|
| Her name | none | a real name, shown or "???" |
| Who speaks for her | the Narrator | she herself, with her own model calls |
| What she remembers | one line in the place's document | her own memory file |
| Personality file | none | her own |
| Portrait | one grey portrait | her own |
| DMs and groups | none | by the rules of §16 |
| Asking her name | the Narrator does not lead you to it | — |

**The rules**

*What she is*

| What holds | Id |
|---|---|
| A passer-by is a person with no name who exists because a third person was needed. | `C03-27` |
| The Narrator voices her. She has no model call. | `C03-27` |
| In V1 she has one grey portrait. | `C03-27` |

*What she does not have*

| What holds | Id |
|---|---|
| She has no memory file and no personality file. The full memory structure belongs to characters only. | `C03-27` |

*Words and names*

| What holds | Id |
|---|---|
| Code and documents call her an NPC. The word is never shown to the player. | `C03-27` |
| The Narrator does not encourage asking her name, and it does not lead the player to ask it. | `C03-27` `C03-23` |

**Edges**

| If | Then | Id |
|---|---|---|
| The player asks her name all the same | The Narrator makes her a character (→ §18.3). | `C03-28` |

**Told elsewhere.** How the Narrator speaks for a passer-by → C02. What a character has → §4 "One context, and every item has a label" and §11 "Memory".

**History.** Unchanged since v4.

### 18.2 She remembers you the next day

What a passer-by knows about you is one line in the document of the place where you met her, and the Narrator's compaction writes it.

| When | What happens |
|---|---|
| You meet her again after the Narrator's next compaction | The Narrator reads her line in the place's document. |
| You meet her again before that compaction | No line is written yet. This is accepted in V1. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant N as Narrator
    participant E as Engine
    P->>N: Monday, you buy bread at the bakery
    N->>P: the woman at the counter serves you, in the Narrator's words
    N->>E: at its next compaction, one line goes into the bakery's document
    P->>N: Tuesday, you come back
    Note over N: it reads the bakery's document
    N->>P: the woman at the counter says "You again!"
```

3: the line says, without a name, that the woman at the counter has served the player once.

**The rules**

*Where it is*

| What holds | Id |
|---|---|
| An NPC's short memory is in the document of the place where she is met. | `C03-27` |

*What it holds*

| What holds | Id |
|---|---|
| It is a one-line current state per NPC, without a name, in objective words: what that person knows about the player or about other characters. | `C03-27` |
| Position numbers ("bank counter 1") are replaced by descriptions. | `C03-27` |

*Who writes it*

| What holds | Id |
|---|---|
| The Narrator's normal compaction writes it: at compaction the model updates the line. | `C03-27` |

*In play*

| What holds | Id |
|---|---|
| The Narrator may let an NPC say "Do you come here often?" as usual. | `C03-27` |
| Meeting the same NPC again within one compaction stretch without a memory is accepted for V1. | `C03-27` |

**Edges**

| If | Then | Id |
|---|---|---|
| She becomes a character | Her short memory is an input to her first reflection (→ §18.3). | `C03-27` `C03-28` |

**Told elsewhere.** The Narrator's compaction and the files it updates → C08. The documents of places → C07.

**History.** Unchanged since v4.

### 18.3 You ask her name

When you ask a passer-by her name, the Narrator makes her a character with the character-creation tool, and she is known to you at once.

| When | What happens |
|---|---|
| You accept the consent window, or Auto accepts it | She is a character, and you know her name. |
| You decline | She stays a passer-by, and the Narrator is told why. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant N as Narrator
    participant E as Engine
    P->>N: you ask the woman at the counter for her name
    N->>E: character-creation tool, filled in from the story so far
    E->>P: consent window
    P->>E: you accept
    E-->>N: created, and registered as known
    N->>P: she says "I'm Emi Hara."
    Note over P: she is shown as Emi Hara
    Note over E: her portrait is rendered. Her first reflection comes at the normal time
```

5: no separate call registers her name.

**The rules**

*The trigger*

| What holds | Id |
|---|---|
| When the player asks an NPC's name, the Narrator promotes her by calling the character-creation tool and filling in what the context gives. | `C03-28` |

*Known at once*

| What holds | Id |
|---|---|
| The creation tool also registers the character as known, because the player asked her name. No separate `character_register` call is needed. | `C03-28` |

*Consent*

| What holds | Id |
|---|---|
| The promotion goes through the same consent window as a creation by the Narrator. Auto may accept it. | `C03-28` |
| After a refusal she stays a passer-by, and the tool result says why. | `C03-28` |

*What follows*

| What holds | Id |
|---|---|
| Promotion triggers the character's rendering and no other special job. | `C03-28` |
| Her first reflection runs at the normal time. It is told to write her content, her personality and her memory, for the first time. | `C03-28` |
| The first reflection runs on the characters' model. V1 has one model for all characters. | `C03-28` |
| Her short memory in the place's document is an input to that first reflection. | `C03-27` `C03-28` |

**Edges**

| If | Then | Id |
|---|---|---|
| She has been promoted and leaves the scene for the first time | She becomes a contact, like every known character (→ §16.6). | `C03-25` |

**Not settled.** What becomes of her line in the place's document once she is a character (open 17). The sources say only that the first reflection reads it.

**Told elsewhere.** The consent window of a creation → §16.2. When a character reflects, and what a reflection writes → §12 "Reflection". The character-creation tool → C02.

**History.** Unchanged since v4.

## C03 §19 — A character who has died

"Disabled" is how the engine handles a character who has died in the story: she is never called again, and nothing of hers is deleted.

**More people.** The Game Master is the agent outside the story whom you can ask to change something in the world.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 19.1 | She dies in the story | Disabling: who does it, the setting, the second check |
| 19.2 | She has died and still answers your DM | A dead character while the setting is off |
| 19.3 | What stops when she is disabled | What disabling does elsewhere |
| 19.4 | She comes back | Enabling |

### 19.1 She dies in the story

A character who has died is disabled only when a setting allows it, and only by the Narrator's compaction, after the Narrator has confirmed the death a second time.

```mermaid
flowchart TD
    A["Mia dies in the story"] --> B{"The setting: may a compaction disable characters?"}
    B -->|"Off, the default"| C["She is not disabled"]
    B -->|"On"| D{"At its next compaction, does the Narrator judge that the death is confirmed?"}
    D -->|"No, she has only disappeared for the plot"| E["Nothing happens"]
    D -->|"Yes"| F["The disable is pending"]
    F --> G{"After the compaction, the Narrator checks once more"}
    G -->|"It confirms"| H["She is disabled"]
    G -->|"It cancels, or gives no answer"| I["She stays as she is"]
```

**Another case: the Narrator checks once more.**

```mermaid
sequenceDiagram
    autonumber
    participant N as Narrator
    participant E as Engine
    Note over N,E: the setting is on, and Mia has died in the story
    E->>N: a background compaction starts, and play goes on
    N->>E: the compaction reports that Mia has died
    Note over E: the compaction is finished. The disable is pending, and Mia is not disabled yet
    Note over N: its context is switched to the short one. A confirming tool is on its list
    N->>E: confirm, after a look at what was played since the compaction started
    Note over E: Mia is disabled
```

3: had the story shown her alive in the meantime, the Narrator would cancel, and she would stay.

**The rules**

*Who disables*

| What holds | Id |
|---|---|
| "Disabled" is how the engine handles a character who has died in the story. | `C03-29` |
| In V1 only the Narrator's compaction disables a character. | `C03-29` |
| It does so only when the death is confirmed, not when the character has merely disappeared for the plot and should return later. The Narrator keeps the narrative threads, so this judgment is left to it. | `C03-29` |

*The setting*

| What holds | Id |
|---|---|
| Whether compaction may disable characters is a setting, default **off**. | `C03-29` |

*The second check*

| What holds | Id |
|---|---|
| A disable stays pending at Ready, the moment a background compaction is formally finished. | `C03-29` |
| The Narrator re-checks it after the switch, the moment its context is replaced, against what was played after Started, the moment the compaction began. | `C03-29` |
| The confirming tool joins the Narrator's list in the clean context after the compaction and stays until the next compaction. | `C03-29` |
| Once the check is done, the confirming tool refuses with a reason. | `C03-29` |
| Confirming disables. Cancelling or giving no answer keeps the character. | `C03-29` |

**Edges**

| If | Then | Id |
|---|---|---|
| The setting is off when the Narrator's compaction runs | The compaction disables nobody, and no disable is pending (→ §19.2). | `C03-29` |

**Told elsewhere.** The setting off → §19.2. What a disabled character is cut off from → §19.3. Background compaction, Started, Ready and the switch → §12 "Reflection" and C08. The setting itself → C11.

**History.** Unchanged since v4.

### 19.2 She has died and still answers your DM

With the setting off, which is the default, a character who has died is not disabled: only the Narrator keeps her out of scenes.

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant M as Mia
    participant N as Narrator
    Note over N: Mia has died in the story. The setting is off, so she is not disabled
    P->>M: a DM, "Are you there?"
    M->>P: she answers, like every character
    Note over M: Saturday 15:00, her meeting with you still fires
    Note over N: its skill text says that a character who has died is not brought into a scene again
```

**The rules**

*Dead and not disabled*

| What holds | Id |
|---|---|
| While the setting is off, a character who has died is not disabled. | `C03-29` |
| One line in the Narrator's skill text says that a character who has died is not brought into a scene again. | `C03-29` |
| She still answers DMs, and her meetings still fire. This is a V1 trade-off, to be judged in play. | `C03-29` |

**Edges**

| If | Then | Id |
|---|---|---|
| The player turns the setting on after she has died | Nothing happens at that moment: only a compaction of the Narrator disables, with its second check (→ §19.1). | `C03-29` `reading` |

**Told elsewhere.** The Narrator's skill text → C02.

**History.** Unchanged since v4.

### 19.3 What stops when she is disabled

A disabled character is never called again, and everything of hers stays where it is.

| Where | What happens to Mia, who is disabled |
|---|---|
| Your contact list and your chat with her | stay |
| Your DM to her | one tick, waits |
| The weekend group | she stays a member and is never called |
| A call of the Narrator | refused |
| Her reflection | none |
| Presence refresh | skips her |
| Her tasks and meetings | fire, are judged and skipped |
| Your reminder of a meeting with her | fires |
| An open consent window | ends at its deadline |

1. **You** DM Mia.
   > DM — You: "Are you there?"
   The message shows one tick and waits.
2. **Ren** writes in the weekend group.
   Noa is called. Mia is not.
3. 15:00 **The Engine** fires your Saturday meeting with Mia at the pier.
   Your reminder comes, her side is skipped, and the meeting ends as expired.
4. **The Narrator** calls her and is refused.
   > The refusal says: "Mia is disabled (died in the story); the player can ask the Game Master to enable her."

**The rules**

*Chat*

| What holds | Id |
|---|---|
| Her contact entry and her chat history stay. | `C03-29` |
| The player's messages to her stop at one tick and wait undelivered. | `C03-29` |
| In a group she stays a member and is never called. | `C03-29` |

*The scene*

| What holds | Id |
|---|---|
| A `character_turn` on a disabled character is refused. The refusal says that she is disabled, why, and that the player can ask the Game Master to enable her. | `C03-29` |
| The Narrator's prompt says what the Game Master is for and that it is not in the scene. | `C03-29` |

*Memory and place*

| What holds | Id |
|---|---|
| She is never called, so she never reflects, and no line applies to her: neither the warning line nor the forced line of her context. | `C03-29` |
| Presence refresh, the engine's regular placing of characters at their usual places, skips her. | `C03-29` |

*Tasks, meetings and windows*

| What holds | Id |
|---|---|
| Her tasks are not deleted: each one still fires, is judged and skipped. | `C03-29` |
| The player's reminders fire, her side is skipped, and a meeting ends as expired. | `C03-29` |
| An open consent window ends at its deadline. | `C03-29` |

**Edges**

| If | Then | Id |
|---|---|---|
| She is a functional character with a mail item that falls due | The item fires, is judged and skipped, like every task of hers. | `C03-29` `reading` |

**Not settled.** What the contact list shows on a disabled character: this is decided in C11.

**Told elsewhere.** The ticks on a message → C04 §5 "A DM, from sending to answer". Who is asked in a group round → C04 §7 "A group message goes round". Tasks, meetings and their expiry → C05. Presence refresh → §15 "Where she usually is". The other refusals of a call of the Narrator → §16.3.

**History.** Unchanged since v4.

### 19.4 She comes back

Disabling can be undone: the Game Master enables her again, with your consent.

| When | What happens |
|---|---|
| You DMed her while she was disabled | Your DMs reach her, each with its own time. |
| A task or a meeting of hers was skipped meanwhile | It stays skipped. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant G as Game Master
    participant E as Engine
    participant M as Mia
    participant N as Narrator
    Note over M: disabled since Monday
    P->>M: Tuesday 10:00, a DM. It shows one tick
    Note over E: Wednesday, her meeting with you fires and is skipped
    P->>G: Friday, you ask the Game Master to bring her back
    G->>E: enables Mia, with your consent
    E->>M: your DM, with its time of Tuesday 10:00
    E->>N: a notice in objective words that Mia is enabled
```

**The rules**

*A status that can be undone*

| What holds | Id |
|---|---|
| Disabling is a reversible status. The latest record wins. | `C03-29` |
| The GM may enable a character with the player's consent. | `C03-29` |

*What enabling does*

| What holds | Id |
|---|---|
| Skipped tasks stay skipped. | `C03-29` |
| DMs sent meanwhile arrive with their own times. | `C03-29` |
| The Narrator gets an objective notice. | `C03-29` |

**Edges**

| If | Then | Id |
|---|---|---|
| She is enabled and disabled again later | The latest record wins each time. | `C03-29` |

**Not settled.** Whether group messages that were sent while she was disabled reach her when she is enabled (open 18). The sources name only DMs.

**Told elsewhere.** The Game Master → C10. How a notice reaches the Narrator → C02.

**History.** Unchanged since v4.

## S1 — Numbers and settings

Every number of this component, with its default and the chapter that tells it. "A setting" means that the player can change it.

| What | Default | What kind of number | Chapter |
|---|---|---|---|
| Tool calls in one run | **50** | A setting. Beyond it, a call that is not an answer is refused with a suggestion. | §6.7 |
| Look-ups in one run | **25** | A setting, for every tool that looks information up. Beyond it such a call is refused with a suggestion. In V1 unless it is hard to code (S3). "In one run" is a reading (B3, row 30). | §6.7 |
| Refusals in a row that end a run | **3** | One setting for every kind of refusal. | §5.3 |
| Silences in a row before the engine refuses the silent value | **20** | A setting; it can be changed and turned off. One count for the scene, one for each DM, one for each group. | §6.6 |
| The same count in a group, while she is with the player | not counted | Her "no reply" there is neither counted nor refused. The limit is back when she leaves. | §9.2 |
| "Send nothing" on check-ins in a row | **10** | A limit of its own. A check-in comes only while she is not with the player. | §6.6 |
| Reminders for a missing answer | **1**, then **1** more try | Fixed. After that the run stops and the player sees the real error. | §6.5 |
| Runs at the same time, for one character | **1** | Fixed. | §6.3 |
| Warning line, she is elsewhere | **60K** | Counts what the player has read, without the fixed part. A background reflection starts. | §12.1 |
| Forced line, she is elsewhere | **80K** | Counts the context that is really sent. Her call waits for the reflection. | §12.1 |
| Warning line, she is with the player | **200K** | A setting. | §12.1 |
| Forced line, she is with the player | **250K** | A setting. | §12.1 |
| A line and the model's window | never above it | The engine keeps every line at or below what the model allows. | §12.1 |
| Reflections of one character in one round | **1** | Fixed. | §12.1 |
| The cap of her memory file | **40K** tokens | A setting. A file over the cap makes the reflection fail. | §12.4 |
| Tool calls kept after a reflection (x) | **30** | A setting; the player may lower it. The same setting as C11's "recent messages". No token cap. | §12.5 |
| Tries of a failed background reflection | **1** silent retry | Fixed. Then it is cancelled. | §12.7 |
| The wait after a closed tab | about **30** seconds | Then the engine stops generating and pauses the world. | §13.2 |
| Memory entries (EVENTs) that she has in front of her | the last **5** | Fixed until the memory-system design. | §14.1 |
| "Characters may query details of older scenes" | **off** | A setting; it can change during play. | §14.1 |
| The personality lock | **off** | A setting; it is not rewound. | §11.2 |
| Auto-reveal of her name | **on** | A switch for each character. | §16.5 |
| "A compaction may disable characters" | **off** | A setting. | §19.1 |
| Models for characters | **one** for all | V1. | §18.3 |
| A proposal in a group, for a member who is with the player | expires after **2** fictional hours | The same number as for the player. | §9.9 |
| The idle pause | **5** minutes | A number of C06. It covers a player who does nothing while her message is held. | §9.7 |
| The scene notification | shows what the scene shows | The other form says only that something is new. A toggle, if it is little work (S3). | §9.4 |
| Rounds in a group | **3**, at most **20** | A setting of C04. | C04 §8 |
| The plain line of a whisper | **on** | A setting. With it on, a whisper leaves a plain line for everyone present, and the player sees it too. | §7.4 |
| The notification for scene text that is not revealed yet | says only that there is something new | A setting. | §9.4 |

## S2 — Texts she or the player sees

Every text that C03 v4 gives in Chinese, with the English that the chapters use. Three rows come from C04 v4 or C08, because chapters of C03 use them; the last column says so. Example lines of the cases are not listed here.

| The original | In English | Who sees it | What it is | Chapter |
|---|---|---|---|---|
| 「xx在yy/用zz给你发送了：…」 | "xx sent you, in yy or by zz: …" | She | The label on every item that she receives. | §4.2 |
| 「通讯设备发送来的私聊，用 xx 工具回复」 | "A private message sent from a communication device; answer it with the xx tool." | She | The hint on a DM. | §4.2 |
| 这是私聊信息、这是群聊信息、这是在场的信息 | "This is a private message, this is a group message, this is from the place where you are." | She | The three kinds of prefix (from C04 v4). | §4.2 |
| 参与 | "take part" | She | The word wherever a text tells her what she can do while she is with the player. Never "the player's character is already there". | §4.3 |
| 「你现在和他们在一起，当面说就好」 | "You are with them now. Just say it to their face." | She | The refusal of her DM tool while she is with the player. | §5.2, §7.6 |
| 「你现在不在他们身边，他们听不到。要联系他们，用 xx 工具发消息。」 | "You are not with them, and they cannot hear you. To reach them, send a message with the xx tool." | She | The refusal of say while she is elsewhere. A draft wording (from C04 v4). | §5.3 |
| 「如果你使用悄悄话工具，虽然大家不会知道你们说的什么，但大家会看到你们说了悄悄话。」 | "If you use the whisper tool, the others will not know what you said, but they will see that you whispered." | She | The description of the whisper tool. The owner's words. | §7.4 |
| 「Mia 对{玩家角色名}说了悄悄话」 | "Mia whispered to {the player character's name}." | Everyone present, and the player | The plain line that a whisper leaves. | §7.4 |
| 「她现在和你在一起，离开后才会看到」 | "She is with you now and will see this after she has left." | The player | The hint on a DM to a character who is with the player. A stand-in: the owner writes the final wording. | §7.6 |
| 「？？？」 | "???" | The player | The name of a character whom the player does not know yet. | §16.1 |
| 「Mia 已禁用（故事中死亡）；玩家可以让 Game Master 启用」 | "Mia is disabled (died in the story); the player can ask the Game Master to enable her." | The Narrator | The refusal of a call to a disabled character. | §19.3 |
| 「故事整理中…」 | "The story is being tidied up…" | The player | The notice while a forced compaction runs (a text of C08). | §12.2 |
| 「退出会先压缩节省冷启动费用」 | "Quitting compacts first, to save the cost of a cold start." | Nobody any more | The notice at the first quit, of v3. Given up (B2). | — |

Two Chinese words of v4 are words of the design, not texts on a screen: 读到才生效 ("takes effect when read", §8.3) and 视界 ("horizon", §4.1).

For every other text v4 says only what it tells: the "new contact" notice, the notice with retry or rewind, the other refusals. The wording of tool descriptions and refusals is written in the naming round.

## S3 — Outside V1

Tools she does not have:

| What | It stands as | In V1 | Chapter |
|---|---|---|---|
| A leave tool | Never. | She says with attempt that she wants to go; the Narrator's `set_scene` lets her. | §5.4, §10.1 |
| Tools that move time or change the scene | Never hers. | They are the Narrator's. Time tools that read or calculate are hers. | §5.4, §14.5 |
| Tools that change a fact of the world, a plugin's tools included | Never hers. | They are made for the Narrator; she receives information from plugins. A functional character's own tool is the one exception. | §5.5, §17.4 |
| A message to another character | Not in V1. | The DM tool goes to the player, the group tool to a group she belongs to. | §5.4 |
| A whisper to another character | Not in V1. A V1-as-research note in the C01 draft. | She whispers to the player only. | §7.4 |
| Registering a Scheduler item, so that she writes to the player or a group later | Not in V1, perhaps V2. | One exception: a functional character's item for her institution's mail. | §5.4, §17.2 |
| Posting to the Feed herself | The whole Feed is V1.5. | — | §5.4 |
| A selfie tool | V1.5, as a plugin tool. | — | §5.4 |
| Creating a place | Never. | The Narrator creates places; she asks for one with attempt. | §5.4, §14.3 |
| A memory-note tool; deleting a memory | Gone; never. | A reflection reads the raw text, and her memory only grows. | §5.4, §11.1 |
| A diary | Not in V1. | Promises go into the task system. An idea for V2: a reflection tool schedules a message to the player, at most **96** fictional hours ahead. | §11.3 |

Named for V1.5 or later:

| What | When | In V1 | Chapter |
|---|---|---|---|
| "Compact and leave", with the choice at every exit, the quit reflection, the cache check, auto-choose and the price reminder | V1.5 | V1 keeps the cold start and the manual compaction. For V1.5: it is not offered when nothing new was read; a failed one is given up; one that an unplanned exit cut may be tried again. | §13 |
| The Feed | V1.5 | The list of what depends on it is still owed. | — |
| The look-up limit | V1, unless it is hard to code; then V1.5 | Its count must be right after a rewind. | §6.7 |
| The picture of her using her phone | V1 if it costs little, otherwise V1.5 | The status behind it is V1. | §9.7 |
| The toggle between the two forms of the scene notification | V1 if it is little work | Otherwise the default form only. | §9.4 |
| The speaking mark | Not built in V1; a candidate for V1.5 | — | §9 |
| Telling the Narrator that the player was on the phone | Not in V1. The owner: "we might update this in the future" | The Narrator sees nothing of the chat. | §9.5 |
| The Narrator bringing in a character who is elsewhere, for the story | No such ability in V1 | Its skill text tells the player how to invite her. | §7.1 |
| Freezing her place for **2** virtual hours, a setting, after she has looked it up for the player, so that the Scheduler does not move her meanwhile | The owner's fallback, if the coding phase shows that she skips the event tool too often | Her skill text tells her to call the event tool always when the player wants to come to her. | §7.1 |
| A call whose effect waits for the reader while the run goes on (the middle idea of "run first") | Decided after real play | V1 waits everywhere. A suggestion for implementation: the engine logs how long the player waits at each waiting call. | §5.5, §8.3 |
| Private messaging as a phone on screen | "If, in the future" | The chat is a full-screen panel. | §9.4 |
| Handing over a waiting DM when the player has read on, instead of at her leave (SP41) | An upgrade path, not V1 | The DM waits until her leave. | §7.6 |
| Asking the player's consent before a character is disabled | V1.5 | The Narrator's re-check decides. | §19.1 |
| In-world advertising mail of functional characters' fictional institutions, as a simple setting | An idea for V1.5 | — | §17.2 |
| A second name for a character (an alias field) | Not in V1 | One formal name for each character. | §16.4 |
| A model of her own for each character | Not in V1 | One model for all characters. | §18.3 |
| A page on which the owner polishes every prompt sent to characters and compares wordings | Later | — | §12.4 |
| A reader agent for the Narrator's search | V2 | Search by keyword. | §7.8 |
| Her moving towards the player, used as a feature | A note for a later Weltari 3 | Intended in V1: part of the story; nothing limits it. | §15.3 |

## Open points

Open 2, 3, 5, 6 and 7 are the open points of chapter 9. Open 8 to 12 come from the sheets behind this document. Open 13 to 20 are the points that the chapters name under "Not settled". Open 1 and open 4 are closed, and their numbers are not used again. Open 10 was decided on 2026-11-16 and is told in §7.3; its number is not used again either.

**Open 2. The line that tells a group writer who was reached.**

1. **Ren** writes in the weekend group.
2. **Noa** receives the message at once.
3. **Mia** does not receive it yet.
   It waits for her behind the Narrator's open round.
4. **The group call** carries one line: the message reached N members at the same moment.
   Whether N counts Mia is not said.

No pick on record.

**Open 3. The plain line of a whisper that is her interruption.**

1. **You** write in the weekend group.
2. **Mia** whispers to you after your group message.
   The whisper is shown and read at once.
3. **Lin** sits at the table.
   A whisper leaves a plain line for everyone present, and that line reaches another character with her next run.
   Whether the same holds here is not said.

No pick on record.

**Open 5. Her waiting line and the Narrator.**

1. **The Narrator** has finished its round, and you have read all of it.
2. **Ren** writes in the weekend group.
3. **Mia** answers there.
4. **Mia** then says a line aloud.
   Her line waits in line until you press the next-sentence button.
   When the Narrator learns of her line is not said.

| | What happens | What follows |
|---|---|---|
| Option A: at once | Her line is given to the Narrator when she says it. The Narrator writes its answer ahead, behind her line. | You read her line and then the Narrator's answer without a wait. If you type in the scene first, both are cut. |
| Option B: when you have read it | The Narrator learns of her line only when it has been shown to you. | Nothing is written from a line that you may never see. You wait for the Narrator after her line. |

The same question holds for a Narrator that a cut has stopped (§9.5): whether a line that waits in line wakes it. No pick on record.

Since 2026-11-16 one thing is fixed for both options: the Narrator gets her lines no earlier than the end of her run, all of them in order (§7.3). The choice between A and B stays open.

**Open 6. A line aloud while her group answer is held.**

1. **The Narrator** has finished, and you are at sentence 3 of 6.
2. **Ren** writes in the weekend group.
3. **Mia** answers in the group, and her answer is held.
4. **Mia** then says a line aloud, in the case of open 1.
   But §9.7 says that her run stands at a held call, so she could not speak before you have read sentence 6.

| | What happens | What follows |
|---|---|---|
| Option A: her run stands | She can speak only when you have read on and her answer has gone out. | Her line always comes after the unread sentences have been read. It waits in line as the next sentence. |
| Option B: she may speak while the answer is held | Her line takes its place after sentence 6 while her answer is still held. | Her own unshown line counts for the hold (§9.7). So her answer goes out only when you have reached her line. |

Under both options her line waits in line and cuts nothing. No pick on record.

**Open 7. A cancel and a member who sits with you.**

1. **The weekend group** has agreed to meet on Saturday at three, and you are part of it.
   Mia sits with you.
2. **Ren** calls the cancel tool in the group.
   Every character who takes part has to call the tool and agree.
   How the cancel reaches Mia is not said.

| | What happens | What follows |
|---|---|---|
| Option A: like a proposal | The cancel calls on her like a group message. She answers it with the cancel tool before she speaks, and her call follows the hold. | The cancel is settled while she is with you. |
| Option B: like a notice | The cancel starts no run of hers. It comes along with her next run. | The cancel can stay undecided until the Narrator calls her or a group message arrives. |

No pick on record.

**Open 8. Her list of open meetings when she is brought in, and after a rewind.**

1. **Mia** agreed three days ago, in a DM, to meet you on Saturday.
   Every context of hers that starts after a reflection holds the full list of her open meetings.
2. **The Narrator** brings Mia into the café on Friday.
   Whether she gets the list again at that moment is not said.
3. **You** rewind to Thursday.
   Whether her rebuilt context gets a fresh list is not said.

| | What happens | What follows |
|---|---|---|
| Option A: when she is brought in, and not at a rewind | She gets the full list as one entry of the message that brings her in. A rewind adds no list: the rebuilt context holds what was delivered to her. | She comes in with her plans in front of her. The list is inserted at no other time. |
| Option B: in every new context, a rewind included | The list comes after each reflection or compaction and after a rewind. Nothing is inserted into a context that is running, so being brought in brings no list. | Between two reflections she knows a meeting from its notice and from what her context still holds. |

Option A is the reading of C04 v4 (H6); option B is the row of the C05 draft (D3). Told in §12.5. No pick on record.

**Open 9. Whom the suggested compaction after a plugin install reaches.**

1. **You** install a plugin that adds a chat tool for sending photos.
2. **The Engine** suggests compacting, and you agree.
3. **Mia** sits with you.
   She reflects in that compaction and has the tool afterwards.
4. **Noa** is at home and has not been in a scene for days.
   Whether the compaction that you agreed to also starts her reflection is not said.

| | What happens | What follows |
|---|---|---|
| Option A: the scene only | The compaction covers the Narrator and the characters who are with you. Noa gets the tool at her own next reflection, and the text of the suggestion says so. | Until then Noa cannot send a photo in her DM. |
| Option B: every character | The compaction that you agreed to also starts the reflection of every character who is elsewhere. | Every character has the tool at once, and every one of them reflects at that moment. |

The pick on record is option A, together with the question to the owner whether option B is wanted (the C10 draft, open question 2). The case in C03 v4 reads like option B: Noa, who only chats, "has the tool after that compaction". Told in §5.1.

**Open 11. A sentence that is still arriving when you interrupt.**

1. **The Narrator** is writing sentence 4, and the screen shows it letter by letter.
   A sentence counts as read when its first letter is shown.
2. **You** interrupt while half of sentence 4 is on screen.
   What becomes of the half that was shown, for you, for the Narrator and for Mia, is not said.

Told in §8.1. No pick on record.

**Open 12. A notice for her while she reflects at her forced line.**

1. **Noa** is at home, and her context reaches her forced line.
   Her reflection starts, and it has to finish.
2. **The Engine** has a reminder for Noa that falls due at this moment.
   Behind a leave reflection a notice waits until the reflection is written.
   The owner's words name only the leave reflection.

| | What happens | What follows |
|---|---|---|
| Option A: it waits | The notice waits until the reflection is written, as behind a leave reflection. | One rule for every reflection that has to finish. C03 v4 and the settled list of D89 part 10 are written this way. |
| Option B: it is delivered as usual | The notice enters her context while the reflection runs. | Only the leave reflection makes notices wait. The C05 draft is written this way. |

Told in §6.2 and §12.6. No pick on record.

**Open 13. A name that the Narrator registers ahead of your reading.**

1. **The Narrator** writes the sentence in which a stranger tells you her name, and calls `character_register` right behind it.
   You have not read that sentence yet.
2. **The Engine** has to decide when the registration counts.
   Whether it counts at once, or only when you have read up to it, is not said.

The same question holds for the creation tool that makes a passer-by a character and registers her as known (§18.3). The list of calls that take effect when read (§8.3) names neither tool. Told in §16.5. No pick on record.

**Open 14. A character who starts known.**

1. **You** create a character before play, or the Game Master creates one for you.
   She starts known: her name shows.
2. **You** want to DM her before you have met her in a scene.
   A DM needs a contact, and a known character becomes a contact when she leaves a scene for the first time.
   Whether she is a contact from the start is not said.

Told in §16.6. No pick on record.

**Open 15. The tools with which a functional character changes a fact.**

1. **You** stand at the counter of the estate agency, and the clerk serves you.
2. **The clerk** files something for you that changes a fact of the world.
   Such a tool asks the engine, the engine writes one entry, and the change takes effect when you have read up to it.
   Which tools of this kind exist in V1 is not said: the sources name the kind and no single tool.

Told in §17.4. No pick on record.

**Open 16. Meeting a functional character away from her place.**

1. **The clerk** works at the estate agency.
   She becomes a contact once she has appeared in a scene with you at her place.
2. **You** meet her for the first time somewhere else, in the café.
   Whether she becomes a contact then is not said.

Told in §17.1. No pick on record.

**Open 17. The passer-by's line after she has become a character.**

1. **The Narrator** has kept one line about the woman at the bakery counter in the bakery's document: what she knows about you.
2. **You** ask her name, and she becomes a character.
   Her first reflection reads that line.
   Whether the line then stays in the bakery's document is not said.

Told in §18.3. No pick on record.

**Open 18. Group messages that were sent while she was disabled.**

1. **Mia** is disabled.
   She stays a member of the weekend group and is never called.
2. **Ren and Noa** go on writing in the group.
3. **The Game Master** enables Mia again.
   The DMs that you sent meanwhile reach her with their own times.
   Whether the group's messages of that time reach her too is not said.

Told in §19.4. No pick on record.

**Open 19. The personality lock and her own view.**

1. **You** turn the personality lock on.
2. **Mia** reflects.
   A reflection lets her state her own view of what happened first, and then write what changed in her personality.
   With the lock on she cannot change her personality. Whether she still states her view is not said.

Told in §11.2. No pick on record.

**Open 20. What sets the count of check-ins back to zero.**

1. **Noa** has answered seven check-ins in a row with "send nothing".
2. **You** DM Noa, and she answers you.
   Whether this answer sets the count of check-ins back to zero, or only a message that she writes on a check-in, is not said.

Told in §6.6. No pick on record.

## Waiting for the memory-system design

The owner put these off until the memory system is designed (D89 part 2, point 28). What is settled is told in the chapters.

| What waits | Until then | Chapter |
|---|---|---|
| How the rule of "the last five memory entries" changes, since an entry also records chat | The last five are in her context; of older ones she sees the index line. | §14.1 |
| What happens as the cap of 40K on her memory file fills faster | A file over the cap makes the reflection fail. | §12.4 |
| The fields of a memory entry: the name of the field that says where, and which fields she can query | The entry has a field that says where it happened; she can query the fields about places. | §12.4, §14.1 |
| Whether a query finds by keyword, by meaning or by a model's search | Results beyond the limit are ranked by keyword hits, newer first. | §14.1 |
| How her look-up of her past works in detail | She looks up only her past. | §14.1 |
| The form of her memory as a whole, and how marking something "not used" works | Her memory only grows; nothing is deleted. | §11.1 |
| How a reflection writes in detail: what counts as important, which kinds of events change a personality, the wording and the order of the prompts | She writes only the important content. | §12.4 |
| The reflection of a functional character | She reflects like every character. | §17.1 |

## Research items

| What is to be found out | Where it stands | Chapter |
|---|---|---|
| Whether private content surfaces in groups | The closing line "who hears you" and the rule of C04 are in place. The leak test proposed in SP36 is planned. | §4.2 |
| Whether a character calls say in a DM, since she has the scene tools before her first scene | Not measured. SP45 proposes a small test with a real provider once the tool names exist. It does not block the one tool list. | §5.1 |
| Whether a neutral context, with people named as they are in the world, reduces favouritism towards the player | Open. | §4.3 |
| One uniform rule for when a tool is offered or refused | Its home is C12. With one full list it is a rule for when a tool refuses. | §5.1 |
| Whispers between two characters | Not in V1. The owner's design is kept as a V1-as-research note in the C01 draft. | §7.4 |
| The wording of the tool with which she states her own view before she writes | To research. | §12.4 |
| How far the Narrator steers a character, and whether a character may interrupt on her own | A research topic of V1 (the owner, D89 13.4). Since v4. | §9 |
| What a cancelled piece of the Narrator's writing costs when her second line interrupts it | To be measured in the coding phase (D89 13.12). Since v4. | §9.4 |

Backup starts here.

How the marks are read. `13.4` is D89 part 13, the fourth message. `12.1` and `12.2` are the first and second answer of part 12, `12.3` to `12.16` its third to sixteenth message. `11.p7` is point 7 of the table of part 11; `11.1st` and `11.2nd` are the owner's first and second answer there. Older parts are named in words: "part 9, third answer", "part 2, point 15".

### B1 — What changed since v4

One row for each decision of v4 that changed, in the order of the numbers. Rows without a v4 number stand at the end.

| Id | What v4 said | What holds | Chapter |
|---|---|---|---|
| `C03-07` | A quit with "compact and leave" is one of the moments at which she reflects. After her leave she gets the check-ins that were held and a notice for the meeting from her own scene. | "Compact and leave" is not in V1. After her leave reflection everything that waited comes together. The meeting is in her task list, with no notice. Check-ins skipped her and were not held. | §12.1, §10.3 |
| `C03-08` `C03-14` | What a reflection writes is called an EVENT. | The text says "memory entry"; "event" means a planned meeting. EVENT stays as the code name. | §12.4, §14.1 |
| `C03-12` | A DM or a group message to a character who is with the player waits for her leave. | Only the player's DM waits. A DM sent while her leave reflection is unwritten is queued and counts as a call: if the reflection keeps failing, the player gets the notice with retry or rewind. | §12.6, §10.2 |
| `C03-16` | The place query has three forms. | It also keeps the search by name, in the same tool. | §14.3 |
| `C03-25` | A message to a contact who is with the player waits until she leaves. | Only a DM waits. A group message reaches her while she is with the player. | §16.6 |
| `C03-26` | Nothing on a mail item that falls due while she is in a scene, and nothing on changing a fact there. | The item is cancelled, and after her leave reflection she gets a reminder with the real reason. She may change a fact in a scene: her tool asks the engine, the engine writes one entry, and it takes effect when read. | §17.3, §17.4 |
| `C03-30` | Her group message is the one tool whose effect leaves the place. | Her group event call is a second one, and both follow the hold. A principle is added: she gets no restrictions that conflict with each other. | §5.5 |
| `C03-31` | Every item is labelled with who, where and by what. | A group message to a character who is with the player also says that she is here, with whom, and which tool answers. Every message carries its true fictional time, and items reach her in that order. | §4.2 |
| `C03-32` | A run of a character who is with the player starts at the Narrator's call or at a notice. A group message is never part of what it delivers. | It starts at the Narrator's call, at the player's group message or at another member's message. It delivers group messages and notices that still hold, in the order of fictional time, and where the scene moved and how the time changed. | §7.2, §9.1 |
| `C03-34`, scene tools | Say, attempt and whisper work at once while she is with the player. | They are refused while a group message to her is unanswered: the group tool comes first. | §5.2, §9.2 |
| `C03-34`, DM tool | It is refused while she is with the player. | Still refused. A DM that reached her before she was brought in is in her context, and she may react to it in the scene. The DM tool tells her that the player's character is with her, and nothing is counted as "no reply". | §5.2, §7.6 |
| `C03-34`, group tool | It waits until the player has read the last item delivered to her. | It goes out when the player has been shown every piece of scene text in her context. An open call of the Narrator does not hold it. | §5.2, §9.7 |
| `C03-34`, task tool | It is refused while she is with the player, with a reminder to use attempt. | Each event tool is named for the place it belongs to. The group event tool works for her under the hold. What is arranged face to face still goes through attempt and the Narrator. | §5.2, §7.5, §9.9 |
| `C03-34`, tools she does not have | The selfie tool is open; posting to the Feed is "perhaps V2". | The selfie tool is V1.5, and so is the whole Feed. Tools that change a fact of the world are made for the Narrator. | §5.4, §5.5 |
| `C03-37` | All four lines count what the player has read. | The forced lines count the context that is really sent, for a character too; the warning lines count what was read. A forced compaction starts only when the player has finished reading. | §12.1, §12.2 |
| `C03-39` | At every exit the player chooses "compact and leave" or "leave directly". | "Compact and leave" comes back in V1.5, so V1 has no choice at the exit and no quit reflection. A closed tab is seen through the closed connection; after about **30** seconds the engine stops generating and pauses the world. A call that waits for the reader is dropped at every exit. | §13.1, §13.2, §13.3, §9.10 |
| `C03-40` | Only the player's input or press in the scene interrupts. A notice that had fired is sent again at once. | The player's group message can cut too, and so can the player's accepting a proposal in a group. Her own line after the player's group message takes the place of the sentence on screen. A notice that was cut comes again with her next run. A group message of hers that went out stays in her context. | §8.4, §8.5, §9.3, §9.4 |
| `C03-41` | A run has at most 50 tool calls; what happens at 50 was open. | Beyond 50, a call that is not an answer is refused with a suggestion, and three refusals in a row end the run. A look-up limit of **25** is added. A step that the engine stopped counts for no limit. | §6.7 |
| `C03-42`, what starts a run | A notice starts a run of a character who is with the player, and messages to her wait for her leave. The Narrator and a character generate side by side. | Three things start her run, and a notice is none of them. Another member's message starts it only when the Narrator has no open round, and such a run ends when a run of the Narrator starts. | §6.2, §7.7, §9.1, §9.6, §9.8 |
| `C03-42`, her output | Her speech and attempts reach the Narrator as notices behind its latest tool call. | Her answer to a call is the call's result. A line that she says on her own wakes the Narrator at once; a second one interrupts it. | §7.3, §9.4 |
| `C03-43` | DMs and group messages to her wait until her leave and are handed over one after another. | Only the player's DM waits. After her leave reflection everything that waited comes together, each item with its true time, and she chooses whom to answer first. | §7.6, §10.3 |
| `C03-44` | The number is 10. A "no reply" that the engine records counts. Check-ins do not count. | The number is **20**. The engine never records a "no reply" by itself. In a group, while she is with the player, "no reply" is neither counted nor refused. "Send nothing" on a check-in has a limit of its own, **10**. | §6.6, §9.2 |
| `C03-45` | A notice to a character who is with the player starts a run. Check-ins stay held, and a meeting from her own scene reaches her as a notice at her leave. | A notice starts no run of hers. With its reason gone it is not delivered; if it still holds it comes with her next run, at the latest before her leave reflection. Check-ins skip her. The meeting is in her task list. | §7.7, §7.5, §10.2 |
| `C03-46` | A whisper works at once while she is with the player. | A whisper is a scene tool, so the group tool comes first for it too. It is also what she uses in place of a DM. | §7.4, §9.2 |
| `C03-47` | Her group message goes out when the player has read the last item delivered to her. Replies to it wait for her leave. The full telling is in C04. | The hold has a narrower condition (see `C03-34`, group tool). Replies reach her while she is with the player, and the group's round waits for her answer. The full telling is §9.7. | §9.7 |
| `C03-48`, check-ins and the reminder | A check-in requires nothing. If she ignores the reminder, the engine records a "no reply" for her. | A check-in requires a tool call, which may say "send nothing". A missing answer gets one reminder and one more try; then the run stops and the player sees the real error. | §6.4, §6.5 |
| `C03-48`, the Narrator's call | Say with "not speaking" answers it. After an ignored reminder the call returns "she did not answer". | A tool call is always required and may carry the silent value. The Narrator receives the true result. | §6.4, §7.3 |
| `C03-48`, groups | A group message requires an answer with the group tool. | She owes one call of the group tool for each group. After the player's new message in a group she answers that group once. | §6.4, §9.2 |
| `C03-49` | Two calls wait for the reader. The wait ends at the press on the last sentence. A quit with "compact and leave" makes the call void. | Her group event call is a third. The wait ends when the last sentence is shown: a sentence is read when its first letter is on screen. | §8.1, §8.3 |
| `C03-49`, case A | Mia's reminder starts the run. What a decline of the `set_scene` does was open. | A reminder starts no run of hers, so the case arises in a run of a call that is still going. On a decline her line goes through, behind the declined change. | §8.6 |
| `C03-50` | Three refusals for a tool used in the wrong place end the run. | Three refusals of any kind in a row within one run end it. One setting holds the number. | §5.3 |
| `C03-52` | A leave reflection, a quit reflection and a reflection at the forced line must finish. | No quit reflection exists in V1. The notice with retry or rewind appears when she is called; a call by the Scheduler and the player's DM count as calls. A failed background reflection gets one silent retry and is then cancelled. A run that is still going when her leave takes effect finishes on the old context. | §12.7, §10.4 |
| Open question 21 of v4 | Is the selfie tool in V1? | V1.5. | §5.4 |
| Open question 22 of v4 | What happens at 50 tool calls? | A refusal with a suggestion; three refusals in a row end the run. | §6.7 |
| Open question 23 of v4 | Case A when the player declines the change. | Her line goes through, behind the declined change. | §8.6 |
| Open question 24 of v4 | A run that is still going when her leave takes effect. | It finishes on the old context, and no run starts until the reflection is written. | §10.2 |
| Open question 25 of v4 | A quit reflection that an unplanned exit cuts short. | Not a case of V1. | §13 |
| `SP59-C5` | Not told. | "She still owes an answer" is worked out from the record each time and never stored. The engine checks it when a world opens and after a forced compaction. | §9.10 |
| `SP59-C7` | Not told. | Her line in a run that the player's group message started appears at once, in the place of the sentence on screen, and is read at that moment. | §9.4 |
| `D89-13.32` | Not told. | Her spoken line in a run that another member's message started waits in line and cuts nothing. Her answer to a call of the Narrator is not valid until it is shown. | §9.6, §7.3 |
| `D89-13.32`, proposals | A member who is with the player was left out of a meeting proposed in a group. | A proposal calls on her like a group message. The player's accepting counts like the player's message there. For her the proposal expires after **2** fictional hours. Members cancel an event when every character who takes part calls the cancel tool. | §9.9 |
| `D89-13.27` | Not told. | A consent window that is open when the player's group message cuts goes away: the jump or move is not made, and the scene falls back to the last text box. After a jump or move that keeps her with the player she answers a waiting message then; after one that separates them she answers after her leave reflection. | §9.3, §9.6 |
| `D89-13.29` | The hint on a waiting DM was a text of C04. | The hint stays, as the one place where the interface says a rule in words; the owner writes it. The walk-through at cold boot explains why no DM is needed while together. | §7.6 |
| `SP59-A9` | Not told. | After a cut by the player's group message the Narrator is stopped. The next-sentence button starts it, and a character's own line wakes it. | §9.5 |
| `SP59-A16` | Not told. | The scene has a history. A notification says who said what in the scene. A typing bubble shows for a member whose answer is owed. The scene shows her using her phone while her group call runs or is held. | §8.1, §9.4, §9.6, §9.7 |
| `SP59-A18` | Two calls take effect when read. | The list is closed for V1: `set_scene`, the tools that move time, the Narrator's task registration, a functional character's tool that changes a fact, a plugin's tool that changes a fact, and her group message and group event call. | §8.3, §5.5 |
| `SP59-C21` | Not told. | Her skill text says: silence has its own weight; she texts less while she is with someone; she answers a group message in the group; she finishes what she wants to say in one tool call. | §6.4, §9.2, §9.4 |
| `C03-56` `C04-D1` `C04-D3` | The player's group message went to the members who were not with the player. A member who was with the player got it after her leave. | It reaches a member who is with the player at once and cancels the step she is writing. | §9.3 |
| `C03-47` `C04-D9` | The player telling her in the scene to answer in the group was not told as a case of its own. | The Narrator calls her, and she makes the group call in that run, under the hold. | §9.9 |
| `D89-13.42` `D89-13.43` | Not told. | A message of another member that arrives while the player has unread scene text reaches the members at once and is not shown to the player yet; the group shows no typing bubble for her answer meanwhile. It appears with its true time when the player has read on, and at the latest when the player interrupts, she leaves, the scene ends or the world is opened again. Nothing about it is stored: the engine reads it from the record. | §9.6, §9.7, §9.10 |

### B2 — What was given up

| What was given up | What holds instead | Why, in a few words |
|---|---|---|
| A group message to a character who is with the player waits until her leave | It reaches her at the table. | Group messages may become part of the story, and she can react to them. |
| A notice starts a run of a character who is with the player | The Narrator's call, the player's group message or another member's message starts it. | A notice exists because she may forget; it tells her little that the entry and the time do not. |
| A notice that was cut is sent again at once (part 12) | It comes with her next run. | The same reason. |
| Check-ins are held while she is with the player and judged again at her leave | The Scheduler skips her. | A check-in is valid only while she is elsewhere. |
| A check-in requires nothing | It requires a tool call, which may say "send nothing". | Staying silent is always a tool call, and a required call points to a reason. |
| The engine records a "no reply" for her when she ignores the reminder | One reminder, one more try, then the real error. | The player sees what really went wrong. |
| The no-reply number 10 | **20**. | The owner's number. |
| Check-ins do not count as silence | "Send nothing" has a limit of its own, **10**. | The owner: a limit of its own kind. |
| Only refusals for a tool in the wrong place end a run | Three refusals of any kind in a row. | One setting for all refusals. |
| A run that reaches 50 tool calls is ended at once (v4's recommendation) | Further calls are refused with a suggestion; three refusals end it. | She gets the chance to answer. |
| Waiting messages are handed over one after another at her leave | Everything comes together. | She decides whom to answer first, and the engine clears the queue once. |
| A meeting from her own scene reaches her as a notice at her leave | It is in her task list. | It is in her context already. |
| The Narrator and her run side by side, for a run that a member's message started | Her run ends when a run of the Narrator starts. | The owner's choice; it avoids collisions with compaction and rewind. |
| Her lines reach the Narrator as notices behind its latest tool call | Her answer is the call's result; a line of her own wakes the Narrator, a second one interrupts it. | She finishes in one call and keeps the freedom to call again. |
| All four lines count what the player has read | The forced lines count what is really sent. | The context that is really sent is what meets the model's window. |
| "Compact and leave", the quit reflection, the choice at every exit with its recommendation, the cache check, auto-choose, the price reminder; and with them v3's notice at the first quit | V1 keeps the cold start and the manual compaction. | The owner moved it to V1.5. |
| A call that waits for the reader lives on through "leave directly" | Every exit drops it; the answer is owed again at the next open. | A stopped run leaves nothing behind, and what is owed is read from the record. |
| The end of the hold: "the last item delivered to her", and part 12's "an unanswered call of the Narrator holds her message" | Only scene text that the player has not been shown holds it. | With the older clause "group tool first" would stall inside a call. |
| Replies to her group message wait for her leave; she is left out of the group's rounds | They reach her at the table, and the round waits for her. | She answers while she is with the player. |
| One meeting tool that is refused at the table | Event tools named for their place; the group event tool works at the table. | The name tells the model which tool to call. |
| The selfie tool as an open point, and the Feed in V1 | Both V1.5. | The Feed shares the Scheduler's logic and can come back later. |
| Mia's reminder as the start of the run in the examples of case A and of her group message | A run of a call that is still going; a run that Ren's message started. | A notice starts no run of hers. |
| "Run first": a tool call runs at once and points at its result | "Takes effect when read" stays as written. | An interruption would have to recover every state that the call touched. |
| A plugin's value that changes ahead of the reader (the HP example) | It waits for the reader like every other fact. | The same reason; plugins make such tools for the Narrator. |
| The Narrator gets a way to bring in a character who is elsewhere | No such ability in V1. | Nobody can be made to be somewhere at will; communication is part of the play. |
| "Hold the delivery" of group messages until the player has no unread text (a specialist's proposal) | The player's group message is an interruption. | The scene is often not empty, so the messages would stay blocked. |
| Only the messages of the group the player wrote in are delivered with the player's message (a proposal) | She answers every group, one call for each. | The owner: she has to reply to everything. |
| The plain mark as the only sign that she spoke (a proposal) | Her line is shown and read at once, with a notification. | The player must see her interruption wherever the player is. |
| A separate "continue" button for the stopped Narrator | The next-sentence button. | One control in the place of the reveal key. |
| A late join with one line in the group's history (a reading) | The player may accept before she has answered; her answer is taken for **2** fictional hours. | The owner's decision. |
| The speaking mark | Not built in V1. | Accepted as a trade-off. |
| Telling the Narrator that the player was on the phone | Not in V1. | The owner dropped it for V1. |
| A mail item that waits and is judged again at the clerk's leave (a proposal) | It is cancelled, and she gets a reminder with the real reason. | The owner's decision. |
| Another member's message reaches her when she is next called (a decision of part 12) | It starts her run when the Narrator has no open round. | — |
| Scheduler items that would move her, the presence refresh for example, stay held while she is with the player (a reading) | They are skipped. Her leave reflection sets her place. | A character who is with the player cannot be moved by the Scheduler. |
| §8.6, "She wants to speak while her leaving is still unread": her scene call waits while a `set_scene` that removes her is unread (case A) | The case cannot arise. §8.6 keeps one guard row and points to §8.4. | The Narrator's call returns only when her run has ended (D89 part 15, first message). |

#### Retired on 2026-11-18: §8.6 as it stood in v6

The body of §8.6 "She wants to speak while her leaving is still unread" from `C03-characters.v6.md`, unchanged: answer, outcomes, picture, steps, rules, edges and closing lines. It is history and holds no rule of today.

When the Narrator has already written her leaving and you have not read that far, her next scene call waits until you get there, because whether she can still speak depends on it.

| When | What happens to her waiting line |
|---|---|
| You read on to the `set_scene` | Her leave takes effect. Her call is refused, with the cause: the change in which she left. You never see the line. |
| You interrupt before you reach it | The `set_scene` was never made, and her waiting call is void. She is still with you. |
| You read up to the change and decline it | She stays, and her line goes through, behind the declined change. |

| Sentence | 1 | 2 | 3 | 4: the Narrator calls Mia, she says "One moment." | 5 | 6 | `set_scene`: Mia leaves | Her second line: Mia says "I have to go." |
|---|---|---|---|---|---|---|---|---|
| Written | ● | ● | ● | ● | ● | ● | waits for you to read | held |
| Shown to you | ● | ● | ● | | | | | |
| If you read on to the `set_scene` | ● | ● | ● | ● | ● | ● | ● | refused |
| If you interrupt at 3 instead | ● | ● | ● | cut | cut | cut | never made | void |
| If you read on and decline the change | ● | ● | ● | ● | ● | ● | declined | ● |

Heavy line after sentence 3: you have read to here.

1. **The Narrator** calls Mia at sentence 4.
   > Mia says: "One moment."
   Her run is still going after that answer.
2. **The Narrator** writes sentences 5 and 6, in which Mia gets up to go, and calls a `set_scene` that does not name her.
   Its run stands at that call. Mia is still with you.
3. **You** are at sentence 3.
4. **Mia**, still in the same run, calls say a second time.
   > Mia says: "I have to go."
   Whether she can still say it depends on the unread `set_scene`. Her call waits, and her run stands there.
5. **You** read on to the `set_scene`.
   Mia has left. Her call is refused and names the cause. She is elsewhere and can plan around that.
6. **You** interrupt at sentence 3 instead.
   > You say: "Wait!"
   Sentences 4 to 6, the `set_scene` and her waiting call are cut. She never left.

**The rules**

*What waits*

| What holds | Id |
|---|---|
| A tool call waits for the player only when its outcome depends on something unread. | `C03-49` |
| A scene tool that she calls while a `set_scene` that removes her is ahead of the player's reading position waits: say, attempt and whisper alike. | `C03-49` `C03-34` `reading` |
| Her run stands at that call. The result returns when the player has read up to the `set_scene`. | `C03-49` |
| The case arises only in a run of hers that is still going when the `set_scene` is written, which is a run that a call of the Narrator started. | `C03-49` |

*How it ends*

| What holds | Id |
|---|---|
| If the player reads up to the `set_scene`, she has left. Her call is refused with its real cause, the change in which she left, and the player never sees the line. | `C03-49` `C03-50` |
| If the player interrupts first, the unread sentences, the `set_scene` and her waiting call are cut. The `set_scene` was never made, and she is still present. | `C03-49` `C03-40` |
| If the player declines the change in its consent window, her waiting line goes through behind the declined change: she said it, and the player reads it. | `C03-49` `SP59-A15` `D89-13.45` |
| When the player refuses a tool call of the Narrator, the result tells the Narrator to go on from the current context and to stop soon for the player's turn, and to follow the player's instructions if there are any. The home of this rule is C02. | `D89-13.45` |

**Edges**

| If | Then | Id |
|---|---|---|
| After the interruption she says "I have to go." again | The line goes at once, as text that waits in line, and the Narrator decides what follows. | `C03-49` |
| The player quits while her call waits | The waiting call is dropped at the exit, like a held group call (→ §9.10). | `C03-49` `C03-39` `reading` |

**Not settled.** Since 2026-11-16 the Narrator's call returns only when her run has ended (→ §7.3). The case as the steps tell it, in which the Narrator writes her leaving while her answering run is still going, does not arise in that way any more. Whether any run of hers can still meet an unread `set_scene` that removes her is not said; the rule stays as the guard for it, and the picture stands as it was.

**Told elsewhere.** What the Narrator is told when you refuse one of its calls → C02. How she leaves, and what a declined change does to her leave → §10.1. The two kinds of refusal → §5 "One tool list, and where each tool works". A held group call, the idle pause and a quit → §9.7 and §9.10.

**History.** Changed since v4: a reminder starts no run of hers, so the case needs a run that is still going; what a declined change does to her line is settled. Changed 2026-11-16: only the "Not settled" line above.

### B3 — Readings

Every sentence of today's rules that is a reading and not the owner's own word, in the order of the chapters. "accepted" names the message in which the owner accepted it: an explicit yes, or a general yes after the reading was shown. "not yet shown" means that no such yes is on record. The readings listed in the chapters' own notes are in the table too. "None" in the third column means that no words of the owner stand behind the sentence; the decision or draft it rests on is named.

On 2026-11-15 (D89 13.45) the owner accepted that all readings stand as written; a row marked `not yet shown` was not put to the owner singly.

| # | The sentence | The owner's words it rests on | Chapter | Seen by the owner |
|---|---|---|---|---|
| 1 | "Event" means a planned meeting. What a reflection writes is a "memory entry"; EVENT stays as the code name. | 12.7 and 13.6: the owner says "event" for a meeting | §12.4, §14.1 | accepted (13.31: "Everything else you said above is okay") |
| 2 | The "by what" of a label comes from the world's own description of how people communicate. | Part 2, point 3 | §4.2 | not yet shown |
| 3 | A group message carries the same kind of hint as a DM. | Part 4, answer 2; 12.1 | §4.2 | not yet shown |
| 4 | Each item stays its own entry and ends with a short line in the world's words: where she is and who hears her. A run may hold items of several conversations. | Part 2, point 5 (told on 2026-11-06 for one conversation in each call, with no objection) | §4.2 | not yet shown |
| 5 | A notice that is sent again keeps the stamp of its firing. | 12.13 | §4.2, §7.7 | not yet shown |
| 6 | "Read by the player" applies to what stands in the reading order. Chat messages and notices are real events. | None (C04-A8) | §4.4 | not yet shown |
| 7 | An edit by the Game Master or an MCP agent rebuilds her context on her next call, like the player's edit. | Part 2, point 10 | §4.4 | not yet shown |
| 8 | A setting that only changes the engine's checks or a tool's results applies at once. | Part 2, point 6; part 10, second answer, item 14a | §5.1 | not yet shown |
| 9 | A whisper is refused while she is not with the player, like say. | Part 7, answer 1; part 8 | §5.2 | not yet shown |
| 10 | The "no reply" value of her DM tool works while she is with the player, so that a DM that reached her before she came in can be closed. | 11.p10 | §5.2, §7.6 | not yet shown |
| 11 | A DM that reached her before she was brought in is not counted as a "no reply" when she leaves it unanswered. | 11.p10 | §5.2, §7.6 | accepted (11.2nd: asked as "point 10 is not counted"; "Everything else is OK") |
| 13 | She has no tool to change a plugin's value: she attempts, and the Narrator calls the plugin's tool. | 12.2 | §5.5 | not yet shown |
| 14 | A call whose effect waits while the run goes on is not part of V1; it is decided after real play. | 12.1 | §5.5 | not yet shown (told on that date; no answer on record) |
| 15 | Her group event call follows the same hold as her group message. | 12.11, point 4 | §5.5, §9.9 | accepted (12.12: "Everything else is OK") |
| 16 | No tool ends a run: the tool loop replaces the single reply tool that ended the turn. | Part 7 | §6.1 | accepted (part 10, fifth answer: explained, and not objected to) |
| 17 | A reflection is a run with must-call tools of its own; "what must be answered" does not apply to it. | None (C03-41) | §6.1 | not yet shown |
| 18 | An item that arrives after her last step starts a run of its own. | 13.18: "If you don't have the tool call result, we're going to trigger the character once more" | §6.3 | accepted (13.20, after the explanation of 13.19) |
| 19 | A message that arrives while she is running enters after her tool call or after she has finished. "Everything together" is for what waited at her leave. | Part 10, second answer, item 4; 11.p11 | §6.3, §10.3 | not yet shown |
| 20 | A run that only a notice started may end with no tool call. | Part 9, item 2 | §6.4 | accepted (11.2nd, point 5) |
| 21 | A whisper is an answer to the Narrator's call. | Part 7, answer 4; part 9, item 2 | §6.4 | not yet shown |
| 22 | The setting "characters must write when asked" is not needed for check-ins any more. | 11.p22 | §6.4 | not yet shown |
| 23 | The reminder for a missing answer names the conversation in the world's own words. | None (C04-B17) | §6.5 | not yet shown |
| 24 | If her run stops while a call of the Narrator is unanswered, the call returns and says that she did not answer. | 11.p24: the engine gives the real result to the Narrator | §6.5 | not yet shown |
| 25 | At the limit of silences, a run that still sends nothing gets the reminder, one more try, then the real error. | 11.p7 | §6.5, §6.6 | not yet shown |
| 26 | The number 20 is the one number of silences in a row for the scene, for each DM and for each group. | Part 9, item 1; 11.2nd, point 6 | §6.6 | not yet shown |
| 27 | The count of silences is worked out from the record, never from what her context holds. | Part 6 (the number is computed on the spot); 13.11, point 2 | §6.6, §9.2 | not yet shown |
| 28 | In a group, one is added for each call that she answers with "no reply", not for each message. | None (C04-F4) | §6.6 | accepted (13.45) |
| 29 | The count of check-ins is separate from the count of a DM and works the same way: after ten "send nothing" in a row the engine tells her and refuses the next. | 13.31 | §6.6 | not yet shown |
| 30 | Look-ups are counted within one run. | 11.p6 | §6.7 | not yet shown |
| 31 | After the stop button for one character, later notices and messages still reach her and start runs. What was stopped does not start again by itself. | 11.p13: "reminders still got sent to characters" | §6.8 | accepted (13.45) |
| 32 | When the player comes to a meeting place, the character who waits there and the Narrator receive the context of the meeting: its reason, place and time. | 11.p23 | §7.1 | not yet shown |
| 33 | At a call of the Narrator she receives everything inside her horizon up to the call, read by the player or not. | Part 2, point 13; 13.6 | §7.2, §9.1 | not yet shown |
| 34 | The whisper is a tool of its own, not a field on say. | Part 8 | §7.4 | not yet shown |
| 36 | The text that she sees about a whisper does not tell her that the Narrator sees it. | Part 9 | §7.4 | not yet shown |
| 37 | A DM that has not been delivered when she is brought in waits like one sent while she is with the player. | Part 5 | §7.6 | not yet shown |
| 38 | A message that is sent during her leave reflection waits behind the older ones. | 11.p12: queued items carry their time and arrive in the right order | §7.6, §10.2 | accepted (11.p12, the owner's own words) |
| 39 | A notice that still holds comes along with her next run: the Narrator's call, a group message, or her leave. | 13.3; 13.4; 13.5 | §7.7, §9.1 | accepted (13.31: "Yes"; 13.32, point 3) |
| 40 | For a check-in, "skipped" takes the place of "held and judged again at her leave". | 11.p22 | §7.7 | accepted (13.31) |
| 42 | The Narrator's prompt says to call a character before describing how she behaves. | Part 2, point 15 | §7.8 | not yet shown |
| 43 | Her group messages do not reach the Narrator; only her scene tools do. | Part 2, point 15; 12.6 | §7.8 | accepted (12.7: "Everything else from your answer is OK") |
| 44 | Shown counts as read also while the chat panel covers the scene. | 12.6 | §8.1 | accepted (13.28: put in a list with "tell me only if one is wrong"; no objection) |
| 45 | An attempt whose narration was not shown did not happen. | 12.6 | §8.4, §9.3 | accepted (13.28, as row 44) |
| 46 | A DM, or a message into a group with nobody present, cuts nothing. | 12.6 | §8.4, §9.3 | accepted (12.7) |
| 47 | A call that is still in flight counts as something to cut. | 12.11, point 2 | §8.4, §9.3 | accepted (12.12) |
| 48 | A notice in the part of her context that the cut leaves stays delivered and is not sent again. | 12.6 | §8.5 | not yet shown |
| 49 | A scene tool that she calls while a `set_scene` that removes her is unread waits for the reader (case A). | Part 9, third answer, point 1 | §8.6 | not yet shown |
| 50 | In case A the refused call shows its cause: the change in which she left. | Part 9, third answer, point 5 | §8.6 | not yet shown |
| 52 | "Group tool first" covers every group message that reaches her while she is with the player, the player's and another member's. | 12.16; 13.8 | §9.2 | accepted (13.8: "one and the same rule everywhere") |
| 53 | Inside a call of the Narrator her spoken answer comes after her group answer. The few seconds of waiting are accepted in V1. | 13.8, with "worse" read as "worth" | §9.2 | not yet shown |
| 54 | When the player's group message comes, the step that she is writing is cancelled, and she then receives everything that waits, in the order of fictional time. | 13.18 | §9.3 | accepted (13.20, after the explanation of 13.19) |
| 55 | Auto-play stays stopped after an interruption until the player's next press. | 12.7, point 2 | §9.3 | accepted (13.28, as row 44) |
| 56 | The player's group message shows one tick while her reflection is being written, and the scene is cut as usual. | None | §9.3 | accepted (13.28, as row 44) |
| 57 | Her interruption is a line that she says or whispers in a run that the player's group message started. | 13.4; 13.9 | §9.4 | accepted (13.10; 13.32, points 1 and 4) |
| 58 | "A second scene call" is a second line of the same character, or a line of another character who is present. | 13.11, point 4 | §9.4 | not yet shown |
| 59 | With the chat panel open, her line stands in the scene's text box when the player comes back. | 13.9 | §9.4 | accepted (13.10) |
| 61 | For a whisper as her interruption, the notification shows what the scene shows to the player. | 13.17 | §9.4 | not yet shown |
| 62 | After a cut by the player's group message the engine does not start the Narrator again by itself. | 12.6 | §9.5 | accepted (12.7, point 3, with the owner's addition that a character's line wakes it) |
| 63 | The cancelled call is removed from the Narrator's context by the cut, so the Narrator calls her again. | 13.13 | §9.5 | not yet shown |
| 64 | An unread `set_scene` that brings her in keeps the meeting undecided: read means met. | 13.15 | §9.5 | not yet shown |
| 65 | Another member's message demands her action and brings her up, like the player's. | 13.4; 13.20 | §9.6 | accepted (13.20; 13.26) |
| 66 | If the Narrator has an input waiting at the end of its round, the Narrator goes first, and a waiting group message keeps waiting. | 13.26 | §9.6 | accepted (13.31) |
| 67 | A group's round waits for her from the moment the message arrives, not only once her answer is held. | 13.21; 13.26 | §9.6 | accepted (13.31) |
| 68 | The typing bubble shows as long as she owes the answer: the message waits, she writes, or her answer is held. It is worked out from the same record as "still owed". | 13.26 | §9.6 | not yet shown |
| 69 | Her own lines that the player has not been shown count as unshown text for the hold. | 12.1; 13.10 | §9.7 | accepted (13.45) |
| 70 | The hold can occur in two places: inside a call of the Narrator, and in a run that another member's message started while the player has unread text. | 13.20 | §9.7 | not yet shown |
| 71 | Her held message stays held through the idle pause. | 12.1; 12.9 | §9.7 | not yet shown (told at 12.1; no yes on record) |
| 72 | The status of her tool call is shown in V1. The picture of her using her phone is in V1 if it costs little, otherwise V1.5. | 13.28 | §9.7 | accepted (13.29: "yes that is what i mean") |
| 73 | "Group tool first" covers a proposal in a group. | 13.32, point 2 | §9.9 | not yet shown |
| 74 | She can join late only inside the 2 fictional hours; after them the proposal is closed for her. | 13.32, point 2 | §9.9 | not yet shown |
| 75 | A call that waits for the reader is dropped at every exit, whichever tool. The answer is owed again at the next open, and she writes it anew. | 13.25, the three rules. Said for her held group answer; the chapters extend it to her waiting scene call and her group event call. | §9.10, §8.6, §13.3 | accepted (13.45) |
| 76 | In V1 only a leave reflection and a reflection at the forced line must finish. | 11.1st, after point 20; 11.2nd | §10.4, §12.7 | accepted (11.2nd: "compact and leave" leaves V1) |
| 77 | After an unplanned exit the engine retries an unfinished leave reflection by itself at the next open. | Part 10, second answer | §10.4, §12.7, §13.2 | not yet shown |
| 78 | The rewind that is offered after a failed reflection is an ordinary rewind target, a story time plus a place in the record, and not a second kind. | Part 10, first answer (item 10) and second answer | §10.4, §12.7 | not yet shown |
| 79 | If a `set_scene` that brings her back is already waiting, she comes in first, and the messages that waited wait for her next leave. | Part 5; part 2, point 22 | §10.5, §7.6 | accepted (13.45) |
| 80 | Notices that waited during her leave reflection reach her with her next run when she is brought back first. | None | §10.5 | not yet shown |
| 81 | With the personality lock on, a reflection runs as usual and leaves only the personality as it is. | None (C03-05) | §11.2 | not yet shown |
| 82 | A promise with a time and no registered meeting is treated like a promise without a time. | None (C03-06) | §11.3 | not yet shown |
| 83 | A character's own forced line counts what is really sent, like the Narrator's. | 11.p3 | §12.1 | accepted (13.31) |
| 84 | A line counts what the player has read plus the tool calls that belong to that part. | Part 9, third answer, point 2 | §12.1 | not yet shown |
| 85 | The engine keeps a line below the model's window minus the fixed part and room for the reply, worked out when the model is configured. | Part 10, first answer, item 16 | §12.1 | not yet shown |
| 86 | The lines in a scene are set so that the Narrator normally reaches its own line first. If a character gets there first, she starts a background compaction of the scene, only her own call waits, and she switches early. | Part 2, point 23 | §12.1 | not yet shown |
| 87 | A forced compaction holds no unread content. If the player interrupts while reading on, the count is worked out again, and the compaction runs only if the line is still met. | 11.p3 | §12.2, §9.10 | not yet shown |
| 88 | In a forced compaction of the scene the characters who are present reflect, as in a background one. | None (C03-07, C03-13) | §12.2 | not yet shown |
| 89 | A character who reflects outside a scene changes context at her next run after the reflection is written. | Part 10, second answer, Q15 | §12.2 | not yet shown |
| 90 | A message counts as reflected when it lies in the range of a reflection of hers. One that has not been delivered to her does not. | Part 2, points 2 and 9 | §12.3 | not yet shown |
| 91 | Every reflection keeps the step on her personality, chat reflections too. | Part 2, point 27 | §12.4 | not yet shown |
| 92 | The memory entry tool is must-call whenever the reflection shortens her context. | Part 2, point 29 | §12.4 | not yet shown |
| 93 | The world files are each place the player passed, the "what everybody knows" document and the player's appearance. The Narrator's compaction updates them. | Part 7: each compaction updates the memory and world files | §12.4 | not yet shown |
| 94 | After a reflection her context holds the fixed part with the new memory and entries, the full list of open tasks, her last x tool calls with what lies between them, and what was delivered after the start. Labels stay, earlier entries stay, thinking is not kept. | Part 2, points 24 to 26; part 10, items 6 and 13 | §12.5 | not yet shown |
| 95 | A failed background reflection gets one silent retry before it is cancelled. | 11.p2 | §12.7 | accepted (11.1st: "Everything else is OK / OK with your pick") |
| 96 | A quit is not a leave: the characters are still present at the next entry, and a DM that waits for one of them keeps waiting. | Part 5 | §13.1, §13.3, §7.6 | accepted (13.45) |
| 97 | Exit to the main menu and exit to the desktop work the same. If the program is gone, nothing runs. | Part 2, point 35 | §13.1 | not yet shown |
| 98 | A reflection that is already running when the tab is closed finishes first. | None (C03-39) | §13.2 | not yet shown |
| 99 | If the player opens the tab again inside the 30 seconds, nothing was stopped. | 11.2nd: the closed tab, "after a short wait" | §13.2 | not yet shown |
| 100 | Unread scene text stays written and unread through "leave directly". | Part 9 (2026-11-12), second answer | §13.3 | accepted (13.45) |
| 101 | The cold start means that each model reads its whole context again. | 11.1st, after point 20: "keep the coldboot cost" | §13.3 | not yet shown |
| 102 | Marks for "read" and "unread" on what she looks up are not needed. | Part 10, third answer, item 21a | §14.1 | not yet shown |
| 103 | "She writes, in order, where what happened" is the index line of her memory entries. | None (C03-15) | §14.2 | not yet shown |
| 104 | The wording that she sees when she asks for a place stays in the world's own words. | Part 9 (the character's prompt); part 2, point 4 | §14.3 | not yet shown |
| 105 | No check of the engine enforces that her usual places are plausible. | None (C03-19, C03-21) | §15.3 | not yet shown |
| 106 | A rewind to a point after her name was registered and before her first leave leaves her known and not a contact. | None (C03-23, C03-25) | §16.1 | not yet shown |
| 107 | A whisper that the player has read registers a name like a spoken line. | None (C03-46) | §16.4, §7.4 | accepted (13.45) |
| 108 | The order of the checks before a name is registered. With her auto-reveal switch off, the Narrator gets no hint. | None (C03-23, C03-24) | §16.4 | not yet shown |
| 109 | A character who left while unknown becomes a contact at her first leave as a known character. | None (C03-25) | §16.6 | accepted (13.45) |
| 110 | A functional character has not "appeared" while the `set_scene` that brings her in is unread. | None (C03-26) | §17.1 | not yet shown |
| 111 | A mail that falls due between her leave and the end of her leave reflection waits until the reflection is written. | 11.p15; 11.p21 | §17.3 | not yet shown |
| 112 | The Narrator cancels a disable that waits for its re-check if the story has shown her alive in the meantime. | None (C03-29); an example in a first view | §19.1 | not yet shown |
| 113 | A disabled functional character's mail item fires, is judged and skipped, like her other tasks. | None (C03-29) | §19.3 | not yet shown |
| 114 | Telling the Narrator that the player was on the phone is a candidate for V1.5. | 12.12: "we might update this in the future" | S3 | not yet shown (the record marks it "still unconfirmed") |
| 115 | The player's own group message crosses a message that was not shown yet: it is an interruption as before, and the messages that were not shown appear above it. | 13.42 | §9.3 | not yet shown |
| 116 | A message of another member that arrives in an open round while text is unshown waits for her, is not shown to the player, and has no typing bubble. | 13.42 | §9.6 | not yet shown |
| 117 | Her spoken line that waits in line is unshown text: a further message of another member is not shown to the player while it waits. | 13.42 | §9.6 | not yet shown |
| 118 | The unread mark and the notification fire when the message appears, not when it was sent. | 13.42 | §9.7 | not yet shown |
| 119 | "Not yet shown to the player" is never stored. | 13.43 | §9.7 | not yet shown |
| 120 | The list of the moments at which a message that was not shown appears. | 13.43 | §9.7 | not yet shown |
| 121 | The group shows no typing bubble for her answer while the message is kept from the player's view; the picture of her on her phone stays. | 13.42 | §9.7 | not yet shown |
| 122 | The typing bubble stays for a member who is not with the player and has been called. | 13.43 | §9.7 | not yet shown |
| 123 | No character ever sees a typing bubble, and none is called because of one. | 13.43 | §9.7 | not yet shown |
| 124 | A message that arrived when nothing was unshown stays shown when text is written after it. | 13.42 | §9.7 | not yet shown |
| 125 | What a quit, a rewind or a restart does while a message is kept from the player's view. | 13.43 | §9.7 | not yet shown |
| 126 | Whether a message is kept from the player's view is worked out from the record. | 13.43 | §9.10 | not yet shown |
| 127 | The engine shows such messages when a world opens and when a forced compaction has finished. | 13.43 | §9.10 | not yet shown |

Rows 115 to 127 were added when the parts were joined. They are the rows of chapter 9 that carry `D89-13.42` or `D89-13.43` together with `reading`; the sentences are short forms, and the rule rows of §9.3, §9.6, §9.7 and §9.10 have the exact words.

Readings of the first version of chapter 9 that the owner's decisions of 2026-11-15 have settled. They are no readings any more.

| The sentence of the first version | What became of it | Chapter |
|---|---|---|
| The run is her own until a call of the Narrator enters it. | Confirmed. | §9.4 |
| Inside a call of the Narrator her line is ordinary content written ahead. | Confirmed for a run that the player's group message started: her answer to the call is not valid until the player has read up to it. | §9.4 |
| A held join that goes out after the player accepted joins late, with one line in the group's history. | Replaced: the player may accept before she has answered, and her answer is taken for **2** fictional hours. | §9.9 |
| An outcome notice that still holds reaches her with her next run. | Confirmed. | §9.9 |
| A compaction that starts while a message waits for her does not make the message wait. | Settled: the compaction does not contain the message, because it was not delivered to her. She gets it afterwards as usual. | §9.10 |

— notes, not part of the chapter —

## Notes
#### For C02, C05 and C07, from 2026-11-16

Written at the merge of D89 part 14 and the owner's comments into v6 (SP78). What belongs to other components stands here in full, so that it is not lost; the chapters above carry only a pointer or a short row. The story files `C03-story.v1*.md`, the backup tables B1 to B3 and the research items were not changed and still tell the state of v5.

| For | What was decided | Source | Where C03 points to it |
|---|---|---|---|
| C02 | The Narrator's notice of a missed meeting carries the real tool-call reason and a guide: this is a reminder; it may continue the scene normally; the information may help its story planning. | `D89-14.6` | — |
| C02 | The Narrator registers an event only when every character in it is 100% sure. Its skill text says: when an event is 100% determined, call the tool immediately. | `D89-14.7` | §7.5 |
| C02, C05 | The Narrator's event call is refused for a character who is no longer in the scene (it let her leave and calls afterwards); the refusal tells it to register the event with those of the current scene. Reading on record: the engine checks presence only; whether she agreed is the Narrator's judgement. | `D89-14.7` | §7.5 |
| C02 | A `character_turn` returns when the character's run has ended, with all her scene calls in order, as far as the Narrator's horizon holds them. The same holds for a run of her own: her lines reach the Narrator, and wake it, when that run has ended. | `D89-14.13` | §7.3, §9.4 |
| C02 | The result of a `character_turn` never returns empty: the "not speaking" field tells the Narrator that she is not replying, in the language the player plays in. | `D89-14.c` (comment 2) | §6.4, §7.3 |
| C02 | A Narrator that her line woke may go on writing sentences while things happen in the group in parallel. | `D89-14.14` | §9.4 |
| C05 | No reminder before the time of an event for characters. | `D89-14.6` | §7.7 |
| C05 | A character's notice carries the real reason. Reading on record: it says in in-world words which meeting, that its time has passed and that the two did not meet, also when it reaches her late with her next run. | `D89-14.6` | §7.7 |
| C05 | The notice of an event goes back to where the event was registered, known from who called the event tool: the group chat, or the person who registered it; when the Narrator registered it, to each character individually. Reading on record: this holds for every registered event, meetings with the player included; for an event registered in a group the notice is a group item that every member receives. | `D89-14.6` | — |
| C05 | An event between characters without the player arises only in a group (a member's call) or in a scene (the Narrator's call): characters cannot DM or whisper each other in V1. | `D89-14.7` `D89-14.8` | §7.5 |
| C05 | For a planned event she receives the notice, and the Scheduler moves her. | `D89-14.c` (comment 3) | §6.4, §7.7 |
| C05, the character's skill text | Inside a scene she does not register events; that is handled for her and sent to her later. In a DM and in a group she has to propose or accept with the tool, so that the others on the communication device can see it. | `D89-14.8` | §7.5 |
| C05, the character's skill text | Always call the event tool when the player wants to come to her, also when it is for right now; every plan to meet goes through the tool. The player then has the button to go there. | `D89-14.9` | §7.1 |
| C05 | A player who goes to a character without telling her has no claim that she is still there. | `D89-14.10` | §7.1 |
| C05, C07 | The owner's fallback, not in V1: when the player asks and she looks her place up with the tool, the engine reads the result and freezes her place for 2 virtual hours (a setting); the Scheduler does not move her in that time, and may move her when the timer ends. | `D89-14.9` `D89-14.10` | §7.1, sheet S3 |
| C07 | The same check holds for a "character event" that the map shows with her picture: the place on the map must be her real place, so it has to be checked whether she can be moved there or is there. The earlier rules on this stand where they do not conflict. | `D89-14.9` | — |
| The character's skill text | She is encouraged to finish her words and actions in one tool call inside the scene, and to answer a group in one call without calling other tools; she may go on discussing later, or not. | `D89-14.13` `D89-14.c` (comment 5) | §6.7, §7.3, §9.2 |
| The character's skill text | The lines on searching: was it told to you earlier; search if it is important; say that you forget if it is not; go on if it matters for your goal; a search that keeps bringing nothing likely means that you never knew it; you may participate to find out. | `D89-14.c` (comment 6) | §6.7 |
| C12 | The refusal at a limit of a run is the result of the refused call and tells her to go on and to stop using that tool. A tool call is valid only once it is complete. | `D89-14.c` (comments 7 and 8) | §5.3, §6.7, §6.8 |
| C02 | Added 2026-11-18 (SP80). The Narrator's event call takes only characters who are in the scene at the call. A meeting with someone who is elsewhere goes through a DM or a group, where she calls the event tool herself. This is the answer on record to the owner's question, from `D89-14.7`. | `D89-15.1` `reading` | §7.5 |
| C02 | Added 2026-11-18. A call of the tool for say and attempt with every field empty is refused with the reason, so `character_turn` never returns empty. | `D89-15.1` | §6.4, §7.3 |
| C02 | Added 2026-11-18. §8.6 is retired: no run of a character is still going when the Narrator writes her leaving. Its pointer to a row of C02 on a declined `set_scene` went to the backup with it. | `D89-15.1` | §8.6, B2 |
| C05 | Added 2026-11-18. An event that the Narrator registered at her table appears in her list of open tasks when she leaves. She is asked to update her entries of coming tasks, and the engine calls her about it. No notice is sent. | `D89-15.1` | §7.5 |
| C05, C11 | Added 2026-11-18. The refusal at the limit of silences is a setting and can be switched off. | `D89-15.1` | §6.6 |
| The character's skill text | Added 2026-11-18. In a group she finishes her answer in one message, which may be short. She is encouraged to take part in the talk and to learn from the others. | `D89-15.1` | §6.7, §9.2 |
| C12 | Added 2026-11-18. The DM tool's refusal at the table gives the true, objective reason. The player's second message interrupts a character whose answer is not out: complete tool calls stay with their results, and the call she is writing is cut. | `D89-15.1` | §5.2, §6.3 |
