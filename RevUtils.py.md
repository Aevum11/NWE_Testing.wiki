# Caveman2Cosmos / Revolution Mod – `RevUtils.py` Deep-Dive

This document provides an exhaustive, meticulous, line-by-line / block-by-block functional and semantic analysis of the file:

File: `Assets/Python/Revolution/RevUtils.py`  
Commit: `ab2022fee24c7f5e89e4d07d85076a682a69d413`  
Blob SHA: `a1a536005b03ffbe7ce9ef6bda8cb2488bc38af2`  

Author attribution in header: `jdog5000` (original Revolution mod author) – Version 1.5.

The purpose of this module is to supply utility logic supporting the Civilization IV: BTS "Revolution" system as integrated into the Caveman2Cosmos (C2C) mod. It orchestrates:
- Plot search and unit relocation
- City clearing, uprisings, and rebel spawning support
- Civic / trait / building contribution to revolutionary or stability indices
- Bribery and revolution index mitigation
- Tech inheritance mechanics
- Player/civilization identity mutation (leader/civ change)
- Computation of war odds for AI or rebel decision logic
- Cultural assignment for new political entities
- Formatting helper for city name lists (UI string assembly)

The module interfaces heavily with Civilization IV’s Python API via `CvPythonExtensions` (which exposes `CyGlobalContext`, `CyGame`, `CyMap`, `CyCity`, `CyUnit`, etc.) and with other Revolution-related subsystems.

---

## 1. Imports and Their Origins

| Import Statement | Associated File / Module (Expected Path) | Purpose / Exposed Objects (Contextual) |
|------------------|-------------------------------------------|----------------------------------------|
| `from CvPythonExtensions import *` | Core Civ4 Python API module (distributed with the game SDK). Not part of the mod repository itself. | Provides game engine classes: `CyGlobalContext`, `CyGame`, `CyCity`, enumerations (`TechTypes`, `UnitAITypes`, `MissionTypes`, `DomainTypes`, etc.), and access to info tables (`getNumUnitInfos()`, etc.). |
| `import CivicData` | Likely `Assets/Python/Revolution/CivicData.py` (not retrieved in tool result—standard Revolution component). | Expected to define `civicLists`: structured mapping of civic option categories to available civics for comparative evaluation (used to determine whether a "better" civic exists for doubling penalties). |
| `import RevData` | Likely `Assets/Python/Revolution/RevData.py`. | Provides storage/retrieval helpers for persistent Revolution-related state (`getCityVal`, `setCityVal`). Used for caching bribe costs and recording bribe turns. |
| `import BugCore` | Part of the BUG / BULL framework (`Assets/Python/BUG` subtree). | Supplies configuration wrapper accessors such as `BugCore.game.Revolution` and `BugCore.game.RevDCM` returning option objects (e.g., thresholds defined in user-configurable INI/XML). |
| `import DynamicCivNames` | Likely `Assets/Python/Revolution/DynamicCivNames.py` (or similar). | Responsible for recalculating civilization names dynamically after civic / leader changes (rename logic after `changeCiv`). |

If any of these paths differ (e.g., relocated in C2C), the functional intent remains consistent with legacy Revolution mod structure. The provided retrieval attempt for `CivicData.py` failed (not available via the provided single fetch); thus, details are inferred from usage patterns.

---

## 2. Global Singletons and Configuration Handles

```python
GC = CyGlobalContext()
GAME = GC.getGame()
TRNSLTR = CyTranslator()
RevOpt = BugCore.game.Revolution
RevDCMOpt = BugCore.game.RevDCM
```

- `GC`: Access point to *all* XML-defined data and global enumerations.
- `GAME`: The `CyGame` object (turn, speed, players, RNG).
- `TRNSLTR`: Localization lookup for text keys.
- `RevOpt`: Revolution mod user options (e.g., instigation threshold, denial turn lengths).
- `RevDCMOpt`: Combined Revolution & DCM (Dale’s Combat Mod) option aggregator (e.g. dynamic civ names toggle).

Global mutable variables:
- `gameSpeedMod`: Cached modifier derived from current game speed (affecting some scaling logic).
- `revInstigatorThreshold`: Threshold for instigated rebellions (fetched from options).
- `deniedTurns`: Number of turns for penalties after refusing a revolutionary demand.

---

## 3. Initialization

