# Caveman2Cosmos: `NaturalWonder_EM.py` – Exhaustive Technical Analysis

## 1. File Identity & Purpose

**File:** `Assets/Python/Platyping/NaturalWonder_EM.py`  
**Primary Role:** Event hook module that connects the Civilization IV event system (the "Event Manager") to Natural Wonder discovery logic implemented in the companion module `NaturalWonders.py`.

This file is deliberately minimal: it defines a single active event handler (`onPlotRevealed`) and (currently) contains two commented-out stubs for city-related events (`onCityBuilt`, `onCityRazed`). Its function is to forward relevant game events to the `NaturalWonders.NaturalWonders` class so that Natural Wonder mechanics (first discovery rewards, cinematic popups, notifications, etc.) are executed at the correct time.

---

## 2. Imported Modules and Their Roles

### 2.1 `from CvPythonExtensions import *`
This import brings in **all symbols** from the Civilization IV Python API extension module bundled with the game engine. Commonly imported objects include (but are not limited to):

- `CyGlobalContext` → access to global definitions (Features, Bonuses, Teams, Players, Game configuration).
- `CyMap`, `CyPlot`, `CyPlayer`, `CyTeam` → world and entity abstractions.
- Enumerations like `ButtonPopupTypes`, `ColorTypes`.
- Utility wrappers for iteration and type-safe access to game data.

Because it uses a wildcard `*`, every exposed symbol becomes available in the module namespace. This file itself does not directly call any of those symbols, but the delegated call into `NaturalWonders.NaturalWonders().checkReveal` makes heavy use of many of these Civ4 API objects (analyzed below).

### 2.2 `import NaturalWonders`
This imports the sibling Python module:
- **File:** `Assets/Python/Platyping/NaturalWonders.py`
- **Class Used:** `NaturalWonders`
- **Responsibilities of Imported File:**
  - Placement algorithm for Natural Wonders during map initialization (`placeNaturalWonders`).
  - Discovery handling when a plot becomes visible to a team (`checkReveal`).
  - Internal configuration (gold reward for first discovery, special treatment for multi-tile wonders, latitude constraints).
  
The event module acts as an adapter layer, ensuring that when a plot is newly revealed, the `checkReveal` routine runs.

---

## 3. Full Source (For Context)

```python
## Sid Meier's Civilization 4
## Copyright Firaxis Games 2006
##
## CvEventManager
## This class is passed an argsList from CvAppInterface.onEvent
## The argsList can contain anything from mouse location to key info
## The EVENTLIST that are being notified can be found

from CvPythonExtensions import *
import NaturalWonders

def onPlotRevealed(argsList):
    pPlot = argsList[0]
    iTeam = argsList[1]

    NaturalWonders.NaturalWonders().checkReveal(pPlot, iTeam)

'''
def onCityBuilt(argsList):
    city = argsList[0]

    NaturalWonders.NaturalWonders().placeWonderBuilding(city)

def onCityRazed(argsList):
    city, iPlayer = argsList
    iOwner = city.findHighestCulture()

    NaturalWonders.NaturalWonders().findNewCity(city)
'''
```

---

## 4. Line-by-Line / Block-Level Breakdown

### Header Comments
```
## Sid Meier's Civilization 4
## ...
## CvEventManager
```
Indicates the file is part of (or structurally patterned after) the Civ4 event handling framework. The comments clarify that functions defined here are meant to be called by the central event dispatch system (normally `CvEventManager` or a derivative in modded environments).

### Imports
```
from CvPythonExtensions import *
import NaturalWonders
```
Explained above. The wildcard gives broad Civ4 API access; `NaturalWonders` module supplies the game logic.

### Function: `onPlotRevealed(argsList)`
This is the **only active function** in the file.

#### Signature Semantics
Civ4’s event system typically calls event handlers with a dynamically assembled list (`argsList`). For `onPlotRevealed`, the expected structure (by modding convention) is:
- `argsList[0]` → `CyPlot` instance (`pPlot`)
- `argsList[1]` → integer team ID (`iTeam`)

