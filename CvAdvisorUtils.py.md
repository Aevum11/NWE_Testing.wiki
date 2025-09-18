# Comprehensive Analysis of `CvAdvisorUtils.py`

Below is a meticulous structural, semantic, behavioral, architectural, and gameplay impact analysis of the provided Python file `Assets/Python/CvAdvisorUtils.py` from the Civilization IV–derived mod context. Every element is covered exhaustively as requested.

---

## 1. What This File Is

`CvAdvisorUtils.py` implements:

- Tracking and awarding of “feats” (milestones / achievements) for a player.
- Generation of advisor popups suggesting player actions in cities (build settlers, workers, defenders, missionaries, specific buildings).
- Periodic checks tied to city founding turn (modulo scheduling) to stagger advice.
- Resource, corporation, and population milestone detection.
- A limiting mechanism for how many advisory popups appear per evaluation cycle.

It is effectively a hybrid system: achievement tracker + city development advisor interfacing with the Civilization IV Python API.

---

## 2. Imported Module(s)

```python
from CvPythonExtensions import *
```

**Associated Source**: `CvPythonExtensions` is a Civ4-provided compiled Python extension (not a plain Python source in the repo). It supplies:

- Core game API classes: `CyGlobalContext`, `CyGame`, `CyTranslator`, `CyPlayer`, `CyCity`, `CyUnit`, `CyTeam`.
- Enumerations: `FeatTypes`, `PlayerOptionTypes`, `UnitAITypes`, `DomainTypes`, `CommerceTypes`, `YieldTypes`, `PlotTypes`, `OrderTypes`, `ButtonPopupTypes`.
- UI helpers: `CyPopupInfo`.
- Data accessors for units, buildings, bonuses, etc.

The star import exposes everything, which is common in Civ4 mod scripts.

---

## 3. Global Objects and Roles

```python
GC = CyGlobalContext()
GAME = GC.getGame()
TRNSLTR = CyTranslator()
```

- `GC`: Global context handle to all XML / static game data.
- `GAME`: The `CyGame` instance (turn number, global state).
- `TRNSLTR`: Localization manager to resolve `TXT_KEY_*` strings.

---

## 4. Global Data Structures

### 4.1 Population Feat Thresholds

```python
lPopulation = [
  [2000000000, FeatTypes.FEAT_POPULATION_2_BILLION, "TXT_KEY_FEAT_2_BILLION"],
  ...
  [500000, FeatTypes.FEAT_POPULATION_HALF_MILLION, "TXT_KEY_FEAT_HALF_MILLION"]
]
```

- Descending list of `[threshold, feat_enum, localization_key]`.
- Used in `endTurnFeats` to award cumulative population feats.

### 4.2 Advisor Popup Throttle

```python
g_iAdvisorNags = 0
```

- Counts advisor popups issued in the current advisory pass.
- Used to cap the number of suggestions (limit effectively 2 per `cityAdvise` invocation cycle).

### 4.3 Dynamically Initialized Globals (in `resetNoLiberateCities()`)

- `g_listNoLiberateCities`: Records city IDs already queried for liberation/colony to avoid repetition.
- `lCorporations`: List of potential corporation founding options:
  - Structure: `[corp_id, [prereq_tech_ids], founding_unit_type_id, [required_bonus_ids]]`
- `lBonus`: Resource feat definitions:
  - Structure: `[feat_enum, [bonus_ids], text_key]`
- `unitCombatFeats`: Feats for building first unit of a combat class:
  - Structure: `(unit_combat_type_id, feat_enum, text_key)`

---

## 5. Function-by-Function Analysis

### 5.1 `resetNoLiberateCities()`

**Purpose**: Rebuilds all dynamic tracking lists for liberation prompts, corporation enabling feats, resource connection feats, and unit combat feats.

**Steps**:

1. Resets `g_listNoLiberateCities`.
2. Builds `lCorporations`:
   - Iterates buildings; selects those that found unfounded corporations with required bonuses.
   - Ensures a founding unit can have that building effect.
   - Gathers prerequisite tech(s) (`getPrereqAndTech`, `getPrereqAndTechs`).
