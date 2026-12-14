# Wireless Earbud Ad — 4K Remake Run Sheet

Version 1 · December 14, 2026 · Vertical 9:16 · 18 seconds · Final export 2160×3840 (4K UHD vertical)

## What the original is (and what we fix)

The original file is 1080×1920 at 24 fps, encoded at about 2.8 Mbps. That bitrate is low for this much rain, neon and motion, so the night scenes break up into blocks on a big screen. It has six shots:

| # | Time | Shot | Fix in the remake |
|---|---|---|---|
| 1 | 0.0–2.75s | Rainy night city crosswalk. She stands still under an umbrella while the crowd streaks past. | Keep the idea. Lock her hair and wardrobe so they match shot 5. |
| 2 | 2.75–4.6s | Hands open the case, close-up. | **The case is wrong.** The video shows a flat pill-shaped case. Your hero image (REF_A) is a rounded egg-shaped case with a textured matte finish and a rose-gold seam. Rebuild the shot from REF_A. |
| 3 | 4.6–8.25s | Profile. She puts the earbud in, closes her eyes, and the city goes quiet. | Keep it. This is the emotional "noise cancelling" beat. |
| 4 | 8.25–11.1s | An earbud drops into a puddle and the water ripples. | Keep it **only if the product has a real water-resistance rating** (IPX4 or higher). If it doesn't, swap in the alternate shot 4B below. |
| 5 | 11.1–14.75s | She stands calmly in the rain as the crowd moves around her. | Keep it. Match her hair to shot 1. |
| 6 | 14.75–18.0s | A single earbud floats on navy, beaded with water. | **The earbud is wrong.** The video adds mic dots to the front face. REF_B shows a clean matte front inside a rose-gold ring. Rebuild the shot from REF_B. |

## Locked references (in `refs/`)

| File | Role | What it locks |
|---|---|---|
| `REF_A_case_hero.png` | **Master case** | Egg-shaped case, textured matte black, rose-gold seam line, lid opens on a hinge at the back |
| `REF_B_earbud_4_views.png` | **Master earbud** | Front, back, left and right views |
| `REF_C_woman_full_body.jpg` | Character, full body | Pulled from shot 5 of the original |
| `REF_D_woman_profile_earbud_in.jpg` | Character, profile | Pulled from shot 3 of the original |

> ⚠️ **Clean up REF_B before you upload it.** The four-view image has red and yellow ghosting around the earbuds. That's leftover from a bad transparent background, and AI tools may copy it as "glowing red edges." Put it on a solid black background first: in Canva, use Background Remover, then add a black background. Or crop out just the front view.

## The product (never changes)

- **Earbud:** matte black, rounded bean shape, black silicone ear tip. The front face is a flat matte-black disc inside a **thin polished rose-gold ring**. No mic holes, logo or text on the front. The back is marked L / R and has two small gold charging contacts.
- **Case:** rounded egg or pebble shape with a **finely textured matte-black** shell. One thin **rose-gold seam line** runs around it where the lid meets the base. Inside are two matte-black cradles.
- **Grade:** warm amber and rose-gold highlights against deep black and cool teal city light.

Add this line to the end of every product prompt:
`no text, no logo, no mic holes on the front face, no extra buttons, product shape identical to reference`

## The woman (never changes)

A mature Black woman in her late 40s with long, voluminous, defined dark curls worn down past her shoulders. She wears a cream ribbed turtleneck, a long charcoal-black wool coat, black trousers, small gold hoop earrings and a gold ring. She looks calm and grounded, with realistic skin texture.

---

## Settings (every clip)

- **Tool:** Higgsfield → Seedance 2.0. Kling is fine for shots 2 and 6.
- **Aspect ratio:** 9:16
- **Resolution:** the highest the model offers (usually 1080p). We get to 4K with the upscaler, not the generator.
- **Length:** generate 5 seconds and trim in CapCut. A longer generation gives you room to pick the cleanest section.
- **Takes:** 2 per shot. Pick the one where the product shape and her face hold best.

---

## Shot prompts (copy and paste)

### Shot 1 — The noise (2.75s) · References: REF_C
```
Vertical 9:16 cinematic night shot, rain-soaked city crosswalk surrounded by skyscrapers and glowing billboards. A mature Black woman with long voluminous dark curls, cream ribbed turtleneck, long charcoal wool coat, gold hoop earrings, stands perfectly still in the center holding a black umbrella. Crowds with umbrellas rush past her in long-exposure motion blur, yellow taxi streaks, steam rising from a street grate, wet asphalt reflecting amber and teal neon. Static locked-off camera, eye level. Anamorphic, shallow depth of field, film grain, warm amber and cool teal grade, rich blacks. Feeling: overwhelming city noise around one calm woman. No text.
```

