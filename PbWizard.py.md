# Caveman2Cosmos `PbWizard.py` — Exhaustive Technical Analysis

This document provides a meticulous, exhaustive breakdown of the file:
`Assets/Python/PitBoss/PbWizard.py`  
Repository: `caveman2cosmos/Caveman2Cosmos`  
Commit: `450677670cf01194e6176a2aed08815c636c86be`

It explains:
- What this file is.
- What it does.
- How it affects the game (Civ IV PitBoss mode, within the C2C mod context).
- How it operates at runtime.
- Every class, function-like method, global variable, GUI control, and event binding.
- All imports and their associated modules/files.
- The data/control flow between GUI and the PitBoss backend (`CyPitboss`).
- Patch/update workflow.
- Game initialization parameter propagation.
- Player slot management.
- Custom map option lifecycle.
- Launch sequencing.

Nothing has been intentionally omitted. All observable behaviors are addressed.

---

## 1. High-Level Purpose

`PbWizard.py` implements a multi-step GUI **wizard** (using `wxPython`) for configuring and launching a Civilization IV: Beyond the Sword **PitBoss server instance**, adapted (but not fully integrated) for the Caveman2Cosmos (C2C) mod. PitBoss is a persistent multiplayer host that allows players to take turns asynchronously over long periods (turn-based server hosting).

This script:
- Provides a series of pages to choose a mod (if multiple), configure SMTP (email notifications), select a network mode, handle patch verification, choose game type (new/scenario/load), select scenario (if applicable), and finally configure full game parameters and player slots in the "staging room".
- Acts as a Python-driven UI shell over the underlying engine exposed through `CyPitboss`, part of `CvPythonExtensions` (a Firaxis-provided Python bindings layer for the Civ4 engine).
- Manages patch detection, download progress, and optional installation.
- Collects all game setup metadata and relays it to the PitBoss engine via numerous method calls (`PB.*` invocations).
- Launches the server by calling `PB.launch()` after the wizard completes successfully.

---

## 2. Imports and Their Sources

| Import Statement | Associated Module/File | Purpose |
|------------------|------------------------|---------|
| `from CvPythonExtensions import *` | Civ4-provided Python extension layer (compiled; typically `CvPythonExtensions.py` is a stub or `CvPythonExtensions.pyd` / part of the executable interface). Not a pure-Python file in most distributions. | Provides `CyPitboss`, `CyGlobalContext`, `CyTranslator`, and other game engine accessors. |
| `import wx` | External library `wxPython` (native UI toolkit binding). | Base UI framework. |
| `import wx.wizard` | Submodule of `wxPython`. | Provides the `Wizard`, `WizardPageSimple`, and related events. |
| `import wx.lib.scrolledpanel` | `wxPython` auxiliary library module. | For scrollable panels (e.g., map scripts, scenario lists, player slot area). |
| `import string` | Standard library module `string.py`. | Used only for `string.digits` in numeric validation. |

**Note:** `CvPythonExtensions` is not part of this repository's Python source; it is part of the Civ4 modding API sitting alongside the engine. Its classes (especially `CyPitboss`) define almost all backend logic invoked here.

---

## 3. Global State Defined in This File

| Variable | Initial Value | Role |
|----------|---------------|------|
| `bPublic` | `True` | Whether the server is advertised publicly (Internet / DirectIP) vs LAN; toggled in `NetSelectPage`. Influences password prompts and permissible patch decisions. |
| `bSaved` | `False` | Indicates whether the game was loaded from a save file (affects enable/disable of many setup controls). |
| `bScenario` | `False` | Indicates whether a scenario is being used; affects what can be modified (e.g., civ assignments). |
| `bPatchConfirmed` | `False` | Whether the patch check/decision flow has been completed for current context. Used to enable wizard navigation. |
| `bPatchOK` | `False` | Whether the patch state is acceptable (up to date or user accepted state); used to gate forward navigation. |
| `szPatchName` | `None` | Stores patch identifier for installation. |
| `msgBox` | `None` | Placeholder (unused in final logic; commented-out prior approach). |
| `PB` | `CyPitboss()` | Core engine interface for PitBoss operations. Almost every backend action uses this instance. |
| `gc` | `CyGlobalContext()` | Provides access to game data constants, including `getMAX_PC_PLAYERS()` used for iterating player slots. |
| `localText` | `CyTranslator()` | Localization / translation layer for retrieving in-game text by key. |
| `curPage` | `None` | Tracks current visible wizard page; used by asynchronous callbacks (patch progress / refresh logic). |

These globals create **implicit coupling** between page objects and events. The use of module-level mutable globals is a design characteristic of older Civ4 Python mod codebases.

---

## 4. External Engine Methods (Indirect API Surface of `CyPitboss` Used Here)

Below is a comprehensive list of every `PB.*` method referenced (names only, since implementation is external). Inferred behaviors are based on naming and usage context:

| Method | Usage Context | Inferred Purpose |
|--------|---------------|------------------|
| `getModName()` | Mod selection page initialization. | Current mod identifier. |
| `getNumMods()` | Loop to populate mod radio buttons. | Count of available mods. |
| `getModAt(index)` | Display names for mod list. | Retrieve nth mod. |
| `isCurrentMod(index)` | Mark currently active mod. | Boolean. |
| `loadMod(index)` | When a different mod is chosen. | Schedules a restart with selected mod. |
| `quit()` | After requesting mod load. | Exits current process (engine expects restart). |
| `getSMTPHost()` / `getSMTPLogin()` / `getEmail()` | SMTP page defaults. | Retrieve stored values. |
| `setSMTPValues(host, user, pwd, email)` | On leaving SMTP page forward. | Assign outbound email configuration. |
| `getNumMapScripts()` | Validation for new game path & map dropdown population. | Number of map script files. |
| `getNumScenarios()` | Validation or scenario list building. | Count of scenarios. |
| `load(path, adminPwd)` | Loading a save file (returns status code). | Load game state metadata into staging layer. |
| `reset()` | On failures or when moving backwards. | Clears session state to neutral. |
| `logout()` | When backing out earlier in wizard. | Clears authentication/network state. |
| `setLoadFileName(path)` | After successful save load. | Registers file for hosting. |
| `host(bPublic, bScenario)` | After selecting new/scenario game or loading; before staging. | Starts hosting layer (pre-launch). |
| `setGamename(name)` | When starting new game. | Assigns network-visible game name. |
| `setGamePassword(pwd)` | For public games requiring password. | Secures server entry. |
| `checkPatch()` | Patch pages (login/load). | Initiates patch availability check; return indicates success of check, not patch presence. |
| `downloadPatch(patchName, url)` | If user accepts patch download. | Begin patch fetch; returns success of initiation. |
| `installPatch(patchName)` | After patch downloaded and confirmed. | Applies patch (likely restarts required). |
| `cancelPatchDownload()` | On cancellation from progress dialog. | Aborts transfer. |
| `getNumMapScripts()` | Staging map list. | See above. |
| `getMapNameAt(i)` | Build list of map scripts by display name. | Retrieves script label. |
| `getNumSizes()` / `getSizeAt(i)` | World size dropdown. | Standard Civ sizes (Duel→Giant for C2C perhaps). |
| `getNumClimates()` / `getClimateAt(i)` | Climate choices. | E.g., Temperate, Tropical. |
| `getNumSeaLevels()` / `getSeaLevelAt(i)` | Sea level choices. | Low/Medium/High. |
| `getNumEras()` / `getEraAt(i)` | Starting era. | Prehistoric→Future (C2C extended). |
| `getNumSpeeds()` / `getSpeedAt(i)` | Game speed (turn pacing). | E.g., Marathon, Snail (C2C). |
| `getNumOptions()` / `getOptionDescAt(i)` | Game rules toggles. | E.g., No Barbarians, Tech Diffusion, etc. |
| `getNumMPOptions()` / `getMPOptionDescAt(i)` | Multiplayer-specific options. | Possibly simultaneous turns, turn timer enable. |
| `getNumVictories()` / `getVictoryDescAt(i)` | Victory checkboxes. | Domination, Time, etc. |
| `getGameSetupData()` | Retrieve composite configuration object (`gameData`). | Encapsulates current selections. |
| `gameParamChanged(mapName, size, climate, seaLevel, era, speed, maxTurns, cityElim, advStartPoints, turnTimer, adminPwd)` | Called whenever a game-level param changes. | Synchronizes model state. |
| `mpOptionChanged(idx, value)` | MP option toggled. | Persist to engine pre-host state. |
| `victoriesChanged(idx, value)` | Victory condition toggled. | Persist selection. |
| `gameOptionChanged(idx, value)` | Standard game option toggled. | Persist selection. |
| `getTurnTimer()` | Determine if turn timer input should be enabled. | Boolean. |
| `playerParamChanged(row, who, civ, team, diff, leaderGlobalIndex)` | Player slot modifications. | Update player configuration. |
| `getPlayerSetupData(row)` | Retrieve per-player data struct (`playerData`). | Contains iWho, iCiv, iLeader, iTeam, iDifficulty, status, etc. |
| `getNumCivs()`, `getCivAt(i)` | Civilizations list. | Extended in C2C. |
| `getNumHandicaps()`, `getHandicapAt(i)` | Difficulty list. | E.g., Noble, Deity, etc (plus C2C extensions). |
| `getGlobalLeaderIndex(civIndex, leaderIndexLocal)` | Map civ + local leader choice to global leader ID. | Engine identifier resolution. |
| `getCivLeaderIndex(civIndex, leaderID)` | Reverse mapping (for restoring UI selection). |
| `getNumLeaders(civIndex)`, `getCivLeaderAt(civIndex, leaderNum)` | List leaders valid for a civ. |
| `suggestPlayerSetup()` | Auto-adjusts slot defaults based on map size. |
| `isPlayableCiv(slotIndex)` | Determines if civ selection is valid/required. |
| `getNoPlayersScenario()` | Scenario constraint — whether it allows modification of players. |
| `forceSpeed()` / `forceMaxTurns()` / `forceCityElimination()` / `forceAdvancedStart()` / `forceVictories()` / `forceOptions()` / `forceDifficulty()` | Constraints from loaded save/scenario or ruleset. Disable corresponding UI if True. |
| `isOptionValid(i)` | Option validity under current game context. |
| `isPermanentVictory(i)` | If a victory condition is locked and cannot be changed. |
| `isPendingInit()` | Indicates if initial hosting phase is still pending required data. |
| `getWho(i)` / `getReady(i)` | Player slot status logic. |
| `getName(i)` | Player name for dynamic "Taken" slot label. |
| `getCiv(i)` | Civ index currently set for a player slot. |
| `getGameSetupData().getCustomMapOption(i)` etc | Indirect via `gameData`. Part of custom map options retrieval. |
| `getNumCustomMapOptions(mapName)` | Map-specific custom options count. |
| `getNumCustomMapOptionValues(optionIdx, mapName)` | Value count for a custom option. |
| `getCustomMapOptionDescAt(optIdx, valIdx, mapName)` | Label for each selectable value. |
| `getCustomMapOptionName(optIdx, mapName)` | Label for custom option heading. |
| `customMapOptionChanged(optIdx, valueSel)` | Persistence when a custom map option changes. |
| `resetAdvancedStartPoints()` | Clears advanced start allocation when reopening staging page. |
| `getDone()` | After wizard run to test if user canceled vs continuing. |
| `launch()` | Final game commit / server start (post-wizard). |
| `handleMessages()` | Periodic processing (networking, async updates). |
| `consoleOut(msg)` | Write text to a console/log (instead of popups). |
| `cancelPatchDownload()` | Aborts active patch download. |
| `getNumVictories()` / `getVictory(i)` | Part of staging default restoration. |
| `getMPOptionAt(i)` | Retrieve current mp option setting. |
| `getOptionAt(i)` | Retrieve current game option setting. |

