# Director Protocol

The complete directing specification used by Muse Video Director Studio. The protocol exists for one reason: **AI generators drift, directors don't.** Every rule below removes a degree of freedom that would otherwise let a face, an outfit, a prop, or a camera axis change between shots.

## 1. The shot contract

Every shot is a contract with fixed fields. A shot that cannot fill every field is not ready to generate.

| Field | Rule |
|---|---|
| `scene` | Exact scene name from the bible, matching 1:1. No time suffixes — one location is one card; time of day lives in continuity. |
| `characters` | **Only subjects visible in frame.** Writing an off-screen subject into a shot can summon them into the image. Each entry carries `position` (screen-left / center / screen-right + blocking) and `eyeline`. |
| `action` | Filmable physical facts only — things a camera can see. The **final sentence is the completed end-state** of the shot ("…the token cracks against the step."). |
| `dialogue` | `Name: line`. Inner voice is marked `(inner voice)`; third-party narration is `Narrator:`. One speaker per line. |
| `camera` | Three mandatory parts: **shot size** (EWS/WS/MS/CU…), **camera side** — front, front-¾, side, rear-¾, or back, with left/right — and **movement** (static, push-in, crane up, orbit…). |
| `duration` | Seconds, validated by the duration engine (§7). Final shots run 4–15s. |
| `continuity` | Snapshot lines, see §2. |
| `change` | State transitions, see §2. |
| `firstFramePrompt` / `lastFramePrompt` | English image prompts for the FL2VA frame pair (§5). |
| `videoPrompt` | English motion prompt for the video stage (§6). |
| `negativePrompt` | Episode bans + shot-specific exclusions. |
| `subtitle` | The exact on-screen subtitle text for the shot. |

## 2. Continuity snapshots and change discipline

Continuity is written as snapshot lines, one per subject-dimension:

```
Lin Feng·outfit: worn white-and-blue robe, left sleeve torn
Lin Feng·position: kneeling screen-left, facing the monument
Monument·state: intact, dormant
Time·state: dawn, sun just risen
```

Rules:

1. **Only in-frame subjects get lines.** A snapshot line for someone off-screen invites the generator to draw them.
2. **Two dimensions are mandatory in every shot:** `Time·state` (time of day / light state) and blocking (`·position`, including facing direction). If a vehicle or mount exists, its orientation is a separate dimension from the rider's.
3. **Props need an established prior state.** A token cannot "crack" in shot 3 unless its intact state was established in shot 2.
4. **`change` is written only at the shot where it happens**, in the form `Subject·dimension: old → new (trigger)`. Never early, never repeated in later shots — later shots simply snapshot the new state.
5. **Every change must be performed in `action`.** If the action doesn't show the token hitting the step, the token doesn't crack.
6. **State chains are auditable.** Reading the snapshots top to bottom must tell a consistent story (monument: intact S1–S4 → cracking S5 → split S6–S8). If a later shot contradicts an earlier snapshot without a change line, it's a bug.

## 3. Verbatim setting injection

Episode constants and scene locks are **written once and injected by program, word for word**, at the head of every shot prompt:

- Episode setting: lighting tone, axis rule (screen direction), sound base, bans.
- Scene main light: direction + nature + color temperature + shadow logic.

The director never re-types these per shot. Re-wording is drift: "golden dawn from the right" becoming "warm morning light" in shot 5 is how lighting continuity dies. The prompt builder prepends the exact strings, so they are identical in all 8 prompts by construction.

**Prompt assembly order (fixed):**

```
[SETTING] lighting tone · axis · sound base · bans
main light (from scene card)
character locks (in-frame characters only, bible order)
per-character position + eyeline
scene lock
color grade / palette
action
camera: size, angle, side, movement
continuity lines
change lines (if any)
screen direction (axis rule)
style
aspect ratio
```

## 4. The bible

### Characters

Fields: name, identity, gender, age stage, build, face structure, hair & accessories, facial hair, outfit, props, main colors, **facial baseline without emotion** (the neutral face the generator should return to), basis.

**Differentiation rule:** any two characters must differ in **at least 3 dimensions** (e.g., hair, outfit color, build, age stage, prop) **plus one recognition anchor** (a unique, nameable feature: "jade-green hairpin", "black folding fan") **plus a different silhouette**. New characters are checked against existing cards before being added. Variants (different outfit, older age) are separate cards named `base-variant`, derived by image edit with "change only this dimension" instructions — never by re-generating from text.

**Proportion rules (non-negotiable):**

- Adult leads are tall and slender: **7.5–8 heads tall**, long legs, head small relative to body.
- Character sheets are **full body, head to toe** — never cropped at the waist.
- Female leads have **mature adult faces** — refined bone structure, natural almond eyes, long neck. Never doll-like, never childlike.
- Every generated image is visually inspected for proportions before presentation. Oversized heads and short legs ("dwarf/chibi drift") are an automatic redo.

### Scenes

Fields: name (`Place · Int/Ext`, no time suffix), authoritative **main light** (direction + nature + color temperature + shadow logic), ambience, an **empty-scene statement** written as pure positive description ("giant stone staircase piercing a sea of clouds, sword-shaped monument, bronze bell"), exact on-screen text verbatim if any, and a **reverse whitelist** of forbidden objects (modern buildings, vehicles, power lines…).

Shot↔scene names must match exactly. If a shot references a scene that has no card, the studio flags it for backfill instead of improvising.