```python
def init():
    global revInstigatorThreshold, deniedTurns, gameSpeedMod
    gameSpeedMod = None
    revInstigatorThreshold = RevOpt.getInstigateRevolutionThreshold()
    deniedTurns = RevOpt.getDeniedTurns()
```

Resets cached speed modifier and refreshes dynamic thresholds from configuration. Must be called after options loaded (e.g., on game start or reload) to keep thresholds in sync.

---

## 4. Generic Helper Functions

### 4.1 `getGameSpeedMod()`
Computes a scaling factor relative to the EPIC baseline:

1. Fetches current `GameSpeedInfo`.
2. Sums `SpeedPercent + HammerCostPercent` (these two define time and production pacing).
3. Sets `gameSpeedMod = 200 / combined`.
   - If epic were (say) 100+100 = 200 → mod = 1.0
   - Faster speeds cause higher denominator → lower mod
4. Caches in module-level `gameSpeedMod`.

Used where gameplay rates require normalization.

### 4.2 `doRefortify(iPlayer)`
Loops over every unit group of the given player:
- For groups with units whose head unit has fortify turns > 0:
  - Resets group activity to sleep and sends a fortify mission notification again (re-asserting fortified status).
Practical effect: After a player takeover (e.g., human control shift), ensures previously fortified defenders visually and logically re-register as fortified.

### 4.3 `plotGenerator(startPlot, maxRadius)`
A generator that enumerates map plots in expanding square “rings” (radius 0 → maxRadius):
- Yields `[radius, plotObject]`.
- Handles X/Y wrapping for cylindrical / toroidal maps.
- Order: center first, then perimeter ring top/bottom rows, then left/right columns excluding corners to avoid duplication.

This utility underpins all radial spatial searches (spawn site selection, city search, culture propagation, etc.).

### 4.4 `getNumDefendersNearPlot(...)`
Counts defender units belonging to `iPlayer` within a given range:
- Optionally excludes origin plot or city plots.
- Summation uses each plot’s `getNumDefenders(iPlayer)` (game core classification).

Used for:
- Assessing local garrison strength (for rebellion suppression, spawn weighting, or AI calculations).

### 4.5 `getClosestCityXY(...)`
Radial search for nearest owned city.
- Skips base plot if `bIncludeBase=False`.
- Returns `[x,y]` coordinate pair or `None`.

Used for fallback relocation (e.g., moving expelled units when clearing a captured/revolting city).

### 4.6 `getSpawnablePlots(...)`
Purpose: Determine valid nearby plots for spawning units (rebels, retreat relocations, naval fallback, etc.).

Signature in retrieved file is truncated at line 156:
```
def getSpawnablePlots( iPlotX, iPlotY, pSpawnPlayer, bLand = True, bIncludePlot = True, bIncludeCities = False, bIncludeForts = False, bSameArea = True, iRange = 2, iSpawnPlotOwner = -1, bCheckFo[...]
```
The subsequent body references:
- `bCheckForEnemy`
- `bAtWarPlots`
- `bOpenBordersPlots`

Therefore the *full* signature almost certainly includes additional boolean parameters:
Likely (based on historical Revolution mod versions):
```
..., bCheckForEnemy = True, bAtWarPlots = False, bOpenBordersPlots = False
```

Function behavior (where code intact):
- Builds a candidate list while:
  - Matching land/water requirement (`bLand` inverted check: `(bLand == pPlot.isWater())` eliminates mismatch).
  - Optionally excluding cities, forts, impassable tiles, base tile.
  - Restricting to same area (continent) if `bSameArea`.
  - Rejecting if hostile units present when `bCheckForEnemy`.
  - Accepting ownership rules: either unrestricted (iSpawnPlotOwner < 0) OR owner consistent with allowed owners:
    - `iSpawnPlotOwner`, original base owner, or Neutral (-1).
  - Optionally allows plots whose owners are at war or have open borders depending on `bAtWarPlots` and `bOpenBordersPlots`.

Returns a list of `[x, y]` coordinates.

Usage contexts:
- Retreat relocation (post city clearance).
- Water unit fallback search.
- Potential rebel spawning zones near unrest.

### 4.7 `getEnemyUnits(...)`
Collects all units on a plot that are at war with the specified `iEnemyOfPlayer`:
- Optional domain filtering.
- `bOnlyMilitary=True` enforces `canFight()` (excludes workers, settlers).
Used for evacuation / purge operations.

