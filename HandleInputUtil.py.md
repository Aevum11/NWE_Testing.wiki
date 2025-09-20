# Caveman2Cosmos: `HandleInputUtil.py` – Comprehensive Technical Analysis

## 1. Repository & Mod Context

This analysis pertains to the Civilization IV: Beyond the Sword mod “Caveman2Cosmos” (C2C), a large-scale expansion mod. Python in Civ4 is used for UI logic, event handling, and dynamic gameplay adjustments. `HandleInputUtil.py` sits in:

```
Assets/Python/Utilities/HandleInputUtil.py
```

Its role is strictly diagnostic: it is a developer utility to introspect and print low‑level input event structures passed into screen and interface `handleInput()` methods. It does not directly modify gameplay state; instead, it aids modders in understanding what the UI layer is receiving from the engine.

---

## 2. File Purpose (High-Level Summary)

`HandleInputUtil.py` provides a single externally useful function:

- `debugInput(inputClass)`:  
  When debugging is enabled (controlled externally via `DebugUtils.bDebugMode`), it prints a structured dump of the properties of an incoming `inputClass` object (the Civ4 Python event/input wrapper). This includes:
  - Notification code (event type) with a mapped human-readable string
  - Mouse/UI flag bit pattern with a label (if exactly matched)
  - Modifier key states (Alt, Ctrl, Shift) queried via `InputData`
  - Widget metadata (function name, IDs, button type, option flag)
  - Additional raw data fields attached to the input event

This assists in:
- Reverse engineering unknown UI events
- Tracking what specific user actions produce which notify codes and flags
- Diagnosing misfiring UI code in custom screens

---

## 3. Imported Dependencies and Their Sources

| Imported Symbol | Source File (Path) | Purpose in This File | Notes |
|-----------------|--------------------|----------------------|-------|
| `InputData` | `Assets/Python/EntryPoints/InputData.py` | Access to singleton `instance` for key state queries | Creates a wrapper around `_core.App()` and exposes `getModifierKeys()` |
| `DebugUtils` | (Likely) `Assets/Python/DebugUtils.py` or similar | Provides `bDebugMode` gate | Content not shown here; typical pattern in Civ4 mods includes global debug flags |

### 3.1 `InputData` (Referenced Implementation)

Content retrieved (excerpt reproduced for traceability):

```python
import _core
import _misc

class InputData:
    def __init__(self):
        self.App = App = _core.App()
        App.MainLoop()

    def getModifierKeys(self):
        bAlt = _misc.GetKeyState(307)
        bCtrl = _misc.GetKeyState(308)
        bShift = _misc.GetKeyState(306)
        return [bAlt, bCtrl, bShift]

    def isKeyDown(self, iKey):
        aMap = {
            13: 65,   # A
            16: 68,   # D
            31: 83,   # S
            35: 87,   # W
            100: 317, # Up
            102: 316, # Left
            103: 318, # Right
            105: 319, # Down
        }
        if iKey in aMap:
            iKey = aMap[iKey]
            return _misc.GetKeyState(iKey)
        print "InputData.isKeyDown() - Warning\n\tUnknown key: %d" %iKey
        return "Unknown"

instance = InputData()
```

Key observations:
- Initializes an application loop (`_core.App().MainLoop()`), strongly suggesting a wxWidgets or similar GUI binding environment functioning alongside (or piggybacking on) Civ4’s main loop for key state polling.
- Provides real-time key modifier states via `_misc.GetKeyState`.
- The `instance` singleton is created at import time; `HandleInputUtil` uses it immediately.

### 3.2 `DebugUtils`

Although its body is not shown, standard Civ4 mod patterns indicate:
- It declares global flags such as `bDebugMode`, `bLogUnits`, etc.
- `bDebugMode` is a boolean controlling whether verbose printouts occur (to `PythonDbg.log` in Civ4’s logs directory).

---

## 4. Full Source Under Analysis (Annotated)

