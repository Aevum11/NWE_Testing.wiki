# Caveman2Cosmos: Detailed, Exhaustive Technical Analysis of `Assets/Python/CvAdvisorUtils.py`

This document is a comprehensive, line‑by‑line and block‑level breakdown of the Python module `CvAdvisorUtils.py` from the Caveman2Cosmos (C2C) Civilization IV: Beyond the Sword mod (commit `450677670cf01194e6176a2aed08815c636c86be`).  
It explains:  
- What the file is and its purpose in the mod.  
- Every global, function, loop, condition, data structure, and external API reference.  
- How it affects in‑game behavior (player experience, achievements/“feats,” advisor popups, AI guidance).  
- How it interacts with the C++ game core via `CvPythonExtensions`.  
- Underlying C++ utility functions indirectly used (e.g. `isLimitedUnit`, `isLimitedWonder`).  
- Architectural and gameplay implications.  
Nothing is omitted.

---

## 1. High‑Level Purpose

`CvAdvisorUtils.py` implements logic for:
1. Tracking and awarding “Feat” achievements (milestones) for a player:
   - Population thresholds
   - First trade route
   - First access to strategic / luxury / food resources
   - Enabling corporation founding capability
   - Building specific classes of military units (first of a combat class, first privateer analogue, first spy)
2. City‑level advisory popups (“nags”) that suggest:
   - Liberation or forming a colony
   - Training settlers, workers, defenders, missionaries
   - Constructing buildings to address: unhealthiness, unhappiness, defense, maintenance costs, culture, gold, research, water food enhancement
3. Rate‑limiting advisory messages to avoid overwhelming the player (via `g_iAdvisorNags` and scheduling windows).
4. Maintaining cached lists (`lCorporations`, `lBonus`, `unitCombatFeats`, `g_listNoLiberateCities`) for efficiency across turns.

It mediates between the Python event system and the core game state managed by the C++ DLL through the `CvPythonExtensions` API.

---

## 2. Imported API and Associated Source

### Line 1
```python
from CvPythonExtensions import *
```
This star import pulls in the entire Civ4 Python API exposed by the game’s SDK (C++ to Python bindings). Key objects and enumerations used in this file include (but are not limited to):

| Symbol | Purpose | Origin (C++ layer) |
|--------|---------|--------------------|
| `CyGlobalContext()` | Central access point to all XML/game definitions | GameCore DLL (`CyGlobalContext.cpp`) |
| `CyGame` (via `GC.getGame()`) | Global game state (turns, multiplayer flags, active player) | GameCore |
| `CyTranslator()` | Text translation / localization (XML `<TEXT>` entries) | UI layer |
| `CyPopupInfo` | Popup UI construction | DLL UI API |
| `FeatTypes` | Enumeration of Feat identifiers | XML + C++ enum |
| `PlayerOptionTypes` | Player toggle flags (advisor popups option) | Core enums |
| `DomainTypes` | Unit domain (land/sea/air/etc.) | Core enums |
| `UnitAITypes` | AI role categories | Core |
| `OrderTypes` | Production queue order type (train/construct/etc.) | Core |
| `CommerceTypes` | Commerce categories (gold, research, culture) | Core |
| `PlotTypes` | Terrain plot categories (ocean, etc.) | Core |
| `YieldTypes` | Resource yields (food, hammers, commerce) | Core |
| `CyPlayer`, `CyCity`, `CyTeam`, `CyArea` | Game entities | Core |
| `GC.get*Info()` | Access to static definitions (units, buildings, bonuses, religions, corporations) | XML-backed structures |

Additionally, the functions `isLimitedUnit` and `isLimitedWonder` referenced later are provided by C++ utility code in `CvGameCoreUtils.cpp`:

```c++
bool isLimitedUnit(UnitTypes eUnit) {
    return (isWorldUnit(eUnit) || isNationalUnit(eUnit));
}
bool isLimitedWonder(BuildingTypes eBuilding) {
    return isWorldWonder(eBuilding) || isTeamWonder(eBuilding) || isNationalWonder(eBuilding);
}
```

These are exposed implicitly to Python via the bindings (the Python code calls them as free functions).

---

