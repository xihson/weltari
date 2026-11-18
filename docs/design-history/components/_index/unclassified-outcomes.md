# Outcomes of the 18 legacy items and the A03 recommendations

Written 2026-11-03, because no file recorded the per-item outcome. Source of the outcomes: the recommendation table on record, given to the owner on 2026-11-02 together with the D81 questions, and the owner's answer 「（我没说到的都按推荐）」 (D81). The items themselves are listed in `unclassified.md` part 1. This file only records outcomes; it changes no other file.

## The 18 legacy items

| Item | Gist (see `unclassified.md`) | Outcome | Component | Note |
|---|---|---|---|---|
| REG-T-05 | World list with each world's time; a rewound world carries a "rewound" flag seen by GM and player; GM may request a rewind, the player confirms | keep, mark "older decision, to confirm" | C09 (sec. C11, C10) | |
| REG-T-14 | Moving between sublocations of one site costs 1 fictional minute | keep, mark "older decision, to confirm" | C06 / C07 | |
| REG-S-15 | The Narrator treats the player as a normal character: "let A be here" does not bring A in; the player invites by message; the Narrator may trigger a frontend reminder | keep, mark "older decision, to confirm" | C02 | Check against the newer task rules: the Narrator registers tasks in scenes only when both sides agree |
| REG-M-14 | Player card filled at world creation; characters read only the appearance, within their horizon | keep, mark "older decision, to confirm" | C10 (sec. C03, C11) | |
| REG-M-16 | Character-facing context never says "the User" or human/AI labels | keep, mark "older decision, to confirm" | C03 / C12 | The evaluation part (Q-22) stays a research item |
| REG-M-21 | V1 characters cannot message other characters on their own or act for the user; a scene character may ask the player to contact someone | keep, mark "older decision, to confirm" | C04 (sec. C03) | |
| REG-L-01 | Familiar map-product conventions; no 360° images and no 3D in V1; keep a path to 3D open | keep, mark "older decision, to confirm" | C07 | |
| DN-W-11 | Every meaningful drawn map feature has an id; blank regions ignore clicks; selection by geometry; a road may have a parent id with segments | keep, mark "older decision, to confirm" | C07 | Matches the owner's "ids on all data" (D67) |
| REG-A-04 | Tool registry per role, a list/search-tools tool, MCP for players' agents | research item | C12 (sec. C10) | Related to the owner's research item on conditional tool availability (D85) |
| REG-T-08 | A future MCP skill tells agents that earlier revisions are recoverable from the ledger | research item | C10 | |
| REG-M-12 | Two-stage retrieval of own history (candidates, then open); read/unread marks | research item | C03 | |
| DN-W-05 | Characters query relevant Feed activity when responding and reflecting | research item | C03 / C04 | |
| REG-A-07 | Imported V1.5/V2 backlog list | later versions | C10 (each line to its component when that version is planned) | |
| REG-L-03 | Height on the map, viewpoint images | later versions | C07 | |
| DN-W-04 | Local ComfyUI media generation behind a backend contract | later versions | C11 | |
| REG-L-12 | Top-left minimap with the player's location | later versions; handed to the map review | C07 | Map review decides |
| REG-T-13 | A dedicated travel-time tool | void | C06 / C07 | Reason given then: `set_scene` already computes travel. **Note:** D84 later gives characters in DMs a travel-time tool, so a travel-time tool exists again for characters; the void stays only for the Narrator's side. The cross-check should word this so the two do not look contradictory |
| REG-U-04 | Chat UI model selector and reasoning-effort selector | void | C11 | Reason: clashes with "each character picks its model at first start" |

## The A03 recommendations (D61 recommendations never asked before D81)

All three were accepted under 「我没说到的都按推荐」, but two were changed by later owner answers; later wins.

| Recommendation | Accepted in D81 | Current state |
|---|---|---|
| Group chat: round cap + 1 | yes | stands (C04) |
| Same-address consent window: travel at most 2 hours | yes | **replaced** by D82–D84: the 2-hour cap applies to both "now" consent windows (「她来找你」 and 「立即前往」) |
| Sublocations nest at most 4 levels | yes | **replaced** by D82/D83: depth is a setting, default 3, site = level 0 |
