# C04 — Chat

How you and the characters talk by message: DMs, groups, ticks, rounds, check-ins, meetings agreed by message, and the mail of institutions.

Written on 2026-11-16. It holds the owner's decisions up to D89 part 13, message 48. This version, v6 of 2026-11-16, also holds the decisions of D89 part 14 and what the owner's comments on the C03 page mean for chat; their rows carry the Id `D89-14.n` or `D89-14.c`. Version v7 of 2026-11-18 also holds the owner's answers of D89 part 15 to the holes of that merge; their rows carry the Id `D89-15.1`. It replaces `C04-chat.v4.md`. Read C03 first: it tells her side, and this document tells the conversation's side. To understand a situation, read its first view: the title, the answer, the table, the pictures and the steps. The exact rules, for building, are folded away under each situation.

**The people.** You (the player), the Narrator, the Engine. Mia and Lin are with you. Ren and Noa are elsewhere. Mia, Ren and Noa are members of the weekend group.

## 1 — Chat in one page

```mermaid
flowchart TD
    A["Chat is talk by message between you and the characters"] -->|"You write a DM"| C{"Where is she?"}
    C -->|"Elsewhere"| D["Her run starts. One tick, grey ticks, then blue ticks when she has answered or has chosen not to reply"]
    C -->|"At your table"| E["It waits with one tick until she has left"]
    A -->|"You write in a group"| F["Every member gets it at once. Their replies go round by round, 3 rounds by default"]
    F --> G["A member at your table answers too. The round waits for her"]
    A -->|"She writes first"| H["A check-in, a meeting she proposes with a consent window for you, or a mail of her institution in your Inbox"]
```

Chat is the same character as in the scene, reached by message. She speaks through two tools, the DM tool and the group tool, and each can carry "no reply".

You are in every conversation. Characters cannot write to each other in private, and nothing said in a chat changes a fact of the world.

The ticks tell you how far your message has got. Blue ticks without a message mean that she chose silence.

A group message goes round: all members answer at once, then each gets the others' replies, until nobody replies or the cap is reached. You can stop it.

What you need from C03: she has one context for scene and chat; she works in runs, one at a time; while she sits with you, your DM waits and her own group message is held until you have read on.

## 2 — Find by case

| The question | Where |
|---|---|
| Can Ren and Noa write to each other without me? | §4.1 |
| Noa wrote that she left me a key. Is it really there? | §4.3 |
| What do one tick, grey ticks and blue ticks mean? | §5.1 |
| My DM has shown one tick for a long time. Why? | §5.2 |
| Her answer failed. What now? | §5.3 |
| Blue ticks, and no message. Did something break? | §6.1, §6.2 |
| Can I make characters answer every message? | §6.3 |
| I write in the weekend group. Who answers, and in which order? | §7.1, §7.2 |
| I made a mistake in my group message and write again. Is the first answer still coming? | §7.3 |
| The group will not stop talking. | §8.1, §8.2 |
| Mia sits with me. Why is there a typing bubble under her name in the group? | §9.1 |
| Ren wrote in the group and I do not see his message yet. | §9.3 |
| Noa writes to me out of nowhere. Why? | §10.1 |
| Noa has stopped writing to me first. | §10.3 |
| Noa wants to meet. What does the window ask me? | §11.2, §11.3 |
| She offers to come over. What happens when I accept? | §11.4 |
| Ren proposes a meeting in the group. When can I accept? | §11.6 |
| A mail from the agency arrived. Can I answer it? | §12.1, §12.2 |
| How does she know what I wrote her two weeks ago? | §13.1 |
| I rewind. Which messages are gone? | §14.4 |

## 3 — Words you need

| Word | What it means |
|---|---|
| Conversation | One DM (you and one character) or one group. You are a member of every conversation (§4.1). |
| Chat tools | The DM tool and the group tool. She speaks in chat only through them (§4.2). |
| "No reply" | The value of a chat tool with which she answers without a message. Silence is a tool call (§6.1). |
| Tick | The mark on your message that says how far it has got: one, grey double, blue double (§5.1). |
| Series, round | Your group message starts a series. In each round the members who have something to read answer at the same time (§7.1). |
| Round cap | The most rounds a series may have: 3 by default (§8.1). |
| Active member | A current member of a group who is not disabled (§7.1). |
| Typing bubble | The sign in a group that a member at your table owes an answer. Only you are shown it (§9.1). |
| Check-in | The Scheduler calls a character, from time to time, so that she can write to you first (§10.1). |
| Check-in pause | The Scheduler stops her check-ins after you left several of her messages unanswered (§10.3). |
| Event tool | The tool with which she registers a meeting. There is one for a DM and one for a group (§11.1). |
| Consent window | The prompt that asks you to accept or decline a meeting (§11.2). |
| Inbox | Where mail arrives. You cannot answer it (§12.1). |
| Institution | The body that a functional place belongs to, an estate agency for example. It is the sender of mail (§12.2). |

Words of C03 that this document uses: run, present, notice, the hold, leave, reflection (→ C03, section 3).

## Part I — Messages

## C04 §4 — What chat is

Chat is talk by message between you and the characters: a DM with one character, or a group.

Chat is the same character as in the scene, reached by message: there is no second model and no session per conversation (→ C03 §4).

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 4.1 | Who can write to whom | Conversation; the player is in every conversation |
| 4.2 | How she writes to you | The chat tools: the DM tool and the group tool |
| 4.3 | What a chat cannot do | Chat is only talk; positive wording |
| 4.4 | The time on every message | Time in chat; fictional time stamps |

### 4.1 Who can write to whom

You are a member of every conversation: a DM is you and one character, and a group is you and several.

| From | By DM | In a group | By mail |
|---|---|---|---|
| You, to a character you know | ✓ | ✓ if both are members | ✕ |
| You, to a stranger who shows as "???" | ✕ | ✕ | ✕ |
| You, to a functional character | ✓ for business | — | ✕ |
| You, to an institution | ✕ | — | ✕ |
| A character, to you | ✓ | ✓ | ✕ |
| A character, to another character | ✕ | ✓ only in a group you are in | ✕ |
| An institution, to you | ✕ | — | ✓ you cannot answer |

1. **You** DM Noa.
   That conversation is you and Noa, and nobody else reads it.
2. **Ren** wants to tell Noa something.
   He has no way to write to her alone: he writes in the weekend group, where you read it too.
3. **Mia** sits with you and wants to tell you something that Lin must not hear.
   She whispers; that is a scene tool, not chat (→ C03 §7.4).

**The rules**

*Conversations*

| What holds | Id |
|---|---|
| A conversation is one DM (the player and one character) or one group chat. The player is a member of every conversation. | `C04-A3` |
| There is no private conversation without the player. In V1 characters cannot message each other directly. | `C04-A3` `C04-B13` |
| In V1 a character whispers only to the player; a whisper is a scene tool and has no ticks (→ C03 §7.4). | `C04-A3` `C04-B16` |
| The documents say that the player "sends a message", never "posts". A post belongs to social media. | `SP59-C41` |

*Who can be reached*

| What holds | Id |
|---|---|
| Only a character the player knows can be messaged or invited into a group (→ C03 §16.6). | `C04-G1` `C04-D6` |
| The player can DM a functional character, for business. She is known from the moment she appears (→ C03 §17.1). | `C04-J5` |
| Ordinary characters have no mailbox in V1; they write DMs. The player cannot DM or mail an institution (→ §12.2). | `C04-J5` |

**Edges**

| If | Then | Id |
|---|---|---|
| A character in a scene wants someone who is elsewhere to know something | She may ask the player to contact that person. She cannot message another character herself. | `C04-B13` |
| The character has been disabled | The player's messages to her stay at one tick (→ §5.2, C03 §19.3). | `C04-F1` |

**Not settled.** Nothing.

**Told elsewhere.** Her one context for scene, DMs and groups → C03 §4 "One context, and every item has a label". "Known" and contacts → C03 §16 "Names, "known" and contacts". Whispers → C03 §7.4. Mail → §12 "The Inbox and the mail of institutions".

**History.** The content is that of v4. The word "post" for a message is given up.

### 4.2 How she writes to you

She speaks in chat only through two tools, the DM tool and the group tool: a call of the DM tool carries one or more messages, a call of the group tool carries one message, and either may carry the value "no reply" instead.

| When | What you see |
|---|---|
| She calls the DM tool with two messages | Two messages from her in the DM. |
| She calls the group tool | One message from her in the group. One call is one message, and it may be short. |
| She calls the group tool a second time for the same group in one run | It is refused, and she is told to wait for replies. In her next run she may write there again, and at once when you have written there again (→ §7.3). |
| She calls a chat tool with "no reply" | No message. Your message shows blue ticks (→ §6.1). |
| She writes text outside her tools | Nothing. Only tool calls reach you (→ C03 §6.1). |
| Her call is malformed | An error that the chat shows. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant O as Noa
    P->>E: DM "Are you coming on Saturday?"
    E->>O: your DM, with its label, its hint and its time
    O->>P: DM tool, two messages, "Yes!" and "Shall I bring the cake?"
    O->>E: group tool for the weekend group, "I'm in for Saturday."
    Note over O: she stops calling tools, and the run is over
```

3: neither tool ends her run. She can go on after it, also into another conversation.

**The rules**

*The two tools*

| What holds | Id |
|---|---|
| Chat is a tool-using harness. A character speaks in chat only through the chat tools. | `C04-A1` |
| There are two chat tools: the DM tool and the group tool. The DM tool takes a message or several messages, the group tool one message; either takes the value "no reply" instead. | `C04-B13` `D89-15.1` |
| The DM tool goes to the DM with the player. The group tool goes to a group she belongs to; its `conversation` field names the group. | `C04-B13` `C04-E3` |
| She may send several messages in one run: several in a call of the DM tool, and one to each group. Neither tool writes a summary, and neither ends the run. | `C04-A1` `C04-B13` `D89-15.1` |
| The group tool takes one answer for each group in one run, a trade-off of V1. A second call for the same group in that run is refused and tells her to wait for replies instead. In her next run she can call it again, whether a real answer came or not. | `D89-14.9` `D89-14.13` `D89-14.14` |
| One call of the group tool is one message. Her skill text asks her to finish her answer in one message; the message may be short. | `D89-15.1` |
| A new message of the player in that group allows one more answer: a member who has already answered in this run may answer again (→ §7.3). | `D89-15.1` |
| The limit is counted for each group by itself: her answers to a DM and to several groups in one run stay possible. | `D89-14.9` `reading` |
| Her skill text encourages her to answer a group in one call and not to call other tools while she answers it. She may go on discussing later, or not. She can still search her group chats and DMs on demand. | `D89-14.13` |
| Ticks, read marks and the end of a round rest on these two tools (→ §5.1, §6.1, §7.1). | `C04-B13` |

*Around the tools*

| What holds | Id |
|---|---|
| A malformed call is an error that the frontend shows. | `C04-A1` |
| Plugins can add further chat tools later, for sending images for example. | `C04-A1` |
| The tools' names must not look out of character (not `user_turn`). They are named in the naming round (→ C12). | `C04-B2` |

**Edges**

| If | Then | Id |
|---|---|---|
| A plugin adds a chat tool | Her tool list changes at her next compaction; the engine suggests compacting at the install (→ C03 §5.1). | `C04-A16` |
| She calls a chat tool while she sits with the player | The DM tool is refused; the group tool works, under the hold (→ C03 §5.2, C03 §9.7). | `C04-B15` |
| The scene with her starts while she is answering the player's DM | Her DM tool is refused from that moment, and she answers at the table instead (→ C03 §6.3). | `D89-14.c` `D89-15.1` |

**Not settled.** Nothing.

**Told elsewhere.** Where each tool works, waits or is refused → C03 §5 "One tool list, and where each tool works". Her run → C03 §6 "A run". The hoped reply that the DM tool can carry → §5.4.

**History.** The content is that of v4. Changed 2026-11-16: the group tool takes one answer for each group in a run; a second one is refused. Changed 2026-11-18: one call of the group tool is one message, which may be short; a new message of the player allows one more answer; the reading on a DM answer at the start of a scene is confirmed.

### 4.3 What a chat cannot do

Chat is only talk: nothing she writes in a chat changes a fact of the world.

| What she wants | In a chat |
|---|---|
| To tell you something | ✓ a message |
| To arrange a meeting | ✓ the event tool of that chat; you decide in a consent window (→ §11) |
| To move somewhere, to give you something, to change a thing | ✕ that is resolved in a scene |
| To write to another character | ✕ |

1. **Noa** writes in a DM that she has left a key under your doormat.
2. **The world** has no key under the doormat.
   Her message is talk. Whether a key lies there is resolved when a scene comes to it.
3. **Noa** proposes to meet at the market at eight.
   You get a consent window, and the meeting becomes a task only when you accept.

**The rules**

*Only talk*

| What holds | Id |
|---|---|
| Characters cannot change world facts in chat. What really happens is resolved in scenes. | `C04-A2` |
| Tasks and memory are story and character records, not world data. | `C04-A2` |
| The engine checks this: a tool that does not fit the place is refused (→ C03 §5.2). | `C04-A2` `C04-A16` |
| No chat tool takes a real effect ahead of the player (→ C03 §8.3). | `C04-A19` |

*How the prompts say it*

| What holds | Id |
|---|---|
| The chat prompt is worded positively. It does not say "you are in a chat app and cannot change the world". | `C04-B11` |
| The descriptions of the reflection tools say, positively: record the actual content of the conversation, not the features of the chat interface. The exact wording is written later (→ C12). | `C04-B11` |
| A note about the messenger harness never enters her memory. | `C04-B11` |

**Edges**

| If | Then | Id |
|---|---|---|
| A future plugin chat tool changes world data | The Chat approval switch covers it; the switch is kept only for such tools. | `C04-H1` |

**Not settled.** Nothing.

**Told elsewhere.** She cannot change the world by herself, in a scene either → C03 §5.5. Meetings by message → §11 "Agreeing to meet, in chat".

**History.** The content is that of v4.

### 4.4 The time on every message

Every message carries the fictional time at which it was sent, and nothing else tells the time.

| Message | What you see | What she receives |
|---|---|---|
| Your DM, sent Friday 21:40 | 21:40 | Your DM, with the absolute stamp of Friday 21:40 |
| Your next DM, sent Saturday 09:10 | 09:10 | Your DM, with the absolute stamp of Saturday 09:10 |
| Between the two | — no line "12 hours later" | — nothing |

1. **You** write to Noa on Friday at 21:40 and again on Saturday at 09:10.
2. **Noa** receives each message with its own time.
   She knows from the stamps that a night has passed.
3. **Noa** wants to know what time it is.
   A time query returns the current fictional time at once.

**The rules**

*Stamps*

| What holds | Id |
|---|---|
| Every delivered message carries a short fictional time stamp. Models get absolute stamps. | `C04-A10` |
| A player message needs no extra note of the current time, since every message shows its send time. | `C04-A10` |
| There are no "3 hours later" separators and no other relative-time markers. | `C04-A10` |
| A time query in chat returns the current fictional time at once (→ C06). | `C04-A10` |

**Edges**

| If | Then | Id |
|---|---|---|
| A message waited before it reached her | It still carries the time at which it was sent (→ C03 §10.3). | `C04-A10` `SP59-C13` |
| Her group message was held while she sat with the player | It is stamped at the moment it goes out (→ C03 §9.7). | `C04-B15` |

**Not settled.** Nothing.

**Told elsewhere.** The time tools that read or calculate → C03 §14.5. The world's clock → C06.

**History.** The content is that of v4.

## C04 §5 — A DM, from sending to answer

The ticks under your message say how far it has got on its way to her.

A message is "answered" when she has called the chat tool for it; that is what the blue ticks rest on.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 5.1 | What the ticks on your message mean | Ticks; "typing…" |
| 5.2 | Your DM stays at one tick | The five meanings of one tick |
| 5.3 | Her answer fails | A failed call is retried once, visibly; the failure mark |
| 5.4 | She suggests what you could say next | The hoped reply |
| 5.5 | Her message arrives while you look elsewhere | "Seen" only when actually seen; unread |

### 5.1 What the ticks on your message mean

One tick: not handed to her yet; grey double ticks: in her run; blue double ticks: she has answered this conversation.

| When | What you see |
|---|---|
| She answers with "no reply" | Blue ticks, and no message from her. |
| Her run fails | A failure mark with a retry button. |
| The run that held your message is stopped, cancelled or void | Back to one tick. |

```mermaid
stateDiagram-v2
    [*] --> OneTick
    OneTick --> GreyTicks: your DM enters her run, the chat shows typing
    GreyTicks --> BlueTicks: Noa calls the DM tool, with a message or with no reply
    GreyTicks --> Failed: her run fails after one visible retry
    GreyTicks --> OneTick: her run is stopped, cancelled or void
    Failed --> GreyTicks: you press retry
    BlueTicks --> [*]
```

1. 18:05 **You** DM Noa. One tick.
   > DM — You: "When does the market open?"
2. **The Engine** hands it to her and her run starts. Grey double ticks, and "typing…".
3. **Noa** looks the market up. Nothing changes for you.
4. **Noa** calls the DM tool. Her message appears, and the ticks turn blue.
   > DM — Noa: "At eight. Shall we go together?"

**The rules**

*The states*

| What holds | Id |
|---|---|
| In DMs and groups the ticks on the player's message say how far it has got. | `C04-F1` |
| One tick: the message is not yet handed to the character (→ §5.2). | `C04-F1` |
| Grey double ticks and "typing…": the message has entered a run. | `C04-F1` |
| Blue double ticks: the character has answered that conversation with a chat tool, with or without a message. | `C04-F1` `C04-E2` |
| A failure mark with a retry button: the run failed (→ §5.3). | `C04-F1` `C04-A11` |
| Back to one tick: the run that held the message was stopped, cancelled or void. | `C04-F1` |

*What the ticks rest on*

| What holds | Id |
|---|---|
| The ticks follow her tool calls and nothing else. The engine never records a "no reply" for her, so blue ticks always mean a call of her own (→ C03 §6.5). | `C04-F1` `SP59-C16` |
| In a group the player's message turns blue when every active member has answered (→ §7.7). | `C04-F1` |

**Edges**

| If | Then | Id |
|---|---|---|
| You send a second DM while she is in a run | While her answer to your first DM is not out, she is interrupted and gets both DMs together. In any other run it shows one tick until it enters after her next tool result (→ C03 §6.3). | `C04-A9` `C04-E1` `D89-15.1` `reading` |
| She answers your DM and a message of the weekend group in one run | Each conversation turns blue at its own tool call. | `C04-E2` |
| You press her stop button | Your unanswered DM goes back to one tick, and nothing starts again by itself (→ C03 §6.8). | `C04-E8` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** Her run, from start to end → C03 §6.1. What "no reply" means for you → §6 "When she does not answer". The typing bubble for a member who sits with you → §9.1.

**History.** Changed since v4: blue ticks no longer follow a "no reply" that the engine records, because the engine records none. Changed 2026-11-18: a second DM while she is still answering the first interrupts her (a reading, from the owner's rule for groups).

### 5.2 Your DM stays at one tick

One tick means that she has not been handed your message yet, and it has five possible reasons.

| Why it is not handed over | How long | What ends the wait |
|---|---|---|
| She is in a run | about one model call | her next tool result |
| She sits with you in the scene | until she has left | her leave reflection is written |
| Her context is full and her reflection is being written | a short while | the reflection is written |
| A reflection of hers that must finish has failed | until you act | retry, or rewind (→ §14.2) |
| She is disabled | until she is enabled | the Game Master enables her |

```mermaid
flowchart TD
    A["Your DM shows one tick"] --> B{"Does the DM show a hint?"}
    B -->|"Yes: she is with you now"| C["It waits until she has left the scene"]
    B -->|"No"| D{"Is she disabled?"}
    D -->|"Yes"| F["It waits. If she is enabled again, it arrives with its own time"]
    D -->|"No"| G{"Does the DM show a failure mark?"}
    G -->|"Yes"| H["Her reflection failed. Press retry, or rewind"]
    G -->|"No"| I["She is busy or reflecting. It enters her run soon"]
