# Caveman2Cosmos – `ANewDawnSettings.py` Deep Technical Analysis

This document provides an exhaustive, line-by-line, system-level and gameplay-level analysis of the file:

`Assets/Python/Afforess/ANewDawnSettings.py`

It explains:
- What the file is and how it fits into the Caveman2Cosmos (C2C) mod architecture.
- Every constant, class, method, and free function.
- All imports (with file origins or external provenance).
- How its code affects in‑game behavior (mechanics, options, networking, UI propagation).
- Call flow, data flow, and network synchronization logic.
- Potential bugs, edge cases, style issues, and improvement suggestions.
- Relationships to XML (e.g. `RoMSettings.xml`) and the BUG option system.
- Multiplayer replication strategy.

No information intentionally omitted. Where repository context is incomplete (e.g. not all referenced files shown here), limitations are explicitly stated.

---

## 1. Purpose & Role in the Mod

`ANewDawnSettings.py` is the Python-side controller for exposing, initializing, and synchronizing a large bundle of customizable gameplay and interface options historically descended from the “Rise of Mankind: A New Dawn” (RoM:AND) branch and now embedded in Caveman2Cosmos. It acts as:

1. A bridge between UI / BUG option selections and the Civilization IV game core (via the `CvPythonExtensions` API).
2. A network propagator of mod-specific option state across clients in multiplayer sessions using custom ModNet messages with dynamically allocated event IDs.
3. An initialization/reset harness that reads persisted option values (via BUG’s option system) and pushes them into engine-level state (Game, Player, BuildInfo, defines, etc.).
4. A collection of “changedX” adapter functions likely referenced in XML-driven option bindings (`RoMSettings.xml`), triggered automatically when a value is altered via the BUG Options screen.

---

## 2. Imports & Their Origins

| Import Statement | Source File (Expected Path / Nature) | Purpose |
|------------------|---------------------------------------|---------|
| `from CvPythonExtensions import *` | External Civilization IV Python extension module (C++ exposed API; not a pure .py file in repo) | Provides `CyGlobalContext`, `CyMessageControl`, `ModderGameOptionTypes`, `ModderOptionTypes`, `CyPlayer`, `BuildInfo`, etc. |
| `import BugCore` | `Assets/Python/BUG/BugCore.py` (partial snippet obtained) | Access to the BUG mod option core (`BugCore.game`). |
| `import CvUtil` | Typically `Assets/Python/CvUtil.py` (not shown here but standard in Civ4 mods) | Utility functions; here specifically `getNewEventID()` is used to allocate unique network message IDs. |
| (Inside function) `import BugOptions` | `Assets/Python/BUG/BugOptions.py` (not pulled here) | Used for resetting option definitions. |
| (Inside function) `import BugGame` | Likely `Assets/Python/BUG/BugGame.py` | Provides `BugGame.ANewDawnSettings.AliveCivilization` option object for dynamic population. |

Limitations: Only a fragment of `BugCore.py` was available; other imported modules not inspected in this session but well-known from BUG/C2C architecture.

---

## 3. Global Objects and Aliases

```python
GC = CyGlobalContext()
ANewDawnOpt = BugCore.game.RoMSettings
```

- `GC` caches the global context for performance; used to fetch players, game, map, build infos, defines, etc.
- `ANewDawnOpt` is a BUG “Mod” object (mod ID: presumably `"RoMSettings"`) that exposes high-level getters/setters for AND/C2C configuration stored in BUG’s INI/cache system.

---

## 4. Dynamically Allocated Event IDs

```python
MODDEROPTION_EVENT_ID = CvUtil.getNewEventID()
MODDERGAMEOPTION_EVENT_ID = CvUtil.getNewEventID()
DIFFICULTY_EVENT_ID = CvUtil.getNewEventID()
COLOR_EVENT_ID = CvUtil.getNewEventID()
CANBUILD_EVENT_ID = CvUtil.getNewEventID()
```

Each ID is a custom network protocol integer used with `CyMessageControl().sendModNetMessage(...)` for multiplayer synchronization. They define separate channels:

| Constant | Semantic Use |
|----------|--------------|
| `MODDEROPTION_EVENT_ID` | Per-player (player‐scoped) “ModderOption” changes (options stored on `CyPlayer`). |
| `MODDERGAMEOPTION_EVENT_ID` | Global (game‐scoped) “ModderGameOption” changes (stored at `CyGame`). |
| `DIFFICULTY_EVENT_ID` | Changing a player’s handicap (difficulty) in-flight. |
| `COLOR_EVENT_ID` | Changing player color + forcing minimap recolor. |
| `CANBUILD_EVENT_ID` | Enabling/disabling specific worker build actions (terraforming, reforestation, tunnels, etc.). |

---

## 5. Class: `ANewDawnSettings`

### Constructor

```python
class ANewDawnSettings:
    def __init__(self, eventManager):
        eventManager.addEventHandler("OnLoad", self.onLoadGame)
        eventManager.addEventHandler("GameStart", self.onGameStart)
        eventManager.addEventHandler("ModNetMessage", self.onModNetMessage)
```

Registers callbacks into the central event manager (typical pattern for Civ4 Python event hooking). It ensures:

- On existing game load or new game start: option states from BUG are applied to engine state.
- On receipt of a ModNet message: dispatches to one of the specialized handlers.

### `onLoadGame` / `onGameStart`

Both call `self.optionUpdate()`.

### `optionUpdate()`

```python
def optionUpdate(self):
    if ANewDawnOpt.isRoMReset():
        resetOptions()
    else:
        setXMLOptionsfromIniFile()
```

- `ANewDawnOpt.isRoMReset()` is an INI-driven boolean toggle instructing the system to restore defaults.
- `resetOptions()` resets every option definition to default then pushes them to game (calls `setXMLOptionsfromIniFile()` internally).
- `setXMLOptionsfromIniFile()` is the bulk initializer that iteratively calls every `changedX` function with current persisted or default values.

### `onModNetMessage(self, argsList)`

```python
protocol, data1, data2, data3, data4 = argsList
```

Dispatch logic:

1. `protocol == MODDEROPTION_EVENT_ID`
   - `data1`: player ID, `data2`: enum value for a `ModderOptionTypes`, `data3`: new value.
   - Applies via `pPlayer.setModderOption(data2, data3)`.

2. `protocol == MODDERGAMEOPTION_EVENT_ID`
   - `data2` determines which `ModderGameOptionTypes` is being set.
   - Each `elif` sets corresponding property on `ANewDawnOpt` (the BUG cache) for local reflection and uses dedicated setter names like `setDefenderWithdraw`, `setMaxUnitsPerTile`, etc.
   - This block ensures local UI/state mirrors network-driven authoritative value.

3. `protocol == DIFFICULTY_EVENT_ID`
   - Sets handicap: `pPlayer.setHandicap(data2, True)`; second arg likely triggers recalculation.

4. `protocol == COLOR_EVENT_ID`
   - Sets player color and calls `GC.getMap().updateMinimapColor()` to refresh minimap palette.

5. `protocol == CANBUILD_EVENT_ID`
   - Uses `GC.getBuildInfo(data2).setDisabled(data3)` to toggle availability of a worker build (terraforming, forest/jungle planting, tunnels). (Important: direct mutation of runtime build info object affects all players.)

---

## 6. Free Functions (Option Change Handlers)

These functions implement the pattern:

- Update C++ game state (`CyGame`, `CyPlayer`, `BuildInfo`, or global define).
- Send a ModNet message so other clients replicate the change.
- Some adjust indices (subtracting 1) because UI lists are 1-based but enumerations are 0-based.

All are intended to be bound in XML (e.g. `RoMSettings.xml`) as callbacks when a BUG option changes.

Below is a grouped explanation.

### 6.1 Reset / Bulk Initialization Logic

#### `changedRoMReset(option, value)`
Triggers full reset by calling `resetOptions()` and returns `True` to signal the option system acceptance.

#### `resetOptions()`
1. Imports `BugOptions`.
2. Iterates through all options in the `"RoMSettings"` namespace and calls `resetValue()` on each.
3. Calls `setXMLOptionsfromIniFile()` to push defaults into game.
4. Sets `ANewDawnOpt.setRoMReset(False)` to clear the reset flag.

