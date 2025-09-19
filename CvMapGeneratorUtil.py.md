# Caveman2Cosmos: `CvMapGeneratorUtil.py` — Comprehensive, Exhaustive, Meticulous Technical Analysis

## 0. Executive Summary

`CvMapGeneratorUtil.py` is a foundational Python utility module used during map generation in the Caveman2Cosmos (C2C) mod for Sid Meier’s Civilization IV: Beyond the Sword. It provides:

* Multiple classes to procedurally generate landmass geometry (`FractalWorld`, `HintedWorld`, `MultilayeredFractal`)
* Terrain assignment logic (`TerrainGenerator`)
* Feature distribution (`FeatureGenerator`)
* Starting plot selection helper (`findStartingPlot`)
* Resource (bonus) balancing subsystem (`BonusBalancer`)
* C2C-specific post-processing functions (`placeC2CBonuses`, climate zoning, hemisphere logic, statistics reporting)
* Helper utilities (`argmin`, `pointInRect`, structural weight calculations, continent growth heuristics)

This file orchestrates fractal-based world generation, climate-biome assignment, feature placement, starting location fairness, and region/civilization resource balancing—all crucial to gameplay balance, replay variety, and C2C’s expanded ecological richness.

---

## 1. Import and External Dependencies

### 1.1 Explicit Import
```python
from CvPythonExtensions import *
```
This imports *all* exposed Civ4 Python API objects from the compiled extension module `CvPythonExtensions` (a DLL/so provided by Civ IV). This brings into scope:

Likely imported (non-exhaustive but standard Civ4 API objects/functions/constants accessed in this file):

| Category | Symbols Used in File |
|----------|----------------------|
| Global context & game | `CyGlobalContext`, `CyGame` |
| Map & plot | `CyMap`, `CyFractal`, `PlotTypes`, `TerrainTypes`, `FeatureTypes`, `DirectionTypes`, `WorldSizeTypes`, `ClimateZoneTypes`, `GameOptionTypes` |
| Map helpers | `plotXY`, `plotDirection`, `NiTextOut` |
| Enumerations/helpers | `CyFractal.FracVals`, `WorldSizeTypes.WORLDSIZE_*` |
| Player access | `CyPlayer` via `GC.getPlayer()` |
| Random interface | `getMapRand()` |
| Bonus/feature/terrain info | `getBonusInfo`, `getFeatureInfo`, `getTerrainInfo` |
| Climate info | `getClimateInfo` |
| World info | `getWorldInfo` |
| Utility absent from file but called | `shuffleList()` (defined elsewhere, typically in Civ4 map generation utilities) |

These are NOT defined in the repository's Python code and are provided by the Civ4 engine.

### 1.2 Implicit External References (Not Defined Here)
* `shuffleList(size, randObj, orderArray)` — shuffles an index ordering in-place. Used in continent expansion.
* `NaturalWonders` module: imported dynamically in `placeC2CBonuses()` and used via `NaturalWonders().placeNaturalWonders()`.
* Global enumerations: `PlotTypes.PLOT_*`, `TerrainTypes.NO_TERRAIN`, `FeatureTypes.NO_FEATURE`.
* `ClimateZoneTypes.CLIMATE_ZONE_*` — extended in C2C engine (climate zone indexing).
* `GameOptionTypes.GAMEOPTION_MAP_NO_GOODY_HUTS`.
* `GC.getMapBonus(i)` — C2C-specific extension (vanilla uses `getBonus`). C2C reworks the bonus distribution system.
* `CyMap.plot(iX, iY)` vs `sPlot(iX, iY)` — `sPlot` appears to be a high-performance accessor added by C2C (vanilla only uses `plot`).

---

## 2. High-Level Functional Domains

| Domain | Classes / Functions | Purpose |
|--------|---------------------|---------|
| Landmass generation | `FractalWorld`, `HintedWorld`, `MultilayeredFractal` | Construct base geometric map layout (ocean/land/hills/peaks) |
| Terrain assignment | `TerrainGenerator` | Convert elevation + climate + rainfall noise to terrain types |
| Feature placement | `FeatureGenerator` | Place forests, jungles, ice, etc. |
| Starting positions | `findStartingPlot` | Alternative or supplemental placement logic for fair starts |
| Resource balancing | `BonusBalancer` | Ensures strategic resources near starts, respects clustering rules |
| C2C biome postprocessing | `placeC2CBonuses`, `c2CMapReport`, climate zoning, hemisphere adjustments | Adds mod-specific distribution (e.g. kangaroo, walrus, seal, guinea pig logic), adjusts marine terrains, sets climate zones |
| Utility | `argmin`, `pointInRect`, weight calculators | Algorithmic helpers |
| Single-tile handling | `isSinglePlotIsland`, `placeSealOrWalrus` | Special-case resource placement |

---

