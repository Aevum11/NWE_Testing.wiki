# BarbarianCiv.py – Comprehensive, Exhaustive, Meticulous Breakdown

Repository: caveman2cosmos/Caveman2Cosmos  
File Path: `Assets/Python/Revolution/Gameready/BarbarianCiv.py`  
Context: Part of the “Revolution” / “BarbarianCiv” subsystem in the Caveman2Cosmos mod for Civilization IV: Beyond the Sword. This subsystem governs the dynamic emergence and evolution of civilizations from barbarian cities and the promotion of minor civilizations into full (major) civilizations.

---

## 1. Purpose and High-Level Function

`BarbarianCiv.py` implements logic that:

1. Periodically (each game turn) checks whether:
   - A barbarian city should "evolve" into a **new minor civilization** (spawned into an unused player slot or reincarnating a previously eliminated civ).
   - An existing **minor civilization** should graduate into a **major civilization** (gaining full diplomatic status, extra units, tech parity, gold, etc.).

2. Applies game policy constraints defined in a configurable options object (`RevOpt`)—particularly the so‑called "New World Policy" which controls whether civilizations may emerge or evolve in areas considered the "New World."

3. Calculates probabilities using game state metrics:
   - City population
   - Culture level
   - Original ownership
   - Area power / presence of major civs
   - Number of barbarian cities
   - Game speed scaling
   - Era scaling
   - Relative tech diffusion

4. Chooses appropriate:
   - Player slot
   - Civilization type
   - Leader
   - Techs to grant
   - Units to initialize
   - Culture and territorial conversion
   - Replay and interface notifications.

---

## 2. Imports and Their Sources

| Import Statement | Source File (Path) | Purpose / Usage |
|------------------|--------------------|-----------------|
| `from CvPythonExtensions import *` | (Provided by the Civ4 game engine; compiled extension) | Gives access to core game API: `CyGlobalContext`, `CyGame`, `CyMap`, type enums (e.g. `ReplayMessageTypes`, `UnitAITypes`, `GameOptionTypes`), `CyPlayer`, `CyTeam`, `CyCity`, etc. |
| `import SdToolKit as SDTK` | Likely `Assets/Python/SdToolKit.py` (Not retrieved in current session) | Used here only for `SDTK.sdObjectExists('Revolution', CyPlayerX)` to test whether a player slot has persistent Revolution system data stored; helps determine if a slot is "truly empty" vs previously used. |
| `from CvUtil import sendMessage` | `Assets/Python/CvUtil.py` (Retrieved) | Provides the `sendMessage` helper (line 215 in `CvUtil.py`) to post user‑visible messages. Used when promoting a minor civ into a major civ. |

### Functions Referenced from Imported APIs / Modules
- Civ4 DLL API (via `CvPythonExtensions`):
  - `CyGlobalContext()`: Access global definitions.
  - `GC.getBARBARIAN_PLAYER()`, `GC.getMAX_PC_PLAYERS()`.
  - Player / team methods: `getPlayer(i)`, `CyPlayer.isAlive()`, `isMinorCiv()`, `getNumCities()`, `getCapitalCity()`, `getTotalPopulation()`, `getPower()`, `initUnit()`, `changeGold()`, `setAlive()`, `getCivilizationDescription()`, `getCivilizationShortDescription()`, `getCivilizationAdjective()`, `getBestUnitType()`, etc.
  - Team methods: `CyTeam.setHasTech()`, `isHasTech()`, `setIsMinorCiv()`, `isHasMet()`.
  - Game methods: `GAME.addPlayer()`, `GAME.getSorenRandNum(range, key)`, `GAME.countCivPlayersAlive()`, `GAME.countCivTeamsAlive()`, `GAME.countKnownTechNumTeams(iTech)`, `GAME.getHighestEra()`, `GAME.getCurrentEra()`, `GAME.addReplayMessage(...)`, `GAME.getActivePlayer()`, `goldenAgeLength100()`.
  - Area / Map: `CyArea.getPower(player)`, `CyArea.getNumCities()`, `CyArea.getCitiesPerPlayer()`, `CyArea.getUnitsPerPlayer()`, `CyArea.getID()`, `MAP.getLandPlots()`, `MAP.getGridWidth()`, `MAP.getGridHeight()`.
  - City: `CyCity.getPopulation()`, `getCultureLevel()`, `getCulture(iPlayer)`, `getOriginalOwner()`, `setOriginalOwner()`, `getName()`, `getX()`, `getY()`, `plot()`, `setName()`, `setCultureTimes100()`, `changePopulation()`, `countHolyCities()`.
  - Plot: `CyPlot.setOwner()`, `CyPlot.getOwner()`, `plotDistance(x1,y1,x2,y2)`, `plot().units()`.
  - Enums: `ReplayMessageTypes.REPLAY_MESSAGE_MAJOR_EVENT`, `GameOptionTypes.GAMEOPTION_LEADER_UNRESTRICTED`, `DomainTypes`, `UnitAITypes`, `DirectionTypes`.
  - Speed / handicap lookups: `GC.getGameSpeedInfo(type).getSpeedPercent()`, `GC.getHandicapInfo(type).getBarbarianInitialDefenders()`.
  - Misc: `CyTranslator().getText(key, tuple)`.

