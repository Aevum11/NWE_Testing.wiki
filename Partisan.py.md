# Caveman2Cosmos: `Assets/Python/DancingHoskuld/Partisan.py`  
Comprehensive, exhaustive, line‑by‑line functional and systemic analysis.

---

## 1. File Identity and Context

- **File:** `Assets/Python/DancingHoskuld/Partisan.py`  
- **Module Purpose:** Implements the “Partisan” mechanic triggered after city conquest and post‑combat events in the Civilization IV: Beyond the Sword total conversion mod Caveman2Cosmos (C2C).  
- **Primary Responsibilities:**
  1. Spawn partisan resistance units for the losing (former) owner when a city is conquered under certain technological and situational conditions.
  2. Assign terrain‑, tech‑, and probability‑conditioned promotions to those spawned units.
  3. Inflict randomized non‑lethal damage to nearby enemy units (adjacent to the conquered city tile).
  4. Reduce city population proportional to partisan creation.
  5. Allow victorious partisan units a chance to capture (commandeer) certain defeated enemy unit types (siege, tracked, wheeled) as crippled war prizes.

- **Event Hooks Implemented:**
  - `onCityAcquired(argsList)` — reacts to the “city acquired” event propagated by the game’s Python event manager.
  - `onCombatResult(argsList)` — reacts after an individual combat resolution.

These functions are expected to be registered/recognized via the mod’s overarching Python event handling system (usually `CvEventManager.py` or a derivative in Civ4 modding). The file itself does not register them; it relies on external inclusion/import or explicit handler mapping.

---

## 2. Imports and Their Sources

### 2.1 `from CvPythonExtensions import *`
- **Origin:** A compiled Python extension provided by Civilization IV’s SDK (C++ exposed to Python). Not a normal `.py` file.  
- **Objects actually used in this file (explicit or implicit):**
  - `CyGlobalContext`
  - `CyGame`, `CyMap`, `CyPlot`, `CyCity`, `CyTeam`, `CyUnit`
  - `CyTranslator`
  - Enum-like or API constants via `getInfoTypeForString`
  - `UnitAITypes`, `DirectionTypes`
  - `ColorTypes`
  - `CyEngine`
- **Functionality Provided:** Access to internal game state, type resolution (string → integer IDs), random number generation, map and unit manipulation, messaging, and visual effects.

### 2.2 `import CvUtil`
- **Source File:** `Assets/Python/CvUtil.py` (standard Civ4 mod utility file; exists in most modpacks).
- **Used Symbol:** `CvUtil.sendMessage` — A helper function to enqueue UI/game messages to a specific player with icon/audio support.

---

## 3. Global Singletons Instantiated

```python
GC = CyGlobalContext()
GAME = GC.getGame()
TRNSLTR = CyTranslator()
```

- **`GC` (GlobalContext):** Central registry of all game database definitions (units, promotions, technologies, civics, traits, etc.).
- **`GAME`:** Global game object (turn, random seeds, active player, victory status, etc.).
- **`TRNSLTR`:** Localization helper translating text keys defined in XML (e.g., in `Assets/XML/Text/` files).

---

## 4. Function: `onCityAcquired(argsList)`

### 4.1 Arguments Unpacked
```python
iOwnerOld, iOwnerNew, CyCity, bConquest, bTrade, bAutoRaze = argsList
```
- `iOwnerOld`: Player ID of the previous owner.
- `iOwnerNew`: Player ID of the new owner.
- `CyCity`: City object.
- `bConquest`: Whether acquisition was by military conquest.
- `bTrade`: Whether via trade/diplomacy.
- `bAutoRaze`: Whether the city was automatically razed (size threshold & rules).

### 4.2 Early Exit Conditions (Lines 61–72)
1. `if not bConquest or not CyCity.isOccupation(): return`
   - Requires a fresh conquest and that the city is in occupation (i.e., has resistance/unrest period).
2. Old owner must still be alive:  
   `if not CyPlayerOld.isAlive(): return`
3. Old owner’s team must have `TECH_RIFLING` or no partisans appear.

**Gameplay Impact:** Prevents partisans from trivial recapture liberations, trades, or early eras.

### 4.3 Determination of Partisan Count (Lines 74–102)

#### 4.3.1 Base Calculation
```python
iPop = CyCity.getPopulation()
nPartisan = 1 + iPop / 5
```
- Python 2 integer division:
  - Pop 1–4 → 1 partisan
  - Pop 5–9 → 2
  - Pop 10–14 → 3
  - Pop 15–19 → 4
  - Pop 30 → 7, Pop 55 → 12 (as commented).

