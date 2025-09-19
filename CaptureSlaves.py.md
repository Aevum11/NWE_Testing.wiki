# Caveman2Cosmos – Detailed Technical Analysis of `Assets/Python/DancingHoskuld/CaptureSlaves.py`

## 1. File Identity and Context

- **File Path:** `Assets/Python/DancingHoskuld/CaptureSlaves.py`
- **Repository:** `caveman2cosmos/Caveman2Cosmos`
- **Game Platform:** Sid Meier’s Civilization IV: Beyond the Sword (C2C is an expansive mod)
- **Functional Domain:** Post-combat and city raze population/captive/slave resolution logic.
- **Historical Notes (from header comments):**
  - Originally by “StrategyOnly,” converted to “BUG” standard by “Dancing Hoskuld.”
  - Rewritten during the design shift from “slaves” to broader category “captives.”
  - Implements:
    - Chance-based creation of “Captive (Military)” units after land combat.
    - Creation of “Captive (Neanderthal)” for defeated Neanderthal combat units.
    - City razing logic that converts settled slave specialists to units or population-like outcomes (immigrants), and converts remaining city population into civilian captives.
    - Differentiation between military and civilian captives.

## 2. External Dependencies (Imports and Their Source Files)

| Imported Symbol / Module | Source File (Path) | Purpose In This Script |
|--------------------------|--------------------|------------------------|
| `from CvPythonExtensions import *` | Provided by the Civilization IV Python API (DLL exposure) | Access core game classes: `CyGlobalContext`, `CyGame`, `CyUnit`, `CyCity`, `CyPlayer`, enums, translators, etc. |
| `import BugUtil` | `Assets/Python/BUG/BugUtil.py` (partial docstring obtained) | Logging (`BugUtil.info`), localized text retrieval (`BugUtil.getText`), message formatting. |
| `import CvUtil` | `Assets/Python/CvUtil.py` | UI messaging helper (`CvUtil.sendMessage`), translator via `CyTranslator` (though this file additionally instantiates its own translator), potential event integration. |

### Referenced but Not Defined Here (Game Engine / API Methods)
These are methods accessed through objects originating from `CvPythonExtensions`:
- `CyGlobalContext()`, `getGame()`, `getInfoTypeForString(str)`
- `CyGame.getSorenRandNum(max, description)`
- `CyUnit` methods: `isMadeAttack()`, `isAnimal()`, `getDomainType()`, `getCaptureUnitType()`, `captureProbabilityTotal()`, `captureResistanceTotal()`, `isHasUnitCombat(iUnitCombat)`, `getOwner()`, `getX()`, `getY()`, `isHiddenNationality()`, `doHNCapture()`
- `CyPlayer.initUnit(iUnitType, iX, iY, eAIType, eDirection)`
- `CyCity` methods: `getName()`, `getX()`, `getY()`, `getFreeSpecialistCount(iSpecialist)`, `changeFreeSpecialistCount(iSpecialist, delta)`, `getPopulation()`
- `CyInterface().addMessage(...)`
- Enums / constants: `UnitAITypes.NO_UNITAI`, `DirectionTypes.NO_DIRECTION`, possibly `ColorTypes(44)` referencing a mod color slot.

### Localization
- `TRNSLTR = CyTranslator()` — used to fetch text keys:
  - `TXT_KEY_MSG_NEANDERTHAL_CAPTIVE`
  - `TXT_KEY_MSG_MILITARY_CAPTIVE`
  - Others used through `BugUtil.getText(...)` for slave freeing messages and civilian captive creation.

## 3. Global Objects and State

```python
GC = CyGlobalContext()
GAME = GC.getGame()
TRNSLTR = CyTranslator()

giDomainLand = -1
```

- `GC` caches the global context to avoid repeated calls.
- `GAME` caches the current `CyGame` instance.
- `TRNSLTR` caches the translation interface.
- `giDomainLand` acts as a lazily populated global constant for the integer ID of `DOMAIN_LAND`, initialized via `init()`.

## 4. Function-by-Function Breakdown

### 4.1 `init()`
```python
def init():
    global giDomainLand
    giDomainLand = GC.getInfoTypeForString('DOMAIN_LAND')
```
- Purpose: Late-binding of the domain type ID to avoid repeated lookups.
- Must be called (presumably by an event manager or mod initialization sequence) before `onCombatResult` to ensure `giDomainLand` has the correct value.
- Failure to call would make land-domain comparisons fail (since `-1` would rarely equal a legitimate domain type).

