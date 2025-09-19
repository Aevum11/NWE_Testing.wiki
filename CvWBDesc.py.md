# Caveman2Cosmos: `CvWBDesc.py` — Exhaustive, Meticulous Technical Breakdown

## 1. Purpose and High-Level Overview

`CvWBDesc.py` implements the serialization (writing) and deserialization (reading) of WorldBuilder (WB) scenario description files for the Caveman2Cosmos (C2C) mod for Civilization IV: Beyond the Sword.

It provides a structured, layered system to:
- Export the current game/map state into a textual WB scenario file.
- Import (load) a WB scenario file and reconstruct (apply) its contents into an active game session.
- Define metadata, game settings, map dimensions & wrapping, terrain, plots, features, improvements, bonuses, rivers, units, cities, player and team states, diplomacy, signs (map labels), culture per plot/city, and more.
- Apply delayed post-processing (e.g., yield modifiers, religious HQs, vassalage, espionage points).

Essentially, this file is the backbone of how custom scenarios and saves created through the C2C WorldBuilder are faithfully reconstructed.

---

## 2. Imports and External Dependencies

```python
from CvPythonExtensions import *
import os
```

### 2.1 `CvPythonExtensions`
- This is a core Python extension module supplied by the Civilization IV engine and extended by mods like C2C.
- It exposes C++ bindings (Cy* classes and enumerations).
- Likely located in the mod's Python environment (standard for Civ4 modding).
- Provides:
  - `CyGlobalContext()`
  - Game system interfaces: `GC.getGame()`, `GC.getMap()`, `GC.getPlayer()`, `GC.getTeam()`
  - Enumerations / Types: `ActivityTypes`, `TradeableItems`, `DirectionTypes`, `PlotTypes`, `CardinalDirectionTypes`, `WorldSizeTypes`, `ClimateTypes`, `SeaLevelTypes`, `OrderTypes`, `UnitAITypes`, etc.
  - Helper global functions like `CyMapGenerator()`, `CyEngine()`
  - Info retrieval (Techs, Units, Buildings, Religions, Corporations, etc.) via `getInfoTypeForString`, `getXInfo()`.
  - Constants like `GC.getMAX_PLAYERS()`, `GC.getMAX_PC_PLAYERS()`, `GC.getMAX_TEAMS()`.

### 2.2 `os`
- Standard library.
- Used for `os.path.normpath`, `os.path.splitext`, and `os.getcwd()` in file path manipulation.

### 2.3 Referenced But NOT Defined or Imported Here
These are used but not implemented in this file:
- `getWBSaveExtension()` — A function expected to return the extension (e.g., `.C2C_WBSave` or similar). Must be defined elsewhere in the mod’s Python codebase.
- Enumerated types and constants (from `CvPythonExtensions`): `MapTypes`, `WorldSizeTypes`, `ClimateTypes`, `SeaLevelTypes`, `OrderTypes`, `ActivityTypes`, `TradeableItems`, etc.
- `CyMapGenerator()`, `CyEngine()`
- `MapTypes.MAP_EARTH`
  
All assumed to be provided by the Civ4 engine and/or mod-extended Python hooks.

---

## 3. Global Objects and Constants

```python
GC = CyGlobalContext()
GAME = GC.getGame()
VERSION = "C2C_2"
fEncode = "utf-8"
```

- `GC`: Singleton entry point to all game-wide definitions and dynamic state accessors.
- `GAME`: Cached `CyGame` instance for efficiency (avoids repeated global context lookups).
- `VERSION`: Scenario file format/version string enforced for compatibility. Parsed from `MetaDesc`. Scenario files must match this version or load aborts with an exception.
- `fEncode`: Encoding used for writing/reading text fields (player names, city names, etc.), ensuring Unicode compatibility.

---

## 4. Architectural Layers

