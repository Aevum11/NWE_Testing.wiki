# Caveman2Cosmos – `Assets/Python/OOSLogger.py` Deep-Dive

## 1. Purpose and Context

`OOSLogger.py` implements a single function `writeLog()` whose job is to dump a very broad snapshot of current game state into a per-turn, per-active-player text file under a `Logs` directory. “OOS” stands for **Out Of Sync**, a common multiplayer (MP) debugging issue in Civilization IV where client game states diverge. This logger *does not change* gameplay logic; it observes (reads) and serializes state to assist developers/players in diagnosing desynchronizations by providing deterministic state data.

Its output is intended to allow comparison between machines: if two clients produce differing logs for the same turn/player context, divergence sources can be narrowed (e.g., yields, units, promotions, city contents, resources, improvement counts, random seeds).

The function:
- Forces the language to English to avoid localization-caused mismatches.
- Collects global map/game metrics.
- Iterates through every “ever alive” player.
- Logs a large subset of visible state: demographics, yields, commerce, cities, events, bonuses, improvements, buildings, units, religions, corporations, unit AI allocation.
- Restores the original language.
- Closes the file.

It is written for **Python 2** (note usage of `xrange`) and relies on the Civilization IV Python API via `CvPythonExtensions`.

---

## 2. File Structure Overview

| Section | Lines (from retrieved content) | Description |
|---------|-------------------------------|-------------|
| Header comment & imports | 1–2 | Purpose and API import of Civ4 extension symbols. |
| Function definition start | 4 | Declares `writeLog()`. |
| Internal imports & local handles | 5–13 | Imports local utilities, obtains game context, builds file path, opens file. |
| Separator constant & language handling | 15–21 | Defines visual separator, backs up current language, forces English. |
| Global data logging | 22–34 | Writes random seeds & aggregate world stats. |
| Player iteration loop | 35–186 | Core logging per player (conditional on `isEverAlive()`). Multiple thematic subsections. |
| File close and language restore | 187–190 | Clean-up. |

---

## 3. Detailed Walkthrough (Line-by-Line / Logical Blocks)

### 3.1 Header Comment (Line 1)
`# OOS logger: writes the info contained in the sync checksum to a log file`  
Indicates the purpose: aiding sync checksum diagnosis (the “sync checksum” concept relates to the deterministic state hashed across clients).

### 3.2 Top-Level Import (Line 2)
```python
from CvPythonExtensions import CyGlobalContext, YieldTypes, CommerceTypes, UnitAITypes
```
- `CvPythonExtensions` is a Civilization IV provided compiled Python extension (a `.pyd`/DLL binding).
- Imported symbols:
  - `CyGlobalContext`: Root accessor for essentially all game data (singleton accessor).
  - `YieldTypes`: Enum-like container (e.g., Food, Production, Commerce subtypes).
  - `CommerceTypes`: Enum for commerce categories (e.g., Gold, Research, Culture, Espionage, etc.).
  - `UnitAITypes`: Enum for AI behavioral classifications (e.g., UNITAI_ATTACK, UNITAI_WORKER, etc.).

### 3.3 Function Definition (Line 4)
`def writeLog():`  
Single public entry point of the module.

### 3.4 Internal Imports & Context Acquisition (Lines 5–13)
```python
import SystemPaths as SP
import TextUtil
GC = CyGlobalContext()
MAP = GC.getMap()
GAME = GC.getGame()
iPlayer = GAME.getActivePlayer()
szName = TextUtil.convertToStr(GC.getActivePlayer().getName())
szName = SP.userDir + "\\Logs\\%s - Player %d - Turn %d OOSLog.txt" % (szName, iPlayer, GAME.getGameTurn())
pFile = open(szName, "w")
```
- `SystemPaths` (expected file: `Assets/Python/SystemPaths.py`) likely defines filesystem locations including `userDir`. (Attempted retrieval failed in current context; description inferred from naming and mod conventions.)
- `TextUtil` (expected file: `Assets/Python/TextUtil.py`) provides `convertToStr()` for safe conversion / encoding normalization (important in Civ4’s Unicode/ANSI hybrid environment). Prevents encoding errors in logs across localized names.
- `GC` (global context) provides handles:
  - `MAP = GC.getMap()`: Map-wide geography / tile-level aggregates.
  - `GAME = GC.getGame()`: Turn, players, global RNG streams, deals, meta state.
