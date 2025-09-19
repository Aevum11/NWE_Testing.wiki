# Caveman2Cosmos: `Assets/Python/MapScriptToolsOld.py`
(Version banner inside: `MapScriptTools.py v1.00` — this file is a legacy / “Old” copy)

---

## 0. High‑Level Purpose

`MapScriptToolsOld.py` is a comprehensive utility module intended for Civilization IV (BtS) map script authors (and was originally written by “Temudjin” circa 2009–2010) to extend, post‑process, balance, decorate, and analyze randomly generated maps. It centralizes logic that many map scripts would otherwise duplicate:

Core feature groups:

1. **Global Mod / Map Context Initialization**
2. **Terrain / Plot prettification & morphological adjustments**
3. **Marsh generation (climate‑aware terrain conversion)**
4. **Special region construction** (Big Bog, Big Dent, Lost Isle)
5. **Feature placement** (e.g. Kelp)
6. **Bonus (resource) balancing & forced placement**
7. **River generation extensions** (including up‑flow rivers & island/lake rivers)
8. **Team start proximity management**
9. **Numerous helper utilities**:
   - Coordinate ↔ Index conversions
   - Direction algebra
   - Neighborhood counting (terrain / feature / plot types)
   - Random choice helpers (centralizing MapRand usage for sync in MP)
   - Area / region bounding utilities
10. **Diagnostic / logging text maps & statistics (in comments + docstring)**

This “Old” variant is **not referenced in the project file list** (`Assets/Python/Python.pyproj` includes `MapScriptTools.py`, not `MapScriptToolsOld.py`), so it likely remains as historical reference or fallback. Modern map scripts in the repository (e.g., under `PrivateMaps/`) do not import this `Old` file but may conceptually overlap with an updated `MapScriptTools.py`.

---

## 1. Imports & External Dependencies

| Import | Resolved File / Source | Purpose |
|--------|------------------------|---------|
| `from CvPythonExtensions import *` | Civ4/BtS Python API (DLL exposure) | Gives access to engine classes: `CyGlobalContext`, `CyMap`, `CyGame`, enumerations (e.g. `CardinalDirectionTypes`, `PlotTypes`, `BonusTypes`, etc.). |
| `import CvMapGeneratorUtil as MGU` | `Assets/Python/CvMapGeneratorUtil.py` | Provides terrain & feature generators, fractal utilities, BonusBalancer (original Firaxis/Sirian utilities), among other map generation helpers. |

Any reference like `CyGlobalContext()`, `CyMap()`, `CyGame()`, enumerations, and `plotXY`, `plotDirection`, etc., come from the Civ4 core Python extension layer.

**Important:** Because Civ IV map generation must remain deterministic across multiplayer, all randomness is sourced through `GAME.getMapRand()` (a deterministic RNG) rather than Python’s `random`.

---

## 2. Global Objects & Initialization

Immediately after definition, at the bottom:
```python
print "[MST] ########### pre-init MapScriptTools ########### Start"
getModInfo()
print "[MST] ########### pre-init MapScriptTools ########### End"
```
This causes *side effects at import time*:

- Populates numerous global identifiers (terrain IDs, feature IDs, bonus IDs, improvement IDs).
- Sets `bInitialized = False` then flips it on first call.
- Because `getModInfo()` is called without parameters, later parts that depend on a *second* call with map context (e.g. retrieving climate string & initializing `marshMaker` and `mapRegions`) will not yet run. The design expects scripts to call `mst.getModInfo(...)` again early in their `beforeGeneration()` to finish full initialization.

### Global Handles / Abbreviations Created

