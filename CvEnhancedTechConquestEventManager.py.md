# Caveman2Cosmos: Enhanced Tech Conquest System  
(Deep Technical Analysis of `CvEnhancedTechConquestEventManager.py` and its Connected Logic)

## 1. Repository / Gameplay Context

Caveman2Cosmos (C2C) is a large-scale total conversion mod for Civilization IV: Beyond the Sword. It adds deep progression systems, overhauled mechanics, and modular subsystems. Python is used extensively for event-driven augmentations to core DLL logic.  

The file under analysis:

```
Assets/Python/EnhancedTechConquestUtils/CvEnhancedTechConquestEventManager.py
```

belongs to a feature informally termed “Enhanced Tech Conquest,” which governs how technological knowledge (i.e., research progress / beakers) is transferred to a conquering player when they capture a city.

This system hooks into the global event dispatch layer provided by the BUG/BULL framework (a UI + event enhancement platform widely used in advanced Civ4 mods) via `<events module="CvEnhancedTechConquestEventManager"/>` in:

```
Assets/Config/init.xml
```

This causes the module to register handlers for specific in‑game events.

---

## 2. Files Directly or Indirectly Involved

| Role | File | Path |
|------|------|------|
| Event hook entry (subject of request) | `CvEnhancedTechConquestEventManager.py` | `Assets/Python/EnhancedTechConquestUtils/` |
| Core logic & algorithm | `EnhancedTechConquest.py` | `Assets/Python/EnhancedTechConquestUtils/` |
| Paths utility used to resolve config file | `SystemPaths.py` | `Assets/Python/DataStorage/SystemPaths.py` |
| Utility for messaging (used indirectly) | `CvUtil.py` | `Assets/Python/` |
| Initialization XML that injects this system | `init.xml` | `Assets/Config/` |
| Python project list (shows inclusion) | `Python.pyproj` | `Assets/Python/` |
| Civ4 Python API module (binary / provided by game) | `CvPythonExtensions` | (Game-provided; imported via `from CvPythonExtensions import *`) |
| Standard library for INI parsing | `ConfigParser` | (Python stdlib) |

---

## 3. High-Level Purpose

Enhanced Tech Conquest gives the conquering player research progress (beakers) toward technologies known by the defeated civ but not yet by the victor when a city is captured through conquest (not trade, not raze). The awarded progress is:

- Parameterized by configuration values in `Caveman2Cosmos Config.ini` under the section `[Enhanced Tech Conquest]`.
- Scaled by:
  - A base percent offset.
  - Number of technologies the conqueror is behind the defender.
  - Size (population) of the conquered city relative to the defeated player’s total population.
  - A final modifier multiplier.
- Distributed over a set of eligible technologies determined by prerequisites and current partial progress.

The system also sends UI feedback (messages) to human players detailing which techs gained progress and how much.

---

## 4. Line-by-Line / Block Dissection: `CvEnhancedTechConquestEventManager.py`

### Full Source (for reference)

```python
from CvPythonExtensions import *
import EnhancedTechConquest

enhancedTechConquest = EnhancedTechConquest.EnhancedTechConquest()

# globals
###################################################
class CvEnhancedTechConquestEventManager:
	def __init__(self, eventManager):
		eventManager.addEventHandler("cityAcquired", self.onCityAcquired)
		eventManager.addEventHandler("windowActivation", self.onWindowActivation)

		EnhancedTechConquest.loadConfigurationData()

	def onCityAcquired(self, argsList):
		enhancedTechConquest.onCityAcquired(argsList)

	def onWindowActivation(self, argsList):
		bActive = argsList[0]
		if bActive:
			EnhancedTechConquest.loadConfigurationData()
```

### Detailed Explanation