- `iPlayer = GAME.getActivePlayer()`: Index of the currently active player on the local client (NOT necessarily the current “turn player” in simultaneous MP).
- `szName` fetches active player name, converted to a normalized internal string.
- Output filename pattern:  
  `<userDir>\Logs\<PlayerName> - Player <iPlayer> - Turn <TurnNumber> OOSLog.txt`  
  Uses Windows-style backslashes (hard-coded) – implicitly assumes Windows environment (consistent with Civ4’s platform).
- Opens file for writing (overwrites if exists). No exception handling; failures (e.g., permission) would raise unhandled errors.

### 3.5 Separator & Language Override (Lines 15–21)
```python
SEP = "-----------------------------------------------------------------\n"

iLanguage = GAME.getCurrentLanguage()
GAME.setCurrentLanguage(0)
```
- `SEP` is a horizontal rule used repeatedly.
- Stores current language to restore later.
- Forces language index `0`, assumed to be English. This ensures stable textual descriptors (e.g., building/event/religion names) across clients; localization differences could cause misleading diffs or encode inconsistencies.

### 3.6 Global Data Block (Lines 22–34)
Writes a header and:
- `MapRand` and `SorenRand` seeds: Civilization IV uses multiple RNG streams. Divergence in seeds is a strong indicator of desync.
  - `GAME.getMapRand().getSeed()`
  - `GAME.getSorenRand().getSeed()`
- Global aggregates:
  - `GAME.getNumCities()`
  - `GAME.getTotalPopulation()`
  - `GAME.getNumDeals()` – active diplomacy deals.
  - `MAP.getOwnedPlots()` – total tiles owned by any player.
  - `MAP.getNumAreas()` – contiguous “area” objects (oceans/continents).  
These metrics help identify macro-level discrepancies.

### 3.7 Player Loop (Lines 35–186)
```python
for iPlayer in xrange(GC.getMAX_PLAYERS()):
    pPlayer = GC.getPlayer(iPlayer)
    if pPlayer.isEverAlive():
        ...
```
- Iterates across possible player slots (major civs + possibly barbarians, animals, minor civ prototypes, etc.).
- Filters out slots that were never in the game (`isEverAlive()` vs `isAlive()`—the former includes dead civs that existed earlier).

#### 3.7.1 Player Header (Lines 40–43)
Prints:
- Type “NPC” or “Human” by indexing `['NPC','Human'][pPlayer.isHuman()]` (Python truthiness).
- Player index.
- Player name (converted).
- Civilization description key.
- Alive status (`isAlive()`).
Potential improvement: identify Barbarian or Minor civ specifically (not done).

#### 3.7.2 Basic Data (Lines 44–57)
Demographics per player:
- Score: `GAME.getPlayerScore(iPlayer)`
- Population: `pPlayer.getTotalPopulation()`
- Land: `pPlayer.getTotalLand()`
- Gold: `pPlayer.getGold()`
- Assets: `pPlayer.getAssets()` (composite power metric with value weightings)
- Power: `pPlayer.getPower()` (military strength factor)
- Num Cities / Units / Selection Groups (the latter: unit stacks or movement groups).
- Difficulty: `pPlayer.getHandicapType()` (their specific handicap index; in MP may differ if not forced uniform).
- State Religion: `pPlayer.getStateReligionKey()` (converted via TextUtil) – allows identifying divergence originating from religion-based modifiers.
- Culture: `pPlayer.getCulture()` (global player culture).

#### 3.7.3 Yields (Lines 59–63)
Iterates `for iYield in xrange(YieldTypes.NUM_YIELD_TYPES)`:
- Fetches yield description (e.g., “Food”, “Production”, “Commerce”, plus mod-added yields if any).
- `pPlayer.calculateTotalYield(iYield)` – aggregated yield output.

#### 3.7.4 Commerce (Lines 64–67)
Iterates `CommerceTypes.NUM_COMMERCE_TYPES`:
- Logs per-type commerce rate: `pPlayer.getCommerceRate(CommerceTypes(iCommerce))`.

Distinction:
- Yield vs Commerce: In Civ4 base semantics, Yields (Food/Hammers/Commerce) produced on tiles; Commerce is then allocated/re-mapped into Research/Culture/Espionage/Gold depending on sliders. Mod expands both enumerations.

