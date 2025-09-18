# Caveman2Cosmos Repository – Deep-Dive Analysis of `LaunchC2C.bat`

---

## 1. Overview
`LaunchC2C.bat` is a Windows batch launcher for the Civ IV: Beyond the Sword total conversion mod “Caveman2Cosmos” (C2C). It abstracts whether the script is being run from:
- A mod installation inside the game’s `Mods` directory (standard deployed form), or
- A Git working directory linked into the game via directory junctions (development form set up by `DevSetup.bat` / `Tools\Install.bat`).

It determines environment state, validates required sentinel files, and launches `Civ4BeyondSword.exe` with a `mod=` parameter to auto-load the Caveman2Cosmos mod. It also provides user guidance when preconditions are not met.

---

## 2. Purpose and Scope of `LaunchC2C.bat`
Primary responsibilities:
- Detect proper context (installed Mods directory vs. Git repo root).
- Load previously configured Mods directory (`Tools\mods_directory.txt`) when run from the Git repository path.
- Verify that the Git-based dev installation is still “active” (by checking for `git_directory.txt` inside the mod directory).
- Launch the game with the correct relative paths so the mod’s assets + DLL load.
- Provide structured error messages with guidance when configuration is invalid or stale.

It does *not*:
- Build the DLL itself (that is triggered by in-game DLL load via `CvGameCoreDLL.cpp` under dev conditions).
- Re-create or repair links (handled by `Tools\Install.bat`).
- Manage packaging (FPK building is triggered indirectly inside the DLL if in development mode).

---

## 3. Execution Context and Environment Assumptions
Assumptions:
- Windows OS (uses `start`, `PUSHD`, `POPD`, `%~dp0`, path semantics, CRLF batch style).
- The mod can be launched by passing `mod= mods\Caveman2Cosmos` to `Civ4BeyondSword.exe`.
- If run from Git repo root, a `Tools\mods_directory.txt` file exists containing the absolute path to the user’s Beyond the Sword `Mods` directory (produced by tooling like `DevSetup.bat`/`Tools\Install.bat`).
- If the mod is “active” from a dev link install, `Mods\Caveman2Cosmos\git_directory.txt` exists (written by `Tools\Install.bat`).
- `Civ4BeyondSword.exe` resides one directory above the `Mods` directory (standard structure of a Civ IV BTS installation).

---

## 4. High-Level Control Flow
Decision logic:

```
Start
  ↓
Change working directory to script's directory (PUSHD %~dp0)
  ↓
Exists ..\..\Civ4BeyondSword.exe ?
  ├─ Yes → run_from_mods_dir (means script is already inside Mods\Caveman2Cosmos or similar depth)
  └─ No  → run_from_git_dir (resolve Mods dir via Tools\mods_directory.txt)
                   ↓
          Validate mods_directory.txt and existence of:
            - MODS_DIR path
            - MODS_DIR\..\Civ4BeyondSword.exe
            - MODS_DIR\Caveman2Cosmos\git_directory.txt
                   ↓
          start Civ4BeyondSword.exe with mod parameter
  ↓
POPD (restore prior directory)
Exit
```

---

## 5. File/Artifact Dependencies and Cross-Script Relationships

| File / Artifact | Produced By | Used By | Purpose |
|-----------------|------------|---------|---------|
| `Tools\mods_directory.txt` | `DevSetup.bat` / `Tools\Install.bat` | `LaunchC2C.bat` (`run_from_git_dir`) | Stores absolute path of user’s `Mods` directory. |
| `Mods\Caveman2Cosmos\git_directory.txt` | `Tools\Install.bat` | `LaunchC2C.bat`, `CvGameCoreDLL.cpp` | Sentinel marking a dev-linked install and containing pointer back to Git root. |
| `Civ4BeyondSword.exe` | Game installation | `LaunchC2C.bat` | Target executable launched with mod parameter. |
| Junctions: `Assets`, `PrivateMaps`, `PublicMaps`, `Resource` | `Tools\Install.bat` | Indirectly by game on launch | Provide live Git content to game. |
| `CvGameCoreDLL.dll` (compiled) | Build system / DLL build scripts (`_BootDLLCheck.bat`) | Game engine + `CvGameCoreDLL.cpp` | Game logic extension; may trigger auto-rebuild if dev environment recognized. |
| `Tools\FPKLive.exe`, `Tools\_BootDLLCheck.bat` | Repo Tools | `CvGameCoreDLL.cpp` on DLL load (dev mode) | FPK (asset pack) live building and DLL update checking. |

