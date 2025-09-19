# Caveman2Cosmos `CvUtil.py` – Exhaustive Technical Analysis

Repository: `caveman2cosmos/Caveman2Cosmos`  
File: `Assets/Python/CvUtil.py` (commit `450677670cf01194e6176a2aed08815c636c86be`)  
Purpose: Utility helpers that interface Python-side logic with the Civilization IV (Beyond the Sword) game engine as extended by the Caveman2Cosmos mod (and partially influenced by the BUG/BAT/BULL mod architecture).  
Python Version: Python 2.x (evidenced by `unicode` type checks and old-style print statements in related imported module).

---

## Table of Contents
1. Overview
2. Imported Modules and Their Origins
3. Global Engine Handles
4. Event and Screen ID Generators
5. Font / Popup Layout Constants
6. Debug and Error Redirection Classes
7. Custom Exception Hook
8. Combat Message Construction System
   - 8.1. `combatDetailMessageBuilder`
   - 8.2. `combatMessageBuilder`
   - 8.3. Translation Key Patterns
   - 8.4. Data Object Expectations (`cdUnit`)
9. In‑Game Messaging Utilities
   - 9.1. `sendMessage`
   - 9.2. `sendImmediateMessage`
10. Line‑by‑Line Commentary
11. How This File Affects Gameplay
12. Interaction with Other Systems (DLL, XML, UI, BUG Event Model)
13. Potential Edge Cases / Constraints
14. Maintainability / Refactoring Opportunities
15. Security / Stability Considerations
16. Summary

---

## 1. Overview

`CvUtil.py` centralizes lightweight helpers for:
- Allocating unique event/screen IDs.
- Sending localized combat and UI messages to players.
- Wrapping engine debug/error output streams.
- Formatting in-game combat detail breakdowns.
- Potential integration hooks for BUG-style event management (`BugEventManager`).

It does **not** implement game logic itself (no rule changes), but **mediates presentation and diagnostics**, impacting player feedback (combat odds, modifiers) and modder debugging visibility.

---

## 2. Imported Modules and Their Origins

| Import | Source / File | Nature | Purpose |
|--------|---------------|--------|---------|
| `import sys` | Python Standard Library | Pure Python | Used for stderr writing and potential stream redirection. |
| `from CvPythonExtensions import *` | Civilization IV SDK Python extension module (compiled, not a `.py` in repo) | C++ → Python bindings | Provides classes like `CyGlobalContext`, `CyInterface`, `CyPythonMgr`, `CyTranslator`, etc. These wrap engine internals. |
| `import ScreenResolution as SR` | `Assets/Python/DataStorage/ScreenResolution.py` | Python module in repo | Supplies `aFontList` and resolution/calibration state used to prefix messages with appropriate font tags (e.g. `SR.aFontList[5]`). |

### Note on `ScreenResolution.py`
Retrieved snippet (lines 1–66) shows:
- Global screen width/height (`x`, `y`).
- `aFontList` definitions and scaling heuristics in `calibrate()`.
- This mod uses dynamic font selection based on resolution thresholds to keep UI readable.
Search results are limited to a subset; additional code may exist below the truncated section.

### `CvPythonExtensions`
A binary-provided API (part of Civ4 & modded DLL) exposing objects:
- `CyGlobalContext()` → root access to game definitions, players, teams, maps.
- `CyInterface()` → UI operations (messages, panels).
- `CyTranslator()` → localizes keys from XML text resources under `Assets/XML/Text/`.
- `CyPythonMgr()` → Python environment + message routing (debug, error).

---

## 3. Global Engine Handles

Declared once for re-use (performance + convenience):

```python
GC = CyGlobalContext()
CyIF = CyInterface()
TRNSLTR = CyTranslator()
```

