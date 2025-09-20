# Caveman2Cosmos – `Assets/Python/Utilities/DebugUtils.py`
(Comprehensive, exhaustive, line‐by‐line style functional and architectural analysis)

---

## 1. File Identity

- **Path:** `Assets/Python/Utilities/DebugUtils.py`
- **Role:** Centralized Python-side debug & cheat utility hub for the Caveman2Cosmos (C2C) Civilization IV BTS mod.
- **Primary Responsibilities:**
  - Maintain a Python‑only toggleable debug flag (`bDebugMode`) independent of the game engine’s native (DLL) debug mode.
  - Provide helper functions to manipulate map/game state for testing (place units, distribute bonuses/improvements, reset moves).
  - Define multiple popup (UI) initializers and their corresponding “apply” handlers for cheat/debug tooling (effects viewer, wonder movies, tech/gold grant, city editor, object/unit placer).
  - Offer a mass unit deployment utility (`putOneOfEveryUnit`) for verification / balancing / visual inspection.
  - Supply a unified function (`isAnyDebugMode`) for other modules to conditionally reveal debug UI components.

This file is *purely auxiliary*—no core turn logic—but it meaningfully affects gameplay when activated, especially in debugging or cheat scenarios.

---

## 2. Integration Context

Referenced in the Python project definition:

```xml
<Compile Include="Utilities\DebugUtils.py" />
```

Other modules (sampled from search results) import or indirectly rely on `DebugUtils`:

| File (Path) | How It Uses DebugUtils |
|-------------|------------------------|
| `Assets/Python/CvEventManager.py` | Keyboard shortcuts trigger `DebugUtils.toggleDebugMode()` and various init* functions (tech cheat, wonder movie, effect viewer, mass unit spawn). |
| `Assets/Python/Utilities/HandleInputUtil.py` | Reads `DebugUtils.bDebugMode` to decide whether to print detailed input diagnostics. |
| `Assets/Python/BUG/BugEventManager.py` | Imports (likely for unified debug flag access). |
| `Assets/Python/BUG/Tabs/RevDCMOptionsTab.py` | Uses `DebugUtils.isAnyDebugMode()` to conditionally display configuration controls. |
| `Assets/Python/Screens/Advisors/CvCivicsScreen.py` | Uses `isAnyDebugMode()` to show a debug dropdown (player selection). |
| `Assets/Python/Screens/CvVictoryScreen.py` | Uses `isAnyDebugMode()` to add a debug civ selection dropdown. |
| `Assets/Python/Contrib/ParallelMapsInput.py` | Uses global python debug mode (`DebugUtils.bDebugMode`) to widen map switching access. |
| `Assets/Python/Screens/CvMainInterface.py` | Reads `DebugUtils.bDebugMode` during interface initialization to sync Python debug state with UI. |

This demonstrates the file’s **cross-cutting concern**: enabling or gating optional debug UI features across many screens.

---

## 3. Imports (Mandatory Enumeration)

```python
from CvPythonExtensions import *
```

- **Associated “file”:** This is not a standard `.py` file in the repository. `CvPythonExtensions` is a compiled Python extension module provided by Civilization IV’s SDK (a DLL / shared library exposed to Python).  
- **Objects Used From It (as inferred from calls):**  
  - `CyGlobalContext`, `CyInterface`, `CyPopup`, `CyPopupInfo`, `CyEngine`, `CyArtFileMgr`
  - Enums / constants: `EventContextTypes`, `PopupStates`, `UnitAITypes`, `DirectionTypes`, `DomainTypes`, `ButtonPopupTypes`
  - Many `GC.getXInfo()` families like `getBuildingInfo`, `getProjectInfo`, `getUnitInfo`, `getTechInfo`, etc.  
  These are game engine API surfaces enabling Python scripts to manipulate internal game state.

No other direct imports appear at top-level in this file. (Inline imports occur in other files invoking DebugUtils methods, but none inside `DebugUtils.py` itself.)

---

## 4. Global State

```python
GC = CyGlobalContext()
bDebugMode = False
```

- `GC`: A cached handle to the global context for performance (avoids repeated instantiation). This gives access to all static and dynamic game data.
- `bDebugMode`: Python-only boolean flag. Independent of (but often used alongside) the DLL/game debug flag (`GC.getGame().isDebugMode()`).

