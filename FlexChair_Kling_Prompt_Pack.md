# Sahaj FlexChair: Kling-Ready Prompt Pack

Every prompt below is **self-contained and ready to paste** into Kling (kling.ai/app): the style, characters and shot action are already combined, so there is nothing to merge. Each prompt is well under Kling's prompt length limit. Menu names and limits in Kling change, so adjust the steps if your screen differs.

The shot order, timings and story match the 66-second storyboard video (`Sahaj_FlexChair_Family_Story.mp4`).

---

## A. Workflow in Kling

1. **Create the 9 reference stills** (section B) with Kling's image generator (or any image tool). Save them with the names shown.
2. **For every shot**, open image-to-video, upload the **Start frame** named in the shot, paste the **Prompt**, paste the **Negative prompt** (section C), set the **Duration**, and generate.
3. **Shots 6-10 (chair mechanics):** also upload the **End frame** if your Kling plan offers start-and-end frame. Keep the camera **static / locked**.
4. **Generate 2-4 takes** per shot. Keep the best. Regenerate instead of trying to fix a warped take.
5. **Download as `shot01.mp4` ... `shot16.mp4`** and send them back. I'll add captions, tags, step chips, transition, music and end card.

**Tips**
- Prefer **5s** clips. Use 10s only where noted.
- If faces drift, reuse the same start frame and lower the motion in the prompt ("slow", "subtle").
- Never let a take show anyone lifting or pulling Dadaji. Discard those takes.

---

## B. Reference stills (generate first)

Use 16:9, photoreal. Name each file as shown.

| File | Image prompt |
|---|---|
| `ref_dadaji.png` | Photorealistic portrait, Indian man aged 70, medium-brown skin, thin receding white hair, white moustache, round wire-framed glasses, slim build, cream cotton kurta, kind tired eyes, soft window light, shallow depth of field, 35mm. |
| `ref_family.png` | Photorealistic group photo in a warm Indian living room: grandmother (64, grey bun, red bindi, maroon saree with golden border), father (43, short black hair, neat moustache, blue shirt), mother (34, long black hair, red bindi, pink kurta, yellow dupatta), two boys (6 in orange kurta and green pants, 4 in teal kurta and red shorts). Natural expressions, cinematic. |
| `ref_caregiver.png` | Photorealistic portrait, Indian man in his 30s, teal tunic and trousers, kind attentive face, neutral background, 35mm. |
| `ref_chair.png` | Photorealistic product photo, compact motorised mobility chair, navy and cyan frame, two large rear wheels, small front castors, seat and backrest that fold into one flat platform, folding footrest, small green status LED, no armrests, clean modern medical-grade design, studio daylight, side view. |
| `ref_chair_flat.png` | Same chair, side view, seat and backrest folded into one flat horizontal platform at bed height, footrest flat. |
| `ref_bedroom.png` | Photorealistic simple urban Indian bedroom, single bed with white sheet, bedside lamp, window with sage-green curtains, wooden floor, cool overcast light, muted tones. |
| `ref_bedroom_bed.png` | Same bedroom, side view of the bed edge at mattress height, empty floor space beside it, locked camera, neutral daylight. |
| `ref_living_before.png` | Photorealistic Indian living room, rose sofa, marigold garland, fairy lights, diyas and rangoli, cool dim evening light, quiet mood. |
| `ref_living_after.png` | Same living room, warm golden Diwali night, glowing diyas, fairy lights, fireworks in the window, joyful atmosphere. |

---

## C. Negative prompt (paste on every shot)

```
cartoon, illustration, CGI look, plastic skin, extra fingers, deformed hands, distorted face, face morphing, text, subtitles, watermark, logo, brand name, hospital bed, IV drip, blood, medical emergency, someone lifting or pulling the elderly man, armrests blocking the transfer, flickering, warped chair geometry, blurry, low quality
```

---

## D. Shots

Each shot lists: **Start frame**, **End frame** (if any), **Duration**, **Camera**, and the **Prompt** to paste.

### Phase 1: BEFORE (muted, cool grade)