### 4.8 `getPlayerUnits(...)`
Returns units on a plot owned by `iPlayer` (optional domain restriction). Complementary to `getEnemyUnits`.

### 4.9 `moveEnemyUnits(...)`
Relocates all enemy land units on a plot to a target location or destroys those that cannot legally move (e.g., naval units on land if `bDestroyNonLand`).
- Optional injury mechanic: calculates new damage using randomized formula with caps at 90 HP and no reduction below existing damage.
- Siege retention: `bLeaveSiege=True` keeps bombard-capable units in place.
- Non-land or illegal movers may be killed (`kill(False, iEnemyOfPlayer)`).

Used during forced evacuations (e.g., city flip / rebellion where a foreign garrison must be expelled).

### 4.10 `moveEnemyUnits2(...)`
Variant with additional support for optionally moving AIR domain units if the destination is valid (city or can legally enter).
- Does NOT kill non-land/air units automatically—safer variant for multi-domain contexts.

### 4.11 `clearOutCity(pCity, pPlayer, pEnemyPlayer)`
High-level expulsion logic:
1. Finds a nearby friendly city (max radius 25).
2. If none: fallback to spawnable land plots first same-area then broader search.
3. Moves enemy land (and optionally air) units using `moveEnemyUnits2`.
4. Separately handles naval units – searches for water plots to relocate them.
5. Makes use of multiple nested `getSpawnablePlots` calls with varying constraints.

NOTE: Retrieved lines are truncated at 289 and 303 where parameters are cut. Assumed pattern consistent with `bCheckForEnemy=True`.

In-game effect: When a revolution / flip occurs, occupying foreign units are forcibly displaced to a safe fallback site or destroyed (if no legal fallback). This preserves game balance by preventing instant recapture or exploit positioning.

---

## 5. Revolution / Unit Allocation Helpers

### 5.1 `getHandoverUnitTypes(CyCity)`
Determines a standard set of unit types to “hand over” (e.g., to a new rebel civ or secession event):
Returns: `[WorkerUnitType, BestDefender, CounterUnit, AssaultUnit]`
Selection logic:
- Filters: must be land domain, require a tech (exclude primitive placeholders), not globally or player limited.
- Uses `CyCity.canTrain()` for local production viability.
- Defender preference: Highest combat among `UNITAI_CITY_DEFENSE`.
- Counter preference: Highest combat with `UNITAI_COUNTER`.
- Assault: Highest combat with `UNITAI_ATTACK`.
Fallback hierarchy ensures all slots populated, default worker via `GC.getUNIT_WORKER()` and base combat fallback `"UNIT_CLUBMAN"` if none.

### 5.2 `getUprisingUnitTypes(CyCity)`
Builds a *weighted list* of viable violent uprising unit types:
- Only land units without global/player build caps.
- Must have at least 1 combat strength.
- Must have unit combat class `"UNITCOMBAT_COMBATANT"` (via `hasUnitCombat`).
- Weight proportional to `iCombat/4 + 1`.
Returned list contains duplicates; selecting a random element yields probability weighted by combat rating. Supports escalating power of uprising stacks.

### 5.3 `computeWarOdds(...)`
Estimates war likelihood between two players in an area:
Returns: `[warOdds, CyTeamA, CyTeamB]`

Factors:
- Immediate returns if same team (-50) or already at war (100).
- Adjusts for vassal/master relationships with special allowances for rebellion (`allowBreakVassal`).
- Diplomatic attitude modifies score: Furious +50 → Friendly -50.
- Relative power: whole-area or fallback to empire-level `getPower()`. Discrete thresholds produce additive or subtractive war odds.
- City count advantage in area: minor bonus.
- Trait-based aggression (checks `"TRAIT_AGGRESSIVE"`).
- Rebel flag on attacker gives +10.
- Cap at 100.

Used by Revolution AI or emergent civ logic to decide whether a breakaway or civil war faction initiates hostilities.

---

## 6. Technology Inheritance

### 6.1 `giveTechs(toPlayer, fromPlayer)`
Mechanic: Transfers most technologies from a source (parent civ) to a new or splinter civ while excluding several of the most expensive (to preserve relative advancement asymmetry).

