# Caveman2Cosmos – `Assets/Python/Afforess/DiplomacySettings.py`
Comprehensive, exhaustive, and meticulous technical analysis of what this file is, how it integrates into the repository, what every block, function, and construct does, how it affects the game at runtime (Civ IV: Beyond the Sword via the C2C DLL + BUG/AND framework), and the traced relationships to other configuration and UI elements.

---

## 1. High‑Level Purpose

`DiplomacySettings.py` implements the dynamic, in‑game toggle system for diplomacy–related trade permissions in the “A New Dawn” (AND) layer of the Caveman2Cosmos (C2C) mega‑mod. It:

1. Bridges persistent user option storage (an INI file defined in `Assets/Config/DiplomacySettings.xml`) to live game state.
2. Registers event handlers so that when a game is loaded or started, option values are propagated into:
   - Civilization IV core `GameOptions` (via `GAME.setOption`).
   - Custom integer “defines” (via `GC.setDefineINT`) used by the C2C DLL and other Python modules to conditionally allow or forbid specific diplomacy deal types.
3. Exposes per‑option change callbacks so that toggling a checkbox in the BUG/AND options UI immediately updates the underlying engine state without requiring a restart.
4. Supports a global reset mechanism tied to a companion settings group (`RoMSettings`) to reinitialize diplomacy settings to default.

In short: this module is the runtime synchronization layer between user-configurable diplomacy capability flags and the internal rule switches the DLL & Python diplomacy logic consult.

---

## 2. Imports and Their Sources

| Import Statement | Source File (Path) | Purpose |
|------------------|--------------------|---------|
| `from CvPythonExtensions import *` | (Provided by Firaxis / Civ4 engine; not in repo; compiled Python extension distributed with the game) | Supplies Civ4 Python API classes: `CyGlobalContext`, `CyGame`, enums like `GameOptionTypes`, etc. |
| `import BugCore` | `Assets/Python/BUG/BugCore.py` | Provides the BUG/AND option system core. Gives access to modular option namespaces (`BugCore.game.<ModID>`). |

All subsequent references (`CyGlobalContext()`, `GameOptionTypes`, etc.) are made possible by `CvPythonExtensions`. The `BugCore` import allows retrieval of option group objects that correspond to `<options id="...">` in XML config.

---

## 3. Global Objects and Their Roles

```python
GC = CyGlobalContext()
ANewDawnOpt = BugCore.game.DiplomacySettings
GAME = GC.getGame()
```

| Name | Type | Source / Construction | Role |
|------|------|-----------------------|------|
| `GC` | `CyGlobalContext` | Civ4 engine API | Access to global definitions, players, maps, and the `setDefineINT` method to set custom integer defines at runtime. |
| `ANewDawnOpt` | BUG Mod Option Group Proxy (`Mod` wrapper for options) | `BugCore.game.DiplomacySettings` (created after parsing `DiplomacySettings.xml`) | Acts like a namespace exposing getters/setters for each diplomacy option (ex: `isCanTradeTechs()`, `setCanTradeTechs(value)`). |
| `GAME` | `CyGame` | `GC.getGame()` | Provides `setOption(GameOptionTypes, bool)` and `isOption(...)` for official game options (as distinct from custom defines). |

---

## 4. Class: `DiplomacySettings`

### 4.1 Definition

```python
class DiplomacySettings:
    def __init__(self, eventManager):
        eventManager.addEventHandler("OnLoad", self.onLoadGame)
        eventManager.addEventHandler("GameStart", self.onGameStart)
```

This class is *instantiated automatically* by the BUG configuration system because `Assets/Config/DiplomacySettings.xml` contains:

```xml
<events module="DiplomacySettings"/>
```

The XML “events” handler (processed by `BugConfig.EventsHandler` in `BugConfig.py`) calls into `BugUtil.callFunction` to instantiate `DiplomacySettings.DiplomacySettings(eventManager)`, passing the central BUG `eventManager` (from `BugEventManager`).

### 4.2 Event Handlers

```python
def onLoadGame(self,argsList):
    self.optionUpdate()

def onGameStart(self,argsList):
    self.optionUpdate()
```

