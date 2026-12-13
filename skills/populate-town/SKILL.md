---
name: populate-town
description: Fill a town, village, hamlet or city district in the DM's DndPlaybook library with its places, people and shops, as linked records, through its MCP tools. Use when the DM asks to populate, flesh out, fill in or stock a settlement, or to make the people and places of a town, whether the town is already in their library or new. Builds no encounters and no campaign.
---

# Populate a town

A town on a page is a list of names: a Notable Places table, a Who's Who, a few rumours. A populated
town is one the DM can run cold when the party walks in. Every place the party will visit is a site
inside the town. Every person they will deal with is an NPC who wants something, placed where they are
found. Every shop is a priced shop page with its keeper. And the pages link to each other.

The output is records in DndPlaybook: sites inside the settlement, NPCs placed in them, shop documents,
and at most one faction, added to the town's campaign if it has one. Work through the steps in order;
each ends on its criterion.

## 1. Find the town

**A town in the library.** Find it with `search_library` or `list_locations`, then read it with
`get_location` and `read_page`: its At a Glance, Notable Places, Who's Who, Rumours and Secret, the
places already inside it (read each with `get_location`), and the people and items placed there. Those
records already exist: plan around them and never make a second one. If the page was written by the DM
rather than drafted, never reword it; you may only turn names on it into links (see **Links**).

**A new town.** Ask which region of theirs it sits in, or none. It is created in step 3, after the plan.

