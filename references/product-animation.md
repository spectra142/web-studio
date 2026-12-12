# Product Studio: from a product name to an approved 3D animation

Use this flow when the site centres on **one physical product** (a gadget, bottle, shoe, instrument, device) and the user wants it shown in 3D or animated. It turns "make a site for my product" into an accurate 3D model and a scroll animation the user has signed off on, one frame at a time.

Unlike the rest of the skill, this flow has **approval gates**: it stops and waits for the user at Gate 1 (if details are missing), Gate 2 (concept) and Gate 3 (the key frame). Don't skip them. A wrong product shape ruins everything built on top of it.

```
Step 1 Research → Gate 1 enough detail? ─no→ ask for photos/dimensions ─┐
        ▲                                                                 │
        └─────────────────────────────────────────────────────────────────┘
Step 2 Product spec → Step 3 Model → Gate 2 pick a concept
→ Step 4 Key frame → Gate 3 approve? ─no→ ask what to change → fix → re-render ─┐
        ▲                                                                       │
        └───────────────────────────────────────────────────────────────────────┘
→ Step 5 Storyboard (all frames) → Step 6 Animate and place it → Phase 6 review
```

---

## Before you start: rights

Ask (or confirm from the intake) that the product is **the user's own** or one they're authorised to market. Don't model and animate someone else's branded product, logo or trade dress for a site that isn't theirs. If it isn't theirs, offer a generic or fictional product in the same category instead.

---

## Step 1: Research the product

Search everything you can about it (web search, the official site, retailer listings, spec sheets, manuals, press kits, reviews, teardown videos):

| Collect | Why |
|---|---|
| Exact dimensions (W × H × D, weight) | The model's proportions |
| Parts and features (buttons, ports, lids, seams, screens, labels) | What to model and what can move in the animation |
| Materials and finishes (matte/gloss, metal, glass, fabric, texture) | PBR materials (`metallic`, `roughness`, colour) |
| Colours and variants (with hex values if listed) | The palette and any colour switcher |
| Reference images from several angles | Shape accuracy, for your eyes only |
| What makes it special (the one feature to show off) | The animation's story |

Save what you found to `product/spec.md` with a source link for each fact. Reference images are for studying the shape only: **never put other people's product photos on the site**, and never invent specs.

## Gate 1: Is there enough to model it accurately?

You need, at minimum: overall dimensions (or one known measurement plus clear proportions), views of front, back, sides and top, and close-ups of every detail that's visible on the hero shot.

**If anything is missing, stop and ask the user, being specific:**
- **The exact photos you need:** for example "front, back, left, right, top and bottom, plus close-ups of the buttons, the charging port and the logo area". Ask for photos on a plain background with even light, the product filling the frame, and a ruler or a known object for scale if dimensions aren't published.
- **The exact measurements you need:** for example "overall width, height and depth in mm, and the diameter of the dial".
- **What it's made of,** if photos don't show it: for example "is the case anodised aluminium or plastic?".

Use the question tool if available, otherwise a numbered list. When they reply, check again, and repeat until you have enough. Products that don't exist publicly yet (prototypes, unreleased items) will always need this.

## Step 2: The product spec

Turn the research and photos into `product/spec.md`:
- dimensions in mm;
- a parts list with each part's shape, size, position and material;
- colours as hex;
- what can move or separate (for exploded views);
- the hero feature.

Show the user a 5–8 line summary and note anything you estimated rather than measured.

## Step 3: Build the model

- **Precise, hard-surface products** (devices, bottles, tools, furniture): write the model in Sculta (see [three-d.md](three-d.md#3b-custom-models-with-sculta-optional-for-precise-hard-surface-objects)), one named part per real part so parts can move independently. Use real millimetre dimensions with `units("mm")`.
- **Organic or soft products** (shoes, plush, food, cosmetics with complex curves): use Blender through MCP if available, or ask the user for a 3D file or photogrammetry scan.
- **Check accuracy before anyone sees it:** render 4 views (`--render`) and compare them side by side with the reference photos. Fix proportions and details yourself first.

## Gate 2: Pick an animation concept

Think of **2–3 concepts**, each built around the hero feature, and describe each in two lines with the camera moves. For example:
1. **Reveal:** out of darkness, a rim light traces the silhouette, then it turns to face you as the headline lands.
2. **Exploded:** on scroll the parts separate in layers with labels, showing what's inside, then click back together.
3. **In use:** the product does its thing (a lid opens, a dial turns, the screen wakes) as the visitor scrolls.

Recommend one and ask the user to choose. Also agree **where it goes**: hero, a pinned scroll section, a product page, or several stations of a 3D world.

## Step 4: Build ONE key frame

Build the single most important frame of the chosen concept, usually the hero shot, **at full quality and in place on the page**:
- the real lighting, materials, background, camera angle and the page's copy around it;
- served in the browser and screenshotted at desktop **and** phone size.

Don't build any other frames yet.

## Gate 3: The approval loop

Show the user both screenshots and ask targeted questions rather than "do you like it?":
- **Shape:** are the proportions and details accurate? Anything missing or wrong?
- **Materials and colour:** does the finish look right (shine, texture, colour)?
- **Composition:** is the angle, size and position right? Does the text read well against it?
- **Mood:** is the lighting and background right for the brand?

Then:
- **Approved** → Step 5.
- **Not approved** → ask what to change, restate the fixes as a numbered list, apply them, re-render the same frame and show it again.

Repeat as many rounds as it takes. Keep a short change log in `product/feedback.md` so fixes never regress. If the same detail fails twice, ask for a close-up photo of it.

## Step 5: Storyboard the remaining frames

Now define every key frame of the animation as data (camera position/target, product pose, exploded amount, lit parts, screen state, text on screen). Use the station pattern in [three-d.md](three-d.md):
- 4–8 key frames for a scroll animation;
- 2–4 for a hero loop.

Render each key frame and show them together as one contact sheet. Matching the approved frame's look, these normally go through, but give the user one chance to flag a frame before you animate.

## Step 6: Animate and place it

- Tween between key frames with GSAP + ScrollTrigger: scrub the camera and pose values with `scrub: 1`, pinned to the section. Use a timeline for a hero loop. Recipes are in [motion.md](motion.md).
- Place it where Gate 2 agreed. Apply the [three-d.md](three-d.md) performance and fallback rules (idle start, quality tiers, a static image of the approved key frame as the no-WebGL and reduced-motion fallback).
- Keep 3D out of the text: every key frame needs its text-safe zone on desktop and phone.
- Then run the normal Phase 6 review, including the phone screenshot sheet.

## Deliver
On top of the normal Phase 7 report:
- `product/spec.md`;
- the model source (`models/product.sculta` or the Blender file) and the exported `.glb`;
- the approved key frame PNG;
- the storyboard sheet;
- `product/feedback.md`.

The user can then change the product (a new colour, a new part) and re-run from Step 3.
