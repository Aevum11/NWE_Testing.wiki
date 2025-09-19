# Caveman2Cosmos – `Assets/Python/Platyping/NaturalWonders.py`
(Commit: `39a64a496648fb92cff5f3959b5ffab4a388be57`, Blob SHA: `dc015b853d56710f7c116611a8c4724b6c4bba01`)

## 1. High-Level Purpose

This Python module introduces logic for handling “Natural Wonders” in the Caveman2Cosmos (C2C) Civilization IV: BTS mod. It governs:
- Initial placement of special map `Feature` objects whose XML `Type` strings begin with `FEATURE_PLATY_`.
- Additional constraints for “big” (multi‑tile) natural wonders.
- Latitude-based placement restrictions for selected wonders (currently Aurora).
- Randomized selection among valid plots for each wonder (one instance per wonder feature definition as written).
- Gold reward to the first *team* that discovers (reveals) each natural wonder, scaled by game speed.
- Player notifications (messages + popup “movie” screen) on discovery.
- Differentiated messaging depending on whether other teams have been met.
- Prevention of awarding discovery credit to NPC (non-player) teams and in World Builder mode.

In-game effect: These features appear on the map similarly to forests, jungles, etc., but are custom natural wonders. The first team to reveal one receives a one-time gold bonus (scaled). Players receive thematic messages and a popup when they are the discoverers.

## 2. Imports and Their Sources

| Import Line | Imported Item(s) | Source File / Module | Purpose |
|-------------|------------------|----------------------|---------|
| Line 4: `from CvPythonExtensions import *` | Multiple Civ4 Python API wrapper classes: `CyGlobalContext`, `CyMap`, `CyGame`, `CyPlot`, `CyTeam`, `CyPlayer`, `CyPopupInfo`, `CyTranslator`, enumerations like `ButtonPopupTypes`, `ColorTypes`, etc. | `CvPythonExtensions` is a compiled extension distributed with Civilization IV (not a pure-Python file). It exposes the C++ game API to Python. | Access to global game state, maps, features, teams, players, UI popups, translation, and constants. |
| Line 124: `import CvUtil` | `CvUtil` module functions (notably `sendMessage`) | `Assets/Python/CvUtil.py` (standard Civ4 / mod utility module) | Sending in-game messages to player interface and various helper utilities. |

No other explicit imports are present. All other identifiers (e.g., `CyPopupInfo`, `CyTranslator`) are supplied via the wildcard import from `CvPythonExtensions`.

## 3. Global Objects / Singletons

| Line | Name | Description |
|------|------|-------------|
| 6 | `GC = CyGlobalContext()` | Singleton accessor to core Civ4 global data: feature infos, bonuses, map, players, teams, speeds, XML database, etc. |

All further calls route through `GC` instead of reconstructing `CyGlobalContext()`.

## 4. Class: `NaturalWonders`

### 4.1 Constructor (`__init__`, Lines 9–12)

| Attribute | Definition | Meaning / Game Impact |
|-----------|------------|-----------------------|
| `self.iFirstGold = 50` | Base gold amount for first discovery. | Actual awarded gold = `iFirstGold * GameSpeedPercent / 100`. Scales with game speed (slower speeds yield larger absolute gold due to percentage). |
| `self.lBigWonder = ["FEATURE_PLATY_GREAT_BARRIER"]` | List of feature `Type` strings considered multi‑tile wonders. | These receive special placement logic (occupy 2 tiles) and discovery checking ensures both tiles. |
| `self.lLatitude = [("FEATURE_PLATY_AURORA", 70, 90)]` | Tuples: `(FeatureType, MinLat, MaxLat)` | Adds latitude constraints to placement. For Aurora: only near poles (latitude ≥70 ≤90). Civ4 latitudes run 0 (equator) to 90 (poles). |

#### Notes:
- If more natural wonders are added, they must follow naming convention `FEATURE_PLATY_*` to be considered.
- Only one big wonder type is currently listed; expansion requires editing `lBigWonder`.

### 4.2 Method: `placeNaturalWonders` (Lines 14–82)

Purpose: Iterate all defined `FeatureInfos` whose type starts with `FEATURE_PLATY_`, build a collection of valid plots per feature, then randomly place **one instance** of each eligible natural wonder (as implemented) on the map, obeying adjacency & latitude rules and (for big wonders) creating a second tile.

