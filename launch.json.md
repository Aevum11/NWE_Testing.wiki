# Caveman2Cosmos Development Utility: `.vscode/launch.json` and the `Autocorrect` Tool

## 1. Purpose of the `.vscode/launch.json` File

This file configures Visual Studio Code debug launch targets for developer productivity in the Caveman2Cosmos (C2C) mod repository. It defines a set of Python debugging configurations oriented around:

1. Automating grammar/spelling correction of in‑game text XML files.
2. Validating Python callback usage.
3. Sorting XML nodes based on tag structure.

None of these configurations run inside the Civilization IV runtime directly; instead they manipulate or validate source assets (primarily XML text resources) that the game later loads at startup. Thus, they affect what the player eventually sees (localizable in‑game strings), correctness of Python hooks, and consistency of data ordering.

---

## 2. Launch Configurations Breakdown

Each object in the `"configurations"` array defines one debuggable task. Shared properties:
- `type: "python"`: Uses the Python debug adapter.
- `request: "launch"`: Start a new Python process.
- `program`: Target script.
- `args`: Command line arguments to the program.
- `cwd`: Working directory.
- `console: "integratedTerminal"`: Provides interactive terminal support (needed for keypress handling in interactive modes).

### 2.1 Configuration: `Python: Autocorrect.py Test`
```
program: Tools\Autocorrect\Autocorrect.py
args: ["${workspaceFolder}\\Tools\\Autocorrect\\AutocorrectTest.xml", "--interactive"]
cwd:  Tools\Autocorrect
```
- Runs the `Autocorrect.py` script against a single test XML file (`AutocorrectTest.xml`).
- Uses `--interactive` mode (user can approve/skip individual corrections).
- Intended for safe experimentation before batch operations.

### 2.2 Configuration: `Python: Autocorrect.py interactive all`
```
args: ["${workspaceFolder}\\Assets\\XML\\Text\\*_CIV4GameText.xml", "--interactive"]
```
- Applies interactive grammar/spell analysis across all game text XML files matching the glob pattern.
- Lets developer curate corrections manually, minimizing risk of accidental semantic changes.

### 2.3 Configuration: `Python: Autocorrect.py interactive current file`
```
args: ["${file}", "--interactive"]
```
- Targets whichever XML file is currently active in the editor.
- Faster per‑file workflow.

### 2.4 Configuration: `Python: Autocorrect.py automatic all`
```
args: ["${workspaceFolder}\\Assets\\XML\\Text\\*_CIV4GameText.xml", "--automatic"]
```
- Runs in automatic apply mode (no user prompts).
- High throughput for bulk standardization.
- Higher risk if LanguageTool or spell heuristics misinterpret domain-specific terms.

### 2.5 Configuration: `Python: Autocorrect.py automatic current file`
```
args: ["${file}", "--automatic"]
```
- Single-file automatic batch application.

### 2.6 Configuration: `Python: Verify Python Callbacks`
```
program: Tools\XMLTools\verify-python-callbacks.py
cwd:    (workspace root)
```
- (Script not shown here.) Likely scans XML or schema definitions for Python callback function names (e.g., event handlers, triggers) and cross-verifies they exist in exposed Python modules. Helps prevent runtime failures due to missing function references in the Civ4 event system.

### 2.7 Configuration: `Python: SortByTag Test`
```
program: Tools\XMLTools\SortByTag.py
args: ["Assets\\XML\\Text\\Bonus_CIV4GameText.xml"]
cwd:  Tools\XMLTools
```
- (Script not shown.) Presumably sorts `<TEXT>` entries by their `<Tag>` value for deterministic ordering (helps reduce merge conflicts & improves diff clarity).

### 2.8 Placeholder/Variable Meanings
- `${workspaceFolder}`: Root of the repository checkout.
- `${file}`: Currently opened file in VS Code when launch is invoked.

---

## 3. Impact on the Game