#### `setXMLOptionsfromIniFile()`
Sequentially invokes every `changedX` function, pulling current persisted state from `ANewDawnOpt`; thus it is the authoritative runtime initializer. Also sets UI-facing placeholders:

```python
ANewDawnOpt.setPlayerColor(0)
ANewDawnOpt.setCurrentDifficulty(0)
```

These likely reset UI selection widgets (0 meaning “No selection” in BUG control lists) so they don’t spam network messages until user chooses a value.

### 6.2 Combat & Unit Density Options

| Function | Effect |
|----------|--------|
| `changedDefenderWithdraw` | Sets withdrawal behavior (allow defenders to withdraw—custom modder game rule). |
| `changedMaxUnitsPerTile` | Sets a soft or hard cap of units per plot (affects stacking rules). |
| `changedMaxBombardDefense` | Adjusts cap for bombard defense percentages (limits how fortified a city can become). |
| `changedBattlefieldPromotions` | Enables promotions granted mid-battle contextually. |
| `changedImprovedXP` | Toggles enhanced XP acquisition system. |
| `changedTerrainDamage` | Toggles per-tile damage system (hazardous terrains). |

### 6.3 Difficulty / Flexible Difficulty System

These revolve around dynamic difficulty scaling:

| Function | Mechanic |
|----------|----------|
| `changedEnableFlexibleDifficulty` | Master toggle for flexible difficulty for the human player (per-player ModderOption). |
| `changedFlexibleDifficultyTurnIncrements` | Turn interval at which difficulty is evaluated/adjusted for human. |
| `changedFlexibleDifficultyAITurnIncrements` | Same concept for AI (global). |
| `changedFlexibleDifficultyMinimumDiff` / `MaximumDiff` | Min/max difficulty bounds for human scaling (value-1 index correction). |
| `changedFlexibleDifficultyAIMinimumDiff` / `AIMaximumDiff` | Bounds for AI scaling (global). |
| `changedFlexibleDifficultyMinRank` / `MaxRank` | Probably rank thresholds (score rank or power rank) below/above which difficulty shifts. |
| `changedFlexibleDifficultyAI` | Toggles whether AI uses flexible difficulty at all. |
| `changedFlexibleDifficultyAITurnIncrements` | Already listed; ensures dynamic reevaluation cadence. |

Network separation: Player-specific values sent via `MODDEROPTION_EVENT_ID`; global via `MODDERGAMEOPTION_EVENT_ID`.

### 6.4 Resource & Economy Systems

| Function | Effect |
|----------|--------|
| `changedDepletionMod` | Controls resource depletion mechanics modifier (on/off or scaled). |
| `changedGreaterGreatFarmer` | Enables enhanced effects or yields from Great Farmer unit. |
| `changedWarPrizes` | Uses `GC.setDefineINT("WAR_PRIZES", int(value))` to set a global integer define controlling whether (or how strongly) war spoils are active. (This does NOT send a network message; potential desync risk if run only on one client—see Issues.) |

### 6.5 Diplomacy & Sociopolitical Systems

| Function | Effect |
|----------|--------|
| `changedRealisiticDiplomacy` | Toggles a more complex diplomacy ruleset. (Typo “Realisitic” mirrored in code and likely in XML.) |
| `changedShowRevCivics` | Toggles display of Revolution (Revolutions mod component) civic effects. |
| `changedReligionDecay` | Activates religious presence decay over time. |
| `changedMultipleReligionSpread` | Allows multiple concurrent religion spread actions. |
| `changedNoAutoCorporationFounding` | Prevents corporations from auto-founding. |
| `changedMercyRule` | Enables rules to end runaway games early (e.g., concession triggers). |
| `changedHistoricalAccurateCalendar` | Switches chronological progression style. |
| `changedStarsigns` | Possibly affects astrology-based randomization events or bonuses. |

### 6.6 Map / Terrain Manipulation

