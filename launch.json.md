# Caveman2Cosmos – `.vscode/launch.json`  
Exhaustive, line‑by‑line structural, semantic, contextual, and behavioral analysis

> Scope Clarification: This document focuses **only** on the `launch.json` file. External scripts (e.g. `Autocorrect.py`) are referenced strictly where necessary to explain a field’s intent, but their internal logic is intentionally not expanded here (that belongs in their own future analyses).  
> File commit: `450677670cf01194e6176a2aed08815c636c86be`  
> Editor context: Visual Studio Code (VS Code) debugging configuration.

---

## 1. Purpose of `launch.json`

This file instructs Visual Studio Code how to launch debug sessions for helper Python tools used during mod development. It does **not** run inside Civilization IV’s game engine or affect runtime directly; instead it improves developer workflow for content curation, validation, and maintenance of mod asset files.

---

## 2. Full Source With Line Numbers

For precise referencing:

```
 1| {
 2|     // Use IntelliSense to learn about possible attributes.
 3|     // Hover to view descriptions of existing attributes.
 4|     // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
 5|     "version": "0.2.0",
 6|     "configurations": [
 7|     
 8|         {
 9|             "name": "Python: Autocorrect.py Test",
10|             "type": "python",
11|             "request": "launch",
12|             "program": "${workspaceFolder}\\Tools\\Autocorrect\\Autocorrect.py",
13|             "console": "integratedTerminal",
14|             "args": ["${workspaceFolder}\\Tools\\Autocorrect\\AutocorrectTest.xml", "--interactive"],
15|             "cwd": "${workspaceFolder}\\Tools\\Autocorrect"
16|         },
17|         {
18|             "name": "Python: Autocorrect.py interactive all",
19|             "type": "python",
20|             "request": "launch",
21|             "program": "${workspaceFolder}\\Tools\\Autocorrect\\Autocorrect.py",
22|             "console": "integratedTerminal",
23|             "args": ["${workspaceFolder}\\Assets\\XML\\Text\\*_CIV4GameText.xml", "--interactive"],
24|             "cwd": "${workspaceFolder}\\Tools\\Autocorrect"
25|         },
26|         {
27|             "name": "Python: Autocorrect.py interactive current file",
28|             "type": "python",
29|             "request": "launch",
30|             "program": "${workspaceFolder}\\Tools\\Autocorrect\\Autocorrect.py",
31|             "console": "integratedTerminal",
32|             "args": ["${file}", "--interactive"],
33|             "cwd": "${workspaceFolder}\\Tools\\Autocorrect"
34|         },
35|         {
36|             "name": "Python: Autocorrect.py automatic all",
37|             "type": "python",
38|             "request": "launch",
39|             "program": "${workspaceFolder}\\Tools\\Autocorrect\\Autocorrect.py",
40|             "console": "integratedTerminal",
41|             "args": ["${workspaceFolder}\\Assets\\XML\\Text\\*_CIV4GameText.xml", "--automatic"],
42|             "cwd": "${workspaceFolder}\\Tools\\Autocorrect"
43|         },
44|         {
45|             "name": "Python: Autocorrect.py automatic current file",
46|             "type": "python",
47|             "request": "launch",
48|             "program": "${workspaceFolder}\\Tools\\Autocorrect\\Autocorrect.py",
49|             "console": "integratedTerminal",
50|             "args": ["${file}", "--automatic"],
51|             "cwd": "${workspaceFolder}\\Tools\\Autocorrect"
52|         },
53|         {
54|             "name": "Python: Verify Python Callbacks",
55|             "type": "python",
56|             "request": "launch",
57|             "program": "${workspaceFolder}\\Tools\\XMLTools\\verify-python-callbacks.py",
58|             "console": "integratedTerminal",
59|             "cwd": "${workspaceFolder}"
60|         },
61|         {
62|             "name": "Python: SortByTag Test",
63|             "type": "python",
64|             "request": "launch",
65|             "program": "${workspaceFolder}\\Tools\\XMLTools\\SortByTag.py",
66|             "console": "integratedTerminal",
67|             "args": ["${workspaceFolder}\\Assets\\XML\\Text\\Bonus_CIV4GameText.xml"],
68|             "cwd": "${workspaceFolder}\\Tools\\XMLTools"
69|         }
70|     ]
71| }
```