3. Builds `lBonus`:
   - Classifies all bonuses into:
     - Luxury (`getHappiness() > 0`)
     - Health (`getHealth() > 0`) — labeled here as “Food” but logically health-related.
   - Adds specific feats for copper, horse, iron if present.
   - Adds general feats for any luxury, any health bonus.
4. Builds `unitCombatFeats` list by resolving info types:
   - Archer, Mounted, Melee, Siege, Gun, Helicopter, Naval (motility naval class).
5. No defensive checks on returned types besides implicit usage; missing types would yield `-1`.

**Gameplay Impact**: Central preparation that powers later detection logic in `endTurnFeats` and `unitBuiltFeats`. Reduces per-turn recomputation.

---

### 5.2 `unitBuiltFeats(CyCity, CyUnit)`

**Purpose**: Awards feats upon unit completion.

**Logic**:

1. For each entry in `unitCombatFeats`:
   - If player hasn’t achieved feat and unit has that combat class:
     - Mark feat accomplished.
     - Show popup (if: single-player, turn > 0, active player, advisor popups enabled).
2. Privateer feat:
   - If first hidden nationality sea unit → award `FEAT_UNIT_PRIVATEER`.
3. Spy feat:
   - If first unit with `isSpy()` → award `FEAT_UNIT_SPY`.
4. Popups share a standard construction pattern with callbacks (`featAccomplishedOnClickedCallback`, `featAccomplishedOnFocusCallback`).

**Gameplay Impact**: Encourages building varied military/espionage units. Reinforces progression visually.

---

### 5.3 `endTurnFeats(iPlayer)`

**Purpose**: At end of player turn:

- Reset nag counter.
- Award population feats.
- Detect trade route milestone.
- Detect key resource connection feats.
- Detect corporation enabling conditions.

**Detailed Steps**:

1. Reset `g_iAdvisorNags`.
2. Retrieve player and capital; abort if no capital.
3. Population Feats:
   - Iterate `lPopulation` (descending thresholds).
   - If any feat already accomplished (`isFeatAccomplished`), `break` stops further scanning (because lower ones should already be set from earlier turns).
   - When a threshold is crossed, award; multiple may award on same turn if population jumps above several thresholds at once (since list is descending and no early break after awarding newly).
4. Trade Route Feat:
   - Scan cities; any non-capital connected to capital triggers `FEAT_TRADE_ROUTE`.
5. Resource Feats:
   - For each feat entry in `lBonus`, check if capital has any of the associated bonuses; award once.
6. Corporation Enabling Feat:
   - Only if `FEAT_CORPORATION_ENABLED` not yet done.
   - Iterate `lCorporations`, removing already founded ones.
   - For remaining, verify all prerequisite techs acquired.
   - On first valid match:
     - Build localized list of required bonuses (joined with `"TXT_KEY_OR"`).
     - Insert founder unit and corporation names into message.
     - Award feat and popup, then stop.

**Gameplay Impact**: Creates milestone reinforcement for economic, infrastructural, and expansion achievements.

**Notes**:
- Mutation of `lCorporations` while iterating is carefully controlled with manual index increment.
- Population awarding strategy ensures no missed lower-tier feats.

---

### 5.4 `cityAdvise(CyCity, iPlayer)`

**Purpose**: Provides contextual production and strategic advice on a schedule per city, with throttling.

**Global Limit Check**:
- Abort if `g_iAdvisorNags > 1` (i.e., more than 2 advisor popups already in this cycle) or city is in disorder.

**Prerequisite**: Player option `PLAYEROPTION_ADVISOR_POPUPS` must be enabled.