| Function | Effect |
|----------|--------|
| `changedCanNotClaimOcean` | Restricts cultural claiming of ocean tiles early (or at all). |
| `changedAllowTerraforming` | Toggles terraforming builds: GRASS, PLAINS, TUNDRA conversions. Sends three `CANBUILD_EVENT_ID` messages with `not value` (inverting to match BuildInfo.disabled flag). |
| `changedReforestation` | Toggles forest regeneration and jungle planting builds. |
| `changedSeaTunnels` | Toggles ability to build tunnels under sea (subterranean transit). |

### 6.7 Air & Mobility

| Function | Effect |
|----------|--------|
| `changedBetterAirInterception` | Improves interception logic success probabilities. |
| `changedMaxRebaseRange` | Adjusts maximum air unit relocation (“rebase”) distance. |

### 6.8 City Placement & Growth

| Function | Effect |
|----------|--------|
| `changedMinCityDistance` | Sets enforced minimum city spacing (global rule). |

### 6.9 Interface / UX Behavior

| Function | Effect |
|----------|--------|
| `changedUseLandmarkNames` | Allows using custom names for map features / signs. |
| `changedHideUnavailableBuilds` | Hides worker build buttons that cannot currently be performed. |
| `changedIgnoreDisabledBuildingAlerts` | Suppresses alerts about disabled buildings. |
| `changedHideReplacedBuildings` | Hides buildings replaced by newer variants in UI lists. |
| `changedPlayerColor` | Broadcasts change in chosen player color (1-based UI index converted to 0-based; skips if <0). |
| `changedCurrentDifficulty` | Broadcasts a difficulty change if UI selection > 0; subtracts 1 to map to engine enum. |
| `updateAliveCivsOption` | Dynamically populates a BUG option listing alive human civ short names (for display or selection). Potential bug: uses `sort(descs)` instead of `descs.sort()` or `sorted(descs)`.

### 6.10 Infrastructure & Improvements

| Function | Effect |
|----------|--------|
| `changedInfrastructureIgnoresImprovements` | Player-level toggle—likely UI or calculation logic where infrastructure categories ignore prerequisites or stacking rules. |

---

## 7. Multiplayer Synchronization Strategy

Pattern:

1. Local change handler is called (either at initialization or user interaction).
2. It immediately sets the authoritative state on either:
   - `GC.getGame().setModderGameOption(...)` (global)
   - `GC.getActivePlayer().setModderOption(...)` (player)
   - Direct object mutation (e.g. `GC.getBuildInfo(...).setDisabled(...)`)
   - Global define (`GC.setDefineINT`)
3. It sends a ModNet message with structure:
   ```
   CyMessageControl().sendModNetMessage(protocolID, activePlayerID, arg2, arg3, 0)
   ```
4. `onModNetMessage` receives on all clients (including originating client—idempotent) and re-applies via BUG object setters or direct setters, ensuring BEHAVIOR + BUG-UI are aligned.

Special Cases:
- Some handlers (e.g. `changedWarPrizes`) do NOT send a network message. This might rely on all clients executing the same Python path deterministically (safe if triggered only via UI accessible to host or before MP sync divergence) but is a potential desync surface if changed mid-game by only one client.

---

## 8. Index Adjustments and UI Offsets

Several functions subtract 1 from incoming values:
- Difficulties (`changedFlexibleDifficultyMinimumDiff`, etc.)
- Player color (`changedPlayerColor`) computes `iColor = value - 1`
- Current difficulty (`changedCurrentDifficulty` sends `value - 1`)

Rationale: BUG option UI often uses 1-based indexing to reserve 0 for “(None)” or placeholder display.

---

## 9. Data Flow & Call Graph (Conceptual)

```
[Game Startup or Load]
        |
        v
 ANewDawnSettings.optionUpdate()
        |
        +--> if reset flag set -> resetOptions()
        |          |
        |          +--> BugOptions.getOptions("RoMSettings").options reset
        |          +--> setXMLOptionsfromIniFile()
        |
        +--> else setXMLOptionsfromIniFile()
                    |
                    +--> For each feature:
                           changedX(ANewDawnOpt, ANewDawnOpt.get/isX())
                                  |
                                  +--> set via CyGame/CyPlayer/BuildInfo/Define
                                  +--> sendModNetMessage(...)
```

Network echo:

```
[Remote Client]
    onModNetMessage(protocol, data1..data4)
        |
        +--> Dispatch branch
                 |
                 +--> Update target (Player/Game/Map/BuildInfo)
                 +--> (If ModderGameOption) also update ANewDawnOpt.* setter (mirrors UI state)
```

---

## 10. Potential Issues / Bugs / Technical Debt

| Category | Description | Impact | Suggested Fix |
|----------|-------------|--------|---------------|
| List Sorting | `sort(descs)` in `updateAliveCivsOption()` is incorrect in plain Python 2/3 unless `sort` is injected into globals. | Runtime error or no sort. | Use `descs.sort()` or `descs = sorted(descs)`. |
| Typo | `MODDERGAMEOPTION_BETTER_INTERCETION` (spelling) once established in enums is hard to change; still, user-facing strings may differ. | Cosmetic/inconsistency. | Ensure UI tooltip uses correct spelling; leave enum for backward compatibility. |
| Typo | Function `changedRealisiticDiplomacy` (misspelling) and corresponding setter `setRealisiticDiplomacy`. | Code readability. | Mirror a correctly spelled alias while retaining legacy. |
| Missing Net Sync | `changedWarPrizes` sets a define but does not broadcast a message. If changed mid-game, remote clients may disagree. | Potential OOS in logic referencing define. | Add ModNet message or ensure only applied pre-game. |
| Direct BuildInfo Mutation | `setDisabled()` on `BuildInfo` objects toggled per network message. Assumes thread-safety and global uniformity. | Risk if multiple toggles race. | Centralize state and re-derive on refresh or add validation. |
| Redundancy | Some `changedX` functions are invoked both at init and again via network echo. | Minor performance overhead. | Acceptable; idempotent. |
| Lack of Guard | `GC.getPlayer(data1)` calls without validating `data1` range or alive status. | If malformed packet occurs, potential exception or undefined state. | Add sanity checks. |
| Pattern Duplication | Many similarly structured `changedX` functions. | Maintenance overhead. | Consider meta-table mapping option IDs to (setter, scope, transform). |
| Hardcoded Builds | Terraform / Reforestation / Tunnel build names are literal strings. | Fragility if XML names change. | Centralize constants or derive from a tagged XML class. |
| Print Statement | `print "Initializing A New Dawn Settings"` Python 2 syntax. | Python 3 migration blocker. | Replace with function `print()` or BugUtil logging. |

---

## 11. Gameplay Impact Summary (Grouped)

| Domain | Options Influenced |
|--------|--------------------|
| Military Tactics | Defender withdraw, battlefield promotions, improved XP, air interception, max bombard defense. |
| Strategic Density | Max units per tile. |
| Difficulty Dynamics | Flexible difficulty ranges, increments, min/max rank gating, AI adoption. |
| Religion & Culture | Religion decay, multiple spread, realistic diplomacy, mercy rule, historical calendar. |
| Economy & Resources | Resource depletion, war prizes, Great Farmer enhancements, corporation founding restriction. |
| Terrain & Environment | Terraforming builds, reforestation, sea tunnels, terrain damage, claiming ocean. |
| City Planning | Minimum city distance. |
| Air Mobility | Rebase range. |
| UI / Quality of Life | Hide replaced buildings, hide unavailable builds, ignore disabled alerts, show rev civics, landmark names, dynamic alive civ listing, player color. |
| Infrastructure Logic | Infrastructure ignores improvements (likely a building/upgrade evaluation tweak). |

Collectively, this file centralizes a broad swath of rules toggles—many of which meaningfully alter pacing, difficulty elasticity, expansion shape, logistical constraints, and informational clarity.

---

## 12. Enumerations & External APIs (Implied)

- `ModderGameOptionTypes` & `ModderOptionTypes`: Enumerations exposed by the C++ DLL (C2C custom extended enumerations).
- `CyMessageControl().sendModNetMessage(protocol, p1, p2, p3, p4)`: Civ4 network API (p1–p4 are ints). Protocol chosen from newly assigned event IDs.
- `CyGlobalContext()` methods used:
  - `getGame()`
  - `getPlayer(iPlayer)`
  - `getMap()`
  - `getMAX_PC_PLAYERS()`
  - `getCivilizationInfo(idx)`
  - `getInfoTypeForString("BUILD_...")`
  - `getBuildInfo(buildID)`
  - `setDefineINT(key, value)`