## 3. Detailed Structural Walkthrough (Class-by-Class / Function-by-Function)

### 3.1 `class FractalWorld`
Provides a standard fractal-driven way to generate plot types (base topography). This is a canonical Civ4 approach extended slightly for C2C.

#### Key Attributes
| Attribute | Meaning |
|-----------|---------|
| `GC`, `map`, `mapRand` | Handles to global context, current map, RNG |
| `iNumPlotsX`, `iNumPlotsY` | Map dimensions |
| `iFlags` | Fractal control flags (wrap, polar, rifts) |
| `plotTypes` | Flat list (X-fast index) of plot categories (ocean/land/hills/peaks) |
| `fracXExp`, `fracYExp` | Fractal exponent scaling |
| `continentsFrac`, `hillsFrac`, `peaksFrac` | Layered fractals for macro land, mid-scale elevation, and peaks |
| Sea level adaptation | `seaLevelChange`, min/max bounds |
| Hill bands | Two groups controlling distribution windows for hills |
| `peakPercent` | Peak coverage target from climate |
| `stripRadius` | Radius used for shifting algorithm to minimize edge land clustering |

#### Methods

1. `checkForOverrideDefaultUserInputVariances(self)`  
   Placeholder hook; allows subclasses (e.g. map scripts) to modify climate/sea presets dynamically.

2. `initFractal(continent_grain, rift_grain, has_center_rift, invert_heights, polar)`  
   Initializes `continentsFrac` with or without rifts.  
   *Rift handling*: Uses `fracInitRifts` if `rift_grain >= 0` else standard `fracInit`.  
   Flags may include:
   * `FRAC_INVERT_HEIGHTS`
   * `FRAC_POLAR`
   * `FRAC_CENTER_RIFT`

3. Shifting Functions  
   Purpose: Avoid large landmasses straddling map seam due to wrap.  
   - `shiftPlotTypes()` — calculates best x/y shifts (if wrapping allowed).
   - `shiftPlotTypesBy(xshift, yshift)` — rotates plot array toroidally.

4. Edge “Best Split” Heuristics  
   - `findBestSplitX(stripRadius)` / `findBestSplitY(stripRadius)`  
     Compute weighted scores to minimize land density near seam after shift. Heuristic: Fewer land plots near shifted boundary = better continuity impression.
   - `calcWeights(stripRadius)`  
     Generates triangular-ish weighting emphasizing center of candidate shift window, doubling weight at true midpoint (`distFromCenter == 0`).

5. `generatePlotTypes(water_percent=78, shift_plot_types=True, grain_amount=3)`  
   Core driver. Steps:
   a. Adjust water percent by sea level selection (`seaLevelChange`).  
   b. Initialize `hillsFrac` & `peaksFrac` with `grain_amount` and `grain_amount+1`.  
   c. Compute thresholds via `getHeightFromPercent`.  
   d. Loop over each plot:
      - Compare `continentsFrac` value with `iWaterThreshold` => ocean vs land candidate.
      - If land candidate: test `hillsFrac` bands (two distinct ranges to produce split hill strata).
      - If in hill band: test `peaksFrac` vs `iPeakThreshold`.
      - Assign one of: OCEAN / LAND / HILLS / PEAK.
   e. Optionally shift resulting map (`shift_plot_types`).
   f. Return `self.plotTypes`.

#### In-Game Effect
Determines global macro geography: proportion of oceans, distribution of major landmasses, hills, and mountains. Directly affects movement, defense (hills/peaks), resource eligibility, and strategic expansion patterns.

---

### 3.2 Global Constant
```python
cardinal_directions = (1,0), (0,1), (-1,0), (0, -1)
```
Used for orthogonal adjacency expansion (continent growth in `HintedWorld`).

---

### 3.3 `class HintedWorld(FractalWorld)`
Enhances base fractal generation by seeding “hint blocks” in a coarser grid which then guides fractal height interpolation. Allows controlled continent shaping through block seeding and expansion.

#### Additional Attributes
| Attribute | Purpose |
|-----------|---------|
| `w`, `h` | Dimensions of block grid (logical meta-grid) |
| `plotsPerBlockX`, `plotsPerBlockY` | Scale factors to map block coords to plot coords |
| `data` | Per-block hint values (numeric intensities: water vs land vs elevated patterns) |
| `continents` | List of `HintedWorld.Continent` instances being grown |

#### Methods

1. `normalizeBlock(x,y)`  
   Wraps block coordinates if map is wrapping. Ensures indexing consistency.

2. `setValue(x,y,val) / getValue(x,y)`  
   Accessor/mutator on `data` with bounds + wrapping normalization.

3. `blockToPlot(blockx, blocky)`  
   Maps coarse block coords to an anchor plot coordinate (upper-left of region).