```python
# Utility for input debugging.
import InputData              # Imports the module that sets up key state interrogation
inData = InputData.instance   # Grabs the singleton InputData instance for modifier state polling
import DebugUtils             # Imports a module providing debug flags (uses bDebugMode)

NOTIFY_CODES = {              # Mapping of engine/UI notify (event) codes -> human labels
    0 : "Click",
    1 : "Double Click",
    2 : "Focus",
    3 : "Unfocus",
    4 : "Mouse Enter",
    5 : "Mouse Leave",
    6 : "Character",
    7 : "Scroll Up",
    8 : "Scroll Down",
    9 : "New Horizontal Stop",
    10: "New Vertical Stop",
    11: "List Select",
    12: "Mouse Move / Flyout Item Selected",
    14: "Mouse Wheel Up",
    15: "Mouse Wheel Down",
    16: "Key Down",
    17: "Key Up",
    18: "Link Execute",
    19: "Movie Done",
    20: "Slider New Stop",
    21: "Table Header Select"
}
MOUSE_FLAGS = {               # Mapping of SINGLE uiFlags values -> label (not a bitwise decode)
    1        : "MOUSE_LBUTTON",
    2        : "MOUSE_RBUTTON",
    4        : "MOUSE_SHIFT",
    8        : "MOUSE_CONTROL",
    16       : "MOUSE_MBUTTON",
    32       : "MOUSE_XBUTTON1",
    64       : "MOUSE_XBUTTON2",
    4096     : "MOUSE_MOUSEMOVE",
    8192     : "MOUSE_LBUTTONDOWN",
    16384    : "MOUSE_LBUTTONUP",
    32768    : "MOUSE_LBUTTONDBLCLK",
    65536    : "MOUSE_RBUTTONDOWN",
    131072   : "MOUSE_RBUTTONUP",
    262144   : "MOUSE_RBUTTONDBLCLK",
    524288   : "MOUSE_MBUTTONDOWN",
    1048576  : "MOUSE_MBUTTONUP",
    2097152  : "MOUSE_MBUTTONDBLCLK",
    8388608  : "MOUSE_XBUTTONDOWN",
    8986624  : "MOUSE_CLICKED",
    16777216 : "MOUSE_XBUTTONUP",
    17973248 : "MOUSE_RELEASED",
    33554432 : "MOUSE_XBUTTONDBLCLK",
    35946496 : "MOUSE_DBLCLICKED",
    67108864 : "MOUSE_MOUSEWHEELUP",
    134217728: "MOUSE_MOUSEWHEELDOWN"
}
def debugInput(inputClass):
    if not DebugUtils.bDebugMode: return
    # InputClass does not contain reliable information
    bAlt, bCtrl, bShift = inData.getModifierKeys()
    # ------------------------------------------------
    iNotifyCode = inputClass.eNotifyCode
    iFlag       = inputClass.uiFlags
    print "\n#############handleInput############"
    print "ePythonFileEnum = %d"                  %inputClass.ePythonFileEnum
    print "eNotifyCode = %d\t\t%s"                %(iNotifyCode, NOTIFY_CODES.get(iNotifyCode, "Unknown"))
    print "uiFlags = %d\t\t%s"                    %(iFlag, MOUSE_FLAGS.get(iFlag, "UNKNOWN"))
    print "bAlt = %s\nbCtrl = %s\nbShift = %s\n"  %(bAlt, bCtrl, bShift)
    print "WidgetName = %s"                      %inputClass.szFunctionName
    print "iItemID = %d"                         %inputClass.iItemID
    print "iData  = %d\niData1 = %d\niData2 = %d" %(inputClass.iData, inputClass.iData1, inputClass.iData2)
    print "iButtonType = %d"                     %inputClass.iButtonType
    print "bOption = %s"                         %str(inputClass.bOption == 1)
    print "#############handleInput############\n"
```

---

## 5. Detailed Component Breakdown

### 5.1 Module-Level Globals

1. `inData = InputData.instance`  
   - Captures the already-instantiated singleton. Since `InputData` starts an internal application loop (`App.MainLoop()`), importing this utility implicitly assumes that subsystem is already safe to access.

2. `NOTIFY_CODES`  
   - A dictionary mapping integer event types (“notify codes”) to strings. These correspond to Civ4 GUI/CvScreen event enumeration values (some extended for mod use).
   - Not exhaustive: missing index 13 (gap), which may be unused or reserved.