| Lines | Element | Explanation |
|-------|---------|-------------|
| 1 | `from CvPythonExtensions import *` | Imports all symbols from the Civ4 Python extension layer (compiled module). Provides access to `CyGlobalContext`, `CommerceTypes`, team/player objects, translators, etc. This is the Civ4 game API bridge. |
| 2 | `import EnhancedTechConquest` | Imports the logic module containing configuration loader and the `EnhancedTechConquest` class that performs the core algorithm (captured in `EnhancedTechConquest.py`). |
| 4 | `enhancedTechConquest = EnhancedTechConquest.EnhancedTechConquest()` | Instantiates the logic handler once at module load. This object exposes `onCityAcquired`. |
| 7–8 | Comment + separator | Conventional style used across mod code to separate global declarations from classes. |
| 9 | `class CvEnhancedTechConquestEventManager:` | Defines a class that will be instantiated by the BUG / initialization pipeline when `<events module="CvEnhancedTechConquestEventManager"/>` is encountered in `init.xml`. The constructor expects an event manager object. |
| 10–14 | `__init__` | Registers two event handlers on the central event manager: `cityAcquired` and `windowActivation`. Immediately loads configuration (ensures runtime parameters are fresh at game start / mod load). |
| 11 | `eventManager.addEventHandler("cityAcquired", self.onCityAcquired)` | Hooks into the event fired when any city changes ownership. Civ4 passes an argument tuple (see below). |
| 12 | `eventManager.addEventHandler("windowActivation", self.onWindowActivation)` | Hooks into a GUI activation event (fired when game window focus changes). Used here to re-read configuration dynamically when the window becomes active again—helps catch manual edits to the INI while the game is running. |
| 14 | `EnhancedTechConquest.loadConfigurationData()` | Static function call to load / refresh global configuration variables from the INI file. |
| 16–17 | `onCityAcquired` | Thin forwarding layer: delegates the raw `argsList` to the instantiated logic object’s `onCityAcquired` method. No transformation is performed here. |
| 19–23 | `onWindowActivation` | Extracts first element (`bActive`). If the window is now active (`True`), reloads configuration so that players can safely change settings mid-session. |

### Event Argument Structure (`cityAcquired`)

From conventions in Civ4 modding and comments in `EnhancedTechConquest.py`:
```
argsList = (iOwnerOld, iOwnerNew, cityObject, bConquest, bTrade, bAutoRaze)
```
Only processed if `bConquest` is `True`.

---

## 5. Connected Logic: `EnhancedTechConquest.py`

Below is an annotated walkthrough of the logic file (lines copied earlier).

### 5.1 Imports and Global Handles (Lines 1–7)

- `from CvPythonExtensions import *`: Civ4 API.
- `import CvUtil`: Utility module providing `sendMessage` among other helpers.
- Global cached references:
  - `GC = CyGlobalContext()`: Access to game data tables (tech infos, commerce infos, etc.).
  - `GAME = GC.getGame()`: Current game instance (used for random number generator and state).
  - `TRNSLTR = CyTranslator()`: Localization interface for text keys.

### 5.2 Configuration Loader: `loadConfigurationData()` (Lines 8–63)

Purpose: Populate module-level globals controlling algorithm behavior.

| Variable | Source INI Key (Section `[Enhanced Tech Conquest]`) | Type | Purpose |
|----------|------------------------------------------------------|------|---------|
| `g_bCheckPrereq` | `Check Prereq` | bool | If `True`, only transfer beakers to techs for which the conqueror currently meets all prerequisites (i.e., can *immediately* research). If `False`, can gain toward locked future techs. |
| `g_iBasePercentOffset` | `Base Percent Offset` | int | Baseline percent factor forming the foundation of beaker transfer scaling. |
| `g_iPopPercent` | `Population Percent` | int | Weight of city population in scaling formula. Governs how much population share affects awarded percentage. |
| `g_iTechBehindPercent` | `Techs Behind Percent` | int | Adds percentage based on how many techs the conqueror lacks that the defender has. |
| `g_iFinalModifier` | `Final Modifier` | int | A post-scaling multiplier (positive boosts, negative reduces). |

