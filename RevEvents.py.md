# Caveman2Cosmos Revolution System: `RevEvents.py` Deep-Dive Analysis

This document exhaustively analyzes the provided `RevEvents.py` file from the Caveman2Cosmos (C2C) repository (commit `ab2022fee24c7f5e89e4d07d85076a682a69d413`) and its interactions with the Revolution subsystem.  
It explains:
- What the file is and does.
- Its role in gameplay.
- How each global, function, logical block, and mechanic works.
- Cross‑module relationships.
- Event hooks and in‑game effects.
- Data mutation paths.
- Identified potential bugs / risks / edge cases.

Because this explanation must be comprehensive “without missing any information,” every construct in the file is addressed.  
Where the file references external modules whose contents were not fully retrieved (notably `RevUtils.py`), their roles are inferred from context and established Civilization IV modding patterns; these gaps are explicitly noted.

---

## 1. Purpose of `RevEvents.py`

`RevEvents.py` is the core event dispatcher and handler implementation for the Revolution subsystem in C2C (an evolution of the original RevolutionDCM / RevDCM systems). It:

- Registers and responds to game-level, player-level, city-level, diplomatic, religious, and building events.
- Adjusts “Revolution Index” values (a stability / unrest metric per city).
- Manages transitions between rebellion, stabilization, assimilation, and collapse states.
- Implements assimilation offers for weak / breakaway / separatist AI factions.
- Grants contextual bonuses to rebel factions capturing cities tied to their revolt identity.
- Modulates war/peace consequences (e.g., suppression effects after peace or player death).
- Injects small “temporary revolt” disturbances (mini civil unrest) if option enabled.
- Updates AI attitude over time (gradual decay/rebalancing).
- Cleans up “floating rebellions” (homeless rebel civs without cities).

This file is an operational layer—the *mechanics executor*—interfacing:
- The game engine via `CvPythonExtensions` (Civ IV DLL API).
- State persistence via `RevData.py`.
- Constant configuration via `RevDefs.py`.
- Utility logic via `RevUtils.py`.
- Player-configurable Revolution options (via `RevOpt` object passed into `init`).

---

## 2. Imported Modules and Their Roles

| Import | Source File (Path) | Purpose in This Script | Referenced Functions / Attributes |
|--------|--------------------|------------------------|------------------------------------|
| `from CvPythonExtensions import *` | (Civ4 Python API, DLL binding) | Access to core game objects (`CyGlobalContext`, `CyGame`, `CyPlayer`, `CyCity`, teams, enums). | `CyGlobalContext()`, `CyTranslator()`, `CyCamera()`, `CyPopup`, enums like `UnitAITypes`, `ColorTypes`, `InterfaceMessageTypes`, etc. |
| `import CvUtil` | `Assets/Python/CvUtil.py` | UI helper utilities (messaging) | `CvUtil.sendMessage` |
| `import math` | Standard library | Mathematical operations | `math.floor` |
| `import RevDefs` | `Assets/Python/Revolution/RevDefs.py` (retrieved) | Revolution constants, popup IDs, default data templates | `revInstigatorThreshold`, `alwaysViolentThreshold`, `revIdxHistKeyList`, `initRevIdxHistory()`, popup identifiers (`assimilationPopup`) |
| `import RevData` | `Assets/Python/Revolution/RevData.py` (retrieved) | Persistent per-city / per-player Revolution state wrappers | `initCity`, `getCityVal`, `setCityVal`, `updateCityVal`, `revObjectGetVal`, etc. |
| `import RevUtils` | `Assets/Python/Revolution/RevUtils.py` (NOT fetched in this session) | Utility computations supporting revolution logic | Inferred: `getGameSpeedMod()`, `getHandoverUnitTypes()`, `giveCityCulture()`, `computeWarOdds()`. |

### Note on `RevUtils.py`
Not provided here; based on usage:
- `getGameSpeedMod()` – scales timing / counters.
- `getHandoverUnitTypes(city)` – likely returns unit type IDs for defender, worker, counter, attacker.
- `giveCityCulture(city, playerID, cityAmount, plotAmount)` – assigns culture to city and its tile.
- `computeWarOdds(attackerPlayer, defenderPlayer, area, bNaval?, bIncludePower?, bWeightDistance?)` – returns `[iOdds, attackerTeam, defenderTeam]`.
These functions are *crucial* for dynamic balancing (culture boosts, rebel empowerment, war reaction logic).

