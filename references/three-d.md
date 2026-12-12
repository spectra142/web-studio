# 3D worlds (Track B+)

The most ambitious sites aren't pages with a 3D object on them. They're **one 3D world the visitor travels through**, where every page is a place in it. This file is the recipe, learned from a real build (a 10-page brand site for a pocket synthesizer). Use it when the brief is a product, a launch, or anything people should *explore*, and the user wants maximum impact.

It's Track B (React) plus three.js. Don't attempt it in Track A beyond a single object.

## Stack

```bash
npm i three @react-three/fiber @react-three/drei @react-three/postprocessing zustand
npm i @react-three/rapier        # only if something needs real physics (confetti, falling, collisions)
```
Versions verified: three 0.187, @react-three/fiber 9.8, drei 10.7, postprocessing 3.2, rapier 2.2, zustand 5.1. If the console shows a `THREE.Clock` deprecation warning, pin `three` to the last version without it (the reference build pinned `0.182`).

## The pattern

### 1. One persistent canvas
Mount a single `<Canvas>` in the root layout, behind all pages (`position:fixed; inset:0; z-index:0; aria-hidden`), and keep it mounted across route changes. Pages render their HTML on top. Moving between pages never reloads the 3D scene; the camera *flies* instead.

### 2. Pages are stations
A plain data file maps each route to a camera shot and an object pose:
```ts
type Shot = { pos: [number,number,number]; look: [number,number,number]; shift?: number } // shift: horizontal framing offset
type Pose = { pos: V3; rot: V3; scale: number; exploded: number; visible: boolean; float: boolean }
export const STATIONS = {
  home:    { shot: { pos: [0, 2.8, 9],   look: [0, 0.2, 0] },              pose: pose({ pos: [0, 1.05, 0] }) },
  product: { shot: { pos: [4.6, 3.2, 6.2], look: [0, 0.6, 0], shift: .16 }, pose: pose({ rot: [.2, -.7, 0] }) },
  // …one per route; distant stations make flights feel like travel
}
```
- On route change, a camera rig animates from the current shot to the new one along an arc (~1.4s, eased), and lerps the object to its new pose.
- Back/forward animate too. Normalise trailing slashes, because static exports add them.
- Keep world state (station, shot, pose, quality, sound on/off) in a small zustand store that both the canvas and the pages read.

### 3. Build models in code, not files
With no `.glb` downloads, nothing breaks and the bundle stays small:
- Make the object from primitives (`RoundedBox`, extrusions, instanced pads and knobs) grouped into named layers, so you can explode, highlight and X-ray them.
- Draw labels, screens and PCB patterns on a `<canvas>` and use it as a `CanvasTexture`.
- Light it with drei `<Environment>` made of `<Lightformer>` panels instead of an HDRI file.
- Use a GLB only when the user provides one, or when you model one yourself with Sculta (below) because the object can't be built from primitives.

### 3b. Custom models with Sculta (optional, for precise hard-surface objects)
When primitives in R3F aren't enough (a real product body with bevels, cut-outs, threads, engraved text, a logo in 3D), model it with **Sculta**. It's a ~1.7 MB pure-Rust headless modelling engine built for AI agents, a lightweight alternative to scripting headless Blender. You write a short declarative pipe language (`box(4,2,0.4) | bevel(…) | cut(cyl(0.5,1))`) and it exports a watertight `.glb`.

