# Example — Heavenly Sword: The Banished Disciple

**Format:** Landscape 16:9 · Guoman 3D donghua （国漫3D) · xianxia underdog-reversal short drama
**Episode 1:** "Three Years Humiliated, One Slash Splits the Clouds" · 8 shots · ~73 seconds

**Logline:** Lin Feng, a disciple humiliated and expelled by his sect, is the sole heir chosen by the Heavenly Sword missing for a hundred years. On the day of his expulsion, the sword chooses him in front of everyone.

This is the seed project inside the studio's `index.html` — open the app to see every field below as live, editable data.

## Bible summary

### Lin Feng （林锋）, 22 — protagonist

- **Identity:** lowest disciple of Cloud Peak Sect, framed for stealing the Sword Scripture; secret heir of the Heavenly Sword.
- **Face/hair:** sharp handsome face, calm determined dark eyes; black hair in a high ponytail with a plain silver hairpin.
- **Build:** tall and slender, ~7.5 heads tall, long legs.
- **Outfit:** worn white-and-blue disciple robe, one torn sleeve. **Anchor:** the plain silver hairpin + torn sleeve.
- **Facial baseline:** calm, lips closed, level gaze.

### Su Wan'er （苏婉儿）, early 20s — senior sister, his only defender

- **Face/hair:** mature elegant face, refined bone structure, natural almond eyes (never doll-like); long black hair half-up with a jade-green hairpin; long graceful neck, head small relative to body.
- **Build:** ~8 heads tall, long legs.
- **Outfit:** flowing light green-and-white hanfu, high waistline; jade pendant. **Anchor:** jade-green hairpin.

### Elder Zhao （赵长老）, 60 — antagonist

- **Face/hair:** stern old face, cold contemptuous eyes; grey-streaked black hair in a high ponytail with a small purple topknot cap and hairpin; long grey beard.
- **Outfit:** deep purple elder robe with gold embroidery; black folding fan. **Anchor:** purple topknot cap + black fan.

Differentiation check: every pair differs in ≥3 dimensions (age stage, hair, outfit color, build, prop) with distinct silhouettes and anchors — Lin (white-blue, silver pin), Su (green-white, jade pin, flowing skirt), Zhao (purple-gold, beard, fan).

### Scenes

- **Cloud Peak Sect Gate · Ext** — giant stone staircase piercing a sea of clouds at dawn; a colossal stone monument **shaped like an upright sword** (30 m) at the top; bronze bell by the gate. **Main light:** golden sunrise from the right, hard-soft, shadows fall lower-left. **Ambience:** mountain wind, distant bells. **Forbidden:** modern buildings, vehicles, power lines.
- **Elders' Hall · Int** — dark wood interior, red pillars, candlelight, stone throne. **Main light:** warm candlelight.

## Episode locks (injected verbatim into every prompt)

- **Lighting tone:** warm golden dawn, soft contrast (exterior); warm candlelight (interior).
- **Palette:** teal, white, gold.
- **Axis:** Lin Feng always screen-left facing right when confronting Elder Zhao (screen-right).
- **Sound base:** continuous mountain wind + distant bells; soft erhu that never stops, ducking under dialogue.
- **Bans:** face changes, outfit changes, text/watermark, extra fingers, flat 2D anime style, chibi/dwarf proportions, Heavenly Sword visible before S5, monument cracked before S5.

### Continuity chains

- **Monument:** intact and dormant (S1–S4) → cracks with golden veins (S5) → split open (S6–S8).
- **Disciple token:** a single round carved wooden disc — intact when thrown (S2) → cracks at the end of S2 → cracked on the stone (S3–S5).
- **Heavenly Sword:** sealed in the monument → hovering free (S6) → gripped by Lin Feng (S7) → slashes the cloud sea (S8).
- **Robe damage:** torn sleeve throughout; heavier shredding from S7 reads as damage from the S6 energy burst.

## Shot list

| # | Dur | Camera | Action (end-state in bold) | Dialogue |
|---|---|---|---|---|
| S1 | 5s | EWS, high aerial, rear-¾ left, drone push-in | Sea of clouds swallows the giant staircase; Lin Feng kneels alone, tiny, on the lowest step. **He stays kneeling, head bowed, monument intact above.** | Lin Feng (inner voice): "Three years I knelt here. Today, I stand." |
| S2 | 8s | MS, low angle, front-¾ right, slow dolly-in | Elder Zhao hurls the disciple token down the steps; it bounces toward Lin Feng. **The token cracks against the step at shot end.** | Elder Zhao: "Lin Feng! From today, you are no longer a disciple of Cloud Peak!" |
| S3 | 8s | CU, eye-level, front-¾ left, static | Lin Feng's bowed face; the cracked token lies before him. **His hand clenches until the knuckles whiten.** | Lin Feng: "Fine. But this three-year debt… I will collect it." |
| S4 | 10s | MS two-shot, eye-level, side left, pan left | Su Wan'er runs down the stairs and stops at Lin Feng's side, facing the elder. **She is cut off mid-reveal.** | Su Wan'er: "Elder, he's innocent! The one who stole the Sword Scripture is—" |
| S5 | 8s | CU, eye-level, front-¾ left, whip pan | Whip pan from Lin/Su to the monument: golden veins crack across the stone, debris falls. **Light bursts through the widest crack; the sword is not out yet.** | — (gasps; bells) |
| S6 ⭐ | 12s | WS, low angle, rear-¾ left, crane up | The Heavenly Sword bursts from the splitting monument, turns point-down, and hovers before the kneeling Lin Feng, its beam splitting the clouds. **He remains kneeling, face raised — he does not grip it yet.** | Lin Feng (inner voice): "A hundred years this sword waited. So it was… waiting for me." |
| S7 | 12s | MS→CU, front-¾ left, slow 30° orbit | Lin Feng rises, right hand closing on the hilt; golden light runs up the blade; his eyes open glowing gold, gaze locked right. **Close-up holds on the golden eyes, sword low and steady.** | Lin Feng: "Elder Zhao. Now — who should kneel?" |
| S8 | 10s | EWS, high angle, rear-¾ left, pull-back | One slash splits the cloud sea along a golden channel; on the right peak, a mysterious cloaked figure watches. **The frame holds for the Ep. 2 card.** | Lin Feng: "This debt starts today." |

Total: 73s (target 75s). Pacing note: S1 was raised from a 3s hook to 5s because its voiceover needs ≈4.5s (10 words ÷ 2.5 + 1s) — the pacing engine flags 3s as `cramp`.

## Render order

1. **S6 first (hero test)** — validates face lock, monument state, and generator settings at maximum difficulty.
2. **S1, S7, S8** — face and cliffhanger shots; check S7's golden eyes don't change the face, S8's monument stays split.
3. **S2–S5** — dialogue coverage and the monument crack; S5 uploads **no character references** (monument only, or someone gets summoned into frame).

All shots render FL2VA (first + last frame). Consistency audit: 8/8 shots score 100 after fixing S2's token-crack change line, S5's whip-pan blocking/eyelines, and removing a monument-state phrase from the scene lock (state belongs in per-shot continuity, not the scene card).

**Next episode hook:** Ep. 2 — "The Stolen Sword Scripture": who framed Lin Feng, and who was watching from the right peak?