While none of these scripts execute inside the Civilization IV runtime, their outputs directly influence:

| Area | Effect |
|------|--------|
| In-game localized text | Corrections change what players read (e.g. Civilopedia entries, popup messages). |
| Mod polish & professionalism | Fixes spelling/grammar errors—improves immersion. |
| Stability (callbacks tool) | Prevents broken references that could cause Python exceptions during events. |
| Version control hygiene (sorting) | Stable sorting reduces noisy diffs, easing collaboration. |

Risks:
- Over-correction may alter lore terms, proper nouns, or domain-specific constructs.
- Automated mode may inadvertently change formatting tokens (`%s`, `%d`, `[COLOR_*]`, XML entities) if not guarded (current script does not explicitly shield them).
- Grammar rule false positives (especially for archaic or stylized language) may degrade flavor.

---

## 4. `Autocorrect.py` Deep Technical Analysis

Source path: `Tools/Autocorrect/Autocorrect.py`  
Purpose: Detect and optionally correct spelling/grammar issues in Civilization IV game text XML files (primarily `*_CIV4GameText.xml`) by leveraging a self-hosted LanguageTool server plus supplemental spell checking and Google "Did you mean" suggestions.

### 4.1 Imported Modules (Exhaustive Listing)

| Import | Origin / File | Purpose |
|--------|---------------|---------|
| `argparse` | Python stdlib | CLI argument parsing. |
| `from lxml import etree` | Third-party `lxml` | XML parsing with namespace + pretty printing. |
| `re` | Stdlib | Regex (namespace extraction, Google result parsing). |
| `os` | Stdlib | Path handling, file location resolution. |
| `time` | Stdlib | Rate limiting for Google queries (timestamps). |
| `msvcrt` | Windows stdlib | Raw keypress capture for interactive mode (Windows only). |
| `glob` | Stdlib | File pattern expansion for provided globs. |
| `random` / `from random import randint` | Stdlib | Status color randomness (UI flourish); `randint` (not actually used in shown code). |
| `requests` | Third-party | Exception detection for LanguageTool connection; not used for request directly (LanguageTool client wrapper handles network). |
| `pickle` | Stdlib | Caching Google suggestions persistently. |
| `hashlib` | Stdlib | Hashing match context for stable ignore instance keys. |
| `logging` | Stdlib | Logging to file. |
| `colorama` + `from colorama import Fore, Back, Style` | Third-party | Cross-platform terminal color styling. |
| `from spellchecker import SpellChecker` | Third-party (`pyspellchecker`) | Local dictionary-based candidate generation. |
| `from googlesp import GoogleSp` | Local file `Tools/Autocorrect/googlesp.py` | Scrapes Google search result suggestion phrases. |
| `from time import sleep` | Stdlib | Additional import of `sleep` (already accessible via `time.sleep`; used for throttling). |
| `from langtool import LanguageTool` | Local module `langtool.py` (not shown) | Presumably HTTP client wrapper for LanguageTool server at `http://localhost:8081/v2/`. |
| `import urllib` | Stdlib | Used for URL quoting/error catch in Google fallback routines. |

(Comments also show optional previously considered imports: `xml.etree.ElementTree as ET`, `pylanguagetool.api`—not active now.)

### 4.2 Global State & Constants

| Name | Description |
|------|-------------|
| `script_dir` | Absolute path to directory containing `Autocorrect.py` (used to locate sidecar data files). |
| `google_cache` | Dict: word → suggested correction (persisted via pickle between runs). |
| `class Mode` | Simple enumerator: `DETECT = 0`, `AUTOMATIC = 1`, `INTERACTIVE = 2`. |
| `spell_check_replacement_rules` | List of LanguageTool rule IDs considered spelling errors (`MORFOLOGIK_RULE_EN_US`). |
| `last_googled` | Timestamp of last Google query (throttle). |