#### 3.7.5 City Event History (Lines 69–81)
If player has cities:
- Iterates cities (`firstCity(False)` / `nextCity` pattern – Civ4 iterator idiom).
- For each city, loops all `EventInfos` (game events triggered by random or scripted mechanics).
- Checks `pCity.isEventOccured(iEvent)`.
- Writes city name once per city if any events found.
- Logs event descriptions.

This narrows desync origins where event firing order diverges.

#### 3.7.6 City Info (Lines 83–103)
Per city:
- Name, coordinates (X,Y).
- Population.
- Building count: manually accumulates `hasBuilding(iBuilding)` for every building info ID. (Note: this counts present buildings; no differentiation between national/world wonders beyond presence.)
- Improved plots: `pCity.countNumImprovedPlots()`.
- Working population vs Specialists: `getWorkingPopulation()`, `getSpecialistPopulation()`.
- Great People stored: `getNumGreatPeople()`.
- Health (good/bad), Happiness (happy/unhappy), Food stored.
Potential omissions (not logged): culture per city, production queue, growth progress, building production, trade routes, maintenance, espionage, revolt turns—these could also contribute to OOS but are excluded here.

#### 3.7.7 Bonus Info (Lines 105–111)
Iterates all `BonusInfos` (strategic/luxury/resource types):
- Description.
- `getNumAvailableBonuses(iBonus)` – net availability.
- `getBonusImport(iBonus)` / `getBonusExport(iBonus)` – trade flow counts.
Critical for resource-based yield modifiers or trade network differences.

#### 3.7.8 Improvement Info (Lines 113–116)
Iterates `ImprovementInfos`:
- Logs count of tile improvements owned by player: `pPlayer.getImprovementCount(iImprovement)`.

Differing improvement counts can alter yields or event triggers.

#### 3.7.9 Building Info (Lines 118–122)
Intended loop:
```python
for iBuilding in xrange(GC.getNumBuildingInfos()):
    pFile.write("Player %d, %s, Building class count plus making: %d\n" %
        (iPlayer, TextUtil.convertToStr(GC.getBuildingInfo(iBuilding).getDescription()),
         pPlayer.getBuildingCountPlusMaking(iBuil[...]
```
Observed issue:
- The captured source line is truncated (`iBuil[...]`). This suggests:
  - Either retrieval truncation (display artifact) OR an actual code truncation/typo in repository version.
  - The intended call is likely `pPlayer.getBuildingCountPlusMaking(iBuilding)` which usually returns number owned plus those under construction.
Impact:
- If genuinely truncated in the file, Python would raise a `SyntaxError` or `NameError` at runtime, preventing execution. Since this is a utility logger, such an error would disable logging.
Recommendation: Confirm repository file integrity; repair to:
```python
pPlayer.getBuildingCountPlusMaking(iBuilding)
```

#### 3.7.10 Unit Class Info (Lines 123–126)
Iterates unit definitions:
- Logs `pPlayer.getUnitCountPlusMaking(iUnit)`—units owned plus those in training (queued).
Important when OOS stems from production or creation order differences.

#### 3.7.11 UnitAI Types Info (Lines 128–131)
Iterates `UnitAITypes.NUM_UNITAI_TYPES`:
- Logs AI role counts via `pPlayer.AI_totalUnitAIs(UnitAITypes(iUnitAIType))`.
If AI allocation diverges, behavior and future RNG calls differ.

#### 3.7.12 City Religions (Lines 133–145)
Per city:
- Lists religions present (no state religion duplication).
- Absence/presence can influence yields, happiness, events, thus OOS-critical.

#### 3.7.13 City Corporations (Lines 147–159)
Per city:
- Logs present corporations (mod feature; derived from BtS). Affects yields, maintenance, resource consumption.

#### 3.7.14 Unit Info (Lines 161–183)
If player has units:
- For each unit in iterator `pPlayer.units()`:
  - Player index, Unit ID, localized name.
  - Position (X,Y).
  - Damage, Experience, Level.
  - Promotions list (iterates all `PromotionInfos`, checks `isHasPromotion`).
  - Unit Combat types (iterates `UnitCombatInfos`, checks `isHasUnitCombat`).
Omissions: Unit mission queue, movement points remaining, cargo, AI state, formation; still, current data strongly affects combat resolution determinism.