### 4.2 `onCombatResult(argsList)`
```python
def onCombatResult(argsList):
    CyUnitW, CyUnitL = argsList
    ...
```
- **Triggered By:** The Civilization IV event system when combat finishes (`onCombatResult` event hook in the mod’s event manager).
- **Parameters:** `argsList` is a tuple `(winningUnit, losingUnit)`.
- **Core Logic Overview:**
  1. Validate conditions under which a post-combat capture attempt is allowed for *military captives*:
     - The winning unit must have actually initiated the attack: `CyUnitW.isMadeAttack()`
     - Losing unit must NOT be an animal: `not CyUnitL.isAnimal()`
     - Both units must be land units: `getDomainType() == giDomainLand`
     - Losing unit must not already have a defined XML `CaptureUnitType` (i.e., avoid conflict with native capture mechanics): `CyUnitL.getCaptureUnitType() == -1`
  2. Compute capture chance:
     - `iCaptureProbability = CyUnitW.captureProbabilityTotal()`
     - `iCaptureResistance = CyUnitL.captureResistanceTotal()`
     - `iChance = iCaptureProbability - iCaptureResistance`
     - This indicates a differential metric (attacker’s capture ability minus defender’s resistance).
  3. Log the computed chance via:
     ```python
     BugUtil.info("CaptureSlaves: Chance to capture a captive is %d (%d - %d)", iChance, iCaptureProbability, iCaptureResistance)
     ```
  4. Roll random:
     ```python
     if iChance > GAME.getSorenRandNum(100, "Slave"):
     ```
     - `getSorenRandNum(100, ...)` returns an integer 0–99.
     - If `iChance` exceeds the roll, a captive is created. Note: `iChance` is not clamped; negative or extremely high values could alter behavior (see Section 7).
  5. Determine captive unit type:
     - If losing unit has Neanderthal combat classification:
       - Uses `UNITCOMBAT_SPECIES_NEANDERTHAL` to test, produces `UNIT_CAPTIVE_NEANDERTHAL`.
       - Localized message: `TXT_KEY_MSG_NEANDERTHAL_CAPTIVE`.
     - Else:
       - Produces `UNIT_CAPTIVE_MILITARY`.
       - Localized message: `TXT_KEY_MSG_MILITARY_CAPTIVE`.
  6. Spawn the unit at winner’s tile:
     - `CyPlayer.initUnit(iUnit, X, Y, UnitAITypes.NO_UNITAI, DirectionTypes.NO_DIRECTION)`
  7. Handle hidden nationality:
     - If the capturing (winning) unit is hidden nationality, the newly created unit triggers `CyUnit.doHNCapture()`. This likely sets flags so diplomatic identity remains obscured.
  8. Send message to human active player if they are the winner:
     - Uses `CvUtil.sendMessage(...)` behind the scenes (indirect via `CvUtil` or possibly direct interface; in this script `CvUtil.sendMessage` is called explicitly only once).
     - Icon path: `'Art/Interface/Buttons/Civics/Serfdom.dds'`
     - `ColorTypes(44)` references a defined color index.

**Gameplay Effect:** Adds emergent unit generation after combat, reinforcing attrition-based prisoner creation, enhancing strategic depth (recruitment, labor, trade, or other mod-defined uses for captives).

### 4.3 `onCityRazed(argsList)`
```python
def onCityRazed(argsList):
    CyCity, iPlayer = argsList
    ...
```
- **Triggered By:** City destruction (raze) event.
- **Parameters:** `(CyCity, iPlayer)` where `iPlayer` is the player who razed the city (the destroyer, not the original owner).
- **High-Level Purposes:**
  1. Convert various “settled slave” specialist types into corresponding free units, immigrants, or population-like conversions.
  2. Remove those specialists from the razed city instance (even though the city will vanish, the order ensures logic consistency before city object disappears).
  3. Convert remaining city population into civilian captives.
  4. Provide player feedback via messages.

#### 4.3.1 Early Exits and Setup
- If `CyCity` is falsy, exit.
- Resolve:
  - `CyPlayer = GC.getPlayer(iPlayer)`
  - `bHuman = CyPlayer.isHuman()`
  - City name, coordinates.