---

## 5. Debug Mode Distinctions

| Mode | Variable / Call | Origin | Effect Scope |
|------|-----------------|--------|--------------|
| Python Debug Mode | `bDebugMode` | This file | Controls supplemental Python/UI-level debug tools (e.g., dropdowns on screens). |
| DLL/Game Debug Mode | `GC.getGame().isDebugMode()` and toggled via `GAME.toggleDebugMode()` (seen in `CvEventManager` with Shift+Z) | Core game engine | Enables low-level map reveal, engine diagnostics, etc. |
| Compound Check | `isAnyDebugMode()` returns `bDebugMode or GC.getGame().isDebugMode()` | Provided here | Lets UI render debug components if either domain is active. |

---

## 6. Top-Level Helper Functions

### 6.1 `toggleDebugMode()`

```python
def toggleDebugMode():
    global bDebugMode
    bDebugMode = not bDebugMode
    CyInterface().addImmediateMessage("Python Debug Mode: %s" % bDebugMode, "AS2D_ERROR")
```

- Flips Python debug state.
- Emits an immediate UI message with audio tag `"AS2D_ERROR"`.
- Called by keyboard chord: `Ctrl+Shift+Alt+D` (in `CvEventManager.py`).
- Also triggers UI side-effect: `CvScreensInterface.mainInterface.pythonDebugToggle(...)` (external call after toggle).

### 6.2 `isAnyDebugMode()`

```python
def isAnyDebugMode():
    return bDebugMode or GC.getGame().isDebugMode()
```

- Single unifying predicate widely used in screens (Victory, Civics, Revolution options, etc.).

---

## 7. Class `DebugUtils`

### 7.1 Constructor

```python
class DebugUtils:
    def __init__(self):
        self.iLastUnitPicker = -1
```

- Tracks last unit (or object) selected in the unit picker popup to prepopulate subsequent openings for user convenience.

### 7.2 `resetUnitMovement(self)`

```python
for iPlayer in xrange(GC.getMAX_PLAYERS()):
    for CyUnit in GC.getPlayer(iPlayer).units():
        CyUnit.setMoves(0)
```

- Iterates all players (including dead/minor—no filtering) and all their units.
- Sets remaining movement points to zero.
- Potential debug use: freeze all unit movement to reproduce tactical states, test AI logic, or ensure deterministic start for debugging.
- Edge: Could inadvertently include barbarian, minor, or unused slot players; no guard against invalid or uninitialized players (assumes engine returns a valid object even if not alive).

### 7.3 `allBonuses(self)`

```python
iNBonuses = GC.getNumBonusInfos()
map = GC.getMap()
if iNBonuses < map.getGridWidth() * map.getGridHeight():
    for x in xrange(map.getGridWidth()):
        for y in xrange((iNBonuses / map.getGridWidth()) + 1):
            map.plot(x,y).setBonusType((x + y * map.getGridWidth()) % iNBonuses)
```

- Fills a rectangular region (covering enough rows to place each bonus at least once) with a repeating pattern of every resource (bonus) type.
- Condition ensures map has more plots than resource types; otherwise does nothing (prevents division artifacts or over-saturation).
- Spatial indexing cycles bonuses via modular arithmetic.
- Debug purpose: Quickly visualize all resource art assets, test spawn graphics, ensure no missing icons.

### 7.4 `allImprovements(self)`

Analogous to `allBonuses`, but for improvements:

```python
iNImprovements = GC.getNumImprovementInfos()
...
map.plot(x,y).setImprovementType((x + y * map.getGridWidth()) % iNImprovements)
```

- Tests improvement rendering and layering (roads, farms, etc.).
- Same caveat and logic structure.

### 7.5 Popup / Event Utilities (ID 1050): `initUnitPicker(self, px, py)`

Key UI construction:

1. Acquire plot `(px,py)`.
2. Create `CyPopup` with explicit ID `1050` and `EVENTCONTEXT_ALL`.
3. Set size/position.
4. Store coordinates in `userData`.
5. Populate first pulldown with alive players, ordering the plot owner first (or active player fallback).
6. Create a list box containing:
   - “Nothing” sentinel (`iNumUnits + 1`)
   - Optional last selection preinserted (if still relevant)
   - “City” sentinel (`iNumUnits`)
   - Every unit in alphabetical order (sorted list of `(description, unitID)` tuples).