| Layer/Class        | Responsibility |
|--------------------|---------------|
| `CvWBParser`       | Token-level parsing helpers (line splitting, key=value extraction, section scanning). |
| `MetaDesc`         | Versioning and descriptive metadata of the scenario file. |
| `CvGameDesc`       | High-level game parameters: era, speed, calendar, options, game turn, score targets, etc. |
| `CvMapDesc`        | Map size, wrapping, climate, world size, sealevel, random resource flag. |
| `CvTeamDesc`       | Team state: techs, contacts, wars, vassalage, espionage, open borders, projects. |
| `CvPlayerDesc`     | Player-level configuration: leader, civ, color, civics, gold, script data, attitudes, religion, custom names. |
| `CvUnitDesc`       | Individual unit serialization: type, owner, promotions, AI, mission posture, stats. |
| `CvCityDesc`       | City-level structure: population, food, buildings, religions, corporations, culture, production queue. |
| `CvPlotDesc`       | Plot-level terrain layer: terrain, features, improvements, bonus, rivers, units, city, culture per plot, fog-of-war reveals. |
| `CvSignDesc`       | Signs/labels on the map (UI markers). |
| `CvWBDesc`         | Orchestrator: full save/write, full load/read, map rebuild & apply, structured application ordering, cache clearing. |

---

## 5. Parsing Utilities: `CvWBParser`

### Purpose
Provides utility methods to iterate through the file, maintaining a simple streaming parse model without loading entire file contents into memory.

### Methods

1. `__init__`: Initializes `iMaxFilePos` used to detect end-of-file conditions.
2. `isEndOfFile(iFilePos)`:  
   - Logic quirk:  
     - First call sets `self.iMaxFilePos = iFilePos` and returns `None`.  
     - Second call with the same file position returns `True`.  
   - Used as a heuristic for EOF detection when `readline()` returns empty.
   - Potential fragility: If file pointer remains stationary from legitimate seeks, this may falsely signal EOF.
3. `getTokens(line)`:
   - Splits a line on commas into a list.
   - Strips whitespace from each segment.
   - Important because all attributes are stored as `key=value` or sentinel tokens per section.
4. `findTokenValue(toks, token)`:
   - Scans tokens list; if token matches the left side of `token=value`, returns value.
   - If token appears without `=value`, returns the token itself (used for presence markers).
   - Returns `-1` if not found.
   - NOTE: Asymmetric semantics: returning `token` when no '=' appears allows sentinel detection.
5. `getTokenValue(token)`:
   - Splits a single token on `=` and returns the value part if any.
6. `findToken(f, token, breakPoint=None)`:
   - Sequentially reads lines until it finds one containing a token that includes the substring `token`.
   - Stops if it encounters `breakPoint` in tokens.
   - Returns the token (possibly with value).
   - Prints a warning if EOF.

### Game Impact
- This parser underlies all scenario I/O. If it mis-parses, scenario loading/saving breaks.
- Choice of simplistic CSV-like tokenization means names containing commas could cause ambiguities (mod authors likely avoid that).

---

## 6. `MetaDesc`

### Fields
- `szDescription`
- `szModPath`
- `scenarioVersion`

### `read(f)`
- Scans for `BeginMeta` until `EndMeta` (stops early if `BeginMap` reached—acts as a boundary).
- Extracts:
  - `Version`
  - `Description`
  - `ModPath`
- Enforces version equality: `if scenarioVersion != VERSION: raise` (hard failure halts load).
- Raises a raw string as an exception (Python 2 style) if `EndMeta` missing — not ideal modern practice.

### Game Impact
- Ensures scenario file matches expected internal format version.
- Associates metadata with the file (currently limited usage).
- `ModPath` helps ensure mod context correctness.

---

## 7. `CvGameDesc`

### Writes:
`BeginGame ... EndGame` block with:
- Era, Speed, Calendar (resolved to type strings).
- Game options (all active).
- Multiplayer options, forced controls.
- Non-permanent valid victory conditions.
- Game turn, Max Turns, City elimination limit, Advanced start points, Target score, Start year.
- Circumnavigation recorded team (if any).

### Reads:
- Defaults using `GC.getDefineINT`.
- Parses tokens into internal state tuples (options, mpOptions, forceControls, victories) and ints.

### `apply()`
- Applies:
  - Start year
  - Game turn
  - Circumnavigated team (for global map reveal around world if applicable)

### Game Impact
Controls global rule configuration; misconfiguration leads to mismatched victory mechanics or pacing (speed/calendar).

---

## 8. `CvMapDesc`

### Reads `BeginMap … EndMap`
Fields:
- Grid width & height
- Top / bottom latitude
- Wrap X, Wrap Y
- World size (string tag)
- Climate
- Sea level
- Randomize Resources flag

### Game Impact
Defines physical geometry of the map and world generation parameters. This is critical when reconstructing—the map is rebuilt entirely with these parameters before applying plot detail.

---

## 9. `CvTeamDesc`

