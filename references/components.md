# Component sources

Where to get finished, animated UI instead of writing it from scratch. Search here **before** hand-building a section. Then restyle what you install to the project's tokens, because installed defaults are a starting point, not the look.

**Audit every installed component before using it.** It's your code now. Read it and fix:
- **Render gates:** `if (!mounted) return null` with `setMounted` inside `requestAnimationFrame` never renders while the browser pauses frames (background tabs, screenshot tools, some crawlers). Set it directly in `useEffect` instead. (Found in Watermelon `continuous-tabs`.)
- **Semantics:** buttons need `type="button"`; toggles and tabs need `aria-pressed` or `aria-selected`; anything clickable needs a visible focus ring in your accent colour.
- **Narrow screens:** labels inside pills and tabs need `whitespace-nowrap`, and rows that can overflow need `overflow-x:auto` (hide the scrollbar). Check at 375px.
- **Theme:** many components style light mode by default and dark mode with `dark:` classes, which only work when `<html>` has `class="dark"`.
- **Weight:** WebGL components (React Bits backgrounds) should come in through `lazy()`/`next/dynamic` so they become their own small chunk. In testing, Threads became a 12 KB chunk, while GSAP + motion + Radix made a ~530 KB (184 KB gzipped) main bundle.

| Source | What | Stack | Licence | Best for |
|---|---|---|---|---|
| **React Bits** | 215+ animated components and backgrounds | React (JS/TS, CSS/Tailwind) | MIT + Commons Clause | Signature effects: WebGL backgrounds, text animation, galleries, cursors |
| **Watermelon UI** | 849 entries: 516 components, 131 animated, 189 blocks, 12 dashboards | React 19 + Tailwind 4 + motion | MIT | Complete page sections (blocks) and polished product micro-interactions |
| **Uilora** | 378 web components (free + Pro) | Next/React + Tailwind + Framer Motion (some GSAP/three/OGL) | Free components OK commercially; Pro needs a plan | Hero sections, full landing pages, fluid/WebGL backgrounds |
| **Galaxy (Uiverse)** | 3,800 HTML/CSS elements (some Tailwind) | Any (plain HTML/CSS) | MIT, credit appreciated | Buttons, loaders, toggles, inputs, cards: the only source here that works in Track A as-is |
| **shadcn/ui** | Accessible primitives + the registry system the others plug into | React | MIT | Forms, dialogs, menus, tabs: the boring parts done right |

---

## React Bits ([reactbits.dev](https://reactbits.dev))

**Install** (Track B). Flavour suffix is `-JS|TS` then `-CSS|TW`:
```bash
pnpm dlx shadcn@latest add @react-bits/<Name>-TS-TW          # after adding the @react-bits registry to components.json
pnpm dlx shadcn@latest add https://reactbits.dev/r/<Name>-TS-TW.json   # without registry config
```
**Licence:** use in any site or product, including commercial. You may not resell or redistribute the components themselves.