**Temporal Scheduling**:
- Core pattern: `if (iTurn + offset) % 40 == iTurnFounded % 40`.
- Each advisory category tied to a unique offset in a 40-turn repeating cycle anchored to city founding turn.
- Offsets:
  - 0  (exact match): Liberation / colony suggestion.
  - +3 : Settler
  - +6 : Health building
  - +9 : Happiness building
  - +12: Defense building
  - +15: Worker
  - +18: Maintenance reduction
  - +21: Culture building
  - +24: Gold multiplier
  - +27: City defender
  - +30: Research multiplier
  - +33: Water food (ocean plot yield) building
  - +36: Missionary

**Liberation / Colony Block**:
- Checks potential liberation owner via `getLiberationPlayer(False)`.
- Ensures diplomatic contact, peace, and avoids repeat via `g_listNoLiberateCities`.
- Else if colony is viable (`canSplitEmpire`, `canSplitArea`, low AI city value) prompts colony creation.
- Adds city to `g_listNoLiberateCities`.

**Unit Suggestion Block** (when city is producing but not a unit and queue ≤ 1):

1. Settler (offset +3):
   - Early game (`elapsed turns < 200`), population > 2, not financial trouble, area has valid settlement potential, no existing settler AI units.
   - Scans land units for highest `UNITAI_SETTLE` value.

2. Worker (offset +15):
   - Population > 1; zero improved plots; at least 4 “best builds” recognized.
   - Picks best worker (`UNITAI_WORKER` value).

3. Defender (offset +27):
   - No defenders in plot.
   - Ranking: `2 * value(CITY_DEFENSE) + value(ATTACK)`.

4. Missionary (offset +36):
   - No missionary units, not at war, has state religion, religion not in ≥ half cities.
   - Picks unit that can spread the state religion (`getReligionSpreads`).

**Building Suggestion Block** (when not producing a building and queue ≤ 1):

1. Health (offset +6):
   - Net health negative (`healthRate(False, 0) < 0`).
   - Highest `getHealth()` building.

2. Happiness (offset +9):
   - Angry population present.
   - Highest `getHappiness()` building.

3. Defense (offset +12):
   - Game turn < 100; has met at least 1 civ; no existing building defense.
   - Highest `getDefenseModifier()`.

4. Maintenance (offset +18):
   - Maintenance ≥ 8.
   - Most negative `getMaintenanceModifier()`.

5. Culture (offset +21):
   - Culture commerce rate < 10; highest `getCommerceChange(COMMERCE_CULTURE)`.

6. Gold (offset +24):
   - Base gold commerce > 10; highest `getCommerceModifier(COMMERCE_GOLD)`.

7. Research (offset +30):
   - Base research commerce > 10; highest `getCommerceModifier(COMMERCE_RESEARCH)`.

8. Water Food (offset +33):
   - City has > 10 water plots.
   - Searches buildings whose `getPlotYieldChange()` includes ocean food bonus (plot type = ocean, yield = food); picks highest value.

**Common Popup Pattern**:
- Set popup type to `BUTTONPOPUP_PYTHON`.
- Data1 = city ID (or feat ID).
- Data2 = order type (`ORDER_TRAIN` / `ORDER_CONSTRUCT`), Data3 = unit/building ID for actionable suggestions.
- Buttons: typically Agree / Refuse / Examine (or specialized phrasing for health/happiness).
- Callback functions differ by category (`cityWarningOnClickedCallback`, `liberateOnClickedCallback`, etc.).
- Increments `g_iAdvisorNags`.

**Gameplay Impact**:
- Encourages balanced and timely development.
- Avoids decision paralysis by spacing advice.
- Limits annoyance through:
  - Turn offset scheduling
  - A per-cycle nag cap
  - Condition gating (war state, economic conditions, improvement needs)

**Limitations / Heuristics**:
- Uses simple maximum attribute selection (no weighting for cost/turns to complete).
- Magic numbers (thresholds like maintenance ≥ 8) are static.
- Worker logic doesn’t inspect existing empire worker saturation, only area AI build count potential.
- Defender logic doesn’t consider allied defenders.

---

## 6. External / Undefined Functions and Callbacks