- `SdToolKit.sdObjectExists(namespace, player)`:
  - Used to confirm whether a dead slot has Revolution subsystem data—if **not**, it is considered an "unused" slot you can reassign.

- `CvUtil.sendMessage`:
  - Later used for user notifications (converted minor civ becomes major).

---

## 3. Global Objects Established in the File

```python
GC = CyGlobalContext()
MAP = GC.getMap()
GAME = GC.getGame()
TRNSLTR = CyTranslator()
```

Purpose:
- Avoid repeated acquisition of global handles.
- Provide convenient aliases for performance and readability.

---

## 4. Class: BarbarianCiv

### 4.1 Constructor

```python
def __init__(self, customEM, RevOpt):
    self.RevOpt = RevOpt
    self.customEM = customEM
    self.BARBARIAN_PLAYER = GC.getBARBARIAN_PLAYER()
    self.MAX_PC_PLAYERS = GC.getMAX_PC_PLAYERS()
    self.customEM.addEventHandler("BeginGameTurn", self.onBeginGameTurn)
```

- `customEM`: Event manager (likely BugEventManager or a modded derivative) into which this class injects a handler for the `"BeginGameTurn"` event.
- `RevOpt`: Configuration / options object supplying dynamic tuning parameters:
  - Methods used throughout:  
    `getNewWorldPolicy()`, `getFormMinorModifier()`, `getBarbCivMaxCivs()`, `getMinPopulation()`, `getNewWorldErasBehind()`, `getBarbTechPercent()`, `getMilitaryStrength()`, `getCloseDist()`.
- Registers `onBeginGameTurn` so logic runs automatically at the start of each turn.

### 4.2 Event Handler Removal

```python
def removeEventHandlers(self):
    self.customEM.removeEventHandler("BeginGameTurn", self.onBeginGameTurn)
```

Allows disabling system dynamically (e.g. when unloading the subsystem or for debugging).

---

## 5. Turn Processing: `onBeginGameTurn`

High-level phases:

1. Promote **minor civs** to **major civs** if eligible.
2. Convert **barbarian cities** into **new minor civ players** if conditions and random roll succeed.

### 5.1 Minor → Major Promotion Loop

```python
for iPlayerX in xrange(MAX_PC_PLAYERS):
    CyPlayerX = GC.getPlayer(iPlayerX)
    if CyPlayerX.isAlive() and CyPlayerX.isMinorCiv():
        self.checkMinorCivs(iPlayerX, CyPlayerX, MAX_PC_PLAYERS)
```

- Iterates all possible player slots.
- For each alive minor civ, calls `checkMinorCivs`.

### 5.2 Early Exit if Form-Minor Disabled

```python
fMod = self.RevOpt.getFormMinorModifier()
if not fMod:
    return
```

- If forming new minor civs from barbarian cities is disabled (modifier zero), the rest is skipped.

### 5.3 Cap Check (Max Civs)

```python
maxCivs = self.RevOpt.getBarbCivMaxCivs()
if maxCivs < 1 or maxCivs > MAX_PC_PLAYERS:
    maxCivs = MAX_PC_PLAYERS
if GAME.countCivPlayersAlive() >= maxCivs: return
```

- Ensures dynamic civ spawning doesn’t exceed allowed civ count.

### 5.4 Barbarian Preconditions

```python
iPlayerBarb = self.BARBARIAN_PLAYER
CyPlayerBarb = GC.getPlayer(iPlayerBarb)
iNumCities = CyPlayerBarb.getNumCities()
if iNumCities < 2: return
```

- Needs at least 2 barbarian cities (prevents too early formation).

### 5.5 Scale Base Modifier

```python
fMod *= iNumCities ** .5
```
- Spawning chance scales sublinearly (square root) with number of barbarian cities.

### 5.6 Game Speed and Era Influence