```

1. 18:05 **You** DM Mia while she sits with you in the café.
   One tick, and under the message the hint that she is with you and will get it after she has left.
2. **Mia** does not receive it, and the Narrator does not either.
3. 18:40 **Mia** leaves; at 18:43 her reflection is written.
   Her run starts with your DM and its 18:05 time, and the ticks turn grey.

**The rules**

*The five reasons*

| What holds | Id |
|---|---|
| One tick stands for one of five states: the message waits for the next tool result of her run; she is at her forced line and her reflection is being written; she is present and the message waits for her leave; a reflection of hers that must finish is unfinished; she is disabled. | `C04-F1` |
| A DM to a character who is with the player shows one tick and a hint sentence. The hint is the one place where the interface says a rule in words, and the owner writes its final wording. | `C04-E4` `SP59-C38` |
| A message to a disabled character stays at one tick and arrives with its own time if she is enabled again. | `C04-F1` |

*Nothing overtakes*

| What holds | Id |
|---|---|
| A DM shows one tick until it enters her run. The accepted cost is about one model call of waiting. | `C04-E1` |
| A DM sent while her leave reflection is being written waits with the older ones, so that nothing overtakes them. | `C04-E4` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| Your DM was handed to her before she was brought into the scene | It is in her context, and she may react to it at the table. Nothing is counted as "no reply" (→ C03 §7.6). | `SP59-A13` |
| You write in a group while a member's reflection is being written | Your message shows one tick for her until the reflection is written. | `SP59-C40` `C04-F1` |

**Not settled.** Nothing.

**Told elsewhere.** Why your DM waits while she sits with you → C03 §7.6 "Your DM while she sits with you". How what waited reaches her → C03 §10.3. A reflection that failed → §14.2. A disabled character → C03 §19.3.

**History.** Changed since v4: only your DM waits for her leave; a group message reaches her at the table (→ §9).

### 5.3 Her answer fails

A failed model call is tried once more by itself, and you see "retrying"; if that fails too, your message shows a failure mark and a retry button.

| When | What you see |
|---|---|
| The provider fails once | "retrying", then her answer as usual. |
| It fails twice | A failure mark and a retry button on your message. |
| She owes an answer and calls no tool, also after the reminder | The real error on your message (→ C03 §6.5). |
| She is refused three times in a row | Her run ends; retry on your message (→ C03 §5.3). |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant O as Noa
    P->>E: DM "Where shall we meet?"
    E->>O: your DM, her run starts
    O->>E: place query
    E-->>O: the result
    E--xO: her next model call fails
    Note over P: the chat shows "retrying"
    E--xO: the retry fails too
    Note over P: your DM shows a failure mark and a retry button
    P->>E: you press retry
    E->>O: the run goes on, her place query is kept
```

**The rules**

*The retry*

| What holds | Id |
|---|---|
| A failed model call in chat is retried once automatically, and the frontend shows "retrying". | `C04-A11` |
| If the retry fails too, the message shows a failure mark and a retry button. | `C04-A11` |
| A retry keeps everything that is already complete. | `C04-A11` |

*Other ways a run ends without an answer*

| What holds | Id |
|---|---|
| When a required answer is still missing after the reminder and one more try, the run stops and the message shows the real error. No silence is recorded (→ C03 §6.5). | `SP59-C16` |
| When three refusals in a row end her run, the frontend shows retry and offers a rewind (→ C03 §5.3). | `C04-A16` |
| A cancelled or failed model call delivers nothing: what it carried goes with her next run. | `C04-E5` |

**Edges**

| If | Then | Id |
|---|---|---|
| Her message had already gone out before the call failed | It stays. Only the unfinished step is tried again. | `C04-A11` |
| A stop, not a failure, ended the run | There is no failure mark (→ §8.2, C03 §6.8). | `C04-D7` `C04-E8` |

**Not settled.** Nothing.

**Told elsewhere.** The reminder and the real error → C03 §6.5 "She forgets to answer". The limits of a run → C03 §6.7.

**History.** Changed since v4: a missing answer ends in the real error, not in a recorded "no reply".

### 5.4 She suggests what you could say next

In a DM her message may carry a "hoped reply": what she hopes your character does next, shown as a suggestion above the input.

| When | What happens |
|---|---|
| You tap the suggestion | It is filled into the input, where you can edit it. |
| You ignore it | Nothing. It is a suggestion only. |
| She writes in a group | No suggestion: the group tool carries none. |

```mermaid
sequenceDiagram
    autonumber
    participant O as Noa
    participant E as Engine
    participant P as You
    O->>E: DM tool, "The market opens at eight.", hoped reply "Then let's meet at the gate."
    E->>P: her message, and above the input the suggestion "Then let's meet at the gate."
    P->>E: you tap it, change "gate" to "fountain", and send
```

**The rules**

*The hoped reply*

| What holds | Id |
|---|---|
| In a DM, the DM tool may carry what the character hopes the player's character does next. | `C04-B10` |
| The frontend shows it as a suggestion above the chat input. A tap fills it into the input, where it can be edited. | `C04-B10` |
| There is no double-space shortcut. | `C04-B10` |
| The group tool carries no hoped reply. This is a trade-off of V1. | `C04-B10` |

**Edges**

| If | Then | Id |
|---|---|---|
| She sends several messages in one call | The call carries at most one hoped reply. | `C04-B10` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** The DM tool → §4.2.

**History.** The content is that of v4.

### 5.5 Her message arrives while you look elsewhere

A message of hers counts as seen only when it was shown in an open, focused chat panel.

| Where you are | Her message | What tells you |
|---|---|---|
| In that chat, panel open and focused | seen | the message itself |
| In another chat | unread | an unread marker |
| In the scene | unread | the unread indicator, inside the scene too |
| You close the panel just as it arrives | unread | an unread marker |

1. **You** are reading the scene.
2. 16:00 **Noa** writes to you after a check-in.
   > DM — Noa: "Are you still at the café?"
3. **The scene** shows the unread indicator.
   The message stays unread until you open the DM.

**The rules**

*Seen*

| What holds | Id |
|---|---|
| A message counts as seen only when it was shown in an open, focused chat panel. | `C04-F3` |
| A message that arrives as the panel closes stays unread. | `C04-F3` |
| The unread indicator shows inside a scene too (→ C11). | `C04-F3` |

**Edges**

| If | Then | Id |
|---|---|---|
| The message is a group message that is kept from your view because the scene holds unshown text | The unread mark and the notification fire when it appears, not when it arrives (→ C03 §9.7). | `D89-13.42` `reading` |

**Not settled.** Whether read marks are events of the ledger is a research item.

**Told elsewhere.** Notifications of a group → §7.7. What counts as read in the scene → C03 §8.1.

**History.** The content is that of v4.

## C04 §6 — When she does not answer

A character may leave your message unanswered, and you can tell her silence from a failure.

Silence is a choice she makes with a tool call, so it is always recorded and always visible as blue ticks.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 6.1 | Blue ticks, and no message | Read means answered; "no reply" |
| 6.2 | Silence, or something wrong | The signs side by side |
| 6.3 | You want an answer every time | The setting "characters must reply to every message" |

### 6.1 Blue ticks, and no message

Blue ticks without a message mean that she has received your message and has chosen not to reply.

| When | What happens |
|---|---|
| She stays silent many times in a row | At 20 in that DM the engine refuses her next silence, and she writes (→ C03 §6.6). |
| A member stays silent in a group | She counts as having read the message, and her part of the round is done. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant O as Noa
    P->>E: DM "Sorry about yesterday."
    E->>O: your DM, her run starts
    Note over P: grey double ticks, "typing…"
    O->>E: DM tool, "no reply"
    Note over P: blue double ticks, and no message
    Note over E: one silence of hers is counted in this DM
```

3: this is her answer. Nothing is repeated, and nobody reminds her.

**The rules**

*Read means answered*

| What holds | Id |
|---|---|
| A conversation's messages count as read when the character has called a chat tool for it, with a message or with "no reply". | `C04-E2` |
| Characters may leave messages unanswered. Not replying is the chat tools' "no reply" value. | `C04-F2` |
| A group member who stays silent counts as having read the messages. | `C04-D2` |

*What you are told*

| What holds | Id |
|---|---|
| The frontend shows no explainer about unanswered messages. The blue ticks are the sign. | `SP59-C38` |
| Her silences in a row are counted for each DM and each group by itself; at **20** the engine refuses the silent value there (→ C03 §6.6). | `C04-F4` |

**Edges**

| If | Then | Id |
|---|---|---|
| She ends her run without the DM tool | The engine reminds her; a "no reply" given then counts as a silence. If the call is still missing, you see the real error, not blue ticks (→ C03 §6.5). | `C04-B17` `SP59-C16` |
| You ask her later why she did not answer | She answers in character: your message and her silence are in her context. | `C04-E2` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** What she has to answer, and with which tool → C03 §6.4. The count of silences → C03 §6.6 "How long she may stay silent". Her silence in a group while she sits with you → C03 §9.2.

**History.** Changed since v4: the explainer after three unanswered messages is given up; the number is 20 (v4: 10).

### 6.2 Silence, or something wrong

Every state of an unanswered message has its own sign.

| Sign | What it means | Where it is told |
|---|---|---|
| One tick | She has not been handed your message yet. | §5.2 |
| One tick and the hint | She is with you; she gets it after she has left. | C03 §7.6 |
| Grey double ticks, "typing…" | She is in a run that holds your message. | §5.1 |
| Blue double ticks, no message | She chose not to reply. | §6.1 |
| The real error | She owed an answer and called no tool, also after the reminder. | C03 §6.5 |
| A failure mark, a retry button | Her run failed. | §5.3 |
| A notice with retry or rewind | A reflection of hers that must finish has failed. | §14.2 |

1. **You** DM Noa and get blue ticks without a message.
   She has chosen silence.
2. **You** DM Ren and get the real error.
   His model wrote plain text twice and called no tool. That is an error, and no silence is counted for him.

**The rules**

*Always the real status*

| What holds | Id |
|---|---|
| The frontend always shows the real status. A silence is shown only when she called a tool with the silent value. | `SP59-A1` `SP59-C16` |
| A stop is not a failure: after a stop there is no failure mark. | `C04-D7` `C04-E8` |

**Edges**

| If | Then | Id |
|---|---|---|
| She is at the limit of silences and still sends nothing | The reminder, one more try, then the real error (→ C03 §6.5). | `SP59-C16` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** Each sign → the chapter named in its row.

**History.** Changed since v4: a missing answer is shown as the real error.

### 6.3 You want an answer every time

The setting "characters must reply to every message" makes the engine refuse her "no reply" wherever an answer is required; it is off by default.

| Setting | Her "no reply" to your DM | Her "no reply" in a group |
|---|---|---|
| Off, the default | ✓ works, counted | ✓ works, counted |
| On | ✕ refused with a reason | ✕ refused with a reason |
| On or off, for a notice | — a notice requires nothing | — a notice requires nothing |

1. **You** switch the setting on.
2. **You** write in the weekend group.
3. **Noa** calls the group tool with "no reply".
   It is refused, and the refusal says why.
4. **Noa** writes a message in the group.

**The rules**

*The setting*

| What holds | Id |
|---|---|
| The setting "characters must reply to every message" is off by default. | `C04-F2` |
| When it is on, the engine refuses "no reply" with a reason wherever an answer is required: for the player's messages and for messages that waited. | `C04-F2` |
| The setting covers only what must be answered: the player's DMs and group messages. A notice requires nothing, so the setting does not reach it. | `C04-F2` `reading` |

*Check-ins*

| What holds | Id |
|---|---|
| A check-in always requires a tool call, which may say "send nothing". The setting "characters must write when asked" is not needed for check-ins. | `C04-G2` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| The setting is on and she sits with the player | "Group tool first" still holds; whether her "no reply" in the group is refused there is not said. | `C04-F2` `reading` |

**Not settled.** What the setting covers beyond messages was not asked again (open 2). Whether the setting "characters must write when asked" still exists (open 3).

**Told elsewhere.** What must be answered → C03 §6.4. Check-ins → §10 "Check-ins".

**History.** Changed since v4: v3 let the setting reach the outcomes of consent windows and meeting notices; it reaches only messages.

## Part II — Groups

## C04 §7 — A group message goes round

Your message in a group goes to every member at once, and their replies are handed on round by round.

In this chapter nobody of the group sits with you: Mia is at home, like Ren and Noa. What changes when a member sits with you is told in §9.

The situations of this chapter:

*A series*

| § | The case | The word a search looks for |
|---|---|---|
| 7.1 | You write in a group | "Send to all" in rounds; series, round |
| 7.2 | Who answers, and who lets it pass | Each character decides; the group prompt; DM content in groups |
| 7.3 | You write again while they are still answering | A new player message interrupts the answers that are not out; two messages together |

*Around it*

| § | The case | The word a search looks for |
|---|---|---|
| 7.4 | She writes in the group on her own | Writing into another conversation; the `conversation` field |
| 7.5 | Messages she has not received yet | The backlog; "max read at once" |
| 7.6 | You invite someone into the group | A group invitation starts a series |
| 7.7 | What you see of a group | Group ticks, typing, notifications |

### 7.1 You write in a group

Your message starts a series: in round 1 every member gets it and answers at the same time, and each further round hands the members the replies of the round before.

| When | What happens |
|---|---|
| A round brings no reply | The series ends. |
| The round cap is reached, 3 by default | The series ends (→ §8.1). |
| A member is still writing | The round stays open until she has finished. |

| Round | Handed to | Mia | Ren | Noa |
|---|---|---|---|---|
| 1 | your message, to all three at once | "I'm in." | "no reply" | "What time?" |
| 2 | the replies of round 1, to each member who has one that is not her own | "no reply" | "At three." | "no reply" |
| 3 | Ren's "At three.", to Mia and Noa | "no reply" | not called | "no reply" |
| — | round 3 brought no reply: the series is over | | | |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant G as Weekend group
    participant M as Mia
    participant R as Ren
    participant O as Noa
    P->>G: "Who is coming on Saturday?"
    G->>M: round 1, your message
    G->>R: round 1, your message
    G->>O: round 1, your message
    Note over M,O: all three write at the same time, and none receives the others' replies yet
    M->>G: "I'm in."
    R->>G: "no reply"
    O->>G: "What time?"
    Note over G: round 1 is over when all three have finished
    G->>R: round 2, the replies of Mia and Noa
    R->>G: "At three."
```

5: you see each reply the moment it is written. Only the members wait for the round's end.

**The rules**

*A series*

| What holds | Id |
|---|---|
| The player's group message starts a series. It goes to every active member at once. An active member is a current member who is not disabled. | `C04-D1` |
| Their replies are handed on round by round until a round brings no reply or the round cap is reached. | `C04-D1` |
| The series ends when a round brings no reply, or at the round cap, with at most the one extra round for a meeting (→ §8.4). | `C04-D1` `C04-D7` `C04-D9` |

*A round*

| What holds | Id |
|---|---|
| In round 1 the members run in parallel, and each receives only the messages before the round. | `C04-D1` |
| Each member answers with the group tool: a message or "no reply". | `C04-D1` `C04-D2` |
| She answers once: a second call of the group tool for that group in the same run is refused (→ §4.2). | `D89-14.13` |
| A member's part in the round is finished when she has called the group tool, when her run has ended, or when it was stopped. | `C04-D1` |
| The round ends when every member called in it has finished. | `C04-D1` |
| Round k+1: the engine calls again every member who has at least one message of round k that is not her own. She receives all replies of round k at once, in ledger order, each with its time. | `C04-D1` |

*Order*

| What holds | Id |
|---|---|
| A reply of a round does not enter another member's running run. It is handed over with the next round, because the cap counts rounds. | `C04-D1` `C04-B14` `reading` |
| Replies that arrive at the same moment are shown and passed on in ledger order. | `C04-D1` |
| A reply is shown to the player at once, when it is written. | `C04-B15` |

**Edges**

| If | Then | Id |
|---|---|---|
| A member's run stops with the real error, because her answer is still missing after the reminder | Her part in the round is finished; the group shows the error for her. The engine records no "no reply" (→ C03 §6.5). | `C04-D1` `SP59-C16` |
| A member is at her forced line and her reflection is being written | Her wait keeps the round open (→ §14.1). | `C04-L5` |
| A member sits with the player | She is called in every round, and the round waits for her (→ §9.2). | `C04-D15` |
| A member is disabled while the series runs | She is not called again and stops counting for the tick. | `C04-F1` |

**Not settled.** Nothing.

**Told elsewhere.** The round cap and the stop button → §8 "Stopping a group". A member who sits with you → §9 "A member of the group sits with you". One run at a time, and what enters a running run → C03 §6.3.

**History.** Changed since v4: the message goes to members who sit with the player too; the engine records no "no reply". Changed 2026-11-16: one answer to the group in a run.

### 7.2 Who answers, and who lets it pass

Each member decides for herself whether to reply; letting a message pass is the group tool's "no reply".

| What she is told | Where |
|---|---|
| In a group, usually one or two people answer a message. Letting it pass is natural when it is meant for someone else or she has nothing to add. | her fixed prompt |
| Who is in the group | the closing line of what she receives |
| The message reached N members at the same moment, and their answers, if any, appear after hers. | every group call |
| What she discussed with you in DMs is private between the two of you; she decides herself whether to say it in the group. | the group prompt |

1. **You** write in the weekend group.
   > Weekend group — You: "Ren, did you book the table?"
2. **Ren** answers, because it is meant for him.
   > Weekend group — Ren: "Booked, for seven."
3. **Mia and Noa** call the group tool with "no reply".
   Both count as having read your message, and each has one silence more in this group.

**The rules**

*Her choice*

| What holds | Id |
|---|---|
| Each character decides herself whether to reply. Members know who is in the group. | `C04-D2` |
| Replying and not replying are both the group tool; silence is its "no reply" value. | `C04-D2` |
| A member who stays silent counts as having read the messages. Her silence counts towards her count of silences in that group (→ C03 §6.6). | `C04-D2` `C04-F4` |

*What the prompts say*

| What holds | Id |
|---|---|
| The fixed part holds one descriptive paragraph on group etiquette, for example: "in a group, usually one or two people answer a message; when it is meant for someone else, or you have nothing to add, letting it pass is natural". | `C04-D8` |
| The member list is in the closing line, not in the fixed part, because one fixed part serves every conversation. | `C04-D8` `reading` |
| A group call carries one truthful line: the message reached N members at the same moment, and their answers, if any, appear after yours. | `C04-D8` |
| The group prompt carries a horizon line, for example: "what you discussed in DMs is private between you and {player character}; you decide yourself whether to say it in the group". | `C04-D12` |
| Her skill text encourages her to answer a group in one tool call and not to call other tools while she does (→ §4.2). | `D89-14.13` |

