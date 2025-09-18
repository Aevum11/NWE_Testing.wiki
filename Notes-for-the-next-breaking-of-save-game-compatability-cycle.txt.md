# Caveman2Cosmos – Deep Technical Analysis  
## File: `Notes for the next breaking of save game compatability cycle.txt`  
(Commit: `450677670cf01194e6176a2aed08815c636c86be` – Plaintext planning document)

---

## 1. What This File Is

This is a human-authored internal planning / coordination note, not executable code.  
It serves as a staging checklist for changes that are known (or expected) to break existing save game compatibility in the Civilization IV: Beyond the Sword mod “Caveman2Cosmos” (C2C).  

C2C, like other large Civ4 mods, maintains long-running campaign saves. Any structural change to XML tag identities, enum ordering, hard‑coded assumptions in the DLL, or removed/repurposed data keys can invalidate saves. Therefore, teams batch such disruptive operations into discrete “save-break cycles” to limit player frustration.

This file is a queue of operations to postpone until the next sanctioned “save break.” It also proposes a methodology (@SAVEBREAK markers) to tag code sections for deferred application.

---

## 2. What It Does / Its Functional Role in the Project

While it has no direct runtime effect:

- It catalogs upcoming refactors: tag renames, structural reclassification (religion/culture tech split), color system cleanup, player slot / NPC architectural changes, and event trigger removal.
- It defines *policy guidance* (e.g., “Ignore slight deviations; rename if confusing”) to drive consistent bulk renaming.
- It serves as a *synchronization artifact* across contributors (“Toffer”, “Matt” are explicitly referenced).
- It attempts to institutionalize a tagging convention (`@SAVEBREAK`) for deferring code modifications until a coordinated window.
- It reduces risk: by batching all serialization-impacting changes, fewer accidental mid-cycle breaks occur.

---

## 3. How It Affects the Game (Indirectly)

Although the file itself is inert, the actions it prescribes will have major downstream effects:

| Planned Action | Subsystem(s) Impacted | Game-Level Consequences |
|----------------|-----------------------|--------------------------|
| Mass tag renaming (e.g., `INFOTYPE_FISH` → `INFOTYPE_BIRD`) | XML info class cross-references, DLL enum or string-key lookups, Python scripts, text localization, save serialization | Saves referencing old tags become invalid unless migration is applied; improves maintainability & clarity |
| Introduce `RELIGION_` / `CULTURE_` tech tag families | `CIV4TechInfos.xml`, tech tree layout / dependency graph, AI evaluation heuristics, UI categorization (Python screens like Tech Advisor) | Potentially new filtered trees / branches; may alter pacing and AI planning, could segment philosophy/culture/religious progression |
| `@SAVEBREAK` annotation adoption | Source (C++), XML, Python | Enables automated scanning to aggregate deferred breaking changes; reduces accidental early application |
| Color definition audit (CIV4PlayerColorInfos.xml / CIV4ColorVals.xml) | Player color assignment, interface rendering (scoreboard, flags, city bars), caching structures in DLL | Removing/reshuffling colors changes indices (if serialized) and may require recalculation in old saves; duplication removal lowers maintainability costs |
| Player slot handling (last playable slot = 39; NPC above 40) | Player indexing (`MAX_PLAYERS`, `MAX_CIV_PLAYERS`, `MAX_PC_PLAYERS`), city bar UI drawing pipeline, AI-only “pseudo civs” (e.g., Neanderthals) | Fixes bug allowing players to start in NPC slots; requires custom city bar logic for NPCs to avoid blank bars |
| Delete `EVENTTRIGGER_BONUS_TAX` | Event trigger framework (`CIV4EventTriggerInfos.xml`, `CvEventTriggerInfo`, Python event hooks) | Old saves referencing the trigger fail unless gracefully ignored; future event frequency distribution changes |
| General refactors at break time | All serialization sensitive systems | Cleaner codebase at the cost of a *mandatory* campaign restart for players |

---

## 4. Line‑By‑Line / Block Commentary

Lines below refer directly to the retrieved file content.