Both loading a saved game and starting a new one run `optionUpdate()` to guarantee synchronization between stored option values (INI) and current engine state. This ensures mid‑mod updates or fresh installations reflect user preferences / defaults.

### 4.3 Core Synchronization Logic

```python
def optionUpdate(self):
    if BugCore.game.RoMSettings.isRoMReset():
        resetOptions()
    else:
        setXMLOptionsfromIniFile()
```

Dependency:
- `BugCore.game.RoMSettings` (another option namespace loaded earlier in `init.xml` via `<load mod="RoMSettings"/>`).
- `isRoMReset()` is a flag signaling a mass reset request.

If the reset flag is set, it calls `resetOptions()` (defined below) which:
1. Resets every option in the `"DiplomacySettings"` group to defaults.
2. Applies those defaults via `setXMLOptionsfromIniFile()`.
3. Clears the reset flag (`BugCore.game.RoMSettings.setRoMReset(False)`).

Otherwise it just applies current INI-based values to the engine via `setXMLOptionsfromIniFile()`.

---

## 5. Option Change Callback Functions

Each `changedXYZ` function is registered in `DiplomacySettings.xml` inside each `<option>` as:

```xml
<change module="DiplomacySettings" function="changedCanTradeTechs"/>
```

The BUG option system calls these when the user toggles the corresponding checkbox in the UI (e.g., the AND Diplomacy tab: `Assets/Python/BUG/Tabs/ANDDiplomacyTab.py`).

### 5.1 Mapping and Effects

Below each function is shown with:
- Triggering Option ID (from XML)
- UI Checkbox ID pattern (`DiplomacySettings__<OptionID>`)
- Engine action performed
- Gameplay meaning

#### Game Options (Civ4 Native Flags)
These use `GAME.setOption(GameOptionTypes.<...>, bool)` and persist in the save.

| Function | Option ID | Engine Call | Inversion? | Gameplay Effect |
|----------|-----------|-------------|------------|-----------------|
| `changedCanTradeTechs` | `CanTradeTechs` | `GAME.setOption(GAMEOPTION_NO_TECH_TRADING, not value)` | YES (engine stores “NO_”) | Disables or enables all technology trading. |
| `changedCanBrokerTechs` | `CanBrokerTechs` | `GAME.setOption(GAMEOPTION_NO_TECH_BROKERING, not value)` | YES | Controls whether civs may resell (broker) techs acquired via trade. |
| `changedCanTradeVassals` | `CanTradeVassals` | `GAME.setOption(GAMEOPTION_NO_VASSAL_STATES, not value)` | YES | Toggles the entire vassal state mechanic (affecting voluntary & capitulation dynamics). |
| `changedCanTradeAlliance` | `CanTradeAlliance` | `GAME.setOption(GAMEOPTION_ENABLE_PERMANENT_ALLIANCES, value)` | NO | Enables formation of permanent alliances as trade/diplomatic agreements. |
| `changedAdvancedDiplomacy` | `AdvancedDiplomacy` | `GAME.setOption(GAMEOPTION_ADVANCED_DIPLOMACY, value)` | NO | Activates custom advanced diplomacy layer (C2C / AND expansions to base UI and logic). |

#### Runtime Custom Defines
Set with `GC.setDefineINT("NAME", intBool)`; these are looked up in DLL or Python logic where native GameOptions do not exist. They allow more granular toggles than the base game supplies.

