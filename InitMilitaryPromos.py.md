# Caveman2Cosmos: `InitMilitaryPromos.py` — Comprehensive Technical Analysis

## 1. File Identity

- Path: `Assets/Python/DancingHoskuld/InitMilitaryPromos.py`
- Purpose: Implements an automatic conditional “militia-style” promotion assignment system for newly built units based on the local environment (terrain/features/hills/water) around the producing city and the player’s active civics.
- Trigger Context: Intended to be invoked from an event hook (usually the `onUnitBuilt` event in the mod’s `CvEventManager` or an equivalent dispatcher).
- Design Lineage: Comment references inspiration “based on a prototype from FfH mod” (Fall from Heaven, a well‑known Civilization IV total conversion mod).

## 2. Imported Module

### `from CvPythonExtensions import *`
- This is the standard Civilization IV Python API exposure layer provided by Firaxis. It supplies Python bindings to underlying C++ engine classes.
- Common classes / functions used in this file:
  - `CyGlobalContext()` → Returns global game singleton (assigned to `GC`).
  - `GC.getInfoTypeForString(name)` → Resolves XML-defined type names (e.g. `PROMOTION_...`, `FEATURE_...`, `TERRAIN_...`) to integer IDs.
  - `GC.getTERRAIN_DESERT()` → Direct accessor (some base terrains have dedicated getters).
  - `GC.getPlayer(playerID)` → Returns a `CyPlayer` instance.
  - `GC.getMap()` → Returns a `CyMap` instance to access plots.
  - `GC.getGame().getSorenRandNum(max, logString)` → Pseudo-random number generator (0 ≤ result < max).
  - Enums: `DomainTypes.DOMAIN_LAND`, `DomainTypes.DOMAIN_SEA`.
- The physical source file (`CvPythonExtensions.py`) is part of the Civilization IV installation / SDK integration layer, not authored specifically in this repository (though the mod depends on it). It bridges to compiled game DLL logic (the Caveman2Cosmos DLL in this modded environment).

## 3. Global Objects and Variables

- `GC = CyGlobalContext()` (line 7): Central registry for all XML and runtime game information.
- The `init()` function defines (via `global`) the following module-level variables:
  - `giMilInstCivic` → ID of `CIVIC_MARTIAL`.
  - `giVolArmyCivic` → ID of `CIVIC_VOLUNTARY`.
  - `gaiSettlerWorkerCombatList` → List of unit combat class IDs that are excluded from receiving environment-based promotions (settlers, workers, sea workers).
  - `aReefList` → List of reef-related feature IDs (used for naval domain checks).
  - `aTreeList` → List of arboreal feature IDs (forests, jungles, bamboo variants) used to count “tree” presence near city.
- These globals MUST be initialized by calling `init()` before `onUnitBuilt()` is ever executed. Failing to do so leads to `NameError` exceptions when the lists or civic IDs are referenced.

## 4. Function-by-Function Breakdown

### 4.1 `init()`
Purpose: Resolve and cache frequently used XML string identifiers into integer IDs to avoid repeated lookups and to establish classification lists.

Details:
- Creates exclusion list `gaiSettlerWorkerCombatList` — ensures that economic / civilian unit types (settler, worker, sea worker) do not receive random militia-style promotions.
- Builds `aReefList` — includes multiple reef and coral variants, including “beacon” and “lighthouse” versions (likely upgraded improvements or feature states).
- Builds `aTreeList` — includes different forest states and jungle/bamboo; used to approximate wooded terrain density.
- Retrieves civic IDs for two military-related civics:
  - `CIVIC_MARTIAL`
  - `CIVIC_VOLUNTARY`
- These civics each increment a “military intensity” factor (`iMilitaryCivic`) at unit creation time.

### 4.2 `onUnitBuilt(argsList)`
Arguments (implied by Civ IV event system):
- `argsList[0]` → `city` (`CyCity`)
- `argsList[1]` → `unit` (`CyUnit`)

Operation Flow:
1. Retrieve player object: `pPlayer = GC.getPlayer(unit.getOwner())`.
2. Initialize `iMilitaryCivic = 0`.
3. Increment `iMilitaryCivic` by 1 for each of the two civics currently active.
   - Range of `iMilitaryCivic`: 0, 1, or 2.
