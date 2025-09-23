# Caveman2Cosmos – Revolution System: Detailed Technical Analysis of `RevDefs.py`

## 1. Purpose and Role of This File

`Assets/Python/Revolution/RevDefs.py` is a foundational definition module for the Revolution subsystem in the Caveman2Cosmos (C2C) mod (a large-scale extension of Civilization IV: Beyond the Sword).  
It centralizes:
- Symbolic links to core game XML identifiers (civilizations, traits, units, techs, etc.).
- Canonical template “data dictionaries” for per‐city and per‐player revolution tracking (these are later persisted via `SdToolKit` in `RevData.py`).
- Threshold constants governing revolution readiness and escalation logic.
- A serializable container class (`RevoltData`) for passing structured data through Revolution popups (UI → logic handoff).
- Numeric IDs reserved for popup dialogs used by the Revolution, AI Auto Play, and Change Player features.
- A small UI tuning constant (`showTrend`) for the Revolution Watch Advisor screen.

It acts as a low‑level contract **imported by multiple higher-level Revolution modules** (e.g. `Revolution.py`, `RevEvents.py`, `AIAutoPlay.py`, `ChangePlayer.py`, advisor screens, and likely others like `RevUtils`, `RevInstances`, `RevData`, etc.). By isolating constants here, the mod maintains synchronization across UI, event handling, and game mechanics logic.

---

## 2. Import Breakdown

### `from CvPythonExtensions import *`
- This imports the Civilization IV Python API symbols: e.g. `CyGlobalContext`, `CyPlayer`, `CyCity`, `CyGame`, `CyTranslator`, enum wrappers, and other engine objects exposed by the game's `CvPythonExtensions` (a compiled extension module delivered with Civilization IV, not a Python source file in the repository).
- Although `RevDefs.py` itself does not directly instantiate these, **other modules that import `RevDefs` rely on it already having this namespace available** (e.g. `Revolution.py` later calls `GC.getInfoTypeForString(RevDefs.sXMLNationalism)` after importing `RevDefs`).

No other explicit imports appear in this file. Every other cross‑module link is effected by *other* modules importing `RevDefs`.

---

## 3. XML Symbol Constants

These symbolic strings map to XML entries defined in the game’s data files (e.g. `CIV4CivilizationInfos.xml`, `CIV4TechInfos.xml`, etc.). They allow other modules to lazily resolve integer IDs via `GC.getInfoTypeForString()` at runtime.

| Constant | Value | In‑Game Meaning / Usage |
|----------|-------|-------------------------|
| `sXMLBarbarian` | `'CIVILIZATION_NPC_BARBARIAN'` | Non‑player barbarian civilization (distinct handling for spawning/secession). |
| `sXMLGeneral` | `'UNIT_GREAT_GENERAL'` | Used when spawning or referencing Great Generals in revolt contexts or bribe-related calculations (indirectly). |
| `sXMLPalace` | `"BUILDING_PALACE"` | Used when rebels first capture a tiny city; logic elsewhere may check palace ownership or relocation. |
| `sXMLNationalism` | `'TECH_NATIONALISM'` | Nationalistic pressure mechanics: increases weight of “Nationality” revolution factors after discovery. |
| `sXMLLiberalism` | `'TECH_LIBERALISM'` | Reduces weight of religious discontent factors progressively after discovery (promotes pluralism). |
| `sXMLSciMethod` | `'TECH_SCIENTIFIC_METHOD'` | Further technological dilution of religious unrest (rationalism effect). |
| `sXMLAggressive` | `'TRAIT_AGGRESSIVE'` | AI settlement/revolt personality weighting (e.g. BarbarianCiv & Revolution AI evaluation). |
| `sXMLSpiritual` | `'TRAIT_SPIRITUAL'` | Similar: used to tune decisions around religious/civic volatility. |
| `sXMLGoodyMap` | `'GOODY_MAP'` | May influence exploration or triggers affecting stability (e.g. events granting map knowledge altering expansion pressure). |
| `sXMLOcean` | `"TERRAIN_OCEAN"` | Used by algorithms that distinguish isolation / colonial distances. |
| `sXMLCoast` | `"TERRAIN_COAST"` | Ditto, often for computing “Colony” pressure or distance maluses. |