Their roles:
- `GC`: Access to players (`GC.getPlayer(iPlayer)`), game settings, enumerations.
- `CyIF`: UI-layer operations – adding popup messages, combat log entries, immediate alerts.
- `TRNSLTR`: Resolves text keys like `"TXT_KEY_COMBAT_MESSAGE_*"` to localized strings (with formatting tuple parameters).

---

## 4. Event and Screen ID Generators

Two monotonically increasing counters:

```python
g_nextEventID = 9999
def getNewEventID(): ...
```

Intent:
- Provide unique integer IDs for custom events (designed to integrate with BUG’s `BugEventManager.beginEvent(id)`).
- Starts at 9999 to avoid collision with engine-reserved event enumerations (typically lower).

```python
BUG_FIRST_SCREEN = 1000
g_nextScreenID = BUG_FIRST_SCREEN
def getNewScreenID(): ...
```

Purpose:
- Creates IDs for dynamically generated UI screens (custom panels/dialogs).
- Avoids hardcoding and potential overlap with existing mod screens.

---

## 5. Font / Popup Layout Constants

```python
FONT_CENTER_JUSTIFY = 1<<2  # 0b100 = 4
FONT_RIGHT_JUSTIFY  = 1<<1  # 0b010 = 2
FONT_LEFT_JUSTIFY   = 1<<0  # 0b001 = 1
```

Bit flags likely used by engine popup APIs for alignment. These are defined but **not used directly** inside this file; they likely serve other modules after importing `CvUtil`.

---

## 6. Debug and Error Redirection Classes

### `RedirectDebug`
```python
class RedirectDebug:
    def __init__(self):
        self.m_PythonMgr = CyPythonMgr()
    def write(self, stuff):
        if isinstance(stuff, unicode):
            self.m_PythonMgr.debugMsgWide(stuff)
        else:
            self.m_PythonMgr.debugMsg(stuff)
```

### `RedirectError`
Similar pattern but uses `errorMsgWide` / `errorMsg`.

#### Purpose
- Provide file-like `write()` interface so code can do:
  ```python
  sys.stdout = CvUtil.RedirectDebug()
  sys.stderr = CvUtil.RedirectError()
  ```
  (Assignment not shown here but commonly done during initialization in Civ4 modding.)
- Distinguishes `unicode` vs `str` (Python 2) to ensure engine receives correct encoding channels (wide-character vs narrow).

#### Effect In-Game
- Messages appear in the in-game Python debug panels/log output (if enabled) or external log files like `PythonDbg.log`.
- Facilitates debugging complex mod scripts without external console.

---

## 7. Custom Exception Hook

```python
def myExceptHook(type, value, tb):
    import traceback
    lines = traceback.format_exception(type, value, tb)
    sys.stderr.write("\n".join(lines))
```

Intended to be assigned to `sys.excepthook` externally:
```python
sys.excepthook = CvUtil.myExceptHook
```

Improves visibility of uncaught exceptions by pushing formatted stack traces through the (possibly redirected) `stderr`, which if already replaced by `RedirectError`, routes into Civ4’s error display/logging.

---

## 8. Combat Message Construction System

Two layered functions emit detailed context of a combat event.

### 8.1. `combatDetailMessageBuilder(cdUnit, ePlayer, iChange)`
Iterates through a long list of potential modifier attributes on `cdUnit`. For each non-zero attribute:
1. Builds a localized string using `TRNSLTR.getText(KEY, (value * iChange,))`
2. Sends it via `CyIF.addCombatMessage(ePlayer, msg)`

`iChange` is either `1` or `-1` to invert sign when generating messages from the perspective of attacker vs defender (e.g., attack modifiers negative from defender viewpoint).