| Name | Value | Use |
|------|-------|-----|
| `GC` | `CyGlobalContext()` | Access to all game XML info classes. |
| `MAP` | `GC.getMap()` | The current map. |
| `GAME` | `GC.getGame()` | Game instance (for RNG, era, etc.). |
| `iNumPlotsX` / `iNumPlotsY` | Map width / height | Grid dimension replication to avoid repeat lookups. |
| Direction constants | `ecNorth`, `ecEast`, `ecSouth`, `ecWest` | Cardinal direction aliasing. |
| Terrain IDs | `etOcean`, `etCoast`, `etGrass`, `etPlains`, `etDesert`, `etTundra`, `etSnow`, `etMarsh` | Used throughout transformations. |
| Feature IDs | `efIce`, `efForest`, `efJungle`, `efKelp` | Feature logic and conversions. |
| Bonus IDs | (Bauxite, Copper, Horse, Iron, Oil, Sulphur, Uranium, Clam, Crab, Fish, Shrimp, Coal, Gold, Silver, Banana, Cow, Deer, Fur, Marble, Sheep) | Region extras & balancing heuristics. |
| Improvement IDs | `eiCityRuins`, `eiGoody`, `eiFarm`, `eiMine`, `eiWindmill` | Improvement / ruin placement in special regions. |
| Flags | `bInitialized` | One‑time vs secondary initialization. |

On a second manual call to `getModInfo()`:
- Sets `sClimateType = GC.getClimateInfo(MAP.getClimate()).getType()`
- Sets `bTeams = teamStart.getTeams()`
- Invokes `marshMaker.initialize()` & `mapRegions.initialize()` to finalize climate‑dependent state (if not called earlier manually, marsh or region routines may misbehave).

**Design Note:** The two‑phase pattern enables initial constant binding *before* map generation functions that might import this tool but *after* script-specific parameters become known.

---

## 3. Helper Functions (General Infrastructure)

### 3.1 Latitude & Bonus Queries

- `evalLatitude(plot, bDegrees=True)`
  - Evaluates a dynamic string expression stored in `mapGetLatitude` (supplied via `defLatitude` argument to `getModInfo`).
  - Falls back to `noPolesGetLatitude(x,y)` if result out of bounds.
  - Returns integer degrees 0..90 or normalized float 0..1 depending on `bDegrees`.
  - **Risk:** Uses `eval()` on a string containing `x` and `y`. Controlled only by map script authors (not players). Still a potential injection vector if abused.

- `noPolesGetLatitude(x, y)`
  - Creates evenly distributed latitude excluding “true poles” emphasis.
  - Handles Y or X wrapping.

- `isBonus(sInfo)`
  - Verifies a `BONUS_*` tag exists in XML.

### 3.2 Ternary / Logic

- `iif(test, a, b)` — Classic “inline if” returning `a` if truthy, else `b`. Both `a` and `b` are evaluated eagerly.

### 3.3 Direction Utilities

Functions: `cardinalName`, `getOppositeCardinalDirection`, `addDirection`, `getCardDirsFromDir`, `xyDirection`, `coordDirection`

Purpose: Convert between direction enumerations, diagonals, composite cardinal sets, and vector deltas crucial for river, region, and neighborhood algorithms.

### 3.4 Neighborhood Analysis

- `isHighSeas(x, y, dist=1, data=None, bWrap=False, treshold=0)`
  - Returns True if *at most* `treshold` non‑water tiles exist within square radius.

- `numPlotNeighbors(x, y, ePlotType, dist=1, data=None, bWrap=False)`
- `numTerrainNeighbors(x, y, eTerrain, dist=1, data=None, bWrap=False)`
- `numFeatureNeighbors(x, y, eFeatures, dist=1, bWrap=False)`
  - Count categories around (x,y). Used for smoothing terrain, deciding conversions, shaping special regions (e.g. densifying ice or marsh adjacency shaping).

### 3.5 Area / Region Selection

- `getRegion(areaData=None, iSurround=0)`
  - Computes bounding rectangle for an area or given coordinate tuple, with optional expansion and wrap correction.

- `getAreaPlots(areaID=None, isValidFn=None)`
- `getAreaPlotsXY(areaID=None, isValidFn=None)`
  - Extract plot objects or coordinate pairs for specified land area(s).

- `getBigAreas(iTop, bCoord=True, noGoAreaPlots=None, iMinPlots=30)`
  - Recomputes areas, collects the largest landmasses that exceed a threshold, optionally filtering out areas containing taboo plots. Returns sorted (smallest to largest) slice `[0:iTop]`.

### 3.6 Coordinate ↔ Index Wrappers

Functions: `GetPlot`, `GetIndex`, `coordByPlot`, `coordByIndex`, `indexByPlot`, `normalizeXY`
- Provide wrap‑safe conversions and caching armatures for repeated operations.

