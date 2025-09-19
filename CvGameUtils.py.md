# Caveman2Cosmos: `Assets/Python/CvGameUtils.py`
(Commit: `450677670cf01194e6176a2aed08815c636c86be`, Blob SHA: `c73325bf705ecf87a916374492b97ce4c4334141`)

## 1. High‑Level Purpose

`CvGameUtils.py` provides Python callback implementations used by the Civilization IV (Beyond the Sword) game engine (via the exposed Python API `CvPythonExtensions`) to customize core gameplay for the Caveman2Cosmos (C2C) mod.  
This file implements logic for:
- Conditional build enablement (`canBuild`)
- Process (city project) availability gating (`cannotMaintain`)
- Dynamic player score calculation (`calculateScore`)
- Gold yields from pillaging improvements (`doPillageGold`)
- Gold received upon city capture (`doCityCaptureGold`)
- Dynamic UI help / tooltip generation for a very large range of widget contexts in the interface (`getWidgetHelp`)
  
It acts as an extension point: the DLL (C++ game core) asks Python whether to allow or override behavior; Python returns control flags (`0`, `1+`, or negative to defer back to DLL).  

The file heavily relies on:
- Global context (`CyGlobalContext`)
- Game object (`CyGame`)
- Info class lookups (XML-defined game data)
- Enumerations (e.g., `WidgetTypes`, `ModderGameOptionTypes`, `CommerceTypes`)
- Translator and text manager interfaces (`CyTranslator`, `CyGameTextMgr()`)

## 2. Imports and Their Sources

| Import Statement | Resolved / Source File | Purpose |
|------------------|------------------------|---------|
| `from CvPythonExtensions import *` | Provided by Firaxis (Civ4) as a compiled Python extension module (DLL binding). Not a Python file in the repo. | Exposes all Civ4 engine classes, enums, factories: `CyGlobalContext`, `CyGame`, `WidgetTypes`, `CommerceTypes`, `CyGameTextMgr`, `ModderGameOptionTypes`, etc. |
| `import CvUtil` | `Assets/Python/CvUtil.py` (Blob SHA: `acba85485f5d5f0a24e490dd6f7fa11fe0ac6ac6`) | Utility helpers (debug redirection, messaging, translator/global references). Although imported, this specific file does not directly call any function or symbol from `CvUtil`; the import ensures potential side-effects (e.g., hooking exception handler, global initializations). |

No other explicit imports appear. Implicit objects (like `CyTranslator()`) come from `CvPythonExtensions`.

## 3. Global Singletons / Module-Level Aliases

```python
GC = CyGlobalContext()
GAME = GC.getGame()
```
- `GC` caches the global context to avoid repeated `CyGlobalContext()` calls.
- `GAME` caches the global game object for quicker access (`CyGame` instance).
- These are used across all methods for performance and readability.

## 4. Class: `CvGameUtils`

This class provides the Python override points expected by the engine. Methods names match callback signatures looked up by name in the DLL (configured in `PythonCallbackDefines.xml` in standard Civ4 mod architecture).

### 4.1 `__init__`

```python
self.fScoreFreeMod = GC.getDefineINT("SCORE_FREE_PERCENT") / 100.0
self.SCORE_POPULATION_FACTOR = GC.getDefineINT("SCORE_POPULATION_FACTOR")
self.SCORE_LAND_FACTOR       = GC.getDefineINT("SCORE_LAND_FACTOR")
self.SCORE_TECH_FACTOR       = GC.getDefineINT("SCORE_TECH_FACTOR")
self.SCORE_WONDER_FACTOR     = GC.getDefineINT("SCORE_WONDER_FACTOR")

self.BASE_CAPTURE_GOLD       = GC.getDefineINT("BASE_CAPTURE_GOLD")
self.CAPTURE_GOLD_PER_POP    = GC.getDefineINT("CAPTURE_GOLD_PER_POPULATION")
self.CAPTURE_GOLD_RAND1      = GC.getDefineINT("CAPTURE_GOLD_RAND1")
self.CAPTURE_GOLD_RAND2      = GC.getDefineINT("CAPTURE_GOLD_RAND2")
self.CAPTURE_GOLD_MAX_TURNS  = GC.getDefineINT("CAPTURE_GOLD_MAX_TURNS")

self.iNationalMint   = GC.getInfoTypeForString("BUILDING_NATIONAL_MINT")
self.iHimejiCastle   = GC.getInfoTypeForString("BUILDING_HIMEJI_SAMURAI_CASTLE")
```