All of these constitute the **backend contract** between the UI shell (`PbWizard.py`) and the underlying Civ4 PitBoss engine.

---

## 5. GUI Architecture Overview

Wizard pages (in order, with conditional branching):

1. `ModSelectPage`
2. `SMTPLoginPage`
3. `NetSelectPage`
4. `LoginPage`
5. `LoadSelectPage`
6. (Optionally) `ScenarioSelectPage`
7. `StagingPage` (final configuration, before actual launch)

Page transitions are managed using:
- Explicit `SetNext()` and `SetPrev()` manual wiring.
- Overridden `GetNext()` decisions (dynamic skipping logic).
- `OnPageChanging` event for validation/path gating.
- Global state flags (`bPublic`, `bSaved`, `bScenario`) affecting control states.

The wizard itself is created inside `StartupIFace.OnInit()` as a subclass of `wx.App`.

---

## 6. Detailed Class-by-Class Breakdown

### 6.1 `ModSelectPage(wx.wizard.PyWizardPage)`

Purpose:
- Allows selecting a mod from available mods before proceeding. If a different mod is selected than currently loaded, triggers a reload via `PB.loadMod()` followed by `PB.quit()` (expecting an external relaunch with new mod context). In C2C, the comment notes PitBoss is "not yet adapted," suggesting this may be vestigial / rarely used directly in C2C deployments.

Key Elements:
- Scrollable panel listing: "None" + dynamic mod list from `PB.getNumMods()`.
- Tracks `self.currentMod` for change detection.
- Overridden `GetNext()` returns `None` if a mod change requires restart (preventing wizard continuation).
- Resets patch flags when page becomes active.
- Calls `enableButtons()` to set forward active and backward disabled (as first page).

Effect on Game:
- Only modifies pending restart state; does not alter game config directly unless a mod switch is requested.

### 6.2 `SMTPLoginPage(wx.wizard.WizardPageSimple)`

Purpose:
- Configures SMTP parameters for PitBoss email notifications (e.g., turn notifications).

UI Fields:
- Host, Username, Password, Email (text controls).

Behavior:
- On forward navigation (`OnPageChanging` with direction forward) invokes `PB.setSMTPValues(...)`.
- Buttons always enabled while on this page (except backward from first page).
- No validation logic beyond direct capture—assumes user input is acceptable (lack of error checking is notable).

Effect on Game:
- Populates server notification infrastructure; potential integration for turn progression emails.

### 6.3 `NetSelectPage(wx.wizard.PyWizardPage)`

Purpose:
- Selects network context: Direct IP, LAN, or Internet.

Control:
- `wx.RadioBox` with 3 choices.

Logic:
- Sets global `bPublic`:
  - Direct IP -> `True` but immediately skips to next's next (skipping `LoginPage`).
  - LAN -> `False` and also skips login (no internet authentication).
  - Internet -> `True` and proceeds to login (patch / credential checks relevant).

Branching:
- Overridden `GetNext()` chooses alternate page chain by returning `self.next.GetNext()` when skipping.

Effect on Game:
- Influences password prompting later and patch acceptance strictness (LAN allows continuing without patch more leniently).
- Alters whether the login/auth (and patch strictness) page is presented.