#### Body
```
pPlot = argsList[0]
iTeam = argsList[1]
NaturalWonders.NaturalWonders().checkReveal(pPlot, iTeam)
```
- Extracts the `CyPlot`.
- Extracts the team identifier.
- Instantiates a new `NaturalWonders` object and invokes its `checkReveal` method.

##### Object Instantiation Note
`NaturalWonders.NaturalWonders()` creates a new instance each invocation (no caching). The class is lightweight; it only sets configuration attributes in `__init__`:
```python
self.iFirstGold = 50
self.lBigWonder = ["FEATURE_PLATY_GREAT_BARRIER"]
self.lLatitude = [("FEATURE_PLATY_AURORA", 70, 90)]
```
This imposes negligible cost but could have been optimized via a singleton if invoked very frequently. As written, it is functionally correct.

### Commented-Out Functions (Dead / Legacy / Planned Code)
```
'''
def onCityBuilt(argsList):
    city = argsList[0]
    NaturalWonders.NaturalWonders().placeWonderBuilding(city)

def onCityRazed(argsList):
    city, iPlayer = argsList
    iOwner = city.findHighestCulture()
    NaturalWonders.NaturalWonders().findNewCity(city)
'''
```
These stubs suggest historical or planned features:
- `placeWonderBuilding(city)` – Not present in current `NaturalWonders` class (absent from the retrieved file). Possibly was intended to grant a city-based benefit/building when a city claims a Natural Wonder or is founded near one.
- `findNewCity(city)` – Possibly intended to relocate a benefit after razing, or trigger redistribution logic.

Because they are commented out AND the invoked methods do not exist in the current `NaturalWonders` implementation, they are inert. Leaving them commented prevents runtime exceptions.

---

## 5. Deep Trace Into `NaturalWonders.checkReveal`

Below is the relevant code from `NaturalWonders.py` (lines 85–151). (Only sections directly relevant to the call path initiated by `onPlotRevealed` are dissected.)

```python
def checkReveal(self, pPlot, iTeam):
    iFeature = pPlot.getFeatureType()
    if iFeature == -1: return

    CyTeam = GC.getTeam(iTeam)
    if CyTeam.isNPC(): return

    GAME = GC.getGame()
    if GAME.GetWorldBuilderMode(): return

    FeatureInfo = GC.getFeatureInfo(iFeature)
    sType = FeatureInfo.getType()
    if sType.find("FEATURE_PLATY_") == -1: return
```

### 5.1 Eligibility Filtering
- Aborts if no feature on the plot.
- Ignores NPC teams (non-playable or scripted AI factions).
- Suppresses behavior in WorldBuilder mode (map editing).
- Filters to only features with naming convention `FEATURE_PLATY_` (ensures only Natural Wonders trigger logic).

```python
    if sType in self.lBigWonder:
        bFound = False
        for x in xrange(pPlot.getX() - 1, pPlot.getX() + 2):
            for y in xrange(pPlot.getY() - 1, pPlot.getY() + 2):
                pAdjacentPlot = CyMap().plot(x, y)
                if x == pPlot.getX() and y == pPlot.getY(): continue
                if pAdjacentPlot.getFeatureType() == iFeature:
                    bFound = True
                    break
            if bFound: break
        if pAdjacentPlot.isRevealed(iTeam, False): return
```

### 5.2 Multi-Tile (“Big Wonder”) Handling
- For entries listed in `self.lBigWonder` (currently: Great Barrier Reef), the code:
  - Searches the 3×3 area centered on the revealed plot to find the companion tile of the 2‑tile wonder.
  - Tracks one adjacent tile holding the same feature.
  - After search, checks if that adjacent tile (`pAdjacentPlot`) is already revealed to the same team; if so, it returns early, preventing duplicate processing (so the discovery routine fires only once per wonder for the discovering team).

#### Potential Subtlety
`pAdjacentPlot` after the loops refers to the last iterated adjacent plot (the one breaking the loop). If no second tile is found (`bFound` stays False), the logic still proceeds to later code even though a multi-tile wonder assumption was made. However, because multi-tile configuration is controlled manually (list size = 1), risk is low unless map generation failed to place the second tile.