```python
iFactorGS = GC.getGameSpeedInfo(GAME.getGameSpeedType()).getSpeedPercent()
iRange = 16*iFactorGS
iEra = GAME.getCurrentEra()
```

- `iRange` used later in RNG gate.
- Era influences minimum population threshold.

### 5.7 New World Policy and Population Gate

```python
iPolicy = self.RevOpt.getNewWorldPolicy()
iMinPop = self.RevOpt.getMinPopulation() + iEra
```

- Minimum population to consider a barbarian city for conversion grows with era (prevents premature elevation in earlier eras unless population is significant).

### 5.8 City Evaluation Loop

For each barbarian city (`CyCity`):

1. Skip if population < threshold.
2. Determine scenario (Old/New World & presence of major civ units/cities) via `getScenario`.
3. If New World and policy forbids emergence without major civ presence, skip.

#### Probability Assembly (`fOdds`)

```python
fOdds = 3*(1.0 + iPop - iMinPop)
if CyCity.getCultureLevel() > 0: fOdds += 16 * cultureLevel
if original owner != barbarian: fOdds += 50
fOdds += CyArea.getNumCities()
if bNewWorld and not bMajorCivUnits: fOdds /= 4.0
fOdds *= fMod
```

Components:
- Base: `3 * (1 + population surplus over minimum)`
- Culture level bonus (16 per level > 0).
- Bonus if the city once belonged to someone else (historical “memory”).
- Area density bonus.
- Penalty (divide by 4) if New World lacks major civ units.
- Global scaling: `fMod` (configured + sqrt of barbarian city count).

#### Random Gate

```python
if GAME.getSorenRandNum(int(iRange+fOdds), 'Barbarian city evolve') < fOdds:
    bNoGo = False
    break
```

Probability explanation:

Let:
- `R = iRange + fOdds`
- Success if `rand(0 .. R-1) < fOdds`
- Approximate probability = `fOdds / (iRange + fOdds)`

Because `iRange = 16 * speedPercent`, fast game speeds or large `iRange` reduce raw probability unless `fOdds` large.

Breaks after first success (only one city processed per turn for conversion attempt).

### 5.9 If No City Passed Probability

```python
if bNoGo: return
```

No civ formed this turn.

### 5.10 Player Slot & Civ Selection

Priority:

1. Highest culture dead civ in the selected city’s culture map (reincarnation).
2. Otherwise first fully unused slot (dead & never alive & no Revolution SD data).
3. If no slot: abort with warning.

If reincarnating:
- Collect all techs of that dead civ’s team (only if not New World).

If picking a new civ:
- Build list of claimed civ types by alive/dead players with a civ assigned.
- Build a list of unused playable civs.
- Narrow by matching art style to the top culture contributor if possible.
- Randomly select one.

### 5.11 Leader Selection

- Collect all leaders currently in use (alive players).
- If unrestricted leaders option is off, constrain to leaders allowed for the chosen civilization.
- Exclude NPC leaders (`isNPC()`).
- Randomly select from remaining.

### 5.12 Player Initialization

```python
GAME.addPlayer(iPlayer, iLeader, iCivType, False)
CyPlayer.setAlive(True, False)
CyTeam = GC.getTeam(CyPlayer.getTeam())
CyTeam.setIsMinorCiv(True)
```

Important notes:
- `addPlayer` resets player data; must be done before customizing.
- City ownership reassigned after setting alive status.
- Replay message recorded.
- Cultural conversion of the city occurs by transferring plot owner (invalidates previous `CyCity` pointer; code re-fetches capital).

### 5.13 Economic Startup

```python
iTemp = iFactorGS
if iEra and not (bNewWorld and not bMajorCivUnits):
    iTemp *= iEra + 1
CyPlayer.changeGold(iTemp)
```

- Startup gold scaled by game speed and era (unless penalized by isolated New World condition).

### 5.14 Tech Seeding

Two branches:

1. **New World**:
   - Grant all techs whose era ≤ `(currentEra - NewWorldErasBehind)`, constrained to those the player can research.
2. **Old World**:
   - Use `BarbTechPercent` threshold:
     - For each tech:
       - If reincarnated tech list contains it → auto grant.
       - Else compute `iKnownRatio = 100 * teamsThatKnowTech / totalTeams`.
       - If “close teams” (nearby civs from `getCloseCivs`), average global known ratio with local known ratio among those teams.
       - If `iKnownRatio >= iTechFrac` → grant.

### 5.15 Unit Class Determination

`getUnitsForPlayer` returns a 9-element list:

Order:
0. Best city defender (UNITAI_CITY_DEFENSE)
1. Best counter (UNITAI_COUNTER)
2. Best attacker (UNITAI_ATTACK)
3. Best city attack specialist (UNITAI_ATTACK_CITY)
4. Most mobile value (combat * moves)
5. Best worker
6. Best settler
7. Best explorer
8. Chosen merchant-type (freight, caravan, supply, early merchant) or fallback captive unit

Selection skips limited units and those barred by prerequisites (buildings, culture bonus resources, tech absence).

### 5.16 City Setup

`self.setupFormerBarbCity(...)`:
- Renames city with civ’s dynamic naming.
- Builds list of tiles in a radius up to 3 (diamond-like, using Chebyshev distance).
- Converts barbarian culture on each plot to the new civ with distance attenuation:  
  `newCult = oldCult * 4 / (4 + radius^2)`
- Converts barbarian land units in area:
  - If in city tile OR random roll passes (greater chance when closer).
- Transfers city culture and resets barbarian culture to zero.
- Adds free defenders based on `iDefenders` count.

### 5.17 Additional Units and Forces

- Base offensive units: `2 + era + iNumBarbDefenders`
- Modified if New World:
  - ×4 if bMajorCivCities
  - ×2 if bMajorCivUnits
  - ÷3 if isolated (no major presence)
- In Old World: may also grant settlers, workers (2), explorers (2), multiple merchants depending on era.

Final offensive allocation:
- Chooses among counter, generic attack, city attack, mobile units.
- Loops until required number created; each gains experience:  
  `iEra + rand(2*(iEra+1))`

### 5.18 Messaging

- Replay message: `TXT_KEY_BARBCIV_FORM_MINOR`
- Player messages go to humans who are:
  - Debug mode players
  - Owners of close civ teams
  - Or can see the city tile
- Uses translator text concatenation.

---

## 6. Scenario Evaluation: `getScenario(CyArea)`

Returns:
`[bNewWorld, bMajorCivCities, bMajorCivUnits]`

Logic:
- Aggregates:
  - `iPowerArea` = sum of area power contributions.
  - `fPowerPlayer` = sum of total player power.
  - `iCount` = number of alive players.
- Flags:
  - `bMajorCivCities` if any non-minor civ has city in area.
  - `bMajorCivUnits` if any non-minor civ has at least units in area (if cities already found, units assumed).
- Size modifier:
  - `fSizeMod = (totalLandPlots / areaTiles) ** 0.9`
  - Small landmasses reduce the threshold for being considered “Old World.”
- New World definition:
  - `bNewWorld = iPowerArea * fSizeMod < fPowerPlayer / iCount`
  - If no players (`iCount == 0`), defaults to True (considered New World).
  
Effects:
- Influences:
  - Whether barbarian cities can evolve.
  - Tech seeding behavior.
  - Unit bonuses.
  - Extra constraints under New World Policy.

---

## 7. Nearby Teams: `getCloseCivs(iPlayer, CyArea, iX, iY)`

- Computes a distance threshold:
  - `self.RevOpt.getCloseDist() * (defaultPlayersForWorldSize - 1)`
- For each other player with at least one city in the same area:
  - Gets capital distance: `plotDistance(newCity, theirCapital)`
  - If within threshold, adds their team ID to result list (no duplicates).

Use Cases:
- Tech diffusion weighting (local known ratio).
- Message visibility filtering.

---

## 8. Unit Selection: `getUnitsForPlayer(iPlayer, CyTeam)`

Procedure:
1. Iterate all unit types:
   - Skip limited units.
   - Skip non-land.
   - Skip with building prereqs.
   - Skip if prerequisite bonus is a cultural bonus class.
   - Skip if player cannot train.
2. Track the strongest (by combat or derived value) for:
   - Defender (city defense AI)
   - Counter (UNITAI_COUNTER)
   - General attacker
   - City attacker
   - Mobile (combat * moves)
3. Fill missing entries with the first found valid unit (`iStd`).
4. Append:
   - Best worker / settler / explorer types (via `getBestUnitType`).
5. Determine merchant-like unit from list:
   - Check sequentially freight, supply train, caravan, early merchant.
   - Verify tech prerequisites (main + AND techs).
   - Fallback to `UNIT_CAPTIVE_MILITARY` if none valid.
6. Replace any remaining `-1` with fallback.

Outcome: 9-element list used for spawning.

---

## 9. Converting a Barbarian City: `setupFormerBarbCity(...)`