#### 3.7.15 Player Block Terminator (Lines 184–185)
Adds blank spacing before next player.

### 3.8 Finalization (Lines 187–190)
- `pFile.close()` flushes and closes log.
- `GAME.setCurrentLanguage(iLanguage)` restores pre-log language, minimizing user-facing side-effects.

---

## 4. External Dependencies and Their Roles

| Import / Access | Source / File (expected) | Role |
|-----------------|--------------------------|------|
| `CvPythonExtensions` | Core Civ4 engine module (binary, not Python source) | Provides game API: context, enumerations, entity info accessors. |
| `SystemPaths as SP` | `Assets/Python/SystemPaths.py` (not retrieved here) | Supplies `userDir`: base user folder (probably `%USERPROFILE%\Documents\My Games\...`). |
| `TextUtil` | `Assets/Python/TextUtil.py` | Supplies `convertToStr()` ensuring consistent encoding for names/descriptions. |
| `CyGlobalContext()` | From `CvPythonExtensions` | Central gateway to game singletons (Map, Game, Infos). |
| Enumeration classes | Provided by `CvPythonExtensions` | Supply numeric constants and counts for iteration loops. |
| `GAME.get...` methods | Civ4 Game object | Access world/game-level metrics (turn, RNG, players, deals). |
| `MAP.get...` methods | Civ4 Map object | Access map-level aggregates. |
| Various `GC.getXInfo()` | Info tables | Provide metadata (descriptions, types) for Yields, Commerce, Events, Buildings, Units, etc. |
| Player / City / Unit methods | Engine wrappers | Expose dynamic state needed to compare clients. |

---

## 5. In-Game / Multiplayer Impact

- **Does not alter state**: Read-only except transient language index switch (restored).
- **Performance considerations**: Potentially heavy:
  - Full scans of all enumerations (buildings, units, promotions) for each player each invocation.
  - Could become large for modded environments (C2C dramatically expands counts).
- **Intended usage**: Activated manually or triggered by an OOS detection routine elsewhere (not shown here). Possibly called when a mismatch is detected or on-demand by developer commands/hotkeys.
- **Debug value**:
  - Seeds: Determine earliest divergence (RNG-sensitive code).
  - Resource / improvement / building / unit counts: Differences highlight missed sync of creation/destruction events.
  - City-level snapshots: Differences in growth, happiness, events, promotions propagate into diverging decisions.
  - Promotions/UnitCombat sets: Affects combat odds, AI decisions.
  - Language forcing ensures text lines are file-comparable across installations.

---

## 6. Potential Weaknesses / Missing Coverage

| Category | Observation | Risk / Impact |
|----------|-------------|---------------|
| Error handling | None around file I/O | Crash if path invalid or directory missing. |
| Path construction | Hard-coded backslashes | Non-portable if ever run on non-Windows (unlikely but brittle). |
| Encoding | Relies solely on `TextUtil.convertToStr()` | If underlying names contain exotic Unicode, may still fail absent robust handling. |
| Large enumerations | Full scans per player | Slow for very large modded lists (C2C has thousands of definitions). |
| Truncated building line | Possible code corruption | Could disable entire logger. Needs verification. |
| No timestamps | Only turn number captured | Harder to correlate logs across longer sessions without datestamps. |
| Overwrite behavior | Always `"w"` open mode | Loses previous snapshot if called multiple times per turn. |
| No checksum/hashing | Raw text only | Post-processing needs external diff logic; hashed sections could ease automated comparison. |
| Partial scope | Omits: production queues, diplomatic states per partner, AI memory, per-city culture, espionage, maintenance, civic choices, tech progress specifics, slider allocations, per-turn income breakdown | Some OOS sources may slip through initial comparison. |
| No trigger context | Doesn’t log reason for invocation (manual? automatic?) | Meta-diagnostics harder. |

---

## 7. Suggested Improvements (Non-Intrusive)

1. Add exception-safe wrapper:
   ```python
   try:
       with open(szName, 'w', encoding='utf-8') as pFile:
           ...
   except IOError as e:
       # optionally log to standard Civ4 logger
   ```
2. Confirm/repair building count line.
3. Add timestamp:
   ```python
   import time
   pFile.write("Generated: %s UTC\n" % time.strftime("%Y-%m-%d %H:%M:%S", time.gmtime()))
   ```