Process:
1. Ensures recipient’s team has only one member (prevents abuse if in alliance/team).
2. Clears all existing tech ownership from recipient (ensures clean inheritance logic).
3. Builds list of all techs held by source.
4. Tracks N = (5 + 0–3 random) "most costly" techs using a dynamic minimal-cost-tracking structure (`costlyTechs`).
5. "Most expensive" set added to `bestTechs`.
6. For those techs: grants partial research progress (random up to 75% cost).
7. For others: full acquisition.

In-game effect: New emergent civs start as *credible but slightly behind*—maintains challenge & fairness.

---

## 7. City-Level Revolution Mitigation and Controls

### 7.1 `giveCityCulture(CyCity, iPlayer, newCityVal, newPlotVal)`
Applies culture seeding:
- If player's city culture below `newCityVal`, set it directly.
- Computes cultural radius (2 or 3 depending on city culture level).
- For each tile in radius: assigns scaled plot culture = `newPlotVal / (2*radius)` (central tile full value).
Used during city handover to establish fresh cultural foothold and border control.

### 7.2 `isCanBribeCity(CyCity)`
Returns `[boolEligible, ReasonOrNone]` based on revolution index thresholds:
- If Revolution Index > 1700 → cannot (likely already violent).
- If too low (<450 and local <8) → no need.
Otherwise → bribe possible.

### 7.3 `computeBribeCosts(CyCity)`
Generates and caches a three-tier bribe cost list (small, medium, large):
Formula components:
- `fBaseCost = (RevIdx + 16*LocalRevIdx + 3*NumRevolts) * (Pop^1.1) / 8`
- `fMod = (1 + Era - 9 / (8.1 + Pop^1.3)) / 3` (complex diminishing-return / era scaling; note operator precedence: `1 + CyPlayer.getCurrentEra() - 9 / (...)` → the division only applies to the 9 term)
- Adjust for game speed (multiplied by `SpeedPercent / 100`).
- Halved for AI-controlled players (`if not isHuman()`).
- Minimum enforced cost 3.
- Tier scaling: `[2/3 base, 1x base, 5/3 base]`.

Stores list in city RevData cache (`'TurnBribeCosts'`).

### 7.4 `bribeCity(CyCity, bribeSize)`
Applies bribe effect:
- Accepts `'Small' | 'Med' | 'Large'`.
- Each tier reduces revolution index multiplicatively plus a flat subtraction, with increasingly longer `RevolutionCounter` (cooldown):
  - Small: 90% - 10, counter +5
  - Medium: 80% - 25, counter +7
  - Large: 70% - 50, counter +10
- Resets TurnBribeCosts cache and logs `'BribeTurn'`.
Invalid size prints error (unhandled string).

In-game effect: Financial bribes dampen unrest temporarily and defer immediate revolt recurrence.

---

## 8. Revolution Index (RevIdx) Support

### 8.1 `getModNumUnhappy(CyCity, fWarWearinessMod)`
Computes adjusted unhappy population metric factoring war weariness:
- `iMod = int(fWarWearinessMod * Pop * WarWearinessPercentAnger / 1000)`
- Base: `angryPopulation - iMod - 1`. If result < 1, fallback to `(unhappyLevel - happyLevel)`.
Used to evaluate local unrest pressure.

### 8.2 `doRevRequestDeniedPenalty(CyCity, iHomeArea, iRevIdxInc=100, bExtraHomeland=False, bExtraColony=False)`
Applies penalties when player refuses a revolutionary demand:
- Caps local index used in scaling at 20.
- Distinguishes homeland vs colony area (`bHome`).
- If colony/homeland modifier flags active, multiplies change: `1.5*iRevIdxInc + 12*local`, min `.75*iRevIdxInc`.
- Without modifiers: `iRevIdxInc + 12*local`, min `.75*iRevIdxInc`.
- Adds anger timer: ensures at least `3*deniedTurns`, but caps additional increment to `2*deniedTurns`.
- Sets revolution counter delay by `deniedTurns`.
In-game effect: Repeated refusals accelerate revolution odds and prolong anger durations, especially in sensitive regions.

### 8.3 `computeCivSizeRaw(iOwnedPlots)` and `computeCivSize(player)`
Compute:
- A scaled size index relative to map's equitable plot-per-player baseline.
- An "effective radius" approximating territorial cohesion or reach: `((.5*iOwnedPlots + .5*fPlotsRatio) / 3.4)**.5`
- `computeCivSize` adds era modifier `(0.85 - 0.20*era)` floored at 0, making earlier-era civ size relatively amplified (helps early empires feel “larger” in stability comparisons).
These metrics may feed distance unrest, national pressure, or eligibility for breakaways.

