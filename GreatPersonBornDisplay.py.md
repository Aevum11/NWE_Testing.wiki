# Caveman2Cosmos: Assets/Python/Sparth/GreatPersonBornDisplay.py

## 1. High-Level Purpose

This Python module implements the event-driven popup screen that appears when a Great Person is born in the single‑player (non-network) game for the active human player in the Caveman2Cosmos (C2C) mod for Civilization IV: Beyond the Sword. It formats and displays:
- A themed background (depending on the Great Person class).
- A portrait (based on the specific historical Great Person generated).
- A block of encyclopedia (Civilopedia-like) descriptive text for that person.

It does **not** alter gameplay mechanics, unit stats, birth logic, or underlying great person generation. Its entire responsibility is **presentation/UI** when the "Great Person Born" event fires.

---

## 2. Context in the Mod Architecture

Caveman2Cosmos extends Civilization IV via Python scripts that receive callbacks from the game DLL (C++ core). The Great Person birth is one such event. This file provides a handler function (`onGreatPersonBorn`) that is invoked (indirectly) via the mod’s event manager system (often in a file like `CvEventManager.py` or a derivative). This screen is alternative / supplemental to stock Firaxis handling.

---

## 3. External Dependencies and Their Sources

The script relies on multiple objects, constants, and managers provided by the Civ4 Python SDK (exposed via `CvPythonExtensions`), plus auxiliary C2C Python modules.

### 3.1 Direct Imports

| Line(s) | Import Statement | Source / File | Purpose |
|---------|------------------|---------------|---------|
| 5 | `from CvPythonExtensions import *` | Core Civ4 Python extension module (C++ exposed) | Brings in Cy* classes (e.g., `CyGlobalContext`, `CyGame`, `CyArtFileMgr`, `CyTranslator`), enums (`PanelStyles`, `WidgetTypes`, `PopupStates`, `ButtonStyles`), etc. |
| 9 | `import CvScreenEnums` | `Assets/Python/CvScreenEnums.py` (standard in Civ4 mods) | Provides enum `GREAT_PEOPLE_SCREEN`. |
| 47 | `import ScreenResolution as SR` | A C2C helper module (likely at `Assets/Python/ScreenResolution.py`) | Supplies current screen resolution attributes, e.g. `SR.x` (width), possibly `SR.y`. |

### 3.2 Indirect / Referenced APIs (All from `CvPythonExtensions`)

- `CyGlobalContext()` → Game-wide data access (XML infos).
- `CyGame()` → Turn/player state, active player, MP flags.
- `CyGInterfaceScreen(name, screenID)` → UI screen object factory.
- `CyArtFileMgr()` → Art definition retrieval (interface/atlas assets).
- `CyTranslator()` → Localization/text resolution for `TXT_KEY_*` tokens.
- `CyUnit` methods:
  - `getNameNoDesc()` → Returns unit instance (personalized) display name.
  - `getUnitType()` → Returns integer ID for the unit’s XML definition.
- `UnitInfo` object methods:
  - `getType()` → Raw XML type string (e.g. `"UNIT_GREAT_ENGINEER"`).
  - `getNumUnitNames()` / `getUnitNames(i)` → Per-instance random name key list (e.g. `"TXT_KEY_GREAT_PERSON_NIKOLA_TESLA"`).
- UI Constants: `PanelStyles`, `WidgetTypes`, `PopupStates`, `ButtonStyles`.
- Potential text formatting embedded in strings: `<color=R,G,B,A>`, `<font=2b>` (Civ engine inline formatting directives).

### 3.3 XML/Asset Dependencies

This script expects the following to exist in the mod’s XML/text/art layers:

| Purpose | Constructed / Looked-Up Key | Likely XML/Text File |
|---------|-----------------------------|----------------------|
| Portrait art | `"ART_DEF_" + sGreat` | `CIV4ArtDefines_Interface.xml` or custom C2C override |
| Background art | Values from `g_GreatPeople` mapping (e.g. `ART_DEF_BACKGROUND_ENGINEER`) | Interface Art Defines |
| Text block (pedia bio) | `"TXT_KEY_" + sGreat + "_PEDIA"` | Text XML such as `CIV4GameText_GreatPeople.xml` or a C2C expansion file |
| (Commented out) Quote | `"TXT_KEY_" + sGreat + "_QUOTE"` | Same text sets |

If a referenced art or text key is missing, the code silently falls back (empty string for art; the text call would return a fallback or possibly assert depending on translator behavior).

---

## 4. Walkthrough: Line-by-Line / Logical Blocks

### 4.1 Header Comment (Lines 1–3)