4. Append mode or unique suffix if multiple calls per turn:
   ```python
   "%s - Player %d - Turn %d (%02d) OOSLog.txt"
   ```
5. Add civic, tech, slider, diplomacy snapshots—common OOS vectors.
6. Provide aggregated hashes (e.g., MD5 of serialized subsections) for quick diffing.
7. Replace manual building counting loop with a precomputed list or only log non-zero entries to reduce log size (optionally behind a verbosity flag).
8. Move language switch into `try/finally` to guarantee restoration even on exception.

---

## 8. Enumerated Methods and Their Probable Semantics

(Descriptions based on standard Civ4 API / mod extension patterns)

| Call | Meaning |
|------|---------|
| `GAME.getMapRand()` / `.getSorenRand()` | Return RNG streams for different deterministic systems (map generation vs gameplay). |
| `getSeed()` | Current seed state (exposing potential divergence). |
| `GAME.getNumCities()` | Total cities alive. |
| `GAME.getTotalPopulation()` | Sum populations. |
| `GAME.getNumDeals()` | Active diplomacy deals count. |
| `MAP.getOwnedPlots()` | Count of tiles with any owner. |
| `MAP.getNumAreas()` | Distinct contiguous land/water areas. |
| `GC.getMAX_PLAYERS()` | Upper bound of player indices. |
| `pPlayer.isEverAlive()` vs `isAlive()` | Existence historically vs currently alive. |
| `GAME.getPlayerScore(i)` | Composite scoring logic (culture, wonders, tech, land, pop). |
| `pPlayer.getTotalPopulation()` | Player pop. |
| `pPlayer.getTotalLand()` | Land tiles owned. |
| `pPlayer.getGold()` | Treasury. |
| `pPlayer.getAssets()` | Weighted resource/power score. |
| `pPlayer.getPower()` | Military power rating. |
| `pPlayer.getNumCities()` | Count of cities. |
| `pPlayer.getNumUnits()` | Count of units. |
| `pPlayer.getNumSelectionGroups()` | Unit groups (stack movement). |
| `pPlayer.getHandicapType()` | Difficulty index. |
| `pPlayer.getStateReligionKey()` | Localization key of state religion (if any). |
| `pPlayer.getCulture()` | Total culture (global). |
| `pPlayer.calculateTotalYield(iYield)` | Summed net yield output. |
| `pPlayer.getCommerceRate(CommerceTypes(i))` | Current commerce allocation yield (research, etc.). |
| `pCity.isEventOccured(iEvent)` | Whether given random/scripted event triggered here. |
| `pCity.hasBuilding(iBuilding)` | Boolean present (0/1) – used additively to count building total. |
| `pCity.countNumImprovedPlots()` | Tiles around city with improvements. |
| `pCity.getWorkingPopulation()` | Citizens assigned to workable tiles. |
| `pCity.getSpecialistPopulation()` | Citizens assigned as specialists. |
| `pCity.getNumGreatPeople()` | Pool count (mod-specific increments). |
| `pCity.goodHealth()` / `badHealth(False)` | Health modifiers. |
| `pCity.happyLevel()` / `unhappyLevel(0)` | Happiness vs unhappiness. |
| `pCity.getFood()` | Stored food box. |
| `pPlayer.getNumAvailableBonuses(iBonus)` | Net available resource count. |
| `pPlayer.getBonusImport / getBonusExport` | Trade flows in/out. |
| `pPlayer.getImprovementCount(iImprovement)` | Owned improvement total. |
| `pPlayer.getBuildingCountPlusMaking(iBuilding)` | (Intended) Owned + under construction (if call intact). |
| `pPlayer.getUnitCountPlusMaking(iUnit)` | Owned + currently being trained. |
| `pPlayer.AI_totalUnitAIs(UnitAITypes(i))` | Count of units assigned a given AI role. |
| `pCity.isHasReligion(iReligion)` | Religion present in city. |
| `pCity.isHasCorporation(iCorporation)` | Corporation present. |
| `pPlayer.units()` | Iterator over player’s unit objects. |
| `pUnit.getID()` | Unique unit ID. |
| `pUnit.getX()/getY()` | Map coordinates. |
| `pUnit.getDamage()` | Hitpoint damage (0–100). |
| `pUnit.getExperience()` | Experience points. |
| `pUnit.getLevel()` | Derived level. |
| `pUnit.isHasPromotion(j)` | Promotion possession. |
| `pUnit.isHasUnitCombat(j)` | Membership in a unit combat class (mod may allow multiple). |
| `GC.getPromotionInfo(j).getDescription()` | Localized promotion name. |
| `GC.getUnitCombatInfo(j).getDescription()` | Localized combat classification name. |