Actions:
- Renames city to a fresh name from `CyPlayer.getNewCityName()`.
- Gathers plots within Chebyshev radius 3, handling map wrapping.
- For each plot:
  - Transfer proportion of barbarian culture to new civ (distance falloff).
  - Convert barbarian units (guaranteed if city tile; probabilistic outward).
- City culture reassigned fully (times100 precision).
- Adds free defenders.

Design Notes:
- Cultural falloff formula emphasizes nearest tiles, preventing instant broad acquisition.
- Unit conversion simulates local militias joining.

---

## 10. Promoting Minor Civ: `checkMinorCivs(...)`

Path if minor civ is evaluated each turn.

### 10.1 Scenario & Policy Checks

- If New World and policy restricts:
  - Policy codes:
    - 1: Contact with major civ needed to become major (plus odds).
    - 2: Same as 1 but requires major units present for emergence (applies to some logic).
    - 3: No civ emergence unless Old World civ units present.
    - 4: Like 3 but requires cities instead of units.
  - In promotion: If `iPolicy > 3` and no major civ cities → abort.
  - Else if `iPolicy > 1` and no major civ units → abort.

### 10.2 Contact-Based Odds Accumulation

Variables:
- `odds` accrues from major civ contacts (50 each).
- `iTemp` accrues from minor civ contacts (5 each) later added to `odds`.

Also adds:
- `12 * numCities`
- `+ totalPopulation`
- `+ 32 * holyCities`
- `+ (numMilitaryUnits / (4 * targetNumCitiesForWorldSize))`
- `+ 4 * wondersScore` (wondersScore uses 20 per wonder internally, so this is 80 per wonder effectively—very impactful)

Threshold:
- Must reach ≥ 512 before random test.

Random promotion test:
```python
iFactorGS = gameSpeedPercent
if GAME.getSorenRandNum(40*iFactorGS + odds, 'minor2major') < odds:
    # success
```
Probability ≈ `odds / (40*speed + odds)` after crossing threshold.

### 10.3 Low Score Adjustment (Old World Only)

Intent:
- Detect whether this minor civ is below an average minus the minimum’s offset (a kind of relative weakness detection).
Implementation anomaly:
```python
iMinScore = ""
if iScore < iMinScore:
    iMinScore = iScore
```
In Python 2, comparing int and string yields a consistent ordering but semantically meaningless; this is likely a BUG. Intended initialization should be a large sentinel (e.g., `iMinScore = 1 << 30`) or `None`. As written, `iMinScore` remains `""`, so `iScore < iMinScore` is never true, leaving `iMinScore` invalid; subsequent expression:
```python
(GAME.getPlayerScore(iPlayer) < (iScoreSum - iMinScore) / iCount)
```
This causes implicit coercion error risk or unintended arithmetic (string in numeric expression) — would raise `TypeError` in Python 2 when subtracting string from int. However, if never executed due to branch logic specifics or unreachable path (rare?), game may mask it. This is a likely oversight that should be corrected.

### 10.4 Upgrade Benefits (If New World OR Low Score)

Grants:
- Additional converted barbarian cities within:
  - Distance limit: `(highestEra + 10) * (1 + 3*bNewWorld) * defaultPlayers / 8`
- Each adopted city:
  - Converted with `setupFormerBarbCity`
  - Gets population +1 change
  - Worker / explorer / merchants if available
- Capital bonuses:
  - Additional workers
  - Mixed military units (assembled from a multi-frequency list)
  - Experience scaling `iEra + rand(2*(iEra+1))`
- Great Persons:
  - A weighted random draw pool including prophets, artists, merchants, statesmen, hunters, general(s), scientist, engineer, spy, doctor.
  - Maximum count: `int((iEra + 2)**0.8)` (sublinear scaling).
- Gold: `2 * gameSpeedPercent * (era + 1)`
- Golden Age: `GAME.goldenAgeLength100()/100` turns (normalized from 100-based length).
- Team flag set: `CyTeam.setIsMinorCiv(False)`

### 10.5 Notifications

- Replay log: `TXT_KEY_BARBCIV_MINOR_SETTLE`
- Active player:
  - If they ARE the promoted civ: message `TXT_KEY_BARBCIV_FULL_CIV`
  - Else if they have met the civ: "Word spreads..." variant.
- Uses `sendMessage` from `CvUtil`.

---

## 11. Policy Interaction Summary (RevOpt)