4. If `iMilitaryCivic == 0`: No further processing — exit early (no promotions).
5. Check if unit combat type is NOT in exclusion list AND is not a “world unit” (i.e., unique hero / wonder-like unit) via `not isWorldUnit(unit.getUnitType())`.
   - NOTE: `isWorldUnit()` is referenced but NOT defined in this file. It is expected to be:
     - Either imported implicitly via the wildcard import if made available (e.g. from another Python utility module loaded into the global namespace),
     - Or defined elsewhere in the mod’s Python environment.
     - If missing in the runtime context, this would raise a `NameError`. (Tracing this would require inspecting other Python support files like `CvGameUtils.py`, `PyHelpers.py`, or a custom utility module; not shown here.)
6. Record city coordinates (`iX`, `iY`) and obtain global map.
7. Branch on `unit.getDomainType()`:
   - `DOMAIN_LAND`: Perform 3x3 plot environmental scan (city tile and immediate ring).
   - `DOMAIN_SEA`: Perform equivalent scan but filtered for water tiles.

#### 4.2.1 Land Domain Branch
Variables initialized to zero (counters):
- `iNumCold`, `iNumHot`, `iNumBush`, `iNumHill`, `iNumTree`, `iNumCoast`.

Terrain type IDs resolved:
- Cold group: `iTaiga`, `iTundra`, `iPermafrost` (Note: `iPermafrost` is redundantly assigned `TERRAIN_TUNDRA` — likely an oversight; true permafrost might have intended a separate terrain if it exists).
- `iSnow` uses `TERRAIN_ICE` (possibly functioning as a terrain or misclassified — depends on XML).
- Hot/dry group: `iDesert`, `iDunes`, `iSaltFlats`.
- “Bush” / marginal group: `iBarren`, `iRocky`, `iScrub`, `iMarsh`.
- Additional environment types: `iDesert` using a specialized getter `GC.getTERRAIN_DESERT()` (consistent with base Civ IV pattern for some fundamentals).

Loop:
- Iterate `x` in `[iX-1, iX, iX+1]`, `y` likewise → 9 plots (subject to map edge validity).
- Acquire plot via `MAP.plot(x, y)`. If invalid (`None`), skip.
- If water:
  - If coastal (`plot.isCoastal()`): increment `iNumCoast`.
  - Continue (skip terrain classification because we separate aquatic from land).
- If hills or peak: increment `iNumHill`.
- Retrieve `iTerrain = plot.getTerrainType()`:
  - If in hot set → `iNumHot += 1`
  - Else if in cold set (taiga/tundra/ice/permafrost) → `iNumCold += 1`
  - Else if in marginal set (barren/rocky/scrub/marsh) → `iNumBush += 1`
- Retrieve feature:
  - If `plot.getFeatureType()` is valid (`>-1`) and in `aTreeList` → `iNumTree += 1`.

Promotion Attempt Phase (probabilistic):
- Each environment counter is multiplied by a scalar AND by `iMilitaryCivic`.
- Promotions requested (in order):
  1. Trees → `PROMOTION_GREEN_WARDEN` with chance = `iNumTree * 1.25 * iMilitaryCivic`
  2. Cold → `PROMOTION_WINTERBORN` with chance = `iNumCold * 1.25 * iMilitaryCivic`
  3. Hot → `PROMOTION_SAND_DEVIL` with chance = `iNumHot * 1.5 * iMilitaryCivic`
  4. Bush → `PROMOTION_BUSHMAN` with chance = `iNumBush * 2 * iMilitaryCivic`
  5. Hills → `PROMOTION_CLIFF_WALKER` with chance = `iNumHill * 1.5 * iMilitaryCivic`
  6. Coast proximity (adjacent water but coastal) → `PROMOTION_AMPHIBIOUS` with chance = `iNumCoast * 1.5 * iMilitaryCivic`

Observations:
- Multiple promotions can be granted; there is no exclusivity.
- A tile can increment multiple counters (e.g., a hill with a forest contributes to both `iNumHill` and `iNumTree`).
- Coast counting occurs only for water plots adjacent to city that are coastal (land tiles that are coastal do not increment `iNumCoast` directly).

#### 4.2.2 Sea Domain Branch
Counters:
- `iNumReef`
- `iNumIce`

Reef Feature IDs pre-resolved in `aReefList`. Ice feature ID resolved locally each time (`iIce = GC.getInfoTypeForString('FEATURE_ICE')`).

Loop:
- Same 3x3 iteration.
- Skip non-water plots.
- For water plots:
  - Fetch feature.
  - Ignore if no feature.
  - If in reef list → increment `iNumReef`
  - Else if equals ice → increment `iNumIce`