### 6.4 `LoginPage(wx.wizard.WizardPageSimple)`

Purpose:
- Handles online login (username/password).
- Initiates patch check flow.
- Prevents progression until patch state resolved and credentials valid.

Key Global Interaction:
- Uses `bPatchConfirmed` + `bPatchOK` + entered credentials to enable forward navigation.
- `patchAvailable()` and `patchComplete()` methods are called externally by `StartupIFace` upon patch events.

Patch Logic:
- If patch check fails (`not PB.checkPatch()`), marks patch confirmed to unblock (error path).
- Patch dialogs prompt for download or notify requirement.

User Entry:
- On forward attempt, calls `PB.login(username, password)`. If failure, uses `event.Veto()` to block transition.

Effect on Game:
- Authenticates server host for network listing or patch server communication.
- Enforces patch gating in public modes.

### 6.5 `LoadSelectPage(wx.wizard.PyWizardPage)`

Purpose:
- Choose between:
  1. New Game
  2. Scenario (leads to `ScenarioSelectPage`)
  3. Load Saved Game (skips scenario and staging modification of some fields).

Controls:
- `RadioBox` with 3 entries.

Complex Forward Branch Behavior:
- Selecting "New Game" skips scenario selection (calls `next.GetNext()` logic).
- Selecting "Load Game" returns `None` from `GetNext()` to initiate immediate hosting.

Forward Processing (OnPageChanging when moving forward):
- If "Load Game":
  - Opens file dialog filtered for `.CivBeyondSwordSave`.
  - Prompts for admin password.
  - Calls `PB.load(path, adminPwd)`.
    - Return codes:
      - `0` = Success (inferred).
      - `1` = Generic load error.
      - `-1` = Bad password.
  - On success: sets `PB.setLoadFileName(path)` then attempts `PB.host(bPublic, bScenario)`.
  - If hosting succeeds sets `bSaved = True`.
- If "New Game":
  - Prompts for game name (`PB.setGamename`).
  - If `bPublic`, prompts for game password.
  - Attempts early `PB.host(...)`.
  - Sets `bScenario = False`.
- If "Scenario":
  - Sets up `bScenario = False` initially; actual scenario hosting deferred to scenario page.

Backward Navigation:
- Resets net layer via `PB.reset()` and `PB.logout()`.

Patch Interaction:
- For this page too, `patchAvailable` / `patchComplete` are possible by external callback.

Effect on Game:
- Determines initialization mode and triggers early hosting for new or loaded games.
- Flags restrict later UI mutability (many fields disabled if `bSaved` or `bScenario`).

### 6.6 `ScenarioSelectPage(wx.wizard.WizardPageSimple)`

Purpose:
- Lists available scenarios via radio buttons.
- On forward navigation loads scenario info and hosts server with scenario context.

Behavior:
- Iterates `PB.getNumScenarios()` to create radio buttons.
- On forward (`OnPageChanging` forward direction):
  - Identifies selected scenario.
  - Calls `PB.loadScenarioInfo(name)`.
  - On success sets `bScenario = True` and calls `PB.host(bPublic, bScenario)`.
  - On failure or hosting error: `PB.reset()` and veto transition.

Backward:
- Calls `PB.reset()` to clear scenario staging.

Effect on Game:
- Locks in scenario-defined constraints that later influence UI disabling (e.g., civ editing depending on `getNoPlayersScenario()`).

### 6.7 `StagingPage(wx.wizard.WizardPageSimple)`

Purpose:
- Final and most complex page.
- Full game configuration editor & player slot manager prior to `PB.launch()`.

Major UI Regions:
1. Left Column (`dropDownSizer`):
   - Map script
   - World size
   - Climate
   - Sea level
   - Era
   - Game speed
   - Custom map options (dynamic)
2. Center Column:
   - Multiplayer options (checkboxes)
   - Turn timer
   - Max turns
   - City elimination limit
   - Admin password
   - Advanced start points
   - Victory conditions
3. Right Column:
   - Standard game options (checkbox list)
4. Player Panel (Scrollable):
   - Up to `gc.getMAX_PC_PLAYERS()` rows (C2C may expand this).
   - Each row includes:
     - Slot Status (Human/AI/Closed/[Taken Player Name])
     - Civilization
     - Leader
     - Team
     - Difficulty
     - Status text (Ready / Not Ready etc)

Dynamic Behavior:
- Many fields are disabled if `bSaved` (loaded game) or `bScenario` (scenario restrictions).
- `refreshCustomMapOptions()` rebuilds map option widgets when map changes or page re-entered.
- `refreshRow()` is called by external callback `StartupIFace.refreshRow(iRow)` to keep GUI synchronized with engine messages (e.g., remote client joins, changes status).

Event Handlers:
- All choice and text events propagate changes using:
  - `ChangeGameParam()` consolidates most major game state fields before calling `PB.gameParamChanged(...)`.
  - Map option changes call `PB.customMapOptionChanged`.
  - MP option toggles call `PB.mpOptionChanged`.
  - Victory toggles call `PB.victoriesChanged`.
  - Game option toggles call `PB.gameOptionChanged`.
  - Player slot changes call `PB.playerParamChanged(...)`.