- Player methods: `setModderOption(enum, value)`, `setHandicap(handicapEnum, recalcFlag)`, `setColor(colorEnum)`.
- Game methods: `setModderGameOption(enum, value)`.
- BuildInfo: `setDisabled(bool)`.

---

## 13. Interaction with BUG / XML

- BUG option definitions (in `RoMSettings.xml`, not shown) specify:
  - Option IDs.
  - Callback names matching the `changedX` function identifiers.
  - Data type (bool/int/list).
- On UI change, BUG calls the associated function with `(optionObject, newValue)`.
- This file ensures two-way sync:
  - From INI (initial load) to engine (`setXMLOptionsfromIniFile()`).
  - From network (remote change) to local BUG option mirror (via `ANewDawnOpt.set...` accessor in `onModNetMessage`).
- The presence of `ANewDawnOpt.setX()` calls in `onModNetMessage` ensures that the BUG options screen stays visually consistent if a host (or another authorized peer) changes settings during a multiplayer session.

---

## 14. Security / Integrity Considerations

- No validation of remote message provenance: any client sending a ModNet message with these event IDs could (if not restricted elsewhere in engine) toggle core rule behaviors—assumes trust or engine-level gating.
- Without whitelisting which side can alter global rules mid-game, potential for griefing in open MP sessions.

---

## 15. Performance Considerations

- Initialization enumerates ~40+ options in sequence—minor cost (single-digit milliseconds).
- Network messages triggered at init in MP will replicate those to all clients; potential small burst at game start.
- Repeated toggles cause direct changes rather than batching—acceptable due to low frequency.

---

## 16. Suggested Refactor (Conceptual Example)

A data-driven mapping to reduce boilerplate:

```python
MODDER_GAME_OPTION_MAP = {
    ModderGameOptionTypes.MODDERGAMEOPTION_DEFENDER_WITHDRAW: ("setDefenderWithdraw", ANewDawnOpt.isDefenderWithdraw),
    ...
}

def applyGameOptionsFromANewDawn():
    for enum, (setterName, getter) in MODDER_GAME_OPTION_MAP.items():
        value = getter()
        getattr(ANewDawnOpt, setterName)(value)
        CyMessageControl().sendModNetMessage(MODDERGAMEOPTION_EVENT_ID, GC.getGame().getActivePlayer(), int(enum), int(value), 0)
```

Would reduce duplication and risk of drift when adding new options.

---

## 17. Edge Cases

| Scenario | Behavior |
|----------|----------|
| Player choosing “0” in color/difficulty UI | Code discards (treats as no action). |
| Reset flag set during game | All options revert to defaults and broadcast—could abruptly shift ongoing game meta. |
| Multiplayer late join (observer or replacement player) | Depends on whether option state is fully serialized in save + applied on load; this file only auto-applies on OnLoad/GameStart, so join-in-progress must rely on save’s serialized modder options (engine responsibility). |
| Missing Build Type Strings | `getInfoTypeForString` returning -1 would produce invalid build ID and potentially raise or no-op (depends on internal safety). |

---

## 18. Reliability of This Analysis

- All visible behaviors directly derived from the provided file.
- External referenced modules (`BugCore`, `BugOptions`, `BugGame`, `CvUtil`, Civ4 DLL APIs) inferred from standard Civ4 modding practices.
- Partial context: Only a snippet of `BugCore.py` was directly viewed; other import bodies not re-inspected here due to constraints—behaviors of those modules assumed canonical.

---

## 19. Summary

`ANewDawnSettings.py` is a pivotal configuration orchestrator for Caveman2Cosmos, tightly coupling BUG option persistence with real-time rule toggling and multiplayer synchronization across a diverse set of gameplay systems (combat, economy, diplomacy, environment, UI quality-of-life, dynamic difficulty). Its structure is intentionally flat and repetitive to align with BUG’s declarative XML callback scheme. While functionally robust, it contains minor maintainability and correctness issues (typos, potential unsent network update, a suspicious list sort call) that could be modernized through data-driven refactoring and error handling improvements.