### 4.3 Sidecar Data Files (All Resolved Relative to `script_dir`)
All are plain text lists (one per line) except pickle file:
- `ignore_word_list.txt`: User-accepted words (domain-specific names, etc.).
- `ignore_tag_list.txt`: `<Tag>` identifiers to skip entirely (like known-lore blocks).
- `ignore_rules_list.txt`: Grammar rule IDs to ignore; script temporarily adds `__ignore` sentinel.
- `ignore_instances_list.txt`: Hashes of specific match instances (scoped by Tag + context) to suppress repeated prompts.
- `google_cache.pkl`: Persistent cached map to reduce repeated HTTP scraping.

These allow iterative curation—especially in interactive runs.

### 4.4 Utility Functions

| Function | Role | Key Mechanics |
|----------|------|---------------|
| `load_string_list(filename)` | Reads text lines, strips whitespace. | Used for ignore lists. |
| `save_string_list(filename, strings)` | Persists modified lists (interactive mode only). | Writes each element on own line. |
| `save_obj(obj, name)` / `load_obj(name)` | Pickle save/load with `.pkl` extension. | Serializes `google_cache`. |
| `namespace(element)` | Extracts XML namespace URI using regex on tag string `{uri}local`. | Supports lxml namespaced queries. |
| `get_spellchecker_candidates(word, spell)` | Generates spell suggestions; removes original word; preserves capitalization if input was capitalized (`Word`). | Returns list of unique candidates (unordered). |
| `print_progress(color=Style.RESET_ALL)` | Emits a dot with color (random if color == 0). | Provides user feedback during bulk operations. |
| `get_instance_key(tag, match)` | Creates stable identifier for a specific grammar match within a tag via MD5 hash of rule ID + context object. | Used to store in `ignore_instances`. |
| `matches_summary(matches, indent)` | Aggregates identical `message` strings and prints counts. | Helps user triage severity. |
| `create_error_underlines(context)` | Visual caret marker builder for non-color fancy mode (legacy option). | Aligns under error substring. |
| `replace(...)` | Low-level text replacement + offset adjustment for interactive single correction. | Handles both plain and “marker” tracking representations. |

### 4.5 Core Processing Flow

#### 4.5.1 Entry Point (`if __name__ == "__main__":`)
1. Initialize color handling (`colorama.init(autoreset=True)`).
2. Print banner.
3. Parse CLI arguments:
   - `glob_patterns` (1+ required).
   - `--log` optional log file.
   - `--non-fancy` toggles off colored markup (default is fancy coloring ON).
   - `--dict` chooses optional local custom dictionary file for `SpellChecker`.
   - Mutually exclusive: `--automatic` or `--interactive` (fallback: detect only).
4. Determine `mode` from flags.
5. Configure logging.
6. Expand all globs → flatten → unique file list.
7. Call `autocorrect(unique_files, mode, args)`.
8. Handle connection error (LanguageTool server must be separately started; if unreachable, displays error).

#### 4.5.2 `autocorrect(files, mode, args)`
High-level orchestrator:
1. Load ignore lists & rules; augment rules with sentinel `'__ignore'`.
2. Attempt to load previous `google_cache`.
3. Instantiate engines:
   - `LanguageTool(api_url='http://localhost:8081/v2/', lang='en-US')`
   - `SpellChecker(distance=1, local_dictionary=args.spell_dict)`
   - `GoogleSp()` (web-scrape fallback).
4. Iterate each file:
   - Print filename, show “Searching”.
   - Parse XML root with `lxml`.
   - Resolve namespace map (empty alias).
   - For each `<TEXT>` element: find child `<Tag>` and `<English>`:
     - Skip if tag in `ignore_tags`.
     - Call `autocorrect_element(...)`.
   - After processing a file (unless only detection), pretty-print rewrite with `etree.ElementTree.write(...)` (UTF‑8, XML declaration).
5. On `ExitEarly` (user pressed ESC in interactive), partial progress saved.
6. In interactive mode only: persist ignore lists and `google_cache`.