| RevOpt Method | In-File Role |
|---------------|--------------|
| `getFormMinorModifier()` | Base probability multiplier; 0 disables barbarian → minor civ spawning. |
| `getBarbCivMaxCivs()` | Cap on total living civ players allowed before preventing new minor civ birth. |
| `getNewWorldPolicy()` | Controls emergence and promotion gating conditions in New World areas. |
| `getMinPopulation()` | Base minimum population for barbarian city eligibility (modified by era). |
| `getNewWorldErasBehind()` | Determines how many eras behind New World civs are seeded with techs. |
| `getBarbTechPercent()` | Percent threshold for tech diffusion (Old World spawning case). |
| `getMilitaryStrength()` | Scales number of free military units (defenders + offensive). |
| `getCloseDist()` | Determines local radius for close civ teams affecting tech diffusion & messaging. |

---

## 12. Probability & Scaling Formulas

| Scenario | Formula |
|----------|---------|
| Barbarian City Evolution Chance (approx) | `fOdds / (16*speedPercent + fOdds)` (after composition of `fOdds`). |
| Evolution Base Odds | `fOdds = 3*(1 + (pop - minPop)) [+ culture bonuses + area bonuses + original owner bonus] * modifiers`. |
| New World Isolation Penalty | Divide `fOdds` by 4 if no major civ units present and it's New World. |
| Minor→Major Success Check | If `odds >= 512` AND `rand(0 .. 40*speed + odds - 1) < odds`. |
| Close Civ Distance Scale | `closeDistSetting * (defaultPlayersForWorldSize - 1)` |
| Merchant Count (spawned for Old World new minor civ) | `2 + 2*(era + 1)` |
| Offensive Unit Count | `int( (2 + era + barbarianInitialDefenders) * newWorldMultiplier * militaryStrength)` |
| Gold (new minor civ) | `gameSpeedPercent * (era + (1 if era>0 else 0 unless penalized))` |
| Gold (promotion) | `2 * gameSpeedPercent * (era + 1)` |
| Great People Count | `int((era + 2)**0.8)` |

---

## 13. Data Integrity / Potential Issues

| Issue | Location | Description | Impact |
|-------|----------|-------------|--------|
| Uninitialized sentinel for `iMinScore` | `checkMinorCivs` | `iMinScore = ""` vs integer comparisons. | Likely logic bug; may break low-score detection or crash in rare path. |
| Single-city attempt per turn for spawn | `onBeginGameTurn` | Breaks after first success; large barbarian clusters escalate multi-turn time to populate multiple civs. | Design choice; slows cascade. |
| No explicit tie-breaking when multiple reincarnatable civs share culture | Player selection loop | Only highest culture considered; silent collision not resolved. | Acceptable simplification. |
| Era-based population minimum escalates difficulty | `iMinPop = base + era` | Makes late-era barbarian civ spawns less frequent unless large cities exist. | Intentional pacing. |
| New World definition recalculated each time | `getScenario` | Dynamic & probabilistic geography classification; not cached. | CPU overhead minimal but could be optimized in DLL as comment suggests. |
| Tech Diffusion Locality Weighting | Old World spawn | Averages global known ratio with local one: `(global + local)/2`. | Softens isolation advantage/disadvantage. |
| Offensive Unit Loop Structure | After selecting list aList | Break logic uses `break` after finishing loop controlling only first non -1 element path. | Slightly cryptic but functionally fine. |

---

## 14. Game Design Implications

- Encourages dynamic map evolution: Barbarian frontiers can civilize into minor states that later mature.
- Supports “colonial” pacing: New World areas are intentionally gated by presence or engagement of Old World civs (policies 2–4).
- Tech parity approach prevents hopeless backwardness: Diffusion threshold ensures a baseline competitiveness.
- Great People & Golden Age on promotion accelerate integration into global diplomacy & power balance.
- Cultural and unit conversion upon emergence ensures plausible narrative: local barbarian populace reorganizes politically.

---

## 15. Text Keys Referenced (Localization)

| Key | Usage Context |
|-----|---------------|
| `TXT_KEY_BARBCIV_FORM_MINOR` | Replay & player notifications when a barbarian city forms a minor civ. |
| `TXT_KEY_BARBCIV_WORD_SPREADS` | Notification prefix when others hear of an event. |
| `TXT_KEY_BARBCIV_MINOR_SETTLE` | Replay message when minor civ becomes major. |
| `TXT_KEY_BARBCIV_FULL_CIV` | Message to the player whose civ is promoted. |

(Actual localized strings resolved through `CyTranslator.getText`.)

---

## 16. Interaction with Replay / UI

- `GAME.addReplayMessage(ReplayMessageTypes.REPLAY_MESSAGE_MAJOR_EVENT, ...)` logs significant evolution milestones.
- `CyInterface().addMessage` called indirectly via `sendMessage` or directly for emergence conditions.
- Selective visibility: Only humans in range (close civs), with map knowledge, or in debug mode receive some notifications—reduces noise.