Attributes referenced (in strict order):
- `iExtraCombatPercent`
- `iAnimalCombatModifierTA`
- `iAIAnimalCombatModifierTA`
- `iAnimalCombatModifierAA`
- `iAIAnimalCombatModifierAA`
- `iBarbarianCombatModifierTB`
- `iAIBarbarianCombatModifierTB`
- `iBarbarianCombatModifierAB`
- `iAIBarbarianCombatModifierAB`
- `iPlotDefenseModifier`
- `iFortifyModifier`
- `iCityDefenseModifier`
- `iHillsAttackModifier`
- `iHillsDefenseModifier`
- `iFeatureAttackModifier`
- `iFeatureDefenseModifier`
- `iTerrainAttackModifier`
- `iTerrainDefenseModifier`
- `iCityAttackModifier`
- `iDomainDefenseModifier`
- `iCityBarbarianDefenseModifier`
- `iDefenseModifier`
- `iAttackModifier`
- `iCombatModifierT`
- `iCombatModifierA`
- `iDomainModifierA`
- `iDomainModifierT`
- `iAnimalCombatModifierA`
- `iAnimalCombatModifierT`
- `iRiverAttackModifier`
- `iAmphibAttackModifier`

#### Naming Hypotheses (Contextual)
- `A` vs `T` suffixes might stand for Attacker / Target or Active / Targeted classification (common in earlier BUG-influenced message code).
- Distinctions like `AIAnimalCombatModifier` reflect AI vs human modifier scaling or debug-specific breakdown.
- Domain modifiers likely relate to land/sea/air domain class cross-interactions.
- Barbarian and Animal splits are core to C2C’s expanded early-game ecosystem.

### 8.2. `combatMessageBuilder(cdAttacker, cdDefender, iCombatOdds)`
Builds and sends:
1. A header describing the units involved and their current combat strength (combat strength scaled by dividing underlying integer by 100.0, since internal values are often represented as hundredths to preserve precision).
2. A second message describing odds: `iCombatOdds` appears to be in tenths of percent (i.e., `iCombatOdds / 10.0` → yields a float like `67.3%`).
3. Calls `combatDetailMessageBuilder` four times:
   - For attacker perspective to attacker owner (`iChange = -1`)
   - For defender perspective to attacker owner (`+1`)
   - For attacker perspective to defender owner (`-1`)
   - For defender perspective to defender owner (`+1`)
   
This double perspective ensures both players see localized, perspective-adjusted breakdowns.

### 8.3. Translation Key Patterns
All text keys follow the prefix `"TXT_KEY_COMBAT_MESSAGE_*"`. These appear in the XML text files (likely in `Assets/XML/Text/CombatMessages.xml` or a merged file). The text system substitutes formatted percent or numeric values. If keys are missing, messages may appear as their raw keys, signaling text file desync.

### 8.4. Data Object Expectations (`cdUnit`)
Not defined here; must be a "combat detail" struct/class supplied by the DLL or constructed elsewhere (common pattern: a Python wrapper produced by a C++ call when combat preview or resolution occurs). Access is purely attribute-based (duck typing) – missing attributes would raise `AttributeError`, hence the upstream code guarantees full population.

---

## 9. In‑Game Messaging Utilities

### 9.1. `sendMessage(...)`

Signature:
```python
def sendMessage(
    szTxt,
    iPlayer=None,
    iTime=16,
    szIcon=None,
    eColor=-1,
    iMapX=-1,
    iMapY=-1,
    bOffArrow=False,
    bOnArrow=False,
    eMsgType=0,
    szSound=None,
    bForce=True
)
```

Behavior:
1. Ignores empty `szTxt`.
2. If `iPlayer` is `None`, substitutes the active player (`GC.getGame().getActivePlayer()`).
3. Aborts if `iPlayer == -1` (no valid player).
4. If the player is in AI AutoPlay (C2C supports "auto play" sequences), it suppresses visual clutter by nullifying icon, coordinates, and forcing parameters:
   - Sets: `szIcon = None`, `iMapX = iMapY = iTime = -1`, `bForce = False`, `bOffArrow = bOnArrow = False`
   - This prevents message queue from filling during AI-run segments.