#### Step-by-Step (Line References):

1. Lines 15–16: Obtain map (`MAP = GC.getMap()`) and game object (`GAME = GC.getGame()`).

2. Lines 17–20: Loop `iFeature` over all registered features:  
   - Retrieve `sType = GC.getFeatureInfo(iFeature).getType()`.  
   - Skip if the type string does not contain `"FEATURE_PLATY_"` (i.e., it’s not a mod-added natural wonder).

3. Line 21: Initialize `WonderPlot = []` to gather candidate plots for this feature.

4. Lines 22–24: Iterate every plot via `MAP.plots()`:
   - Skip plots already containing a bonus resource (`pPlot.getBonusType(-1) > -1`) to avoid stacking with strategic/luxury resources.

5. Lines 26–28: Initialize placement suitability parameters:
   - `bUnsuitable = False` — gets set if disqualifying adjacency found.
   - `iRadius = 2` — neighborhood search radius around candidate plot (Manhattan+ish square area).
   - `bAdjacentPlot = True` — flag confirming multi-tile adjacency satisfaction (defaults True for standard wonders).

6. Lines 31–33: For big wonders:
   - Increase search radius to 3 (`iRadius += 1`) to ensure enough buffer from other wonders.
   - Set `bAdjacentPlot = False` because we must later confirm there is at least one valid adjacent tile (the second tile).

7. Lines 35–48: Nested loops over square region centered on candidate plot:
   - Acquire each adjacent plot with `MAP.plot(x,y)` (Lines 35–37).
   - Line 38: Skip if off-map (`None`).
   - Lines 40–42: If a nearby plot already has a natural wonder (`FEATURE_PLATY_`), mark `bUnsuitable = True` and break — enforces minimum separation to avoid cluster overlap.
   - Lines 44–48: For big wonders only (`not bAdjacentPlot` initially):
     - Check if adjacent tile `pAdjacentPlot` can host this feature (`canHaveFeature(iFeature)`).
     - Constrain adjacency to 1-tile difference in both X and Y (`abs(...) < 2` ensures within a 3x3 centered square).
     - Ensure no bonus resource on the adjacent tile.
     - If all pass, set `bAdjacentPlot = True` (i.e., at least one adjacency candidate exists).

8. Lines 50–52: If any disqualifying condition occurred (`bUnsuitable`), or no adjacency tile found for a big wonder (`not bAdjacentPlot`), or the main plot cannot host the feature (`not pPlot.canHaveFeature(iFeature)`), skip this candidate plot.

9. Lines 54–57: Latitude constraint check:
   - Iterate `self.lLatitude`. If current feature matches tuple and plot latitude is outside bounds, `break` (exits the `for` loop).
   - The `for/else` construct: If loop completes without `break` (i.e., latitude OK or feature has no latitude rule), the `else:` (Line 59) executes and candidate plot is appended to `WonderPlot`.

10. Lines 61–62: While candidate list non-empty:
    - Randomly pick and remove one (`GAME.getSorenRandNum`) for placement attempt.

11. Lines 65–78: If feature is a big wonder:
    - Build `AdjacentPlot` list (Lines 66–75) of valid neighbor tiles within a 3x3 area (excluding center).
    - Check `pAdjacentPlot.canHaveFeature(iFeature)` & no bonus.
    - If no valid adjacency list exists (Line 76), skip this chosen center plot and proceed to another candidate from `WonderPlot`.
    - Otherwise randomly pick one adjacent tile (Line 78) and set its feature: `setFeatureType(iFeature, 0)`.

12. Lines 80–81: Set the feature on the primary chosen plot (center for big wonder or sole tile for standard).
13. Line 82: `break` stops after placing **one** instance of this feature type (design choice / limitation).

#### Core Placement Rules Summarized:
- Only one instance per feature per map (as coded).
- No overlapping with resource bonuses.
- Natural wonders must not be within radius (2 or 3) of another natural wonder.
- Big wonders require at least one adjacent valid tile (occupied after placement).
- Latitude filters applied for selected feature types (currently only aurora).
- Random selection among all valid plots ensures variability across games.