Validation / Enable Logic:
- Numeric validation for:
  - Max turns
  - City elimination
  - Advanced start points
  - Turn timer
  Uses `IsNumericString()` against `string.digits`.
- After numeric validation failure, reverts input to empty via modal message dialog.

Launch Gate:
- Forward button enablement depends on:
  - `PB.isPendingInit()`
  - All human players marked ready (unless loading a save).
  - If not ready, wizard forward (which here would launch) remains disabled.

Effect on Game:
- This page is the **central authoritative UI** for adjusting pre-launch model state, with all adjustments committed live to the engine staging layer through `CyPitboss`.
- The wizard does not itself apply finalization logic; it only modifies state accessed by `PB.launch()` after wizard completion.

### 6.8 `ProgressDialog(wx.Dialog)`

Purpose:
- Shows patch download progress (gauge) and cancellation button.

Lifecycle:
- Created on demand during patch download.
- `setTotal()` creates a `wx.Gauge` only when total bytes known.
- `setValue()` updates gauge.
- Cancel button triggers `StartupIFace.cancelDownload()`, which calls `PB.cancelPatchDownload()` and sets patch flags.

Effect on Game:
- Purely UI feedback for patch system.

### 6.9 `StartupIFace(wx.App)`

Purpose:
- Main application class orchestrating:
  - Wizard creation
  - Timer-based network/message polling
  - Patch event routing to current page
  - Game launch sequence

Key Methods:
- `OnInit()`:
  - Instantiates all pages.
  - Manually wires prev/next relationships.
  - Configures timer (250ms) for `PB.handleMessages()`.
- `startWizard()`:
  - Runs wizard; if user completes and `PB.getDone()` false, stops timer and calls `PB.launch()`.
  - If canceled, stops timer and calls `PB.quit()`.
- `OnTimedUpdate()`:
  - Periodic engine message pump.
- Patch Event Delegations:
  - `patchAvailable()`, `patchProgress()`, `patchDownloadComplete()`, `upToDate()`.
- UI Updates:
  - `refreshRow(iRow)` and `refreshCustomMapOptions(szMapName)` reroute to staging page when active.
  - `refreshAdvancedStartPoints(iPoints)` likewise.

Effect on Game:
- Bridges asynchronous engine events to the GUI layer.
- Coordinates final step to start the PitBoss host session.

---

## 7. Patch Handling Workflow

1. Relevant pages: `LoginPage` (Internet context) and `LoadSelectPage` (LAN or otherwise).
2. `PB.checkPatch()` is invoked upon entering those pages if not previously confirmed.
3. If a patch is available:
   - `StartupIFace.patchAvailable()` calls `curPage.patchAvailable(...)`.
   - The page-level `patchAvailable()` shows a dialog:
     - Required patch (login page) uses OK/Cancel semantics (download mandatory?).
     - Optional patch (load select for LAN) uses Yes/No for voluntary download.
4. If download starts:
   - `StartupIFace.patchProgress()` instantiates `ProgressDialog`.
   - Periodic `patchProgress()` updates gauge.
5. Completion:
   - `patchDownloadComplete(bSuccess)`:
     - On success: `curPage.patchComplete()` -> user prompted to install (calls `PB.installPatch(szPatchName)`).
     - On failure: sets `bPatchOK = False`.
6. `upToDate()` marks both `bPatchConfirmed` and `bPatchOK` true, enabling forward navigation.
7. Forward navigation gating always checks:
   - `bPatchConfirmed` AND `bPatchOK` (for login page).
   - LAN path is more permissive (logic in code: load page `patchAvailable()` allows declining patch).

---

## 8. Player Slot Management Mechanics

A player slot row contains interdependent controls. Actions feed through:

- Selection changes trigger `OnPlayerChoice()`.
- That computes:
  - Row index via `event.GetId()`.
  - Potential special-case rule: If in scenario mode (`bScenario == True`) and scenario does not allow removing players (`not PB.getNoPlayersScenario()`) then "Closed" (index 2) is coerced to AI (index 1).
- Potential re-population of leader dropdown via `refreshLeaderBox()` if civ changed.
- Calls `PB.playerParamChanged()` with:
  - Slot index
  - Slot status (Human/AI/Closed/Taken)
  - Civ index (internal offset -1 for "Random")
  - Team number
  - Difficulty index
  - Leader global index: resolved through Civ+Leader local mapping.

External events (from `PB.handleMessages()`) presumably adjust player statuses (`playerData.getStatusText()`), triggering `StartupIFace.refreshRow(iRow)` which re-synchronizes row controls (including dynamic addition of player name to the "Taken" status choice).

---

## 9. Custom Map Options Lifecycle

1. At staging page init:
   - `buildCustomMapOptions(gameData.getMapName())` constructs arrays:
     - `customItemSizerArray`
     - `customMapTextArray`
     - `customMapOptionArray`
   - Each option button gets ID pattern `100 * (i+1)` to decode index later.
2. On map change or page re-entry:
   - `refreshCustomMapOptions()` destroys old controls and rebuilds.