*Who receives*

| What holds | Id |
|---|---|
| The delivery code keeps a "recipients" filter with the default "every active member", so that a name-mention filter or a decider can be added later without changing the round loop. | `C04-D8` |
| V1 has no group decider that picks who should answer. | `C04-D11` |

**Edges**

| If | Then | Id |
|---|---|---|
| She repeats in the group something from a DM | That is her own choice. No rule forbids it. | `C04-D12` |
| She sits with the player and gives "no reply" in the group | It is neither counted nor refused (→ C03 §9.2). | `C04-F4` |

**Not settled.** What the line "reached N members" says when a member who sits with you answers later (open 1).

**Told elsewhere.** The count of silences → C03 §6.6. The closing line and the labels → C03 §4.2.

**History.** The content is that of v4. Changed 2026-11-16: one line of her skill text on answering a group in one call.

### 7.3 You write again while they are still answering

Your second message interrupts every member whose answer is not out yet: she gets both messages together and answers them as one. A member who has already answered may answer again.

| Member | When your second message comes | What she does |
|---|---|---|
| Ren, whose answer is not out yet | The Engine interrupts him where he stands. He gets both messages together, as two entries with their two times. | He keeps what he has looked up. The tool call he was writing is cut. He answers once, to both. |
| Noa, who has answered | It starts a run of hers at once, or enters her run if that is still going. | She may answer again, or let it pass. |
| The series | A series of its own starts with your second message. | The round count starts at zero again. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant G as Weekend group
    participant R as Ren
    participant O as Noa
    P->>G: "Saturday at two?"
    G->>R: round 1
    G->>O: round 1
    O->>G: "Fine with me."
    Note over R: Ren has looked up his Saturday and is writing "Two is too early for me."
    P->>G: "Wait, I meant three."
    G->>R: he is interrupted, the half-written answer is cut
    G->>R: both messages together, each with its time
    Note over R: he still has what he looked up
    R->>G: "Three works."
    G->>O: your second message, a run starts
    O->>G: "Three is fine for me too."
```

6: only the call he was writing is cut, and it was never made. You never see "Two is too early for me."

10: Noa had answered already, so she may answer again.

**The rules**

*Who is interrupted*

| What holds | Id |
|---|---|
| When the player sends another message into a group, every member whose answer to the message before is not out yet is interrupted: one who is thinking, one who is looking something up, and one who is writing a tool call. | `D89-15.1` `C04-D3` |
| An interrupted member receives both messages together, as two entries with their two times. From there every rule holds as for one message. | `D89-15.1` |
| The interruption cuts from where she stands. What she has already looked up stays in her context. A tool call that she is writing at that moment is cut. | `D89-15.1` |
| The engine stops her model call and goes on in the same run with the second message added. No new run starts. | `D89-15.1` `reading` |
| The cut call is whichever call she is writing at that moment, the group answer or another. A call that was cut was never made (→ C03 §6.8). | `D89-15.1` `reading` |
| It reaches the members like a reminder: each still has to call the group tool and answer. | `SP59-A11` |
| She answers that group once, from its current state: the newest message is the truth. | `SP59-C28` |

*Who has answered*

| What holds | Id |
|---|---|
| An answer that is out stays. Nothing that was sent is taken back. | `C04-D3` |
| A member who has answered may answer again. The group tool takes one more answer from her after the player's new message, also when her run is the same (→ §4.2). | `D89-15.1` |
| For her the message enters her run after her next tool result if the run is still going, and starts a run if it has ended. | `C04-D3` |

*The series*

| What holds | Id |
|---|---|
| The player's message starts a series of its own, and its round count starts at zero. | `C04-D3` `SP59-C35` |
| The earlier series ends when its running runs have ended. Their replies are handed over with the next round of the series that the second message started. | `C04-D3` `reading` |
| The ways to stop are the group stop button and the stop button for one character (→ §8.2, C03 §6.8). | `C04-D3` |

**Edges**

| If | Then | Id |
|---|---|---|
| A member sits with the player | Your message reaches her at once, cancels the step she is writing, and may cut the scene (→ C03 §9.3). | `SP59-C25` |
| You write often | Each message starts at zero, so the group keeps talking. The cap and the stop buttons are the brake. | `C04-D3` `reading` |
| A look-up of hers is complete and its result has not come back when your second message arrives | The call stays. She gets its result, and then both messages. | `D89-15.1` `reading` |
| You send a second DM while she is still answering your first | The same holds: she is interrupted and gets both DMs together (→ C03 §6.3). | `D89-15.1` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** What your own group message does to the scene → C03 §9.3 "You write in the group yourself".

**History.** Changed since v4: that the second message starts a series of its own was a reading and is confirmed. Changed 2026-11-16: only the "Not settled" line above and the line under the picture. Changed 2026-11-18: your second message interrupts every member whose answer is not out, and she gets both messages together; a member who has answered may answer again. "A new message cancels nothing" (C04-D3) is given up for answers that are not out.

### 7.4 She writes in the group on her own

A character may write into a group in any run, also in a run that a DM started.

| What made her write | Which series it belongs to | Where the round count starts |
|---|---|---|
| A message of that group, handed to her in a round | the running one | it goes on with the round that handed it to her |
| Your DM, or her own idea | one that she opens | zero |
| Her answer, after she has left your table, to a message of round 3 of 3 | the same chain | at the cap: nobody is called |

1. **You** DM Noa.
   > DM — You: "Tell the others I'll be late."
2. **Noa** answers you with the DM tool.
3. **Noa** calls the group tool for the weekend group in the same run.
   > Weekend group — Noa: "We'll be about twenty minutes late."
4. **The group** gets a series that Noa opened, counted from zero.
   Mia and Ren are called in its first round.

**The rules**

*Into another conversation*

| What holds | Id |
|---|---|
| A character may write into a group in any run; no chat tool ends the run. The group tool's `conversation` field names the group. | `C04-E3` `reading` |
| A message into a group from another conversation is an ordinary group message there: it joins that group's open series, or opens a series under the cap. | `C04-E3` |
| She writes into a group once in a run: a second call for the same group in that run is refused (→ §4.2). | `D89-14.13` |

*The chain*

| What holds | Id |
|---|---|
| The round cap is counted along the chain. A series that a character's message opens goes on with the round number of the delivery that caused it. | `SP59-C35` |
| The player's message starts at zero. A conversation that a character opens herself is a chain of its own, counted from zero. | `SP59-C35` |

**Edges**

| If | Then | Id |
|---|---|---|
| She sits with the player and writes in a group | Her message is held until the player has been shown every piece of scene text in her context (→ C03 §9.7). | `C04-B15` |
| She opens a conversation because the player says aloud "text Ren that we are late" | It is a chain of its own, counted from zero. | `SP59-C35` |
| She answers, after her leave, a message that stood at the last round of its chain | Her answer goes out; nobody is called for it. | `C04-D4` `SP59-C35` |

**Not settled.** Nothing.

**Told elsewhere.** The cap → §8.1. Her held message → C03 §9.7.

**History.** Changed since v4: a returning member's reply does not open a fresh series; the cap is counted along the chain. Changed 2026-11-16: once for each group in a run.

### 7.5 Messages she has not received yet

What a member has not received waits for her next run; nothing starts a run only to hand her leftovers.

| What is left over | When she gets it |
|---|---|
| The replies of the last round, at the cap | with her next run, whatever starts it |
| More than 100 messages, after a long absence | the newest 100; older ones are marked skipped and can be looked up |

| Message | 1 to 40 | 41 to 140 |
|---|---|---|
| Written while Ren was disabled | ● | ● |
| Handed to Ren when he is enabled and next runs | skipped | ● |
| Found by his chat history query | ● | ● |

1. **The series** in the weekend group ends at round 3.
   Noa's last reply was never handed to Mia and Ren.
2. **Nobody** is called for it.
3. 19:00 **You** write in the group again.
   Mia and Ren receive Noa's reply first, then your message, each with its time.

**The rules**

*What waits*

| What holds | Id |
|---|---|
| The engine records, for each member, what has been delivered to her. | `C04-D5` |
| Messages that a member has not received at the cap, the last round's replies for example, wait for her next run. No run is started only for them. | `C04-D5` |

*A large backlog*

| What holds | Id |
|---|---|
| A backlog larger than the setting "max read at once", default **100**, is delivered up to that number. Older messages are marked skipped and stay reachable by the chat history query. | `C04-D5` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| A disabled member is enabled again | She gets the backlog with her next run, under the same limit. | `C04-D5` `reading` |
| A member sat with the player and was separated from the player before she answered | She is an ordinary member again and gets the waiting messages after her leave reflection (→ C03 §9.6). | `C04-D4` |

**Not settled.** Nothing.

**Told elsewhere.** The chat history query → §13.1. A member who sits with you receives group messages at the table → §9.

**History.** Changed since v4: messages no longer wait for a present member's leave as a rule; that case is an edge.

### 7.6 You invite someone into the group

Inviting a character you know into a group starts a series.

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant G as Weekend group
    participant L as Lin
    participant R as Ren
    Note over L: Lin is at home in this case
    P->>G: you invite Lin
    G->>L: round 1, the invitation, and who is in the group
    G->>R: round 1, Lin has joined
    L->>G: "Hi all."
    G->>R: round 2, Lin's message
```

2: from here on Lin is a member like the others.

**The rules**

*The invitation*

| What holds | Id |
|---|---|
| When the player invites a known character into a group, a series starts. | `C04-D6` |
| A character searches a group's history only for the time she was a member (→ §13.2). | `C04-C1` |

**Edges**

| If | Then | Id |
|---|---|---|
| The invited character sits with the player | She learns it with her next run and owes no answer. From then on she is a member under the same rules (→ §9.4). | `C04-D6` |
| The player removes a member | She is not called again; what she still owed ends (→ §9.4). | `C04-D7` |

**Not settled.** Nothing.

**Told elsewhere.** Whom you can invite → C03 §16.6.

**History.** The content is that of v4, with the edge for a character who sits with the player.

### 7.7 What you see of a group

A group shows who is still writing, which of your messages everyone has answered, and what you have not read.

| Sign | What it means | Where it is told |
|---|---|---|
| Blue ticks on your message | Every active member has answered it, with a message or with "no reply". | Here |
| Grey ticks on your message | At least one member still owes her answer. | Here |
| "Typing…" for a member | She has been called and is writing. Shown only while the panel is open. | Here |
| "Still talking", with a stop button | A series is running. | §8.2 |
| An unread marker, a notification | A message has arrived in a group that you are not looking at. | Here |
| A typing bubble for a member who sits with you | She owes an answer that is not shown yet. | §9.1 |

1. **You** write in the weekend group. Grey ticks.
2. **Mia and Noa** answer. The ticks stay grey: Ren is still writing.
3. **Ren** calls the group tool with "no reply". The ticks turn blue.

**The rules**

*The group tick*

| What holds | Id |
|---|---|
| In a group, the player's message turns blue once every active member has answered. | `C04-F1` |
| A member who is disabled while the message waits stops counting. | `C04-F1` |
| The engine uses one positively written predicate for "counts for the group tick". | `C04-F1` |

*Notifications*

| What holds | Id |
|---|---|
| New group messages raise a notification, and the frontend shows unread markers. | `C04-D13` |
| Typing status is shown only when the panel is open. | `C04-D13` |
| No character is ever shown a typing sign, and none is called because of one. It is a sign for the player. | `D89-13.43` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| A group stop catches round 1 | Your message shows one tick for the stopped members until they have answered in this group again (→ §8.3). | `C04-D7` |
| A member sits with the player | She counts for the tick like the others: when she has answered. | `C04-F1` |

**Not settled.** Nothing.

**Told elsewhere.** The ticks of a DM → §5.1. A view of who has read a message, member by member, is outside V1 → sheet S3.

**History.** Changed since v4: a member who sits with the player counts when she has answered, not when she has caught up after her leave.

## C04 §8 — Stopping a group

A series of group replies ends by itself at the round cap, and you can end it at any moment with the group's stop button.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 8.1 | The group falls silent by itself | The round cap; the chain |
| 8.2 | You press the group's stop button | The group stop button |
| 8.3 | After the stop | The stopped members' next run; one tick |
| 8.4 | A meeting was proposed just before the cap | The extra round for a meeting |

### 8.1 The group falls silent by itself

A series has at most 3 rounds by default; after the last round nobody is called, even if the last replies ask for more.

| When | What happens |
|---|---|
| A round brings no reply before the cap | The series ends earlier. |
| You write again | Your message starts at zero. |
| You want longer talks | You raise the cap, up to 20. |

| Chain | Round 1 | Round 2 | Round 3 | After the cap |
|---|---|---|---|---|
| Your message | all members called | called: who has a reply to read | called: who has a reply to read | nobody is called |
| Replies of round 3 | | | written | wait for each member's next run |
| Noa's answer, a day later, to a reply of round 3 | | | | goes out; nobody is called for it |
| Noa writes on her own | a chain of its own, from zero | | | |

1. **You** write in the weekend group; the cap is 3.
2. **The members** reply in rounds 1, 2 and 3.
3. **Ren** asks a question in round 3.
   Nobody is called to answer it.
4. **The group** is quiet until someone starts a chain: you, or a member who writes on her own.

**The rules**

*The cap*

| What holds | Id |
|---|---|
| The round cap is a setting, default **3**, hard maximum **20**. | `C04-D7` |
| The cap is counted along the chain: a series that a character's message opens goes on with the round number of the delivery that caused it. | `SP59-C35` |
| Only the player's message, or a conversation that a character opens herself, starts at zero. | `SP59-C35` |
| No number besides the cap limits a series. | `SP59-A14` |

**Edges**

| If | Then | Id |
|---|---|---|
| A meeting proposal of this series has members who have not answered it at the cap | One extra round runs for them (→ §8.4). | `C04-D9` |
| The replies of the last round were not handed to everyone | They wait for each member's next run (→ §7.5). | `C04-D5` |

**Not settled.** Nothing.

**Told elsewhere.** The chain, with its cases → §7.4.

**History.** Changed since v4: the cap is counted along the chain.

### 8.2 You press the group's stop button

The stop ends at once every run that this series started, and no further round begins.

| What | After the stop |
|---|---|
| A message that was already written | ✓ kept |
| A meeting proposal that was already made, and its consent window | ✓ kept |
| A half-written message, her thinking, a half-written tool call | ✕ dropped, never shown, never in any history |
| The next round, and the extra round for a meeting | ✕ does not start |
| A scene call of the Narrator | — not touched |
| Later check-ins, notices and messages | ✓ arrive as usual: a stop is no mute |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant G as Weekend group
    participant R as Ren
    participant O as Noa
    P->>G: "Who is coming on Saturday?"
    G->>R: round 1
    G->>O: round 1
    O->>G: "I'm in."
    Note over R: Ren is in the middle of a long answer
    Note over G: the group shows "still talking" and the stop button
    P->>G: you press stop
    G--xR: his run is stopped, the half-written answer is dropped
    Note over G: "typing…" and "still talking" disappear at once, with no failure mark
    Note over P: your message shows one tick for Ren until he has answered in this group again
```

**The rules**

*The button*

| What holds | Id |
|---|---|
| While a series runs, the frontend shows that characters are still talking, with a stop button next to that indicator. | `C04-D7` |
| The stop ends every run started for this group's series at once. Runs already finished are kept. | `C04-D7` |
| No further round starts, and the extra meeting round does not run. | `C04-D7` |
| For each stopped run this is the stop for one character, applied to one series (→ C03 §6.8). | `C04-D7` `reading` |

*Kept and dropped*

| What holds | Id |
|---|---|
| Kept: every message and tool call committed before the stop, a meeting proposal and its consent window for example. | `C04-D7` |
| Dropped: everything uncommitted (thinking, text, a half-written tool call). It never enters any model's history, the chat history or memory, and is kept only in diagnostics with its cost. | `C04-D7` |
| Scene calls are not touched. | `C04-D7` |

*What the player sees*

| What holds | Id |
|---|---|
| "Typing…" and "still talking" disappear at once. Half-written messages are removed. | `C04-D7` |
| A stop is not a failure, so there is no failure mark. | `C04-D7` |

*The record*

| What holds | Id |
|---|---|
| The ledger gets one stop event (actor: the player; group, series, round). Each stopped run closes as "cancelled by the stop", with the stop as its cause. | `C04-D7` |
| The stop point is a landing point for a rewind (→ C09). | `C04-D7` |

**Edges**

| If | Then | Id |
|---|---|---|
| A run that something else started, a DM for example, had received this series' message | That run goes on, but the group tool is refused in it for this series. | `C04-D7` |
| A member's meeting consent window waits for the members to finish | A stopped member counts as finished (→ §11.5). | `C04-D7` `C04-D10` |
| A member who sits with the player owes an answer, or her answer is held | What she owes ends: the held answer is dropped (→ §9.4). | `C04-D7` |

**Not settled.** Nothing.

**Told elsewhere.** The stop button for one character → C03 §6.8 "You stop her". The scene's stop button → C02.

**History.** The content is that of v4, with the edge for a member who sits with the player.

### 8.3 After the stop

A stopped member keeps what she had already received and answered; what her stopped step carried is handed to her again with her next run in that group.

| For a stopped member | What holds |
|---|---|
| Your message, if the stop caught round 1 | one tick, until she has answered in this group again |
| A DM of yours that had entered the stopped run, unanswered | starts a run of its own |
| Her next run in this group | begins with one neutral line: her last turn here was stopped, and these messages are still unanswered |
| Check-ins and notices | go on as usual |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant R as Ren
    Note over R: Ren's run for the weekend group was stopped. Your DM to him had entered that run
    E->>R: your DM, a run of its own starts
    R->>P: DM tool, his answer
    P->>E: later, you write in the weekend group again
    E->>R: the neutral line, the messages he has not answered, then your message
    R->>E: group tool, his answer
    Note over P: both of your group messages show blue ticks for Ren
```

**The rules**

*The next run*

| What holds | Id |
|---|---|
| What the stopped model call carried stays undelivered. What earlier steps of that run delivered and answered stays. | `C04-D7` `reading` |
| The member's next run in this group carries one neutral line, in substance: your last turn in this group was stopped before it ended; these messages you have not answered yet. | `C04-D7` |
| If the stop catches round 1, the player's message shows one tick for the stopped members until they have answered in this group again. | `C04-D7` |

*Her lane afterwards*

| What holds | Id |
|---|---|
| Her lane runs on: a DM that was in a stopped run and not yet answered counts as undelivered and starts its own run. | `C04-D7` `reading` |
| Check-ins and engine notices continue as usual. The check-in pause is not touched. | `C04-D7` `C04-G3` |
| A stop is not a mute: later messages of the group reach her and start runs. | `C04-D4` `C04-D7` |

**Edges**

| If | Then | Id |
|---|---|---|
| You press the stop button of one character, not of the group | Her unanswered DM does not start again by itself; it stays at one tick until her next run (→ C03 §6.8). | `C04-E8` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** The stop button for one character → C03 §6.8.

**History.** The content is that of v4.

### 8.4 A meeting was proposed just before the cap

If a series reaches the cap while members have not answered a meeting proposal of that series, one extra round runs for them.