#### 4.5.3 `autocorrect_element(...)`
Per English text node:
1. Runs `langtool.check(eng_elem.text)` (LanguageTool wrapper returns JSON-like dict with `'matches'`).
2. Filters matches:
   - Exclude rule IDs in `ignore_rules`.
   - Exclude instances recorded in `ignore_instances`.
3. Calls `apply_spellcheck(...)` to enrich or prune matches for those flagged as spelling issues.
4. If matches remain:
   - Sort by `offset` (ensures deterministic sequential application).
   - Prepare triple outputs via `apply_corrections()`:
     - `corrected_text`: plain updated text.
     - `corrected_text_with_markers`: annotated with green highlight (or `#` markers).
     - `orig_text_with_markers`: original with red highlight (or `#` markers).
   - Print summary and original annotated text.
   - If a change would occur, print suggested text markup.
   - Depending on mode:
     - INTERACTIVE:
       - Prompt user with choices:
         - Return: accept all.
         - Space: enter per‑match interactive loop (`apply_corrections_interactive`).
         - `i`: Ignore all matches (adds each instance).
         - `x`: Ignore this tag globally (future runs skip tag).
         - ESC: Abort entire batch (raises `ExitEarly`).
         - Other (default): skip.
     - AUTOMATIC: Apply all corrections silently.
     - DETECT: Only display; no changes.
   - After handling, continue scanning (“Continuing search” with progress dots).

#### 4.5.4 `apply_spellcheck(matches, ignore_words, spell, google)`
Refines matches flagged as spelling:
1. Extract matches whose `rule.id` in `spell_check_replacement_rules`.
2. For each:
   - Extract offending substring via context `offset`/`length`.
   - Skip if in `ignore_words`.
   - Compute candidate list via local `SpellChecker`.
   - Query (and throttle) Google suggestion if not cached:
     - Sleep to maintain ≥1 second between Google lookups.
     - Scrape suggested canonical form using `GoogleSp.correct(word)`.
   - If Google returns distinct candidate, prepend it.
   - Combine LanguageTool replacements (`match['replacements']`) with deduplicated candidate list.
   - If no viable replacements remain, remove match altogether.
3. Candidates become ordered suggestions for interactive selection (top is “best”).

#### 4.5.5 `apply_corrections(text, matches, fancy)`
Batch apply FIRST suggestion (`match['replacements'][0]`) for each match sequentially:
- Maintains three parallel forms: corrected plain, corrected with markers, original with markers.
- Adjusts offsets as prior replacements shift subsequent positions (`offset_adjust` patterns).
- Marker logic:
  - If `fancy`: use `Fore.RED`, `Fore.GREEN`, `Style.RESET_ALL`.
  - Else: uses `#` delimiters (both for original and corrected segments).
- Returns tuple of the three forms.

Note: This approach always assumes the first replacement is desirable in automatic or "accept all" mode—depends on LanguageTool ordering quality.

#### 4.5.6 `apply_corrections_interactive(...)`
Fine-grained per match:
1. Loops over matches in original order.
2. For each:
   - Derives current substring (adjusting offset shift).
   - If not ignored:
     - Displays context:
       - Non-fancy: prints original line + caret underline.
       - Fancy: colorizes error substring.
     - If replacements available:
       - Lists up to first 10 suggestions with indices `[0]...[9]`.
       - Key options:
         - Return or digit key `0–9`: Apply best or chosen suggestion.
         - `a`: Add the encountered source token to word ignore list.
         - `i`: Add this specific instance (hash) to instance ignore set.
         - `c`: Prompt custom manual entry.
         - `s` (or any other unmatched except ESC): Skip.
         - ESC: Abort whole run (`ExitEarly`).
     - If no replacements:
       - Only skip / ignore / exit choices.
   - Uses `replace(...)` to update internal forms while tracking positional adjustments.