**Resolution Flow Example:**  
In `Revolution.py` (see search result) → during `loadInfo()`:
```python
self.iNationalismTech = GC.getInfoTypeForString(RevDefs.sXMLNationalism)
```
These integer IDs are then stored for hot-path evaluation without repeated string lookups.

---

## 4. City Revolution Data Template

### Structure Declaration
```python
cityData = dict()
cityData['PrevRevIndex'] = 0
cityData['RevIdxHistory'] = None
cityData['RevolutionCiv'] = None
cityData['RevolutionTurn'] = None
cityData['WarningCounter'] = 0
cityData['SmallRevoltCounter'] = 0
cityData['BribeTurn'] = None
cityData['TurnBribeCosts'] = None
```

This dictionary is **not per city yet**—it is a *template* used by `RevData.initCity()` to seed persistent storage via `SdToolKit`.  
Each key’s function:

| Key | Type | Purpose |
|-----|------|---------|
| `PrevRevIndex` | int | Stores previous frame’s revolution index for delta/trend computation. |
| `RevIdxHistory` | dict or None | Rolling history of factor contributions (initialized by `initRevIdxHistory()`). |
| `RevolutionCiv` | int or None | The civilization ID that a city revolted to (if a past revolt occurred). |
| `RevolutionTurn` | int or None | Game turn when the recorded revolution happened. |
| `WarningCounter` | int | Throttles frequency of warning popups / advisor alerts. |
| `SmallRevoltCounter` | int | Controls timing for minor (non‑full secession) revolts. |
| `BribeTurn` | int or None | Last turn the player attempted to bribe this city (prevents immediate re‑bribes). |
| `TurnBribeCosts` | any / structure | Cached cost structure for bribe UI that turn (avoids recalculation). |

### Factor History System

```python
revIdxHistKeyList = ['Happiness', 'Location', 'Colony', 'Nationality', 'Religion', 'Health', 'Garrison', 'Disorder', 'RevoltEffects', 'Events']
revIdxHistLen = 5
```
- `revIdxHistKeyList` enumerates *categories* contributing to a city’s Revolution Index.
- `revIdxHistLen = 5` implies the system maintains a sliding window (length enforcement is done elsewhere—modules like `RevUtils` or update loops likely append and truncate lists to this length).
- Categories meaning (inferred canonical semantics across revolutionary systems):
  - `Happiness`: Local happiness vs. unhappiness differential.
  - `Location`: Geographic pressure—distance from capital, isolation, or terrain constraints.
  - `Colony`: Colonial status or overseas distance penalty.
  - `Nationality`: Percentage of foreign culture (“We yearn to join our motherland!”).
  - `Religion`: Religious unrest: minority religion pressure, lack of state religion alignment.
  - `Health`: Sickness/unhealth penalties fueling unrest.
  - `Garrison`: Military presence (negative value reduces revolt risk).
  - `Disorder`: Recent anarchy / disorder turns.
  - `RevoltEffects`: Temporary modifiers from recent revolt attempts (cooldown / aftershock).
  - `Events`: Scripted random events or quests modifying stability.

### Initialization Function

```python
def initRevIdxHistory():
    revIdxHist = dict()
    for key in revIdxHistKeyList:
        revIdxHist[key] = [0]
    return revIdxHist
```
- Each key maps to a list (starting with `[0]`) representing historical time-series entries (most recent at index 0 in some subsystems, or appended—other code examines index `[0]` for current value; see `RevolutionWatchAdvisor.py`—`revIdxHist['Happiness'][0]`).
- The use of lists (instead of numeric scalars) allows trend analysis (e.g. showing worsening/improving states in the advisor screen).