| Member | At the cap | The extra round |
|---|---|---|
| Mia, who has joined | has answered | not called |
| Ren, who proposed | has answered | not called |
| Noa, who has said nothing on it | has not answered | called: she joins, declines with a reason, or gives the silent value |

1. **Ren** proposes in round 3 of 3.
   > Weekend group — Ren: "Meet at the pier, Saturday at three?"
2. **Mia** had the proposal in her last call and joined.
3. **The cap** is reached, and Noa has not answered the proposal.
4. **Noa** is called once more, past the cap, and answers with the group event tool.
5. **The series** ends. No second extra round follows.

**The rules**

*The extra round*

| What holds | Id |
|---|---|
| If a series reaches the cap while some members have not stated a position on a meeting proposal made in that series, one extra round runs past the cap, delivered only to them. | `C04-D9` |
| Every member must answer a group event with the group event tool, also when she declines. The silent value is allowed. | `C04-D9` `SP59-C33` |
| A series has at most one extra round, even if that round brings another proposal. | `C04-D9` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| The group is stopped | The extra round does not run (→ §8.2). | `C04-D7` |
| One of the members who have not answered sits with the player | She is called like the others; her call follows the hold (→ C03 §9.9). | `C04-D9` `reading` |

**Not settled.** That a series has at most one extra round is a recommendation that the owner was never asked about; it is a research item.

**Told elsewhere.** The group event tool and the consent window of a group meeting → §11.5. A proposal while a member sits with you → C03 §9.9 "Ren proposes a meeting in the group".

**History.** Changed since v4: every member answers a proposal with the tool; v4 left out members who sit with the player.

## C04 §9 — A member of the group sits with you

A member who sits with you in the scene is still a member of the group: she is called in every round, and she answers from the table.

This chapter tells only what the group shows. Why her answer waits, and what your own message does to the scene, is told in C03 §9.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 9.1 | A typing bubble under her name | The typing bubble; the signs |
| 9.2 | The others wait for her | A round waits for a present member |
| 9.3 | A message in the group that you do not see yet | A group message kept from the player's view |
| 9.4 | You stop the group, or change who is in it | What she owes ends; an invitation at the table |

### 9.1 A typing bubble under her name

The bubble says that she owes the group an answer that you can expect; it is a sign for you only.

| Sign | What it means | Where it is told |
|---|---|---|
| A typing bubble for her in the group | She owes an answer to a message that you can see. | Here |
| No bubble, and no message either | A message has come that you are not shown yet, because the scene holds unread text. | §9.3 |
| Blue ticks on your group message | Every active member has answered, she among them. | §7.7 |
| A notification with her line, over the chat | She said something in the scene. After your own group message her first line is shown at once; a further line waits in line. | C03 §9.4 |
| A picture of her on her phone, in the scene | Her group call runs or is held. | C03 §9.7 |

```mermaid
sequenceDiagram
    autonumber
    participant R as Ren
    participant G as Weekend group
    participant N as Narrator
    participant P as You
    participant M as Mia
    N->>P: asks "Skip to the evening?" and waits for your answer
    Note over P: you have read everything
    R->>G: 12:05 "Where are you now?"
    G->>P: Ren's message appears at once
    Note over G: the group shows a typing bubble for Mia
    Note over M: no run of hers starts while the Narrator's round is open
    P->>N: you accept
    G->>M: 19:00, the round is over, Ren's message with its 12:05 time
    M->>G: her answer, and the bubble goes
```

4: Mia is not writing yet. The bubble shows what is owed, not what her model does.

**The rules**

*The bubble*

| What holds | Id |
|---|---|
| While a member who is with the player owes an answer in a group, and the message she owes it to is shown to the player, the group shows a typing bubble for her. | `C04-F5` |
| The bubble shows while the message waits for her behind the Narrator's open round, and while she writes. It is worked out from the same record as "she still owes an answer". | `C04-F5` `reading` |
| While a message is kept from the player's view, the group shows no bubble for her answer to it (→ §9.3). | `D89-13.42` `reading` |
| The bubble stays for a member who is not with the player and has been called. | `D89-13.43` `reading` |
| No character is shown a bubble, and none is called because of one. | `D89-13.43` `reading` |

*The frontend says what the situation is*

| What holds | Id |
|---|---|
| The frontend always shows the real status. The status of a character is read from her tool calls. | `SP59-A1` `SP59-A16` |

**Edges**

| If | Then | Id |
|---|---|---|
| Her answer is held because scene text was written after the message was shown | The message stays shown, and the bubble stays until her answer goes out. | `C04-F5` `reading` |
| The group is stopped, or she is removed from it | The bubble goes (→ §9.4). | `C04-D7` |

**Not settled.** Nothing.

**Told elsewhere.** What makes her run start at the table → C03 §9.1. The picture of her on her phone → C03 §9.7.

**History.** Changed since v4: v4 had no bubble; a member at the table was not called at all. Changed 2026-11-16: the row of the notification says that only her first line is shown at once.

### 9.2 The others wait for her

A round of the group waits for her answer, and the other members are not called again until it has gone out.

| When | The round |
|---|---|
| Her answer goes out | goes on with it. |
| You interrupt, and her held answer is void | still waits: she answers again. |
| She is separated from you before she has answered | stops waiting: she answers later, as an ordinary member. |

```mermaid
sequenceDiagram
    autonumber
    participant R as Ren
    participant O as Noa
    participant G as Weekend group
    participant M as Mia
    participant P as You
    Note over P: you have read 3 of 6 sentences
    R->>G: 12:05 "Are you there yet?"
    G->>O: round 1
    G->>M: round 1, with sentences 4 to 6
    O->>G: 12:06 "I'm still at home."
    M->>G: group tool, "Almost there."
    Note over G,M: held until you have read on
    Note over R,O: the round waits for Mia. Ren and Noa are not called again meanwhile
    P->>G: you read on to sentence 6
    G->>R: round 2, the replies of Noa and Mia
    G->>O: round 2, Mia's reply
```

4: you do not see this exchange until you have read on (→ §9.3).

**The rules**

*She is a member like the others*

| What holds | Id |
|---|---|
| A member who is with the player is called in every round of a group, like the other members. | `C04-D1` `C04-D4` `reading` |
| The player's message goes to every active member at once, members at the table included. Members who are elsewhere receive it at once, also when it cuts the scene. | `C04-D1` `C04-D3` `reading` |
| She answers the group once in a run, like every member: a second answer is refused (→ §4.2). At the table this matters more, because her line in the scene wakes the Narrator, and it may go on writing while things happen in the group in parallel (→ C03 §9.4). | `D89-14.13` `D89-14.14` |

*The round waits*

| What holds | Id |
|---|---|
| A group round waits for a present member's answer from the moment the message arrives for her. The other members pause until then; this freezing is accepted. | `C04-D15` |
| The wait covers the time her message waits behind the Narrator's open round and the time her answer is held. | `C04-D15` |

**Edges**

| If | Then | Id |
|---|---|---|
| A change of place separates her from the player before she has answered | She is an ordinary member again and answers after her leave reflection. Her reply is counted along the chain (→ §7.4). | `C04-D4` `SP59-C35` |
| The player's message comes while her reflection is being written | It shows one tick for her until the reflection is written. | `C04-F1` `SP59-C40` |
| The Narrator starts a round while she is answering another member's message | Her run ends; the answer she owes waits again, and the round of the group waits with it (→ C03 §9.8). | `C04-D15` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** When another member's message reaches her → C03 §9.6 "Ren writes in the group". The hold on her answer → C03 §9.7 "Her message waits until you have read on".

**History.** Changed since v4: v4 did not call her in any round, and rounds did not wait for her. Changed 2026-11-16: one answer to the group in a run, and why.

### 9.3 A message in the group that you do not see yet

While the scene holds text that you have not been shown, a message of another member is kept from your view in a group with a member at your table; it appears when you have read on.

| When | The group shows you |
|---|---|
| Ren writes while you have unread text | nothing: no message, no bubble, no unread mark. |
| Noa answers Ren meanwhile | nothing: what follows the message waits with it. |
| You read on to the last unshown sentence | Ren's message with its true time, Noa's after it, then Mia's answer. |
| You interrupt, she leaves, or the world is opened again | the messages, at that moment. They always appear in the end. |

| Sentence | 1 | 2 | 3 | 4 | 5 | 6 | Group message: Ren writes "Are you there yet?" | Her answer: Mia writes "Almost there." |
|---|---|---|---|---|---|---|---|---|
| Shown to you when Ren writes | ● | ● | ● | | | | not shown | |
| Handed to Mia, Ren and Noa | | | | | | | ● | held |
| When you have read on to 6 | ● | ● | ● | ● | ● | ● | appears | goes out |

Heavy line after sentence 3: you have read to here.

1. **You** have read 3 of 6 sentences.
2. 12:05 **Ren** writes in the weekend group.
   Mia and Noa receive it at once. Your group shows nothing.
3. **You** read on to sentence 6.
4. **The group** shows Ren's message, stamped 12:05, and the unread mark fires.
   Mia's held answer goes out after it.

**The rules**

*Told in C03*

| What holds | Id |
|---|---|
| In a group with a member who sits with the player, a message of another member is not shown to the player while the scene holds text the player has not been shown. Only the player's view is delayed. The rule is told in full in C03 §9.7. | `D89-13.42` |
| The group's unread mark and its notification fire when the message appears, not when it arrives. | `D89-13.42` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| Nobody of that group sits with the player | Nothing is kept from view: the message appears at once. | `D89-13.42` |
| The message is a meeting proposal | It is kept from view like any group message, and may expire meanwhile (→ C03 §9.9). | `D89-13.45` |

**Not settled.** Nothing.

**Told elsewhere.** The rule in full, with every moment at which the message appears → C03 §9.7 "Her message waits until you have read on".

**History.** The rule is from D89 part 13, messages 42 and 43; v4 did not have it.

### 9.4 You stop the group, or change who is in it

A stop, or her removal from the group, ends what she owes there.

| You do | For the member at your table |
|---|---|
| Press the group's stop button | What she owes ends; a held answer is dropped; the bubble goes. |
| Remove her from the group | The same. |
| Invite her into a group | She learns it with her next run and owes no answer. |
| Say aloud "text Ren that we are late" | She may write to the group; that is a chain of its own, counted from zero. |

1. **Ren** writes in the weekend group, and Mia's answer is held at your table.
2. **You** press the group's stop button.
3. **Mia's** held answer is dropped, and the bubble goes.
   Nobody ever sees that answer.
4. **Ren** writes again later.
   Mia is called for it like every member.

**The rules**

*What she owes ends*

| What holds | Id |
|---|---|
| A group stop, or her removal from the group, ends what a present member owes: a held answer is dropped, and the bubble goes. | `C04-D7` `SP59-C39` |
| A stop is not a mute: a later message of the group reaches her again. | `C04-D4` `C04-D7` |

*Joining and opening*

| What holds | Id |
|---|---|
| A present character who is invited into a group learns it with her next run and owes no answer. From then on she is a member under the same rules. | `C04-D6` `SP59-C39` |
| A conversation that she opens herself from the table is a chain of its own, and the round cap counts from zero. | `SP59-C35` |

**Edges**

| If | Then | Id |
|---|---|---|
| She has joined a group meeting from the table and the group is then stopped | Her join, if it had gone out, stays: committed calls are kept. A join that was still held is dropped. | `C04-D7` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** The group's stop button → §8.2. A quit, a rewind or a compaction while she owes an answer → C03 §9.10.

**History.** Changed since v4: these cases did not exist, because a member at the table was not called.

## Part III — She writes first; meetings; mail

## C04 §10 — Check-ins

A check-in is the Scheduler calling a character, from time to time, so that she can write to you first if she wants to.

Without it a character would speak only when spoken to. A message of her own is an opportunity for her, never a duty.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 10.1 | She writes to you first | Check-in; who may write first; the check-in settings |
| 10.2 | No check-in comes | Skipped while present; functional characters; the clock |
| 10.3 | You leave her messages unanswered | The check-in pause |

### 10.1 She writes to you first

The Scheduler calls her; she answers the call with a tool, by writing you a DM or by saying that she sends nothing.

| When | What happens |
|---|---|
| She writes | You get a DM from her, like any other. |
| She sends nothing | You notice nothing. Ten of these in a row, and the engine refuses the next (→ C03 §6.6). |
| You have switched check-ins off | No character is called for one. |

```mermaid
sequenceDiagram
    autonumber
    participant E as Engine
    participant O as Noa
    participant P as You
    E->>O: 16:00 a check-in from the Scheduler, in the words of her world
    Note over O: her run starts, often on a cold context
    O->>E: she looks up the time and where she is
    E-->>O: the results
    O->>P: DM tool, "Are you still at the café? I'm nearby."
    Note over E: at the next check-in she may send nothing instead, with the same tool call
```

1: the check-in stays in her context like any entry, so its wording reads in character.

**The rules**

*Who may write first*

| What holds | Id |
|---|---|
| Only characters the player knows may DM the player first (→ C03 §16.6). | `C04-G1` |
| A DM of her own is an opportunity for the character, not a duty. | `C04-G1` |
| Functional characters never contact the player first. | `C04-G1` `C04-J5` |

*The call*

| What holds | Id |
|---|---|
| The Scheduler calls the character's own harness. A check-in starts a run, or enters her running run after her next tool result. | `C04-G4` |
| A check-in requires a tool call. The call writes a DM, or its field says that she wants to send nothing (→ C03 §6.4). | `C04-G4` `SP59-A10` |
| Its wording stays in her context like any entry, so it must read in character. | `C04-G4` |
| It is often a cold call: her context may have left the provider's cache. | `C04-G4` |
| "Send nothing" is counted against a limit of its own, default **10** (→ C03 §6.6). | `D89-13.31` |

*The settings*

| What holds | Id |
|---|---|
| The setting "the engine asks characters to write to you from time to time" is **on** by default. | `C04-G2` |
| Its interval is the check-in cadence setting. | `C04-G2` |

**Edges**

| If | Then | Id |
|---|---|---|
| She wants to write to you later, at a time of her choice | She cannot: an ordinary character cannot register a Scheduler item for a message. Perhaps V2. | `C04-G5` |
| A check-in arrives while she is in a run | It enters after her next tool result (→ C03 §6.3). | `C04-G4` |

**Not settled.** Whether the setting "characters must write when asked" still exists (open 3). What sets the count of "send nothing" back to zero → C03, open 20.

**Told elsewhere.** What starts a run of a character who is elsewhere → C03 §6.2. The Scheduler, and the cadence → C05.

**History.** Changed since v4: a check-in requires a tool call (v4: nothing), and "send nothing" has a count of its own. The Feed, where v4 let known characters appear, is outside V1.

### 10.2 No check-in comes

Six things keep the Scheduler from calling her for a check-in.

| She | Check-in | Why |
|---|---|---|
| is elsewhere, and you know her | ✓ called | |
| sits with you | ✕ skipped | She can speak to you. The check-in is not kept for later. |
| is a functional character | ✕ never | She does not contact you first. |
| is a stranger to you | ✕ never | Only a character you know may write first. |
| is in the check-in pause | ✕ paused | You left her messages unanswered (→ §10.3). |
| is disabled | ✕ never | She is not called at all. |
| any character, while the clock stands | ✕ none | A quit or the idle pause stops fictional time. |

1. 14:30 **Mia's check-in** falls due while she sits with you.
   The Scheduler skips her. Nothing waits for her leave.
2. 15:00 **Mia** leaves the café.
3. **The next check-in** comes at its usual time, if she is elsewhere then.

**The rules**

*Skipped*

| What holds | Id |
|---|---|
| The Scheduler skips a character who is with the player. A skipped check-in is not held and is not judged again at her leave (→ C03 §7.7). | `C04-G4` `SP59-A10` |
| The Scheduler never gives a functional character a check-in. This is an engine check, not a prompt rule. | `C04-J9` `reading` |
| A disabled character is never called (→ C03 §19.3). | `C04-F1` |

*The clock*

| What holds | Id |
|---|---|
| Pressing quit pauses the clock at once, so no check-in fires. | `C04-L8` |

**Edges**

| If | Then | Id |
|---|---|---|
| "Send nothing" would be counted while she sits with the player | It cannot be: a check-in comes only while she is not present. | `D89-13.31` |
| A group she belongs to was stopped | Check-ins run as usual. | `C04-G3` |

**Not settled.** Nothing.

**Told elsewhere.** What waits and what is skipped while she sits with you → C03 §7.7. An idea for V1.5, in-world advertising mail of functional characters → sheet S3.

**History.** Changed since v4: a check-in for a character who sits with the player is skipped (v4: held and judged again at her leave, several held ones giving one prompt).

### 10.3 You leave her messages unanswered

After three DMs in a row that she wrote on a check-in and you did not answer, the Scheduler stops her check-ins until you write to her in that DM.

| When | What happens |
|---|---|
| You write to her in that DM | The pause ends at the moment you send, also if she gets the message later. |
| You write in a group, or meet her in a scene | The pause stays. |
| You ask her why she went quiet | She answers in character, from her own unanswered messages. You get no hint anywhere else. |

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Running: Noa writes after a check-in and you answer, the count is zero
    Running --> Running: Noa writes after a check-in and you do not answer, the count goes up
    Running --> Paused: the third such DM in a row stays unanswered
    Paused --> Running: you send a message in that DM