4. Nested Class: `class Continent`  
   Represents an abstract continent seeded in hint grid:
   - Tracks center, list of block coordinates (`blocks`), and derived rectangle list (`rects`) used for containment tests.
   - Methods:
     * `addBlock(x,y)` — adds block, appends block-rect (scaled to plot system).
     * `recalculateRects()` — rebuilds rect list (after block shifts).
     * `containsPlot(x,y)` — returns True if any block rectangle contains plot.
     * `getCenterPlot()` — returns approximate center in plot coordinates.
     * `findStartingPlot(playerID)` — supplies a start restricted within this continent by delegating to global `findStartingPlot()` with constraint.

5. Continent Management
   - `addContinent(numBlocks,x,y,maxDist,maxRadius)` => attempts to find a valid starting block (optionally within radius constraints). Delegates to `__addContinentAt`.
   - `__addContinentAt(numBlocks,x,y,maxradius)` => assigns a landish value (192–255) and records continent.
   - `expandContinentBy(cont, numBlocks)`  
     Expands a continent via random permutation of existing blocks & cardinal neighbor probing; land hint values vary (208–255). Uses adjacency rejection to prevent touching other land blocks directly (enforces spacing).
   - `buildAllContinents()`  
     Iteratively tries to expand each continent by 1 block until all `.done`.

6. Hint Shifting
   - `shiftHintsToMap()`  
     Similar to `FractalWorld.shiftPlotTypes` but operates at hint-block resolution. Minimizes visible seams in final interpolated fractal by shifting hint data and adjusting continent block coordinates.

7. Validation Logic
   - `isValid(x,y,cont=None)`  
     Ensures candidate block is:
       * In bounds
       * Not within another continent’s adjacency (including diagonals)
       * Within optional `maxradius`
     Avoids continent merging.
   - `findValid(x,y,dist=-1)`  
     Expands outward (Manhattan ring growth) searching for a valid block. Randomizes ring point order using `shuffleList`.

8. `generatePlotTypes(water_percent=-1, shift_plot_types=False)`  
   Overrides parent:
   - Fills unspecified blocks with small waterish or mid-level values (<192).
   - Calls `shiftHintsToMap()` to re-align hints.
   - Infers fractal grain (`iGrain`) that matches `len(self.data)` to build appropriate fractal resolution.
   - Calls `fracInitHints(...)` (engine method: specialized fractal initialization using hint matrix).
   - If `water_percent == -1`, derives effective water ratio from hint values `< 192` (threshold meaning unseeded/water).
   - Calls base `FractalWorld.generatePlotTypes()` to finalize plot types, passing the deduced or user-specified water percent.

#### In-Game Effect
Enables more designer-controlled macro-continent shapes while retaining fractal naturalism, supporting scripted map philosophies (balanced multi-continent starts, spaced expansions, thematic continents). Affects fairness and thematic diversity.

---

### 3.4 Utility Function: `printMap(data, w, h, markerx=-1, markery=-1)`
ASCII debug printout:  
* `X` for non-zero cells  
* `O` marks a specified coordinate  
Used for diagnosing continent expansion failures.

---

### 3.5 Documentation Block (Sirian’s Multilayered Fractal)
A lengthy docstring explaining design philosophy of multilayered fractal usage (original Civ4 modding commentary). Key conceptual parameters: grain controls, rift usage, invert heights, region layering logic, intended modder flexibility.

---

### 3.6 `class MultilayeredFractal`
Implements assembling multiple fractal-generated regions into a composite global plot array.

#### Key Attributes
| Attribute | Purpose |
|-----------|---------|
| `iW`, `iH` | Map dimensions |
| `dice` | RNG |
| `iFlags`, `iTerrainFlags` | Default fractal flag templates |
| `iHorzFlags`, `iVertFlags`, `iRoundFlags` | Pre-configured flag combos controlling polar smoothing vs wrap modes |
| `plotTypes` | Current region’s working plot array |
| `wholeworldPlotTypes` | Final composite of all regions (starts as all ocean) |
| `fracXExp`, `fracYExp` | Base exponents |

#### Region Shifting System
Same conceptual logic as `FractalWorld` but applied to per-region arrays to reduce coastline seams internally. Methods:
* `shiftRegionPlots(iRegionWidth,iRegionHeight,iStrip)`
* `shiftRegionPlotsBy(xshift,yshift,...)`
* `findBestRegionSplitX/Y(...)`
* `calcWeights(stripRadius)`

#### `generatePlotsInRegion(...)`
Parameters (full signature) closely mirror documented “Regional Variables Key”.

Workflow:
1. Initialize per-region fractals: continents, hills, peaks.
2. Compute thresholds (similar structure to `FractalWorld.generatePlotTypes` but localized).
3. Generate plots (water ignored for layering).
4. Optional shifting.
5. Layer non-water plot types into `wholeworldPlotTypes`, overwriting prior land—water never overwrites existing land.
6. Returns nothing (operates by side effect).