**Cross‑File Usage Example:**  
`RevolutionWatchAdvisor.getRevHappinessVal(city)` retrieves `RevIdxHistory` then accesses `['Happiness'][0]`—depends on this structure shape defined here.

---

## 5. Player Revolution Data Template

```python
playerData = dict()
playerData['SpawnList'] = list()
playerData['RevoltDict'] = dict()
playerData['CivicList'] = None
playerData['RevolutionTurn'] = None
playerData['MotherlandID'] = None
playerData['JoinPlayerID'] = None
playerData['CapitalName'] = None
```

| Key | Purpose |
|-----|---------|
| `SpawnList` | Queue of `[iPlayer, iRevoltIdx]` pairs marking which rebellious entities to spawn next turn. |
| `RevoltDict` | Indexed container (likely keyed by revolt ID) with structured revolt episodes. |
| `CivicList` | Snapshot of civic choices to detect changes (civic switches can trigger unrest). |
| `RevolutionTurn` | Last global revolution event affecting this player. |
| `MotherlandID` | Original civ / overlord reference for colonial or secession events. |
| `JoinPlayerID` | Stores target player for merger/assimilation/election events. |
| `CapitalName` | Cached name used when altering leadership or handling flavor text in dialogs. |

**Initialization path:** `RevData.initPlayer()` uses this template to persist structure through `SdToolKit`, mirroring the city mechanism.

---

## 6. The `RevoltData` Class

### Intent
A lightweight serializable container for popup interaction context. Popups (identified by the numeric constants below) must pass structured revolution scenario data back to handlers without relying on global state mutation.

### Constructor
```python
class RevoltData:
    def __init__(self, iPlayer, iRevTurn, cityList, revType, bPeaceful, specialDataDict = dict()):
        self.iPlayer = iPlayer
        self.iRevTurn = iRevTurn
        self.cityList = cityList
        self.revType = revType
        self.bPeaceful = bPeaceful
        self.specialDataDict = specialDataDict
        self.dict = self.toDict()
```

| Field | Meaning |
|-------|---------|
| `iPlayer` | Player ID affected. |
| `iRevTurn` | Turn number of revolt generation (used for timing validity). |
| `cityList` | Affected city object IDs or names (depending on calling code’s convention). |
| `revType` | A string classification (e.g. “Secession”, “Civil War”, “Religious Reform”, etc.—defined elsewhere). |
| `bPeaceful` | Indicates if the revolt is a peaceful transition (e.g. leadership change) vs. violent armed uprising. |
| `specialDataDict` | Extensible polymorphic field for scenario-specific parameters (see commented examples). |
| `dict` | Cached flattened dictionary for transport (e.g. through network or popup payload). |

### Potential `specialDataDict` Keys (commented in file):
- `iRevPlayer` – ID of newly created rebel civ.
- `bIsJoinWar` – Whether revolt forces join an existing war alignment.
- `iJoinPlayer` – Target civ to merge into.
- `iNewLeaderType` / `newLeaderName` – Leadership change data.
- `bIsElection` – Denotes election-style governmental shift.
- `iNewCivic` – Proposed civic change identifier.
- `iNewReligion` – Proposed state religion shift.
- `iHappiness` – Immediate happiness effect if accepted/rejected.
- `iBuyOffCost` – Gold or resource buyout figure to avert revolt.
- `vassalStyle` – Form of dependent relationship offered.
- `bOfferPeace` – Whether peace is offered if at war.
- `bSwitchToRevs` – Flag to switch human control or viewpoint to rebels.

### Serialization Methods
```python
def toDict(self):
    dataDict = dict()
    dataDict['iPlayer'] = ...
    ...
    dataDict.update(self.specialDataDict)
    return dataDict
```
`fromDict` reconstructs object fields from a saved dictionary, separating standard keys from “special” keys into `specialDataDict`.