### 3.7 Randomization Utilities

- `choose(iPercent, a, b)` — RNG gate (MapRand) returning `a` with probability `iPercent%`.
- `chooseMore(*t)` — Weighted cumulative selection; expects ascending threshold pairs.
- `chooseListElement(aList)` — Uniform element.
- `chooseListPop(aList)` — Pop random element.
- `chooseNumber(iRand, iMax=None)` — Returns random in inclusive `[iRand, iMax-1]` or `[0, iRand-1]`.

All unify random semantics to `GAME.getMapRand()` (deterministic across network games).

---

## 4. Class: `MapPrettifier`

Responsible for “beautification” post generation.

### Methods

| Method | Functionality | Key Algorithms & Calls |
|--------|---------------|------------------------|
| `connectifyLakes(chConnect=75)` | Connect diagonally adjacent lake tiles or convert tiny isolated 1‑tile lakes to land/hills. Avoids merging if rivers exist separating diagonals. | Uses directional diagonals, area recalculations, `riverMaker.hasRiverAtPlot`, random selection of cardinal tiles to flood, or fill isolated lakes. |
| `deIcifyEdges(iLat=66, addToroidIce=True)` | Removes ice on maps where poles aren’t truly cold (low lat threshold) and artificially adds polar ice for toroidal (wrap both X & Y) worlds. | Latitude via `evalLatitude`, iterative feature conversion, probabilistic ice placement with climate adjustments, neighbor bulkification via passes (killing loners, filling clusters). |
| `hillifyCoast(chHills=66)` | Converts coastal peaks into hills (graphical + gameplay smoothing) except at extreme edges on non‑wrapping maps. | Range gating by wrap flags. |
| `lumpifyTerrain(targetTerrain, sourceTer1, sourceTer2=None)` | Expands contiguous terrain “lumps” (e.g., deserts into plains/grass or vice versa) based on neighbor majority. Climate influences passes. | Neighborhood counts + probability scaling. |
| `percentifyTerrain(targetTerTuple, *sourceTerTuples)` | Enforces a target terrain’s global percentage of (land or water) by converting from or diluting into given source terrains, seeded on existing patches. Multi‑pass iterative balancing with neighbor thresholds (bulking or splitting). | Counts existing distribution, decides whether to add or reduce, shuffles candidate lists, uses `chooseMore` for reverse conversions. |

**Gameplay Impact:**
- Makes generated maps less “noisy,” improving visual consistency and strategic region clarity.
- Ice logic changes accessibility at high latitudes (naval choke points, resource placement).
- Terrain percentage enforcement influences resource spawn (since many bonuses depend on underlying terrain).

---

## 5. Class: `MarshMaker`

Adds marsh terrain according to climate & latitude bands.

### Initialization (`initialize`):
Parameters:
- `iGrassChance`, `iTundraChance`: Base conversion rates.
- `tMarshHotRange`, `tMarshColdRange`: Latitude intervals for tropical swamps vs cold fens.

Adjusts chances based on `sClimateType` (tropical raises, arid lowers, etc.) and modifies the top/bottom bounds with climate XML shift attributes: `getSnowLatitudeChange()`, `getDesertBottomLatitudeChange()`, `getDesertTopLatitudeChange()`.

### Core Methods

| Method | Function | Logic Details |
|--------|----------|---------------|
| `convertTerrain()` | Iterates all tiles and invokes `convertTerrainPlot`. Tracks conversions from grass vs tundra. |
| `convertTerrainPlot(plot)` | Determines if a plot lies within hot or cold marsh latitude windows; calculates a “wetness” factor (fresh water, coastal adjacency); probabilistically converts grass/tundra to marsh. Calls `buildMarshlands` to propagate clustering. |
| `buildMarshlands(plot, eTerrain)` | Executes the actual terrain replacement, may recursively attempt neighbor conversions (prefers adjacency, freshwater amplifies propagation). Ensures hills aren’t marsh (later normalized). |
| `normalizeMarshes()` | Cleans illegal marsh-on-hills by reverting to grassland. |

