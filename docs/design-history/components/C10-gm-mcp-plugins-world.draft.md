# C10 — GM, MCP, plugins and world creation (draft for the next version)

This file collects changes to the GM, MCP, plugin and world-creation component that the owner has agreed but that are not yet merged into a version file. The current baseline is `C10-gm-mcp-plugins-world.v1.md`, which is never edited. Each entry here gives the date, the change in plain sentences, and its owner source (the decision id of the owner's own words); at the next merge all entries are folded into a new file `C10-gm-mcp-plugins-world.v2.md` and this draft starts empty again.

## Agreed changes not yet merged

(none yet)

### 2026-11-06 — Coding harness: what changes for plugins (source: D89, parts 2, 7, 8)

`ruled` = the owner said it; **[reading]** = a reading of what the owner said.

| Rule | Change | Mark |
|---|---|---|
| New: labels | A plugin's message to a character carries its source: who, where, by what. | `ruled` (D89 3) |
| Plugin text | No text a character sees uses the word "scene". | `ruled` (D89 4) |
| "Fixed tool list" row; R-5 | Plugin tools join the character's one tool list and reach it at that character's next compaction, not at the next call or session boundary. | **[reading]** (D89 6, kept repair) |
| C4 | A plugin's Scheduler entry addressed to a character reaches a present character like other Scheduler items. | **[reading]** (H10) |

Open:

- **Where a plugin tool works.** A present character's DM tool is refused and a group tool is not (D89 part 8). Case: a plugin adds "send a photo". Is it refused for a present character? A plugin may need to declare whether its tool works with people present, in chat, or both.

### 2026-11-13 — The settled harness: plugins that call an outside service; compacting after an install (source: D89, part 9 continued 2026-11-13, part 10)

Adds to the entry above, which stays. Marks: `agreed-draft` = the owner said or agreed it in D89 (the entry of 2026-11-06 wrote `ruled` for this kind); **[reading]** = a reading of the owner's words, which the owner may correct. This entry is written for plugin authors and for the AI that helps them write a plugin.

**Decided here in full**

| Rule it changes | What holds now | A case where it helps | Status, D89 place |
|---|---|---|---|
| C2, C3; research rules R-3 and R-10 | The one limit of the engine's undo. Inside the engine, content and state belong to a tool call's entry in the record and are void when that call is void, so an interruption or a rewind undoes them by cutting (`C09-rewind-interruption.draft.md`). A call to an outside service is the exception: what has left the engine cannot be taken back by any cut. A plugin author must know this limit and design for it. | A plugin posts a character's diary line to an outside notes service. If the line is later cut, the engine forgets it; the notes service does not. | `agreed-draft` · part 9 continued 2026-11-13, fourth answer (point 2) |
| C3; C12 decision 7 | How a plugin calls an outside service. The call is sent from real content, that is, from what the player has read, never from content that may still become void. The service's answer is then based on real content too. **[reading]** So a plugin tool that calls an outside service is of the kind "takes effect when read" (读到才生效) and declares itself so: the run of the model that called it stops at the call, the engine sends the request only when the player has read up to the call, and the result returns then. | The Narrator calls a plugin's weather tool in the middle of a paragraph the player is still reading. The request goes out when the player reaches that place. If the player interrupts earlier, no request was ever sent. | `agreed-draft` for "sent from real content"; "takes effect when read" is a **[reading]** · part 9 continued 2026-11-13, fourth answer |
| C12 decision 3; C08 F3; the 2026-11-06 row on the fixed tool list | When a plugin is installed in a world, the engine suggests compacting now, because a plugin's tools reach a model only with its next compaction. During play the engine can also notice that a model's tool list differs from the installed plugins and suggest compacting then. It is a suggestion; the player decides. | The player installs a photo plugin in the evening. The engine offers "compact now"; after it the Narrator and the characters present have the photo tool. | `agreed-draft` · part 10, second answer (item 14a) |
| C1, C3; answers the open point "Where a plugin tool works" of 2026-11-06 | A plugin tool follows the rule of the one tool list: it is in the list always and is refused where it does not fit. The plugin declares, for each of its tools, the situations in which it is refused, and writes each refusal as one of the two kinds: the real reason, or, for a plain limitation, a reason that makes sense in the world. No refusal text a character sees uses the word "scene". | "Send a photo" works in chat. While the character is with the player it is refused with an in-world reason, like the DM tool. | **[reading]** · part 10, second answer (item 13); part 9 continued 2026-11-13, third answer (point 5); general rule in `C12-tool-design-rules.draft.md` |

**What an outside call is like, for the author of a plugin**

| What you can rely on | What you must handle |
|---|---|
| Your request is built from content the player has read. | The result comes late: the model that called your tool waits until the player has read up to the call. Design the tool so that waiting is acceptable. |
| If the player interrupts before reading up to the call, the request is never sent and nothing has to be undone. | After a rewind to a point before the call, the new world does not know the call, but the outside service still holds what it received. The engine cannot undo that. |
| Your plugin's own state inside the engine is rebuilt from the record at a rewind (C2); the rebuild makes no outside call (C09-45). | Never send content that the player has not read, by any side path of your own: it may be void a moment later. |

**Open**

| Question | Case | Recommendation |
|---|---|---|
| What should a plugin do about an outside service that keeps state across a rewind? | The notes service holds a diary line from 15:00; the player rewinds to 14:00. | For the plugin round (C6). Starting point: the engine announces a rewind to the plugin (C2), and the plugin may tell its service; the engine promises nothing about the service. |
| Whom does the suggested compaction reach? A compaction covers the Narrator and the characters present; a character who is elsewhere gets new tools only at her own next reflection. | The photo plugin is installed; Lin has not been in a scene for days and cannot send photos in her DM. | Accept the wait for characters who are elsewhere (the recommendation on record for item 14), and say so in the suggestion's text. Ask the owner whether the suggested compaction should also start their reflections. |
