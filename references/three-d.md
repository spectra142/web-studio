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
- Use a GLB only when the user provides one or the object can't be built from shapes.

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