#### 4.3.2 Random Modifier Magnitude
```python
iRandom = int(iPop ** 0.4)
```
Approximate mapping:
- Pop 1 → 1
- Pop 6 → 2
- Pop 16 → 3
- Pop 32 → 4
- Pop 56 → 5

#### 4.3.3 Relative Military Power Adjustment
```python
if CyPlayerOld.getPower() > GC.getPlayer(iOwnerNew).getPower():
    nPartisan -= GAME.getSorenRandNum(1 + iRandom, ...)
else:
    nPartisan += GAME.getSorenRandNum(1 + iRandom, ...)
```
- If the loser was stronger, fewer partisans spawn (simulating less desperation?).
- Otherwise more spawn (underdog insurgency effect).
- `getSorenRandNum(N, tag)` returns [0..N-1]; thus additive/subtractive magnitude can be zero.

#### 4.3.4 Cultural Suppression Factor
```python
if nPartisan > 0:
    nPartisan = nPartisan * (100 - cityCulturePercentOfNewOwner) / 100
```
- Integer truncation again.
- If the new owner already had e.g. 40% culture → reduces partisan count by 40%.
- If culture dominance is very high, this can drive count down to 0.

#### 4.3.5 Protective Trait Bonus
```python
if nPartisan > -1 and CyPlayerOld.hasTrait(PROTECTIVE):
    nPartisan += 1
elif nPartisan < 1:
    return
```
- Trait can rescue a near‑zero count (e.g., n=0 → becomes 1).
- If final value < 1 after the logic (and not rescued) aborts routine.

**Net Result:** A dynamic, power-, population-, and culture-scaled insurgent spawn number with mild randomization and trait amplification.

### 4.4 Plot Candidate Selection (Lines 103–133)

#### 4.4.1 Data Prepared:
- `ft_forest`, `ft_jungle` (feature IDs)
- `it_fort` (fort improvement ID)
- City coordinates `iX`, `iY`
- `firstRing` list intended to enumerate immediate adjacent tiles.

##### NOTE: Bug / Inconsistency
`firstRing = [(iX-1, iY-1), (iX-1, iY), (iX-1, iY-1), (iX, iY-1), (iX, iY+1), (iX+1, iY-1), (iX+1, iY), (iX+1, iY+1)]`
- `(iX-1, iY-1)` is duplicated.
- `(iX-1, iY+1)` (a true ring position) is missing.
- This biases weighting (double weight for NW tile, zero for SW/NE variant depending orientation).
- Potential unintended randomness skew.

#### 4.4.2 Spatial Scan:
Loops over a square from (x-3,y-3) to (x+3,y+3).
Filters out:
- Invalid plots
- Cities
- Water
- Impassables
- Plots containing visible enemy units of old owner (prevents immediate overcrowding/combat conflict)

Adds each qualifying `CyPlot` once, with additional weighting:
- If in `firstRing` → added again (double probability).
- If also hills OR forest/jungle OR fort improvement → adds +4 more (total up to 6 entries), greatly increasing likelihood of near‑defensible terrain.

**Effect:** Weighted random distribution favors defensible inner ring terrain with natural cover or fortifications, mimicking guerrilla emergence.

If no plots meet criteria: early return.

### 4.5 Technology & Promotion Preparation (Lines 135–206)

Accumulates two counters:
- `drillpromotiontech`: increments for each of (Assembly Line, Industrialism, Rocketry, Plastics) — max 4.
- `combatpromotiontech`: increments for each of (Personal Computers, Robotics, Composites, Laser) — max 4.

Boolean flags for:
- Assembly Line (affects Drill count + enables Woodsman II / Guerilla II chance)
- Industrialism (affects Drill count + enables Woodsman III / Guerilla III chance)
- Railroad (enables Flanking I)
- Combustion (if RR present, enables Flanking II)
- Radio (enables 50% Morale chance)
- Fascism (50% chance to add one extra combat promotion roll)
  
Promotion IDs resolved conditionally to avoid lookups if not needed.

### 4.6 Messaging Setup
Identifies active player (`iPlayerAct`) to determine if system should push UI message feedback to old or new owner.

### 4.7 Partisan Unit Creation Loop (Lines 217–223)

