---
name: one-player-campaign
description: Plan and build a short D&D campaign for one player and one DM in the DM's DndPlaybook library through its MCP tools. Use when the DM asks for a one-player, two-person, one-on-one, solo-player or "just the two of us" campaign, adventure or session.
---

# One-player campaign

A one-player campaign is D&D with one player and one DM. Everything in it is built around one player character, the
**hero**: the world exists to answer what the hero wants, fears and values. A party game spreads the
spotlight across four or five people; a one-player game keeps it on the hero all the time, and that is what makes
the prep different.

The output is a campaign in DndPlaybook: a region and its places, a companion, a villain, a small cast,
a signature item, and three short adventures with their encounters, all linked to the campaign and
filed in its Binder, and a run sheet for the first session. Work through the steps in order; each
ends on its criterion.

## 1. Learn the hero

The campaign is for the player as much as the DM, and the **tone** shapes every answer after it, so
settle it first. Ask the DM what the player wants the game to feel like, and three or four touchstones
(a film, a book, a game) the player would name. When the DM has not asked the player yet, say that
the answers below should come from that conversation.

Then find the hero: the player's own character in the DM's library (`list_characters`,
`get_character`), or the DM's description of one the player is still making. Ask the DM, in one
message, for whatever the character page does not already answer:

- What does the hero want most, and what would they never do to get it? (their **value**)
- What do they fear or regret?
- Two people or places from their past that could come back.
- Their level, and what they are bad at (a skill, a damage type, healing, range).
- How many sessions they have in mind.

When you offer options for these, fit every one to the tone. Done when you can state, in one line
each: the tone and its touchstones, the hero's goal, value, fear, two backstory threads, level, gap and
session count. Ask again for any line you cannot write.

## 2. Plan the arc with the DM

Plan in chat before creating anything. Go from large to small:

1. **Region**: one region, small enough to cross in a few days. Its existing tension, and what it lacks.
2. **Peoples**: the two or three groups in it and how they stand with each other. One of them is a faction.
3. **Inciting incident**: an outside event that breaks the region's balance and touches a backstory
   thread, so the hero has a personal reason to act.
4. **Villain**: the hero's **mirror** (see Reference). Name what they want and why it opposes the hero,
   and what the final fight against them looks like: a villain who never fights leaves the finale to
   furniture. Pick their **minions** too, from creatures whose SRD stat block matches what they are
   and who suit the villain (kobolds for a dragon), not a stat block renamed to fit.
   Minions stay Compendium creatures (`search_compendium`), named in the encounters' steering: only a
   foe with a name and a story of their own gets a record.
5. **Companion**: built to cover the hero's gap (see Reference).
6. **Three adventures**, each one to three sessions: a hook drawn from a backstory thread, an objective,
   a place, and a boss or turning point. The third ends the arc against the villain. List each
   adventure's scenes with minutes per scene: a session is two and a half to three hours of scenes
   with a new player, so an adventure planned at two sessions needs five or six hours. The first
   adventure opens where the hero is when the game starts (home, usually), with the reason they leave
   today.
7. **Signature item**: one item for the hero that gains a property at the end of each adventure.

Plan with roles, not names ("the Collector", "the foster mother"). Then draw the names: see
**Names** in the Reference.

**Room.** Call `get_user_credits` before showing the plan. On a free account its answer says how many
more records and campaigns the account can hold; an answer with no such figure means no limit. Count
what the plan creates: every place, NPC, monster, item, faction and document is one record, and the
campaign is counted apart. If it does not fit, say so when you show the plan: offer a smaller one that
fits, and say that Guild members have no limit. Never start a build the account has no room to finish.

Show the plan as a short outline with the drawn names, and ask the DM to approve or change it. Done when
the DM has approved the plan and its names. Nothing is created before this.

## 3. Build it in DndPlaybook

Find the campaign the DM named with `list_campaigns`, or make it with `create_campaign` and set its
setting to the region once that exists. Its own page is the campaign's hub: once the arc overview
exists, write a short summary of the arc on it with `edit_page`, naming the overview in full. Make the hero with `create_character` when the player has not
made them in the app; it takes no subclass (and the app keeps no level), so put both in the arc overview.

**Keep the plot from the player.** Every record created here starts hidden from players on the DM's
Codex, so the build can write the plot where it belongs. A record the DM made earlier keeps its own
setting: before writing anything that gives the plot away onto one of those pages, check its get
tool says it is not public on the Codex, or ask the DM. Put the plot (who the villain is, twists, how it
ends) in DM-only boxes on pages that will be published, so it stays hidden once they are. Through
`edit_page` a DM-only box goes in as blocks: Markdown cannot carry one.

When the build is done, ask the DM what the player should see before session one, and publish only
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
| 1 | Cast: companion, villain, supporting NPCs, and every named member of a faction | `create_npc`, `create_monster` | Drafted from `notes`: the plan's role, wants, voice, ties and secret for each, naming the hero and keeping to what the hero would see. The Secret is drafted only from `notes`. A monster's draft has no stat block: `generate_stat_block` makes it. `create_npc` takes no occupation: set it with `update_npc`. Make them all here, and let their drafts land, before the faction that lists them: `create_faction` takes four, `update_faction` adds more. |
| 2 | Region | `create_location` | Tension, peoples, inciting incident, and every named person in it with race and role. |
| 3 | Settlements and sites | `create_location` | `parent` = region. In `notes`, each named person who appears there with race, role and motive, and what the region already settled (who runs the ferry). |
| 4 | Faction, signature item | `create_faction`, `create_item` | Faction `seat` = its place, `members` = its NPCs. A member the plan keeps secret (the mayor who is secretly in the cult) stays out of `members`, since a faction's roster is shown to players: keep the membership in DM-only text, and tell the DM they can add it as a private membership in the app. Item `notes` lists the property it gains after each adventure. |
| 5 | Arc overview, then per adventure an overview note and two or three encounters | `create_document` | Overview `home` = campaign. Encounters: see Reference; `home` = the adventure's site. |