#### Data Sources and Effects:
- `getDefineINT` pulls integer values from XML global defines (typically `GlobalDefines.xml` / `GlobalDefinesAlt.xml` if used by mod).
- These constants parametrize scoring and capture gold formulas.
- `getInfoTypeForString` resolves string tags (defined in XML like `CIV4BuildingInfos.xml`) to internal integer IDs. The buildings referenced:
  - `BUILDING_NATIONAL_MINT`: Mod-specific building that massively amplifies capture gold (×10 when active in captured city).
  - `BUILDING_HIMEJI_SAMURAI_CASTLE`: Mod-specific wonder/building that suppresses pillage and capture gold benefits (defensive economic deterrent).

If lookups fail they return `-1` (engine convention). This code assumes they exist; absence would produce logic anomalies (e.g., `hasBuilding(-1)` should return `False` normally).

### 4.2 `canBuild(self, argsList)`

**Signature / Engine Context:** Called by the DLL when validating whether a build action (worker order) is permitted on a map tile.

**Args Deconstruction:**
```python
iX, iY, iBuild, iPlayer = argsList
```
- `iX`, `iY`: Tile coordinates.
- `iBuild`: Build action type ID (e.g., constructing improvement, route, or special modded action).
- `iPlayer`: Player ID initiating.

**Logic Flow:**
1. Retrieves plot: `CyPlot = GC.getMap().plot(iX, iY)`
2. Checks if:
   - Plot exists.
   - Plot has no existing bonus (`getBonusType(-1) < 0`).
   - Plot is not water.
3. Fetches build info: `GC.getBuildInfo(iBuild).getType()` returns a type string like `"BUILD_BONUS_SOMEBONUS"`.
4. If the build type prefix matches `"BUILD_BONUS_"`, it interprets this as a *bonus placement build* (a mod feature allowing certain units to place resources).
   - Determines bonus type: substring from index 6 (NOTE: `'BUILD_'` length is 6; the code intentionally slices `"BUILD_BONUS_X"` as `szType[6:]` → yields `"BONUS_X"` which a subsequent `getInfoTypeForString` uses to get the bonus ID).
   - Conditions to allow:
     - Valid bonus (`iBonus > -1`)
     - Player has at least one "available" (tracked resource stock / mod mechanic): `getNumAvailableBonuses(iBonus)` (non-vanilla extension method)
     - And either:
       - Modder option `MODDERGAMEOPTION_GREATER_GREAT_FARMER` enabled (bypasses tile suitability)
       OR
       - Plot can naturally host the bonus `plot(...).canHaveBonus(iBonus, False)`
   - If all true → return `1` (explicit allow, short-circuit)
   - Else → return `0` (disallow)
5. If conditions for special handling do not apply → returns `-1` (meaning: "defer to the DLL's normal evaluation").

**Gameplay Impact:**
- Adds custom logic for placing strategic resources through special builds (e.g., Great Farmer or similar concept in C2C).
- Allows mod game options to relax placement constraints.

### 4.3 `cannotMaintain(self, argsList)`

**Purpose:** Determines if a city cannot continue maintaining ("running") a particular process (non-unit, non-building city allocation that converts hammers to something else—gold, beakers, culture, espionage).

**Args:**
```python
CyCity, iProcess = argsList
```

**Procedure:**
1. Null guard: if `CyCity` falsy logs debug prints and returns `False` (meaning "cannot maintain" is False → so it can maintain).
2. Local `aMap` defines process progression sequences for each economic category:
   - e.g., `"WEALTH": ["PROCESS_WEALTH_MEAGER", "PROCESS_WEALTH_LESSER", "PROCESS_WEALTH"]`
   - Provides a *tiered hierarchy* of processes (Meager → Lesser → Standard). This is mod-added complexity; vanilla Civ4 has only one base process per type.
