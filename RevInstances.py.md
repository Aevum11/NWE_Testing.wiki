# File: Assets/Python/Revolution/RevInstances.py  
Commit: ab2022fee24c7f5e89e4d07d85076a682a69d413  
Source: [RevInstances.py](https://github.com/caveman2cosmos/Caveman2Cosmos/blob/ab2022fee24c7f5e89e4d07d85076a682a69d413/Assets/Python/Revolution/RevInstances.py)

> Purpose: Centralized global “registry” (singleton holder) for runtime instances of major Revolution-related gameplay subsystems in the Caveman2Cosmos (C2C) mod (originally from the Revolution Mod component by jdog5000).  
> Effect: Provides a shared namespace so disparate UI screens, advisors, and event systems can safely access long‑lived controller objects without passing them through every call stack.

---

## 1. Full File Listing (Annotated)

```python
# Holds instances of classes for Revolution mod
#
# by jdog5000
# Version 0.2

bIsInitialized = False

RevolutionInst = None
BarbarianCivInst = None
AIAutoPlayInst = None
ChangePlayerInst = None
```

### Line‑by‑Line / Element Breakdown

| Line(s) | Element | Description | In-Game Effect |
|---------|---------|-------------|----------------|
| 1 | Comment header | Declares the module’s role: a container for instantiated Revolution subsystem classes. | Communicates intent to modders; no runtime impact. |
| 2–4 | Attribution & version | Historical metadata from original Revolution mod. | None directly; helps maintainers track lineage. |
| 6 | `bIsInitialized = False` | A module-level boolean flag marking whether the Revolution subsystem suite has been created for the current game session/context. | Prevents double-initialization; ensures proper teardown/re-init on game load/reload, option toggling, or forced resets. |
| 8 | `RevolutionInst = None` | Placeholder for the main Revolution controller (likely class `Revolution.Revolution`). | Gate for all revolution index calculations, civil instability events, secession triggers, etc. Other code checks for `None` before using. |
| 9 | `BarbarianCivInst = None` | Placeholder for BarbarianCiv system (dynamic spawning or elevation of barbarian civs into full players). | Enables/coordinates mechanics if the corresponding game option is active. |
| 10 | `AIAutoPlayInst = None` | Placeholder for an automation controller letting AI temporarily control the player (useful for observation or debugging). | Exposed through hotkeys/UI; if not instantiated those features silently disable. |
| 11 | `ChangePlayerInst = None` | Placeholder for logic allowing swapping control between civilizations during a running game. | Supports gameplay/debug features like taking over a different civ. |

No imports appear in this file. Therefore:  
Imports in this module: (none)  
All referenced names here are defined purely as globals; the real logic resides in other modules (e.g., `Revolution.py`, `BarbarianCiv.py`, `AIAutoPlay.py`, `ChangePlayer.py`, and an initializer such as `RevolutionInit.py`).

---

## 2. Lifecycle & Initialization Flow

### Primary Initialization (Observed via `RevolutionInit.onGameLoad`)
From the retrieved snippet in `Assets/Python/Revolution/RevolutionInit.py`:

```python
bDoUnInit = bForceReinit or RevInstances.bIsInitialized
bDoInit   = bDoUnInit or not RevInstances.bIsInitialized
...
if bDoUnInit:
    # Safely remove handlers and reset globals to None
    ...
    RevInstances.bIsInitialized = False

if bDoInit:
    RevInstances.bIsInitialized = True
    if RevOpt.isAIAutoPlayEnable():
        RevInstances.AIAutoPlayInst = AIAutoPlay.AIAutoPlay(self.customEM, RevOpt)
    if GAME.isOption(GameOptionTypes.GAMEOPTION_BARBARIAN_CIV):
        RevInstances.BarbarianCivInst = BarbarianCiv.BarbarianCiv(self.customEM, RevOpt)
    if RevOpt.isChangePlayerEnable():
        RevInstances.ChangePlayerInst = ChangePlayer.ChangePlayer(self.customEM, RevOpt)
    if GAME.isOption(GameOptionTypes.GAMEOPTION_UNSUPPORTED_REVOLUTION):
        RevEvents.init(self.customEM, RevOpt)
        RevInstances.RevolutionInst = Revolution.Revolution(self.customEM, RevOpt)
```

### Key Observations

| Concept | Role | Why It Matters |
|---------|------|----------------|
| Two-phase logic (`bDoUnInit` then `bDoInit`) | Ensures safe teardown before re-instantiating subsystems (e.g., on reload). | Prevents duplicate event handlers, memory leaks, or stale references. |
| Conditional instantiation | Each subsystem only created if game options / mod options permit. | Supports modular enabling/disabling without code modifications elsewhere. |
| Event handler removal (`removeEventHandlers()`) | Called before clearing references. | Avoids dangling callbacks into deallocated logic objects. |
| `RevEvents.init(...)` before `Revolution.Revolution(...)` | Ordering dependency: Revolution needs RevEvents to already be servicing certain events (comment explicitly notes BeginPlayerTurn precedence). | Enforces correct event sequence for consistent revolution index evolution. |
| UI refreshing with `CyInterface().setDirty(...)` | Forces redraw of UI panels after subsystem activation. | Ensures newly available Revolution/Barbarian/AutoPlay displays appear immediately. |

---

## 3. Usage Sites (From Retrieved Context)

### 3.1 City Screen Integration (`CvMainInterface.py`)
Snippet shows defensive usage:
```python
if self.GO_REVOLUTION and not RevInstances.RevolutionInst is None:
    RevInstances.RevolutionInst.updateLocalRevIndices(...)
    ...
    if CyCity.getRevolutionIndex() >= RevInstances.RevolutionInst.alwaysViolentThreshold:
        ...
```

Mechanics inferred:
- `RevolutionInst` exposes:
  - `updateLocalRevIndices(turn, player, subCityList=[city], bIsRevWatch=True)`
  - Threshold attributes: `revInstigatorThreshold`, `alwaysViolentThreshold`, `revReadyFrac`, `showTrend`.
- Provides dynamic stability/revolt risk bars and colored text indicators (danger, warning, safe).
- The UI gracefully skips rendering if the instance is `None`.

### 3.2 Advisor Screen (`RevolutionWatchAdvisor.py`)
Snippet:
```python
revText = "xxx" + RevInstances.RevolutionInst.updateCivStability(turn, player, True, True)
...
revText = RevInstances.RevolutionInst.updateLocalRevIndices(turn, player, [city], True)
revText += "xxx" + RevInstances.RevolutionInst.updateCivStability(turn, player, True, True)
```

Mechanics inferred:
- `updateCivStability` returns multiline diagnostic text (stability factors, maybe categories like economy / military / civics / culture).
- Placeholder `"xxx"` is used to splice UI sections (then replaced with line breaks).
- Suggests RevolutionInst centralizes both:  
  1. Per-city revolution pressure computations.  
  2. Civilization-wide stability summary.

---

## 4. Design Pattern Employed

| Pattern Aspect | Implementation |
|----------------|----------------|
| Global Singleton Registry | File defines one slot per subsystem. |
| Lazy/Conditional Activation | Objects are only created if options allow. |
| Central Reset Point | `onGameLoad` orchestrates teardown & rebuild. |
| Defensive Access | UI and logic always check `is None` before use. |
| Externalized Thresholds | Public attributes (e.g., `alwaysViolentThreshold`) allow UI to read without recalculating logic. |

Advantages:
- Reduces import cycles (modules can import `RevInstances` without needing to instantiate anything).
- Simplifies conditional feature availability (unset = feature off).
- Decouples UI from construction logic.

Risks / Trade-offs:
- Global state can complicate multi-session testing (must ensure re-init code always runs).
- Mutation ordering must remain consistent (e.g., Revolution needs RevEvents first).
- If any code caches a reference before re-init, stale references could exist (mitigated by consistent pattern of direct access through `RevInstances`).

---

## 5. Gameplay Impact Summary

| Subsystem Holder | Gameplay Feature (High-Level) | Example Impact |
|------------------|-------------------------------|----------------|
| `RevolutionInst` | City/civ instability, potential uprisings, secessions, revolt risk UI overlays. | A high revolution index triggers city disorder, breakaway states, or splinter civ emergence. |
| `BarbarianCivInst` | Transforms barbarian entities into emergent civilizations; manages barbarian progression. | Dynamic mid-game civ appearance, altering balance, opening diplomacy. |
| `AIAutoPlayInst` | Temporarily lets AI control player; often used for simulation or skipping turns. | Enables observers or automated test runs. |
| `ChangePlayerInst` | Switches player control between civilizations during an active game. | Lets players take over an AI civ or abandon one—useful for storytelling or debugging. |
| `bIsInitialized` | Guards state integrity of above | Prevents duplicate event subscriptions that could double-fire effects. |

---

## 6. Event & UI Integration (Conceptual Flow)

1. Game load or new game started.
2. Initialization routine:
   - Clears previous instances if already initialized.
   - Checks mod/game options (e.g., `GAMEOPTION_BARBARIAN_CIV`, an internal Revolution enable flag).
   - Instantiates eligible subsystem classes, each of which:
     - Registers event handlers (turn start, city growth, civic changes, war declarations, etc.).
     - Loads config via `RevOpt` (settings object).
3. During gameplay:
   - Event handlers update internal stability/revolution metrics.
   - UI queries `RevInstances.RevolutionInst` for:
     - Current revolution indices.
     - Stability breakdown text.
     - Thresholds to color-code status bars.
4. Advisor windows and city hover panels reflect evolving risk in near-real time.
5. Re-init may occur on:
   - Reloaded saves.
   - Option toggles (forced).
   - Possibly scenario transitions.

---

## 7. Inter-Module Contract (Inferred Interfaces)

| Attribute / Method (on instances) | Observed Call Site | Purpose |
|----------------------------------|--------------------|---------|
| `removeEventHandlers()` | Called during teardown for each instance if not `None` | Unhook Python event listeners registered earlier. |
| `updateLocalRevIndices(turn, player, subCityList, bIsRevWatch=True)` | City screen & advisor | Refresh and/or return textual or state data about per-city revolution pressure. |
| `updateCivStability(turn, player, outputText=True, detailed=True)` | Advisor | Return multiline representation of national stability factors. |
| `revInstigatorThreshold` | City screen threshold logic | Upper bound danger threshold beyond which severe revolt events may trigger. |
| `alwaysViolentThreshold` | City screen | Possibly threshold beyond which only violent (non-peaceful) outcomes remain. |
| `revReadyFrac` | City screen fractional comparison | A fraction of instigator threshold used for "warning" state. |
| `showTrend` | City screen trend filtering | Controls minimal magnitude for displaying directional index change bars. |

(Concrete definitions are in other modules—this list is strictly what is externally depended upon.)

---

## 8. Defensive / Robustness Patterns

| Mechanism | Benefit |
|-----------|---------|
| `if not RevInstances.RevolutionInst is None:` | Prevents attribute errors when feature disabled. |
| Resetting to `None` before re-instantiating | Ensures outdated objects cannot be accidentally reused. |
| Threshold constants stored on instance | Avoids re-import or duplication; central authority for tuning. |
| UI sets interface bits dirty after initialization | Prevents stale UI where new Revolution widgets wouldn’t display. |

---

## 9. Extensibility Guidance

If adding a new subsystem (e.g., `DynamicLoyaltyInst`):
1. Add a `DynamicLoyaltyInst = None` line in `RevInstances.py`.
2. In the initializer (`RevolutionInit.py`):
   - On uninit: if instance not `None`, call its `removeEventHandlers()` and set to `None`.
   - On init: check enabling condition (game option or RevOpt flag) then instantiate.
3. Ensure UI or advisors check `is None` before use.
4. Expose thresholds & read-only properties needed by UI as public attributes.

---

## 10. Potential Edge Cases

| Edge Case | Outcome | Mitigation Present? |
|-----------|---------|---------------------|
| UI queries before initialization | `None` guards prevent crashes; features simply absent. | Yes (defensive checks). |
| Double initialization without teardown | Would create duplicate event bindings (double firing). | Avoided by `bIsInitialized` logic. |
| Partial failure during instantiation of one component | Others may still initialize; no aggregated error handling shown. | Not explicitly mitigated; try/except could be added if instability occurs. |
| Save loaded with changed mod options | Forced re-init path (`bForceReinit`) handles refreshing feature set. | Yes in design. |

---

## 11. Performance Considerations

- The registry pattern itself is negligible overhead.
- Centralized access avoids repeated `import` cost or recreation.
- Per-turn or per-city computations originate in the managed instances; this file ensures they are only created once.
- UI invokes `updateLocalRevIndices` selectively (city screen open / advisor open), minimizing unnecessary recalculation.

---

## 12. Security / Stability Perspective

While “security” is minimal concern in a closed Civ IV mod context:
- Global mutable state is clear and controlled.
- Instance replacement is orderly (teardown first).
- No dynamic `exec` / reflection here.
- Reliance on external modules means integrity depends on them not mutating `RevInstances` unexpectedly (a modding convention likely followed).

---

## 13. Saving & Persistence (Inferred)

Civilization IV’s Python layer typically:
- Does not persist Python object instances directly across save/load.
- Reconstructs them on game load (`onGameLoad`) with state re-derived from:
  - Game core DLL exposures (city properties, player statuses).
  - Stored values in script data (if those subsystems use it).
Thus `RevInstances` acts as a transient runtime hub, *not* a serialization object. Any state requiring persistence must be handled inside each subsystem via game-available storage (e.g., city script data or global script data fields).

---

## 14. Relationship to Identified Game Options / Flags

| Option / Flag (Observed) | Tied Instance | Meaning (Inferred) |
|--------------------------|---------------|--------------------|
| `GAMEOPTION_BARBARIAN_CIV` | `BarbarianCivInst` | Enables dynamic civilization emergence from barbarians. |
| `GAMEOPTION_UNSUPPORTED_REVOLUTION` | `RevolutionInst` | Enables Revolution system (label suggests potential compatibility caveats, historically used in modular packs). |
| `RevOpt.isAIAutoPlayEnable()` | `AIAutoPlayInst` | Config (RevOpt) toggle for spectator/automation mode. |
| `RevOpt.isChangePlayerEnable()` | `ChangePlayerInst` | Config toggle for mid-game player switching. |
| `RevOpt.getRevMaxCivs()`, `RevOpt.getBarbCivMaxCivs()` | Referenced when showing active popup (not in this file but in initializer). | Influences capacity & UI context. |

---

## 15. How Other Modules Depend on This File

| Module (from retrieved snippets) | Dependency Style | Purpose |
|----------------------------------|------------------|---------|
| `RevolutionInit.py` | Writes & resets globals | Lifecycle management. |
| `CvMainInterface.py` | Reads `RevolutionInst` & its attributes/methods | City screen revolution UI instrumentation. |
| `RevolutionWatchAdvisor.py` | Reads `RevolutionInst` for textual diagnostics | Advisor panel for revolution/stability watch. |
| (Likely more: `BarbarianCiv.py`, `Revolution.py`, `ChangePlayer.py`, `AIAutoPlay.py`, `RevEvents.py`, `RevOpt.py`, `RevUtils.py`) | Either imported or referenced indirectly | Provide definitions & utilities underlying each instance. |

---

## 16. Missing Broader Cross-References

Only a subset of repository usages was examined in the provided context. There are likely additional references (e.g., hotkey handlers, popup managers, event dispatchers, logging utilities) that:
- Import `RevInstances`
- Safely test each instance before use
- Possibly add debugging, configuration screens, or game save integrations

To explore further manually you could use GitHub’s code search for each symbol (examples):
- `RevolutionInst`
- `BarbarianCivInst`
- `AIAutoPlayInst`
- `ChangePlayerInst`
- `bIsInitialized`

(Results shown to you earlier are partial; additional occurrences may exist.)

---

## 17. Practical Modding Tips

| Task | Suggested Approach |
|------|--------------------|
| Add a new Revolution sub-feature | Mirror the pattern: global `XyzFeatureInst = None`, guarded initialization, `removeEventHandlers` method. |
| Temporarily disable Revolution without removing code | Skip setting `RevolutionInst` (e.g., condition off) — UI will silently hide related info. |
| Debug initialization order issues | Add logging before and after each instantiation in `RevolutionInit.py`; watch `bIsInitialized` transitions. |
| Prevent accidental early access | Keep all consumer code using `if RevInstances.RevolutionInst:` style guard clauses. |

---

## 18. Summary

`RevInstances.py` is intentionally minimal yet foundational: it establishes a canonical, globally accessible state registry for Revolution-derived systems in Caveman2Cosmos. Its existence decouples subsystem creation (in an initialization controller) from subsystem consumption (in UI panels, advisors, and event-driven logic). This design reduces coupling, supports optional feature toggles, and enforces reliable teardown/rebuild cycles—critical in a long-running, complex mod where players may load saves, toggle options, and rely on dynamically evolving simulation layers such as instability, emergent civilizations, and automation.

