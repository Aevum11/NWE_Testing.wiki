# caveman2cosmos / Assets / Python / Utilities / StackBarUtil.py  
Comprehensive, exhaustive, and meticulous analysis

Commit: ab2022fee24c7f5e89e4d07d85076a682a69d413  
Path: Assets/Python/Utilities/StackBarUtil.py  
Origin: Derived from the BUG Mod (Beyond the Sword Unaltered Gameplay Mod), Copyright (c) 2007‑2008.

Search Note: The code search results available here showed explicit usage in `CvMainInterface.py` and project listing in `Python.pyproj`. Results may be incomplete due to inherent search pagination limits. You can manually explore additional occurrences via:  
[Search: StackBarUtil in caveman2cosmos/Caveman2Cosmos](https://github.com/search?q=repo%3Acaveman2cosmos%2FCaveman2Cosmos+StackBarUtil&type=code)

---

## 1. Purpose of the File

`StackBarUtil.py` defines a lightweight utility class (`StackBarDC`) responsible for drawing tick marks onto progress/stacked bars in the Civilization IV: Beyond the Sword user interface as extended by the Caveman2Cosmos (C2C) mod. Its primary observed in-repository consumer (based on retrieved references) is the technology (research) progress bar (`ResearchBar`) instantiated in `CvMainInterface.py`.

These tick marks visually predict future progress increments (e.g., per-turn research accumulation), helping the player estimate when a bar will complete by showing intermediate projection points.

---

## 2. In‑Game Effect Summary

When used (e.g., for the Research Bar):

- The stacked bar shows:
  - Accumulated current value (beakers already stored).
  - Current turn rate (typically highlighted segment).
  - Remaining empty portion.
- `StackBarDC.drawTickMarks(...)` overlays vertical tick marks at positions representing the cumulative progress after successive future turns at the current rate.
- The player sees a series of short vertical lines along the bar, typically helping to count how many turns remain (each tick ≈ one future turn of accumulation starting from the second future turn).
- This improves UX by turning an abstract bar into a discretized forecast tool.

---

## 3. Import Analysis

### Line: `from CvPythonExtensions import *`

Associated Module: `CvPythonExtensions`  
- This is not a typical pure-Python file in the repository; it is a compiled Python extension module provided by Civilization IV’s SDK / engine (usually exposed via a `.pyd` / binding layer).
- It supplies:
  - Game entity accessors (e.g., `CyArtFileMgr`).
  - Enumerations: `WidgetTypes`, possibly `InfoBarTypes`.
  - Screen interface methods accessible via `screen` objects passed around in UI scripts.

Referenced Names from This Import (direct or indirect):
- `CyArtFileMgr()` (used explicitly)
- `WidgetTypes.WIDGET_GENERAL` (enum)
- In the consuming file (`CvMainInterface.py`), related UI enums: `InfoBarTypes`, `WidgetTypes`, etc., depend on the same import pattern.

No other explicit imports are present in `StackBarUtil.py`.

---

## 4. File Structure and Code Block Breakdown

### 4.1 Header Comment Block
```
## Progress Bar Utilities
##
## Holds the information used to display tick marks on progress bars
## Also draws the tick marks
...
## Author: Ruff_Hi
```
- Documents purpose: visual augmentation of progress bars (stacked bars).
- Attribution to BUG Mod and author `Ruff_Hi` (a known BUG contributor).
- Establishes provenance: This is a modular extraction or adaptation from BUG.

### 4.2 Class Definition: `class StackBarDC:`
A minimal state holder plus a single rendering method. “DC” here likely abbreviates “Draw Context” or “Device Context” (terminology borrowed from UI programming).

#### 4.2.1 Constructor (`__init__`)
Parameters:
- `DC`: A string identifier serving as the widget base name (e.g., `"ResearchBarDC"`). Used later to namespace the underlying draw control and line widgets.
- `x, y`: Upper-left screen coordinates for the bounding rectangle of the drawing area.
- `w, h`: Width and height of the drawable region (in pixels).
- `color`: Game color type index (an integer enumerated via game XML color definitions; e.g., obtained in caller from `GC.getInfoTypeForString("COLOR_RESEARCH_RATE")`).

Internal Assignments:
```python
self.DC = DC
self.x = x
self.y = y
self.w = w
self.h = h
self.color = color
```

Background Resource:
```python
self.BG = CyArtFileMgr().getInterfaceArtInfo("INTERFACE_BUTTON_NULL").getPath()
```
- Retrieves a "null" interface button graphic path, likely a transparent or minimal texture used as a neutral background layer for the rendering surface (prevents artifacts or satisfies engine requirements that a drawable control have a texture).

Precomputed Vertical Coordinates:
```python
self.y1 = 4
self.y2 = 8
self.y3 = self.h - 8
self.y4 = self.h - 4
```
- Defines two short vertical segments (top and bottom) for each tick line.
  - Top segment spans y = 4 → 8 (a 4-pixel tall vertical line starting with a 4-pixel interior margin).
  - Bottom segment spans y = (h - 8) → (h - 4) (mirrored bottom margin).
- This design intentionally leaves the central band of the bar unobstructed (where the fill animation / color gradient shows progress).
- Using fixed offsets rather than scaling against height ensures consistent tick thickness across different bar heights (so long as h ≥ 12). If `h` were too small, these could overlap—assumed safe in C2C UI layout.

#### 4.2.2 Method: `drawTickMarks(self, screen, iCurr, iTotal, iRate)`

Parameter Semantics (inferred from usage context and standard Civ4 patterns):
- `screen`: The active UI screen object (probably from `CyGInterfaceScreen` type).
- `iCurr`: Current accumulated value toward the goal (e.g., beakers already invested in current tech).
- `iTotal`: Total required value (e.g., total beakers needed for the tech).
- `iRate`: Per-turn increase (e.g., beakers per turn at current science rate after modifiers).

Operational Steps (line-by-line logic):

1. `DC = self.DC`
   - Short local alias; improves lookup speed marginally (micro-optimization typical of older Python 2 code).

2. `screen.deleteWidget(DC)`
   - Removes (or resets) the root draw control associated with this identifier if it exists.
   - Important so that redrawing (e.g., each frame or after data change) does not accumulate stale artifacts.
   - Deleting the parent container likely cascades deletion of child line widgets (implementation detail of Civ4 UI system), preventing orphaned tick segments.

3. `if iRate < 1: return`
   - If there is no positive per-turn change, predictive tick marks are meaningless (no future increments).
   - Early exit avoids creating a background control unnecessarily.

4. `w = self.w`
   - Local caching (again micro-optimization).

5. Background draw control:
   ```python
   screen.addDrawControl(DC, self.BG, self.x, self.y, w, self.h, WidgetTypes.WIDGET_GENERAL, 1, 2)
   ```
   - Creates a drawable rectangular panel at the designated coordinates matching bar dimensions.
   - Associates it with a generic widget type; the `1, 2` parameters are typical data fields (often unused here).
   - Serves as a container for subsequent line primitives.

6. Local caching of frequently accessed fields:
   ```python
   color = self.color
   y1 = self.y1; y2 = self.y2; y3 = self.y3; y4 = self.y4
   ```
   - Minimizes attribute lookups in the loop.

7. Loop Initialization:
   ```python
   i = 2
   while i < 514:
   ```
   - Starts at `i = 2` (NOT 1). Interpretation:
     - `i = 1` would mark the end position after the *next* turn; skipping it may reduce clutter or avoid overlap with the fill-rate overlay (the RATE portion of a stacked bar).
     - Beginning at 2 implies the first visible tick corresponds to the end of the *second future turn*.
   - Upper bound: `< 514` → maximum `i = 513`. Hard cap of 512 potential tick increments. Rationale:
     - Performance safeguard.
     - Prevents excessive dense tick spam for extremely long processes (large tech costs or scaled games).
     - Commentary in code: "no progress-bar needs more than that."

8. Per-Iteration Computations:
   ```python
   iProgress = iCurr + i * iRate
   if iProgress >= iTotal: break
   x = w * iProgress / iTotal
   ```
   - Predicts cumulative progress after `i` future turns.
   - Terminates loop when projected progress meets or surpasses total requirement.
   - Horizontal pixel coordinate calculation:
     - `x = (w * iProgress) / iTotal`
     - In Python 2, integer division is used (since all operands are ints). This truncates toward zero.
     - Acceptable because pixel coordinates are screen integers.
     - Minor artifact risk: repeated adjacent ticks may collapse if rounding produces duplicates, especially early in a large-cost progression with small width bars.

9. Drawing Tick Segments:
   ```python
   screen.addLineGFC(DC, DC + str(i), x, y1, x, y2, color)
   screen.addLineGFC(DC, DC + str(-i), x, y3, x, y4, color)
   ```
   - Two vertical mini-lines:
     - Top: from (x, y1) → (x, y2)
     - Bottom: from (x, y3) → (x, y4)
   - Widget identifiers: `DC + str(i)` and `DC + str(-i)` ensure uniqueness (positive vs negative indices).
   - Reason for two separate calls instead of one full-height line:
     - Leaves center visually unobstructed (the dynamic fill area).
     - Aesthetic modular styling consistent with BUG UI layering.

10. `i += 1`
    - Increments iteration.

11. Loop ends either:
    - When predicted completion reached.
    - When tick cap reached (512 ticks).

Result: A predictive grid of turn-based markers enhancing user visualization of time-to-completion.

---

## 5. Relationship to `CvMainInterface.py`

Excerpt (retrieved) shows:
```python
iColor = GC.getInfoTypeForString("COLOR_RESEARCH_RATE")
...
self.researchBarDC = StackBarUtil.StackBarDC("ResearchBarDC", x2, y1, w2, h1, iColor)
```

Context:
- `CvMainInterface.py` creates multiple stacked bars: Great General, Research, Great Person.
- Only the Research Bar (in retrieved snippet) explicitly instantiates a `StackBarDC`.
- The variable `self.researchBarDC` holds the instance for later updating (likely in a per-turn or screen refresh method, such as a function that updates research display when:
  - Current tech progress changes.
  - Science rate changes.
  - Overflow or prerequisites shift effective cost.)

Implication:
- Somewhere else in `CvMainInterface.py` (not shown in retrieved snippet) a call similar to:
  ```python
  self.researchBarDC.drawTickMarks(screen, iCurr, iTotal, iRate)
  ```
  would be expected during an update phase (e.g., `updateTechStrings`, `updateMiscButtons`, or a dedicated research bar update routine). This is standard pattern from BUG mod adaptations.
- If such a call were missing, ticks would never display, so prior BUG lineage suggests it exists.

Great Person and Great General Bars:
- They do not (in shown code) instantiate a `StackBarDC`.
- They could optionally use similar projections (e.g., for Great Person generation) but are not doing so in the provided context. Either:
  - Not desired due to already-present "Turns Left" indicator.
  - Or tick projection considered clutter for those mechanics.

---

## 6. Data & Visual Semantics

| Concept        | Variable / Parameter | Meaning In-Game                                | Visual Outcome                          |
|----------------|----------------------|-----------------------------------------------|-----------------------------------------|
| Current Value  | `iCurr`              | Beakers already accumulated toward the tech   | Fills left portion of bar               |
| Total Cost     | `iTotal`             | Required beakers for completion               | Full bar width normalization denominator|
| Per-Turn Rate  | `iRate`              | Net beakers per turn                          | Determines spacing of ticks             |
| Future Turn n  | Loop index `i`       | Turn n ahead (starting at 2)                  | Tick at projected cumulative endpoint   |
| Color          | `self.color`         | Research rate color (XML-defined)             | Tick line color                         |
| Background     | `self.BG`            | Null art path                                 | Transparent (likely no visible change)  |

---

## 7. Design Choices and Rationale

1. Start at Turn 2 (`i = 2`):
   - Avoids overlap with the immediate "next turn" rate segment (the stacked bar typically already visually distinguishes the next-turn accumulation).
   - Reduces visual noise.

2. Top-and-Bottom Tick Split:
   - Central progress fill remains readable.
   - Style consistent with understated UI overlays.

3. Hard Cap (512):
   - Protection against pathological game states (very slow research on huge map & scaling).
   - Performance: each tick = 2 line widgets → worst case 1024 lines.

4. Integer Pixel Math:
   - Performance > sub-pixel smoothing (engine likely non-floating coordinates anyway).
   - Truncation tolerance acceptable in a predictive guide.

5. Deleting Parent Widget First:
   - Ensures a clean redraw each update cycle.
   - Avoids having to track or manually remove each line widget individually.

---

## 8. Potential Side Effects / Edge Cases

| Scenario | Behavior | Impact |
|----------|----------|--------|
| `iRate = 0` | Early return → no ticks | Correct; no future progress without rate |
| `iCurr >= iTotal` | First loop projection immediately breaks; no ticks | Bar already complete; ticks unnecessary |
| Extremely Large `iTotal` with small `w` | Many early projections map to same pixel | Some ticks visually collapse; acceptable |
| Changing bar size dynamically | Precomputed y1..y4 remain from original height | If resized after construction, tick geometry may misalign (requires re-instantiation or recalculation) |
| Non-research reuse (hypothetical) | Semantics still valid (any linear accumulation) | Could be extended for production, culture, etc. but not shown here |

---

## 9. Extensibility Considerations (Observational – No Modifications Made)

(Provided strictly as analytical tracing of how one might extend; not an instruction to change.)

- Could accept a `firstTick = 1` option to allow inclusion of the immediate next turn.
- Could compute dynamic y offsets proportionally (e.g., percentages of height) for variable bar geometries.
- Could reduce widget count by batching or using a single custom sprite atlas if engine supported it (Civ4 Python API does not).
- Could add a fade or gradient for distant ticks (not supported with current simple line API).

---

## 10. Traceability: Where This Utility is Referenced

Confirmed (from retrieved results):

1. Project Listing:
   - `Assets/Python/Python.pyproj` includes:
     ```
     <Compile Include="Utilities\StackBarUtil.py" />
     ```
     Ensures IDE / project awareness.

2. Main Interface Setup (`CvMainInterface.py`):
   - Instantiation:
     ```python
     self.researchBarDC = StackBarUtil.StackBarDC("ResearchBarDC", x2, y1, w2, h1, iColor)
     ```
   - Surrounding code defines:
     - The actual `ResearchBar` stacked bar widget.
     - The color used for ticks (`COLOR_RESEARCH_RATE`).
   - This binds the utility to the central research progress display.

Unretrieved (but logically implied) references:
- A later update routine calling `self.researchBarDC.drawTickMarks(...)`.
  - Not present in retrieved snippets; existence inferred from function’s purpose.
  - If absent, tick marks would not appear despite instantiation.

---

## 11. Execution Flow (Conceptual Lifecycle)

1. Interface initialization creates the stacked bar and the `StackBarDC` instance.
2. Each time the research display updates (turn roll, slider change, city adjustments):
   - Game recalculates:
     - `iCurr` (current beakers stored).
     - `iRate` (beakers per turn).
     - `iTotal` (cost of current technology—modified by difficulty, prerequisites, game speed).
   - `drawTickMarks` called to:
     - Remove prior tick overlay.
     - Redraw predictive ticks appropriate to new rate or remaining cost.

3. Player observes new tick pattern:
   - Tick count density indicates roughly how many turns remain (ticks stop just before completion).
   - Absence of ticks (no rate) signals stalled progress (e.g., 0% science rate).

---

## 12. Variable & Symbol Inventory

| Symbol | Defined In | Type / Role | Notes |
|--------|------------|-------------|-------|
| `StackBarDC` | StackBarUtil.py | Class | Tick overlay manager |
| `self.DC` | __init__ | str | Base widget identifier |
| `self.x, self.y` | __init__ | int | Top-left position |
| `self.w, self.h` | __init__ | int | Dimensions |
| `self.color` | __init__ | int | Game color ID |
| `self.BG` | __init__ | str (path) | Background art path (null texture) |
| `self.y1..self.y4` | __init__ | int | Top/bottom tick segment bounds |
| `drawTickMarks` | class method | Rendering routine | Regenerates all ticks |
| `CyArtFileMgr` | CvPythonExtensions | Engine API | Retrieves art definitions |
| `screen` | caller-provided | Civ4 UI API object | Provides widget methods |
| `WidgetTypes.WIDGET_GENERAL` | CvPythonExtensions | Enum | Generic widget classification |

Screen Methods Used (all from Civ4 Python UI API):
- `deleteWidget(name)`
- `addDrawControl(name, artPath, x, y, w, h, widgetType, data1, data2)`
- `addLineGFC(parentName, childName, x1, y1, x2, y2, colorType)`

---

## 13. Performance Considerations

- Worst-case tick generation (512) implies 1024 `addLineGFC` calls per refresh; typically far less (research rarely spans that many turns at unchanged rate).
- Early loop `break` keeps runtime proportional to `min(remaining_turns_to_complete, 512)`.
- Attribute and local variable caching reduces overhead in Python 2.7.

---

## 14. Risk / Reliability Assessment

| Aspect | Risk Level | Comment |
|--------|------------|---------|
| Division by zero | Low | `iTotal` assumed > 0 for active research; engine likely enforces |
| Widget name collision | Low | Unique suffix via signed integer string |
| Memory / orphan widgets | Low | Parent deletion presumed cascades removal |
| Visual clutter | Moderate | On very long tech durations many ticks compress; still bounded |
| Rounding bias | Low | Truncation may slightly shift late tick spacing leftwards |

---

## 15. Functional Interpretation of Tick Logic

Let:
- T = total required (iTotal)
- C = current (iCurr)
- R = per turn (iRate)
- Future turn index n (starting at 2) → projected cumulative = C + nR
- Normalized position p = (C + nR)/T
- Pixel x = floor(w * p)

Ticks exist for n in [2, N] where:
- N = max n such that C + nR < T
- And N ≤ 513
Thus tick count = max(0, min( floor((T - 1 - C)/R), 513 ) - 1 ) (conceptual derivation; accounting for skipped n=1).

---

## 16. Observed Constraints and Assumptions

- Assumes bar background or stacked bar itself is already drawn separately (this utility does not fill the progress; only the overlay ticks).
- Assumes consistent coordinate system with origin at screen top-left, y increasing downward.
- Assumes pixel-perfect rendering with no scaling transforms later.

---

## 17. No Missing Information Within Provided Context

All code lines from the file have been individually addressed:
- Header comments: documented.
- Import: classified and external module described.
- Class: purpose and fields analyzed.
- Constructor: field semantics and side effects explained.
- Method: control flow, loop reasoning, rendering explained thoroughly.
- Usage trace: enumerated with retrieved references.


---

## 18. Concise Executive Summary

`StackBarUtil.py` supplies a focused utility (`StackBarDC`) that augments progress bars in the C2C UI—currently evidenced in the research bar—by overlaying predictive tick marks for future per-turn accumulation starting from the second turn forward, capped at 512 increments. It leverages core Civ4 UI APIs (from `CvPythonExtensions`) and intentionally leaves the center of the bar visually clean by drawing only short top and bottom hash marks. This improves player foresight on timing without overcomplicating the underlying stacked bar system inherited from the BUG Mod.

