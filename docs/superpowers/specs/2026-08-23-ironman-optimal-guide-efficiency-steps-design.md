# Ironman Optimal Guide — Efficiency Steps (Pilot)

## Problem

`IronmanOptimalQuestGuide.java` already sorts the sidebar quest list to match
the order on the OSRS Wiki's [Optimal quest guide/Ironman](https://oldschool.runescape.wiki/w/Optimal_quest_guide/Ironman).
What it doesn't carry over is the wiki page's per-quest checklists — footnoted
tips telling an ironman to do extra things while already at a location (make
spare items, grab things for a later quest) or to interleave unrelated
content (start another quest, do a diary task) for efficiency. That
information currently only exists on the wiki; this project brings a first
batch of it into the plugin itself.

## Goal

Add the wiki's efficiency notes for **five pilot quests** (Holy Grail,
Gertrude's Cat, Doric's Quest, Observatory Quest, Nature Spirit) directly
into their `QuestHelper` implementations, so players following the ironman
order see them in the normal step-by-step panel — no separate document to
cross-reference.

## Non-goals

- Not touching the other ~255 entries in the ironman guide (future rounds).
- Not building cross-quest step tracking (e.g. auto-detecting that
  Daddy's Home was started from within Gertrude's Cat). Anything that
  requires progressing another quest/diary/minigame's own tracked state is
  out of scope for interactivity — see Type B below.
- Not reworking `IronmanOptimalQuestGuide.java`, `QuestOrders.java`, or the
  sidebar sort/list itself — this project only touches the five quests'
  own helper classes.

## Pattern

Two kinds of wiki notes, two implementations:

**Type A — self-contained physical action.** Something you buy, pick up,
use, bank, or craft entirely within the quest being played, even if the
payoff is a later quest. Implemented as a real step (`ItemStep`,
`ObjectStep`, `NpcStep`, or `DetailedQuestStep` as appropriate) with its own
`ItemRequirement`s, inserted into the existing `ConditionalStep` chain in
`loadSteps()` at the point the wiki specifies, and added to the relevant
`PanelDetails` section in `getPanels()` so it renders and highlights like
every other step in that quest. The step's text notes which future quest
the extra item is for; no logic references the other quest.

**Type B — cross-quest/tracked-content note.** Anything that means actually
progressing another quest's, achievement diary's, or minigame's own steps
(starting a quest, doing a diary task, a barcrawl stop). Implemented as a
plain `new DetailedQuestStep(this, "<text>")` — no `WorldPoint`, no
highlight, no requirement gating. It's an FYI line in the step panel; the
player acts on it manually, same as reading the wiki today, just without
leaving the plugin.

Both step kinds are wired the same structural way: declared as a field,
instantiated in the constructor/step-setup method alongside the quest's
existing steps, spliced into the `ConditionalStep` sequence in `loadSteps()`
next to the step it's attached to, and listed in the matching `PanelDetails`
entry in `getPanels()`.

## Per-quest plan

Source: raw wikitext pulled directly from the wiki page's checklists (2026-08-23).

### Holy Grail
File: `src/main/java/com/questhelper/helpers/quests/holygrail/HolyGrail.java`
Insertion point: after the existing `goToEntrana` step, before `talkToHighPriest`
(confirmed current helper has zero sand/glass content — this is purely bonus).

- **Type A**: Buy 11 buckets of sand + 11 seaweed from Trader Stan's Trading
  Post (southernmost Port Sarim dock, before boarding for Entrana). On
  Entrana: pick up the glassblowing pipe from Fritz the Glassblower's house;
  use all seaweed on a cooking range → soda ash; use all soda ash on the
  furnace to the east → molten glass; use the pipe on **one** piece of glass
  → candle lantern (light it with the black candle from Merlin's Crystal —
  already a completed quest by this point in the order). Bank the remaining
  molten glass (used later for Observatory Quest, Horror from the Deep,
  Wanted!, Desert Treasure I, The Fremennik Exiles).