3. Retrieves team's tech context: `CyTeam = GC.getTeam(CyCity.getTeam())`.
4. `TYPE = GC.getProcessInfo(iProcess).getType()` yields string like `"PROCESS_WEALTH_LESSER"`.
5. Validates it contains underscore (pattern requirement).
6. Extracts second token after first underscore: `KEY = TYPE.split("_")[1]` → `"WEALTH"`, `"RESEARCH"`, etc.
7. If `KEY` not in `aMap`: returns `False` (no restriction).
8. Iterates the ordered list `aMap[KEY]`:
   - Sets a `bFound` flag when reaching the current process.
   - After finding the current process, examines the *next higher* process in the list:
     - Resolves its ID.
     - Checks its tech prerequisite.
     - If tech is satisfied (or none required) → returns `True` meaning "cannot maintain (current)" because a superior-tier process is now available; city should probably upgrade or the UI should block staying on lower-tier? (Interpretation: the name `cannotMaintain` is somewhat inverted—returning `True` indicates maintenance should be prevented because a better-tier process is unlocked.)
     - Otherwise returns `False`.
9. If it never finds a higher tier: returns `False`.

**Gameplay Effect:**
- Enforces automatic phasing out / discouragement of lower-tier processes once superior versions become valid (streamlines player micro).
- Ties process availability to technology progression.

**Subtlety:**
- The early `return True` only fires for the *next* tier after current; it does not scan multiple up-tiers— but sequencing ensures linear progression.

### 4.4 `calculateScore(self, argsList)`

**Args:**
```python
iPlayer, bFinal, bVictory = argsList
```
Where:
- `iPlayer`: Player ID.
- `bFinal`: Boolean indicating end-of-game or a final scoring context.
- `bVictory`: Indicates whether the player achieved victory (affects victory bonus scaling).

**Scoring Model Components (all dynamic compared to vanilla):**
- Categories: Population, Land, Tech, Wonders.
- Each category uses:
  - Initial global value (at game start): `GAME.getInitPopulation()`, etc.
  - Maximum observed or potential end-state: `GAME.getMaxPopulation()`, etc.
  - Turn progress interpolation: When `bFinal AND bVictory`, a `fTurnRatio = currentTurn / estimateEndTurn` is used to scale the maximum values in a *non-linear* fashion:
    - If initial > 0: exponential interpolation `iInitial * (iMax / iInitial)**fTurnRatio`
    - Else linear interpolation
  - A "free fraction" buffer: `fFree = iMax * fFreePercent` where `fFreePercent = SCORE_FREE_PERCENT / 100.0`
  - Factor weighting per component: `SCORE_*_FACTOR` defines relative contribution to final output.
  - Victory multiplier: `(100 + SCORE_VICTORY_PERCENT)/100` (only if `bVictory`).
  - Handicap multiplier (only if `bFinal`): 
    ```
    fFinal = (100 + SCORE_HANDICAP_PERCENT_OFFSET + GameHandicap * SCORE_HANDICAP_PERCENT_PER) / 100
    ```
- Each component contribution:
  ```
  temp = FACTOR * fVictory * fFinal
  temp *= (PlayerComponentScore + fFree) / (fFree + iMax)
  ```
  Added into cumulative `score`.

**Return:** `int(score)` truncated toward zero.

**Effects:**
- Smooths early or partial-game evaluation by time-adjusting perceived max values (reducing distortions when comparing in-progress games).
- Integrates handicap scaling to reward higher difficulty or adjust fairness.
- Bolsters victory turn weighting.

**Dependencies:**
- Player methods: `getPopScore()`, `getLandScore()`, `getTechScore()`, `getWondersScore()` (DLL side).
- Global defines influence scaling (mod balancing lever).

**Strategic Impact:**
- Encourages balanced development (each category weighted).
- Victory timing influences final scoreboard; earlier victories may produce different normalized scaling.

### 4.5 `doPillageGold(self, argsList)`

**Args:**
```python
CyPlot, CyUnit = argsList
```
Returns gold gained from pillaging an improvement.

