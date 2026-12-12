# Product Studio: from a product name to an approved 3D animation

Use this flow when the site centres on **one physical product** (a gadget, bottle, shoe, instrument, device) and the user wants it shown in 3D or animated. It turns "make a site for my product" into an accurate model and an animation the user has signed off on, one frame at a time, the way a film studio works: research → model → check against reality → one approved frame → rough animatic → final.

Unlike the rest of the skill, this flow has **approval gates**. It stops and waits for the user at:
- **Gate 1:** if details are missing;
- **Gate 2:** the concept and the render mode;
- **Gate 3:** the key frame;
- **Gate 4:** the animatic.

Don't skip them. A wrong shape or a wrong camera path ruins everything built on top of it.

```
Step 0 Product kit exists? ─yes→ load it, skip to what changed
Step 1 Research → Gate 1 enough detail? ─no→ ask for photos/dimensions → (repeat)
Step 2 Spec → Step 3 Model → 3b Photo textures → 3c Ghost-overlay accuracy check (repeat until it matches)
→ Gate 2 concept + render mode (live 3D or frame sequence)
→ Step 4 Key frame (2–3 variants) → Gate 3 review page: pick, rotate, pin comments, tune sliders → fix → (repeat)
→ Step 5 Storyboard → Gate 4 grey animatic: timing and camera path → fix → (repeat)
→ Step 6 Final animation, placed on the page → Phase 6 review → Step 7 Save the product kit
```

---

## Before you start: rights

Ask (or confirm from the intake) that the product is **the user's own** or one they're authorised to market. Don't model and animate someone else's branded product, logo or trade dress for a site that isn't theirs, and only put artwork from photos (logos, labels) on the model when it's the user's own. If it isn't theirs, offer a generic or fictional product in the same category.

## Step 0: Look for a product kit

If the project (or the user) already has `product-kit/<product-slug>/` from an earlier build (see Step 7), load it: spec, model source, textures, approved materials, key frames and feedback log. Ask only what's changed (a new colour, a new part, a new page) and restart from the first step that change affects. This turns a second site, a campaign page or a colour variant into minutes instead of a whole new loop.

---

## Step 1: Research the product

Search everything you can about it (web search, the official site, retailer listings, spec sheets, manuals, press kits, reviews, teardown videos):

| Collect | Why |
|---|---|
| Exact dimensions (W × H × D, weight) | The model's proportions |
| Parts and features (buttons, ports, lids, seams, screens, labels) | What to model and what can move in the animation |
| Materials and finishes (matte/gloss, metal, glass, fabric, texture) | PBR materials (`metallic`, `roughness`, colour) |
| Colours and variants (with hex values if listed) | The palette and any colour switcher |
| Printed artwork (logo, label, icons, text on the product) | Photo textures in Step 3b |
| Reference images from several angles | Shape accuracy, for your eyes only |
| What makes it special (the one feature to show off) | The animation's story |

Save what you found to `product/spec.md` with a source link for each fact. Reference images are for studying the shape and checking accuracy only: **never put other people's product photos on the site**, and never invent specs.

## Gate 1: Is there enough to model it accurately?

You need, at minimum: overall dimensions (or one known measurement plus clear proportions), straight-on views of front, back, sides and top, and close-ups of every detail visible in the hero shot.

**If anything is missing, stop and ask the user, being specific:**
- **The photos:**
  - straight-on (not angled) front, back, left, right, top and bottom;
  - close-ups of the buttons, ports, logo and label areas;
  - a plain background, even light and no harsh reflections, with the product filling the frame;
  - a ruler or a known object for scale if dimensions aren't published.

  The straight-on views matter because Step 3c compares the model against them.
- **Artwork:** the original logo/label files (SVG or high-resolution PNG) if they have them. That's sharper than anything cropped from a photo.
- **Measurements:** for example "overall width, height and depth in mm, and the diameter of the dial".
- **Materials,** if photos don't show it: for example "is the case anodised aluminium or plastic?".

Use the question tool if available, otherwise a numbered list. When they reply, check again, and repeat until you have enough. Products that don't exist publicly yet always need this.

## Step 2: The product spec

Turn the research and photos into `product/spec.md`:
- dimensions in mm;
- a parts list with each part's shape, size, position and material;
- colours as hex;
- what can move or separate (for exploded views);
- where each piece of printed artwork sits;
- the hero feature.

Show the user a 5–8 line summary and note anything you estimated rather than measured.

## Step 3: Build the model