**In‑Game Importance:**  
These objects enable complex interactive decisions in Revolution popups—player may:
- Accept a peaceful transition.
- Pay off rebels.
- Choose sides in a civil war.
- Grant autonomy / vassalage.
Mechanics need the flexible payload pattern implemented here.

---

## 7. Revolution Threshold / Tuning Constants

```python
revReadyDividend = 3
revReadyDivisor = 5
revReadyFrac = 0.6
revInstigatorThreshold = 1000
alwaysViolentThreshold = 1700
badLocalThreshold = 10
```

| Constant | Function |
|----------|----------|
| `revReadyDividend` / `revReadyDivisor` | Components producing `revReadyFrac = 3/5 = 0.6`. The comment notes the fraction is only used in game text (UI risk messaging) and not synchronized logic (avoids multiplayer OOS). |
| `revReadyFrac` | Fraction of `revInstigatorThreshold` used for early warning band (e.g. yellow/orange advisory states). |
| `revInstigatorThreshold` | Primary threshold: when a city’s Revolution Index crosses this, a revolt can be triggered or queued (with probability logic elsewhere). |
| `alwaysViolentThreshold` | Upper bound where revolt transitions become forcibly violent (no peaceful negotiation option). |
| `badLocalThreshold` | Local factor severity point that may flag a category as “problematic” (used in weighting/local effect UI). |

**UI Integration Example:**  
`RevolutionWatchAdvisor.getRevolutionStatusText()` (see snippet) does:
```python
critical = RevInstances.RevolutionInst.alwaysViolentThreshold
danger = RevInstances.RevolutionInst.revInstigatorThreshold
warning = RevInstances.RevolutionInst.revReadyFrac * RevInstances.RevolutionInst.revInstigatorThreshold
```
Even though that reference paths through an instance (`RevInstances.RevolutionInst`), underlying numeric values originate here—so `RevDefs` provides the authoritative constants adopted by the Revolution instance object.

---

## 8. Popup ID Namespace

Popup event identifiers (integers) are **hard‑coded channel discriminators** so the custom event manager can route UI callbacks unambiguously.

```python
# Revolution
revolutionPopup = 7000
revWatchPopup = 7001
joinHumanPopup = 7002
controlLostPopup = 7003
assimilationPopup = 7004
pickCityPopup = 7005
bribeCityPopup = 7006

# AIAutoPlay
toAIChooserPopup = 7050
abdicatePopup = 7051
pickHumanPopup = 7052

# ChangePlayer
changeCivPopup = 7060
changeHumanPopup = 7061
updateGraphicsPopup = 7062
```

| ID | Popup Purpose | Referenced In (Examples) |
|----|---------------|---------------------------|
| 7000 `revolutionPopup` | Core revolution event decision UI. | `Revolution.py` sets handler. |
| 7001 `revWatchPopup` | Opens Revolution Watch advisor overlay. | `Revolution.py`, advisor screen logic. |
| 7002 `joinHumanPopup` | Lets a human choose to assume control of a new/rebel civ. | `Revolution.py`. |
| 7003 `controlLostPopup` | Notification when human control shifts (e.g., after losing core). | Set as defensive blank handler removal path. |
| 7004 `assimilationPopup` | Offer to assimilate another civ peacefully. | `RevEvents.py` registers handler. |
| 7005 `pickCityPopup` | City selection dialog (e.g., choosing base for action—bribe, rebel HQ). | `Revolution.py`. |
| 7006 `bribeCityPopup` | Bribe interface to reduce revolt risk / buy rebels. | `Revolution.py`. |
| 7050 `toAIChooserPopup` | Choose a civ to hand over to AI automation. | `AIAutoPlay.py`. |
| 7051 `abdicatePopup` | Confirm abdication / surrender control. | `AIAutoPlay.py`. |
| 7052 `pickHumanPopup` | Reassign human player slot (multi‑hand‑off). | (Likely AI Auto Play extended features). |
| 7060 `changeCivPopup` | Developer / debug civ swap wizard. | `ChangePlayer.py`. |
| 7061 `changeHumanPopup` | Switch which civ is human-controlled. | `ChangePlayer.py`. |
| 7062 `updateGraphicsPopup` | Force refresh of graphical assets after change. | `ChangePlayer.py`. |