Metadata identifying the file’s role: “Event Manager component of the Great Person is born Screen” credited to “Sparth”.

### 4.2 Wildcard Import (Line 5)

`from CvPythonExtensions import *`  
Brings a large namespace into the module. This is conventional (though not ideal in strict Python style) for Civ4 mod scripts. Everything like `CyGame`, `CyGlobalContext`, `PanelStyles` becomes directly accessible.

### 4.3 Initialization Function (Lines 8–13)

```
def init():
    import CvScreenEnums
    global g_iScreen
    g_iScreen = CvScreenEnums.GREAT_PEOPLE_SCREEN

init()
```

- Imports `CvScreenEnums` locally (keeps global namespace marginally cleaner).
- Sets a module-global `g_iScreen` equal to the enumeration for the Great People screen ID.  
- Immediately calls `init()` to ensure `g_iScreen` is available before event usage.

Effect: Associates this handler with the proper screen type ID recognized by the game UI manager.

### 4.4 Global Context (Line 16)

`GC = CyGlobalContext()` caches the global context to avoid repeated constructor overhead.

### 4.5 Mapping of Great Person Unit Types to Background Art (Lines 18–30)

Dictionary `g_GreatPeople`:

| Unit Type Key | Background Art Key | Intended Role |
|---------------|--------------------|---------------|
| UNIT_PROPHET | ART_DEF_BACKGROUND_PROPHET | Religious GP |
| UNIT_ARTIST | ART_DEF_BACKGROUND_ARTIST | Cultural GP |
| UNIT_SCIENTIST | ART_DEF_BACKGROUND_SCIENTIST | Scientific GP |
| UNIT_MERCHANT | ART_DEF_BACKGROUND_MERCHANT | Economic GP |
| UNIT_GREAT_ENGINEER | ART_DEF_BACKGROUND_ENGINEER | Production/Engineering GP |
| UNIT_GREAT_GENERAL | ART_DEF_BACKGROUND_GGENERAL (NOTE: double 'G') | Military (land) GP |
| UNIT_GREAT_ADMIRAL | ART_DEF_BACKGROUND_ADMIRAL | Naval GP |
| UNIT_GREAT_HUNTER | ART_DEF_BACKGROUND_HUNTER | (C2C specific) Hunter GP |
| UNIT_GREAT_SPY | ART_DEF_BACKGROUND_SPY | Espionage GP |
| UNIT_GREAT_STATESMAN | ART_DEF_BACKGROUND_STATESMAN | Diplomatic/Political GP |
| UNIT_DOCTOR | ART_DEF_BACKGROUND_DOCTOR | Medical/Healthcare GP |

Observations:
- Potential Typo: `"ART_DEF_BACKGROUND_GGENERAL"` (extra G). If no corresponding art define exists, background will not appear for Great General → fallback blank.
- Extends far beyond vanilla Civ4 (e.g., Hunter, Doctor, Statesman, Admiral in BTS mod context).

### 4.6 Event Handler Definition (Lines 32–112+)

`def onGreatPersonBorn(argsList):`

#### 4.6.1 Argument Unpacking (Line 34)

`CyUnit, iPlayer, CyCity, = argsList`

- `CyUnit`: The newly created unit instance (Great Person).
- `iPlayer`: Player ID (int).
- `CyCity`: City object where born (unused in code).
- Trailing comma is syntactically valid (produces a 3-element unpack ignoring any trailing potential noise).

#### 4.6.2 Multiplayer Guard (Lines 35–36)

```
if CyGame().isNetworkMultiPlayer() or CyGame().isPitbossHost():
    return
```

Reason: Avoid display or conflicting UI spam in MP contexts (synchronization or fairness issues). Only single-player or hotseat (?) scenario continues.

#### 4.6.3 Active Player Check (Lines 38–41)

```
if iPlayer != -1 and iPlayer == CyGame().getActivePlayer():
    if GC.getPlayer(iPlayer).isHumanDisabled():
        return
```

- Ensures event only processed for the active player (prevents other players’ births interfering).
- `isHumanDisabled()` suggests a C2C extension: possibly when human control is temporarily removed (automation / AI assist / observation mode). If disabled, suppress popup.

If player check fails, function silently exits (no else branch).

#### 4.6.4 Retrieve the Great Person Instance Name (Lines 43–45)

`sUnitName = CyUnit.getNameNoDesc()`

- For Great People, units often have individualized names (e.g., "Leonardo da Vinci") based on text keys defined in XML.
- If empty string, abort (defensive guard).

#### 4.6.5 Screen Resolution Import (Lines 46–49)

```
import ScreenResolution as SR
xRes = SR.x
```