#### 4.3.2 Commented-Out Great Specialist Handling
A large block is commented (triple-quoted string). It previously:
- Counted Great Persons (Prophet, Artist, Scientist, Merchant, Engineer, Doctor, Spy, Military Instructor, etc.)
- Prepared messages about their fate (killed/captured/rebelled).
- Currently does nothing. (Historical artifact—may represent planned future mechanics for special captive classes.)

#### 4.3.3 Specialist and Unit Type ID Resolution
Fetches IDs for multiple specialist archetypes (these are custom to C2C):
- Settled Slave specializations:
  - General: `SPECIALIST_SETTLED_SLAVE`
  - Food: `SPECIALIST_SETTLED_SLAVE_FOOD`
  - Production: `SPECIALIST_SETTLED_SLAVE_PRODUCTION`
  - Commerce: `SPECIALIST_SETTLED_SLAVE_COMMERCE`
  - Health: `SPECIALIST_SETTLED_SLAVE_HEALTH`
  - Entertainment: `SPECIALIST_SETTLED_SLAVE_ENTERTAINMENT`
  - Tutor (Education): `SPECIALIST_SETTLED_SLAVE_TUTOR`
  - Military: `SPECIALIST_SETTLED_SLAVE_MILITARY`
- Unit Type IDs:
  - Freed Slave Unit: `UNIT_FREED_SLAVE`
  - Immigrant Unit: `UNIT_CAPTIVE_IMMIGRANT`
  - Entertainer: `UNIT_STORY_TELLER`
  - Merchant Caravan: `UNIT_EARLY_MERCHANT_C2C`
  - Healer: `UNIT_HEALER`

#### 4.3.4 Counting Existing Free Specialists
Calls `CyCity.getFreeSpecialistCount(iSpecialistType)` for each specialized slave type. These represent “non-population specialist slots” that have been assigned.

#### 4.3.5 First Transformation Phase – Pop / Immigrant / Freed Slave Logic
- Focuses on a subset of slave specialist types:
  - Included in the first pool: Settled, Food, Commerce, Tutor, Military.
  - Excluded at this stage: Production, Health, Entertainment (handled later).
- Sum these counts into `iCount`.
- Compute:
  ```python
  iCountNewPop = int(iCount / 3)
  iCount = iCount - 3 * iCountNewPop
  ```
  - Every 3 of these slaves become 1 “population equivalent” to be processed into immigrants.
  - Remainder (1 or 2) become “Freed Slave” units (`UNIT_FREED_SLAVE`).
  - Design Constraint (comment states): “and can only increase the city pop to 7” — NOTE: The code does NOT actually enforce a population cap of 7; this is either deprecated or unimplemented. The comment is stale or a TODO.

- Remainder Handling:
  - For each remainder slave → spawn `UNIT_FREED_SLAVE`.
  - Message to human player: `TXT_KEY_MSG_FREED_SLAVES_AS` with parameters `(cityName, unitDescription, countRemainder)`.

- Immigrant Handling:
  - `iCountImmigrants = iCountNewPop`
  - For each immigrant → spawn `UNIT_CAPTIVE_IMMIGRANT`.
  - Message: `TXT_KEY_MSG_FREED_SLAVES_AS_IMMIGRANTS` with parameters `(originalSlaveCountConsumed (= iCountImmigrants * 3), cityName, iCountImmigrants)`.

#### 4.3.6 Removal of Already Processed Slave Specialists
The script subtracts (zeroes out) the categories it just processed:
- Settled, Food, Commerce, Tutor, Military.
- Uses `CyCity.changeFreeSpecialistCount(type, -count)`.

#### 4.3.7 Second Transformation Phase – Remaining Categories
Now processes Production, Health, Entertainment specialists individually:

1. **Production (`iCountProd`) → Merchant Caravans**
   - Loop creates `UNIT_EARLY_MERCHANT_C2C` per specialist.
   - Decrements one specialist per iteration.
   - Message uses `TXT_KEY_MSG_FREED_SLAVES_AS`.

2. **Health (`iCountHealth`) → Healers**
   - INTENDED: Loop over `iCountHealth`.
   - IMPLEMENTED BUG:
     ```python
     for i in range (iCountProd):
     ```
     - Uses `iCountProd` instead of `iCountHealth`.
       - If `iCountProd` > `iCountHealth`, may:
         - Attempt to remove too many health specialists → potential negative internal city specialist counts (engine may clamp or assert).
       - If `iCountProd` == 0 but `iCountHealth` > 0, no healers are created (lost conversion).
       - This is a logic defect (copy–paste error).
   - Decrements health specialist count incorrectly relative to loop iterations.
   - Sends message with `iCountHealth`, which may not match actual loop iterations.

