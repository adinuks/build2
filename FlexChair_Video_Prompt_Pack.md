# Sahaj FlexChair: Photorealistic Video Prompt Pack

Shot-by-shot prompts for an AI video generator (Veo, Runway, Kling, Sora or similar). The shots follow the 66-second animated storyboard (`Sahaj_FlexChair_Family_Story.mp4`), so the finished clips can be cut together in the same order and timing.

**How to use**
1. Generate the **reference stills** first (section 2), one per character plus the chair and the two rooms. Reuse them as image references in every shot. This is the best way to keep faces, clothes and the chair consistent.
2. Paste the **Global style block** (section 1) at the start of every shot prompt, then the shot-specific text.
3. Paste the **Negative prompt** (section 3) wherever the tool has a negative field. Otherwise append it as "Avoid: ...".
4. Generate 2-4 takes per shot and keep the best.
5. Send the clips back and I'll assemble them with the Sahaj captions, step chips, music and end card.

---

## 1. Global style block (prepend to every prompt)

> Photorealistic cinematic film still style, shot on a full-frame cinema camera, 35mm lens, shallow depth of field, natural skin texture, realistic fabric, warm authentic Indian middle-class urban apartment (Bengaluru), 16:9, 24fps, gentle handheld-stabilised movement. Documentary realism, no text or logos on screen.

**Look by phase**
- **BEFORE (shots 1-4):** muted, desaturated, cool blue-grey grade, soft overcast window light, slightly low contrast, quiet mood.
- **FLEXCHAIR (shots 5-11):** neutral clean daylight, natural colour returning, calm precise mood.
- **AFTER (shots 12-16):** warm golden Diwali night, saturated oranges and golds, glowing diyas and fairy lights, fireworks through the window, joyful mood.

---

## 2. Consistency brief (generate these reference stills first)