| Function | Option ID | Define Name | Value Stored | Gameplay Effect |
|----------|-----------|-------------|--------------|-----------------|
| `changedCanTradeResources` | `CanTradeResources` | `CAN_TRADE_RESOURCES` | 1 or 0 | Enables resource (strategic/luxury/bonus) trading in diplomacy. |
| `changedCanTradeCities` | `CanTradeCities` | `CAN_TRADE_CITIES` | 1 or 0 | Allows city trading / ceding in deals. |
| `changedCanTradeWorkers` | `CanTradeWorkers` | `CAN_TRADE_WORKERS` | 1 or 0 | Allows worker unit trading (custom feature beyond vanilla). |
| `changedCanTradeMilitary` | `CanTradeMilitary` | `NO_MILITARY_UNIT_TRADING` | Inverted | Disables (if 1) or enables trading of military units (custom extension). |
| `changedCanTradeGold` | `CanTradeGold` | `CAN_TRADE_GOLD` | 1 or 0 | One‑time lump sum gold trades. |
| `changedCanTradeGoldPerTurn` | `CanTradeGoldPerTurn` | `CAN_TRADE_GOLD_PER_TURN` | 1 or 0 | Per‑turn gold (gpt) agreements. |
| `changedCanTradeMaps` | `CanTradeMaps` | `CAN_TRADE_MAPS` | 1 or 0 | World map / territory revelation exchange. |
| `changedCanTradeEmbassies` | `CanTradeEmbassies` | `CAN_TRADE_EMBASSIES` | 1 or 0 | Embassies / diplomatic visibility deals (mod feature). |
| `changedCanTradeContact` | `CanTradeContact` | `CAN_TRADE_CONTACT` | 1 or 0 | Ability to broker introductions between players. |
| `changedCanTradeCorporations` | `CanTradeCorporations` | `CAN_TRADE_CORPORATIONS` | 1 or 0 | Corporate franchising / spread deals. |
| `changedCanTradePeace` | `CanTradePeace` | `CAN_TRADE_PEACE` | 1 or 0 | Peace treaty negotiation availability. |
| `changedCanTradeWar` | `CanTradeWar` | `CAN_TRADE_WAR` | 1 or 0 | War declaration requests as deal items. |
| `changedCanTradeEmbargo` | `CanTradeEmbargo` | `CAN_TRADE_EMBARGO` | 1 or 0 | Trade embargo agreement deals. |
| `changedCanTradeCivics` | `CanTradeCivics` | `CAN_TRADE_CIVICS` | 1 or 0 | Civic switching demands/offers (mod extension). |
| `changedCanTradeReligions` | `CanTradeReligions` | `CAN_TRADE_RELIGIONS` | 1 or 0 | State religion change requests. |
| `changedCanTradeOpenBorders` | (Defined in full file though truncated in one search slice) | `CAN_TRADE_OPEN_BORDERS` | 1 or 0 | Open Borders treaties. |
| `changedCanTradeLimitedBorders` | `CanTradeLimitedBorders` | `CAN_TRADE_LIMITED_BORDERS` | 1 or 0 | A modded partial / limited border access treaty. |
| `changedCanTradeDefensivePact` | `CanTradeDefensivePact` | `CAN_TRADE_DEFENSIVE_PACT` | 1 or 0 | Defensive pact diplomacy availability. |

Note: The snippet in one search result truncates after `changedCanTradeReligions`; the original file (as supplied in the user prompt) includes the remaining functions:
- `changedCanTradeOpenBorders`
- `changedCanTradeLimitedBorders`
- `changedCanTradeDefensivePact`
- `changedCanTradeAlliance`
- `changedAdvancedDiplomacy`

All are accounted for here.

### Inversion Patterns
Some underlying storage uses negative forms (`NO_TECH_TRADING`, `NO_TECH_BROKERING`, `NO_VASSAL_STATES`, `NO_MILITARY_UNIT_TRADING`). The Python wrapper inverts boolean logic to present a positive user toggle while matching engine expectations.

---

## 6. Bulk Synchronization: `setXMLOptionsfromIniFile()`

```python
def setXMLOptionsfromIniFile():
    print "DiplomacySettings.setXMLOptionsfromIniFile"

    ANewDawnOpt.setCanTradeTechs(not GAME.isOption(GameOptionTypes.GAMEOPTION_NO_TECH_TRADING))
    ANewDawnOpt.setCanBrokerTechs(not GAME.isOption(GameOptionTypes.GAMEOPTION_NO_TECH_BROKERING))
    GC.setDefineINT("CAN_TRADE_RESOURCES", ANewDawnOpt.isCanTradeResources())
    ...
    ANewDawnOpt.setCanTradeVassals(not GAME.isOption(GameOptionTypes.GAMEOPTION_NO_VASSAL_STATES))
    ...
    ANewDawnOpt.setCanTradeAlliance(GAME.isOption(GameOptionTypes.GAMEOPTION_ENABLE_PERMANENT_ALLIANCES))
    ANewDawnOpt.setAdvancedDiplomacy(GAME.isOption(GameOptionTypes.GAMEOPTION_ADVANCED_DIPLOMACY))
```