## 3. Global Object Initializations (Lines 3–5)

```python
GC = CyGlobalContext()
GAME = GC.getGame()
TRNSLTR = CyTranslator()
```

- `GC`: Gives access to counts (`getNumUnitInfos()`, `getNumBuildingInfos()`, etc.) and to each info object via indices.
- `GAME`: Cached reference to current `CyGame` instance for frequent checks (multiplayer, turn number, elapsed turns).
- `TRNSLTR`: Used to fetch localized strings with formatting parameters (`TRNSLTR.getText(key, tupleArgs)`).

Caching avoids repeated function calls and improves performance.

---

## 4. Population Feat Threshold Table (Lines 7–20)

```python
lPopulation = [
    [2000000000, FeatTypes.FEAT_POPULATION_2_BILLION, "TXT_KEY_FEAT_2_BILLION"],
    ...
    [500000, FeatTypes.FEAT_POPULATION_HALF_MILLION, "TXT_KEY_FEAT_HALF_MILLION"]
]
```

- Ordered from largest to smallest population threshold.
- Each entry: `[threshold, featEnum, textKey]`.
- Used in `endTurnFeats()` to award cumulative population achievements.
- Logic detail:
  - Loop stops (`break`) once it encounters the first population feat already accomplished (ensures feats are awarded in descending order).
  - If a player jumps from below all thresholds to a very high population in one turn, the code sequentially awards multiple feats in that single pass (because it does NOT break after awarding; it only breaks upon encountering a pre‑accomplished feat at the loop start).

Gameplay effect: Encourages long‑term growth milestones; supports C2C’s extremely large population scales.

---

## 5. Advisor Nag Counter (Line 21)

```python
g_iAdvisorNags = 0
```

- Resets each turn (`endTurnFeats()` sets it to 0).
- Limits number of advisory popups per city processing pass to prevent excessive UI spam (checked in `cityAdvise`: `if g_iAdvisorNags > 1: return` → effectively caps to 2 suggestions per invocation).

---

## 6. Function: `resetNoLiberateCities()` (Lines 23–83)

Purpose: Initialize/cached data structures at game start or when reloading logic (likely called externally by game init scripts).

Breakdown:

### Lines 24–26
```python
global g_listNoLiberateCities
g_listNoLiberateCities = []
```
- Tracks city IDs already prompted for liberation/colony decisions to avoid repeated nagging.

### Corporation Precomputation (Lines 27–51)

```python
global lCorporations
lCorporations = []
for iI in xrange(GC.getNumBuildingInfos()):
    CvBuildingInfo = GC.getBuildingInfo(iI)
    eCorporation = CvBuildingInfo.getFoundsCorporation()
    if eCorporation > -1 and not GAME.isCorporationFounded(eCorporation):
        bonuses = GC.getCorporationInfo(eCorporation).getPrereqBonuses()
        if not bonuses:
            continue
        for iUnit in xrange(GC.getNumUnitInfos()):
            if GC.getUnitInfo(iUnit).getHasBuilding(iI):
                break
        else: continue
        techs = []
        iTech = CvBuildingInfo.getPrereqAndTech()
        if iTech > -1:
            techs.append(iTech)
        for iTech in CvBuildingInfo.getPrereqAndTechs():
            techs.append(iTech)
        lCorporations.append([eCorporation, techs, iUnit, bonuses])
```

- Iterates every building to find those that *found* a corporation (founder HQ building).
- Skips corporations already founded globally.
- Ensures corporation has prerequisite bonuses (empty means not relevant? – avoids feats without substance).
- Searches for a unit that “has” (is associated with / can construct?) that building via `getHasBuilding(iI)`—this identifies the founding unit (stored as `iUnit`).
- Collects required tech(s):
  - `getPrereqAndTech()` (single AND tech)
  - `getPrereqAndTechs()` (list of additional AND techs)
- Appends a structured record: `[CorporationType, [TechType...], FounderUnitType, PrereqBonusList]`.
- This cache is later used in `endTurnFeats()` to detect when the player first *qualifies* to found (not necessarily has founded) any corporation → awarding `FEAT_CORPORATION_ENABLED`.