---

## 9. Player / Civ Identity Mutation

### 9.1 `changeCiv(playerIdx, newCivType=-1, newLeaderType=-1, teamIdx=-1)`
(Team parameter unused in this snippet—possibly legacy or prepared for extended logic.)

Effects:
- If civ type differs and valid: `player.changeCiv(newCivType)`; triggers dynamic civ name rebuild if enabled.
- If leader type differs: clear name (forces recalculation by game) and invoke `changeLeader`.
Used for:
- Splinter states adopting a different cultural template.
- Leader personality shifts due to political overhaul or event.

### 9.2 `changePersonality(playerIdx, newPersonality=-1)`
Assigns a new AI personality:
- If unspecified, performs weighted random selection:
  - Penalizes selection for personalities already used by live players (halves value).
  - Skips Barbarian leader.
- Sets new personality with `setPersonalityType`.

This allows dynamic re-flavoring of emergent factions, rebels, or post-revolution governments.

### 9.3 `changeHuman(newHumanIdx, oldHumanIdx)`
Transfers human control and refortifies new player's units.
Used when a human player assumes control of a rebel civ or vice versa.

---

## 10. Civic-Based Revolution / Stability Modulation

These functions examine selected civics across civic option categories (e.g., Government, Legal, Labor, Economy, Religion, Society, etc.). They aggregate contributions to local (city) revolution pressure or national stability.

Important convention note:
- Positive returned “effects” often represent *destabilizing* pressure (requiring subtraction elsewhere).
- The code sometimes negates effects (e.g., `-myCivic.getRevIdxNational()`) to turn penalty into a stability metric.
- `posList` and `negList` are semantically inverted depending on context:
  - In `getCivicsRevIdxLocal`:  
    - Negative civicEffect (<0) appended to `posList` (meaning “good” for stability).  
    - Positive civicEffect (>0) appended to `negList` (meaning “bad”).
  This duality must be tracked carefully when presenting UI summaries.

### 10.1 `getCivicsRevIdxLocal(pPlayer)`
Returns `[localRevIdx, posList, negList]` where:
- `localRevIdx` sums `myCivic.getRevIdxLocal()`.
- Civic penalties may be doubled if:
  - A currently chosen civic has low Labor Freedom or Democracy Level AND a better alternative exists (function inspects `CivicData.civicLists[optionType]`).
- Output lists store tuples `(value, description)`.
Used to determine city-level discontent modifiers from civic choices.

### 10.2 `getCivicsCivStabilityIndex(pPlayer)`
Returns `[civStabilityIdx, posList, negList]`:
- Aggregates `-myCivic.getRevIdxNational()` (inverse sign: lower national rev index → stability up).
- Doubles negative benefits if “better alternative exists” logic triggered (same criteria as local function but applied to national dimension).
Used for empire-level stability diagnostics.

### 10.3 `getCivicsHolyCityEffects(pPlayer)`
Returns `[goodEffect, badEffect]`:
- Sums `RevIdxHolyCityGood()` and `RevIdxHolyCityBad()` from each civic.
Used to scale special religious revolution pressure or advantages tied to holy cities.

### 10.4 `getCivicsReligionMods(pPlayer)`
Returns `[goodMod,badMod]`:
- Aggregates `RevIdxGoodReligionMod()` and `RevIdxBadReligionMod()`.
Likely applied multiplicatively elsewhere to factions with religious alignment or heresy tensions.

### 10.5 `getCivicsNationalityMod(pPlayer)`
Sums `getRevIdxNationalityMod()` across all civics. Reflects nationalism vs separatist pressures.

### 10.6 `getCivicsViolentRevMod(pPlayer)`
Sums `getRevViolentMod()`; influences the chance that a revolt becomes violent vs peaceful.

### 10.7 Civic Path Change Detection Helpers

These evaluate opportunity or status for civic-induced reform:

| Function | Return / Meaning |
|----------|------------------|
| `canDoCommunism(pPlayer)` | `[True, civicType]` if a communism civic is available but not yet adopted. |
| `canDoFreeSpeech(pPlayer)` | Similar for free speech civic. |
| `isFreeSpeech(pPlayer)` | Boolean check if currently using a Free Speech civic. |
| `isCanDoElections(pPlayer)` | True if any current civic allows conducting elections (affecting governance events). |