7. Create an edit box initialized to `"1"` representing spawn quantity.
8. Launch popup.

Internal State Interaction:
- Uses `self.iLastUnitPicker` to persist selection preference.

Edge Handling:
- If a plot has no owner, uses active player.
- Prevents duplicate listing of owner in player pulldown.

### 7.6 `applyUnitPicker(self, iPlayer, userData, popupReturn)`

- Extracts coordinates from `userData`.
- Retrieves selected player and object ID.
- Distinguishes:
  - `iObject == iNumUnits` → create a city.
  - `iObject < iNumUnits` → treat as unit type index.
  - `iObject == iNumUnits + 1` (“Nothing”) → resets `iLastUnitPicker = -1`.
- Spawns requested number (`edit box 0`) of units with:
  ```
  CyPlayer.initUnit(iObject, iX, iY, UnitAITypes.NO_UNITAI, DirectionTypes.NO_DIRECTION)
  ```
- Updates `iLastUnitPicker` with selection for UI recall.

Potential Errors:
- No try/except around converting number of units (`int(...)`). If invalid input, will raise ValueError (unhandled).
- No validation that plot is valid beyond existence check.

---

## 8. Top-Level Popup/Cheat Functions (Outside Class)

These follow a naming pattern: `init<Name>` to build a popup; `apply<Name>` to respond after user choice. This matches Civ4’s Python popup handling conventions—engine routes popup responses by ID to corresponding apply functions (via event manager).

### 8.1 Event 1000 – Effect Viewer

- `initEffectViewer(px, py)`:
  - Popup ID `1000`, context `EVENTCONTEXT_SELF`.
  - Pulldown listing all effect definitions (`GC.getEffectInfo(i).getType()`).
  - Two edit boxes labeled for scale and update rate (placeholders—current code does not read them in `apply`).
- `applyEffectViewer(iPlayer, userData, popupReturn)`:
  - Calls `CyEngine().triggerEffect(selectedEffectID, plot.getPoint())`.
  - Does not apply scale/update edits (unimplemented feature gap).

### 8.2 Event 1001 – Wonder Movie Player

- `initWonderMovie()`:
  - Builds combined pulldown of building wonder movies and project movies.
  - For projects: obtains art def, resolves to movie path via `CyArtFileMgr`.
- `applyWonderMovie(...)`:
  - Creates `CyPopupInfo` specifying `BUTTONPOPUP_PYTHON_SCREEN`.
  - Sets `Data3` = 0 for building, 2 for project (convention for wonder movie screen logic).
  - Calls `addPopup(0)` to schedule playback.

### 8.3 Event 1002 – Tech & Gold Cheat

- `initTechsCheat()`:
  - Pulldown of “All” plus each alive player.
  - An edit box for integer (gold delta).
  - Adds one button per era (each button becomes `era` index on submit).
  - Uses `unichr(8500)` (a decorative glyph) in body string.
- `applyTechCheat(...)`:
  - Interprets pulldown:
    - If it equals `GC.getMAX_PC_PLAYERS()` (likely the “All” sentinel in logic—slight mismatch: code uses `GC.getMAX_PLAYERS()` for add but compares to `GC.getMAX_PC_PLAYERS()` here; potential bug/inconsistency).
  - Parses gold delta; applies to each selected player.
  - Iterates all techs; for those whose `GC.getTechInfo(iTech).getiEra() == era` sets `HasTech` on each player.
  - Uses `setHasTech(iTech)` (no boolean, implying grant and mark as known; depends on signature—C2C may have overridden default wrapper).

Edge Cases / Potential Issues:
- If pulldown “All” inserted with value `GC.getMAX_PLAYERS()` but comparison uses `GC.getMAX_PC_PLAYERS()`, indices may diverge in certain configurations -> “All” selection may not apply.
- Lack of error handling if edit box has non-integer text.

### 8.4 Event 1003 – City Editor

- `initEditCity(px, py)`:
  - Fetches city at plot, obtains owner and ID.
  - Builds a large popup with:
    - City name edit box (group 0).
    - Population delta edit box (group 1).
    - Culture absolute set edit box (group 2) accompanied by current culture in label.
    - Building list:
      - “Nothing” (-1)
      - “All” sentinel (iNumBuildings)
      - Sorted buildings.
    - Pulldown: Add (1), No Change (0), Remove (2).