Cross-file references of note (from search results):
- `Tools\Install.bat` writes `git_directory.txt` (line shown in result).
- `CvGameCoreDLL.cpp` reads `..\git_directory.txt` relative to the DLL’s directory to detect dev mode and perform dynamic actions.

---

## 6. In-Game Effects and Runtime Impact
While `LaunchC2C.bat` itself does not alter gameplay logic, it **controls the environment that determines how** the game:
- Locates the mod: Passing `"mod= mods\Caveman2Cosmos"` ensures Beyond the Sword auto-loads this mod rather than default vanilla data.
- Loads development conveniences: If a dev-linked mod is active (`git_directory.txt` present), then during DLL load (`DllMain` in `CvGameCoreDLL.cpp`), the mod:
  - Runs `FPKLive.exe` to build or update asset packs (FPK archives) before assets are fully enumerated in-game.
  - Optionally triggers `_BootDLLCheck.bat` to check for and rebuild an out-of-date DLL (unless a debugger is attached).
This results in:
- Up-to-date compiled gameplay logic (C++ changes propagate without manual rebuild if tooling allows).
- Up-to-date packaged art assets for performance improvements.
Therefore, **correct launching path influences whether a development quality-of-life automation layer activates**—affecting iteration speed for mod developers (though not raw mechanics for end players if using a static install).

---

## 7. Line-by-Line / Block-by-Block Dissection

Original file excerpt (for reference; numbering added conceptually):

```
1  @echo off
2  echo Launching Caveman2Cosmos ...
3
4  PUSHD "%~dp0"
5
6  if exist ..\..\Civ4BeyondSword.exe (
7      call :run_from_mods_dir
8  ) else (
9      call :run_from_git_dir
10 )
11
12 POPD
13
14 exit /B 0
```

### Lines 1–2: Initialization
- `@echo off`: Suppresses command echoing for cleaner output.
- Prints a banner: lets user know the launcher began.

### Line 4: `PUSHD "%~dp0"`
- `%~dp0` expands to the drive + path of the script file (trailing backslash).
- `PUSHD` changes directory and pushes the previous directory to a stack (allowing `POPD` rollback).
- Ensures all relative paths in the script are anchored to script’s own location (important if user double-clicked from elsewhere).

### Lines 6–10: Context Detection
- Checks for `..\..\Civ4BeyondSword.exe` relative to the script directory.
  - Implicit assumption: If script lives at `<BTS Install>\Mods\Caveman2Cosmos\LaunchC2C.bat`
    then `..\..` steps out of `Caveman2Cosmos` and `Mods` back to the BTS root where the executable resides.
- Branches:
  - Exists → `:run_from_mods_dir` (standard installed environment).
  - Does not → `:run_from_git_dir` (Git repository root copy being used to launch; must look up real Mods directory via saved config).

### Lines 12–14: Cleanup and Early Exit
- `POPD` restores original working directory context.
- `exit /B 0` returns success code regardless of branch outcome after return (note: branches themselves may exit earlier with different codes).

---

#### Label: `:run_from_git_dir`

```
:run_from_git_dir
if not exist Tools\mods_directory.txt (
    call :not_installed
    exit /B 1
)
echo Found saved Mods directory ...
set /p MODS_DIR=<Tools\mods_directory.txt
if not exist "%MODS_DIR%" (
    call :no_mods_dir
    exit /B 2
)
if not exist "%MODS_DIR%\..\Civ4BeyondSword.exe" (
    call :wrong_mods_dir
    exit /B 3
)
if not exist "%MODS_DIR%\Caveman2Cosmos\git_directory.txt" (
    call :git_mod_not_active
    exit /B 4
)
PUSHD "%MODS_DIR%\.."
start "" "Civ4BeyondSword.exe" "mod= mods\Caveman2Cosmos"
POPD
exit /B 0
```

Step-by-step:
1. Validates presence of `Tools\mods_directory.txt`.
   - If missing, development setup was never performed (or Tools folder incomplete) → error path.