#### `generatePlotsByRegion(self)`
Template method meant to be overridden by map scripts; here it:
* Selects grain tuple based on `WorldSize`.
* Declares example region boundary Lons/Lats.
* Generates first region.
* Generates a “subcontinent” overlay region inside region one with randomized shape (`scShape` variant controlling water %, grain, rift presence).
* Returns final assembled `wholeworldPlotTypes`.
* Uses `NiTextOut` for user feedback during generation.
* Contains references to undefined variables in the snippet:
  - `regiononeGrain`, `regiononeNorthLat`, `regiononeSouthLat`, `archGrain` → These appear to be missing or intended placeholders. Either:
    * This function is a partial template not fully integrated.
    * Real scripts subclass and supply those values.
  This suggests the method is primarily a template in this utility (and not used directly unless subclassed properly).

#### In-Game Effect
When utilized, yields a composited landform created from multiple distinct fractal regions—useful for “continental superclusters,” hybrid archipelago-plus-mainland scenarios, or thematic separation.

---

### 3.7 Parameter Docstring (Reiteration)
A second condensed reiteration of regional variable keys appears after class definition (likely redundancy for modder convenience).

---

### 3.8 `class TerrainGenerator`
Assigns land terrain types post plot-type generation.

#### Constructor Parameters
| Parameter | Purpose |
|-----------|---------|
| `iDesertPercent=20` | Target dryness tier share (modulated) |
| `iPlainsPercent=15` | Plains proportion |
| `iMarshPercent=10` | Marsh upper bound (affects lush/wet scaling) |
| Latitude bounds | `fIceLatitude`, `fTundraLatitude`, `fGrassLatitude`, `fDesertBottomLatitude`, `fDesertTopLatitude` |
| Fractal exponents | `fracXExp`, `fracYExp` (optional override) |
| `grain_amount=4` | Scaling factor for rainfall/variation fractals |

#### Derived Threshold Strategy
The class translates the user/climate context into multiple moisture/elevation subthresholds:

Moisture Tiers (C2C-extended):
* Salt Flats
* Dunes
* Desert
* Scrub
* Rocky
* Barren
* Plains
* Grassland
* Lush
* Muddy
* Marsh (overflow above muddy threshold)
Plus cold chain: Ice, Permafrost, Tundra, Taiga, Rocky Cold variant.

Uses single rainfall fractal: `self.rainmap`, plus a variability noise fractal `self.variation` to perturb latitude calculations.

Desert penalty and climate adjustments from XML via:
* `getDesertPercentChange()`
* `getHillRange()`
* `getPeakPercent()` (used earlier in plot generation classes)
* Ice/Tundra lat modifications via climate info.

#### Methods
1. `initFractals()`  
   Initializes fractals and translates percent targets to height thresholds using cumulative percent mapping.

2. `getLatitudeAtPlot(iX,iY)`  
   Returns modified symmetrical latitude (0 at equator, 1 at poles), then perturbs with variation fractal (introducing latitudinal irregularity to avoid band monotony).

3. `generateTerrain()`  
   Iterates every plot; delegates to `generateTerrainAtPlot`.

4. `generateTerrainAtPlot(iX,iY)`  
   Decision tree:
   - If water: keep existing terrain (ocean types established earlier).
   - Else:
     * Evaluate cold region thresholds (ice → permafrost → tundra/taiga).
     * Else apply rainfall thresholds in hierarchical ascending order.
     * Hills sometimes produce “rocky” variants (added probability gating).
   - Fall back to existing plot terrain if computation fails (`NO_TERRAIN` guard).

#### In-Game Effect
Creates the biome mosaic that drives yields, movement, resource spawn eligibility, and visual diversity. C2C’s expanded terrain taxonomy increases niche differentiation and strategic adaptation.

---

### 3.9 `class FeatureGenerator`
Places features (forests, jungle, ice, etc.).

#### Inputs
* `iJunglePercent=80`
* `iForestPercent=60`
* `jungle_grain=5`, `forest_grain=6`
* Fractional exponents (optional)

#### Structure
1. Initializes fractals: `jungles` and `forests`.
2. Computes symmetrical jungle band thresholds (`iJungleBottom`/`iJungleTop`).
3. Computes a forest height threshold.
4. Retrieves feature type IDs (C2C additions unify alt names: still retains vanilla forest/jungle/ice).

#### Methods
* `addFeatures()` — loops over all plots calling `addFeaturesAtPlot`.
* `getLatitudeAtPlot()` — polarity symmetrical lat (distinct from `TerrainGenerator`, less perturbation).
* `addFeaturesAtPlot(iX,iY)`:
  1. Rolls for any feature with `getAppearanceProbability() > -1` (this is a generalized fallback for modded feature prototypes).
  2. Failing that, tries:
     * `addIceAtPlot`
     * `addJunglesAtPlot`
     * `addForestsAtPlot`
  Order matters: ice overrides jungle, jungle overrides forest.
