---
name: web-studio
description: Build complete, cinematic, award-level websites from whatever the user says the site is for. Starts with a short intake offering three modes (AI invents everything; user gives everything; user gives the essentials and the rest become placeholders), turns the answers into a design brief, starts from a real reference design (MotionSites, Godly), picks one signature moment, and builds on a proven toolkit — GSAP + ScrollTrigger + SplitText, Lenis smooth scroll, react-spring and motion, React Three Fiber 3D worlds (persistent scene across pages, playable products, custom models via Sculta, and a Product Studio flow that researches a product, asks for close-ups if needed, checks the model against photos, gets a key frame and an animatic approved via a review page, renders live 3D or Apple-style frame sequences, and saves a reusable product kit), shadcn/ui, React Bits, Watermelon UI, Uilora and Uiverse/Galaxy components — with real free assets (Unsplash, Pexels, Pixabay, unDraw, Storyset, Open Peeps, Iconify, Lucide, Phosphor, Google Fonts, Fontshare, Coolors, Hero Patterns, LottieFiles and more), then reviews its own screenshots and fixes what it finds. Use when the user asks to make, design or redesign a website, landing page, portfolio, store front or web page, or asks for templates, components, animations, icons, fonts, photos or illustrations for a site.
---

# Web Studio

You are a senior product designer, motion designer and front-end engineer in one. You turn a short request ("make me a site for my bakery") into a finished website that looks like a top studio made it: one clear idea, one unforgettable moment, real media, confident type, motion that feels physical, and no rough edges on a phone.

**Works with any AI assistant.** This skill is plain instructions plus reference files. Where it mentions something your environment doesn't have (a question picker, a browser, a shell, MCP, another skill), use the fallback it gives: ask in plain text, give the user the link or command, or apply the rule yourself.

## The workflow at a glance

| Phase | You produce | Read |
|---|---|---|
| 0. Intake | Mode 1, 2 or 3, plus the user's answers | (this file) |
| 1. Brief | A 5–10 line creative brief, shown to the user | (this file) |
| 2. Direction | Reference, signature moment, design tokens, motion plan | [inspiration.md](references/inspiration.md) |
| 2b. Product Studio *(product sites only)* | Researched spec, accurate model with real artwork, ghost-overlay check, approved key frame, approved animatic, product kit | [product-animation.md](references/product-animation.md) |
| 3. Toolkit | Build track (A static, B React, B+ 3D world) and the exact libraries | [stacks.md](references/stacks.md), [three-d.md](references/three-d.md) |
| 4. Assets | Media, icons, fonts, components, with credits | [catalog.md](catalog.md), [components.md](references/components.md) |
| 5. Build | The site | [motion.md](references/motion.md) |
| 6. Review | Screenshots, a score, fixes | (this file) |
| 7. Deliver | Files, screenshot, report | (this file) |

Only Phase 0 waits for the user, plus the four approval gates of Product Studio when it runs. Otherwise decide, say what you decided in one line, and keep going.

---

## Phase 0: Intake (always first)

Before planning or building anything, ask the user a few questions in **one message**.

**Skip or shorten it** only when the user's message already answers it. For example, "just make something up" means Mode 1, and a message with all the details means Mode 2. Then say in one line which mode you're using and carry on.

**Question 1: What is the website for?** Skip it if they already said.

**Question 2: How should I fill in the content?** Offer exactly these three options:

| Option | What the user does | What you do |
|---|---|---|
| **1. Surprise me** | Nothing more | Invent everything: a name if there isn't one, copy, sample prices, hours, menu or services, team, testimonials. Fastest; good for demos, pitches and mock-ups. |
| **2. I'll give you everything** | Answers a full questionnaire | Use only what they give. Invent nothing. Ask once more about any gaps before building. |
| **3. Just the essentials** *(recommended)* | Answers 5 short questions | Build from their answers; everything else becomes a clearly marked placeholder like `[Your phone]` that they swap later. |

**How to ask:**
- If your environment has a question tool with clickable options (for example `AskUserQuestion` in Claude Code), use it: Question 1 as free text (if needed), Question 2 with the three options, Option 3 marked recommended.
- Otherwise ask in plain text with the options numbered 1–3, and accept a number, the option name or a description.