---

## 9. Runtime Behavior Summary

1. Acquire active player & context.
2. Build deterministic, player-turn specific log path.
3. Force English to standardize descriptor tokens.
4. Dump global seeds + aggregate state.
5. For every historically active player: print structured multi-section snapshot.
6. Close log, restore language.

No caching; each call recomputes full view. Deterministic ordering (player index ascending, city iteration via engine order, enumerations in numeric order) aids diff tools.

---

## 10. Safety / Side Effects

| Aspect | Status |
|--------|--------|
| Game state mutation | None (except transient language override). |
| Performance | Potentially heavy for very large mod states; not multithreaded. |
| Reentrancy | Safe but repeated calls overwrite file. |
| Cross-platform | Uses Windows path delimiters; log path portability limited. |
| Multiplayer fairness | Pure observer; no information gating—could expose fogged data if invoked client-side (depends on whether `pPlayer` grants hidden info; generally players can access only their info, but logger seems to iterate all players—implies it likely runs in a debugging environment where full state is already accessible). |

---

## 11. Indicators of Intended Use Mode

- Breadth of data across all players (including AIs) suggests developer usage rather than a user-facing toggle.
- Naming (`OOSLog`) and inclusion of RNG seeds align with desync triage practices in large mods.
- For Civ4 modding tradition: when an OOS message appears, modders collect logs from each participant and compare them with diff tools to find earliest diverging data row.

---

## 12. Risks of Incomplete Logging for OOS Diagnosis

While robust, potential OOS sources not directly captured:
- Worker improvement orders queued but not executed yet.
- Unit mission queues (affect order of RNG consumption).
- Diplomatic states (attitude memory specifics).
- City production queues and overflow values.
- Tech research progress points & modifiers.
- Civic choices (except indirectly through yields).
- Random event timers / per-player counters.
Supplementing with these could shorten debug cycles.

---

## 13. Hypothesis on Missing `SystemPaths.py` and `TextUtil.py`

Although not retrieved here, typical contents (based on mod conventions):

### SystemPaths (speculative)
```python
# Example (inferred)
import os
userDir = os.path.expanduser("~\\Documents\\My Games\\Beyond the Sword\\MODS\\Caveman2Cosmos")
```
May abstract differences between OS or mod folder layout.

### TextUtil (speculative)
Likely wraps `unicode()` / `str()` conversions, possibly normalizing encoding:
```python
def convertToStr(value):
    if isinstance(value, unicode):
        return value.encode('utf-8')
    return str(value)
```
Also may handle translation keys to game text.

---

## 14. Potential Enhancements (Concrete Code Sketches)

Add safe file handling & hashing:
```python
import hashlib, time

def _hash_section(lines):
    h = hashlib.md5()
    for L in lines:
        h.update(L.encode('utf-8','replace'))
    return h.hexdigest()

# Collect lines in memory, then write once for performance, produce per-section hashes.
```

Add diff-friendly preambles:
```
# OOS LOG VERSION: 1
# Turn: <turn>
# ActivePlayer: <id>
# TimestampUTC: ...
```

---

## 15. Conclusion

`OOSLogger.py` is a diagnostic utility central to multiplayer reliability in the Caveman2Cosmos mod. Its design is intentionally exhaustive over *macro* and *military/economic presence* data while omitting finer transactional or queue-level details. It facilitates side-by-side log comparison to pinpoint the origin of divergences in deterministic simulation. Aside from a probable truncation issue in the building logging line, the script is structurally straightforward but could benefit from resiliency, expanded scope, and structured metadata.

---

## 16. Quick Reference Summary

- Primary Function: `writeLog()`
- Output: Plain text file per turn + active player.
- Core Data Categories: Globals, Player demographics, Yields, Commerce, Events, Cities, Bonuses, Improvements, Buildings (intended), Units (counts & details), Religions, Corporations, Unit AI roles, Unit inventory.
- Debug Focus: RNG seeds + resource/build structure differences.
- Risks: Large logs, missing some OOS-relevant granularity, potential truncated line bug.