#### Potential / Notable Limitations:
| Aspect | Observation |
|--------|-------------|
| Count control | There is no loop to continue placing multiple copies of the same wonder; a single instance only. |
| Separation metric | Uses square radius; not spherical distance; could be more restrictive diagonally than intended if a circular distance was desired. |
| Multi-tile shape | Second tile is chosen randomly; no attempt to enforce direction, biome synergy, or shape consistency. |
| Performance | Iterates every plot for every natural wonder feature; cost grows with map size and number of features but likely acceptable (once per game init). |
| Bonus avoidance | Wonders never appear atop bonus resources; no mechanism to replace a bonus with a wonder. |
| Latitude list scaling | Hard-coded list; future content requires manual amendment. |
| Big wonder adjacency guarantee | Only checks presence of at least one valid adjacent tile, not optimality (e.g. forbidding certain terrains). |
| RNG fairness | Uniform random selection among all suitable plots (not weighted by flavor factors like terrain type). |

### 4.3 Method: `checkReveal(self, pPlot, iTeam)` (Lines 85–149)

Purpose: Invoked when a plot is revealed by a team (likely through event hooks elsewhere, e.g., in `CvEventManager` scenarios like unit movement or map visibility changes). Determines whether:
1. The feature is a natural wonder.
2. This is the first *team* discovering it.
3. Awards scaled gold to each member of discovering team and sends UI notifications.
4. Plays wonder “movie” popup for active player if they are the discoverer.
5. Distinguishes between met/unmet teams for messaging to other players.

#### Execution Flow (Line References):

1. Lines 87–89: Fetch feature on `pPlot`. If none (`-1`) return early.

2. Lines 90–92: Reject if team is NPC (`CyTeam.isNPC()`). NPC teams cannot earn discovery rewards (prevents barbs / minors from consuming the “first discovery” state).

3. Lines 93–94: Abort in WorldBuilder mode (prevents free gold while editing).

4. Lines 96–98: Fetch `FeatureInfo` and `sType`; ensure prefix `FEATURE_PLATY_`.

5. Lines 100–110: Extra handling for multi-tile wonders:
   - Search surrounding 3x3 area for a *second tile* with same feature ID (Lines 102–108). Set `bFound` if discovered.
   - (Intended) Guarantee that discovery only counts once both constituent tiles are visible?  
   - Line 110: `if pAdjacentPlot.isRevealed(iTeam, False): return` — This line means: if (the adjacent wonder tile) is already revealed to this team, abort further processing.  
     Practical effect: The reward logic triggers only when the first tile of the pair becomes visible while the second tile is still hidden. This is unusual: one might expect the reverse (only after both revealed). However, because the code returns if the adjacent tile is already revealed, the effect is:  
     - If a team reveals one tile and then later reveals the second, the second reveal will not trigger (because now `pAdjacentPlot.isRevealed` is True).  
     - The reward triggers on revealing the first tile of a multi-tile wonder.  
     The naming/logic is slightly confusing and brittle.

   - Edge Case: If for some reason no adjacent tile is found (should not happen for a properly placed big wonder), `pAdjacentPlot` will still reference the last iteration’s plot and could cause an incorrect early return or use in later checks.

6. Lines 112–120: Determine if this is “first discovery”:
   - Iterate all teams (`GC.getMAX_PC_TEAMS()`):
     - If any other team already has the main plot revealed → `bFirst = False` and break.
     - For big wonders also check the adjacent wonder tile.
   - If loop completes with no break → `bFirst = True`.
   - After loop, `bFirst` is always defined either by early assignment `False` or final `True`.

7. Lines 121–122: If first discovery, compute gold:
   - `iGold = self.iFirstGold * GameSpeedPercent / 100`
   - `GameSpeedPercent` comes from `GC.getGameSpeedInfo(GAME.getGameSpeedType()).getSpeedPercent()`.  
     Typical examples: Quick ~67, Normal 100, Epic 150, Marathon 300, etc.  
     Ensures pacing fairness.

8. Lines 124–126: Lazily import `CvUtil`, instantiate translator for localized strings, get the active player ID.