5. Sends via:
   ```python
   CyIF.addMessage(
       iPlayer, bForce, iTime,
       SR.aFontList[5] + szTxt, szSound, eMsgType,
       szIcon, eColor, iMapX, iMapY, bOffArrow, bOnArrow
   )
   ```
   `SR.aFontList[5]` selects an appropriate font tag based on calibrated resolution (index 5 in default list is a medium-normal font).

### 9.2. `sendImmediateMessage(szTxt, szSound=None)`
Uses `CyIF.addImmediateMessage` (skips timed queue). Prepends the same font tag. Good for high-priority items (warnings, confirmations). No position, icon, or map context is passed.

---

## 10. Line‑by‑Line Commentary

(Line numbers from retrieved file)

| Lines | Commentary |
|-------|------------|
| 1–3 | File header comments – minimal; no metadata. |
| 4 | Imports `sys` for stderr writing and potential stream reassignment. |
| 6–7 | Wildcard import from engine extension. Grants access to all Civ4 Python API classes (style typical in legacy Civ4 mod code despite namespace pollution). |
| 8 | Imports `ScreenResolution` module as `SR` from `Assets/Python/DataStorage/ScreenResolution.py`. Used to retrieve `aFontList`. |
| 11–13 | Instantiate core engine service objects: global context, interface, translator. |
| 15–26 | Event ID generator initialization and function. Maintains and increments `g_nextEventID`. Docstring hints at possible relocation (`CvEventManager.py`). |
| 28–35 | Screen ID base constant, counter, and generator. Mirrors event ID logic for UI screen tracking. |
| 37–40 | Bit flags for font justification. Not consumed within this file but exported for others. |
| 43–52 | `RedirectDebug` class: construction and `write` method performing type-sensitive routing to engine debug output. |
| 54–63 | `RedirectError`: same pattern for error channel. |
| 65–68 | `myExceptHook`: Formats traceback and pushes to `sys.stderr` (which may be redirected). Enhances mod developer debugging experience. |
| 70–193 | `combatDetailMessageBuilder`: Repetitively checks each modifier attribute; if non-zero, localizes and enqueues a combat message. Pattern is deliberately verbose (no loops or mapping), presumably for readability during iterative mod development or due to earlier constraints. Each block: conditional → message creation → `CyIF.addCombatMessage`. |
| 195–212 | `combatMessageBuilder`: High-level combat summary (attacker vs defender names + strengths + odds) followed by calling detail builder from both faction perspectives. Utilizes `GC.getPlayer(eOwner).getName()` guarded by visual owner check (fog-of-war or illusions can affect ownership display). |
| 215–227 | `sendMessage`: Centralized safe wrapper around `CyIF.addMessage` with resolution-based font prefixing and AI autoplay suppression. |
| 229–231 | `sendImmediateMessage`: Simplified immediate dispatch without queuing. |

---

## 11. How This File Affects Gameplay

Category | Impact
---------|-------
Combat Feedback | Players receive granular breakdowns of combat modifiers (terrain, fortify, animal/barbarian, class, domain, amphibious, river crossings). This transparency influences tactical decision-making and reduces ambiguity inherent in complex stacked modifiers in C2C.
User Interface | Font scaling tied to resolution ensures messages remain legible on high-resolution displays. Without the `SR.aFontList` prefix, text might default to inconsistent sizing.
Modder Debugging | Redirect classes and custom exception hook improve actionable diagnostics inside the game environment, accelerating iteration cycles.
Event System | Unique event/screen ID generation avoids collisions, maintaining stability for dynamically injected dialogs or scripted sequences.
Immersion / Clarity | Naming the owner when visual owner matches true owner improves clarity in multi-civ engagements while protecting hidden info (e.g. if a unit is visually disguised by effects, though exact mechanics depend on DLL-level logic tied to `eVisualOwner`).

---

## 12. Interaction with Other Systems

