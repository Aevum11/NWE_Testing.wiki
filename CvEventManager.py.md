# Comprehensive Analysis of `CvEventManager.py` in `caveman2cosmos/Caveman2Cosmos`

Repository: [caveman2cosmos/Caveman2Cosmos](https://github.com/caveman2cosmos/Caveman2Cosmos)  
File: `Assets/Python/CvEventManager.py`  
Context: This file implements the primary Python-side event dispatcher and handler logic for the Civilization IV: Beyond the Sword total conversion mod "Caveman2Cosmos" (C2C). It bridges DLL-exposed game events and Python-defined gameplay extensions, cheat/debug tools, UI popups, game option conditionals, wonder effects, dynamically applied promotions, cultural propagation, world-change scripting, and more.

---

## 1. Purpose and Role in the Mod

`CvEventManager.py` defines the `CvEventManager` class, serving as an event hub. It reacts to engine callbacks provided through the Civ4 Python API (via `CvAppInterface` → `onEvent` routing through BUG or custom managers). It:

- Registers handlers for a broad range of game lifecycle, input, combat, city, unit, religion, tech, wonder, and map change events.
- Orchestrates special mod mechanics (e.g., war prizes, wonder aura effects, unit resurrection, scripted culture shifts, automatic road/route generation, terrain transformation, dynamic promotions, civilization development behavior).
- Implements conditional logic based on:
  - Game options (e.g., One City Challenge, Start as Minor Civs).
  - Player type (Human vs AI vs NPC).
  - Map/game speed scaling.
  - Building ownership, era, religion, or civic states.
- Applies Python-based side effects corresponding to special buildings (“wonders”) by caching their existence and hooking into player, unit, combat, and city events.
- Acts as a mediator for interactive naming popups, debug tools, and cheat utilities.

---

## 2. Imported Modules and Referenced External Dependencies

Each import is listed with its likely file location (based on standard Civ4 mod folder conventions). These files are not included here, but are assumed real within `Assets/Python/` tree unless otherwise noted.

| Import | Likely File | Purpose / Usage Summary |
|--------|-------------|-------------------------|
| `from CvPythonExtensions import *` | Core Civ4 SDK Python extension module (DLL bindings) | Provides classes like `CyGlobalContext`, `CyGame`, `CyCity`, `CyUnit`, enums, `CyInterface`, etc. |
| `import CvUtil` | `Assets/Python/CvUtil.py` | Messaging, utility wrappers, combat log builders, popup helpers. |
| `import TextUtil` | `Assets/Python/TextUtil.py` | String conversions (e.g., `convertToStr` for script data). |
| `import CvScreensInterface` | `Assets/Python/Screens/CvScreensInterface.py` | Central screen routing (replay, wonder movies, debug info, custom screens). |
| `import CvAdvisorUtils` | `Assets/Python/CvAdvisorUtils.py` | Advisor triggers (feats, unit/city suggestions). |
| `import DebugUtils` | `Assets/Python/DebugUtils.py` | Cheats, debug toggles, custom popup triggers (tech cheat, edit city, effect viewer). |
| `import SdToolKit as SDTK` | `Assets/Python/SdToolKit.py` | Structured data storage (sdObjectGet/Set) for persistent object metadata (e.g. promotion heal turn). |
| `import WBPlayerScreen` | `Assets/Python/WorldBuilder/WBPlayerScreen.py` | WorldBuilder player script editing interface. |
| `import WBPlotScreen` | `Assets/Python/WorldBuilder/WBPlotScreen.py` | WorldBuilder plot script interface. |
| `import SystemPaths` | `Assets/Python/SystemPaths.py` | Initializes system path resolution for assets (used in onInit). |
| `import ScreenResolution` | `Assets/Python/ScreenResolution.py` | Detects resolution, used for popup scaling. |
| `import GameFontScreen` | `Assets/Python/Screens/GameFontScreen.py` | Debug/test of GameFont assets (Ctrl+F2). |
| `import TimeKeeper` | `Assets/Python/TimeKeeper.py` | Timing diagnostics (Ctrl+F3). |
| `import ChangePlayer` | `Assets/Python/ChangePlayer.py` | Player switching / control reassignment (debug keys). |
| `import EventTriggerScreen` | `Assets/Python/Screens/EventTriggerScreen.py` | Event trigger debug screen. |
| `import CvMainInterface` | `Assets/Python/Screens/CvMainInterface.py` | Main HUD; provides applyCityTabOptions. |
| `import WBCityEditScreen` | `Assets/Python/WorldBuilder/WBCityEditScreen.py` | WB city editor scripting UI. |
| `import OOSLogger` | `Assets/Python/OOSLogger.py` | Out-of-sync logging in multiplayer slices. |
| `import BugCore` | `Assets/Python/BUG/BugCore.py` | BUG mod configuration access (e.g., `RoMSettings`). |
| `from operator import itemgetter` | Standard Library | Sorting helper (for Cleopatra’s Needle logic). |
| Additional ephemeral imports inside methods (`CvScreenEnums`, etc.) | Various BUG or core screen enum providers | Used to dynamically register screens. |

All calls like `GC.getInfoTypeForString(...)` rely on XML-defined types loaded by the DLL (UnitInfos, BuildingInfos, PromotionInfos, CivicInfos, etc.). These are not Python-defined, but come from modded XML under `Assets/XML/`.

---

## 3. Global / Module-Level Objects

- `GC = CyGlobalContext()` – Central access point to all game definitions.
- `GAME = GC.getGame()` – Active `CyGame` instance.
- `TRNSLTR = CyTranslator()` – Text localization helper.

---

## 4. Class: `CvEventManager`

### 4.1 Constructor (`__init__`)

Initializes runtime state:

| Attribute | Purpose |
|-----------|---------|
| `bNotReady` | Indicates pre-late-init state (true until first window activation). |
| `bNetworkMP` | Tracks multiplayer network environment (affects behavior like debug enabling and OOS logging). |
| `bCtrl`, `bShift`, `bAlt`, `bAllowCheats` | Input modifier flags captured by external dispatcher (not directly set here — the original `handleEvent` would update them). |
| `aWonderTuple` | A 5-list tuple storing dynamic wonder ownership & metadata (populated in `gameStart`). Structure: `[keys, buildingIDs, obsoleteTechIDs, cityIDs, ownerPlayerIDs]`. |
| `EventHandlerMap` | Maps engine event tags (strings) to bound methods. Many handlers are commented out — only active ones produce effects. |
| `OverrideEventApply` | Allows substitution of default event application logic for popup-driven events. |
| `Events` | Dictionary mapping numeric popup/event IDs to tuples `(name, applyFunction, beginFunction)` for custom Python-managed event popups (e.g., edit city/unit name, worldbuilder scripts, debug viewers). |

Commented-out legacy code (`handleEvent`) suggests that a higher-level BUG/alternate event manager overrides the dispatch pipeline.

### 4.2 Event Registration (`EventHandlerMap`)

Active keys and their linked methods:

- Input/UI: `mouseEvent`, `kbdEvent`, `windowActivation`, `gameUpdate`
- Lifecycle: `Init`, `OnLoad`, `GameStart`, `MapRegen`, `BeginGameTurn`, `BeginPlayerTurn`, `EndPlayerTurn`
- Movement/Plot: `gotoPlotSet`
- Combat: `combatResult`, `combatLogCalc`, `combatLogHit`
- Unit: `unitCreated`, `unitBuilt`, `unitKilled`, `unitPromoted`, `unitUpgraded`, `UnitRename`, `unitSpreadReligionAttempt`
- City: `cityBuilt`, `cityAcquired`, `cityAcquiredAndKept`, `cityRazed`, `cityLost`, `cityDoTurn`, `cityRename`, `buildingBuilt`
- Tech/Religion/Culture: `techAcquired`, `religionFounded`, `projectBuilt`
- Diplomacy/Wars: `vassalState`, `changeWar`
- Map / Improvements: `improvementBuilt`
- Victory: `victory`
- Nuclear: `nukeExplosion`
- Network: `ModNetMessage`

Each handler may access or mutate global game state; side effects persist in saves.

---

## 5. High-Level Flow of Initialization

1. `onInit`: Loads system paths, screen resolution metadata.
2. First `onWindowActivation(bActive=True)` triggers:
   - Late initialization (`CvScreensInterface.lateInit()`).
   - BUG options retrieval (`BugCore.game.RoMSettings`).
   - Caches numerous constant IDs (units, buildings, promotions, techs, civics).
   - Populates mapping dictionaries:
     - `mapBuildingType`
     - `mapUnitType`
     - `mapImpType`
     - `mapPromoType`
     - `mapDomain`
     - `mapSettlerPop`
     - `mapMilitiaByEra`
   - Prepares large promotion/culture lists.
   - Prepares lists for biodome spawnable subdued animals.
   - Sets `bNotReady=False`.
3. `onGameStart` → `gameStart(True)`:
   - Determines game option flags.
   - Applies Minor Civ start behavior.
   - Calculates game-speed–scaled percentages.
   - Scans all players for existing special buildings, building the `aWonderTuple` (only non-destroyed wonders).
4. `onLoadGame`: Similar to start but `gameStart(False)` and re-triggers Dawn of Man logic if at first turn.

---

## 6. Data Structures of Note

### 6.1 `aWonderTuple` (Central to Many Effects)

Position meanings:
- `[0] keys`: Internal semantic keys (e.g., `"CRUSADE"`, `"TAIPEI_101"`, `"TSUKIJI"`).
- `[1] buildingIDs`: Integer IDs from XML lookups.
- `[2] obsoleteTechIDs`: Tech that obsoletes the building (used to auto-remove python effects).
- `[3] cityIDs`: The in-game city ID where the building resides (`-2` if never built, updated on capture).
- `[4] ownerPlayerIDs`: Player IDs owning the building (removed on destruction or obsolescence).

Referential integrity is maintained by synchronized deletions on obsolescence, razing, capture with obsolescence, or initial filtering of destroyed wonders.

### 6.2 Mapping Dictionaries

| Map | Keys → Values | Usage |
|-----|---------------|-------|
| `mapBuildingType` | String alias → Building ID | Keys represent special python-effect buildings. |
| `mapUnitType` | Aliases like `"MONK"`, `"FANATIC"` | Checking unit special behavior (religious spread, capture events). |
| `mapImpType` | Improvement semantic labels | Plant/grow forest logic & militia trigger. |
| `mapPromoType` | Promotion alias → Promotion ID | Used extensively in combat result handling and AI promotion redirection. |
| `mapDomain` | Domain constants | Helps branch logic for respawn placement and AI promo rules. |
| `mapSettlerPop` | Certain Settler-type units → extra population on founding | Adjusts new city initial population. |
| `mapMilitiaByEra` | Era → Militia unit definition | Spawn militia on farm improvement with conscription civic. |

---

## 7. Input Handling

### 7.1 `onMouseEvent`
- Supports debug cheat operations:
  - Ctrl+Alt+Click on a city plot: edit city.
  - Ctrl+Shift+Click: unit picker.
- Handles browser-like back/forward via eventType 4/5 (custom screen stack navigation).

### 7.2 `onKbdEvent`
Processes keydown (6) and keyup (7) with modifier composition:

| Combo | Key | Action |
|-------|-----|--------|
| Ctrl+Shift+Alt+D (on key up) | D | Toggle `DebugUtils.bDebugMode`, propagate to main interface debug view. |
| Ctrl+F1..F3 | F1/F2/F3 | Open forgetful screen, GameFont screen, TimeKeeper profiler. |
| Ctrl+F4..F7 (debug mode) | Replay, DebugInfo, DanQuayle screen, UnVictory screen. |
| Shift+T/W/Z/E (debug mode) | Tech cheat, wonder movie viewer, toggle DLL debug mode, effect viewer. |
| Ctrl+Shift+P/L/U/E (debug) | Change player civ, change human, update graphics, open EventTriggerScreen. |
| Ctrl+Shift+Alt+U (debug) | Generate one of every unit. |

Potential fragility: Hard-coded numeric constant `16` for key code 'D' in key-up logic (depends on Civ4 key code mapping).

---

## 8. Network / Multiplayer Synchronization

### 8.1 `onModNetMessage`
Handles custom message IDs:

| ID Range | Meaning |
|----------|---------|
| 666 | Kill deal (`iData3` is deal index). |
| 901–906 | City demolition operations (diplo penalties, killing guardian, demolish building, abandon city, abandon-to-units with/without promotions). |
| 999 | Adjust commerce percent for a player (iData3 = CommerceType, iData4 = new value). |

Emphasis: Ensures synchronous application to avoid OOS divergence.

### 8.2 OOS Logging
`onGameUpdate` writes OOS logs in network MP if the interface indicates an OOS state. Sets `bNetworkMP=False` afterwards (prevents repeated logging spam).

---

## 9. Game Lifecycle Handlers

### 9.1 `gameStart(bNewGame)`
- Determines MP flag.
- Seeds timed "Top Civ" popup cycle.
- Applies “Start as Minor Civs” logic: sets teams to minor status if no open borders trading.
- Calculates cached scaling values from game speed (`iTrainPrcntGS`, `iGameSpeedPercent`).
- Reconstructs `aWonderTuple` with filtering for destroyed/obsolete wonders.

### 9.2 `onGameStart` / `onLoadGame`
- Triggers Dawn of Man sequence & free promotions depending on advanced start.
- Calls `gameStart`.

### 9.3 `doDawnOfMan`
- Displays custom start popup(s), including mod-specific text about starting era or advanced start option.

### 9.4 `onBeginGameTurn`
- Manages periodic Top Civ screen display when conditions met (every random 40–60 turns on active player).
- Only executes for non-autoplay human context.

### 9.5 `onBeginPlayerTurn`
- Applies per-turn wonder effects for active owner:
  - WORLD_BANK: Gold bonus (integer division).
  - CYRUS_CYLINDER: Scales Great General experience gain relative to score and vassal count (slow diminishing return via square root).
  - TOPKAPI_PALACE: Gold and XP trickle to vassals.
- Ages animal units under NPC "animal civ" control (grant promotions up to COMBAT6, occasional strength, or XP).
  - Timing depends on mod speed scaling and randomness.

### 9.6 `onEndPlayerTurn`
- Awards `WEMBLEY` happiness-to-gold conversion (ExcessHappy*50).
- Triggers advisor feats and initial civic popup on first cycle.

---

## 10. City Event Handlers

### 10.1 `onCityBuilt`
- Applies population bonuses based on settler type (`mapSettlerPop`).
- Assigns cultural buildings based on founding unit promotions (culture region markers).
- Gives first-city free defender for BAND unit founders (Neanderthal or generic variant).
- Triggers city naming popup for human player.
- Partial food boost depending on 1-tile founding option toggle.

### 10.2 `onCityDoTurn`
Evaluates per-turn city-level wonder effects:

| Key | Effect |
|-----|--------|
| CRUSADE | Periodically spawns CRUSADER unit (production-like cadence scaled by train percent). |
| GREAT_ZIMBABWE | Auto-feeds and grows food-production city. |
| BIODOME | Periodic spawn of subdued animal units from `aBiodomeList`. |

### 10.3 `onCityRazed`
- Removes python-managed wonder entries if present (and undoes wonder effects like TAIPEI_101 attitude or TSUKIJI yield changes).
- Sends destruction messages for each world wonder in razed city.
- Spawns partisans based on highest non-owner culture with escalation by culture level; fallback capital-based spawn if front-line spawn impossible.
- Tracks arcology destruction to place special ruin improvement (`IMPROVEMENT_CITY_RUINS_ARCOLOGY`).

### 10.4 `onCityLost`
- Records previous city ID prior to capture (for remapping wonders).
- Places arcology ruin improvement if flagged.

### 10.5 `onCityAcquired`
- On conquest by HELSINKI owner: Culture siphoning (10% shift from old to new owner in 3×3 area).
- Pre-ownership-change processing only (bConquest, bTrade flags).

### 10.6 `onCityAcquiredAndKept`
- Sends wonder capture messages visible to active player.
- Updates wonder ownership:
  - Removes if obsolete to the new owner’s team.
  - Adjusts attitude shifts for TAIPEI_101 (±2 with AI only).
  - Adjusts fishing boat yields for TSUKIJI.
- Resets `iOldCityID`.

### 10.7 `onCityRename`
- Opens name editing popup.

---

## 11. Improvement & Map Modification Logic

### 11.1 `onImprovementBuilt`
Handles special scripted improvements:

| Improvement Case | Behavior |
|------------------|----------|
| `IMPROVEMENT_BONUS_*` | Converts to a matching bonus resource, removes improvement placeholder. |
| `IMPROVEMENT_GROW_FOREST` | Replaces improvement with feature (forest/jungle/bamboo) based on latitude and terrain. |
| `IMPROVEMENT_FARM` | If owner has Conscription civic, spawns era-appropriate militia unit (mapMilitiaByEra). |

### 11.2 Terrain / Feature Transformations

Inside project or building effects:
- EDEN PROJECT: Mass biome terraforming (desert → plains, plains → grass, taiga→plains cascade, ice recedes, adds forests).
- Nuke variations:
  - CUSTOM NUKE UNITS: Turn peaks to hills or hills to flatland; add smog features; mass unit kills; city auto-capture (UNIT_TURN).
- Poison / nova variants set Infectious or Plagued smog features.

---

## 12. Building Construction Logic (`onBuildingBuilt`)

Large conditional cascade keyed by special building associations. Each segment corresponds either to:
- Completed world wonder awarding instant effects.
- Ongoing per-turn or triggered effects via changed game state.

Detailed listing:

| Key / Building | Immediate Effect(s) |
|----------------|---------------------|
| Any National Wonder | Sets feat accomplished and triggers popup (if human & not first turn). |
| Any Wonder w/ movie | Launches wonder movie popup. |
| CRUSADE | Spawns initial CRUSADER unit with production XP. |
| TAIPEI_101 | Global AI attitude boost (+3) toward owner at build; on obsolescence later reversed. |
| TSUKIJI | Boost to fishing boats yields (food & commerce); seeds seafood bonuses in nearby water. |
| NAZCA_LINES | Random extra commerce/yield/health/happiness increments per era. |
| ISHTAR / MARCO_POLO | Forces contact with all teams having cities in same area. |
| LOTUS_TEMPLE | Raises AI attitudes toward/with the owner to at least Cautious. |
| CLEOPATRA_NEEDLE | Grants free duplicates of wonder’s building to up to two of player's highest-culture cities. |
| NANITE_DEFUSER | Destroys all nuclear-capable units globally; sends global message. |
| MACHU_PICCHU | Places an `IMPROVEMENT_MACHU_PICCHU` on a local peak tile. |
| FIELD_GOLD (Field of the Cloth of Gold) | Improves attitude of all met civilizations (+3). |
| MAGINOTLINE | Attempts to place bunker improvements along frontier tiles with anti-adjacency logic. |
| SILK_ROAD | Auto-route generation (road or fallback path/trail) from capital to building city and a high-pop foreign metropolis; converts connected silk improvements to specialized improvement. |
| ROUTE_66 | Connects building city to the most significant (population-weighted plus distance heuristic) city via highway route; adds terminus building. |
| APPIAN_WAY | Complex network route builder linking cities in path-optimal order; fallback: apply route in city radius. |
| GOLDEN_SPIKE | Lays rail lines to two farthest accessible frontier nodes to form a spoke pattern. |
| ZIZKOV | Map jamming effect: resets revealed plots for teams lacking Satellites tech (fog-restoration). |
| NEANDERTHAL_EMBASSY | Grants local Neanderthal culture buildings to all cities of owner. |
| WORLD_BANK (handled per turn) | See per-turn section. |
| CYRUS_CYLINDER / TOPKAPI_PALACE / etc. | Primarily per-turn or triggered effects handled elsewhere. |
| MACHU_PICCHU / ARCOLOGY* interplay | Works with later raze logic to produce arcology ruins if destroyed. |

---

## 13. Project Construction (`onProjectBuilt`)

- Always triggers wonder movie popup for human owner.
- EDEN_PROJECT transforms terrain biome within a 100×100 diamond (range loop ±50) for plots owned by team:
  - Chains cold → less cold (Ice→Permafrost→Tundra→Taiga→Plains→Grass).
  - Desert → Plains.
  - Marsh → Grass.
  - Adds forests to grass without jungle and without certain improvements.
- Sends Eden completion message to active team.

---

## 14. Technology Acquisition (`onTechAcquired`)

Flow:

1. Announces splash (if appropriate).
2. For "Start as Minor Civs" option:
   - Converts a minor civ to major once it gains open borders trading capability.
3. Free gatherer unit if `TECH_GATHERING` acquired (chooses capital, first unit, or starting plot).
4. Obsolescence handling:
   - If acquired tech matches any obsoleteTech in `aWonderTuple[2]`, removes the wonder's python effect entry and reverses stored attitude/yield buffs (TAIPEI_101, TSUKIJI).
5. NAZCA_LINES era progression:
   - Detects if tech starts a new era (no other techs of equal or higher era held previously) and applies another incremental random reward to the wonder city.
6. Logging for NPCs or pre-finalized game.

---

## 15. Religion (`onReligionFounded`)

- Shows movie-like popup for human founder.
- If Telepathic Religion (BUG/ROM setting) enabled:
  - Automatically spreads favorite religion to capitals of leaders whose favorite matches the newly founded religion, with user-facing informational popup for humans.

---

## 16. Combat System Hooks

### 16.1 `onCombatLogCalc` & `onCombatLogHit`
Builds structured combat log entries for UI message feed using `CvUtil.combatMessageBuilder`; differentiates ownership-visibility for names; handles defeat messaging on zero HP.

### 16.2 `onCombatResult`
Central heavy logic block. Actions:

| Mechanic | Conditions | Outcome |
|----------|------------|---------|
| War Prizes | Naval vs Naval with `UNITCOMBAT_NAVAL_COMBATANT`, 20% chance | Captures defeated vessel type, applies damage, possible gold loot if loser is transport class. |
| Respawn Promotions | Defender has PROMOTION_LIVE1/LIVE2 | Creates a replacement unit near capital or coastal city, removes one tier of respawn promo. |
| Hero Messenger Promo | Winner has PROMOTION_RETINUE_MESSENGER, 10% chance | Fully heals unit once per turn (tracked via SDTK). |
| NPC Experience | Winner is NPC | +1 XP. |
| AI vs NPC | Non-human winner vs NPC loser | +1 XP. |
| Commerce Theft (Sneak/Marauder/Industry Espionage) | Winner holds relevant promotion(s) | Transfers espionage points, gold, or research progress scaled by handicap factors and randomization. |
| Wonder Combat Effects | Winner owns PERGAMON / GREAT_JAGUAR_TEMPLE | PERGAMON grants GG points based on defeated unit XP; Jaguar heals winner randomly. |
| Spartacus Event | Winner is SPARTACUS; 25% chance | Spawns GLADIATOR unit. |
| Monk / Fanatic Religious Spread | Winner MONK or FANATIC | Forces religion spread in captured/adjacent city context. |

Complex subsystems:
- Handicap scaling uses civic upkeep percent deltas to normalize theft yields.
- Espionage theft formula uses square roots to curb runaway transfers.
- Data caching via `mapPromoType` avoids repeated lookups.

Potential edge case: variable `CyPlayer` reference inside respawn logic erroneously uses `CyPlayer` instead of `CyPlayerL` in one block when retrieving cities for coastal search (typo risk).

---

## 17. Unit Lifecycle Events

### 17.1 `onUnitCreated`
- If unit type name string starts with `UNIT_SUBDUED_` or `UNIT_TAMED_`, attaches graphical story teller leaderhead (cosmetic leader model).
- If owner has FA_MEN_SI and unit is missionary (has prereq religion), applies inspired promotion.

### 17.2 `onUnitBuilt`
- Logs in debug mode.
- Applies Technocracy + Smart Dust civic/tech synergy → free sensor promotion.
- Immigration mechanic: `UNIT_IMMIGRANT` modifies city population (reducing by 2 with safety floor).
- Could later integrate hero movies (currently commented).

### 17.3 `onUnitKilled`
- Applies ALAMO wonder: adds culture to all cities equal to unit base strength.
- CYRUS_TOMB: Revives Great Generals / Leader-Promotion units with immobile timer.
- Removes leader graphic link for subdued/tamed animals to suppress incorrect "beastmaster lost" messaging.

### 17.4 `onUnitPromoted`
AI redirection system:
- Identifies high-priority promotion chains (`LIVE1`, `LIVE2`, `HUNTER`, `SEA_HUNTER` tiers).
- If AI picked a lower-priority promotion (presented as `iPromotion`), the script attempts to swap it for a higher-priority one if still valid and available.
- Mechanism: build candidate list with priority grouping, roll chance for low-chance promos (Sneak, Marauder, Industry Espionage), replace the just-applied promotion.
- Uses introspection over `mapPromoType`.

### 17.5 `onUnitUpgraded`
- Debug-only logging of upgrade events.

### 17.6 `onUnitSpreadReligionAttempt`
- If fail (`bSuccess == False`) and owner has FA_MEN_SI wonder, forces success anyway by directly adding the prereq (missionary) religion to city.

### 17.7 `onUnitRename`
- Triggers rename popup.

---

## 18. Promotion / Civic / Tech Interactions

| System | Triggers |
|--------|----------|
| Respawn | PROMOTION_LIVE1 / LIVE2 on defeated unit. |
| Commerce Theft | PROMOTION_SNEAK, PROMOTION_MARAUDER, PROMOTION_INDUSTRYESPIONAGE. |
| Hunter Specialization | PROMOTION_HUNTER1..GREAT or SEA_HUNTER equivalents prioritized for AI. |
| Guardian Tribal | PROMO_GUARDIAN_TRIBAL applied in abandonment unit creation (IDs 905/906 message handling). |
| FA_MEN_SI Inspired | PROMOTION_FA_MEN_SI_INSPIRED applied on creation of valid religious unit. |
| Sensors | PROMOTION_SENSORS assigned under Technocracy + Smart Dust synergy. |

---

## 19. Religion and Culture Systems

- Culture building assignment at city founding based on settler's culture promotions (`self.aCultureList` pairs promotion with localized/national building variants).
- FA_MEN_SI and MONK/FANATIC units enforce or accelerate religious spread.
- TAIPEI_101 and LOTUS_TEMPLE modify diplomatic attitudes (culture-adjacent soft power).
- LASCAUX: On Great Person birth, adds culture to that city, scaled by thresholds and free specialist count.

---

## 20. Civic Dependencies

- Conscription civic spawns militia on farm improvements.
- Technocracy civic (Power civic option) combined with Smart Dust tech yields free promotion.
- Happiness-driven income from WEMBLEY processed per end turn.

---

## 21. Vassal & War Events

### 21.1 `onVassalState`
- If team gains vassal and any player with REICHSTAG building exists on master team, grants Golden Age turns.

### 21.2 `onChangeWar`
- MOTHERLAND_CALLS wonder: Upon being declared war upon (team is defender), gives:
  - Temporary happiness (HappinessTimer +10).
  - One conscript-style unit per city spawned with production XP.

---

## 22. Popup and Event Handling System

### 22.1 Event Table (`self.Events`)
| ID | Name | Apply Function | Begin Function | Purpose |
|----|------|----------------|----------------|---------|
| 1000 | EffectViewer | `DebugUtils.applyEffectViewer` | None | Debug effect preview. |
| 1001 | ShowWonder | `DebugUtils.applyWonderMovie` | None | Replay wonder movie. |
| 1002 | AwardTechsAndGold | `DebugUtils.applyTechCheat` | None | Cheat tech/gold. |
| 1003 | EditCity | `DebugUtils.applyEditCity` | None | Direct city edit. |
| 1050 | PlaceObject | `DebugUtils.debugUtils.applyUnitPicker` | None | Spawn units. |
| 4999 | CityTabOptions | `CvMainInterface.applyCityTabOptions` | None | UI config. |
| 5000 | EditCityName | `__eventEditCityNameApply` | `__eventEditCityNameBegin` | City naming. |
| 5006 | EditUnitName | `__eventEditUnitNameApply` | `__eventEditUnitNameBegin` | Unit naming. |
| 5009 | WBLandmarkPopup | `__eventWBLandmarkPopupApply` | None | WB sign/landmark edit. |
| 1111 | WBPlayerScript | `__eventWBPlayerScriptPopupApply` | None | WB player script data. |
| 2222 | WBCityScript | `__eventWBCityScriptPopupApply` | None | WB city script data. |
| 3333 | WBUnitScript | `__eventWBUnitScriptPopupApply` | None | WB unit script data. |
| 5555 | WBPlotScript | `__eventWBPlotScriptPopupApply` | None | WB plot script data. |

Popup creation and submission cycle:
- `beginEvent(eventID)` optionally calls begin function.
- `applyEvent((eventID, playerID, netUserData, popupReturn))` applies modification via apply function or override.

### 22.2 Naming Popups
- Adaptive sizing based on screen resolution.
- City rename may treat rename vs initial naming differently (flag `bRename` determines if `setName` triggers history/name list update).
- Unit rename straightforward.

### 22.3 Script Data Popups
- Write persistent script strings into unit/city/plot/player objects via `setScriptData`.

### 22.4 Landmark Popup
- Adds or removes map signs/landmarks (depending on player ID threshold vs `MAX_PC_PLAYERS`).

---

## 23. Edge Cases, Defensive Checks, and Potential Issues

| Area | Observation |
|------|-------------|
| Use of `xrange` | Python 2 iteration; consistent with Civ4 Python environment (not Python 3). |
| Deletion in Lists | Synchronous tuple list deletions maintain alignment; relies on manual `n` offset—correct but brittle if logic extended. |
| Magic Numbers | Many hard-coded chance values (e.g., 20% war prize, 10% messenger heal, etc.) are embedded; adjusting requires code edits. |
| Potential Typos | In respawn logic for naval vs land: `for CyCity in CyPlayer.cities():` should likely be `CyPlayerL`. |
| Obsolescence Removal | Once removed from `aWonderTuple`, no lingering reverse effect triggers exist unless separately handled (some are reversed at removal time). |
| Performance Considerations | Large loops (e.g., Eden Project scanning ±50 tiles) could be expensive on big maps but occur rarely (single project build). |
| Safety | Many `getInfoTypeForString` calls; returns `-1` on failure, sometimes unchecked (could skip logic gracefully or log warning). |
| Debug Flags | Some debug prints remain (`print "%s Built %s..."` etc.) — controlled by `DebugUtils.bDebugMode` in most cases. |
| Input Handler Overload | Heavy key-binding in debug mode; conflicts could arise with other mods or OS-level intercepts. |
| Hard-coded Latitude Branches | Forest planting logic uses custom biome assumption ranges. |
| Cultural Partisans | Only triggers at culture level determined by reverse iteration; halts early on level 2 break—intentional for scaling but somewhat opaque. |

---

## 24. Interactions With Game Options

| Game Option | Attribute | Effects in Code |
|-------------|-----------|-----------------|
| `GAMEOPTION_CULTURE_1_CITY_TILE_FOUNDING` | `GO_1_CITY_TILE_FOUNDING` | Adjusts founding food bonus (higher fraction). |
| `GAMEOPTION_UNSUPPORTED_START_AS_MINORS` | `GO_START_AS_MINORS` | Teams begin as minor civs until condition met (tech-based open borders trading). |
| `GAMEOPTION_NO_CITY_RAZING` | `GO_NO_CITY_RAZING` | Affects fanatic religious spread logic (city viability). |
| `GAMEOPTION_CHALLENGE_ONE_CITY` | `GO_ONE_CITY_CHALLENGE` | Blocks Fanatic triggered spread logic in multi-city conquering scenario. |
| `GAMEOPTION_CORE_CUSTOM_START` | N/A | Additional start message about advanced start. |

---

## 25. Multiplayer / OOS Stability Strategies

- All state-changing effects triggered from local-only actions are channeled through defined events linked to the DLL’s deterministic simulation.
- Custom `ModNetMessage` IDs centralize sensitive operations (e.g., retroactive building removal or abandonment).
- Periodic OOS logging when visible ensures capture of drift scenarios for debugging.

---

## 26. Summary of Wonder / Building Python Effects (Master Table)

| Key | Type | Trigger Area | Effect Category |
|-----|------|--------------|-----------------|
| CRUSADE | Wonder | CityDoTurn + Build | Unit spawning (CRUSADER) |
| GREAT_ZIMBABWE | Wonder | CityDoTurn | Food / Growth automation |
| HELSINKI | Wonder | City conquest | Culture redistribution on conquest |
| ALAMO | Wonder | UnitKilled | Culture on own unit defeat |
| LASCAUX | Wonder | GreatPersonBorn | Culture increments |
| WORLD_BANK | Wonder | BeginPlayerTurn | Gold trickle scaling to treasury |
| TAIPEI_101 | Wonder | BuildingBuilt / Obsolete / Capture / Raze | AI Attitude shifts |
| CYRUS_CYLINDER | Wonder | BeginPlayerTurn | Great general XP (score scaled) |
| FA_MEN_SI | Wonder | UnitCreated / Spread fail | Missionary inspiration / forced spread |
| WEMBLEY | Wonder | EndPlayerTurn | Converts excess happiness → gold |
| PERGAMON | Wonder | CombatResult | GG points based on defeated unit XP |
| TSUKIJI | Wonder | BuildingBuilt / Obsolete / Capture / Raze | Seafood yields & bonus seeding |
| BIODOME | Wonder | CityDoTurn | Subdued animal spawning |
| NAZCA_LINES | Wonder | BuildingBuilt / TechAcquired (New Era) | Random yield/commerce/happy/health increments |
| THE_MOTHERLAND_CALLS | Wonder | onChangeWar | Emergency conscription & happiness |
| ISHTAR / MARCO_POLO | Wonder | BuildingBuilt | Establish contacts |
| GREAT_JAGUAR_TEMPLE | Wonder | CombatResult | Chance heal on kill |
| TOPKAPI_PALACE | Wonder | BeginPlayerTurn | Vassal gold/XP support |
| ZIZKOV_TELEVISION_TOWER | Wonder | BuildingBuilt | Map reveal negation for teams lacking Satellites |
| MACHU_PICCHU | Wonder | BuildingBuilt | Improvement on peak |
| MAGINOT_LINE | Wonder | BuildingBuilt | Bunker frontier reinforcement |
| ROUTE_66 | Wonder | BuildingBuilt | Highway to key domestic city |
| APPIAN_WAY | Wonder | BuildingBuilt | Networked paved road system |
| SILK_ROAD | Wonder | BuildingBuilt | Trade routes, silk bonus enhancement |
| GOLDEN_SPIKE | Wonder | BuildingBuilt | Rail lines radial expansion |
| FIELD_OF_THE_CLOTH_OF_GOLD | Wonder | BuildingBuilt | Diplomatic boosts |
| LOTUS_TEMPLE | Wonder | BuildingBuilt | Minimum attitude enforcement |
| CLEOPATRAS_NEEDLE | Wonder | BuildingBuilt | Free wonder building clones |
| NANITE_DEFUSER | Wonder | BuildingBuilt | Destroys all nukes |
| ARCOLOGY / SHIELDING | Building | CityRazed / CityLost | Arcology ruins improvement creation |
| CYRUS_TOMB | Wonder | UnitKilled | Great General resurrection |
| NEANDERTHAL_EMBASSY | Wonder | BuildingBuilt | Local culture buildings granted |

---

## 27. Utility and Debug Integration

- `DebugUtils` powers:
  - Unit spawning (PlaceObject / ctrl+shift+click).
  - Tech cheats (Shift+T).
  - Wonder movie playback (Shift+W).
  - Graphics updating and player switching (Ctrl+Shift+U/P/L).
  - Toggling Python debug vs DLL debug modes.
- Logging decisions based on `DebugUtils.bDebugMode`.

---

## 28. Popup Architecture and ID Strategy

- IDs < 1000 reserved by DLL.
- 9998–9999 reserved for WorldBuilder.
- Custom range allocation (1000–5555) used here for debug, WB, and naming.
- `OverrideEventApply` provides hook to substitute default apply functions when needed (currently remains empty).

---

## 29. Script Data Use Cases

- Units, cities, plots, players can store arbitrary strings via `setScriptData`.
- WorldBuilder script popups enable on-the-fly embedding of scenario logic for mod authors.

---

## 30. AI-Focused Enhancements

- Promotion redirection ensures AI prioritizes survival (respawn) and role-based hunting promotions.
- Attitude manipulation (TAIPEI_101, LOTUS_TEMPLE) influences diplomacy emergently.
- Wonder yields and cultural effects indirectly affect AI expansion viability (e.g., Great Zimbabwe growth automation).

---

## 31. Mod Architecture Integration

This file sits at the core of dynamic mod behavior:
- Bridges static XML-defined data with emergent scripted systems.
- Allows C2C to add complex multi-turn, conditionally-triggered behaviors without recompiling the DLL.
- Uses Python as a policy layer while leaving core combat/pathfinding to the DLL.

---

## 32. Opportunities for Refactoring (Observational)

| Theme | Suggestion |
|-------|------------|
| Repetition in Wonder Handling | Create a registry pattern with effect classes to avoid large conditional monoliths. |
| Error Handling | Wrap `getInfoTypeForString` with a helper that logs once per missing key. |
| Magic Numbers | Externalize percentages and random chance constants to a config file or XML tag extension. |
| Promotion Redirection | Move to a table-driven weighting system. |
| Performance | Cache repeated `GC.getInfoTypeForString` for frequently used constants (some done, some not). |
| Clarity | Encapsulate war loot, espionage theft, and respawn into helper functions. |
| `aWonderTuple` | Replace multi-parallel lists with a list of dicts or named tuples for readability. |

---

## 33. Exhaustive Function List (Alphabetical Quick Index)

(Each described above; included here for completeness.)

- `__init__`
- `__eventEditCityNameBegin`, `__eventEditCityNameApply`
- `__eventEditUnitNameBegin`, `__eventEditUnitNameApply`
- `__eventWBPlayerScriptPopupApply`
- `__eventWBCityScriptPopupApply`
- `__eventWBUnitScriptPopupApply`
- `__eventWBPlotScriptPopupApply`
- `__eventWBLandmarkPopupApply`
- `applyEvent`
- `beginEvent`
- `doDawnOfMan`
- `freePromotions`
- `gameStart`
- `onBeginGameTurn`
- `onBeginPlayerTurn`
- `onBuildingBuilt`
- `onChangeWar`
- `onCityAcquired`
- `onCityAcquiredAndKept`
- `onCityBuilt`
- `onCityDoTurn`
- `onCityLost`
- `onCityRazed`
- `onCityRename`
- `onCombatLogCalc`
- `onCombatLogHit`
- `onCombatResult`
- `onGameStart`
- `onGameUpdate`
- `onImprovementBuilt`
- `onInit`
- `onKbdEvent`
- `onLoadGame`
- `onModNetMessage`
- `onMouseEvent`
- `onNukeExplosion`
- `onProjectBuilt`
- `onReligionFounded`
- `onTechAcquired`
- `onUnitBuilt`
- `onUnitCreated`
- `onUnitKilled`
- `onUnitPromoted`
- `onUnitRename`
- `onUnitSpreadReligionAttempt`
- `onUnitUpgraded`
- `onVassalState`
- `onVictory`
- `onWindowActivation`

(Other commented-out handlers exist but are inactive.)

---

## 34. Conclusion

`CvEventManager.py` is a pivotal scripting nexus in Caveman2Cosmos, extending Civilization IV’s engine with a dense layer of bespoke behaviors: dynamic wonder effects, adaptive AI, economic and religious scripting, unit lifecycle transformations, cultural warfare, and deep integration with debug and WorldBuilder tools. Its architectural style (large conditional structures and multi-list synchronization) reflects iterative expansion over many mod versions. Any future evolution would benefit from modularization and data-driven effect registries, but its current form successfully centralizes the mod's emergent systemic behaviors.