---

## 20. Quick Reference Table of `changedX` Functions

| Function | Scope | Network? | Core Effect (Abbrev.) |
|----------|-------|----------|------------------------|
| changedDefenderWithdraw | Game | Yes | Toggle defender withdrawal rule. |
| changedMaxUnitsPerTile | Game | Yes | Set max stacking per tile. |
| changedFlexibleDifficultyTurnIncrements | Player | Yes | Human flex diff interval. |
| changedFlexibleDifficultyAITurnIncrements | Game | Yes | AI flex diff interval. |
| changedMaxBombardDefense | Game | Yes | Cap bombard defense. |
| changedMinCityDistance | Game | Yes | Set min city spacing. |
| changedCanNotClaimOcean | Game | Yes | Restrict ocean culture claim. |
| changedNoFriendlyPillaging | Player | Yes | Prevent pillaging own/friendly. |
| changedEnableFlexibleDifficulty | Player | Yes | Toggle flex diff system. |
| changedFlexibleDifficultyMinimumDiff | Player | Yes | Human min difficulty. |
| changedFlexibleDifficultyMaximumDiff | Player | Yes | Human max difficulty. |
| changedFlexibleDifficultyAIMinimumDiff | Game | Yes | AI min difficulty. |
| changedFlexibleDifficultyAIMaximumDiff | Game | Yes | AI max difficulty. |
| changedFlexibleDifficultyMinRank | Player | Yes | Min rank threshold. |
| changedFlexibleDifficultyMaxRank | Player | Yes | Max rank threshold. |
| changedDepletionMod | Game | Yes | Resource depletion. |
| changedGreaterGreatFarmer | Game | Yes | Enhanced Great Farmer. |
| changedBetterAirInterception | Game | Yes | Improved interception. |
| changedMaxRebaseRange | Game | Yes | Air rebase range. |
| changedMercyRule | Game | Yes | Mercy rule system. |
| changedRealisiticDiplomacy | Game | Yes | Realistic diplomacy model. |
| changedShowRevCivics | Player | Yes | Show revolution civic effects. |
| changedBattlefieldPromotions | Game | Yes | Mid-combat promotions. |
| changedStarsigns | Game | Yes | Starsign system. |
| changedHideReplacedBuildings | Player | Yes | Hide superseded buildings. |
| changedImprovedXP | Game | Yes | Enhanced XP rules. |
| changedPlayerColor | Player | Yes | Player color + minimap update. |
| changedUseLandmarkNames | Player | Yes | Landmark naming. |
| changedHideUnavailableBuilds | Player | Yes | Hide build buttons. |
| changedIgnoreDisabledBuildingAlerts | Player | Yes | Suppress disabled alerts. |
| changedReligionDecay | Game | Yes | Religion presence decay. |
| changedMultipleReligionSpread | Game | Yes | Multiple spread concurrency. |
| changedTerrainDamage | Game | Yes | Hazard tile damage. |
| changedAllowTerraforming | BuildInfo (Global) | Yes (3 msg) | Toggle terraforming build actions. |
| changedReforestation | BuildInfo (Global) | Yes (2 msg) | Toggle forest/jungle planting. |
| changedSeaTunnels | BuildInfo (Global) | Yes (1 msg) | Toggle tunnel building. |
| changedNoAutoCorporationFounding | Game | Yes | Disable auto corp founding. |
| changedWarPrizes | Define (Global) | No | Set WAR_PRIZES define. |
| changedFlexibleDifficultyAI | Game | Yes | AI uses flex difficulty. |
| changedHistoricalAccurateCalendar | Game | Yes | Historical calendar. |
| changedInfrastructureIgnoresImprovements | Player | Yes | Infrastructure rule tweak. |
| changedCurrentDifficulty | Player | Yes | Set player difficulty (handicap). |

---

## 21. Final Notes

This file is foundational to the configurability ethos of C2C. Its correctness and clarity directly influence player experience continuity (especially across sessions and in MP). Addressing the minor issues listed would improve robustness and forward compatibility.

