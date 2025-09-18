# Analysis of `.vscode/launch.json` in `Aevum11/NWE_Testing` (branch: e1358dd)

## 1. **What is this file?**

This file is a Visual Studio Code (VSCode) configuration file for debugging and running code. The file, `.vscode/launch.json`, defines how VSCode launches and debugs programs in the workspace. It is not a game file and does **not** directly affect gameplay or the in-game experience. Instead, it is a developer tool to streamline and automate debugging or running scripts during development.

## 2. **What does it do?**

This file contains a JSON object with an array of "configurations"—each of which defines a debug/run scenario. These scenarios are specifically set up for running Python scripts involved in game development or modding for the repository. The configurations specify which script to run, what arguments to use, the working directory, and how the output should be displayed.

## 3. **How does it affect the game?**

**It does not directly affect the game or gameplay.**  
Instead, it supports the development process for the game or mod by making it easier for developers to:

- Test Python scripts that process or manipulate game data (like XML files).
- Run tools that may check or transform in-game assets (like text or callbacks).
- Debug scripts in an integrated manner.

Any changes made here only affect how scripts are launched from within VSCode. They do **not** alter the built game, nor are they included in published game builds.

## 4. **What does it do in-game?**

**Nothing directly.**  
But, the scripts referenced here (e.g., `Autocorrect.py`, `verify-python-callbacks.py`, `SortByTag.py`) are likely tools used to process or validate game data. The results of these scripts, if used to modify game files, would indirectly affect the game. However, this launch configuration itself is just for running those tools.

## 5. **Breakdown of Each Block (Configuration)**

Below, each configuration block is described in detail:

---

### **General Structure**

- `"version": "0.2.0"`  
  The launch configuration version (standard for VSCode).
- `"configurations"`  
  An array of all defined debug/run scenarios.

---

### **1. Python: Autocorrect.py Test**

```json
{
    "name": "Python: Autocorrect.py Test",
    "type": "python",
    "request": "launch",
    "program": "${workspaceFolder}\\Tools\\Autocorrect\\Autocorrect.py",
    "console": "integratedTerminal",
    "args": ["${workspaceFolder}\\Tools\\Autocorrect\\AutocorrectTest.xml", "--interactive"],
    "cwd": "${workspaceFolder}\\Tools\\Autocorrect"
}
```

- **Purpose:** Runs `Autocorrect.py` in interactive mode, using a test XML file called `AutocorrectTest.xml`.
- **Imports/Dependencies:**  
  - Runs: `Tools/Autocorrect/Autocorrect.py`
  - Uses: `Tools/Autocorrect/AutocorrectTest.xml`
- **Effect:** Tests the autocorrect functionality with a sample/test XML, allowing a developer to interactively check or fix text corrections.
- **In-Game Effect:** None; used for development/testing only.

---

### **2. Python: Autocorrect.py interactive all**

```json
{
    "name": "Python: Autocorrect.py interactive all",
    "type": "python",
    "request": "launch",
    "program": "${workspaceFolder}\\Tools\\Autocorrect\\Autocorrect.py",
    "console": "integratedTerminal",
    "args": ["${workspaceFolder}\\Assets\\XML\\Text\\*_CIV4GameText.xml", "--interactive"],
    "cwd": "${workspaceFolder}\\Tools\\Autocorrect"
}
```

- **Purpose:** Runs `Autocorrect.py` interactively on all game text XML files matching `*_CIV4GameText.xml`.
- **Imports/Dependencies:**  
  - Runs: `Tools/Autocorrect/Autocorrect.py`
  - Processes: `Assets/XML/Text/*_CIV4GameText.xml`
- **Effect:** Allows the developer to interactively correct or review all in-game text files.
- **In-Game Effect:** Only if the developer commits changes made by the script back to the XMLs; the launch config itself does not alter the game.

---

### **3. Python: Autocorrect.py interactive current file**

```json
{
    "name": "Python: Autocorrect.py interactive current file",
    "type": "python",
    "request": "launch",
    "program": "${workspaceFolder}\\Tools\\Autocorrect\\Autocorrect.py",
    "console": "integratedTerminal",
    "args": ["${file}", "--interactive"],
    "cwd": "${workspaceFolder}\\Tools\\Autocorrect"
}
```

- **Purpose:** Runs `Autocorrect.py` interactively on the currently open file in VSCode.
- **Imports/Dependencies:**  
  - Runs: `Tools/Autocorrect/Autocorrect.py`
  - Processes: The file currently active in the editor (`${file}`)
- **Effect:** Quick interactive correction for a specific file the developer is working on.
- **In-Game Effect:** None, unless changes are saved and used by the game.

---

### **4. Python: Autocorrect.py automatic all**

```json
{
    "name": "Python: Autocorrect.py automatic all",
    "type": "python",
    "request": "launch",
    "program": "${workspaceFolder}\\Tools\\Autocorrect\\Autocorrect.py",
    "console": "integratedTerminal",
    "args": ["${workspaceFolder}\\Assets\\XML\\Text\\*_CIV4GameText.xml", "--automatic"],
    "cwd": "${workspaceFolder}\\Tools\\Autocorrect"
}
```

- **Purpose:** Runs `Autocorrect.py` in automatic mode (no user intervention), processing all text XML files.
- **Imports/Dependencies:**  
  - Runs: `Tools/Autocorrect/Autocorrect.py`
  - Processes: `Assets/XML/Text/*_CIV4GameText.xml`