3. On user selection:
   - `OnCustomMapOptionChoice()` calculates option index: `(event.GetId()/100) - 1`.
   - Calls `PB.customMapOptionChanged(optIdx, selectedValue)`.

Constraints:
- Disabled if `bSaved` or `bScenario`.

---

## 10. Game Parameter Synchronization (`ChangeGameParam()`)

Aggregates current UI state and invokes:
```
PB.gameParamChanged(
  mapName,
  sizeIndex,
  climateIndex,
  seaLevelIndex,
  eraIndex,
  speedIndex,
  maxTurnsValue,
  cityEliminationValue,
  advancedStartPointsValue,
  turnTimerValue,
  adminPassword
)
```
Numeric fields validated earlier; if blank treated as 0 (defaults). Called after each relevant change event or numeric confirmation. Ensures the in-engine staging model matches the UI continuously (no batch submit step, immediate incremental updates).

---

## 11. Enabling / Disabling Logic Summary

| Condition | Effect |
|-----------|--------|
| `bSaved == True` | Disables most pre-game structural choices (map, climate, size, etc.). |
| `bScenario == True` and `not PB.getNoPlayersScenario()` | Locks civ, leader, team, player assignments. |
| `PB.forceSpeed() == True` | Disables speed selection. |
| Similar `forceX()` flags | Disable respective controls (max turns, elimination, advanced start, difficulty, victories, options). |
| Turn timer enabled (`PB.getTurnTimer()`) | Allows editing turn timer field; else disabled. |
| Human readiness gating (`PB.isPendingInit()` or unready players) | Disables forward (Launch) button on staging page. |
| Patch not confirmed (`bPatchConfirmed == False`) | Disables forward/back on pages requiring patch decision. |
| Patch not OK (`bPatchOK == False`) | Disables progression from login page. |
| Mod selection change | Cancels wizard continuation by returning `None` next page and triggers restart. |

---

## 12. Numeric Validation

Fields:
- Max Turns
- City Elimination
- Advanced Start Points
- Turn Timer

Mechanism:
- Check each character is in `string.digits`. Reject (dialog + clearing field) if any non-digit present.
- No range validation (e.g., negative / overflow not handled; zero accepted).
- Potential risk: large inputs could exceed engine expectations (no guard here).

---

## 13. Event Binding Inventory

| Class | Event | Handler |
|-------|-------|---------|
| `ModSelectPage` | `EVT_WIZARD_PAGE_CHANGED` | `OnPageChanged` |
|  | `EVT_WIZARD_PAGE_CHANGING` | `OnPageChanging` |
| `SMTPLoginPage` | `EVT_WIZARD_PAGE_CHANGING` | `OnPageChanging` |
|  | `EVT_WIZARD_PAGE_CHANGED` | `OnPageChanged` |
| `NetSelectPage` | `EVT_WIZARD_PAGE_CHANGED` | `OnPageChanged` |
| `LoginPage` | `EVT_WIZARD_PAGE_CHANGING` | `OnPageChanging` |
|  | `EVT_WIZARD_PAGE_CHANGED` | `OnPageChanged` |
|  | `EVT_TEXT` (username/password) | `OnTextEntered` |
| `LoadSelectPage` | `EVT_WIZARD_PAGE_CHANGED` | `OnPageChanged` |
|  | `EVT_WIZARD_PAGE_CHANGING` | `OnPageChanging` |
| `ScenarioSelectPage` | `EVT_WIZARD_PAGE_CHANGED` | `OnPageChanged` |
|  | `EVT_WIZARD_PAGE_CHANGING` | `OnPageChanging` |
| `StagingPage` | `EVT_WIZARD_PAGE_CHANGED` | `OnPageChanged` |
|  | `EVT_WIZARD_PAGE_CHANGING` | `OnPageChanging` |
|  | `EVT_CHOICE` (game param dropdowns) | `OnGameChoice` |
|  | `EVT_CHOICE` (custom map options) | `OnCustomMapOptionChoice` |
|  | `EVT_CHECKBOX` (MP options) | `OnOptionChoice` |
|  | `EVT_CHECKBOX` (Victories) | `OnOptionChoice` |
|  | `EVT_CHECKBOX` (Game options) | `OnOptionChoice` |
|  | `EVT_TEXT` (turn timer) | `OnTurnTimeEntered` |
|  | `EVT_TEXT` (max turns) | `OnMaxTurnsEntered` |
|  | `EVT_TEXT` (city elimination) | `OnCityEliminationEntered` |
|  | `EVT_TEXT` (advanced start points) | `OnAdvancedStartPointsEntered` |
|  | `EVT_TEXT` (admin password) | `OnAdminPasswordEntered` |
|  | `EVT_CHOICE` (player slot dropdowns) | `OnPlayerChoice` (shared for who, civ, leader, team, difficulty) |
| `ProgressDialog` | `EVT_BUTTON` (cancel) | `OnCancelDownload` |
| `StartupIFace` | `EVT_TIMER` | `OnTimedUpdate` |

---

## 14. Launch Sequence Summary