9. Lines 128–149: Iterate players (`GC.getMAX_PC_PLAYERS()`):
   - Lines 129–131: Get player and team.
   - Lines 131–137: For players NOT on discovering team:
     - If `bFirst` and `iPlayerX == iPlayerAct` (the active player is an observer, not discoverer):
       - If the discovering team has been met: show message with both team name & wonder.
       - If not met: show a message that an unknown team discovered the wonder (text key difference).
     - Continue to next player.
   - Lines 138–145: For players ON the discovering team and also the active player:
     - Build a popup: `CyPopupInfo` configured as a Python screen (`BUTTONPOPUP_PYTHON_SCREEN`) with `Data1 = iFeature`, `Data3 = 3`, and text “showWonderMovie”. (Elsewhere in UI code, this probably triggers a cinematic / screen specific to natural wonders.)
     - Send a localized message indicating discovery: `TXT_KEY_WONDERDISCOVERED_YOU`.
     - NOTE: The line (145) in the snippet is truncated (`True, Tr[...]`). It likely passes `True, True` or similar flags for sound & interface focus. The final parameters: `FeatureInfo.getButton()` (icon), `ColorTypes(44)` (a defined color constant), coordinates, booleans for arrow/popups.  
       Color index 44 corresponds (in mod XML) to a specific RGBA (often “green” or a highlight color)—depends on `CIV4ColorVals.xml`.

   - Lines 146–149: If `bFirst`, award gold via `CyPlayerX.changeGold(iGold)`. If the player is active, send a message `TXT_KEY_FIRST_FOUND_WONDER` with the gold amount.

#### Discovery Messaging & Text Keys
| Text Key | Purpose |
|----------|---------|
| `TXT_KEY_MET_FIRST_WONDER` | Active player (not discoverer) has met discovering team. |
| `TXT_KEY_NOT_MET_FIRST_WONDER` | Active player has not met the discovering team. |
| `TXT_KEY_WONDERDISCOVERED_YOU` | Active player is the discoverer. |
| `TXT_KEY_FIRST_FOUND_WONDER` | Gold reward message to discovering player(s). |

These keys must exist in the mod’s XML game text files (e.g., `Assets/XML/Text/...` files). Missing keys would manifest as placeholder tags.

#### Core Logic Summary:
- The team that first reveals ANY tile (for single-tile wonders) or the first discovered tile of a big wonder triggers the reward.
- Only one gold payout per wonder feature instance.
- Other players receive informative but non-reward messages (if active and relevant).
- Discovery credit is locked to human / major civ teams (excludes NPC).

#### Potential Logical / Code Issues:
| Concern | Detail | Potential Improvement |
|---------|--------|-----------------------|
| Use of `pAdjacentPlot` after loops (Line 110, 117) | If adjacency scanning fails (defensive edge case), `pAdjacentPlot` references last iterated plot, not necessarily the second wonder tile. | Cache the actual second wonder tile explicitly (e.g., `secondWonderPlot`). Validate before use. |
| Big wonder reveal condition | `if pAdjacentPlot.isRevealed(iTeam, False): return` triggers early exit if second tile already visible, meaning the “first” reveal is when only one tile is visible. | Clarify intent: If intent is to wait until both tiles are revealed, invert the condition. |
| Variable naming clarity | `bFound` vs. `bFirst` differs semantically (found second tile vs. first discoverer) but close in lexical similarity. | Rename to `bSecondTileLocated` and `bIsFirstDiscoverer`. |
| Reliance on `FEATURE_PLATY_` prefix | Hard-coded convention; risks silent exclusion if naming deviates. | Centralize a helper: `def isNaturalWonderType(typeStr)` for maintainability. |
| Single-instance assumption | Placement stops after first feature instance; map variety limited if design intends multiple copies. | Introduce a desired count parameter per wonder (maybe stored in XML or a config list). |
| Random adjacent selection for big wonders | No terrain preference; could place awkwardly (e.g., half water half land if both allowed). | Filter or weight adjacency selection by terrain / aesthetic rules. |

## 5. Data & API References