**Gameplay Impact:**
- Adds unique movement/combat/health terrain to different climate zones, increasing environmental variety and adjusting early expansion cost shapes.
- Clustering logic attempts to create realistic contiguous swamp biomes rather than speckling.

---

## 6. Class: `MapRegions`

Constructs “scripted set pieces” — handcrafted terrain/plot pattern overlays:

### Region Types & Templates

| Region | Templates | Description |
|--------|-----------|-------------|
| Big Bog / Small Bog | `bigBogTemplate`, `smallBogTemplate` numeric masks (0 ignore, 1 likely lake center, 2 marsh interior, 3 transition, 4 grass rim, 5 hills/peaks rim) | Creates a circular-ish marsh basin with optional lake and hill ring. |
| Big Dent | `bigDentTemplate` (1–4 intensity codes) with optional rotations, scaling alterations for map size. Represents a mountainous crater/volcanic massif with radiating river sources. |
| Lost Isle | `lostIsleTemplate` (0 ocean, 1 land, 2 hills, 3 peaks) | A small remote island with ruins, roads, improvements & curated resources. |

### Key Public Methods

| Method | Purpose |
|--------|---------|
| `initialize(regDist=15, noSigns=False)` | Resets internal lists; sets minimum spacing between regions (scaled by world size). |
| `buildLostIsle(chance=33, minDist=7, bAliens=False)` | Possibly creates a remote island patch far from continents; if `bAliens` True, uses higher tech improvements & road tier. |
| `theLostIsle(pCenterPlot, pList, bAliens)` | Registers island specification for later extras; does not apply extras immediately. |
| `buildBigBogs(iBogs=3)` | Attempts to place up to 3 bog regions (1 large, up to 2 small variants with or without lake) on largest continents respecting spacing & latitude marsh viability. |
| `theBigBog(pCenterPlot, bBigBog=True, bBogLake=True)` | Applies template transformation (plot type, optional lake force, terrain normalization, desert/snow rim moderation, possible river seeding). |
| `buildBigDents(iDents=3)` | Places mountainous “dents” (craterous ranges) with potential “double dent” second cluster; names derived from themed sets; attaches resource & terrain styling metadata in `regionNames`. |
| `theBigDent(pCenterPlot, sideways=None, chAccess=66)` | Carves topography: layered hill/peak probability by template cell code, ensures some accessible passes via conversion, adds climate tundra/snow overlays and rivers. |
| `addRegionExtras()` | Dispatches extras after base map normalization: Lost Isle decoration, Bog enhancements (lake bonus placement), Dent bonus / feature finalization. |
| `addLostIsleExtras()` | Places city ruins, a local river, improvements, selective terrain adjustments (snow→tundra/grass), 4 land resource attempts, possible roads network, fish/seafood, goody hut, and high-tech improvements if alien variant. |
| `addBigBogExtras()` | Potentially adds aquatic food to bog lake or names. (Lightweight finalization.) |
| `addBigDentExtras()` | Places planned bonus/terrain/feature/goody hut for Big Dent central tile based on stored metadata. |
| `rotateTemplate(tempDict, steps)` | Rotates region template 90° * steps to diversify shape orientation. |
| `adjustBigDentsTemplate(bRandom=False)` | Shrinks dent mask for smaller maps or randomization flags. |
| `regionCheck(plot)` | Enforces minimal spacing from previously placed region centers. |
| `deleteNonBogPlots(plotList)` / `deleteNonDentPlots(plotList)` | Filter candidate center plots by coastal / margin / latitude constraints. |
| `createLostIsle(minDist, bAliens)` | Scans ocean for patch with sufficiently empty radius via `isHighSeas`, rotates and stamps template with `stampLostIsle`. |
| `stampLostIsle(template, center)` | Applies plot types & terrain generation + feature generator for each template cell, then ensures coastal ring and random sea resources. |

**Gameplay Impact:**
- Introduces strong exploratory “POIs” with thematic resource clusters or terrain obstacles → strategic variance across games, narrative flavor.
- Rivers seeded from region structures increase hydrological variety.
- Alien variant (higher tech roads/improvements) can accelerate a player finding it.

---

## 7. Class: `FeaturePlacer`

Currently only one implemented feature:

| Method | Function |
|--------|----------|
| `placeKelp()` | Adds kelp features (`efKelp`) to coastal water tiles adjacent to the 2nd largest continent’s shorelines with a 20% placement probability (ensuring no existing feature). |

**Gameplay Impact:** Adds mid‑ocean/coastal resource flavor (if Kelp yields food/health in the mod).

---

## 8. Class: `BonusBalancer` (Extended Version)

This is a forked enhancement over the original (Warlords/BtS) version.

### Goals

1. Reduce random imbalance of strategic resources near starts.
2. Remove excessive “wild” copies of balanced bonuses.
3. Force placement of missing or underrepresented bonuses (with environmental conversions: forest→jungle, plains→desert, grass/marsh→tundra when needed).
4. Smooth mineral placement onto hills (aesthetic + gameplay expectation).
5. Attempt uniform opportunity: each player should find core strategic set within `spRange`.

### Initialization

`initialize(bBalanceOnOff)`:

- Sets elimination chance thresholds based on world size & player count (to thin balanced bonuses).
- Defines `resourcesToBalance` set (strategics: Bauxite, Oil, Horse, Uranium, Iron, Copper) if balancing is on.
- `spRange` expands with lower player density on bigger maps.

### Primary Public API

| Method | Role |
|--------|------|
| `normalizeAddExtras()` | Overall pipeline: identify large areas; optionally reduce initial balanced bonuses; add missing; balance near starts; move minerals. |
| `isBonusValid(eBonus, pPlot, bIgnoreUniqueRange, bIgnoreOneArea, bIgnoreAdjacent)` | Constraint checker to ensure uniqueness adjacency, one‐area rules, and exclusion ranges. |
| `moveMinerals()` | Reassigns certain mineral bonuses from flatland to a random nearby hill (range ≤2) to satisfy conventional expectation and boost yields. |
| `reduceBalancedBoni()` | Removes some placed strategic resources in proportion to elimination chance, favoring dilution of start land vs remote islands. |
| `addMissingBoni()` | Locates unplaced or severely underrepresented bonuses, triggers removal of abundant ones, attempts multi‑pass forced placement with escalating rule relaxation & terrain/feature morphing. |
| `placeBonus(plot, iBonus)` | Applies bonus while preserving multi‑variety forest feature variety. |
| `balanceStrategicBoni()` | For each alive player attempts to add each resource in `resourcesToBalance` within expanded radius, in multiple passes loosening adjacency/unique constraints. |
| `balanceBoniAtPlot(start_plot, player, sprint, maxPass=3)` | Implements per‑player iterative placement logic. |
| `getBoniInRange`, `getFreePlots` | Scoping helpers for balancing. |
| `calcNumBoniToAdd(iBonus)` | Reproduces Firaxis’s target number calculation (appearance, tiles per, percent per player). |

### Missing Bonus Multi‑Pass Escalation

Pass table (simplified):

| Pass | Ignores Unique Range? | Ignores One Area? | Ignores Adjacent? | Creates Terrain/Feature Transform? |
|------|-----------------------|-------------------|------------------|------------------------------------|
| 0 | No | No | No | No |
| 1 | Yes | No | No | No |
| 2 | Yes | Yes | No | No |
| 3 | Yes | Yes | Yes | No |
| 4–7 | Yes (except some toggled) | Mixed | Mixed | Yes (forest→jungle, plains→desert, grass/marsh→tundra) |

If a transformation is attempted and placement fails, tile is reverted to avoid permanent unintended biome shift unless a bonus is actually placed.

**Gameplay Impact:**
- Ensures strategic fairness (key late game & early game resources not absent).
- Controlled, theme‑preserving environmental modifications to salvage placement constraints.
- Moves minerals to hills improving production geography interest.

---

## 9. Class: `RiverMaker`

Extends default river generation with:
- Ability to generate **up-flow** (reverse) rivers (starting near coast/lakes and flowing inland to a source hill/peak) — rare in natural logic but used to carve hydrological shapes before default downflow generation.
- Additional rivers on small islands.
- Rivers sprouting out from lakes.
- Producing verbose river lists for logging/debugging.

### Core Mechanics