## 5. Reference filtering and generation modes

References are **filtered per shot**: a shot receives only its own subjects' references. Attaching an off-screen character's sheet — or a later shot's key visual — leaks that character (or that state) into the frame. This is the single most common cause of continuity leaks.

The generation mode is auto-detected from what is attached:

| Mode | Inputs | Use |
|---|---|---|
| Ref2VA | Character/scene reference images | Identity-locked generation |
| FL2VA | First frame + last frame | Locks both ends of the shot; generator interpolates |
| I2VA | First frame only | Start-locked, end free |
| L2VA | Last frame only | End-locked (rare; reveals) |
| T2VA | Text only | Establishing shots, no identity risk |

In reference modes, the text prompt carries only an **anchor brief** per character (gender, age stage, build, face structure, hair, outfit, props, main colors) — enough to bind the reference to the right person without double-describing what the image already says. Double description is how text and reference fight, and the reference loses.

**FL2VA is the default for production shots.** A first-frame-only generation drifts at the end of the shot (the kneeling hero stands up early, grabs the sword a shot too soon). The last frame pins the end-state; the generator's job becomes interpolation, not invention.

## 6. Dialogue locking and the H3 video prompt format

**Speaker locking:** dialogue is parsed by `Name:` prefix. Voice slots are numbered by **first-speaking order** (first speaker = V1, second = V2…). Each line is spoken **exactly once**, by its locked voice. Inner voice and narration are delivered by a virtual narrator voice with the character's lips closed, supported by physiological detail (breath, throat movement) instead of lip sync.

**H3 three-field format** — every video prompt is exported as three fields:

- `integrated_multimodal_description` — begins with the mode alignment line (e.g., "FL2VA: interpolate from the provided first frame to the provided last frame"), then the first-second transition out of the first frame, timed beats, camera, and dialogue. It closes with **orientation closure** (person + carrier + camera side restated) and a **boundary sentence** in "keep X — do not become Y" form, followed by a **positive closing sentence** describing the held end-state (positive instructions outperform negative channels).
- `overall_soundscape` — diegetic sound: ambience, effects, physical noises.
- `non_diegetic_music` — score behavior.

**Sound rules:** no per-shot fade restarts; BGM and ambience **duck under dialogue but never stop**; in dialogue-only renders both sound fields are written as `N/A`.

## 7. Duration engine

Durations are computed from content, not guessed:

1. **Content floor** per shot:
   - Dialogue: `words ÷ 2.5 + 1s` pause (English/Indonesian pacing; character-based scripts use `characters ÷ 4.5 + 1s`).
   - Vocal performance (shouting, sobbing, proclamations): **+1.75s**.
   - Compound camera moves (crane + orbit, whip pan + push): **≥6s**.
   - Inner voice/narration: words ÷ 2.5 + 1s, no performance bonus.
2. **Flags:** `set < need` → **cramp** (dialogue will be rushed or cut); `set > need × 1.8` → **thin** (dead air — acceptable for spectacle beats, suspicious elsewhere); otherwise **ok**.
3. **Episode bounds:** total vs target; shot count within **⌈T/15⌉ .. ⌊T/4⌋** for target T. Final shots run 4–15s; at most **2 picture units** (distinct visual ideas) per shot — a third idea means a new shot.
4. **Fragment merging:** a first pass may cut 1–3s fragments; adjacent same-scene fragments merge into 4–15s shots before durations are finalized. If capacity is short, add shots rather than stretching.

## 8. First-frame relay and stale flags

In a chained batch, shot *i*'s first frame is relayed from shot *i−1*'s **last frame**, and shot *i*'s prompt is regenerated from freshly re-read state — so each shot starts exactly where the previous one ended. Rules:

- No previous result → no relay, no regeneration.
- Regeneration failure → the shot is skipped, never silently replaced with stale material.
- **Stale flags:** any edit to a bible card or episode constant marks dependent shot prompts stale (signature-based). Stale prompts must be rebuilt before generation; the studio shows the flag instead of hiding it.
- **Unlimited media versions per shot.** Redos never overwrite history; approval points at a version.
- One shot's failure never stops the batch.

## 9. Visual QA checklist

Every generated frame and returned clip is inspected before approval:

- [ ] Face identical to bible (structure, hair, accessories) — no drift, no "cousin" faces
- [ ] Outfit identical (colors, cut, damage state matches continuity)
- [ ] Adult proportions: 7.5–8 heads, long legs, mature face; no chibi/dwarf drift
- [ ] Hands correct: five fingers, believable grips and fists
- [ ] Axis respected: screen-left/right positions and eyelines match the contract
- [ ] Lighting matches the main light (direction, color temperature, shadow side)
- [ ] Continuity states correct (monument intact/cracked/split, token intact/cracked, sword absent/present)
- [ ] No leaked subjects from off-screen references
- [ ] No text, watermark, or logo artifacts
- [ ] End-state matches the last frame (FL2VA) or the action's final sentence

A failed check means redo with a corrected prompt — not approval with a note. Notes are for judgments (e.g., "robe more shredded after the energy burst reads as plausible damage"); defects are for redos.

## 10. Render order

Render the **hero shot first** — the shot the episode exists for (usually the awakening/reversal). It validates face lock, style, and generator settings at maximum difficulty. Then face-heavy and cliffhanger shots, then dialogue coverage, then inserts. If the hero shot drifts, fix settings before batching anything.
