# Caveman2Cosmos – RebelTypes.py Deep-Dive

## Table of Contents
1. Overview
2. File Purpose in the Mod Ecosystem
3. Import Analysis
4. Global Data Structures
5. Function-Level Breakdown
6. Civilization ID Resolution Block
7. Rebel Mapping Assignment Block
8. How This Data Is Consumed In-Game
9. Interaction with Revolution System Options (Config + UI)
10. Selection Algorithm Walkthrough (End‑to‑End Flow)
11. Fallback Logic and Art Style Substitution
12. Edge Cases, Omissions, and Mod Extensibility Considerations
13. Performance / Design Observations
14. Risks and Potential Improvements
15. Glossary of Referenced External APIs
16. Trace of Related References (Cross-File)
17. Summary


---

## 1. Overview

`Assets/Python/Revolution/RebelTypes.py` defines a **static preference mapping** from each “mother” civilization to a list of *candidate rebel civilization types* that may emerge during a revolution event in the Caveman2Cosmos (C2C) mod’s Revolution subsystem.  
It is *not* a dynamic AI routine; it is a data-preparation helper whose sole public effect is populating the global list `RebelTypeList`.

When enabled (via the user option “RebelTypes”), this mapping constrains which unused civilization slots are eligible for spawning new breakaway / revolutionary factions. If disabled, the system falls back to art style similarity or (ultimately) any available civ.

---

## 2. File Purpose in the Mod Ecosystem

Within the **Revolution feature set**, the game sometimes needs to spawn a new civilization (e.g., secession, civil war, cultural independence). The spawning logic (implemented primarily in `Revolution.py`) must choose:
- Which dormant (never-used or previously eliminated) civilization “type” will be instantiated.
- A leader combination that is legal and unused.

`RebelTypes.py` supplies a curated, historically flavored candidate list to bias these choices, producing emergent narratives such as:
- Egypt spawning Arabia or Persia-themed rebels.
- England spawning the United States as a splinter.
- Rome spawning Byzantium, Carthage, or Celtic breakaways.

It thereby enhances immersion and plausibility, while still allowing fallback to generic or style-based assignment if constraints (availability, option toggles) eliminate all preferred options.

---

## 3. Import Analysis

### Import Statement
```python
from CvPythonExtensions import CyGlobalContext
```

#### Associated File / Module:
- `CvPythonExtensions` is part of the Civilization IV Python extension interface supplied by the game engine (not pure-Python within this repository). It exposes wrapped C++ game core types.
  - It typically resides as a compiled module or stub in the base game environment; the repository does not necessarily contain its source (that lives in the game SDK or is dynamically provided).
- `CyGlobalContext` is a factory accessor used to reach global game definitions (civilizations, leaders, art styles, counts, etc.).

#### Purpose in This File:
- Obtain a singleton-like context (`GC = CyGlobalContext()`) whose methods:
  - `getNumCivilizationInfos()` – iteration bound for all possible civ templates.
  - `getInfoTypeForString(name)` – resolve string keys (e.g., `'CIVILIZATION_BABYLON'`) into integer indices.
  - This ensures the mapping uses the *current mod-defined enumerations*, remaining robust to internal ordering.

No other imports exist in this file. All other symbols are local to the module.

---

## 4. Global Data Structures

### `RebelTypeList`
- Declared at module top:
  ```python
  RebelTypeList = []
  ```
- After `setup()` runs:
  - It becomes a list of length `GC.getNumCivilizationInfos()`.
  - Each element is itself a list (possibly empty) of civilization type indices.
  - Index position = “motherland” civilization type ID.
  - Value list = preferred rebel civ type IDs (all equally weighted).

### Mutability / Lifecycle:
- Rebuilt from scratch each time `setup()` is called.
- No caching mechanism or “already built” guard; the Revolution process calls `RebelTypes.setup()` on each invocation when the option is active (see Section 8), recomputing identically.

---

## 5. Function-Level Breakdown

### `setup()`
Signature: `def setup():`

Purpose:
- Reinitialize and repopulate the global `RebelTypeList`.
- Bind local integer identifiers for a curated subset of civilization XML keys.
- Assign specific preference arrays to certain civilizations.

Execution Steps (chronological):

1. Reset global:
   ```python
   global RebelTypeList
   RebelTypeList = []
   ```
   Ensures a clean slate (discarding any old state).