| Line(s) | Content (Paraphrased) | Technical Interpretation |
|---------|-----------------------|---------------------------|
| 1–3 | Decorative header | Purely aesthetic; marks document scope. |
| 4–5 | “Rename Tags” section heading | Introduces bulk renaming initiative. |
| 7–9 | Explanation & rule of mismatched internal vs displayed names | Identifies semantic drift: internal identifiers no longer mirror in‑game presentation; mandates remediation threshold based on player confusion. |
| 11–14 | Suggestion: segregate religious/cultural techs into `RELIGION_` / `CULTURE_` tag types; possibly tie into “Ideas project” | Proposes taxonomy expansion. Likely affects: filtering logic in Tech Advisor Python screen (`CvTechChooser.py` or equivalent), AI grouping heuristics, potential synergy with an “Ideas” meta-system (not detailed here). |
| 16 | “CODE CHANGES” heading | Transition from data taxonomy to implementation methodology. |
| 18–21 | Introduce `@SAVEBREAK` markup concept | Suggests a standardized inline annotation for deferred, aggregated processing. Implementation path: (1) adopt comment tag in C++ (`// @SAVEBREAK: reason`), (2) scanning script to build a change manifest, (3) apply en masse during save-break cycle. |
| 23–33 | “Toffer” section (color XML audit + player slot / NPC city bar issues) | Two independent tasks: (A) Color definition rationalization (requires dependency tracking & safe index reordering strategy). (B) Engine limitation: specifying last playable slot misbehaves for NPC > 40; proposes custom non-city-object representation or separate UI path for NPC settlements (reduces reliance on default city bar refresh code). |
| 35 | “Matt: delete EVENTTRIGGER_BONUS_TAX” | Action item: remove an event trigger. Requires: delete XML node, purge references in Python (if any), adjust balancing scripts, possibly update event enumeration in compiled code if mapped. |

---

## 5. Related Systems and Data Structures (Civ4 Modding Context)

Although this file doesn’t import or define code, it references systems that *are* implemented elsewhere:

### 5.1 Tag Renaming Mechanics

In Civ4 modding, each “Info” resource (techs, units, bonuses, buildings, etc.) is defined in XML with a `<Type>` element, e.g.:

```xml
<Type>TECH_POTTERY</Type>
```

Internally:

- These load into `CvInfo`-derived classes via `CvXMLLoadUtility`.
- References are by string tag or by integer index (order loaded).  
- Save games often persist indices (e.g., arrays sized by `NUM_UNIT_TYPES`, `NUM_BONUS_TYPES`), so reordering or renaming without a mapping invalidates old saves.

#### Practical Renaming Workflow (Recommended)
1. Inventory mismatches (script: parse XML + in‑game display name from `<Description>` text key mapping).
2. Build mapping file: `OLD_TAG -> NEW_TAG`.
3. During save-break window:  
   - Apply renames in XML.  
   - Regenerate enum header(s) if auto-generated.  
   - Run consistency validator: ensure no dangling references remain in other XML categories (e.g., a Unit referencing a Bonus tag that changed).
4. (Optional) Transitional loader: Accept old tag names (detect unknown tag, map to new) for a single version if partial forward compatibility desired. Usually skipped in hard breaks.

### 5.2 Proposed `RELIGION_` / `CULTURE_` Tech Prefixing

Potential benefits:
- Facilitates theming & tree segmentation (e.g., dual-pane Tech Advisor).
- Enables AI heuristics: specialized weight adjustments (e.g., cultural victory leaning).
- Could integrate with “Ideas project” (likely a meta-system for ideological/cultural progression—context not present here).

Risks:
- Increases tag churn (another source of save fragility).
- Might require reorganizing prerequisite chains; must re-balance era pacing.

### 5.3 `@SAVEBREAK` Annotation Strategy

Implementation approach:

| Step | Detail |
|------|--------|
| Define Convention | C++: `// @SAVEBREAK [CATEGORY] Short rationale`. XML: `<!-- @SAVEBREAK: ... -->`. Python: `# @SAVEBREAK ...`. |
| Tooling | Provide a repository script (e.g., Python) to scan all tracked file types, aggregate into a manifest `savebreak_todo.json`. |
| CI Gate | Pre-merge hook warns if a change likely breaks saves and lacks a `@SAVEBREAK` marker (heuristics: adding/removing `<Type>`, altering `NUM_*` macros, etc.). |
| Execution Day | Script processes manifest: applies or assists in applying changes en masse; increment internal “save format version” constant (often stored in DLL). |
| Post-Break | Remove stale markers or transform them to historical log entries. |

