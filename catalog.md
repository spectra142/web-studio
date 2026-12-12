# Source catalog

Every source the web-studio skill can pull from, grouped by what it provides. Each entry says **when to pick it**, **how to get assets from it** and **license**. Licenses change: if an asset page shows different terms, the page wins.

Pin exact versions on CDN links. The versions below were verified when this file was written; bump them to the current release on npm if you need newer features.

This file covers media, icons, fonts, colour and templates. Animated component libraries (React Bits, Watermelon, Uilora, Galaxy, shadcn) are in [references/components.md](references/components.md); animation libraries (GSAP, Lenis, react-spring, motion) are in [references/motion.md](references/motion.md); inspiration galleries and outside AI tools (Godly, Tweakit, Kombai) are in [references/inspiration.md](references/inspiration.md).

## Adding a source

To add a site, put it in the matching numbered section below, or start a new section if none fits. Copy this template, then add a row to the **Quick pick table** at the end and the site's name to the `description` list in SKILL.md:

```markdown
### Site name — domain.com
- **Pick when**: the job it does better than the others in its section.
- **How**: the tested way to get assets: search URL pattern, API endpoint and key name, CDN link with a pinned version, or "browse and copy".
- **License**: what it allows, and whether attribution is required.
```

Before adding a site, check that it is free to use, is reachable, and that its license allows use on a commercial site.

---

## 1. Templates and site starters

### HTML5 UP — html5up.net
- **Pick when**: you want a polished, responsive, plain HTML/CSS layout fast (portfolios, personal sites, small businesses, single-page sites).
- **How**: browse html5up.net, open a template, download the zip from `https://html5up.net/<template>/download`. Strip what you don't need, restyle to the design direction.
- **License**: CC BY 3.0. Keep the "Design: HTML5 UP" credit in the footer or CREDITS.md.

### Start Bootstrap — startbootstrap.com
- **Pick when**: the stack is Bootstrap, or you need admin dashboards, agency, business or blog layouts.
- **How**: every template is on GitHub: `git clone https://github.com/StartBootstrap/startbootstrap-<name>` (e.g. `startbootstrap-agency`, `startbootstrap-creative`, `startbootstrap-sb-admin-2`). Browse names at startbootstrap.com/themes.
- **License**: MIT.

### Cruip — cruip.com
- **Pick when**: Tailwind SaaS / startup landing pages with a modern, premium feel.
- **How**: free templates on GitHub under `github.com/cruip` (e.g. `cruip/tailwind-landing-page-template`, `cruip/open-react-template`). Also cruip.com/tutorials for single components.
- **License**: free templates are GPL-3.0 or MIT per repo; check the repo's LICENSE file.

### Tailwind Toolbox — tailwindtoolbox.com
- **Pick when**: simple Tailwind landing pages, starters and admin templates in plain HTML.
- **How**: templates on GitHub under `github.com/tailwindtoolbox`.
- **License**: MIT.

### Webflow — webflow.com/templates (filter: Free)
- **Pick when**: the user builds or will build in Webflow.
- **How**: you cannot export a free template as code without a paid plan. Recommend a specific free template by name and link, and give the user the design direction (palette, fonts, section order, copy) to apply in the Designer. Otherwise use templates only as layout inspiration.

### Framer — framer.com/marketplace (filter: Free)
- **Pick when**: the user builds or will build in Framer.
- **How**: same as Webflow: recommend a template, hand over the design direction and copy.

### Figma Community — figma.com/community
- **Pick when**: you want a UI kit, wireframe kit or full design to base the site on, or the user wants a mock-up before code.
- **How**: search figma.com/community for "<industry> landing page", "UI kit", "wireframe kit". If Figma tools (Figma MCP) are available, duplicate the file and read it with them; otherwise use it as visual reference.
- **License**: per file, shown on the file's page (often CC BY 4.0).

---

## 2. UI component libraries

Pick **one** library per project that matches the stack. Do not mix Bootstrap and Tailwind.

### Tailwind CSS — tailwindcss.com
- **Pick when**: default for new static sites; maximum design freedom.
- **How (prototype / single file)**: `<script src="https://cdn.tailwindcss.com/3.4.16"></script>` and configure colors/fonts via `tailwind.config = {...}` in a script tag. For production, use the Tailwind CLI or Vite build instead of the CDN.
- **Free component patterns**: tailwindui.com free samples (tailwindui.com/components, items without a lock), plus the libraries below.
- **License**: MIT.