Purpose:
- Reads existing engine state for the options stored as native GameOptions (ensuring consistency if a scenario or custom game was started with pre-set rules).
- Pushes the option values for define-based toggles directly into runtime defines (mirroring current stored INI or post-reset defaults).
- Ensures the option object (`ANewDawnOpt`) internal cache reflects what is in the engine; vital because change callbacks rely on `ANewDawnOpt.isXYZ()` for the authoritative state.

Design Rationale:
- This function serves both initial load and post-reset; by centralizing logic, no discrepancies emerge between reset and normal load flows.

---

## 7. Reset Logic: `resetOptions()`

```python
def resetOptions():
    import BugOptions
    ANewDawnoptions = BugOptions.getOptions("DiplomacySettings").options
    for option in ANewDawnoptions:
        option.resetValue()
    setXMLOptionsfromIniFile()
    BugCore.game.RoMSettings.setRoMReset(False)
```

Process:
1. Imports `BugOptions` (file: `Assets/Python/BUG/BugOptions.py`) only when needed (avoids circular import or overhead earlier).
2. Retrieves all option objects in the `"DiplomacySettings"` group.
3. Calls each option’s `resetValue()` to revert to defaults specified in `DiplomacySettings.xml`.
4. Reapplies (writes) those defaults to engine via `setXMLOptionsfromIniFile()`.
5. Clears the reset flag in the `"RoMSettings"` group.

Gameplay Impact:
- A full normalization to mod defaults—useful after large mod updates or if user wants a “clean” diplomacy rules baseline.

---

## 8. XML Configuration Linkage (`Assets/Config/DiplomacySettings.xml`)

Sample (excerpt retrieved):

```xml
<events module="DiplomacySettings"/>
<options id="DiplomacySettings" file="DiplomacySettings.ini">
  <section id="Diplomacy">
    <option id="CanTradeTechs" ...>
      <change module="DiplomacySettings" function="changedCanTradeTechs"/>
    </option>
    ...
```

Key Mechanisms:
- `<events module="DiplomacySettings"/>` triggers instantiation of the class (see Section 4).
- `<options id="DiplomacySettings" file="DiplomacySettings.ini">` defines a named option group that BUG loads and persists across sessions.
- Each `<option>`:
  - `id` → logical identifier used in UI and dynamic attribute creation.
  - `key` → key inside the INI file.
  - `type="boolean"` → drives the widget control type and parsing.
  - `default="True"` → used by `resetValue()`.
  - `get="isCanTradeTechs"` / `set="setCanTradeTechs"` → generated dynamic accessors attached to the `ANewDawnOpt` object.
  - `<change ...>` → binds user interaction to immediate engine mutation via the Python callback.

Special Case:
- `CanCapitulate` (present in XML) reuses `changedCanTradeVassals` callback; the file `DiplomacySettings.py` does not define a distinct `changedCanCapitulate`, implying capitulation enablement is tied to the broader vassal system gate.

---

## 9. Options UI Integration (`Assets/Python/BUG/Tabs/ANDDiplomacyTab.py`)

Relevant snippet:

```python
control = self.addCheckbox(screen, left, "DiplomacySettings__CanTradeTechs")
...
control = self.addCheckbox(screen, center, "DiplomacySettings__CanTradePeace")
...
control = self.addCheckbox(screen, right, "DiplomacySettings__AdvancedDiplomacy")
```

Mechanism:
- UI builds checkboxes referencing textual IDs formed as `<OptionsID>__<OptionID>` i.e. `DiplomacySettings__CanTradeTechs`.
- BUG’s options screen framework maps that ID back to the `DiplomacySettings` mod’s option object (via `BugCore`).
- When user toggles a checkbox:
  1. Underlying option value changes in memory.
  2. The registered `<change>` callback (e.g., `changedCanTradeTechs`) is invoked.
  3. Engine state is immediately updated (GameOption or define).
  4. (If necessary) The C2C DLL reads the define or game option in subsequent logic (like populating available trade items in diplomacy screens).

UI Grouping:
- “Standard Settings” vs “Advanced Diplomacy” sections align with which features are base-like vs extended mod systems (e.g., workers/military unit trading and corporations appear in advanced area).

---

## 10. Interaction with the BUG Core System