For each count:
1. Randomly pick weighted plot.
2. Spawn a `UNIT_PARTISAN` owned by the old (losing) player:
   ```python
   CyPlayerOld.initUnit(UNIT_PARTISAN, x, y, UnitAITypes.UNITAI_ATTACK_CITY, DirectionTypes.NO_DIRECTION)
   ```
   - Assigns unit AI role as attack city (aggressive insurgent posture).

### 4.8 Promotion Assignment (Lines 224–295)

All of this logic is indented inside the creation loop, so it applies per spawned unit independently.

#### 4.8.1 Drill Promotions
- Looped `drillpromotiontech` times.
- Sequentially sets DRILL I → IV.
- Excess iterations beyond promotions available are harmless (loop ends early when no further condition passes).

#### 4.8.2 Flanking Promotions
- RR always → Flanking I.
- RR + Combustion → Flanking II.

#### 4.8.3 Morale
- Radio: 50% chance (`getSorenRandNum(2)` returns 0 or 1; condition triggers if result ≠ 0).

#### 4.8.4 Combat Promotions
- Base attempt count = `combatpromotiontech`
- +1 extra attempt with 50% probability if Fascism.
- Each attempt promotes up the chain Combat I → VI (max 6).
- No randomness in which level given (ordered filling).

#### 4.8.5 Terrain-Based Promotions (FOREST/JUNGLE)
- Always Woodsman I if spawned on forest/jungle tile.
- 75% chance for Woodsman II if Assembly Line.
- Conditional 75% (again) for Woodsman III if Industrialism AND Woodsman II succeeded → actual overall 56.25%.

#### 4.8.6 Terrain-Based Promotions (HILLS)
- Always Guerilla I on hills.
- 75% for Guerilla II (Assembly Line).
- Conditional 75% (again) for Guerilla III (Industrialism) → same 56.25% cascade.

#### 4.8.7 Probability Mechanism Note
`if GAME.getSorenRandNum(4, "..."):` tests truthiness of returned integer 0–3.  
- Succeeds for 1,2,3 → 75% success rate.
- Pattern repeated for tier III gating.

### 4.9 Localized Tactical Damage Burst (Lines 297–338)