---

## 17. Summary of Each Method

| Method | Role |
|--------|------|
| `__init__` | Initializes subsystem, registers turn handler. |
| `removeEventHandlers` | Deregisters event hook. |
| `onBeginGameTurn` | Master controller: promote minor civs; spawn new minor civ from barbarian city if conditions met. |
| `getScenario(CyArea)` | Classifies area as New World / Old World + whether major civ presence exists. |
| `getCloseCivs(iPlayer, CyArea, x, y)` | Identifies nearby civ teams for tech diffusion & message dissemination. |
| `getUnitsForPlayer(iPlayer, CyTeam)` | Picks exemplar unit types for roles (defense/offense/econ). |
| `setupFormerBarbCity(CyCity, iPlayer, iDefender, iDefenders)` | Converts culture, units, names, adds defenders. |
| `checkMinorCivs(iPlayer, CyPlayer, MAX_PC_PLAYERS)` | Determines whether minor civ upgrades to major; grants large package of boosts. |

---

## 18. Execution Flow Snapshot (Turn Where a Barbarian City Evolves)

1. Begin turn event triggers `onBeginGameTurn`.
2. Existing minor civs processed first (possible promotions).
3. Checks if forming minors is allowed & slot capacity.
4. Iterates barbarian cities → selects one meeting probability.
5. Chooses player slot (reincarnate or new).
6. Chooses civ, leader, initializes player.
7. Converts city + culture + units.
8. Distributes starting gold, techs, units.
9. Flags player as minor civ.
10. Broadcasts messages.

---

## 19. Execution Flow Snapshot (Turn Where Minor Civ Becomes Major)

1. `checkMinorCivs` called for that civ.
2. Scenario & policy gates pass.
3. Calculates contact & development-based `odds`.
4. Passes thresholds & random roll.
5. If qualifies (New World or low score mitigation):
   - Absorbs qualifying nearby barbarian cities.
   - Spawns workers, explorers, merchants, military, great people.
   - Grants gold + golden age.
6. Removes minor civ flag.
7. Logs and announces event.

---

## 20. External Dependencies Not Fetched This Session (Inferred Behavior)

| Module | Function(s) Used | Inferred Purpose |
|--------|------------------|------------------|
| `SdToolKit` | `sdObjectExists(namespace, player)` | Persistent storage check; avoids selecting a slot with legacy Revolution tracking. |
| `CvPythonExtensions` | (Numerous) | Civ4 SDK Python API for game mutation, data queries, and global references. |
| `CvUtil` | `sendMessage` | Centralized UI messaging helper (confirmed in fetched file). |

---

## 21. Potential Enhancements (Analytical Observations)

| Enhancement | Rationale |
|-------------|-----------|
| Fix `iMinScore` initialization | Prevent type inconsistency and ensure fairness in low-score logic. |
| Cache `getScenario` results per area per turn | Avoid recomputation if many cities/players processed. |
| Allow multiple barbarian city evolutions per turn behind a setting | Increase dynamism on huge maps. |
| Provide logging level control (INFO/WARNING/ERROR) | Current print statements are plaintext; could integrate with mod’s logging system. |
| Abstract probability assembly into dedicated function | Improves readability and enables balancing tweaks centrally. |
| Expose configuration values in UI | Makes RevOpt parameters more transparent to players. |

---

## 22. Code Style / Era Indicators

- Python 2 style (`xrange`, print statements without parentheses).
- Implicit integer division assumptions consistent with Python 2 (`iCult * 4/(4+iRadius*iRadius)`).
- Manual iteration over players and units (performance acceptable in Civ4 mod environment due to limited counts).

---

## 23. Risks / Edge Cases

| Risk | Details |
|------|---------|
| Division / integer truncation altering probabilities | Some formulas might benefit from float conversion for finer granularity. |
| Empty merchant pool fallback | Always falls back to `UNIT_CAPTIVE_MILITARY`—may not suit economy role. |
| New World definition volatility | A lone expeditionary unit may flip classification logic; could cause surprising gating differences. |
| Reincarnation tech disparity | If New World spawn reincarnates a late-game civ, tech grant is restricted artificially; might feel inconsistent. |
| Barbarian city selection fairness | Only first success per iteration; later cities never evaluated when earlier one succeeds. |

---

## 24. Functional Impact Overview

