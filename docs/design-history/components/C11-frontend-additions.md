# C11 — Frontend: additions since v1

This file collects what the owner has decided about the frontend while reading the new C03 and C04. `C11-settings-models-frontend.v1.md` is not yet rewritten in the new form; until it is, this file is its supplement, and where the two differ this file wins. Entries are added at the end with their date; nothing is removed. The owner's exact words are in D89 (the part and message are given as `D89-15.3`; a comment on the C03 page as `D89-15.c`). The situations named are those of `C03-characters` and `C04-chat`.

## 2026-11-18 — first collection (D89 parts 13 to 15)

### How the Narrator's text reaches the screen

| What holds | Source |
|---|---|
| The player sees one sentence at a time. | C03 §8 |
| A sentence that the Narrator is producing is shown letter by letter as it arrives. | `D89-15.21` |
| When the sentence on screen is finished, the Narrator starts to write ahead. Sentences written ahead are not shown before the player's press. | `D89-15.21` |
| A press of the button, or the space key, shows the next sentence, and that sentence counts as read at the press, not when its letters appear. The first sentence is shown directly and is read. | `D89-15.3` |
| Where no next sentence exists yet, the frontend shows a loading state and the player cannot go forward. Nothing is registered as read by such a press. | `D89-15.21`, the second half is a reading |
| A character call of the Narrator (`character_turn`) is not streamed in V1; the Narrator waits for its result. | `D89-15.20` |
| A scene change counts only when the player has seen it; in Auto mode it may be allowed before the player sees it, but still only after the sentence before it. | `D89-15.c` (at 8.3) |

### The player's turn

| What holds | Source |
|---|---|
| `user_turn` is the last item of a round and is reached by a press of its own. After the last sentence the player presses once more. | `D89-15.16` |
| At that press the frontend shows that it is the player's turn (the text box is highlighted) and shows the options of `user_turn`. | `D89-15.16` |
| That press is the moment at which a group message that was kept from the player's view, and the held answer of the member who sits with the player, appear in the group, with their true times. | `D89-15.16`; C03 §9.7 |

### An interruption by the player

| What holds | Source |
|---|---|
| An interruption is typing something or pressing stop; a press for the next sentence is not one. | reading |
| At an interruption what was shown is kept, a half sentence included, exactly as far as its letters were shown, marked as cut off. | `D89-15.20` |
| After a cut the Narrator goes on only when the player presses the continue button; it then writes anew from what the player has read. | `D89-15.12` |

### A character interrupts

| What holds | Source |
|---|---|
| What she says is shown at once, in place of the text on screen, without a press. | `D89-14.14`, `D89-15.11` |
| An attempt of hers is not rendered as narration. It reaches the Narrator with the player's press or with what the player writes. If her interruption is only an attempt, nothing new appears on screen until the press. | `D89-15.13` |
| A further line of the same run waits in line and appears with the next press. | `D89-14.14` |
| If the player is in the chat panel, a notification says who said what; a click leads to the scene. What the notification shows for scene text that is not revealed yet is a setting. | C03 §9.4; `D89-13.45` |
| A later interruption replaces the text on screen. The earlier one is in the history, and the history panel opens by itself when the player has missed more than one item. | `D89-15.11` |
| The options of the player's turn are gone when her line takes the place of the text on screen. The player can still type or press continue; new options come with the Narrator's next round. | `D89-15.15`, the second sentence is a reading |
| The Narrator pauses after her interruption and goes on with the player's press. Auto mode waits for that press too. | `D89-15.11`, `D89-15.13` |

### Group chats and DMs

| What holds | Source |
|---|---|
| In a group with a member who sits with the player, a message of another member is not shown to the player while the scene holds text the player has not been shown. Everything behind it in that group waits with it. Only the display is delayed. It always appears in the end. | `D89-13.42`, `D89-13.43`; C03 §9.7 |
| The unread mark and the notification of such a message fire when it appears. | reading of `D89-13.43` |
| The typing bubble is a sign for the player. It stays for a member who is not present and has been called, and for a present member while the Narrator waits for the player with nothing unread. | `D89-13.40`, `D89-13.43`, `D89-13.44` |
| Outside that one case a DM or group message is shown as soon as the character has finished it. | `D89-15.c` (at 9.7) |
| A failed run shows a failure mark and a retry button at the player's message. A failed background reflection is shown as failed in the usual way. | C03 §6.7; `D89-15.c` (at 10.4) |

### Consent and commands

| What holds | Source |
|---|---|
| A promoted tool call is not allowed by Auto mode by itself; the player confirms it with a click. The Narrator's second event call for a character who is not in the scene is one. | `D89-15.2` |
| A meeting needs the player's agreement to be valid; without it the proposal expires after 2 fictional hours. | `D89-15.c` (at 9.9) |
| The player can always speak to the Narrator out of character with the `/system` command, for example to ask for an event to be registered. The `/event` command opens the panel of all events. | `D89-15.c` (at 11.3) |

### Language and settings

| What holds | Source |
|---|---|
| The plain line of a whisper, and the "not speaking" answer that the Narrator gets, are written in the language the player plays in. | `D89-15.11`; `D89-14.c` (at 6.4) |
| Whether a whisper leaves a plain line is a setting. | `D89-13.45` |
| The refusal at the limit of silences is a setting, off by default. | `D89-15.2` |
| Settings cannot be rewound; they can be set back to their defaults. | `D89-15.c` (at 11.2) |
| When a character has no memory left (deleted through the GM tools, with nothing to fall back to), an error is shown and she is unavailable until memory exists again; the message tells the player to repair it through the GM tools or the database. | `D89-15.c` (at 11.1) |

### Not decided here

- How a sentence that was already complete at the press is put on screen (at once, or typed out).
- The wording and look of the loading state, the cut-off mark and the history panel.
- Two members at the player's table and a group message (the owner's comment at 8.4, to be discussed).

## 2026-11-18 — the text box at the player's turn

| What holds | Source |
|---|---|
| When the player reaches `user_turn`, the highlighted text box takes the keyboard at once: the cursor blinks and the player can type without moving the mouse. | `D89-15.24` |
| Keys such as Tab still open their panel. | `D89-15.24` |