A draft has landed when `get_document`, `get_location`, `get_faction` or `get_item` returns written
sections, usually within one to two minutes. Read again until it has, rather than moving on.

Drafts invent plot in their open sections (a Secret, Hooks, Rumours, Who's Who), and that is where
they contradict the plan. When the create tools let you choose the sections or treat `notes` as fact,
use that: leave out the Secret and Hooks wherever the plan already settles the plot, and say in
`notes` what is true. Otherwise read every Secret against the plan.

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

Then place NPCs, monsters and items in their locations (`place_in_location`) and add the region, faction,
cast and item to the campaign (`add_to_campaign`). The Binder files itself by place: each location
lists who is placed there and the documents homed to it, so an adventure's note and encounters land
under its site. Read the Binder outline in `get_campaign` before arranging anything, and only arrange
what that leaves loose (`file_in_binder`): the arc overview first, then a **The hero** folder holding the hero, the companion and the signature item.

When the last draft has landed, read the campaign (`get_campaign`) and every drafted page against the
plan: names, facts that contradict it or each other, tone, and for each fight the creatures, their
count against the party, and whether they arrive in waves. Done when every record from the plan
exists, is in the campaign and the Binder, and every drafted page agrees with the plan and with its
neighbours. Fix a page that drifted with `edit_page`, after showing the DM the list.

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
hero does not know yet, and list for the DM any record still public.

## 4. Write the first session's run sheet

The pages say what each place and encounter is; the DM also needs to know how the evening runs. Write
a `note` homed to the campaign, filed under the arc overview, holding:

- **Before you play**: pages to hide, the hero's sheet (made outside DndPlaybook, which keeps no
  stats), the Compendium stat blocks the session uses, and anything a stat block contradicts in the
  story. Check the companion's stat block: the SRD octopus has 3 Hit Points and breathes only water.
- **Scenes in order**, each with minutes, a read-aloud where it starts, who is there and how they
  talk (two or three lines to borrow), and the checks with DCs. Every way forward works; the check
  decides how, not whether.
- **How any unusual rule of the setting works at the table**: an odd currency gets a table of what
  each price means in play, a price list of wares with prices, and a d6 of favours that can be called
  in later. Fill every gap a page leaves with "what is it, exactly?".
- **For a new player**, one rule taught per scene (checks, then bargains, then combat).
- **Where to stop**, with a read-aloud that ends on a question, and the next session's steps in short.
- **Handouts**: anything the hero is given in writing.

Done when the DM could run the first session from the run sheet and the pages it names, without
inventing a price, a line or a reason.

## 5. Report

Give the DM the campaign link, the three adventures in one line each, what the drafts changed from the
plan, names the DM may want to change, the pages to hide, and the problems met while building, each
with its cause. Say that artwork, tokens and printable cards for each record are made in the
DndPlaybook app.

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

### The mirror villain

Take the hero's value and give the villain its opposite, held just as sincerely: a hero who would never
sacrifice others faces a villain who sacrifices anyone for the greater good. The villain wants
something the hero also wants, by the method the hero refuses. They meet early, provoke the hero, and
stay out of reach until the last adventure. Smaller villains in the first two adventures each serve or
echo the mirror.

### The companion

- Their class or skills cover the hero's gap: a front-liner for a fragile caster, a healer for a
  fighter, a scout for a heavy armour wearer.
- One motive that bears on the hero, such as a debt to them or an oath to protect them. The DM uses it
  to voice doubt before a risky choice, so the player still chooses.
- A personality that differs from the hero's, so the two have something to argue about at camp.
- A small story of their own, resolved inside the arc, that never takes the spotlight from the hero.
- Describe who plays them in a fight in their description: the DM in conversation, the player in
  combat is the usual split.

### Encounters for one hero

The threat in a one-player game comes from how many actions each side gets in a round, more than from challenge
rating. One hero against five goblins takes five attacks a round with one turn to answer.

- Steering: `party_size` counts the hero plus a companion who fights (usually 2; 1 while the companion
  is not yet fighting); `party_level` is the hero's. Prefer `low` or `moderate` difficulty; a `high`
  fight is the boss. The XP budget alone lets the draft put four attackers on one hero, so say in
  `notes` how many enemies may act at once (two for a lone hero, three for hero and companion).
- Write **waves** into the steering `notes`: the enemies arrive in two or three groups, the next when
  the previous one breaks, so the hero never faces every action at once.
- Prefer one or two tough enemies to many weak ones, and mix melee with ranged so the hero has to move.
- A boss fights in stages: the ground changes, or it retreats to its lair and fights again weakened.
- The final boss is the one fight a hero and companion cannot carry alone, so give it **allies the
  DM runs**, earned earlier in the arc: an enemy talked round, a person from a backstory thread made
  peace with, someone the hero helped. Write in the adventure where each is earned how to earn them,
  and in the finale what each one does. Each ally acts straight after the boss and has one simple job
  (hold the boss in place, open the way, heal once), never the killing blow. Give the finale a way to
  win besides damage that the allies help with, such as freeing what the boss guards, and a fallback
  for an ally the hero did not earn.
- Give each fight an objective beyond killing (stop the ritual, reach the prisoner, hold the door) and
  a way to end it other than death: surrender, escape, bargain.
- Use `social` and `exploration` encounters as often as `combat`; with one player these carry more of the
  play.

### Rewards

Reward through the signature item and the story, not piles of loot: the item gains a property, an NPC
from a backstory thread returns changed, the region shows the hero's mark.