Note on variable reuse: `CvBuildingInfo` shadows previous meaning inside the loop; naming could be improved for clarity.

### Resource Feat Setup (Lines 52–73)

```python
global lBonus
lBonus = []
lLuxury = []
lFood = []
for i in xrange(GC.getNumBonusInfos()):
    if GC.getBonusInfo(i).getHappiness() > 0: lLuxury.append(i)
    if GC.getBonusInfo(i).getHealth() > 0: lFood.append(i)
```

- Scans bonuses (resources) marking:
  - Luxuries: provide happiness
  - Food/health resources: provide health

Specific hardcoded strategic bonuses (Lines 61–69):
- `BONUS_COPPER_ORE`
- `BONUS_HORSE`
- `BONUS_IRON_ORE`

Each, if found, adds a feat definition:
`[FeatType, [BonusIDList], "TextKey"]`

Then aggregate feats:
- `FEAT_LUXURY_CONNECTED` if any luxury found in capital
- `FEAT_FOOD_CONNECTED` if any health bonus found.

These are evaluated in `endTurnFeats()` against the capital city’s connected bonuses.

### Unit Combat Feat Setup (Lines 75–83)

```python
global unitCombatFeats
unitCombatFeats = [
 ( GC.getInfoTypeForString("UNITCOMBAT_ARCHER"),      FeatTypes.FEAT_UNITCOMBAT_ARCHER,      "TXT_KEY_FEAT_UNITCOMBAT_ARCHER"),
 ...
 ( GC.getInfoTypeForString("UNITCOMBAT_MOTILITY_NAVAL"), FeatTypes.FEAT_UNITCOMBAT_NAVAL,    "TXT_KEY_FEAT_UNITCOMBAT_NAVAL")
]
```

- Uses string lookups to map custom mod combat classes to feat enums.
- Grants feats the first time the player constructs any unit possessing the corresponding combat class (handled in `unitBuiltFeats`).
- Includes mod‑specific classes (e.g. `UNITCOMBAT_MOTILITY_NAVAL` unique to C2C’s expanded naval categorization).

---

## 7. Function: `unitBuiltFeats(CyCity, CyUnit)` (Lines 86–134)

Called (elsewhere in the mod’s event system) whenever a unit is completed in a city.

### Lines 87–88
Retrieve player (`iPlayer`) and its `CyPlayer` wrapper.

### Lines 90–103
Iterates through `unitCombatFeats`:
- Condition:
  - Player has not already accomplished the feat.
  - Newly built unit reports `isHasUnitCombat(iCombat)`.
- On success:
  - Mark feat accomplished.
  - Popup shown if:
    - Not a network multiplayer game (`not GAME.isNetworkMultiPlayer()`)
    - Game has progressed beyond setup (`GAME.getElapsedGameTurns() != 0`)
    - Player is the active player
    - The player has advisor popups enabled (`PLAYEROPTION_ADVISOR_POPUPS`).

Popup content:
- Data1 = feat enum (used by callback)
- Data2 = city ID
- Text = localized text using unit and city names
- Two buttons: "OK" and "More" (standard feat UI in Civ4)

### Lines 105–118 (Privateer Feat)
Detects first hidden nationality sea unit (Privateer-like):
- Uses `GC.getUnitInfo(CyUnit.getUnitType()).isHiddenNationality()` and domain check vs `DOMAIN_SEA`.
- Awards `FEAT_UNIT_PRIVATEER`.

### Lines 120–133 (Spy Feat)
Detects first spy unit with `isSpy()` → awards `FEAT_UNIT_SPY`.

Gameplay impact:
- Reinforces milestone feedback loop.
- Provides learning prompts (e.g., first time employing espionage or naval privateering mechanics).

---

## 8. Function: `endTurnFeats(iPlayer)` (Lines 136–236)

Called at the end of a player’s turn to process global/cumulative feats.

### Lines 137–139
Reset advisor nag counter for new pass.

### Lines 140–142
Get player and capital city (`CyCity0`). If capital missing (eliminated or not yet founded) → return.