```

1. **Noa** writes to you after check-ins on Monday, Tuesday and Wednesday.
   You answer none of them.
2. **The Scheduler** gives Noa no further check-ins.
   Her reminders, meeting notices and everything else go on.
3. **You** write to her on Friday.
   > DM — You: "Sorry, busy week."
4. **The pause** ends with your message. Her check-ins come again.

**The rules**

*The pause*

| What holds | Id |
|---|---|
| When a character's DMs written after check-ins have gone unanswered by the player N times in a row, the Scheduler stops giving that character check-ins until the player writes to her in that DM. | `C04-G3` |
| N is a setting, default **3**, minimum **1**, available only while check-ins are on. | `C04-G3` |
| "Answered" and "lifts the pause" read the moment the player sent the message, not the moment it is delivered to her. | `C04-G3` |

*What counts, and what lifts it*

| What holds | Id |
|---|---|
| Only DMs she wrote after a check-in count. A message after a meeting notice, after the outcome of a consent window or after any other engine notice never counts. | `C04-G3` |
| Only a player message in that DM lifts the pause. A group message or a meeting in a scene does not. | `C04-G3` |
| There is no slowing down before the pause. | `C04-G3` |

*What it touches*

| What holds | Id |
|---|---|
| The pause holds back only check-ins: never the presence refresh or other Scheduler items, never an engine notice to the character. | `C04-G3` |
| The player gets no hint anywhere. The player may ask, and the character answers in character from her own unanswered messages. | `C04-G3` |
| The pause is a durable ledger event, rebuilt with the world on a rewind. | `C04-G3` |

**Edges**

| If | Then | Id |
|---|---|---|
| She wrote at 14:00 after a check-in, was brought into your scene at 14:05, and you answer her DM at 14:06 | Your answer waits for her leave, but for the pause it counts as answered at 14:06. | `C04-G3` |
| You rewind to a time at which the pause held | It holds again until you write; the threshold that is set then applies at the next count. | `C04-G3` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** A rewind, as chat shows it → §14.4.

**History.** The content is that of v4.

## C04 §11 — Agreeing to meet, in chat

A meeting agreed by message is registered by the character with the event tool of that chat, and you decide in a consent window.

The meeting rules themselves, with deadlines and reminders, live in C05; this chapter tells what the conversation shows.

The situations of this chapter:

*In a DM*

| § | The case | The word a search looks for |
|---|---|---|
| 11.1 | Which tool, in which place | Event tools named by place; who registers a meeting |
| 11.2 | She proposes to meet, in a DM | The meeting tool returns at once; the consent windows |
| 11.3 | You do not answer the window | The alert bar; every outcome leaves a line |
| 11.4 | She offers to come to you | The "she comes to you" window |
| 11.5 | She is far away | Travel time; the limit of the "now" windows |

*In a group, and afterwards*

| § | The case | The word a search looks for |
|---|---|---|
| 11.6 | A meeting is proposed in a group | The group event tool; the group consent window |
| 11.7 | A meeting is called off, or time jumps past it | The cancel tool; skipped events |
| 11.8 | What she knows of her open meetings | The list of open tasks; no idle timer |

### 11.1 Which tool, in which place

The event tools are named for the place of the conversation, and she uses the one of the place where the request came from.

| Where you agree | Who registers the meeting | With what |
|---|---|---|
| At the table, in a scene | the Narrator | its own registration, from her attempt |
| In a DM | she | the event tool of the DM |
| In a DM, when you say that you are coming to her, also right now | she | the event tool of the DM; you get the button to go there |
| In a group | she | the group event tool |
| A DM event tool, called while she sits with you | ✕ refused, with the reason | |
| The Narrator's registration, for a character who has left the table | ✕ refused, with the reason | |
| With someone who is not in the scene with you | she, in a DM or a group | her own event tool; the Narrator's call takes only characters who are in the scene |

1. **You** ask Noa by DM to meet on Saturday.
2. **Noa** calls the event tool of the DM. She registers the meeting herself.
3. **You** ask Mia the same at the café table.
4. **Mia** states the plan with attempt, and the Narrator registers it (→ C03 §7.5).
5. **You** DM Ren.
   > DM — You: "Where are you? I'm coming over."
6. **Ren** calls the event tool of the DM, although it is for right now.
   You get the button to go there.
7. **You** ask Ren only where he is, and walk there without telling him.
   He may have moved on by then: nothing was registered.
8. **You** sit with Mia and want Ren, who is elsewhere, to join you tomorrow.
   The Narrator cannot register that with Ren. You ask him by DM or in the group, and he calls the event tool himself.

**The rules**

*By place*

| What holds | Id |
|---|---|
| The event tools are named by where the conversation is: the scene, a DM, a group. She chooses by where the request came from, never by which tool fits better. | `D89-13.45` `C04-H8` |
| In chat the character registers the meeting herself with the event tool, which is described to her in objective words. | `C04-H8` |
| A call in the wrong place is refused, and the refusal says why (→ C03 §5.2). | `D89-13.45` |
| The meeting tool is the tool that D89 part 10 calls the task tool. Its names wait for the naming round. | `C04-H1` `reading` |

*Her skill text*

| What holds | Id |
|---|---|
| Inside a scene she does not register events: that is handled for her and sent to her later. In a DM and in a group she has to propose or accept with the tool, so that the others on the communication device can see it. | `D89-14.8` |
| She always calls the event tool when the player wants to come to her, also when it is for right now. Every plan to meet goes through the tool, and the player then has the button to go there. | `D89-14.9` |
| The button is the consent window that the call shows (→ §11.2). | `D89-14.9` `reading` |
| A player who goes to her without telling her has no claim that she is still there. V1 has no further protection; freezing her place is the owner's fallback (→ C03 §7.1, C03 sheet S3). | `D89-14.10` |

*What the Narrator does*

| What holds | Id |
|---|---|
| For a character who is not in the scene the Narrator registers nothing: she has not agreed. | `C04-H8` `reading` |
| The Narrator's event call is refused for a character who is no longer in the scene, and the refusal tells it to register the event with those who are there. It registers only when every character in the event is fully sure, and then at once (→ C03 §7.5, C02). | `D89-14.7` |
| The Narrator's event call takes only characters who are in the scene at the call. A meeting with someone who is elsewhere goes through a DM or a group, where she calls the event tool herself. | `D89-14.7` `D89-15.1` `reading` |
| Characters cannot DM or whisper each other in V1, so a meeting between characters without the player comes only from a group, by a member's call, or from a scene, by the Narrator's call. | `D89-14.7` `D89-14.8` |
| The reason that a character later arrives with is the reason field of the task that brought her, whoever registered it. | `C04-H8` |

**Edges**

| If | Then | Id |
|---|---|---|
| You tell her at the table to accept a proposal that stands in a group | The Narrator calls her, and she makes the group call in that run (→ C03 §9.9). | `C04-D9` |

**Not settled.** Nothing.

**Told elsewhere.** A meeting agreed face to face → C03 §7.5 "You agree to meet, face to face". Where each tool works → C03 §5.2. The rule in full → C05 and C02.

**History.** Changed since v4: v4 had one meeting tool, refused wherever she was present. Changed 2026-11-16: she calls the event tool whenever you say that you are coming, also right now; the Narrator's call is refused for a character who has left; what her skill text says. Changed 2026-11-18: the Narrator's call takes only characters who are in the scene, shown in the table and the steps.

### 11.2 She proposes to meet, in a DM

Her tool call returns at once and you get a consent window; she goes on writing and learns the outcome later, as a notice.

| The window | What it offers |
|---|---|
| "She comes to you" | She travels to where you are (→ §11.4). |
| "Go now" | The meeting starts now (→ C05). |
| "Add to tasks" | The meeting is put into your tasks, for its time. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant O as Noa
    P->>O: DM "Shall we go to the market together?"
    O->>E: event tool of the DM, Saturday 8:00, at the market
    E-->>O: at once, "the consent window is shown, you will be told the outcome"
    E->>P: the consent window "add to tasks", with accept and decline
    O->>P: DM tool, "I've put it down. See you there!"
    P->>E: you accept
    E->>O: a notice with the outcome, naming you and her
    Note over P: the chat history shows one line, who agreed to what, with date and time
```

3: nothing in chat blocks her turn. Which of the three windows you get is worked out in C05.

**The rules**

*Nothing blocks*

| What holds | Id |
|---|---|
| Nothing in chat blocks a character's turn for approval. The meeting tool returns at once ("the consent window is shown; you will be told the outcome"), and her run goes on as usual. | `C04-H1` |
| The outcome arrives later as a notice (→ C03 §6.2). | `C04-H1` |

*The windows*

| What holds | Id |
|---|---|
| Every meeting call in chat shows one of three consent windows with accept and decline: "she comes to you", "go now" or "add to tasks". Which one is computed in C05. | `C04-H2` |
| Meetings never go to the Inbox. | `C04-J1` |

*The outcome*

| What holds | Id |
|---|---|
| Each outcome (accepted, declined, expired, unanswered) leaves a short objective line in the chat history, with names and the fictional date and time. | `C04-H4` |
| The character receives her own notice, which names the people involved and which the player does not see. | `C04-H4` |

**Edges**

| If | Then | Id |
|---|---|---|
| The outcome notice falls due while she sits with you | It starts no run of hers; if it still holds, it reaches her with her next run (→ C03 §7.7). | `SP59-A10` `reading` |
| Moves are to be approved automatically | That is the Auto switch of the Narrator's harness, not a chat setting (→ C02, C11). | `C04-H1` |

**Not settled.** Nothing.

**Told elsewhere.** How the three windows are chosen, and the deadlines → C05.

**History.** The content is that of v4.

### 11.3 You do not answer the window

A window that you leave unanswered becomes an alert bar at the top of that conversation, and you can go on chatting under it.

| You do | The window |
|---|---|
| Keep typing, in chat or in the scene | stays open: typing never refuses a chat window. |
| Close the alert bar | counts as declined, after a confirmation. |
| Nothing, until it runs out | closes as expired or unanswered, with a line in the history. |

```mermaid
flowchart TD
    A["A consent window is shown in the DM"] --> B{"What do you do?"}
    B -->|"Accept"| C["A line in the history. She gets a notice: accepted"]
    B -->|"Decline"| D["A line in the history. She gets a notice: declined"]
    B -->|"Go on chatting"| E["The window becomes an alert bar on top of the DM"]
    E --> F{"And then?"}
    F -->|"You close the bar and confirm"| D
    F -->|"Its time runs out"| G["A line in the history. She gets a notice: expired or unanswered"]
```

1. **Noa** proposes a meeting, and the window appears.
2. **You** write on about something else.
   The window moves to the alert bar.
3. **You** close the bar. A small prompt asks whether you mean to decline.
4. **Noa** receives a notice that names you and says that you declined.

**The rules**

*The alert bar*

| What holds | Id |
|---|---|
| If the player keeps chatting without answering, the window becomes an alert bar at the top of that conversation. The player can still reply. | `C04-H2` |
| Closing an alert bar means declining, confirmed by a popup or a tooltip. | `C04-H2` |
| Typing, in chat or in the scene, never refuses a chat consent window. Only the Narrator's consent windows in the scene treat typing as a refusal. | `C04-H2` |

*The notice she gets*

| What holds | Id |
|---|---|
| The notice names the people involved. It never says "the other side". | `C04-H4` |
| The state "invitation sent, not yet accepted" lives in the chat history. | `C04-H7` |

**Edges**

| If | Then | Id |
|---|---|---|
| You write in a group with a member at your table while a consent window of the Narrator is open in the scene | That window goes, and the scene falls back to the last text box (→ C03 §9.3). A chat window is not touched. | `SP59-A4` |

**Not settled.** Nothing.

**Told elsewhere.** The Narrator's consent windows → C02.

**History.** The content is that of v4.

### 11.4 She offers to come to you

The window "she comes to you" offers her trip to where you are; if you accept, she sets out at once and you stay where you are.

| When | What happens |
|---|---|
| You accept | She sets out at the press. You are not moved, and no time is added. |
| 5 fictional minutes pass | The window expires. |
| You leave the place | The window expires at once. |
| You look at the scene instead of the chat | The pending window shows there too, with a countdown. |

```mermaid
sequenceDiagram
    autonumber
    participant O as Noa
    participant E as Engine
    participant P as You
    O->>E: event tool of the DM, "I'll come over"
    E->>P: the window "Noa wants to come to you (the café, about 12 minutes) · Yes / No, thanks"
    Note over P: it has its own colour among the alert bars, and counts down in the scene view too
    P->>E: you move on to the park before answering
    E--xP: the window expires at once
    Note over P: the greyed window in the history says "unanswered", never "you left"
    E->>O: a notice, the offer was not answered
```

**The rules**

*The window*

| What holds | Id |
|---|---|
| It offers the character's trip to the player's current site, with a suggested text like "{name} wants to come to you ({place}, about {N} minutes) · Yes / No, thanks". The final text is in the i18n catalogue. | `C04-H3` |
| It has its own colour in the alert bars. | `C04-H3` |
| Pressing it does not move the player and adds no time. The character sets out at the press. | `C04-H3` |

*Its end*

| What holds | Id |
|---|---|
| It expires after its own setting, default **5** fictional minutes, and at once when the player's committed move leaves the window's site. | `C04-H3` |
| The greyed window in the history shows "unanswered", never "you left". | `C04-H3` |
| Because 5 minutes is short, the frontend also shows a pending "she comes to you" window in the scene view, with a countdown. | `C04-H3` |

**Edges**

| If | Then | Id |
|---|---|---|
| She arrives while the Narrator is stopped after a cut | The arrival notice waits for the Narrator's next start, and whether the two have met is judged at the end of its first round (→ C02, C05). | `SP59-A9` |

**Not settled.** Whether the "unanswered" item is created together with the window, with a stored due time, is a research item.

**Told elsewhere.** Her trip, and her arrival in your scene → C05, C02.

**History.** The content is that of v4.

### 11.5 She is far away

She can check where she is and how long the way takes before she proposes; an offer to meet now is refused when the way takes more than 2 fictional hours.

| Travel time | "She comes to you", "go now" | "Add to tasks" |
|---|---|---|
| up to 2 fictional hours | ✓ | ✓ |
| more than 2 fictional hours | ✕ refused, with the real travel time | ✓ |

1. **You** DM Noa.
   > DM — You: "Come over?"
2. **Noa** calls the event tool for "she comes to you".
   It is refused: the way takes three hours.
3. **Noa** tells you in her own words.
   > DM — Noa: "I'm far out right now. Another day?"
4. **You** answer.
   > DM — You: "We'll wait for you."
5. **Noa** registers an "add to tasks" meeting at your place, three hours from now.

**The rules**

*Before she proposes*

| What holds | Id |
|---|---|
| In DMs a character can look up where she currently is and has a travel-time tool, so she can check before proposing a meeting (→ C03 §14.4). | `C04-H5` |

*The limit*

| What holds | Id |
|---|---|
| Both "now" windows ("she comes to you" and "go now") are refused when the travel takes more than **2** fictional hours. The meeting tool then returns the real travel time. | `C04-H5` |
| The character says it in her own words. | `C04-H5` |
| If the player answers "we'll wait for you", the character registers an "add to tasks" meeting at the player's current place at now plus the travel time. | `C04-H5` |

**Edges**

| If | Then | Id |
|---|---|---|
| The code of this path is written | It needs special tests. | `C04-H5` |

**Not settled.** Nothing.

**Told elsewhere.** Where she is, and how long the way takes → C03 §14.4.

**History.** The content is that of v4.

### 11.6 A meeting is proposed in a group

A proposal in a group must be answered by every member with the group event tool, and you accept or decline for yourself in the group's consent window.

| When | What happens |
|---|---|
| Members who are elsewhere are still answering | The window cannot be pressed yet. |
| All of them have finished | You can press. The window shows who takes part. |
| A member at your table has not answered yet | You can press all the same. She may still join for 2 fictional hours. |
| You accept | That counts like a message of yours in the group. |

```mermaid
sequenceDiagram
    autonumber
    participant R as Ren
    participant G as Weekend group
    participant O as Noa
    participant M as Mia
    participant P as You
    Note over M,P: in this case Mia is at home too
    R->>G: group event tool, proposes "Meet at the pier, Saturday at three?"
    G->>P: the consent window, not yet pressable
    G->>O: the proposal
    G->>M: the proposal
    O->>G: group event tool, declines, "I work on Saturday"
    M->>G: group event tool, joins
    G->>P: the window can be pressed. "Taking part" lists Ren and Mia
    P->>G: you accept
    G->>R: the tool's result reminds each member that the talk about it can go on in the group
```

**The rules**

*Every member answers*

| What holds | Id |
|---|---|
| An event that is discussed in a group is handled with the group event tool. | `C04-H1` `C04-H8` |
| Every member must answer a group event with the tool, also when she declines. The silent value is allowed. | `C04-D9` `SP59-C33` |
| The tool's result reminds her that she can go on discussing the event in the group. | `C04-D9` `SP59-C34` |

*The window of a group*

| What holds | Id |
|---|---|
| The group's meeting consent window can be pressed only once every member called in that round has finished. A member whose run was stopped counts as finished. | `C04-D10` |
| It then shows the final participants, as an instant hover list on "taking part". | `C04-D10` |
| A member who sits with the player does not hold the window: the player may accept before she has answered. | `C04-D10` `reading` |
| The player's accepting counts like the player's message in that group (→ C03 §9.9). | `SP59-A14` |

**Edges**

| If | Then | Id |
|---|---|---|
| A member at the table joins after the player has accepted | She joins late, with one line in the group's history. For her the proposal expires **2** fictional hours after it was made. | `C04-D10` `reading` |
| The series reaches the cap before every member has answered the proposal | One extra round runs for them (→ §8.4). | `C04-D9` |
| The proposal comes while you have unread scene text and a member sits with you | You are shown it when you have read on (→ §9.3). | `D89-13.45` |

**Not settled.** Nothing.

**Told elsewhere.** A proposal while a member sits with you, in full → C03 §9.9 "Ren proposes a meeting in the group".

**History.** Changed since v4: every member answers with the tool; a member at the table can propose, join or withdraw.

### 11.7 A meeting is called off, or time jumps past it

The members of a group can cancel a group meeting among themselves, without your consent.

| When | What you see |
|---|---|
| Every character who takes part has called the cancel tool | The meeting leaves your tasks, with a notification. |
| Only some of them have | The meeting stands. |
| A time jump goes past a proposal that nobody answered | It is handled like any skipped event; the notices come in the group, or in the DM where it was made. |

```mermaid
sequenceDiagram
    autonumber
    participant R as Ren
    participant G as Weekend group
    participant O as Noa
    participant P as You
    Note over G: Ren, Noa and you meet at the pier on Saturday at three
    R->>G: cancel tool, "The pier is closed on Saturday."
    G->>O: Ren's cancel
    O->>G: cancel tool, agrees
    G->>P: a notification, the meeting is cancelled and gone from your tasks
    R->>G: group event tool, proposes Sunday instead
```

4: you were not asked. You can answer the Sunday proposal like any other.

**The rules**

*Cancelling*

| What holds | Id |
|---|---|
| Members can cancel an event in the group. Every character who takes part has to call the cancel tool and agree. | `C04-H9` |
| The player's consent to a cancel is not needed: the event then goes from the player's frontend, with a notification. | `C04-H9` |
| Members can register an event again afterwards. | `C04-H9` |

*A time jump*

| What holds | Id |
|---|---|
| A proposal that a time jump went past follows the pipeline for skipped events. Its notices are sent in the group chat, or in the DM where it was made privately. | `SP59-C36` |

**Edges**

| If | Then | Id |
|---|---|---|
| A proposal expired while it was kept from your view | A character who receives the expiry in the tool's result can propose it again (→ C03 §9.9). | `D89-13.45` |

**Not settled.** How a cancel reaches a member who sits with you → C03, open 7. Whether a meeting agreed in a DM can be cancelled with a tool, and by whom (open 5).

**Told elsewhere.** Skipped events → C05.

**History.** The cancel is from D89 part 13; v4 did not have it.

### 11.8 What she knows of her open meetings

She has the full list of her open meetings and tasks with you from her first call, and again in every fresh context after a reflection.

| A meeting was registered | How she learns of it |
|---|---|
| by herself, in a chat | It is in her context from her own call. |
| by the Narrator, in a scene she sits in | It is in her context already; no notice. It appears in her list when she leaves: she is asked to update her entries of coming tasks, and the Engine calls her about it. |
| later, outside any scene she is in | A calendar notice, with her next run. |
| any of them, after her context was shortened | The full list, at the start of the fresh context. |

1. **You and Mia** agree at the table on Saturday at three.
   The Narrator registers it. Mia gets no notice.
2. **Mia** leaves.
   The Engine calls her: she updates her entries of coming tasks and writes her reflection.
3. **Her fresh context** begins with the list of her open tasks. Saturday at three is on it.

**The rules**

*The list*

| What holds | Id |
|---|---|
| A character receives the full list of her open meetings and tasks with the player at her first call and in every new context after a compaction or reflection (→ C03 §12.5). | `C04-H6` |
| Tasks that the Narrator registered are in the list like her own. | `C04-H6` |
| A task registered later, outside a scene she is in, reaches her as a calendar notice in her next run. | `C04-H6` |
| A task that the Narrator registers in the scene she is in brings no notice: it is already in her context. It appears in her list of open tasks when she leaves. | `C04-H6` `D89-15.1` |
| She already holds entries of coming tasks in her memory. At her leave she is asked to update them, and the engine calls her about it (→ C03 §7.5). | `D89-15.1` |
| That call is her leave reflection, and the full list stands in the fresh context after it. | `D89-15.1` `reading` |