**Its campaign.** Read `list_campaigns`. The town is in a campaign when that campaign's setting is the
town or any place above it (its parent, and the parent's parent), or when `get_location` lists it.
If the DM has campaigns and the town is in none, ask once whether to add it to one.

**What players can see.** A town the DM made earlier keeps its own visibility. If `get_location` gives
a Codex link and does not say it is hidden, its page is public: say so before writing anything on it.

Then ask the DM, in one message, only what the library did not answer:

- The size: hamlet, village, town, or one district of a city (a whole city is one district per run).
- What the town is known for and the tone: a trading post, a pilgrim stop, a smugglers' harbour; grim,
  cosy, eerie.
- Anything they want in it: a person, a shop, a problem.

Done when you can state, in one line each: the town and its region, its size, its campaign or none,
what it is known for and its tone, and the places and people that already exist in it.

## 2. Propose the plan

Scale the town to its size:

| Size | Places | People | Shops |
|---|---|---|---|
| Hamlet | 2–3 | 4–5 | 1 |
| Village | 3–5 | 5–7 | 1–2 |
| Town | 5–7 | 7–10 | 2–3 |
| City district | 6–8 | 8–12 | 3 |

Plan in chat before creating anything, and propose a whole plan rather than asking the DM to fill one
in. Start from what the town page already says: its Notable Places and Who's Who become the plan's
places and people under the names the page gives them, so the page's text links to the new records.
Add what the size still needs.

- **Places**: each with why a party goes there (a bed, a sale, a job, a person, a secret), who is found
  there, and one detail that tells it apart from every other inn or temple.
- **People**: each with a role, what they want, how they talk (a phrase or habit to borrow), where they
  are found, and their leverage or secret. Connect them: a debt, a rivalry, kin, a favour owed, so that
  helping one moves another. Give each a rumour they can tell, taken from the town's Rumours where it
  has them.
- **Shops**: which places sell, who keeps each, what it sells and how dear (`price_range`), and what
  the keeper takes besides coin: a favour, a trade, a debt.
- **A faction**, only when the town has a ruling council, a guild or a criminal crew that matters to a
  party: its agenda and up to four members from the plan's people.

Plan with roles, not names ("the ferry warden", "the fence"). Then draw the names the page does not
already give: see **Names** in the Reference. Ordinary townsfolk get ordinary names.

**Room.** Call `get_user_credits` before showing the plan. On a free account its answer says how many
more records the account can hold; an answer with no such figure means no limit. Count what the plan
creates: every place, NPC, monster, item, faction and document is one record. If it does not fit, say
so when you show the plan: offer a smaller one that fits, and say that Guild members have no limit.
Never start a build the account has no room to finish.

Show the plan as a short outline with the names, and ask the DM to approve or change it. Done when the
DM has approved the plan and its names. Nothing is created before this.

## 3. Build it in DndPlaybook

**Keep secrets from the players.** Every record created here starts hidden from players on the DM's
Codex. Put each secret in a DM-only box all the same, so it stays hidden once a page is published.
Through `edit_page` a DM-only box goes in as blocks: Markdown cannot carry one.

A draft reads its home or parent, and the records its steering picks (a shop's keeper and place, a
faction's members and seat), as they stand when the draft starts; every other record it knows only by
name. So build in **layers**, and wait for each layer's drafts to land before starting the next:

| Layer | Record | Tool | Notes |
|---|---|---|---|
| 1 | A new town only: the settlement | `create_location` | `scale` settlement, `parent` = its region. In `notes`, the plan's places and people by name as fact, so its Notable Places and Who's Who use them. |
| 2 | People | `create_npc`, `update_npc` | See **People's pages** below. Make every faction member here, and let their drafts land, before the faction that lists them. |
| 3 | Places | `create_location` | `scale` site, `parent` = the town. In `notes`: who is found there by full name and role, what the plan says is there, and its secret if it has one, labelled DM only. A site's Secret is drafted only from what `notes` says. |
| 4 | Placement and campaign | `place_in_location`, `add_to_campaign` | Each person in their place, people found all over town in the town itself. A person whose whereabouts are a secret (in hiding, held captive) goes in the town: a place lists who is there for players to read, so their hiding place goes in their DM-only box. Then add the new places and people to its campaign by their UUIDs, with the town if it is not in the campaign yet: adding a town that is already in it brings nothing new along. |
| 5 | Shops | `create_document` | `kind` shop, `home` = its place. In `steering`: `proprietor` and `location` as the keeper's and the place's UUIDs, `shop_type`, `price_range`, `stock_size`. In `notes`: what the keeper takes besides coin, and anything the plan settles. |
| 6 | Faction | `create_faction` | `members` = its people (four at most), `seat` = its place. Add it to the campaign. A member the plan keeps secret (the mayor who is secretly in the cult) stays out of `members`, since a faction's roster is shown to players: keep the membership in DM-only text, and tell the DM they can add it as a private membership in the app. |

A draft has landed when `get_location`, `get_document` or `get_faction` returns written sections,
usually within one to two minutes. Read again until it has, rather than moving on.

**People's pages.** `create_npc` drafts the page (Description, Backstory, Personality and a Secret)
from `notes`, so put in them what the plan says of the person: role, what they want, how they talk,
ties to the others, and their secret or leverage, which is the only source of the Secret. A person who is
only a face in a crowd gets `sections` `["Description"]`. Set each one's occupation with `update_npc`
(100 characters at most).

Drafts invent plot in their open sections (a Secret, Rumours, Who's Who). When the create tools let
you choose the sections or treat `notes` as fact, use that: leave out what the plan already settles,
and say in `notes` what is true. Otherwise read every Secret and Rumours table against the plan.

<!-- shared:drafting-off -->
Drafting is the default: it writes each page in the context of the records around it. Turn it off
for one record (`draft` false, with the page as Markdown in `content`) when the DM has already written
that page, when a page must say exactly what the plan says (a puzzle's solution, a prophecy's words),
or when a redraft has drifted from the plan twice.
<!-- /shared:drafting-off -->

Drafts also name people and places they invent (a stable hand, a shrine) as plain text, with no
record. After each layer lands, create a record for every invented person or place the DM will need at
the table, place it, and give it the same care as the plan's own; reword the rest out.

When the last draft has landed, read the town and every page made against the plan: names, facts that
contradict the plan or each other, a shop's prices against its `price_range`, and whether each person
is where the plan put them. Fix a page that drifted with `edit_page`, after showing the DM the list.

<!-- shared:links -->
**Links.** Text you write is linked for you: each record named in full becomes a mention, once per
page, and the tool's answer lists them under "Linked as mentions". So name records in full at their
first mention ("Orla Deepdelve", not "Orla"), and read that list after every write: a generic phrase
can link to a record that shares its name ("a cave mouth" to a site called Cave Mouth), so reword it.
Documents link the same way, by their full title.
<!-- /shared:links -->

Text already on a page is not linked when a record with its name is made later. To link the town
page's Notable Places and Who's Who to the new records, `edit_page` each name with a `find` target and
the same words `as` text: the rewrite links it, and changes nothing else. A name already linked
elsewhere on the page, such as in a rumour, stays plain: a page links each record once.

Note every problem met while building (a tool that refused, a missing option, a draft that ignored
its notes, a name pool that could not cover a role) with its cause, for the report.

Then read what players could see on every page made or changed (Descriptions, read-alouds,
Notable Places, Who's Here, rumour tables, stock notes) for anything the plan keeps secret, and move
it into a DM-only box or reword it.

Done when every place, person and shop in the plan exists, sits in the town, is in its campaign if it
has one, links to the others it names, every page agrees with the plan and its neighbours, and no
secret sits outside a DM-only box.

## 4. Report

Give the DM the town's link and, in a short list, each place with who is found there and each shop
with its keeper. Then say:

- How the people connect: the debts, rivalries and kin a party can pull on.
- What stayed as text on the town page (its Rumours and Secret), and names the DM may want to change.
- Which pages are hidden from players. Ask what the players should see before they arrive, and publish
  only that with `set_visibility`: publish the town before anything in it, since a page under a hidden
  place stays unreadable.
- That artwork, tokens and printable cards for each person, place and shop are made in the DndPlaybook
  app.
- That an encounter in the town is a separate job, built from its places and people.
- The problems met while building, each with its cause.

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

### A town a DM can run cold

- Every place answers "why would we go in there?" with something only it has.
- Every person wants something the party can give, refuse or get in the way of, and has one line the
  DM can say in their voice.
- Every shop has prices in its stock, a service with a cost and a turnaround, and something the keeper
  will take instead of coin. Nothing at the counter makes the DM invent a number.
- At least two people pull against each other, so the party's choice of whom to help matters.
- Rumours point at places and people that exist as records, so following one leads somewhere.