1. Wizard starts at `ModSelectPage`.
2. User progresses through pages; backend staging object updated incrementally.
3. Upon reaching `StagingPage`, all parameters are finalizable; user must ensure player readiness.
4. User clicks Finish (forward from final page) — wizard returns success.
5. `StartupIFace.startWizard()` calls `PB.launch()` if `not PB.getDone()` (meaning engine not already terminated or canceled).
6. The PitBoss server transitions to active state (beyond scope of this file).

If user cancels at any point:
- Timer stops.
- `PB.quit()` is called.

---

## 15. In-Game Effects (Runtime Outcomes)

| Configuration Area | In-Game Impact |
|--------------------|----------------|
| Map Script & Custom Map Options | Determines terrain generation algorithm and custom parameters (e.g., resource density, climate tweaks). |
| Size / Climate / Sea Level | Affects world generation geometry and environment. |
| Era | Sets starting technologies, units, buildings, civics availability. |
| Speed | Alters scaling factors: tech cost, build times, culture growth. |
| Game Options | Rule variations (barbarian behavior, diplomacy rules, etc.). |
| MP Options | Turn handling (simultaneous/ sequential), turn timer enforcement. |
| Max Turns | Hard cap for game end (Time Victory trigger). |
| City Elimination | Number of city losses before player elimination (if option used). |
| Advanced Start Points | Allocation points for pre-game placement / purchases. |
| Victory Conditions | What victory types are enabled (exclusion shapes strategic arc). |
| Player Slots (Who/Civ/Leader/Team/Difficulty) | Defines participants, AI/human roles, team alliances, leader traits, AI competence. |
| Admin Password | Grants host administrative control during runtime (kicking players, adjusting timers, etc.). |
| Turn Timer | Real-time constraint per turn, enforcing pacing. |
| Game Password | Restricts access for joining players (public server security). |
| Scenario vs New Game | Scenario may load pre-scripted maps, events, pre-placed units, locked teams, etc. |
| Loaded Save | Continues an existing session; many creation choices locked (immutability). |
| Patch Compliance | Ensures consistent executable/data version across clients to prevent OOS (Out Of Sync) and crashes. |
| Mod Selection | Chooses rule/data set (C2C modifies base game drastically: tech tree length, eras, unit diversity, etc.). |

---

## 16. Error Handling & Robustness Observations

| Area | Approach | Risks |
|------|----------|-------|
| File dialogs (loading saves) | Veto on cancel / invalid path. | No user feedback if path blank besides no progression. |
| Password input (load save) | Re-prompts only once; on failure resets entire PB state. | User inconvenience. |
| Numeric parsing | Manual digit scan; silent acceptance of leading zeros; empty -> 0. | No min/max range; large numbers unchecked. |
| Patch failures | Flags `bPatchConfirmed=True`, sometimes `bPatchOK=False`; forward gating depends on page. | Possible inconsistent states if patch failure mid-flow. |
| Network resets | `PB.reset()` widely used when stepping backwards. | Potential data loss of already-entered details. |
| Mod reload | Immediately calls `PB.quit()` after `PB.loadMod()`. | No user confirmation; wizard stops abruptly. |
| Exception Handling | None (no try/except). | Any runtime exception will abort the interface. |
| Input Sanitization (Game Name) | Rejects empty string only. | Offensive text or invalid characters unfiltered (engine-level handling assumed). |

---

## 17. Python 2 Legacy Indicators

| Element | Modern Equivalent (Python 3) |
|---------|------------------------------|
| `xrange` | `range` |
| Old-style print absence ok | N/A |
| Integer division risk minimal | No explicit `/` operations except `optionID = event.GetId()/100 - 1` (Python 2 does integer division; in Python 3 would need `//`). |
| `string.digits` usage | Still valid in Python 3. |
| Lack of Unicode handling | Could matter with translated text. |

C2C mod environment remains anchored to Python 2.4/2.5 inside Civ4's embedded interpreter.

---

## 18. Data Structures Built from Engine Data

| Structure | Source | Purpose |
|-----------|--------|---------|
| `mapNameList` | Iteration over `PB.getNumMapScripts()` | Populate map choice. |
| `sizeList`, `climateList`, `seaLevelList`, `eraList`, `speedList` | Various `getNumX()` enumerations | Dropdown lists. |
| `optionList` | `getNumOptions()` | Not stored explicitly beyond creation loop. |
| `mpOptionsSizer` Children | `getNumMPOptions()` | Multiplayer toggles. |
| `victoriesArray` | `getNumVictories()` | Victory toggles. |
| `optionArray` | `getNumOptions()` | Game options toggles. |
| Player slot arrays (`whoArray`, `civArray`, `leaderArray`, `teamArray`, `diffArray`, `statusArray`) | `gc.getMAX_PC_PLAYERS()` | One element per potential player slot. |
| Custom map option arrays (`customItemSizerArray`, `customMapTextArray`, `customMapOptionArray`) | `PB.getNumCustomMapOptions(map)` | Dynamic map script parameterization. |

---

## 19. Flow of Control (Simplified Narrative)