Mechanics:

- INI path is constructed via `SystemPaths.modDir + "\\Assets\\Caveman2Cosmos Config.ini"`.
- Each value is validated (`isdigit()` for numeric).
- Defaults applied if invalid:
  - Base Offset → 0
  - Population Percent → 15
  - Techs Behind Percent → 300
  - Final Modifier → 100
- Prints a diagnostic block to the Python console (useful for debugging mod load and verifying live reload on activation).

### 5.3 Core Class: `EnhancedTechConquest` (Lines 65–201)

#### Method: `onCityAcquired(self, argsList)`

Step-by-step:

1. **Early Exit on Non-Conquest (Lines 68–71)**  
   Skips if `bConquest` flag is false (i.e., acquired by trade / culture flip / diplomacy).

2. **Base Conditions (Lines 72–74)**  
   - If both `g_iBasePercentOffset < 1` and `g_iTechBehindPercent < 1`, there is no meaningful percent base → abort.

3. **New Owner Validity (Lines 75–78)**  
   - Fetch conquering player (`CyPlayerN`).
   - Abort if the new owner is an NPC (non-standard player type not to receive benefits).

4. **Population Handling (Lines 79–82)**  
   - Negative `g_iPopPercent` sanitized to zero.

5. **Player / Team References (Lines 83–85)**  
   - Old owner team vs new owner team used for technology lookups and progress modifications.

6. **Configuration Snapshot (Line 87)**  
   - Local alias for `g_bCheckPrereq`.

7. **Preparation of Tech Lists (Lines 88–119)**  
   - `aList0`: Candidate techs fully researchable now (prereqs satisfied if required).
   - `aList1`: Candidate techs where partial progress can be given (with adjusted weighting) even if not immediate or partially through.
   - Loop over all technologies:
     - Skip if:
       - New team already has the tech (`CyTeamN.isHasTech(iTech)`).
       - Old team does not have it (cannot transfer unknown knowledge).
       - New player cannot ever research it (`canResearch(..., False, False)` returns False).
     - Increment `iTechsBehind`.
     - Determine whether player can research it immediately (`canResearch(iTech, True, True)`):
       - If `g_bCheckPrereq` is `True` and it's not immediately researchable → skip (enforces strict prereq requirement).
     - Compute:
       - `iCost = CyTeamN.getResearchCost(iTech)`
       - `iRemaining = iCost - CyTeamN.getResearchProgress(iTech)`
     - Categorize:
       - If immediate tech: append tuple `(iTech, iCost, iRemaining)` to `aList0`.
       - Else (delayed / partial), bucket into `aList1` with reduced effective remaining values:
         - Remaining > 2/3 cost → store `(iRemaining / 3)`
         - > 1/2 cost → `(iRemaining / 2)`
         - > 1/3 cost → `(iRemaining * 2/3)`
         - Else → `(iRemaining - 1)` (ensures at least some progress but prevents overshoot)
   - If `aList0` empty → entire feature aborts (Line 119).  
     NOTE: This design means no transfer occurs unless at least one tech is immediately “valid” (even if `g_bCheckPrereq` is False and partial list exists). This may be intentional gating or a potential oversight if the designer intended partial-only situations to still apply.

8. **Dynamic Base Percent Augmentation (Lines 121–123)**  
   - `fBasePercent += iTechsBehind * g_iTechBehindPercent / 100.0`
   - If still < 1 after augmentation, abort.

9. **City / Population Factor (Lines 124–129)**  
   - Acquire city object.
   - Retrieve research commerce symbol for UI.
   - If population weighting enabled:
     - `iPopulation = city.getPopulation() + 1` (adds 1—perhaps to avoid division edge cases or amplify small cities).
     - `fForce = iPopPercent * (1 + city.isCapital()) * iPopulation / (100.0 * (CyPlayerO.getTotalPopulation() + iPopulation))`
       - Capital cities get a doubling (`1 + city.isCapital()` yields 2 if capital).
       - Normalizes by old owner’s total population → penalizes gains from very small proportional assets.