**Routing Mechanism:**  
Modules call `customEM.setPopupHandler(ID, ["name", onOkHandler, onNoHandler])`. These integer constants thus form the shared protocol between definition space and event manager dispatch.

---

## 9. Revolution Watch Advisor Constant

```python
showTrend = 5
```
- Used in `RevolutionWatchAdvisor.getDeltaTrendText(city)` to determine sensitivity thresholds for labeling trends as IMPROVING / WORSENING / RAPIDLY WORSENING.
- Example logic (from snippet):
  - `trend > 10*showTrend` → “Rapidly Worsening” (red).
  - `trend > showTrend` → “Worsening” (orange).
  - `trend < -showTrend` → “Improving” (green).
  - Else → “Flat” (white).

Adjusting `showTrend` here changes *all trend classification UI* globally without editing the advisor screen itself.

---

## 10. Data Flow & Cross‑Module Interaction Map

| Aspect | Origin (This File) | Consumed By | Effect |
|--------|--------------------|-------------|--------|
| XML Symbol Strings | `sXML*` constants | `Revolution.py`, `RevUtils`, trait/building/tech evaluation modules | Convert to integer IDs to drive modifier scaling (nationality, religion, colonization factors). |
| City Template | `cityData` dict | `RevData.initCity()` | Seeds persistent per‑city revolution state; UI queries in watch advisor. |
| Player Template | `playerData` dict | `RevData.initPlayer()` | Tracks macro events & spawn scheduling for revolutions. |
| Factor Keys | `revIdxHistKeyList` | `RevData.getCityVal`, advisor screen, calculators | Harmonizes multi-module interpretable factor categories. |
| History Init | `initRevIdxHistory` | `RevData.initCity`, on‑demand fixups if key missing | Ensures backward save compatibility and consistent dict shape. |
| Threshold Constants | `revInstigatorThreshold`, etc. | `RevolutionWatchAdvisor`, `RevInstances`, revolt triggering logic | Drives trigger probability windows and UI severity text. |
| Popup IDs | numeric constants | `Revolution.py`, `RevEvents.py`, `AIAutoPlay.py`, `ChangePlayer.py` | Standardizes UI event routing. |
| Trend Constant | `showTrend` | `RevolutionWatchAdvisor` | Defines label boundaries for trend descriptions. |
| `RevoltData` Class | Class Definition | Popup creation/handling code (e.g. building payloads passed through network or event manager) | Encapsulates user decisions and scenario context for acceptance/decline logic. |

**Persistence Layer Dependency:**  
Although `RevDefs` merely defines templates, real storage occurs via `RevData.py` functions (`revObjectInit`, `revObjectGetVal`, etc.) which use `SdToolKit` (a Civ IV modding helper for storing custom data on game objects). Without these definitions, initialization would have no canonical schema, risking inconsistency or save corruption.

---

## 11. How This Affects In‑Game Behavior

1. **Revolt Risk Computation:**  
   - City revolution scores aggregate multiple local pressures whose categories are defined here. If a modder adds a new factor, they must update `revIdxHistKeyList` so UI/advisor and history tracking remain consistent.

2. **Player‑Level Revolutionary Episodes:**  
   - The ability to spawn new factions, record motherland ties, or schedule delayed uprising waves relies on `playerData` schema consistency.

3. **Dynamic Popups & Player Decisions:**  
   - Each user-facing intervention—bribing a city, choosing sides, accepting assimilation—is invoked through IDs defined here. Changing numbers could silently desynchronize handlers (breaking UI routing).

