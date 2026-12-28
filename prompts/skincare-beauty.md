# Skincare & Beauty

Selfie-style UGC product ad prompts for skincare and beauty products.

## Serum UGC from a single product photo (Gemini Omni)

By Anir Suren — [original post](https://www.anirsuren.com/articles/gemini-ugc-videos). 10s, vertical 9:16; upload a product image first, then paste the prompt and swap the bracketed parts.

```
Using the attached product image, create a realistic 10-second UGC-style video ad. The product must look exactly like the photo, same packaging, colors, and label.

A [woman in her late 20s] is holding the product in a [bright, lived-in kitchen], filming herself on a front-facing phone camera. Slightly shaky handheld selfie style, natural daylight, casual and authentic, not polished or cinematic.

She looks into the camera with genuine excitement and says, in a warm conversational tone: "[Okay I have to show you this. I've been using it every day for a month and I'm kind of obsessed, it actually works.]"

Halfway through she turns the product to show the label, then smiles.

Realistic skin texture, natural lighting, real ambient room sound, and lip-synced audio that matches her speech exactly. Vertical 9:16. Authentic phone-camera UGC look. No studio lighting, no on-screen text, no music.
```

## Vitamin C serum UGC prompt kit — style header + 6 shots

By Bilel Aroua (Kartek) — [original post](https://kartek.bilsimaging.com/blog/realistic-ai-ugc-ad-prompt-kit). 15s, vertical 9:16, no voice (gesture sounds, room tone, soft music). Lock three reference images first (product sheet, creator sheet, bathroom), then put the style header at the top of every shot prompt, word for word.

Style header:

```
STYLE: Vertical 9:16 UGC smartphone video, filmed by the creator herself on a phone, handheld with small natural hand movement, slight phone-camera wide lens, natural morning daylight from the window only, no studio lights, no backlight, no rim light, soft realistic shadows. Warm natural colours, true skin tones with visible pores and texture, no beauty filter, no plastic skin. Calm, honest, everyday mood. The serum bottle matches the product reference exactly (same shape, label, colours). The woman matches the character reference exactly (same face, hair in a low messy bun, cream t-shirt). The bathroom matches the location reference. Continuity: same hair, same clothes, same light direction in every shot. Realistic physics for liquid and hands. 24 fps. No on-screen text, no logos added, no subtitles.
```

Shot 1 — The hook (0–2.5s):

```
[STYLE HEADER]

Shot 1, 2.5 seconds. Front-facing selfie framing, her face and shoulders fill the frame, phone held at arm's length slightly above eye level. She stands in front of the bathroom mirror area, morning light on the left side of her face. She lifts the serum bottle next to her cheek with the label facing the camera, raises her eyebrows and starts talking to the camera with a small honest smile, like telling a friend a secret. Natural lip movement, small head movement, slight handheld shake.
```

Shot 2 — The serum (2.5–5s):

```
[STYLE HEADER]

Shot 2, 2.5 seconds. Close-up from her point of view, her hand in frame. She unscrews the dropper and slowly lifts it out of the bottle; the clear golden orange serum fills the glass pipette and one drop forms at the tip, catching the window light. Shallow depth of field, the bathroom softly blurred behind. Slow steady movement, realistic liquid.
```

Shot 3 — Applying it (5–8s):

```
[STYLE HEADER]

Shot 3, 3 seconds. Mirror-selfie angle, medium close-up of her face turned slightly to the right. She places two drops of serum on her right cheek, then gently pats them in with her fingertips, eyes half closed, relaxed. Window light from the left, soft shadow on the right side of her face. Natural skin texture, no filter.
```

Shot 4 — The glow (8–10.5s):

```
[STYLE HEADER]

Shot 4, 2.5 seconds. Macro close-up of her cheek and jawline, the phone moves very slowly closer. The skin looks fresh and lightly dewy where the serum was applied, real pores and fine texture visible, a soft warm highlight from the window moves gently across the cheekbone as she turns her head a little toward the light.
```

Shot 5 — The product (10.5–13s):

```
[STYLE HEADER]

Shot 5, 2.5 seconds. Selfie framing like shot 1, slightly closer. She smiles naturally at the camera and turns the bottle in her hand so the "NOUR" label faces the lens and stays sharp, then gives a small nod as if to say "trust me". Same hair, same t-shirt, same morning light.
```

Shot 6 — The end frame (13–15s):

```
[STYLE HEADER]

Shot 6, 2 seconds. Static close shot, phone resting on the shelf. The serum bottle stands alone on the edge of the white basin, label facing the camera, sharp focus, the bathroom and window softly blurred behind, warm morning sunlight on the glass and a small soft reflection. The top third of the frame is calm and empty, leaving space for a logo and a price. Almost no movement, only the light shifting slightly.
```

## Kitchen-counter serum to camera (Wan 2.2)

By AL-Global-Org (MartLLM) — [rendered test clip](https://github.com/AL-Global-Org/awesome-image-generation-1/blob/prompt-pairs/promos/ugc-serum.mp4), rendered with `wan/wan-2-2-5b-text-to-video`. 5s, 9:16.

```
Realistic vertical phone selfie video, front camera, slight handheld shake. A woman in her late 20s sits at a kitchen table with morning window light behind her, holding a plain amber glass dropper serum bottle up to the lens. Visible skin pores, no beauty filter, no makeup look. She looks into the camera and says, warm and conversational: "I stopped buying three serums. This one is the whole routine." She turns the bottle so the dropper faces the lens, then laughs once. Real ambient room sound and a kettle in the background. No subtitles, no text overlay, no watermark, no morphing hands.
```

Contributor's render notes: the window light, the kettle and the bottle-to-lens turn all landed, and the delivery reads as a real kitchen rather than a set. The hands still go soft at the fingers, so keep the bottle large in frame and the grip shallow. One spoken line only; two lines is where the lip-sync starts to drift.