System | Relationship
-------|-------------
C++ Game DLL (`CvGameCoreDLL`) | Supplies data objects (`cdAttacker`, `cdDefender`), player handles, and UI entry points. The Python layer is consumer-only here.
XML Text System | Each `TRNSLTR.getText("TXT_KEY_...", (value,))` resolves via XML definitions (e.g., in `Assets/XML/Text/`). Missing keys degrade UX.
BUG Event Framework | Function `getNewEventID()` docstring indicates synergy with `BugEventManager.beginEvent`. External modules likely import `CvUtil` to retrieve IDs.
Screen Resolution Storage | `ScreenResolution.py` sets `aFontList` after calibration; used indirectly to adjust text styling (see `SR.aFontList[5]`).
Autoplay / AI Control | `GC.getGame().getAIAutoPlay(iPlayer)` gating reduces message spam while the AI temporarily controls a civ (C2C supports long-form autoplay to model world evolution).
Combat Calculator UI | This file’s detail messages augment or parallel the engine’s standard combat odds dialog/log.

---

## 13. Potential Edge Cases / Constraints

Edge Case | Outcome
----------|--------
`cdUnit` attribute missing | AttributeError → could break message flow (assumes consistent structure from DLL).
Overly large resolution beyond calibration thresholds | Falls back to last conditional branch in `ScreenResolution.calibrate()`. If missing fonts for ultra resolutions, text density might be suboptimal.
Negative modifier signs | `iChange` flips sign; if upstream values already signed, could invert semantics. Code assumes stored values are positive magnitude modifiers.
Localization formatting mismatch | If XML text expects a `%d` but receives float/coerced value, could produce formatting anomalies.
Wildcards from `CvPythonExtensions` | Namespace collisions possible (e.g., if another variable named `GC` imported elsewhere).

---

## 14. Maintainability / Refactoring Opportunities

Area | Suggestion
-----|-----------
Repetition in `combatDetailMessageBuilder` | Use a table-driven loop: list of `(attributeName, textKey)` pairs → iterate, reducing risk of copy/paste errors.
Unicode handling | Modernize via helper `def _toUnicode(s): ...` or (if ported) transition to Python 3 (`from __future__ import unicode_literals` not used here).
Event/Screen ID persistence | If long sessions or reloads require ID continuity, consider storing counters in a persistent Python module or game option state.
Logging abstraction | Provide a `logDebug()` / `logError()` that internalizes the unicode branching to reduce repetition across files.
Font index hardcode (`[5]`) | Replace with semantic constant: `FONT_IDX_MESSAGE = 5`.

---

## 15. Security / Stability Considerations

Aspect | Note
-------|-----
Arbitrary text injection | All message inputs originate from controlled sources (engine state or localized keys) – low risk.
Unicode boundaries | Mixed encodings can still appear if third-party scripts write non-ASCII bytes to redirected streams; current code defers to engine methods but may mis-handle partial multi-byte sequences.
Performance | Combat detail builder is O(N) with N ≈ 30 attributes per unit per combat – negligible vs. overall combat resolution costs.
Resilience | Lack of try/except around message dispatch means unexpected attribute types could raise exceptions; defensive programming would mitigate.

---

## 16. Summary

`CvUtil.py` is a **glue layer** merging:
- Engine service objects (global context, interface, translator)
- User feedback mechanisms (combat breakdown, general messages)
- Development quality-of-life (debug/error redirection, structured exception handling)
- ID generation safeguards (avoiding collisions in dynamic scripted systems)
- Resolution-aware UI scaling (through imported `ScreenResolution` module)

While small, it is **strategically central** to the *presentation* and *diagnostics* facets of the Caveman2Cosmos mod. Its combat messaging fosters transparency vital in a mod whose design amplifies the complexity of unit interactions (animals, barbarians, domain/class modifiers). Improvements could reduce verbosity, but its current explicit style enhances readability for mod contributors with varying Python expertise.

---

## Appendix: Attribute → Key Mapping (From `combatDetailMessageBuilder`)

