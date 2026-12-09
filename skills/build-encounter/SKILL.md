---
name: build-encounter
description: Build one D&D encounter in the DM's DndPlaybook library from creatures that fit it, chosen from their own monsters and NPCs and the SRD Compendium, through its MCP tools. Use when the DM asks for an encounter, a fight, a combat, an ambush, a monster lair or a creature to meet at a place, for a party of any size. Builds one encounter (two or three at one site if asked), not an adventure or a campaign.
---

# Build an encounter

An encounter generator picks creatures by challenge rating. A DM picks them by what lives in the place
and what the fight is about: kobolds in a dragon's warren, the cult's own fanatics at its shrine, the
wolf pack the village has been complaining about. This skill does the DM's picking, from the creatures
the DM already has and from the SRD Compendium, and leaves the maths and the writing to DndPlaybook's
encounter draft.

The output is one encounter document in DndPlaybook, homed at its place and so in its campaign, whose
Combatants block links every creature to a record or a Compendium entry and rates the fight. Work
through the steps in order; each ends on its criterion. Build two or three encounters only when the DM
asks, all at one site: an adventure's worth of encounters is a campaign skill's job.

## 1. Find the fight

Read the library before asking anything:

- **The place.** If the DM names one, find it with `search_library` or `list_locations` and read it
  with `get_location`: its page, the places inside and above it, and who and what is placed there.
- **The campaign.** `list_campaigns`, then `get_campaign` for the one the place is in, or the one the
  DM names. Its player characters give the party size and level (`get_character`), and its monsters,
  NPCs and documents say what the party has met and who opposes them.

Then ask the DM, in one message, only what the library did not answer:

- Party size and level.
- Where it happens: a place in their library, or a few words.
- What the fight is about, or its tone: the cult defends its ritual; a hungry beast; a grim ambush.

Difficulty is `moderate` unless the DM says otherwise.

Done when you can state, in one line each: the party (size and level), the place and its campaign or
none, what the fight is about, and the difficulty.

## 2. Choose the creatures

Look for creatures that belong in the place and the story, in this order:

1. **The campaign's own monsters**, from `get_campaign`, then the rest of the DM's monsters
   (`search_monsters`, `list_monsters`). The DM made them for their world, and each one with a stat
   block carries its CR. Read each candidate with `get_monster`.
2. **The SRD Compendium**, for everything else. The Compendium finds creatures by name only, so think
   of the creatures that fit (what lives in a marsh, who serves a necromancer) and look each up with
   `search_compendium`, `kind` creature. Read its CR, type and stat block, and drop one whose block does
   not match what the fight needs.
3. **An NPC** of the DM's only when the place or story already puts them there: the bandit captain who
   runs this camp. Read them with `get_npc`.

Most fights will be Compendium creatures. What comes next depends on the encounter's type:

- **Combat**: the page gets a Combatants block that rates the fight, so set the counts as below.
- **Social** (bargaining with a dragon, questioning a captive ogre): the page gets a Cast table and
  Checks instead, with no Combatants block and no XP. Pick who is present for the story, and skip the
  XP steps here and the Combatants checks in step 3.
- **Exploration** (getting past a sleeping beast, crossing a nest): creatures on the side of the scene
  go in an incidental Combatants block, which may be empty and is not held to a difficulty. List any
  that could be roused, with counts, and skip the XP steps.

For a combat, pick for fit first, then set the counts so the fight holds its difficulty and the party
can survive it:

- **Total the XP.** Each stat block's CR line gives its XP ("CR 2 (XP 450; PB +2)"). Add up each
  creature's XP times its count, and bring the total inside the difficulty's band in **XP budget** below.
  The draft holds a fight to that band: one short of it gets more of a Compendium creature you fielded
  as a group, one over it loses some, and the page does not say so. A fight already inside the band
  keeps your counts.
- **Close a gap without a crowd.** Short of the band, raise a group's count, add a stronger creature,
  or bring the extra enemies in as a later wave, keeping to how many may act at once in **Encounters
  for a party** below. If no mix of fitting creatures reaches the band within that, propose a lower
  difficulty rather than a fight that breaks it.
- **One player character:** one or two enemies, or one tough one, and a way out of the fight.

**A creature with no stat block.** The DM's own monster or NPC with no stat block rates as 0 XP and
throws the difficulty off. Ask the DM whether to draft one with `generate_stat_block`, at the CR you
propose and with its `role` in a few words, under 50 characters ("brute", "ambusher"). Say the CR you
chose. If the DM says no, use a Compendium creature instead.