#### 4.5.7 Ignoring Mechanisms Summary
| Mechanism | Scope | Storage | Trigger |
|-----------|-------|---------|---------|
| Word ignore (`ignore_words`) | Specific lexeme spelling as-is | `ignore_word_list.txt` | Interactive (add word) |
| Tag ignore (`ignore_tags`) | Entire `<TEXT>` entry group by Tag | `ignore_tag_list.txt` | Interactive `x` |
| Rule ignore (`ignore_rules`) | Entire LanguageTool rule ID | (List; manual modifications possible) | (Commented-out code hints at planned feature) |
| Instance ignore (`ignore_instances`) | Specific Tag + context hash | `ignore_instances_list.txt` | Interactive `i` / accept all ignore |

### 4.6 Data Model Dependency (LanguageTool `matches`)
Although not defined in code, matches are expected to contain:
- `rule`: dict with `id`, `issueType`.
- `message`: Human-readable explanation.
- `context`: sub-dict with:
  - `text`: A wider excerpt containing the error.
  - `offset`: Position within context text.
  - `length`: Length of error substring.
- `offset` / `length`: Top-level direct text offsets (some wrappers unify or replicate).
- `replacements`: List of dicts `{ 'value': 'candidate' }`.

Potential discrepancy: `autocorrect_element` sorts by `x['offset']`, but earlier filtering uses `match['context']`. If the wrapper returns only context-level offsets, mismatch could occur unless wrapper normalizes structure. Assumes underlying `langtool` wrapper flattens fields.

### 4.7 Performance & Scalability Considerations
| Aspect | Notes |
|--------|-------|
| XML parsing | Single-threaded; each file parsed & rewritten once. |
| Memory | Only one file's DOM in memory at a time. |
| Network | Local HTTP to LanguageTool; external HTTP (Google) throttled. |
| Caching | Google suggestions persisted; reduces long-term external traffic. |
| Runtime Complexity | O(N * M) where N = number of English text nodes, M = average number of matches (small). |
| IO Impact | Frequent save after each file; safe but can be slower on large sets. |

### 4.8 Platform Constraints
- `msvcrt.getch()` restricts interactive usage to Windows environments (consistent with Civ4 modding ecosystem).
- Color output relies on `colorama` for Windows ANSI conversion.
- Path separators in launch configurations use backslashes (`\\`), reinforcing Windows orientation.

### 4.9 Potential Edge Cases / Risks
| Scenario | Impact | Mitigation (current / suggested) |
|----------|--------|----------------------------------|
| Text contains XML entity like `&lt;` | Might be misinterpreted visually in context snippet. | Could decode & re-encode for clarity. |
| Proper nouns (e.g., prehistoric deity names) flagged as errors | Over-correction harms lore authenticity. | Use interactive or expand ignore word list. |
| Placeholder tokens `%s`, `%d` mistakenly replaced | Runtime formatting issues / crashes in game UI. | Add regex guard to exclude tokens from substitution candidates. |
| Player-color formatting `[COLOR_WARNING_TEXT]` mutated | Visual theming break. | Protect bracketed uppercase tokens. |
| Network outage to LanguageTool | Tool aborts early; prints connection error. | Provide offline fallback or cached passes. |
| HTML scraped structure changes (Google) | Spell enhancement breaks silently or mis-suggests. | Add resilience / alternative APIs. |

### 4.10 Security / Licensing Considerations
- Scraping Google violates ToS in some contexts; should be used sparingly.
- Storing suggestions in pickle file: trust boundary limited—no unpickling of untrusted remote data, only local file under repo path (low risk).
- LanguageTool server must be locally controlled (no direct credentials in code).