| Function / Method | Origin | Role |
|-------------------|--------|------|
| `GC.getNumFeatureInfos()` | Civ4 API | Size of `FeatureInfo` array. |
| `GC.getFeatureInfo(iFeature)` | Civ4 API | Access to feature metadata (Type, Description, Button, etc.). |
| `FeatureInfo.getType()` | Civ4 API | XML `Type` string (e.g., `FEATURE_PLATY_AURORA`). |
| `FeatureInfo.getDescription()` | Civ4 API | Localized name. |
| `FeatureInfo.getButton()` | Civ4 API | Icon path for UI. |
| `GC.getMap()` | Civ4 API | Map singleton. |
| `MAP.plots()` | Mod / API helper (iterator) | Iteration over all `CyPlot`s. |
| `MAP.plot(x,y)` | Civ4 API | Get plot or `None` if off-map. |
| `pPlot.getBonusType(-1)` | Civ4 API | Bonus (resource) ID or -1. Parameter -1 means “ignore team restrictions”. |
| `pPlot.canHaveFeature(iFeature)` | Civ4 API | Determines if the terrain/climate allows this feature. |
| `pPlot.getLatitude()` | Civ4 API | Returns plot latitude (0–90). |
| `pPlot.getFeatureType()` | Civ4 API | Current feature ID or -1. |
| `pPlot.setFeatureType(iFeature, 0)` | Civ4 API | Assign feature; second arg is variety/subtype (often 0). |
| `pPlot.isRevealed(iTeam, False)` | Civ4 API | Visibility check. Second arg often “debug reveal”. |
| `CyGame().getSorenRandNum(n, desc)` | Civ4 API | Pseudorandom integer [0, n-1]. |
| `GC.getGame()` | Civ4 API | Game state object. |
| `GAME.getGameSpeedType()` | Civ4 API | Enumerated game speed. |
| `GC.getGameSpeedInfo(type).getSpeedPercent()` | Civ4 API | Speed scaling percentage. |
| `GAME.GetWorldBuilderMode()` | Civ4 API | Checks if WorldBuilder is active. |
| `CyGlobalContext().getTeam(iTeam)` | Civ4 API | Team object. |
| `CyTeam.isNPC()` | C2C extension / core | Whether team is non-playable (barbarian/minor). |
| `CyTeam.isHasMet(otherTeam)` | Civ4 API | Diplomacy contact check. |
| `GC.getMAX_PC_TEAMS()` | Civ4 API | Max playable teams constant. |
| `GC.getMAX_PC_PLAYERS()` | Civ4 API | Max playable players. |
| `GC.getPlayer(iPlayer)` | Civ4 API | Player object. |
| `CyPlayerX.changeGold(iGold)` | Civ4 API | Adjusts player treasury. |
| `CyPopupInfo()` | Civ4 API | UI popup descriptor. |
| `popupInfo.setButtonPopupType(ButtonPopupTypes.BUTTONPOPUP_PYTHON_SCREEN)` | Civ4 API | Configures popup type. |
| `popupInfo.setData1 / setData3` | Civ4 API | Generic data payload to be interpreted by screen logic. |
| `popupInfo.setText("showWonderMovie")` | Mod convention | Instruction that a Python screen handler interprets to show multimedia. |
| `popupInfo.addPopup(playerID)` | Civ4 API | Displays popup to player. |
| `CyTranslator().getText(key, tuple)` | Localization API | Fetches localized text. |
| `CvUtil.sendMessage(text, playerID, `...`)` | Utility | Sends a styled message to player UI. |
| `ColorTypes(44)` | Civ4 API | Color enumeration index; mapped via XML ColorVals. |

## 6. Game Design Considerations

| Design Element | Impact |
|----------------|--------|
| First Discovery Reward | Encourages exploration; early scouting strategically valuable. |
| Scaled Gold | Maintains pacing balance across different game speeds. |
| Latitude Restriction | Adds geographic authenticity (e.g., Aurora only near poles). |
| Big Wonders Multi-Tile | Visually differentiates major formations (e.g., Great Barrier Reef). |
| Non-Stacking with Bonuses | Prevents excessive tile yield stacking (balance). |
| Random Single Instance | Keeps each playthrough unique but may reduce wonder density on huge maps. |
| Notification System | Reinforces accomplishment and informs geopolitics (met/unmet teams). |

## 7. Edge Cases & Robustness

| Scenario | Current Behavior | Risk |
|----------|------------------|------|
| All candidate plots invalid (e.g., map script lacking valid terrain) | `WonderPlot` stays empty → wonder not placed silently. | Player may never see some wonders; no fallback/logging. |
| Aurora on maps without high latitudes (e.g., small equatorial maps) | Never placed. | Might confuse expectation if player reads a civilopedia entry. |
| Big wonder adjacency tile later pillaged/removed (if feature removal allowed) | No persistence logic here; discovery already processed. | If mod later enables destroying wonder tiles, no re-detection. |
| Multiple players reveal simultaneously (simultaneous turns) | First processed call gets `bFirst = True`; others see non-first messages. | Order-dependent; typical for Civ4 Python event queuing. |
| NPC reveals first | Early return; first human team to reveal later still gets reward. | Could be exploited if NPC scouts widely (probably intentional). |
| Replay / WorldBuilder editing | WorldBuilder mode blocks reward. | Prevents abuse. |