Promotion Attempt Phase:
1. Reef density → `PROMOTION_COASTAL_ASSAULT1` with chance = `iNumReef * 1.25 * iMilitaryCivic`
2. Ice adjacency → `PROMOTION_COASTAL_GUARD1` with chance = `iNumIce * 1.25 * iMilitaryCivic`

No amphibious promotion here; design segregates naval vs land logic.

### 4.3 `attemptPromotion(pUnit, iChance, szProposedPromotion)`
Mechanics:
- Draws random integer: `GC.getGame().getSorenRandNum(100, "")` → uniform 0–99.
- If result `< iChance`:
  - Resolve promotion ID.
  - Check `pUnit.canAcquirePromotion(ePromotion)`.
  - If permissible: assign via `pUnit.setHasPromotion(ePromotion, True)`.

Important Probability Note:
- `iChance` is not clamped to `[0, 100]`.
- If `iChance >= 100`, promotion success becomes guaranteed (because any random result 0–99 is `< iChance`).
- If environment counts grow beyond expected small numbers (e.g., mod expansion adds larger scan radius in future or stacking via 2 civics), guaranteed promotion scenarios become common.

## 5. Data and XML Dependencies

These string identifiers must exist in the mod’s XML definitions (typical locations given standard Civ4 mod structure, though exact file names in Caveman2Cosmos may be extended):
- Civics: `CIVIC_MARTIAL`, `CIVIC_VOLUNTARY` (likely in `CIV4CivicInfos.xml`).
- Unit Combats: `UNITCOMBAT_SETTLER`, `UNITCOMBAT_WORKER`, `UNITCOMBAT_SEA_WORKER` (`CIV4UnitCombatInfos.xml` or integrated).
- Features: `FEATURE_REEF`, `FEATURE_REEF_BEACON`, `FEATURE_REEF_LIGHTHOUSE`, `FEATURE_CORAL_REEF`, `FEATURE_CORAL_REEF_BEACON`, `FEATURE_CORAL_REEF_LIGHTHOUSE`, `FEATURE_FOREST`, `FEATURE_FOREST_YOUNG`, `FEATURE_FOREST_ANCIENT`, `FEATURE_JUNGLE`, `FEATURE_BAMBOO`, `FEATURE_ICE`.
- Terrains: `TERRAIN_TAIGA`, `TERRAIN_TUNDRA`, `TERRAIN_ICE` (if treated as terrain), `TERRAIN_DUNES`, `TERRAIN_SALT_FLATS`, `TERRAIN_BARREN`, `TERRAIN_ROCKY`, `TERRAIN_SCRUB`, `TERRAIN_MARSH`.
- Promotions: `PROMOTION_GREEN_WARDEN`, `PROMOTION_WINTERBORN`, `PROMOTION_SAND_DEVIL`, `PROMOTION_BUSHMAN`, `PROMOTION_CLIFF_WALKER`, `PROMOTION_AMPHIBIOUS`, `PROMOTION_COASTAL_ASSAULT1`, `PROMOTION_COASTAL_GUARD1`.

Each promotion must:
- Be allowed for the unit’s domain / combat class,
- Not violate any prerequisites (or have its prerequisites met),
- Not be restricted by XML flags (e.g., limited to certain units or requiring techs).

## 6. In-Game Effects (Conceptual)

While the code only assigns promotions, the actual gameplay effect is mediated by XML-defined promotion bonuses. Typical thematic expectations (educated assumptions based on naming):
- GREEN_WARDEN → Bonuses in forests/jungles, movement or defense.
- WINTERBORN → Bonuses in tundra/snow/ice; possibly immunity to cold penalties.
- SAND_DEVIL → Bonuses in deserts/dunes; movement or combat vs heat environments.
- BUSHMAN → Adaptation to scrub/barren/marsh/rocky; possibly movement or defense bonuses.
- CLIFF_WALKER → Hill/peak movement or combat advantages.
- AMPHIBIOUS → Reduced penalties on attacking from sea/coast, or standard Civ “Amphibious” effect (no penalty when attacking across rivers/coastal).
- COASTAL_ASSAULT1 → Likely a naval assault / shore bombard style early bonus near reefs or coasts.
- COASTAL_GUARD1 → Likely defensive / patrol bonus in icy or cold maritime zones.

Exact numerical effects require examining promotion XML entries (not included here).

## 7. Probability Model Details