10. **Presentation / Control Variables (Lines 130–143)**  
    - `col` green color for UI message.
    - `bHuman` gating message emission.
    - Counts and lengths for loops.
    - If more than 1 tech candidate overall → set `fBase = iTechs / 4.0`, `fAttenuation = 100.0 / fBase` for later diminishing distribution.

11. **Randomized Award Loop (Lines 144–157)**  
    - While either list has entries:
      - Prefer `aList0` (immediate techs) until exhausted; random pop from list (`GAME.getSorenRandNum` ensures deterministic multiplayer safe RNG).
      - Once `aList0` exhausted, process `aList1`.
      - If a tech from second list becomes immediately researchable after earlier awards (`bGotTech` flag) and `canResearch` now returns True, adjust `iRemaining` to current remaining rather than reduced version.
      - `bGotTech` set only when finishing a tech from first list (Lines 180–182).

12. **Percent and Beaker Calculation (Lines 158–175)**  
    - Determine effective percent:
      - Population weighted: `fPercent = fBasePercent + fBasePercent * fForce`
      - Without population factor: `fPercent = fBasePercent`
      - Abort if non-positive.
    - Distribution:
      - If multiple techs: `fBeakers = iCost * fPercent / (20*(iTechs-1) + fAttenuation * (iCount + fBase))`
        - Denominator grows as more techs are processed (`iCount`), creating attenuation to spread gains.
        - Constant term `20*(iTechs - 1)` stabilizes denominator scale for larger candidate sets.
      - If only one tech: `fBeakers = iCost * fPercent / 100`
    - Apply final modifier:
      - Positive: multiply by `(100 + g_iFinalModifier)/100`
      - Negative: scaled by dividing through `(100 - g_iFinalModifier)` (careful sign logic).
    - Floor to integer.
    - Clamp to remaining cost; if full remaining covered and from primary list (`bFirstList`) mark `bGotTech = True`.

13. **Apply Progress (Lines 183–189)**  
    - `CyTeamN.changeResearchProgress(iTech, iBeakers, iOwnerNew)` applies progress team-wide (Civ4 techs are team-based).
    - If human: accumulate message text line per tech `* Tech Name <-> X [Research Icon]`.

14. **User Feedback (Lines 191–200)**  
    - If at least one award: use localized success string `"TXT_KEY_ENHANCED_TECH_CONQUEST_SUCESS"` (note: misspelling “SUCCESS” → potential localization string naming quirk).
    - If none: fallback fail string.
    - `CvUtil.sendMessage` displays a multi-line message at city coordinates with the old civ’s icon button, colored green.

15. **End of Method (Line 201)**  
    - Implicit return `None`.

---

## 6. Algorithmic Summary

1. Gate on conquest.
2. Build two categorized lists of possible techs (immediate vs indirect/partial) that defender has and attacker lacks.
3. Require at least one “immediate” tech (design constraint).
4. Scale base transfer percent by how far behind attacker is (raw count of transferable techs).
5. Optionally scale further by city population and capital status relative to defender’s total population.
6. Randomly iterate, allocating diminishing returns across multiple techs:
   - Encourages broader partial infusion rather than full completion of many techs.
7. Apply post-scaling modifier.
8. Award progress; possibly complete one or more techs.
9. Show detailed report to human players.

---

## 7. Configuration Impact (Gameplay Tuning Levers)