3. `MOUSE_FLAGS`  
   - Appears to treat each `uiFlags` value as a discrete enumerated state rather than a bitmask decomposition.  
   - Some values (e.g. `8986624`, `17973248`, `35946496`) are composite results (likely bitwise OR of states), given their non-power-of-two magnitudes.  
   - The util only performs a direct dictionary lookup; it does not bit-decompose unrecognized composite flags. If a flag combination not explicitly listed occurs, it prints `UNKNOWN`.

### 5.2 `debugInput(inputClass)` Function

| Aspect | Description |
|--------|-------------|
| Entry Condition | Returns immediately if `DebugUtils.bDebugMode` is `False`. This keeps performance overhead negligible in release play. |
| Modifier Extraction | Calls `inData.getModifierKeys()` which internally queries `_misc.GetKeyState` for keycodes (Alt=307, Ctrl=308, Shift=306). Returns list `[bAlt, bCtrl, bShift]`. |
| Event Field Extraction | Reads `inputClass.eNotifyCode` and `inputClass.uiFlags` into locals for repeated use. |
| Output Formatting | Prints a visually delimited block with labeled properties. |
| Data Fields Dumped | `ePythonFileEnum`, `eNotifyCode`, `uiFlags`, modifier keys, `szFunctionName` (widget name / callback), `iItemID`, `iData`, `iData1`, `iData2`, `iButtonType`, `bOption`. |
| Boolean Handling | `bOption` is converted to Python boolean via comparison (`inputClass.bOption == 1`) and then stringified. |
| Unknown Handling | Uses `.get(..., "Unknown")` and `.get(..., "UNKNOWN")` for missing dictionary entries. |

#### 5.2.1 Observations about `inputClass`

While not defined here, in Civ4 Python event patterns `inputClass` is typically an instance passed to `handleInput` of screens (e.g. Domestic Advisor, City Screen overlays) and wraps data from the C++ interface layer (`CyInputClass` or similar). Common attributes:
- `eNotifyCode` – enumerates event type (mouse click, focus, scroll, key event, etc.)
- `uiFlags` – bitmask or enumerated constant(s) describing mouse buttons / wheel movement
- `szFunctionName` – logical widget or callback name
- `iItemID`, `iData`, `iData1`, `iData2` – contextual numeric parameters (e.g., unit IDs, plot coordinates, city IDs, list indices)
- `iButtonType` – classification of widget type (often relates to `WidgetTypes` or custom enumerations)
- `bOption` – often a small flag indicating toggled state or custom boolean parameter
- `ePythonFileEnum` – indicates which Python subsystem or file enumeration constant is associated (useful for dispatching)

---

## 6. Runtime Behavior and Developer Workflow

1. A UI screen or overlay (Python module implementing `handleInput(self, inputClass)`) calls:
   ```python
   from Utilities.HandleInputUtil import debugInput
   def handleInput(self, inputClass):
       debugInput(inputClass)
       # existing logic...
   ```
2. If `DebugUtils.bDebugMode` is enabled, a block similar to:

   ```
   #############handleInput############
   ePythonFileEnum = 42
   eNotifyCode = 0        Click
   uiFlags = 8192         MOUSE_LBUTTONDOWN
   bAlt = 0
   bCtrl = 0
   bShift = 1

   WidgetName = CityScreenProduction
   iItemID = 17
   iData  = 103
   iData1 = 9
   iData2 = -1
   iButtonType = 12
   bOption = False
   #############handleInput############
   ```

   appears in `PythonDbg.log` (or console if attached), which the modder uses to correlate precise UI interactions with event fires.

---

## 7. Impact on the Game

| Dimension | Impact |
|-----------|--------|
| Gameplay Logic | None directly (read-only introspection). |
| Performance | Negligible when `bDebugMode` is False. When True, printing each event can be I/O heavy; frequent mouse move events (if added) could degrade responsiveness if extended. Current code only prints when explicitly called by developer. |
| Stability | Safe; relies on attribute presence—if an attribute is missing, Python would raise `AttributeError`. Assumes consistent Civ4/C2C input class interface. |
| Mod Development | High value for diagnosing event constants, widget IDs, and verifying modifications to screens. |
| Risk | Potential silent failure if `DebugUtils.bDebugMode` is incorrectly set or if `InputData.instance` initialization has side-effects (GUI loop conflicts). |

