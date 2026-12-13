---
name: import-notes
description: Bring a DM's existing D&D prep into their DndPlaybook library through its MCP tools, in the DM's own words, as linked records and pages. Use when the DM asks to import, move, copy or bring over notes, a vault, a folder, documents, a PDF, an export from another tool, or pasted prep, or to carry on an import begun earlier.
---

# Import notes

A DM who already has prep wants it in DndPlaybook without retyping it and without anyone rewriting
it. An import is a **faithful copy**: the DM's words go in as they wrote them, split into the records
DndPlaybook keeps (characters, NPCs, monsters, items, places, factions, notes) and linked to each
other. Nothing is drafted, reworded or filled in; whatever is missing is reported, not invented.

Read the notes from wherever the AI app can: files and folders on disk, uploaded documents, PDFs,
exports from another tool, or text pasted into the chat. Work through the steps in order; each ends on
its criterion.

## 1. Survey

**An import begun earlier.** Look for a note titled "Import log" (`list_documents`). If there is one,
read it: it lists each source file as done or partly done, the records made from it, and for a file
partly done the records still to make. Finish the partly done files first, then carry on with the files
it does not list, and import nothing twice.

**The notes.** Survey before reading everything: the folder tree or the document's outline, each
file's headings and front matter, and which files hold people, places, items, monsters, factions,
sessions, lore and rules. Read a file in full when its batch comes.

**The library.** For each name the notes give a record to, look for one the library already has:
`search_npcs`, `search_monsters`, `search_items`, `search_characters`, `list_locations`,
`list_factions` (`search_library` alone reads only the newest records). A match is the same record
when the notes and the page agree on what it is. Read a match with its get tool; note whether it is
public on the Codex.

Done when you know the files, the names in them, which names the library already has, and where an
earlier import stopped.

## 2. Propose the inventory

Show the DM an inventory before creating anything:

- **Records**: each named person, place, item, monster or faction the notes give more than a passing
  mention, with its kind and the file it comes from. Player characters are listed apart, so the DM can
  leave any out. A creature the notes take unchanged from the SRD rules is a **Compendium reference**
  instead (`search_compendium`), not a record.
- **Notes**: session logs, plot outlines, quests, lore and house rules, one note each, homed to the
  campaign or to the record they are about. An encounter or a shop the notes write out in full can be
  that kind of document instead.
- **Text**: names that stay plain text because the notes only mention them in passing.
- **Matches**: each name the library already has, linked to the existing record. Offer to add the
  imported text to that page, under its own heading; it never replaces what is there.
- **Secrets**: the text the notes mark as secret (GM only, DM only, spoiler, a secret heading or
  callout) goes into DM-only boxes. List as well any text you would box because it plainly reveals a
  twist the notes do not mark, so the DM can say yes or no to each.
- **Campaign**: when the notes are one campaign's, offer to make a campaign for them, set in their main
  region, and to add the records to it. Offer the folders for its Binder: one per top-level folder of
  the notes that holds notes.
- **Batches**: about 20 records each, in the order of **Layers** below.

**Room.** Call `get_user_credits` before showing the inventory. On a free account its answer says how
many more records and campaigns the account can hold; an answer with no such figure means no limit.
Count what the inventory creates: every place, NPC, monster, item, faction and document is one record,
and the campaign is counted apart. If it does not fit, say so when you show the inventory: offer a
smaller one that fits, and say that Guild members have no limit. Never start a build the account has no
room to finish.

Done when the DM has approved the inventory. Nothing is created before this.

## 3. Import a batch

**Layers.** A record has to exist before another can point at it, so build each batch in this order:

| Layer | Records | Tool |
|---|---|---|
| 1 | Places, largest first: a world or region, then settlements, then sites, each with `parent` the place it sits in | `create_location` |
| 2 | The campaign, if the DM said yes, with `setting` = the notes' main region. A campaign with no setting is public, so when the region comes in a later batch, set it then with `update_campaign` | `create_campaign` |
| 3 | Player characters, NPCs, monsters | `create_character`, `create_npc`, `create_monster` |
| 4 | Items, then factions with their members (four at most per call; `update_faction` adds more). A member the notes keep secret (the mayor who is secretly in the cult) stays out of `members`, since a faction's roster is shown to players: keep the membership in DM-only text, and tell the DM they can add it as a private membership in the app | `create_item`, `create_faction` |
| 5 | Notes, encounters, shops | `create_document` |

**Pages, as written.** `create_location`, `create_faction`, `create_item`, `create_npc`,
`create_monster` and `create_document` take the DM's page as Markdown in `content` with `draft` false:
nothing is drafted. A quote opening `**DM only, not for players:**` or `**Read aloud:**` becomes that
box. Keep the DM's headings at `##` and `###`.