---

## 3. Global Objects and Configuration Variables

Declared near top:
- `GC = CyGlobalContext()`
- `GAME = GC.getGame()`
- `TRNSLTR = CyTranslator()`
- `RevOpt = None` – Revolution options handler passed via `init`.
- `noAssimilateList = []` – Player IDs whose assimilation offers were rejected permanently (“Never” selection).
- Tunable modifiers (pulled from `RevOpt` at runtime):
  - `revCultureModifier`
  - `cityLostModifier`
  - `cityAcquiredModifier`
  - `acquiredTurns`
- Behavioral toggles (from options):
  - `endWarsOnDeath`
  - `allowAssimilation`
  - `bSmallRevolts`
  - `centerPopups`
- Debug:
  - `LOG_DEBUG`
- Runtime caches:
  - `customEM` – Custom Event Manager (probably an extended handler system wrapping Civ4’s event hooks).
  - `MAX_PC_PLAYERS`, `MAX_PC_TEAMS` – cached for iteration loops (avoids repeated API calls).

These globals are mutated during `init()` and used by virtually all handlers.

---

## 4. Initialization and Event Registration

### `init(newCustomEM, RevOptHandle)`
Responsibilities:
- Binds Revolution options handle (`RevOpt`).
- Obtains global max players/teams.
- Reads mod configuration:
  - `revCultureModifier = RevOpt.getRevCultureModifier()`
  - `cityLostModifier = RevOpt.getCityLostModifier()`
  - `cityAcquiredModifier = RevOpt.getCityAcquiredModifier()`
  - `acquiredTurns = RevOpt.getAcquiredTurns()`
  - `endWarsOnDeath = RevOpt.isEndWarsOnDeath()`
  - `allowAssimilation = RevOpt.isAllowAssimilation()`
  - `bSmallRevolts = RevOpt.isAllowSmallBarbRevs()`
  - `centerPopups = RevOpt.isCenterPopups()`
  - Debug mode: `LOG_DEBUG = RevOpt.isRevDebugMode()`
- Registers event callbacks via `customEM.addEventHandler` for:
  - Turn: `EndGameTurn`, `EndPlayerTurn`
  - Diplomacy: `setPlayerAlive`, `changeWar`
  - Religion: `religionFounded`
  - City lifecycle: `cityBuilt`, `cityAcquired`, `cityLost`, `buildingBuilt`
- Sets popup handler for assimilation:  
  `customEM.setPopupHandler(RevDefs.assimilationPopup, ["assimilationPopup", assimilateHandler, blankHandler])`

### `removeEventHandlers()`
Unregisters the handlers and restores popup assimilation handler to a no-op.

### Design Implication
Allows dynamic enabling/disabling (e.g., toggling Revolution system mid-game or during modular reloads).

---

## 5. Utility / Dummy Handler

- `blankHandler(playerID, netUserData, popupReturn)` – no-op function used as placeholder for popups not requiring both handlers.

---

## 6. Turn-Based Event Handlers

### 6.1 `onEndGameTurn(argsList)`
Sequence:

1. Every N turns (scaled by game speed):  
   `if GAME.getGameTurn() % int(max(1, RevUtils.getGameSpeedMod()) * 10) == 0:`  
   → Calls `updateAttitudeExtras()` (gradual AI attitude decay / normalization).
   - Prevents modulo zero via `max(1, ...)`.

2. Cleans up stranded rebels: `removeFloatingRebellions()`.

3. Assimilation logic if enabled: `checkForAssimilation()` (AI-driven absorption of minor/rebel civs).

4. Iterates through all players; for those flagged `isRebel()`:
   - Checks if they should stop being rebel:
     - No active wars: `not GC.getTeam(playerI.getTeam()).isAtWar(False)`
     - Not rebel against any team: `not GC.getTeam(playerI.getTeam()).countRebelAgainst()`
     - Growth/stability threshold: more than 3 cities & capital owned > 15 turns.
     - Alt condition: any city + capital owned > 30 turns.
   - Else logs rebel status and lists target teams they are in revolt against.