**Shot 1 (video 4.5-9s): Dadaji at the bed**
- Start frame: `ref_dadaji.png` (or `ref_bedroom.png` with Dadaji composited)
- Duration: 5s | Camera: slow push-in
```
Photorealistic cinematic film still, 35mm, shallow depth of field, muted desaturated cool blue-grey grade, soft overcast window light. A 70-year-old Indian man with thin white hair, white moustache and round glasses, in a cream kurta, sits on the edge of a single bed, shoulders hunched, hands on his knees, looking toward the closed door with a quiet resigned expression. A caregiver in a teal tunic stands beside him. Faint festival sounds far away. Slow subtle push-in.
```

**Shot 2 (9-13s): Needing help**
- Start frame: `ref_caregiver.png`
- Duration: 5s | Camera: over-the-shoulder, then close-up
```
Photorealistic cinematic, muted desaturated cool grade, soft window light. Over the shoulder of a caregiver in a teal tunic, he gently reaches an arm toward an elderly Indian man's shoulder to help him up. The elderly man with white hair and round glasses looks down, jaw tight, embarrassed and frustrated. Close-up of his eyes: feeling like a burden. Subtle handheld.
```

**Shot 3 (13-17.5s): Kids at the door**
- Start frame: `ref_living_before.png`
- Duration: 5s | Camera: static, seen through a doorway
```
Photorealistic cinematic, point of view through an open bedroom doorway into a living room. Two Indian boys, aged 6 and 4, run to the doorway and wave happily. Behind them the living room glows with fairy lights and diyas, but the bedroom side stays cold and dim. A grandmother in a maroon saree calls them away and they run back. Contrast of warm light outside, cold light inside.
```

**Shot 4 (17.5-22.5s): The family worries**
- Start frame: `ref_family.png`
- Duration: 5s | Camera: slow tracking right
```
Photorealistic cinematic, subdued cool grade. A living room prepared for Diwali with fairy lights and diyas. A man in his 40s in a blue shirt stands at the window, arms crossed, looking toward a bedroom with a worried face. A woman in a pink kurta arranges diyas, pauses and presses her hand to her forehead. An older woman in a saree sits quietly. Slow tracking shot to the right, quiet worried mood.
```

### Phase 2: FLEXCHAIR (neutral daylight)

**Shot 5 (24.5-27s): Product reveal**
- Start frame: `ref_chair.png`
- Duration: 5s | Camera: low-angle slow orbit
```
Photorealistic cinematic product shot, clean neutral daylight. A compact motorised mobility chair with a navy and cyan frame, large rear wheels and a small green LED glides quietly into a simple bedroom and parks parallel to the bed, its seat level with the mattress. Low-angle slow orbit around the chair, crisp detail, calm precise mood.
```

**Shot 6 (26.5-28.5s): Flatten**
- Start frame: `ref_chair.png` | End frame: `ref_chair_flat.png`
- Duration: 5s | Camera: LOCKED side view at seat height
```
Photorealistic, locked camera, side view at seat height, neutral daylight. The upright backrest of the navy and cyan mobility chair smoothly folds down until the seat and backrest form one flat horizontal platform exactly level with the mattress of the bed beside it. A thin line of light shows the two heights matching. Smooth, controlled, mechanical motion. No people touching it.
```

**Shot 7 (28.5-31s): Platform slides onto the bed**
- Start frame: `ref_chair_flat.png` | End frame: `ref_bedroom_bed.png` with the platform extended onto the mattress
- Duration: 5s | Camera: LOCKED side view
```
Photorealistic, locked camera, side view, neutral daylight. The flat platform of the mobility chair smoothly extends on a telescoping rail across the small gap and rests on top of the mattress right beside an elderly man sitting on the bed edge, tucking under his hips. Smooth controlled motion, nobody touches it. Static camera.
```

**Shot 8 (31-32.5s): Confirm**
- Start frame: `ref_chair_flat.png`
- Duration: 5s (use the best 2s) | Camera: close-up inserts
```
Photorealistic close-up, neutral daylight. A small sensor panel on a mobility chair turns from amber to green. Cut to an elderly Indian man's hand tapping a phone screen that shows a plain green tick. His face shows a first small spark of hope. Shallow depth of field.
```