**Logic:**
1. If the plot owner exists and owns (has constructed anywhere) the `Himeji Samurai Castle` building, pillaging yields `0` (defensive economy denial mechanic).
2. Base pillage gold potential: `iTemp = GC.getImprovementInfo(CyPlot.getImprovementType()).getPillageGold()`
3. Two independent random draws:
   ```
   gold = Rand(iTemp) + Rand(iTemp)
   ```
   Using `GAME.getSorenRandNum(range, "ContextString")`.
4. Applies unit pillage modifier: `gold += CyUnit.getPillageChange() * gold / 100.0`
5. If the *pillaging unit's owner* has `Himeji Castle`, doubles the gold (`gold *= 2`).
6. Returns `int(gold)`.

**Resulting Dual Role of Himeji Samurai Castle:**
- Protects your owned tiles (others get 0 while pillaging your territory).
- Empowers your offensive pillaging (double yield) if you own it and are the pillager.

**Balance Considerations:**
- Two random draws produce broader distribution (triangular-ish) vs single uniform.
- Improvement-specific `getPillageGold()` forms base variability.

### 4.6 `doCityCaptureGold(self, argsList)`

**Args:**
```python
CyCity, iOwnerNew = argsList
```
Computes lump-sum gold from capturing a city.

**Steps:**
1. If the *defender/original owner* has `Himeji Samurai Castle` → yield `0`. (Strong anti-conquest economic protection.)
2. Start with `BASE_CAPTURE_GOLD`.
3. Add: `population * CAPTURE_GOLD_PER_POPULATION`.
4. Add two random gold injections: `Rand(CAPTURE_GOLD_RAND1)` + `Rand(CAPTURE_GOLD_RAND2)`.
5. Time scaling:
   - `iMaxTurns = CAPTURE_GOLD_MAX_TURNS`
   - If > 0, compute turns since *this city* was last acquired: `GAME.getGameTurn() - CyCity.getGameTurnAcquired()`
   - If the city was recently acquired (iTurns < iMaxTurns), scale down linearly: `gold *= iTurns / iMaxTurns`
   - This prevents farming repeated large capture gold from rapidly swapping cities ("recapture abuse").
6. If the city currently has an active `National Mint`, multiply gold by 10. (Extremely high reward; likely balanced by rarity or conditions.)
7. Return `int(gold)`.

**Combined Building Dynamics:**
- `Himeji Samurai Castle`: denies capture gold when defending; double pillage on offense.
- `National Mint`: amplifies capture plunder if present and active (the capturing side benefits because gold is computed pre-ownership switch? Code references `CyCity.isActiveBuilding(self.iNationalMint)`, which evaluates pre-capture state—so the mint belonging to defender enriches the attacker).

### 4.7 `getWidgetHelp(self, argsList)`

**Args:**
```python
eWidgetType, iData1, iData2, bOption = argsList
```

**Purpose:** Provides context-sensitive tooltip/help strings for *many* widget types. This is invoked by the UI layer. Strings are localized through `CyTranslator` or via text manager methods.

**Primary Branches:**

1. `if eWidgetType == WidgetTypes.WIDGET_HELP_RELIGION`
   - When `iData1 == -1` returns a "none" culture level text `"TXT_KEY_CULTURELEVEL_NONE"`.

2. `elif eWidgetType == WidgetTypes.WIDGET_PYTHON`  
   - This is a general-purpose widget type whose sub-meaning is distinguished by `iData1`.
   - Extensive `elif` ladder processes specific `iData1` codes. Many of these codes correspond to:
     - World Builder (WB) tools
     - Encyclopedia/Pedia categories
     - Game concept category displays
     - Unit / city / improvement context hovers
     - Special mod screens (corporation, civics, military)
   - Notable blocks:

#### 4.7.A `iData1 == 1027`
Returns `"TXT_KEY_WB_PLOT_DATA"` (World Builder plot data tooltip).