1. App starts -> `StartupIFace.OnInit()` builds wizard.
2. Timer starts polling `PB.handleMessages()`.
3. User moves through pages; at each transition:
   - `OnPageChanging` validates or commits values.
   - `OnPageChanged` configures button enabled states and may trigger patch checks.
4. Patch system asynchronously calls back into `StartupIFace` which delegates to `curPage`.
5. Hosting (`PB.host`) is invoked early (new game after naming, load save after selection, scenario after scenario choose). Staging adjusts *already-hosted* parameters.
6. Staging page orchestrates final adjustments; forward button (Finish) only enabled when all readiness conditions satisfied.
7. Completing wizard -> call `PB.launch()`.
8. Timer stops; control leaves setup phase.

---

## 20. Implicit Assumptions & Constraints

- `CyPitboss` object is stateful and remains valid throughout wizard lifetime.
- Hosting can occur *before* final commit (design allows pre-host editing).
- Custom map options are tied to map script names; change invalidates previous selection state and requires rebuild.
- Patch compliance matters differently for LAN vs Internet contexts (looser acceptance).
- Player readiness states are externally updated (presumably remote clients connecting during staging).
- Advanced Start Points may be recalculated by backend (hence `refreshAdvancedStartPoints` callback).

---

## 21. Potential Edge Cases Not Explicitly Handled

| Edge Case | Consequence |
|-----------|-------------|
| Selecting a map script then changing to one with fewer custom options | UI rebuild handles; previous options lost silently. |
| User sets extremely large turn timer / max turns | May cause engine logical overflow or undesirable pacing. |
| Simultaneous remote updates while user editing local controls | Potential race causing momentary mismatch before next refresh callback. |
| Patch download partial completion without success callback (network drop) | UI progress dialog persists until engine triggers failure; no timeout logic here. |
| Changing civ on a player but leader list repopulation mid-event order | Controlled via `self.leaderRefresh` flag, but complex sequences could desync if engine lags. |
| Empty admin password submission | Allowed; may reduce security. |
| Rapid page flipping during patch checks | Globals protect some states, but no debouncing—possible repeated patch checks (depends on implementation of `PB.checkPatch()`). |

---

## 22. Security / Integrity Considerations

- Admin password captured in plain text (no masking beyond standard input control).
- Game password only prompted in public mode; LAN may be open.
- No encryption or secure storage shown.
- SMTP credentials stored via `PB.setSMTPValues` — persistence and security depend on engine.

---

## 23. Code Quality & Maintainability Notes

| Aspect | Observation |
|--------|-------------|
| Global State | Heavy reliance (`bPublic`, etc.) increases cognitive load and coupling. |
| Duplication | Repeated patterns for numeric validation and UI enabling could be abstracted. |
| Error Handling | No try/except blocks; engine API assumed reliable. |
| Hardcoded IDs | Map option ID math (`event.GetId()/100 - 1`) brittle if ID collisions arise. |
| Magic Numbers | 1000 / 2000 offsets for MP and victories; implicit contract. |
| Internationalization | Uses `localText.getText()` properly for all user-facing strings. |
| Separation of Concerns | UI logic and state manipulation intertwined; could be refactored into model-view pattern. |
| Comments | Minimal for complex flows (e.g., hosting triggers). |
| Python Version | Python 2 constructs indicate eventual modernization difficulties. |

---

## 24. Summary of Direct Game Impact

This file does not directly manipulate game map tiles, units, or simulation. Instead it **configures** all pre-launch attributes and orchestrates:

- Game ruleset selection (mod + options).
- World generation parameters.
- Victory & pacing conditions.
- Player slot allocation (AI/Human/Closed/Team/Difficulty/Leader).
- Network advertisement behavior (public vs LAN).
- Patch compliance gating prior to hosting.
- Scenario loading or save resumption.

Once `PB.launch()` is invoked, the runtime server environment (PitBoss headless host) uses the staging data constructed by interactions here. Thus, this script is the **front-end governance layer** over an authoritative backend model living in the Civ4 engine.

---

## 25. Exhaustiveness Checklist (All Prompts Satisfied)

- File purpose explained ✔
- In-game effect described ✔
- Each block/class/method explained ✔
- All imports listed with associated source files/modules ✔
- All global variables documented ✔
- All PB method calls enumerated & contextualized ✔
- UI flow + branching logic described ✔
- Patch handling documented ✔
- Player management explained ✔
- Custom map options lifecycle traced ✔
- Numeric validation and event bindings fully covered ✔
- No known constructs from the file omitted ✔

If additional repository-wide cross-references (e.g., actual implementation of `CyPitboss`) are required, they are outside the scope of this single-file analysis because that logic resides in compiled engine bindings not present as Python sources in this repository.

---

## 26. Concluding Statement

`PbWizard.py` is a legacy Civ4 Python 2-era GUI orchestration layer providing the comprehensive pre-launch configuration interface for PitBoss hosting within the Caveman2Cosmos environment. Its principal function is to collect, validate (lightly), and persist user selections into the `CyPitboss` backend, coordinate patch requirements, and manage readiness conditions before initiating the actual multiplayer server session.