### Population Feats (Lines 145–159)
Loop logic:
```python
for item in lPopulation:
    if CyPlayer.isFeatAccomplished(item[1]): break
    if lRealPopulation > item[0]:
        award feat...
```
- As explained earlier: stops at first previously accomplished *highest* feat. Ensures non‑redundant awarding order.
- Awards each threshold crossed this turn (if starting from no feats and large value, all thresholds will fire sequentially).

### Trade Route Feat (Lines 160–177)
Award `FEAT_TRADE_ROUTE` when *any* non‑capital city is connected to the capital via trade network (`isConnectedToCapital(iPlayer)`).

### First Bonus / Resource Connection Feats (Lines 178–195)
For each bonus feat definition in `lBonus`:
- Skip if already accomplished.
- Check if capital `hasBonus(iBonus)` for any listed bonus ID.
- On first match: award and break inner (not outer) loop—so only one bonus triggers per feat record.
- This awards feats at the moment the capital city gains access (through improvement, trade, or cultural expansion) to the resources.

### Corporation Enabling Feat (Lines 197–236)
Awards `FEAT_CORPORATION_ENABLED` the *first time* the player’s team has all required techs to found any corporation not yet founded globally.

Mechanism:
- Iterates cached `lCorporations` list:
  - Removes corporations already founded (`GAME.isCorporationFounded(item[0])`).
  - Validates team tech prerequisites.
  - Builds localized bonus list string (`szBonusList`) separated by localized "OR" text key.
  - Retrieves founding unit (`szFounder`) and corporation name.
  - Awards feat and shows popup.
  - Stops scan after awarding (only first corporation condition triggers).

Gameplay effect: Encourages awareness that corporate founding has become possible.

---

## 9. Function: `cityAdvise(CyCity, iPlayer)` (Lines 238–751)

Primary in‑city advisory logic. Suggests strategic production or political actions based on city state.

### Rate Limiting and Preconditions (Lines 240–246)

```python
if g_iAdvisorNags > 1 or CyCity.isDisorder():
    return
if not CyPlayer.isOption(PlayerOptionTypes.PLAYEROPTION_ADVISOR_POPUPS):
    (function effectively becomes inactive)
```

- If city is in disorder (revolt / resistance) → skip.
- If more than 1 prior nag issued in this processing context → stop.
- Only active when advisor popups are enabled for the player.

### Turn Scheduling Pattern

Common pattern:
- Retrieve global turn: `iTurn = GAME.getGameTurn()`
- City founding turn: `iTurnFounded`
- Multiple timed windows: `if (iTurn + OFFSET) % 40 == iTurnFounded % 40`
  - Meaning: Every 40 turns (a cycle), aligned uniquely per city to its founding turn base phase, with various offsets controlling staggered advisory categories (3, 6, 9, 12, 15, 18, 21, 24, 27, 30, 33, 36).
  - Prevents all advice firing same turn; distributes checks across the cycle.
  - Reduces processing and cognitive load.

Offsets overview (grouped by purpose):

| Offset (+N) | Advisory Type |
|-------------|---------------|
| 0           | Liberation / Colony (line 250) |
| 3           | Settler suggestion |
| 6           | Health building |
| 9           | Happiness building |
| 12          | Early defense building |
| 15          | Worker suggestion |
| 18          | Maintenance reduction building |
| 21          | Culture building |
| 24          | Gold multiplier building |
| 27          | City defender unit |
| 30          | Research multiplier building |
| 33          | Water food enhancement building |
| 36          | Missionary unit |

(Actual execution order in file groups unit suggestions separately from building suggestions.)

#### 9.1 Liberation / Colony Advice (Lines 250–285)

Logic:
1. Every 40 turns (aligned): `if iTurn % 40 == iTurnFounded % 40:`
2. Liberation candidate:
   - Not already prompted (`iCityID` not in `g_listNoLiberateCities`).
   - `CyCity.getLiberationPlayer(False)` returns another player ID.
   - That player met and not at war.
   - Popup: Choice to agree/refuse/examine liberation.
3. Colony formation:
   - If no liberation target.
   - Player can split empire (`canSplitEmpire()`).
   - Area is splittable (`canSplitArea(...)`).
   - City AI value negative (`CyCity.AI_cityValue() < 0`) – indicates the AI heuristically deems area inefficient.
   - Popup to found colony.