---

## 8. Data Mapping Semantics

### 8.1 `NOTIFY_CODES`
These numeric codes are part of the event dispatch semantics:
- Mouse interactions (0,1,4,5,12,14,15)
- Focus transitions (2,3)
- Keyboard input (6 for character, 16 key down, 17 key up)
- Scrolling / list navigation (7,8,11)
- Structural UI interactions (9,10 stops, 20 slider, 21 table headers)
- Media (19 movie done)
- Execution triggers (18 link)

Gap at `13`: intentionally unassigned in this file; modder could extend.

### 8.2 `MOUSE_FLAGS`
Single-value approach (no decomposition). Composite values like:
- `8986624` labeled `MOUSE_CLICKED`
- `17973248` labeled `MOUSE_RELEASED`
- `35946496` labeled `MOUSE_DBLCLICKED`

These likely condense (DOWN|UP) sequences or engine-level synthesized states. Lack of bit disassembly means nuanced combinations (e.g. left button + shift) may not produce human-friendly output unless exactly keyed.

---

## 9. Interaction with `InputData`

`debugInput` only calls `getModifierKeys()`, which:
- Returns raw truthy/falsy values from `_misc.GetKeyState(keycode)`.
- Keycodes (Alt=307, Ctrl=308, Shift=306) indicate a wxWidgets or OS-level abstraction rather than Civ4’s internal scan codes.
- The design ensures real-time accuracy independent of `inputClass` (comment: “InputClass does not contain reliable information”), suggesting the Civ4-provided modifier flags were insufficient or inconsistent, necessitating a parallel polling approach.

---

## 10. Potential Edge Cases

| Edge Case | Discussion |
|-----------|------------|
| Unknown `eNotifyCode` | Printed as “Unknown” – no fallback logic or logging severity. |
| Unknown `uiFlags` | Printed as “UNKNOWN” – composite or bitwise values not enumerated remain opaque. |
| Missing attributes on `inputClass` | Would raise immediate exception; no guard clauses. |
| Modifier retrieval failure | If `_misc.GetKeyState` fails or returns unexpected types, output may mislead. |
| Imported side-effects in `InputData` | Starting an `App.MainLoop()` at import time can be risky if performed more than once or competing with Civ4’s loop. |

---

## 11. Suggested Enhancements (Non-Intrusive)

1. Bitwise decomposition of `uiFlags`:
   ```python
   def decodeFlags(iFlag):
       parts = []
       for bit, name in sorted(MOUSE_FLAGS.items()):
           if bit & (bit - 1) == 0:  # power of two → atomic flag
               if iFlag & bit:
                   parts.append(name)
       return parts or ["<none>"]
   ```
2. Lazy initialization of `InputData.instance` (avoid side effects for modules that import but do not query).
3. Replace print statements with a central debug logger wrapper (ensuring compatibility with Civ4’s logging setup).
4. Extend `NOTIFY_CODES` enumeration with documented missing codes for completeness.
5. Defensive attribute access:
   ```python
   getattr(inputClass, 'eNotifyCode', None)
   ```
6. Add timing stamps to correlate with frame updates.

---

## 12. Probable Call Sites and Traceability

Typical usage patterns in the C2C mod:
- Screen classes in `Assets/Python/Screens/*`
- Advisor or custom UI overlays in `Assets/Python/*Interface*`
- Modder temporarily inserts `debugInput(inputClass)` inside `handleInput` when diagnosing a new widget or a regression.

Trace chain:

User Input (Mouse/Keyboard) → Civ4 Engine → C++ Interface Layer → Python `handleInput(inputClass)` → Developer-added call to `debugInput` → Lookup dictionaries + live modifier poll via `InputData` → Console / log print block.

---

## 13. Security / Safety Considerations

- No dynamic evaluation, file I/O, or external network calls.
- Purely observational; cannot mutate state unless side-effects occur from imported initialization in `InputData`.
- Prints could reveal internal widget naming conventions—acceptable in a modding context.