3. **Entertainment (`iCountEntertain`) → Story Tellers**
   - Correctly loops:
     ```python
     for i in range (iCountEntertain):
     ```
   - Spawns `UNIT_STORY_TELLER`.
   - Decrements entertainment slave specialists accordingly.
   - Sends message.

#### 4.3.8 Population → Civilian Captives Conversion
Converts city population (not specialist slaves) into civilian captives:

Logic:
```python
iUnit = GC.getInfoTypeForString('UNIT_CAPTIVE_CIVILIAN')
iPop = CyCity.getPopulation()
if iPop == 1:
    if GAME.getSorenRandNum(100, "Slave") < 66:
        spawn 1
else:
    iCivilianCitizenUnits = (iPop + 1) / 2
    loop that many times, spawn each
```

- Population 1 case: 66% chance to produce 1 civilian captive.
- Population >1 case: Produces `(iPop + 1) / 2` (integer division) captives — effectively ceiling(iPop / 2).
  - Example: Pop 2 → 1 captive; 3 → 2; 4 → 2; 5 → 3; etc.
- Message: `TXT_KEY_MSG_CIVILIAN_CAPTIVE` with parameter `iCount` (number spawned).

**Note:** City object is being razed; population is moot afterward, but the number informs how many civilian captives are generated as an abstraction of displaced persons.

#### 4.3.9 Messaging Subsystem Usage
Messages use:
- `BugUtil.getText(key, params)` for localized strings with Python tuple parameters.
- `CyInterface().addMessage(...)` directly for user feedback (with color index 44 and Serfdom civic icon).
- In `onCombatResult`, uses `CvUtil.sendMessage` (if imported) OR `CvUtil` provides utilities; the script actually uses `CvUtil.sendMessage` only once inside the `if iPlayerW == GAME.getActivePlayer():` block (line shown as `CvUtil.sendMessage(sMessage, ...)`).

## 5. Data Flows and Interactions

### 5.1 Combat Flow
1. Combat resolves externally (engine).
2. Event dispatch triggers Python `onCombatResult`.
3. Script calculates a mod-defined capture chance independent of standard XML `CaptureUnitType` system.
4. If success: spawn captive unit (neanderthal or military) at attacker’s location.
5. Potential hidden nationality handling ensures stealth continuity.
6. Player receives real-time feedback if human and active.

### 5.2 City Razing Flow
1. City raze event triggers `onCityRazed`.
2. Gather counts of specialized slave types.
3. Apply multi-phase transformation:
   - Group A → Freed Slaves + Immigrants
   - Group A specialists removed.
   - Group B specialists individually converted to profession-themed units.
4. Population transformed into civilian captives.
5. Comprehensive messaging conveys within-turn transformations.

### 5.3 Localization Keys (Observed)
- `TXT_KEY_MSG_NEANDERTHAL_CAPTIVE`
- `TXT_KEY_MSG_MILITARY_CAPTIVE`
- `TXT_KEY_MSG_FREED_SLAVES_AS`
- `TXT_KEY_MSG_FREED_SLAVES_AS_IMMIGRANTS`
- `TXT_KEY_MSG_CIVILIAN_CAPTIVE`
(Additional keys exist in commented-out block but not active.)

### 5.4 Game Balance Considerations Influenced
- Incentivizes capturing rather than killing in land warfare (extra units).
- Neanderthal-specific captive generation adds factional flavor.
- City razing becomes a source of:
  - Labor-like freed slaves.
  - Economic/utility units (Story Teller, Healer, Merchant Caravan).
  - Immigration simulation (immigrants representing absorbed/relocated peoples).
  - Civilian captives as a resource (possibly convertible later—depends on broader mod systems).
- Population-to-captive formula biases against total annihilation without spoils.

## 6. Potential Issues, Edge Cases, and Bugs