### 5.4 Color Definitions (Referenced Files)

Mentioned:  
- `CIV4PlayerColorInfos.xml` – Assigns high-level player color sets (primary/secondary/text).  
- `CIV4ColorVals.xml` – Supplies actual RGBA values for symbolic color tokens (`COLOR_PLAYER_DARK_GREEN`, etc.).

Usage pipeline:
1. XML load -> `CvPlayerColorInfo` objects.
2. Player slot (civ) references a `PlayerColorType`.
3. UI drawing (city bars, flags, scoreboard) queries the palette via the global context.
4. Some items (like text overrides) use dedicated text color entries.

Problems cited:
- Excess duplicates / unused definitions bloat management.
- Removing entries or reordering could mismatch saved indices if colors are serialized (depends on whether color indices are stored directly or always resolved dynamically—needs auditing).
- Old saves would show wrong colors unless a recalculation step rebinds civs to valid color tokens.

Remediation plan:
- Static analysis: reference count of each `<Type>` across all XML (Civilizations, Teams, Minor Factions).
- Build “remove” and “merge” candidate lists.
- Schedule removals in the save-break window.
- Provide fallback logic: if an old color index is out of range, map to safe default (e.g., `PLAYERCOLOR_BLACK`).

### 5.5 Player Slot Constraints / NPC Handling

Context (Civ4 Engine):
- Vanilla has hard-coded maximums: `MAX_PLAYERS`, `MAX_CIV_PLAYERS`, `MAX_BARBARIANS`, etc.
- Extended mods expand pseudo-factions like Neanderthals, Animals, or other non-standard actors.
- UI (city bar) expects a proper `CvCity` object and refresh hooks; NPC designs that exceed typical roles may not update properly if the executable expects contiguous playable indices.

Proposal in note:
- Limit the “last playable slot” to 39 (so that player enumeration UI / game setup respects a boundary).
- For NPC factions above 40:  
  - Provide custom city representation (either a reduced `CvPlot` overlay with Python-driven bar, or a shadow city object with suppressed standard UI updates).
  - Prevent the engine from exposing those slots to standard player assignment dialogs.

Benefits:
- Eliminates bug where players can start in NPC slots.
- Separates mechanical logic for NPC growth/combat from full civ overhead, potentially performance-friendly.

Technical tasks:
- Patch DLL enumerations or override game setup Python to hide advanced slots.
- Write custom Python widgets or modest DLL hook for drawing non-standard city bars (e.g., intercept `drawPlotList` or city bar rendering path).  
- Ensure AI processing for NPC still functions (barbs/animals often have custom logic in `CvUnitAI.cpp` & `CvGame::doTurn()` loops).

### 5.6 Event Trigger Deletion (`EVENTTRIGGER_BONUS_TAX`)

Standard Civ4 event system:
- `CIV4EventTriggerInfos.xml` defines <EventTriggerInfo> blocks.
- Triggers reference conditions (bonus owned, tech known, plot context).
- Linked `EventInfo` selects outcomes.

Removal checklist:
1. Delete XML block for `EVENTTRIGGER_BONUS_TAX`.
2. Search for Python references (`onEvent`, `CvRandomEventInterface.py`).
3. Remove related localized text keys (if named, e.g., `TXT_KEY_EVENTTRIGGER_BONUS_TAX`).
4. Validate no chained triggers depend on it.
5. Rebalance: If probabilities assumed N total triggers, removal modifies distribution; optionally adjust weights of remaining triggers.
6. Optional: Provide transitional ignore in loader (if engine stumbles upon missing trigger index). Because the plan is for a hard break, transitional mapping may be skipped.

---

## 6. No Imports Present

