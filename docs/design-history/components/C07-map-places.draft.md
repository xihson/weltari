# C07 — Map and places: draft changes (after version 1)

This file collects changes to the map and places that the owner has agreed but that are not yet merged into a version file. The current baseline is `C07-map-places.v1.md`; when the changes below are merged, they become `C07-map-places.v2.md` (version files are never edited, and this draft is then started afresh). Each entry gives the date, the decision in plain self-contained sentences, the owner source it comes from, and which v1 decision (section number) it adds to or replaces. Results of the separate map session ("Weltari 地图专题讨论") are entered here as well.

---

*(No entries yet.)*

### 2026-11-04 — Map data keeps a later 3D city possible

Owner, in conversation. V1 does not build 3D, but it can keep the data for it, and the map session will discuss each building's shape later. Keep: building outlines where possible, not only a point; a real map scale in metres; optional fields for floors or height and road width; stable place ids. A Three.js outline city is the realistic later target. Interiors stay out of scope: sublocations are described in words. Related: L-01, L-03, C07 Q1.

### 2026-11-13 — The settled harness: the place query, going somewhere, functional places (source: D89, parts 9 and 10)

Marks: `agreed-draft` = the owner said or agreed it in D89; **[reading]** = a reading of the owner's words, which the owner may correct. Section numbers are those of `C07-map-places.v1.md`.

**Decided here in full**

| Rule it changes | What holds now | A case where it helps | Status, D89 place |
|---|---|---|---|
| 6.1 (the place-query tool) | The place query has three forms: (1) an area gives all registered sites in it; (2) a site gives its sublocations; (3) nearby places. It is one tool, the same for the Narrator, the GM and MCP, and characters; for characters it stays read-only. **[reading]** "Registered" includes stub sites and leaves out potential places, as in 6.2. | Mia wants to suggest a place to eat. She asks for the sites of the old town, opens 「河边咖啡馆」 and sees its terrace. | `agreed-draft` · part 10, second answer (item 15) |
| 6.2, 6.3; C02 L4 | A character may know a place, from the query or from her memory, and still cannot go there by herself. While she is present with the player she uses attempt to ask for the place she needs, and the Narrator weighs it; if the query does not return the place she has in mind, she can describe it in the attempt and the Narrator decides. Her prompt tells her so, in in-world words. | Mia knows the harbour market. In the café she calls attempt: she proposes that they walk over to the market. The Narrator weighs it and, if it fits, moves the scene with `set_scene` and the player's consent. | `agreed-draft` · part 9 (character prompt); part 10, second answer (item 15) |
| 9.3; open question Q9 | A functional place is a place that really changes the gameplay. A place that does not is an ordinary place, even if something is sold there. The Narrator decides which a place is and may promote an ordinary place to a functional one. | A bakery where the player buys bread changes little: an ordinary place. The estate agency, where the player can change home, changes the gameplay: a functional place. If the bakery becomes the player's workplace, the Narrator may promote it. | `agreed-draft` · part 10, third answer (item 18) |

**One sentence here, written in full elsewhere**

| Rule here | What holds now | In full | Status, D89 place |
|---|---|---|---|
| Place documents (C02 I3) | A minor character's memory is in the place's document; at compaction the model updates what that person knows about the player and about other characters. | C03 v4; `C08-compaction.draft.md` | `agreed-draft` · part 10, third answer (item 18) |
| 9.3 | A functional character, who serves a functional place, shows her name when first met. | C03 v4 | `agreed-draft` · part 10, third answer (item 19) |

**Open**

| Question | Case | Recommendation |
|---|---|---|
| 6.1 has a keyword search as its third mode; the owner's three forms do not name it and add "site gives its sublocations" as a form of its own. Does the keyword search stay? | The Narrator looks for 「3A 教室」 without knowing which school it is in. | Keep the keyword search in the same tool. 6.2's refusal tells a caller to query places, which needs a search by name, and the Narrator is taught to search by keyword elsewhere (`C02-narrator.draft.md`). Ask the owner to confirm. |
| How does the Narrator promote a place: with which tool, and does it need the player's consent? | The bakery becomes the player's workplace. | Leave it to the functional-places design (Q9); record there that the Narrator has this power. |
