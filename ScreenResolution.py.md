# Caveman2Cosmos / Assets/Python/DataStorage/ScreenResolution.py  
Commit: 450677670cf01194e6176a2aed08815c636c86be  
Blob SHA: 65156e74c45b95fdfa8fc92bec4ad4526f823f53  
Python Dialect: Python 2.x (consistent with Civilization IV modding environment)

---

## 1. High-Level Purpose

`ScreenResolution.py` is a lightweight, centralized, importable module that stores (in process‑wide globals):

- The current game screen resolution (`x`, `y`)
- A dynamically chosen list of font markup tokens (`aFontList`) scaled to the horizontal resolution
- A numeric "font scale tier" (`iFontScale`)

Its role is to:
1. Allow Python UI logic in the Caveman2Cosmos (C2C) mod to access resolution without repeatedly querying the game DLL.
2. Standardize adaptive UI scaling behavior (primarily font selection).
3. Apply sanity constraints (enforce a minimum resolution of 1024×768 for custom overrides).
4. Optionally override resolution early from `CivilizationIV.ini` if a custom debug width/height is present.
5. Perform ancillary validation / correction of certain INI configuration keys specific to C2C:
   - `Era` (forces a C2C era if a non-C2C value is detected)
   - `MainMenuMods` (forces `"Caveman2Cosmos"`)

The module is designed to be *passively* updated by other orchestrating modules (`CvScreensInterface.py` on startup and `CvOptionsScreenCallbackInterface.py` upon resolution changes, as stated in the header comments). Many other UI-related scripts import this module to size or position UI elements.

---

## 2. Execution & Lifecycle Overview

Typical flow during a game session:

1. Game starts → Core Python entry points initialize (e.g., `CvScreensInterface.py`).
2. Resolution is determined by engine / player settings, then written into this module’s globals (`x`, `y`) by external code (not shown here but referenced in comments).
3. Optional early call: `ScreenResolution.init(profile_dir_path)` may be invoked to:
   - Read `CivilizationIV.ini`
   - Possibly set `x`, `y` from `[DEBUG] ScreenWidth / ScreenHeight`
   - Normalize / repair config keys
   - Invoke `calibrate()` to derive `aFontList` and `iFontScale`
4. When the player changes resolution in options → `CvOptionsScreenCallbackInterface.py` triggers an update (per header comment), followed by `calibrate()` to re-fit font tiers.
5. Other UI modules (e.g., `CvDawnOfMan`, `GreatPersonBornDisplay`, `PythonToolTip`) read `ScreenResolution.x` / `.y` / `.aFontList` to compute geometry and styling.

---

## 3. File Contents (Line-by-Line Commentary)

Original content with semantic explanation:

| Line(s) | Code | Explanation |
|---------|------|-------------|
| 1–4 | Header comments | Documents intent: storage of resolution; modules responsible for setting/updating it; notes performance (avoid DLL asks). |
| 6 | `x = 0` | Global horizontal resolution placeholder (uninitialized sentinel). |
| 7 | `y = 0` | Global vertical resolution placeholder. |
| 8 | `aFontList = ["<font=4b>", ..., "<font=1>"]` | Default font markup tokens (Civ4 UI uses <font=…> tags, `b` suffix = bold). Ordered from largest/boldest to smaller. This default corresponds to mid-tier scaling before calibration. |
| 9 | `iFontScale = 2` | Initial scale tier (arbitrary default pending calibration). |
| 11 | `def init(dir):` | Public initializer to optionally set resolution & correct INI keys. Argument `dir` is expected to be a directory path containing `CivilizationIV.ini`. |
| 12 | `global x, y` | Declares that this function mutates the module-level globals. |
| 13 | `print "ScreenResolution.init..."` | Logs invocation and intent (classic Python 2 print statement). |
| 14 | `import ConfigParser` | Imports Python 2 standard library module for INI parsing (lazy import localized here; NOT a project-specific file). |
| 15 | `path = dir + "\CivilizationIV.ini"` | Concatenates directory + filename using a backslash. (Potential portability issue: no `os.path.join`; relies on Windows path semantics.) |
| 16–17 | Instantiate and read config | Builds a `ConfigParser` instance and reads the INI file into memory. No error handling—assumes file exists and sections are present. |
| 18 | Comment | Clarifies the next block validates the era. |
| 19 | `szEra = Config.get("GAME", "Era")` | Reads `[GAME] Era` value. Assumes section and key exist (would raise `NoSectionError` or `NoOptionError` otherwise). |
| 20–24 | Era validation | If the first 3 chars are not `"C2C"`, force `Era = C2C_ERA_PREHISTORIC` and overwrite INI file in binary write (`'wb'`). Ensures baseline era belongs to the C2C namespace. |
| 26 | Comment | Introduces main menu mod validation. |
| 27 | `szMainMenuMods = Config.get("GAME", "MainMenuMods")` | Retrieves current main menu mod string. |
| 28–33 | Validation & correction | If not `"Caveman2Cosmos"`, logs and rewrites with corrected value. (Same file open/write pattern.) |
| 35 | `#Config.sections()` | A commented-out debug probe possibly used earlier to inspect sections. |
| 36–37 | Read `[DEBUG] ScreenWidth / ScreenHeight` | Pulls raw strings from INI. Assumes existence of a `[DEBUG]` section. |
| 38 | `if X0.isdigit() and Y0.isdigit():` | Validates numeric-only (no sign or decimal). Rejects non-numeric custom entries. |
| 39–40 | `X0 = int(X0); Y0 = int(Y0)` | Conversion to integers. |
| 41 | `if X0 > 0 and Y0 > 0:` | Guards against zero/negative. |
| 42–45 | Minimum enforcement | Hard floors: width < 1024 → 1024; height < 768 → 768. These are common Civ4 safe minimums to avoid layout breakage. |
| 46–47 | Assign to globals | Commit sanitized values into `x`, `y`. |
| 48 | Print final resolution | Logs final override. |
| 49 | `calibrate()` | Calls local function to adapt fonts to the new resolution. |
| 50 | `return` | Exits early after successful calibration. |
| 51 | Fallback log | If the custom values were invalid or absent, logs that profile-based value (from `profileName.pfl`, part of Civ4 profile system) will be used. Note: In this fallback path, `x` and `y` remain 0 until some other part of the system assigns them. |
| 53 | `def calibrate():` | Secondary public function to recompute font scaling artifacts based on current `x`. |
| 54 | `global aFontList, iFontScale` | Declares mutation of font configuration globals. |
| 55–61 | If `x > 1700` branch | Large resolution path. Nested branch: if `x > 2500`, treat as ultra-high resolution: repeat larger bold sizes more often and raise `iFontScale = 3`; else keep original large font list (`iFontScale = 2`). |
| 63–65 | `elif x > 1400` | Mid-high resolution: selects a list starting at `<font=3b>` down to `<font=0b>` (introducing `<font=0>` tier). Sets `iFontScale = 1`. |
| 66–68 | Else (≤1400) | Low / standard resolution path: starts at `<font=2b>` descending to repeated `<font=0>` for tail indices. Sets `iFontScale = 0`. |

---

## 4. Global Data Structures

| Name | Type | Responsibility | Mutation Points |
|------|------|----------------|-----------------|
| `x` | int | Current horizontal resolution in pixels | Set in `init()` if INI override valid; otherwise expected to be set externally; used read-only by consumers. |
| `y` | int | Current vertical resolution in pixels | Same as `x`. |
| `aFontList` | list(str) | Ordered palette of font markup tokens for UI element sizing, indexing convention used elsewhere (e.g., tooltips) | Recomputed in `calibrate()` based on `x`. |
| `iFontScale` | int | Abstract scale tier (0–3) representing width class | Recomputed in `calibrate()`. |

The ordering of `aFontList` is intentionally consistent: larger/bolder entries first, decreasing down the list. Different consumers pick indices appropriate to their needs (e.g., PythonToolTip uses `aFontList[5]` as a default).

---

## 5. INI File Interactions

Target file: `CivilizationIV.ini`

Sections and keys accessed:

| Section | Keys Used | Behavior |
|---------|-----------|----------|
| `[GAME]` | `Era`, `MainMenuMods` | Validated and force-set if they deviate from expected C2C values. |
| `[DEBUG]` | `ScreenWidth`, `ScreenHeight` | Optional custom resolution override (must be positive digits). |

Observations / Edge Cases:
- No exception handling: missing sections or keys would raise at runtime.
- File path assembly is naive (`dir + "\CivilizationIV.ini"`), so if `dir` already ends with a slash, it still works on Windows but is stylistically brittle.
- Multiple writes: The file may be rewritten twice (once for Era, once for MainMenuMods) if both invalid—inefficient but acceptable for infrequent init.
- File writes open in binary mode `'wb'` (Python 2 habit)—OK since ConfigParser writes text ASCII; cross-platform newline handling is not a concern here (Civ4 Windows baseline).

---

## 6. Font Scaling Strategy

Resolution thresholds (using only width `x`):

