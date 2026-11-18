# C07 — Map and places (version 1)

Written 2026-11-03 (phase 2 of the component reorganisation, D86) from `components/_index/classification.md` (C07 table and its secondary references), `conflicts-found.md`, `unclassified.md`, the sources each row names, and the owner answers D81–D85 given after the classification. This file is the baseline of past decisions for the map and places. Later owner updates go first into `C07-map-places.draft.md` and are merged into a new version file; this file is never edited. Paths are relative to `docs/design-history/`.

**Status tags.** `ruled` = a numbered ruling (W id) still in force. `agreed-draft` = the owner agreed (D61 drafts, owner answers D62–D85, A05 page picks) but it was never turned into a W ruling. `ruled + agreed-draft` = a ruling whose current form includes later agreed changes. Sources are in brackets at the end of each decision: W and D ids.

**The map session.** A separate design session ("Weltari 地图专题讨论") is still working on the map's stack, areas, cold start, streets and drawing tools. Its content is not in this version; its results go into the draft file. Where a question here was handed to it, this document says so.

---

## Purpose

The map is V1's main way into the world: the player presses places on it to go there. This component covers what a place is (site, sublocation, street), who creates and corrects places, how places are positioned, queried and discovered, how the map grows, and the background pictures (backdrops) shown for each place and time of day. It does not cover meetings and the Scheduler's timing (C05), or the scene tool's consent and waiting rules (C02, C09), except where they touch places.

## Related components

- [C01 principles](C01-principles.v1.md): horizon, append-only ledger, "state the reason behind every limit".
- [C02 Narrator](C02-narrator.v1.md): `set_scene`, `user_turn`, the Narrator's place and image tools, map moves as instructions to the Narrator.
- [C03 characters](C03-characters.v1.md): what characters know about places; presence files.
- [C04 chat](C04-chat.v1.md): Inbox, institutions, functional characters.
- [C05 tasks and Scheduler](C05-tasks-scheduler.v1.md): meeting places, consent windows for meetings, presence refresh timing, travel caps.
- [C06 time](C06-time.v1.md): time bands, travel time, the clock.
- [C08 compaction](C08-compaction.v1.md): compaction updates the public place documents.
- [C09 rewind and interruption](C09-rewind-interruption.v1.md): places, images and map pictures at a rewind.
- [C10 GM, MCP, plugins, world creation](C10-gm-mcp-plugins-world.v1.md): cold start, GM/MCP map edits, plugin map features.
- [C11 settings, models, frontend](C11-settings-models-frontend.v1.md): image settings, the vision-model rule, map UI.
- [C12 tool design rules](C12-tool-design-rules.v1.md): refusals with a reason, query-tool shape.

## Terms used in this document

- **Site** (场所): the top-level place; the place a person names when asked "where are you?" (a school, a café, a park). Defined exactly in 2.2.
- **Sublocation**: a place inside a site (a classroom, a lakeside bench). Sublocations may sit inside other sublocations.
- **Street** (街道): a public way outside every site; a place kind of its own.
- **Area** (片区): a planned part of the map (an old town, a campus quarter). It groups places and shares street pictures; it is never an address.
- **Stub site**: a site registered with a rough position in a part of the map not yet drawn in detail; it counts as a full site.
- **Potential place**: a spot on the map registered as "a place can go here", whose content is not decided yet.
- **Scene place**: any place where a scene can happen (site, sublocation, street).
- **Backdrop**: the background picture shown for a scene place.
- **Image catalogue** (图库): each world's stored backdrop pictures, each with a one-line caption.
- **Time band** (时段): a part of the day that gets its own version of a backdrop.
- **DEFAULT backdrop**: a blurred gradient made from the game's theme colours, shown where a place has no picture.
- **The Scheduler** (定时任务, formerly "CRON"): the engine's chain of timed wake-ups. **Presence refresh** (人物分布刷新) is its job that places characters at positions on the map.
- **Consent window**: a frontend prompt the player must answer (approve or decline). **Auto mode**: a setting under which the engine treats such windows as approved once the player has read up to them.
- **Fog**: the grey, undrawn part of the map.
- **Map role**: the model role that draws the map, registers drawn places and asks the image model to paint (also called map agent, render agent or painter agent in older text).

---

## Current decisions

### 1. The map as a record of facts

**1.1 The map mirrors facts.** The map always shows places that are facts of the world. A place's name, kind and discovery state live in ledger events (a register of places); the map geometry holds only shapes and ids. This is recorded without naming a file format: whether the geometry is SVG or GeoJSON drawn with MapLibre is still open (see open question Q1). Encounters with new people are built on the spot by an agent, not stored in advance. `ruled + agreed-draft` [W59; A05-C04-s1; D81 B03 (format-neutral wording, owner accepted the recommendation by not objecting)]

**1.2 All map data carries ids.** Every piece of map data (places, streets, road segments, buildings) carries a stable id, so that the GM, MCP agents and the painter can edit it later. Road intersections follow familiar web-map conventions. `agreed-draft` [D67-ids, owner D67 item 2]

**1.3 The map shows only what the place really looks like now.** Any change to the map must be visible from above; a change that cannot be seen from above is not made on the map. What the painter and the GM may and may not change is discussed later (map session). `agreed-draft` [D67-map-edit-rule, owner D67 Q4]

**1.4 Map interface follows familiar web-map conventions.** The map's look and handling follow familiar web-map conventions. The player's home is drawn as a house; a star marks a place the player bookmarked; home and star are separate markers. `ruled` [W413]

**1.5 One map role.** In the model list there is one map role: it handles the map drawing, registers drawn places and calls the image model to paint. That role reads pictures, so it needs a vision model (C11). How the drawing work is split between planner, area drawing agents and painter is left to the map session. `agreed-draft` [A05-C02-s1, A05-C02-s2; D81 B02 "对的，交给地图会话"]

**1.6 Image consistency is a separate topic.** The plain appearance description is the source of truth; visual consistency across generated images (portraits, scene pictures, outfit changes) is researched by the owner; some variation is welcome. `ruled` [W18]

### 2. Place kinds, the site and the address

**2.1 Three place kinds in V1.** A place is a site, a sublocation (inside a site) or a street (outside every site). Areas, districts, towns and regions are never places of their own in V1; they stay map labels and description text. `agreed-draft` [D-A05-S10 (1), D-A05-S01; D61-V-site, D61-V-sublocation, D61-V-street]