### 10.8 Freedom / Democracy / Labor / Environment Levels

Each pair of functions follows pattern:  
`getX(pPlayer)` returns `[currentLevel, optionType]`  
`getBestX(pPlayer, optionType)` returns `[bestPossibleLevel, civicType]`  

Categories:
- Religious Freedom
- Democracy Level
- Labor Freedom
- Environmental Protection

These support advisory event triggers (“Adopt better civic to calm unrest”) and severity scaling (doubling penalties if far below available normative standard).

---

## 11. Trait-Based Revolution / Stability Metrics

Patterns mirror civic versions:

| Function | Purpose |
|----------|---------|
| `getTraitsRevIdxLocal(pPlayer)` | Sums `Trait.getRevIdxLocal()` into local revolution pressure. |
| `getTraitsCivStabilityIndex(pPlayer)` | Sums inverted `Trait.getRevIdxNational()` for stability. |
| `getTraitsHolyCityEffects(pPlayer)` | Holy city good/bad trait adjustments. |
| `getTraitsReligionMods(pPlayer)` | Good/bad religion revolution modifiers. |

Convention again: positive traitEffect stored in “neg” list, negative in “pos” to reflect beneficial vs harmful in context of revolution indices.

Traits likely include mod-added ideological or personality tags that influence unrest (e.g., “Oppressive”, “Enlightened”, etc., in extended C2C set).

---

## 12. Building-Based Revolution / Stability Metrics

| Function | Details |
|----------|---------|
| `getBuildingsRevIdxLocal(CyCity)` | Iterates all active buildings in a city, summing `BuildingInfo.getRevIdxLocal()`. Each building effect appended to pos/neg classification analogous to previous patterns. |
| `getBuildingsCivStabilityIndex(player)` | For every building type: calculates `-getRevIdxNational() * countNumBuildings(iBuilding)`; aggregates to empire-level stability. |

This allows specialized buildings to either soothe or incite revolutionary tendencies at both local and national levels (e.g., Courthouse reduces national unrest pressure, Secret Police HQ increases repression side effects, etc.).

---

## 13. Text Utility

### 13.1 `getCityTextList(...)`
Builds a natural-language list of city names with localized conjunctions:
Parameters:
- `cityList`: iterable of `CyCity`
- Prefix toggles: `bPreCity`, `bPreCitizens`
- Formatting knobs: separators, second-term insert, penultimate handling (unused param `penUlt` appears vestigial—no referencing inside function).
- Grammar inflection: `bPostIs` chooses between singular “is” and plural “are” depending on number of cities and whether referencing citizens vs cities.

Localization keys used:
- `TXT_KEY_REV_CITIES_OF`
- `TXT_KEY_REV_CITY_OF`
- `TXT_KEY_REV_CITIZENS_OF`
- `TXT_KEY_REV_AND`
- `TXT_KEY_REV_ARE`
- `TXT_KEY_REV_IS`

This underpins dynamic event messages (“The citizens of X, Y and Z are restless”).

---

## 14. Data Flow / Inter-Function Relationships

| Source | Consumes | Description |
|--------|----------|-------------|
| `plotGenerator` | Many radial search consumers (`getNumDefendersNearPlot`, `getClosestCityXY`, `giveCityCulture`, `getSpawnablePlots`) | Core spatial enumerator. |
| `getSpawnablePlots` | `clearOutCity` | Candidate relocation zones. |
| `getEnemyUnits` | `moveEnemyUnits`, `moveEnemyUnits2`, `clearOutCity`, `getSpawnablePlots` (enemy presence gate) | Defines hostile unit set for removal or filtering. |
| `moveEnemyUnits2` | `clearOutCity` | Executes displacement phase. |
| `getHandoverUnitTypes`, `getUprisingUnitTypes` | (Elsewhere in revolution event handlers; not in this file) | Provide units for rebel emergence, handovers. |
| Civic / Trait / Building metric functions | (Elsewhere) Revolution index calculators / UI summaries | Feed stability and revolt probability heuristics. |
| `computeBribeCosts`, `bribeCity` | UI + player action resolution | Cost caching and bribery effect. |
| `RevData` calls | `computeBribeCosts`, `bribeCity` | Persistence between turns to prevent recomputation or overlapping bribes. |
| `changeCiv` | `DynamicCivNames` | Ensures post-change renaming logic fires. |
| `computeWarOdds` | (Likely rebel AI targeting) | Decides if aggression plausible. |