| Attribute | Translation Key |
|-----------|------------------|
| iExtraCombatPercent | TXT_KEY_COMBAT_MESSAGE_EXTRA_COMBAT_PERCENT |
| iAnimalCombatModifierTA | TXT_KEY_COMBAT_MESSAGE_ANIMAL_COMBAT |
| iAIAnimalCombatModifierTA | TXT_KEY_COMBAT_MESSAGE_AI_ANIMAL_COMBAT |
| iAnimalCombatModifierAA | TXT_KEY_COMBAT_MESSAGE_ANIMAL_COMBAT |
| iAIAnimalCombatModifierAA | TXT_KEY_COMBAT_MESSAGE_AI_ANIMAL_COMBAT |
| iBarbarianCombatModifierTB | TXT_KEY_COMBAT_MESSAGE_BARBARIAN_COMBAT |
| iAIBarbarianCombatModifierTB | TXT_KEY_COMBAT_MESSAGE_BARBARIAN_AI_COMBAT |
| iBarbarianCombatModifierAB | TXT_KEY_COMBAT_MESSAGE_BARBARIAN_COMBAT |
| iAIBarbarianCombatModifierAB | TXT_KEY_COMBAT_MESSAGE_BARBARIAN_AI_COMBAT |
| iPlotDefenseModifier | TXT_KEY_COMBAT_MESSAGE_PLOT_DEFENSE |
| iFortifyModifier | TXT_KEY_COMBAT_MESSAGE_FORTIFY |
| iCityDefenseModifier | TXT_KEY_COMBAT_MESSAGE_CITY_DEFENSE |
| iHillsAttackModifier | TXT_KEY_COMBAT_MESSAGE_HILLS_ATTACK |
| iHillsDefenseModifier | TXT_KEY_COMBAT_MESSAGE_HILLS |
| iFeatureAttackModifier | TXT_KEY_COMBAT_MESSAGE_FEATURE_ATTACK |
| iFeatureDefenseModifier | TXT_KEY_COMBAT_MESSAGE_FEATURE |
| iTerrainAttackModifier | TXT_KEY_COMBAT_MESSAGE_TERRAIN_ATTACK |
| iTerrainDefenseModifier | TXT_KEY_COMBAT_MESSAGE_TERRAIN |
| iCityAttackModifier | TXT_KEY_COMBAT_MESSAGE_CITY_ATTACK |
| iDomainDefenseModifier | TXT_KEY_COMBAT_MESSAGE_DOMAIN_DEFENSE |
| iCityBarbarianDefenseModifier | TXT_KEY_COMBAT_MESSAGE_CITY_BARBARIAN_DEFENSE |
| iDefenseModifier | TXT_KEY_COMBAT_MESSAGE_CLASS_DEFENSE |
| iAttackModifier | TXT_KEY_COMBAT_MESSAGE_CLASS_ATTACK |
| iCombatModifierT | TXT_KEY_COMBAT_MESSAGE_CLASS_COMBAT |
| iCombatModifierA | TXT_KEY_COMBAT_MESSAGE_CLASS_COMBAT |
| iDomainModifierA | TXT_KEY_COMBAT_MESSAGE_CLASS_DOMAIN |
| iDomainModifierT | TXT_KEY_COMBAT_MESSAGE_CLASS_DOMAIN |
| iAnimalCombatModifierA | TXT_KEY_COMBAT_MESSAGE_CLASS_ANIMAL_COMBAT |
| iAnimalCombatModifierT | TXT_KEY_COMBAT_MESSAGE_CLASS_ANIMAL_COMBAT |
| iRiverAttackModifier | TXT_KEY_COMBAT_MESSAGE_CLASS_RIVER_ATTACK |
| iAmphibAttackModifier | TXT_KEY_COMBAT_MESSAGE_CLASS_AMPHIB_ATTACK |

Note: Some different attributes share the same translation key (e.g. animal or domain variants) – the differentiation is in attribute semantics rather than text label variety.