Gameplay Impact:
- This governs the lifecycle of splinter factions. Rebels “graduate” back into normal civ status once conditions stabilize.

### 6.2 `onEndPlayerTurn(argsList)`
Arguments: `(iGameTurn, iPlayer)`

Purpose:
- After a player finishes turn, finds next alive player and:
  - Records their civic set via `recordCivics(CyPlayer)` (for later change detection / possibly revolt triggers).
  - Optionally triggers `doSmallRevolts()` if minor revolt feature enabled.

Logic Edge:
- Special-cases barbarian player to determine iteration bounds.

Gameplay Effect:
- Ensures up-to-date civic tracking.
- Injects small unrest episodes (minor disorder) for flavor and pressure.

---

## 7. Diplomacy & Player Lifecycle Events

### 7.1 `onSetPlayerAlive(argsList)`
Triggered when a player's alive state changes (death event of interest):

Flow:
- If second argument (`alive` flag) is not `False`, returns (only process death).
- Logs death statistics (lost cities, founded first city).

Revolution Suppression After Killing Rebels:
- Scans *all* living players’ cities:
  - If a city has `RevolutionCiv == dead civ type` and `RevolutionTurn > 0`, and if the dead player was at war with city owner:
    - Applies a scale of Revolution Index reductions depending on:
      - Whether the city was still “active” (reinforcement counter high) vs. dormant.
      - Local vs. national index values (`localIdx`, `revIdx`).
      - Number of prior revolts (`revCnt`).
    - Reduces rev index proportionally (`changeRevIdx = -revIdx * iDividend / 100`), bounded by `AlwaysViolentThreshold`.
    - Resets occupation/reinforcement counters.
    - Logs outcome.

Motherland / Reincarnation Logic:
- If player death occurred before ever founding “first city” flag is set but they had agriculture history → retroactively set `FoundedFirstCity` to avoid inconsistent reincarnation state.

Peace Cleanup:
- If `endWarsOnDeath` and team is single-member (or team dead), makes peace with all major civs.

Minor Civ Cleanup:
- If minor civ, clears `isMinorCiv` on death (prevents residual flags).

State Reset:
- Clears `isRebel()` flag.
- If human and active, attempts to put them into AI autopilot (maybe to prevent immediate game over UI confusion).

Gameplay Impact:
- Killing rebels can pacify other simmering rebel-aligned cities.
- Reduces cascading instability after suppressing a revolt.

### 7.2 `onChangeWar(argsList)`
Triggered when war state changes; only processes PEACE (first arg is `False`):

Inputs: `(bWar, iTeam, iRivalTeam)` – here `bWar == False` means war ended.

Two passes:
1. For cities owned by `iTeam` recently rebelling for a civ now at peace → reduce Revolution Index (similar logic as suppression; lowering tension).
2. Mirror for `iRivalTeam`.

Also clears `rebelAgainst` flags on teams after peace.

Gameplay Impact:
- Encourages peaceful settlement lowering future revolt risk.
- War termination acts as a de-escalation mechanic.

---

## 8. City Lifecycle Events

### 8.1 `onCityBuilt(argsList)`
Initializes Revolution data for new city (`RevData.initCity(city)`).
Sets initial `RevolutionIndex` baseline:
- If NPC (non-playable civ): 40% of Always Violent Threshold.
- Else:
  - Off-continent from capital: 35% of Instigate Threshold.
  - Same area: 25% of Instigate Threshold.
Sets average to same initial value.

If player recently revolted (`RevolutionTurn` exists), has <4 cities, and was recent (<25 turns), auto-adds their state religion to the new city (rebel cohesion).

Gameplay Impact:
- Frontier / non-core cities start with higher instability potential.
- Rebel factions solidify identity via religion seeding.