2. Acquire global context:
   ```python
   GC = CyGlobalContext()
   ```

3. Pre-size the list with empty arrays:
   ```python
   for iCiv in xrange(GC.getNumCivilizationInfos()):
       RebelTypeList.append([])
   ```
   After this loop, `RebelTypeList[i]` is an empty list for every valid civilization index, preventing index errors during later direct assignments.

4. Resolve civilization names to IDs:
   ```python
   iArabia = GC.getInfoTypeForString('CIVILIZATION_ARABIA')
   ...
   iZulu   = GC.getInfoTypeForString('CIVILIZATION_ZULU')
   ```
   This forms a *local alias layer* mapping semantic names to integer IDs.

5. Assign rebel preference lists:
   ```python
   RebelTypeList[iArabia] = [iEgypt, iPersia, iOttoman, iBabylon, iSumeria, iAssyria]
   ...
   RebelTypeList[iZulu]   = [iMali, iArabia, iEgypt, iEthiopia]
   ```

6. End of function. No return value; relies on side effect.

Error Handling:
- None explicit. If `getInfoTypeForString` fails (normally returns -1 if the tag is absent), assignments would target index `-1`, corrupting last element. Assumes all tags exist.

---

## 6. Civilization ID Resolution Block

This block is purely *symbol resolution*—transforming constant-like XML identifier strings into integer indices. It is crucial for resiliency against changes in enumeration ordering. The mod includes far more civilizations than base BtS; **only the civilizations explicitly listed here receive curated rebel mappings**. Others will retain the initially assigned empty lists.

Observations:
- Some tags reflect renamed or consolidated civs (e.g., `CIVILIZATION_SIOUX` stored in `iNativeAmerica`).
- Mix of classical (Babylon, Sumeria), medieval (Byzantium, Holy Roman), and broader world civs (Khmer, Mali, Zulu).
- Omits many C2C-added civs (e.g., if mod includes additional prehistoric, fantasy, or modern micro-nations) → those civs would have no bespoke rebel mapping.

---

## 7. Rebel Mapping Assignment Block

Format guideline is explicitly documented above the mapping:

```python
# Format is:
# RebelTypeList[iHomeland] = [iRebel1, iRebel2, iRebel3]
# ...
# All rebel types in the list are equally likely.
```

Mappings reflect:
- Cultural / geographic adjacency (e.g., Persia lists Ottomans, India, Mongolia, Greece).
- Colonial relationships (England → United States, India, Zulu).
- Historical schisms (Rome → Byzantium, Greece).
- Linguistic/ethnic/cultural proximities (Aztec ↔ Maya ↔ Inca; Greece ↔ Byzantium/Hittites/Persia).

No weighting mechanism: selection uniform across filtered `availableCivs` subset (see Section 8).

If the final computed candidate pool (after filtering for availability) is empty, control passes back to fallback logic in `Revolution.py`.

---

## 8. How This Data Is Consumed In-Game

### Primary Consumer
`Assets/Python/Revolution/Gameready/Revolution.py`, method `chooseRevolutionCiv(...)`.

Relevant Excerpts (abridged for focus):

```python
if self.bRebelTypes:
    RebelTypes.setup()
...
rebList = RebelTypes.RebelTypeList[iCiv]
for civType in rebList:
    if civType in availableCivs:
        chosenCivs.append(civType)

if chosenCivs:
    availableCivs = chosenCivs
```

Flow Integration:

1. Revolution system evaluates a list of cities undergoing revolt (`cityList`).
2. Determines `availableCivs`: civ templates unused by any active or “ever alive” player (snippet shows exclusion logic).
3. Determines a “context civ” (`iCiv`): either the dominant culture player in the city (if at war & culturally strong) or the current owner’s civilization type.
4. If Rebel Types option is enabled:
   - Calls `RebelTypes.setup()` (rebuild every time).
   - Pulls `rebList` for `iCiv`.
   - Intersects with currently unused civs → narrows `availableCivs`.
5. If result is empty AND Rebel Types is disabled OR produced no candidates:
   - Optionally uses art style proximity if `bArtStyleTypes` is enabled.
6. Randomly selects one civ from final `availableCivs`:
   ```python
   newCivIdx = availableCivs[GAME.getSorenRandNum(len(availableCivs), 'Revolution: pick unused civ type')]
   ```