```python
    for iTeamX in xrange(GC.getMAX_PC_TEAMS()):
        if pPlot.isRevealed(iTeamX, False) and iTeamX != iTeam:
            bFirst = False
            break
        if sType in self.lBigWonder:
            if pAdjacentPlot.isRevealed(iTeamX, False) and iTeamX != iTeam:
                bFirst = False
                break
    else: bFirst = True
    if bFirst:
        iGold = self.iFirstGold * GC.getGameSpeedInfo(GAME.getGameSpeedType()).getSpeedPercent() /100
```

### 5.3 First Discovery Determination
- Iterates all playable teams.
- If any other team has already revealed the primary plot (or, for big wonders, the companion tile), sets `bFirst = False`.
- The `for/else` construct: the `else` block only executes if the loop completes with no `break`, hence `bFirst = True`.
- On first discovery, computes scaled gold reward:
  - `self.iFirstGold` (base = 50)
  - Multiplied by game speed percentage (e.g., 100, 150, etc.) and integer-divided by 100.

#### Edge Case
`bFirst` is only defined inside the loop or the `else` clause. The code paths guarantee definition before usage because:
- If loop breaks, it assigned `bFirst = False`.
- If it never breaks, `else` assigns `bFirst = True`.

```python
    import CvUtil
    TRNSLTR = CyTranslator()
    iPlayerAct = GAME.getActivePlayer()
```

### 5.4 Messaging Infrastructure
- Imports `CvUtil` locally (avoids global import cost unless a reveal event requires messaging).
- Prepares translator for localized text (keys in XML text resources).
- Captures active player ID to customize UI feedback.

```python
    for iPlayerX in xrange(GC.getMAX_PC_PLAYERS()):
        CyPlayerX = GC.getPlayer(iPlayerX)
        iTeamX = CyPlayerX.getTeam()
        if iTeamX != iTeam:
            if bFirst and iPlayerX == iPlayerAct:
                if CyTeam.isHasMet(iTeamX):
                    CvUtil.sendMessage(TRNSLTR.getText("TXT_KEY_MET_FIRST_WONDER",(GC.getTeam(iTeam).getName(), GC.getFeatureInfo(iFeature).getDescription())), iPlayerX, 12, bForce=False)
                else:
                    CvUtil.sendMessage(TRNSLTR.getText("TXT_KEY_NOT_MET_FIRST_WONDER",(GC.getFeatureInfo(iFeature).getDescription(),)), iPlayerX, 12, bForce=False)
            continue
        if iPlayerX == iPlayerAct:
            popupInfo = CyPopupInfo()
            popupInfo.setButtonPopupType(ButtonPopupTypes.BUTTONPOPUP_PYTHON_SCREEN)
            popupInfo.setData1(iFeature)
            popupInfo.setData3(3)
            popupInfo.setText("showWonderMovie")
            popupInfo.addPopup(iPlayerX)
            CvUtil.sendMessage(TRNSLTR.getText("TXT_KEY_WONDERDISCOVERED_YOU",(FeatureInfo.getDescription(),)), iPlayerX, 12, FeatureInfo.getButton(), ColorTypes(44), pPlot.getX(), pPlot.getY(), True, Tr[...]
        if bFirst:
            CyPlayerX.changeGold(iGold)
            if iPlayerX == iPlayerAct:
                CvUtil.sendMessage(TRNSLTR.getText("TXT_KEY_FIRST_FOUND_WONDER",(iGold,)), iPlayerX, 12, None, ColorTypes(44), bForce=False)
```

### 5.5 Player Loop (Notifications & Rewards)
- Iterates every player slot.
- Branches on whether the loop player’s team equals discovering team (`iTeam`).
- For other teams:
  - If this is a first discovery event AND the loop player is the active (human) player:
    - Displays contextual message:
      - If active player has met the discovering team: show one message variant.
      - If not met: show a neutral variant naming only the wonder (conceals discoverer).
- For the discovering team’s players:
  - If the active player: spawn a popup with:
    - `ButtonPopupTypes.BUTTONPOPUP_PYTHON_SCREEN`
    - Data payload referencing the feature (used by a Python UI screen named `showWonderMovie` presumably in another module).
    - Supplemental localized notification.
  - If `bFirst`: add gold to each discovering player (in team-shared scenarios) and message the active player about the gold reward.