### 8.2 `onCityAcquired(argsList)`
Sequence:
1. `checkRebelBonuses()` – Handles bonuses for rebels recapturing culturally-aligned cities, culture transfers, unit spawns, golden age triggers.
2. `updateRevolutionIndices()` – Applies systemic Revolution Index deltas to acquiring civ.
3. Re-initializes city script data while preserving `RevolutionCiv`.
4. Sets `RevolutionCounter` based on occupation timer (fresh tension metric).

### 8.3 `checkRebelBonuses(argsList)`
Input tuple: `(iOwnerOld, iOwnerNew, pCity, bConquest, bTrade, bAutoRaze)`

Key Branches:
- Barbarian capture with revolt state: logs special case (commented-out placeholder logic suggests planned nuance).
- If new owner civ = city’s `RevolutionCiv`:
  - Distinguishes active rebellion (reinforcement counter > 0 OR net unhappiness) vs. legacy identity.
  - For active rebel capture:
    - Messaging to both players.
    - Gold reward scaled with population (bounded).
    - Culture injection (`RevUtils.giveCityCulture`).
    - Unit spawns (defender, counter, worker, attacker) depending on population, relative power, first-city bonus, island scenarios (naval unit heuristic).
    - Reduced occupation time.
    - Temporary happiness (`RevSuccessTimer`).
    - Possible Golden Age if early-phase success conditions met.
  - For passive legacy claim:
    - Reduced occupation; smaller culture grant.
- If not considered a rebel (even if same civ type):
  - Half-strength culture boost.
  - Soften occupation penalty.

Injury Application:
- Newly spawned units for rebels are partially damaged (20–40) to prevent overwhelming snowball.

Gameplay Impact:
- Rewards coherent rebel momentum.
- Encourages sustained war if rebels perform well.
- Causes dynamic territorial resets with accelerated stabilization for identity-aligned captures.

### 8.4 `updateRevolutionIndices(argsList)`
Computes:
- `newRevIdx` (fresh base index for the acquired city).
- `changeRevIdx` (systemic reduction applied to other cities of new owner).

Factors:
- Acquisition type (`bConquest`, `bTrade`, cultural flip).
- Culture dominance percentages (`calculateCulturePercent`).
- Rebel alignment, original ownership, former city peak population.
- Modifiers: `cityAcquiredModifier`.

Applies:
- Logs index change.
- Propagates `changeRevIdx` to all other cities of new owner.
- Sets base and average Revolution Index for the acquired city.
- Resets reinforcement and sets `RevolutionCounter = acquiredTurns`.
- Resets index history via `RevDefs.initRevIdxHistory()`.

Ripple Reinforcement Acceleration:
- If new owner is a rebel of the same `RevolutionCiv`, accelerates reinforcement counters in other rebellious cities of former owner.

Gameplay Impact:
- Capturing cities **stabilizes** the captor’s empire (reducing other cities’ revolutionary pressure).
- The captured city starts with medium instability to simulate unrest.

### 8.5 `onCityLost(argsList)` / `playerCityLost(CyPlayer, CyCity, bConquest=True)`
Calculates a revolt penalty for losing a city:
- Scales by:
  - Time owned (`GameTurn - AcquiredTurn`).
  - Highest historical population.
  - Local culture percent.
  - Conquest vs. trade/cultural loss (non-conquest quartered).
  - Rebel status halves penalty.

Applies to all remaining cities (increase in their Revolution Index).

Gameplay Impact:
- Large / old / culturally integrated city losses destabilize empires.
- Simulates cascading unrest after major defeats.

### 8.6 `onBuildingBuilt(argsList)`
If a city builds:
- World Wonder (one global instance, non-religious, cost > 10):
  - City: RevIndex decrease: max(150, 25% of current).
  - All other cities: decrease: max(75, 12%).
  - History updated (WARNING: bug – updates `RevIdxHistory` for `pCity` inside loop instead of `cityX`; likely misattribution).
- National Wonder (one per player):
  - Smaller similar reductions.

Gameplay Impact:
- Large symbolic projects stabilize empires.
- Encourages wonder-building as anti-revolt policy.

---

## 9. Religious Events

### `onReligionFounded(argsList)`
If player founds a non-state religion:
- Holy city’s Revolution Index is boosted (set to at least 35% of instigator threshold OR +100).
Rationale:
- New religious plurality may create ideological tension if contrary to state religion.