*No timer*

| What holds | Id |
|---|---|
| There is no idle countdown in chat. A chat reflection starts at a line, never at a timer (→ C03 §12.1). | `C04-H7` |

**Edges**

| If | Then | Id |
|---|---|---|
| The world is rewound | No list is sent: her rebuilt context holds what was delivered. | `C04-H6` |
| The time of the meeting has come | The engine moves her to the meeting place (→ C03 §7.5, C05). | `SP59-A10` |

**Not settled.** Whether she also receives the list when she enters a scene (open 4).

**Told elsewhere.** What a fresh context holds → C03 §12.5 "What she still has afterwards".

**History.** Changed since v4: that a meeting from her own scene is in the list after her leave, with no notice, was a reading and is confirmed. Changed 2026-11-18: a meeting registered at her table appears in her list when she leaves; she is asked to update her entries of coming tasks, and the engine calls her about it.

## C04 §12 — The Inbox and the mail of institutions

The Inbox is where mail arrives: news from an institution after you did business there, and messages of the engine itself.

A mail is a consequence that takes time. What happens at once is told in the scene, and meetings never come by mail.

**More people.** Ms Tan is the clerk at the City Estate agency.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 12.1 | What lands in your Inbox | Inbox sources; engine mail |
| 12.2 | You want to write back | "noreply"; who has a mailbox; institutions |
| 12.3 | The agency writes to you after your visit | An institution's mail is written when the Scheduler calls |
| 12.4 | You rewind before the mail has come | A rewind between registering and sending |
| 12.5 | Who can read the agency's mail | Who can look an institution's mail up |

### 12.1 What lands in your Inbox

Two kinds of mail arrive in V1: mail of institutions and mail of the engine.

| Mail | Sender, for example | In V1 |
|---|---|---|
| News from an institution: an update, a decision, information | `noreply@cityestate.welnet` | ✓ |
| A message of the engine, such as a failed image generation | `noreply@weltari.engine` | ✓ |
| Replies to your comments on the map | | ✕ V1.5 |
| Mail that repeats on a timer | | ✕ |
| Anything about a meeting | | ✕ never: meetings live in chat and in your tasks |

1. **You** apply for a flat at the City Estate agency in the afternoon.
2. 18:00 **A mail** of the agency arrives in your Inbox.
   > Inbox — City Estate: "Your application has been approved."
3. **You** read it. There is no way to answer.

**The rules**

*The Inbox*

| What holds | Id |
|---|---|
| The Inbox is in V1. It is the channel for feedback from functional scenes (the scene at a functional place) and from the engine: consequences of scene interactions that are not immediate. | `C04-J1` |
| Meetings never go to the Inbox. | `C04-J1` |

*Sources*

| What holds | Id |
|---|---|
| V1 sources: mail from institutions (updates, information), from an address like `noreply@cityestate.welnet`; and engine mail, an image-generation failure from `noreply@weltari.engine` for example. | `C04-J3` |
| V1 has no mail that repeats on a timer. A mail comes because something happened, and an institution's mail has one due time, which its functional character registered. | `C04-J3` |
| Replies to the player's map comments come in V1.5. | `C04-J3` |

**Edges**

| If | Then | Id |
|---|---|---|
| A mail arrives while you read the scene | It is unread until you open it; whether read marks are events of the ledger is a research item. | `C04-F3` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** How an institution's mail comes about → §12.3.

**History.** The content is that of v4.

### 12.2 You want to write back

You cannot answer a mail, and you cannot write to an institution; for business you DM its clerk.

| You want to reach | By DM | By mail |
|---|---|---|
| Noa, an ordinary character | ✓ | ✕ she has no mailbox |
| Ms Tan, the clerk | ✓ for business | ✕ |
| City Estate, the institution | ✕ | ✕ |
| The sender of a mail in your Inbox | ✕ | ✕ every mail is "noreply" |

1. **The agency's mail** says that a document is missing.
2. **You** cannot answer it.
3. **You** DM Ms Tan, who is among your contacts since your visit.
   > DM — You: "Which document do you still need?"
4. **Ms Tan** answers in the DM. She never writes to you first.

**The rules**

*No answer*

| What holds | Id |
|---|---|
| V1 mail is all "noreply": the player cannot answer Inbox mail. | `C04-J2` |
| The player cannot DM or mail an institution. | `C04-J5` |

*Who has what*

| What holds | Id |
|---|---|
| Ordinary characters have no mailbox in V1; they write DMs. | `C04-J5` |
| The player can DM a functional character, for business. Functional characters never contact the player first. | `C04-J5` |
| An institution's mail goes out under the institution's address, so for the player the sender is the institution. | `C04-J5` `reading` |

*Institutions*

| What holds | Id |
|---|---|
| A functional character or a functional place can act as an institution. Each place may belong to an institution, like a headquarters. | `C04-J4` |
| V1 has a minimal institution table. The places' institution field exists but may stay empty, and can be filled later. | `C04-J4` |

**Edges**

| If | Then | Id |
|---|---|---|
| You have not met the clerk yet | She is no contact; she becomes one when she appears in a scene with you at her place (→ C03 §17.1). | `C04-J6` |

**Not settled.** Nothing.

**Told elsewhere.** Functional characters → C03 §17 "Functional characters". Mail that can be answered or that starts a task → sheet S3.

**History.** The content is that of v4.

### 12.3 The agency writes to you after your visit

After your visit the clerk plans a mail with a due time; she writes the text only when that time has come, from what she knows then.

| When | What happens |
|---|---|
| She plans the mail | Only the due time is registered. No text exists yet. |
| The due time comes | The Scheduler calls her, she writes the mail, and it lands in your Inbox. |
| You are back at her counter when it falls due | The mail is cancelled; she tells you face to face (→ C03 §17.3). |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant T as Ms Tan
    participant E as Engine
    P->>T: 14:00 you apply for a flat at her counter
    P->>E: 14:20 you leave the agency
    E->>T: her leave reflection
    T-->>E: 14:22 written
    E->>T: the notice that the visit is over, her run starts
    T->>E: registers a mail to the applicant, due at 18:00, with no text
    E->>T: 18:00 the Scheduler calls her for the mail
    T->>E: writes the mail, from what she knows at 18:00
    E->>P: the mail is in your Inbox, from noreply@cityestate.welnet
```

**The rules**

*Registering*

| What holds | Id |
|---|---|
| After a business scene the functional character gets one in-world notice that the visit is over, once her leave reflection is written (→ C03 §17.2). | `C04-J7` |
| In the run that this leave notice starts she may register a Scheduler item for a mail, with its due time. | `C04-J7` |
| Nothing is written at registration: her context can change, and she can always decide anew when the mail is called for. | `C04-J7` |

*Writing*

| What holds | Id |
|---|---|
| When the item falls due, the Scheduler triggers her, and she writes the mail then, from her context at that moment. The engine puts it into the player's Inbox. | `C04-J7` |
| Inside the scene no mail is needed. | `C04-J7` |
| The Narrator does not register mail. It knows that functional characters can send mail, not that they register it. | `C04-J7` |

**Edges**

| If | Then | Id |
|---|---|---|
| The item falls due while she is with the player | It is cancelled, and after her leave reflection she gets a reminder with the real reason (→ C03 §17.3). | `C04-J7` `SP59-A20` |
| The item falls due while her leave reflection is unwritten | The Scheduler's call waits until it is written (→ C03 §17.3). | `C04-L3` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** Her side of it, and her leave notice → C03 §17.2 "After you have left her office". The Scheduler's side → C05.

**History.** Changed since v4: what a due mail does while she is with the player is decided (v4: open).

### 12.4 You rewind before the mail has come

A rewind to a time between her registering and the due time keeps the registration; the mail is written again when it falls due, and it may say something else.

| Time | The first world | After your rewind to 15:00 |
|---|---|---|
| 14:22 | She registers the mail, due at 18:00. | kept: it lies before 15:00 |
| 16:00 | — | You go back to the agency and withdraw the application. |
| 18:00 | She writes "Your application has been approved." | She is called again and writes from what she knows: the application is withdrawn. |

1. **Ms Tan** registers the mail at 14:22, and at 18:00 it arrives.
2. **You** rewind to 15:00.
   The mail of 18:00 is gone; the registration of 14:22 stands.
3. 16:00 **You** withdraw the application at her counter.
4. 18:00 **The Scheduler** calls her again.
   She writes a different mail, or decides that none is needed.

**The rules**

*After a rewind*

| What holds | Id |
|---|---|
| After a rewind to a point between the registration and the due time, the registration stays, and the mail is written again in the new world. It may differ. | `C04-J7` `reading` |
| No mail text is stored ahead, neither at the cause nor at registration. | `C04-J7` |

**Edges**

| If | Then | Id |
|---|---|---|
| You rewind to a time before 14:22 | The registration is gone too. Whether she registers a mail again is up to her, in the run after her leave. | `C04-J7` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** What a rewind does to the chats → §14.4.

**History.** The content is that of v4.

### 12.5 Who can read the agency's mail

The Narrator, the agency's own clerks, the Game Master and MCP can look an institution's mail up.

| Who | The mail of City Estate |
|---|---|
| You | ✓ in your Inbox |
| Ms Tan, a clerk of City Estate | ✓ |
| The Narrator | ✓ |
| The Game Master, MCP | ✓ these tools reach the world's data (C10) |
| Noa, an ordinary character | ✕ |
| A clerk of another institution | ✕ |

1. **You** come back to the agency a week later.
2. **Ms Tan** looks up the mail that the agency sent you.
   She does not have to remember its words.
3. **The Narrator** can look it up as well, to keep the scene true to it.

**The rules**

*Looking mail up*

| What holds | Id |
|---|---|
| An institution's mail can be looked up by the Narrator, the functional characters of that institution, the GM and MCP. | `C04-J8` |
| The GM and MCP tools reach the world's data (C10). | `C04-J8` |

**Edges**

| If | Then | Id |
|---|---|---|
| A functional character would get a check-in | She gets none (→ §10.2). | `C04-J9` |

**Not settled.** Nothing.

**Told elsewhere.** The GM and MCP → C10.

**History.** The content is that of v4.

## Part IV — Chat and the rest of the engine

## C04 §13 — Looking up old chats

A character can search the conversations she took part in, and the Narrator can search all of them when a fact is at stake.

Her context holds only the recent stretch of her chats; older words are reached by a query, not by memory.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 13.1 | She looks up what you wrote last week | The chat history query |
| 13.2 | What her search does not find | Only her past, within her horizon |
| 13.3 | The Narrator checks a fact in your chats | The Narrator may search all conversations |

### 13.1 She looks up what you wrote last week

She searches her own conversations by keywords and gets up to 20 results, each with its fictional time.

| When | What happens |
|---|---|
| Nothing matches | The result says so, and that "not found" is a fine answer. |
| More than 20 match | She may page on, up to 100 in all. |
| She has found it | It stays in her context until her next reflection. It becomes memory only if a reflection writes it down. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant O as Noa
    P->>O: DM "What was the name of that bakery you told me about?"
    O->>E: chat history query, "bakery" and "bread"
    E-->>O: 4 results, best match first, each with its time, in the original words
    O->>P: DM tool, "Linden Bakery, I wrote it to you last Tuesday."
```

2: the query counts as a look-up, of which a run has 25 (→ C03 §6.7).

**The rules**

*The query*

| What holds | Id |
|---|---|
| A character can search, by keywords, the conversations she took part in. She may search several words. | `C04-C1` |
| Up to **20** results are returned, ranked by the number of keywords matched, newest first on ties, each with its fictional time. | `C04-C1` |
| She may page on, up to the shared setting "max read at once", default **100**. | `C04-C1` |
| The result says that "not found" is a fine answer. | `C04-C1` |
| A character can always query her chat records in their original text, within her horizon. | `C04-C1` |

*What becomes of the results*

| What holds | Id |
|---|---|
| Results stay in her context until her next compaction and do not become memory unless a reflection writes them. | `C04-C1` |
| They are not stored again as ledger entries. The delivery record keeps them, because a rebuild of her context must be exact. | `C04-C1` `reading` |

*What her prompt says*

| What holds | Id |
|---|---|
| Character prompts say, in substance: if you do not know, look it up instead of inventing. | `C04-C1` |

**Edges**

| If | Then | Id |
|---|---|---|
| A group's backlog was larger than she could be handed, and older messages were marked skipped | The query still finds them (→ §7.5). | `C04-D5` `reading` |
| After a reflection a quiet conversation has nothing left in her context | Its older words are reached with the query. | `C04-L4` |

**Not settled.** Whether a query finds by keyword, by meaning or by a model's search waits for the memory-system design.

**Told elsewhere.** Everything else she can look up → C03 §14 "What she can know and look up". The limit of look-ups → C03 §6.7.

**History.** The content is that of v4.

### 13.2 What her search does not find

She looks up only her own past: not other people's chats, not what has not reached her yet.

| What Noa searches for | Found |
|---|---|
| Her DM with you, last week | ✓ |
| The weekend group, since she joined | ✓ |
| The weekend group, before she joined | ✕ |
| Your DM with Ren | ✕ |
| A message of yours that still waits for her | ✕ |
| What was said in a scene she sat in | — not chat; that is her memory (→ C03 §14.1) |

1. **You** DM Mia while she sits with you. The DM waits.
2. **Mia** searches her chats at the table for something else.
   Your waiting DM is not among the results: it has not reached her.
3. **Mia** leaves, and the DM is handed to her.

**The rules**

*Her past only*

| What holds | Id |
|---|---|
| She searches only the conversations she took part in, and a group only for the time she was a member. | `C04-C1` |
| She looks up only her past: her present is in her context, and memories are made only from valid content. | `C04-C1` |
| A query does not return a message that still waits for her. | `C04-C1` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| A message was made void by a rewind or a cut | It is not found: only valid content is searched. | `C04-C1` |
| She calls the query while she sits with the player | It works; the tool only reads (→ C03 §5.2). | `C04-B15` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** What she remembers of scenes → C03 §14.1.

**History.** The content is that of v4.

### 13.3 The Narrator checks a fact in your chats

The Narrator is never sent your chats; it can search them by keyword when it would otherwise get a fact wrong.

| What | The Narrator |
|---|---|
| Your DMs and groups, as they are written | ✕ not sent to it |
| A note about your chats when a character enters the scene | ✕ none |
| A keyword search over every conversation, with a result cap | ✓ only when a factual error could result |
| Reading through whole conversations | ✕ never in bulk |

1. **You** arranged with Noa by DM to bring a red umbrella.
2. **Noa** enters your scene.
   The Narrator has been sent nothing about the DM.
3. **The Narrator** calls Noa before it describes her.
   She knows the DM, and acts on it.
4. **The Narrator** needs the colour for its own sentence and searches "umbrella".

**The rules**

*The Narrator's search*

| What holds | Id |
|---|---|
| The Narrator's query tool covers every conversation, with a result cap. | `C04-C2` |
| It searches by keyword, as a coding agent does, never in bulk, and only when a factual error could result. The four lines of its skill text are told in C02. | `C04-C2` |
| Nothing from chat is pushed to the Narrator (→ C03 §7.8). | `C04-C2` `C04-I4` |

**Edges**

| If | Then | Id |
|---|---|---|
| The search would be done better by a small, fast reader model | That reader agent is V2. | `C04-C2` |

**Not settled.** Nothing.

**Told elsewhere.** What the Narrator knows of her chats, and why it calls her before describing her → C03 §7.8 "What the Narrator knows of her chats". The Narrator's tools → C02.

**History.** The content is that of v4.

## C04 §14 — Compaction, rewind and quit, as chat shows them

A chat shows a shortened context, a rewind or a quit only through signs that already exist: the ticks, the failure mark, and messages that are there or gone.

The rules behind them are told in C03 §12 and §13, C08 and C09; this chapter tells what you see in a chat.

The situations of this chapter:

| § | The case | The word a search looks for |
|---|---|---|
| 14.1 | Her context is shortened while you chat | Chat compacts too; what the player sees |
| 14.2 | Her reflection fails, and your DM is stuck | The notice with retry or rewind |
| 14.3 | The story is tidied up while you chat | Chat runs during the Narrator's compaction |
| 14.4 | You rewind | Chat after a rewind; replies triggered again |
| 14.5 | You quit, or close the tab | Quitting, seen from chat |

### 14.1 Her context is shortened while you chat

You see nothing of it, except that at her forced line your message stays at one tick for a short while.

| Her context reaches | What she does | What you see |
|---|---|---|
| the warning line | She reflects in the background and goes on answering. | nothing |
| the forced line | Her next call waits until her reflection is written. | your message stays at one tick, then goes on as usual |
| either line, in a group | Her wait keeps the round open. | the group shows "still talking"; the stop button works |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant O as Noa
    Note over O: her context has reached the forced line
    P->>E: DM "And then what happened?"
    Note over P: one tick
    E->>O: her reflection
    O-->>E: written, she has her shorter context
    E->>O: your DM, her run starts
    Note over P: grey double ticks, "typing…"
    O->>P: DM tool, her answer
```

2: no notice says that her context was shortened. Other characters are not affected.

**The rules**

*What the player sees*

| What holds | Id |
|---|---|
| The chat shows only states that already exist. | `C04-L5` `reading` |
| At the warning line: nothing. Ticks run as usual, and the character answers at her usual speed. | `C04-L5` |
| At the forced line: the message stays at one tick until the reflection is written and the call starts. Other characters are not affected. | `C04-L5` |
| In a group that member's wait keeps the round open, and the stop button works as usual. | `C04-L5` |
| There is no notice that a chat compaction happened. The frontend's notice at Ready stays for the Narrator's compaction. | `C04-L5` |

**Edges**

| If | Then | Id |
|---|---|---|
| A background reflection fails | It is tried once more silently, then cancelled. Chat goes on until the forced line or a manual compaction (→ C03 §12.7). | `C04-L2` |
| You write while a background reflection runs | She answers on her old context; the shorter one takes over at her next run after it is written (→ C03 §12.6). | `C04-L2` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** The lines and their numbers, and what a reflection does → C03 §12 "Reflection". What she still has afterwards → C03 §12.5.

**History.** The content is that of v4.

### 14.2 Her reflection fails, and your DM is stuck

A reflection that must finish and has failed shows itself when she is called: your DM gets a failure mark, and a notice offers retry or rewind.

| You choose | What happens |
|---|---|
| Retry | The reflection runs again. When it is written, your DM is handed to her. |
| Rewind | You go back to a time before the reflection was triggered. |
| Nothing | She cannot be called. Your DM stays as it is. |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant E as Engine
    participant M as Mia
    Note over M: 18:40 Mia has left the café
    E--xM: her leave reflection fails
    Note over P: nothing is shown yet, because nobody has called her
    P->>E: 18:45 DM "Did you get home?"
    Note over P: the DM shows a failure mark and a retry button, and a notice offers retry or rewind
    P->>E: you press retry
    E->>M: her leave reflection, again
    M-->>E: written
    E->>M: your DM, with its 18:45 time
```

3: your DM counts as a call. A call by the Scheduler does too.

**The rules**

*The notice*