| Issue | Location | Description | Impact |
|-------|----------|-------------|--------|
| Missing `init()` call risk | Global domain usage | If `init()` isn’t called before `onCombatResult`, `giDomainLand` remains -1; land combat check fails; no captures occur. | Feature silently disabled. |
| No clamping of `iChance` | Combat capture chance | Negative `iChance` always fails (intended), but very large positive values > 100 produce guaranteed success (effectively a threshold > random 0–99). If `iChance` can exceed 99, capture becomes deterministic for elite units. | Balance skew if modifiers escalate. |
| Hidden nationality propagation | `CyUnit.doHNCapture()` | Assumes method propagates stealth properly; if not robust, may leak identity. | Diplomatic exploits. |
| Comment / code divergence | “can only increase city pop to 7” | The population cap logic is absent; comment is misleading. | Confusion for maintainers. |
| BUG in Health conversion loop | `for i in range(iCountProd):` | Uses production count inside health block. Wrong number of healer units and/or wrong decrement behavior. | Under/over spawning; potential negative specialist counts. |
| Inconsistent use of `xrange` vs `range` | Mixed loops | Minor stylistic divergence (Python 2 environment). | Negligible. |
| Messaging consistency | Freed Slaves vs Immigrants vs Captives | Names suggest a layered labor system. No validation of pluralization or grammar shown. | Localization nuance. |
| Razing population handling | Large cities yield many captives | `(iPop + 1)/2` may generate large captive numbers for gigantic C2C cities. | Performance / balance. |
| Specialist removal after city destruction | Timing | If engine deletes city before Python finishes (unlikely), could break. Typically safe; event order favors Python first. | Low risk. |
| No randomization in converting grouped specialists | Deterministic grouping | All are deterministically allocated by category. Could reduce emergent variability. | Design choice. |

## 7. Suggested Improvements (Analytical Observations)

1. Clamp capture chance:
   ```python
   iChance = max(0, min(99, iCaptureProbability - iCaptureResistance))
   ```
2. Fix health conversion loop:
   ```python
   for i in range(iCountHealth):
       ...
   ```
3. Add assertion/log if `giDomainLand == -1` in `onCombatResult`.
4. Implement or remove stale “pop to 7” comment.
5. Refactor repetitive specialist processing into data-driven table:
   ```python
   SLAVE_MAPPINGS = [
       ("PRODUCTION", iSlaveProd, iUnitMerCaravan),
       ("HEALTH", iSlaveHealth, iUnitHealth),
       ("ENTERTAINMENT", iSlaveEntertain, iUnitEntertain),
   ]
   ```
6. Add distinct color indices per message type for better UI clarity.
7. Provide synergy with civic-based modifiers (comment references future design: “depends on your and their civics (to be done)”).
8. Validate negative results after `changeFreeSpecialistCount` (log if < 0 for debugging).

## 8. Exhaustive Walkthrough (Execution Narrative Examples)

### 8.1 Example Combat Scenario
- Attacker: Swordsman with captureProbabilityTotal = 45
- Defender: Axeman with captureResistanceTotal = 20
- Difference = 25
- Random roll = 0–99; if result < 25 → spawn captive.
- Defender is not animal, no XML capture unit, both land.
- Not Neanderthal → `UNIT_CAPTIVE_MILITARY`.
- Player sees message localized as “You have captured a military captive” (depends on translation file).
- If attacker hidden nationality: captive flagged for hidden context via `doHNCapture()`.

### 8.2 Example Raze Scenario
City:
- Name: “Old Harbor”
- Population: 11
- Specialists:
  - 5 Settled
  - 2 Food
  - 1 Commerce
  - 1 Tutor
  - 0 Military
  - 3 Production
  - 2 Health
  - 1 Entertainment
Calculations:
- Group A sum = 5 + 2 + 1 + 1 + 0 = 9
- New Pop Equivalents = 9 // 3 = 3
- Remainder = 0 → no `UNIT_FREED_SLAVE`.
- Immigrants: 3 × `UNIT_CAPTIVE_IMMIGRANT`
- Remove Group A specialists.
- Production slaves (3) → 3 Merchant Caravans
- Health slaves (2) → BUG CAUSES: loop runs 3 times (iCountProd), tries to spawn 3 Healers but only 2 specialists exist.
- Entertainment (1) → 1 Story Teller.
- Population 11 → `(11 + 1)/2 = 6` Civilian Captives.
- Total units spawned (intended): 3 immigrants + 3 caravans + 2 healers + 1 storyteller + 6 civilian captives = 15 (actual with bug: 16 attempts at unit creation in health loop).

## 9. Code Structure and Readability Commentary