#### UI / Text Keys (External XML Dependencies)
- `TXT_KEY_WONDERDISCOVERED_YOU`
- `TXT_KEY_FIRST_FOUND_WONDER`
- `TXT_KEY_MET_FIRST_WONDER`
- `TXT_KEY_NOT_MET_FIRST_WONDER`
These keys map to localized text defined in Civ4 XML text resource files (outside this Python code).

#### Visual / Audio Assets
- `FeatureInfo.getButton()` supplies an icon (DDS/texture) in standard Civ4 UI pipelines.
- `showWonderMovie` indicates there is a Python screen (not shown here) that likely plays a cinematic or static panel for the Natural Wonder.

---

## 6. How `NaturalWonder_EM.py` Affects Gameplay

| Aspect | Effect Introduced by This File (Indirectly via `NaturalWonders`) |
|--------|------------------------------------------------------------------|
| Discovery Recognition | Ensures Natural Wonder discovery logic runs the moment a tile becomes visible. |
| First Discovery Economy | Awards scaled gold (default 50 * speed%) to the first team revealing the wonder (including full multi-tile validation for large wonders). |
| Player Feedback | Initiates popup cinematic for the discovering active player; sends global messaging to others informing them contextually depending on diplomatic contact. |
| Immersion / Lore | Adds event narrative consistent with Wonders, differentiating natural formations from standard terrain features. |
| Multi-Tile Integrity | For defined multi-tile wonders (Great Barrier Reef) ensures discovery triggers only when the second tile is new, preventing double reward. |

---

## 7. Relation to Map Generation (`placeNaturalWonders`)
Even though `NaturalWonder_EM.py` does not call `placeNaturalWonders`, its event logic presumes that:
1. Natural wonder features were successfully placed pre-game (likely during map script finalization or an early game-start hook).
2. Feature types follow the naming convention `FEATURE_PLATY_*`.
3. Multi-tile wonders are properly generated with at least two adjacent plots.

If placement fails (e.g., only one tile of a multi-tile wonder exists), discovery logic might mis-handle adjacency assumptions (minor risk as described earlier).

---

## 8. Potential Design / Code Observations

| Observation | Detail | Impact | Severity |
|-------------|--------|--------|----------|
| Repeated Instantiation | Creates new `NaturalWonders()` every plot reveal. | Minor performance churn if many reveals happen in a single frame. | Low |
| Multi-Tile Adjacency Variable Scope | `pAdjacentPlot` used after loops even if `bFound` remains False. | Could reference last iterated plot arbitrarily. | Low (because configuration controlled) |
| Commented Stubs Out-of-Sync | Methods `placeWonderBuilding` / `findNewCity` not present in class. | Indicates deprecated feature or incomplete refactor. | Informational |
| Lack of Caching of Wonder Discovery State | Each reveal re-scans teams to determine first discovery. | Acceptable given small team count but not pre-optimized. | Low |
| Messaging Coupled to Active Player | Rewards messaging only beautified for active player; others quietly gain gold if MP team scenario. | Intended in Civ4 architecture. | None |
| No Safeguard for Duplicate Team Gold in Multi-Reveal | Early return for already revealed big wonder tile prevents duplicate; fine for single-tile wonders implicitly (since a feature is either seen or not). | Works as intended. | None |

---

## 9. Event Flow Summary (End-to-End)

1. A player’s unit moves / cultural border expands → a fogged plot becomes visible.
2. Core Civ4 engine fires a `plot revealed` event → event manager collects and calls `onPlotRevealed(argsList)`.
3. `NaturalWonder_EM.onPlotRevealed` extracts plot & team, then delegates to `NaturalWonders.checkReveal`.
4. `checkReveal`:
   - Validates feature & wonder classification.
   - Handles big wonder adjacency.
   - Determines first discovery status across teams.
   - Computes and grants gold if first.
   - Triggers cinematic popup & localized notifications.
5. Game state reflects reward; players are informed contextually.

---

## 10. Glossary of Key Entities