#### 4.7.B `iData1 == 1029`
Subswitch on `iData2` enumerates categories. For `iData2 == 0`, constructs a multiline string listing scriptable Python event hook names (game events recognized by event manager):
- `onFirstContact`, `onChangeWar`, `onVassalState`, `onCityAcquired`, `onCityBuilt`, `onCultureExpansion`, `onGoldenAge`, `onEndGoldenAge`, `onGreatPersonBorn`, etc., concluding with `onPlotRevealed`.

This block acts as in-UI documentation of event hooks (useful for scenario designers using the Platy Builder—evidenced by returning `"Platy Builder\nVersion: 4.17b"` for `iData2 == 9`).

Each subsequent `iData2` numeric value maps to localized text constants:
- Tech category: `"TXT_KEY_PEDIA_CATEGORY_TECH"`
- Project category: `"TXT_KEY_PEDIA_CATEGORY_PROJECT"`
- Unit + Cities: concatenated two translations
- Promotion category, City Data, Buildings, Events, River Placement, Improvement, Bonus, Plot Type, Terrain, Routes, Feature, Build City Mission, Add Buildings, Religion, Corporations, Espionage, Game Options, Sensibility, Add Units, Territory, Erase All Plots, Repeatable, Starting Plot, Info Screen, Trade.

#### 4.7.C `iData1 == 1041 / 1042 / 1043`
World Builder unit command tooltips: kill, skip, done, fortify, wait.

#### 4.7.D Blocks `6785`, `6787`, `6788`
Project help, process description, route description (with `-1` mapping to "none").

#### 4.7.E City Hover Text (`iData1` in `7200..7299`)
Dynamic verbose city summary tooltips (only when `GAME.GetWorldBuilderMode()` returns true):
- Name, population
- Capital/government center markers
- Trade connection icon
- Religions (holy city or presence) using religious chars
- Corporations (HQ or branch)
- Defense values (current vs max)
- Food storage / threshold / surplus
- Production progress (with process vs production item distinction)
- Great People rate & progress
- Culture progress and threshold; handles `cultureThreshold == 0` fallback
- Commerce breakdown per type in `CommerceTypes.NUM_COMMERCE_TYPES`
- Maintenance cost (times 100 formatting)
- Lists of Buildings vs Wonders:
  - Uses `isLimitedWonder(i)` (NOTE: this function is NOT defined in this file; it must exist in another Python module loaded into global namespace, likely a utility for distinguishing world/national wonders. If missing, this would raise a `NameError`. Its presence is assumed.)
  - Collects and sorts two lists
- Font formatting and color tags inserted (e.g., `[COLOR_BUILDING_TEXT]`).

Perf Concern: Each hover iterates all buildings (`for i in xrange(GC.getNumBuildingInfos())`), which could be large in C2C. Acceptable in debug/WB mode but might be expensive if reused outside.

#### 4.7.F Subsequent `iData1` Groups (7869–7882, 8201–8206, 8299–8400)
These map to encyclopedia / pedia help fetchers:

| iData1 | Purpose | Method Called |
|--------|---------|---------------|
| 7869 | Religion info | `CyGameTextMgr().parseReligionInfo` |
| 7870 | Building help | `getBuildingHelp` |
| 7871 | Tech help (with none case) | `getTechHelp` |
| 7872 | Civilization info (mod multiplies encoded iData2) | `parseCivInfos` (extract civ via `iData2 % 10000`) |
| 7873 | Promotion help | `getPromotionHelp` |
| 7874 | Feature help (with modular encoding) | `getFeatureHelp` |
| 7875 | Terrain help | `getTerrainHelp` |
| 7876 | Leader traits | `parseLeaderTraits` |
| 7877 | Improvement help | `getImprovementHelp` |
| 7878 | Bonus (resource) help | `getBonusHelp` |
| 7879 | Specialist help | `getSpecialistHelp` |
| 7880 | Yield description | `GC.getYieldInfo(iData2).getDescription()` |
| 7881 | Commerce description | `GC.getCommerceInfo(iData2).getDescription()` |
| 7882 | Build description | `GC.getBuildInfo(iData2).getDescription()` |
| 8201 | Corporation info | `parseCorporationInfo` |
| 8202 | Military screen unit summary | `getUnitHelp` (with -1 = "All Units") |
| 8299–8400 | Specific unit hover; builds rich unit help plus debug IDs in WB mode | `getSpecificUnitHelp` plus coordinates |
| 8205 / 8206 | Civic info + upkeep (or "No Upkeep") | `parseCivicInfo`, `getUpkeepInfo` |