| Aspect | Assessment |
|--------|-----------|
| Naming | Mostly descriptive (“iCountHealth”, “iUnitImmigrant”), though some compromises (e.g., `iUnit`) reused. |
| Comments | Provide historical context but contain outdated statements and TODO hints. |
| Magic Numbers | `66` (chance for pop=1 case), `3` (slave-to-pop factor), `100` (random max), `44` (color index) — could be constants. |
| Repetition | Specialist conversions could be generalized. |
| Error Handling | None; relies on engine stability. |
| Logging | Only one debug log in combat branch; city raze side could benefit from debug-level logging for conversions. |

## 10. Interoperability with Other Systems

- **Captive Units:** Elsewhere in mod, these units likely feed into:
  - Ransom mechanics
  - Assimilation / settlement
  - Forced labor improvements
  - Trade or execution events
- **Immigrants:** May integrate with growth / migration subsystems in C2C (C2C has complex population dynamics).
- **Story Teller / Healer / Merchant Caravan:** Provide cultural, health, economic, or trade mission benefits.
- **Hidden Nationality:** Maintains clandestine warfare dimension.

## 11. Security / Stability Considerations

- No user input processed; safe from Python injection.
- Potential engine assertion if negative free specialist counts emerge (due to health loop bug).
- Performance impact minimal (loops bounded by specialist counts + population half-scaling).

## 12. Summary of Functionality

This script mediates post-combat and post-city-destruction capture logic, replacing simplistic slave handling with a nuanced captive/immigrant/role-based conversion system. It enhances gameplay by:
- Rewarding tactical combat with captives.
- Turning razed cities into a cascade of resource-like unit outcomes.
- Differentiating cultural / biological (Neanderthal) and occupational categories of captives.
- Laying groundwork (comments) for future civic-based probability modifiers.

## 13. Complete List of Distinct Game Elements Referenced

- Domains: `DOMAIN_LAND`
- UnitCombats: `UNITCOMBAT_SPECIES_NEANDERTHAL`
- Units:
  - `UNIT_CAPTIVE_NEANDERTHAL`
  - `UNIT_CAPTIVE_MILITARY`
  - `UNIT_FREED_SLAVE`
  - `UNIT_CAPTIVE_IMMIGRANT`
  - `UNIT_STORY_TELLER`
  - `UNIT_EARLY_MERCHANT_C2C`
  - `UNIT_HEALER`
  - `UNIT_CAPTIVE_CIVILIAN`
- Specialists:
  - `SPECIALIST_SETTLED_SLAVE`
  - `SPECIALIST_SETTLED_SLAVE_FOOD`
  - `SPECIALIST_SETTLED_SLAVE_PRODUCTION`
  - `SPECIALIST_SETTLED_SLAVE_COMMERCE`
  - `SPECIALIST_SETTLED_SLAVE_HEALTH`
  - `SPECIALIST_SETTLED_SLAVE_ENTERTAINMENT`
  - `SPECIALIST_SETTLED_SLAVE_TUTOR`
  - `SPECIALIST_SETTLED_SLAVE_MILITARY`
- Text Keys:
  - `TXT_KEY_MSG_NEANDERTHAL_CAPTIVE`
  - `TXT_KEY_MSG_MILITARY_CAPTIVE`
  - `TXT_KEY_MSG_FREED_SLAVES_AS`
  - `TXT_KEY_MSG_FREED_SLAVES_AS_IMMIGRANTS`
  - `TXT_KEY_MSG_CIVILIAN_CAPTIVE`
- Assets:
  - Icon: `Art/Interface/Buttons/Civics/Serfdom.dds`
- Colors:
  - `ColorTypes(44)` (mod-defined index)

## 14. Notable Omissions (Intentional or Legacy)
- Civic-based probability adjustments (mentioned as TODO).
- Great specialist handling (commented out block).
- No handling for naval or air domains.
- No attempt to merge with vanilla `CaptureUnitType` system beyond excluding units that already have one defined.

## 15. Reliability Assessment
- Mostly deterministic transformations.
- One critical bug (health loop).
- Risk of imbalance if captureProbability / resistance formulas escalate.
- Design scalable but harder to maintain without abstraction.

---

## 16. Concise Executive Recap

`CaptureSlaves.py` orchestrates two major gameplay augmentations:
1. Post-combat military captive generation for qualifying land battles, including special Neanderthal handling.
2. Comprehensive conversion pipeline when a city is razed: reassigning various slave specialists into freed units, immigrants, thematic utility units, and converting a portion of prior population into civilian captives.

It deeply integrates with C2C’s extended population, labor, and cultural systems and uses mod infrastructure for logging and localization. A small but important bug exists in the health specialist conversion loop.