### 10.1 `BugCore`
`BugCore.game.DiplomacySettings` resolves to a `Mod` object (class in `BugCore.py`). Its dynamic attribute access:
- Interprets `is<CapitalizedID>` and `set<CapitalizedID>` using internal option registry.
- Returns Option instances or boolean primitives depending on context.

### 10.2 Event Loading Pipeline
1. `Assets/Config/init.xml` includes: `<load mod="DiplomacySettings"/>`.
2. The BUG init system (`BugInit.py`) parses that during startup sequence.
3. `BugConfig.ConfigParser` loads `DiplomacySettings.xml`.
4. The `<mod>` and `<options>` elements register the option set.
5. `<events module="DiplomacySettings"/>` triggers class instantiation, passing the shared event manager (`BugEventManager`).
6. Handlers for `"OnLoad"` and `"GameStart"` are bound and later fired by the event dispatch loop.

### 10.3 Change Propagation Cycle (Detailed)
User toggles checkbox → BUG Option value mutated → Option’s change handler list invoked → `changedXYZ` executes:

- If a GameOption: toggle via `GAME.setOption`.
- If a runtime define: `GC.setDefineINT`.
- Now any subsequent calls in diplomacy code (DLL or Python) that query:
  - `CyGame().isOption(...)`
  - `GC.getDefineINT("CAN_TRADE_*")`
  will see the updated state instantly.

### 10.4 Performance Considerations
All changes are simple O(1) assignments; no loops or expensive recalculations. Defers expensive synchronization until explicit events (`OnLoad`, `GameStart`) or user input triggers.

---

## 11. Gameplay Impact Summary Per Toggle

| Option (User-Facing) | Practical In-Game Result |
|----------------------|---------------------------|
| Can Trade Techs | Determines if the Tech list appears as tradeable items. |
| Can Broker Techs | Prevents “third-party resale” of techs if off. |
| Can Trade Resources | Enables strategic/luxury/bonus resource exchanges. |
| Can Trade Cities | Allows diplomats to offer/request cities. |
| Can Trade Workers | Enables transfer of civilian worker units. |
| Can Trade Military | Allows trading combat units (if allowed, inversion of a “NO” define). |
| Can Trade Gold | Lump sum gold deals. |
| Can Trade Gold Per Turn | Per-turn tribute/aid payments (gpt). |
| Can Trade Maps | Exchanging map visibility data. |
| Can Trade Vassals / Capitulate | Vassal relationships and capitulation mechanics toggled. |
| Can Trade Peace | Ability to formalize peace deals (should normally be on; disabling would restrict negotiation channels). |
| Can Trade War | Requesting others to declare war on targets. |
| Can Trade Embargo | Coordinated trade embargo agreements. |
| Can Trade Civics | Forcing or asking civics changes (mod enhancement). |
| Can Trade Religions | Forcing/requesting state religion changes (mod enhancement). |
| Can Trade Open Borders | Standard open borders pacts. |
| Can Trade Limited Borders | Custom partial-access pact (C2C feature). |
| Can Trade Defensive Pact | Late-game mutual defense agreements. |
| Can Trade Alliance | Permanent alliances feature (vanilla but gated). |
| Advanced Diplomacy | Master toggle for enhanced diplomacy subsystems (may unlock additional UI or logic hooks). |

---

## 12. Distinction: Game Options vs Custom Defines

| Category | Storage | Persistence | Native Civ4 UI Aware? | Use Cases |
|----------|---------|------------|-----------------------|----------|
| GameOptionTypes.* | Internal flags in `CyGame` | Saved in game file | Yes (Custom Game setup) | Broad, canonical rules (e.g., No Tech Trading). |
| `GC.setDefineINT()` values | Key/value in global define table (runtime) | Persist (usually) in save by virtue of engine state serialization or re-applied on load by this module | No | Fine-grained or new diplomacy items not defined by Firaxis. |

The module leverages both to maximize compatibility and extendibility.

---

## 13. Error Handling / Logging

- Uses plain `print` statements (`Python 2.x` context consistent with Civ4 mod environment) for diagnostic output:
  - e.g., `"DiplomacySettings.setXMLOptionsfromIniFile"`.
- No exception handling present—assumes underlying API calls succeed and that option objects exist (safe under controlled BUG load sequence).

