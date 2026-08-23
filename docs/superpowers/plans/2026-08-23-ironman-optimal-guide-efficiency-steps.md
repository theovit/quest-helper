# Ironman Optimal Guide — Efficiency Steps (Pilot) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add the OSRS Wiki Ironman Optimal Quest Guide's efficiency tips for five quests (Doric's Quest, Gertrude's Cat, Observatory Quest, Nature Spirit, Holy Grail) directly into their `QuestHelper` classes, so players following the ironman order see them in the plugin's own step panel.

**Architecture:** Two additive patterns, neither of which touches this repo's existing progress-tracking logic:
- **Type A (interactive step):** a new `QuestStep` field, spliced into the *existing* `ConditionalStep` that already sits at that quest's relevant progress-var key in `loadSteps()`, gated so it never blocks required progress — either it auto-completes once the player already has the resulting item, or the player ticks a persisted "skip" checkbox (`ManualRequirement` + `step.setSidebarManualSkipWithPersistenceKey(...)`). Because it's part of the tracked `ConditionalStep` chain, it gets real in-world highlighting (map arrow, object/NPC outline) when active, exactly like every other step in the quest.
- **Type B (text note):** a plain `new DetailedQuestStep(this, "<text>")` with no `WorldPoint`, added only to the relevant `PanelDetails` list in `getPanels()` — never referenced from `loadSteps()`. It renders as a static informational row in the sidebar but is never the "active" highlighted step. This is the same shape as a normal instructional step, just intentionally outside the tracked flow, and is zero-risk to existing quest-progress logic.

**Tech Stack:** Java 11, RuneLite plugin API (`net.runelite.api.gameval.{ItemID,NpcID,ObjectID}`), Gradle, JUnit 5 + Mockito (existing `QuestHelperTest`).

---

## Before you start: why these two patterns and not something else

`QuestHelper.loadSteps()` returns `Map<Integer, QuestStep>` keyed by the quest's *live progress variable* (`quest.getVar()` — see `QuestHelper.java:303-309`). The plugin's world/minimap/tooltip overlays (`overlays/QuestHelperWorldOverlay.java`, `QuestHelperWorldArrowOverlay.java`, etc.) **only ever render `getCurrentStep()`**, i.e. whatever `loadSteps()` resolves to for the current progress-var value. A step that exists only in a `PanelDetails` list (not reachable from `loadSteps()`) will show as sidebar text but never gets a map arrow or highlight — confirmed by reading `panel/queststepsection/QuestStepPanel.java` and the overlay classes.

That's why:
- Anything that should show a real highlight (Type A) has to be spliced into the existing `ConditionalStep` at the right progress-var key — the same way this codebase already handles optional/recommended items (see `ObservatoryQuest.java`'s `key.alsoCheckBank()` pattern and `SheepShearer.java`'s `skipIfFullInventory` `ManualRequirement`).
- Anything that's just an FYI (Type B) is safe and simple as a panel-only step.

There's an existing automated test, `src/test/java/com/questhelper/questhelpers/QuestHelperTest.java`, with a method `ensureAllStepsHaveSidebarLink()` that walks every step reachable from `loadSteps()` and fails (for opted-in quests — **Holy Grail, Observatory Quest, and Nature Spirit are already opted in**; Doric's Quest and Gertrude's Cat are not, so they'd only warn) if a reachable step has no matching `PanelDetails` entry. This means: **every Type A step you add MUST also be added to that quest's `getPanels()` list**, or the build's test suite will fail for Holy Grail/Observatory Quest/Nature Spirit. Use this test to verify each task.

## Confirmed game-data constants

Extracted directly from the RuneLite API sources jar (ground truth, not guessed) and cross-checked against existing usages in this repo. This list is only the constants actually referenced in the task code below — several other items/NPCs/objects came up during research (sand, seaweed, soda ash, silver bar, pot, bag of salt, raw trout, a generic range/furnace, the altar of nature, Nulodion, Frenita) but ended up described in plain instructional text rather than wired as `Requirement`/step anchors, for the reasons explained in each task (mainly: several of this pilot's tips turned out to be simple errands with no clean, safe attachment point in the quest's own tracked flow — see Task 4 and the "after completion" note in Task 5 — so they became Type B notes instead of Type A steps).

| Name | Constant | Value | Used in |
|---|---|---|---|
| Molten glass | `ItemID.MOLTEN_GLASS` | (also used in `DesertTreasure.java`, `HorrorFromTheDeep.java`, etc.) | Task 6 (Holy Grail) |
| Glassblowing pipe | `ItemID.GLASSBLOWINGPIPE` | (also used in `DragonSlayerII.java`, `TheFremennikExiles.java`) | Task 6 |
| Black candle (unlit/lit) | `ItemID.UNLIT_BLACK_CANDLE` / `ItemID.LIT_BLACK_CANDLE` | (also used in `MerlinsCrystal.java`) | Task 6 |
| Candle lantern (black, unlit/lit) | `ItemID.CANDLE_LANTERN_BLACK_UNLIT` / `ItemID.CANDLE_LANTERN_BLACK_LIT` | 4532 / 4534 | Task 6 |
| Fritz the Glassblower (NPC) | `NpcID.ENTRANA_GLASSBLOWER` | 2053 | Task 6 |
| Mazchna (NPC) | `NpcID.SLAYER_MASTER_2_MAZCHNA` | 13620 | Task 5 (Nature Spirit) |

