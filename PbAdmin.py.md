# Comprehensive Analysis of `Assets/Python/PitBoss/PbAdmin.py` (Caveman2Cosmos Repository)

## 1. Repository Context

The repository [`caveman2cosmos/Caveman2Cosmos`](https://github.com/caveman2cosmos/Caveman2Cosmos) is a large-scale total conversion mod for Sid Meier’s Civilization IV: Beyond the Sword. It extends the base game with massive additional content, mechanics, eras, and systems. Most core game logic hooks from Python into the C++ game engine via exposed interfaces (`Cy*` classes) implemented in the Civ4 SDK (modified for the mod) and surfaced through the `CvPythonExtensions` module.

The file `Assets/Python/PitBoss/PbAdmin.py` belongs to the PitBoss subsystem. PitBoss is Civilization IV’s dedicated server system that allows persistent multiplayer (MP) hosting. The comment near the top states:

```
# Pitboss is not yet adapted for C2C as far as we know
```

This suggests the file is legacy Firaxis code brought over from vanilla/BtS for potential future use, with minimal or no adaptation specifically for Caveman2Cosmos (C2C). It implements a **wxPython-based administrative GUI** for monitoring and controlling a running PitBoss server instance.

## 2. High-Level Purpose

`PbAdmin.py` defines a Python GUI application that:
- Connects to the game’s PitBoss interface (`CyPitboss`).
- Displays player status (name, ping, score, active turn status).
- Allows kicking connected human players.
- Displays and edits a "Message of the Day" (MotD) (local-only in current implementation—no persistence or push-up implied here).
- Displays and sends server chat.
- Displays current game name, date, turn number.
- Displays and (via dialog) allows changing the turn timer.
- Allows manual saving of the game (`PB.save(path)`).
- Allows clean shutdown of the PitBoss session (`PB.quit()`).

It is structured as a wxPython application with:
- `AdminFrame` (main window / frame).
- `AdminIFace` (application object that manages periodic updates and event loop integration).

## 3. Import Breakdown (With Associated Source Origins)

Each import is listed below with what module/file (or external package) it refers to:

| Import | Origin / Associated File or Module | Purpose |
|--------|-------------------------------------|---------|
| `from CvPythonExtensions import *` | Provided by Civilization IV SDK / game engine (a compiled Python extension, typically a `.pyd` shipped with the game or mod). Not a plain Python file—bridges C++ engine classes to Python. | Exposes `CyPitboss`, `CyGlobalContext`, `CyTranslator`, and other `Cy*` API classes used to query and control game state. |
| `import wx` | External library: wxPython (GUI toolkit). Multiple internal modules; root package `wx` aggregates wrappers for wxWidgets C++ library. | GUI widgets, events, frames, dialogs, layout, font, menus. |
| `import wx.lib.scrolledpanel` | wxPython submodule: `wx/lib/scrolledpanel.py` | Provides `ScrolledPanel`, supporting scrollable content for dynamic player lists. |
| `import time` | Standard library module: `Lib/time.py` (CPython) | Used for `time.sleep(0.01)` in custom event cycle tick. |
| `import string` | Standard library module: `Lib/string.py` | Used for `string.digits` in numeric validation helper (`IsNumericString`). |

No other imports exist. There are no relative imports or internal repository Python module references beyond `CvPythonExtensions`.

## 4. Global Objects and Their Roles

| Variable | Initialization | Role |
|----------|---------------|------|
| `PB` | `CyPitboss()` | Core interface to the PitBoss server state and control. Provides methods referenced in this file (detailed later). |
| `gc` | `CyGlobalContext()` | Global game context object (canonical Civ4 API). Gives access to players, game settings, constants. |
| `localText` | `CyTranslator()` | Localization/translation API (fetches text keys defined in XML assets). |
| `msgBox` | `None` | Placeholder (unused; commented out alternative message box logic inside `displayMessageBox`). |

These global objects allow the GUI to poll and mutate state via exported C++ game engine functions.

## 5. Constants (Resource IDs)

```python
ID_ABOUT = 101
ID_SAVE  = 102
ID_EXIT  = 103
```

These integer identifiers are used in menu command bindings.

## 6. Class: `AdminFrame(wx.Frame)`

This class defines the main GUI window. Its methods implement construction, periodic updates, event handling, and utility logic.

### 6.1 Constructor (`__init__`)
Responsible for building the entire GUI layout.

Key steps (chronological construction flow):

1. Calls superclass constructor:
   - Title is passed in dynamically by `AdminIFace` when created.
   - Initial size: 675x480.

2. Creates a single menu (`File` equivalent):
   - Items: About, Save, Exit. Uses localized text for label and help strings.
   - Translation keys used (examples): `"TXT_KEY_PITBOSS_ABOUT"`, `"TXT_KEY_PITBOSS_SAVE"`, etc.
   - Strips HTML from text (`localText.stripHTML(strFile)`).

3. Initializes multiple arrays aligning GUI rows to player indices:
   - `self.nameArray` (StaticText per player).
   - `self.pingArray`
   - `self.scoreArray`
   - `self.kickArray` (Buttons).

   IMPORTANT: These arrays are appended to only when a player is ever alive. But indexing later assumes the row number matches `rowNum`. This works only because iteration order over `xrange(gc.getMAX_PC_PLAYERS())` and appending in contiguous index sequence. (Potential fragility if non-alive players appear interspersed; see Section 12 caveats).

4. Adds title bar area:
   - Displays `<GameName> - <GameDate>` via:
     - `PB.getGamename()`
     - `PB.getGamedate(False)`
   - Font size set to 18.

5. Conditional Turn Timer row:
   - Checks `PB.getTurnTimer()` (likely returns boolean or int).
   - Adds a button to modify timer (`OnChangeTimer`).
   - Adds a `StaticText` (`self.timerDisplay`) updated later with `getTimerString`.

6. Player Panel (Scrollable):
   - Uses `wx.lib.scrolledpanel.ScrolledPanel`
   - For each `rowNum` in `[0, gc.getMAX_PC_PLAYERS())`:
     - Checks `gc.getPlayer(rowNum).isEverAlive()`.
     - Creates a `StaticBox` container per player (labeled with localized `"TXT_KEY_PITBOSS_PLAYER"` with parameter `(rowNum+1,)`).
     - Creates horizontally laid out child boxes:
       - Player Name (label + value)
       - Ping
       - Score
       - Kick button
     - Kick button disabled initially; bound to `OnKick`.
     - Appends references to arrays for later dynamic update.

   Methods referenced indirectly:
   - `gc.getPlayer(i)` returns a player object (C++ side).
   - Player object method `isEverAlive()` used as filter.

7. Save & Exit Buttons (lower-left panel):
   - Save -> `OnSave`
   - Exit -> `OnExit`

8. Message of the Day (MotD) Group:
   - `self.motdCheckBox` (toggle using `SetValue(false)`)
     - NOTE: This uses lowercase `false` instead of `False` (Python boolean). This would normally raise `NameError` in standard Python. It implies:
       - Either the environment injects a name `false = False`
       - Or this path is seldom executed
       - Or it is a legacy oversight.
     - Potential bug (See Section 12).
   - `self.motdDisplayBox`: read-only multiline text box holding the MotD content.
   - Change button -> `OnChangeMotD` (lets user edit via dialog; no direct push to server is visible here).

9. Chat Panel:
   - `self.chatLog`: read-only multiline log.
   - `self.chatEdit`: entry line, bound to `OnSendChat` on Enter key.

10. Layout:
    - Left side: players and control buttons.
    - Right side: MotD + Chat.
    - Entire layout aggregated with sizers (standard wxPython pattern).

11. Menu event bindings:
    - `ID_ABOUT` -> `OnAbout`
    - `ID_SAVE` -> `OnSave`
    - `ID_EXIT` -> `OnExit`
    - Frame close event -> `OnCloseWindow`

### 6.2 Method: `getTimerString(self, turnSlices)`

Purpose:
- Converts a “turn slices” quantity into a `H:MM:SS` string.
- Civ4’s simultaneous turn timer internally tracks time in “slices” (typical: 4 slices per second in Civ4 engine).
- Logic:
  1. Only recompute if `turnSlices % 4 == 0` (i.e., every second).
  2. If negative -> clamp to `"0:00:00"`.
  3. Derive seconds = `turnSlices/4`.
  4. Compute hours, minutes, seconds with integer division.
  5. Format zero-padded minutes/seconds; hours not zero-padded.

Return value:
- The *new* computed string or the previous label (no change) if not an update boundary.

Side effect coupling:
- It expects `self.timerDisplay` already created (only present if a timer exists).
- Caller: `update()`.

### 6.3 Method: `update(self)`

Periodic refresh. Called externally by `AdminIFace.update()`.

Responsibilities:
1. Checks if game turn number changed (`PB.getGameturn()`).
   - If so, updates window title to reflect current date and name.
2. If turn timer exists:
   - Calls `getTimerString(PB.getTurnTimeLeft())`.
   - If changed, updates `self.timerDisplay`.
3. Iterates players again (same range):
   - Fetches `playerData = PB.getPlayerAdminData(rowNum)` (a PitBoss-specific data object).
     Likely contains:
     - `bTurnActive` (bool)
     - `bHuman`
     - `bClaimed`
     - Name via `getName()`
     - Ping via `getPing()`
     - Score via `getScore()`
   - Updates GUI label states ONLY if changed (optimization to avoid unnecessary repaints).
   - Adds a leading `*` to name if `not bTurnActive` (apparently marks players who have NOT ended turn).
   - Enables or disables the Kick button depending on `(bHuman and bClaimed)`.

Important Implementation Note:
- Arrays like `self.nameArray[rowNum]` assume a 1:1 mapping of rowNum to index in `nameArray`. Because the arrays are appended conditional on `isEverAlive()`, if some indices are skipped (non-ever-alive players), indexing could mismatch. However, because the iteration simultaneously uses rowNum and only appends when alive, a surviving player at index `n` in arrays corresponds to the *nth alive player*, not necessarily `rowNum`. Yet the code uses `self.nameArray[rowNum]`, which will fail or produce misalignment if any early players are dead while later ones are alive. This is latent fragility. (See Section 12.)

### 6.4 Method: `OnKick(self, event)`

Workflow:
1. Extracts `rowNum` from `event.GetId()` (the button id was set to the player index).
2. Opens a confirmation dialog using translation keys, inserting player name via `PB.getName(rowNum)`.
3. If confirmed (`wx.ID_YES`): calls `PB.kick(rowNum)`.
4. Destroys dialog.

Assumptions:
- `PB.kick` handles disconnection, state broadcast to players, cleanup serverside.

### 6.5 Method: `OnAbout(self, event)`

Displays version:
- Uses `PB.getVersion()` in localized about dialog.

### 6.6 Method: `OnSave(self, event)`

Allows manual save:
1. Opens `wx.FileDialog`:
   - Default directory: `".\saves\multi"` (Windows-path style).
   - Default filename: `"Pitboss_" + PB.getGamedate(True) + ".CivBeyondSwordSave"`
   - Wildcard localized—filters to `.CivBeyondSwordSave`.
2. If user picks file:
   - Calls `PB.save(path)`.
   - Depending on success/failure, displays an appropriate localized message box.

Effects on Gameplay:
- Initiates a server-side snapshot of the game state (PitBoss save). Does not end the turn automatically; purely persistence.

### 6.7 Method: `OnChangeMotD(self, event)`

Allows editing MotD text:
1. Pops `wx.TextEntryDialog` with description/title localization.
2. On OK, puts value into `self.motdDisplayBox`.
3. NO persistence layer shown.
4. NO call to PitBoss or broadcast function—so effect is local to admin GUI only unless some external polling picks it up through `getMotD()` (see AdminIFace section).

### 6.8 Method: `OnChangeTimer(self, event)`

Turn timer modifications:
1. Creates a dialog asking for new turn time (units likely minutes—Civ4 internal).
2. Pre-populates with `gc.getGame().getPitbossTurnTime()`.
3. On OK:
   - Validates with `IsNumericString`.
   - If invalid: shows error + clears entry dialog (though dialog is already closing logically; might indicate a potential UX oddity).
   - If valid: calls `PB.turnTimerChanged(int(dlg.GetValue()))`.

Game Effect:
- Immediately updates the PitBoss server's allowed turn duration (applies to future timers). The server presumably recalculates remaining time or resets for next turn depending on implementation in C++ (not visible here).

### 6.9 Method: `OnSendChat(self, event)`

Chat dispatch:
1. If entry box not empty:
   - Calls `PB.sendChat(self.chatEdit.GetValue())`.
   - Clears input box.

Game Effect:
- Broadcasts a server/admin chat message to connected players via the PitBoss infrastructure.

### 6.10 Method: `OnExit(self, event)`

Closes the frame—calls `self.Close(True)` which triggers the close event eventually calling `OnCloseWindow`.

### 6.11 Method: `OnCloseWindow(self, event)`

Shutdown handler:
- Calls `PB.quit()`
- Destroys the frame `self.Destroy()`.
Game Effect:
- Shuts down the PitBoss server session (assuming `PB.quit()` terminates the server or deregisters this admin UI from the engine).

### 6.12 Method: `IsNumericString(self, myStr)`

Simple validation:
- Returns `True` iff every character in `myStr` is a digit (`0–9`).
- Uses `string.digits`.

Edge case:
- Empty string returns `True` (loop not entered)—not caught explicitly. Caller checks `if szValue != ""` before invoking deeper logic, so safe.

## 7. Class: `AdminIFace(wx.App)`

Encapsulates the application context and a custom per-frame update routine.

### 7.1 Method: `OnInit(self)`

Initializes the application:
1. Creates `AdminFrame`:
   - Title uses `localText.getText("TXT_KEY_PITBOSS_SAVE_SUCCESS", (PB.getGamename(), ))`. This is semantically odd: a “save success” key used as window title with the game name inserted. Possibly a placeholder or mismatch (residual localization reuse).
2. Shows the frame.
3. Stores reference and returns `True`.

### 7.2 Method: `update(self)`

Manual event processing loop:
1. Creates a new `wx.EventLoop()` each call.
2. Temporarily swaps it in as the active loop (`wx.EventLoop.SetActive(evtloop)`).
3. Calls `self.adminFrame.update()` (refresh UI model).
4. Dispatches all pending events (`while evtloop.Pending(): evtloop.Dispatch()`).
5. Sleeps 0.01 seconds (throttling CPU usage).
6. Calls `self.ProcessIdle()` (let idle handlers run).
7. Restores previous event loop.

Why?
- This design implies the PitBoss environment (game engine) is not running a standard wx main loop. Instead, the engine likely calls `AdminIFace.update()` periodically from a host loop. This is a cooperative integration pattern typical when embedding a GUI in a non-GUI-driven main loop (like a game server tick loop).

### 7.3 Method: `refreshRow(self, iRow)`

Stub method returning `True`. Potential placeholder for integrating more granular update logic (unused).

### 7.4 Method: `getMotD(self)`

Public accessor:
- If MotD checkbox is checked, returns MotD text.
- Else returns empty string.
Use Case:
- External engine code (C++) might poll this to send the MotD to newly connecting clients or during status queries.

### 7.5 Method: `addChatMessage(self, message)`

Appends a message to chat log:
1. Sanitizes via `localText.stripHTML(message)`.
2. Appends newline and then message.

Likely Called By:
- The PitBoss engine via Python callback hooking when messages arrive from players (not shown here but typical Civ4 Python callback patterns exist—e.g., global functions in other files might route to this instance).

### 7.6 Method: `displayMessageBox(self, title, desc)`

Currently simplified:
- Instead of GUI message box (commented out), it concatenates and calls `PB.consoleOut(outMsg)`.
Meaning:
- Prints administrative messages to console/log rather than opening modal UI.

## 8. External API Usage (Inferred from `CyPitboss`, `CyGlobalContext`, etc.)

Below are the methods invoked on external objects:

### 8.1 `CyPitboss` (PB)
| Method | Usage Purpose |
|--------|---------------|
| `getGameturn()` | Current turn number (compared to update title). |
| `getGamename()` | Game session name (displayed in title, file naming). |
| `getGamedate(bSaveFormat)` | Game date string; `True` variant used for save filename; `False` for display. |
| `getTurnTimer()` | Boolean or numeric indicating presence of an enforced timer. |
| `getTurnTimeLeft()` | Remaining time (in "turn slices"). |
| `getPlayerAdminData(playerIndex)` | Returns a struct-like object with admin-relevant fields (described earlier). |
| `kick(playerIndex)` | Disconnect / remove a human player. |
| `getVersion()` | PitBoss engine version. |
| `save(path)` | Returns success boolean for writing a save file. |
| `turnTimerChanged(int)` | Applies new turn timer setting. |
| `sendChat(text)` | Broadcasts a chat message from admin. |
| `quit()` | Shuts down server / ends session. |
| `consoleOut(text)` | Outputs to server console/log. |
| `getName(playerIndex)` | Returns player's display name (used in kick confirmation). |

### 8.2 `CyGlobalContext` (gc)
| Method | Purpose |
|--------|---------|
| `getMAX_PC_PLAYERS()` | Upper bound for player iteration. |
| `getPlayer(i)` | Retrieve player object. |
| `getGame()` | Retrieve game object. |

### 8.3 Player Object (`gc.getPlayer(i)`)
| Method / Property | Purpose |
|-------------------|---------|
| `isEverAlive()` | Filters out never-used player slots (e.g., unused civ slots). |

### 8.4 Game Object (`gc.getGame()`)
| Method | Purpose |
|--------|---------|
| `getPitbossTurnTime()` | Current numeric timer setting (probably minutes). |

### 8.5 Player Admin Data Object (`playerData`)
| Property / Method | Purpose |
|-------------------|---------|
| `bTurnActive` | Whether player has ended turn (False triggers `*` prefix). |
| `bHuman` | Eligibility for kick. |
| `bClaimed` | Likely indicates slot is occupied by a connected client. |
| `getName()` | Name for display. |
| `getPing()` | Ping value (string or numeric; shown directly). |
| `getScore()` | Score (numeric; shown directly). |

## 9. GUI Behavior Summary

| Feature | Mechanism | In-Game Effect |
|---------|-----------|----------------|
| Turn/Date display | Polls PitBoss each update | Informational only |
| Turn Timer display | Slices -> formatted string | Reflects server countdown |
| Modify Turn Timer | Dialog -> `turnTimerChanged` | Adjusts future time allocation for turns |
| Player Status List | Repeated Poll via `getPlayerAdminData` | Reflects live presence/score/ping |
| Kick Player | Button -> confirmation -> `kick` | Removes player from session |
| Save Game | File dialog -> `save` | Persists current game to disk |
| MotD (local) | UI text field + checkbox | Potentially polled via `getMotD()` by engine |
| Chat Send | Entry -> `sendChat` | Broadcasts to all players |
| Chat Receive | `addChatMessage` integration point | Displays incoming messages |
| Exit | Menu/button/close -> `quit` | Shuts down server session |

## 10. Event Flow (Typical Loop)

1. External environment calls `AdminIFace.update()` periodically (likely every frame or tick).
2. `AdminIFace.update()`:
   - Installs temporary event loop.
   - Calls `AdminFrame.update()` which:
     - Refreshes titles, timer, player info.
   - Processes pending wx events (buttons, keypresses, etc.).
   - Sleeps 10 ms.
   - Restores previous loop.
3. User actions (buttons, menu commands) trigger bound handlers.
4. Handlers call `PB` methods to alter game server state.
5. Engine may invoke Python callbacks (not shown here) to interact with this UI object for chat injection (e.g., calling `addChatMessage`).

## 11. Potential Issues, Edge Cases, and Technical Debt

| Topic | Description | Impact |
|-------|-------------|--------|
| `false` vs `False` | `self.motdCheckBox.SetValue(false)`—invalid in standard Python. | Would raise `NameError` unless environment defines `false`. Bug risk. |
| Player Array Indexing | Arrays are appended only for alive players, but later accessed via `self.nameArray[rowNum]`. | If any earlier slot is dead, indices diverge causing misaligned or out-of-range access. |
| MotD Persistence | Modified MotD not pushed to server or persisted. | Feature incomplete / cosmetic only unless polled elsewhere. |
| Title Localization Key | Uses a “save success” key to show game name in title. | Potential incorrect string in UI. |
| No Error Handling on Many PB Calls | Assumes success (e.g., `kick`, `turnTimerChanged`, `sendChat`). | Silent failures if underlying engine errors. |
| Timer Update Efficiency | Only recomputes string every second, but still loops every update cycle and reads label; fine but could track last slices for less branching. | Minor optimization. |
| Hardcoded Paths | Save directory string uses Windows-style and a relative path. | Portability / expectation mismatch if environment differs. |
| UI Thread Assumptions | Manual event loop manipulation diverges from standard `MainLoop()`. | Could complicate adding asynchronous dialogs or long-running tasks. |
| Internationalization Parameter Use | Some keys pass tuples with values; consistent but possible mismatch if incorrect key signature. | Localization correctness risk. |

## 12. Security / Stability Considerations

- Kicking and timer changes rely on the assumption that `event.GetId()` == player index. If a malicious modification or unexpected custom widget reuse occurred, could target incorrect player.
- File save overwriting allowed (`wx.OVERWRITE_PROMPT` protects via dialog only).
- No explicit exception handling—any unexpected failure in engine calls could crash the GUI (depending on how embedding handles Python exceptions).

## 13. How This File Affects Game Behavior

Direct Effects:
- Provides administrative control path to:
  - Remove players (`kick`).
  - Alter turn pacing (`turnTimerChanged`).
  - Initiate saves (`save`).
  - Shut down server (`quit`).
  - Send broadcast chat (`sendChat`).

Indirect / Informational Effects:
- Displays operational metrics (ping, score).
- Aids in monitoring progress without joining as a player client.

Non-Effects (Not Present Here):
- Does NOT implement player assignment.
- Does NOT push MotD upstream (no direct `PB.setMotD()` call).
- Does NOT alter game rules outside timer and player presence.
- Does NOT handle reconnection logic or network status beyond ping display.

## 14. Code Block / Functional Region Mapping

| Region Start (Approx) | Purpose |
|-----------------------|---------|
| Header comments | Attribution, status note about PitBoss adaptation |
| Globals (`PB`, `gc`, `localText`) | Bind to engine APIs |
| Resource IDs | Menu mapping constants |
| `class AdminFrame` | Complete GUI frame definition |
| `__init__` large block | Sizer creation and widget instantiation |
| `getTimerString` | Formatting logic for countdown |
| `update` | Periodic synchronization with server state |
| Event handlers (`OnKick`, `OnAbout`, …) | User interaction responses |
| Utility (`IsNumericString`) | Input validation helper |
| `class AdminIFace` | Application harness for embedded event loop |
| Methods of `AdminIFace` | Integration points for external driver loop |
| Chat & message bridging | `addChatMessage`, `displayMessageBox` |

## 15. Suggested Improvements (If Modernizing)

| Improvement | Rationale |
|-------------|-----------|
| Fix `false` -> `False` | Ensure compatibility with standard Python interpreter. |
| Rebuild player row indexing | Maintain a mapping `playerIndex -> UI slot` or store dict keyed by player index. |
| Add exception handling wrappers | Improve resilience if engine calls fail. |
| Persist MotD | Provide `PB.setMotD()` API if available or write to a config file. |
| Replace manual event loop with wx.App MainLoop if possible | Simplify and reduce complexity—unless embedding constraints prevent it. |
| Validate numeric input with `str.isdigit()` | Replace custom numeric loop with built-in. |
| Normalize path handling with `os.path.join` | Improve portability. |
| Introduce logging abstraction | Instead of direct `consoleOut` calls—centralize admin logs. |
| Use f-strings (Python 3) if environment upgraded | Cleaner string formatting (currently legacy style). |
| Add tooltips / dynamic status | Better UX for admin operators. |

## 16. Summary

`PbAdmin.py` is a legacy wxPython administrative control panel for Civilization IV PitBoss, adapted (but not fully integrated) into the Caveman2Cosmos mod. It exposes essential operational controls (saving, time management, kicking, shutdown, chat) and displays real-time metadata about connected players and session state. Some code patterns reveal its origin in older Python (Civ4 shipped with Python 2.4/2.5 era) and incomplete adaptation (e.g., `false`, indexing assumptions, MotD non-persistence). Despite limitations, it forms a critical potential tool for headless or dedicated multiplayer server management if PitBoss is actively used within the C2C context.

The file does not define game mechanics; instead, it is a supervisory interface layered atop the existing engine-provided PitBoss API via `CvPythonExtensions`. Any changes here would strictly influence administrative workflow and UI presentation—not core simulation logic.

## 17. Exhaustive List of All Functions / Methods Defined

| Class / Scope | Name | Type | Parameters | Direct External Calls |
|---------------|------|------|------------|-----------------------|
| AdminFrame | `__init__` | constructor | `(self, parent, ID, title)` | `PB.getGameturn`, `PB.getGamename`, `PB.getGamedate`, `PB.getTurnTimer`, `gc.getMAX_PC_PLAYERS`, `gc.getPlayer`, `localText.getText`, `localText.stripHTML` |
| AdminFrame | `getTimerString` | instance method | `(self, turnSlices)` | (None external besides `self.timerDisplay`) |
| AdminFrame | `update` | instance method | `(self)` | `PB.getGameturn`, `PB.getGamename`, `PB.getGamedate`, `PB.getTurnTimer`, `PB.getTurnTimeLeft`, `gc.getMAX_PC_PLAYERS`, `gc.getPlayer`, `PB.getPlayerAdminData` |
| AdminFrame | `OnKick` | event handler | `(self, event)` | `PB.getName`, `PB.kick` |
| AdminFrame | `OnAbout` | event handler | `(self, event)` | `PB.getVersion` |
| AdminFrame | `OnSave` | event handler | `(self, event)` | `PB.getGamedate`, `PB.save` |
| AdminFrame | `OnChangeMotD` | event handler | `(self, event)` | (None external) |
| AdminFrame | `OnChangeTimer` | event handler | `(self, event)` | `gc.getGame().getPitbossTurnTime`, `PB.turnTimerChanged` |
| AdminFrame | `OnSendChat` | event handler | `(self, event)` | `PB.sendChat` |
| AdminFrame | `OnExit` | event handler | `(self, event)` | (Calls `self.Close`) |
| AdminFrame | `OnCloseWindow` | event handler | `(self, event)` | `PB.quit` |
| AdminFrame | `IsNumericString` | helper | `(self, myStr)` | `string.digits` |
| AdminIFace | `OnInit` | app init | `(self)` | `localText.getText`, `PB.getGamename` |
| AdminIFace | `update` | app loop | `(self)` | `self.adminFrame.update`, `time.sleep` |
| AdminIFace | `refreshRow` | stub | `(self, iRow)` | (None) |
| AdminIFace | `getMotD` | accessor | `(self)` | (Reads GUI state only) |
| AdminIFace | `addChatMessage` | message log | `(self, message)` | `localText.stripHTML` |
| AdminIFace | `displayMessageBox` | logging | `(self, title, desc)` | `PB.consoleOut` |

## 18. All Translation Keys Referenced (for completeness)

(Useful if auditing localization dependencies)

- `TXT_KEY_PITBOSS_ABOUT`
- `TXT_KEY_PITBOSS_ABOUT_TEXT`
- `TXT_KEY_PITBOSS_SAVE`
- `TXT_KEY_PITBOSS_SAVE_TEXT`
- `TXT_KEY_PITBOSS_EXIT`
- `TXT_KEY_PITBOSS_EXIT_TEXT`
- `TXT_KEY_PITBOSS_FILE`
- `TXT_KEY_PITBOSS_PLAYER`
- `TXT_KEY_PITBOSS_WHO`
- `TXT_KEY_PITBOSS_PING`
- `TXT_KEY_PITBOSS_SCORE`
- `TXT_KEY_PITBOSS_KICK`
- `TXT_KEY_PITBOSS_SAVE_GAME`
- `TXT_KEY_MAIN_MENU_EXIT_GAME`
- `TXT_KEY_PITBOSS_MOTD_TITLE`
- `TXT_KEY_PITBOSS_MOTD_TOGGLE`
- `TXT_KEY_PITBOSS_MOTD_HELP`
- `TXT_KEY_PITBOSS_MOTD_CHANGE`
- `TXT_KEY_PITBOSS_MOTD_CHANGE_HELP`
- `TXT_KEY_PITBOSS_CHAT_TITLE`
- `TXT_KEY_PITBOSS_CHAT_LOG_HELP`
- `TXT_KEY_PITBOSS_CHAT_EDIT_HELP`
- `TXT_KEY_MP_OPTION_TURN_TIMER`
- `TXT_KEY_PITBOSS_VERSION`
- `TXT_KEY_PITBOSS_ABOUT_BOX_TITLE`
- `TXT_KEY_PITBOSS_SAVE_AS`
- `TXT_KEY_PITBOSS_SAVE_AS_TEXT`
- `TXT_KEY_PITBOSS_ERROR_SAVING`
- `TXT_KEY_PITBOSS_SAVE_ERROR`
- `TXT_KEY_PITBOSS_SAVE_SUCCESS`
- `TXT_KEY_PITBOSS_SAVED`
- `TXT_KEY_PITBOSS_KICK_VERIFY`
- `TXT_KEY_PITBOSS_KICK_VERIFY_TITLE`
- `TXT_KEY_PITBOSS_MOTD_POPUP_DESC`
- `TXT_KEY_PITBOSS_MOTD_POPUP_TITLE`
- `TXT_KEY_PITBOSS_TURN_TIMER_NEW`
- `TXT_KEY_PITBOSS_TURNTIMER_ERROR_DESC`
- `TXT_KEY_PITBOSS_TURNTIMER_ERROR_TITLE`

## 19. Final Notes

This file stands as a bridge between a human administrator and the PitBoss engine for Civilization IV. While currently flagged as “not yet adapted” for Caveman2Cosmos, it provides a foundation that—if refined—could support long-form asynchronous multiplayer sessions for this expansive mod. Modernizing it would involve Python version updates, structural indexing corrections, a unified event loop, and integration of MotD and additional admin controls.