Rivers in Civ4 exist along tile edges (N and W flags). The class manipulates `isNOfRiver`, `isWOfRiver`, and `river ID`.

| Method | Description |
|--------|-------------|
| `buildRiver(pStartPlot, bDownFlow=True, ecNext=None, ecOri=None, iThisRiverID=None, riverList=None)` | Recursive builder. Chooses next cardinal direction that reduces (downflow) or increases (upflow) composite “height” heuristic while avoiding invalid branching. Tracks path in `riverList` with flow direction tags. Controls probabilistic termination on encountering certain terrain types (peaks/hills/land). |
| `islandRivers(minIsle=6, maxIsle=50, areaID=None)` | Adds 1–2 rivers to islands lacking rivers within size bounds; biased toward internal elevated tiles. |
| `buildRiversFromLake(lakeAreaID=None, chRiver=66, nRivers=1, minLake=1)` | For each lake area (or a single specified one) tries to start upflow rivers from lake perimeter corners. |
| `checkRiverEnd(plot, bDownFlow=True)` | Determines valid exit edge directions from SE corner logic. Filters ends that immediately flow into existing rivers or coast for upflow. |
| `getBestFlowDir(plot, bDownFlow, bShort=False, eForbiddenList=[])` | Evaluates average SE corner “height” (weighted base heights with noise) to pick steepest descent (downflow) or ascent (upflow). Optional short version for immediate step vs longer trending path. |
| `getPlotBaseHeight(plot)` | Height heuristics: water 0.0 < flat 0.2 < hill 0.5 < peak 1.0. |
| `hasRiverAtSECorner`, `hasCoastAtSECorner`, `hasPlotTypeAtSECorner` | Edge state detection to determine termination conditions / path validity. |
| `rimRivers(x,y,distList,bDownFlow=True)` | Assembles potential start points along rings around coordinates (used for region river seeding). |
| `outRiverList(riverList)` | Fancy debug formatting of stored river path. |

**Gameplay Impact:**
- Greater river density and naturalistic branching from constructed regions improves fertility patterns (floodplains where applicable, fresh water access).
- Rivers on small islands enable balanced inland fresh water and movement impediments.

---

## 10. Class: `TeamStart`

Implements optional manipulation of starting plot assignment to cluster (or separate) team members.

### Logic:

1. Collect teams (`teamDict`) and determine “humanity” weighting:
   - 2 = all human members
   - 1 = mixed human/AI
   - 0 = all AI
2. Rank teams by priority: fully human multi‑member > partially human multi‑member > AI multi‑member > singletons (with humanity as tie decorator).
3. Build distance tables between all start plots using `stepDistance`.
4. For each team in priority order:
   - Assign first member a random remaining start plot.
   - For each subsequent member:
     - If `bTogether=True`, pick nearest unused starting plot.
     - If `bSeparated=True`, pick farthest unused.
5. Reassign starting plots with `player.setStartingPlot`.

**Safeguards:** If a required assignment fails (pool empty) prints an error dump of internal state (but does not revert — potential edge hazard).

**Gameplay Impact:**
- Enables scenario forms like clustered cooperators or enforced dispersion for challenge.

---

## 11. Logging & Manual / Docstring

Extensive bottom multiline string (manual) describes:
- Map generation phases (Firaxis pipeline)
- Example integration template
- Feature descriptions
- Design philosophy and credits

Although `MapScriptToolsOld.py` includes full manual, active scripts in repository appear to rely (if at all) on the updated `MapScriptTools.py` (not shown here) or on direct usage of `CvMapGeneratorUtil` plus custom logic (as evidenced in multiple `PrivateMaps/C2C_*.py` files). The manual indicates an older paradigm that might have been partially superseded.

---

## 12. Cross‑File / Repository Context

**Observed Map Scripts** (sample searched — limited to 10 results due to tool cap; there may be more):

- `PrivateMaps/C2C_Arboria.py`
- `PrivateMaps/C2C_Continents.py`
- `PrivateMaps/C2C_Fractal.py`
- `PrivateMaps/C2C_Hemispheres.py`
- `PrivateMaps/C2C_Shuffle.py`
- `PrivateMaps/C2C_Terra.py`
- `PrivateMaps/C2C_Custom_Continents.py`
- `PrivateMaps/C2C_World_Remixed.py` (very large bespoke generator)
  