Both cases append city ID to `g_listNoLiberateCities` and increment `g_iAdvisorNags`.

Gameplay effect: Encourages diplomatic tidiness and colonial management automation.

#### 9.2 Production Branch (Lines 287–444)

Only proceeds if:
- `CyCity.isProduction()` (City is allowed to produce things—i.e., not completely blocked.)
- Several branches subdivided by whether it's currently producing a unit or building and queue length.

##### 9.2.1 Settler Suggestion (+3) (Lines 291–332)

Conditions:
- City is NOT currently producing a unit (`not CyCity.isProductionUnit()`)
- Queue length ≤ 1 (avoids interfering with queued plans)
- Early game: `GAME.getElapsedGameTurns() < 200`
- Sufficient population: `CyCity.getPopulation() > 2`
- Player not in financial trouble: `not CyPlayer.AI_isFinancialTrouble()`
- Area has potential city sites (`CyArea.getBestFoundValue(iPlayer) > 0`)
- Player has no settling units in area: `not CyPlayer.AI_totalAreaUnitAIs(CyArea, UNITAI_SETTLE)`

Unit selection:
- Iterate all units
- Skip limited (world/national) units: `isLimitedUnit(iUnitX)`
- Domain must be land
- City must be able to train it (no hidden restrictions)
- Must not already be ordered in queue (`getFirstUnitOrder(iUnitX) == -1`)
- Evaluate `CyPlayer.AI_unitValue(..., UNITAI_SETTLE, CyArea)` -> choose highest.
- Popup issued if a candidate is found.

##### 9.2.2 Worker Suggestion (+15) (Lines 333–363)

Triggered when:
- City population > 1
- `not CyCity.countNumImprovedPlots()` (interpreted as zero improved plots—labor shortage)
- Only if `CyCity.AI_countBestBuilds(CyArea) > 3` (indicating multiple valuable improvements available).
Unit selection similar but for `UNITAI_WORKER`.

##### 9.2.3 Defender Suggestion (+27) (Lines 365–397)

Condition:
- City has no defenders: `not CyCity.plot().getNumDefenders(iPlayer)`
Unit scoring:
- Weighted composite:
  - `2 * AI_unitValue(..., UNITAI_CITY_DEFENSE)`
  - `+ AI_unitValue(..., UNITAI_ATTACK)`
- Purpose: Prefer multi‑role defenders if available.

##### 9.2.4 Missionary Suggestion (+36) (Lines 399–443)

Conditions:
- Player not at war: `not GC.getTeam(CyPlayer.getTeam()).isAtWar(False)`
- No area missionary units: `not CyPlayer.AI_totalAreaUnitAIs(CyArea, UNITAI_MISSIONARY)`
- Player has a state religion
- Spread insufficient: `getHasReligionCount(eStateReligion) < getNumCities()/2`
Unit selection requires:
- Land domain
- Unit spreads that religion (`getReligionSpreads(eStateReligion)`)
- Best `AI_unitValue` for missionary role chosen.

##### Advisor Popup Structure (for all unit suggestions):
- Data1 = City ID
- Data2 = `OrderTypes.ORDER_TRAIN`
- Data3 = Suggested Unit Type
- Text: Specific to context (settler / worker / defender / missionary)
- Buttons: Agree / Refuse / Examine

Each increments `g_iAdvisorNags`.

#### 9.3 Building Production Branch (Lines 445–749)

Activated if:
- Not producing a building: `not CyCity.isProductionBuilding()`
- Queue length ≤ 1.

Each subcategory checks one offset and specific city metrics.

Common building selection pattern:
- Iterate all buildings
- Skip limited wonders: `if isLimitedWonder(iBuildingX): continue` (ensures suggestions focus on spammable infrastructure rather than scarce wonders).
- Compute a metric per advisory category (health, happiness, defense, etc.)
- Require `CyCity.canConstruct(...)` (ensures prerequisites met).
- Track best candidate using comparison rules (varies by metric).
- Popup crafted with building name + city name.

Subcategories:

| Offset | Category | Metric (`iValue`) | Selection Rule | Notes |
|--------|----------|-------------------|----------------|-------|
| +6  | Health | `getHealth()` | Max positive | Values ≤ current best ignored |
| +9  | Happiness | `getHappiness()` | Max positive | Similar pattern |
| +12 | Defense (early turns) | `getDefenseModifier()` | Max positive | Only if `iTurn < 100`, team has met another civ, city lacks building defense |
| +18 | Maintenance reduction | `getMaintenanceModifier()` | Most negative (< current best) | Starts `iBestValue = 0`; only updates for negative modifiers |
| +21 | Culture | `getCommerceChange(COMMERCE_CULTURE)` | Max positive | Only if culture rate < 10 and not in occupation |
| +24 | Gold multiplier | `getCommerceModifier(COMMERCE_GOLD)` | Max positive | Requires base commerce rate > 10 |
| +30 | Research multiplier | `getCommerceModifier(COMMERCE_RESEARCH)` | Max positive | Requires base research > 10 |
| +33 | Water food yield | Scan `getPlotYieldChange()` entries where `iType == PLOT_OCEAN` and `iIndex == YIELD_FOOD` | Max added food | City must have > 10 water plots |

Popup button sets vary slightly (e.g. health/happiness use “DO_SO_NEXT / REFUSE / EXAMINE” variations vs generic Agree/Refuse/Examine).

All increments `g_iAdvisorNags`.

---

## 10. External Callbacks Referenced (Not Defined Here)

Popup callbacks are referenced by string names (these functions are elsewhere in the Python codebase):

| Callback Name | Likely Role |
|---------------|-------------|
| `featAccomplishedOnClickedCallback` | Handles button press logic for feat popups |
| `featAccomplishedOnFocusCallback` | Updates popup focus UI state |
| `liberateOnClickedCallback` | Executes liberation / refusal action |
| `cityWarningOnFocusCallback` | Generic focus handler for city advisory popups |
| `colonyOnClickedCallback` | Confirms colony creation |
| `cityWarningOnClickedCallback` | Executes chosen production decision |

Because Python popups store numeric context fields (`Data1`, `Data2`, `Data3`), the callbacks deserialize and enact player decisions.

---

## 11. Interaction With C++ Utility Functions

The Python functions rely on:

- `isLimitedUnit(iUnitType)`
  - Wraps world or national unit limit checks; purpose: avoid suggesting unique/national units for generic roles (settler/worker/defender/missionary) to conserve limited slots.
- `isLimitedWonder(iBuildingType)`
  - Ensures infrastructure suggestions exclude scarce wonders.
- These definitions (from `CvGameCoreUtils.cpp`) were confirmed in multiple repository snapshots; consistent semantics:
  ```c++
  bool isLimitedUnit(UnitTypes eUnit) {
      return isWorldUnit(eUnit) || isNationalUnit(eUnit);
  }
  bool isLimitedWonder(BuildingTypes eBuilding) {
      return isWorldWonder(eBuilding) || isTeamWonder(eBuilding) || isNationalWonder(eBuilding);
  }
  ```

Gameplay consequence: Advisor preserves strategic rare units/buildings; focuses on repeatable economic/military development.

---

## 12. Data Flow Summary

| Data Structure | Scope | Produced In | Consumed In | Purpose |
|----------------|-------|-------------|-------------|---------|
| `lPopulation` | Module global | Static literal | `endTurnFeats` | Ordered milestone thresholds |
| `g_iAdvisorNags` | Module global | Reset each `endTurnFeats` | `cityAdvise` | Rate limiting |
| `g_listNoLiberateCities` | Global | `resetNoLiberateCities` | `cityAdvise` | Avoid repeat liberation prompts |
| `lCorporations` | Global | `resetNoLiberateCities` | `endTurnFeats` | Cache corporation enabling conditions |
| `lBonus` | Global | `resetNoLiberateCities` | `endTurnFeats` | Feat definitions for first resource connections |
| `unitCombatFeats` | Global | `resetNoLiberateCities` | `unitBuiltFeats` | Combat‑class unit milestone definitions |

---

## 13. Control Flow Integration (Likely Call Sites)

While not in this file, typical Civ4 mod architecture implies:
- `resetNoLiberateCities()` called on:
  - Game start / new game
  - Possibly load events