| Game Layer | Impact |
|------------|--------|
| Diplomacy | Adds new minor actors and later major players altering balance and AI diplomacy webs. |
| Expansion Pacing | Introduces emergent competition in unsettled or barbarian-dominated regions. |
| Technology Curve | Smooths tech gaps via diffusion; prevents isolated emergent civs from being permanently obsolete. |
| Military Balance | Emergent civs get era-scaled defensive/offensive forces to survive initial turns. |
| Narrative / Replay | Enhances storytelling: "A new people emerges..." and "Minor state evolves..." events. |
| Player Experience | Adds unpredictability; frontier management becomes more strategic (i.e. controlling barb growth). |

---

## 25. Complete Logical Trace (Chronological Computation Sequence in a Typical Turn)

1. Event dispatch calls `onBeginGameTurn`.
2. Loop minor civs → each evaluated by `checkMinorCivs`:
   - Scenario classification
   - Policy gating
   - Contact enumeration
   - Odds accumulation
   - Threshold/random test
   - If success → conversion sequence & announcements.
3. If form-minors enabled → evaluate global cap.
4. Barbarian preconditions (≥2 cities).
5. Derive new world policy, min pop (era augmented).
6. Loop barbarian cities:
   - Scenario classification
   - Policy gating
   - Compute fOdds components
   - Roll RNG
   - Break on first success
7. If success:
   - Determine player slot (reincarnate > empty > abort)
   - Civ & leader selection
   - Player creation & alive flag
   - Ownership transfer & city pointer refresh
   - Gold award
   - Close civ detection
   - Tech diffusion branch
   - Mark as minor civ
   - Unit role discovery
   - City setup and cultural/unit conversions
   - Force allocation (defense/offense/support)
   - Experience assignment
   - Messaging & replay logging.

---

## 26. Key Variables / Their Roles

| Variable | Description |
|----------|-------------|
| `fMod` | Global modifier for forming barbarian civs, scaled by sqrt(cityCount). |
| `iRange` | RNG denominator component affecting probability shape. |
| `iPolicy` | New World policy integer (1–4). |
| `iMinPop` | Min population threshold for city evaluation. |
| `bNewWorld` | Boolean classification for area discovered dynamically. |
| `bMajorCivCities` / `bMajorCivUnits` | Presence of major civ infrastructure / units. |
| `fOdds` | Composite chance weight for city evolution. |
| `iPlayer` | Target slot index for new player. |
| `iCivType` | Civilization XML index chosen. |
| `iLeader` | Leaderhead XML index chosen. |
| `techsOwned` | Tech list for reincarnated civ recovery. |
| `closeTeams` | Teams considered “nearby” (affect tech diffusion). |
| `iBaseOffensiveUnits` | Core count for offensive unit spawning. |
| `iDefender...iMerchant` | Unit type IDs chosen for roles. |
| `odds` (in `checkMinorCivs`) | Accumulated weighting for promotion to major. |

---

## 27. Inter-Function Dependencies

| Caller | Callee | Dependency Purpose |
|--------|--------|--------------------|
| `onBeginGameTurn` | `checkMinorCivs` | Minor→Major evaluation. |
| `onBeginGameTurn` | `getScenario` | Classifying barbarian city’s area environment. |
| `onBeginGameTurn` | `getCloseCivs` | Tech diffusion & message filtering. |
| `onBeginGameTurn` | `getUnitsForPlayer` | Determining spawn unit roster. |
| `onBeginGameTurn` | `setupFormerBarbCity` | Post-spawn city transformation. |
| `checkMinorCivs` | `getScenario` | Determine environmental constraints. |
| `checkMinorCivs` | `getUnitsForPlayer` | Unit-type fetch for expansion package. |
| `checkMinorCivs` | `setupFormerBarbCity` | Convert annexed barbarian cities. |
| `checkMinorCivs` | `sendMessage` | User-visible messaging. |

---

## 28. Conclusion

`BarbarianCiv.py` is a core dynamic world-building script that breathes life into the mid-to-late game by:
- Converting passive barbarian infrastructure into active political entities.
- Escalating emergent states into full civilizations with competitive parity.
- Tying emergence to geographic (Old vs New World) and diplomatic (contact-based) conditions.
- Enforcing pacing and fairness through probability modulation, era scaling, and configurable policies.

Its design balances unpredictability with systematic constraints to maintain strategic integrity and enrich narrative replay value.

---

## 29. Recommendation for Maintenance

- Patch the `iMinScore` bug.
- Add comments documenting probability rationale.
- Expose RevOpt values in a debug overlay for tuning.
- Consider deterministic seed logging for reproducibility.