**2.2 The site and the gate test.** A site is the top-level place, the one a person names when asked "where are you?". A place is a site when you reach it from a street or another public way without first passing through another site's way in (a gate, an entrance door, a ticket barrier, a reception). A place reached only through a site's way in is inside that site, so it is a sublocation. The gate test decides, not who runs a place: a café run by the park inside its gates belongs to the park; a roadside café named 「xx公园咖啡馆」 next to the park is its own site. Who operates a place is story, kept as a world fact, not a criterion. A site is one contiguous area. `agreed-draft` [D-A05-S01; SP23-Q1, SP23-rec-gate-test (adopted with the café example changed); owner D50 S-2, D51 Q6]

**2.3 The address is the site.** Two places have the same address exactly when they belong to the same site. For streets, the owner later added: the same street within the same area counts as the same address (see conflict K1 on how this fits the earlier rule that a player on a street is in no site). `agreed-draft` [D-A05-S01; D67-same-address, D64-Q1; owner D63 Q6, D67 ("对的，同一条街+同一个片区内")]

**2.4 Compounds, campuses and size.** A gated compound (大院, 小区) is one site; its towers, flats and yards are inside it. A university with two campuses is two sites; a campus spread over different parts of the city is several sites, because a site is one contiguous area. Relations between sites (for example, the same name) are geographic and semantic only, never engine data. The planner splits a large complex into several sites when "I'll come to you" inside it would mean much more than a few minutes' walk (a soft check). `agreed-draft` [D-A05-S03; SP23-Q3, SP23-rec-size; owner D50 S-2]

**2.5 Parks, squares and pedestrian streets are sites.** A park is a site because it has gates; its paths, lawns and lakeside are inside it, without buildings. A café inside the park's gates that the park runs is a sublocation of the park; a café outside, even if named after the park, is its own site. Named squares and pedestrian streets are sites too, following familiar web-map conventions; their fountains or bandstands are sublocations. No specialist is sent on over-creation: the sublocation criterion (3.3) is the guard. `agreed-draft` [D-A05-S04; D67-squares, D64-Q4; owner D67 Q4, D50 S-2, S-3]

**2.6 Streets and stations are not sites.** Streets are their own place kind (section 7). V1 has no stations and no transport. They may come later as an official plugin (for example transit lines for a city, with "go now" travel times taken from the vehicles' real times); such a plugin would create stations as new sites with backdrops shared per city area. Plugins may therefore need to change engine-provided tools (a plugin design item, C10/C12). `agreed-draft` [D-A05-S08; owner D48 items 4, 5]

### 3. Sublocations

**3.1 Sublocations nest freely and are described in words.** Every sublocation records its site (the address) and, optionally, the place it is directly in. There are no level names, no type tags (no indoor/outdoor, no "has buildings") and no fixed depth per kind. Each place has a name and a one-line description in the world's language, written by whoever creates it (「3A 教室 — 教学楼三楼的一间教室」). Query results show the path (「实验室（在 3楼，教学楼，林登学校）」). The engine checks structure only: the site exists, "directly in" names a place of the same site, and there are no cycles. Prompt wording is descriptive: *"A site is the place someone would name when asked where they are: a school, a café, a park. Rooms, floors, paths, lawns and corners inside it belong to it. When the scene moves within the park, you are still at the park."* `agreed-draft` [D-A05-S02 (1), (2), (4), (5); SP23-rec-D3, SP23-Q2; owner D50 S-1]

**3.2 Sublocation depth is a setting.** How deep sublocations may nest is a user setting, default 3, counting the site as level 0 (so at most three levels below the site). When the Narrator (or the GM/MCP) tries to create a sublocation deeper than the setting allows, the place tool refuses it; the refusal checks the setting's latest value and suggests a shallower parent or describing the spot in plain narration. Places already deeper than a later, smaller setting stay as they are. The Narrator is told that sublocations may contain each other directly and need not be nested deeply; in practice a site needs two or three levels at most. `agreed-draft` [owner D81 A03, D82 item 4, D83 ("可以拒绝。那拒绝的时候应该要看最新的 ENV 设置是什么"); the "suggest a shallower parent", "deeper places stay" and "site = level 0" details are the proposal on record in the D82/D83 discussion, which the owner did not reject]

**3.3 When a sublocation is created.** A new sublocation is created inside a site when the story needs it, by one narrative criterion: "Will the story happen here next? Does the player need to actually enter this scene?" A place gets its own sublocation when it needs its own backdrop or when the story needs to address it by id; 3A and 3B may be two sublocations sharing one classroom picture. Everything else is described within the current sublocation (no café "hall" and "kitchen" unless the story will happen there). Sublocations are created by the Narrator (or the GM/MCP) under the scene's place by default, or under another place of the same site that it names. The prompt describes the narrative need and the reason behind the limit; it avoids "the player explicitly wants to go" (it makes the Narrator lazy, reusing existing places) and avoids aggressive wording (it over-creates). `agreed-draft` [D-A05-S09, D-A05-S02 (3); owner D50 S-1 (option B)]

**3.4 Entering a site lists its sublocations.** When the scene enters a site, the Narrator is shown all sublocations of that site. The Narrator looks at places step by step: first the area, then the site, and once inside the site, its sublocations. `agreed-draft` [owner D81 A03; a restatement accepted in the D82 discussion]

**3.5 Say the reason behind every limit.** For every agent prompt about places (and generally): state the reason behind each limit or requirement so the agent can weigh conflicts itself, and keep it short, because everything in the context sways judgement. `agreed-draft` [D-A05-S09 (4); owner D50 design philosophy]

### 4. Who creates, grows and corrects places

**4.1 Creating places is the Narrator's job.** The Narrator writes new places from the story's context, "seed-style". Characters never create places and never add sites; they use existing places only (a V1 trade-off). The GM and MCP agents may also add places. `ruled + agreed-draft` [W57, W232, W239 (surviving parts); D63-no-character-places (owner D63: 「角色仍然没有创建新地点的能力，地点是旁白种子式的根据上下文写出来的」); D-A05-S02 (3), D-A05-S05 (1)]

**4.2 One site tool: search first, check what is near.** In play only the Narrator (and the GM/MCP) adds a site, by one site tool: in a drawn area by naming an existing building or spot, in an undrawn area as a binding stub site. It must search existing places first and passes a nearest-sites check: sites within about 150 m are returned for confirmation before a new one is made. `agreed-draft` [D-A05-S05 (1); SP23-Q5, SP23-rec-tools]

**4.3 Potential places.** At a world's cold start, and whenever new map is drawn, the map registers spots as potential places ("a place can go here"). What the place is is decided when the Scheduler triggers an encounter there: the Narrator looks at the map drawing and the rendered map picture and writes the place at that moment, so it must be given both. `ruled` [W88; the "which model" part is answered by 1.5]

**4.4 A place written on the spot is permanent.** The next visit finds the same place. `ruled` [W89]

**4.5 Growing the map.** Cold start creates many places, usually enough. When the Narrator needs a new place it first looks at existing places. In a known region it only adds a place at a position on the existing drawing and render; the Narrator never edits the map drawing locally there, because a world that keeps changing feels strange. If no suitable spot is left, it prefers growing the map into the fog: it describes the place, and the painter draws new map for that part together with its neighbours and has the image model render it. How the painter grows the map into the fog is still to be explained by the owner (open question Q4). The "never edit locally" rule binds only the Narrator; the GM/MCP may still edit the map with the player's consent (4.7). `ruled + agreed-draft` [W232 (surviving part); A05-C01-s2 (`A05-C01.json` pick 1)]

**4.6 Drawing a new place waits for the reader; the scene does not wait for the paint.** The tool that draws a new place works like the scene tool: it is executed only when the player has read up to the call, it shows a consent window, and in Auto mode it runs by itself. Once executed, the place is registered at once and the scene continues; the map shows "painting…" for the new part until its picture is ready. `agreed-draft` [A05-C02-s3 with the owner's note (`A05-C02.json`); D81 B06 ("要")]

**4.7 Map editing in V1.** V1 drops only the frontend's "select an area and modify it" (V2, probably with a map creator). Kept: the Narrator registers new places; the GM and MCP agents can modify the map drawing, with re-rendering of the changed part, through a consent-required, blocking tool call (no result until the player approves). `ruled` [W93, W91 (surviving part)]

**4.8 Re-rendering a changed part.** Take the changed part's bounding box and grow it by a small margin of x units; that area stays drawing. Send it to the image model together with the surrounding picture, y units on every side, so the image model fills it to match its surroundings. The values of x and y are open. `ruled` (values open) [W94]

**4.9 Correcting a site.** In the world's project files a mistake is edited like any document, as a new version. In play the player instructs the Narrator through `/system` (the player's out-of-character channel to the Narrator), for example 「/system 图书馆其实是林登学校的一部分，不是单独的场所」. The Narrator applies it with one place-revision tool: rename, rewrite the description, move the position (within the map rules), move a sublocation under another place, turn a site into a sublocation of another site, or merge a duplicate into the right site. It does this only on the player's instruction, never on its own. Each change is one `place_revised` event whose actor is the player, carried out by the Narrator's tool call, with the instruction as its cause, carrying the new version. Nothing is updated in place or deleted; a rewind restores the old version. A merged duplicate is not deleted: its newest version says "merged into {site}", and every lookup, search, meeting and address comparison resolves it to that site; memories are not rewritten. A place's site changes only by such an event; an address comparison uses the versions current at that moment. `agreed-draft` [D-A05-S06; owner D48 item 6 + addendum 3]

**4.10 Places as events; stubs.** Sites are events with versions; a sublocation is always created after its site; a stub site is a full site for addresses and binds the area drawing agent to its id. `agreed-draft` [D-A05-S07]

**4.11 The cold-start map.** The starting map must be large enough, with many places starting unexplored. Places named at world creation appear on the map by name. To be tested: how well the world-creating agent can create the whole map and all places in one go; the player should also be able to set this up. Its size, and whether cold start writes documents for the unexplored places, are open (Q6). `ruled` [W243, W91 (surviving part)]

### 5. Positions on the map

**5.1 Site points and outlines; sublocation positions.** Every site has a point (required), placed at its main building as familiar web maps do; an outline is optional (tool design later). A sublocation's position defaults to its site's; it may equal a parent sublocation's, or be its own exact point inside the site (for example the park café's building). `agreed-draft` [D-A05-S11 (1), (2); owner D50 S-2, D51 Q4, Q5]