---

## 15. Edge Cases, Potential Issues, and Observations

1. **Truncated Function Signatures (Tool Retrieval Artifact):**  
   - `getSpawnablePlots` and lines within `clearOutCity` show `bCheckFo[...]` etc. The code depends on variables like `bCheckForEnemy`, `bAtWarPlots`, `bOpenBordersPlots`. They must be parameters but are truncated. Any static analysis must treat them as externally provided booleans with defaults.

2. **Operator Precedence in `computeBribeCosts`:**  
   `fMod = (1 + CyPlayer.getCurrentEra() - 9 / (8.1 + iPop**1.3)) / 3`  
   The `9 / (8.1 + ...)` divides only the 9. If intent was `(1 + era - 9) / (...)`, parentheses were required. Current formula grows rapidly with era → could be deliberate.

3. **List Polarity Semantics:**  
   In multiple functions `posList` holds negative values (beneficial reductions), `negList` holds positive (harmful increases). A UI layer must invert or label clearly to avoid player confusion.

4. **Hard-Coded Thresholds:**  
   - `isCanBribeCity`: 1700 (violent threshold), 450 (no-need floor). These are magic numbers possibly tuned for C2C’s larger scale. Could be externalized.

5. **Randomness and Reproducibility:**  
   - Use of `GAME.getSorenRandNum` with consistent string seeds (e.g., `'Rev: Wound retreating units'`) ensures deterministic outcomes under Civ's seeded RNG for replays.

6. **Potential Performance Considerations:**  
   - Frequent full-iteration over `GC.getNumUnitInfos()` / `GC.getNumBuildingInfos()` can be heavy in C2C’s expanded XML set. Caching or lazy evaluation could improve large-turn performance.

7. **Exception Handling:**
   - Only one explicit `try/except` for `basePlot.area()` (handles cases like off-map or invalid plot references). Elsewhere assumptions made that objects are valid.

8. **Resilience:**
   - Functions return safe defaults (`[0, [], []]`, `[False, None]`) when inputs invalid or players/cities absent. This prevents cascade failures in event-driven contexts.

9. **Non-Use of `teamIdx` in `changeCiv`:**
   - Provided but not consumed. Could reflect earlier designs for moving to a different team or is a placeholder for future expansion.

10. **Cultural Radius Logic in `giveCityCulture`:**
    - Only distinguishes between culture level > 2 → radius 3 else radius 2. If mod expands culture levels beyond vanilla thresholds (C2C does), further granularity might be desirable.

11. **`penUlt` Parameter in `getCityTextList`:**
    - Unused; potential leftover from an earlier design to customize penultimate conjunction.

12. **Fixed Upper Cap in Wound Calculation:**
    - Injuries capped at 90 damage (never killing directly). Leaves enemy units crippled but alive—encourages relocation logic rather than silent destruction.

---

## 16. In-Game Behavioral Summary

| Gameplay Theme | How This File Contributes |
|----------------|---------------------------|
| Emergent Civil Wars / Secessions | Supplies unit selection (`getHandoverUnitTypes`), territorial viability (`getSpawnablePlots`), cultural seeding (`giveCityCulture`), war evaluation (`computeWarOdds`). |
| Rebel Uprisings | Determines spawn pool (`getUprisingUnitTypes`), calculates local destabilization (civics, traits, buildings), and bribery mechanics. |
| Stability System | Aggregates localized and national modifiers from civics, traits, buildings, religion, nationalism, environmental policy, labor, democracy, etc. |
| Player Interaction | Allows bribery to postpone revolt (`bribeCity`), view prospective cost tiers, observe emergent demands (elsewhere fed by these computations). |
| Dynamic Identity | Enables post-revolt re-theming (change civ name, leader, personality). |
| AI & Strategic Logic | Guides whether aggression post-split is plausible (war odds), determines safe relocation for expelled units, ensures visual fortification continuity after player handoffs. |
| User Interface | Provides formatted city list text for messages or notifications. |

---

## 17. Function-by-Function Reference Table (Condensed)

