# DndPlaybook

DndPlaybook is where Dungeons & Dragons players and DMs prep their campaigns: characters, NPCs,
monsters, items, locations, factions and documents such as encounters and shops, with artwork made
in the context of each one. This plugin connects Claude to your DndPlaybook library and adds skills
for building campaigns in it.

## What it includes

- **The DndPlaybook connector** (`https://dndplaybook.com/mcp`). Claude can read your library, look
  up SRD 5.2.1 rules entries, show your artwork, and create and edit records and pages when you ask.
  It works only on your own library.
- **One-player campaign** skill. Plans and builds a short campaign for one player and one DM: a
  region and its places, a companion, a villain, a small cast, a signature item, three short
  adventures with their encounters, and a run sheet for the first session, all filed in a campaign
  in your library.
- **Party campaign** skill. Plans and builds a short campaign for a group of two to eight players
  from three answers (party size and level, tone, sessions): a region and its places, a villain,
  factions and a cast, a hook for each player character, three short adventures with their
  encounters and stat blocks, and a run sheet for the first session, all filed in a campaign in your
  library.
- **Populate a town** skill. Fills a hamlet, village, town or city district, new or already in your
  library, with its places, people and shops: each place a site inside the town, each person an NPC
  with a want and a secret placed where they are found, each shop a priced shop page with its keeper,
  all linked to each other and to the town's campaign.
- **Build an encounter** skill. Builds an encounter for a party of any size at one of your places,
  from creatures that belong there: your own monsters and NPCs first, then SRD creatures from the
  Compendium, each linked and rated in its Combatants block. A reskinned SRD creature can become your
  own monster with a copy of its stat block.
- **Import notes** skill. Brings your existing prep (an Obsidian vault, documents, PDFs, exports or
  pasted text) into your library in your own words: people, places, items, monsters, factions and
  notes as linked records, secrets in DM-only boxes, in batches you approve, with a log so a later
  conversation can carry on.

## Install in Claude Code

```
/plugin install dndplaybook --marketplace dndplaybook/claude-plugin
```

On Claude Code before 2.1.275, add the marketplace first:

```
/plugin marketplace add dndplaybook/claude-plugin
/plugin install dndplaybook@dndplaybook
```

## Setup

You need a DndPlaybook account. The first time Claude calls a DndPlaybook tool, it asks you to sign in
to DndPlaybook and approve the connection. You can disconnect at any time from Connected apps in your
DndPlaybook Settings. Setup steps for each app: https://dndplaybook.com/ai-apps

## What it sends and where

The plugin runs no local code. Its only connection is the remote connector at
`https://dndplaybook.com/mcp`, signed in with OAuth. Claude sends that server the arguments of each
tool it calls, such as a search term or the text of a new page, and the server answers with records
from your library. Records the connector creates start hidden from your players until you publish them.

## What the tools can change

Most tools read your library. These change it, and Claude uses them only when you ask:

- **Create and edit.** The `create_*` and `update_*` tools, `edit_page` and `edit_stat_block` add
  records to your library and change their fields and pages.
- **Delete.** `delete_record` deletes one of your records for good. It cannot be undone.
- **Publish, and change who can see a record.** `set_visibility` publishes records to your Codex,
  where your players (and anyone with the link) can read them, or hides them again.
- **Send.** `submit_feedback` sends a message to the DndPlaybook team about something that did not
  work as expected. Claude shows you the text and sends it only once you agree.
- **Organise.** `add_to_campaign`, `place_in_location`, `file_in_binder`, `remove_from_binder` and
  `move_document` change which campaign, place or folder a record sits in.

No tool spends your credits or takes a payment, and none reaches anyone else's library.

## AI models behind some tools

Some tools have DndPlaybook's server write part of the answer with another AI model, not Claude:

- **Drafted pages.** When `create_location`, `create_faction`, `create_item` or `create_document`
  drafts a page, and when `generate_stat_block` writes a stat block, the text is written by OpenAI's
  models, run by OpenAI. TypeSafe runs short checks on some of that text, such as matching a shop's
  stock to the rules Compendium. Send `draft` false with your own page to skip the drafting.
- What these models receive is the record and the library records around it that the draft needs.
  How each provider handles it is in the privacy policy.

## Privacy

Privacy policy: https://dndplaybook.com/privacy

## Support

https://dndplaybook.com/contact

## Licence

Apache License 2.0 (see `LICENSE`). The DndPlaybook name and icon are not covered by it; see `NOTICE`.