---

## 3. Line-by-Line / Structural Explanation

| Line(s) | Element | Category | Detailed Explanation |
|---------|---------|----------|----------------------|
| 1 | `{` | Syntax | Opens root JSON object consumed by VS Code debug service (DAPS). |
| 2–4 | `//` comments | Developer guidance | VS Code permits comments in `launch.json` (JSONC flavor). These lines guide new contributors toward schema help. No runtime effect. |
| 5 | `"version": "0.2.0"` | Debug schema version | Indicates using schema v0.2.0 (current stable baseline for VS Code debug configuration format). Not a semantic version of mod tooling. |
| 6 | `"configurations": [` | Array start | Container for independent debug/launch profiles. Order affects listing order in VS Code UI. |
| 7 | Blank | Formatting | Visual separation; no effect. |
| 8–16 | Object #1 | Configuration | Defines a debug session to run Autocorrect in *interactive* test mode against a controlled test XML file. |
| 9 | `"name"` | UI label | Appears in Run/Debug dropdown. Conveys script + usage mode (Test). |
| 10 | `"type": "python"` | Debug adapter key | Instructs VS Code to use the Python extension adapter. |
| 11 | `"request": "launch"` | Invocation style | Start new process (alternative would be `"attach"` for an existing PID). |
| 12 | `"program"` | Execution target | Path with `${workspaceFolder}` variable to the Python script. Backslashes denote Windows path semantics. |
| 13 | `"console": "integratedTerminal"` | IO surface | Ensures interactive keypress-driven workflows are supported (e.g., `msvcrt.getch()` in Autocorrect). |
| 14 | `"args": [...]` | CLI arguments | Supplies XML test file path + `--interactive` flag to the script. |
| 15 | `"cwd"` | Working directory | Critical so script can open sidecar ignore list files relative to itself. |
| 16 | `},` | Object terminator | End of config object with trailing comma (legal because followed by more configs). |
| 17–25 | Object #2 | Configuration | Interactive batch run over all matching game text XML resources. |
| 23 | Glob pattern arg | Behavior | Pattern expands at Python script level (Autocorrect expands globs itself after receiving them as strings). |
| 26–34 | Object #3 | Configuration | Interactive mode targeting currently active editor file (`${file}` resolves per active tab). |
| 35–43 | Object #4 | Configuration | Automatic mode (non-interactive) on all text XML assets. High throughput; riskier. |
| 41 | `"--automatic"` | Mode flag | Distinguishes from detect/interact within script logic. |
| 44–52 | Object #5 | Configuration | Automatic mode on current file only—safer incremental application. |
| 53–60 | Object #6 | Configuration | Callback verification utility. No `args`; default script logic crawls file trees. |
| 57 | Program path | Static script | Validates presence of Python functions referenced in XML callbacks, clearing invalid ones. |
| 61–69 | Object #7 | Configuration | Sorting test on a specific text XML file (organizing `<TEXT>` entries). |
| 67 | Argument (single file) | Input | Explicit file path ensures deterministic test target. |
| 70 | `]` | Array close | Ends configurations list. |
| 71 | `}` | JSON root end | Final delimiter. |

---

## 4. Configuration Inventory and Comparative Table

| Index | Name | Primary Action | Mode (if applicable) | Scope | Interactive? |
|-------|------|----------------|----------------------|-------|--------------|
| 1 | Python: Autocorrect.py Test | Run grammar/spell tool | Interactive (`--interactive`) | One test file | Yes |
| 2 | Python: Autocorrect.py interactive all | Same tool | Interactive | All `*_CIV4GameText.xml` | Yes |
| 3 | Python: Autocorrect.py interactive current file | Same tool | Interactive | Currently open file | Yes |
| 4 | Python: Autocorrect.py automatic all | Same tool | Automatic (`--automatic`) | All text XML files | No |
| 5 | Python: Autocorrect.py automatic current file | Same tool | Automatic | Current file | No |
| 6 | Python: Verify Python Callbacks | Validation | N/A | All XML + Python in assets + referenced base Civ paths | No (non-interactive) |
| 7 | Python: SortByTag Test | Sorting utility | N/A | Single specified XML | Possibly (likely no) |