The file contains no `#include`, `import`, `from`, or XML schema inclusion lines of its own—only plain text. Therefore, there are no “imports” to enumerate for this file specifically. All referenced assets (colors, triggers) reside in separate XML/C++/Python files.

---

## 7. Risk Matrix for Each Planned Category

| Category | Save-Break Necessity | Risk if Done Early | Automation Potential |
|----------|----------------------|--------------------|----------------------|
| Tag Renames | High | Corrupt / crash on load | High (scriptable) |
| Tech Category Split | Medium–High (if tag changes) | Logic drift, AI unpredictability | Medium |
| Color Cleanup | Medium (if indices serialized) | Visual misbinding | Medium |
| Player Slot Re-architecture | High | Setup UI bugs, blank city bars | Low–Medium |
| Event Trigger Deletion | Medium | Missing reference exceptions or silent skip | High |
| `@SAVEBREAK` Tagging Implementation | Low (meta only) | None (if added earlier) | High |

---

## 8. Suggested Execution Order During Save-Break Cycle

1. Implement `@SAVEBREAK` scanning infrastructure (pre-cycle; no break).
2. Finalize tag rename manifest (freeze week before break).
3. Apply tech reclassification + update Python/UI filters.
4. Perform color pruning with mapping fallback.
5. Introduce player slot boundary + NPC city bar override.
6. Remove `EVENTTRIGGER_BONUS_TAX` and clean event references.
7. Increment mod version / internal save schema indicator.
8. Regenerate documentation (changelog + migration notes).
9. Conduct regression test:  
   - Fresh game (all systems)  
   - Visual color correctness  
   - Event triggering probability sanity  
   - NPC city bar rendering & AI behavior.

---

## 9. Validation & Tooling Recommendations

| Tool / Script | Purpose |
|---------------|---------|
| XML Tag Consistency Auditor | Parse all `<Type>` entries across categories; report duplicates & mismatches with localized names. |
| Unused Color Detector | Cross-reference color `<Type>` vs. usage in `PlayerColorInfos` / `CivilizationInfos`. |
| Save Structure Smoke Test | Launch headless game with instrumentation: log lookups of missing types post-refactor. |
| NPC Slot Simulation Harness | Emulate turns with >40 total defined slots to verify custom city bar logic. |
| Event Probability Diff Analyzer | Pre/post removal simulation of random event distribution over N seeds. |

---

## 10. Potential Edge Considerations Not Explicitly Mentioned in the Note

| Concern | Mitigation |
|---------|------------|
| Python caches (e.g., preloaded maps of tag -> object) retaining old names | Force Python-side cache rebuild after load. |
| Third-party scenario files referencing old tags | Provide one-time migration script or mark scenarios “outdated” post-break. |
| Localization keys tied to pre-refactor tags | Batch rename or add alias keys to avoid missing string fallbacks. |
| AI valuation heuristics sensitive to new tech category split | Re-tune weight tables (e.g., in custom AI evaluation code) after classification. |
| Multiplayer desync due to new player slot handling | Run deterministic simulation tests across 2–4 clients. |

---

## 11. Limitations of This Analysis

- The commentary is based strictly on the retrieved note and a limited sample of referenced color XML content. Additional related definitions may exist elsewhere in the repository that were not visible during inspection.
- Exact serialization behavior (e.g., whether color indices are stored directly in save files) should be verified by examining the mod’s DLL source (`CvPlayer.cpp`, `CvInitCore.cpp`, `CvInfos.cpp`)—not included in the provided context.
- The “Ideas project” is referenced but not described; integration assumptions are inferred only from naming conventions.

---

## 12. Summary

This plaintext document is a strategic coordination artifact for a future intentional save-breaking milestone. It queues structural refactors (tag normalization, tech taxonomy expansion), data hygiene tasks (color redundancy elimination), engine boundary workarounds (NPC slot & UI handling), and discrete cleanup (event trigger deletion). The proposed adoption of an `@SAVEBREAK` annotation system aims to formalize defer-and-batch workflows to reduce mid-cycle instability. While inert at runtime, the disciplined execution of its outlined tasks will enhance maintainability, reduce long-term cognitive load, and streamline future content additions—at the cost of forcing a clean restart of player campaigns at the designated break.