| Function | Returns | Core Side Effects |
|----------|---------|------------------|
| `init()` | None | Resets thresholds and speed mod. |
| `getGameSpeedMod()` | float | Caches game speed scaling. |
| `doRefortify(iPlayer)` | None | Re-applies fortify state on units. |
| `plotGenerator(plot, r)` | generator | Spatial iteration. |
| `getNumDefendersNearPlot(...)` | int | Counts defending units. |
| `getClosestCityXY(...)` | `[x,y]` or None | Finds nearest owned city. |
| `getSpawnablePlots(...)` | list of `[x,y]` | Finds valid spawn/retreat tiles. |
| `getEnemyUnits(...)` | list of `CyUnit` | Filters hostile units. |
| `getPlayerUnits(...)` | list of `CyUnit` | Filters friendly units. |
| `moveEnemyUnits(...)` | None | Relocates or kills invalid movers. |
| `moveEnemyUnits2(...)` | None | Relocates with air handling. |
| `clearOutCity(...)` | None | Evacuates captured/converted cities. |
| `getHandoverUnitTypes(CyCity)` | list(unitTypes) | Picks representative archetypes. |
| `getUprisingUnitTypes(CyCity)` | weighted list | Probabilistic unit pool for uprisings. |
| `computeWarOdds(...)` | `[odds, teamA, teamB]` | AI war likelihood evaluation. |
| `giveTechs(toPlayer, fromPlayer)` | None | Transfers tech set (partial on top-tier). |
| `giveCityCulture(...)` | None | Seeds culture. |
| `isCanBribeCity(CyCity)` | `[bool, reason]` | Bribe eligibility. |
| `computeBribeCosts(CyCity)` | 3-int list | Computes and caches bribe tiers. |
| `bribeCity(CyCity, size)` | None | Applies rev index reduction. |
| `getModNumUnhappy(...)` | int | Derived unrest metric. |
| `doRevRequestDeniedPenalty(...)` | None | Penalizes refusal event. |
| `computeCivSizeRaw(plots)` | `[size, radius]` | Size metrics (raw). |
| `computeCivSize(player)` | `[size, radius]` | Size metrics (era-adjusted). |
| `changeCiv(...)` | True | Changes civ type/leader. |
| `changePersonality(...)` | None | New AI personality. |
| `changeHuman(new, old)` | None | Transfers human control. |
| All `getCivics*` | vary | Summation of civic influences. |
| All `getTraits*` | vary | Summation of trait influences. |
| All `getBuildings*` | vary | Summation of building influences. |
| `getCityTextList(...)` | str | Localized city list phrase. |

---

## 18. Missing External Context (Explicit Acknowledgment)

While this analysis traces every visible dependency and semantic path **inside `RevUtils.py`**, some referenced behaviors originate in other modules not retrieved here (e.g., `CivicData`, `RevData`, `DynamicCivNames`, `BugCore`). Their roles have been inferred based on long-standing Revolution/BUG/BULL architectural patterns. Any deep internal mechanics (e.g., how `RevData` persists values—likely dictionary keyed by city ID or script data object) are outside the scope of the directly supplied source but have been described to the extent practical.

---

## 19. Potential Refactoring Opportunities (Observational)

(Provided for completeness; not part of original spec but useful for maintainers.)
- Consolidate repeated doubling logic for civic penalties into a helper.
- Replace magic numbers with named constants (e.g., REV_BRIBE_VIOLENT_THRESHOLD = 1700).
- Cache frequently iterated static arrays (unit infos, building infos) with pre-filtered sets.
- Clarify list polarity naming: rename `posList` → `beneficialList`, `negList` → `harmfulList` for readability.
- Ensure full parameter signature in `getSpawnablePlots` is explicit and documented (avoid truncated/implicit behavior).
- Consider adjusting `computeBribeCosts` formula parenthesis if original intention differs.

---

## 20. Summary Statement

`RevUtils.py` functions as the systemic backbone for Revolution mechanics in Caveman2Cosmos, supplying computational, spatial, cultural, economic, and political utilities that enable dynamic civil fragmentation, stability analysis, and reactive player tools (like bribery). It bridges raw XML-driven civics/traits/buildings definitions with emergent gameplay behaviors (uprisings, secessions, government reform). Every aspect—from unit relocation to cultural seeding and war odds—contributes to making internal political struggle a simulation layer parallel to diplomacy and warfare.