Gameplay Impact:
- Encourages managing multi-faith empires thoughtfully.

---

## 10. Civic Tracking

### `recordCivics(CyPlayer)`
Stores a snapshot list of current civics per civic option (`"CivicList"`) via `RevData.revObjectSetVal`.
Used elsewhere for detecting changes (e.g., potential triggers in other Revolution scripts not shown here).

---

## 11. AI Attitude Drift

### `updateAttitudeExtras(bVerbose=False)`
Iterates all player pairs:
- Positive extras decay based on probability tied to magnitude: `attEx * 15%`.
- Negative extras may recede if not at war with probabilistic factor `-attEx * 20%`.

Gameplay Impact:
- Prevents permanent diplomatic drift extremes from persisting forever.
- Maintains dynamic diplomatic ecosystem.

---

## 12. Cleanup of Floating Rebels

### `removeFloatingRebellions()`
Identifies rebel players with:
- No cities.
- Some units.
- `isRebel()` or `not isFoundedFirstCity()` state.

Cases:
- If they *only have spies* and random chance hits → kill a spy.
- If no wars left → kill all units (rebel cause dissolved).
- If they still have a founding-capable unit (a settler/founder) → they are preserved.

Gameplay Impact:
- Prevents long-term map clutter from “ghost” rebel factions.
- Maintains performance and clarity.

---

## 13. Assimilation System

### 13.1 `checkForAssimilation()`
This is a complex AI integration system simulating breakaway micro-civs deciding to merge into stronger neighbors or former motherlands.

High-Level Steps:
1. Collect alive non-minor players; compute:
   - `iNumPlayers`
   - `iMaxEra` (tech era scaling)
   - `minNumPlots` (land threshold per civ, scaled by map size & player count)
2. For each AI player:
   - Skip humans (only AI request assimilation automatically; humans receive popups if they’re the target).
   - Determine:
     - Capital city & acquisition turn.
     - Number of cities, land plots, vassal status, war status with motherland (`MotherlandID`).
     - If they were recently spawned rebels (`RevolutionTurn`) and in active separatist war.

Assimilation Decision Conditions:
- Early-phase join request via stored `JoinPlayerID`.
- Low expansion (few cities vs expected target).
- Land deficit vs `minNumPlots`.
- Culture pressure on capital (foreign influence).
- Vassal → may assimilate directly into master if favorable attitude or strong cultural dominance.
- Friendly nearby cultural hegemon (top or second-most culture contributor on capital tile).
- Attitudes and random rolls gate all outcomes.

Risk War Flag:
- If assimilating while still in an *active* ideological/rebel conflict → triggers potential motherland anger and war chance.

If Chosen Target Is Human:
- Popup launched (three buttons: Accept / Maybe Later / Never).
- Data stored: `(rebelPlayerID, dominantPlayerID, bRiskWar)`.

If Target Is AI:
- Auto-assimilation; if risk war: possible immediate war declaration by motherland using `RevUtils.computeWarOdds`.

Gameplay Impact:
- Prunes weak splinter civs that fail to expand.
- Creates dynamic mid-game consolidation and opportunistic diplomacy.
- Adds layered tension: assimilation may provoke wars.

### 13.2 Popup Handler: `assimilateHandler(iPlayerID, netUserData, popupReturn)`
Handles human response:

Buttons:
- 0: Accept
  - If risk war: adjust motherland attitude and possibly declare war based on `computeWarOdds`.
  - Call: `assimilatePlayer(rebelID)` on dominant player.
- 1: Maybe Later → no state change.
- 2: Never → appends rebel player ID to `noAssimilateList` (blocks future popups).

Bugs / Issues:
- Typo: `pMotherland.AI_changeAttitudeExtra( etUserData[1], ... )` – `etUserData` should be `netUserData`. This would cause a `NameError`, breaking assimilation when risk war scenario triggers and acceptance occurs.
- Truncated log strings in provided excerpt (cut off at `getCivilizationDescrip[...]`) indicate possible copying truncation or file tail artifact.