7. Filters leader choices to unused valid leaders for that civ (or any, if unrestricted leaders option active).
8. Creates new player:
   ```python
   GAME.addPlayer(newPlayerIdx, newLeaderIdx, newCivIdx, False)
   ```

### Practical In-Game Effect
When a revolution spawns:
- Instead of arbitrary or purely aesthetic (art style) civ selection, the game picks a thematically appropriate breakaway state.
- Enhances narrative plausibility (e.g., a Persian rebellion spawning “Ottomans” vs. something unrelated like “Zulu”).

---

## 9. Interaction with Revolution System Options (Config + UI)

### Configuration Source
`Assets/Config/Revolution.xml` includes:
```xml
<option id="RebelTypes" key="RebelTypes" type="boolean" default="True" ... />
<option id="ArtStyleTypes" key="ArtStyleTypes" type="boolean" default="True" ... />
```

### UI Exposure
`Assets/Python/BUG/Tabs/RevDCMOptionsTab.py` builds a debug/settings panel:
```python
self.addCheckbox(screen, col1, "Revolution__RebelTypes")
self.addCheckbox(screen, col2, "Revolution__ArtStyleTypes")
```

### Flag Use
Within `Revolution.py`, internal booleans (`self.bRebelTypes`, `self.bArtStyleTypes`) gate logic:
- `self.bRebelTypes = True` → call `RebelTypes.setup()` and attempt curated mapping.
- `self.bRebelTypes = False` but `self.bArtStyleTypes = True` → pick by cultural or owner art style.
- Both False → any available civ (subject to availability and previous-civ reuse constraints).

---

## 10. Selection Algorithm Walkthrough (End‑to‑End Example)

Example Scenario: A set of English cities revolt.

1. System collects revolt cities and computes potential new civ slots not currently active.
2. Option `RebelTypes = True`.
3. `RebelTypes.setup()` reconstructs mappings.
4. `iCiv = iEngland`.
5. `rebList = [iUnitedStates, iIndia, iZulu, iNetherlands, iCelt]`.
6. Filter this list against `availableCivs`:
   - Suppose only `UnitedStates`, `Celt`, `Zulu` are unused.
7. `availableCivs` shrinks to those three.
8. Random uniformly weighted pick among those three.
9. Leader selection performed.
10. New civ spawns, inheriting cities per revolution logic (not defined in this file).

If no elements survived filtering:
- Fallback to art style groups (if enabled) → e.g., other European civs with same art style.
- If still empty → any remaining civ.
- If absolutely none remain → (earlier code path) spawn Barbarians (seen in snippet: `return [GC.getPlayer(GC.getBARBARIAN_PLAYER()), bIsJoinWar]`—outside RebelTypes, but part of consumption logic).

---

## 11. Fallback Logic and Art Style Substitution

Inside `chooseRevolutionCiv` (when Rebel Types disabled or produce zero matches):

- `similarStyleCivs`: Civs sharing art style with the dominant culture player (if a cultural war context).
- `similarOwnerStyleCivs`: Civs sharing art style with the owner civ.
- If `self.bArtStyleTypes` and `similarStyleCivs` non-empty → prefer those.
- Else if `self.bArtStyleTypes` and `similarOwnerStyleCivs` non-empty → use those.
- Else → unfiltered `availableCivs`.

Thus, `RebelTypes` is a *first-tier thematic filter*; art style is a *second-tier aesthetic fallback*.

---

## 12. Edge Cases, Omissions, and Mod Extensibility Considerations

| Case | Behavior / Consequence |
|------|------------------------|
| Civ not listed in mapping | Its index remains mapped to an empty list → cannot restrict selection → falls through to art style or broader pools. |
| Tag resolution failure (typo / removed civ) | `getInfoTypeForString` might return -1; assignment would write to `RebelTypeList[-1]` (last element). Silent corruption possible. |
| Non-deterministic repeated calls | `setup()` is pure and idempotent; repeated calls cost minor CPU but produce identical structure. |
| Expanded civ roster (C2C adds many) | Mapping becomes progressively incomplete over mod evolution unless updated. |
| Mod user disables RebelTypes | Entire file effectively inert aside from import overhead. |
| Performance on large map with many revolts | Overhead minimal; dominated by revolution logic elsewhere. |