**Track A use:** the free **[Background Studio](https://reactbits.dev/tools/background-studio)** exports any background as code, a high-resolution image or a looping video, so a static page can still have a React Bits background (as a video or image). Also free: **Shape Magic** (logo marks with chrome/glass/neon), **Center Stage** (screenshots → device mock-ups), **Texture Lab** (photo/video effects: halftone, ASCII, glass), **Sound Lab** (UI sounds). These are browser tools, so give the user the link when the agent can't drive a browser.

**Full component list** (pick by name, then read its page for props):
- **Backgrounds (63):** AcidSquares AeroShards Antigravity Aurora Balatro Ballpit Beams ColorBends CRTWarp DarkVeil Dither DotField DotGrid EvilEye FaultyTerminal Ferrofluid FloatingLines FluxLines Galaxy GhostFibers GradientASCII GradientBlinds GradientWaves Grainient GridDistortion GridMotion GridScan Heatwave HoloMosaic Hyperspeed Iridescence LetterGlitch Lightfall Lightning LightPillar LightRays LightTunnel LineSpiral LineWaves LiquidChrome LiquidEther MagicRings MagnetLines MicroSlats MoltenMetal NeonGlyphs Orb Particles PatternWaves PixelBlast PixelSnow Plasma PlasmaWave Prism PrismaticBurst Radar RippleGrid Scanner ShapeGrid ShapeWaves SideRays Silk SlicedWaves SoftAurora Threads Topography Waves WebThreads
- **Text animations (33):** ASCIIText BlurText CircularText CountUp CurvedLoop DecryptedText DepthText EchoText FallingText FoldText FuzzyText GlitchText GradientText MaskedHeading ParticleText RotatingText ScrambledText ScrollFloat ScrollReveal ScrollVelocity ShinyText Shuffle SplitFlapText SplitText StrokeText TechText TextCursor TextLoop TextPressure TextType TrueFocus VariableProximity WarpText
- **Animations (38+):** AnimatedContent BlobCursor ClickSpark Crosshair CrystalizedBall Cubes CursorGrid DitherVeil ElasticMesh ElectricBorder ElectricLogo FadeContent GhostCursor GlareHover GlowCursor GradualBlur HalftoneReveal ImageTrail LaserFlow LogoLoop Magnet MetaBalls MetallicPaint NeonLogo Noise OrbitImages PixelSwap PixelTrail PixelTransition Ribbons RippleDistortion ScrollExpand ShapeBlur SplashCursor StarBorder StickerPeel Strands SwarmCursor TargetCursor
- **Components (48):** AccordionGallery AnimatedList BorderGlow BounceCards BubbleMenu CardNav CardSwap Carousel ChromaGrid CircularCarousel CircularGallery Counter CurvedInput DecayCard DepthCarousel Dock DomeGallery DriftWall ElasticSlider FlexCarousel FlowingMenu FluidGlass FlyingPosters Folder GlassIcons GlassSurface GooeyNav HoloCard InfiniteMenu InfiniteSpiral Lanyard LineSidebar MagicBento Masonry ModelViewer MorphSlider OptionWheel PillNav PixelCard ProfileCard ReflectiveCard ScrollStack SpecularButton SpotlightCard Stack StaggeredMenu Stepper TiltedCard
- **Micro (34):** BellToggle BranchedMenu CallChip CodeSlots CometDial DodgeField FlipCard FlyingButton FolderFloat FuseButton GlideSelect HoldButton JellyRadio LatticeLoader PaperCrumple PeekRating PromptBar PulseHeart RefineFrame RubberSegment ScrubField Shredder SlideCommit SlingButton SloshGauge SpringCheck SquishSwitch StatusMark SwipeRow SwipeToast TearTicket ThoughtLine VoicePill WakeSlider WarmTooltip

**Proven picks by mood:**
- Dark tech / AI: LiquidEther, Galaxy, Hyperspeed, LightRays, Threads, DarkVeil, Beams + DecryptedText or ShinyText.
- Luxury / editorial: Silk, Iridescence, SoftAurora, GradualBlur + SplitText, BlurText, ScrollReveal.
- Playful / creative: Ballpit, MetaBalls, ColorBends + TextPressure, VariableProximity, CurvedLoop, StickerPeel.
- Portfolio / gallery: CircularGallery, DomeGallery, FlyingPosters, CardSwap, ScrollStack, ImageTrail, TiltedCard.
- Nav: PillNav, StaggeredMenu, CardNav, Dock, GooeyNav, FlowingMenu.

Backgrounds and 3D pieces (FluidGlass, Lanyard, ModelViewer, Ballpit…) use three.js or OGL: one per page, lazy-loaded, with a lighter fallback on phones.

---

## Watermelon UI ([ui.watermelon.sh](https://ui.watermelon.sh))

**Search without any account** (public, read-only JSON):
```
https://ui.watermelon.sh/api/catalog/entries?kind=blocks&query=pricing&limit=10
```
`kind` is `components`, `animated-components`, `blocks`, `dashboards` or `templates`. Each entry returns `title`, `description`, `category`, a preview image, `previewUrl` and the exact `installCommand`. Open the `previewUrl` before choosing.

**Install:**
```bash
pnpm dlx shadcn@latest add https://registry.watermelon.sh/r/<slug>.json
```
**MCP** (optional, no key): `https://mcp.watermelon.sh/mcp`, with tools `search`, `get_inspiration`, `get_component` and `compose_page`. `compose_page` proposes a whole landing page from compatible blocks; treat its answer as a draft plan and replace any block that doesn't fit the design direction.

**Best for:** realistic page sections (hero, features, pricing, FAQ, CTA, footer blocks) and product UI with excellent micro-interactions (morphing buttons, fluid tabs, disclosures, docks, inline toasts, sliders).

---

## Uilora ([uilora.com](https://uilora.com))

```bash
npx uilora@latest add <component-name>        # copies the component's source into the project
```
- **Free vs Pro:** the free plan adds free components; Pro components (marked "Pro" on the site, e.g. `interstellar-fluid-hero`, a mouse-reactive cosmic fluid hero built on OGL) need a paid plan. Check the component page first. If it's Pro and the user has no plan, pick a free alternative and say so. Never claim a page uses Pro content it doesn't.
- **Categories:** Crazy Components; Core Landing Pages (Hero Sections, Complete Landing Pages, Startup, SaaS Dashboards, Agency Portfolio, Auth); Backgrounds & Visuals (Backgrounds, Gradient Packs, Blurred, Pattern, Noise Textures); Navigation (Navbar, Footers, Mega Menus, Chat UI); UI (Forms, Buttons, Cards, Toasts, File Uploads, Modals); Grids (Bento, Feature, Gallery, Masonry); Media; Content Blocks; Animations & Motion (Skeletons, Parallax Scroll, Scroll Reveals, Text Animations, Magnetic Cursor, 3D Transforms); Special Elements (Accordions, Tabs, Carousels, Badges, Avatars, Tables).
- **Component pages:** `https://uilora.com/get-started/web/components/<category>/<subcategory>/<name>` list props and notes such as GPU cost.
- Also has React Native components (`npx uilora@latest add marble`) and an MCP server for Cursor/VS Code.

---

## Galaxy / Uiverse ([uiverse.io](https://uiverse.io), [github.com/uiverse-io/galaxy](https://github.com/uiverse-io/galaxy))

3,800 single-file HTML+CSS elements: Buttons 1,231 · Cards 726 · Loaders 718 · Toggle-switches 260 · Inputs 226 · Forms 180 · Checkboxes 171 · Patterns 103 · Radio-buttons 102 · Tooltips 62 · Notifications 23.

- **Find:** search uiverse.io by keyword, or list the repo (`https://api.github.com/repos/uiverse-io/galaxy/git/trees/main?recursive=1`). Each file's first line names the creator and tags, e.g. `<!-- From Uiverse.io by 0x3ther - Tags: simple, button, hover button, tailwind -->`.
- **Get one:** `https://raw.githubusercontent.com/uiverse-io/galaxy/main/<Category>/<file>.html`.
- **Use:** paste the markup and CSS, rename classes to avoid clashes, recolour to the palette, check focus and hover states, and credit "creator on Uiverse.io" in CREDITS.md.
- Use for 1–3 signature micro-elements (the CTA button, the loader, a toggle), not every control on the page.

---

## shadcn/ui ([ui.shadcn.com](https://ui.shadcn.com))

- `init -t <next|vite|start|react-router|laravel|astro>` creates the project (see [stacks.md](stacks.md)); `-b <radix|base|aria>` picks the primitive library; `--monorepo` scaffolds a monorepo.
- `add <name | url | @namespace/name>`. Namespaces are declared under `registries` in `components.json` with a `{name}` placeholder. `--dry-run` and `--diff` preview changes before writing.
- Use shadcn primitives for anything accessibility-heavy (dialog, dropdown, tabs, form fields), then style them to the design direction.