| Condition | Assigned `aFontList` (index → value) | `iFontScale` | Rationale |
|-----------|---------------------------------------|--------------|-----------|
| `x > 2500` | `["<font=4b>", "<font=4b>", "<font=4b>", "<font=4>", "<font=3b>", "<font=3>", "<font=2b>", "<font=2>"]` | 3 | Ultra-wide displays – repeat largest tiers for more granularity. |
| `1700 < x ≤ 2500` | `["<font=4b>", "<font=4>", "<font=3b>", "<font=3>", "<font=2b>", "<font=2>", "<font=1b>", "<font=1>"]` | 2 | High resolution – broad font set with distinct descending steps. |
| `1400 < x ≤ 1700` | `["<font=3b>", "<font=3>", "<font=2b>", "<font=2>", "<font=1b>", "<font=1>", "<font=0b>", "<font=0b>"]` | 1 | Mid resolution – introduce `<font=0>` tier; compress top range. |
| `x ≤ 1400` | `["<font=2b>", "<font=2>", "<font=1b>", "<font=1>", "<font=0b>", "<font=0>", "<font=0>", "<font=0>"]` | 0 | Low / legacy – ensure readability without overflow. |

Notably, vertical resolution (`y`) is NOT used for scaling decisions here, though some consuming screens (e.g., `EventTriggerScreen`) adapt layout components using both `xRes` and `yRes`.

---

## 7. Known Consumers (Within Provided Context)

Below are Python modules observed (in the same commit) that explicitly import and use `ScreenResolution` (sampled from code search results; additional modules may also import it):

| Consumer File | Import Form | Usage |
|---------------|-------------|-------|
| `Assets/Python/Screens/Forgetful.py` | `import ScreenResolution` | Reads `x`, `y` into instance fields (`self.xRes`, `self.yRes`) for dynamic UI width/height and list layout decisions. |
| `Assets/Python/Screens/EventTriggerScreen.py` | `import ScreenResolution` | Determines list counts (`self.nLists`), font choice (`szFont`, `szFontEdge`), and panel geometry based on `xRes`, `yRes`. |
| `Assets/Python/Screens/SimpleScreens/GameFontScreen.py` | `import ScreenResolution` | Sets overall screen and table dimensions centered in current resolution. |
| `Assets/Python/Screens/CvDotMapOverlayScreen.py` | `import ScreenResolution` (inside `drawWidget`) | Computes spacing (`dx`, `dy`) for color selector based on `yRes`. |
| `Assets/Python/Screens/SimpleScreens/TimeKeeper.py` | `import ScreenResolution` | Uses `xRes`, `yRes` to size a multi-column timing table for game speeds and eras. |
| `Assets/Python/Sparth/GreatPersonBornDisplay.py` | `import ScreenResolution as SR` | Centers and sizes Great Person popup UI horizontally (`xRes/2`). |
| `Assets/Python/Screens/CvDawnOfMan.py` | `import ScreenResolution as SR` | Lays out the "Dawn of Man" introductory screen panels using `xRes`, `yRes`. |
| `Assets/Python/Contrib/PythonToolTip.py` | `import ScreenResolution as SR` | Uses `SR.x`, `SR.y` to keep tooltips on-screen and pulls `SR.aFontList[5]` as a default font; resolution informs boundary clamping logic. |

Implication: These modules *assume* that by the time they are invoked, `ScreenResolution.x` and `ScreenResolution.y` hold the active resolution. If they are still `0`, UI layout may misplace elements (e.g., centering at `0/2` → 0). Therefore, correct initialization ordering is critical.

---

## 8. Referenced but Not Shown Providers

The header comments name modules responsible for populating or updating this data:

| Referenced File | Implied Role |
|-----------------|--------------|
| `CvScreensInterface.py` | Initial population of `x`, `y` at game launch (likely querying `CyGInterfaceScreen().getXResolution()` / `getYResolution()` or engine API). |
| `CvOptionsScreenCallbackInterface.py` | Updates globals when the player changes screen resolution in options (triggering re-layout). |

While not displayed here, these modules must perform assignments like:
```python
import ScreenResolution
ScreenResolution.x = new_width
ScreenResolution.y = new_height
ScreenResolution.calibrate()
```
to maintain consistency.

---

## 9. Interaction With Tooltip System

`PythonToolTip.py` leverages:

- `SR.aFontList[5]` as a default font size tier (index-dependent assumption).
- `SR.x` and `SR.y` for clamping tooltip position and determining screen boundaries.

Because `aFontList` contents change structurally with resolution, indices chosen by consuming code must remain meaningful across all `calibrate()` outcomes. The list length is consistently 8 entries; semantic meaning (e.g., which index corresponds to a medium font) is intentionally preserved.

---

## 10. Potential Risks and Edge Cases