For each applicable promotion:
- Chance (%) = (Environmental Count) * (Scalar) * (Civic Count)
  - Civic Count ∈ {1, 2}
  - Environmental Count ∈ [0..9] (max 9 tiles in 3x3 grid; but note: categories overlap or can be mutually exclusive depending on classification).
  - Example maximum theoretical (land, one category):
    - If all 8 surrounding tiles plus city tile qualify (e.g., 9 desert/dunes/salt flats):
      - `iNumHot = 9`
      - `iMilitaryCivic = 2`
      - Chance for SAND_DEVIL = 9 * 1.5 * 2 = 27.0
      - 27% chance (since value < 100).
  - Bush scaling uses factor 2; max with full 9 tiles and both civics:
      - 9 * 2 * 2 = 36% chance.
  - Guarantee threshold:
      - To exceed 100%, you would need counts like:
        - For Bushman: `iNumBush >= 25` with both civics (impossible in 3x3).
      - Therefore within current 3x3 design, none of the factors reach 100; all remain probabilistic.
- Overlapping counters:
  - A hill tile that is also desert counts for both hot and hill sets.
  - A forested hill in tundra counts for hill, cold, tree simultaneously.
- Independent trials:
  - Each `attemptPromotion` is independent; a unit can receive multiple promotions from a single creation event.

## 8. Domain Differentiation

- LAND units sample mixed classification of climate, vegetation, elevation, and adjacency to coast.
- SEA units focus only on features (reef or ice) on water plots. Terrain classification is irrelevant at sea.
- No logic for `DOMAIN_AIR` or `DOMAIN_IMMOBILE` (if such exist in C2C); those units simply do not enter either branch and receive nothing.

## 9. External/Missing Dependencies

- `isWorldUnit(unitType)` is invoked but not defined locally.
  - Must be provided elsewhere (commonly a helper in some Python module loaded into global namespace by the mod’s initialization).
  - Purpose: Prevent unique / hero / wonder units from random environmental promotions, likely for balance and thematic purity.
- Any change to the utility providing `isWorldUnit` could impact this file’s reliability.

## 10. Performance Considerations

- 3x3 scanning is low-cost (9 iterations).
- Each unit build triggers a few `getInfoTypeForString` calls only during `init()` (once per session if managed properly).
- Repeated random calls are negligible.
- If expanded to larger radii, performance might become relevant (especially in C2C’s large-scale games), but current scope is trivial.

## 11. Error / Design Observations

| Issue / Quirk | Description | Potential Impact | Suggested Remedy |
|---------------|-------------|------------------|------------------|
| Redundant assignment (`iPermafrost = TERRAIN_TUNDRA`) | Might indicate missing distinct terrain. | Misclassification if Permafrost intended to differ. | Use correct terrain tag if it exists. |
| `isWorldUnit` not locally imported | Hidden dependency. | Runtime failure if environment changes. | Explicit import or defensive `hasattr` / try-except. |
| No safeguard for `init()` call order | Globals required. | `NameError` if `onUnitBuilt` triggers early. | Call `init()` from module load or event manager initialization. |
| Chance uncapped (theoretically) | Future modifications (larger radius) could guarantee promotions. | Balance drift. | Clamp `iChance = min(iChance, 100)` if desired. |
| Features tested only on water for naval path | Reefs and ice are feature-based; other sea features ignored. | Narrow adaptation design. | Expand to kelp / sargasso (if present) for richness. |
| Coast detection only via water tiles | Land adjacent to coast doesn’t increment `iNumCoast`. | Underrepresents amphibious readiness. | Consider also checking if the city tile or adjacent land is coastal. |
| Promotion synergy not balanced | Multiple promotions can stack from same environment. | Potential early compounding strength. | Add mutual exclusion or diminishing returns if needed. |

## 12. Integration Path (Event Hook)

Typical flow in the mod:
1. Unit completes in city.
2. Event manager calls something akin to: `InitMilitaryPromos.onUnitBuilt(argsList)`.
3. Function evaluates civics + environment and conditionally assigns promotions.
4. No return value; side effects occur only through `unit.setHasPromotion`.

If omitted from the event chain, the feature silently does nothing.

## 13. Mod Gameplay Impact Summary

- Enhances environmental immersion: Units emerging from certain biomes may gain thematic traits.
- Encourages:
  - Selecting civics (`CIVIC_MARTIAL`, `CIVIC_VOLUNTARY`) to leverage “free” adaptation perks.
  - Developing cities in specialized terrain clusters (e.g., reef-heavy naval yards).
- Adds soft RNG-based differentiation among otherwise identical units.
- Does NOT:
  - Modify XP, cost, or training time.
  - Remove or replace standard promotion choices.
  - Provide UI notifications (unless engine auto-reports new promotions upon creation).