| What holds | Id |
|---|---|
| If a reflection that must finish fails, the frontend shows a notice with retry or rewind when the character is actually called and is not ready. | `C04-L5` |
| The player's DM counts as a call, and so does a call by the Scheduler. | `C04-L5` `SP59-A13` |
| The waiting message shows the failure mark and the retry button, and a retry runs the reflection again. | `C04-L5` |
| The rewind that the notice offers points to a time before the reflection was triggered. | `C04-L5` |

*Which reflections must finish*

| What holds | Id |
|---|---|
| In V1 a leave reflection and a reflection at the forced line must finish. Until then she cannot be called, and messages, notices and reminders to her wait (→ C03 §10.2, C03 §12.7). | `C04-L3` |

**Edges**

| If | Then | Id |
|---|---|---|
| Nobody calls her | Nothing is shown. The failure appears only at a call. | `C04-L5` |
| A group message reaches her in that state | Her part keeps the round open; the group shows the failure for her, with retry. | `C04-L5` `reading` |

**Not settled.** Nothing.

**Told elsewhere.** Her leave reflection → C03 §10.4 "Her reflection fails". Reflections that fail → C03 §12.7.

**History.** Changed since v4: that your DM counts as a call was a reading and is confirmed; no quit reflection exists in V1.

### 14.3 The story is tidied up while you chat

While the Narrator's context is compacted, chat with characters who are elsewhere runs on; only the scene's input waits.

| During the Narrator's forced compaction | It |
|---|---|
| Your DM to Noa, at home | ✓ goes out and is answered |
| The weekend group, for Ren and Noa | ✓ runs |
| The weekend group, for Mia at your table | waits: she reflects with the scene |
| What you type into the scene | stays in the box; it cannot be sent |

1. **The scene** shows that the story is being tidied up.
2. **You** open the chat and DM Noa. She answers as usual.
3. **You** write in the weekend group.
   Ren and Noa answer. For Mia your message shows one tick until her reflection is written.
4. **The scene** is ready again, and you send what you had typed there.

**The rules**

*Chat runs on*

| What holds | Id |
|---|---|
| Chat keeps running during the Narrator's compaction. Only scene input waits, and only while a compaction blocks the scene (→ C08). | `C04-A7` |
| While a forced compaction runs, the text stays in the scene's input box and cannot be sent. Pressing send gives a reminder. | `SP59-A16` |

**Edges**

| If | Then | Id |
|---|---|---|
| A member at the table owes a group answer when the forced compaction starts | Nothing starts during it; afterwards the engine checks what she still owes and hands her the message (→ C03 §9.10). | `SP59-A17` |
| The player's group message comes while a member's reflection is being written | The scene is cut as usual, and the message shows one tick for her until the reflection is written. | `SP59-C40` |

**Not settled.** How the blocked input box looks is left to the frontend design.

**Told elsewhere.** The scene's compaction → C03 §12.2 "The scene is compacted while you play", C08.

**History.** The content is that of v4; the blocked input box is from D89 part 11.

### 14.4 You rewind

A rewind takes every chat back to the chosen time: later messages are gone, and a member whose reply was lost is called again after your first input.

| In the weekend group, rewind to 15:10 | After the rewind |
|---|---|
| Your message of 15:00 | ✓ stays |
| Mia's reply of 15:05 | ✓ stays; she is not called again |
| Ren's reply of 15:20 | ✕ gone; he is called again after your first input |
| Noa's "no reply" of 15:25 | ✕ gone, like a message; she is called again |
| Everything from 15:10 on | ✕ gone |

```mermaid
sequenceDiagram
    autonumber
    participant P as You
    participant G as Weekend group
    participant R as Ren
    participant O as Noa
    Note over G: the world is back at 15:10. Mia's reply stands, those of Ren and Noa are void
    Note over R,O: nobody is called before your first input
    P->>G: your first input, a message, "Let's make it Sunday."
    G->>R: a series starts, your 15:00 message and this one
    G->>O: the same
    R->>G: his answer, which may differ from the lost one
```

2: had your first input been a line in the scene, Ren and Noa would have been called for the 15:00 message then, under the same round cap.

**The rules**

*Group replies*

| What holds | Id |
|---|---|
| A member whose reply or silence is stamped after the chosen time is void and is triggered again after the player's first input, under the same round cap. | `C04-D14` |
| A reply or silence stamped at or before the chosen time stays, and that member is not triggered again. | `C04-D14` |
| If the first input is a message in that group, it starts a series, and the void members receive it there. | `C04-D14` |
| Silence is a tool call and a record with its own time. | `C04-D14` `C04-D2` |

*Everything else*

| What holds | Id |
|---|---|
| In the new world no model call starts before the player's first input. | `C04-A8` |
| Each character's context is rebuilt from her delivery records (→ C03 §4.4). | `C04-A8` |
| The counts of silences are read from the record, so they are right after a rewind (→ C03 §6.6). | `C04-F4` |
| The check-in pause is rebuilt with the world (→ §10.3). | `C04-G3` |

**Edges**

| If | Then | Id |
|---|---|---|
| The chosen time lies between an institution's registering a mail and its due time | The mail is written again when it falls due (→ §12.4). | `C04-J7` `reading` |
| The chosen time lies between a group message and the answer of a member at the table | The answer is owed again (→ C03 §9.10). | `SP59-A17` |
| A group was stopped | The stop point is a landing point for a rewind. | `C04-D7` |
| An open meeting stood at the chosen time | No list of tasks is sent again; her rebuilt context holds what was delivered. | `C04-H6` |

**Not settled.** Nothing.

**Told elsewhere.** Her context after a rewind → C03 §4.4 "Her context after a rewind or an edit". The cut → C03 §8.5. The rewind itself → C09.

**History.** The content is that of v4.

### 14.5 You quit, or close the tab

A quit stops the world's clock at once; what waits goes on waiting until you are back.

| When you quit | What happens to it |
|---|---|
| A check-in that would fall due | does not fire: the clock stands |
| Noa, in the middle of answering you | her run stops after the model call it is in |
| Your DM that waits for Mia's leave | goes on waiting |
| A background reflection that is already running | finishes while the program runs |
| You only close the tab | after about 30 seconds the engine stops generating and pauses the world |

1. **You** DM Noa and quit before she has answered.
2. **The clock** stands. No check-in and no reminder fires.
3. **You** come back the next day.
4. **Your DM** is handed to Noa again if her answer was lost, and she answers.
   The first call after the return costs more, because her context has left the provider's cache.

**The rules**

*The quit*

| What holds | Id |
|---|---|
| Pressing quit pauses the clock at once, so no check-in fires. | `C04-L8` |
| A closed tab is noticed through the closed connection; after about **30** seconds the engine stops generating and pauses the world (→ C03 §13.2). | `C04-L8` |
| V1 has one way to quit; "compact and leave" is outside V1 (→ C03 §13.1). | `C04-L8` |

*What runs and what waits*

| What holds | Id |
|---|---|
| A run in flight stops after its model call. A background chat reflection that is already running finishes while the program runs. | `C04-L8` `reading` |
| Waiting messages stay waiting until the player returns. | `C04-L8` `reading` |
| Characters who are not in the scene take no part in a quit and keep their own lines. | `C04-L8` `reading` |

**Edges**

| If | Then | Id |
|---|---|---|
| A group message of a member at the table is held when you quit | The held call is dropped; at the next open the answer is owed again (→ C03 §9.10). | `C04-B15` |
| The run that held your DM was stopped by the quit | The DM is back at one tick and is handed over again when the world runs (→ §5.1). | `C04-F1` `C04-E5` |

**Not settled.** Nothing.

**Told elsewhere.** A quit, and what you find when you come back → C03 §13 "A quit".

**History.** Changed since v4: the choice between "compact and leave" and "leave directly" is outside V1.

## S1 — Numbers and settings

Every number of this component, with its default and the chapter that tells it. "A setting" means that the player can change it.

| What | Default | What kind of number | Chapter |
|---|---|---|---|
| Rounds in a series (the round cap) | **3**, at most **20** | A setting. It is counted along the chain. | §8.1 |
| Extra rounds for a meeting proposal | **1** for each series | Fixed. That it is at most one is a recommendation never asked (Research items). | §8.4 |
| "Max read at once" | **100** | A shared setting: the largest backlog handed over at once, and the most results of a chat history query with paging. | §7.5, §13.1 |
| Results of one chat history query | **20** | Fixed. | §13.1 |
| "Characters must reply to every message" | **off** | A setting. On: "no reply" is refused wherever an answer is required. | §6.3 |
| Silences in a row before the engine refuses "no reply" | **20** | A setting of C03; one count for each DM and each group. | C03 §6.6 |
| "The engine asks characters to write to you from time to time" (check-ins) | **on** | A setting. | §10.1 |
| The check-in cadence | set in C05 and C11 | A setting: the interval of check-ins. v4 gives no number. | §10.1 |
| "Send nothing" on check-ins in a row | **10** | A limit of C03. | C03 §6.6 |
| Unanswered check-in DMs before the check-in pause (N) | **3**, at least **1** | A setting, available only while check-ins are on. | §10.3 |
| The "she comes to you" window | **5** fictional minutes | A setting of its own. It also ends when the player leaves the place. | §11.4 |
| The longest way for a meeting "now" | **2** fictional hours | Fixed. Beyond it both "now" windows are refused. | §11.5 |
| A group proposal, for a member at the table | **2** fictional hours | The same number as for the player. | §11.6, C03 §9.9 |
| Automatic retries of a failed model call in chat | **1**, visible | Fixed. | §5.3 |
| Silent retries of a failed background reflection | **1** | Fixed. Then it is cancelled. | §14.1 |
| The wait after a closed tab | about **30** seconds | A number of C03. | §14.5 |
| The Chat approval switch | — | Kept only for future plugin chat tools that change world data. | §4.3 |

## S2 — Texts she or the player sees

Every text that C04 v4 gives in Chinese, with the English that the chapters use. Example lines of the cases are not listed.

| The original | In English | Who is shown it | What it is | Chapter |
|---|---|---|---|---|
| 「她现在和你在一起，离开后才会看到」 | "She is with you now and will see this after she has left." | The player | The hint on a DM to a character who is with the player. A stand-in: the owner writes the final wording. | §5.2 |
| 「你现在和他们在一起，当面说就好」 | "You are with them now. Just say it to their face." | She | The refusal of her DM tool while she is with the player (a text of C03). | C03 §5.2 |
| 「你在这个群里的上一轮发言在结束前被停止了；下面这些消息你还没有回复。」 | "Your last turn in this group was stopped before it ended; these messages you have not answered yet." | She | The neutral line at the start of a stopped member's next run in that group (i18n). | §8.3 |
| 她来找你 | "she comes to you" | The player | A meeting consent window. | §11.2, §11.4 |
| 立即前往 | "go now" | The player | A meeting consent window. | §11.2 |
| 添加到任务 | "add to tasks" | The player | A meeting consent window. | §11.2 |
| 「{角色名} 想过来找你（{地点}，约 {N} 分钟）· 好 / 不用了」 | "{name} wants to come to you ({place}, about {N} minutes) · Yes / No, thanks" | The player | The suggested text of the "she comes to you" window. The final text is in the i18n catalogue. | §11.4 |
| 「未回答」 | "unanswered" | The player | The mark on a greyed "she comes to you" window in the history. | §11.4 |
| 「参与」 | "taking part" | The player | The hover list of final participants on a group meeting window. | §11.6 |
| 对方 | "the other side" | Nobody | A word that notices never use: they name the people. | §11.3 |

Three Chinese words of v4 are words of the design, not texts on a screen: 主动联络提示 (check-in), 联络暂停 (check-in pause), 定时任务 (Scheduler).

For every other text v4 says only what it tells: the reminder that an answer is missing, the refusals, the check-in, the line "reached N members", the leave notice of a functional character. Their wording is written in the naming round and must not read out of character.

## S3 — Outside V1

| What | It stands as | In V1 | Chapter |
|---|---|---|---|
| A message from one character to another, outside a group | Not in V1. | She writes in a group that the player is in, or asks the player to pass it on. | §4.1 |
| Telegram, or any notification outside the app | Not in V1. The engine code for it is disabled and may be deleted if it gets in the way. | — | — |
| A group decider (a fast model that picks who answers), its setup choice and hint text, the forced send after 5 misses, the miss counter | A later version, as a candidate for the recipients filter. Recorded paths: "A+" (the decider may answer "the player" and pick at most K others, starved members first), or a code-only name-mention filter. | Every active member is called; each decides for herself. | §7.2 |
| A view of who has read a group message, member by member | V2. | The group tick. | §7.7 |
| A hoped reply in a group | Not in V1. | Only the DM tool carries one. | §5.4 |
| The Feed, and a character writing to it | V1.5. | — | §10.1 |
| A selfie tool | V1.5, as a plugin tool. | — | — |
| A character registering a Scheduler item to write to the player or a group later | Perhaps V2. | Check-ins; the one exception is a functional character's mail item. | §10.1 |
| Inbox mail that the player can answer, mail that starts a task, an Inbox tool for the Narrator | V1.5 will consider them. | All mail is "noreply". | §12.2 |
| Replies to the player's map comments, by mail | V1.5. | — | §12.1 |
| In-world advertising mail of functional characters, as a simple setting | An idea for V1.5. | Functional characters get no check-ins. | §10.2 |
| A reader agent (a small fast model) for the Narrator's search | V2. | Search by keyword. | §13.3 |
| "Compact and leave", with its choice at every exit | V1.5. | One way to quit; the cold start and the manual compaction. | §14.5 |
| Handing a waiting DM to a character at the table when the player has read on, instead of at her leave | An upgrade path, not V1. | The DM waits until her leave. | §5.2 |
| The explainer after three unanswered messages | Given up. | The blue ticks are the sign. | §6.1 |

## Open points

Each point waits for the owner. The numbers start at 1 for C04. Points that C03 already holds are not repeated: the count of "send nothing" (C03, open 20) and how a cancel reaches a member at the table (C03, open 7).

**Open 1. The line that tells a group writer who was reached.**

1. **Ren** writes in the weekend group.
2. **Noa** receives the message at once.
3. **Mia** sits with you and does not receive it yet.
   It waits for her behind the Narrator's open round.
4. **The group call** carries one line: the message reached N members at the same moment.
   Whether N counts Mia is not said.

| | What happens | What follows |
|---|---|---|
| Option A: N counts every active member | The line says 3, Mia included, although she gets it later. | The line stays simple and the same for everyone. It is not exact for Mia. |
| Option B: N counts who received it at that moment | The line says 2. | The line is exact. When Mia answers later, the others get an answer from someone the line did not count. |

This is the same point as open 2 of C03. No pick on record.

**Open 2. What "characters must reply to every message" covers.**

1. **You** switch the setting on.
2. **You** decline a meeting that Noa proposed.
3. **Noa** receives the notice "declined".
   v3 made her send a message then. Since a notice requires nothing, she may let it pass.

| | What happens | What follows |
|---|---|---|
| Option A: only messages | The setting refuses "no reply" to your DMs and group messages, and nothing else. | A notice never forces a message. This is how §6.3 is written. |
| Option B: outcomes of meetings too | After a decline or an accept she must write to you. | Every outcome is followed by a line of hers, also when she has nothing to say. |

The pick of v4, kept as a reading: option A.

**Open 3. The setting "characters must write when asked".**

1. **The Scheduler** calls Noa for a check-in.
2. **Noa** calls the tool and says that she sends nothing.
   v4 had a setting that refused this. Since a check-in always requires a tool call, the setting is not needed to make her answer the call.

| | What happens | What follows |
|---|---|---|
| Option A: the setting goes | She may always send nothing; the limit of 10 in a row is the only brake. | One setting less. A player cannot force a DM at every check-in. |
| Option B: the setting stays | With it on, "send nothing" is refused, and she writes at every check-in. | A player who wants many messages gets them. It doubles the limit of 10. |

The reading on record (SP61, row 8): option A. §6.3 and §10.1 are written this way.

**Open 4. Her list of open tasks when she enters a scene.**

1. **Noa** has three open meetings with you. Her context is long, and the list stood at its start.
2. **The Narrator** brings her into your scene.
   v4 read that she then receives the list again, as part of what the call hands her. The owner was not asked.

| | What happens | What follows |
|---|---|---|
| Option A: the list comes again at scene entry | The call that brings her in carries the full list. | She has her plans in front of her when she meets you. The list stands twice in her context. |
| Option B: only at her first call and in a fresh context | Nothing is added at entry. | Her context stays shorter. A meeting from far back may be out of her view until she looks it up. |

§11.8 tells option B and names this point. No pick on record.

**Open 5. Calling off a meeting that was agreed in a DM.**

1. **You and Noa** agreed by DM to meet on Saturday. It stands in your tasks.
2. **Noa** learns on Friday that she cannot come.
   For a group, the members cancel with the cancel tool and you are not asked. For a DM nothing is said.

| | What happens | What follows |
|---|---|---|
| Option A: the same tool, in a DM | She calls the cancel tool of the DM. The meeting leaves your tasks, with a notification. | One rule for DMs and groups. She can cancel on you without your consent. |
| Option B: no cancel in a DM | She tells you by message; the meeting stays, and the rules for a missed meeting apply. | Nothing changes behind your back. A meeting that both know is off still fires its reminder. |

No pick on record.

## Research items

| What is to be found out | Where it stands | Chapter |
|---|---|---|
| At most one extra round per series for meeting proposals, even if the extra round brings another proposal | A recommendation that was never put to the owner. | §8.4 |
| The "unanswered" item of the "she comes to you" window: created with the window, with a stored due time; leaving the place only closes it for the player | Proposed; not decided. | §11.4 |
| A check-in pause that is kept after a rewind stands until the player writes; the threshold set then applies at the next count | Proposed; §10.3 carries it as a reading. | §10.3 |
| Read marks as events of the ledger | Open. That an institution's mail is a Scheduler item with a stored due time is settled. | §5.5, §12.1 |
| Upgrade paths if larger groups need them: the "A+" decider, or a code-only name-mention filter | Recorded. | §7.2 |
| A measurement with a real provider: reply and silence rate in each round, whether "send to all" with a cap of 3 stays readable, and how often the limit of silences is reached in a group | Planned. | §7.1 |
| Wording that must not read out of character: the labels, hints and closing line, the chat tools, the refusals, the reminder, the telling at the limit of silences, the check-in, the leave notice, the stop line | For the naming round (C12). | §4.2, §8.3 |
| The leak test: private facts from DMs, checked in group replies, with the closing line on | Planned. | §7.2 |
| Characters query relevant Feed activity when responding and reflecting | Kept for the memory-system design; the Feed is V1.5. | — |
| How often a character calls a scene tool in a DM, and whether a refusal is repeated | A small test with a real provider, planned for when tool names exist. | §4.2 |

Backup starts here.

How the marks are read. `C04-D7` is decision D7 of `C04-chat.v4.md`. `C04-D15`, `C04-F5` and `C04-H9` are numbers given after v4. `SP59-C35` is row 35 of part C of SP59; `SP59-A14` is section A14 of its part A. `D89-13.42` is D89 part 13, message 42.

### B1 — What changed since v4

One row for each decision of v4 whose home is this document and whose content changed.