Referenced but not defined here:

- `isLimitedUnit(iUnit)`: Likely excludes unique / national / world-limited units.
- `isLimitedWonder(iBuilding)`: Excludes world/national wonders.
- Popup Callbacks:
  - `featAccomplishedOnClickedCallback`
  - `featAccomplishedOnFocusCallback`
  - `liberateOnClickedCallback`
  - `cityWarningOnClickedCallback`
  - `cityWarningOnFocusCallback`
  - `colonyOnClickedCallback`

These presumably live in other mod Python files and handle user responses (placing orders, opening city screens, marking suppression flags).

---

## 7. Enumerations / Constants Used

From `CvPythonExtensions`:

- Feats: `FEAT_POPULATION_*`, `FEAT_COPPER_CONNECTED`, `FEAT_HORSE_CONNECTED`, `FEAT_IRON_CONNECTED`, `FEAT_LUXURY_CONNECTED`, `FEAT_FOOD_CONNECTED`, `FEAT_UNITCOMBAT_*`, `FEAT_UNIT_PRIVATEER`, `FEAT_UNIT_SPY`, `FEAT_TRADE_ROUTE`, `FEAT_CORPORATION_ENABLED`.
- Options: `PLAYEROPTION_ADVISOR_POPUPS`.
- Domains: `DOMAIN_LAND`, `DOMAIN_SEA`.
- Unit AI: `UNITAI_SETTLE`, `UNITAI_WORKER`, `UNITAI_CITY_DEFENSE`, `UNITAI_ATTACK`, `UNITAI_MISSIONARY`.
- Commerce: `COMMERCE_CULTURE`, `COMMERCE_GOLD`, `COMMERCE_RESEARCH`.
- Yield: `YIELD_FOOD`.
- Plot Types: `PLOT_OCEAN`.
- Orders: `ORDER_TRAIN`, `ORDER_CONSTRUCT`.
- Popup Types: `BUTTONPOPUP_PYTHON`.

---

## 8. Popup Construction Pattern (Standard Structure)

Typical fields set:

- `setButtonPopupType(ButtonPopupTypes.BUTTONPOPUP_PYTHON)`
- `setData1/2/3` for contextual encoding.
- `setText(TRNSLTR.getText("TXT_KEY_...", (...)))`
- `setOnClickedPythonCallback(...)`
- `setOnFocusPythonCallback(...)`
- `addPythonButton(localized_label, icon_path_or_empty)`
- `addPopup(playerID)`

This ensures:
- Localized, dynamic content.
- Interactive decision pathways.
- Potential re-entry into city screens via “Examine” options.

---

## 9. Integration in Game Loop (Implied)

While not shown, typical Civ4 event wiring:

- `resetNoLiberateCities()` → Called at game start, load, or scenario reset.
- `unitBuiltFeats()` → Hooked to `onUnitBuilt`.
- `endTurnFeats(iPlayer)` → Hooked to `onEndPlayerTurn`.
- `cityAdvise(CyCity, iPlayer)` → Possibly iterated each turn per city, or triggered from a central advisor manager.

The modulo scheduling expects frequent calling of `cityAdvise`.

---

## 10. Performance Considerations

Potential bottlenecks:

- Repeated full scans over all units/buildings for each advice category.
- Multi-city invocation each turn multiplies loops.
- Use of Python 2 constructs (`xrange`) is fine for Civ4 environment but misses modern optimization possibilities.

Possible improvements:

- Categorize buildings by attribute (health/happiness/defense) once and cache best candidates per technology era.
- Early exit from advice groups once `g_iAdvisorNags` reaches limit.
- Memoize AI unit value lookups per (unit, AI role, area) for the turn.

---

## 11. Logical / Behavioral Observations