- `applyEditCity(...)`:
  - Name: If changed, `city.setName(newName, False)`.
  - Population: If non-zero, `changePopulation(delta)`.
  - Culture: If non-zero, `setCulture(owner, value, True)` (absolute set with update).
  - Buildings:
    - If selection is `iNumBuildings` sentinel: iterates up to `iBuilding` (exclusive) toggling all buildings.
    - Otherwise toggles single building with `city.changeHasBuilding(iBuilding, bAdd)`.
  - Sentinel `iNumBuildings + 1` (“Nothing”?) early returns, although this value is never added in init (minor logical leftover—mismatch).

### 8.5 `putOneOfEveryUnit()`

- Enumerates all plots, partitions passable plots into `landPlots` and `waterPlots`.
- Keeps counts and rotating indices for round-robin placement.
- For each unit type (0..`GC.getNumUnitInfos()-1`):
  - Determines its domain:
    - `DOMAIN_SEA` → water if available.
    - `DOMAIN_AIR` → heuristic: attempts to balance placement between land and water based on totals so far.
    - Others (land/mechanical) → land.
  - Spawns unit at selected (x,y).
  - Wraps indices when reaching end of stored plot arrays.
- Use Cases:
  - Visual QA of unit models.
  - Testing performance with maximum diversity.
  - Balancing physical spacing vs domain capacity.
- Edge Cases:
  - If no valid land or water for domain type, unit skipped silently.
  - Air domain balancing logic uses cumulative totals (non-strict; approximate distribution).
  - No yield/ownership/presence handling; may place inside fog or hostile territory.

---

## 9. Global Instance

```python
debugUtils = DebugUtils()
```

- Provides a shared instance for modules that might prefer instance access. However, note that most functions in this file are module-level, and many uses elsewhere access classless functions (e.g., `DebugUtils.initTechsCheat()`), not the instance. The exposed instance is rarely shown in referenced code—thus a partially redundant pattern.

---

## 10. Keyboard Shortcut Integration (From `CvEventManager.py` Excerpt)

Relevant mappings (only those invoking this file’s functions):

| Key Combo | Function Called | Effect |
|-----------|-----------------|--------|
| Ctrl+Shift+Alt+D (Key Up) | `DebugUtils.toggleDebugMode()` | Toggle Python debug mode. |
| Shift+T (while Python debug mode active) | `DebugUtils.initTechsCheat()` | Open Tech & Gold cheat popup. |
| Shift+W | `DebugUtils.initWonderMovie()` | Open wonder movie selector. |
| Shift+E | `DebugUtils.initEffectViewer(px, py)` | Open effect viewer at cursor plot. |
| Ctrl+Shift+Alt+U (iModifiers == 3) | `DebugUtils.putOneOfEveryUnit()` | Mass spawn all unit types across map. |

Other combos (e.g. Shift+Z toggles DLL debug mode) interplay with composite checks using `isAnyDebugMode()` in other UI modules.

---

## 11. Cross-Module Conditional UI

Multiple screens gate debug UI on:

```python
import DebugUtils
if DebugUtils.isAnyDebugMode():
    # add dropdowns / config / player selectors
```

Examples:
- Victory Screen: Adds civilization picker.
- Civics Screen: Adds debug player dropdown.
- RevDCM Tab: Shows Revolution configuration section.
- Main Interface: Debug button toggling (`pythonDebugToggle`).
- Input & Map handlers broaden accessibility (Parallel map switching, raw input tracing) when debug is active.

This modular approach decouples each screen from the game engine debug flag, allowing Python-exclusive toggling for UI/UX diagnostic features without revealing engine-level debug features (like map reveal) if not desired.

---

## 12. External API Calls (Glossary)