---

## 14. Potential Edge Cases & Robustness Notes

| Scenario | Outcome |
|----------|---------|
| User toggles option before `OnLoad`/`GameStart` fired | BUG options UI typically not accessible early; safe. |
| `RoMSettings` reset flag stuck True | Continuous resets each load; `resetOptions()` clears it, preventing loops. |
| DLL adds logic expecting define before set | `optionUpdate()` runs very early (OnLoad/GameStart) so expected before interactive diplomacy starts. |
| Missing XML entry for a defined change function | Would raise attribute look-up errors in option system; not observed here. |
| Adding new option without callback | Option would store state but not affect engine until bulk sync (if coded) or never (if omitted). |

---

## 15. Files and Components Directly Related / Referenced

| File | Relationship |
|------|--------------|
| `Assets/Python/Afforess/DiplomacySettings.py` | The analyzed implementation. |
| `Assets/Config/DiplomacySettings.xml` | Declares options, defaults, change callbacks, INI file. |
| `Assets/Config/init.xml` | Ensures the module is loaded: `<load mod="DiplomacySettings"/>`. |
| `Assets/Python/BUG/BugCore.py` | Supplies dynamic option access / mod registry. |
| `Assets/Python/BUG/BugConfig.py` | Parses XML, links events & options, attaches change handlers. |
| `Assets/Python/BUG/BugInit.py` | Overall framework initialization (loads mods). |
| `Assets/Python/BUG/BugEventManager.py` (not shown in snippet but implied) | Dispatches `OnLoad`, `GameStart` to registered handlers. |
| `Assets/Python/BUG/Tabs/ANDDiplomacyTab.py` | GUI surface exposing the checkboxes bound to options in this module. |
| `Assets/Python/Afforess/ANewDawnSettings.py` & `RoMSettings` (implied) | Provides the `RoMSettings` option group with `isRoMReset()` flag. |
| Civ4 DLL (C++ side) | Consumes GameOptions and custom defines to gate diplomacy code paths. |
| `DiplomacySettings.ini` (generated/maintained at runtime) | Persistent storage of user selections (identified in XML). |

---

## 16. Execution Flow Timeline

1. Game or mod loads → BUG system begins initialization.
2. `init.xml` processed → `DiplomacySettings` mod queued.
3. `DiplomacySettings.xml` parsed:
   - Option group registered.
   - Events cause instantiation of `DiplomacySettings.DiplomacySettings`.
4. Constructor registers `OnLoad` and `GameStart` handlers.
5. When either event fires:
   - `optionUpdate()` executed.
   - If reset flag: `resetOptions()` → defaults applied → engine updated.
   - Else: `setXMLOptionsfromIniFile()` synchronizes engine with stored INI.
6. Player opens Options screen → `ANDDiplomacyTab` renders checkboxes.
7. User toggles an option:
   - BUG Option object updates value.
   - Registered `<change>` callback runs corresponding `changedX` function.
   - Engine state (GameOption / define) updated immediately.
8. Diplomacy UI / AI logic queries engine flags to determine which trade items to display or allow.

---

## 17. Why Both Individual Change Functions AND Bulk Sync?

- Bulk (`setXMLOptionsfromIniFile`) ensures initial correctness (load/start).
- Per-option callbacks ensure *reactive* immediate updates mid-session, avoiding stale states or the need for a restart.
- Avoids accidental divergence between the INI file and the current game environment.

---

## 18. Code Style and Conventions

| Aspect | Observation |
|--------|-------------|
| Python Version | 2.x (print statements without parentheses). |
| Naming | Consistent `changedCanTradeX` for callbacks; positive semantics even when underlying engine uses negative flags. |
| Side Effects | Each callback mutates the global engine—idempotent when called with same option state. |
| Coupling | Tightly coupled to `BugCore` and Civ4 Python API; loose relative to other gameplay modules (only via defines). |
| Extensibility | New diplomacy toggles require: XML `<option>` + callback + define or GameOption integration. |

---

## 19. Missing / External Context (Explicit Acknowledgment)