**5.2 The Narrator places things by looking.** To place a sublocation, the Narrator may pick a nearby building from a text list plus a map picture labelled with the buildings' names. The Narrator itself looks at the map pictures when placing a place; the pictures stay in its context and compaction handles the size. Therefore the Narrator must be a vision model; V1 refuses a model without vision for the Narrator (C11). Whether the older method of picking a numbered tile and zooming in still applies is with the map session (Q2). `agreed-draft` [D-A05-S11 (3), (4); A05-C03-s1; A05-C01 owner note]

**5.3 The street in front of a site.** Each site records the street in front of it; a stub site in an undrawn area uses the area's generic street. Which street counts when a site faces several is a research item. `agreed-draft` [D-A05-S10 (4); D61-V-front-street]

### 6. Finding places and travel time

**6.1 The place-query tool.** One place-query tool has three modes: (a) nearby sites, with distance and travel time; (b) all sites, grouped by area, paged; (c) keyword search, one or several keywords per call, results per keyword, each labelled with its site (「3A 教室（在 林登学校）」). A site found in any mode can be opened to list its sublocations as a tree. The same tool serves the Narrator, the GM/MCP and characters; for characters it is read-only. `agreed-draft` [D-A05-S05 (2), (3); SP23-rec-tools]

**6.2 Places characters may name.** In conversation a character may mention any place it knows; V1 cannot detect wrong content, and the engine does not check whether the character really knows a place it names (V1 leaves this to the model). When a character names a place in a tool (a meeting, a place query), the place must exist: only existing sites and sublocations, stub sites included. Potential places and streets cannot be named as task places; in V1 task (appointment) places are sites or sublocations only, and characters are encouraged to name sites. A non-existent place is refused at once: the tool call is void, with the reason and a hint to query places. The meeting tool takes an optional free-text note phrased as a suggestion (for example "on the rooftop"); the Narrator decides on arrival. `agreed-draft` [D-A05-S13; A05-C11-s1, A05-C11-s2; D63-Q6-any-known-place (part kept: talk), D67-A, D67-tasks-sites-only, D67-encourage-sites (owner D67, accepted as settled per the decision log of 2026-11-02, "D78 done")]

**6.3 Characters can see where they are and how far a place is.** In DMs a character can see where it is and has a tool to compute travel time to a place, so it can check before proposing to come. The final meeting call still reports the real travel time and refuses a "now" meeting whose travel exceeds 2 fictional hours (C05 has the meeting rule and the refusal line). `agreed-draft` [owner `D84-…-source.md` item 1, `D82-…-source.md` item 3]

### 7. Streets

**7.1 A street is a scene place.** `set_scene` accepts a street as its target. A street is outside every site. Whether the player may stand on a street at all in V1, and how, is under discussion in the map session (Q3). `agreed-draft` [D-A05-S10 (1), (2); owner D53]

