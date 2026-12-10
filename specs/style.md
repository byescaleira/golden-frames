# golden-frames style

The house default: a cinematic, affectionate and calm vlog, made to be watched in silence and with attention. The starting point is the `styles/golden-frames.json` profile. Profiles extracted from reference videos (`tools/reference_profile.py`) adjust these numbers.

## Narrative
- **Opening (0 to ~11 s):** 4 to 5 slow scenes, with a 5% push-in. Start with a symbolic shot (shadows, hands, landscape) with the title over it, then smiling faces.
- **Middle:** the journey in more or less chronological order, alternating people and places. Never two landscapes in a row without people.
- **Closing:** the most affectionate moment (selfie of the two, a hug with the face visible) lasts longer and gets the final title.

## Rhythm
| Part of the music | Scene length | Cut |
|---|---|---|
| Introduction / solo piano | 2.5 to 3.5 s | start of a phrase |
| Development | 1.8 to 2.6 s | start or middle of a phrase |
| End of the piece | 2 s or more, the last one 2 s or more | phrase, with fade |

## Framing
- **Format:** square 1:1. Delivery at 1080 (Instagram) and master at 2160.
- **Crop:** `cx` centers the faces. `zoom` from 1.2 to 2.2 with `cy` of ~0.4 tightens to waist up.
- **Movement:** push-in only in the opening. In the rest, the clip's own movement.

## Color: "warm cinema"
1. **Per-scene normalization** (`tools/grade_build.py`):
   - Black point at p1 × 0.85 (maximum 0.16), which removes the LOG haze.
   - White point at p99.
   - Median: 0.46 by day, 0.30 at night.
   - Partial gray-world white balance: 55% by day, 35% at night, to keep the warmth of the lights.
   - Saturation brought to 0.40 by day and 0.34 at night.
2. **Common look, applied to all scenes:**
   - Soft S curve, with washed blacks (0.035) and highlights that roll off to 0.955.
   - Teal shadows and warm highlights.
   - Blues pulled toward teal, greens more discreet and skin preserved.
   - Warm halation: blurred glow of the lights blended in *screen* mode, at 22% strength.
   - Soft vignette and fine grain.
3. **Manual adjustment:** `exp` on the scene (< 1 brightens) when a face is dark against the sky or at night.

## Typography
- **Opening:** large number in Bodoni, a thin line and a word in uppercase Gill Sans, with wide tracking (~0.75 em).
- **Closing:** small line in uppercase Gill Sans, with the phrase in italic Garamond underneath, in the lower third.
- **Color and animation:** white at ~92%, with a diffuse shadow behind (blur 12, 80%). Enters with a 1 s fade and slowly rises 10 px.
- **Duration:** the opening title stays inside the first scene and never spills into the second.