Gameplay Impact:
- Provides player agency over integration or continued fragmentation.
- “Never” permanently suppresses future assimilation requests from that specific AI faction.

---

## 14. Small Revolts (Localized Temporary Disorder)

### `doSmallRevolts(iPlayer, CyPlayer)`
Conditions per city:
- Checks Revolution Index threshold:  
  `revIdx > (5 * revReadyDividend * revInstigatorThreshold) / (4 * revReadyDivisor)`  
  (Simplifies to a fraction of `revInstigatorThreshold` using constants from `RevDefs`).
- Excludes cities already under:
  - Occupation (`getOccupationTimer() > 0`)
  - A revolution counter (`getRevolutionCounter() > 0`)
  - Ongoing small revolt (`SmallRevoltCounter` > 0)
- Computes “localFactor” from local index (caps at +10 / -15).
- Computes `iOdds = localFactor + 100 * revIdx / (8 * alwaysViolentThreshold)`, capped at 15%.
- On success:
  - Sets occupation timer to 2.
  - Sets `SmallRevoltCounter = 6`.
  - Sends revolt message.

Gameplay Impact:
- Adds controlled volatility to marginally unstable cities.
- Provides player warning and minor productivity interruptions before full revolutions.

---

## 15. Data Persistence and History Mutations

Throughout the file, Revolution Index changes are recorded into city history structures:
- Each change usually updates `RevIdxHistory['Events'][0] += changeValue`.
- Uses `RevData.updateCityVal(pCity, 'RevIdxHistory', revIdxHist)` to persist.
- WARNING: In `onBuildingBuilt`, inside the loop over other cities:  
  `revIdxHist = RevData.getCityVal(pCity,'RevIdxHistory')` appears to reuse the *original* city (`pCity`) instead of `cityX`, likely a bug causing:
  - Wrong history attribution.
  - Loss of diagnostic transparency.

This historical recording likely feeds UI displays (Rev Watch / stability reports) elsewhere in the Revolution subsystem.

---

## 16. Inter-Module Interaction Summary

| Feature | Reads | Writes | External Dependencies |
|---------|-------|--------|------------------------|
| City creation | `RevDefs` thresholds | `RevolutionIndex`, `RevIdxHistory` | `RevData` |
| City acquisition | City fields, culture API | Rev index, counters, history | `RevUtils.giveCityCulture`, `RevData` |
| Rebel bonuses | `RevolutionCiv`, `ReinforcementCounter`, happiness | Units, occupation timers, culture, gold, GA turns | `RevUtils.getHandoverUnitTypes`, `RevUtils.giveCityCulture` |
| Player death | City revolution metadata | City indices, team peace states | Team diplomacy API |
| Peace change | City revolution metadata | RevolutionIndex reductions | Team rebel flags |
| Religion founded | State religion mismatch | Boost RevIndex | `RevDefs.revInstigatorThreshold` |
| Wonder built | Building info | RevolutionIndex reductions | `RevDefs.initRevIdxHistory` |
| Assimilation | Player land, attitude, culture | Diplomatic wars, assimilation calls | `computeWarOdds` |
| Small revolts | Local & global indices | Occupation timer, `SmallRevoltCounter` | Random roll API |
| Attitude decay | AI attitude extras | Adjusted extras | AI attitude API |
| Floating rebels | Player state | Unit destruction | Player kill routines |

---

## 17. Gameplay System Roles (High-Level Conceptual Mapping)

| Subsystem | Purpose | Player Experience |
|-----------|---------|-------------------|
| Revolution Index Management | Quantifies unrest risk per city. | Forces strategic stability management (culture, religion, garrisons, wonders). |
| Rebel Faction Lifecycle | Simulates secession and reintegration arcs. | Dynamic map political evolution; emergent narratives. |
| Assimilation Engine | Collapses weak breakaways back into larger polities. | Reduces micromap clutter; diplomatic decision points. |
| Rebel Capture Bonuses | Encourages active insurgencies to snowball if unchecked. | Threat pressure on dominant empires. |
| Loss Penalties | Punishes overextension / failure to defend. | Increases cost of losing core cities. |
| Wonders as Stabilizers | Rewards investment into symbolic achievements. | Strategic benefit beyond raw yields. |
| Minor / Small Revolts | Adds non-terminal internal unrest events. | Warning system and flavor immersion. |
| Religion Tension | Models ideological stress of multi-faith states. | Incentivizes managing state vs. founded religions. |
| Attitude Drift | Prevents static diplomacy extremes. | Keeps diplomacy fluid and unpredictable. |
| Cleanup Logic | Prunes dead-end rebel remnants. | Performance & clarity improvements. |