**A reskin.** When an SRD creature fits the stat block but not the story (a Wolf as an Ash Hound), use
the SRD creature by its Compendium name in the fight and describe it as the reskin in `notes`. Do not
make a record for it yet: step 4 offers that.

Compendium creatures get no records: the encounter names them. Only a foe with a name and a story of
their own gets a record, made with `create_monster` or `create_npc` and given a stat block before the
encounter is drafted.

Propose the fight in chat before creating anything: the creatures and how many, each with where it
came from (the DM's record, or the Compendium with its CR), the XP total against the band, any reskin, the objective beyond killing,
the ground, and how the fight can end other than in death. Ask the DM to approve or change it.

Done when the DM has approved the creatures and the fight. Nothing is created before this.

## 3. Build it in DndPlaybook

Create the encounter with `create_document`, `kind` encounter:

- `home`: the place's UUID, so the encounter is listed under the place and in its campaign. With no
  place in the library, the campaign's UUID; with neither, leave it unset.
- `steering`:
  - `type`: `combat`, or `social` or `exploration` for a meeting with a creature that need not come to
    blows (bargaining with a dragon, getting past a sleeping beast).
  - `party_level`, `party_size`, `difficulty`.
  - `monsters` and `npcs`: the UUIDs of the DM's own creatures in the fight. The draft must use these.
  - `where` and `tone`.
  - `notes`: every creature with how many of each, stated as fact: the Compendium creatures by their
    exact Compendium name, singular, and the DM's own by their record's name, since `monsters` and
    `npcs` carry no count ("4 Wolf, 1 Dire Wolf, 2 Reed-Light"); each reskin and what it looks like; the objective, the
    ground, the waves, how many enemies act at once and how the fight can end. Keep it under 2,000
    characters.

Wait for the draft: it has landed when `get_document` returns written sections, usually within one to
two minutes. Read again until it has, rather than moving on.

Then read the page with `read_page` and check it against the approved fight:

For a combat, and an exploration with creatures in its block:

- **Every Combatants row links.** A row linked to a record or marked "(compendium)" is rated. A row
  left as plain text is not, and a row sent by name alone stays plain text. Fix it with `edit_page`, as
  a combatants block whose row names the creature by `entityType` and UUID: `"compendium"` with the
  UUID `search_compendium` gave, or `"monster"` or `"npc"` with the DM's record's UUID.
- **The creatures are the ones approved.** If the draft swapped a creature for another, put the
  approved one back and note it for the report. If it changed a count, total the approved counts
  against the band first. DndPlaybook only ever changes the count of a Compendium creature fielded as a
  group, and only when the approved total is outside the band: keep that change, make the prose match
  it, and spread the extra enemies into a wave when more would act at once than **Encounters for a
  party** allows. Any other change (the DM's own creature's count, or any count when the approved total
  was inside the band) is the draft's mistake: set the approved counts back with `edit_page`. Note
  either for the report.
- **The difficulty is the page's** (combat only). The Combatants block rates the fight. Report the rating it gives,
  and never write an XP total or a difficulty into the page yourself.
For every type:

- **The prose agrees with the Combatants block or the Cast**, and with the plan: the reskin's description, the
  objective, the ending.
- **Secrets stay DM-only.** Read what players could see (read-aloud text, descriptions) for anything the
  plan keeps secret, and move it into a DM-only box or reword it.

<!-- shared:drafting-off -->
Drafting is the default: it writes each page in the context of the records around it. Turn it off
for one record (`draft` false, with the page as Markdown in `content`) when the DM has already written
that page, when a page must say exactly what the plan says (a puzzle's solution, a prophecy's words),
or when a redraft has drifted from the plan twice.
<!-- /shared:drafting-off -->

<!-- shared:links -->
**Links.** Text you write is linked for you: each record named in full becomes a mention, once per
page, and the tool's answer lists them under "Linked as mentions". So name records in full at their
first mention ("Orla Deepdelve", not "Orla"), and read that list after every write: a generic phrase
can link to a record that shares its name ("a cave mouth" to a site called Cave Mouth), so reword it.
Documents link the same way, by their full title.
<!-- /shared:links -->

Done when the encounter exists at its place, the creatures are the approved ones, every Combatants
row (if the page has a Combatants block) is linked, a combat's is rated, and no secret sits outside a
DM-only box.

## 4. Offer the reskins as monsters

When the fight used a reskin, offer once to make it the DM's own monster, so it can be reused, given
artwork and edited: "Make the Ash Hound a monster in your library, with the Wolf's stat block?" On a
yes, for each one:

1. `create_monster` with its name, creature type, `notes` on how it looks, `sections` `["Description"]`,
   and `stat_block_from` set to the Compendium creature's UUID from `search_compendium`. It gets an exact
   copy of that stat block, which the DM can edit.
2. `place_in_location` at the encounter's place, then `add_to_campaign` with its UUID if the encounter
   is in a campaign: placing it does not add it to the campaign.
3. If the encounter has a Combatants block, `edit_page` it: change the row from the Compendium
   creature to the new monster by `entityType` `"monster"` and its UUID, with the same count.
4. Text already on the page is not linked when a record is made later, so `edit_page` each place that
   names it (a social encounter's Cast, the prose) with a `find` target and the record's full name `as`
   text: the rewrite links it.

On a no, leave the fight as it is: the Combatants block keeps the Compendium creature, and the prose
describes the reskin.

## 5. Report

Give the DM the encounter's link, and say:

- The creatures, how many of each, and where each came from; for a combat, the difficulty the
  Combatants block gives.
- Any stat block drafted, with its CR; any reskin made a monster.
- That the encounter is hidden from players, and players see it only if the DM publishes it.
- That artwork and tokens for the DM's own creatures are made in the DndPlaybook app.
- The problems met while building, each with its cause: above all, a draft that swapped a creature the
  plan named.

<!-- shared:feedback -->
**Feedback.** When a tool, a draft or a name pool did not do what you or the DM expected, offer to
pass it to the DndPlaybook team with `submit_feedback`: show the DM the text (what was tried, what
happened, what was expected), and send it once they agree. Do the same at any point in the build when
the DM says something is not working as they expected.
<!-- /shared:feedback -->

## Reference

### Encounters for a party

<!-- shared:encounter-design -->
- Steering: `party_size` is the number of player characters (up to 8); `party_level` is their level.
  Prefer `low` or `moderate` difficulty; a `high` fight is a boss.
- The threat comes from how many actions each side gets in a round, more than from the XP. Say in
  `notes` how many enemies may act at once:
  - two or three player characters: two or three enemies, or one tough one;
  - four or five: no more enemies than player characters;
  - six to eight: more enemies, in roles (a brute, archers, a caster), or a boss with lieutenants.
  Write **waves** into larger fights: the enemies arrive in two or three groups, the next when the
  previous one breaks.
- Mix melee with ranged, and give each fight something for more than one kind of character to do:
  a lock to open, a person to protect, a ritual to break.
- A boss fights in stages: the ground changes, or it retreats to its lair and fights again weakened.
- Give each fight an objective beyond killing (stop the ritual, reach the prisoner, hold the door) and
  a way to end it other than death: surrender, escape, bargain.
- Use `social` and `exploration` encounters as well as `combat`; an adventure that turns on one player
  character often turns on a conversation.
<!-- /shared:encounter-design -->

### XP budget

XP per player character, by level, from the 2024 Dungeon Master's Guide. Multiply by the party size.
A fight is Low from the Low figure up to one short of Moderate, Moderate from the Moderate figure up to
one short of High, and High from the High figure up to one and a half times it.

| Level | Low | Moderate | High |
|---|---|---|---|
| 1 | 50 | 75 | 100 |
| 2 | 100 | 150 | 200 |
| 3 | 150 | 225 | 400 |
| 4 | 250 | 375 | 500 |
| 5 | 500 | 750 | 1,100 |
| 6 | 600 | 1,000 | 1,400 |
| 7 | 750 | 1,300 | 1,700 |
| 8 | 1,000 | 1,700 | 2,100 |
| 9 | 1,300 | 2,000 | 2,600 |
| 10 | 1,600 | 2,300 | 3,100 |
| 11 | 1,900 | 2,900 | 4,100 |
| 12 | 2,200 | 3,700 | 4,700 |
| 13 | 2,600 | 4,200 | 5,400 |
| 14 | 2,900 | 4,900 | 6,200 |
| 15 | 3,300 | 5,400 | 7,800 |
| 16 | 3,800 | 6,100 | 9,800 |
| 17 | 4,500 | 7,200 | 11,700 |
| 18 | 5,000 | 8,700 | 14,200 |
| 19 | 5,500 | 10,700 | 17,200 |
| 20 | 6,400 | 13,200 | 22,000 |
