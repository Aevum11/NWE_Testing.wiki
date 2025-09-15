# LaunchC2C.bat – Comprehensive Analysis

## 1. **What is this file?**
`LaunchC2C.bat` is a Windows batch script designed to automate the launching of the "Caveman2Cosmos" (C2C) mod for the game "Sid Meier's Civilization IV: Beyond the Sword". It is located in the `Aevum11/NWE_Testing` repository, but its purpose is directly related to launching C2C for development or play.

## 2. **What does this file do?**
The script checks the current directory structure and configuration to determine where the "Civ4BeyondSword.exe" executable is located, whether the mod is installed correctly, and then launches the game with the C2C mod. It also performs error checks and provides user guidance if the mod or configuration is not set up as expected.

## 3. **How does it affect the game?**
- **Directly:** It launches "Civ4BeyondSword.exe" with the C2C mod, activating the mod for gameplay or testing.
- **Indirectly:** It ensures the mod is launched from the correct directory, checks critical configuration files (like `mods_directory.txt`), and guides the user in case of misconfiguration, avoiding common setup errors that could prevent the mod from running.

## 4. **In-game effects**
While the script itself does not alter in-game behavior or mechanics, it is essential for mod developers and testers to reliably start the game with the correct version of the C2C mod. This is particularly important for debugging, development, and switching between different mod versions.

## 5. **Exhaustive Code Block Breakdown**

### **Header and Initial Setup**

```batchfile
@echo off
echo Launching Caveman2Cosmos ...

PUSHD "%~dp0"
```
- `@echo off`: Hides command echoing for cleaner output.
- `echo Launching Caveman2Cosmos ...`: Notifies the user that the launch process is starting.
- `PUSHD "%~dp0"`: Changes working directory to the batch file's location (ensures relative paths are correct).

---

### **Main Control Flow**

```batchfile
if exist ..\..\Civ4BeyondSword.exe (
    call :run_from_mods_dir
) else (
    call :run_from_git_dir
)

POPD

exit /B 0
```
- Checks if the game's executable exists two levels up (`..\..`).
- If found, calls `:run_from_mods_dir` (launch from mods directory).
- Else, calls `:run_from_git_dir` (launch from a directory specified in a config).
- `POPD`: Returns to previous directory.
- `exit /B 0`: Exits script successfully.

---

### **Subroutine: :run_from_git_dir**

```batchfile
:run_from_git_dir

:: Install dir not set, ask the user for it
if not exist Tools\mods_directory.txt (
    call :not_installed
    exit /B 1
)
echo Found saved Mods directory ...
```
- Checks for `Tools\mods_directory.txt`, which stores path to the mods directory.
- If missing, calls `:not_installed` (error handler) and exits with code 1.
- If present, continues.

```batchfile
:: Read in the saved mods directory and check it still exists
set /p MODS_DIR=<Tools\mods_directory.txt
if not exist "%MODS_DIR%" (
    call :no_mods_dir
    exit /B 2
)
```
- Reads the mods directory path from the file into `MODS_DIR`.
- Checks if this directory exists; if not, calls `:no_mods_dir` and exits with code 2.

```batchfile
if not exist "%MODS_DIR%\..\Civ4BeyondSword.exe" (
    call :wrong_mods_dir
    exit /B 3
)
```
- Verifies that `Civ4BeyondSword.exe` exists one level up from the mods directory. If not, calls `:wrong_mods_dir` and exits with code 3.

```batchfile
if not exist "%MODS_DIR%\Caveman2Cosmos\git_directory.txt" (
    call :git_mod_not_active
    exit /B 4
)
```
- Checks for `git_directory.txt` inside the C2C mod folder; absence means the mod is not the active one. Calls `:git_mod_not_active` and exits with code 4.

```batchfile
PUSHD "%MODS_DIR%\.."
start "" "Civ4BeyondSword.exe" "mod= mods\Caveman2Cosmos"
POPD

exit /B 0
```
- Changes directory to Civ4 install location.
- Launches the game with the C2C mod (using `start`).
- Pops directory and exits.

---

### **Subroutine: :run_from_mods_dir**

```batchfile
:run_from_mods_dir
PUSHD "%~dp0..\.."
start "" "Civ4BeyondSword.exe" "mod= mods\Caveman2Cosmos"
POPD
exit /B 0
```
- Navigates to the Civ4 install directory (relative to script).
- Launches the game with C2C mod.
- Pops directory and exits.

---

### **Error Handlers**

#### `:not_installed`
```batchfile
:not_installed
echo.
echo.
echo ERROR: It looks like you have not run DevSetup.bat.
echo Please run DevSetup.bat before trying to use this script to start Caveman2Cosmos.
pause
exit /B 0
```
- Informs user that setup script (`DevSetup.bat`) has not been run.

#### `:no_mods_dir`
```batchfile
:no_mods_dir
del mods_directory.txt
echo.
echo.
echo ERROR: Saved mods directory doesn't exist!
echo Please rerun DevSetup.bat script to select a new one.
pause
exit /B 0
```
- Deletes the invalid config file, tells user to rerun setup.

#### `:wrong_mods_dir`
```batchfile
:wrong_mods_dir
del mods_directory.txt
echo.
echo.
echo ERROR: Saved mods directory doesn't appear to be inside the BtS install location.
echo Please rerun DevSetup.bat script to select the Mods directory inside your BtS installation (NOT in My Documents).
pause
exit /B 0
```
- Deletes the config, prompts user to select the correct mods directory.

#### `:git_mod_not_active`
```batchfile
:git_mod_not_active
echo.
echo.
echo ERROR: This isn't the currently active version of the mod. 
echo Did you rename your Mods\Caveman2Cosmos dir so you could switch to a different version?
pause
exit /B 0
```
- Alerts user that the mod directory isn't active (likely due to renaming or switching versions).

---

## 6. **Imports and Associated Files**
**Batch scripts do not use imports as in other languages, but this script relies on several external files and executables:**

- **Civ4BeyondSword.exe:** The main game executable, required for launching Civilization IV: Beyond the Sword.
- **Tools\mods_directory.txt:** Configuration file specifying the location of the mods directory.
- **DevSetup.bat:** A setup batch file the user is expected to run prior to running this script; creates `mods_directory.txt` and sets up environment.
- **Mods\Caveman2Cosmos\git_directory.txt:** Used to verify that the current mod directory is the active git version.

## 7. **Summary**
- **Purpose:** Automated launcher for Caveman2Cosmos mod, handling multiple install scenarios.
- **Functionality:** Launches the game with the mod, checks and validates setup, provides error handling and guidance.
- **User Impact:** Ensures correct mod launching, prevents common user errors, provides clear instructions on how to resolve detected issues.
- **Game Impact:** Does not change game mechanics but is critical for development and testing of the mod.

**No information or code block has been omitted. This is a complete, exhaustive breakdown.**