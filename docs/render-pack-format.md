# Render Pack Format

The Render Pack is the handoff between the director (Muse / the studio) and the video generator. It is a single Markdown file, exported from the Assembly tab, designed so that rendering is mechanical: upload, paste, set duration, render. All directing decisions are already made.

## File structure

```
# Render Pack — <Project Title> · Episode <N>: "<Episode Title>"

## Global settings
## Render order
## Subtitle timeline
## Per-shot sections (S1…Sn)
## Drift checklist
## Assembly notes
```

### Global settings

- Aspect ratio (16:9), style line, palette, episode bans (negative prompt base).
- Voice slots: V1, V2… assigned by first-speaking order, with a one-line voice description each. Inner voice / narration uses the virtual narrator (lips closed).
- Sound base: continuous ambience + score behavior (duck under dialogue, never stop; no per-shot fade restarts).

### Render order

Hero shot first (validates face lock and settings at maximum difficulty), then face/cliffhanger shots, then dialogue coverage, then inserts. The pack states the order explicitly with a one-line reason per step.

### Subtitle timeline

Cumulative timecodes from shot durations:

| Shot | Duration | Timecode | Subtitle |
|---|---|---|---|
| S1 | 5s | 0:00–0:05 | … |

Total runtime is stated. If a shot's duration was adjusted for pacing (e.g., a 3s hook raised to 5s because its voiceover needs 4.5s), the timeline uses the adjusted value and the pack notes why.

## Per-shot section

Each shot exports:

| Field | Content |
|---|---|
| Heading | `## S<n> — <beat title> (<duration>s)` (+ ⭐ on the hero shot) |
| First frame | File to upload as the start frame |
| Last frame | File to upload as the end frame (FL2VA) |
| References | **Filtered list**: only this shot's subjects. Off-screen references are explicitly listed as DO NOT UPLOAD, with the reason (they summon their subject into frame). |
| Camera | Size, angle, side, movement |
| Continuity locks | The states that must hold (e.g., "monument split open; Lin Feng still kneeling — he does NOT grip the sword yet, that is S7") |
| Copy-paste prompt | One English prompt block, ready to paste: mode line, start-state description, beats, dialogue with speaker lock, boundary sentences ("Keep him kneeling — do not stand him up"), positive closing sentence |
| H3 fields | `integrated_multimodal_description` (timed beats), `overall_soundscape`, `non_diegetic_music` — for generators with structured fields |
| Last-frame description | The end-state in words (fallback if the generator lacks FL2VA) |

### FL2VA workflow

1. Upload the first frame as start frame, the last frame as end frame.
2. Paste the copy-paste prompt (or fill the H3 fields).
3. Set duration and aspect ratio from the heading.
4. Render. The generator interpolates between two locked states — check the middle for drift, the ends are pinned.
5. If the generator has no end-frame support, render I2VA from the first frame and judge the ending against the last-frame description.

### Dialogue in prompts

Dialogue appears in the prompt exactly once, attributed: `Lin Feng says, calm and cold: "…"` or `Lin Feng (inner voice, lips closed): "…"`. Voice slots (V1/V2) are named in Global settings so multi-voice generators can bind them consistently across shots.

## Drift checklist

Run before batching, and on every returned clip:

- [ ] Face unchanged vs. bible sheet (structure, hair, accessories)
- [ ] Outfit unchanged (colors, cut, damage state per continuity)
- [ ] Adult proportions held (no chibi/dwarf drift mid-motion)
- [ ] Hands: five fingers, grips believable
- [ ] Axis: screen-left/right and eyelines match the contract
- [ ] Lighting: main-light direction and color temperature held
- [ ] State chains correct (monument, token, sword presence per shot)
- [ ] No leaked off-screen characters
- [ ] No text/watermark artifacts
- [ ] End-state matches the last frame; dialogue spoken once, by the right voice

A failed item = re-render that shot with the corrected prompt. Do not batch past a drifting hero shot.

## Assembly notes

- **Order:** clips assemble S1→Sn per the subtitle timeline; attach each approved clip back to its shot in the studio.
- **Sound:** one continuous ambience bed + score across the episode; duck under dialogue, never stop, no per-shot fades. Effects from each shot's `overall_soundscape` layer on top.
- **Subtitles:** burn or sidecar from the timeline table; inner voice styled distinctly from spoken dialogue.
- **Cover/title card:** hero shot's key frame + episode title; the final shot's last frame is held for the "To be continued" card when the episode ends on a cliffhanger.
- **Final continuity pass:** watch the assembled episode once, checking only state chains (monument, props, outfit damage escalation) and axis — the two things per-shot QA cannot see.