**Return Default:** Empty string if no branch matches.

**General Patterns:**
- Defensive handling of `iData2 == -1` mapping to "none".
- Encoding technique: `% 10000` used to extract sub-ID when composite integers encode multiple pieces of info (common Civ4 Python pattern).

### 4.8 Unreferenced / Implicit Symbols

| Symbol | Origin | Usage Context |
|--------|--------|---------------|
| `WidgetTypes` | Civ4 engine enum | UI dispatch in `getWidgetHelp` |
| `ModderGameOptionTypes.MODDERGAMEOPTION_GREATER_GREAT_FARMER` | Mod-defined enum (in DLL or XML) | Bonus placement gating override |
| `CommerceTypes.NUM_COMMERCE_TYPES` | Enum count | Commerce iteration in city hover |
| `isLimitedWonder(i)` | External Python function (not defined here) | Determines classification into Wonders vs Buildings |
| `CyTranslator`, `CyGameTextMgr`, `CyInterface`, etc. | `CvPythonExtensions` | Localization and help text generation |
| Color/Text tokens like `[ICON_FOOD]`, `[ICON_DEFENSE]` | Translation system / font icon mapping | UI glyph insertion |
| Font tags `<font=3>` etc. | Civ4 UI markup | Tooltip formatting |
| Color tags `[COLOR_WARNING_TEXT] ... </color>` | UI color macros | Emphasis in tooltips |

If any of these are absent or renamed in the mod environment, runtime errors or empty strings appear. The file assumes full engine-provided context.

## 5. Cross-File / System Interactions

| Mechanism | Interaction |
|-----------|-------------|
| Global Defines | Balance levers: scoring and capture/pillage gold rely solely on XML-driven numeric values. Mod pack maintainers adjust defines without changing Python. |
| Buildings | `National Mint` & `Himeji Samurai Castle` IDs resolved at init → performance optimization (no repeated string lookups). |
| Game Options | Modder option enables more permissive bonus placement (system-level custom expansion). |
| World Builder Mode | Several UI augmentations (city and unit debug overlays) only render if `GAME.GetWorldBuilderMode()` is true—ensures players are not overloaded in normal play. |
| Tech Prereqs for Processes | `cannotMaintain` queries process tech prerequisites, promoting dynamic progression of process tiers. |
| Randomization | `GAME.getSorenRandNum(range, "Context")` ensures reproducibility under Civ4's synchronized RNG system (important for multiplayer determinism). |
| Score Calculation | Possibly influences Hall of Fame, end screens, internal ranking algorithms; more nuanced than standard BtS, especially with turn-ratio interpolation. |

## 6. Comparison to Vanilla Civilization IV (Key Mod Extensions)

| Aspect | Vanilla Behavior | Mod Extension Present Here |
|--------|------------------|----------------------------|
| Resource (Bonus) Placement Builds | Limited, usually via specific Great Person actions | Generalized `BUILD_BONUS_*` pattern with game option override |
| Process Tiers | Single process per type | Multi-tier (Meager → Lesser → Standard) enforced upgrading |
| Score Scaling | Linear components; less dynamic interpolation | Time-ratio exponential interpolation of maxima plus handicap and victory multipliers |
| Pillage Gold | Single randomization + improvement base | Dual random draws + unit modifier + building-based suppression/doubling |
| Capture Gold | Population + randomness | Adds anti-abuse recency scaling + ×10 building amplification + building-based suppression |
| UI Help | Standard Pedia + some widget help | Extensive World Builder introspection (events list, building/wonder categorization, debug IDs) |
| Defensive Economic Building | Not in default | Himeji Samurai Castle denies enemy loot and enhances own pillaging |
| Extreme Loot Amplifier | None equivalent | National Mint multiplies capture gold by 10 |