* `addIceAtPlot(...)` — Polar spread logic factoring climate randomness and extreme edge conditions.
* `addJunglesAtPlot(...)` — Jungle placement depends on both jungle height fractal and scaled latitude bound from climate definition `getJungleLatitude()`.
* `addForestsAtPlot(...)` — Forest if forest fractal height reaches `iForestLevel`.

#### In-Game Effect
Establishes major vegetation that influences health, movement, production (via lumber), and resource reveals (some resources require/remain under features).

---

### 3.10 `findStartingPlot(playerID, validFn=None)`
Fallback or override logic for choosing a starting plot for a specific player. Algorithm:

1. Calls `player.AI_updateFoundValues(True)` — triggers recalculation of found (city value) scores.
2. Iteratively searches entire map each pass, looking for plot with highest `getFoundValue(playerID)`.
3. If `validFn` is provided (e.g. continent constraint), filters out plots failing predicate.
4. Returns plot index (linear ID via `MAP.plotNum`).
5. If no plot found, prints debug and continues extra pass (potential infinite loop if logic fails, but usually constraints relax or are wide enough).

In-game: Ensures appropriate, strategically fair starting placements shaped by continent or region constraints (especially useful with `HintedWorld.Continent.findStartingPlot`).

---

### 3.11 Utility: `argmin(list)`
Returns `(index, value)` of smallest numeric element; used in seam-shift minimization logic in multiple classes.

### 3.12 Utility: `pointInRect(point, rect)`
Axis-aligned rectangle inclusion check. Rectangles defined as `(x,y,w,h)`, inclusive of start and exclusive of end boundaries.

---

### 3.13 `class BonusBalancer`
Balances strategic/industrial resources (called “bonuses” in Civ). C2C extends list:
```
('BONUS_BAUXITE_ORE', 'BONUS_COAL', 'BONUS_COPPER_ORE', 'BONUS_HORSE',
 'BONUS_IRON_ORE', 'BONUS_OIL', 'BONUS_URANIUM', 'BONUS_SULPHUR', 'BONUS_RUBBER')
```
Purpose: Ensure each civ has access to critical developmental resources near starts without overly dense clustering or violation of uniqueness constraints.

#### Methods
1. `isBonusValid(eBonus, pPlot, bIgnoreUniqueRange, bIgnoreOneArea, bIgnoreAdjacent)`
   Enforces:
   * `isOneArea()` constraint unless ignoring it (`bIgnoreOneArea`)
   * Adjacent dissimilar-bonus adjacency rule
   * Unique range radius rule (no duplicates within `uniqueRange` unless allowed)
   The method escalates permissiveness based on pass number (see below).

2. `normalizeAddExtras()`  
   For each living player:
   * Gathers candidate plots in a 11×11 diamond (from -5 to +5 both axes).
   * Attempts up to 4 passes:
     - Pass 0: Strict (must obey adjacency, uniqueness, area)
     - Pass 1: Ignore adjacency?
     - Pass 2: Ignore area?
     - Pass 3: Ignore unique range? (As per logic: parameters escalate: `pass_num >= 1` → ignore unique range? etc.)
     The actual toggling:  
       `self.isBonusValid(iBonus, plotX, pass_num >= 1, pass_num >= 2, pass_num >= 3)`  
       Maps to arguments `(bIgnoreUniqueRange, bIgnoreOneArea, bIgnoreAdjacent)` progressively relaxing constraints.
   * Chooses first valid bonus not already placed (ensures variety).
   * Places it with `plotX.setBonusType(iBonus)`.

In-game: Reduces unlucky starts lacking metal/horse/basic industrialization resources, improving fairness and pacing.

---

### 3.14 C2C-Specific Utility & Post-Processing Functions

#### 3.14.1 `isSinglePlotIsland(pPlot)`
Checks 3×3 neighborhood (excluding center) for any non-water. Returns True if isolated land, enabling special resource placement (e.g., seals/walrus).

#### 3.14.2 `placeSealOrWalrus(iPlot, iSeaLion, iWalrus, bNorth)`
Assigns walrus in northern hemisphere 1/3 of time; otherwise sea lion & seal resource.

#### 3.14.3 `c2CMapReport(sWhen)`
Generates large statistical printout to console:
* Counts plot type distribution (Ocean, Land, Hills, Peaks)
* Categorizes each plot into pseudo-hemispherical cultural zones:
  - North: North American, European, Asian
  - South: South American, African, Oceania
* Tallies terrain, feature, resource (per region), improvements
* Outputs structured tagged text (`[MGU]`) for logging.
Used for debugging balance after initial generation and after adjustments.

#### 3.14.4 `placeC2CBonuses()`
Massive post-processing function performing:

1. Reports “Before adjustment”.
2. Determines map segmentation:
   * Splits x-axis into West / Central / East thirds.
   * Splits y-axis at equator.
   * Assigns semantic hemispheres:  
     - Northern: North American / European / Asian  
     - Southern: South American / African / Oceania  
     Based on x-position relative to thirds.
3. Loads resource type IDs for region-specific fauna (kangaroo, llama, walrus, sea lion, guinea pigs, rabbits, elephants, etc.).
4. Differentiates marine terrains (`COAST`, `SEA`, `OCEAN`) and variants (Polar, Tropical) by latitude and adjacency to coast.
5. Climate zoning:
   * Computes climate stripe per row using `plot(0,y).getLatitude()` and sets one of `POLAR`, `TROPICAL`, `TEMPERATE` zone via `MAP.setClimateZone(y, zoneType)`.
6. Iterates all plots:
   * Refines lake vs sea vs ocean classification (C2C expands water granularization).
   * Assigns polar/tropical variants.
   * Places goody islands if enabled (random chance, coastal water).
   * Marks isolated islands for special marine mammal placement.
   * Regional resource replacement logic:
     - Elephants restricted to NE (Asian) or Central South; replaced elsewhere with kangaroo or sea mammal if coastal.
     - Kangaroos removed from inappropriate hemispheres; replaced with deer/bison/llama depending on region.
     - Guinea pigs restricted to South America (West-South quadrant).
     - Quadrupeds replaced with kangaroos in Oceania (south-east).
     - Rabbits replaced in South America (→ guinea pig) and Oceania (→ kangaroo).
7. Reports “After adjustment”.
8. Invokes Natural Wonder placement:
   ```python
   import NaturalWonders
   NaturalWonders.NaturalWonders().placeNaturalWonders()
   ```
   (External dependency—must exist in mod.)

#### In-Game Impact
Implements Earth-like resource biogeography abstraction WITHOUT requiring full Earth map. Dramatically shapes early-game animal resource availability and late strategic planning. Adds flavor and historical plausibility biases.

---

## 4. Control/Data Flow Overview

1. Map script (external) calls:
   * `generatePlotTypes()` from one of: `FractalWorld`, `HintedWorld`, `MultilayeredFractal` (or subclass).
2. Engine sets plot types (OCEAN/LAND/HILLS/PEAK).
3. Terrain assignment:
   * Instantiate `TerrainGenerator`; call `generateTerrain()`, then map script applies returned `terrainData`.
4. Feature assignment:
   * Instantiate `FeatureGenerator`; call `addFeatures()`.
5. Starting plot placement:
   * Use default engine OR call `findStartingPlot()` optionally with continent-limiting predicate.
6. Bonus (resource) placement:
   * Engine calls core distribution.
   * C2C calls `BonusBalancer.normalizeAddExtras()` for fairness adjustments.
7. Post-processing:
   * `placeC2CBonuses()` called (likely late in pipeline) for hemisphere-based adjustments and marine rewrites.
   * `NaturalWonders` placement executed.
8. Diagnostic:
   * `c2CMapReport()` can be called multiple times for before/after comparison.

---

## 5. Algorithmic Highlights & Rationale

| Mechanism | Purpose | Benefit |
|-----------|---------|---------|
| Dual hill bands (`hillGroupOneBase ± range`, `hillGroupTwoBase ± range`) | Creates stratified hill frequency intervals at two percentile centers (25% & 75%) | Avoids uniform hill clustering; improves organic distribution |
| Peak overlay fractal | Only elevates subset of hill candidates | Natural mountain chain fragmentation |
| Shift seam minimization | Chooses cyclic shift minimizing edge land density | Avoids obvious seam artifacts in wrapping worlds |
| Hint-based continent expansion | Controlled hierarchical continental layout with randomness | Balances design control & variability |
| Region layering (multilayer) | Overlays fractal outputs | Enables composite biomes (e.g., archipelago on top of continental shelf) |
| Rainfall fractal + variation perturbation | Decouples latitude from strict biome generation | Prevents predictable zonal banding |
| Probabilistic rocky variants | Adds micro-topography flavor | More textural terrain appearance |
| Feature layered fallback logic | Ice → Jungle → Forest precedence | Maintains logical biome hierarchy |
| Resource regional reassignment | Enforces pseudo-historical fauna distribution | Enhances immersion and gameplay differentiation |

---

## 6. External / Missing Definitions Referenced

| Name | Not Defined Here | Likely Origin |
|------|------------------|--------------|
| `shuffleList` | Yes | Shared Civ4 Python map utility (random index shuffle) |
| `plotXY`, `plotDirection` | Yes | Civ4 DLL Python API (positional helpers) |
| `NiTextOut` | Yes | Civ4 logging overlay text output |
| `NaturalWonders` module | Yes | C2C Python module handling unique world wonders |
| `sPlot` (vs `plot`) | Yes | C2C performance-optimized plot accessor |
| `getMapBonus` | Yes | C2C extended API for enumerating map-eligible bonuses |
| Enums: `ClimateZoneTypes` | Yes | C2C engine additions |