All analysis is grounded in the supplied file contents and retrieved related files. Some underlying behaviors (e.g., how each `CAN_TRADE_*` define is consumed in the C++ DLL or other Python modules) are inferred from standard Civ4 modding practices and naming conventions because those consuming code segments were not included in the retrieved excerpts. The pattern is well-established in C2C/AND architecture: `GC.getDefineINT("FLAG")` gating UI item inclusion or AI willingness.

---

## 20. Summary

`DiplomacySettings.py` is a focused synchronization layer enabling runtime, user-driven control over virtually every category of diplomacy exchange in Caveman2Cosmos. It marries:

- BUG option persistence (XML + INI)
- Civ4 native GameOptions (with inversion where necessary)
- Custom Boolean defines for extended diplomacy concepts

Through event-driven initialization and per-option callbacks, it guarantees that the diplomacy system’s legality matrix (what can be traded, negotiated, or demanded) reflects player configuration instantly and consistently, supporting the mod’s hallmark customizability.

---

## 21. Quick Reference Table (Condensed Mapping)

| User Option | Callback | Engine Target | Positive Meaning When True |
|-------------|----------|---------------|-----------------------------|
| CanTradeTechs | changedCanTradeTechs | `NO_TECH_TRADING` (inverted) | Tech trading allowed |
| CanBrokerTechs | changedCanBrokerTechs | `NO_TECH_BROKERING` (inverted) | Tech brokering allowed |
| CanTradeResources | changedCanTradeResources | `CAN_TRADE_RESOURCES` | Resource trades allowed |
| CanTradeCities | changedCanTradeCities | `CAN_TRADE_CITIES` | City trades allowed |
| CanTradeWorkers | changedCanTradeWorkers | `CAN_TRADE_WORKERS` | Worker trades allowed |
| CanTradeMilitary | changedCanTradeMilitary | `NO_MILITARY_UNIT_TRADING` (inverted) | Military unit trades allowed |
| CanTradeGold | changedCanTradeGold | `CAN_TRADE_GOLD` | Lump gold trades allowed |
| CanTradeGoldPerTurn | changedCanTradeGoldPerTurn | `CAN_TRADE_GOLD_PER_TURN` | GPT deals allowed |
| CanTradeMaps | changedCanTradeMaps | `CAN_TRADE_MAPS` | Map trading allowed |
| CanTradeVassals | changedCanTradeVassals | `NO_VASSAL_STATES` (inverted) | Vassal system active |
| CanCapitulate | changedCanTradeVassals | `NO_VASSAL_STATES` (inverted) | Capitulation possible |
| CanTradePeace | changedCanTradePeace | `CAN_TRADE_PEACE` | Peace treaties tradeable |
| CanTradeWar | changedCanTradeWar | `CAN_TRADE_WAR` | War request deals allowed |
| CanTradeEmbargo | changedCanTradeEmbargo | `CAN_TRADE_EMBARGO` | Embargo deals allowed |
| CanTradeCivics | changedCanTradeCivics | `CAN_TRADE_CIVICS` | Civic-change deals allowed |
| CanTradeReligions | changedCanTradeReligions | `CAN_TRADE_RELIGIONS` | Religion-change deals allowed |
| CanTradeOpenBorders | changedCanTradeOpenBorders | `CAN_TRADE_OPEN_BORDERS` | Open Borders deals allowed |
| CanTradeLimitedBorders | changedCanTradeLimitedBorders | `CAN_TRADE_LIMITED_BORDERS` | Limited Borders deals allowed |
| CanTradeDefensivePact | changedCanTradeDefensivePact | `CAN_TRADE_DEFENSIVE_PACT` | Defensive pacts allowed |
| CanTradeAlliance | changedCanTradeAlliance | `ENABLE_PERMANENT_ALLIANCES` | Permanent alliances allowed |
| AdvancedDiplomacy | changedAdvancedDiplomacy | `ADVANCED_DIPLOMACY` | Extended diplomacy feature set active |

---

## 22. Final Remarks

This module exemplifies modular design in large Civ4 mods:
- Clear separation of configuration (XML), persistence (INI), presentation (options tab), and enforcement (Python+DCDLL).
- Immediate user feedback loops.
- Extensible pattern for adding future diplomacy toggles with minimal friction.

Every function and structural element in `DiplomacySettings.py` directly supports robust, player‑customizable diplomacy gameplay.