---

## 5. Variable Substitution & Resolution

| Variable | Resolution Time | Source | Example Expansion |
|----------|-----------------|--------|-------------------|
| `${workspaceFolder}` | Launch invocation | VS Code workspace root | `C:\Users\You\Documents\GitHub\Caveman2Cosmos` |
| `${file}` | Launch invocation | Active editor tab | `C:\...\Assets\XML\Text\Some_CIV4GameText.xml` |

No environment variable injection is explicitly configured; environment would fall back to user/system defaults.

---

## 6. Why `integratedTerminal` Matters

- The Autocorrect interactive flows rely on raw keypress capture (`msvcrt.getch()`).
- Using `internalConsole` would buffer and break interaction.
- `externalTerminal` could work but adds window churn.
- Terminal selection maintains developer ergonomics and correctness.

---

## 7. Platform / Portability Considerations

| Aspect | Observation | Implication |
|--------|-------------|-------------|
| Path separators | Backslashes (`\\`) | Windows-centric; on non-Windows shells Python can still usually handle them, but `${workspaceFolder}/...` POSIX style would be more portable. |
| Interactive dependencies | Relies on `msvcrt` (Windows-only) in Autocorrect | Cross-platform execution (macOS/Linux) of interactive modes would fail unless code branches. |
| Hardcoded assets (callback script) | Script references Civ installation paths likely only valid on Windows 32-bit Program Files (Complete edition). | Linux/WINE or alternate install paths may require customizing script rather than modifying launch config. |

---

## 8. Potential Improvements / Enhancements

| Improvement | Rationale | Suggested Addition |
|-------------|-----------|--------------------|
| Add `justMyCode`: false | Debug 3rd-party modules if needed | `"justMyCode": false` in Python configs |
| Explicit `python` interpreter path | Ensure consistent environment across team | `"python": "${workspaceFolder}/.venv/Scripts/python.exe"` (if venv used) |
| Environment isolation | Provide language tool URL override or dictionary path | `"env": { "LANGTOOL_URL": "http://localhost:8081/v2" }` |
| Pre-flight task | Auto-start LanguageTool server if not running | `"preLaunchTask": "start-languagetool"` (with matching `tasks.json`) |
| Problem matcher integration | Allow callback validator to emit navigable diagnostics | Have script output standardized format + `"problemMatcher"` entry |
| Sorting bulk config | For mass ordering consistency | Add config: args globbing multiple text XMLs |
| Detect-only mode config | Avoid accidental file mutation | Add: `args: ["${file}"]` (no mode flags = detect) |
| Linux/mac path compatibility | Multi-developer portability | Use forward slashes or `${pathSeparator}` logic (manual duplication may suffice) |
| Multi-root support | If used in workspace with several repos | Ensure root explicitness: `"workspaceFolder"` vs `"workspaceFolderBasename"` nomenclature clarity. |

---

## 9. Execution Flow (Per Launch)

Generic Python debug config resolution steps:

1. Developer selects configuration in VS Code.
2. VS Code expands variables (`${workspaceFolder}`, `${file}`).
3. Launches Python debugger with:
   - Working directory set to `"cwd"`.
   - Script passed as `"program"`.
   - Arguments appended.
4. Integrated terminal opens (or reuses existing).
5. Python extension injects debug harness (`ptvsd` / `debugpy`).
6. Script runs; upon exit return code surfaced in terminal.

No attach configurations are present here; all are cold starts.

---

## 10. Safety / Operational Guidance

| Configuration | Use First? | Notes |
|---------------|------------|-------|
| Interactive test | Yes | Validate new dictionary/ignore patterns. |
| Interactive all | After test | Curate before bulk automation. |
| Automatic all | Only when stable | Commit diffs carefully—watch for lore noun changes. |
| Callback verifier | Regularly (pre-commit) | Prevents shipping broken references. |
| Sorting | After batch edits | Reduce diff noise and rebase churn. |