| Parameter | Gameplay Effect | Edge / Extremes |
|-----------|-----------------|-----------------|
| Check Prereq (`g_bCheckPrereq`) | Enables realistic limitation (only learn what you can conceptually study). Turning off can accelerate backward civs drastically. | `False` can cause large jumps toward advanced eras unexpectedly. |
| Base Percent Offset (`g_iBasePercentOffset`) | Baseline generosity independent of city size or tech gap. | Very high values risk snowballing conquerors. |
| Population Percent (`g_iPopPercent`) | Rewards taking large or capital cities more. | High values concentrate benefit in megacities; small city conquests feel unrewarding. |
| Techs Behind Percent (`g_iTechBehindPercent`) | Comeback mechanic scaling. | Too high encourages “tech slingshot by war” strategies. |
| Final Modifier (`g_iFinalModifier`) | Global dial for balance after emergent playtests. | Negative values can restrain the system; positive can multiply runaway outcomes. |

---

## 8. Notable Design / Potential Issues

| Observation | Detail | Potential Action |
|-------------|--------|------------------|
| Mandatory presence of `aList0` | If only partial candidates exist (`aList1` non-empty), no transfer occurs (Line 119). | Decide if partial-only scenarios should still grant progress; if yes, remove or modify the guard. |
| Misspelled localization key | `"TXT_KEY_ENHANCED_TECH_CONQUEST_SUCESS"` missing a 'C'. | Confirm corresponding XML text entry uses the same spelling; otherwise fix for clarity. |
| Population weighting formula | Adds 1 to both city population and potential numerator; may inflate small cities. | Revisit if intentional; consider scaling without `+1`. |
| Attenuation denominator magic numbers | `20*(iTechs-1)` and `(iCount + fBase)` factors are opaque. | Document rationale in comments for future maintainers. |
| Negative final modifier branch | Division logic: `fBeakers * 100 / (100 - g_iFinalModifier)` may behave unexpectedly if `g_iFinalModifier` is, e.g., -100 (division by zero). | Add guard against `g_iFinalModifier <= -100`. |
| Re-read on window activation only | If game runs continuously (no window focus changes), manual config edits not reloaded. | Add periodic refresh hook or UI toggle. |
| Multi-tech loop does not break early on zeroing percent | Continues even if future iterations likely produce <=0 beakers. | Minor optimization: early break if `fPercent <= 0`. |
| Unused local variable `aTxtList` | Allocated (Line 140) but never used. | Remove or implement intended aggregation. |

---

## 9. Event Flow Summary

1. Game loads.
2. `init.xml` processed → `<events module="CvEnhancedTechConquestEventManager"/>`.
3. BUG / BULL framework imports `CvEnhancedTechConquestEventManager.py`.
4. Instantiates `CvEnhancedTechConquestEventManager(eventManagerInstance)`.
5. Constructor registers handlers for:
   - `cityAcquired` → triggers logic on conquest.
   - `windowActivation` → refresh config when window regains focus.
6. Upon city conquest:
   - Main event manager invokes `onCityAcquired`.
   - Delegates to `enhancedTechConquest.onCityAcquired`.
   - Technology transfer algorithm executes.
   - Human player receives message summarizing results.

---

## 10. In-Game Player Experience

- After conquering a city, the conquering (human) player may see a green popup listing technologies and the beaker amounts gained.
- Stronger effects when:
  - Capturing large or capital cities.
  - Being significantly behind in known techs relative to the defender.
- Provides a soft “knowledge plunder” mechanic, supplementing existing Civ4 tech diffusion features and espionage.

---

## 11. Trace of External Dependencies

| Symbol | Source | Functional Role |
|--------|--------|------------------|
| `CyGlobalContext`, `CyPlayer`, `CyTeam`, `CommerceTypes`, `ColorTypes` | `CvPythonExtensions` | Provide access to core Civ4 game state & enumerations. |
| `CvUtil.sendMessage` | `CvUtil.py` | Queues UI messages to specific players. |
| `SystemPaths.modDir` | `SystemPaths.py` | Supplies mod root directory path for config resolution. |
| `ConfigParser.ConfigParser` | Python stdlib | Reads INI configuration. |
| `CyTranslator.getText` | Civ4 API | Fetches localized strings (e.g., success/fail messages). |