### Write:
For each alive team:
- `TeamSlot`
- Minor Civ flag
- Tech list (including repeated techs if `tech.isRepeat()`).
- Contacted teams
- Espionage amounts
- War states (if met & at war)
- Permanent war/peace declarations
- Open borders agreements
- Defensive pacts
- Vassal states (includes FREE vs CAP (capitulated))
- Projects (with counts)
- Vassal and Master power values

### `getRelationshipStatus`
- Walks deals in the game to classify vassal type by scanning trade items for:
  - `TRADE_VASSAL` → Free vassal
  - `TRADE_SURRENDER` → Capitulated
- Returns: `1` for Free, `0` for Capitulated, `-1` otherwise.

### Read:
- Collects same fields:
  - Techs as tags
  - Flags into lists
  - Project types
  - Vassal relationships (records `[teamId, isCapitulatedBool]`)

### Game Impact
These define early diplomacy outcomes in scenario load:
- Unlocks tech tree state.
- Sets geopolitical map: wars, pacts, vassals, espionage environment.
- Affects AI strategic evaluation immediately after load.

---

## 10. `CvPlayerDesc`

### Write:
For each alive player:
- PlayerSlot, Team
- Handicap
- Leader type + custom name
- Civ descriptors (long, short, adjective)
- Flag (decal, white flag state)
- Civilization type, color, art style, playability
- Starting plot (if not NPC and available)
- Starting gold
- Civics (option+choice pairs)
- State religion
- Attitude adjustments toward other players
- Golden Age turns
- Anarchy turns
- XP thresholds, combat XP
- Coastal Trade Routes, state religion production modifiers
- Starting Era
- City name list (predefined city list sequence)
- ScriptData block (arbitrary string)
  
### Read:
- Parses all above back into internal attributes.
- Supports multi-line `ScriptData` terminated by `!ScriptData`.
- Distinguishes absent players by mismatched `PlayerSlot` (returns `False` so file position can rewind).

### Game Impact
Defines playable identity:
- Determines civ uniqueness, diplomacy starting attitudes.
- Economic starting conditions.
- Civics reshape strategy space from turn 0.
- ScriptData can carry mod-defined player state (custom systems in C2C).
- City name sequencing affects auto-naming.

---

## 11. `CvUnitDesc`

### Write:
Within a plot:
- `BeginUnit`
- Type, Owner, (Player name)
- Commander / Commodore flags (C2C-specific roles)
- Custom name
- LeaderUnitType (e.g., Great General attachment)
- Damage
- Level + XP
- Promotions (iterates all promotion infos)
- Facing direction
- Group activity state: Sleep / Intercept / Patrol / Plunder
- AI type (UnitAI)
- ScriptData (multi-line)
- Immobile timer
- Base combat strength override
- `EndUnit`

### Read:
Reconstructs same fields. Activity state recorded via sentinel tokens.

### Apply:
- Calls `CyPlayer.initUnit()`
- Sets leadership/customization flags
- Applies name, damage, level, XP
- Promotions individually set
- Activity assigned to unit group
- Immobility timer & base combat strength override
- ScriptData restored

### Game Impact
Controls early tactical composition, experienced units, special roles (commanders), and mechanical modifications (e.g., manually set combat strength). Very influential for pre-scripted wars or scenario narratives.

---

## 12. `CvCityDesc`

### Write:
- `BeginCity`
- Owner, Name, Population, Stored Food
- Current production (unit/building/project/process)
- Building list with original build dates
- Religions & Holy City flags
- Corporations & Headquarters
- Free Specialists
- ScriptData (block)
- City culture block per player (`CityCultures … !CityCultures`)
- Damage, Occupation, Extra Happiness/Health/Trade routes
- Modified building deltas (yield / commerce / happiness / health)
- `EndCity`

### Read:
Parses into:
- Basic city specs
- Production state (deferred push)
- Lists for buildings, religions, corps, specialists
- Culture timeline (`lCulture`)
- ScriptData
- Modifiers to reconstruct post foundation
- Duplicate “ModifiedBuilding” parse branch (appears twice; redundant but harmless)

### Apply / PostApply:
1. `apply()`:
   - Initializes city at coordinates.
   - Sets name, population, food.
   - Applies culture (Times100 units).
   - Adds buildings, religions, holy cities, corps, HQs.
   - Free specialists.
   - Pushes production order (first valid of unit/building/project/process).
   - ScriptData.
   - Damage & occupation timers.