| Call / Class | Purpose |
|--------------|---------|
| `CyGlobalContext()` | Root accessor for game definitions (techs, units, buildings) and global game instance. |
| `GC.getGame()` | Returns `CyGame`, used for debug mode queries, players, turns, etc. |
| `GC.getPlayer(i)` | Returns `CyPlayer` interface for player-specific operations (`initUnit`, `changeGold`, etc.). |
| `CyInterface().addImmediateMessage(text, soundTag)` | UI message queue with optional sound. |
| `CyPopup(id, context, ...)` | Creates interactive popup windows. |
| `CyPopup.createPythonPullDown(...)`, `addPullDownString(...)` | UI pulldown creation. |
| `createPythonListBox`, `addListBoxString` | UI list boxes. |
| `createPythonEditBox(default, help, group)` | Editable text field. |
| `CyEngine().triggerEffect(id, point)` | Triggers particle/visual effect at map point. |
| `CyPopupInfo()` / `.addPopup(playerID)` | Lower-level direct popup info injection. |
| `CyArtFileMgr()` | Resolves art definitions to paths (movies, etc.). |
| `UnitAITypes.NO_UNITAI` | Neutral AI role for debug-spawned units. |
| `DirectionTypes.NO_DIRECTION` | Default facing. |
| `DomainTypes.DOMAIN_*` | Domain classification for unit placement. |
| `city.changeHasBuilding(buildingID, bool)` | Toggle building presence. |
| `city.changePopulation(delta)` | Change pop by delta. |
| `city.setCulture(playerID, value, update)` | Absolute culture set. |
| `CyPlayer.initCity(x, y)` | Spawn a new city. |
| `CyPlayer.initUnit(unitType, x, y, unitAI, direction)` | Spawn a unit. |

---

## 13. Data & Control Flow Summary

1. **User triggers keyboard chord** → `CvEventManager` checks modifiers → calls `DebugUtils` function.
2. **Popup initialization** (initX) constructs UI with IDs and user data.
3. **Player input** leads to engine firing popup apply event → event manager routes to corresponding `applyX` function.
4. **Apply function** manipulates game state (units, cities, gold, tech, visuals).
5. **Other screens** query `isAnyDebugMode()` during rendering to overlay debug-specific interface elements.

---

## 14. In-Game Impact

| Functionality | Gameplay Effect |
|---------------|-----------------|
| Unit Picker | Arbitrarily spawns units or cities—bypassing tech/build restrictions. |
| Tech & Gold Cheat | Grants era techs en masse; shifts economic balance. |
| City Editor | Mutates city population, culture, buildings—skewing growth & victory conditions. |
| Effect Viewer | Visual QA only (no direct balance effect). |
| Wonder Movie | Replay cinematics; no mechanical change. |
| Mass Unit Distribution | Stress-tests performance; can overwhelm AI/engine if too many units. |
| Bonus/Improvement Fillers | Alters resource distribution radically; invalid for fair play. |
| Reset Unit Movement | Halts AI/path logic dependent on movement; useful for freeze-framing scenarios. |

All are **cheat/debug only**; not intended for regular gameplay integrity.

---

## 15. Edge Cases & Potential Issues

| Area | Observation / Risk |
|------|--------------------|
| Input Validation | Lack of try/except for edit boxes (except one try in tech cheat for gold). Invalid strings can raise exceptions (e.g. population edit). |
| All vs MAX_PC Players Mismatch | In `initTechsCheat`, "All" pulldown uses `GC.getMAX_PLAYERS()` but comparison in `applyTechCheat` uses `GC.getMAX_PC_PLAYERS()`. Could cause “All” not to match; likely a bug. |
| City Editor Building Sentinel | `applyEditCity` checks `iBuilding == iNumBuildings + 1` which is never populated; dead branch. |
| Performance | `putOneOfEveryUnit` on huge maps with hundreds of unit classes can generate pathing load & AI re-evaluations. |
| Multiplayer OOS | Direct creation of units/cities/techs outside synchronized network events may cause Out-Of-Sync if used improperly in MP. (The code relies on keyboard—usually disabled/unavailable for non-host or controlled usage.) |
| Hardcoded Popup IDs | Assumes uniqueness (1000–1050 range). Collision risk if future tools reuse IDs. |
| Sound Tag | `"AS2D_ERROR"` used for debug toggle; semantically misleading (might suggest failure). |
| Air Unit Placement Heuristic | Attempts balancing by comparing `(iTotalWater + iLand)` vs `(iTotalLand + iWater)`—logic is somewhat opaque; could lead to skewed distribution if counts differ drastically. |
| Negative Culture Handling | City culture edit sets absolute value if non-zero; cannot set to zero explicitly (entering "0" results in no change). Similar for population delta (cannot apply zero). |