---

## 12. Execution Path (Pseudo-Trace)

```
City Conquest Occurs
  └─ Event Manager → CvEnhancedTechConquestEventManager.onCityAcquired(args)
       └─ EnhancedTechConquest.onCityAcquired(args)
            ├─ Validate conquest & configuration
            ├─ Build tech candidate sets (aList0, aList1)
            ├─ Abort if no immediate candidates
            ├─ Compute dynamic base percent (base + tech gap contribution)
            ├─ Compute population weighting factor (if enabled)
            ├─ Random iterative awarding loop
            │    ├─ Pick random tech from immediate list first
            │    ├─ Compute beakers with attenuation & modifiers
            │    ├─ Clamp & apply progress
            │    └─ Track finished tech enabling stronger subsequent awards
            └─ Assemble and send player message (if human)
```

---

## 13. Recommendations for Maintainers

| Area | Suggestion |
|------|------------|
| Code Clarity | Add inline comments explaining attenuation formula and population weighting derivation. |
| Robustness | Guard against pathological `g_iFinalModifier <= -100`. |
| Flexibility | Allow progression when only `aList1` populated (config toggle?). |
| Telemetry | Optionally log awarded progress totals for balancing. |
| Localization | Confirm spelling & presence of text keys in XML. |
| Performance | Short-circuit if denominator growth ensures future `fBeakers < 1`. |
| Configuration Hot-Reload | Add manual Python console command or UI button. |

---

## 14. Limitations of This Analysis

- This examination is based strictly on the retrieved source files and visible linked modules.  
- Additional interactions (e.g., other systems modifying tech costs, revolution mechanics, espionage) may further influence actual in-game outcomes.  
- Search operations were bounded; there may be peripheral references elsewhere in the repository not surfaced in the sampled retrieval. For a broader code landscape, you can inspect the repository directly:  
  https://github.com/caveman2cosmos/Caveman2Cosmos

---

## 15. Concise Functional Summary (For Quick Reference)

Enhanced Tech Conquest grants dynamically scaled research progress to a conquering player when taking a city, influenced by:
- Base configured percentage
- Tech disparity
- Relative city population (& capital status)
- Final multiplier

It only triggers on true conquests and currently requires at least one “immediately researchable” tech candidate. Awards are randomized and attenuated to prevent excessive focus on a single technology, producing a diversified partial catch-up mechanism.

---

## 16. Glossary

| Term | Meaning |
|------|--------|
| Beakers | Civilization IV’s internal unit of scientific research progress. |
| Team Tech | In Civ4, technologies are owned at the team level (alliances share progress). |
| Prereq | Required earlier technologies before a tech becomes researchable. |
| Capital Bonus | Capital cities double contribution in population weighting formula. |
| Attenuation | Mathematical dampening of beaker allocation across successive tech iterations. |

---

## 17. Example Scenario

Suppose Player A (behind in tech) conquers a large capital from Player B (far ahead):

- High `iTechsBehind` inflates `fBasePercent`.
- Capital + large population raises `fForce`.
- Multiple tech candidates → attenuation spreads gains.
- Player A may finish 1–2 cheap techs and gain partial progress on several mid-cost ones.
- Human player sees a list like:
  ```
  Enhanced Tech Conquest – Knowledge Seized at Rome
      * Masonry <-> 112⚙
      * Mathematics <-> 191⚙
      * Construction <-> 76⚙
  ```

---

## 18. Summary Verdict

`CvEnhancedTechConquestEventManager.py` is a thin integration shim whose primary responsibility is to:

- Register event handlers.
- Trigger configuration reloads.
- Delegate substantive logic to `EnhancedTechConquest.py`.

All meaningful computational behavior resides in `EnhancedTechConquest.py`, where a configurable, randomized, and proportionally scaled technology transfer system supports comeback dynamics and rewards strategic conquest without fully trivializing research pacing.