4. **Technology & Trait Gating:**  
   - The symbolic tech constants allow the system to ramp or damp categories at historically plausible milestones (e.g. nationalism growth heightens secession pressure; liberalism reduces theocratic unrest).

5. **Advisor Feedback Loop:**  
   - The Revolution Watch Advisor interprets the revolution index & factor contributions to present actionable guidance. This interpretability hinges on stable standardized keys and thresholds.

6. **Multiplayer / OOS Safety:**  
   - Comment clarifies `revReadyFrac` is only used for text. Actual logic (likely in `RevInstances` or `Revolution.py`) uses the integer thresholds, minimizing divergence risk across peers.

7. **Mod Extensibility / Maintainability:**  
   - Centralization here limits “magic numbers” scattered through logic modules. Tuning difficulty or pacing of revolutionary dynamics becomes a single-file edit operation.

---

## 12. Potential Edge Cases & Behavioral Nuances

| Area | Concern | Mitigation in Code |
|------|---------|--------------------|
| Backward saves adding new factor keys | Older saves may lack new keys in `RevIdxHistory`. | `RevData.getCityVal` (snippet) checks for missing keys and injects `[0]` while printing a warning (robustness). |
| Overwriting Template Mutably | Direct mutation of `cityData` or `playerData` template might affect future initializations if not copied. | `RevData.revObjectInit` likely copies the structure (not shown here). If it performed shallow copy, nested lists could be shared—however each value is immutable or independently assigned except `RevIdxHistory` which is re-initialized per city. |
| `specialDataDict` default arg | Using `dict()` as default param is normally risky (mutable default). | Safe here because constructor *immediately* assigns and never mutates the default in place across calls (usage pattern appears benign, but best practice would still be `None` → `{}` creation). |
| Hardcoded popup integers | Risk of collision with other mod components. | Chosen high (7000+ range) to avoid base game ID conflicts. Must remain unique across all added systems. |
| History length enforcement | `revIdxHistLen` defined but not enforced here. | Enforcement likely occurs where factor values are appended (external logic—modder must confirm). |

---

## 13. Extending or Modifying This File Safely

| Goal | Required Changes | Cross-File Impact |
|------|------------------|-------------------|
| Add new revolution factor (e.g. “Crime”) | Append `'Crime'` to `revIdxHistKeyList`; audit UI to display it. | Must update any advisor logic iterating keys; ensure calculation modules populate values. |
| Adjust pacing of revolts | Modify `revInstigatorThreshold`, `alwaysViolentThreshold`. | Rebalance interplay with probability rolls elsewhere (not visible here). |
| Add new popup type | Assign next free integer (≥7063) and add constant. | Set handler in appropriate event registration module. |
| Improve `RevoltData` | Convert to dataclass (Python 3) / enforce typed schema. | Widespread search for `specialDataDict` usage needed first. |
| Tweak trend sensitivity | Alter `showTrend`. | Immediately refines advisor classification boundaries. |

---

## 14. Summary Narrative (High-Level)

`RevDefs.py` is the *schema and constant anchor* for the Revolution subsystem: it does not execute revolutionary calculations itself but **defines the vocabulary** (factors, thresholds, tech triggers, trait references, UI channel IDs) through which all other modules communicate consistent revolutionary state.  
By keeping these declarations centralized:
- UI (Advisor screens & popups) and mechanics (risk evaluation, spawning, assimilation events) stay synchronized.
- Save compatibility and debugging are improved (warnings on unknown keys, clear thresholds).
- Modders gain a single tuning chokepoint for gameplay feel (how fast unrest escalates, how sharply trends are reported, etc.).

---

## 15. Known Direct Consumers (Confirmed by Search Results Provided)

From the function/tool search results you supplied (note: results may not be exhaustive—other files likely import `RevDefs` too):