---

## 14. Performance Considerations

- Printing is synchronous; if spammed (e.g., inserted inside high-frequency events like mouse move with `MOUSE_MOUSEMOVE` if extended), could cause log bloat.
- Currently only prints what it is explicitly asked to print—safe for selective debugging.

---

## 15. Summary of Roles of Each Code Block

| Block | Role |
|-------|------|
| Module doc comment | Declares purpose (“Utility for input debugging.”). |
| Imports | Provide access to modifier polling and debug mode flag. |
| `inData = InputData.instance` | Caches an operational singleton for key state queries. |
| `NOTIFY_CODES` | Human-readable mapping of event types. |
| `MOUSE_FLAGS` | Direct mapping of specific mouse flag integers to labels. |
| `debugInput` function | Conditional debug logger that formats and emits the event snapshot. |

---

## 16. Exhaustive Attribute/Output Mapping Table

| Printed Label | Source Attribute / Value | Meaning |
|---------------|--------------------------|---------|
| ePythonFileEnum | `inputClass.ePythonFileEnum` | Origin or categorization of the input event in Python dispatch system. |
| eNotifyCode | `inputClass.eNotifyCode` + `NOTIFY_CODES[...]` | Type of UI/input event. |
| uiFlags | `inputClass.uiFlags` + `MOUSE_FLAGS[...]` | Mouse or composite event flag representation. |
| bAlt | `inData.getModifierKeys()[0]` | Alt key state at polling moment. |
| bCtrl | `inData.getModifierKeys()[1]` | Ctrl key state. |
| bShift | `inData.getModifierKeys()[2]` | Shift key state. |
| WidgetName | `inputClass.szFunctionName` | Identifying widget/function name used in Python or engine dispatch. |
| iItemID | `inputClass.iItemID` | Specific item identifier (context-sensitive: list index, entity ID). |
| iData | `inputClass.iData` | Supplemental parameter (commonly numeric context). |
| iData1 | `inputClass.iData1` | Supplemental parameter #1. |
| iData2 | `inputClass.iData2` | Supplemental parameter #2. |
| iButtonType | `inputClass.iButtonType` | Code differentiating button class/type (ties into widget taxonomy). |
| bOption | `inputClass.bOption == 1` | Boolean interpretation of an integer option flag. |

---

## 17. Limitations of Current Implementation

- No dynamic expansion for unseen codes.
- Assumes reliability of attribute presence.
- No unit tests or self-check path.
- No handling for Python 3 compatibility (print statements are Python 2 style).
- Composite mouse flags degrade to “UNKNOWN” unless explicitly enumerated.

---

## 18. Practical Modder Usage Example

Insert into a screen:

```python
from Utilities.HandleInputUtil import debugInput

def handleInput(self, inputClass):
    debugInput(inputClass)
    # After inspecting output and identifying event patterns, remove or comment out.
```

Then:
- Open game UI
- Interact with the widget of interest
- Check `PythonDbg.log` for the labeled diagnostic block
- Use `eNotifyCode` + `uiFlags` + widget name to fine‑tune conditional logic

---

## 19. Potential Extension Pattern

To evolve into a more robust tracer:

```python
def debugInputVerbose(inputClass, decode=True):
    if not DebugUtils.bDebugMode: return
    flagsHuman = MOUSE_FLAGS.get(inputClass.uiFlags)
    if decode and flagsHuman is None:
        flagsHuman = "|".join(decodeFlags(inputClass.uiFlags))
    # (Emit enriched structured log or JSON)
```

---

## 20. Concluding Assessment

`HandleInputUtil.py` is a narrowly-scoped, high-leverage debugging aid for UI/input event introspection within the C2C mod. It centralizes display of otherwise opaque engine-driven event metadata. Its design is intentionally minimal: no mutation, only formatted emission. Its effectiveness depends on complementary infrastructure (`DebugUtils` for gating and `InputData` for reliable modifier readings). The file is structurally sound for its purpose but could be improved with bitmask decoding, safer attribute handling, and extensible enumeration maintenance.