| Ref | Description to generate |
|---|---|
| **Dadaji** (grandfather, 70) | Indian man, 70, medium-brown skin, thin receding white hair, white moustache, round wire-framed glasses, slim build, cream cotton kurta and white pyjama, soft kind face. |
| **Dadi** (grandmother, 64) | Indian woman, 64, grey hair in a low bun, small red bindi, maroon saree with golden border, warm gentle expression. |
| **Mohan** (father, 43) | Indian man, 43, short black hair, neat moustache, blue formal shirt and dark trousers, tired but caring eyes. |
| **Savita** (mother, 34) | Indian woman, 34, long black hair, small red bindi, pink kurta with a yellow dupatta. |
| **Aarav** (son, 6) and **Vihaan** (son, 4) | Two Indian boys. Aarav, 6, wears an orange kurta and green pants. Vihaan, 4, wears a teal kurta and red shorts. Energetic and affectionate. |
| **Caregiver** | Indian man in his 30s, teal tunic and trousers, kind and attentive. |
| **FlexChair** | Compact motorised mobility chair. Navy and cyan (#31BCD8) frame, two large rear wheels, small front castors. The seat and backrest fold into one flat platform that extends out and retracts on a telescoping rail. It has a folding footrest, a small green status LED and a discreet sensor panel. No armrests in transfer mode. Clean, modern, medical-grade industrial design. |
| **Bedroom** | Simple urban bedroom, single bed with a white sheet, bedside lamp, window with sage-green curtains, wooden floor. |
| **Living room** | Warm living room, rose-coloured sofa, marigold garland, fairy lights, diyas, a rangoli on the floor, a large window showing night sky. |

> Pro tip: if the tool supports "character reference" or "elements", attach the matching still to every shot that contains that person.

---

## 3. Negative prompt (use on every shot)

> cartoon, illustration, CGI look, plastic skin, extra fingers, deformed hands, distorted face, face morphing between frames, text, subtitles, watermark, logos, brand names, medical emergency, hospital bed, IV drip, blood, pain, someone lifting or pulling the elderly man, wheelchair with armrests blocking the transfer, flickering, warping chair geometry

---

## 4. Shot list

Timings match the animated storyboard. Clip lengths are the target generation length, which you trim in the edit.

### Phase 1: BEFORE (muted, cool grade)

**Shot 1: Dadaji at the bed (4.5-9s, generate 6s)**
- *Framing:* medium shot from the side, slow push-in on Dadaji.
- *Prompt:* Dadaji sits on the edge of a single bed in a dim bedroom, shoulders hunched, hands resting on his knees, looking toward the closed doorway with a quiet, resigned expression. Cool, overcast window light, faint sounds of a festival from far away. The caregiver stands beside him. Slow, subtle push-in.
- *Notes:* use the Dadaji and Caregiver references.

**Shot 2: Needing help (9-13s, generate 5s)**
- *Framing:* medium close-up over the caregiver's shoulder, then a close-up of Dadaji's face.
- *Prompt:* The caregiver gently reaches an arm toward Dadaji's shoulder to help him up. Dadaji's jaw tightens and he looks down, embarrassed. Close-up of his eyes: frustration and a feeling of being a burden. Soft, desaturated light.

**Shot 3: Kids at the door (13-17.5s, generate 6s)**
- *Framing:* Dadaji's point of view through the open bedroom door into the living room.
- *Prompt:* Through the doorway, two boys, Aarav and Vihaan, run to the threshold and wave happily at their grandfather. Behind them the living room glows with fairy lights and diyas, but the bedroom side stays cold and dim. Grandmother calls them away and they run back. Dadaji's hand lifts slightly, then drops.
- *Notes:* a strong warm-versus-cold contrast sells the "left out" feeling.

**Shot 4: The family worries (17.5-22.5s, generate 6s)**
- *Framing:* wide to medium in the living room, slow tracking right.
- *Prompt:* In the living room, Mohan stands by the window, arms crossed, looking toward his father's room with a worried face. Savita arranges diyas and pauses, pressing her hand to her forehead. Dadi sits quietly. Decorations are present but the mood is subdued and cool.

### Phase 2: FLEXCHAIR (neutral daylight)

**Shot 5: Product reveal (24.5-27s, generate 5s)**
- *Framing:* low-angle hero shot, slow orbit.
- *Prompt:* The FlexChair glides quietly into the bedroom and parks parallel to the bed. Clean daylight, the navy and cyan frame catching soft light, the green LED glowing. The camera orbits slowly, showing the seat height level with the mattress.
- *Notes:* use the FlexChair reference. This is the "hero" shot for the brand.

**Shot 6: Flatten (26.5-28.5s, generate 5s)**
- *Framing:* locked side-on camera at seat height.
- *Prompt:* Side view, locked camera. The upright chair backrest smoothly folds down until the seat and backrest form one flat horizontal platform at exactly the same height as the mattress. A thin level line of light shows the heights matching.
- *Notes:* **use first-frame and last-frame control** (first frame: upright chair, last frame: flat platform).

**Shot 7: Platform slides onto the bed (28.5-31s, generate 5s)**
- *Framing:* same locked side-on camera.
- *Prompt:* The flat platform smoothly extends on a telescoping rail across the gap and rests on top of the mattress right beside Dadaji, ending tucked under his hips. Smooth, controlled motion, no one touching it.
- *Notes:* first frame: platform retracted near the chair, last frame: platform extended onto the bed. Keep the camera static.

**Shot 8: Confirm (31-32.5s, generate 4s)**
- *Framing:* close-up inserts: the sensor LED, then Dadaji's hand.
- *Prompt:* Close-up of the chair's sensor panel turning green. Cut to Dadaji's hand tapping a phone screen that shows a green tick. His face shows a first small spark of hope.
- *Notes:* avoid legible text on the screen. A plain green tick only.

**Shot 9: He slides across (32.5-34.6s, generate 5s)**
- *Framing:* locked side-on camera, medium shot.
- *Prompt:* Dadaji, pressing his hands on the platform, slides smoothly across it from the bed edge onto the seat section, unaided. No one touches or lifts him. The caregiver stands back, watching.
- *Notes:* first frame: Dadaji at the bed edge, last frame: Dadaji seated on the platform's seat section.

**Shot 10: Retract and footrest (34.6-38.6s, generate 6s)**
- *Framing:* locked side-on camera, then a close-up on his feet.
- *Prompt:* The platform, with Dadaji seated on it, glides back onto the wheelchair frame. The footrest swings down and Dadaji places his feet onto it. Close-up: his shoes settle onto the footplate.
- *Notes:* the hardest shot, so make a few takes. If the mechanics warp, split it into two clips (retract, then footrest).

**Shot 11: Backrest rises and he rolls out (38.6-42.4s, generate 6s)**
- *Framing:* medium shot, then a tracking shot following the chair.
- *Prompt:* The backrest smoothly rises behind Dadaji. He grips the controls, smiles for the first time and rolls the chair out of the bedroom, through the doorway into the hall. The caregiver smiles and applauds. The light starts to warm.

### Phase 3: AFTER (warm golden Diwali)

**Shot 12: He enters the Diwali room (42.4-46.4s, generate 6s)**
- *Framing:* wide shot from the living room, then a tracking close-up.
- *Prompt:* Dadaji rolls into the glowing Diwali living room. Fairy lights, diyas, marigolds. The boys see him, gasp with joy and run toward him as Dadi smiles. Warm golden light.

**Shot 13: Grandsons and play (46.4-51.4s, generate 6s)**
- *Framing:* medium shot, handheld feel.
- *Prompt:* Vihaan climbs onto Dadaji's lap, laughing. Aarav tosses a ball and Dadaji catches it. Dadaji laughs from the belly with real joy. Diyas flicker, fireworks bloom in the window.
- *Notes:* keep the ball simple (a soft red ball).

**Shot 14: The parents (51.4-55.8s, generate 5s)**
- *Framing:* two-shot, then close-ups.
- *Prompt:* Mohan watches his father play with the boys and his eyes fill with relief. Savita covers her mouth, smiling through happy tears. Mohan puts a hand on Dadaji's shoulder. Soft warm light.

**Shot 15: Dadaji's close-up (55.8-59.4s, generate 5s)**
- *Framing:* tight close-up, shallow depth of field, slow push-in.
- *Prompt:* Close-up of Dadaji's face lit by diya glow, a calm, proud smile, eyes wet with joy, children's laughter around him. He is no longer a burden. He's part of the family again.

**Shot 16: Wide family closing shot (optional, generate 5s)**
- *Framing:* wide, slow pull-back.
- *Prompt:* Slow pull-back on the whole family together in the glowing living room with Dadaji in the centre in his chair, fireworks bursting behind them in the window. Warm, joyful, complete.

### Not generated (I add these in the edit)
- **Title card** (0-4.5s) and the "THEN CAME FlexChair" transition (22-24.5s).
- **Captions, BEFORE / FLEXCHAIR / AFTER tags, and the four step chips** (Align, Flatten, Confirm, Seat + Move).
- **End card** (59.4-66s) with the Sahaj logo, the tagline "From bed to mobility, on the user's terms" and the concept-stage disclaimer.
- **Music** (minor and quiet before, major and warm after).

---

## 5. Tips for the hard parts

- **Mechanism shots (6-10):** AI video tools often warp mechanical parts. Use a **locked camera**, **first and last frames** and **4-6s clips**. Describe one motion per clip. If a take looks wrong, regenerate instead of fixing it in the edit.
- **Face consistency:** attach the character reference to every shot. Prefer medium and wide shots over long close-ups for the family scenes.
- **Safety message:** make sure no shot shows anyone lifting, pulling or pivoting Dadaji. That would contradict the product's key claim.
- **Disclaimer:** keep "Concept visualisation. FlexChair is concept-stage; independent transfer applies only to assessed users and must be validated clinically." on the final card.
- **Likeness:** use fictional characters only. Do not use a real person's face as a reference.