#### 4.9.1 Enemy Unit Collection
```python
for CyPlotX in CyCity.plot().rect(1, 1):
```
- Likely iterates through a rectangular (or diamond) region of radius 1 around the CITY TILE (NOT the partisan's spawn tile).
- All visible enemy units to old owner are aggregated.

#### 4.9.2 Damage Application
- Limit maximum targeted units to at most 5.
- If more than 1 candidate: randomly choose number of victims (1..N).
- Each victim:
  - Random damage 15–30 (`getSorenRandNum(16)+15`).
  - Capped at `currentHP - 1` to ensure non-lethal.
  - Visual effect triggered: `EFFECT_EXPLOSION_CITY`.
  - UI ephemeral message per unit (empty text but with icon).

#### 4.9.3 Design Implication
- All partisans (if multiple) independently re-run this logic referencing the same adjacent 1-tile ring around city center — cumulative chip damage possible.
- Performance inefficiency: Rebuilding `lEnemyUnits` for each unit; could be hoisted outside loop if intentional uniform targeting zone was desired.

### 4.10 Feedback Messaging (Lines 339–353)

- If no damage dealt: use text keys:
  - New owner: `TXT_KEY_PARTISAN_GAMETXT4`
  - Old owner: `TXT_KEY_PARTISAN_GAMETXT3`
- If damage occurred:
  - New owner: `TXT_KEY_PARTISAN_GAMETXT2` (with (cityName, totalDamage))
  - Old owner: `TXT_KEY_PARTISAN_GAMETXT1` (same formatting)
- All messages: Despotism civic button art used (`'Art/Interface/Buttons/civics/despotism.dds'`) with differing color channels (7 vs 44).

(Actual localized strings are defined in XML text assets; not shown here but typically under `Assets/XML/Text/` with matching `<TEXT>` tags.)

### 4.11 Population Reduction (Lines 355–360)

```python
if nPartisan > 1:
    nPartisan -= 1
    if iPop > nPartisan:
        CyCity.changePopulation(-nPartisan)
    elif iPop > 1:
        CyCity.changePopulation(1 - iPop)
```

Mechanics:
- If at least 2 (post-culture-modified) partisans were produced, reduce population by `(nPartisan - 1)` (because it decrements first).
- Failsafe: If population is already lower than deduction target, it drops city to size 1.
- Edge Case: Because `nPartisan` was modified earlier by culture and trait, this reduction may not reflect the raw number of units actually spawned (since spawn loop uses pre-decrement copy `iCount = nPartisan`). Potential off-by-one conceptual mismatch but consistent with a design choice to leave 1 “base” population unpenalized.

---

## 5. Function: `onCombatResult(argsList)`

### 5.1 Arguments
```python
CyUnitW, CyUnitL = argsList
```
- Winning and losing `CyUnit` objects after combat.

### 5.2 Eligibility Check
Only triggers if the winner is a Partisan:
```python
if CyUnitW.getUnitType() == GC.getInfoTypeForString('UNIT_PARTISAN'):
```

### 5.3 Capturable Unit Classes
- Siege units (`UNITCOMBAT_SIEGE`) → 10% chance
- Tracked or Wheeled (custom extended C2C unit combat classes: `UNITCOMBAT_TRACKED`, `UNITCOMBAT_WHEELED`) → 5% chance
- Anything else → no capture attempt.

### 5.4 Capture Resolution
If random roll succeeds:
1. Identify losing unit’s type.
2. Spawn a duplicate unit for the partisan’s owner at the partisan’s tile.
3. Apply 75% damage (so unit is heavily crippled).
4. Call `finishMoves()` to freeze further movement this turn.
5. Send a message:
   - To winner if active: `TXT_KEY_PARTISAN_CAPTURE_UNIT2`
   - To loser if active: `TXT_KEY_PARTISAN_CAPTURE_UNIT1`
   - Inserts captured unit description from `GC.getUnitInfo(iUnitL).getDescription()`

**Gameplay Impact:** Gives guerrilla forces a small logistical recovery mechanic—appropriating enemy machinery, reinforcing asymmetric warfare flavor.

---

## 6. Summary of Game Effects

| Mechanic | Trigger | Effect | Scaling Factors |
|----------|---------|--------|-----------------|
| Partisan Spawn | Conquest of a city whose former owner has Rifling | Spawns resistance units owned by former owner | City population, relative military power, culture %, Protective trait, randomness |
| Promotion Quality | At spawn | Grants tech-tier Drill, Combat, Flanking, Morale | Specific technologies researched |
| Terrain Specialization | At spawn | Woodsman / Guerilla trees | Forest/Jungle/Hill spawn plot + industrial tech gates |
| Area Disruption | Immediately after spawn | Non-lethal chip damage (15–30 each) to up to 5 adjacent enemy units around city center | Number of partisans (each repeats the sequence) |
| Population Reduction | After processing | Reduces city population by (effective partisans −1) | Post-culture, post-trait adjusted partisan count |
| War Prize Capture | After any combat where a partisan wins | 5–10% chance to capture destroyed enemy siege/tracked/wheeled unit at 75% damage | Unit combat class, random roll |

---

## 7. Notable Implementation Details / Potential Issues

1. **`firstRing` Bug / Omissions**  
   - Duplicate coordinate and a missing adjacent tile skew spawn weighting.

2. **Enemy Damage Radius**  
   - Damage always computed relative to the city’s plot, not each partisan’s plot. If intended to represent sabotage near the urban center, fine; if meant to be local to each partisan, it’s a logic oversight.

3. **Population Deduction vs Actual Spawn Count**  
   - Population reduction uses a modified `nPartisan` after decrement; may not reflect actual number of units (especially when culture truncation + trait interplay happen). Documented behavior, but could confuse maintainers.

4. **Repeated Lookups**  
   - Calls like `GC.getInfoTypeForString` inside loops are relatively cheap but could be cached more aggressively for micro-optimization.

5. **Promotion Over-Iteration**  
   - Loops that continue after all tiers assigned are harmless but slightly wasteful.

6. **Inconsistent Random Patterning**  
   - Some random checks use truthiness of `getSorenRandNum(N)` (probability = (N-1)/N), others explicit 50% patterns with `getSorenRandNum(2)`.

7. **Spawn Terrain Weighting**  
   - Adds multiple duplicate references to `plots` list to simulate weights. This is correct but could be replaced by weighted choice for clarity.

8. **Non-Lethal Damage Mechanic**  
   - Ensures attrition without instant kills (HP cannot drop to 0). Contributes to a harassment attrition design philosophy.

9. **Hardcoded Art and Effect References**  
   - Image paths and effect constants (`EFFECT_EXPLOSION_CITY`) need to exist; missing assets would cause UI/log errors.

10. **Localization Keys**  
    - Keys used:  
      - `TXT_KEY_PARTISAN_GAMETXT1`  
      - `TXT_KEY_PARTISAN_GAMETXT2`  
      - `TXT_KEY_PARTISAN_GAMETXT3`  
      - `TXT_KEY_PARTISAN_GAMETXT4`  
      - `TXT_KEY_PARTISAN_CAPTURE_UNIT1`  
      - `TXT_KEY_PARTISAN_CAPTURE_UNIT2`  
    - These must be defined in XML text resources for correct in‑game display.

---

## 8. Data Flow Overview (onCityAcquired)

1. Validate conquest + occupation + old owner alive + Rifling prereq.
2. Compute base partisan count from population.
3. Modify count by relative power random delta.
4. Reduce by new owner culture percentage.
5. Add +1 if Protective.
6. Abort if now < 1.
7. Build weighted candidate plot list (3-tile radius).
8. Preload promotion tech flags and counters.
9. Loop over count:
   - Pick weighted plot.
   - Spawn unit.
   - Assign tech-based promotions (Drill, Flanking, Morale, Combat).
   - Assign terrain-based promotions (Woodsman/Guerilla).
   - Apply possible adjacent enemy damage (city-center radius).
   - Emit UI spawn messages.
10. Aggregate total damage and produce summary message.
11. Reduce city population by (effectivePartisans - 1), but not below 1.

---

## 9. Data Flow Overview (onCombatResult)

1. Check if winning unit is Partisan.
2. Identify losing unit’s combat class.
3. Determine capture chance (10% or 5%).
4. Random roll; on success:
   - Spawn captured unit for winner.
   - Set its damage to 75%.
   - Lock its moves.
   - Display appropriate localized message to active player.
5. Exit.

---

## 10. Referenced Game Concepts (Resolved by `getInfoTypeForString`)

| Symbol | Type Category | Inferred Purpose |
|--------|---------------|------------------|
| `TECH_RIFLING` | Technology | Unlocks partisan spawning |
| `TECH_ASSEMBLY_LINE`, `TECH_INDUSTRIALISM`, `TECH_ROCKETRY`, `TECH_PLASTICS` | Technologies | Drill promotion scaling |
| `TECH_RAILROAD`, `TECH_COMBUSTION` | Technologies | Flanking I/II access |
| `TECH_RADIO` | Technology | 50% chance Morale |
| `TECH_FASCISM` | Technology | 50% extra combat promotion |
| `TECH_PERSONAL_COMPUTERS`, `TECH_ROBOTICS`, `TECH_COMPOSITES`, `TECH_LASER` | Technologies | Combat promotion scaling |
| `TRAIT_PROTECTIVE` | Trait | +1 partisan |
| `UNIT_PARTISAN` | Unit | Spawned insurgent |
| `PROMOTION_*` set | Promotions | Assigned conditionally |
| `IMPROVEMENT_FORT` | Improvement | Plot weighting |
| `EFFECT_EXPLOSION_CITY` | Visual effect | Damage feedback |
| `UNITCOMBAT_SIEGE`, `UNITCOMBAT_TRACKED`, `UNITCOMBAT_WHEELED` | Unit Combat Classes | Capture eligibility |
| ColorTypes(7/11/44) | UI colors | Message styling |

---

## 11. Code Quality and Maintenance Suggestions

| Issue / Pattern | Suggestion |
|------------------|------------|
| Duplicate / missing entries in `firstRing` | Correct the ring list to cover all 8 adjacent tiles uniformly. |
| Recomputing enemy list per partisan | Precompute once if intended to apply uniformly; or change to center on each spawned partisan for tactical variety. |
| Integer truncation on culture scaling | Consider float math (Python 2: `from __future__ import division`) or reorder operations to reduce early rounding shrinkage if finer scaling desired. |
| Population reduction semantics unclear | Store original spawn count and use that directly for clarity. |
| Weighted list repetition | Replace with tuple list & cumulative weights, or `random.choice` abstraction for maintainability. |
| Promotion loops with sequential `if/elif` | Could map counts to arrays and slice for cleaner scaling. |
| 75% probability idiom | Replace `if getSorenRandNum(4):` with explicit compare for readability (`if getSorenRandNum(4) != 0:`). |
| Hardcoded art button | Localize or parameterize for future UI themes. |
| Terrain weighting logic implicit | Document exact weighting multipliers in comments. |

---

## 12. Behavioral Example (Hypothetical Scenario)

City size 24, old owner weaker, new owner has 30% culture in city, old owner has: Rifling, Assembly Line, Industrialism, Rocketry, Plastics, Railroad (no Combustion), Radio, Fascism, Personal Computers & Robotics (but not Composites, Laser), Protective trait.

1. Base count: `1 + 24/5 = 1 + 4 = 5`.
2. `iRandom = int(24 ** 0.4) ≈ int(3.3) = 3`.
3. Old weaker → add random 0–3. Suppose +2 → 7.
4. Culture scaling: 70% of 7 → `7 * 70 / 100 = 490 / 100 = 4` (integer truncation).
5. Protective trait → 5 partisans.
6. Each partisan gets:
   - Drill I–IV (4 drill tech increments).
   - Flanking I (Railroad).
   - 50% Morale (Radio per unit independently).
   - Combat promotions: 2 base (Personal Computers + Robotics) + 50% chance extra. Suppose random grants +1 → attempt 3 tiers: Combat I–III.
   - Terrain promotions depending on chosen spawn plot (may have Woodsman/Guerilla sets).
7. Each partisan iteration attempts damage cycle around city center—up to 5 enemy units per partisan (non-lethal).
8. City population reduced by `(5 - 1) = 4`.

---

## 13. Exhaustive Listing of Message / Localization Keys and Assets

| Usage Context | Key / Asset |
|---------------|-------------|
| Damage summary (old owner, damage >0) | `TXT_KEY_PARTISAN_GAMETXT1` |
| Damage summary (new owner, damage >0) | `TXT_KEY_PARTISAN_GAMETXT2` |
| No damage (old owner) | `TXT_KEY_PARTISAN_GAMETXT3` |
| No damage (new owner) | `TXT_KEY_PARTISAN_GAMETXT4` |
| Capture (loser informed) | `TXT_KEY_PARTISAN_CAPTURE_UNIT1` |
| Capture (winner informed) | `TXT_KEY_PARTISAN_CAPTURE_UNIT2` |
| Icon (summary messages) | `Art/Interface/Buttons/civics/despotism.dds` |
| Spawn flare icon | `Art/Interface/Buttons/Units/sparth/guerilla.dds` |
| Damage icon | `Art/Interface/Buttons/actions/destroy.dds` |
| Sound (spawn) | `'AS2D_CITY_REVOLT'` |
| Effect (unit damage) | `EFFECT_EXPLOSION_CITY` |

---

## 14. Complete Logical Dependency Chain

- Requires game event dispatcher to pass conquest/combat events.
- Requires definitions for UNIT_PARTISAN, all referenced promotions, technologies, traits (XML game data).
- Requires translator text keys (XML Text assets).
- Requires art assets and effect IDs.
- Depends on random number generator from `GAME.getSorenRandNum`.
- Relies on Python environment embedded in Civ4 (Python 2.x semantics).
- Promotion logic depends heavily on consistent naming in `getInfoTypeForString`.
- Capture mechanic depends on custom (C2C-extended) unit combat classes (`UNITCOMBAT_TRACKED`, `UNITCOMBAT_WHEELED`), not present in vanilla Civ4.

---

## 15. Exhaustive Line Group Breakdown

| Line Range | Purpose |
|------------|---------|
| 1–23 | Documentation/comment design table for partisan counts & modifiers |
| 26–49 | Documentation/comment design table for promotion acquisition logic |
| 51–56 | Imports & global context retrieval |
| 58–72 | Event function start & gating conditions |
| 74–102 | Partisan count computation and exit conditions |
| 107–133 | Spawn plot candidate collection & weighting |
| 135–168 | Drill promotion tech accumulation |
| 169–177 | Railroad/Combustion (Flanking) logic |
| 178–191 | Radio, Fascism, Combat techs accumulation |
| 193–205 | Resolve promotion IDs conditionally |
| 207–215 | Active player for messaging & initialize counters |
| 217–223 | Partisan spawn loop skeleton |
| 224–241 | Drill promotions assignment |
| 243–269 | Flanking, Morale, Combat promotions assignment |
| 273–295 | Terrain-based Woodsman / Guerilla promotions assignment |
| 297–338 | Adjacent enemy unit damage logic & per-partisan feedback |
| 339–353 | Aggregate damage result messaging |
| 355–360 | Population reduction after spawn |
| 363–398 | Combat result capture mechanic |

---

## 16. Reliability and Edge Cases

| Scenario | Behavior |
|----------|----------|
| Culture 100% new owner | `nPartisan` goes to 0 → abort (no resistance). |
| Very low population (1) | Always at least 1 base (if random subtract does not kill it and culture doesn’t zero it). |
| Old owner stronger + high pop | Potential subtraction reduces spawn size, simulating organized retreat vs insurgency. |
| Multiple partisans + few enemy units | Same units can be damaged multiple times cumulatively (unless already at HP=1). |
| City auto-razed | `bConquest` true but if auto-razed, function may still run unless `isOccupation()` is False (razed cities shouldn't be in occupation, so it aborts). |
| Trait not present | No rescue of low counts → nPartisan may be zero after scaling. |
| Missing text keys | UI strings would display raw key names (user-facing roughness). |
| Promotions already inherent to unit template | Code checks `isHasPromotion` sequentially, so it will skip to the next tier gracefully. |

---

## 17. Conceptual Design Philosophy

- **Narrative:** Guerrilla resistance emerges in technologically mature eras (Rifling onward), scaling with urban size and underdog desperation.
- **Balance Levers:** Tech gating, culture suppression, trait bonuses, controlled non-lethal harassment, population exchange (representing civilians mobilizing).
- **Progression:** As the losing civilization advances technologically, its irregular forces gain more sophisticated tactical capabilities (Drill, Combat, Flanking).
- **Asymmetry:** Capture mechanic models opportunistic salvage and turn of war matériel into partisan assets.

---

## 18. Potential Enhancements (If Extending)

| Enhancement | Rationale |
|-------------|-----------|
| Scale damage radius with number of partisans | More dynamic insurgency impact. |
| Tie partisan appearance also to civics (Nationhood table in comment not implemented here) | Documentation mentions +3 with Nationhood but code does not implement it — could be an omission. |
| Use weighted random library or structured probability tables | Clean up repetition and magic numbers. |
| Fix `firstRing` coordinates | Ensure fairness and consistency. |
| Distinguish per-partisan damage zone (centered on their spawn plot) | Adds tactical emergence realism. |
| Add logging for debugging spawn counts | Improves maintainability & balancing ability. |
| Avoid population floor weirdness | Make reduction explicitly `(spawnedUnits - 1)` referencing actual spawn count variable. |

---

## 19. Discrepancy Between Comment Header and Implementation

Header comments (lines 8–23, 26–49) describe:
- Detailed scaling ranges (e.g., city size brackets, Nationhood civic +3, Protective +1).
- Promotion progression including Computers → Should map to `TECH_PERSONAL_COMPUTERS` (present).
- Nationhood civic bonus IS NOT implemented in code (no check for civic).  
  → Either intentionally removed or oversight.

---

## 20. Final Evaluation

This script robustly injects a late-era resistance layer adding tactical friction to conquest in C2C. Its logic is clear but shows minor drift between design comments and implemented mechanics (notably Nationhood). The probabilistic layering of promotions and damage plus population penalty create a coherent emergent narrative fitting the mod’s depth orientation.

All functional pathways, dependencies, and structural behaviors have been exhaustively described above based on the provided file contents.

---

## 21. Quick Reference Cheat Sheet

| Aspect | Core Rule |
|--------|-----------|
| Prerequisite | Old owner must have Rifling |
| Base Count | `1 + (pop // 5)` |
| Power Differential | Stronger loser → subtract random; weaker loser → add random |
| Culture Suppression | Multiply by (100 − % new owner culture)/100 |
| Trait Modifier | Protective: +1 |
| Tech → Drill | Assembly Line, Industrialism, Rocketry, Plastics (each +1 tier) |
| Tech → Combat | Personal Computers, Robotics, Composites, Laser (each +1 tier) |
| Fascism | 50% +1 combat tier attempt |
| Terrain | Forest/Jungle → Woodsman chain; Hills → Guerilla chain |
| Rail / Combustion | Flanking I / Flanking II |
| Radio | 50% Morale |
| Damage | Each partisan: up to 5 nearby enemy units (city-center radius), 15–30 non-lethal |
| Population Hit | (EffectivePartisans − 1) |
| Capture | Partisan victory vs Siege (10%) or Tracked/Wheeled (5%) |