2. `postApply()`:
   - Adjusts extra happiness/health/trade routes.
   - Applies per-building yield/commerce/health/happiness overrides with reset logic (two-step to avoid stacking).
   
### Game Impact
Defines urban infrastructure and shaping forces:
- Religious centers & corporation headquarters affect global spread mechanics.
- Culture determines early border geometry.
- Building yield/commerce overrides tailor scenario-specific balance or story flavor.

---

## 13. `CvPlotDesc`

### Write (per plot):
- `BeginPlot`
- Coordinates
- ScriptData
- River directions and adjacency flags
- Starting plot flag
- Bonus resource
- Improvement
- Feature & variety
- Route
- Terrain
- Plot type (ocean/land/hills/peaks)
- Units (each via `CvUnitDesc`)
- City (via `CvCityDesc`)
- Team reveal list (`TeamReveal=0,1,3,`)
- Plot culture block (`PlotCultures … !PlotCultures`)
- `EndPlot`

### Read:
Captures all of the above in internal staging attributes. Units and city recursively parsed.

### preApply():
- Sets plot type and terrain before area recalculation (ensures correct region graph).
### apply(bRandomBonus):
- Sets rivers (north/south & west/east edges).
- Starting plot assignment.
- Bonus (if not randomized).
- Improvement, feature, route.
- Landmark (sign-like map annotation using `CyEngine().addLandmark`).
- ScriptData.
### applyUnits():
- Applies staged units after all cities & plots established.

### Game Impact
Foundational world geometry & resource distribution script. Ensures consistent physical map reproduction.

---

## 14. `CvSignDesc`

### Write:
- `BeginSign`
- plotX / plotY
- playerType + name (if valid)
- caption
- `EndSign`

### Read / Apply:
- Restores map signs via `CyEngine().addSign`.
- Logs success/failure.

### Game Impact
Adds scenario annotations / hints / narrative labels. Useful for guiding players.

---

## 15. `CvWBDesc` (Coordinator / Orchestrator)

### Responsibilities
Top-level:
- `write(fileName)`: Full export.
- `read(fileName)`: Full parse (non-destructive until `applyMap` / `applyInitialItems`).
- `applyMap()`: Rebuilds map geometry and applies plot-level data (without players/cities/units yet fully resolved).
- `getAssignedStartingPlots()`: Reassigns starting plots after map load (for random civ selection patterns).
- `applyInitialItems()`: Applies all team, player, city, plot reveal, culture, unit properties in the correct dependency order.
- `clearCache()`: Deletes large in-memory structures to free memory after application.

### Save Flow (`write()`):
1. Normalize file path & derive extension via `getWBSaveExtension()`.
2. Open file (Python 2 style `file(...)`).
3. Write Meta (Version, Description placeholder, ModPath).
4. Write Game description.
5. Write Map base block (dimensions, climate, wrapping, etc.).
6. Write each Team and Player.
7. Iterate grid writing each Plot (and nested City & Units).
8. Write Signs.
9. Close file.

### Load Flow (`read()`):
1. Normalize path & open file.
2. Read Meta (enforces version).
3. Read Game, Map.
4. For each team slot: attempt read; if mismatch (slot absent) rewind.
5. For each player slot: same pattern.
6. Loop reading plots until `read()` fails (file pointer advanced view).
7. Loop reading signs similarly.
8. Close file.

### Map Application (`applyMap()`):
1. If Earth map: apply `gameDesc.apply()` (conditional logic—C2C design decision).
2. Rebuild map using stored dimensions/world parameters:
   - `MAP.rebuild(width, height, latitudes, wrapping, worldSizeEnum, climateEnum, seaLevelEnum, ...)`.
3. Pre-pass: `preApply()` on each plot to set base geometry.
4. `MAP.recalculateAreas()` (ensures area IDs correct for continents/regions).
5. Apply full plot decorations via `apply(bRandomBonus)`.
6. If random bonuses enabled: `CyMapGenerator().addBonuses()`.
7. Apply signs.
8. Return success.

### Full Scenario Application (`applyInitialItems()`):
Order is crucial:
1. Teams:
   - Techs
   - Contacts
   - Espionage
   - Minor civ flag
   - Wars
   - Permanent war/peace
   - Treaties (open borders, defensive pacts)
   - Vassals (with type)
   - Power metrics
   - Projects