These scripts:
- Typically import `CvMapGeneratorUtil` (as `MGU`).
- Use *their own* `BonusBalancer` instances, sometimes call `normalizeAddExtras` with balancing settings.
- Do **not** import `MapScriptToolsOld` in the provided samples – indicating this file is likely a deprecated or legacy support artifact.
- Advanced scripts (e.g., `C2C_World_Remixed.py`) implement bespoke climate/feature passes and their own resource placement flows.

**Important External File**:
- `Assets/Python/CvMapGeneratorUtil.py` (the canonical base for fractal generation; referenced for fractal worlds, terrain, feature generation, original Warlords balancing scaffolding).

---

## 13. Function‑By‑Function Micro‑Synopsis (Exhaustive)

Below every top‑level function in order of appearance (excluding class methods already covered):

| Function | Summary |
|----------|---------|
| `getModInfo(mapVersion=None, defLatitude=None, sMapInfo=None)` | Primary initializer (two‑phase). On first call: sets global constants. On later call: stores climate type, invokes initialization of some classes. Prints diagnostics. |
| `evalLatitude(plot,bDegrees=True)` | Evaluates `mapGetLatitude` string or fallback; clamps & logs if out of range. |
| `noPolesGetLatitude(x,y)` | Evenly spaced pseudo-latitude disregarding clustered poles (divides height or width depending on wrapping). |
| `isBonus(sInfo)` | Normalizes name to BONUS_* and queries all bonus infos linearly. |
| `iif(test,a,b)` | Eager inline conditional. |
| `cardinalName(eCard)` | Converts cardinal direction enum to string. |
| `getOppositeCardinalDirection(dir)` | Returns opposite cardinal by modular arithmetic. |
| `addDirection(eDir,index)` | Rotates an 8‑way direction index. |
| `getCardDirsFromDir(eDir)` | Maps an 8-direction (including diagonals) to its composing one or two cardinals. |
| `xyDirection(eDir)` | Vector delta for 8 directions. |
| `coordDirection(x,y,fx,fy)` | Chooses a best-fitting 8 direction from difference weighted with axis bias heuristics. |
| `isHighSeas(x,y,dist,data,bWrap,treshold)` | Tests neighboring plots for presence of non-water up to threshold. |
| `numPlotNeighbors(...)` | Counts neighbors of specific `PlotTypes` value. |
| `numTerrainNeighbors(...)` | Counts neighbors of specific terrain. |
| `numFeatureNeighbors(...)` | Counts neighbors of specific feature(s). |
| `getRegion(areaData=None,iSurround=0)` | Computes rectangle bounding area or tuple; handles wrap gap detection by missing segment inference. |
| `getAreaPlots(areaID=None,isValidFn=None)` | List of plot objects: land only if `areaID=None`; filtered by predicate. |
| `getAreaPlotsXY(...)` | Coordinate list companion. |
| `getBigAreas(iTop,bCoord=True,noGoAreaPlots=None,iMinPlots=30)` | Largest land masses (size > min), excluding those containing prohibited plots. |
| `GetPlot(x,y)` | Safe wrap retrieval. |
| `GetIndex(x,y)` | Wrap index mapping. |
| `coordByPlot(plot)` | Extract coordinates or (-1,-1) if None. |
| `coordByIndex(inx)` | Inverse of index to (x,y). |
| `indexByPlot(plot)` | Inverse to map index. |
| `normalizeXY(x,y)` | Wrap modular folding. |
| `choose(iPercent,a,b)` | RNG conditional. |
| `chooseMore(*t)` | Weighted cascade selection. |
| `chooseListElement(aList)` | Single random list element. |
| `chooseListPop(aList)` | Pop random element from list. |
| `chooseNumber(iRand,iMax=None)` | Random integer in range. |

**All Remaining Functions Are Class Methods (already deeply documented).**

---

## 14. Side Effects & Performance Considerations

