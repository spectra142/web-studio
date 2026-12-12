# Build tracks

Pick **one** track in Phase 3 and stay on it. Both can reach the same level of polish; they differ in what the user can host and edit.

| | **Track A: Cinematic static** | **Track B: React studio** |
|---|---|---|
| Pick when | No framework named; a landing page, portfolio, small business or launch page; it must open anywhere and host anywhere (Netlify, GitHub Pages, any server). | The user has or wants React / Next.js; app-like interactivity; several pages; they want React Bits, Watermelon or Uilora components. |
| Output | One folder: `index.html` (inline CSS and JS) plus `assets/`. Libraries from pinned CDNs. | A Next.js or Vite project created with the shadcn CLI. |
| Motion | GSAP (+ ScrollTrigger, SplitText, Flip) and Lenis. See [motion.md](motion.md). | GSAP via `@gsap/react`, Lenis via `lenis/react`, `motion` for enter/exit/layout, `@react-spring/web` for physics. |
| Components | Hand-built from MotionSites recipes, Uiverse/Galaxy HTML+CSS, and Watermelon or React Bits *ideas* rebuilt in vanilla. | shadcn + React Bits + Watermelon + Uilora + Galaxy. See [components.md](components.md). |
| Needs | Nothing installed. | Node.js 20+, a shell, a package manager. |

If your environment has no shell (a chat-only AI), you can still use Track B: write the files and give the user the exact commands to run.

---

## Track A: starter skeleton

Every Track A page starts from this. It wires smooth scroll, GSAP and its plugins, reduced-motion handling and the fail-safe so content can never stay hidden.

```html
<!doctype html>
<html lang="en" class="no-js">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Brand · What it is</title>
<meta name="description" content="…">
<link rel="stylesheet" href="https://unpkg.com/lenis@1.3.30/dist/lenis.css">
<style>
  html,body{background:#0b0b0b}            /* first rule: page colour, no white flash */
  .js [data-reveal]{visibility:hidden}     /* hidden only when JS runs; GSAP reveals with autoAlpha */
</style>
</head>
<body>
  …
<script src="https://cdn.jsdelivr.net/npm/gsap@3.15.1/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.15.1/dist/ScrollTrigger.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.15.1/dist/SplitText.min.js"></script>
<script src="https://unpkg.com/lenis@1.3.30/dist/lenis.min.js"></script>
<script>
document.documentElement.classList.replace('no-js', 'js');
gsap.registerPlugin(ScrollTrigger, SplitText);

// one frame loop: GSAP's ticker drives Lenis
const lenis = new Lenis({ autoRaf: false, anchors: true });
lenis.on('scroll', ScrollTrigger.update);
gsap.ticker.add(t => lenis.raf(t * 1000));
gsap.ticker.lagSmoothing(0);

const mm = gsap.matchMedia();
mm.add({ motion: '(prefers-reduced-motion: no-preference)', reduce: '(prefers-reduced-motion: reduce)' }, ctx => {
  if (ctx.conditions.reduce) { lenis.destroy(); gsap.set('[data-reveal]', { autoAlpha: 1 }); return; }
  // …page choreography goes here (recipes in motion.md)
});

// fail-safe: whatever happens, content is visible after 2.5s
setTimeout(() => gsap.set('[data-reveal]', { autoAlpha: 1 }), 2500);
document.fonts?.ready.then(() => ScrollTrigger.refresh());
</script>
</body>
</html>
```

Only load the plugins you use. `Flip.min.js` and `ScrollSmoother.min.js` exist at the same path; never use ScrollSmoother together with Lenis (pick one smooth scroller).

---

## Track B: setup

**New project** (`-t` picks the framework; allowed values: `next`, `vite`, `start`, `react-router`, `laravel`, `astro`):

```bash
pnpm dlx shadcn@latest init -t next --name my-site --no-monorepo -b radix -p nova -y
cd my-site
```

Use `npx shadcn@latest …` if pnpm isn't installed. **Pass `--no-monorepo -b <radix|base|aria> -p <preset>` every time.** Without them the CLI stops at interactive prompts (monorepo?, component library?, preset?), and an agent's shell hangs or exits. `-p nova` is the default preset; all presets get restyled to your tokens anyway.

**After init, fix the template defaults before building:**
- The Vite template wraps the app in a `ThemeProvider` set to `"system"`. For a dark design, set `defaultTheme="dark"` in `main.tsx` and add `class="dark"` and a dark `style="background:…"` to `<html>` in `index.html`, so there's no light flash.
- The template loads Geist through `@fontsource-variable/geist` in `src/index.css`. Replace it with the fonts from your design direction (`--font-sans` in the `@theme` block, plus the font `<link>` in `index.html`).
- Set the real `<title>`, description, Open Graph tags and favicon in `index.html`; the template ships `vite-app` and the Vite logo. Default to `-t next` for marketing sites, and `-t vite` for a single-page site the user will host as static files. In an **existing** React project, run `pnpm dlx shadcn@latest init` inside it instead.