2. Players:
   - ScriptData
   - State religion & era
   - Civics
   - Attitudes
   - City name list
   - Starting plots (if not random)
3. Assign starting plots (engine post-processing).
4. City creation from plot descriptors.
5. City post-apply adjustments (modifiers).
6. Plot reveals and culture.
7. Final player attribute deltas (gold, XP modifiers, golden age, anarchy, trade, religion production mods).
8. Unit instantiation.
9. Memory clear.

### Critical Ordering Rationale:
- Map must exist before units/cities.
- Cities must exist before scripting HQs / holy cities / production statuses.
- Techs must exist before units (tech gating).
- Culture & reveals after cities exist (ownership influences border expansion logic).
- Units last to ensure they are placed on finalized terrains/cities.

### Cache Clearing:
```python
def clearCache(self):
    del self.teamsDesc, self.playersDesc, self.plotDesc, self.signDesc, self.mapDesc, self.metaDesc
```
- Aggressively frees references; risk: post-application debugging loses context.

---

## 16. Error Handling / Robustness Notes

| Aspect | Observation | Risk |
|--------|-------------|------|
| EOF detection | Relies on repeating file position check | Fragile if seeks occur |
| Exceptions | Uses `raise "string"` (Python 2 style) | Non-ideal in Python 3; but mod runs under Python 2.4/2.5 engine |
| Missing functions | `getWBSaveExtension()` not defined here | Must exist elsewhere; otherwise save fails |
| Duplication | `ModifiedBuilding` parsing block appears twice in `CvCityDesc.read()` | Redundant cycles; minor performance hit |
| Encoding | Manual `.encode(fEncode)` and `.decode(fEncode)` | Safe if all tags sanitized; risk with unescaped commas |
| Data validation | Minimal checking for illegal type strings | Bad tags cause `getInfoTypeForString()` to return -1; some code ignores, some raises |
| Resource randomization | Controlled by flag; if set, original bonus layout lost intentionally | Scenario design choice |
| Map rebuild gate | Only applies `gameDesc.apply()` when Earth map | Non-Earth scenarios skip start-year/game-turn apply at that stage |

---

## 17. In-Game Effects Summary by Category

| Category | Affected Features |
|----------|-------------------|
| Game Rules | Start Era, Calendar, Speed, Options, Victories, Game Turn, Limits |
| Geography | Map dimensions, Wrapping, Terrain, Features, Rivers, Bonuses, Routes |
| Ownership & Culture | Player starting plots, City cultures, Plot cultures |
| Diplomacy | Contacts, Wars, Pacts, Permanent War/Peace, Vassalage types |
| Technology | Team tech states including repeatable tech counts |
| Espionage | Team espionage point distributions & cumulative totals |
| Religion & Corporations | City religions, Holy Cities, Corporations, Headquarters, State religion per player |
| Economy | Player gold, trade routes, city yield modifications, production state |
| Military | Units with promotions, experience, AI roles, immobility, damage, command designations |
| Production | City queued build (unit/building/project/process) |
| Civilization Identity | Leader, Civ type, Colors, Art style, Civics, City name lists |
| Custom Data | ScriptData for players, cities, units, plots (enables mod subsystems) |
| Strategic Visibility | Plot reveal per team, circumnavigation |
| Narrative | Signs and landmarks guiding player intent |

---

## 18. Notable C2C-Specific Elements

- `Commander` / `Commodore` flags on units (C2C mechanics for leadership and command chains).
- Extended yield/commerce/happiness/health modifications per building instance (more granular than vanilla).
- Extra player production modifiers for state religion.
- Vassal power and master power explicit persistence (supports advanced vassal logic).
- ScriptData usage at multiple object layers (enables complex Python-driven meta systems).

---

## 19. Potential Improvements (Technical Debt)

| Area | Suggestion |
|------|------------|
| Parser Robustness | Replace ad hoc token scanning with structured line grammar or a state machine. |
| EOF Handling | Use standard `if line == ""` semantics; remove `isEndOfFile` heuristic. |
| Exception Style | Replace string exceptions with proper Exception subclasses. |
| Duplicate Code | Consolidate duplicate `ModifiedBuilding` parsing blocks in `CvCityDesc.read()`. |
| Encoding | Explicitly escape commas or switch to a safer delimiter when writing variable text. |
| Validation | Add checks/logging for unresolved `getInfoTypeForString()` returns (-1). |
| Context Manager | Replace `file()` with `open()` and `with` blocks (engine Python version permitting). |
| Version Strategy | Add backward compatibility translator rather than hard rejection. |
| Memory Management | Avoid deleting descriptors immediately; allow debug toggles to retain them. |

