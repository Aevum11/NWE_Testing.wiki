# Comprehensive Breakdown: `Notes for the next breaking of save game compatability cycle.txt`
**Repository:** [Aevum11/NWE_Testing](https://github.com/Aevum11/NWE_Testing)  
**Commit:** `9160995ca67754992e02e2933c9a4699610911df`  
**File:** `Notes for the next breaking of save game compatability cycle.txt`  
**Type:** Developer Planning Document

---

## File Purpose

This file is **developer documentation**, not code. It details planned changes and guidelines for the next major update that will break save game compatibility in the mod/game project.  
**Direct effect:** None on gameplay until implemented, but essential for future development cycles.

---

## Section-by-Section Breakdown

### 1. Header Block

```
|###################################################################|
| Notes for the next "breaking of save game compatibility" cycle    |
|###################################################################|
| Rename Tags:														|
|-------------------------------------------------------------------|
```
- **Purpose:** Sets context—this note is for the upcoming "save break" update.
- **Game Effect:** None directly.

---

### 2. Rename Tags Section

```
Several hundred if not few thousand tags with mismatched defined and ingame name.
Example: If INFOTYPE_FISH has the name "Bird" in game then INFOTYPE_FISH should be renamed to INFOTYPE_BIRD.
Rule: Ignore slight deviations, if the mismatch is confusing rename it.
```
- **Purpose:** Fix mismatches between code tag names and their in-game labels.
- **Game Effect:** Improves clarity for developers and modders, reducing confusion and errors.
- **Example:** Change `INFOTYPE_FISH` (shown as "Bird" in-game) to `INFOTYPE_BIRD`.

---

### 3. Tech Tree Restructuring Suggestion

```
========================
There was Toffer's suggestion to separate religious/cultural techs to RELIGION_/CULTURE_ tag types. Techs like Drama, Petroglyphs, Karma, Polytheism etc.
That is some religious/cultural techs would be in separate tree - Maybe that could fit Ideas project?
========================
```
- **Purpose:** Suggests prefixing religious/cultural techs (e.g., `RELIGION_DRAMA`) and possibly splitting tech trees.
- **Game Effect:** If applied, tech trees become more modular, allowing for clearer progression and new mechanics.

---

### 4. Code Change Markup Convention

```
CODE CHANGES

Mark up sections of code with the @SAVEBREAK tag to indicate changes that should happen to code:

When it comes times to break the save we need to apply all the changes that are marked like this.
```
- **Purpose:** Introduces `@SAVEBREAK` tag for marking code changes that require save break.
- **Game Effect:** None directly; aids systematic codebase updating during major changes.

---

### 5. Toffer’s Suggestions on Color Info XMLs

```
▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬
Toffer

Review CIV4PlayerColorInfos.xml and CIV4ColorVals.xml. 
Reduce amount of excess colour definitions, many duplicates and unused ones currently.
Would cause issues with old saves without some extra recalc code for civ colours.
▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬
```
- **Purpose:** Clean up color info XMLs to remove duplicates and unused entries.
- **Game Effect:** May change how civilizations are colored in-game; old saves could break unless recalc code is added.
- **Referenced Files:** `CIV4PlayerColorInfos.xml`, `CIV4ColorVals.xml`

---

### 6. NPC Slot/City Bar Bug and Proposed Solution

```
Currently we can't tell the exe that the last playable slot is slot 39, because NPC's at slots higher than 40 will then get an empty city bar that never upddates.
I'm thinking we may have to give neadnerthals and higher NPC slots a unique dll/python handled city bar, perhaps not use the city object at all for their cities.
That way we could fix the bug where the exe allows the player to define regular starting players in the NPC slots by telling the exe that slot 39 is the last playable one.
▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬
```
- **Purpose:** Documents bug with NPC slots and city bars, proposes new handling (DLL/Python).
- **Game Effect:** Would fix empty city bar bug for NPCs, and allow correct playable slot limits.

---

### 7. Matt's To-Do: Delete EVENTTRIGGER_BONUS_TAX

```
Matt: delete EVENTTRIGGER_BONUS_TAX
```
- **Purpose:** Direct instruction to remove obsolete event trigger.
- **Game Effect:** BONUS_TAX event will no longer occur in-game.
- **Referenced Files:** Event trigger definitions (where `EVENTTRIGGER_BONUS_TAX` is defined)

---

## Referenced Files (for future work)

- `CIV4PlayerColorInfos.xml`
- `CIV4ColorVals.xml`
- Tag definition files (e.g., `INFOTYPE_*`, `RELIGION_*`, `CULTURE_*`)
- DLL/Python source code for city bars
- Event trigger definitions

---

## Summary Table

| Section                 | What it does                                             | In-Game Effect                | Files Referenced/Impacted                  |
|-------------------------|---------------------------------------------------------|-------------------------------|--------------------------------------------|
| Rename Tags             | Fixes mismatched internal/external tag names            | Improves modder clarity       | Tag definition files (various XMLs/Code)   |
| Separate Tech Trees     | Suggests religious/cultural tech separation             | Could alter tech tree structure| Tech/Ideas definition files                |
| @SAVEBREAK Marking      | Marks code for breaking save compatibility              | None; aids systematic updating| All code files needing major changes       |
| Color Info XML Cleanup  | Reduce duplicate/unneeded color entries                 | May change civ color behavior | CIV4PlayerColorInfos.xml, CIV4ColorVals.xml|
| NPC Slot Bar Bug        | Proposes new city bar handling for NPCs                 | Fixes empty city bar bug      | DLL/Python code, city management logic     |
| Delete Bonus Tax Event  | Removes obsolete event trigger                          | Event no longer occurs        | Event definition files                     |

---

## Final Notes

- This file is **not code**, but developer documentation and planning for the next save-breaking update.
- **No imports**; references files for future work.
- Does **not directly affect the game** until suggestions are implemented.
- Every section is a guideline for future development to improve clarity, fix bugs, and manage save compatibility breaks efficiently.

**Need more detail on any referenced file or proposed change? Just ask!**