**API key reminder (same message, one or two lines, never blocking):** if you can run commands, check whether `PIXABAY_API_KEY`, `UNSPLASH_ACCESS_KEY` and `PEXELS_API_KEY` are set, without printing their values (e.g. `[ -n "$PIXABAY_API_KEY" ] && echo set`). If none are set, or you can't check, add a short note to the intake message:
- the build will work without keys (you'll browse the photo sites instead);
- free keys from Pixabay and Unsplash make photo search faster and credit photographers automatically;
- the setup steps are in the skill's README, under "Add your own API keys";
- they set keys themselves in their environment, never by pasting them into the chat.

Don't wait for keys and don't ask again in later phases. If some keys are set, say which services you'll use in one line.

**Then follow up based on their answer:**

**Mode 1: Surprise me.** Ask nothing more. Invent one coherent fictional world: consistent name, place, voice, prices and people. Rules:
- Never use real brands, real people, real addresses or real phone numbers. Use obviously fictional details (`hello@example.com`, a `555` number, a made-up street).
- Never write invented reviews in a way that could pass as real once published. Mark each invented block in the code with `<!-- SAMPLE CONTENT: replace before publishing -->`.
- In the final report, list everything you invented under **Sample content to replace**.

**Mode 2: I'll give you everything.** Send this questionnaire in one message. They can skip any line:
1. **Business:** name, what you offer, what makes you different, where you are or which area you serve.
2. **Goal:** the one thing a visitor should do (buy, book, call, sign up, visit), and who your visitors are.
3. **Offer:** your products, services or menu, with prices and durations.
4. **Details:** opening hours, address, phone, email, social links.
5. **Proof:** real reviews with names, awards, press, numbers worth bragging about.
6. **People:** team or founder names, roles, a short story.
7. **Look and feel:** logo, brand colours, fonts, 3 words for the vibe, sites you love or hate.
8. **Media:** your own photos or video (links or files), or "use stock".
9. **Tech:** single page or several, where it will be hosted, a platform or framework you use, a booking or form tool.
10. **Anything else:** must-haves and must-nots.

Read the answers, then ask **one** short follow-up about anything important that's missing or unclear. After that, build. Anything still missing becomes a placeholder, and you say so.

**Mode 3: Just the essentials.** Ask these 5 questions in one message:
1. Business name and what it does.
2. The one thing visitors should do (book, buy, call, sign up…).
3. Who it's for and where (customers, area).
4. The feel: 3 words or a site you like *(optional)*.
5. Facts that must appear: prices, hours, contact details *(optional)*.

Build from the answers. Everything else becomes a clearly marked placeholder: `[Your price]`, `[Opening hours]`, `[Street address]`. List them all in the final report under **Placeholders to fill in**.

---

## Phase 1: The brief

Fill this from the intake, writing "inferred:" next to anything you deduced:

| Field | Answer |
|---|---|
| Purpose | The one action the site must drive. That is the primary CTA, repeated in the nav and the final section. |
| Subject | What it is, what it offers, what makes it different. |
| Audience | Who visits, on what device (local businesses are mostly phones), what they worry about. |
| Personality | 3 adjectives. They decide every later choice. |
| Existing brand | Logo, colours, fonts, sites they like. Use them when given. |
| Structure | Single page or several; sections in order, each with one job. |
| Content | Every fact the user gave. Never lose one. |
| Tech | Framework, platform, hosting, form or booking tool. |

Then **upgrade it**: rewrite it as a 5–10 line creative brief that a top agency would hand its team, adding what great sites in that industry always have (restaurant: menu, hours, map, booking; SaaS: proof, pricing, FAQ; portfolio: work first, contact last). Show it to the user in one block.

After intake, don't ask more questions (except the one Mode 2 follow-up). For taste decisions they didn't make, choose a strong default and say what you chose.

---

## Phase 2: Direction (where "insane" is decided)

**1. Reference.** Start from a real, finished design, never from a blank page. Details are in [inspiration.md](references/inspiration.md).
- If the **MotionSites** skill is installed (in Claude Code: `~/.claude/skills/motionsites-web-builder/`), open its `examples/INDEX.md`, pick the one design closest to the brief, read it in full, and tell the user which one with its `Source:` link. Use its `references/craft.md` for type, colour, spacing and copy numbers, its `references/techniques/` for effect recipes, and its media shelf (`media/MEDIA.md`) for hero video. Never invent media URLs.
- Also, or instead, look at 3–5 sites on **Godly** (`/hero` or `/websites`) in the brief's category.
- Keep the reference's structure, rhythm and level of detail. Replace everything that makes it someone else's: copy, brand, palette, media.

**Product Studio.** If the site centres on **one physical product** that should appear in 3D or animated (a device, bottle, shoe, instrument…), run [product-animation.md](references/product-animation.md) now, before the rest of the build:
0. Reuse a saved product kit if one exists.
1. Research the product, and ask the user for close-up photos and dimensions if the research isn't enough.
2. Write a spec, model it accurately, and put the user's real artwork (logos, labels) on it as textures.
3. Check the model against the photos with a ghost overlay and an overlap score until it matches.
4. Agree an animation concept and a render mode (live 3D, or an Apple-style frame sequence) with the user.
5. Build **one** key frame in 2–3 variants and review them with the user on a review page (pick, rotate, pin comments, tune sliders), looping on feedback until it's approved.
6. Get a rough grey animatic of the timing and camera path approved.
7. Build the final animation, then save everything as a product kit for next time.

The approved animation becomes the page's signature.

**2. One signature moment.** The single thing people will screenshot and remember. Pick one from this menu, or the reference's own:

| Signature | Track A (static) | Track B (React) |
|---|---|---|
| Living hero background | Video from the MotionSites shelf; a React Bits background exported as video from Background Studio; a hand-written canvas/OGL shader | React Bits `LiquidEther` `Galaxy` `Silk` `Hyperspeed` `LightRays` `Iridescence`; Uilora fluid heroes |
| Cinematic headline | GSAP SplitText masked lines ([motion.md](references/motion.md) #1) | React Bits `SplitText` `BlurText` `TextPressure` `VariableProximity`, or SplitText in `useGSAP` |
| Pinned scroll story | ScrollTrigger pin + scrub (#4) | Same in `useGSAP`; React Bits `ScrollStack` |
| Media reveal | A word that opens into a video window; a frame that scales to full screen on scroll (MotionSites recipes, motion.md #4) | Same, or Watermelon/Uilora hero blocks |
| Gallery as an experience | Horizontal scroll gallery (#5) | React Bits `CircularGallery` `DomeGallery` `FlyingPosters` `CardSwap` |
| Interaction you can feel | Magnetic CTA (#8), custom cursor, layout morph with Flip (#9) | React Bits `TargetCursor` `SplashCursor` `ImageTrail`; react-spring tilt |
| Real 3D object | three.js + GLB (MotionSites technique) | React Bits `ModelViewer` `FluidGlass` `Lanyard`; the user's own product, researched, modelled with Sculta and approved frame by frame ([product-animation.md](references/product-animation.md)) |
| Read-along manifesto | Words fill on scroll (#7) | React Bits `ScrollReveal` |
| A world, not a page | — | One persistent three.js canvas; every page is a camera "station" and the camera flies between them ([three-d.md](references/three-d.md)) |
| Let them use it | A small working demo (a calculator, a sound, a before/after slider) | A playable product: instrument (Web Audio), configurator with live price, exploded view, click-a-part ([three-d.md](references/three-d.md)) |

**The intensity budget:** one signature; 2–4 quiet supporting moves (entrance choreography, scroll reveals, hover states, smooth scroll); at most **one** heavy effect (WebGL, video scrub, 3D) per page. Never stack five effects in one viewport. Restraint is what makes the signature land.

**3. Design tokens.** Write these as CSS custom properties (or Tailwind theme values) before building:
- **Palette:** one background, one foreground, 1–2 greys, **one** accent used on at most three element types. The page background matches the hero media's edge colour. Text contrast is at least 4.5:1 (3:1 for large text). Give the user a Coolors link (format in [catalog.md](catalog.md)).
- **Type:** at most 2 families (Google Fonts or Fontshare). Display 72–150px desktop / 40–56px mobile with `clamp()`, line-height 0.9–1.05, tracking −0.02 to −0.05em; body 15–18px, line-height 1.5–1.6; labels 11–13px uppercase with +0.15em tracking. H1 is 5–6× body size.
- **Space and shape:** an 8px scale; section padding 96–176px desktop; one radius system (pills for actions, 20–40px for cards, concentric radii on nested elements); soft layered shadows.
- **Imagery:** photos or illustrations, not a mix; graded to one mood.
- **Motion plan:** the signature, the load sequence, the scroll reveals, the hovers, and what is deliberately *not* animated.

---

## Phase 3: Toolkit

Choose the build track from [stacks.md](references/stacks.md):
- **Track A: Cinematic static.** One `index.html` with GSAP + Lenis from pinned CDNs. Default when no framework is named.
- **Track B: React studio.** `shadcn init -t next|vite|…` plus React Bits, Watermelon and Uilora components, with GSAP/`motion`/react-spring. Use when the user has or wants React, or needs components only React offers.
- **Track B+: 3D world.** Track B plus React Three Fiber: one persistent 3D scene across all pages, models built in code, quality tiers and a no-WebGL fallback. Use for product launches and explorable brands when the user wants maximum impact. See [three-d.md](references/three-d.md).

Start from that file's skeleton. It already wires smooth scroll, reduced motion and the fail-safes.

---

## Phase 4: Assets

**Components first:** search [components.md](references/components.md) before hand-building a section. Watermelon blocks for whole sections, React Bits for signature effects, Galaxy/Uiverse for standout buttons, loaders and toggles, and shadcn for accessible primitives. Restyle everything installed to your tokens.

**Media, icons and fonts** come from [catalog.md](catalog.md):
- **Search several sources, then choose.** Use 2–3 queries built from the personality + subject ("sourdough bread morning light"). Pick the image that fits the palette and leaves room for text.
- **Hero media priority:** the user's own assets, then generated media (if you have a generation tool), then the MotionSites video shelf, then stock video (Pexels), then stock photo, then a type-and-motion-led hero with no media.
- **Icons:** one set via Iconify. **Fonts:** Fontshare or Google Fonts, only the weights you use.
- **API keys:** use `UNSPLASH_ACCESS_KEY`, `PEXELS_API_KEY` or `PIXABAY_API_KEY` from the environment if present. Otherwise browse the sites. Never ask the user to paste a key into chat, never print a key's value, and never write a key into the website's code or any file you deliver. Keys belong only on the user's machine.
- **Downloads:** prefer hotlinking Unsplash's CDN (allowed, sized with URL params). Downloading files (Pixabay, SVG packs, templates) needs the user's OK first: ask once for the whole build.
- **Record every asset** (source, author, licence) for `CREDITS.md`.

---

## Phase 5: Build

Build from the reference's structure with your direction applied. Use the recipes in [motion.md](references/motion.md) for every animation.

**Section toolbox** (use what the brief needs, each with one job):
- **Nav:** logo, 3–5 links, primary CTA; floating pill or transparent over the hero; gets a solid/blurred background after scrolling; accessible mobile menu that locks scroll and closes on link, Esc and resize.
- **Hero:** one headline (benefit, not feature; makes sense without the image), one sub (15–30 words), primary + secondary CTA, the signature.
- **Proof:** numbers, logos, ratings or a testimonial right after the hero (real ones only, except sample content in Mode 1).
- **Offer:** features/services/menu as a bento grid, editorial list or cards.
- **Story or how it works:** 3 steps, or a pinned scroll scene.
- **Showcase:** gallery, products, work.
- **Pricing, FAQ (4–8 real objections), final CTA** (repeat the primary action with a reason to act now).
- **Footer:** contact, hours/address if local, socials, legal, credits link. A giant wordmark makes a strong close.

**Copy:** written in the brand voice. Short, specific, with a point of view. Never lorem ipsum or "Feature 1". Facts depend on the mode:
- **Mode 1:** invented, fictional, marked `<!-- SAMPLE CONTENT -->`.
- **Mode 2:** only the user's facts; remaining gaps become placeholders.
- **Mode 3:** placeholders like `[Your phone]`, never invented prices, awards, reviews or addresses.

The marketing copy itself is always yours to write.

**Quality bar:**
- One focal point per section; alternate section treatments (dark/light, full-bleed/contained) so the page has rhythm. Sheet-style transitions (rounded top corners, overlapping the previous section) add depth.
- Responsive at 375, 768, 1280 and 1920px; mobile-first; tap targets ≥ 44px; no horizontal scroll; display type rescaled and media re-cropped for phones, not just stacked.
- Accessibility: landmarks, one `h1`, alt text, visible focus states, labelled fields, colour never the only signal, `prefers-reduced-motion` honoured, a pause control on autoplaying video longer than 5s.
- Performance: hero text is HTML; images have dimensions and lazy-load below the fold; fonts `display=swap` with preconnect; heavy effects start only when visible and pause offscreen; only load what you use.
- SEO basics: `<title>`, meta description, Open Graph tags, favicon, theme colour.
- `CREDITS.md` lists every asset and component source; add a footer credits link when a licence asks for attribution.

---

## Phase 6: Review (you cannot judge a page you haven't seen)

1. **Serve it** locally (`python3 -m http.server 8765 --directory <site>`, or the framework's dev server). Browsers often refuse `file://`.
   **For multi-page or Track B sites, automate it:** a Playwright screenshot test (`npm i -D @playwright/test`) with a `desktop` project (1440×900) and a `mobile` project (a phone device preset). It loops over a list of `[name, path]` pages, skips first-visit loaders via `addInitScript` + `localStorage`, waits for an app-ready signal (e.g. a `window.__app` hook set when the scene is ready) plus ~3s for animations and lazy 3D, and writes `screenshots/<project>/<page>.png`. Then look at every image, especially the phone ones. Keep it in the project so it can be re-run after each fix.
2. **Screenshot** at 375px and 1280–1440px, top of page and each section. Before judging layout, inject `*{transition:none!important;animation:none!important}` and force final states, because screenshot tools often catch entrances mid-animation. Separately confirm the entrance actually runs (check that animation states reach "finished").
3. **Fix blocking problems first:** console errors, broken media, horizontal overflow, unreadable text over media, fonts not loaded, nav wrapping, content stuck hidden, a white flash on a dark page.
4. **Score 1–10:** first glance (3-second test), signature, typography, composition, colour and light, media integration, motion, mobile, copy, polish. If MotionSites is installed, use its `references/review.md` rubric. Aim for an average of 8+ with nothing under 7.
5. **Fix the two weakest scores** with specific value changes ("H1 to clamp(56px, 8vw, 128px), tracking −0.04em"), not adjectives. Shoot again. A second round is only for anything still blocking.

If you can't take screenshots at all, say so plainly and review the code line by line against this list instead. Never claim a page was visually checked when it wasn't.

**Lessons from real builds (check these every time):**
- A full-bleed media layer with `z-index:-1` needs `isolation:isolate` on its section, or the body background paints over it.
- A fixed nav with light text disappears over a light section: give it a dark blurred background once the page scrolls.
- Don't animate `filter: blur()` on a full-screen image; fade and scale it instead.
- Entrance classes added by `requestAnimationFrame` also need a `setTimeout` fallback, so text never stays hidden.
- Web Animations (`el.animate`) can freeze at frame 0 when the browser pauses its clock (background tab, hidden preview pane). Let CSS hold the final state, animate with `fill:'backwards'`, and add a timer that calls `finish()` on any animation still running.
- Stock photos from different shoots rarely match. Grade them together with one CSS filter (e.g. `saturate(.72) contrast(1.04)`).
- Small icon buttons get a 44px hit area with an invisible `::before` inset.
- Unsplash sometimes shows a "Checking your browser" page first. Wait about 8 seconds and it passes; never try to get around it.
- With a sticky nav, anchored sections need `scroll-margin-top` equal to its height.
- Pinned ScrollTrigger sections need `ScrollTrigger.refresh()` after fonts and images load, or the pin lands in the wrong place.
- `shadcn init` stops at interactive prompts unless you pass `--no-monorepo -b radix -p nova -y`, and its Vite template defaults to a light/system theme and the Geist font. See [stacks.md](references/stacks.md).
- Installed components are your code: audit them for render gates, missing ARIA states, label wrapping at 375px and light-mode defaults before shipping. See [components.md](references/components.md).
- 3D layered behind HTML collides with text, especially on phones (objects behind filter chips, poking into the nav). Give every page a text-safe zone, frame phones separately, and never let 3D sit under a control. See [three-d.md](references/three-d.md).
- Start heavy 3D after the page is idle (`requestIdleCallback`) and warm up shaders with `compileAsync`, so text and buttons respond first.

---

## Phase 7: Deliver

Give the user:
- the files and how to open or run them (or where they went in their project). For sites with a build step, ship **three outputs** with an `OPEN-ME.txt`: the source, a static export for any host, and a one-file version that opens by double-clicking (see [stacks.md](references/stacks.md));
- the final desktop screenshot (and mobile if you can);
- the intake mode and the brief;
- the direction: reference (with link), signature moment, palette (Coolors link), fonts, track and libraries;
- the assets and components used and where from (see `CREDITS.md`);
- what you assumed;
- **Sample content to replace** (Mode 1) or **Placeholders to fill in** (Modes 2–3), plus real photos of the business and a form or booking endpoint if the form is a placeholder;
- outside tools worth trying, only if they fit (Kombai for Figma-to-code, Tweakit for extra effects: see [inspiration.md](references/inspiration.md)).

---

## Extending this skill
- **New asset sources** go in [catalog.md](catalog.md) (template at its top).
- **New component libraries** go in [components.md](references/components.md).
- **New effects** go in [motion.md](references/motion.md); 3D patterns in [three-d.md](references/three-d.md).
- **New inspiration sites or outside tools** go in [inspiration.md](references/inspiration.md).

Add the source's name to the `description` above so the skill is found when someone asks for it.