---

## 20. Execution Flow Example (Scenario Load)

1. Player chooses scenario file.
2. `CvWBDesc.read(path)`:
   - Reads metadata → version check.
   - Reads game and map descriptors.
   - Reads team, player, plot, sign data into staging objects.
3. `CvWBDesc.applyMap()`:
   - Rebuilds map geometry.
   - Pre-applies plot types & terrain.
   - Recalculates areas.
   - Applies full plot details, random bonuses (optional), signs.
4. `CvWBDesc.applyInitialItems()`:
   - Teams: techs, diplomacy, projects, vassalage.
   - Players: civics, religion, era, starting locations, city lists.
   - Assigns starting plots (engine pass).
   - Creates cities & adjusts post-creation modifiers.
   - Applies plot reveal & culture layers.
   - Final player resource/turn-state adjustments.
   - Creates units with all status.
5. Cache cleared; game resumes with fully reconstructed world state.

---

## 21. Security / Input Integrity Considerations

- If scenario file is user-editable, malicious or malformed content could:
  - Reference invalid type strings → silent failures or inconsistent states.
  - Create extreme resource/culture setups affecting AI stability.
  - Build illegal diplomatic states (e.g., forced permanent war-peace loops).
- No explicit sanitization to prevent excessively long ScriptData (memory or UI issues).
- No guardrails on repetitive tech insertion beyond logic path.

---

## 22. Cross-Linking to External Systems

| System | Interaction |
|--------|------------|
| DLL (C++) | All state-setting methods route into engine via exposed Cy* wrappers. |
| Python Event System | ScriptData likely read by other Python modules after load. |
| AI Initialization | Early techs, units, wars influence initial AI strategic evaluations. |
| UI | Signs & landmarks populate overlay; culture & revealed tiles shape fog-of-war at game start. |
| Victory System | Only non-permanent victories are recorded; permanent ones omitted to allow scenario constraints. |

---

## 23. Edge Cases

| Case | Behavior |
|------|----------|
| Missing PlayerSlot block | Player stays default/neutral; `read` returns False → rewinds file pointer |
| Absent `EndMeta` | Raises exception (string) |
| Version mismatch | Hard abort with error string |
| Invalid unit type | Raises string exception in `CvUnitDesc.apply()` |
| City with production but invalid type string | Fails silently (no order pushed) |
| Duplicate ModifiedBuilding entries | All processed; may apply overrides multiple times if wrongly duplicated in file |
| Randomize Resources = 1 | All original bonus placements ignored; scenario loses curated balance |

---

## 24. Summary

`CvWBDesc.py` is the authoritative serialization engine for Caveman2Cosmos scenario definition and reconstruction. It encodes virtually every dimension of a game start state: metadata, macro rules, geography, diplomacy, economy, religion, corporations, units, cities, and hidden mod data. Its design is linear, token-based, and procedural—characteristic of Civ4-era Python modding. While functional and comprehensive, it bears technical debt (error handling, parsing resiliency, duplicate logic) that could be modernized. Nevertheless, its structured apply ordering ensures consistent, dependency-aware world reconstruction critical for complex scenarios in a mod of C2C’s scale.

---

## 25. Complete Class & Method Catalog (Index)

| Class | Methods |
|-------|---------|
| CvWBParser | `__init__`, `isEndOfFile`, `getTokens`, `findTokenValue`, `getTokenValue`, `findToken` |
| MetaDesc | `read` |
| CvGameDesc | `write`, `read`, `apply` |
| CvMapDesc | `read` |
| CvTeamDesc | `write`, `getRelationshipStatus`, `read` |
| CvPlayerDesc | `write`, `read` |
| CvUnitDesc | `write`, `read`, `apply` |
| CvCityDesc | `write`, `read`, `apply`, `postApply` |
| CvPlotDesc | `write`, `read`, `preApply`, `apply`, `applyUnits` |
| CvSignDesc | `write`, `read`, `apply` |
| CvWBDesc | `write`, `read`, `applyMap`, `getAssignedStartingPlots`, `applyInitialItems`, `clearCache` |

