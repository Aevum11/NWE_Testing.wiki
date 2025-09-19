# Caveman2Cosmos: `Assets/Python/DataStorage/SystemPaths.py` — Exhaustive Technical Analysis

## 1. File Identity

- **Path:** `Assets/Python/DataStorage/SystemPaths.py`
- **Role:** Centralized path bootstrapper for the Caveman2Cosmos (C2C) mod; establishes global directory variables used by a wide range of subsystems (configuration loading, user preference persistence, logging, autosaving, debugging, feature configuration).
- **Invocation Point:** Explicitly initialized early during Python startup via `CvEventManager.onInit`, which calls `SystemPaths.init()`.
- **Primary Globals Exposed:**
  - `userDir` — Root of the user's Civilization IV "My Games" directory (extended later with `\My Games\<ExecutableBasename>`).
  - `modDir` — Absolute path to the C2C mod installation inside the game's `Mods` folder.
  - `userSettingsDir` — Directory inside the mod (`<modDir>\UserSettings`) that holds mod-specific persistent state (e.g., UI preferences).
- **Design Pattern:** Lightweight global singleton module — state established once, reused via `import SystemPaths as SP`.

## 2. High-Level Purpose and In‑Game Effect

Although this module does not directly alter gameplay mechanics (no game objects, no event logic), it *enables* multiple user-facing and developer-facing features:

| Feature / System | Uses SystemPaths For | In‑Game/User Impact |
|------------------|----------------------|---------------------|
| BUG / C2C configuration loading (`BugInit`, `EnhancedTechConquest`, etc.) | Locating config XML/INI files under `<modDir>\Assets\...` | Ensures mod settings are readable. |
| Autosave customization (`Contrib/AutoSave.py`) | `userDir` → saves path `\Saves\...` | Custom save folder naming & organization. |
| Autolog / StatusDump / OOS logging (`Contrib/autolog.py`, `Contrib/StatusDump.py`, `OOSLogger.py`, `BUG/BugFile.py`) | Creating log directories under `modDir` or log files under `userDir\Logs` | Player & developer diagnostics, forum reporting. |
| Advisor / UI persistence (`CvDomesticAdvisor.py`, `CvCivicsScreen.py`) | Writing user settings into `<modDir>\UserSettings\...` | Remembers UI layout, tab, and page selections across sessions. |
| Screen resolution persistence (implied by `ScreenResolution.init(dir)` in `CvEventManager.onInit`) | Passing `userDir` | Customized resolution / UI scaling retention. |
| Config parser extension (`CvConfigParser.py`) | Searching for `.ini` under mod assets via `SP.joinModDir` | Dynamic tweaking of features (e.g., Enhanced Tech Conquest parameters). |

If `SystemPaths.init()` fails (e.g., registry failure, encoding errors), numerous peripheral systems lose their persistence and logging capabilities, degrading user experience and diagnostic capacity.

## 3. Complete Code (Original) with Structural Segmentation

```python
# Data storage python, values are set in CvEventManager.onInit.
from os import path, mkdir

def init():
    import sys
    global userDir, modDir, userSettingsDir

    #############################################
    def __getRegValue(subkey, name):
        import _winreg
        try:
            return _winreg.QueryValueEx(_winreg.OpenKey(_winreg.HKEY_CURRENT_USER, subkey), name)[0]
        except:
            return None
    #############################################

    myDocuments = None
    try:
        myDocuments = __getRegValue(r"Software\Microsoft\Windows\CurrentVersion\Explorer\Shell Folders", "Personal")
    except:
        try: # Vista
            myDocuments = __getRegValue(r"Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders", "Personal")
        except:
            print "Cannot find 'My Documents' folder registry key"

    if myDocuments:
        try:
            userDir = myDocuments.encode('utf-8')
        except:
            print "Encoding error for 'My Documents' path"

    dirBtS = path.dirname(sys.executable).encode('utf-8')

    modDir = dirBtS + "\\Mods\\Caveman2Cosmos"

    # Create UserSettings folders if missing.
    userSettingsDir = modDir + "\\UserSettings"
    initUserSettingsDir()

    userDir += "\\My Games\\" + path.basename(dirBtS)

    sprint = "------------------------ SystemPaths.init ---------------------------\n"
    sprint += " The following paths are now stored here with these variable names\n"
    sprint += "---------------------------------------------------------------------\nCaveman2Cosmos\n"
    sprint += "        userDir: %s\n" %userDir
    sprint += "         modDir: %s\n" %modDir
    sprint += "userSettingsDir: %s\n" %userSettingsDir
    sprint += "\nAccess:\n\timport SystemPaths as SP\n\tSP.userDir\n"
    sprint += "------------------------------END------------------------------------"
    print sprint

    return userDir

def initUserSettingsDir():
    if not path.isdir(userSettingsDir):
        print "SystemPaths - initUserSettingsDir()\n\tUserSettings directory " + userSettingsDir + " not found, creating it."
        mkdir(userSettingsDir)

    if not path.isdir(userSettingsDir + "\\DomesticAdv"):
        mkdir(userSettingsDir + "\\DomesticAdv")

def isFile(aPath):
    return path.isfile(aPath)

def joinModDir(*paths):
    return path.join(modDir, *paths)
```