| Symbol | Type | Source | Purpose |
|--------|------|--------|---------|
| `NaturalWonders` | Class | `NaturalWonders.py` | Encapsulates logic for placement & discovery |
| `checkReveal` | Method | `NaturalWonders` | Handles discovery reward & messaging |
| `placeNaturalWonders` | Method | `NaturalWonders` | (Map init) Places features pre-game |
| `FEATURE_PLATY_*` | Feature Type Names | XML Feature definitions | Natural Wonder identifiers |
| `lBigWonder` | List[str] | Config | Multi-tile wonder list |
| `lLatitude` | List[Tuple] | Config | Latitude gating for some wonders |
| `iFirstGold` | int | Config | Base gold reward |
| `CyPopupInfo` | Class | Civ4 API | UI popup container |
| `CvUtil.sendMessage` | Function | Utility | Sends in-game message / alert |
| `CyTranslator` | Class | Civ4 API | Localizes text keys |
| `GC` | Global Context | Civ4 API | Access to definitions/data |
| `CyMap` / `CyPlot` | Civ4 API | World access | Spatial queries |
| `CyPlayer` / `CyTeam` | Civ4 API | Player/Team logic | Ownership, diplomacy |

---

## 11. Missing or External Dependencies (Not Present in Provided Snippets)

| Dependency | Purpose | Location (Probable) |
|------------|---------|---------------------|
| Feature XML (e.g., CIV4FeatureInfos.xml) | Declares `FEATURE_PLATY_*` artifacts | `Assets/XML/Terrain` |
| Text XML (Localization) | Provides `TXT_KEY_*` strings | `Assets/XML/Text` |
| Wonder Movie / Python Screen Handler | Implements `"showWonderMovie"` | Likely another Python module (e.g., `CvWonderMovieScreen.py` or a mod-added screen) |
| Map Generation Hook | Calls `placeNaturalWonders()` | Possibly in a custom event manager, map script, or game start initializer |

---

## 12. Practical Gameplay Impact

| Player Experience | Mechanic Enabled by This System |
|-------------------|----------------------------------|
| Exploration Incentive | Rewards early scouting with gold. |
| Discovery Drama | Popup cinematic reinforces significance. |
| Diplomatic Context | Different messages depending on contact state. |
| Strategic Information | Non-contact players learn that some wonder exists, but not always who found it. |
| Replay Value | Natural Wonders add spatial uniqueness each map. |

---

## 13. Summary

`NaturalWonder_EM.py` is a focused integration layer: it does not itself contain business logic but **ensures that Natural Wonder discovery mechanics activate at the precise gameplay moment a plot becomes visible to a team**. Its sole active function (`onPlotRevealed`) delegates to `NaturalWonders.checkReveal`, which:
- Validates the feature as a natural wonder.
- Prevents duplicate processing.
- Determines first discovery status.
- Awards scaled gold.
- Triggers UI feedback (popup + messages).
- Differentiates multi-tile wonders.

The commented-out city event stubs hint at prior or future expansions (city-based wonder interactions) but are currently dormant and unsupported by the imported class.

In effect, this file is a connective tissue piece that **bridges the Civ4 engine’s event system and the mod’s Natural Wonder feature set**, enabling a polished, lore-rich exploration reward loop.

---

## 14. Potential Enhancement Ideas (Non-intrusive Suggestions)

| Idea | Rationale |
|------|-----------|
| Cache a singleton instance of `NaturalWonders` | Avoid repeated instantiation cost (micro-optimization). |
| Defensive check on `bFound` for big wonders | Fail gracefully if malformed big wonder generation occurs. |
| Expand logged debug output (optional) | Assist modders testing new wonders. |
| Re-implement or remove obsolete commented city handlers | Reduce ambiguity in codebase. |

---

## 15. Final Dependency Chain (Triggered Path Only)

`Plot visibility change` → Civ4 engine event → Event Manager → `onPlotRevealed(argsList)` → `NaturalWonders.NaturalWonders().checkReveal(pPlot, iTeam)` → Civ4 API calls (`GC`, `CyMap`, `CyTeam`, `CyPlayer`, `CyPopupInfo`, `CvUtil`, `CyTranslator`) → UI + Reward Effects