`create_character` takes only how the character looks, as plain text, in its description. Write the
rest of their notes onto the page with `edit_page`: the public parts as Markdown, which links the
names in it, and each secret as a `dmOnly` block. A block is not linked for you: put a mention node
in it for each record it names. Set an NPC's occupation with `update_npc` (100 characters at most).

**Formatting.** The tools take paragraphs, `##` and `###` headings, lists, tables, quotes, bold,
italic, strikethrough and links. Convert the rest:

- Front matter: drop it, keeping what it says about the record (its type, its place) for the tools'
  fields.
- `[[Target]]`: write the target's name, so it links once its record exists.
- `[[Target|shown words]]`: write the shown words, and note which record they point at. The linker
  cannot tell that "the captain" means Orla Deepdelve, so once the target's record exists, replace
  that paragraph with `edit_page` blocks holding a mention node: the record's UUID, with the shown
  words as its label.
- A callout: a quote, or a DM-only box when it is a secret.
- A task list: a plain list. A code block: a quote. A footnote: a sentence where it was marked.
- Images, embeds and HTML: leave them out, and list each one for the report.

**Long pages.** A page saves up to a limit of about 100 KB; the create tool refuses a page over it.
Split a page that long at a heading, and put the rest on a note of its own that the first page names.

**Placement and campaign.** When the notes say where someone lives or works, or where an item is
kept, place them there (`place_in_location`). A place lists who and what is in it for players to read,
so when the notes keep the whereabouts secret (in hiding, held captive, a hidden hoard), place them in
the wider place the notes do not hide, or nowhere, and keep where they really are in their DM-only box. Add the batch's records to the campaign
(`add_to_campaign`); a note goes in through its `home`. File each note homed to the campaign under
its folder (`file_in_binder`); the Binder files everything else by place.

**Stat blocks.** An NPC or monster with a stat block in the notes: write it with `edit_stat_block`,
every field and entry the notes give, in one call; a record with no stat block gets one made from
what is sent. Read the result against the notes, and report what the stat block cannot hold.

<!-- shared:drafting-off -->
Drafting is the default: it writes each page in the context of the records around it. Turn it off
for one record (`draft` false, with the page as Markdown in `content`) when the DM has already written
that page, when a page must say exactly what the plan says (a puzzle's solution, a prophecy's words),
or when a redraft has drifted from the plan twice.
<!-- /shared:drafting-off -->

An import is the first case, for every page: every create call here sends `draft` false.

<!-- shared:links -->
**Links.** Text you write is linked for you: each record named in full becomes a mention, once per
page, and the tool's answer lists them under "Linked as mentions". So name records in full at their
first mention ("Orla Deepdelve", not "Orla"), and read that list after every write: a generic phrase
can link to a record that shares its name ("a cave mouth" to a site called Cave Mouth), so reword it.
Documents link the same way, by their full title.
<!-- /shared:links -->

A page written before the record it names existed is not linked to it. After each batch, for each such
name, `edit_page` the page with a `find` target on the name and the same words `as` text: the rewrite
links it. A name already linked elsewhere on the page stays plain: a page links each record once.

**The import log.** After each batch, add to the "Import log" note (a note homed to the campaign, or
in the library when there is none): each source file, whether it is done or partly done, the records
made from it by name, and for a file partly done the records from it still to make.

Note every problem met (a tool that refused, a field the notes could not fill, formatting dropped)
with its file, for the report.

Then show the DM the batch: what was made, from which files, and what is next. Carry on with the next
batch when they say so.

Done when every record and note of the inventory exists, holds the DM's words, sits where the notes
put it, is in the campaign when there is one, links to the records it names, and the import log lists
every file imported.

## 4. Report

Give the DM:

- The campaign's link, or the main records' links, and how many records and notes were made by kind.
- **Gaps** the notes left that the DM may want to fill: a person with no description, a shop with no
  prices, a place with nothing about it. The town and campaign skills can fill them.
- What was left out: images and embeds to add in the DndPlaybook app, and formatting dropped.
- The stat blocks that differ from the notes, and how.
- Which pages are hidden from players (all of them, unless the DM published some), and the pages to
  check before publishing: any with a secret outside a box, and the existing pages that were public
  before the import added to them. Publish with `set_visibility`, a place before what is in it.
- That artwork, tokens and printable cards for each record are made in the DndPlaybook app.
- Where the import stopped, if it did: the log lets a later conversation carry on from there.
- The problems met, each with its cause.

<!-- shared:feedback -->
**Feedback.** When a tool, a draft or a name pool did not do what you or the DM expected, offer to
pass it to the DndPlaybook team with `submit_feedback`: show the DM the text (what was tried, what
happened, what was expected), and send it once they agree. Do the same at any point in the build when
the DM says something is not working as they expected.
<!-- /shared:feedback -->