| Consumer File | Usage Examples |
|---------------|----------------|
| `Revolution/Gameready/Revolution.py` | Popup handler registration (`revolutionPopup`, `revWatchPopup`...), tech ID resolution (`sXMLNationalism`, etc.). |
| `Revolution/RevEvents.py` | Registers `assimilationPopup`; integrates thresholds indirectly. |
| `Revolution/Gameready/AIAutoPlay.py` | Uses `toAIChooserPopup`, `abdicatePopup`. |
| `Revolution/Development/ChangePlayer.py` | Uses `changeCivPopup`, `changeHumanPopup`, `updateGraphicsPopup`. |
| `Revolution/RevData.py` | References `cityData`, `playerData`, `revIdxHistKeyList`, and `initRevIdxHistory()`. |
| `Screens/Advisors/RevolutionWatchAdvisor.py` | Uses `showTrend` and (through Revolution instance) threshold constants for UI text. |

(Additional modules almost certainly importing it include: `RevUtils.py`, `RevInstances.py`, `RevTraitsUtils.py`, `RevCivicsUtils.py`, `RevBuildingsUtils.py`, `RebelTypes.py`, and possibly event adapters.)

---

## 16. Glossary

| Term | Definition |
|------|------------|
| Revolution Index | Composite scalar measuring revolt pressure a city accumulates. |
| Local vs. National Factors | Local = city-level (happiness, nationality); national (not explicitly in this file) may include civ-wide war weariness, civic unrest. |
| Assimilation | Peaceful absorption mechanic (popup 7004) mitigating violent revolt outcomes. |
| Bribing | Paying costs to reduce or postpone revolt risk (popup 7006). |
| Secession | Act of a set of cities forming a new or joining an existing civ, represented via `RevoltData`. |
| Trend | Directional change in Revolution Index relative to moving average / previous values. |

---

## 17. Practical Example Walkthrough

1. A city suffers unhappiness and foreign culture pressure.
2. Game logic (external) recalculates new Revolution Index and updates per-factor lists stored under the keys from `revIdxHistKeyList`.
3. `RevolutionWatchAdvisor` queries `RevData.getCityVal(city,'RevIdxHistory')` → structure shaped by `RevDefs`.
4. Trend classification uses `showTrend`.
5. If index > `revInstigatorThreshold`, a `RevoltData` object might be built to present `revolutionPopup` (ID 7000).
6. If player chooses a peaceful resolution and conditions allow (index < `alwaysViolentThreshold`), logic dispatches peaceful branch; otherwise it escalates forcibly.

---

## 18. Risks of Misconfiguration

| Misconfiguration | Symptom |
|------------------|---------|
| Removing a key from `revIdxHistKeyList` without updating saved data logic | Advisor crashes or missing factor display; warnings emitted. |
| Changing popup IDs after a save | Pending popup events misrouted, causing hangs or wrong handler invocation. |
| Setting `revInstigatorThreshold` lower than UI assumptions | Excessive early revolts, difficulty spike. |
| Omitting new factor initialization in `initRevIdxHistory()` | KeyError in display or trend functions. |

---

## 19. Recommendations for Future Refactoring

1. Replace mutable default argument in `RevoltData.__init__` (`specialDataDict=dict()`) with `None` guard.
2. Convert threshold constants into a small dataclass or namespace object to clarify grouping (optional readability gain).
3. Implement an explicit function in `RevDefs` for returning a deep copy of `cityData` and `playerData` templates to avoid accidental shared references if future nested mutables are added.
4. Add docstring metadata mapping each factor key to its exact computation site (forward reference index).
5. Expand a versioning field (e.g. `REV_DEFS_VERSION`) allowing migration routines to adjust old save data gracefully.

---

## 20. Concluding Statement

`RevDefs.py` is the Revolution system’s declarative backbone. It does not “do” gameplay directly but makes the rest of the system *possible and coherent*. Every in‑game revolution popup, advisor insight, or revolt probability calculation relies implicitly on the stable definitions provided here. Correct understanding and careful extension of this file are essential for maintaining game balance and preventing desynchronization or UI malfunction in Caveman2Cosmos’ complex revolution mechanics.