- Accesses a helper object/module providing `x` (screen width).  
- Y resolution not used directly; vertical constants are hard-coded.

#### 4.6.6 Layout Constants (Lines 50–75)

Defines geometry for the popup:

| Variable | Meaning | Computation |
|----------|---------|-------------|
| W_MAIN_PANEL / H_MAIN_PANEL | Main container size | 660 × 452 |
| X_MAIN_PANEL | Center horizontally | `xRes/2 - 330` |
| Y_MAIN_PANEL | Fixed top offset | 70 |
| iMarginSpace | Padding | 15 |
| W/H_EXIT, X_EXIT, Y_EXIT | Exit button dimensions/position | Centered horizontally at y=466 |
| W/H_PERSON_PORTRAIT, X/Y_PERSON_PORTRAIT | Portrait rectangle | 220×360 anchored with padding inside main panel |
| W/H_BACKGROUND, X/Y_BACKGROUND | Full background overlay | Same size as main panel |
| X/Y_TEXT_PANEL, W/H_TEXT_PANEL | Text panel next to portrait | Placed to right side |

Intent: A two-column layout with portrait left, descriptive text right.

#### 4.6.7 Extract Unit Type / Info (Lines 77–78)

```
iType = CyUnit.getUnitType()
Info = CyGlobalContext().getUnitInfo(iType)
```

`Info` is a `CvUnitInfo` object giving access to XML-defined properties and name lists.

#### 4.6.8 Identify Specific Great Person Key (Lines 79–85)

```
sGreat = ""
for i in xrange(Info.getNumUnitNames()):
    sName = Info.getUnitNames(i)
    if CyTranslator().getText(sName, ()) == sUnitName:
        sGreat = sName[8:]
        break
else:
    return
```

Mechanism:
1. `Info.getNumUnitNames()` returns count of potential Great Person name keys (e.g. textual keys like `TXT_KEY_GREAT_PERSON_MARIE_CURIE`).
2. Each `sName` is a text tag. Translator resolves localized (display) version; compare to the unit instance's assigned name (`sUnitName`).
3. On match, `sGreat = sName[8:]`. This strips the `"TXT_KEY_"` prefix (length 8) from the text key, leaving e.g. `"GREAT_PERSON_MARIE_CURIE"`.
4. If no match found: `else: return` (the `for/else` construct) cancels popup.

Why slicing? The remaining fragment is reused to dynamically build:
- Art definition key: `"ART_DEF_" + sGreat`
- Text key: `"TXT_KEY_" + sGreat + "_PEDIA"`
- (Commented) `"TXT_KEY_" + sGreat + "_QUOTE"`

Assumption: All keys begin with `TXT_KEY_`. If a different prefix appears, logic breaks.

Edge Case Risk:
- If translator localizes differently (e.g. accented vs unaccented variants) mismatch occurs.
- If indexing `[8:]` applied to shorter strings → would misbehave (not expected in structured data).

#### 4.6.9 Portrait Art Lookup (Lines 87–90)

```
sPortrait = ""
artDef = CyArtFileMgr().getInterfaceArtInfo("ART_DEF_" + sGreat)
if artDef:
    sPortrait = artDef.getPath()
```

Searches interface art for a portrait definition dynamically built from the truncated key. Fallback is empty string if none found -> no portrait displayed.

#### 4.6.10 Background Art Lookup by Unit Class (Lines 91–97)

```
sBack = ""
sType = Info.getType()
if sType in g_GreatPeople:
    sIcon = g_GreatPeople[sType]
    artDef = CyArtFileMgr().getInterfaceArtInfo(sIcon)
    if artDef:
        sBack = artDef.getPath()
```

Separates:
- Specific individual portrait (above) vs.
- Generic class background (here).

If the unit type (e.g., `"UNIT_GREAT_ENGINEER"`) exists in `g_GreatPeople`, retrieve associated background. If the earlier suspected typo for general is real, Great General background may be missing.

#### 4.6.11 (Commented Quote Retrieval) (Line 98)

`#sQuote = CyTranslator().getText("TXT_KEY_" + sGreat + "_QUOTE", ())`

Disabled/commented feature: Could have displayed a flavor quote or motto.

#### 4.6.12 Construct Display Text (Line 99)

```
sText = "<color=136,94,43,255>" + "<font=2b>" + CyTranslator().getText("TXT_KEY_" + sGreat + "_PEDIA", ())
```

- Builds a colorized, font-scaled HTML-like tag string (Civ4 UI parsing).
- Requests the pedia entry (biographical or descriptive text).
- Does **not** close font or color inline; typical Civ UI renderer either auto-closes or expects end-of-string.

