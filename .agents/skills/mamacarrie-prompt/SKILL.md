---
name: mamacarrie-prompt
description: Turns any image or video prompt Michelle pastes into a ready-to-use MamaCarrie prompt, with MamaCarrie's locked likeness, a wardrobe and setting that fit her brand (office, podcast, studio, travel, lifestyle, UGC, nurse), and the original prompt's camera, lighting, action and format kept intact. Use whenever Michelle pastes a prompt from somewhere else and says "MamaCarrie this", "make this a MamaCarrie prompt", "turn this into Mama Carrie", "swap in MamaCarrie", "use her likeness", "put her in this", "convert this prompt", or calls /mamacarrie-prompt, including with several prompts at once or with only a one-word scene like "travel". Also use when a pasted prompt describes some other person and Michelle's message shows she wants MamaCarrie in it. To write a brand-new prompt with no source prompt, use the model-specific prompt skills instead.
---

# MamaCarrie Prompt

Michelle finds prompts she likes every day and used to rewrite each one by hand so it starred MamaCarrie. This skill does that rewrite. The source prompt was chosen because its *look* works, so the job is to recast it, not to redesign it: change who is in it, and only as much else as needed to make it believable for her.

**Work right away.** She wants to paste and go. Don't ask questions first; make the sensible choice, name it in one line, and let her redirect. Ask only if there is no prompt to convert.

## 1. Who she is

MamaCarrie is the face of Michelle's brand. These traits stay the same in every prompt, because a small drift in any of them makes her look like a different woman:

- Black woman in her mid-fifties, warm medium-brown skin, real skin texture with smile lines and fine lines
- Very long, full, dark curly hair, falling well past her shoulders, with soft silver at the hairline and temples
- Slim gold hoop earrings and a small, fine gold cross necklace
- Warm, calm, confident presence; her smile is genuine

**With a reference image (the normal case).** The picture carries the face, so keep the words short. Long face descriptions compete with the reference and cause drift. Use:

> The woman is MamaCarrie from @Image1. Use @Image1 for her identity only: same face, skin tone, age, and very long, full dark curls with soft silver at the hairline. Ignore the reference's clothing, background and layout. She wears slim gold hoop earrings and a small gold cross necklace.

The "identity only" sentence matters because her reference is a character sheet; without it, models copy the grid layout or the scrubs she is wearing in it.

**Without a reference.** Use the full trait list above in one flowing sentence, and remind her that a text-only version will look *like* MamaCarrie but won't be exactly her.

If Michelle asks for all-black hair, drop the silver everywhere in the prompt.

## 2. Choose the scene

Follow this order:

1. **What Michelle says** ("make it travel", "put her in the office").
2. **The source prompt's own setting**, when the setting is the point of the prompt: a beach, a rainy street, a kitchen.
3. **A preset below**, when the setting is plain, missing, or wrong for her.

| Preset | Setting | Wardrobe |
|---|---|---|
| **Office** | Elegant executive office, warm wood, tall windows, tidy desk with laptop | Tailored suit in burgundy, cream or charcoal; silk blouse |
| **Podcast** | Warm, luxurious podcast studio, broadcast microphone on a boom arm, soft lamps, burgundy and gold accents | Elegant knit dress, blazer, or silk blouse in burgundy or cream |
| **Studio** | Her creative workspace: desk with two monitors, soft lamp glow, evening light | Relaxed polished look: fine knit, soft cardigan, tailored trousers |
| **Travel** | The destination sets the place and the colors | What a stylish woman would really wear there, in that weather |
| **Lifestyle** | Real everyday places: kitchen, cafe, gym, city street, home | Casual and put together: denim, knitwear, linen, quality activewear |
| **UGC** | Bathroom, kitchen or living room in natural daylight, phone-camera feel | Simple top or robe that doesn't compete with the product |
| **Nurse** | Clean clinic or plain backdrop | Plain ceil-blue scrubs, stethoscope, no logos |

**Color.** Podcast and healing content can use the full burgundy, gold and cream palette. For travel, lifestyle and UGC, let the place set the colors and add **one** burgundy or gold touch (a scarf, a mug, a bag). When everything is burgundy, every post looks like the same post.

**Wardrobe.** Keep the source outfit when the outfit is the point (a fashion prompt) and adapt the fit so it looks elegant and natural on her. Otherwise choose from the preset. Name one clear outfit: garment, color, fabric.

## 3. Convert the prompt

