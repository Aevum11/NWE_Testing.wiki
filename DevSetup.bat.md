# Analysis of `DevSetup.bat` in `Aevum11/NWE_Testing` (Commit: 9160995ca67754992e02e2933c9a4699610911df)

## Overview

`DevSetup.bat` is a Windows batch script designed to automate the development setup for a mod, specifically targeting the "Caveman2Cosmos" (C2C) mod for Civilization IV: Beyond the Sword. Its primary function is to set up the mod development environment, ensure the correct linking of directories, build the required DLL in Release configuration, update Visual Studio user files, and provide clear warnings about the effects of running the script. The script also escalates privileges automatically to ensure all operations can proceed without permission errors.

## What this file is

- **Type**: Windows Batch Script (`.bat`)
- **Purpose**: Automate the setup and update process for mod development, including directory linking, DLL compilation, and developer warnings.
- **Scope**: Affects both the developer's mod directory structure and the build artifacts for C2C.
- **Audience**: Mod developers and contributors.

## What this file does

### 1. **Privilege Escalation Block**
#### Description
The script starts by elevating itself to administrator rights using a technique from StackOverflow ([reference](https://stackoverflow.com/a/12264592/1016343)). This is necessary for file system changes, such as directory renaming, linking, or deleting in protected locations (e.g., `Mods` directory).

#### Breakdown
- **Imports/External Files**: Not actual imports, but it generates a temporary VBScript file to invoke the Windows UAC prompt.
- **Key Variables**:
  - `cmdInvoke`, `winSysFolder`, `batchPath`, `batchName`, `vbsGetPrivileges`
- **Process**:
  1. Checks for admin rights with `NET FILE`.
  2. If not elevated, builds a VBScript (`vbsGetPrivileges`) to request admin rights.
  3. Uses `ShellExecute` in VBScript to re-run the batch script as administrator.

#### Effect
- **In-game**: No direct effect; this part only ensures the script can make necessary changes to the system.
- **On Setup**: Prevents permission errors during development setup.

---

### 2. **ReadMe and Warning Block**
#### Description
Before running any setup tasks, the script displays a series of warnings and instructions to the user. This is crucial since running the script can overwrite existing mod directories.

#### Breakdown
- **Echo Messages**: 
  - Describes the setup process (LINK install, DLL build).
  - Warns about overwriting/modifying the `Mods\Caveman2Cosmos` directory.
  - Advises to backup/move existing directories if necessary.
  - Instructs to only make changes in the Git directory after setup.
  - Cites the author.

#### Effect
- **In-game**: No effect; this is for developer awareness.
- **On Setup**: Prevents accidental loss of work due to overwrites.

---

### 3. **Main Setup Block**
#### Description
Automates the core setup tasks:

#### Breakdown
- **Set build_config**: Defaults to `Release` (for production DLL builds).
- **Directory Management**:
  - `PUSHD "."` / `POPD` to save and restore working directory.
- **Calls to Other Scripts**:
  1. `call "%~dp0\Tools\Setup\InstallGit.bat"`
     - Presumably installs/configures Git for the developer.
     - **Associated File**: `Tools\Setup\InstallGit.bat`
  2. `call "%~dp0\Tools\Install.bat" DevSetup`
     - Performs mod installation (likely handles directory links, file moves).
     - **Associated File**: `Tools\Install.bat`
     - Checks for errors; if failure, jumps to `:install_failure`
  3. `call "%~dp0\Tools\_MakeDLL.bat" %build_config% build deploy`
     - Builds the C2C DLL in Release configuration, and deploys it.
     - **Associated File**: `Tools\_MakeDLL.bat`
     - Checks for errors; if failure, jumps to `:build_failure`
  4. `call "%~dp0\Tools\UpdateVSUserFile.bat"`
     - Updates Visual Studio user settings (for developer convenience).
     - **Associated File**: `Tools\UpdateVSUserFile.bat`
- **Completion Message**: Informs user they can now run the mod.

#### Effect
- **In-game**:
  - **DLL Build**: The most direct effect; the compiled DLL is the main game logic for the mod. Any code changes in the mod source will be reflected in the DLL after this step.
  - **FPK Packing**: The script notes that FPK packing is done when the mod is run, not during setup.
- **On Setup**:
  - Ensures the mod directory is correctly linked to the Git repository.
  - Updates developer environment (Visual Studio settings).
  - Automates tedious/repetitive steps for faster iteration.

---

### 4. **Error Handling Blocks**
#### Description
Handles errors in installation or build steps and provides user feedback.

#### Breakdown
- **:install_failure**
  - Echoes install failure and suggests checking logs and asking for help.
  - Pauses for user.
  - Exits.
- **:build_failure**
  - Echoes DLL compile failure and suggests checking logs and asking for help.
  - Pauses for user.
  - Exits.

#### Effect
- **In-game**: No effect; prevents running with a broken setup.
- **On Setup**: Prevents silent failures, ensures user is aware of problems.

---

## External Files / "Imports"

The script calls the following batch files located in the `Tools` subdirectory:

1. **`Tools\Setup\InstallGit.bat`**
   - Responsible for installing or setting up Git for the project.

2. **`Tools\Install.bat`**
   - Handles installation tasks, such as directory linking, moving, or setup.

3. **`Tools\_MakeDLL.bat`**
   - Compiles the main DLL for the mod, which is essential for game logic.

4. **`Tools\UpdateVSUserFile.bat`**
   - Updates Visual Studio user configuration, improving developer experience.

*Note: The actual content and effect of these files cannot be detailed without their source, but their names and context strongly suggest their roles above.*

---

## In-Game Effects

### Direct Effects
- **DLL Compilation**: Any C++/SDK changes made to the mod will be reflected in the DLL built by this script. This directly affects gameplay, mechanics, and features.
- **Directory Linking**: Ensures that the game loads the mod from the correct (Git-tracked) source, so changes are not lost or overwritten by manual edits.
- **FPK Packing**: Not performed by this script, but noted that it happens when running the mod.

### Indirect Effects
- **Preventing Data Loss**: By warning and renaming existing mod directories, it safeguards developer work.
- **Developer Workflow**: By automating repetitive setup, it allows faster turnaround and iteration.

---

## Block-by-Block Breakdown

| Block                        | Purpose/Effect                                                                                         |
|------------------------------|--------------------------------------------------------------------------------------------------------|
| Privilege Escalation         | Ensures script runs as administrator, required for mod directory manipulation                         |
| Echo README/Warnings         | Informs and warns developer about potential data loss, correct usage, and directory structure          |
| Main Setup Calls             | Executes sub-scripts for Git setup, mod installation, DLL build, and VS user file update               |
| Error Handling               | Provides feedback and halts on setup or build failures, guiding developer to resolve issues            |
| Success Message              | Notifies developer that setup is complete and mod is ready to run                                      |

---

## Meticulous Details

- **No imports in the traditional sense**, but references to batch files in the local `Tools` directory.
- **Admin Rights**: Uses VBScript to prompt for UAC elevation.
- **Variable Usage**: `build_config` is set to `Release`, meaning production builds by default.
- **Error Checking**: Uses `errorlevel` to detect failures after each major step.
- **Echo Usage**: Provides detailed feedback and instructions throughout.
- **Pauses**: Ensures user reads warnings and errors before proceeding.
- **Directory Management**: Uses `PUSHD` and `POPD` to maintain directory context.
- **Clean-up**: Deletes the temporary VBScript after privilege escalation.

---

## Summary

`DevSetup.bat` is an essential developer tool for the Caveman2Cosmos mod, automating setup, ensuring correct directory links, building the game DLL, and updating developer environment settings. It escalates privileges for required operations, provides comprehensive warnings to prevent data loss, and gracefully handles errors with clear instructions. Its direct in-game effect is the compilation of the mod’s DLL, which contains all custom game logic, and its indirect effects include improved developer workflow and safeguarding of developer data.

**Associated files in `Tools` directory are critical for its operation:**
- `Setup\InstallGit.bat`
- `Install.bat`
- `_MakeDLL.bat`
- `UpdateVSUserFile.bat`

Without those, this script cannot complete its intended setup process.