Potential styling concern: If reused in contexts expecting balanced tags, may cause formatting bleed—likely acceptable here.

#### 4.6.13 Screen Creation and Display (Lines 101–112+)

```
screen = CyGInterfaceScreen("Great People Screen", g_iScreen)
screen.showScreen(PopupStates.POPUPSTATE_QUEUED, False)
screen.showWindowBackground(False)
screen.addPanel(...)
...
if sBack:
    screen.addDDSGFC("ScreenBackground", sBack, ...)
...
if sPortrait:
    screen.addDDSGFC("GreatPersonPortrait", sPortrait, ...)
screen.addMultilineText("GreatPersonText", sText, ...)
screen.setButtonGFC("Exit", CyTranslator().getText("TXT_KEY_SCREEN_CONTINUE", ()), "", ...)
```

Key Calls:

| API Call | Purpose |
|----------|---------|
| `CyGInterfaceScreen(name, id)` | Obtain screen object bound to a logical ID. |
| `showScreen(PopupStates.POPUPSTATE_QUEUED, False)` | Enqueue display as popup (queued) rather than immediate takeover. |
| `showWindowBackground(False)` | Removes default window background for custom look. |
| `addPanel(id, ... PanelStyles.PANEL_STYLE_MAIN)` | Adds main container surfaces. |
| `addDDSGFC(id, path, x, y, w, h, WidgetTypes.WIDGET_GENERAL, data1, data2)` | Adds static image (DDS) resource. |
| `setStyle("GreatPersonTextPanel", "Panel_TechDiscover_Style")` | Applies style (matching aesthetics of tech discovery panel). |
| `addMultilineText(...)` | Renders formatted multi-line text block; parameters include area, widget type, and flags (the line is truncated in retrieved snippet). |
| `setButtonGFC("Exit", localizedText, "", ...)` | Configures an exit/continue button using a standard button style. `WidgetTypes.WIDGET_CLOSE_SCREEN` ensures the click closes the popup. |

Truncation Notice:
- The retrieved repository snapshot truncates lines 111–112 (ends with `..., 1,[...]` and `...STANDARD[...]`). The full argument list for these functions in typical Civ4 mod code usually includes justification flags (`0`/`1`), maybe font override or boolean for scrollbars, etc.  
  Example (educated reconstruction – NOT guaranteed identical):
  ```
  screen.addMultilineText(
      "GreatPersonText", sText,
      X_TEXT_PANEL + iMarginSpace, Y_TEXT_PANEL,
      W_TEXT_PANEL - iMarginSpace, H_TEXT_PANEL - iMarginSpace,
      WidgetTypes.WIDGET_GENERAL, -1, -1, 1<<0
  )
  ```
  But since actual trailing parameters are not visible, we must mark this as speculative.

Implications:
- Missing parameters might influence alignment, tooltips, or interaction scope.

Exit Button:
- Uses `TXT_KEY_SCREEN_CONTINUE` (a stock localized token like “Continue”).
- `WidgetTypes.WIDGET_CLOSE_SCREEN` triggers default close behavior.

#### 4.6.14 Function End

No explicit return at bottom; implicit `None`.

---

## 5. Runtime Flow Summary

1. Great Person Born event fires → event manager calls `onGreatPersonBorn(argsList)`.
2. Early dismissal if multiplayer or not the active player or human disabled.
3. Extract the unique displayed name of the unit instance.
4. Figure out which predefined text key produced that name by scanning `UnitInfo` name list.
5. Derive base key fragment (`sGreat`) by stripping `TXT_KEY_`.
6. Build:
   - Portrait art key: `"ART_DEF_" + sGreat`.
   - Background art key via unit type → dictionary.
   - Encyclopedia text key: `"TXT_KEY_" + sGreat + "_PEDIA"`.
7. Prepare geometry depending on screen width.
8. Assemble UI:
   - Main panel
   - Optional background
   - Styled text panel
   - Portrait (if art found)
   - Multiline biography text
   - Exit button
9. Display queued popup.

No gameplay state is mutated.

---

## 6. Effects on the Game

| Dimension | Effect |
|-----------|--------|
| Gameplay Rules | None |
| Player Feedback | Provides informative & thematic recognition of Great Person birth. |
| Immersion | Adds custom backgrounds per GP class + personalized portrait. |
| Performance | Minimal; executes only on births (rare). Single art file lookups and localized text retrieval. |
| Multiplayer | Disabled to prevent UI or sync disruptions. |
| Mod Extensibility | New Great Person classes or art can be supported by updating `g_GreatPeople` and supplying matching art/text assets. |