2. Reads first line of `mods_directory.txt` into `MODS_DIR`.
3. Ensures that directory still exists (user could have moved/removed installation).
4. Validates presence of `Civ4BeyondSword.exe` one level above: enforces canonical BTS directory layout (Mods directory is a child of the game root).
5. Validates the active mod directory has `git_directory.txt` sentinel.
   - This ensures the linked dev installation is still present and not replaced/renamed.
6. `PUSHD "%MODS_DIR%\.."`: Move into the BTS root (where the EXE lives).
7. `start "" "Civ4BeyondSword.exe" "mod= mods\Caveman2Cosmos"`
   - Uses `start` to spawn the game detached from the batch script while passing the mod autoload parameter.
   - Empty `""` is the window title placeholder (required when path/exe is quoted).
8. `POPD`: Return to prior path.
9. Exit with success.

Important nuance: The script *intentionally* exits with specific non-zero codes before launching if preconditions fail—useful for wrappers or diagnostic automation.

---

#### Label: `:run_from_mods_dir`

```
:run_from_mods_dir
PUSHD "%~dp0..\.."
start "" "Civ4BeyondSword.exe" "mod= mods\Caveman2Cosmos"
POPD
exit /B 0
```

- Here, `%~dp0..\..` navigates from script folder up to the BTS root (assuming script inside `Mods\Caveman2Cosmos\`).
- Launch command similar to dev path.
- No validation required because presence of `..\..\Civ4BeyondSword.exe` already proved environment shape.

---

#### Error Handling Labels

All error labels follow a common pattern:
- Print blank lines for readability.
- Show a descriptive `ERROR:` message.
- Provide guidance on corrective action.
- `pause` to keep console open for double-click usage.
- `exit /B 0` (notably they return 0 here, even though earlier logic exited with non-zero before calling them in `run_from_git_dir`; the earlier exit code is preserved because the call site exits with the code before returning here—EXCEPT they call the label via `call` then immediately `exit /B <code>`. The label itself exits 0, but that is unreachable except if label were invoked manually.)

Labels:

1. `:not_installed`
   - Trigger: Missing `Tools\mods_directory.txt`.
   - Message: Must run `DevSetup.bat` first.

2. `:no_mods_dir`
   - Trigger: Saved Mods directory path invalid / deleted.
   - Deletes stale `mods_directory.txt` (note: path is `del mods_directory.txt`—this is a subtle inconsistency; in `run_from_git_dir`, file path used was `Tools\mods_directory.txt`. Here deletion omits `Tools\`, which would only delete a file in current working directory if present; potential oversight).
   - Advises re-running DevSetup.

3. `:wrong_mods_dir`
   - Trigger: `Civ4BeyondSword.exe` not found one level above `MODS_DIR`.
   - Deletes (again, local) `mods_directory.txt` (same path discrepancy).
   - Advises selecting correct Mods directory under BTS install, not “My Documents”.

4. `:git_mod_not_active`
   - Trigger: Missing `git_directory.txt` in active mod folder.
   - Suggests user might have renamed the directory while switching versions.

Design Observation: The inconsistent delete path (`del mods_directory.txt` instead of `del Tools\mods_directory.txt`) may mean if invoked from Git root the intended file may *not* be deleted (because the file actually resides at `Tools\mods_directory.txt`). This might be a defect or rely on current directory still being `Tools\` in some flows—however at time of error they are in `%~dp0` (root of repo). So deletion likely fails silently (return code ignored). This could cause repeated error loops until corrected manually.

---

## 8. Exit Codes and Their Semantics

| Exit Path | Code | Meaning |
|-----------|------|---------|
| Normal end after launch | 0 | Success (launch issued). |
| Missing `Tools\mods_directory.txt` | 1 | Development setup not performed. |
| Missing saved Mods directory | 2 | Stale path; user must reconfigure. |
| Mods dir not under a valid BTS root (`Civ4BeyondSword.exe` missing above) | 3 | Incorrect directory chosen. |
| Dev mod not active / sentinel missing | 4 | The expected Git-linked mod directory not present or renamed. |

Note: Error labels themselves `exit /B 0`, but those come *after* an earlier `exit /B <code>` at the call site; thus error codes still propagate.

---

## 9. Relationship to Development Setup (`DevSetup.bat` and `Tools\Install.bat`)

From `DevSetup.bat` (partial snippet retrieved) we know:
- It elevates privileges and sets up environment for developers.
- It states it performs a LINK-based install (junction creation) and builds the Release DLL.

From `Tools\Install.bat` excerpt:
- It prompts user to pick the BTS Mods directory (writes `mods_directory.txt`).
- It creates `Caveman2Cosmos` directory under that Mods directory.
- Creates NTFS junctions: `mklink /J` for `Assets`, `PrivateMaps`, `PublicMaps`, `Resource`.
- Copies `Caveman2Cosmos.ini`.
- Writes `git_directory.txt` into the mod folder with the Git repository path (`echo %cd%>"%C2C_MOD_DIR%\git_directory.txt"`).

Thus `LaunchC2C.bat` relies on:
- `Tools\mods_directory.txt` (persisted selection).
- `Mods\Caveman2Cosmos\git_directory.txt` (sentinel for *active* dev-linked mod).

If user manually manipulates or replaces install, these sentinel checks ensure safe failure.

---

## 10. Interaction with the Game Executable

Launch command:
```
start "" "Civ4BeyondSword.exe" "mod= mods\Caveman2Cosmos"
```

Mechanics:
- `start` spawns a new process asynchronously; batch script can close without terminating the game.
- Parameter `"mod= mods\Caveman2Cosmos"` instructs BtS to load specified mod at startup (standard Civ IV CLI syntax).
- Relative `mods\Caveman2Cosmos` path must be valid relative to BTS root working directory (ensured by `PUSHD` logic).

If working directory were wrong, the game might start vanilla or fail to locate the mod; the script ensures working directory = BTS root at invocation.

---

## 11. Relationship to `git_directory.txt` and DLL Runtime Logic (`CvGameCoreDLL.cpp`)

The retrieved excerpt from `CvGameCoreDLL.cpp` shows:

```c++
std::string tokenFile = dllDir + "\\..\\git_directory.txt";
std::ifstream stream(tokenFile.c_str());
if (!stream.fail())
{
    std::string git_dir;
    std::getline(stream, git_dir);
    modDir = git_dir;

    if(!runProcess(git_dir + "\\Tools\\FPKLive.exe", git_dir + "\\Tools")) { ... }

    if(!IsDebuggerPresent())
    {
        if (!runProcess("cmd.exe /C \"" + git_dir + "\\Tools\\_BootDLLCheck.bat\" " + TOSTRING(BUILD_TARGET), git_dir + "\\Tools")) { ... }
    }
}
```

Interpretation:
- During DLL load (on game startup with mod), it looks one directory above the DLL’s folder for `git_directory.txt`.
  - In a dev-linked installation, the DLL physically resides under the *junctioned* mod directory pointing into the Git working tree. Therefore `..\git_directory.txt` resolves into the mod root where the sentinel was copied.
- If file exists:
  - Reads path to Git root.
  - Runs `FPKLive.exe` (probably live packaging tool).
  - Runs `_BootDLLCheck.bat` unless debugger attached, likely triggers a conditional rebuild if source changed.
- This logic is only possible if `LaunchC2C.bat` earlier ensured the correct Git-managed mod directory is active (with sentinel). If missing, `LaunchC2C.bat` blocks launch (error 4) to prevent inconsistent dev runs.

Therefore, `LaunchC2C.bat` is part of a *chain of trust* enabling dynamic asset and code update flows for developers.

---

## 12. External Commands / “Imports” / System Utilities Used

While batch files don’t “import” like higher-level languages, they invoke system features. List:

| Command / Construct | Role |
|---------------------|------|
| `@echo off` | Suppresses command echo output. |
| `echo` | User messaging. |
| `PUSHD` / `POPD` | Directory stack navigation; ensures predictable relative paths. |
| `if exist` | File existence checks (flow control). |
| `call :label` | Internal subroutine invocation (maintains variable context). |
| `set /p VAR=<file` | Reads first line of file into environment variable. |
| `start "" executable args` | Launches game process detached from script. |
| `exit /B <code>` | Terminates script (or subroutine) with exit status. |
| `del` | Removes stale path-tracking files (intended). |
| `pause` | Keeps console open for user to read error messages. |

No external libraries are imported. Dependencies: Windows command processor plus game executable.

---

## 13. Failure Modes and User Messaging Strategy

| Failure Condition | Detection Point | User Message | Mitigation Guidance |
|-------------------|-----------------|--------------|---------------------|
| Dev setup not run | Missing `Tools\mods_directory.txt` | “You have not run DevSetup.bat.” | Run `DevSetup.bat`. |
| Mods directory removed or moved | Mods path not exist | Saved directory doesn’t exist | Rerun DevSetup to select new Mods directory. |
| Wrong Mods directory chosen (e.g., user documents copy) | Missing `..\Civ4BeyondSword.exe` above Mods dir | Not inside the BtS install location | Re-select correct Mods directory under actual install path. |
| Dev mod not active / sentinel missing | Missing `git_directory.txt` inside mod | “This isn't the currently active version...” | Ensure mod folder not renamed; re-run install if needed. |
| Potential stale `mods_directory.txt` not deleted | Path deletion logic uses wrong relative path | Silent persistence; repeated errors | Manual cleanup or script fix. |

---

## 14. Security / Robustness / Portability Considerations
- Hardcoded assumptions about directory hierarchy (`..\..\Civ4BeyondSword.exe`) reduce resilience if layout differs.
- Sentinel strategy is lightweight but lacks checksum or version checks (could expand).
- Misaligned file deletion path (`del mods_directory.txt` vs `Tools\mods_directory.txt`) is a correctness issue.
- `start` lacks full path quoting for the EXE if current working directory unexpectedly changes (mitigated by `PUSHD` logic).
- No validation on content of `Tools\mods_directory.txt`—only existence and path existence; malicious editing could redirect to unintended paths (low-risk in dev environment).
- Portability limited strictly to Windows (batch semantics, Civ4 exe).

---

## 15. Potential Improvements

| Area | Suggestion | Benefit |
|------|------------|---------|
| Path Robustness | Use `%~dp0` combined with explicit normalization instead of relative `..\..` assumptions. | Avoids break if script relocated. |
| File Deletion Consistency | Replace `del mods_directory.txt` with `del "Tools\mods_directory.txt"` in all error branches. | Ensures stale configuration is cleared. |
| Exit Code Uniformity | Have error labels themselves exit with the intended non-zero codes (remove double exit pattern). | Clarity and maintainability. |
| Logging | Optional: write a `LaunchC2C.log` with timestamp and chosen branch. | Easier troubleshooting. |
| Parameterization | Allow optional `--no-dev` switch to force ignoring `git_directory.txt` dev mode. | Advanced workflows / packaging tests. |
| Fallback Guidance | Offer to re-run install script automatically if missing sentinel. | smoother onboarding. |
| Pre-flight Summary | Display resolved `MODS_DIR` and BTS root before launching. | Transparency to user. |
| Safety | Validate that `%MODS_DIR%\Caveman2Cosmos` resolves to junctioned components if in dev mode (optional). | Detect partial/corrupt install. |

---

## 16. Summary
`LaunchC2C.bat` is a targeted launcher that:
- Discriminates between a direct Mods-folder execution vs. a Git repository-driven development launch.
- Relies on `Tools\mods_directory.txt` and `git_directory.txt` as sentinel files created by the development setup pipeline (`DevSetup.bat` / `Tools\Install.bat`).
- Ensures correct working directory so that Civ IV: Beyond the Sword loads Caveman2Cosmos automatically via the `mod=` parameter.
- Acts as a gatekeeper ensuring that the development automation in `CvGameCoreDLL.cpp` (asset packing via `FPKLive.exe` and live DLL rebuild via `_BootDLLCheck.bat`) only activates under the right conditions.
- Provides structured error handling with explicit exit codes (1–4) signaling distinct configuration faults (though minor path deletion inconsistency exists).

While it does not change in-game mechanics, it critically influences the *environmental state* under which the game process initializes, thus indirectly affecting developer iteration efficiency and asset/DLL freshness.

The script is concise, functionally purposeful, and integrated into a larger tooling ecosystem that supports a high-complexity mod with continuous iterative development.