## 4. Line‑by‑Line / Block Explanation

### Module Header & Imports

- `from os import path, mkdir`
  - Imports `path` (submodule functions) and `mkdir` from Python's standard `os` library (`os.py`).
  - Provides filesystem path manipulation and directory creation.
- No top-level global variables are initialized here; they are created lazily in `init()`.

### Function: `init()`

Purpose: Establish global directories and print a diagnostic summary. Returns `userDir` for convenience (used immediately by caller `CvEventManager.onInit`).

Detailed steps:

1. `import sys`
   - Imports Python's `sys` module (standard library) to access the running executable path (`sys.executable`), which for Civ4 BTS points to the game executable.
2. `global userDir, modDir, userSettingsDir`
   - Prepares to set these as module-level globals accessible to any importer.
3. Nested helper: `__getRegValue(subkey, name)`
   - Imports `_winreg` (Windows-only registry API; Python 2 name; renamed `winreg` in Python 3).
   - Tries to open a registry key under `HKEY_CURRENT_USER` and extract the value.
   - Returns `None` on any failure (broad `except`).
   - Targets retrieval of the "Personal" folder = Windows "My Documents".
4. Registry probing:
   - First tries `Software\Microsoft\Windows\CurrentVersion\Explorer\Shell Folders`.
   - On failure, falls back to `...User Shell Folders` (Vista and later redirection).
   - On complete failure prints: `"Cannot find 'My Documents' folder registry key"`.
5. If `myDocuments` found:
   - Attempts UTF-8 encoding (`myDocuments.encode('utf-8')`).
     - In Python 2 this converts a (possibly Unicode) string to a UTF-8 encoded byte `str`.
     - On encoding error prints an error; DOES NOT provide fallback or default, risking later `NameError` if `userDir` never assigned.
6. `dirBtS = path.dirname(sys.executable).encode('utf-8')`
   - Gets the directory containing the Civ4 BTS executable.
   - Encodes to UTF-8 (again producing a byte string).
7. `modDir = dirBtS + "\\Mods\\Caveman2Cosmos"`
   - Constructs absolute path to the mod installation.
   - Assumes standard Firaxis folder layout: `<BTS Install>\Mods\Caveman2Cosmos`.
   - Uses string concatenation with hard-coded backslashes (Windows-only style).
8. Establish User Settings root:
   - `userSettingsDir = modDir + "\\UserSettings"`
   - Calls `initUserSettingsDir()` immediately to ensure persistence directories exist before other modules use them.
9. Append Civ4 "My Games" structure:
   - `userDir += "\\My Games\\" + path.basename(dirBtS)`
   - Example:
     - Suppose registry returns: `C:\Users\Alice\Documents`
     - `path.basename(dirBtS)` when `dirBtS = C:\Games\Civ4\Beyond the Sword` ⇒ `"Beyond the Sword"`
     - Final `userDir`: `C:\Users\Alice\Documents\My Games\Beyond the Sword`
   - This matches standard Civ4 per-user storage area (Saves, Logs, Replays, etc.).
