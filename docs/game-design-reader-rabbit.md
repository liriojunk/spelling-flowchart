# Reader Rabbit — Code Pull & Game-Design Integration
### Source: ChristopherRoelle/ReaderRabbitToddler (Unity modernization port of Reader Rabbit Toddler, 1997)

## 1. What was pulled

Cloned to `github__ChristopherRoelle__ReaderRabbitToddler` for reference.
12 C# scripts (~859 lines), Unity 2D, tilemap-based main menu, recreated art/audio.

| Script | Lines | What it does |
|---|---|---|
| `Player.cs` | 335 | Cursor-as-character: mouse-driven avatar, click detection, **wait-stars** patience indicator (animated stars play while the game loads/responds, with pitch-rising audio) |
| `RRSystem.cs` | 72 | Singleton game-state manager (menu-open flags, safe quit) |
| `MenuController.cs` / `ExitMenuController.cs` | 77+85 | Open/close menu flow guarded by `AreAllMenusClosed()` |
| `IInteractableObject.cs` | 12 | Interface: `UseWaitStars`, `IsClickable`, `DoAction()` |
| `LevelDoor.cs` | 28 | Clickable door that loads the next level (progression gateway) |
| `POP.cs` | 61 | Mascot companion ("Pop") with delayed **speech bubble** on hover |
| `POPEyes.cs` | 69 | Mascot blinks at randomized 3–5s intervals — makes the character feel alive |
| `ExitStar.cs`, `CustomRaycastTargetMask.cs`, `OverlayClickHandler.cs` | 96 | Exit star, click-masking for irregular sprite shapes |

## 2. Copyright reality check

- Reader Rabbit is proprietary IP (The Learning Company → Mattel → HMH). This repo has **no license file**, so the code is all-rights-reserved by default and the characters/art/audio remain HMH property.
- **Usable:** the interaction *patterns* and architecture (mechanics are not copyrightable).
- **Not usable:** Reader Rabbit name, mascot, art, audio, or this code verbatim in a shipped product. Build original equivalents.

## 3. Mechanics worth stealing (as patterns), mapped to the engine

| Reader Rabbit pattern | Engine integration | Where |
|---|---|---|
| **Cursor-as-character + wait stars** (patience feedback while waiting) | While audio pronounces the word syllable-by-syllable or a lesson loads, an animated companion plays — never silence or a frozen screen. Critical for G0b learners who cannot read prompts. | W1 HEAR, G0b |
| **Mascot companion with speech bubble on hover** | The engine's guide character delivers hints in the child's own voice: hovering a trap zone makes the mascot whisper the decoder question ("Can you hear every vowel?"). Blink/alive animation keeps attention without distraction. | W2/W3 hints, trap-zone hover |
| **IInteractableObject pattern** (`UseWaitStars`, `IsClickable`, `DoAction`) | Uniform interaction contract for every element in the Word Matrix builder: tiles, interrogation buttons, hint mascots. Cleanly separates *can interact* from *what happens*. | W3–W5 UI |
| **LevelDoor progression** (physical doors between levels) | Mastery gates (MGATE, GATE1) become literal doors that unlock — a visual, non-textual gate children understand before they can read. | GATE1, MGATE, badge flow |
| **Tilemap world menu** (walk a map, click buildings) | Learning Hub becomes a map: one building per Pillar/Module (M1–M7), each with its LevelDoor. Progress is visible geography, not a menu list. | HUB, MODULES |
| **Delayed speech bubble (0.25s)** | Anti-accidental-click guard for young children: actions require a short intentional hover — also used to pace the interrogation questions. | W2, all G0b interactions |
| **Cause-and-effect first (Toddler edition design)** | For the ground-up start: G0b interactions reward ANY correct touch/sound-match with instant animation+audio before any letter production is required — confidence before production. | G0b, P1 |

## 4. What the franchise teaches about spelling content

The Toddler edition contains **no spelling** — it is pure cause-and-effect. The spelling/
phonics content in the franchise lives in *Reader Rabbit: Learn to Read with Phonics* and
the grade-level titles (Preschool → 2nd Grade), which follow the same shell pattern:
mini-games inside a navigable world, mascot guidance, and star/door progression.
Those titles are also proprietary; the mechanics above are the transferable part.

## 5. Recommended engine game layer (original implementation)

1. **Guide character** (original mascot, e.g., a spelling bee — on-theme): blinks, hovers,
   whispers decoder questions in speech bubbles; celebratory on badges.
2. **Wait-stars equivalent**: "thinking stars" during audio playback and SRS reviews.
3. **Map-based Learning Hub**: Pillars and Modules as locations; mastery gates as doors.
4. **Interaction contract**: `Interactable { canInteract, requiresIntentionalHover, act() }`
   mirroring IInteractableObject, with the 0.25s intentional-hover rule for young learners.
5. **Cause-and-effect onboarding in G0b**: sound-match taps before letter production.