- **Official sources only:** repo [`wrong-nebula/sculta`](https://github.com/wrong-nebula/sculta) (formerly "Forma") and npm package `sculta-3d` (maintainer `wrongnebula`). The project is young (first release December 2026) and has many look-alike forks; at least one relabels its GPL code as MIT. Don't install from forks or mirrors.
- **Installing it is the user's call.** It runs third-party code on their machine. Offer the command and let them run it, or run it only with their OK:
  ```bash
  npx -y sculta-3d spec          # prints the ~500-token language reference: read it before writing any model
  ```
  MCP (4 tools: `eval`, `inspect`, `tx`, `export`): add `{"command": "npx", "args": ["-y", "-p", "sculta-3d", "sculta-mcp"]}` as an MCP server named `sculta`.
- **Workflow:**
  1. Keep the model's source in the project, e.g. `models/device.sculta`, so it can be regenerated and edited later.
  2. Build it with checks and a preview:
     `npx -y sculta-3d eval --strict --critique --out public/models/device.glb --render models/device.png models/device.sculta`
     `--strict` rolls back approximate booleans instead of shipping broken geometry; `--critique` runs its geometry lint.
  3. Look at the PNG preview (4 views, no GPU needed) before using the model. Fix and re-run until it reads right.
  4. Use `mat("name", color=(r,g,b), metallic=…, roughness=…)` for PBR materials, `unwrap()` for UVs if you'll texture it, and `| decimate(0.5)` if the mesh is heavy for the web. `.glb` exports in metres.
  5. Load it in R3F with drei's `useGLTF("/models/device.glb")`. Keep a primitive version as the fallback while it loads.
- **Licence:** Sculta is **GPL-3.0-or-later**. Use it as a **build tool**: ship the exported `.glb`, not the engine. Don't bundle the `sculta-3d` WASM into a website's code unless the user is fine with the GPL's terms for that code.
- **Claims:** its speed and accuracy numbers (≈80× faster than headless Blender, ≈530× smaller, higher pass rates for AI models) are the project's own benchmarks, not independently verified.
- **Organic shapes** (characters, sculpted forms): use Blender through an MCP connection if one is available. Sculta is for precise, mechanical, product-like parts.

### 4. Make the product playable
The strongest signature is letting visitors *use* the thing: a playable instrument (Web Audio), a configurator with live price and colour swaps, an exploded view, a raycast "click a part" filter. Interaction beats animation.

## Performance (non-negotiable)

- **Start the world after the page:** mount the `<Canvas>` on `requestIdleCallback` (fallback: `setTimeout(…, 200)`) so text and buttons paint and respond first.
- **Warm up shaders:** `gl.compileAsync(scene, camera)` before the first frame, so shader compilation doesn't freeze the page.
- **Lazy-load per-page 3D** with `next/dynamic` so three.js stays out of the initial bundle.
- **Quality tiers** (`high | medium | low`):
  - start from a quick GPU guess;
  - adjust live with drei `<PerformanceMonitor onDecline onIncline onFallback>`;
  - give users a manual override in the footer.
- **What each tier controls:** DPR (2 → 1.5 → 1), antialiasing, particle counts, contact shadows, post-processing (off on low).
- **Quiet pages:** use `frameloop="demand"` (render only when something changes) on pages where the 3D just sits there, such as articles.
- **Clean up:** dispose geometries, materials and textures when stations unmount. A dev-only `window.__app = { memory: () => gl.info.memory }` hook lets tests check for GPU leaks.

## Fallbacks and accessibility

- **No WebGL:** detect it, skip the canvas, and render a static image or CSS version of the object (the reference build had a `StaticDevice`). The site must still work fully.
- **`prefers-reduced-motion`:** cut camera flights to quick fades, turn off particles and floating, and keep interactions.
- **Real HTML:** all text, controls and forms are real HTML over the canvas, never only in 3D. 3D-only interactions (click a part) also get a plain button list.
- **Sound:** off by default, with a visible toggle. Start the audio context only after a user gesture.

## Layout: keep 3D out of the text (the bug to check)

The real build's only visible flaw was 3D colliding with text. The object sat behind filter chips on phones, and poked into the nav on article pages. Rules:
- Every station defines a **text-safe zone**. Desktop: shift the object sideways with the shot's `shift` (mirrored for right-to-left languages) so copy and subject sit on opposite sides.
- **Phones get their own framing:** a smaller scale, the object above or below the copy (never behind interactive controls), or hidden on pages where it adds nothing.
- Never let the object overlap the nav or any button. Interactive elements always win.
- Check **every page at 375px** in the screenshot sheet specifically for 3D/text overlap.

## Ambition budget for a world
One world across the whole site, plus **one** signature per page (flight, exploded view, playable demo, physics moment). The world is the shared signature, so individual pages stay calm.