---

## 13. Performance / Design Observations

- Complexity: O(Nciv) each call (Nciv = number of civilization infos) for initialization; negligible relative to broader simulation.
- Potential Micro-Optimization: Cache a boolean “initialized” flag and rebuild only if civ definitions changed or if mapping needs dynamic adaptation (currently static → safe to cache).
- Maintainability: Hard-coded lists require manual sync with additions/removals of civilizations; could be externalized into XML for data-driven maintenance.

---

## 14. Risks and Potential Improvements

| Category | Issue | Suggested Improvement |
|----------|-------|-----------------------|
| Data Integrity | Silent -1 index corruption risk | Validate `getInfoTypeForString` results; assert non-negative IDs. |
| Maintainability | Hard-coded lists | Move to XML config (e.g., `RebelMappings.xml`) and parse once. |
| Extensibility | Static historical model only | Allow weighting (e.g., frequency modifiers) or era-conditional mapping. |
| Performance | Repeated rebuilds | Add guard: only build once unless forced refresh. |
| Player Feedback | Hidden logic | Optionally show potential rebel candidates in Revolution Advisor UI. |
| Mod Evolution | New civs lack mapping | Provide fallback auto-generation using geography/culture tags if available. |

---

## 15. Glossary of Referenced External APIs

| Symbol | Source (Engine) | Purpose in Context |
|--------|------------------|--------------------|
| `CyGlobalContext()` | Civilization IV Python API | Access global definition tables and enumerations. |
| `getNumCivilizationInfos()` | CyGlobalContext | Returns total civ template count. |
| `getInfoTypeForString(tag)` | CyGlobalContext | Resolves XML identifier to internal int ID. |
| `getCivilizationInfo(idx)` | CyGlobalContext | Fetches a civilization info object (used elsewhere, e.g., for art style). |
| `getArtStyleType()` | CivilizationInfo object | Returns art style enum for fallback grouping. |
| `GAME.getSorenRandNum(n, context)` | Global game object (not in this file) | Uniform random integer [0, n). |
| `GAME.addPlayer(...)` | Game engine | Instantiates a new player slot with civ + leader. |

---

## 16. Trace of Related References (Cross-File)

| File | Relevance | Key Usage |
|------|-----------|-----------|
| `Assets/Python/Revolution/RebelTypes.py` | Source definition | Provides `RebelTypeList` and `setup()`. |
| `Assets/Python/Revolution/Gameready/Revolution.py` | Consumer | Calls `RebelTypes.setup()`, reads `RebelTypeList[iCiv]`, filters `availableCivs`. |
| `Assets/Config/Revolution.xml` | Configuration | Declares boolean option `RebelTypes` (default True) and related `ArtStyleTypes`. |
| `Assets/Python/BUG/Tabs/RevDCMOptionsTab.py` | UI / Player Control | Exposes toggles `Revolution__RebelTypes` and `Revolution__ArtStyleTypes` in debug/options UI. |
| (Engine module) `CvPythonExtensions` | External API | Supplies `CyGlobalContext` used for IDs & counts. |

The interplay of these components forms a pipeline:

Config (XML default) → UI toggle (BUG tab) → Revolution system internal flags (`self.bRebelTypes`) → On revolt event → `RebelTypes.setup()` → `RebelTypeList` read → Candidate civ narrowing → New civ instantiation.

---

## 17. Summary

`RebelTypes.py` is a concise but pivotal data-initialization module that injects historical flavor into the Caveman2Cosmos Revolution mechanic. Its sole deliverable, `RebelTypeList`, maps origin civilizations to a curated set of plausible rebel successors. When the corresponding option is enabled, this mapping directly biases which dormant civilization template is resurrected during a secession or independence event.

The module:
- Uses the engine’s global context to remain enumeration-agnostic.
- Rebuilds its list on every revolution civ selection (safe but slightly redundant).
- Defers *all* selection, validation, and spawning logic to `Revolution.py`.
- Cooperates with alternative fallback systems (art style matching) if no curated match is available.

Opportunities exist to harden (ID validation), externalize (data-driven configs), and enrich (weighting, dynamic era rules) the system, but in its current form it reliably enforces a layer of thematic plausibility with minimal code footprint.