## 7. Edge Cases and Potential Pitfalls

| Area | Issue | Notes |
|------|-------|-------|
| `isLimitedWonder` | Not imported or defined locally | Must exist in global namespace (likely provided by another imported module early in load order). Failure would raise `NameError` during city tooltip generation. |
| Division by Zero | Score denominators guard with `if fDiv:` | Safe; no crash risk there. |
| Missing Building Types | If `getInfoTypeForString` returns -1, logic still functions (build checks fail gracefully) except semantics change (no doubling/suppression). |
| Negative Random Ranges | Assumes defines are non-negative; if a define is 0, random yields 0 (acceptable). |
| Performance in City Hover | Iterating all buildings every hover | Mitigated by restriction to WB mode. |
| Unicode / Localization | Strings built by concatenating localized tokens; if any token missing → fallback or blank. |
| RNG Determinism | Uses SorenRand (engine-provided) — stable for network sync. |
| Tech Progression Race Condition | If process definitions changed mid-game (unlikely), `cannotMaintain` logic expects stable ordering. |

## 8. Design Patterns Observed

- Caching IDs & defines in `__init__` reduces repeated lookups (common Civ4 Python performance technique).
- Return signaling in `canBuild`: using negative to delegate to DLL maintains compatibility with standard engine expansion.
- Rich tooltip generation centralized in one method—expedites mod iteration (one file to extend for new widget IDs).
- Leverages polymorphic "info" objects (improvement, route, building, civic) through consistent `getXInfo()` pattern.

## 9. Method-by-Method Micro Walkthrough (Line References)

| Lines | Method / Block | Key Operations |
|-------|----------------|----------------|
| 14–29 | `__init__` | Load scoring factors, capture/pillage gold parameters, resolve special building IDs |
| 30–50 | `canBuild` | Intercepts build placement for resource-seeding builds; conditional allow / deny / defer |
| 52–86 | `cannotMaintain` | Enforces process tier progression via tech gating |
| 88–164 | `calculateScore` | Composite interpolated scoring system (population, land, tech, wonders) |
| 166–182 | `doPillageGold` | Pillage gold with building-based suppression/doubling and unit modifier |
| 185–206 | `doCityCaptureGold` | Capture gold formula with time-since-acquisition scaling and building multipliers |
| 208–513 | `getWidgetHelp` | Comprehensive tooltip dispatch; handles religion, Python categories, WB tools, city/unit hovers, encyclopedia objects, civics |

## 10. External Functions / Objects Referenced but Not Defined Here

| Name | Expected Source | Role |
|------|-----------------|------|
| `isLimitedWonder` | Another Python module (often `CvGameUtils` companion, or a global loaded earlier—possibly `BugUtil`/`C2CUtil`) | Distinguishes wonders from regular buildings |
| `ModderGameOptionTypes` enum | Exposed via DLL (C++ mod extension) | Custom mod option gate |
| `CyGameTextMgr` | Engine | Formats verbose object help |
| `CyTranslator` | Engine | Localized string fetch |
| All `GC.getXInfo()` classes | XML-driven info objects | Provide description, stats, char icons, prerequisites |

## 11. Gameplay Balance Levers Centralized Here

| Mechanic | Tuning Variables |
|----------|------------------|
| Player Score Weighting | `SCORE_POPULATION_FACTOR`, `SCORE_LAND_FACTOR`, `SCORE_TECH_FACTOR`, `SCORE_WONDER_FACTOR`, `SCORE_FREE_PERCENT`, `SCORE_VICTORY_PERCENT`, handicap offsets |
| Pillage Yield | Improvement XML `PillageGold`, building (`Himeji`) presence |
| City Capture Yield | `BASE_CAPTURE_GOLD`, `CAPTURE_GOLD_PER_POPULATION`, `CAPTURE_GOLD_RAND1`, `CAPTURE_GOLD_RAND2`, `CAPTURE_GOLD_MAX_TURNS`, buildings (`National Mint`, `Himeji`) |
| Process Tier Activation | Tech prereqs on tiered process XML entries |
| Bonus Placement | Availability count (resource stock mechanic), `MODDERGAMEOPTION_GREATER_GREAT_FARMER`, tile suitability rules |