### 4.11 Opportunities for Improvement
| Area | Suggestion |
|------|------------|
| Rule Ignoring UX | Re-enable commented feature to add rule IDs interactively. |
| Placeholder Protection | Regex pre-scan to wrap `%\w` / `\[[A-Z_]+\]` tokens with no-touch markers. |
| Cross-Platform | Abstract keypress logic to allow POSIX compatibility (use `getch` fallback or `readline`). |
| Dry-Run Diff | Option to output unified diff instead of direct file rewrite in detect mode. |
| Batch Summary Report | Aggregate counts per rule ID across all processed files to prioritize manual review. |
| Parallelization | Multi-process LanguageTool invocation for large file sets (with caution for server limits). |
| Unit Tests | Provide sample XML fixtures with expected correction transformations in a test harness. |
| YAML/JSON Output | Allow machine-readable summary for CI gating (e.g., “no new grammar errors introduced”). |

---

## 5. `googlesp.py` Detailed Analysis

Source path: `Tools/Autocorrect/googlesp.py`  
Provides minimalistic scraping-based fallback/augmentation for spelling suggestions.

### 5.1 Structure

| Line Range | Element | Description |
|------------|---------|-------------|
| 1–2 | Comments | Attribution + purpose. |
| 4–6 | Imports | `urllib` (request + parse), `re`, `HTMLParser`. |
| 8–28 | Class `GoogleSp` | Public method `correct(self, text)` returns best guess suggestion (or original). |
| 29–40 | `get_page` | Fetches HTML via custom User-Agent to influence Google response shape. |
| 42–46 | Commentary | Developer formatting notes. |

### 5.2 `correct()` Algorithm
1. Build search URL: `http://www.google.com/search?hl=en&q=<encoded text>&meta=&gws_rd=ssl`.
2. Fetch via `get_page`.
3. Regex (`(Showing results for|Did you mean|Including results for) ... <a>...</a>`) to extract suggestion anchor.
4. If none found → return original.
5. Strip HTML tags from anchor, unescape entities.
6. Return “fix”.

Limitations:
- Fragile: relies on Google HTML layout.
- No rate limiting beyond external throttle in caller (`sleep(...)` in `apply_spellcheck`).
- Does not handle multi-word context (only queries raw token).

### 5.3 Interaction With `Autocorrect.py`
- Called per candidate word only if not already cached.
- Cache key is original word.
- Precedes LanguageTool’s own replacements if distinct, biasing toward Google frequency-based corrections.

---

## 6. Behavioral Summary in Practice

| Mode | File Change? | Prompts? | Use Case |
|------|--------------|----------|----------|
| DETECT | No | No | CI pre-check, auditing. |
| AUTOMATIC | Yes (first suggestion only per match) | No | Batch polish after curated ignore lists mature. |
| INTERACTIVE | Yes (chosen suggestions) | Yes | Refinement, dictionary curation, safe adoption. |

---

## 7. Example Transformation (Hypothetical)
Original English node text:
```
The ancinet civlization prospered becuase of there trade routs.
```
LanguageTool & SpellChecker identify:
- "ancinet" → "ancient"
- "civlization" → "civilization"
- "becuase" → "because"
- "there" (context-dependent) → "their"
- "routs" → "routes"
Interactive acceptance would sequentially adjust offsets as each replace operation modifies string length, facilitated by offset tracking in `apply_corrections` / `replace`.

---

## 8. Effects on Repository Workflow

| Stakeholder | Benefit |
|------------|---------|
| Writers / Lore Designers | Faster cleanup of large text volumes. |
| Translators | Cleaner English baseline reduces ambiguity for localization. |
| Reviewers (PR) | Smaller, semantically consistent diffs. |
| Players | Improved immersion from professional-quality text. |
| Maintainers | Reduced runtime callback errors (via other scripts in launch config). |

---

## 9. Missing Source Files Referenced (Not Provided Here)
While we have exhaustively analyzed the files whose contents were available (`Autocorrect.py`, `googlesp.py`, and `.vscode/launch.json`), several referenced modules/scripts were not shown in the retrieved context but are integral to a full execution path:

| Reference | Presumed Path | Likely Role |
|-----------|---------------|-------------|
| `langtool.py` (`from langtool import LanguageTool`) | `Tools/Autocorrect/langtool.py` | HTTP wrapper around LanguageTool server REST API. |
| `verify-python-callbacks.py` | `Tools/XMLTools/verify-python-callbacks.py` | Cross-verifies XML-declared callbacks against Python implementations. |
| `SortByTag.py` | `Tools/XMLTools/SortByTag.py` | Sorts XML `<TEXT>` nodes by `<Tag>` or related attribute for consistency. |
| `AutocorrectTest.xml` | `Tools/Autocorrect/AutocorrectTest.xml` | Sample test dataset for safe experimentation. |
| Ignore list files | `Tools/Autocorrect/*.txt` | Persistent curation sets described earlier. |

(Analysis above infers purposes based on naming conventions and typical mod tooling patterns.)

---

## 10. Safety & Best Practice Recommendations Before Running Automatic Mode
1. Run once in interactive mode for a subset of files (e.g., only `Bonus_CIV4GameText.xml`).
2. Add domain words (e.g., “Homo Erectus”, “Neanderthal”, era names) to `ignore_word_list.txt`.
3. Protect tokens with a pre-scan (ad hoc script or manual review) if they follow placeholders like `%[a-z]`.
4. Commit ignore list adjustments separately for reviewer transparency.
5. After automatic run, diff review: watch for capitalization shifts or American vs British dialect decisions (LanguageTool defaults to `en-US`).
6. Ensure LanguageTool server is started with language resources matching desired variant.

---

## 11. Exhaustive Function Inventory (Autocorrect.py)
| Function / Class | Category | Side Effects |
|------------------|----------|--------------|
| `Mode` | Enum surrogate | None |
| `load_string_list` | IO | Reads disk |
| `save_string_list` | IO | Writes disk |
| `save_obj` | IO | Writes pickle |
| `load_obj` | IO | Reads pickle |
| `namespace` | Utility | None |
| `ExitEarly` | Exception class | Control flow abort |
| `autocorrect` | Orchestrator | Writes XML files & ignore lists |
| `get_spellchecker_candidates` | Spell helper | None |
| `print_progress` | UI | Writes to stdout |
| `apply_spellcheck` | Match mutation | Modifies `matches` list & `google_cache` |
| `get_instance_key` | Hash helper | None |
| `matches_summary` | UI | Writes to stdout |
| `autocorrect_element` | Per-node driver | Modifies XML element text |
| `apply_corrections` | Batch transform | Returns new strings |
| `create_error_underlines` | UI helper | None |
| `replace` | Low-level text operation | Returns updated states |
| `apply_corrections_interactive` | Interactive editing | Mutates ignore structures & corrected text |
| Main block | CLI bootstrap | Logging, dispatch |

---

## 12. Limitations of This Report
This document is exhaustive with respect to:
- The provided `.vscode/launch.json`
- The visible contents of `Autocorrect.py`
- The visible contents of `googlesp.py`
- Logical inference based on established modding patterns

Not included (contents unavailable in supplied context):
- Implementation of `langtool.LanguageTool`
- Exact internal structure of callback/sort scripts
- Concrete samples of ignore list files
- Actual XML examples from repository

---

## 13. Summary

The `.vscode/launch.json` file defines a tightly scoped developer tooling suite centered on quality assurance of game text and structural validation tasks. The `Autocorrect.py` script provides a layered correction pipeline merging:

1. LanguageTool grammar/spell diagnostics
2. Local dictionary spell checking
3. Google frequency-based suggestion heuristics
4. Interactive curation and persistent ignore strategies

Its controlled application ensures improved in-game textual polish while minimizing repeated manual proofreading labor. Proper use (especially in curated interactive sessions) can significantly elevate the linguistic fidelity of the Caveman2Cosmos mod without destabilizing gameplay logic—provided placeholders and lore-specific nomenclature are shielded through ignore mechanisms.

