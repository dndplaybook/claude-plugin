---
name: party-campaign
description: Plan and build a short D&D campaign for a group of two to eight players in the DM's DndPlaybook library through its MCP tools. Use when the DM asks for a campaign, adventure or arc for their group, party, table or a number of players, or a homebrew campaign with no player count. For one player and one DM, use one-player-campaign instead.
---

# Party campaign

A party campaign is D&D with one DM and a group of players, each with their own character. The prep
has to give every player character a reason to be there and a turn in the spotlight, and give the
DM a campaign they can run next week without inventing a name, a price or a reason at the table.

The output is a campaign in DndPlaybook: a region and its places, a villain and their minions, one or
two factions and a cast, one hook per player character, and three short adventures with their
encounters, all linked to the campaign and filed in its Binder, and a run sheet for the first session.
Work through the steps in order; each ends on its criterion.

## 1. Learn the table

Ask the DM three things in one message, and nothing else yet:

- How many players, and at what level they start.
- The **tone**: what the game should feel like, with a touchstone or two (a film, a book, a game).
- Roughly how many sessions they have in mind.

Then read the library for what already exists: the campaign the DM named (`list_campaigns`,
`get_campaign`), and the player characters (`list_characters`, `get_character`). A player character
in the library gives its goal and backstory to the plan. A player who has not made a character yet
gets an **open slot**: a hook written so any character can take it ("someone who owes the ferry
guild money"), which the player fills when they make their character.

Say that a deeper interview is available (each character's goal, fear and two people or places
from their past), and run it only if the DM wants it. A campaign the DM named that is already full
of records and pages is beyond this skill: say so, and offer to build a new arc beside it.

Done when you can state, in one line each: the party size and level, the tone and its touchstones,
the session count, and each player character by name or as an open slot with what is known of them.

## 2. Propose the plan

Plan in chat before creating anything, and propose a whole plan rather than asking the DM to fill
one in. Go from large to small:

1. **Region**: one region, small enough to cross in a few days. Its existing tension, and what it lacks.
2. **Peoples**: the two or three groups in it and how they stand with each other. One or two of them
   are factions.
3. **Inciting incident**: an outside event that breaks the region's balance and gives the party
   a shared reason to act together.
4. **Hooks**: one per player character (or open slot), tying them to the incident, a faction or the
   villain through their backstory. Spread the hooks across the three adventures so each character
   has an adventure that turns on them.
5. **Villain**: what they want, why it opposes the party, and what the final fight against them looks
   like: a villain who never fights leaves the finale to furniture. Pick their **minions** too, from
   creatures whose SRD stat block matches what they are and who suit the villain (kobolds for a
   dragon), not a stat block renamed to fit.
   Minions stay Compendium creatures (`search_compendium`), named in the encounters' steering: only a
   foe with a name and a story of their own gets a record.
6. **Three adventures**, each one to three sessions: a hook, an objective, a place, and a boss or
   turning point. The third ends the arc against the villain. List each adventure's scenes with
   minutes per scene: a session is three to four hours of scenes, and a larger party takes longer
   over each one. The first adventure opens with the party already together, or with the scene that
   brings them together, and the reason they set out today.
7. **Rewards**: one item or favour per player character, earned in the adventure that turns on them.

Plan with roles, not names ("the ferry warden", "the Collector"). Then draw the names: see
**Names** in the Reference.

**Room.** Call `get_user_credits` before showing the plan. On a free account its answer says how many
more records and campaigns the account can hold; an answer with no such figure means no limit. Count
what the plan creates: every place, NPC, monster, item, faction and document is one record, and the
campaign is counted apart. If it does not fit, say so when you show the plan: offer a smaller one that
fits, and say that Guild members have no limit. Never start a build the account has no room to finish.

Show the plan as a short outline with the drawn names and the hook for each player character, and
ask the DM to approve or change it. Done when the DM has approved the plan and its names. Nothing is
created before this.

## 3. Build it in DndPlaybook

Find the campaign the DM named with `list_campaigns`, or make it with `create_campaign` and set its
setting to the region once that exists. Its own page is the campaign's hub: once the arc overview
exists, write a short summary of the arc on it with `edit_page`, naming the overview in full. Make no player characters: each player makes their own. Only
when the DM asks for one, make it with `create_character`.

**Keep the plot from the players.** Every record created here starts hidden from players on the DM's
Codex, so the build can write the plot where it belongs. A record the DM made earlier keeps its own
setting: before writing anything that gives the plot away onto one of those pages, check its get
tool says it is not public on the Codex, or ask the DM. Put the plot (who the villain is, twists, how it
ends) in DM-only boxes on pages that will be published, so it stays hidden once they are. Through
`edit_page` a DM-only box goes in as blocks: Markdown cannot carry one.

When the build is done, ask the DM what the players should see before session one, and publish only
that with `set_visibility`. A page published under a hidden place stays unreadable (the tool's
answer says so), so publish the place first, and publishing the campaign's setting opens its wiki to
players.

A draft reads its home or parent, and the records its steering picks (a faction's members and seat,
an encounter's place, monsters and NPCs), as they stand when the draft starts; every other record it
knows only by name. Two drafts started together each invent the same thing their own
way: two ferries on one lake, two motives for one villain. So build in **layers**, and wait for each
layer's drafts to land before starting the next:

| Layer | Record | Tool | Notes |
|---|---|---|---|
| 1 | Cast: villain, lieutenants, supporting NPCs, and every named member of a faction | `create_npc`, `create_monster` | Drafted from `notes`: the plan's role, wants, voice, ties and secret for each. The Secret is drafted only from `notes`. A monster's draft has no stat block: `generate_stat_block` makes it. `create_npc` takes no occupation: set it with `update_npc`. Make them all here, and let their drafts land, before the faction that lists them: `create_faction` takes four, `update_faction` adds more. |
| 2 | Region | `create_location` | Tension, peoples, inciting incident, and every named person in it with race and role. |
| 3 | Settlements and sites | `create_location` | `parent` = region. In `notes`, each named person who appears there with race, role and motive, and what the region already settled (who runs the ferry). |
| 4 | Factions, rewards | `create_faction`, `create_item` | Faction `seat` = its place, `members` = its NPCs. A member the plan keeps secret (the mayor who is secretly in the cult) stays out of `members`, since a faction's roster is shown to players: keep the membership in DM-only text, and tell the DM they can add it as a private membership in the app. |
| 5 | Arc overview with each player character's hook, then per adventure an overview note and two or three encounters | `create_document` | Overview `home` = campaign. Encounters: see Reference; `home` = the adventure's site. |

A draft has landed when `get_document`, `get_location`, `get_faction` or `get_item` returns written
sections, usually within one to two minutes. Read again until it has, rather than moving on.

Drafts invent plot in their open sections (a Secret, Hooks, Rumours, Who's Who), and that is where
they contradict the plan. When the create tools let you choose the sections or treat `notes` as fact,
use that: leave out the Secret and Hooks wherever the plan already settles the plot, and say in
`notes` what is true. Otherwise read every Secret against the plan and its tone.

<!-- shared:drafting-off -->
Drafting is the default: it writes each page in the context of the records around it. Turn it off
for one record (`draft` false, with the page as Markdown in `content`) when the DM has already written
that page, when a page must say exactly what the plan says (a puzzle's solution, a prophecy's words),
or when a redraft has drifted from the plan twice.
<!-- /shared:drafting-off -->

Drafts also name people and places they invent (a watch captain, an inn) as plain text, with no
record. After each layer lands, create a record for every invented person or place the plan or the
run sheet will use: `create_npc` or `create_monster` for people, `create_location` for places, with
`parent` the location they sit in. Then place them and add them to the campaign with the rest, so the
Binder lists them and pages can link to them.

**Stat blocks.** Every NPC or monster record that fights needs a stat block, or its encounter rates it
as 0 XP and pads the fight (Compendium creatures have theirs). Draft one with `generate_stat_block` once its record exists, with the
`challenge_rating` the plan gives it and its `role` in a few words, under 50 characters ("brute",
"ambusher"), before the encounters that use it are drafted.

Then place NPCs, monsters and items in their locations (`place_in_location`) and add the region, factions,
cast and items to the campaign (`add_to_campaign`). The Binder files itself by place: each location
lists who is placed there and the documents homed to it, so an adventure's note and encounters land
under its site. Read the Binder outline in `get_campaign` before arranging anything, and only arrange
what that leaves loose (`file_in_binder`): the arc overview first, then a **The party** folder holding
any player characters in the library and the rewards.

When the last draft has landed, read the campaign (`get_campaign`) and every drafted page against the
plan: names, facts that contradict it or each other, tone, each player character's hook, and for each
fight the creatures, their count against the party, and whether they arrive in waves. Done when every
record from the plan exists, is in the campaign and the Binder, and every drafted page agrees with
the plan and with its neighbours. Fix a page that drifted with `edit_page`, after showing the DM the
list.

<!-- shared:links -->
**Links.** Text you write is linked for you: each record named in full becomes a mention, once per
page, and the tool's answer lists them under "Linked as mentions". So name records in full at their
first mention ("Orla Deepdelve", not "Orla"), and read that list after every write: a generic phrase
can link to a record that shares its name ("a cave mouth" to a site called Cave Mouth), so reword it.
Documents link the same way, by their full title.
<!-- /shared:links -->

Note every problem met while building (a tool that refused, a missing option, a draft that ignored
its steering, a name pool that could not cover a role) with its cause, for the report.

Before the report, read the pages a player could see (every record but the notes) for anything the
party does not know yet, and list for the DM any record still public.

## 4. Write the first session's run sheet

The pages say what each place and encounter is; the DM also needs to know how the evening runs. Write
a `note` homed to the campaign, filed under the arc overview, holding:

- **Before you play**: pages to hide, the players' character sheets (made outside DndPlaybook, which
  keeps no stats), the stat blocks the session uses, and anything a stat block contradicts in the story.
- **Scenes in order**, each with minutes, a read-aloud where it starts, who is there and how they
  talk (two or three lines to borrow), and the checks with DCs. Every way forward works; the check
  decides how, not whether.
- **Spotlight**: which player character each scene turns on, so no one waits a whole evening.
- **How any unusual rule of the setting works at the table**: an odd currency gets a table of what
  each price means in play, a shop gets a price list of wares with prices. Fill every gap a page
  leaves with "what is it, exactly?".
- **Where to stop**, with a read-aloud that ends on a question, and the next session's steps in short.
- **Handouts**: anything the party is given in writing.

Done when the DM could run the first session from the run sheet and the pages it names, without
inventing a price, a line or a reason.

## 5. Report

Give the DM the campaign link, the three adventures in one line each, each player character's hook
(and the open slots for players still to make a character in DndPlaybook), what the drafts changed
from the plan, names the DM may want to change, the pages to hide, and the problems met while
building, each with its cause. Say that artwork, tokens and printable cards for each record are
made in the DndPlaybook app. List any dark content the campaign holds (a death, cruelty, a missing child),
so the DM can check it with their table before session one.

<!-- shared:feedback -->
**Feedback.** When a tool, a draft or a name pool did not do what you or the DM expected, offer to
pass it to the DndPlaybook team with `submit_feedback`: show the DM the text (what was tried, what
happened, what was expected), and send it once they agree. Do the same at any point in the build when
the DM says something is not working as they expected.
<!-- /shared:feedback -->

## Reference

<!-- shared:names -->
### Names

- **Draw** every named role with `suggest_names`, one call per role with that kind's options. Read the
  whole list, not the first name. Reject a name that spells out a motif (ash, ember, shadow), reads as
  generic, or sounds like another name nearby (the same first letter and sound, the same ending), and
  draw again with `exclude`.
- **When a pool cannot narrow** to what the role needs, say so and hand-pick the option that reads
  right. A companion or character a player will play is theirs to name.
- **Places** have a pool: `suggest_names` with `kind` place and a `place_type` (region, village,
  tavern). **Factions** have none: give them a plain description or a name built from a pool word.
  Check either against the region's other names.
- **After each layer lands**, list every proper name the drafts used, invented ones included, and fix
  echoes and near-twins across pages. A person you create for something a draft invented gets a name
  from `suggest_names`, and the page that named them is reworded to match.
- Report names the DM may want to change, and any pool that could not cover a role.
<!-- /shared:names -->

### The villain

The villain wants something the party also needs (the region, a person, a secret), by a method the
party will not accept. They meet the party early, provoke them, and stay out of reach until the last
adventure. Smaller villains in the first two adventures each serve or echo them. Give the villain a
tie to at least one player character's hook, so the final fight is personal for someone at the table.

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

### Rewards

Reward through the story and the hooks, not piles of loot: an item that answers a player character's
backstory, an NPC from a hook who returns changed, the region showing the party's mark.
