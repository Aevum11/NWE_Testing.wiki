# Caveman2Cosmos: `EnhancedTechConquest.py` — Exhaustive Technical & Gameplay Analysis

Repository: [caveman2cosmos/Caveman2Cosmos](https://github.com/caveman2cosmos/Caveman2Cosmos)  
File Path: `Assets/Python/EnhancedTechConquestUtils/EnhancedTechConquest.py`  
Config File Referenced: `Assets/Caveman2Cosmos Config.ini` (section `[Enhanced Tech Conquest]`)  
Config URL: https://github.com/caveman2cosmos/Caveman2Cosmos/blob/450677670cf01194e6176a2aed08815c636c86be/Assets/Caveman2Cosmos%20Config.ini  
Source URL (file): https://github.com/caveman2cosmos/Caveman2Cosmos/blob/450677670cf01194e6176a2aed08815c636c86be/Assets/Python/EnhancedTechConquestUtils/EnhancedTechConquest.py  

Note: The code search results used earlier only showed part of the file and did not surface symbols like `SystemPaths`. Search results are limited and may not reveal every occurrence in the repository UI search interface; this analysis therefore also relies on the full file content you provided directly.

---

## 1. High-Level Purpose

`EnhancedTechConquest.py` implements a feature that grants the conquering civilization partial (or sometimes full) research progress ("beakers") toward technologies when it captures a city through conquest. The amount and distribution of this technology transfer are dynamically influenced by:

- Configuration values (tunable via `Caveman2Cosmos Config.ini`).
- How far behind the conquering player is in total number of technologies relative to the defeated civilization for that city.
- The captured city’s population (with a bonus if it is/was a capital).
- A diminishing returns attenuation across multiple eligible technologies.
- Whether the technologies are immediately researchable (prerequisites satisfied) or not.

The system simulates "knowledge acquisition" and cultural/scientific absorption through conquest—rewarding players for seizing advanced opponents’ cities, but in a controlled, probabilistic, and parameterized way.

---

## 2. External Dependencies & Imports

### 2.1 `from CvPythonExtensions import *`
- This is the Civilization IV SDK Python extension module (provided by the game engine / DLL).
- Provides core classes & enums used:
  - `CyGlobalContext()`
  - `CyGame`
  - `CyTranslator`
  - `CyPlayer`
  - `CyTeam`
  - Enumerations like `CommerceTypes` and `ColorTypes`.
- Implicitly supplies:
  - `GC.getNumTechInfos()`
  - `GC.getTechInfo(iTech)`
  - `GC.getCommerceInfo(CommerceTypes.COMMERCE_RESEARCH)`
  - `CyTeam.isHasTech`
  - `CyPlayer.canResearch`
  - `CyTeam.getResearchCost`
  - `CyTeam.getResearchProgress`
  - `CyTeam.changeResearchProgress`
  - `CyPlayer.getTotalPopulation`
  - `CyPlayer.isHuman`
  - `CyPlayer.isNPC`
  - `city.getPopulation()`, `city.isCapital()`, `city.getName()`, `city.getX()`, `city.getY()`
  - `GC.getInfoTypeForString("COLOR_GREEN")`

### 2.2 `import CvUtil`
- Likely located at `Assets/Python/CvUtil.py`.
- Provides utility helpers (standard in Civ4 modding).
- Used here only for `CvUtil.sendMessage(...)` to notify human players.

### 2.3 `import SystemPaths`
- Not surfaced via the earlier lightweight symbol search.
- Likely a mod utility module that defines `modDir` (the base mod directory path).
- Used to build the path to the INI configuration file:
  - `SystemPaths.modDir + "\\Assets\\Caveman2Cosmos Config.ini"`

### 2.4 `import ConfigParser`
- Standard Python 2 module for INI-style configuration parsing.

### 2.5 Runtime Objects Created
- `GC = CyGlobalContext()` — global context accessor.
- `GAME = GC.getGame()` — game state (RNG, turn, etc.).
- `TRNSLTR = CyTranslator()` — for localized text (accessing XML-based game text).

---

## 3. Global Configuration Variables

Set inside `loadConfigurationData()`:

| Variable | Meaning (as implemented) | Source INI Key | Fallback Default |
|----------|--------------------------|----------------|------------------|
| `g_bCheckPrereq` | If True, only technologies with all prerequisites met (immediately researchable) can receive progress. If False, techs without prereqs met may still be considered (but see logic caveat below). | `Check Prereq` | True (if not set or malformed) |
| `g_iBasePercentOffset` | Flat base scaling for percentage of tech cost converted into progress. Baseline value before dynamic additions. | `Base Percent Offset` | 0 |
| `g_iPopPercent` | Weight factor for population-based influence (0 or less disables population contribution). | `Population Percent` | 15 |
| `g_iTechBehindPercent` | Weight factor per technology the conqueror is behind the defeated team. | `Techs Behind Percent` | 300 |
| `g_iFinalModifier` | Final multiplicative adjustment to computed beakers (+100 doubles, -50 reduces via an alternative formula). | `Final Modifier` | 100 |

These are "percent-like" but used in custom formulas, not always as direct percentages.

---

## 4. Function: `loadConfigurationData()`

### 4.1 Role
Loads and normalizes configuration values from `Caveman2Cosmos Config.ini`.

### 4.2 Detailed Steps
1. Imports `SystemPaths` and builds file path.
2. Creates `ConfigParser.ConfigParser()` and reads file.
3. For each expected key under section `[Enhanced Tech Conquest]`:
   - Retrieves raw string.
   - Validates via `.isdigit()` for numeric ones.
   - Converts and assigns to module-level globals.
4. Boolean normalization:
   - Accepts `"False"`, `"false"`, `"0"` → `False`; everything else → `True`.
5. Provides fallback defaults if malformed.
6. Prints a diagnostic multi-line summary (`print sprint`) — intended for Python 2 logging to console / logs.

### 4.3 Observations & Edge Cases
- Assumes `loadConfigurationData()` is called before any function that references the globals. If not, `onCityAcquired` would raise `NameError`.
- No exception handling around file access; if file missing, `Config.read()` silently yields a parser with no values: all lookups still attempted (would likely raise `NoSectionError` if the section doesn't exist). However, this is not guarded. In practice the mod ensures the file exists.
- Uses `isdigit()` → excludes negative numbers (so negative values in config are not recognized even though commentary allows negative `Base Percent Offset` and `Final Modifier`). This is a logical mismatch:
  - Example: Config comment says negative `Base Percent Offset` acts as offset; but if user sets `-5`, `.isdigit()` returns False → value reverts to fallback (0). Thus negative configuration values are effectively impossible with current validation logic.
  - Same for `Final Modifier` (comments mention negative halves output, but code disallows negative input via `.isdigit()`).
- Enhancement Opportunity: Replace `.isdigit()` with a robust signed integer parser (e.g., try/except `int()`).

---

## 5. Class: `EnhancedTechConquest`

Provides one method relevant to event handling.

### 5.1 Method: `onCityAcquired(self, argsList)`

#### 5.1.1 Expected Invocation Context
Likely invoked by the mod’s event management system (`CvEventManager`) when a city changes hands. Standard Civ4 event param pattern:
`argsList = (iOwnerOld, iOwnerNew, cityObject, bConquest, bTrade, bAutoRaze)`

#### 5.1.2 Early Guards
1. `if not argsList[3]: return`
   - Only proceed if `bConquest == True`. Peaceful trades / flips / autoraze exits early.

2. Initializes `fBasePercent = g_iBasePercentOffset`.
   - If `fBasePercent < 1` AND `g_iTechBehindPercent < 1`: returns immediately — no potential scaling basis.

3. Retrieves new owner `CyPlayerN` and returns if `CyPlayerN.isNPC()` (prevents Neanderthals / barbarians / non-standard participants from benefiting).

#### 5.1.3 Local Setup
- Normalizes `iPopPercent` (forces non-negative).
- Gets old player, old team, new team references.
- Retrieves `bCheckPrereq`.
- Prepares two candidate lists: `aList0` and `aList1`.
  - `aList0`: Technologies immediately researchable (prereqs met).
  - `aList1`: Technologies not immediately researchable OR partially progressed under controlled weighting logic.

#### 5.1.4 Technology Scanning Loop
For each technology index `iTech` in range `GC.getNumTechInfos()`:

Conditions to consider a tech:
- Skip if new team already has tech.
- Skip if old team does NOT have the tech.
- Skip if `CyPlayerN.canResearch(iTech, False, False)` is False (cannot ever research—e.g., disabled by game rules).
- If passes above, increment `iTechsBehind`.

Immediate researchability:
- `bImmediateTech = CyPlayerN.canResearch(iTech, True, True)`
  - Using `True, True` flags (likely includes prereq & maybe no-trade rules).

Prereq enforcement:
- If `bCheckPrereq` and not `bImmediateTech`: continue (skip)—prerequisites strictly enforced.

Cost calculation:
- `iCost = CyTeamN.getResearchCost(iTech)`
- `iRemaining = iCost - CyTeamN.getResearchProgress(iTech)`

Distribution into lists:
- If `bImmediateTech` → `aList0.append((iTech, iCost, iRemaining))`
- Else (non-immediate or prereqs ignored):
  - Weighted partial contributions based on how much remains:
    - > 66% remaining: `(iRemaining / 3)`
    - > 50% remaining: `(iRemaining / 2)`
    - > 33% remaining: `(iRemaining*2/3)`
    - Else: `(iRemaining - 1)`
  - Appended as `(iTech, iCost, adjustedRemainingFragment)`

##### Subtle Design Point
Even when `g_bCheckPrereq` is False, the code still REQUIRES `aList0` to be non-empty later (`if not aList0: return`).  
Thus: If no immediately researchable techs are found, **no progress is granted at all**, even if there are many future-locked techs.  
This may be intentional (must learn at least one "active" tech via conquest) or an oversight.

#### 5.1.5 Post-Loop Checks
- If `aList0` is empty → return (see above caveat).
- Scale base: `fBasePercent += iTechsBehind * g_iTechBehindPercent / 100.0`
  - Each tech behind adds `(g_iTechBehindPercent / 100)` * base unit.
- If `fBasePercent < 1`: abort.

#### 5.1.6 Population Factor
If `iPopPercent` non-zero:
```
iPopulation = city.getPopulation() + 1
fForce = iPopPercent * (1 + city.isCapital()) * iPopulation / (100.0 * (CyPlayerO.getTotalPopulation() + iPopulation))
```
Interpretation:
- Bigger captured city relative to total old population ⇒ larger effect.
- Capital bonus: `1 + city.isCapital()` doubles weight if capital.
- This is effectively a fractional modifier scaled against the old empire’s population size.

#### 5.1.7 Multi-Tech Attenuation Setup
If total considered techs (`iTechs = len(aList0) + len(aList1)`) > 1:
```
fBase = iTechs / 4.0
fAttenuation = 100.0 / fBase
```
These are later used in the divisor for distributing diminishing returns across sequential tech awards.

#### 5.1.8 Processing Loop
While either list has entries:
1. Prefer randomly chosen tech from `aList0` while it has elements.
   - Uses `GAME.getSorenRandNum(iLen0, "random")` (Civ4 RNG seeded).
2. When `aList0` exhausted, pull from `aList1` randomly.
3. If `aList1` tech becomes researchable mid-loop (due to previous grant finishing prereqs? Not likely directly here) and `bGotTech` is true, recomputes remaining progress.

#### 5.1.9 Percent Computation
Population-adjusted percent:
- If population weighting enabled:
  `fPercent = fBasePercent + fBasePercent * fForce`
- Else:
  `fPercent = fBasePercent`
- If `fPercent <= 0`: skip or abort depending branch.

#### 5.1.10 Beaker Calculation
For multiple techs:
```
fBeakers = iCost * fPercent / (20*(iTechs-1) + fAttenuation * (iCount + fBase))
```
Variables:
- `iCount`: how many techs have already been processed (including possibly ones skipped due to low beakers? increment occurs after awarding).
- Denominator grows with:
  - Base term: `20 * (iTechs - 1)` (more total tech options drastically reduce per-tech payout).
  - Attenuation: scaled by order in which the tech is processed.
- For a single tech:
  `fBeakers = iCost * fPercent / 100`

#### 5.1.11 Final Modifier Application
```
if g_iFinalModifier > 0:
    fBeakers = fBeakers * (100 + g_iFinalModifier) / 100
elif g_iFinalModifier < 0:
    fBeakers = fBeakers * 100 / (100 - g_iFinalModifier)
```
Issue:
- For negative modifier `M = -50`, formula becomes `fBeakers * 100 / (100 - (-50)) = fBeakers * 100 / 150 = fBeakers * 0.666...`
- Mathematically correct reduction, but asymmetric implementation:
  - Positive path: `(100 + M)/100`
  - Negative path: `100 / (100 - M)` instead of `(100 + M)/100`
- For `M = -50`, intended might be `0.5×`; actual is `0.666...`.
- For `M = -100`, denominator becomes 200 → halves; while comment in INI says `-100 will halve`, but that only matches this path if `M = -100` (works). For `-50`, mismatch with intuitive "halve proportionally".

#### 5.1.12 Rounding & Capping
- `iBeakers = int(fBeakers)` (truncates toward zero; no rounding).
- If `iBeakers < 1`: skip (small fractional results get discarded).
- Cap at `iRemaining`; if capping occurs on an immediate tech (`bFirstList` True) and exhausted remaining progress, flag `bGotTech = True` (used for later recalculations on deferred techs).
  - NOTE: It does not explicitly handle awarding the *finishing* of the tech (no popup logic here; that is likely handled elsewhere in the game engine when research progress meets or exceeds cost).

#### 5.1.13 Applying Progress
Uses:
```
CyTeamN.changeResearchProgress(iTech, iBeakers, iOwnerNew)
```
This adds progress at the team level (important in Civ4 where techs are team-shared among members).

#### 5.1.14 Messaging
If the conquering player is human:
- Accumulates lines:
  `* Tech Name <-> X (beaker symbol)`
- Text key references:
  - Success Key: `TXT_KEY_ENHANCED_TECH_CONQUEST_SUCESS` (note: likely a misspelling of "SUCCESS").
  - Failure Key: `TXT_KEY_ENHANCED_TECH_CONQUEST_FAIL`
- Sends message with:
  - Button icon: `GC.getCivilizationInfo(CyPlayerO.getCivilizationType()).getButton()`
  - Color: `COLOR_GREEN`
  - Location: city tile coordinates (message pinned to map location).

---

## 6. Gameplay Effects Summary

| Aspect | Effect |
|--------|--------|
| Scope | Triggers only on conquest (not trades, flips, autoraze). |
| Reward Type | Partial or full research progress toward technologies not yet known but known by the defeated team. |
| Tech Eligibility | Must be unknown to conquering team; must be known by old team; must be researchable in principle by conquering player. If config enforces prereqs, only currently unlockable techs count. |
| Behind Gap Scaling | More techs you are behind → Boosts `fBasePercent`. |
| Population Scaling | Larger captured city relative to old empire’s total population adds multiplicative weight. Capitals double this city-based weight component. |
| Randomization | Random selection order within two priority tiers (immediate ≥ deferred). |
| Diminishing Returns | Multiple candidate techs greatly dilute per-tech allocation via denominator formula. |
| Strategic Implication | Encourages conquering advanced and populous empires rather than only expanding over backward ones. Rewards timing against more advanced foes. |
| Potential Limitation | If no immediately researchable tech is available, no progress is granted even if future techs could be progressed (even with prereq check disabled). |
| Communication | Player receives detailed list of awarded tech progress after each successful conquest. |

---

## 7. Mathematical / Algorithmic Deep Dive

### 7.1 Effective Percent
If population weighting active:
```
fPercent = fBasePercent * (1 + fForce)
fForce = iPopPercent * (1 + isCapital) * (cityPop + 1) / (100 * (oldTotalPop + cityPop + 1))
```
- `fForce` is roughly proportional to:
  - (City Population / Former Empire Population)
  - Amplified by `iPopPercent`
  - Double-weight if capital.
- As old empire total population grows, marginal contribution of each city declines.

### 7.2 Tech-Gap Incorporation
```
fBasePercent = g_iBasePercentOffset + (iTechsBehind * g_iTechBehindPercent / 100.0)
```
- If `g_iBasePercentOffset = 0`, `g_iTechBehindPercent = 222` (example from provided config):
  - Each tech behind adds 2.22 "percent units" before other scaling.
- This base is then the anchor of all further computations.

### 7.3 Multi-Tech Division (Diminishing Factor)
For N total candidate techs (immediate + deferred):
```
fBase = N / 4.0
fAttenuation = 100 / fBase = 400 / N
Denominator for kth processed tech = 20*(N-1) + fAttenuation*(k + fBase)
```
Interpretation:
- Large N inflates base denominator drastically (`20*(N-1)`).
- `k` grows sequentially, further reducing marginal returns on later draws.
- Early draws more valuable; random order introduces variance but keeps weighting fair across runs.

### 7.4 Example (Hypothetical)
Assume:
- N = 5 techs.
- fBase = 5 / 4 = 1.25
- fAttenuation = 100 / 1.25 = 80
- Denominators as `k` increases (k starts at 0):
  - `20*(5-1) = 80` base
  - Term per iteration: `80 * (k + 1.25)`
    - k=0: 80 + 80*1.25 = 80 + 100 = 180
    - k=1: 80 + 80*2.25 = 80 + 180 = 260
    - etc.
- Strong early emphasis.

---

## 8. Edge Cases & Potential Bugs / Issues

| Category | Description | Impact | Suggested Fix |
|----------|-------------|--------|---------------|
| Negative Config Values Ignored | `.isdigit()` disallows negatives though comments encourage them. | User confusion; inconsistent docs vs behavior. | Replace with `try: int(val)` parsing. |
| Mandatory Immediate Tech | No progress if `aList0` empty even when `g_bCheckPrereq = False`. | Feature underutilized in "ignore prereqs" mode. | Allow fallback to `aList1` if `aList0` empty when prereq checking disabled. |
| Asymmetric Final Modifier | Negative path uses `100 / (100 - M)` instead of `(100 + M)/100`. | Non-linear scaling vs expectation for most values except -100. | Standardize on `(100 + g_iFinalModifier)/100.0`. |
| Integer Division Truncation | e.g. `iRemaining / 3`, `iRemaining / 2` in Python 2 truncates. | Smaller than intended partial awards (bias downward). | Use float division: `/ 3.0` etc. |
| Possible Division by Zero? | Guards ensure `fBasePercent >= 1` at time of division. | Likely safe. | None needed. |
| No Safeguard if Config Missing | Missing `[Enhanced Tech Conquest]` section could raise. | Load crash in edge installs. | Wrap lookups with try/except or `Config.has_option`. |
| Typo in Translation Key | `TXT_KEY_ENHANCED_TECH_CONQUEST_SUCESS` (missing second C). | Inconsistent localization entry naming. | Correct spelling across code + XML. |
| Lack of Logging on Skip | Return paths silent (e.g. NPC, no immediate tech). | Harder to debug user complaints. | Add debug prints under a verbosity toggle. |
| Capital Double Weight | `(1 + city.isCapital())` doubles entire population factor for capital. | Strong capital exploitation potential if config high. | Confirm design intent. |

---

## 9. Data Flow / Control Flow Summary

1. (Initialization) → `loadConfigurationData()` sets globals.
2. (Event) → City conquered triggers `onCityAcquired(argsList)`.
3. (Validation) → Check conquest, NPC, base viability.
4. (Scan Techs) → Build candidate lists `aList0` (immediate) and `aList1` (deferred) while counting gap.
5. (Abort Conditions) → If no immediate techs → exit.
6. (Compute Scaling) → Base percent augmented by tech gap; compute population modifier if active.
7. (Prepare Attenuation) → If multiple techs, set diminishing parameters.
8. (Loop) → Randomly process techs:
   - Compute percent.
   - Compute beakers with attenuation.
   - Apply final modifier.
   - Clamp to remaining.
   - Apply progress.
   - Track awarded tech lines.
9. (Messaging) → If human: send localized success/failure message.

---

## 10. Related Resources & Affected Systems

| System | Interaction |
|--------|-------------|
| Research System | Grants direct `changeResearchProgress` at team level — can complete technologies. |
| Event Messaging | Uses `CvUtil.sendMessage` to push UI event to player. |
| Localization | Requires text keys in XML (GameText). |
| Configuration | Controlled via INI; mod maintainers balance feature externally. |
| RNG | Tech selection order uses game RNG seed (replay determinism preserved). |
| Difficulty / Balance | Encourages offensive play against advanced civs rather than only expansion through weaker neighbors. |

---

## 11. Modding & Extension Considerations

| Goal | Approach |
|------|----------|
| Make non-immediate techs awardable when alone | Remove `if not aList0: return` OR conditionally bypass when `g_bCheckPrereq == False`. |
| Support Negative Offsets | Replace `.isdigit()` with robust parsing using `int()` inside try/except. |
| Add Logging | Introduce a `LOG_ENHANCED_TECH_CONQUEST` flag and print reasons for early exits. |
| Rebalance Population Impact | Adjust formula to use sqrt(pop) or logistic scaling. |
| Improve Fairness | Replace randomness with weighted distribution by cost or strategic value (military / era). |
| UI Enhancement | Provide popup summarizing techs progressed and percent-of-cost. |

---

## 12. Example Walkthrough (Hypothetical Scenario)

Situation:
- Conqueror is 10 techs behind.
- Config (example):  
  - `Base Percent Offset = 0`  
  - `Techs Behind Percent = 222` → base = `0 + 10 * 2.22 = 22.2`
  - `Population Percent = 543`
  - City pop = 12, old empire total pop = 150, not capital.
  - `fForce = 543 * 1 * 13 / (100 * (150 + 13)) = 7059 / 16300 ≈ 0.433`
  - `fPercent = 22.2 * (1 + 0.433) ≈ 31.83`
- Single tech scenario:
  - `fBeakers = cost * 31.83 / 100 ≈ 0.3183 * cost`
  - With `Final Modifier = 0` → unchanged.
  - If cost = 3000 → ~954 beakers (truncated to 954).
- Multi-tech scenario would significantly reduce per-tech yield due to denominator inflation.

---

## 13. Performance Considerations

- Iterates over all technologies every conquest — acceptable because number of techs, while large in C2C (far more than vanilla), is still manageable relative to event frequency.
- Random removal from lists (`pop(index)`) is O(n) worst-case; can be optimized by shuffling list once and popping from end.
- No caching of "techs behind" state across cities — recalculated per event (accurate but not amortized).

---

## 14. Reliability & Determinism

- Uses game RNG → deterministic under Civ4's seed-managed replay system.
- Order of tech award influences later weighting and potential unlock chain scenarios (though prereq unlocking mid-loop is rarely exploited here because new prereqs from partial progress aren't instantly granted; only full tech completions do that).

---

## 15. Summary of Strengths & Weaknesses

| Strengths | Weaknesses |
|-----------|------------|
| Configurable and tunable via external INI file. | Negative values in config not actually honored due to `.isdigit()`. |
| Integrates population and tech-gap for nuanced scaling. | Hard gate requiring at least one immediate tech even if prereq check disabled. |
| Diminishing returns prevents runaway snowball. | Asymmetric and confusing final modifier math. |
| Randomization increases replay variance. | Integer truncation loses fractional intent. |
| Uses existing Civ4 notification pipeline. | Lack of explicit debug / logging instrumentation. |

---

## 16. Potential Refactor Sketch (Conceptual)

(Not executed code—purely explanatory.)

```
Pseudocode:
if not conquest: return
eligibleTechs = collectTechs(oldTeamHas & newTeamLacks & canEverResearch)
if prereqRequired:
    immediate = [t for t in eligibleTechs if canResearchNow(t)]
    future = []
else:
    immediate = [t for t in eligibleTechs if canResearchNow(t)]
    future = [t for t in eligibleTechs if not canResearchNow(t)]
if not immediate and not prereqRequired:
    allow progress on future anyway
computeBasePercent(...)
computePopulationFactor(...)
attenuateAndDistribute(...)
applyFinalModifier(...)
awardProgress(...)
notifyPlayer(...)
```

---

## 17. Exhaustive Line / Block Commentary

| Code Segment | Purpose |
|--------------|---------|
| `from CvPythonExtensions import *` | Import all game API classes/enums. |
| `import CvUtil` | For `sendMessage`. |
| `GC = CyGlobalContext()` etc. | Initialize global handles to core runtime objects. |
| `def loadConfigurationData():` | One-time (expected) config setup. |
| `global g_bCheckPrereq ...` | Prepare to assign module-level globals. |
| `import SystemPaths` | Access base mod directory path for INI file. |
| `path = SystemPaths.modDir + ...` | Build absolute path to configuration file. |
| `Config = ConfigParser.ConfigParser()` | Parser instance creation. |
| `Config.read(path)` | Load the INI file. |
| Retrieval of each key | Each config piece read, validated, and coerced. |
| Each `.isdigit()` guard | Validity checks (flawed for negatives). |
| `sprint = ... print sprint` | Outputs current operational configuration for debugging. |
| `class EnhancedTechConquest:` | Encapsulation for event-driven method. |
| `def onCityAcquired(self, argsList):` | Main logic executed on city conquest. |
| `if not argsList[3]: return` | Ensure only conquest triggers progression. |
| Set `fBasePercent` & early exit | Avoid heavy work if both base & scaling disabled. |
| Player/Team lookups | Acquire new/old owner contexts. |
| `if CyPlayerN.isNPC(): return` | Exclude NPC/barbarian-style factions. |
| Build tech candidate lists | Analyze all techs to determine potential gains. |
| Partition into `aList0` / `aList1` | Separate immediate vs deferred and apply fractional weighting. |
| `if not aList0: return` | Hard requirement for at least one immediate tech. |
| `fBasePercent += ...` | Incorporate tech gap scaling. |
| Population factor computation | Introduce city-relative effect if enabled. |
| Attenuation setup | Prepare for diminishing returns across multiple techs. |
| Loop & random selection | Fair randomized order with priority. |
| `fBeakers` calculation | Core distribution formula. |
| Final modifier adjustment | Post-scaling tweak (asymmetric). |
| Clamp & apply progress | Safeguard against over-crediting. |
| Human messaging assembly | Build user-facing narrative of rewards. |
| `CvUtil.sendMessage(...)` | Display result in-game with UI binding. |

---

## 18. Localization & UI Dependencies

- Text keys used must exist in XML (e.g., `Assets/XML/Text/...`):
  - `TXT_KEY_ENHANCED_TECH_CONQUEST_SUCESS`
  - `TXT_KEY_ENHANCED_TECH_CONQUEST_FAIL`
- The presence of a typo in "SUCESS" suggests either:
  - Matching XML uses same typo (works but non-standard).
  - Or message would fail to localize (fall back to raw key).

---

## 19. Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|-----------|
| Uninitialized globals (if `loadConfigurationData` not called) | Low (likely called during mod init) | High (NameError) | Ensure explicit import-run sequence. |
| Misconfigured INI (typo in section) | Medium | Crash during config load | Add defensive `has_section` checks. |
| Balance exploits (farm weak but advanced civ capitals) | Situational | Medium | Tune `Techs Behind Percent` & `Population Percent`. |
| Player confusion (inconsistent negative config doc) | High if customizing | Low–Medium | Fix parsing & documentation alignment. |

---

## 20. Recommendations

1. Replace all `.isdigit()` checks with safe integer parsing supporting negatives.
2. Revisit the negative `g_iFinalModifier` formula to maintain symmetry.
3. Consider awarding progress even when only non-immediate techs exist if `Check Prereq = False`.
4. Add optional verbose logging (guarded by a config toggle).
5. Document the diminishing returns formula explicitly in the INI comments.
6. Fix translation key spelling for consistency.
7. Replace repetitive integer divisions with float-aware operations to avoid truncation bias.

---

## 21. Conclusion

`EnhancedTechConquest.py` is a specialized subsystem that injects adaptive, configurable technology progress rewards upon city conquest. Its design balances:
- Fairness (diminishing returns).
- Strategic depth (population + tech gap scaling).
- Randomness (non-deterministic tech ordering).
- Player feedback (detailed human-readable summaries).

A few implementation inconsistencies (negative value handling, asymmetrical final modifier, reliance on immediate tech availability) present opportunities for refinement, but the underlying framework is robust and extendable within Civ4’s modding paradigm.

---

## 22. Quick Reference (Cheat Sheet)

| Concept | Formula / Condition |
|---------|---------------------|
| Base Percent | `g_iBasePercentOffset + (iTechsBehind * g_iTechBehindPercent / 100.0)` |
| Population Factor | `fForce = iPopPercent * (1 + isCapital) * (pop+1) / (100*(oldTotalPop + pop + 1))` |
| Effective Percent | `fBasePercent * (1 + fForce)` (if population active) |
| Multi-Tech Denominator | `20*(N-1) + (100 / (N / 4.0)) * (iCount + N/4)` |
| Single Tech Beakers | `cost * fPercent / 100` |
| Final Modifier (current) | `>0: * (100+M)/100`, `<0: * 100/(100 - M)` |
| Award Cap | `min(iBeakers, iRemaining)` |
| Abort If | Not conquest, NPC, no base scaling, no immediate techs |