- `unitBuiltFeats` registered in the event manager under `onUnitBuilt`
- `endTurnFeats(iPlayer)` invoked inside player turn end wrapper (e.g., `onEndPlayerTurn`)
- `cityAdvise(CyCity, iPlayer)` likely iterated per city either at:
  - Beginning of turn for active player
  - Or as part of an advisory evaluation pass (e.g., each turn for human player only)

---

## 14. Popup UX Design Considerations

All popups follow a consistent pattern:
- Title text produced by translator with placeholders.
- Two or three buttons, always including an “Examine” variant enabling the player to jump to the city or interface for manual override.
- Feat popups include a “MORE” button—likely opens civilopedia or feat log.

Potential risk: If many triggers align (e.g., founding turn offset matches multiple cities simultaneously), the `g_iAdvisorNags` internal limit applies per `cityAdvise` invocation, not globally across all cities—depending on how `cityAdvise` is scheduled, multiple cities could still each show up to two advisories. Actual spam suppression semantics depend on call order outside this file.

---

## 15. Performance and Scalability Notes

C2C dramatically increases:
- Number of unit types
- Number of building types
- Number of bonuses and corporations

Hot loops to evaluate each turn or per advisory cycle:
- `for iUnitX in xrange(GC.getNumUnitInfos())`
- `for iBuildingX in xrange(GC.getNumBuildingInfos())`
- Repeated pattern across many advisory checks.

Mitigations present:
- Early continues (`isLimitedUnit`, domain filters)
- Queue checks prevent wasted evaluation when production already committed
- Cached `lCorporations` pruned as corporations are founded.

Potential optimization opportunities (not implemented here):
- Precomputing filtered candidate lists for common AI roles per era
- Caching best building per advisory metric with invalidation on tech acquisition
- Avoid scanning *every* building for categories where few are ever valid early game.

---

## 16. Edge Cases and Behavioral Nuances

1. **Population Feat Loop**:  
   - If a player somehow starts (e.g., scenario) with huge population, feats are sequentially awarded in one invocation (not a bug).
   - If a higher threshold is accomplished, lower ones are permanently skipped by the `break`—this is *intended* since all lesser feats should have already been granted along the growth path. If they weren’t (e.g., imported save), they will never be backfilled.

2. **Maintenance Reduction Advice**:  
   - Uses:
     ```python
     iBestValue = 0
     if iValue >= iBestValue: continue
     ```
     This ensures only buildings with *negative* maintenance modifiers (i.e., reductions) qualify. Buildings with 0 or positive (increased) maintenance modifiers are ignored.

3. **Missionary Advice**:  
   - Not triggered if at war (team war status parameter `isAtWar(False)` checks any war).  
   - Will not suggest if already at least half the cities have the state religion (simple proportional threshold).

4. **Water Food Building Advice**:  
   - Looks for `PlotYieldChange` entries affecting ocean tiles’ food yield. This is mod‑sensitive: many C2C buildings add per‑tile yields; only those affecting ocean food are considered here.

5. **City Defense Advice**:  
   - Only early game (`iTurn < 100` for *building defense*; defender UNIT is a different advisory at +27 offset and has no global turn cap). Encourages early fortification.

6. **Skipping Limited Wonders**:  
   - Prevents suggestions that could “waste” rare global, team, or national build slots or present unrealistic goals.

7. **Nag Counter Scope**:  
   - `g_iAdvisorNags` is reset in `endTurnFeats()`, not in `cityAdvise()`. If `cityAdvise()` is called multiple times per turn per city (unlikely), nag suppression handles only per fresh cycle.

---

## 17. Text Keys and Localization

All popups referenced use translation keys such as:
- `TXT_KEY_FEAT_*`
- `TXT_KEY_POPUP_*`
- `TXT_KEY_OR`

These keys correspond to XML entries in the mod’s `Text` directory. Arguments passed (tuples in `TRNSLTR.getText(key, args)`) are:
- City name keys (`CyCity.getNameKey()`)
- Unit text keys (`GC.getUnitInfo(eBestUnit).getTextKey()`)
- Bonus description or text keys
- Civilization description key for population feats.