- **Type B**: While at Draynor Manor — bring garlic/stake/hammer to the
  basement to kill Count Draynor and complete Vampyre Slayer. While
  travelling to the Fisher Realm via Karamja — stop at the Karamja Spirits
  Bar and Dead Man's Chest for Alfred Grimhand's Barcrawl, and pick up two
  easy Karamja Diary steps (Fight Caves entry, Ardougne boat trip, rope
  swing to the western island).

### Gertrude's Cat
File: `src/main/java/com/questhelper/helpers/quests/gertrudescat/GertrudesCat.java`

- **Type A**: At the Sawmill (existing Lumber Yard step), also buy waxwood
  planks, 10 regular planks, 5 bolts of cloth, ~100 bronze nails (for
  Daddy's Home's final step later), and 90 steel nails (for Dragon Slayer I
  later). Chop down a dying tree nearby for an easy Varrock Diary task.
  Visit Regulus Cento to unlock Civitas illa Fortis/Varlamore transport
  (optionally grab the Black wizard robe on the way).
- **Type B**: Before the Lumber Yard step — start Daddy's Home via Marlo in
  the Estate Agent's house, do Old Man Yarlo's tasks and watch the cutscene,
  search the kitchen crates for waxwood logs. On the way past the museum —
  Natural History Quiz in the Varrock Museum basement. Before turning in —
  return to Old Man Yarlo to finish Daddy's Home (bank steel nails first so
  bronze nails get used for the furniture).

### Doric's Quest
File: `src/main/java/com/questhelper/helpers/quests/doricsquest/DoricsQuest.java`

- **Type A**: Kill a black bear on the hill east of Doric for raw bear meat
  (needed for Druidic Ritual).
- **Type B**: Bring required items (incl. combat gear) for Druidic Ritual
  and Witch's House to knock out all three quests together. Visit the
  Dwarven Mine east of Taverley and talk to Nulodion for the ammo mould and
  Nulodion's notes — this is the start of Dwarf Cannon.

### Observatory Quest
File: `src/main/java/com/questhelper/helpers/quests/observatoryquest/ObservatoryQuest.java`

- **Type A**: Buy 8 pots at Frenita's Cookery Shop (for Rag and Bone Man I).
  Pick up a superantipoison(1) dose each time you pass one, building up to a
  full vial (for Scorpion Catcher). After completing the quest, buy a silver
  bar and craft a silver sickle at an Ardougne furnace (for Nature Spirit).
- **Type B**: At the Dragon Inn in Yanille — Alfred Grimhand's Barcrawl stop
  (buy a greenman's ale); grab 2 rotten tomatoes from Pelters' Veg Stall (for
  Recipe for Disaster/Another Cook's Quest and Mourning's End Part II).
  Reward note: this quest has 12 reward variations, possibly including 875
  XP in Attack/Strength/Defence — you won't be offered XP in a combat style
  you're still level 1 in.

### Nature Spirit
File: `src/main/java/com/questhelper/helpers/quests/naturespirit/NatureSpirit.java`

- **Type A**: Before the Nature Grotto, at Canifis — bank all the pies given
  by Drezel (pie dishes needed for future quests); buy 20–30 raw trout from
  Rufus' Meat Emporium (10 cooked trout needed for Death Plateau); buy a bag
  of salt from Mazchna (for Icthlarin's Little Helper). After completing the
  quest, restore prayer at the altar of nature in the Nature Grotto.
- **Type B**: (none identified beyond the above — the altar prayer restore
  also happens to satisfy an easy Morytania Diary task, worth a one-line
  mention on that same Type A step rather than a separate note.)

## Verification

This is RuneLite plugin code — no way to exercise it against the live game
client from here. Verification for this round is:
1. `gradlew build` compiles cleanly.
2. Manual read-through of each inserted step's requirements/highlight
   target against the wiki text and against existing item/NPC/object IDs
   already used elsewhere in that helper (or in similar helpers) to catch
   wrong IDs before they reach the plugin hub.
3. Actual in-game confirmation is on the user next time they run these
   quests — flagged clearly, not claimed as tested.

## Future work

Rounds 2+ apply the same Type A/B pattern to the remaining ~255 entries in
the ironman guide, worked through incrementally in later sessions.