---

## 11. Validation Checklist for Contributors

Before committing changes driven by these configurations:

- [ ] Confirm LanguageTool server running (for Autocorrect configs).
- [ ] Run interactive test on `AutocorrectTest.xml`.
- [ ] Review diff ensures no placeholders (`%s`, `[COLOR_*]`, etc.) were altered.
- [ ] Run callback verifier—no new missing references printed.
- [ ] Optional: run sorting to minimize random ordering churn.
- [ ] Stage and commit logically grouped changes (e.g. “Text autocorrections” separate from “Callback cleanup”).

---

## 12. Distinguishing Functional Roles

| Category | Configs | Primary Domain |
|----------|---------|----------------|
| Linguistic Quality | 1–5 | Spell/grammar improvements to English strings. |
| Structural Integrity | 6 | Ensures valid function references. |
| Data Consistency | 7 | Stable ordering of XML for collaboration hygiene. |

---

## 13. JSON Schema Conformance Notes

- Required keys for Python launch: `type`, `request`, `name`, `program`.
- Optional but present: `args`, `cwd`, `console`.
- No extraneous keys or malformed trailing commas.
- Comments: Allowed by VS Code’s JSON with comments parser (not standard pure JSON).
- Version `0.2.0`: Still accepted by current VS Code; leaving it is fine unless adopting new features requiring higher schema metadata (rare).

---

## 14. Risks of Misconfiguration

| Misconfiguration | Symptom | Resolution |
|------------------|---------|-----------|
| Wrong `cwd` | Script fails to find ignore lists (Autocorrect) | Align `cwd` to script directory if it depends on relative file IO. |
| Using `internalConsole` | No interactive keypress works | Restore `"console": "integratedTerminal"`. |
| Removing glob quotes | Shell expands before Python’s own glob logic (platform dependent) | Keep globs inside `args` as shown. |
| Switching to forward slashes without testing | Windows path edge cases (rare) | Use Python’s `os.path` for robustness in script if altering. |
| Adding auto-run destructive configs | Unexpected mass rewrites | Keep automatic corrections clearly labeled (as already done). |

---

## 15. Why This Design Is Reasonable

- Separation of interactive vs automatic prevents accidental bulk mutation.
- Granularity (single file vs batch) supports iterative refinement.
- Consistent naming pattern: `Python: <Script> <Mode/Scope>` → quick scanning.
- Working directories intentionally align with script expectations.

---

## 16. Potential Future Extensions

| Idea | Description |
|------|-------------|
| Dedicated “Detect only all” config | Non-mutating audit build for CI. |
| CI integration | Mirror commands run headless (outside VS Code) using a task script. |
| Multi-language support | Separate configurations for other localization layers (if future translation automation added). |
| Diagnostics export | Add argument to output JSON report of corrections for code review bots. |
| Bulk revert safety | Pre-correction backup script wrapper config. |

---

## 17. Minimal vs. This Expanded Form

A naive `launch.json` might only have one Autocorrect config (automatic all). This curated setup intentionally exposes safe, narrow-scope pathways first → reduces developer friction and catastrophic edits. This layered approach is beneficial in mod environments with a large, lore-heavy corpus.

---

## 18. Final Summary

`launch.json` here is a precise, intentionally segmented toolkit manifest for:

1. Interactive linguistic refinement
2. Automated polishing (post-vetting)
3. Structural validation (callback existence)
4. Ordering normalization

It is **not** game logic. It is an IDE-level productivity scaffold improving content quality and stability indirectly impacting player experience through cleaner data ingestion.

---

## 19. Confirmation of Exhaustiveness

Included:
- Complete source reproduction
- Line-by-line breakdown
- Field semantics
- Variable substitution
- Cross-config comparison
- Operational impacts
- Risks and mitigations
- Improvement proposals
- Platform considerations
- Developer workflow integration

No JSON element left undocumented.