- **Effect:** Automatically fixes/corrects all matching game text files.
- **In-Game Effect:** Indirect, if the modified files are used in-game.

---

### **5. Python: Autocorrect.py automatic current file**

```json
{
    "name": "Python: Autocorrect.py automatic current file",
    "type": "python",
    "request": "launch",
    "program": "${workspaceFolder}\\Tools\\Autocorrect\\Autocorrect.py",
    "console": "integratedTerminal",
    "args": ["${file}", "--automatic"],
    "cwd": "${workspaceFolder}\\Tools\\Autocorrect"
}
```

- **Purpose:** Runs `Autocorrect.py` on the current file, in automatic mode.
- **Imports/Dependencies:**  
  - Runs: `Tools/Autocorrect/Autocorrect.py`
  - Processes: Current file
- **Effect:** Automatically fixes the current file.
- **In-Game Effect:** Only if the file is used by the game and saved.

---

### **6. Python: Verify Python Callbacks**

```json
{
    "name": "Python: Verify Python Callbacks",
    "type": "python",
    "request": "launch",
    "program": "${workspaceFolder}\\Tools\\XMLTools\\verify-python-callbacks.py",
    "console": "integratedTerminal",
    "cwd": "${workspaceFolder}"
}
```

- **Purpose:** Runs `verify-python-callbacks.py` to check Python callbacks.
- **Imports/Dependencies:**  
  - Runs: `Tools/XMLTools/verify-python-callbacks.py`
- **Effect:** Likely analyzes XML or game files to verify that all referenced Python callbacks exist and are valid.
- **In-Game Effect:** None directly; helps prevent bugs by catching callback errors during development.

---

### **7. Python: SortByTag Test**

```json
{
    "name": "Python: SortByTag Test",
    "type": "python",
    "request": "launch",
    "program": "${workspaceFolder}\\Tools\\XMLTools\\SortByTag.py",
    "console": "integratedTerminal",
    "args": ["${workspaceFolder}\\Assets\\XML\\Text\\Bonus_CIV4GameText.xml"],
    "cwd": "${workspaceFolder}\\Tools\\XMLTools"
}
```

- **Purpose:** Runs `SortByTag.py` on the specified XML file to test sorting by tag.
- **Imports/Dependencies:**  
  - Runs: `Tools/XMLTools/SortByTag.py`
  - Processes: `Assets/XML/Text/Bonus_CIV4GameText.xml`
- **Effect:** Sorts tags in a specific XML file, likely for consistency or easier human editing.
- **In-Game Effect:** Only if the sorted file is used by the game.

---

## 6. **Imports & Referenced Files**

The launch configurations reference the following scripts and files:
- **Scripts:**
  - `Tools/Autocorrect/Autocorrect.py`
  - `Tools/XMLTools/verify-python-callbacks.py`
  - `Tools/XMLTools/SortByTag.py`
- **Data/XML Files:**
  - `Tools/Autocorrect/AutocorrectTest.xml`
  - `Assets/XML/Text/*_CIV4GameText.xml`
  - `Assets/XML/Text/Bonus_CIV4GameText.xml`

*Each script may in turn import other Python dependencies, but those details are not specified in this file.*

---

## 7. **Summary Table**

| Configuration Name                     | Script Run                                    | Args/Files Processed                                 | Interactive/Automatic | In-Game Effect?      |
|----------------------------------------|-----------------------------------------------|------------------------------------------------------|----------------------|----------------------|
| Python: Autocorrect.py Test            | Tools/Autocorrect/Autocorrect.py              | AutocorrectTest.xml, --interactive                   | Interactive          | None                 |
| Python: Autocorrect.py interactive all | Tools/Autocorrect/Autocorrect.py              | *_CIV4GameText.xml, --interactive                    | Interactive          | Indirect (if used)   |
| Python: Autocorrect.py interactive current file | Tools/Autocorrect/Autocorrect.py       | Current file, --interactive                          | Interactive          | Indirect (if used)   |
| Python: Autocorrect.py automatic all   | Tools/Autocorrect/Autocorrect.py              | *_CIV4GameText.xml, --automatic                      | Automatic            | Indirect (if used)   |
| Python: Autocorrect.py automatic current file | Tools/Autocorrect/Autocorrect.py       | Current file, --automatic                            | Automatic            | Indirect (if used)   |
| Python: Verify Python Callbacks        | Tools/XMLTools/verify-python-callbacks.py      | None (uses cwd)                                      | N/A                  | None                 |
| Python: SortByTag Test                 | Tools/XMLTools/SortByTag.py                    | Bonus_CIV4GameText.xml                               | N/A                  | Indirect (if used)   |

---

## 8. **Conclusion**

- `.vscode/launch.json` is for **developer use in VSCode only**.
- It **does not affect the game directly** but can affect development workflows and the correctness/quality of game data if utilized.
- It defines how to run or debug various Python scripts related to text and XML processing for the game/mod.
- Each block specifies a unique run configuration for a particular script/task.
- **No imports** are present in the JSON itself, but the referenced scripts may have their own dependencies.

**If you want to know what each referenced Python script does, you'll need to inspect those files individually. This file merely sets up how they're run in the IDE.**