| Id | What v4 said | What holds | Chapter |
|---|---|---|---|
| `C04-D1` | The player's group message goes to every active member who is not present. A present member is not called in any round. A member's part also ends when the engine records "no reply" for her. | It goes to every active member at once, members at the table included. She is called in every round, and the round waits for her. The engine records no "no reply". | §7.1, §9.2 |
| `C04-D2` | Her silence in a group counts towards her count there. | Not while she sits with the player: there it is neither counted nor refused. | §7.2 |
| `C04-D3` | A second player message cancels nothing; that it starts a series of its own was a reading. | Confirmed: it starts at zero. For a member at the table it is delivered at once and may cut the scene. | §7.3 |
| `C04-D4` | A present member catches up after her leave; rounds do not wait for her; her reply then opens a new series. | She receives and answers group messages at the table. Only if she is separated from the player first does she answer after her leave, and her reply is counted along the chain. | §9.2, §7.4 |
| `C04-D5` | Messages waiting for a present member start a run after her leave reflection. | That case is an edge. The rest of the rule stands. | §7.5 |
| `C04-D6` | An invitation starts a series. | A character at the table who is invited learns it with her next run and owes no answer. | §7.6, §9.4 |
| `C04-D7` | The cap is 3, at most 20; each new series started from zero. | The cap is counted along the chain. A stop also ends what a member at the table owes. | §8.1, §9.4 |
| `C04-D9` | In the extra round a member may join, decline or stay silent; present members are left out. | Every member answers a group event with the tool; the silent value is allowed; a member at the table is called too. | §8.4, §11.6 |
| `C04-D10` | The group window can be pressed once every member called has finished. | A member at the table does not hold it; she may join late, inside 2 fictional hours. | §11.6 |
| `C04-E2` | A conversation also counts as read when the engine records "no reply" for it. | The engine records none. | §6.1 |
| `C04-F1` | Blue ticks also follow a "no reply" recorded by the engine. A present member counts for the group tick once she has caught up. | Blue ticks follow only her own call. A member at the table counts when she has answered. | §5.1, §7.7 |
| `C04-F2` | After more than 3 unanswered messages the frontend shows an explainer once. | The explainer is given up. | §6.1 |
| `C04-G1` `C04-G5` | Known characters may appear in the Feed; the selfie tool is open. | The Feed and the selfie tool are V1.5. | §10.1 |
| `C04-G2` | "Characters must write when asked" makes a check-in a required item. | A check-in always requires a tool call, which may say "send nothing". The setting is not needed for it (a reading, open 3). | §10.1, §6.3 |
| `C04-G4` | A check-in requires nothing; while she is present it is held, and several held ones give one prompt. | It requires a tool call. A character at the table is skipped, and nothing is held. | §10.1, §10.2 |
| `C04-H1` `C04-H8` | One meeting tool; where she is present it is refused. | Event tools are named by place: scene, DM, group. The group event tool works at the table, under the hold. | §11.1 |
| `C04-H6` | That a task from her own scene is in the list after her leave was a reading. | Confirmed, with no extra notice. | §11.8 |
| `C04-J7` | Nothing on a mail item that falls due while its clerk is present. | It is cancelled; she gets a reminder with the real reason after her leave reflection. | §12.3 |
| `C04-L5` | That the player's waiting DM shows the failure and the notice was a reading. | Confirmed: the DM counts as a call. | §14.2 |
| `C04-L8` | At every exit the player chooses "compact and leave" or "leave directly". | "Compact and leave" is V1.5. A closed tab pauses the world after about 30 seconds. | §14.5 |
| `C04-D15` | — | A group round waits for a present member's answer. | §9.2 |
| `C04-F5` | — | The typing bubble for a member at the table who owes an answer. | §9.1 |
| `C04-H9` | — | Members cancel a group event among themselves. | §11.7 |
| `D89-13.42` `D89-13.43` | — | A message of another member is kept from the player's view while the scene holds unshown text. | §9.3 |

### B2 — What was given up

| What | What holds instead | Chapter |
|---|---|---|
| A "no reply" that the engine records when she ignores the reminder | One reminder, one more try, then the real error. | §5.3, §6.2 |
| The explainer after three unanswered messages | Nothing; the blue ticks are the sign. | §6.1 |
| Group messages that wait for a present member's leave | She gets them at the table. | §9 |
| Check-ins held for a character at the table, and "several held ones give one prompt" | The Scheduler skips her. | §10.2 |
| The setting "characters must write when asked", for check-ins (a reading) | A check-in always requires a tool call. | §6.3 |
| One meeting tool, refused wherever she is present | Event tools by place. | §11.1 |
| "One conversation's waiting messages" as the unit of delivery after her leave | Everything that waited comes together, and she chooses the order (C03 §10.3). | — |
| The choice "compact and leave" at every exit, in V1 | One way to quit. | §14.5 |
| The Feed, in V1 | V1.5. | §10.1 |
| The word "post" for a message of the player | "Sends a message". | §4.1 |

### B3 — Readings

Every rule row and edge row of this document that is a reading and not the owner's own word, in the order of the chapters. On 2026-11-15 (D89 13.45) the owner accepted, for C03, that all readings stand as written; the rows below were not put to the owner singly.

| # | The sentence | Where | It belongs to |
|---|---|---|---|
| 1 | If: You press her stop button Then: Your unanswered DM goes back to one tick, and nothing starts again by itself (→ C03 §6.8). | §5.1 | `C04-E8` |
| 2 | A DM sent while her leave reflection is being written waits with the older ones, so that nothing overtakes them. | §5.2 | `C04-E4` |
| 3 | If: She sends several messages in one call Then: The call carries at most one hoped reply. | §5.4 | `C04-B10` |
| 4 | If: The message is a group message that is kept from your view because the scene holds unshown text Then: The unread mark and the notification fire when it appears, not when it arrives (→ C03 §9.7). | §5.5 | `D89-13.42` |
| 5 | If: You ask her later why she did not answer Then: She answers in character: your message and her silence are in her context. | §6.1 | `C04-E2` |
| 6 | If: She is at the limit of silences and still sends nothing Then: The reminder, one more try, then the real error (→ C03 §6.5). | §6.2 | `SP59-C16` |
| 7 | The setting covers only what must be answered: the player's DMs and group messages. A notice requires nothing, so the setting does not reach it. | §6.3 | `C04-F2` |
| 8 | A check-in always requires a tool call, which may say "send nothing". The setting "characters must write when asked" is not needed for check-ins. | §6.3 | `C04-G2` |
| 9 | If: The setting is on and she sits with the player Then: "Group tool first" still holds; whether her "no reply" in the group is refused there is not said. | §6.3 | `C04-F2` |
| 10 | A reply of a round does not enter another member's running run. It is handed over with the next round, because the cap counts rounds. | §7.1 | `C04-D1` `C04-B14` |
| 11 | The member list is in the closing line, not in the fixed part, because one fixed part serves every conversation. | §7.2 | `C04-D8` |
| 12 | The earlier series ends when its running runs have ended. Their replies are handed over with the next round of the series that the second message started. | §7.3 | `C04-D3` |
| 13 | If: You write often Then: Each message starts at zero, so the group keeps talking. The cap and the stop buttons are the brake. | §7.3 | `C04-D3` |
| 14 | A character may write into a group in any run; no chat tool ends the run. The group tool's `conversation` field names the group. | §7.4 | `C04-E3` |
| 15 | A backlog larger than the setting "max read at once", default **100**, is delivered up to that number. Older messages are marked skipped and stay reachable by the chat history query. | §7.5 | `C04-D5` |
| 16 | If: A disabled member is enabled again Then: She gets the backlog with her next run, under the same limit. | §7.5 | `C04-D5` |
| 17 | No character is ever shown a typing sign, and none is called because of one. It is a sign for the player. | §7.7 | `D89-13.43` |
| 18 | For each stopped run this is the stop for one character, applied to one series (→ C03 §6.8). | §8.2 | `C04-D7` |
| 19 | What the stopped model call carried stays undelivered. What earlier steps of that run delivered and answered stays. | §8.3 | `C04-D7` |
| 20 | Her lane runs on: a DM that was in a stopped run and not yet answered counts as undelivered and starts its own run. | §8.3 | `C04-D7` |
| 21 | If: You press the stop button of one character, not of the group Then: Her unanswered DM does not start again by itself; it stays at one tick until her next run (→ C03 §6.8). | §8.3 | `C04-E8` |
| 22 | A series has at most one extra round, even if that round brings another proposal. | §8.4 | `C04-D9` |
| 23 | If: One of the members who have not answered sits with the player Then: She is called like the others; her call follows the hold (→ C03 §9.9). | §8.4 | `C04-D9` |
| 24 | The bubble shows while the message waits for her behind the Narrator's open round, and while she writes. It is worked out from the same record as "she still owes an answer". | §9.1 | `C04-F5` |
| 25 | While a message is kept from the player's view, the group shows no bubble for her answer to it (→ §9.3). | §9.1 | `D89-13.42` |
| 26 | The bubble stays for a member who is not with the player and has been called. | §9.1 | `D89-13.43` |
| 27 | No character is shown a bubble, and none is called because of one. | §9.1 | `D89-13.43` |
| 28 | If: Her answer is held because scene text was written after the message was shown Then: The message stays shown, and the bubble stays until her answer goes out. | §9.1 | `C04-F5` |
| 29 | A member who is with the player is called in every round of a group, like the other members. | §9.2 | `C04-D1` `C04-D4` |
| 30 | The player's message goes to every active member at once, members at the table included. Members who are elsewhere receive it at once, also when it cuts the scene. | §9.2 | `C04-D1` `C04-D3` |
| 31 | If: The Narrator starts a round while she is answering another member's message Then: Her run ends; the answer she owes waits again, and the round of the group waits with it (→ C03 §9.8). | §9.2 | `C04-D15` |
| 32 | The group's unread mark and its notification fire when the message appears, not when it arrives. | §9.3 | `D89-13.42` |
| 33 | If: She has joined a group meeting from the table and the group is then stopped Then: Her join, if it had gone out, stays: committed calls are kept. A join that was still held is dropped. | §9.4 | `C04-D7` |
| 34 | The Scheduler never gives a functional character a check-in. This is an engine check, not a prompt rule. | §10.2 | `C04-J9` |
| 35 | If: You rewind to a time at which the pause held Then: It holds again until you write; the threshold that is set then applies at the next count. | §10.3 | `C04-G3` |
| 36 | The meeting tool is the tool that D89 part 10 calls the task tool. Its names wait for the naming round. | §11.1 | `C04-H1` |
| 37 | For a character who is not in the scene the Narrator registers nothing: she has not agreed. | §11.1 | `C04-H8` |
| 38 | If: The outcome notice falls due while she sits with you Then: It starts no run of hers; if it still holds, it reaches her with her next run (→ C03 §7.7). | §11.2 | `SP59-A10` |
| 39 | A member who sits with the player does not hold the window: the player may accept before she has answered. | §11.6 | `C04-D10` |
| 40 | If: A member at the table joins after the player has accepted Then: She joins late, with one line in the group's history. For her the proposal expires **2** fictional hours after it was made. | §11.6 | `C04-D10` |
| 41 | If: A mail arrives while you read the scene Then: It is unread until you open it; whether read marks are events of the ledger is a research item. | §12.1 | `C04-F3` |
| 42 | An institution's mail goes out under the institution's address, so for the player the sender is the institution. | §12.2 | `C04-J5` |
| 43 | If: The item falls due while her leave reflection is unwritten Then: The Scheduler's call waits until it is written (→ C03 §17.3). | §12.3 | `C04-L3` |
| 44 | After a rewind to a point between the registration and the due time, the registration stays, and the mail is written again in the new world. It may differ. | §12.4 | `C04-J7` |
| 45 | If: You rewind to a time before 14:22 Then: The registration is gone too. Whether she registers a mail again is up to her, in the run after her leave. | §12.4 | `C04-J7` |
| 46 | They are not stored again as ledger entries. The delivery record keeps them, because a rebuild of her context must be exact. | §13.1 | `C04-C1` |
| 47 | If: A group's backlog was larger than she could be handed, and older messages were marked skipped Then: The query still finds them (→ §7.5). | §13.1 | `C04-D5` |
| 48 | A query does not return a message that still waits for her. | §13.2 | `C04-C1` |
| 49 | If: She calls the query while she sits with the player Then: It works; the tool only reads (→ C03 §5.2). | §13.2 | `C04-B15` |
| 50 | The chat shows only states that already exist. | §14.1 | `C04-L5` |
| 51 | If: You write while a background reflection runs Then: She answers on her old context; the shorter one takes over at her next run after it is written (→ C03 §12.6). | §14.1 | `C04-L2` |
| 52 | If: A group message reaches her in that state Then: Her part keeps the round open; the group shows the failure for her, with retry. | §14.2 | `C04-L5` |
| 53 | If: The chosen time lies between an institution's registering a mail and its due time Then: The mail is written again when it falls due (→ §12.4). | §14.4 | `C04-J7` |
| 54 | A run in flight stops after its model call. A background chat reflection that is already running finishes while the program runs. | §14.5 | `C04-L8` |
| 55 | Waiting messages stay waiting until the player returns. | §14.5 | `C04-L8` |
| 56 | Characters who are not in the scene take no part in a quit and keep their own lines. | §14.5 | `C04-L8` |

### B4 — The decisions of v4 that C03 tells

These decisions have their home in C03. This document points to them and does not retell them.

| Id | Subject in v4 | Told in |
|---|---|---|
| `C04-A4` | Text outside the tools is hidden; the missing answer | C03 §6.1, C03 §6.5 |
| `C04-A5` | One continuous context | C03 §4.1 |
| `C04-A8` | The rebuild of her context at a rewind, and the cut | C03 §4.4, C03 §8.5 |
| `C04-A9` | A message to a busy character; a DM to a present character | C03 §6.3, C03 §7.6 |
| `C04-A13` `C04-A14` `C04-A15` | Labels, hints, the closing line; words she never reads | C03 §4.2, C03 §4.3 |
| `C04-A16` | One full tool list; refusals | C03 §5.1, C03 §5.3 |
| `C04-A17` `C04-A18` | Delivery records; a player's edit | C03 §4.4 |
| `C04-A19` | The three kinds of content | C03 §8.3 |
| `C04-B2` | A run is a tool loop; its limits | C03 §6.1, C03 §6.7 |
| `C04-B14` | What starts a run and what enters it | C03 §6.2, C03 §6.3, C03 §9.1 |
| `C04-B15` | Which tool works where; a present character's group message | C03 §5.2, C03 §9.7 |
| `C04-B16` | Whispers | C03 §7.4 |
| `C04-B17` | What must be answered; the reminder | C03 §6.4, C03 §6.5 |
| `C04-E1` | One run at a time; delivery one after another | C03 §6.3, C03 §10.3 |
| `C04-E4` | A message to a present character | C03 §7.6, C03 §9.6, C03 §10.3 |
| `C04-E5` | What a run delivers | C03 §7.2, C03 §9.1 |
| `C04-E6` | After an interruption | C03 §8.4, C03 §9.3 |
| `C04-E7` | Notices to a present character | C03 §7.7 |
| `C04-E8` | The stop button for one character | C03 §6.8 |
| `C04-F4` | The count of silences | C03 §6.6 |
| `C04-I4` | Entering a scene; the Narrator sees no chat | C03 §7.1, C03 §7.8 |
| `C04-J6` | Functional characters become contacts by appearing | C03 §17.1 |
| `C04-L1` `C04-L2` `C04-L3` `C04-L4` `C04-L6` `C04-L7` `C04-L9` | Lines, reflections, what a fresh context holds | C03 §12, C03 §10.2 |
| `C04-L8`, in part | The quit | C03 §13 |
| `C04-A12` `C04-D11` `C04-G5` | Telegram, the group decider, what is not in V1 | Sheet S3 of this document |

### B5 — The open questions of v4, and how they closed

| # | What it asked | How it closed |
|---|---|---|
| Q20 | Is hidden text shown as a flagged message when an answer is missing? | No. One reminder, one more try, then the real error; no "no reply" is recorded. |
| Q21 | The unit of delivery after her leave. | Everything that waited comes together, and she chooses the order. |
| Q22 | A DM in her run when she becomes present. | It is in her context; she may react at the table; nothing is counted. |
| Q23 | Does an unanswered DM start again after her stop button? | No; later notices and messages still reach her. A reading. |
| Q24 | Is the player's DM a call that shows the notice with retry or rewind? | Yes. |
| Q25 | At the limit of silences, a run that still sends nothing. | The reminder, one more try, then the real error. Follows; not asked singly. |
| Q26 | A mail item due while its clerk is present. | Cancelled, with a reminder after her leave. |
| Q27 | Do the two "must" settings reach notices? | Half open: open 2 and open 3. |
| Q28 | A second player message in a running series. | A series of its own, counted from zero. |

— notes, not part of the chapter —

## Notes
#### For C02, C05 and C07, from 2026-11-16

Written at the merge of D89 part 14 into v6 (SP78). The table B3 does not list the reading rows of 2026-11-16; they are found by the Id `D89-14`. What belongs to other components stands here, so that it is not lost; the full list is the block of the same name at the end of the notes of `C03-characters.v6.md`.

| For | What was decided | Source | Where C04 points to it |
|---|---|---|---|
| C05 | The notice of an event goes back to where the event was registered, known from who called the event tool: the group chat, or the person who registered it; when the Narrator registered it, to each character individually. Reading on record: for an event registered in a group the notice is a group item that every member receives. This touches what a chat shows (§11.2, §11.7), and nothing there was changed. | `D89-14.6` | — |
| C05 | No reminder before the time of an event for characters; a character's notice carries the real reason. | `D89-14.6` | — |
| C02 | The Narrator's notice of a missed meeting carries the real reason and a guide: this is a reminder; it may continue the scene normally; the information may help its story planning. | `D89-14.6` | — |
| C02, C05 | The Narrator registers an event only when every character in it is 100% sure, and then at once; its call is refused for a character who has left, and the refusal tells it to register with those of the current scene. | `D89-14.7` | §11.1 |
| C05, the character's skill text | In a scene she registers nothing; in a DM and in a group she proposes or accepts with the tool. She always calls the event tool when the player wants to come to her, also for right now. | `D89-14.8` `D89-14.9` | §11.1 |
| C05, C07 | The owner's fallback, not in V1: her place is frozen for 2 virtual hours (a setting) after she has looked it up for the player; the same check for a "character event" on the map, whose place must be her real place. | `D89-14.9` `D89-14.10` | §11.1 |
| C02 | A Narrator that her line woke may go on writing while things happen in the group in parallel; her lines reach it when her run has ended. | `D89-14.13` `D89-14.14` | §9.2 |
| C02 | Added 2026-11-18 (SP80). The Narrator's event call takes only characters who are in the scene at the call; a meeting with someone who is elsewhere goes through a DM or a group, where she calls the event tool herself. The answer on record to the owner's question, from `D89-14.7`. | `D89-15.1` `reading` | §11.1 |
| C05 | Added 2026-11-18. An event that the Narrator registered at her table appears in her list of open tasks when she leaves; she is asked to update her entries of coming tasks, and the engine calls her about it. No notice is sent. | `D89-15.1` | §11.8 |
| C12, the harness | Added 2026-11-18. The player's second message interrupts a member whose answer is not out: her model call is stopped, complete tool calls stay with their results, the call she is writing is cut, and the run goes on with both messages. The same for a second DM, as a reading. | `D89-15.1` | §7.3, §5.1 |
| The character's skill text | Added 2026-11-18. In a group she finishes her answer in one message, which may be short. | `D89-15.1` | §4.2 |