## 8. Potential Improvements / Refactors

| Area | Suggestion |
|------|------------|
| Configurability | Externalize wonder rules (latitude ranges, quantity per map size, adjacency radius) to XML or a JSON config. |
| Multi-Instance Support | Allow a per-feature “desired count” scaling with map size. |
| Adjacency Placement Quality | Filter second tile for matching terrain (e.g., both water for reefs). |
| Logging | Add debug prints or log lines for skipped placement reasons when in a debug build. |
| Safer Big Wonder Detection | Store second tile in an explicit variable: `secondTile`. Avoid reused loop variable hazards. |
| Code Readability | Replace `xrange` (Python 2) with a compatibility layer if Python 3 migration is planned (C2C still on Python 2 due to Civ4 embedding). |
| Discovery Condition Clarification | Adjust logic to ensure both tiles are at least partially relevant; rename variables to reduce ambiguity. |
| Performance | Early pre-filter plots by terrain type if certain wonders only fit certain terrains (not implemented here). |

## 9. Line-by-Line Commentary (Condensed)

| Line(s) | Commentary |
|---------|-----------|
| 1–2 | Header comments crediting original Civ4. |
| 4 | Imports the entire Civ4 Python API wrapper namespace. |
| 6 | Instantiate and cache global context. |
| 8 | Begin class definition. |
| 9–12 | Initialize constants: gold reward, big-wonder list, latitude constraints. |
| 14 | Method definition – placing natural wonders. |
| 15–16 | Acquire map & game references. |
| 17–20 | Iterate all feature types; filter by prefix. |
| 21 | Candidate plot list reset per feature. |
| 22–24 | Iterate all plots; skip if bonus present. |
| 26–28 | Initialize suitability flags for this candidate. |
| 31–33 | Adjust parameters for big wonders (bigger radius, require adjacency). |
| 35–48 | Scan neighborhood: conflict avoidance + check adjacency viability for big wonders. |
| 50–52 | Abandon candidate if conflict, no adjacency (for big), or terrain invalid. |
| 54–57 | Latitude checks with for/else idiom. |
| 59 | Append candidate plot if not broken (i.e., passes latitude). |
| 61–62 | Random selection of one candidate at a time until placed or exhausted. |
| 65–78 | Big wonder second tile selection and placement. |
| 80–81 | Place primary feature tile. |
| 82 | Break so only one instance of this feature is placed. |
| 85 | Begin discovery check method. |
| 87–89 | If no feature, abort. |
| 90–92 | Skip NPC teams. |
| 93–94 | Skip if WorldBuilder (sandbox) mode. |
| 96–98 | Confirm wonder feature prefix. |
| 100–110 | For big wonders: find adjacent feature tile; early return if (adjacent tile already revealed). |
| 112–120 | Determine if any other team had visibility first; set `bFirst`. |
| 121–122 | Compute scaled gold if first. |
| 124 | Lazy import of utility module. |
| 125–126 | Translator object and active player ID. |
| 128–137 | Notify non-discovering players (active player only) with contextual message. |
| 138–145 | Popup + message for active discovering player. (Truncation in source snippet at end-of-line.) |
| 146–149 | Award gold to discovering team players; message active discoverer. |

## 10. Gameplay Impact Summary

| Feature | Resulting Player Experience |
|---------|-----------------------------|
| Natural Wonder Placement | Adds unique map flavor and objectives to scout early. |
| First Discovery Gold | Incentivizes early exploration & competition. |
| Multi-Tile Wonders | Provide visual prominence; can change local tile yields (defined elsewhere in Feature XML). |
| Latitude Constraint (Aurora) | Encourages polar exploration; gives strategic reason to venture into tundra/ice. |
| Discovery Messages & Movie | Enhances immersion & feedback loop. |
| Team-Based Reward | Cooperative benefit in team games (all members of discovering team gain gold). |