**7.2 No tasks on streets; nobody is placed on streets.** In V1 a task (appointment) cannot be placed on a street (6.2). Presence refresh never places characters on streets. The Scheduler could place them there in principle, but V1 does not. `agreed-draft` [D-A05-S10 (6), D-A05-S14 (2); owner `D63-…-source.md` ("定时任务可以放，只是V1不用放"), `D67-…-source.md`]

**7.3 Street pictures per area.** One shared street picture per planned area; streets of different areas may look different. `agreed-draft` [D-A05-S10 (5), D-A05-B01 (2); SP24-Q7]

### 8. The map as the entry point; pressing a place

**8.1 The map is V1's main entry point.** The map is V1's main interaction and way into the world. A player without ideas turns to the map. `agreed-draft` [D-A05-S12 (1); FE-A05-01]

**8.2 Pressing a site opens a preview; "前往" moves.** Pressing a site first opens a preview like those of familiar web maps and zooms to it. The preview shows: name, backdrop, a gallery of its sublocations' pictures, kind, address, travel time, a button to add a star, and the description. It shows no "visited" flag, because an unvisited place already reads "to be explored" (待探索). Comments come in V1.5. Pressing **前往** in the preview is the player's move request and approval at once, for that place. There is no street panel in V1 (cut as a pseudo-need). `agreed-draft` [D67-street-panel-cut (owner D67 Q3); D69-S2-site-preview (owner D69 S2); D-A05-S12 (1) as changed]

**8.3 No refusal tool; closed places are narrated truthfully.** The Narrator always calls `set_scene` to the place the player chose. If the place is closed or does not admit strangers (a mall at night), the player is at that place, and the Narrator narrates it truthfully (closed, empty, no entry) and may offer moves through `user_turn`. V1 has no opening-hours data: tools report the time truthfully, and the Narrator prompt says that time is a factor and a place's nature changes with it. `agreed-draft` [D-A05-S12 (2), (3); D61-S9.2-3; FE-A05-04; owner D52 N3, D53 S1, D54 P1]

**8.4 Position and time change only when the move is executed.** The player's position and the clock change only when `set_scene` has actually been executed (after the player read up to it and approved where needed); the tool result tells the Narrator the arrival time and the time spent. (The waiting rule itself is in C02/C09.) `agreed-draft` [D-A05-S12 (4); owner D52 N2]

### 9. Discovery, notes, stars and home

**9.1 Undiscovered places are hidden.** "Not yet discovered" means hidden until the player goes there; a name can already be registered. On the map an undiscovered place shows its name only; its picture and description read "to be explored" (待探索) to encourage the player to go; its picture shows as "?". The Gamebook does not show undiscovered places. `ruled` [W91, W226, W243]

**9.2 Discovered means visited in person.** A place counts as discovered when the player has been there in a scene. Places the player has visited are marked on the map. This is a designed difference in V1: the player can hear about places from characters, and characters can query the place documents, which encourages the player to go. (Exception: places kept at a rewind count as visited, C09.) `ruled + agreed-draft` [W230 (surviving part; "main place" now means site); D-A05-S12 (5); FE-A05-03; A05-C09-s1]

**9.3 Home is a functional place.** Home is not a special screen; it belongs to the category of functional places (like the estate agent), researched later; probably not in V1 Beta, in the V1 release. The player changes home through a functional place on the map (the estate agent), with the GM as fallback. A character that has never been placed by the Scheduler is at home; V1 does not handle whether the player knows where a character's home is. `ruled + agreed-draft` [W253; W57 (surviving part: estate agent); D-A05-S14 (1); A05-C09-s1]

**9.4 Map comment replies are V1.5.** Replies to the player's comments on the map (which would arrive in the Inbox) come in V1.5. `agreed-draft` [D70-I1, owner `D70-…-source.md` I1]

### 10. Characters on the map

**10.1 Presence refresh places characters at positions only.** Presence refresh (every 30 fictional minutes) places characters at sites and sublocations, never into scenes and never on streets; only the Narrator makes a character present in a scene. It skips a character that is travelling or bound to an active meeting. A character with an upcoming task is placed only where it can still arrive at the task place in time; nothing about this is written into the character's context (no out-of-character hint). `agreed-draft` [D-A05-S14 (2), (3); D61-T12; D61-V-presence-refresh; owner `D83-…-source.md` R4 ("第二个不要写，容易OOC")]