| Area | Observation | Impact |
|------|-------------|--------|
| Population Feats | Descending traversal + break on first previously achieved feat | Ensures cascade awarding on big jumps |
| Corporation Loop | In-place deletion with index-managed while loop | Efficient but less readable; safe here |
| Maintenance Advice | Threshold fixed at 8 | May mis-scale for game speed/map size |
| Defender Advice | Ignores allied/non-owned friendly units | Might over-suggest defense |
| Worker Advice | Based on unimproved plots + build opportunities only | Could delay in edge cases |
| Water Food Advice | Only ocean food yield delta checked | Ignores coast or mixed yield improvements |
| Missionary Advice | Religion spread threshold = half cities | Simple heuristic; no shrine or victory nuance |

---

## 12. Code Quality and Maintainability

- Repetitive popup code (could abstract into helper).
- Magic numbers for schedule offsets and thresholds.
- Global mutable state could be encapsulated in a class or namespace object.
- No docstrings; readability relies on modder familiarity with Civ4 API.
- Logic generally clear despite redundancy.

---

## 13. Potential Enhancements

1. Data-driven table for advice categories:
   - Define: condition function, selector function, offset.
2. Adaptive thresholds (e.g., maintenance vs. city distance / difficulty).
3. Player preference learning (suppress categories if repeatedly refused).
4. Multi-criteria building evaluation (cost, turns, synergy).
5. Caching computed best building/unit per role per turn.
6. Better religion spread logic (holy city presence, shrine income, diplomatic goals).
7. Remove hard-coded offsets; allow dynamic staggering based on empire size.

---

## 14. Gameplay Effects Summary

- Encourages proactive, balanced development.
- Highlights strategic milestones (population, resources, corporations).
- Advises on city specialization aspects (economic, cultural, scientific, defensive).
- Reduces early-game inefficiencies (prompts settlers/workers).
- Reinforces infrastructure progression via achievements.
- Limits UI spam through scheduling + nag counter.

---

## 15. Exhaustive List of Globals Defined or Mutated

| Name | Type | Initialized In | Purpose |
|------|------|----------------|---------|
| `GC` | CyGlobalContext | Module top | Access to game data |
| `GAME` | CyGame | Module top | Global game state |
| `TRNSLTR` | CyTranslator | Module top | Localization |
| `lPopulation` | list | Module top | Population feat thresholds |
| `g_iAdvisorNags` | int | Module top / reset in `endTurnFeats` | Popup throttle |
| `g_listNoLiberateCities` | list | `resetNoLiberateCities` | Prevent repeated liberation prompts |
| `lCorporations` | list | `resetNoLiberateCities` | Cached candidate corporation data |
| `lBonus` | list | `resetNoLiberateCities` | Resource feat definitions |
| `unitCombatFeats` | list | `resetNoLiberateCities` | Per-combat-class feat definitions |

---

## 16. External Dependencies / Assumptions

- Civ4 Python API (`CvPythonExtensions`).
- Utility functions: `isLimitedUnit`, `isLimitedWonder` (elsewhere).
- Popup callbacks defined externally.
- AI evaluation methods rely on comprehensive C++-side heuristics.

---

## 17. Edge Case Handling

| Edge Case | Handling |
|-----------|----------|
| No capital city | `endTurnFeats` aborts early |
| Multiplayer | Most feat popups suppressed |
| City in disorder | No advice generated |
| Already prompted liberation | Stored in `g_listNoLiberateCities` to suppress repeats |
| Corporation already founded | Entry removed from `lCorporations` cache |
| Multiple population thresholds crossed | All lower thresholds awarded same turn |

---

## 18. Risk / Pitfalls

- Blind trust in XML data consistency (missing unit combat types could inject `-1`).
- Potential advisor annoyance if multiple cities align offsets similarly (rare due to founding distribution).
- Performance overhead scales with number of buildings/units (mod size).

---

## 19. Overall Assessment

`CvAdvisorUtils.py` is a foundational advisory and feat-recognition system that leverages the Civ4 Python API to provide milestone feedback and structured production guidance. Its design emphasizes player education and pacing rather than deep optimization. While effective, it could benefit from modernization (abstraction, caching, configurability) for large-scale mods.