**Lower-confidence, needs a one-line verification before merging** (flagged inline in its task below — this is an NPC-ID guess from a comment match, not confirmed by an existing in-repo usage):
- Rufus (Canifis meat shop): candidate `NpcID.WEREWOLFSHOPKEEPER1` (6478) — Task 5

**Dropped from this pilot** (couldn't be verified without risking a wrong in-game location): Doric's Quest's "kill a black bear for raw bear meat" tip — the OSRS Wiki's own *Black bear* monster page does not list a Taverley/Doric's-house spawn, contradicting the optimal-guide footnote, so it's omitted entirely rather than asserted as fact. Trader Stan's Trading Post shop has no NPC-ID match in the extracted sources at all (only unrelated "Sailing" transport NPCs share the name) — its purchase tip (Task 6) is folded into existing step text with no highlighted NPC.

`ObjectStep`/`NpcStep` both have `WorldPoint`-less constructors (`ObjectStep(QuestHelper, int objectID, String text, Requirement...)`, `NpcStep(QuestHelper, int npcID, String text, Requirement...)` — confirmed in `steps/ObjectStep.java` and `steps/NpcStep.java`), so every new step below is anchored by ID only, never by a guessed tile coordinate.

---

### Task 1: Extract RuneLite API reference sources (setup)

**Files:** none (scratch directory only)

- [ ] **Step 1: Locate and extract the gameval ID sources**

Run:
```bash
find ~/.gradle -iname "*runelite-api*sources.jar" 2>/dev/null
```
Expected: one path like `.../runelite-api/<version>/<hash>/runelite-api-<version>-sources.jar`

```bash
mkdir -p /tmp/rlapi && cd /tmp/rlapi && unzip -o -q "<path from above>" "net/runelite/api/gameval/*"
ls net/runelite/api/gameval
```
Expected: `ItemID.java`, `NpcID.java`, `ObjectID.java`, etc. present.

Use this extraction (`grep -in "<TERM>" net/runelite/api/gameval/ItemID.java` etc.) for every "verify" note in the tasks below — it's the ground-truth source these constants were pulled from.

---

### Task 2: Doric's Quest — Type B notes

**Files:**
- Modify: `src/main/java/com/questhelper/helpers/quests/doricsquest/DoricsQuest.java`

- [ ] **Step 1: Add two informational fields**

In the field declarations (after `NpcStep talkToDoric;`):
```java
	DetailedQuestStep prepDruidicRitualAndWitchsHouse;
	DetailedQuestStep startDwarfCannon;
```

- [ ] **Step 2: Instantiate them in `setupSteps()`**

After the existing `talkToDoric.addDialogStep("Yes, I will get you the materials.");` line:
```java
		prepDruidicRitualAndWitchsHouse = new DetailedQuestStep(this,
			"Optional (ironman efficiency tip): bring the required items and combat gear for Druidic Ritual and " +
				"Witch's House too, so you can knock out all three quests in one trip.");

		startDwarfCannon = new DetailedQuestStep(this,
			"Optional (ironman efficiency tip): visit the Dwarven Mine east of Taverley and talk to Nulodion to " +
				"get the ammo mould and Nulodion's notes — this starts the Dwarf Cannon quest.");
```

Add the import at the top of the file (alongside the existing `com.questhelper.steps.NpcStep` import):
```java
import com.questhelper.steps.DetailedQuestStep;
```

- [ ] **Step 3: Add both to the panel**

In `getPanels()`, change:
```java
		sections.add(new PanelDetails("Help Doric", List.of(
			talkToDoric
		), List.of(
			clay,
			copper,
			iron
		)));
```
to:
```java
		sections.add(new PanelDetails("Help Doric", List.of(
			prepDruidicRitualAndWitchsHouse,
			talkToDoric,
			startDwarfCannon
		), List.of(
			clay,
			copper,
			iron
		)));
```

- [ ] **Step 4: Compile and run the structural test**

Run:
```bash
./gradlew compileJava
```
Expected: `BUILD SUCCESSFUL`

Run:
```bash
./gradlew test --tests "com.questhelper.questhelpers.QuestHelperTest"
```
Expected: `BUILD SUCCESSFUL` (Doric's Quest isn't in `optedInQuests`, so this would only warn, not fail, if something were wired wrong — but it must still pass overall).

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/questhelper/helpers/quests/doricsquest/DoricsQuest.java
git commit -m "feat: add ironman optimal-guide efficiency notes to Doric's Quest"
```

---

### Task 3: Gertrude's Cat — Type A step + Type B notes

**Files:**
- Modify: `src/main/java/com/questhelper/helpers/quests/gertrudescat/GertrudesCat.java`

- [ ] **Step 1: Add new fields**

After the existing `// Steps` block's last field (`NpcStep finishQuest;`):
```java
	// Ironman optimal-guide efficiency additions
	DetailedQuestStep buySawmillMaterials;
	DetailedQuestStep chopDyingTree;
	DetailedQuestStep visitRegulusCento;
	ManualRequirement skipSawmillExtras;

	DetailedQuestStep startDaddysHome;
	DetailedQuestStep naturalHistoryQuiz;
```

Add imports:
```java
import com.questhelper.requirements.ManualRequirement;
```
(`NpcID`, `ObjectID`, `DetailedQuestStep` are already imported in this file.)

- [ ] **Step 2: Instantiate them in `setupSteps()`**

After the existing `climbLadder = new ObjectStep(...)` line and before `cGiveMilkToCat = ...`, insert:
```java
		skipSawmillExtras = new ManualRequirement();

		buySawmillMaterials = new DetailedQuestStep(this, new WorldPoint(3310, 3509, 0),
			"Optional (ironman efficiency tip): while you're up here, buy waxwood planks, 10 regular planks, " +
				"5 bolts of cloth, and about 100 bronze nails from the sawmill operator, for Daddy's Home's final " +
				"step. Also buy 90 steel nails for Dragon Slayer I. Tick the box on this step to skip it.");
		buySawmillMaterials.setSidebarManualSkipWithPersistenceKey(skipSawmillExtras, "gertrudescat.skipSawmillExtras");

		chopDyingTree = new DetailedQuestStep(this,
			"Optional (ironman efficiency tip): there's a dying tree near the Lumberyard — chop it down for an " +
				"easy Varrock Diary task while you're here.");

		visitRegulusCento = new DetailedQuestStep(this,
			"Optional (ironman efficiency tip): talk to Regulus Cento to travel to Civitas illa Fortis and back " +
				"— this unlocks other transportation methods to Varlamore.");
```

`chopDyingTree` and `visitRegulusCento` are Type B notes, not tracked steps — like `buySawmillMaterials`'s neighbours in Task 4, neither has a clean attachment point in this quest's own `ConditionalStep` chain (the dying tree's object ID wasn't found in the extracted sources, and Regulus Cento isn't part of any of Gertrude's Cat's own required actions), so they're shown as plain informational rows in the same panel section instead of gated steps.

After the existing `finishQuest = new NpcStep(...)` line, insert:
```java
		startDaddysHome = new DetailedQuestStep(this,
			"Before heading to the Lumberyard (ironman efficiency tip): start Daddy's Home by talking to Marlo in " +
				"the Estate Agent's house, north-east Varrock, then do Old Man Yarlo's tasks south-west of Aubury's " +
				"Rune Shop, and search the crates in the Daddy's Home kitchen for three waxwood logs.");

		naturalHistoryQuiz = new DetailedQuestStep(this,
			"On the way past the museum (ironman efficiency tip): complete the Natural History Quiz in the " +
				"Varrock Museum basement.");
```

- [ ] **Step 3: Wire the Type A step into the tracked flow (progress-var key 2)**

Replace:
```java
		steps.put(2, cGiveMilkToCat);
```
with:
```java
		var goToLumberyard = new ConditionalStep(this, buySawmillMaterials);
		goToLumberyard.addStep(or(skipSawmillExtras, hasGivenFluffsMilkAndSardine), cGiveMilkToCat);
		steps.put(2, goToLumberyard);
```

This means: at progress-var 2 (heading to the Lumberyard to feed the cat), the player is first shown the optional sawmill/tree/Regulus-Cento detour; once they tick "skip" (or have already given the milk and sardine — i.e. progressed past this point some other way), it falls through to the normal `cGiveMilkToCat` flow. `chopDyingTree` and `visitRegulusCento` are informational sub-steps shown in the same panel section (Step 4) rather than separately gated — they don't block anything on their own.

Add the `or`/`and` static imports if not already present (`and` is already imported; add `or`):
```java
import static com.questhelper.requirements.util.LogicHelper.or;
```

- [ ] **Step 4: Update `getPanels()`**

Change:
```java
		sections.add(new PanelDetails("Starting out", List.of(
			talkToGertrude,
			pickupDoogle,
			makeSeasonedSardine,
			talkToChildren
		), List.of(
			sardineHighlighted,
			coins
		)));

		sections.add(new PanelDetails("The secret playground (Lumber Yard)", List.of(
			cGiveMilkToCat,
			cGiveSardineToCat,
			searchNearbyCrates,
			giveKittenToFluffy
		), List.of(
			seasonedSardine,
			bucketOfMilk
		)));

		sections.add(new PanelDetails("Finish the quest", List.of(
			finishQuest
		)));
```
to:
```java
		sections.add(new PanelDetails("Starting out", List.of(
			startDaddysHome,
			naturalHistoryQuiz,
			talkToGertrude,
			pickupDoogle,
			makeSeasonedSardine,
			talkToChildren
		), List.of(
			sardineHighlighted,
			coins
		)));

		sections.add(new PanelDetails("The secret playground (Lumber Yard)", List.of(
			buySawmillMaterials,
			chopDyingTree,
			visitRegulusCento,
			cGiveMilkToCat,
			cGiveSardineToCat,
			searchNearbyCrates,
			giveKittenToFluffy
		), List.of(
			seasonedSardine,
			bucketOfMilk
		)));

		sections.add(new PanelDetails("Finish the quest", List.of(
			finishQuest
		)));
```

- [ ] **Step 5: Compile and run the structural test**

Run:
```bash
./gradlew compileJava
```
Expected: `BUILD SUCCESSFUL`

Run:
```bash
./gradlew test --tests "com.questhelper.questhelpers.QuestHelperTest"
```
Expected: `BUILD SUCCESSFUL`

- [ ] **Step 6: Commit**

```bash
git add src/main/java/com/questhelper/helpers/quests/gertrudescat/GertrudesCat.java
git commit -m "feat: add ironman optimal-guide efficiency steps to Gertrude's Cat"
```

---

### Task 4: Observatory Quest — Type B notes

**Files:**
- Modify: `src/main/java/com/questhelper/helpers/quests/observatoryquest/ObservatoryQuest.java`

This quest's two efficiency tips both turn out to be a poor fit for a tracked Type A step:
- Buying pots happens at Frenita's shop, unrelated to any location this quest's own flow visits — there's no natural "already here" moment to attach it to.
- Crafting the silver sickle explicitly happens **after** the quest is finished, at a furnace in Ardougne (a different location from Observatory Island entirely). This quest's `loadSteps()` map tops out at key `6` (`steps.put(6, goLookInTelescope)`); reusing that key for a post-completion action would only be safe if this quest's live progress-var is confirmed to stay at exactly `6` after the quest is marked finished — unverified, and if wrong, it would either never show, or (worse) permanently replace the plugin's normal "Quest completed!" screen for this quest. Not worth that risk for an optional tip. Both become plain Type B panel notes instead.

- [ ] **Step 1: Add new fields**

After the existing `PuzzleWrapperStep pwTellProfessorConstellation;` line:
```java
	// Ironman optimal-guide efficiency additions
	DetailedQuestStep buyPotsNote;
	DetailedQuestStep buyGreenmansAleAndTomatoesNote;
	DetailedQuestStep pickUpSuperantipoisonNote;
	DetailedQuestStep craftSilverSickleNote;
```

- [ ] **Step 2: Instantiate steps in `setupSteps()`**

After the existing `giveProfessorPlanks = ...` block (before `giveProfessorBar`), insert:
```java
		buyPotsNote = new DetailedQuestStep(this,
			"Optional (ironman efficiency tip): buy 8 pots at Frenita's Cookery Shop for Rag and Bone Man I.");
```

After the existing `viewTelescope = ...` line, insert:
```java
		buyGreenmansAleAndTomatoesNote = new DetailedQuestStep(this,
			"Optional (ironman efficiency tip): on your way, stop at the Dragon Inn in Yanille for Alfred " +
				"Grimhand's Barcrawl (buy a greenman's ale), and grab 2 rotten tomatoes from Pelters' Veg Stall " +
				"for Recipe for Disaster/Another Cook's Quest and Mourning's End Part II.");

		pickUpSuperantipoisonNote = new DetailedQuestStep(this,
			"Optional (ironman efficiency tip): there's a free superantipoison(1) dose spawn near the " +
				"Observatory — pick it up if you pass it, it's useful for Scorpion Catcher.");
```

After the existing `tellProfessorConstellation`/`pwTellProfessorConstellation` block at the end of `setupSteps()`, insert:
```java
		craftSilverSickleNote = new DetailedQuestStep(this,
			"Optional (ironman efficiency tip): after finishing this quest, use a silver bar on a furnace in " +
				"Ardougne to craft a silver sickle for Nature Spirit.");
```

- [ ] **Step 3: Update `getPanels()`**

`loadSteps()` and its `ConditionalStep` chains are unchanged in this task — only the panel list changes. Change the single existing section:
```java
		sections.add(new PanelDetails("Helping the Professor", List.of(
			talkToProfessor,
			giveProfessorPlanks,
			giveProfessorBar,
			giveProfessorGlass,
			enterDungeon,
			searchChests,
			prodGuard,
			inspectStove,
			leaveDungeon,
			giveProfessorMould,
			useGlassOnMould,
			giveProfessorLensAndMould,
			enterDungeonAgain,
			enterObservatory,
			goToF2Observatory,
			viewTelescope,
			pwTellProfessorConstellation
		), List.of(
			plank,
			bronzeBar,
			moltenGlass
		)));
```
to:
```java
		sections.add(new PanelDetails("Helping the Professor", List.of(
			buyPotsNote,
			talkToProfessor,
			giveProfessorPlanks,
			giveProfessorBar,
			giveProfessorGlass,
			enterDungeon,
			searchChests,
			prodGuard,
			inspectStove,
			leaveDungeon,
			giveProfessorMould,
			useGlassOnMould,
			giveProfessorLensAndMould,
			enterDungeonAgain,
			enterObservatory,
			goToF2Observatory,
			buyGreenmansAleAndTomatoesNote,
			pickUpSuperantipoisonNote,
			viewTelescope,
			pwTellProfessorConstellation,
			craftSilverSickleNote
		), List.of(
			plank,
			bronzeBar,
			moltenGlass
		)));
```

- [ ] **Step 4: Compile and run the structural test**

Run:
```bash
./gradlew compileJava
```
Expected: `BUILD SUCCESSFUL`

Run:
```bash
./gradlew test --tests "com.questhelper.questhelpers.QuestHelperTest"
```
Expected: `BUILD SUCCESSFUL` — since `loadSteps()` wasn't touched, `ensureAllStepsHaveSidebarLink()` has nothing new to check here, but confirm the full suite still passes.

- [ ] **Step 5: Commit**

```bash
git add src/main/java/com/questhelper/helpers/quests/observatoryquest/ObservatoryQuest.java
git commit -m "feat: add ironman optimal-guide efficiency notes to Observatory Quest"
```

---

### Task 5: Nature Spirit — Type A steps + Type B notes

**Files:**
- Modify: `src/main/java/com/questhelper/helpers/quests/naturespirit/NatureSpirit.java`

- [ ] **Step 1: Add new fields**

After the existing `NpcStep talkToFillimanInGrotto;` line:
```java
	// Ironman optimal-guide efficiency additions
	DetailedQuestStep bankPiesFromDrezel;
	NpcStep buyRawTrout;
	NpcStep buyBagOfSalt;
	DetailedQuestStep prayAtAltarOfNature;
```

- [ ] **Step 2: Instantiate steps in `setupSteps()`**

After the existing `talkToDrezel.addSubSteps(goDownToDrezel);` line, insert:
```java
		bankPiesFromDrezel = new DetailedQuestStep(this,
			"Optional (ironman efficiency tip): Drezel occasionally gives you a pie when you talk to him — bank " +
				"any pies you're given, the pie dishes are needed for future quests.");

		buyRawTrout = new NpcStep(this, NpcID.WEREWOLFSHOPKEEPER1,
			"Optional (ironman efficiency tip): buy 20-30 raw trout from Rufus' Meat Emporium in Canifis for " +
				"Death Plateau (10 cooked trout are needed).");

		buyBagOfSalt = new NpcStep(this, NpcID.SLAYER_MASTER_2_MAZCHNA,
			"Optional (ironman efficiency tip): buy a bag of salt from Mazchna in Canifis for Icthlarin's " +
				"Little Helper.");
```

**Verify before finalizing:** `NpcID.WEREWOLFSHOPKEEPER1` was found via a "Rufus" comment match but has a generic identifier name — run `grep -in -B2 "Rufus" /tmp/rlapi/net/runelite/api/gameval/NpcID.java` and confirm this is the Canifis meat shop NPC (not an unrelated "Rufus") before committing.

After the existing `talkToNatureSpiritToFinish = new NpcStep(...)` line, insert:
```java
		prayAtAltarOfNature = new DetailedQuestStep(this,
			"Optional (ironman efficiency tip): now that the quest is done, restore your prayer points at the " +
				"altar of nature here — it also completes an easy Morytania Diary task.");
```

This is a Type B note, not a tracked step: the quest's `loadSteps()` map tops out at key `105` (`steps.put(105, finishOff)`), and reusing/extending that keying to fire *after* completion runs into the same risk flagged in Task 4 for Observatory Quest — this quest's live progress-var value after completion isn't verified, so a speculative new key could misfire or, worse, block the plugin's normal "Quest completed!" screen for this quest. Not worth it for an optional tip on an action (praying at an altar you're already standing next to) that reads fine as plain text.

- [ ] **Step 3: Wire the new steps into the tracked flow**

`buyRawTrout` and `buyBagOfSalt` describe a real Canifis stop the player makes on the way to Paterdomus/the swamp, before the quest's own tracked flow starts (progress-var 0). Since the very first tracked step is `startQuest` (default action `goDownToDrezel`), add a preliminary optional branch ahead of it. There is no existing item/state signal for "already bought the trout and salt," so gate it the same way Task 3 gated its optional detour — with a `ManualRequirement` skip. Replace:
```java
		var startQuest = new ConditionalStep(this, goDownToDrezel);
		startQuest.addStep(inUnderground, talkToDrezel);
		steps.put(0, startQuest);
```
with:
```java
		var skipCanifisShopping = new ManualRequirement();
		buyRawTrout.setSidebarManualSkipWithPersistenceKey(skipCanifisShopping, "naturespirit.skipCanifisShopping");

		var startQuest = new ConditionalStep(this, buyRawTrout);
		startQuest.addStep(skipCanifisShopping, goDownToDrezel);
		startQuest.addStep(inUnderground, talkToDrezel);
		steps.put(0, startQuest);
```
Add the field `ManualRequirement skipCanifisShopping;` to the field block from Step 1, and add the import:
```java
import com.questhelper.requirements.ManualRequirement;
```
(`buyBagOfSalt` and `bankPiesFromDrezel` are shown together with `buyRawTrout` in the same panel section — Step 4 — as informational sub-steps; only `buyRawTrout` needs to gate the flow, since ticking its single skip checkbox covers "I've already done my Canifis prep.")

`prayAtAltarOfNature` needs no changes to `loadSteps()` — it's a panel-only note (see the reasoning above its instantiation in Step 2).

- [ ] **Step 4: Update `getPanels()`**

Change:
```java
		sections.add(new PanelDetails("Start the quest", List.of(
			talkToDrezel,
			enterSwamp,
			...
```
to:
```java
		sections.add(new PanelDetails("Start the quest", List.of(
			buyRawTrout,
			buyBagOfSalt,
			bankPiesFromDrezel,
			talkToDrezel,
			enterSwamp,
			...
```
(keep the rest of that section's list unchanged after `talkToDrezel`)

Change:
```java
		sections.add(new PanelDetails("Killing Ghasts", List.of(
			fillPouches,
			killGhasts,
			enterGrottoAgain,
			talkToNatureSpiritToFinish
		), List.of(
			ghostspeak,
			blessedSickle,
			prayerPoints
		)));
```
to:
```java
		sections.add(new PanelDetails("Killing Ghasts", List.of(
			fillPouches,
			killGhasts,
			enterGrottoAgain,
			talkToNatureSpiritToFinish,
			prayAtAltarOfNature
		), List.of(
			ghostspeak,
			blessedSickle,
			prayerPoints
		)));
```

- [ ] **Step 5: Compile and run the structural test**

Run:
```bash
./gradlew compileJava
```
Expected: `BUILD SUCCESSFUL`

Run:
```bash
./gradlew test --tests "com.questhelper.questhelpers.QuestHelperTest"
```
Expected: `BUILD SUCCESSFUL` — **Nature Spirit is opted into `ensureAllStepsHaveSidebarLink()`**; confirm it passes.

- [ ] **Step 6: Commit**

```bash
git add src/main/java/com/questhelper/helpers/quests/naturespirit/NatureSpirit.java
git commit -m "feat: add ironman optimal-guide efficiency steps to Nature Spirit"
```

---

### Task 6: Holy Grail — Type A glassblowing detour + Type B notes

**Files:**
- Modify: `src/main/java/com/questhelper/helpers/quests/holygrail/HolyGrail.java`

- [ ] **Step 1: Add new fields**

After the existing `ConditionalStep findFisherKing;` line:
```java
	// Ironman optimal-guide efficiency additions
	ItemRequirement moltenGlassReq;
	ItemRequirement glassblowingPipeReq;
	ItemRequirement blackCandleReq;
	ItemRequirement blackCandleLanternReq;
	ManualRequirement skipGlassblowing;

	NpcStep prepareGlassblowingSupplies;
	DetailedQuestStep blowAndLightCandleLantern;

	DetailedQuestStep killCountDraynorNote;
	DetailedQuestStep karamjaDiaryAndBarcrawlNote;
```

Add import:
```java
import com.questhelper.requirements.ManualRequirement;
```

- [ ] **Step 2: Add requirements in `setupRequirements()`**

After the existing `grail = new ItemRequirement("Holy Grail", ItemID.HOLY_GRAIL);` line:
```java
		moltenGlassReq = new ItemRequirement("Molten glass", ItemID.MOLTEN_GLASS, -1);
		glassblowingPipeReq = new ItemRequirement("Glassblowing pipe", ItemID.GLASSBLOWINGPIPE).isNotConsumed();
		blackCandleReq = new ItemRequirement("Black candle", ItemID.UNLIT_BLACK_CANDLE);
		blackCandleReq.addAlternates(ItemID.LIT_BLACK_CANDLE);
		blackCandleLanternReq = new ItemRequirement("Black candle lantern", ItemID.CANDLE_LANTERN_BLACK_UNLIT);
		blackCandleLanternReq.addAlternates(ItemID.CANDLE_LANTERN_BLACK_LIT);
		skipGlassblowing = new ManualRequirement();
```

- [ ] **Step 3: Instantiate steps in `setupSteps()`**

The sand/seaweed purchase happens at Port Sarim, which is exactly where the *existing* `goToEntrana` step already sends the player — before they board for Entrana. Fold that tip into `goToEntrana`'s own text rather than creating a separately-tracked step for it (a separately-tracked step gated on `onEntrana` would only ever show *after* the player has already left Port Sarim, which is too late). Replace:
```java
		goToEntrana = new NpcStep(this, NpcID.SHIPMONK1_C, new WorldPoint(3048, 3235, 0), "Head to Port Sarim and talk to a monk of Entrana for passage to Entrana. Bank all combat gear.", true);
```
with:
```java
		goToEntrana = new NpcStep(this, NpcID.SHIPMONK1_C, new WorldPoint(3048, 3235, 0),
			"Head to Port Sarim and talk to a monk of Entrana for passage to Entrana. Bank all combat gear. " +
				"Optional (ironman efficiency tip): before boarding, buy 11 buckets of sand and 11 seaweed from " +
				"Trader Stan's Trading Post on the southernmost dock (or pick up seaweed on Entrana's north-west " +
				"coast instead) for a spare candle lantern and molten glass for later quests.", true);
```

Then, after the existing `goToEntrana = ...` line (before `talkToHighPriest`), insert the two new tracked steps:
```java
		prepareGlassblowingSupplies = new NpcStep(this, NpcID.ENTRANA_GLASSBLOWER,
			"Optional (ironman efficiency tip): pick up the glassblowing pipe from Fritz the Glassblower's " +
				"house, use your seaweed on a cooking range to make soda ash, then use the soda ash on a furnace " +
				"to make molten glass. Tick the box on this step to skip the whole glassblowing detour.");
		prepareGlassblowingSupplies.setSidebarManualSkipWithPersistenceKey(skipGlassblowing, "holygrail.skipGlassblowing");

		blowAndLightCandleLantern = new DetailedQuestStep(this,
			"Use the glassblowing pipe on one piece of molten glass to make a candle lantern (bank the rest — " +
				"it's used later for Observatory Quest, Horror from the Deep, Wanted!, Desert Treasure I, and " +
				"The Fremennik Exiles). Then use your black candle from Merlin's Crystal on the lantern and " +
				"light it — a light source for future quests that take you to the Lumbridge Swamp Caves.",
			glassblowingPipeReq.highlighted(), moltenGlassReq.highlighted(), blackCandleReq.highlighted());
```

After the existing `enterDraynorManor = new ObjectStep(...)` line, insert:
```java
		killCountDraynorNote = new DetailedQuestStep(this,
			"Optional (ironman efficiency tip): while you're at Draynor Manor, bring your garlic, stake and " +
				"hammer down to the basement to kill Count Draynor and complete Vampyre Slayer.");
```

After the existing `talkToFisherman = ...` block, insert:
```java
		karamjaDiaryAndBarcrawlNote = new DetailedQuestStep(this,
			"Optional (ironman efficiency tip): on your way to the Fisher Realm via Karamja, stop at the " +
				"Karamja Spirits Bar and Dead Man's Chest for Alfred Grimhand's Barcrawl, and pick up two easy " +
				"Karamja Diary steps (Fight Caves entry on the way to Brimhaven, the Ardougne boat trip, and the " +
				"rope swing to the western island near the gold mine).");
```

- [ ] **Step 4: Wire the glassblowing detour into the tracked flow (progress-var key 3)**

Replace:
```java
		var findHighPriest = new ConditionalStep(this, goToEntrana);
		findHighPriest.addStep(onEntrana, talkToHighPriest);

		steps.put(3, findHighPriest);
```
with:
```java
		var findHighPriest = new ConditionalStep(this, goToEntrana);
		findHighPriest.addStep(or(blackCandleLanternReq, skipGlassblowing), talkToHighPriest);
		findHighPriest.addStep(and(onEntrana, moltenGlassReq), blowAndLightCandleLantern);
		findHighPriest.addStep(onEntrana, prepareGlassblowingSupplies);

		steps.put(3, findHighPriest);
```

Read top to bottom, this is: not on Entrana yet → `goToEntrana` (base quest step, its text now also covers the Port Sarim shopping — unaffected otherwise); on Entrana and either done or skipped → `talkToHighPriest` (base quest step, unaffected); on Entrana and already has molten glass → `blowAndLightCandleLantern`; on Entrana with nothing yet → `prepareGlassblowingSupplies` (get the pipe, make soda ash, make molten glass — folded into one combined instruction anchored on Fritz). This never blocks `talkToHighPriest`, the actual required action, except when the player hasn't ticked skip and hasn't finished the detour — exactly the intended "optional but on by default" behaviour.

- [ ] **Step 5: Update `getPanels()`**

Change:
```java
		sections.add(new PanelDetails("Getting the Napkin", List.of(
			goToEntrana,
			talkToHighPriest,
			talkToGalahad
		)));
```
to:
```java
		sections.add(new PanelDetails("Getting the Napkin", List.of(
			goToEntrana,
			prepareGlassblowingSupplies,
			blowAndLightCandleLantern,
			talkToHighPriest,
			talkToGalahad
		)));
```

Change:
```java
		sections.add(new PanelDetails("Getting the Magic Whistles", List.of(
			goToDraynorManor,
			enterDraynorManor,
			goUpStairsDraynor1,
			goUpStairsDraynor2,
			openWhistleDoor,
			takeWhistles
		), List.of(
			holyTableNapkin
		), List.of(
			draynorTele
		)));
```
to:
```java
		sections.add(new PanelDetails("Getting the Magic Whistles", List.of(
			goToDraynorManor,
			enterDraynorManor,
			killCountDraynorNote,
			goUpStairsDraynor1,
			goUpStairsDraynor2,
			openWhistleDoor,
			takeWhistles
		), List.of(
			holyTableNapkin
		), List.of(
			draynorTele
		)));
```

Change:
```java
		sections.add(new PanelDetails("Fisher King Realm Pt.1", List.of(
			goToTeleportLocation1,
			blowWhistle1,
			attackTitan,
			talkToFisherman,
			pickupBell,
			ringBell,
			goUpStairsBrokenCastle,
			talkToFisherKing
		), List.of(
			twoMagicWhistles,
			excalibur
		), List.of(
			thirtyCoins,
			antipoison
		)));
```
to:
```java
		sections.add(new PanelDetails("Fisher King Realm Pt.1", List.of(
			karamjaDiaryAndBarcrawlNote,
			goToTeleportLocation1,
			blowWhistle1,
			attackTitan,
			talkToFisherman,
			pickupBell,
			ringBell,
			goUpStairsBrokenCastle,
			talkToFisherKing
		), List.of(
			twoMagicWhistles,
			excalibur
		), List.of(
			thirtyCoins,
			antipoison
		)));
```

- [ ] **Step 6: Compile and run the structural test**

Run:
```bash
./gradlew compileJava
```
Expected: `BUILD SUCCESSFUL`

Run:
```bash
./gradlew test --tests "com.questhelper.questhelpers.QuestHelperTest"
```
Expected: `BUILD SUCCESSFUL` — **Holy Grail is opted into `ensureAllStepsHaveSidebarLink()`**; this is the most structurally complex change in this plan (the `findHighPriest` branching gained two new steps), so pay close attention to any failure output here — it will name the exact step and quest that's missing a sidebar link.

- [ ] **Step 7: Commit**

```bash
git add src/main/java/com/questhelper/helpers/quests/holygrail/HolyGrail.java
git commit -m "feat: add ironman optimal-guide glassblowing detour to Holy Grail"
```

---

### Task 7: Full-suite verification and docs

**Files:**
- Modify: `docs/CHANGELOG.md` (create if it doesn't exist yet)

- [ ] **Step 1: Run the full test suite**

```bash
./gradlew test
```
Expected: `BUILD SUCCESSFUL`, zero failures across all five modified quests plus every other quest (nothing here should have touched unrelated helpers).

- [ ] **Step 2: Run a full build**

```bash
./gradlew build
```
Expected: `BUILD SUCCESSFUL`

- [ ] **Step 3: Record the human-facing change**

Add an entry to `docs/CHANGELOG.md` (create the file with a `# Changelog` heading first if it doesn't exist):
```markdown
## Unreleased
- Added ironman optimal-guide efficiency tips to Doric's Quest, Gertrude's Cat, Observatory Quest, Nature Spirit, and Holy Grail — extra optional steps/notes (make a candle lantern during Holy Grail, craft a spare silver sickle after Observatory Quest, buy ironman prep items while already at a quest's shops, etc.) sourced from the OSRS Wiki's Optimal quest guide/Ironman.
```

- [ ] **Step 4: Commit**

```bash
git add docs/CHANGELOG.md
git commit -m "docs: changelog entry for ironman optimal-guide efficiency steps"
```

- [ ] **Step 5: Manual in-game verification (you, not the agent)**

This cannot be automated — the test suite only proves the code compiles and every step is structurally reachable from a sidebar panel, not that coordinates/NPCs are correct in the live game. Before relying on these next time you play: load the plugin, select each of the five quests, and step through the new optional steps to confirm they highlight the right NPC/object and the text reads correctly. Pay special attention to the "lower-confidence" NPC ID flagged in Task 5 (Rufus, `NpcID.WEREWOLFSHOPKEEPER1`) — that's the most likely to need a follow-up fix.