## 11. External Dependencies / Related Systems (Inferred)

Though not shown here, the following components interact conceptually:

| System | Interaction |
|--------|-------------|
| Feature XML (`CIV4FeatureInfos.xml`) | Defines `FEATURE_PLATY_*` entries: art, yields, movement, health/happiness modifiers, etc. |
| Text XML (`CIV4GameText_*.xml`) | Supplies strings for `TXT_KEY_*` used in messaging. |
| Event Manager (`CvEventManager.py`) | Likely calls `NaturalWonders().checkReveal(...)` when units reveal plots or at end-of-turn visibility updates. |
| Popup Handling Python Screens | The string `"showWonderMovie"` triggers a custom screen (probably in a mod Python interface file) to show a cinematic or information panel. |
| Color Values (`CIV4ColorVals.xml`) | Resolves `ColorTypes(44)`. |
| Game Speed XML | Provides `SpeedPercent` scaling data used in gold calculation. |

## 12. Known / Potential Bugs & Their Risks

| Issue | Example | Severity |
|-------|---------|---------|
| `pAdjacentPlot` reused after adjacency scan | If big wonder improperly placed or data inconsistent, might reference non-wonder tile for reveal logic. | Low (assuming correct placement), but fragile. |
| Early return logic for big wonder reveal ambiguous | Could cause some players to miss intended “both tiles revealed” concept. | Medium (design clarity). |
| Only one instance per wonder | Large maps feel underpopulated with natural wonders. | Design limitation rather than a bug. |
| Silent failure on no placement | No feedback in logs if a wonder couldn’t spawn (debugging harder). | Low. |

## 13. Example Walkthrough (Big Wonder: Great Barrier)

1. Map generation calls `placeNaturalWonders()`.
2. Code identifies `FEATURE_PLATY_GREAT_BARRIER` as big wonder.
3. Scans all plots; builds candidate list honoring:
   - No bonus resource.
   - No other natural wonder nearby (radius 3).
   - At least one adjacent valid tile.
4. Randomly selects a candidate center, then randomly picks one adjacent tile; sets both tiles to `FEATURE_PLATY_GREAT_BARRIER`.
5. During gameplay, a player’s unit reveals one of the two tiles:
   - `checkReveal` called.
   - Recognizes feature, marks first discovery (if no other team has seen either tile).
   - Grants scaled gold to discovering team, shows popup & messages.
6. Later revelation of second tile does nothing (early return prevents double processing).

## 14. Security / Stability Considerations

| Aspect | Impact |
|--------|--------|
| Randomness Source | Uses core game RNG (`getSorenRandNum`), ensuring deterministic replays/sync in multiplayer. |
| NPC Exclusion | Prevents unintended race conditions where barbarians “consume” limited rewards. |
| No External I/O | Pure in-memory operations; low risk of runtime failure except for logic edge cases. |

## 15. Migration / Modernization Notes

| Topic | Consideration |
|-------|---------------|
| Python Version | Code uses Python 2 constructs (`xrange`). Civ4’s embedded Python is 2.x; modernization would require engine-level changes. |
| Better Data-Driven Design | Could externalize wonder spawn rules to XML or JSON for modder accessibility. |
| Testing | Unit-test harness could simulate a small map and ensure deterministic placement & discovery awarding. |
| Encapsulation | Consider storing internal helper methods for adjacency, filtering, and gold calculation to reduce monolithic method body size. |

## 16. Comprehensive Summary

`NaturalWonders.py` encapsulates the logic for spawning and detecting special natural feature tiles in Caveman2Cosmos. It identifies candidate plots based on the presence of mod-designated feature types (`FEATURE_PLATY_`), enforces spatial separation, optional latitude constraints, and ensures multi‑tile wonders claim two adjacent tiles. Discovery events trigger a structured reward and communication cascade: validating discoverer eligibility, awarding scaled gold, notifying other players contextually, and invoking a UI multimedia popup. The implementation is functional but intentionally minimalistic, leaving several enhancements (multi-instance placement, improved adjacency validation, error logging, clearer big-wonder discovery logic) open for future refinement. Despite minor fragilities (variable reuse, adjacency logic semantics), it effectively introduces an exploration-driven reward mechanic consistent with Civilization’s gameplay ethos and extends immersion by integrating natural wonders as notable strategic & atmospheric map landmarks.