| Category | Issue | Impact | Mitigation Suggestion |
|----------|-------|--------|-----------------------|
| Initialization ordering | If consumers import before `x`, `y` are set | UI geometry may be miscomputed (e.g., off-center) | Ensure early call or assignment in core startup modules before screen instantiation. |
| Missing INI sections | Accessing `[GAME]` or `[DEBUG]` keys without existence handling | Runtime exceptions halting init | Wrap `Config.get` calls in try/except; provide fallbacks. |
| Non-digit resolution values | Fails silently to fallback path | Custom resolution ignored | Add logging when rejection occurs. |
| Only width used for font scaling | Ultra-wide but short displays may still enlarge fonts too much | Layout overflow vertically | Consider incorporating `y` threshold. |
| Hard-coded thresholds | Evolutions in UI art assets might need dynamic scaling | Inflexibility | Externalize thresholds into constants/config. |
| Multiple writes to INI | Minor I/O inefficiency | Negligible but unnecessary | Batch changes and write once. |
| Path concatenation | Lack of `os.path.join` | Potential path errors on non-Windows environments (rare for Civ4) | Use `os.path.join(dir, "CivilizationIV.ini")`. |
| Global state | Unsynchronized mutation if future threading added | Race conditions | Civ4 Python is effectively single-threaded; acceptable. |

---

## 11. Extension / Refactor Opportunities

1. Introduce a `set_resolution(width, height, calibrate=True)` helper to centralize side effects.
2. Add a function `get_font(size_index)` returning validated font markup or a fallback.
3. Apply lazy calibration only when `x` changes bucket threshold (avoid redundant reassignments).
4. Migrate font strategy to a data-driven table keyed by width ranges to improve clarity.

---

## 12. Conceptual Model (Data & Control Flow)

```
CivilizationIV.ini
   |
   | (init(dir)) parse + sanitize
   v
 ScreenResolution.x,y  <----  CvScreensInterface.py (engine-provided resolution)
   |                               ^
   | (calibrate) recompute          |
   v                                |
 ScreenResolution.aFontList, iFontScale
   |
   +--> PythonToolTip (font selection)
   +--> GreatPersonBornDisplay (panel centering)
   +--> EventTriggerScreen (list counts, font choice)
   +--> TimeKeeper (table width)
   +--> DotMapOverlayScreen (color panel spacing)
   +--> DawnOfMan screen (layout geometry)
   +--> (other UI modules)
```

---

## 13. Practical Example of External Update (Hypothetical)

When resolution changes via options:

```python
# In CvOptionsScreenCallbackInterface.py (hypothetical snippet)
import ScreenResolution
def onResolutionChanged(newW, newH):
    ScreenResolution.x = newW
    ScreenResolution.y = newH
    ScreenResolution.calibrate()
    # Optionally broadcast a custom event (e.g., "ResolutionChanged") that listeners use to redraw
```

This aligns with `CvDotMapOverlayScreen` registering:
```python
self.eventManager.addEventHandler("ResolutionChanged", self.drawWidget)
```
so its widget is redrawn using updated `ScreenResolution.y`.

---

## 14. Semantic Role of `iFontScale`

While not used inside this file beyond assignment, `iFontScale` serves as a coarse qualitative descriptor of resolution class. Potential uses in other scripts (not shown here) could include:
- Conditional logic (e.g., show/hide extra columns).
- Picking resource icon densities.
- Adjusting padding values.

Even if currently underutilized, it abstracts the width tier, allowing future code to avoid re-encoding numeric width thresholds.

---

## 15. Limitations of This Trace

The analysis is based on the visible code for the specified commit and the subset of referencing files identified in the explored context. Additional files in the repository may also import and use `ScreenResolution`; the partial search surface implies there could be further consumers (e.g., other screens, advisors, overlays). Nevertheless, all behaviors explicitly present in the provided file and directly observed importers have been documented in detail here.

---

## 16. Summary

`ScreenResolution.py` is a foundational, low-complexity state container centralizing resolution-dependent UI parameters for the Caveman2Cosmos mod. Its design trades robustness (no error handling, global mutation) for simplicity and performance in a controlled runtime (Civ4’s Python host). The module influences a broad swath of UI layout logic by standardizing resolution reporting and adaptive font scaling. Its correctness hinges on external orchestrators to populate `x` and `y` early and to invoke `calibrate()` after any change.

---

## 17. Quick Reference Cheat Sheet

| Action | Function / Variable |
|--------|---------------------|
| Override resolution from INI (if valid) | `init(dir)` |
| Recompute font tiers after width change | `calibrate()` |
| Current width / height | `x`, `y` |
| Ordered fonts (largest → smallest) | `aFontList` |
| Width tier classification | `iFontScale` |
| Min enforced resolution | 1024×768 |