---

## 16. Performance Considerations

- Loops scale with:
  - `map.getGridWidth() * map.getGridHeight()` (bonus/improvement scatter).
  - `GC.getNumUnitInfos()` (mass unit creation).
  - Popups: O(n) building or unit lists sorted each time (could be cached).
- Acceptable for debug usage but not optimized (e.g., repeated `map.getGridWidth()` calls inside loops could be locally cached).

---

## 17. Multiplayer / Synchronization

- Civ4 Python modifications can desync MP if not replicated across all clients.
- These utilities are almost certainly intended for single-player or host-only debug:
  - No network messaging wrapper (e.g., no `CyMessageControl().sendModNetMessage()` calls).
  - Calls like `initUnit` and `changeGold` should only be executed in a synchronized code path if used MP; here they are triggered by local hotkeys.

Recommendation: Wrap destructive debug actions with checks for single-player or debug build (`if GAME.isGameMultiPlayer(): return`).

---

## 18. Code Style / Python 2 Idiosyncrasies

| Pattern | Comment |
|---------|---------|
| `xrange` | Python 2 only; would be `range` in Py3 (C2C remains Py2 due to Civ4 engine constraints). |
| Classic `print` statements (in HandleInputUtil) | Python 2; not in this file directly but contextually linked. |
| Integer Division | `(iNBonuses / map.getGridWidth())` relies on truncation; correct in Py2; would need `//` in Py3 migration. |
| Unicode | `unichr(8500)` is Py2 style; Py3 would use `chr`. |
| No docstrings | Purely imperative style, typical for legacy mod Python. |
| Global variable reliance | `bDebugMode` as module global; no encapsulation. |

---

## 19. Potential Refactors / Improvements

| Target | Suggestion | Benefit |
|--------|------------|---------|
| Popup ID Management | Central enum or constants mapping. | Avoid collisions. |
| Input Validation | Wrap `int()` conversions; give user feedback. | Prevent hard crashes. |
| Tech Cheat “All” Logic | Use consistent sentinel (either all `MAX_PLAYERS` or `MAX_PC_PLAYERS`). | Removes selection bug. |
| City Editor Zero Set | Allow explicit zeroing (detect empty vs numeric zero). | More granular control. |
| Distribution Loops | Cache width/height locally; minor micro-optimizations. | Slight speed-up on very large maps. |
| Air Unit Placement | Simplify or document heuristic. | Maintainability. |
| Instance vs Module Functions | Make all utilities either static or move global functions into the class for coherence. | Organizational clarity. |
| Logging | Replace `print` (if added) with a debug logging framework toggled by `bDebugMode`. | Cleaner output control. |
| Reuse Sorting | Cache sorted unit/building lists (they don’t change mid-game). | Popup responsiveness. |

---

## 20. Assets & Audio References

| Identifier | Context |
|------------|---------|
| `"AS2D_ERROR"` | Sound when toggling Python debug mode. |
| `"AS2D_GOODY_MAP"` | Sound when toggling DLL debug mode (seen in `CvEventManager`, not here, but thematically paired). |
| Wonder / Project Movies | Resolved via `CyArtFileMgr().getMovieArtInfo(szArtDef).getPath()`; displayed through a Python screen `showWonderMovie`. |

---

## 21. Security / Cheat Surface

All state mutation methods (adding gold, setting techs, spawning units, editing cities) bypass the normal rule systems and thus constitute a cheat interface. Ensuring these are gated behind debug mode & removed or disabled in competitive contexts is important.

---

## 22. Exhaustive Function & Variable Summary