---

## 7. Potential Edge Cases & Considerations

| Area | Edge Case | Handling |
|------|-----------|----------|
| `HintedWorld.addContinent()` | No valid expansion found | Logs map print; marks continent `.done` early |
| Region definition in `MultilayeredFractal.generatePlotsByRegion()` | Missing variables (`regiononeGrain`, etc.) | Needs subclass override; template incomplete intentionally |
| Latitude perturbation | Extreme variation could push lat outside [0,1] | Clamped in `TerrainGenerator.getLatitudeAtPlot` |
| Seams on small maps | `stripRadius` may exceed width | Early return (no shift) |
| `findStartingPlot` | No valid plot found repeatedly | Infinite loop risk; relies on engine found values eventually becoming nonzero |
| C2C replacement logic | Chain replacements (e.g., elephant → kangaroo → later override?) | Sequence designed to terminate; final occupant stable |
| Resource uniqueness | Multiple passes relax constraints | Ensures something is placed even under dense conditions |

---

## 8. Performance Characteristics

* Fractal generation (multiple `CyFractal.fracInit`) is the heaviest upfront step—scales with map dimensions and number of regions/layers.
* Use of Python loops over entire map (e.g., `placeC2CBonuses`) can be expensive on huge/gigantic maps; C2C mitigates with some engine-level accelerated calls (e.g., `sPlot`).
* Shifting operations copy arrays of size `W*H`; O(N).
* Continent expansion loops scale relatively small due to block granularity being coarse (w,h typically fractional vs full map).

---

## 9. Modding Extension Points

| Extension Point | How to Use |
|------------------|------------|
| Override `FractalWorld.checkForOverrideDefaultUserInputVariances` | Adjust climate/sea overrides dynamically |
| Subclass `MultilayeredFractal` and override `generatePlotsByRegion` | Custom multi-region world ecosystems |
| Add new feature logic in `FeatureGenerator.addFeaturesAtPlot` | Preempt default order (e.g., coral reefs) |
| Inject biome logic in `TerrainGenerator.generateTerrainAtPlot` | Add new rainfall tiers or volcanic terrain conditions |
| Modify `placeC2CBonuses` | Add new hemisphere-based fauna distribution rules |
| Enhance `BonusBalancer.resourcesToBalance` | Support new strategic resources for fairness distribution |

---

## 10. Gameplay Impact Summary

| System | Player-Visible Effect |
|--------|------------------------|
| Landmass creation | New world shape each game; strategic chokepoints, exploration pacing |
| Terrain distribution | Determines yields (food/production/commerce), movement penalties, city placement optimization |
| Feature placement | Health, production (chopping), defense modifiers, resource concealment |
| Starting balance | Reduces unfair spawns, especially with resource balancing |
| Resource biogeography | Encourages trade, expansion toward specific regions, roleplay immersion |
| Marine differentiation (Coast/Sea/Ocean variants) | Naval movement/combat (if tied to mod rules), resource spawn variety |
| Climate zoning & post-processing | Naturalistic world segmentation; unique fauna per macro-region |
| Natural Wonders hook | Adds unique map objectives and strategic wonders after base layout |

---

## 11. Risk / Maintenance Notes

* Hard-coded resource logic (hemispheres) tightly couples to assumed Earth-analogue distribution; may conflict with custom fantasy map scripts.
* Missing variable placeholders in `generatePlotsByRegion` may confuse new modders if not subclassed properly.
* Repeated full-map iterations (terrain, features, bonuses, post-processing) increase load time on largest map sizes; micro-optimization possible.
* Reliance on magic numeric thresholds (`192` seed vs water cut in hints) could benefit from symbolic constants for clarity.
* Elephant replacement logic is asymmetrical; modders must ensure resource redundancy remains adequate.

---

## 12. Function-by-Function Micro-Reference Index

(Alphabetical for quick lookup)