10. Diagnostic dump:
    - Builds multi-line string documenting `userDir`, `modDir`, `userSettingsDir`.
    - Offers usage snippet: `import SystemPaths as SP; SP.userDir`.
    - Prints to stdout (visible in PythonDbg.log or console).
11. Returns `userDir`.

### Function: `initUserSettingsDir()`

Ensures that:
- `<modDir>\UserSettings` exists (creates it if missing).
- Subdirectory `<modDir>\UserSettings\DomesticAdv` exists (for Domestic Advisor preference persistence).

Messages printed if creation is required.

### Function: `isFile(aPath)`

Thin wrapper: `return path.isfile(aPath)`.

Usage rationale:
- Provides consistent API under `SystemPaths` namespace.
- Reduces repeated imports in consumers like `BugInit.loadMod`.

### Function: `joinModDir(*paths)`

Wrapper for `path.join(modDir, *paths)`:
- Normalizes path joining (uses platform-aware separator if ever ported).
- Encourages consumers to avoid manual string concatenation (though many still concatenate with `\\`).

### Globals Established During Runtime

| Name | When Set | Example Value | Used By |
|------|----------|---------------|---------|
| `userDir` | Inside `init()` after registry success | `C:\Users\<User>\Documents\My Games\Beyond the Sword` | Autosave, Logs, OOS logger, Save path providers. |
| `modDir` | Inside `init()` | `C:\Program Files\Firaxis Games\Sid Meier's Civilization 4\Beyond the Sword\Mods\Caveman2Cosmos` | Config loaders, UI persistence, EnhancedTechConquest, BUG initialization. |
| `userSettingsDir` | Inside `init()` | `<modDir>\UserSettings` | Domestic Advisor, Civic screen, general preference storage. |

## 5. Referencing Modules (Confirmed From Retrieved Results)

Search results are capped (only a portion of repository references available here). There may be additional modules importing `SystemPaths` beyond those listed below.

| Module (Path) | Import Style | Usage of SystemPaths |
|---------------|-------------|----------------------|
| `Assets/Python/CvEventManager.py` | `import SystemPaths` | Calls `SystemPaths.init()` during `onInit`, supplying return to `ScreenResolution.init(dir)`. Critical bootstrap. |
| `Assets/Python/BUG/BugInit.py` | `import SystemPaths as SP` | Constructs config XML path: `SP.modDir + "\Assets\Config\%s.xml"`. Uses `SP.isFile()`. |
| `Assets/Python/BUG/BugFile.py` | `import SystemPaths as SP` | Fallback autolog path via `SP.joinModDir("Autolog")`. |
| `Assets/Python/Contrib/autolog.py` | `import SystemPaths as SP` | Determines log path; ensures log directory; fallback to `SP.joinModDir("Autolog")`. |
| `Assets/Python/Contrib/StatusDump.py` | `import SystemPaths as SP` | Fallback status dump directory same as autolog path. |
| `Assets/Python/Contrib/AutoSave.py` | `import SystemPaths as SP` (inside `init()`) | Sets `_saveDir = SP.userDir + "\\Saves"` for autosave file naming. |
| `Assets/Python/OOSLogger.py` | `import SystemPaths as SP` (inside `writeLog()`) | Writes OOS log under `SP.userDir + "\\Logs\\"`. |
| `Assets/Python/CvConfigParser.py` | `import SystemPaths as SP` (inside `__init__`) | Builds list `[SP.joinModDir("Assets", filename)]` to read .ini files. |
| `Assets/Python/EnhancedTechConquestUtils/EnhancedTechConquest.py` | `import SystemPaths` | Reads configuration file from `SystemPaths.modDir + "\\Assets\\Caveman2Cosmos Config.ini"`. |
| `Assets/Python/Screens/Advisors/CvCivicsScreen.py` | `import SystemPaths as SP` (inside `onClose`) | Persists civic screen state: `<modDir>\UserSettings\CivicScreen.txt`. |
| `Assets/Python/Screens/Advisors/CvDomesticAdvisor.py` | `import SystemPaths as SP` | Loads & saves Domestic Advisor layout at `<modDir>\UserSettings\DomesticAdv\DomesticAdv.txt`. |