| Symbol | Type | Description |
|--------|------|-------------|
| `GC` | `CyGlobalContext` | Singleton accessor to game definitions & global state. |
| `bDebugMode` | bool | Python-only debug flag. |
| `toggleDebugMode()` | function | Toggles `bDebugMode`; UI message. |
| `isAnyDebugMode()` | function | Logical OR of Python & engine debug states. |
| `DebugUtils` | class | Container for certain stateful debug utilities. |
| `DebugUtils.iLastUnitPicker` | int | Remembers last selection in unit picker (-1 none). |
| `DebugUtils.resetUnitMovement()` | method | Sets moves=0 for all units. |
| `DebugUtils.allBonuses()` | method | Fills top rows with every resource type. |
| `DebugUtils.allImprovements()` | method | Similar for improvements. |
| `DebugUtils.initUnitPicker(px, py)` | method | Builds unit/city placement popup. |
| `DebugUtils.applyUnitPicker(iPlayer, userData, popupReturn)` | method | Handles placement; spawns units or city. |
| `debugUtils` | instance | Instantiated object of `DebugUtils`. |
| `initEffectViewer(px, py)` | function | Popup ID 1000 listing effects. |
| `applyEffectViewer(...)` | function | Triggers selected effect. |
| `initWonderMovie()` | function | Popup ID 1001 listing wonder/project movies. |
| `applyWonderMovie(...)` | function | Initiates wonder movie playback popup. |
| `initTechsCheat()` | function | Popup ID 1002 for gold & tech era assignment. |
| `applyTechCheat(...)` | function | Executes gold change & grants era techs. |
| `initEditCity(px, py)` | function | Popup ID 1003 to edit a city. |
| `applyEditCity(...)` | function | Applies name/population/culture/building changes. |
| `putOneOfEveryUnit()` | function | Spawns all unit classes across map. |

---

## 23. Behavioral Trace Example (Keyboard to State Change)

1. Player presses `Shift+T`.
2. `CvEventManager` detects `eventType == KeyDown`, modifiers indicate debug + Shift.
3. Verifies `DebugUtils.bDebugMode` true.
4. Calls `DebugUtils.initTechsCheat()`.
5. User selects era and inputs gold.
6. Popup apply event triggers routing to `applyTechCheat`.
7. Gold added; era techs granted; AI recalculations triggered.

---

## 24. Risks & Stability Impact

| Function | Risk Category | Notes |
|----------|---------------|-------|
| Mass Unit Spawn | Performance / Memory | Excess unit creation may slow AI turns, raise memory footprint. |
| Tech Grant | Balance / Progression Skew | Could prematurely enable late-game systems for AI/human. |
| City Editing | Victory Condition Distortion | Culture & population influence domination, cultural victories. |
| Resource Fillers | Map Resource Logic | Breaks normal scarcity; could invalidate economic AI tests unless intentionally isolated. |

---

## 25. Overall Assessment

`DebugUtils.py` is a **central debug/cheat harness**, lightly stateful, intentionally invasive of normal rulesets for the sole purpose of development iteration, QA, balance visualization, and presentation testing. It successfully compartmentalizes auxiliary UI elements through a uniform predicate (`isAnyDebugMode()`), enabling broad but controlled instrumentation across many user interface layers of the Caveman2Cosmos mod. Some minor logical and robustness issues (sentinel mismatches, lack of input validation) exist but are typical in internal tooling.

---

## 26. Suggested Follow-Up Checks

If striving for perfection:
- Audit for additional imports of `DebugUtils` beyond current search (full repo).
- Confirm sentinel consistency for “All Players” in tech cheat.
- Add exception-safe parsing for all edit boxes.
- Document popup ID ranges in a dedicated constants module (future-proofing).
- Optionally add a “dry-run” or logging-only mode.

---

## 27. Quick Reference (Cheat Popups & IDs)

| ID | Init Function | Apply Function | Purpose |
|----|---------------|---------------|---------|
| 1000 | `initEffectViewer` | `applyEffectViewer` | Visual effect trigger. |
| 1001 | `initWonderMovie` | `applyWonderMovie` | Replay wonder/project movie. |
| 1002 | `initTechsCheat` | `applyTechCheat` | Gold + era tech grant. |
| 1003 | `initEditCity` | `applyEditCity` | City property editing. |
| 1050 | `initUnitPicker` | `applyUnitPicker` | Unit/city placement. |

---

## 28. Final Summary

`DebugUtils.py` encapsulates a broad toolkit enabling developers and advanced testers to:
- Rapidly manipulate core game entities (units, cities, techs, resources).
- Visualize asset correctness (effects, movies, improvement/bonus art).
- Introduce deterministic or frozen states (reset movement).
- Expose supplementary screen UI components depending on unified debug status.

Its structured paradigm—`initX` + `applyX`, a central mode flag, and direct engine API usage—mirrors common Civ4 mod debug patterns. Enhancements could refine robustness, but its current implementation fulfills its internal diagnostic mandate effectively.