## 14. Trace of Every Identifier and Its Role

| Identifier | Kind | Source | Usage |
|------------|------|--------|-------|
| `CvPythonExtensions` | Module | Civ4 API | Provides all game classes/enums. |
| `CyGlobalContext` | Class factory | Civ4 API | Access global game state. |
| `GC` | Variable | Local | Cache of `CyGlobalContext()`. |
| `init` | Function | Local | Prepares globals. |
| `giMilInstCivic` | Global int | Resolved civic ID | Checked in `onUnitBuilt`. |
| `giVolArmyCivic` | Global int | Resolved civic ID | Checked in `onUnitBuilt`. |
| `gaiSettlerWorkerCombatList` | Global list[int] | Unit combat class IDs | Exclusion filter in `onUnitBuilt`. |
| `aReefList` | Global list[int] | Feature IDs | Reef counting for naval promotions. |
| `aTreeList` | Global list[int] | Feature IDs | Tree density for land promotions. |
| `onUnitBuilt` | Function | Event handler | Core logic for assignment. |
| `attemptPromotion` | Function | Helper | Applies random promotion logic. |
| `isWorldUnit` | External function | (Elsewhere) | Excludes unique units. |
| `PROMOTION_*` strings | Promotion XML keys | XML | Passed into `attemptPromotion`. |
| `FEATURE_*` strings | Feature XML keys | XML | Classification for environment. |
| `TERRAIN_*` strings | Terrain XML keys | XML | Classification for environment. |
| `UNITCOMBAT_*` strings | Unit combat classes | XML | Exclusion categories. |
| `CIVIC_MARTIAL`, `CIVIC_VOLUNTARY` | Civic keys | XML | Military civic intensity factor. |
| `DomainTypes.DOMAIN_LAND/SEA` | Enum | Civ4 API | Branch domain logic. |

## 15. Edge Cases

| Scenario | Outcome |
|----------|---------|
| Unit built before `init()` executed | Crash (NameError) when accessing undefined globals. |
| City at map edge | Some (x, y) out-of-bounds; `MAP.plot()` returns `None`; gracefully skipped. |
| No qualifying terrains/features | All counters zero → no promotions granted. |
| Unit is excluded (worker/settler/sea worker) | No processing beyond civic check. |
| World/Hero unit | Skipped if `isWorldUnit` returns True. |
| Naval unit in city without surrounding reefs/ice | No promotions granted. |
| Both civics active | Double multiplier effect (maximizes chances). |

## 16. Potential Enhancements

- Add logging/debug output for transparency (e.g., record which promotions were awarded and why).
- Centralize environment classification (e.g., build a data-driven mapping in XML or a Python dictionary).
- Add configuration to adjust radius (1 → 2) with performance guardrails.
- Add weighting by population or city buildings (e.g., a “Training Grounds” building increases chances).
- Add synergy caps (limit to N random environmental promotions per unit).

## 17. Security / Stability Considerations

- Reliance on `*` import risks namespace pollution; explicit imports would enhance clarity.
- Assumes all XML tags exist. Missing promotions or features yield `-1` or potential silent failures if `getInfoTypeForString` returns `-1` (in base Civ4 it returns `-1` when unknown).
  - This could cause promotions always to fail at `canAcquirePromotion(-1)` (safe) but classification lists might contain `-1`, leading to miscounts.
- No error handling around random logic; acceptable for deterministic gameplay flow.

## 18. Interaction With Wider Mod Systems

- Promotions granted here may unlock secondary conditional promotions (if XML prerequisites chain).
- Could interplay with AI heuristics—AI might unknowingly gain environment-optimized units and perform better in home biomes.
- May affect balance analytics: Units with early promotions may skew combat power vs baseline expectation; simulation metrics must account for environmental variance.

## 19. Summary Narrative

`InitMilitaryPromos.py` introduces a flavorful, low-overhead system to reflect the idea that troops trained in a specific biome emerge with adaptive traits. It does so by scanning the immediate 3x3 area around the producing city, categorizing tiles (hot, cold, bush/marginal, hill, tree, coastal for land; reef, ice for sea), computing a chance proportional to each category count and the player’s active military civics, and applying one or more promotions probabilistically. The architecture is compact: precompute type IDs in `init()`, react in `onUnitBuilt()`, and centralize RNG gating in `attemptPromotion()`. While robust in its simplicity, it depends on correct initialization and external helper availability (`isWorldUnit`) and could be further refined for extensibility, balance tuning, and transparency.

