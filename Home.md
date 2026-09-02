# Coffee Pub Librarian

**Audience:** Anyone using or working on Librarian.

Campaign knowledge for Foundry VTT: a codex of people, places, factions and artifacts, and
the quests that run through them. This page routes; the guides and references below carry
the detail.

Librarian is where campaign lore lives. A codex entry is a document in its own right, with
its own page subtype, data model and sheet, so entries survive as real Foundry documents
rather than as text somebody formatted in a journal. Quests sit alongside them, tracked by
objective and pinned to the canvas.

Requires [Coffee Pub Blacksmith](https://github.com/Drowbe/coffee-pub-blacksmith), which
supplies the window chrome, canvas pins, the shared tag vocabulary and the compendium
resolver.

![The codex and quest browsers open either side of a scene, with the Librarian menubar button above them](https://raw.githubusercontent.com/Drowbe/coffee-pub-librarian/master/documentation/assets/librarian-product.webp)

## For players and GMs

- [Getting started](userguide-getting-started) -- what appears when you enable
  the module, and the first things to do with it.
- [The codex](userguide-codex) -- adding and finding entries, how they link to
  each other, and who sees them.
- [Quests and objectives](userguide-quests) -- creating quests, moving
  objectives along, and quest states.
- [Importing and exporting](userguide-importing) -- bringing existing campaign
  notes in without retyping them.
- [Canvas pins](userguide-canvas-pins) -- putting entries, quests and
  objectives on the map.
- [What players see](userguide-player) -- what your table can and cannot look
  at.
- [Running a session](userguide-gm) -- the GM's workflow, in session order.
- [Settings](userguide-settings) -- every setting and what changing it does.

## For developers

- [Codex architecture](architecture-codex) -- the declared page subtype, where entry data
  lives, and why the export refuses to write a partial.
- [Quest architecture](architecture-quests) -- how quests are stored, how canvas pins are
  built from them, and the reader and writer contract.

## Known issues

- [Known issues](known-issues) -- defects that have not been fixed yet, and their
  workarounds.