### daisyUI — daisyui.com
- **Pick when**: Tailwind project that wants ready-made, themeable components with very little markup (buttons, cards, navbars, modals, drawers), and quick theme switching.
- **How**: `<link href="https://cdn.jsdelivr.net/npm/daisyui@4.12.14/dist/full.min.css" rel="stylesheet">` with the Tailwind 3 CDN above. Components at daisyui.com/components. Define a custom theme with the project palette.
- **License**: MIT.

### Flowbite — flowbite.com
- **Pick when**: Tailwind project needing interactive components (dropdowns, modals, carousels, datepickers, tabs) and full page sections (flowbite.com/blocks has some free).
- **How**: `<link href="https://cdn.jsdelivr.net/npm/flowbite@2.5.2/dist/flowbite.min.css" rel="stylesheet">` and `<script src="https://cdn.jsdelivr.net/npm/flowbite@2.5.2/dist/flowbite.min.js"></script>`. Copy markup from flowbite.com/docs.
- **License**: MIT (core library).

### Bootstrap — getbootstrap.com
- **Pick when**: user wants Bootstrap, or a Start Bootstrap template is the base.
- **How**: `<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">` and `<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>`. Override `--bs-*` CSS variables to apply the palette; never ship default Bootstrap blue.
- **License**: MIT.

### shadcn/ui — ui.shadcn.com
- **Pick when**: React / Next.js project. Best-in-class accessible components you own in your codebase.
- **How**: `npx shadcn@latest init`, then `npx shadcn@latest add button card dialog …`. Theme via CSS variables in `globals.css`. Also ui.shadcn.com/blocks for full sections.
- **License**: MIT.

### Uiverse — uiverse.io
- **Pick when**: you want a standout micro-element: a special button, toggle, loader, checkbox, card hover, input. Use for 1–3 signature moments, not for every component.
- **How**: search uiverse.io (e.g. uiverse.io/buttons, uiverse.io/loaders), open an element, copy its HTML + CSS (or Tailwind) and recolor to the palette.
- **License**: MIT.

---

## 3. Photos and video

### Unsplash — unsplash.com
- **Pick when**: high-end, artistic, editorial photography. Best for hero and mood images.
- **How (no key, tested)**: open `https://unsplash.com/s/photos/<query-with-dashes>?orientation=landscape&license=free` in a browser (`license=free` hides paid Unsplash+ photos), then run this in the page to list photo id, photographer and description in one go:
  `[...document.querySelectorAll('figure')].map(f=>{const i=f.querySelector('img[src*="images.unsplash.com/photo-"]');const u=f.querySelector('a[href^="/@"]')?.getAttribute('href');return i&&i.src.split('?')[0].split('/').pop()+' | '+u+' | '+i.alt}).filter(Boolean)`
  Then hotlink with size params: `https://images.unsplash.com/photo-<id>?w=1920&q=80&auto=format&fit=crop`. Hotlinking means nothing is downloaded. Direct scripted requests to Unsplash's internal endpoints may be blocked; use the browser.
- **How (with key)**: `UNSPLASH_ACCESS_KEY` → `GET https://api.unsplash.com/search/photos?query=<q>&orientation=landscape&per_page=20` with header `Authorization: Client-ID <key>`. Getting a key needs a confirmed account email, then unsplash.com/oauth/applications → New Application → tick the 4 guidelines, accept the API terms, name and describe the app. Demo apps get 50 requests/hour.
- **License**: Unsplash License: free for commercial use, no attribution required (credit appreciated). API terms require hotlinking the returned URLs and crediting the photographer when you use the API.

### Pexels — pexels.com
- **Pick when**: broad, natural, people-and-business photos; **also the best free source for stock video** (hero background loops).
- **How**: browse `https://www.pexels.com/search/<query>/` or `https://www.pexels.com/search/videos/<query>/`. Note: as of December 2026 Pexels has paused issuing new API keys, so expect to browse unless a key already exists. With a key (`PEXELS_API_KEY`): `GET https://api.pexels.com/v1/search?query=<q>&orientation=landscape` and `GET https://api.pexels.com/videos/search?query=<q>`, header `Authorization: <key>`. For video, choose the ~1280–1920px wide file, keep it short and muted with a poster image.
- **License**: Pexels License: free for commercial use, no attribution required.