**Shot 9 (32.5-34.6s): He slides across**
- Start frame: Dadaji at the bed edge with the platform extended | End frame: Dadaji seated on the platform's seat section
- Duration: 5s | Camera: LOCKED side view, medium shot
```
Photorealistic, locked camera, side view, neutral daylight. An elderly Indian man with white hair and glasses, pressing both hands on the platform, slides smoothly across it from the bed edge onto the seat section of the mobility chair, completely unaided. No one touches or lifts him. A caregiver in teal stands back, watching. Calm and controlled.
```

**Shot 10 (34.6-38.6s): Retract and footrest**
- Start frame: Dadaji on the extended platform | End frame: Dadaji seated on the retracted chair with feet on the footrest
- Duration: 5s | Camera: LOCKED side view, then close-up of feet
```
Photorealistic, locked camera, side view. The platform, with the elderly man seated on it, glides smoothly back onto the mobility chair frame. The footrest swings down and he places his feet on it. Close-up: his shoes settle onto the footplate. Smooth mechanical motion, nobody touches him.
```
> If the mechanics warp, split this into two clips: (a) retract, (b) footrest and feet.

**Shot 11 (38.6-42.4s): Backrest rises and rolls out**
- Start frame: Dadaji seated on the chair | End frame: Dadaji rolling through the doorway
- Duration: 5s | Camera: medium shot, then tracking
```
Photorealistic cinematic, neutral daylight starting to warm. The backrest of the mobility chair smoothly rises behind the elderly man. He grips the controls, smiles for the first time and rolls out of the bedroom through the doorway into the hall. A caregiver in teal smiles and applauds. Tracking shot following the chair.
```

### Phase 3: AFTER (warm golden Diwali)

**Shot 12 (42.4-46.4s): He enters the Diwali room**
- Start frame: `ref_living_after.png`
- Duration: 5s | Camera: wide, then tracking close-up
```
Photorealistic cinematic, warm golden Diwali night. An elderly Indian man in a cream kurta rolls into a glowing living room in a mobility chair: fairy lights, diyas, marigolds. Two boys see him, gasp with joy and run toward him as a grandmother in a maroon saree smiles. Warm golden light, joyful mood.
```

**Shot 13 (46.4-51.4s): Grandsons and play**
- Start frame: `ref_living_after.png`
- Duration: 5s | Camera: medium, handheld feel
```
Photorealistic cinematic, warm golden Diwali light. A little boy climbs onto the lap of an elderly man in a mobility chair, laughing. An older boy tosses a soft red ball and the grandfather catches it, laughing with real joy. Diyas flicker, fireworks bloom in the window behind them.
```

**Shot 14 (51.4-55.8s): The parents**
- Start frame: `ref_family.png`
- Duration: 5s | Camera: two-shot then close-ups
```
Photorealistic cinematic, warm golden light. A man in his 40s in a blue shirt watches his father playing with the boys, eyes filling with relief. His wife in a pink kurta covers her mouth, smiling through happy tears. He puts a hand on his father's shoulder. Soft, emotional, warm.
```

**Shot 15 (55.8-59.4s): Dadaji close-up**
- Start frame: `ref_dadaji.png`
- Duration: 5s | Camera: tight close-up, slow push-in
```
Photorealistic cinematic close-up, shallow depth of field, lit by warm diya glow. A 70-year-old Indian man with white hair and round glasses smiles calmly and proudly, eyes wet with joy, children laughing around him out of focus. He is no longer a burden; he is part of the family again. Slow push-in.
```

**Shot 16 (optional closing): Wide family**
- Start frame: `ref_living_after.png`
- Duration: 5s | Camera: slow pull-back
```
Photorealistic cinematic, warm golden Diwali night. Slow pull-back on a whole family together in a glowing living room: an elderly man in a mobility chair at the centre, grandmother, parents and two boys around him, fireworks bursting in the window behind. Warm, joyful, complete.
```

---

## E. Not generated in Kling (I add these in the edit)

- Title card (0-4.5s) and the "THEN CAME FlexChair" transition (22-24.5s)
- Captions, BEFORE / FLEXCHAIR / AFTER tags and the four step chips
- End card (59.4-66s): Sahaj logo, "From bed to mobility, on the user's terms", and the concept-stage disclaimer
- Music

## F. Reminders

- Keep the on-screen disclaimer: **"Concept visualisation. FlexChair is concept-stage; independent transfer applies only to assessed users and must be validated clinically."**
- Use fictional characters only. Do not use a real person's face as a reference.