(Additional modules not shown in the limited listing may also rely on `SystemPaths`; this is a structural dependency hub.)

## 6. Data & Control Flow (Initialization Timeline)

1. Game launches Python.
2. `CvEventManager` is constructed; during event `onInit`, it:
   - Imports `SystemPaths`.
   - Calls `SystemPaths.init()`:
     - Reads Windows registry → obtains "My Documents".
     - Builds `modDir`, `userSettingsDir`.
     - Ensures UserSettings directories exist.
     - Extends `userDir`.
     - Prints diagnostic summary.
   - Passes `userDir` into `ScreenResolution.init(userDir)` for resolution persistence.
3. Later modules (advisor screens, logging tools, enhanced features) rely on the already-populated globals.

If any module imported `SystemPaths` earlier (before `init()`), it still obtains the module object, but *must not* attempt to use `userDir/modDir/userSettingsDir` until after `init()`; most code respects this by only composing paths inside event handlers or function calls that occur after `onInit`.

## 7. Path Construction Semantics & Examples

| Helper | Example Call | Result (Hypothetical) |
|--------|--------------|-----------------------|
| Direct variable | `SP.modDir` | `C:\Games\Civ4\Beyond the Sword\Mods\Caveman2Cosmos` |
| Direct variable | `SP.userDir` | `C:\Users\Alice\Documents\My Games\Beyond the Sword` |
| `joinModDir` | `SP.joinModDir("Assets", "Config", "init.xml")` | `C:\Games\Civ4\Beyond the Sword\Mods\Caveman2Cosmos\Assets\Config\init.xml` (normalized) |
| Manual concatenation (found in code) | `SP.modDir + "\UserSettings\CivicScreen.txt"` | Same conceptual target but relies on correct escaping and Windows path style. |
| Autolog fallback | `SP.joinModDir("Autolog")` | `...\Mods\Caveman2Cosmos\Autolog` |
| Enhanced Tech Conquest INI | `SystemPaths.modDir + "\\Assets\\Caveman2Cosmos Config.ini"` | Mod configuration file path. |