### Pixabay — pixabay.com
- **Pick when**: you also need vectors, illustrations or music/sound, or Unsplash/Pexels lack the subject.
- **How**: browse `https://pixabay.com/images/search/<query>/`. With a key (`PIXABAY_API_KEY`): `GET https://pixabay.com/api/?key=<key>&q=<q>&image_type=photo&orientation=horizontal`; videos at `/api/videos/`. The key is shown on pixabay.com/api/docs/ when signed in. Download files into the project (with the user's OK): Pixabay does not allow permanent hotlinking, and API image URLs expire after 24 hours.
- **License**: Pixabay Content License: free for commercial use, no attribution required.

**Image search tips**: build queries from subject + mood + light + composition, e.g. "coffee shop interior warm light", "minimal desk flat lay top view", "team meeting candid natural light". Prefer images with negative space for hero text. Keep all photos in one mood; apply the same CSS treatment (overlay, filter, radius) to all.

---

## 4. Illustrations

Use one illustration family per site.

### unDraw — undraw.co/illustrations
- **Pick when**: clean, flat, friendly illustrations for tech, SaaS, empty states, feature sections.
- **How**: search on the site, set the accent color picker to the brand primary, download SVG. If you have the SVG already, replace the default accent `#6c63ff` with the brand color.
- **License**: unDraw License: free for commercial use, no attribution required.

### Storyset — storyset.com
- **Pick when**: richer, scene-based illustrations in several styles (Rafiki, Bro, Amico, Pana, Cuate), some animated.
- **How**: search, customize colors on the site, download SVG / animated.
- **License**: free with attribution ("Illustrations by Storyset", linking storyset.com).

### Open Peeps — openpeeps.com
- **Pick when**: hand-drawn people, avatars, testimonial portraits with personality.
- **How**: download the library from the site; mix-and-match pieces.
- **License**: CC0 (public domain).

### Humaaans — humaaans.com
- **Pick when**: flat, colorful mix-and-match people for friendly product sites.
- **How**: download from the site.
- **License**: CC0 (via the site's stated license; check on download).

### DrawKit — drawkit.com
- **Pick when**: polished illustration packs (outline, flat, 3D-style) with consistent sets for a whole site.
- **How**: drawkit.com/free-icons and free illustration packs on the site.
- **License**: DrawKit free license: commercial use allowed; check each pack's page.

---

## 5. Icons

**Default: Iconify**, because it searches every set below in one place and serves any icon as SVG.

### Iconify — iconify.design (200k+ icons, 150+ sets)
- **Search**: `GET https://api.iconify.design/search?query=<q>&limit=50` (add `&prefix=lucide` to stay in one set). Browse at icon-sets.iconify.design.
- **Use as web component**: `<script src="https://code.iconify.design/iconify-icon/2.1.0/iconify-icon.min.js"></script>` then `<iconify-icon icon="lucide:shopping-cart" width="24"></iconify-icon>`.
- **Use as raw SVG** (best for performance, inline it): `https://api.iconify.design/<prefix>/<name>.svg?color=%23hex`, e.g. `https://api.iconify.design/lucide/house.svg`.
- **Set prefixes**: `heroicons`, `lucide`, `ph` (Phosphor), `tabler`, `fa6-solid` / `fa6-regular` / `fa6-brands` (Font Awesome), `simple-icons` (brand logos), `mdi`.
- **License**: per set; the ones below are all free for commercial use.

### Heroicons — heroicons.com
- **Pick when**: Tailwind projects; clean outline/solid UI icons. MIT. Copy SVG from the site or use `heroicons:` in Iconify.

### Lucide — lucide.dev
- **Pick when**: general UI, consistent 2px stroke, very large set. ISC license.
- **How**: `<script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>`, `<i data-lucide="menu"></i>`, then `lucide.createIcons()`. React: `lucide-react`.

### Phosphor — phosphoricons.com
- **Pick when**: you want one icon family with 6 weights (thin → bold, fill, duotone) to match a type style. MIT.
- **How**: `<script src="https://unpkg.com/@phosphor-icons/web@2.1.1"></script>`, then `<i class="ph ph-house"></i>` (`ph-bold`, `ph-duotone`, … for weights).

### Tabler Icons — tabler.io/icons
- **Pick when**: dashboards and dense UIs; 5000+ consistent stroke icons. MIT.
- **How**: `<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@3.19.0/dist/tabler-icons.min.css">`, then `<i class="ti ti-home"></i>`.

### Font Awesome Free — fontawesome.com
- **Pick when**: you need brand/social icons or the user already uses Font Awesome. Icons CC BY 4.0, fonts SIL OFL, code MIT.
- **How**: `<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">`, then `<i class="fa-solid fa-house"></i>`.

---

## 6. Fonts

### Google Fonts — fonts.google.com
- **How**: `<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin><link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">`. Load only the weights you use.
- **License**: SIL OFL / Apache, free for commercial use.

### Fontshare — fontshare.com
- **Pick when**: you want distinctive, less-overused faces (Satoshi, General Sans, Clash Display, Cabinet Grotesk, Switzer, Gambetta, Zodiak).
- **How**: `<link href="https://api.fontshare.com/v2/css?f[]=clash-display@600,700&f[]=satoshi@400,500&display=swap" rel="stylesheet">`.
- **License**: ITF Free Font License, free for commercial use.

**Proven pairings by style** (display / text):
- Editorial, luxury: Fraunces / Inter · Playfair Display / Source Sans 3 · Gambetta / Satoshi
- Modern tech, SaaS: Clash Display / Satoshi · Inter Tight / Inter · Space Grotesk / IBM Plex Sans
- Warm, organic, food: DM Serif Display / DM Sans · Recoleta-style → Fraunces / Nunito Sans
- Bold, brutalist: Archivo Black / Archivo · Cabinet Grotesk / General Sans
- Playful, friendly: Bricolage Grotesque / Plus Jakarta Sans · Fredoka / Nunito
- Retro: Syne / Manrope · Righteous / Poppins

---

## 7. Color and backgrounds

### Coolors — coolors.co
- **Pick when**: always, to build and share the palette.
- **How**: there is no free API; derive the palette yourself (brand primary from the industry and personality, accent at roughly a complementary or split-complementary hue, neutrals tinted toward the primary) and give the user the shareable link: `https://coolors.co/<hex1>-<hex2>-<hex3>-<hex4>-<hex5>` (hex without `#`). Browse coolors.co/palettes/trending for inspiration.

### Haikei — haikei.app
- **Pick when**: you want wave, blob, layered peaks, blurry gradient or low-poly SVG backgrounds and section dividers.
- **How**: Haikei is an interactive web app without an API. Either tell the user which generator and settings to use, or hand-write an equivalent SVG in the palette colors (a wave divider is one `<path>`; a blurred gradient is 2–4 circles with `filter: blur()`).

### Hero Patterns — heropatterns.com
- **Pick when**: subtle repeating background textures (dots, topography, circuit, etc.).
- **How**: pick a pattern on the site, set foreground color and opacity, copy the generated CSS `background-image: url("data:image/svg+xml,...")`.
- **License**: CC BY 4.0. Credit "Hero Patterns by Steve Schoger".

---

## 8. Animation

### LottieFiles — lottiefiles.com/free-animations
- **Pick when**: one hero or empty-state animation, animated icons, loaders. Keep to 1–3 per page.
- **How**: find a free animation, use its public `.lottie` or `.json` URL (or download into `assets/`). Player: `<script src="https://unpkg.com/@lottiefiles/lottie-player@2.0.8/dist/lottie-player.js"></script>` then `<lottie-player src="assets/anim.json" background="transparent" speed="1" loop autoplay></lottie-player>`. Many animations let you edit colors on the site before download; match the palette.
- **License**: Lottie Simple License on free animations: free for commercial use, attribution appreciated.

### Animate.css — animate.style
- **Pick when**: simple entrance/attention animations without JS libraries.
- **How**: `<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css">`, then `class="animate__animated animate__fadeInUp"`. Trigger on scroll with a small `IntersectionObserver` that adds the classes when the element enters the viewport. Shorten durations with `--animate-duration: .6s`. Disable under `prefers-reduced-motion`.
- **License**: Hippocratic License 2.1 (check it suits the project).

---

## Quick pick table

| Need | First choice | Fallbacks |
|---|---|---|
| Whole layout, plain HTML | HTML5 UP | Tailwind Toolbox, Start Bootstrap |
| Whole layout, SaaS / startup | Cruip | Flowbite blocks, shadcn blocks |
| Components, Tailwind | Flowbite | daisyUI, Tailwind UI free |
| Components, React | shadcn/ui | — |
| Signature micro-element | Uiverse | — |
| Hero / mood photo | Unsplash | Pexels, Pixabay |
| Background video | Pexels | Pixabay |
| Illustrations, tech | unDraw | Storyset, DrawKit |
| People / avatars | Open Peeps | Humaaans |
| Icons | Iconify (any set) | Lucide, Phosphor, Tabler, Heroicons, Font Awesome |
| Brand / social logos | Iconify `simple-icons` | Font Awesome brands |
| Fonts | Fontshare (distinctive) | Google Fonts |
| Palette | Coolors link | — |
| Textures | Hero Patterns | — |
| Waves / blobs | Haikei (or hand-written SVG) | — |
| Animation | Animate.css + IntersectionObserver | LottieFiles for one hero moment |
| Mock-up / UI kit | Figma Community | Webflow / Framer templates as reference |