---

## 18. Potential Bugs / Code Smells / Edge Cases

| Location | Issue | Impact | Suggested Fix |
|----------|-------|--------|---------------|
| `assimilateHandler` | Typo: `etUserData` instead of `netUserData` | `NameError` blocks war reaction on assimilation acceptance | Replace `etUserData` with `netUserData` |
| `checkForAssimilation` log line truncated (`getCivilizationDescrip[...]`) | Possibly truncated in source copy; verify full string | Cosmetic or logging loss | Confirm original file integrity |
| `onBuildingBuilt` loop | Uses `pCity` instead of `cityX` when updating `RevIdxHistory` | Misattributed history → incorrect revolt diagnostics | Change both lines to reference `cityX` |
| Lack of safeguards around `RevData.getCityVal(..., "RevolutionTurn") is not None` but later uses possibly undefined `revTurn` in one branch (typos) | Could produce `UnboundLocalError` if mismatched variable logic | Crash risk | Audit each branch usage |
| Use of integer division assumptions (Python 2 style) | Future Py3 migration risk | Semantics change | Explicit `//` where truncation intended |
| Hard-coded magic numbers (e.g., 30 turn windows) | Reduced configurability | Balancing difficulty | Externalize into RevOpt |
| Golden Age trigger logic depends on `getCitiesLost()` semantics | If `getCitiesLost()` non-zero semantics change → repeated GA exploit possible | Balance break | Add explicit flag tracking GA awarded |

---

## 19. Mathematical / Scaling Notes

- Many formulas scale with:
  - `GAME.getGameTurn()`
  - `RevUtils.getGameSpeedMod()` (game speed normalization)
  - Relative power comparisons: `teamPower < otherTeamPower / N`
  - Culture percent tiers: >90%, >40%, >20%, etc.
- Revolution Index adjustments apply proportional reductions:  
  `changeRevIdx = -revIdx * iDividend / 100`
- Acquisition ripple: uniform decrement across all cities encourages expansion as a stabilizer.

---

## 20. Data Fields Touched (From `RevDefs.cityData` and `playerData`)

| City Field | Usage in This File |
|------------|--------------------|
| `PrevRevIndex` | Not directly modified here (likely elsewhere). |
| `RevIdxHistory` | Updated whenever RevIndex changes due to events. |
| `RevolutionCiv` | Read to match rebel identity; preserved on acquisition. |
| `RevolutionTurn` | Used to detect freshness of revolt episodes. |
| `WarningCounter` | Not touched here (likely in revolt escalation script). |
| `SmallRevoltCounter` | Read & set in `doSmallRevolts`. |
| `BribeTurn` / `TurnBribeCosts` | Not referenced here. |

| Player Field | Usage |
|--------------|-------|
| `SpawnList` | Not used here. |
| `RevoltDict` | Not referenced. |
| `CivicList` | Written by `recordCivics`. |
| `RevolutionTurn` | Used for determining rebel phase and GA triggers. |
| `MotherlandID` | Used in assimilation war-risk evaluation. |
| `JoinPlayerID` | Assimilation candidate logic. |
| `CapitalName` | Not used here. |

---

## 21. Event Flow Overview (Call Graph Perspective)