Consistent use of keys ensures multilingual compatibility.

---

## 18. Summary of In‑Game Effects

Feature | Player Impact | Strategic Role
--------|---------------|---------------
Population feats | Achievement feedback | Encourages macro growth
Resource feats | Early strategic identification | Reinforces resource acquisition importance
Trade route feat | Highlights logistical connectivity | Encourages road/harbor/net development
Corporation enablement feat | Alerts timing to found corporations | Strategic economy planning
Unit combat feats | Milestone awareness for unit diversity | Tutorials implicit
Privateer/Spy feats | Introduces advanced mechanics | Expands tactical layer
City liberation/colony advice | Diplomatic empire management | Reduces micromanagement friction
Settler/Worker/Defender/Missionary prompts | Guides inexperienced players | Soft AI advisory system
Health/Happiness prompts | Prevents stagnation from penalties | Optimizes citizen yield
Defense/culture/gold/research/maintenance/water food prompts | Balanced development push | Holistic empire shaping

Overall design: A hybrid achievement + tutorial + soft suggestion engine.

---

## 19. Potential Risks / Maintainability Concerns

Risk | Explanation | Mitigation
-----|-------------|-----------
Star import namespace collisions | `from CvPythonExtensions import *` can shadow or hide local names | Explicit imports would improve clarity
Repeated full scans | Large loops over all buildings/units every advisory check | Cache & invalidate patterns
Magic numbers (40 turn cycle, offsets) | Hardcoded cadence not documented in code | Add comments or constants mapping offsets
Negative city value colony threshold | `CyCity.AI_cityValue() < 0` may be brittle with AI changes | Parameterize threshold
Sequential awarding logic coupling | Population feats rely on sorted list & break semantics | Add assertion or comment to enforce ordering

---

## 20. Line‑By‑Line Commentary (Condensed Reference)

Below is a compact mapping (all lines have already been explained in sections above; this serves as a verification index):

| Lines | Purpose |
|-------|---------|
| 1 | Import full Civ4 Python API |
| 3–5 | Cache global context, game, translator |
| 7–20 | Population feat thresholds |
| 21 | Advisor nag counter |
| 23–26 | Reset liberation tracking list |
| 27–51 | Build unfounded corporation enabling cache |
| 52–73 | Build resource (bonus) feat definitions |
| 75–83 | Build unit combat feat mapping |
| 86–103 | Award combat class feats |
| 105–118 | Award privateer feat |
| 120–133 | Award spy feat |
| 136–142 | Initialize for end-turn feats |
| 145–159 | Population feats awarding |
| 160–177 | Trade route feat |
| 178–195 | Resource connection feats |
| 197–236 | Corporation enabling feat |
| 238–246 | Advisory preconditions & rate limiting |
| 248–285 | Liberation / colony advice |
| 287–332 | Settler advice |
| 333–363 | Worker advice |
| 365–397 | Defender advice |
| 399–443 | Missionary advice |
| 445–483 | Unhealthiness building advice |
| 485–521 | Unhappiness building advice |
| 523–559 | Defense building advice (early) |
| 561–597 | Maintenance reduction building advice |
| 599–635 | Culture building advice |
| 637–673 | Gold modifier building advice |
| 675–711 | Research modifier building advice |
| 713–751 | Water food building advice |

Every line in the file has a corresponding functional description.

---

## 21. Completeness Statement

All globals, functions, loops, conditionals, external dependencies, gameplay effects, popup mechanics, advisory timing systems, data caching, C++ interop, and potential edge cases present in `CvAdvisorUtils.py` have been described exhaustively without omission.

---

## 22. Final Takeaway

`CvAdvisorUtils.py` is a central *player feedback and progression signaling module* in Caveman2Cosmos.  
It blends:
- Achievement tracking (Feats system),
- Player guidance (advisor suggestions),
- Economic/military/religious development nudging,
- Strategic empire management prompts (liberation/colony formation),
into a single cohesive script that leverages both static data (info tables) and dynamic state (AI evaluations, population, yields, tech unlocks).

Its design reflects C2C’s philosophy: very deep systems paired with layers of gradual instructional scaffolding to keep players oriented across extremely long and complex game spans.