**Motion and scroll:**

```bash
pnpm add gsap @gsap/react lenis          # timelines, scroll, text, smooth scroll
pnpm add motion                          # React enter/exit/layout (only if needed)
pnpm add @react-spring/web               # spring physics for drag/hover/gestures (only if needed)
```

**Component registries:** add these to `components.json` once, so every source installs the same way:

```json
{
  "registries": {
    "@react-bits": "https://reactbits.dev/r/{name}.json"
  }
}
```

Then:

```bash
pnpm dlx shadcn@latest add @react-bits/SplitText-TS-TW                       # React Bits (flavour: JS|TS - CSS|TW)
pnpm dlx shadcn@latest add https://registry.watermelon.sh/r/<slug>.json      # Watermelon (slug from its API)
npx uilora@latest add <component-name>                                       # Uilora (free ones; Pro needs a plan)
```

**Agent connections** (optional, if your client supports MCP): `npx shadcn@latest mcp init --client claude` lets the agent search shadcn-compatible registries, and Watermelon's hosted MCP is `https://mcp.watermelon.sh/mcp` (no key). Both are read-only discovery helpers; the install commands above work without them.

**Smooth scroll in Next.js App Router**, driven by GSAP's ticker:

```tsx
// app/providers/smooth-scroll.tsx
'use client'
import 'lenis/dist/lenis.css'
import { ReactLenis, type LenisRef } from 'lenis/react'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import { useEffect, useRef } from 'react'

gsap.registerPlugin(ScrollTrigger)

export function SmoothScroll() {
  const lenisRef = useRef<LenisRef>(null)
  useEffect(() => {
    const update = (t: number) => lenisRef.current?.lenis?.raf(t * 1000)
    gsap.ticker.add(update)
    gsap.ticker.lagSmoothing(0)
    const lenis = lenisRef.current?.lenis
    lenis?.on('scroll', ScrollTrigger.update)
    return () => gsap.ticker.remove(update)
  }, [])
  return <ReactLenis root options={{ autoRaf: false, anchors: true }} ref={lenisRef} />
}
```

Render `<SmoothScroll />` once in `app/layout.tsx`. Every component that uses GSAP is a client component and animates inside `useGSAP(() => { … }, { scope: ref })`, which cleans up automatically.

**Going further: a 3D world.** For product launches and explorable brands, Track B can carry one persistent three.js world where every page is a camera "station". See [three-d.md](three-d.md).

---

## Ship three outputs (any track that has a build step)

The user shouldn't need a developer to see or host the site. Deliver:

1. **The source:** the project folder with a README (setup, dev, build, test).
2. **A static export:** plain HTML/CSS/JS for any static host (Netlify Drop, Vercel, Cloudflare Pages, GitHub Pages).
   - Next.js: `output: "export"` and `trailingSlash: true` in `next.config.ts` (behind an env flag such as `STATIC_EXPORT=1` so the server build is unaffected), then `next build` writes `out/`. Asset paths are absolute (`/_next/…`), so it must be served from the root of a domain.
   - Vite: `vite build` writes `dist/`. Use `base: "./"` if it might live in a subfolder.
3. **A one-file version** that opens by double-clicking, with no server and no internet:
   ```bash
   npm i -D vite-plugin-singlefile      # 2.3, MIT
   ```
   Vite config: `base: "./"`, `plugins: [react(), tailwindcss(), viteSingleFile()]`, `build.assetsInlineLimit: Number.MAX_SAFE_INTEGER`. Every script, style, font and WASM file is inlined.
   - Use hash routes (`site.html#/pricing`), because a local file can't change its path.
   - For a Next.js project, build a small Vite entry that reuses the same pages and aliases `next/link`, `next/navigation` and `next/dynamic` to tiny stand-ins.

Add an `OPEN-ME.txt` at the top of the delivery that explains the three folders in plain words.

---

**Rules for Track B:**
- Heavy WebGL components (React Bits backgrounds built on three/ogl, Uilora fluid heroes) load with `next/dynamic(() => import(…), { ssr: false })` and only render on screens that can take them. Give phones a still image or a lighter background.
- Keep the hero headline as real HTML text, never inside a canvas, so it's readable, indexable and fast.
- Restyle every installed component to the project's tokens (colours, radii, fonts). Installed defaults are a starting point, not the look.