### Shot 2 — The open (1.9s) · References: REF_A
```
Vertical 9:16 extreme close-up macro. A woman's hand with natural short nails holds an egg-shaped wireless earbud case, finely textured matte black with one thin rose-gold seam line, exactly matching the reference. Her thumb slowly lifts the lid on its rear hinge, revealing two matte-black earbuds with polished rose-gold rings on their front faces, nestled in matte-black cradles. Soft warm key light from the side catches the rose-gold edges, blurred city bokeh behind. Slow push-in. Product shape identical to reference, no text, no logo, no mic holes on the front face.
```

### Shot 3 — The quiet (3.6s) · References: REF_D + REF_B
```
Vertical 9:16 close-up profile. The same mature Black woman, long dark curls, cream turtleneck, gold hoop earring, in the rainy night city. She places a matte-black earbud with a rose-gold ring into her ear, then slowly closes her eyes and exhales, her shoulders relaxing. The city behind her softens into deep blurred bokeh as if the sound fades away. Slow push-in, 85mm lens, shallow depth of field, rain droplets glinting in the warm rim light, realistic skin texture. No text.
```

### Shot 4 — The proof (2.9s) · References: REF_B · ⚠️ only if the product is water-resistant
```
Vertical 9:16 ground-level macro, camera just above a rain puddle on a city street at night. A single matte-black earbud with a rose-gold ring falls into the puddle in slow motion, creating a crown splash and perfect concentric ripples. The surface reflects green traffic lights, amber windows and blurred pedestrians with umbrellas. Locked-off camera, 120fps slow-motion feel, crisp water detail, teal and amber grade. Earbud shape identical to reference, no text.
```

### Shot 4B — Alternate if there's no water rating (2.9s) · References: REF_A
```
Vertical 9:16 macro. An egg-shaped textured matte-black earbud case with a rose-gold seam rests on wet black stone at night. Rain falls around it in slow motion and droplets bead on the textured shell. The lid is closed and a soft rose-gold glow traces the seam line. Slow orbit, shallow depth of field, city bokeh in teal and amber behind. Product identical to reference, no text, no logo.
```

### Shot 5 — The calm (3.6s) · References: REF_C
```
Vertical 9:16 medium-wide shot. The same mature Black woman, long voluminous dark curls worn down, cream ribbed turtleneck, long charcoal wool coat, gold hoops, matte-black earbuds in her ears. She stands still in light rain at a busy city crossing at night, looking just past the camera with a quiet, knowing half-smile. Crowds with umbrellas flow around her, softly blurred. Slow dolly-in, shallow depth of field, warm amber storefront light on her face, cool teal city behind, film grain. No text.
```

### Shot 6 — The hero (3.25s) · References: REF_B (front view)
```
Vertical 9:16 product hero shot. A single matte-black wireless earbud floats and slowly rotates in mid-air against a deep navy-black gradient. The front face is a flat matte-black disc framed by a thin polished rose-gold ring, with a black silicone ear tip. Small clear water droplets bead on its surface and catch warm rim light. Soft rose-gold light sweep across the ring. Studio lighting, macro lens, ultra-sharp detail. Product identical to reference, no mic holes on the front face, no text, no logo. Leave empty space in the upper third for a title.
```

---

## Getting to 4K (do this in order)

1. **Generate** every shot at the highest resolution offered. Download the **original** file, not a preview.
2. **Upscale each clip separately**, before editing. Upscaling the finished ad compounds the compression.
   - **Higgsfield Upscale:** set it to 4K and run each clip.
   - **Topaz Video AI** (best quality): use the **Proteus** or **Rhea** model, output 2160×3840, and keep grain on low so the rain stays natural.
   - **CapCut** (free option): select a clip → **Enhance quality / Upscale** → 4K.
3. **Edit in CapCut**
   - Project: 9:16, 24 fps. Before you add any clips, set the project resolution to **4K**.
   - Trim to the timings in the table above. Use hard cuts, plus a single 6-frame dip to black into shot 6.
   - Put your title in the empty upper third of shot 6.
4. **Export** these exact settings:
   - Resolution **4K** · Frame rate **24** · Codec **H.264** for upload compatibility · Bitrate **High**, or about **45–60 Mbps** if you can type a number
   - Keep an HEVC copy as your archive master.
5. **Before posting**, watch the export full screen on your phone. Check the rose-gold ring in shots 2 and 6 and the rain in shot 1 for blockiness.

## Platform notes

| Platform | Upload this | Why |
|---|---|---|
| YouTube Shorts | The 4K file | YouTube keeps a higher-quality stream for 4K uploads, so even phone viewers see a cleaner picture. |
| Instagram Reels / Facebook | The 4K file, or a 1080×1920 export if it fails | Meta delivers Reels at 1080p either way. A clean, high-bitrate source still holds up better through their compression. |
| TikTok | The 4K file | TikTok plays back at 1080p. Turn on "Upload HD" in settings. |

## Before you post: claims check

- **Water resistance:** shot 4 implies the earbuds survive water. Use it only if the product has a published IPX rating, and put the rating in the caption (for example, "IPX5 sweat and rain resistant"). Never show a full dunk unless the rating is IPX7 or higher.
- **Noise cancelling:** shot 3 implies ANC. Keep it only if the earbuds really have active noise cancelling.