- **Heavy Iteration:** Many passes iterate all `MAP.numPlots()` (which can be very large in C2C due to gigantic map sizes) — notable in `moveMinerals`, `addMissingBoni`, `connectifyLakes`, repeated area recalculations (`MAP.recalculateAreas()`).
- **Multiple Random Scans:** Region generation (& later extras) uses random selection repeatedly; deterministic but potentially slow on huge worlds.
- **Potential Duplicated Computation:** Neighborhood scanning re-fetches plots without caching; acceptable for moderate maps but could benefit from memoization if performance is critical.
- **Immediate Import Execution:** Early `getModInfo()` call may trigger expensive lookups before map scripts are ready—modern refactors might delay until after options chosen.

---

## 15. Risks / Edge Cases

| Area | Potential Issue |
|------|-----------------|
| `eval()` usage | Malformed or malicious defLatitude string could raise exceptions (though authors control it). |
| Double initialization dependency | If a map script never calls `getModInfo()` a second time, `marshMaker.initialize()` & `mapRegions.initialize()` not fully context‑aware. |
| Up-flow rivers into existing rivers | The logic forbids branching except at start; complex hydrology might still produce unnatural terminations if height heuristics plateau. |
| Bonus over-placement | Multi-pass forced placement could cluster certain resources if terrain conversions cascade unexpectedly (though constraints hinder adjacency duplication). |
| Performance on gigantic maps | Multiple O(N) passes across big maps (C2C supports extremely large sizes) can add seconds to generation. |
| Peak → Hill flattening (hillifyCoast) | Could reduce natural defensive chokepoints and synergy with mountain pass design in some custom scripts. |
| Region overlays clobber prior carefully shaped fractal | Templates forcibly set plot types, potentially undermining carefully tuned map scripts unless intentionally integrated. |

---

## 16. Suggested Modernization (Contextual Observations)

While not requested, for completeness regarding current repository patterns:

1. Replace manual neighbor loops with vectorizable patterns or precomputed offset lists.
2. Introduce a configuration object to toggle modules (Marsh, Regions, Rivers, Balancing) rather than unconditional initialization.
3. Separate pure logic from side‑effect printing (return structured logs).
4. Remove `eval()` latitude in favor of a callable registration.
5. Refactor large switch‑like templates into data-driven JSON (easier modpack curation).

---

## 17. In‑Game Effects Summary

| Feature Domain | Player Experience Impact |
|----------------|--------------------------|
| Marsh Generation | More biome diversity → altered health, movement, strategic settlement evaluation. |
| Region Construction | Discovery reward (Lost Isle), tactical terrain (Big Dent peaks & passes), unique micro-biomes (Bog). |
| Bonus Balancing | Fairer strategic resource access; ensures no game-ruining absence of critical late tech resources. |
| River Enhancements | Increased freshwater availability, more commerce tiles, natural boundaries on islands & lake basins. |
| Terrain Prettification | Smoother coastlines, cohesive deserts, believable ice caps/toroidal ice, patch size realism. |
| Mineral Relocation | Boosts production viability on hills, slight buff to early industrial acceleration. |
| Team Start Placement | Supports co-op or adversarial scenario pacing by adjusting early diplomacy/contact probabilities. |
| Kelp Placement | Additional coastal food potential, maritime strategy variation. |
| Lost Isle Extras | Early exploration objective; advanced improvements (alien variant) accelerate whoever finds it. |

---

## 18. Completeness & Search Limitation Notice

A targeted lexical code search was performed to contextualize usage. The search tool returned a *limited subset (max 10 results)*, so while representative map scripts were examined, there may be additional references or a newer `MapScriptTools.py` superseding this “Old” file elsewhere in the repository.

---

## 19. Conclusion

`MapScriptToolsOld.py` is a feature-rich, monolithic toolkit designed to give mod/map authors granular post-processing control over Civ IV map generation, emphasizing fairness, thematic landmarks, biome nuance, and hydrological complexity. In Caveman2Cosmos—where scale and content breadth are extreme—this style of utility historically aligned with the mod’s philosophy of maximal variation and simulation depth. Its presence as an “Old” file suggests evolution toward a refined or selectively integrated successor, but it remains a valuable canonical reference for the design patterns and balancing heuristics employed in earlier generations of the mod’s map ecosystem.