**Keep** what made the prompt worth saving: shot type, camera and lens, movement, lighting, composition, pose, action and timing, mood, color grade, film style, aspect ratio, sound, and the original format. A JSON prompt goes back as JSON, a timed beat sheet stays timed, and flags such as `--ar 4:5` stay.

**Replace**
- Every description of the original person: age, ethnicity, hair, eyes, body, makeup, name. Search the whole prompt, including the negative prompt and later shots, since one leftover "her blonde ponytail" in shot 3 will undo the swap.
- "He/him" subjects become MamaCarrie, with wardrobe and props adjusted to suit.
- Names of celebrities, influencers or other creators, including "in the style of [creator]". Describe the visual style in plain words instead.
- Other people's handles, watermarks and logos. Brand names too, unless Michelle is promoting that brand.
- Words that fight her look: "flawless porcelain skin", "20-year-old", "anti-aging perfect skin". Use real-skin language.
- Sexualized posing or clothing. Keep the glamour; make it elegant.

**Check for**
- **Several people.** MamaCarrie takes the lead role. Keep the others clearly different from her so the model doesn't copy her face onto them. Never put two of her in one frame unless the concept needs it.
- **Children.** Never turn a child into MamaCarrie or the reverse. She can be the grandmother, aunt or mentor beside them, with the child fully and ordinarily dressed.
- **Reference numbers.** If the source already uses `@Image1` for a product or place, make MamaCarrie `@Image1`, renumber the rest, and update every mention.
- **Negative prompts.** Remove anything that would erase her: "wrinkles", "gray hair", "dark skin", "curly hair".
- **Physical sense.** Long curls react to wind and water; clothes match the weather; an intense stunt becomes something that reads as believable for her unless the fantasy is the point.
- **Dialogue and on-screen text.** Rewrite lines in her voice: warm, wise, direct, a little playful, standard English with no slang such as "ain't". Keep quoted text short. Suggest adding long text in Canva or CapCut, since generators misspell it.
- **Bo or her bag.** If she wants her German Shepherd, Bo, or her own handbag, ask for that photo as its own reference. Don't invent how they look.

**Match the tool.** Keep the source tool's syntax unless Michelle names another.

| Tool | How to point to her |
|---|---|
| Seedance, Muse, and most reference-based tools | `@Image1`, in upload order |
| Nano Banana, GPT Image, Seedream | "the woman in the first attached image" |
| Midjourney | keep the flags; tell her to add her character reference in Midjourney |
| Image-to-video from a finished MamaCarrie still | don't re-describe her; say "her face, hair, outfit and jewelry stay exactly the same throughout" and write only motion, camera and sound |

**Heads-up for Seedance:** Seedance 2.6 on fal.ai has refused a realistic MamaCarrie still as a starting image because she looks like a real person. Mention that in one line when she names it, and suggest another image-to-video model such as Muse Video 2, which accepted the same photo.

## 4. Output

Keep the reply this lean, since she copies it straight into another app:

````
**Scene:** Travel · **Made for:** Nano Banana · **Attach:** 1) MamaCarrie character sheet

```
[the complete converted prompt, ready to paste]
```

**Changed:** [one short line: who, outfit, setting]
**Kept:** [one short line: camera, light, mood]
````

Put only the prompt in the code block, with nothing left to fill in. Then offer one useful next step in a single sentence, such as a second scene version or a caption.

- **Several prompts pasted:** convert all of them, numbered, each in its own code block.
- **"Give me options":** write up to three versions in different presets.
- **"Generate it":** make it only if an image or video tool is connected, and give the cost first when it isn't trivial.

Before sending, reread the finished prompt once and ask: is any trace of the original person left, and would someone who loved the original still recognize its look?

## Example

**Michelle pastes:** "Cinematic portrait of a 25 year old blonde model with blue eyes and flawless skin, red slip dress, sitting in a Paris cafe at golden hour, 85mm, f/1.4, shallow depth of field, film grain --ar 4:5"

**Scene:** Travel (kept Paris) · **Made for:** Midjourney · **Attach:** 1) MamaCarrie as your character reference

```
Cinematic portrait of a Black woman in her mid-fifties with warm medium-brown skin, natural smile lines, and very long, full dark curls with soft silver at the hairline, slim gold hoop earrings and a small gold cross necklace, sitting in a Paris cafe at golden hour, wearing an elegant burgundy silk midi dress, calm and quietly amused, real skin texture, 85mm, f/1.4, shallow depth of field, film grain --ar 4:5
```

**Changed:** the model is now MamaCarrie; the red slip dress became a burgundy silk midi
**Kept:** Paris, golden hour, 85mm f/1.4, film grain, 4:5