### Inconsistency Note
Some modules manually concatenate strings (e.g., `SP.modDir + "\UserSettings\...")` instead of `joinModDir`. This couples code to Windows path separators and diminishes portability.

## 8. Risks / Edge Cases

| Issue | Description | Potential Impact |
|-------|-------------|------------------|
| Missing registry / `userDir` undefined | If registry queries fail and `myDocuments` stays `None`, `userDir += ...` raises `UnboundLocalError`. | Startup failure; multiple dependent systems break. |
| Encoding assumptions | `.encode('utf-8')` invites double-encoding or failed conversions if path already byte string in system codepage. | Miscomputed path or exception. |
| Hard-coded backslashes | All manual concatenations assume Windows. | Non-Windows portability impossible (perhaps acceptable given Civ4 BTS is Windows-centric). |
| Silent broad `except:` blocks | Masks root causes (permissions, registry access errors). | Harder debugging for path issues. |
| Late creation of subdirectory only for `DomesticAdv` | Other feature directories (e.g., Logs) created lazily elsewhere; if `userSettingsDir` missing, only this function ensures root. | Slight fragmentation of directory creation responsibility. |
| Globals set at runtime only | Access before `init()` results in `NameError`. | Requires disciplined call ordering (currently satisfied by `CvEventManager`). |
| No re-entrancy guard | Re-calling `init()` re-runs logic unnecessarily (but no major harm). | Minor overhead; potential path re-encoding repetition. |
| Python 2 specifics | Use of `_winreg`, print statements, lack of Unicode handling improvements. | Migration complexity to Python 3 (if ever attempted). |

## 9. Improvement Opportunities (Architectural Suggestions)

| Category | Suggestion | Benefit |
|----------|------------|---------|
| Robustness | Add explicit fallback if registry fails (e.g., environment `%USERPROFILE%`). | Avoid fatal startup. |
| Encoding | Detect type before encoding (`if isinstance(myDocuments, unicode): ...`). | Prevent double-encoding. |
| Portability | Replace manual `"\\..."` with `os.path.join`. | Cleaner, future-proofing. |
| Logging | Replace `print` with centralized logging utility (if available) including severity levels. | Structured diagnostics. |
| Re-entrancy | Add guard: `if 'userDir' in globals(): return userDir`. | Prevent redundant work. |
| Exception specificity | Catch `WindowsError` / `EnvironmentError` instead of blanket `except`. | Easier debugging. |
| Directory provisioning | Generalize subdirectory creation through a helper (e.g., `ensureDir(SP.joinModDir("UserSettings","DomesticAdv"))`). | Consistency & reuse. |
| Configuration | Expose a `getPaths()` summary or dictionary for introspection/UI debugging. | Developer utility. |

## 10. Interaction with Feature Modules (Concrete Traces)

Below, how path values directly enable mod features:

1. **Configuration Loading (`BugInit.loadMod`)**
   - Path: `SP.modDir + "\Assets\Config\init.xml"`
   - Mechanism: Checks file existence via `SP.isFile()`, passes to `BugConfig.ConfigParser()`.
   - Effect: Loads BUG/C2C modular XML configurations controlling interface and feature toggles.

2. **Enhanced Tech Conquest (`EnhancedTechConquest.loadConfigurationData`)**
   - Path: `SystemPaths.modDir + "\\Assets\\Caveman2Cosmos Config.ini"`
   - Effect: Adjusts gameplay parameters (tech beaker transfer on conquest). Direct player-facing rules depend on correct path resolution.

3. **Autosaves (`Contrib/AutoSave.py`)**
   - Path Base: `_saveDir = SP.userDir + "\\Saves"`
   - Dynamic file names incorporate turn, leader, era, game speed, world size, difficulty.
   - Effect: Organized autosave sets; misresolution prevents retention of backup states.

4. **Autolog / Status Dump / BugFile**
   - Directory Fallback: `SP.joinModDir("Autolog")`
   - Effect: Players collect session logs (for AARs, debugging, forum posts). Without `modDir`, directory cannot be created.

5. **OOS Logger (`OOSLogger.writeLog`)**
   - Path: `SP.userDir + "\\Logs\\<PlayerName> - Player <#> - Turn <T> OOSLog.txt"`
   - Effect: Multiplayer synchronization debugging; heavily depends on `userDir`.

6. **Domestic Advisor Persistence (`CvDomesticAdvisor.save/loadPages`)**
   - Path: `SP.modDir + "\UserSettings\DomesticAdv\DomesticAdv.txt"`
   - Effect: UI customization (column sets) preserved between sessions.

7. **Civic Screen Persistence (`CvCivicsScreen.onClose`)**
   - Path: `SP.modDir + "\UserSettings\CivicScreen.txt"`
   - Effect: Remembers last viewed tab and display mode.

8. **Config Parsing Wrapper (`CvConfigParser`)**
   - Uses: `SP.joinModDir("Assets", filename)` to read mod-level .ini files.
   - Effect: Parameterization of mod systems (exposing fine-tunable values outside code).

9. **Resolution Handling (`ScreenResolution.init(userDir)`)**
   - Indirect: SystemPaths provides `userDir` to another initializer.
   - Effect: Stores user screen/UI layout preferences under standard Civ4 user space.

## 11. Pseudocode Representation (Behavioral Summary)

```text
function init():
    locate My Documents via Windows registry ("Personal")
    encode path as UTF-8 (if possible)
    get BTS executable directory: dirBtS
    modDir = dirBtS + "\Mods\Caveman2Cosmos"
    userSettingsDir = modDir + "\UserSettings"
    ensure userSettingsDir (and nested DomesticAdv) exist
    userDir = <My Documents> + "\My Games\" + basename(dirBtS)
    print diagnostic banner with paths
    return userDir
```

Supporting helpers:
- `initUserSettingsDir()` → ensures directories exist.
- `isFile(path)` → existence check.
- `joinModDir(*parts)` → root join with mod directory.

## 12. Example Runtime Scenario

Assume:
- Civ4 BTS executable at: `D:\Steam\steamapps\common\Sid Meier's Civilization IV Beyond the Sword\Beyond the Sword\Civ4BeyondSword.exe`
- Registry "Personal" → `C:\Users\Alice\Documents`

Computed:
- `dirBtS` → `D:\Steam\steamapps\common\Sid Meier's Civilization IV Beyond the Sword\Beyond the Sword`
- `modDir` → `D:\Steam\steamapps\common\Sid Meier's Civilization IV Beyond the Sword\Beyond the Sword\Mods\Caveman2Cosmos`
- `userSettingsDir` → `D:\Steam\steamapps\common\Sid Meier's Civilization IV Beyond the Sword\Beyond the Sword\Mods\Caveman2Cosmos\UserSettings`
- `userDir` → `C:\Users\Alice\Documents\My Games\Beyond the Sword`
- Autosaves root: `C:\Users\Alice\Documents\My Games\Beyond the Sword\Saves`
- Logs: `C:\Users\Alice\Documents\My Games\Beyond the Sword\Logs`
- Domestic Advisor prefs: `...\UserSettings\DomesticAdv\DomesticAdv.txt`

## 13. Why This Matters for Mod Stability

| Aspect | Dependency on SystemPaths | Consequence of Failure |
|--------|---------------------------|------------------------|
| Player Experience | Saved UI layout, autosaves, logging clarity | Loss of preferences; harder recovery from crashes |
| Debugging & Support | OOS logs, status dumps, autolog reports | Reduced diagnostic fidelity in bug reports |
| Feature Variability | INI/XML-driven rule toggles | Features stuck at defaults; configuration mismatches |
| Multiplayer Stability | OOS log generation path | Harder to resolve sync bugs |
| Community Interaction | Autolog / forum formatting logs | Diminished AAR/storytelling tools |

## 14. Confirmed Imports Internal to SystemPaths

| Imported Name | Source File (Python Stdlib unless noted) | Purpose |
|---------------|-------------------------------------------|---------|
| `path`, `mkdir` | `os` | Filesystem ops. |
| `sys` (inside `init`) | `sys` | Executable path discovery. |
| `_winreg` (inside `__getRegValue`) | `_winreg` (Windows registry access) | Query user profile folder. |

No third-party dependencies; Windows-specific registry reliance is intentional.

## 15. Cross-Module Reliance Pattern

A recurring pattern:

1. Import `SystemPaths` (often aliased `as SP`).
2. Use either:
   - Direct globals: `SP.modDir`, `SP.userDir`.
   - Utility: `SP.joinModDir(subpath...)`.
   - Existence test: `SP.isFile(path)`.

This standardizes path assumptions across the mod, preventing hard-coded absolute paths throughout logic modules.

## 16. Potential Refactoring Sketch (Illustrative Only)

(Not in current code; conceptual improvement.)

```python
# Hypothetical robust guard
_initialized = False

def init():
    global _initialized
    if _initialized:
        return userDir
    ...
    _initialized = True
    return userDir
```

## 17. Summary

`SystemPaths.py` is a foundational infrastructure module whose primary function is to resolve, establish, and expose canonical filesystem locations crucial for:

- Persistent user configuration.
- Automated logging and debugging output.
- Configurable feature parameter loading.
- UI state preservation.
- Organized autosaving.

While gameplay rules are not directly implemented here, many systems that *do* affect gameplay (e.g., Enhanced Tech Conquest balancing via INI, or player decision support via advisor screen customizations) depend on reliable operation of this module.

Its correctness underpins mod reliability, player quality-of-life, and developer support workflows.

## 18. Completeness Notice

The analysis above is based on the subset of repository references retrieved. Additional modules may also import or depend on `SystemPaths`. The structural conclusions remain accurate for all known usages.

## 19. Quick Reference Table

| Global | Description | Typical Consumer |
|--------|-------------|------------------|
| `userDir` | Player-specific Civ4 BTS base under My Documents | Autosave, OOSLogger |
| `modDir` | Root of C2C mod inside BTS Mods folder | Config loaders, UI persistence |
| `userSettingsDir` | `<modDir>\UserSettings` root | Civic & Domestic Advisor, other UI modules |
| `joinModDir()` | Safe path builder anchored at `modDir` | Autolog, Config parsers |
| `isFile()` | Wrapper for `os.path.isfile` | BUG init (XML presence) |