| Name | Type | Brief |
|------|------|-------|
| `argmin(list)` | Utility | Returns (index, smallest value) |
| `BonusBalancer.isBonusValid` | Method | Validates resource placement constraints |
| `BonusBalancer.normalizeAddExtras` | Method | Adds strategic bonuses near starts |
| `c2CMapReport(sWhen)` | Function | Prints large statistical breakdown |
| `findStartingPlot(playerID, validFn)` | Function | Chooses best city start location |
| `FractalWorld.calcWeights` | Method | Weight profile for seam shift scoring |
| `FractalWorld.findBestSplitX/Y` | Method | Determines cyclic shift to minimize edge land |
| `FractalWorld.generatePlotTypes` | Method | Produces PLOT_* classifications |
| `FractalWorld.initFractal` | Method | Initializes fractals w/ rift logic |
| `FractalWorld.shiftPlotTypes[By]` | Methods | Applies offset rotation |
| `HintedWorld.addContinent` | Method | Seeds a continent |
| `HintedWorld.buildAllContinents` | Method | Grows continents incrementally |
| `HintedWorld.generatePlotTypes` | Method | Hint → fractal → plot types |
| `HintedWorld.expandContinentBy` | Method | Recursive growth logic |
| `HintedWorld.shiftHintsToMap` | Method | Minimizes seam artifacts at block level |
| `isSinglePlotIsland` | Function | Detects isolated 1-tile land |
| `MultilayeredFractal.generatePlotsByRegion` | Method | Template multi-region driver |
| `MultilayeredFractal.generatePlotsInRegion` | Method | Per-region fractal layering |
| `placeC2CBonuses` | Function | Hemisphere resource post-process |
| `placeSealOrWalrus` | Function | Places marine mammal resource |
| `pointInRect` | Utility | Rectangle contains point |
| `printMap` | Debug | ASCII visualization |
| `TerrainGenerator.generateTerrain` | Method | Bulk terrain assignment |
| `TerrainGenerator.generateTerrainAtPlot` | Method | Single-plot biome logic |
| `TerrainGenerator.getLatitudeAtPlot` | Method | Perturbed latitude calc |
| `TerrainGenerator.initFractals` | Method | Prepares rainfall & variation fractals |
| `FeatureGenerator.addFeatures` | Method | Bulk feature placement |
| `FeatureGenerator.addFeaturesAtPlot` | Method | Per-plot feature logic |
| `FeatureGenerator.addIce/Jungles/Forests` | Methods | Conditional feature placement |
| `FeatureGenerator.getLatitudeAtPlot` | Method | Simple lat calculation |

---

## 13. Notable Magic Numbers & Their Roles

| Number | Context | Meaning |
|--------|---------|---------|
| 192 | Hint threshold | Values ≥192 represent landish hints; below treated as water |
| 25 / 75 | Hill group centers | Two hill frequency zones |
| 30 | Shift scoring bonus | Encourages at least one land mass per column/row in seam scoring |
| 128 | Variation fractal mid-value | Used in latitude perturbation |
| 8 / 24 | Rocky hill chance thresholds | Randomization percentages for rocky variants |
| 66.5 / 23.5 | Latitude splits | Hard-coded climate zone boundaries (approx Earth arctic / tropic) |
| 5 radius in `BonusBalancer` | Starting resource search distance (11×11 neighborhood) |
| 15 (`stripRadius`) | Max coastline smoothing window |

---

## 14. Suggested Improvements (Non-Intrusive)

| Area | Suggestion | Benefit |
|------|------------|---------|
| Magic constants | Replace with named constants | Maintainability |
| Logging | Wrap prints in debug flag | Performance & quieter logs |
| Resource logic | Externalize hemisphere rules to data-driven table | Easier mod balancing |
| Error resiliency | Safeguard infinite loop risk in `findStartingPlot` | Stability |
| Template clarity | Add explicit placeholders or raise NotImplemented in `generatePlotsByRegion` | Developer guidance |
| Performance | Convert some nested Python loops to engine batch APIs if available | Faster generation on large maps |

---

## 15. Conclusion

`CvMapGeneratorUtil.py` is a central, extensible engine-layer bridge embodying Civ4’s fractal philosophy while empowering C2C’s expanded ecological realism. It modularizes:

* Geometric landform synthesis
* Biome climatology
* Vegetation and cryosphere coverage
* Resource fairness and biogeographic storytelling

Its layered architecture (plot types → terrain → features → resources → post-fixes) provides a clear, staged pipeline that modders can intercept at multiple tiers. The file balances deterministic structure (climate, hemispheres) with RNG-driven diversity (fractals, random variant rolls) to achieve replayability.

All functional units, dependencies, design intentions, and in-game impacts have been exhaustively enumerated above without omission as requested.

---

## 16. Trace Summary (Dependency Perspective)

| Function/Class | Depends On | Supplies To |
|----------------|------------|-------------|
| `FractalWorld` | `CyFractal`, `CyMap`, climate XML | Plot type array → map scripts |
| `HintedWorld` | `FractalWorld`, `shuffleList` | Alternative plot gen path |
| `MultilayeredFractal` | `CyFractal`, mapping flags | Composite plot type generation |
| `TerrainGenerator` | PlotType output, climate & world XML | Terrain array |
| `FeatureGenerator` | Terrain + plot type + climate | Modifies plots directly (features) |
| `BonusBalancer` | Existing map resource state, player starts | Adds fairness resources |
| `placeC2CBonuses` | Entirely built map w/ resources | Rewrites certain terrains/resources |
| `NaturalWonders` (external) | Post processed map | Adds unique tiles |
| `findStartingPlot` | Player found values (engine computed) | Start tile index |