```
Game Turn End (EndGameTurn)
 ├─ updateAttitudeExtras (periodic)
 ├─ removeFloatingRebellions
 ├─ checkForAssimilation (if enabled)
 └─ Rebel Status Normalization (loop players)

Player Turn End (EndPlayerTurn)
 └─ recordCivics(nextAlivePlayer)
     └─ doSmallRevolts (optionally)

City Built
 └─ onCityBuilt
     └─ RevData.initCity

City Acquired
 ├─ checkRebelBonuses
 │   ├─ RevUtils.getHandoverUnitTypes
 │   ├─ RevUtils.giveCityCulture
 │   ├─ Unit spawns / timers / GA chance
 └─ updateRevolutionIndices
     ├─ RevData.updateCityVal(history)
     └─ Ripple reinforcement

City Lost
 └─ playerCityLost
     └─ Increment RevIndex for remaining cities

Building Built
 └─ onBuildingBuilt
     └─ Adjust RevIndex empire-wide

Religion Founded
 └─ onReligionFounded
     └─ Boost RevIndex in holy city if non-state

War State Change (Peace)
 └─ onChangeWar
     └─ Reduce RevIndex in recently rebel-aligned cities

Player Death
 └─ onSetPlayerAlive
     ├─ Suppress active revolts
     ├─ Enforce peace (optionally)
     ├─ Reset rebel flags
     └─ Auto-assign founded city logic

Assimilation Popup
 └─ assimilateHandler
     ├─ Adjust motherland attitude
     ├─ computeWarOdds (via RevUtils)
     └─ assimilatePlayer()
```

---

## 22. Player Experience Summary

Players will experience:
- Dynamic internal instability linked to losses, religion, expansion style, and rebellion suppression.
- Rebel factions that can either collapse, integrate, or grow into major threats.
- Meaningful choice in accepting assimilation (diplomatic + strategic considerations).
- Rewards for constructing wonders beyond cultural/production benefits (stability).
- Occasional localized disruptions warning of systemic issues (small revolts).
- A living diplomatic world where attitudes soften/harden over time rather than locking permanently.

---

## 23. Recommendations for Maintenance / Improvement

1. Fix typos (`etUserData`).
2. Correct `onBuildingBuilt` history update loop (`pCity` → `cityX`).
3. Abstract magic numeric thresholds into `RevOpt`.
4. Add docstrings per function for future maintainers.
5. Centralize RevolutionIndex adjustments through a helper to ensure consistent history logging.
6. Add sanity-check asserts for expected non-None fields (`RevolutionTurn`).
7. Migrate probabilistic constants into configuration to aid modpack difficulty tuning.
8. Implement unit testing harness (Python mock of `RevData` + stubbed `Cy*` objects) for assimilation logic.

---

## 24. Glossary

| Term | Meaning |
|------|---------|
| Revolution Index | Aggregate instability score per city dictating revolt risk. |
| Local Rev Index | Local component (not explicitly recalculated here; read in adjustments). |
| Reinforcement Counter | Measures active revolt escalation / pending rebel militarization. |
| Occupation Timer | Standard Civ IV mechanic for newly conquered cities; repurposed as short disorder. |
| Assimilation | Peaceful absorption of a minor/rebel AI into a larger civilization. |
| Rebel | A civ flagged via `.isRebel()` meaning it emerged from a revolutionary process. |
| Motherland | Original owner civ ID recorded for rebel splinter tracking. |
| Always Violent Threshold | High Revolution Index boundary implying violent revolt conditions. |
| Instigate Threshold | Base threshold past which revolt triggers become likely. |

---

## 25. Missing External Context

The exact behavior of:
- `RevUtils.getGameSpeedMod()`
- `RevUtils.getHandoverUnitTypes()`
- `RevUtils.giveCityCulture()`
- `RevUtils.computeWarOdds()`

...is inferred from usage and naming. Full fidelity trace would require reviewing `RevUtils.py`. If absolute completeness is required, that file should be examined next and cross-linked to validate assumptions.

---

## 26. Conclusion

`RevEvents.py` is the *event-driven orchestration layer* of the Revolution system in Caveman2Cosmos. It embodies design goals of:
- Emergent political fragmentation.
- Dynamic internal pressure modeling.
- Natural consolidation of unsustainable factions.
- Player-interactive assimilation diplomacy.
- Systemic responses to military, religious, cultural, and infrastructural milestones.

Its logic tightly couples game state signals (wars, city transfers, wonders, religions) to evolving internal stability metrics, fostering a strategic meta where empire management extends beyond economy and warfare into sociopolitical engineering.