---

## 7. Edge Cases and Potential Issues

| Category | Issue | Impact | Mitigation |
|----------|-------|--------|-----------|
| Art Key Typo | `ART_DEF_BACKGROUND_GGENERAL` may not exist (typo vs expected `..._GGENERAL` vs `..._GENERAL`). | Missing background for Great General. | Correct dictionary key if mismatched. |
| Text Key Assumption | Strips exactly 8 chars (`"TXT_KEY_"`). | Breaks if naming convention changes. | Use safer replace/prefix test. |
| Missing Pedia Text | If `"TXT_KEY_<fragment>_PEDIA"` absent, translator may show placeholder or empty. | Blank/ugly popup. | Add fallback string. |
| Missing Portrait Art | `sPortrait` remains empty. | Portrait area blank; still functional. | Supply default silhouette. |
| Truncated Code (Repo Snapshot) | Uncertainty in full parameters for `addMultilineText` & `setButtonGFC`. | Hard to audit alignment or behavior fully. | Inspect full file in repo HEAD (not truncated viewer) or local clone. |
| Localization Mismatch | Display name vs translator match fails due to encoding differences. | Popup suppressed entirely. | Normalize or store key on assignment when name chosen. |
| No Close Shortcut Mentioned | Only exit button provided; maybe ESC also works (engine default). | Minor UX detail. | Add instructions or keyboard binding. |

---

## 8. Possible Improvements

1. **Robust Key Handling**  
   Replace `sName[8:]` with:
   ```python
   PREFIX = "TXT_KEY_"
   if sName.startswith(PREFIX):
       sGreat = sName[len(PREFIX):]
   ```
2. **Graceful Fallbacks**  
   Provide default art/text if missing:
   ```python
   if not sPortrait:
       sPortrait = DEFAULT_PORTRAIT_PATH
   ```
3. **Multiplayer Adaptation (Optional)**  
   Allow a reduced notification (log message) rather than silent return.
4. **Error Logging**  
   Log when expected art keys are missing to facilitate asset completeness.
5. **Combine Layout Constants**  
   Encapsulate geometry into a dict or small class for clarity.
6. **Refactor Magic Numbers**  
   Document meaning (e.g., 660×452 maybe a standard popup dimension).
7. **Add Quote Back**  
   Optionally re-enable `sQuote` for richer flavor (with conditional presence).

---

## 9. Data / Control Dependencies Graph (Conceptual)

Event Trigger (C++ DLL)  
→ Python Event Manager dispatches `onGreatPersonBorn(argsList)`  
→ Validity Checks (player, MP)  
→ Unit Name Acquisition (CyUnit)  
→ Name Key Matching (UnitInfo + CyTranslator)  
→ Asset Keys Derived  
  - Portrait (`ART_DEF_` + dynamic fragment)  
  - Background (unit type → dict → art def)  
  - Text (`TXT_KEY_..._PEDIA`)  
→ UI Construction (CyGInterfaceScreen)  
→ Popup Queued (PopupStates)  
→ User presses Exit (WidgetTypes.WIDGET_CLOSE_SCREEN)  
→ Popup closes (engine-level handling)

---

## 10. Security / Stability Considerations

- No file I/O, network, or dynamic code execution: safe within game sandbox.
- Relies on engine-provided APIs (already validated by Civ4 runtime).
- Wildcard import could shadow names, but typical in this environment.
- No user input injection— all strings are curated from XML.

---

## 11. Summary

`GreatPersonBornDisplay.py` is a focused UI module whose sole responsibility is to show a stylized modal popup when a Great Person is generated for the active human player in single-player mode. It dynamically determines which historical figure was instantiated, locates associated art and descriptive text, and presents them in a structured layout. The script is decoupled from the underlying great person mechanics and instead orchestrates resource lookups (art + text) and screen composition using Civ4's Python interface. Small fragilities (string slicing, possible art key typo, truncated repository snapshot) are present but easily rectified. Its presence enhances immersion and flavor for the abundant and expanded set of Great Person classes present in Caveman2Cosmos.

---

## 12. Quick Reference (Key Variables)

| Variable | Role |
|----------|------|
| `g_iScreen` | Screen enum ID for Great People interface. |
| `GC` | Cached global context. |
| `g_GreatPeople` | Map: unit type → background art key. |
| `sGreat` | Derived fragment from GP name text key (without `TXT_KEY_`). |
| `sPortrait` | Portrait art file path. |
| `sBack` | Background art file path. |
| Layout constants | Define geometry of the popup. |
| `sText` | Formatted biography text with color/font tags. |