**10.2 Location encounters.** Location encounters (the Scheduler's chance encounters tied to places) appear only on unexplored places, or on unexplored regions when fewer than 5 unexplored places remain (larger render; the map role registers new places). Random events and characters can also appear in known places without re-rendering. `ruled` [W59, LATER-13 (surviving part)]

### 11. Backdrops

**11.1 The image catalogue and pointers.** Each world keeps a catalogue of backdrop pictures. Each picture has a one-line caption and its own time-band versions. A picture belongs to one site (the site's library) or is shared in a named area (labelled with that area). Common public places such as streets use the area's shared picture; when that area has none, a new one is generated. Every scene place (site, sublocation, street) points to one picture by its id; several places may share one picture. The pointer is recorded as an event (append-only) and follows the rewind rules like other events. There are only two choices: reuse a picture or make a new one with concrete requirements; there are no edited variants, because editing is a new generation for an image model anyway. `agreed-draft` [D-A05-B01; SP24-rec-catalogue, SP25-rec-scope, SP24-Q2; owner D47, D49 item 1, D50 S-1]

**11.2 The Narrator chooses the backdrop.** There is no separate backdrop decider; the Narrator, which already describes places, chooses. When a `set_scene` goes to a place, the engine tells the Narrator truthfully: the place's current picture (its caption), or that it has no picture yet, or that generation is off; which pictures are available (this site's library first, then the area's shared pictures); and how to pick one or ask for a new one. `set_scene` returns the current picture's caption and a reminder that the Narrator can change it if it does not fit. Tool results say when a new picture is advisable and when not. The Narrator points a place to one picture and never handles time of day: the tool text says that the picture for each time of day is handled by the engine (weather is V1.5). Pictures are generated only when the Narrator asks for a new one; nothing is painted when a place is created. A time-band switch happens after the Narrator has confirmed that no new picture is needed. `agreed-draft` [D-A05-B02; SP24-Q3; owner D49 addendum, D50 S-1, S-4]

**11.3 A new-picture request names what is missing.** A request for a new backdrop must carry concrete requirements: the prompt makes the Narrator write what the existing pictures lack and what to generate. Backdrops are one thing; the Narrator can also make special scene pictures, which are extra. `agreed-draft` [D62-N6 (owner D62 N6); SP24-rec-missing-guard]

**11.4 Four time bands.** The time bands are morning (早晨), noon (中午, which is the day picture and the reference), dusk (黄昏) and night (夜晚). When creating a world the player may switch off the day/night change to save generation cost. Weather stays V1.5. `ruled + agreed-draft` [W414 (surviving part); D62-Q5 (owner D62 Q5); D61-V-time-band]

**11.5 Time-band pictures on first encounter.** Each picture gets a separate version per time band, generated only on first encounter: when the player is actually at that place in that band (enter at 12:00 and leave at 13:00: no night picture; enter after sunset on a later day: the night picture is made then). The noon picture is the only reference for every other band; band pictures are never made from each other, because errors add up. Band versions belong to the picture, so every place sharing it shares them. While a band picture is being made, the frontend shows the noon picture blurred and dimmed with a spinner. Setting "a new picture for each time band", default on; off → the noon picture only. `agreed-draft` [D-A05-B03; D61-T22; SET-bands; FE-A05-06; owner D49 item 3]

**11.6 One generation switch and the DEFAULT backdrop.** There is one switch, and it controls generation only. With generation off, no new pictures are made; existing pictures are still used and can still be picked; places without a picture show the DEFAULT backdrop (a blurred gradient of the theme colours, which the player may also upload or generate). The Narrator is told the truth: with generation off, the tool says so and it may pick an existing picture or DEFAULT; with generation on, a place without a picture is reported as "no image yet" and it may pick one or ask for a new one. The switch never changes or hides pictures already made. A place that used DEFAULT is reported as "no image yet" at its next entry once generation is on. There is no separate "show no images" switch in V1. `agreed-draft` [D-A05-B04; D62-Q4 (owner: 「一个开关，只管生成」); D61-T21; SET-generation; FE-A05-05]

**11.7 The player decides each new picture.** The price is shown. When the Narrator asks for a new backdrop, the frontend shows a consent window with "generate" (生成) and "use default" (使用默认). The result is reported truthfully to the Narrator ("the player chose X; you may continue"); after "use default" the engine records that there is no new picture, handled like DEFAULT. Asking every time is a deliberate game trade-off; a player who does not want to be asked changes the setting. In Auto mode new pictures are generated: Auto accepts the Narrator's requests. With generation off and Auto on, the place gets DEFAULT. The image setting has three states: off, ask each time (default), and automatic. `agreed-draft` [D62-Q9 (owner D62 Q9); D63-ask-each-time (owner D63: 「每次都再问一遍是游戏取舍。你的流程是对的。注意Auto模式下是自动生成新图」); D67-E (owner D67 E); SET-generation (the three states come from the proposed flow the owner called correct); see open question Q11]

**11.8 Uploads and picture corrections.** The player may upload pictures: shared pictures (for an area, labelled as such) and site pictures, never a picture for a sublocation. A global switch "site uses one general picture", default off: on → an uploaded site picture is used for every place in that site; off → new sublocations of that site get pictures generated from the upload (owner's reason: sites keep gaining sublocations, and in-game generation should be encouraged). Through `/system` the player may ask for changes to a picture just generated; the frontend shows a hint the first time. `agreed-draft` [D-A05-B05; SET-site-general-image; FE-A05-07; owner D49 item 6 + addendum]

---

## History

| Superseded item | Replaced by | Whole / part | Note |
|---|---|---|---|
| W57 round-8 place registration (numbered tiles, zoom, map agent edits the drawing) | D-A05-S05 (one site tool, three-mode query); tile pick handed to the map session (D81 B01) | part | The tile method's status for placing is open (Q2). |
| W57 "special home screen" | W253 | part | Home is a functional place (B-22 answered). |
| W57 "creating places is the Narrator's job" (round 8 form) | W232, D-A05-S05 | part | Kept as 4.1; the tool is now the site tool. |
| W91 map editing and cold-start points | W93 | part | Kept as 4.7, 4.11, 9.1. |
| W230 "discovered = visited a main place" | D-A05-S01 | part | "Main place" now means site. |
| W232 / W239 how places are added | D-A05-S05 | part | Search first, 150 m check, one site tool. |
| W414 bands "day, noon, sunset, night" | D62-Q5 | part | Morning, noon (= day), dusk, night. |
| B-22 home: screen or scene | W253 | whole | |
| C-07 which model runs the map agent (W88) | A05-C02-s2, D81 B02 | part | One map role in the model list; agent split to the map session. |
| D63-same-street-address "same street = same address" | D67-same-address | part | Adds "within the same area". |
| D-A05-S02 (3) "levels come into being on first committed use" | D-A05-S09 | part | Narrative criterion; option B. |
| D-A05-S02 (4) / SP23 soft depth guard "4 below the site" (rec) | Depth setting, default 3 (D81 A03, D82, D83) | whole | Now a hard refusal against the latest setting. |
| D-A05-S04 note "café undecided; specialist on over-creation" | D-A05-S04, D-A05-S01 | part | Gate test decides; no specialist. |
| D-A05-S06 note "V1 status of /system open" | D-A05-S06, D-A07-01 | part | `/system` is V1. |
| D-A05-S08 note "what a street and a station are, open" | D-A05-S08, D-A05-S10 | part | Streets own kind; no stations in V1. |
| D-A05-S10 (3) a street click moves the player and calls the Narrator | D67 Q3 (street panel cut), D69-S1 (a click does nothing; open) | part | See Q3. |
| D-A05-S10 (6) / D-A05-S13 (1) "no meetings on streets" | D62-Q6 (meetings may be on streets), then D67-tasks-sites-only | part | Net effect: no tasks on streets in V1. |
| D-A05-S12 (1) "a map press is the move request and approval at once" | D67-street-panel-cut, D69-S2 (preview, then 前往) | part | Approval moved to the 前往 press. |
| D-A05-S13 (1) characters may name only existing places | D63-Q6-any-known-place, D67-A | part | Talk: any known place; tools: existing places only. |
| SP23 §3.1 "Café Mondschein inside an open park is its own site"; SP23-Q4 | D-A05-S01, D-A05-S04 | whole | Park-run café inside the gates belongs to the park. |
| SP23-rec-gate-test | D-A05-S01 | part | Example changed by owner D50 S-2. |
| SP23-Q6 mistaken site marked as alias by GM/MCP | D-A05-S06 | whole | `/system` + place-revision tool. |
| SP23-Q7 "whole streets never sites, spots on them are" | D-A05-S10, D67 Q4 | whole | Streets own kind; squares and pedestrian streets are sites. |
| SP23 recs "platforms inside the station", "spots on a street are sites", "a place's site never changes", alias rec | D-A05-S04, S06, S08, S10 | whole | |
| SP23-rec-inner-not-on-map "inner places share the site's position" | D-A05-S11 (2) | part | A sublocation may have its own point. |
| Rev 4 glossary + §6 (exterior-atomic / interior, "always flat") | D-A05-S02 | part | Rev 4 is an owner file; not edited. |
| Hand-over list of 2026-11-01, section 3: "a place needing a new backdrop is a sublocation" | D-A05-S09 | part | Also when addressed by id; pictures may be shared. |
| Owner D50 map-entry text (Narrator refuses with a tool, frontend does not move) | D-A05-S12 (owner D52 N3) | part | No refuse tool. |
| Owner D51 Q2/Q3 refuse tool with a place field | D-A05-S12 | whole | Withdrawn by the owner. |
| Refuse-entry tool (proposed in the discussion) | D-A05-S12 | whole | Never ruled. |
| D61-Q4 "images off" switch | D62-Q4 | whole | One switch, generation only. |
| D61-Q5 which bands | D62-Q5 | whole | |
| D61-Q6 squares/promenades | D62-Q6, D67-squares, D67-tasks-sites-only | whole | |
| D61-N6 "new image names the missing feature" (draft text) | D62-N6 | whole | Owner wording: write what is missing and what to generate. |
| D64-Q2 a street task needs street + anchor | D67 Q2 | whole | Characters rarely need a street spot; name sites. |
| D64-Q3 street panel with 前往 | D67 Q3 | whole | Street panel cut; site preview. |
| SP24 §3.2 text-only backdrop decider; SP24-rec-decider | D-A05-B02 | whole | The Narrator chooses. |
| SP24 variants `variant(image_id, edit)`; SP24-rec-variants | D-A05-B01 (4), D-A05-B03 | whole | Only reuse or new. |
| SP24 §5 time bands by tint overlay; SP24-rec-tint-bands | D-A05-B03, D62-Q5 | part | Separate band pictures from the noon reference. |
| SP24 Q8 uploads V1.5; SP24-Q8 | D-A05-B05 | whole | Uploads in V1. |
| A05-C13-s1 evening/night as light edits of the day picture | D-A05-B03 (2) | part | New picture per band, noon as single reference. |
| Rev 4 litmus "one sublocation = one backdrop" | D-A05-B01 (3), D-A05-S09 | part | One place points to one picture; pictures shared. |
| Rev 4 §6/§14 painter fires a backdrop at creation | D-A05-B02 (6) | part | Only when the Narrator asks. |
| SP25-rec-map-crop (zoomed map crop for unpainted places) | D-A05-B04 | whole | DEFAULT gradient instead. |
| Settings register "scene backdrop images on/off" (SET-backdrops-onoff) | D-A05-B04, SET-generation | whole | It is a generation switch. |
| A05-C14, C15, C16, C19 (A05 info cards) | — | — | Restate existing rulings; nothing new to register. |

---

## Open questions

Each item: what is asked, and any recommendation on record (whose).

- **Q1 — Map stack and file format.** Is the map built on MapLibre with GeoJSON (the owner asked whether this was remembered right, D67 (1)), and what replaces the "SVG" wording of the older rulings? MapLibre is not yet a project dependency (only the test kit pins it). *On record:* D78 rec (B03), accepted in D81: write the place register format-neutrally (done in 1.1) and confirm the stack; the map session's batch 1 (M01, item S3) asks the stack question. [D67-stack-q, D64-rec-maplibre-dep, M01, B03]
- **Q2 — Placing a new place: numbered tiles or a labelled building list?** The owner picked the tile-and-zoom method on 2026-10-25 (A05-C01 sub 0); D61 then wrote the three-mode place query and the labelled building list (D-A05-S05, S11). Owner D81 handed this to the map session. [A05-C01-s1, B-14, B01]
- **Q3 — May the player stand on a street, and what does a street click do?** Owner D69 S1: a click on a street does nothing (as in familiar web maps); searching a street name moves the player to the middle of that road (travel time still counted); asks whether to tell the Narrator, whether V1 allows the player on streets at all, and how "walk freely on the map" works. *On record:* map-session draft M02 B2-1 rec: fixed points only (search → middle of the segment, leaving a site → its front street), the Narrator always told through `set_scene`, no click-anywhere walking in V1; not yet put to the owner. Related: W93's "the frontend can enter any position on the map" and A05-C19's "click anywhere → Narrator" (see conflict K3). [D69-S1-street-click, M02, D64-rec-keep-streets, FE-A05-02]
- **Q4 — How the painter grows the map into the fog.** The owner will explain later, together with wording and what compaction keeps. [C-26, R13-noted-C-26, W232]
- **Q5 — Map units, scale, one map vs two levels, map edge.** The owner noted all three need a real test before ruling. Also open: the re-render margins x and y. [A05-C05, R13-noted-A05-C05, LATER-13, C.2-todos-C07, W94]
- **Q6 — Cold start.** Who marks potential places at cold start; whether cold start writes documents for unexplored named places; the start map's size. *On record:* SP23 rec: cold start registers sites only (name + one line), key places may get a few sublocations from the area agent; map-session batch 1 (M01 B1-4, SYNTHESIS rec): the hub district plus direct neighbours (about 3–6 areas) drawn in detail, the rest a registered reserve; a hand-over note mentions V1 games likely start in about 5 km (not classified). [A05-C07, C-25, SP23-rec-cold-start, W243]
- **Q7 — Map markers.** Which marker kinds exist ("?" encounter portraits vs bubbles vs location encounters), what pressing a "?" elsewhere does, and whether the player can press into the fog. Map press is partly covered by 8.2. [A05-C08]
- **Q8 — What the map shows of people and potential places.** Which homes the map shows; whether Scheduler-placed characters at undiscovered places show; whether potential places are visible. [A05-C10]
- **Q9 — Functional places.** Place with bound tools vs a functional character; which functional places every V1 world must have; how plugins add them. Partly touched by institutions (each place may belong to an institution; minimal institution table, C04) and by D81 P06 (functional characters become contacts after appearing in a scene with the player). [A05-C12, W253]
- **Q10 — Splitting long roads.** Should a long road be split per area (the owner: "a road always has places where it is cut"; nobody says "meet on the ring road")? Handed to the map session. [D69-S3]
- **Q11 — The image setting's "automatic" state vs Auto mode.** The accepted flow has a three-state image setting (off / ask each time / automatic) and also says Auto mode generates. Is the "automatic" state needed when Auto mode already accepts the request, or does it mean "generate without asking even outside Auto mode"? *My rec:* keep the three states, and read "automatic" as "never ask, in any mode"; Auto mode makes "ask each time" behave like "automatic". [SET-generation, D63-ask-each-time, D67-E]
- **Q12 — A place's picture after its description changes visibly.** When a place's description changes in a way you would see, is its picture re-checked? Edits are ruled out (11.1); a change would be a new-picture request by the Narrator. Not answered. [SP24-Q6]
- **Q13 — Map expansion direction.** Owner reading-page comment: the map grows where the Narrator finds it narratively fitting inside the planned area, not in a fixed direction; SYNTHESIS 6.6 formally unanswered. [D5x-record-6.6-map-expansion]
- **Q14 — "Star" naming collision.** The home marker was once called a "star" (L-04), which collides with the player's own stars (bookmarks). W413 now separates home (a house) and star; confirm no other text still uses "star" for home. [D37-Q4-star-wording]
- **Q15 — Pointer note.** D61 read the owner's 「ID指向对应的图」 as the answer to what a picture pointer is; effectively answered by 11.1, never confirmed. [D61-N5]
- **Q17 — Older items from the 2026-10 decision files.** The owner accepted the recommendations on record for all 18 legacy items (D81), but which item got "keep", "research", "later version" or "void" is not on record. Those touching this component: REG-T-13 (a deterministic travel-time tool; now close to 6.3), REG-T-14 (moving between inner places costs 1 fictional minute, possibly against "a presence-only `set_scene` takes no time", C06), REG-L-01 (familiar map conventions, one picture per long avenue, no 360° or 3D in V1, local ComfyUI later), REG-L-03 (height and viewpoint pictures, V2/V3), REG-L-12 (a top-left minimap, candidate), DN-W-04 (local ComfyUI later), DN-W-11 (every drawn feature has an id; blank regions ignore clicks; selection by geometry; a road may have a parent id with enterable segments; partly matches 1.2). *Ask:* record the per-item outcome so these can be merged or dropped. [`unclassified.md` part 1]

## Research items

- How to describe geography to the Narrator, which may also view the rendered map — owner's own research item. [owner `D83-…-source.md`]
- Narrator test with ~5 borderline site cases (café in park, shop in mall, compound, campus, street spot); the gate test is untested. [SP23-rec-test]
- Wording of the sublocation criterion, balancing lazy and aggressive creation. [D61-R6]
- Backdrop tool wording: time-of-day pictures handled automatically; when a new picture is or is not advisable. [D61-R5]
- The map picture labelled with building names for the Narrator; site outline tools. [D61-R9]
- A site facing several streets: which is the front street; the generic street for stub sites. [D61-R13]
- Round-3 map test: one area drawn by two groups, tools only vs tools + `run_script`; compare gate pass rate and cost. [D61-R4]
- The remaining 13 SYNTHESIS map questions (6.1, 6.2, 6.4–6.14). [D61-R15; now in the map session's batches]
- Caption search for large catalogues: SQLite FTS5's default tokenizer and Chinese captions (FTS5 trigram cannot match 2-character Chinese queries; prefer a kind field or a model shortlist). [D61-R11, SP25-rec-fts5]
- Narrowing captions by scope (this site, then shared) before the Narrator reads them; captions in one fixed language; the brief used to paint = the first caption. Scope order adopted (11.2); the rest undecided. [SP25-rec-narrow-captions]
- Geographic levels and clickable street names in MapLibre (one map-level click handler querying label, road-label and an invisible wide street "hit" line; the engine computes street positions). [D63-maplibre-levels, D64-rec-click]
- D64 recommendations: four V1 levels (area, street, site, sublocation; a street position is a position, not a level); keep streets in V1; the engine computes "street + nearby place" (never coordinates) for the Narrator and task records; every road segment carries an explicit `street_id` and every site a stored `front_street_id`. [D64-rec-levels, D64-rec-keep-streets, D64-rec-street-position, D64-rec-street-id]
- Random but plausible 2D building footprints (a square base plus attachments); D68 report done in the map session. [D67-footprints, M-ext]
- Do image models accept SVG? If not, the engine rasterises; the map role marks rendering details (roads, rails, meaning of parts) in red lines and text on the picture sent to the image model. Answered by SP21/R28 (rasterise; annotations as a separate guide picture plus a text legend); not ruled. [A05-C04-note]
- Who creates what at drawing time: planner registers sites, area agent draws each registered site and stub under its id, gate checks (footprint per site, no overlap, ids unchanged); a potential place = an unnamed site slot. Map-session material. [SP23-rec-creation]
- Paint on first entry; prefetch home and the first scene at cold start (prefetch not carried). [SP24-rec-first-entry]
- Fields of the backdrop-assignment event (decision, must_show, missing, reason, fingerprint, as_of); only "the pointer is an event" is decided. [SP24-rec-ledger-fields]
- Rev 4 texts that would change ("one sublocation = one backdrop" → "one place = one slot, slots may share"; "backdrop fired at creation" → "at first entry"; T-19 three pre-generated backdrops replaced); substance adopted, Rev 4 text not changed. [SP24-rec-rev4-text]
- Time-band backdrop follows engine time, not the time stamp of the content shown (rec, never confirmed). [D43-§3.3-backdrop-engine-time-rec]
- A pending per-picture "generate / use default" consent window at a rewind target: void like a pending consent window? [D65-RT-72]
- Sublocation depth guard of 4 (SP23 rec) — closed by the depth setting (3.2). [D-A05-S02(4)-rec, SP23-rec-depth]

## Conflicts found while writing

- **K1 — Is a street an address?** D-A05-S10 (7) says a player on a street is in no site, so the "she comes to you" consent window (the same-address case) cannot appear there and the same-site meeting window cannot open. Owner D63/D67 later say the same street within the same area is the same address. *Example:* the player stands on 中山路 in the old-town area; Mia, also on 中山路 in that area, proposes to meet: D-A05-S10 gives her only "go now" or "add to tasks", D67 gives the same-address case. *My rec:* D67 is later and owner-verbatim, so it wins for the consent-window kind; but the question is moot until the map session decides whether the player can stand on streets at all (Q3). Ask the owner to confirm once Q3 is settled. [D-A05-S10 (7), D67-same-address, D64-Q1]
- **K2 — "Generation only" switch vs a three-state image setting.** D62 Q4: one switch, generation only. D63: a per-picture consent window plus a three-state setting (off / ask each time / automatic), which the owner called correct. These fit if the switch is the "off" state of the three-state setting. *Example:* the player wants never to be asked but still wants pictures: D62 offers no such state; the D63 flow does ("automatic"). *My rec:* one setting with three states (off / ask each time, default / automatic); "off" is D62's switch. See also Q11. [D62-Q4, D63-ask-each-time, SET-generation]
- **K3 — "The frontend can enter any position on the map".** W93 keeps entering any position on the map (the Narrator then receives the map drawing and render, as for a Scheduler-triggered place), and A05-C19 restates "click-anywhere → Narrator". Owner D69 S1 says a street click does nothing, and the map-session draft recommends no click-anywhere walking in V1. *Example:* the player taps an empty field between two sites: W93 calls the Narrator to make a place there; D69/M02 do nothing. *My rec:* treat W93's sentence as open with Q3, not as in force; ask in the map session. [W93, A05-C19, D69-S1, M02]
- **K4 — Who registers drawn places: the map role or the Narrator?** A05-C02-s1 says the one map agent "registers places"; D-A05-S05 says only the Narrator and the GM/MCP add sites, and SP23's recommendation has the planner register all sites and area agents draw them under their ids. *Example:* during cold start the area agent draws a bakery that no one registered: may it register it? *My rec:* read "registers places" as registering what was planned or drawn at world creation and fog growth (map role), and the site tool as the only in-play route (Narrator, GM/MCP); confirm in the map session with B02. [A05-C02-s1, D-A05-S05, SP23-rec-creation]
- **K5 — The day/night switch and the per-band picture setting.** W414 lets the player switch off the day/night change at world creation; D-A05-B03 (4) has a setting "a new picture for each time band" (off → noon picture only). I merged them in 11.4/11.5 as the same switch. *Example:* if they are two switches, a player could keep the day/night change on but get no band pictures, and it is unclear what the screen shows at night. *My rec:* one setting, as written; ask the owner whether W414's switch is meant to be a world-creation choice (fixed per world) or a setting the player can change later (the D61 setting is changeable). [W414, D-A05-B03 (4), SET-bands]
- **K6 — The older rulings' "SVG" wording.** W57, W88, W91, W93, W94, W232 and A05-C04 all speak of an SVG drawing, while D64, SP23 and the map session assume GeoJSON in MapLibre. I wrote "map drawing" throughout. *My rec:* keep the neutral wording until Q1 is settled (as accepted in D81 B03). [B03, Q1]

## Cross-references (primary in other components)

These rules affect the map and places but are written in full elsewhere.

| Topic | Items | Component |
|---|---|---|
| A map move is an instruction to the Narrator, carried out with `set_scene`; it interrupts the narration and only the scene tool may follow; the engine executes the move itself if the Narrator keeps failing; a cut between press and `set_scene` voids the press | W263, W270, W279, W305 | C02, C09 |
| Every move is a consent tool; a presence-only `set_scene` needs no approval and takes no time; time starts at the approval; the consent window is worded as a journey, lists the appointments passed, and typing counts as a refusal; new input while a consent window is pending cancels the move | W19, W20, W70, W329, W368, W373, W376, W398 | C02, C06 |
| Travel through a `user_turn` option: the press is the approval for that same place; moves the Narrator starts itself keep the consent window; asking for the destination; leaving inside the fiction | W13, W14, W68, W69, W404, W424, TO-13 | C02 |
| One move consent window shows travel, extra time and the commitments passed; the frontend shows what changed | D81 P11 | C02, C06 |
| A map leave is not a compaction point | W43, W67 | C08 |
| Characters know places from their own horizon; the Narrator's full compaction updates the public place documents; every compaction updates each passed place; one current-state line per NPC in the place documents | W151, W200, W287, W346 | C03, C08 |
| Compaction wording storing world facts (who runs a place, opening habits) | D61-R1 | C08 |
| Narrator prompt line: time changes a place's nature (open/closed/empty) | D61-R2 | C02 |
| The Scheduler on the map: every character a candidate, a random subset placed; skips travelling and meeting-bound characters; encounters create nothing until the player clicks ("?" portraits); discovery spots | W27, W32, W162, W177, A05-C17, D61-V-discovery-spots | C05 |
| Meetings and places: "go now" press; the three consent windows; address = site for the consent-window kind; registration at T at the meeting place; the same-site 30-minute window; the 2-hour travel cap on both "now" windows and the refusal 「我现在很远，要不以后见？」; meeting places refused when streets, potential or unknown | W166, W264, D-A06-01, D-A06-02, D-A06-17, D-A06-26, D-A06-28, D61-T9, D61-T13, D61-T14, D62-Q6, D63-tasks-on-streets, D67-tasks-sites-only, D44 rec, FE-A06-39, D82, D84 | C05 |
| The map shows no other characters at the player's position | W102 | C02 |
| Rewind: places and characters that first appeared after the landing point are a player choice (all or nothing; kept places count as visited, come with their documents, map and renders); painter output follows that choice; identical-input scene pictures and map renders are reused; document versions; image jobs in flight at a rewind | W90, W229, W238, W308, W313, W355, W364, W400, A05-C18, C-08, D65-Q5, D65-RT-69,70, SP24-Q10 | C09 |
| Player edits of public place documents rewind with the world; GM recovery of edits; notice to a running scene | W225, W228, W236, C-22 | C09 |
| Map notes and stars (accessible to the GM, follow the place at a rewind) | W217, W229 | C01, C09 |
| The Narrator must be a vision model; the map role needs one too; image settings and the frontend items listed above | A05-C01-note, A05-C02-s2, FE-A05-01…07, SET-bands, SET-generation, SET-site-general-image, SET-image-cap, D61-Q9, SP24-Q9, SP25-rec-crossfade, settings-register images on/off | C11 |
| The Narrator's special scene picture tool (foreground characters blended into the background); whether theme pictures and special pictures are one tool | A05-C13-s2 | C02 |
| Sleeping at home vs the map method; the player's own time skips | W395 | C06 |
| Inbox: functional places may have mail addresses; institutions; each place may belong to an institution (field left empty, registrable); functional characters become contacts once they appeared in a scene with the player | D63-inbox-v1, D69-G2-inbox-sources, D70-I2, D71-V3-institutions, D81 P06 | C04 |
| Cold start and other worlds' map rules; plugin place ids minted by the engine and plugin map layers namespaced; plugins changing engine tools; licence of uploaded pictures | D5x-record-6.2-other-worlds, D66-PC-map, D61-R10, D61-R14 | C10 |
| Deferred: V2 map creator; characters choosing their own destinations | C.2-deferred | C01 |
| Characters do not need to know about task registration; tasks are still sent to them | D81 P04 | C05 |