## 12. In-Game Player Experience Impact

- Players notice more nuanced score trajectories (especially mid-game) due to interpolated maxima.
- Strategic building (Himeji / National Mint) directly alters economic warfare outcomes.
- City recapture exploitation reduced by time-scaling gold.
- Worker or Great Person resource placement is broadened and optionally liberalized by mod option.
- World Builder and debugging experience enhanced: deep city and unit introspection tooltips.
- Process management encourages upgrading economic conversion processes rather than leaving obsolete forms running indefinitely.

## 13. Potential Extension Points

| Area | How to Extend |
|------|---------------|
| Add new process tier | Add to `aMap` structure; ensure XML process with correct naming convention `PROCESS_<KEY>_<TIER>` and tech prereq |
| Additional score dimension | Duplicate pattern in `calculateScore`: retrieve initial/max, apply free fraction, factor define |
| New widget tooltip | Add `elif` branch in `getWidgetHelp` keyed to new `iData1` code |
| Alternative pillage modifiers | Insert after randomization; possibly unit promotion synergy |
| Additional capture scaling (e.g. era-based) | Adjust inside `doCityCaptureGold` before final return |

## 14. Code Quality / Style Observations

- Mixed indentation style (tabs) consistent within file.
- Compact one-line `if ...: return` patterns for early exits.
- Uses Python 2 constructs (`xrange`, print without parentheses, `unicode` checks). This is expected: Civ4 Python environment is Python 2.4/2.5 era.
- Magic numeric widget IDs are hard-coded; a constant table could improve maintainability, but tradition in Civ4 modding often accepts this for performance/expediency.

## 15. Risk Assessment If Modified Incorrectly

| Mistake | Consequence |
|---------|-------------|
| Returning `0` instead of `-1` in `canBuild` default | Many build actions may become erroneously blocked |
| Setting `CAPTURE_GOLD_MAX_TURNS` to very large or 0 | Very large: scaling seldom applies; 0: code path removes time-scaling, enabling exploit potential |
| Removing `Himeji` checks | Alters balance; defense vs offense economic interplay lost |
| Misspelling process names in `aMap` | `cannotMaintain` fails to detect sequences; obsolete tiers never flagged |
| Changing random ranges to negative | Runtime errors or 0-only returns |
| Removing `int()` casts | UI might display floats where ints expected (score, gold) |

## 16. Summary

`CvGameUtils.py` is a central customization layer for Caveman2Cosmos, providing:
- Enhanced economic warfare mechanics (pillage/capture gold with building interplay).
- Advanced scoring model mindful of temporal progression and difficulty.
- Process tier management ensuring technological evolution in economic conversion behaviors.
- Rich, context-sensitive UI information enhancing mod usability and world-building.
- Infrastructure for custom resource placement expanded beyond vanilla limitations.

Its design leverages Civ4's Python callback system and integrates deeply with mod-specific XML definitions and custom DLL extensions.

## 17. Exhaustive Line-Level Commentary (Condensed Reference)

(Refer to section numbers above for conceptual explanations.)

| Lines | Commentary |
|-------|------------|
| 1–4 | Header comments; original Firaxis attribution. |
| 6–7 | Imports engine API + `CvUtil` side-effects. |
| 9–10 | Cache global context and game instance. |
| 14–29 | Initialize scoring and economic constants plus key building IDs. |
| 30–50 | Custom build gating for bonus placement, returns tri-state outcome (-1 delegate / 1 allow / 0 deny). |
| 52–86 | Tiered process continuation gating; promotes progression. |
| 88–164 | Layered score computation with interpolation and scaling factors. |
| 166–182 | Pillage gold double-random + building influences. |
| 185–206 | Capture gold accumulation with population, randomness, temporal decay, building multipliers. |
| 208–513 | Comprehensive widget help system branching on IDs and types; includes WB introspection, encyclopedia, civic, corporation, unit, culture, terrain, feature, process, building, tech, religion, bonus, specialist, yield, commerce, and debug overlays. |

All symbols have been addressed; no block omitted.