- **Precise, hard-surface products** (devices, bottles, tools, furniture): write the model in Sculta (see [three-d.md](three-d.md#3b-custom-models-with-sculta-optional-for-precise-hard-surface-objects)), one named part per real part so parts can move independently. Use real millimetre dimensions with `units("mm")`, and `unwrap()` the parts that will carry textures.
- **Organic or soft products** (shoes, plush, food, cosmetics with complex curves): use Blender through MCP if available, or ask the user for a 3D file or photogrammetry scan.

### 3b. Put the user's real artwork on it (photo textures)
Printed details make a model look real. Redrawn ones look fake.
1. **Get the artwork:** use the original files if the user has them. Otherwise crop each label/logo area from the close-up photos and flatten it with a perspective correction, e.g. ImageMagick `magick in.jpg -distort Perspective '<4 source corners> <4 target corners>' -crop … out.png`.
2. **Clean it up:**
   - remove the background (transparent PNG);
   - colour-correct it to the product's real colours;
   - make it square, 1024 or 2048 px.
3. **Apply it in three.js:**
   - for small flat or gently curved areas (a logo, a sticker, an icon), use drei's `<Decal position rotation scale map={texture} />` on the part's mesh;
   - for a full wrap (a bottle label), use a texture on the unwrapped part's UVs.

   Set `texture.colorSpace = SRGBColorSpace` and match roughness to the real print (glossy label vs matte print).
4. Never apply artwork the user doesn't own (see Rights).

### 3c. Ghost-overlay accuracy check (before the user sees anything)
Compare the model against reality, automatically:
1. **Render the model** from the same view as each straight-on photo: an orthographic camera for front/side/top, with the same framing and a transparent background.
2. **Overlay** each render on its photo two ways:
   - **50% opacity**, to see it;
   - **difference blend**, where mismatched edges glow and matching areas go black.

   For example:
   These ImageMagick 7 commands are tested:
   ```bash
   W=$(magick identify -format %w photo.jpg); H=$(magick identify -format %h photo.jpg)
   magick render.png -resize "${W}x${H}!" render-fit.png
   magick photo.jpg render-fit.png -compose difference -composite diff.png
   magick photo.jpg \( render-fit.png -channel A -evaluate multiply 0.5 +channel \) -compose over -composite ghost.png
   ```
3. **Score it:** compare silhouettes, i.e. the product's outline masked out of the photo and the render's alpha. Aim for an overlap (IoU) of **≥ 0.95** on front and side views, and check that every feature (button, port, edge) lands within about 1% of the product's width.
   ```bash
   magick photo.jpg -colorspace gray -threshold 60% -negate photo-mask.png   # dark product on a light background; tune the % per photo
   magick render-fit.png -alpha extract -threshold 50% render-mask.png
   I=$(magick photo-mask.png render-mask.png -compose multiply -composite -format "%[fx:mean]" info:)
   U=$(magick photo-mask.png render-mask.png -compose lighten  -composite -format "%[fx:mean]" info:)
   python3 -c "print('IoU', round($I/$U, 3))"
   ```
   For a light product on a dark background, drop `-negate`. For busy backgrounds, mask the product first (or ask for plain-background photos).
4. **Fix and repeat** until it matches. Keep the overlay images. They also show the user how accurate the model is.

Angled photos can be matched too: adjust the camera's angle and field of view until the outlines line up. Straight-on views are faster and more reliable.

## Gate 2: Pick the concept and the render mode

Think of **2–3 concepts**, each built around the hero feature, and describe each in two lines with the camera moves. For example:
1. **Reveal:** out of darkness, a rim light traces the silhouette, then it turns to face you as the headline lands.
2. **Exploded:** on scroll the parts separate in layers with labels, showing what's inside, then click back together.
3. **In use:** the product does its thing (a lid opens, a dial turns, the screen wakes) as the visitor scrolls.

Recommend one, and agree **where it goes**: hero, a pinned scroll section, a product page, or stations of a 3D world.

Also agree the **render mode**:

| | **Live 3D** (React Three Fiber) | **Frame sequence** (Apple-style) |
|---|---|---|
| What it is | The model renders in the browser in real time | ~100–180 pre-rendered images that play as you scroll |
| Best for | Interaction: rotate it, configure colours, click parts, playable demos | The most photo-real look and the smoothest playback on every phone |
| Cost | GPU work on the visitor's device; needs quality tiers and fallbacks | Download size (~4–10 MB, lazy-loaded); not interactive |
| Text overlap risk | Higher (3D moves around the text) | Low (frames are designed with the text space built in) |

Recommend frame sequence for pure storytelling scroll animations, and live 3D when visitors should interact. They mix well: a frame-sequence hero plus a live 3D configurator further down.

## Step 4: Build the key frame, in 2–3 variants

Build the single most important frame of the chosen concept, usually the hero shot, **at full quality and in place on the page**: real lighting, materials, artwork, background, camera angle and the page's copy around it. Make **2–3 variants** that differ in one dimension each, for example angle, lighting mood or finish, so the user can choose instead of describing. Screenshot each at desktop and phone size.

Don't build any other frames yet.

## Gate 3: The review page

Make the user's review fast and precise with a local page, `product/review.html`. Serve it like the site, or publish it as a private page if your environment can.
- **Variants side by side:** the 2–3 key-frame screenshots (desktop and phone) with "Pick this one" buttons.
- **Rotate it:** the current `.glb` in Google's `<model-viewer>` (Apache-2.0):
  ```html
  <script type="module" src="https://ajax.googleapis.com/ajax/libs/model-viewer/4.4.0/model-viewer.min.js"></script>
  <model-viewer src="product.glb" camera-controls auto-rotate shadow-intensity="1" exposure="1"></model-viewer>
  ```
- **Pin comments:** click anywhere on a variant screenshot to drop a numbered pin with a text box ("this edge is too round", "logo too small").
- **Live tuning sliders** for body colour, metalness, roughness, exposure and light angle. Wire them to `<model-viewer>`, e.g. `mv.model.materials[i].pbrMetallicRoughness.setBaseColorFactor([r,g,b,1])`, `.setMetallicFactor(x)`, `.setRoughnessFactor(x)` and `mv.exposure = x`. The user sees changes instantly.
- **Copy my feedback:** one button that copies the chosen variant, every pin as a numbered comment and the final slider values as JSON. The user pastes it into the chat. That works with any AI, even without special tools. If the page can store data (a hosted page with storage), save it there instead.

Then:
- **Approved** → Step 5.
- **Not approved** → restate the fixes as a numbered list. Apply the pins as fixes and the slider values directly as material settings, re-render the variants and update the page.

Repeat as many rounds as it takes. Keep a change log in `product/feedback.md` so fixes never regress. If the same detail fails twice, ask for a close-up photo of it.

## Step 5: Storyboard

Define every key frame of the animation as data in `product/keyframes.json`:
- camera position and target;
- product pose and exploded amount;
- lit parts and screen state;
- the on-screen text and its safe zone.

Use 4–8 key frames for a scroll animation, 2–4 for a hero loop. This is the same station pattern as in [three-d.md](three-d.md). Render each key frame at final quality and show them together as one contact sheet.

## Gate 4: The animatic (rough motion preview)

Before final polish, play the **whole** animation roughly:
- **Look:** the model in a plain grey clay material, no post-processing, low resolution, with simple text placeholders.
- **Motion:** the real camera path and timing between the key frames.
- **Formats:** a scrollable local page, plus a short screen recording if you can make one. A frame sequence can preview at about 30 frames instead of the full set.

Ask about **motion only**:
- Is the pace right?
- Does anything move too fast, too slow or the wrong way?
- Does each moment line up with the right text?
- Is it the right length of scroll?

Fix the keyframes and timing, and repeat until approved. Camera paths are cheap to change here and expensive later.

## Step 6: Final animation, placed on the page

**Live 3D:**
- Tween between key frames with GSAP + ScrollTrigger: scrub camera and pose with `scrub: 1`, pinned to the section. Use a timeline for a hero loop. Recipes are in [motion.md](motion.md).
- Apply the [three-d.md](three-d.md) performance and fallback rules (idle start, quality tiers, the approved key frame as the static no-WebGL and reduced-motion image).

**Frame sequence:**
1. **Render the frames:**
   - Add a `window.__setProgress(t)` hook to the scene that jumps the animation to `t` (0–1).
   - Use Playwright to step `t` across N frames (~120 for a section, ~180 for a long story) and screenshot the canvas each time.
   - Render two sets: desktop (~1600 px wide) and phone (~900 px, framed for portrait).
2. **Compress:** convert to WebP (`magick f.png -quality 72 f.webp`). Aim for about 40–60 KB per frame and **≤ 8 MB per set**. Drop frames before dropping quality.
3. **Play them on scroll:**
   - Draw the frames on a `<canvas>`, choosing the frame from ScrollTrigger progress: `index = Math.round(progress * (N - 1))`.
   - Show frame 0 immediately, then preload the rest in order once the section is near.
   - MotionSites' "Scroll-scrubbed video with canvas frame cache" technique has a tested loader, if installed.
4. **Fallback:** reduced motion and low-memory devices get the approved key frame as a single image.

**Both modes:** every key frame keeps its text-safe zone on desktop and phone, then run the normal Phase 6 review, including the phone screenshot sheet.

## Step 7: Save the product kit

Save everything to `product-kit/<product-slug>/` so the next build starts from the finished model:

```
product-kit/<slug>/
  README.md          what's here and how to rebuild it
  spec.md            dimensions, parts, materials, colours, sources
  model/             Sculta source (or Blender file) + exported .glb
  textures/          cleaned artwork (decals, label wraps)
  materials.json     approved colours, metalness, roughness, exposure (from the review sliders)
  keyframes.json     approved camera and pose data
  approved/          the approved key frame (desktop + phone), storyboard sheet, ghost overlays
  feedback.md        every round of feedback and what changed
```

Tell the user where it is, and mention that reusing it skips the research and modelling next time. If your environment has persistent memory, note the kit's location there too.

## Deliver
On top of the normal Phase 7 report:
- the product kit;
- the render mode used;
- the accuracy scores from the ghost overlays;
- the review page (so they can keep tuning colours later).
