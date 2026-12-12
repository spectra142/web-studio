# Motion system

Motion is what separates "nice" from "unbelievable". It's also what breaks pages most often. This file says which library does what, gives tested recipes, and lists the guardrails.

## Pick the library by job, not by habit

| Job | Use | Why |
|---|---|---|
| Timelines, scroll-linked scenes, pinning, text splitting, layout morphs | **GSAP** 3.15 (+ ScrollTrigger, SplitText, Flip) | The most reliable sequencing on the web. Free for all sites, plugins included ([licence](https://gsap.com/standard-license)). Works in both tracks. |
| Smooth, weighted scrolling | **Lenis** 1.3 | Runs on native scroll, so sticky, anchors and find-in-page keep working. Syncs with ScrollTrigger. Use it on almost every cinematic site. |
| React enter / exit / layout animations | **motion** (`motion/react`) | `AnimatePresence`, `layout`, gestures. Track B only. |
| Physics: drag, fling, hover tilt, things that should feel springy | **react-spring** (`@react-spring/web` 10) | Spring physics, interruptible by default. Track B only. |

Never load two libraries for the same job (GSAP *and* motion for scroll reveals, or Lenis *and* ScrollSmoother).

## Choreography rules

- **One signature, then quiet support.** One big moment (a pinned scroll story, a masked headline, a WebGL hero). Everything else is small reveals and hovers.
- **Order on load:** nav → eyebrow → headline → sub → CTA → secondary strip. Steps 80–150ms apart, everything settled by ~1.5s.
- **Eases:** entrances `power3.out` / `expo.out` (CSS `cubic-bezier(.22,1,.36,1)`); state changes `power2.inOut`; scrubbed scroll `none`.
- **Durations:** hovers 0.2–0.35s; reveals 0.6–1s; hero sequence ≤ 1.5s total; scroll scenes take as long as the scroll.
- **Move less than you think:** reveals travel 20–40px; scale 0.96→1; never animate width/height/top/left (use transforms and opacity).
- **Text:** animate lines or words behind a mask, not single letters (except one short word). Keep it real HTML text.

## Recipes (vanilla; for React wrap them in `useGSAP(() => {…}, { scope })`)

All recipes assume the Track A skeleton in [stacks.md](stacks.md): GSAP, plugins registered, Lenis on the GSAP ticker, inside `mm.add(…)` for reduced motion.

### 1. Masked headline reveal (SplitText)
```js
SplitText.create('.hero h1', {
  type: 'lines,words', mask: 'lines', autoSplit: true,   // re-splits on resize/font load
  onSplit: self => gsap.from(self.lines, { yPercent: 110, duration: 1, ease: 'expo.out', stagger: 0.09, delay: 0.2 })
});
```
`autoSplit` + returning the tween from `onSplit` keeps it correct after fonts load and on resize. SplitText adds ARIA so screen readers still read the sentence.

### 2. Load sequence
```js
gsap.timeline({ defaults: { ease: 'power3.out', duration: 0.9 } })
  .from('.nav', { yPercent: -100, autoAlpha: 0 })
  .from('.hero [data-reveal]', { y: 24, autoAlpha: 0, stagger: 0.1 }, '-=0.6')
  .from('.hero-media', { scale: 1.08, autoAlpha: 0, duration: 1.6 }, 0);
```

### 3. Reveal everything below the fold
```js
gsap.set('[data-reveal]:not(.hero [data-reveal])', { y: 30, autoAlpha: 0 });
ScrollTrigger.batch('[data-reveal]:not(.hero [data-reveal])', {
  start: 'top 88%', once: true,
  onEnter: els => gsap.to(els, { y: 0, autoAlpha: 1, duration: 0.8, ease: 'power3.out', stagger: 0.08 })
});
```

### 4. Pinned scroll story (the classic "insane" moment)
```js
const tl = gsap.timeline({
  scrollTrigger: { trigger: '.story', start: 'top top', end: '+=250%', scrub: 1, pin: true, anticipatePin: 1 }
});
tl.to('.story .layer-1', { yPercent: -30, opacity: 0 })
  .from('.story .layer-2', { yPercent: 40, opacity: 0 }, '<')
  .to('.story .media', { scale: 1.25, borderRadius: 0 }, '<');
```
Use for: product reveals, "how it works", before/after, a scaling media frame that becomes full-screen.

### 5. Horizontal scroll gallery
```js
const track = document.querySelector('.h-track');
gsap.to(track, {
  x: () => -(track.scrollWidth - innerWidth), ease: 'none',
  scrollTrigger: { trigger: '.h-wrap', start: 'top top', end: () => '+=' + (track.scrollWidth - innerWidth), scrub: 1, pin: true, invalidateOnRefresh: true }
});
```
Desktop only: register it in a `mm.add('(min-width: 900px)', …)` block and let phones swipe a normal scroll-snap row.

### 6. Parallax depth
```js
gsap.utils.toArray('[data-speed]').forEach(el => gsap.to(el, {
  yPercent: -15 * parseFloat(el.dataset.speed), ease: 'none',
  scrollTrigger: { trigger: el, start: 'top bottom', end: 'bottom top', scrub: true }
}));
```

### 7. Scroll-filled manifesto (words light up as you read)
```js
SplitText.create('.manifesto p', { type: 'words', onSplit: self =>
  gsap.fromTo(self.words, { opacity: 0.15 }, { opacity: 1, stagger: 0.1, ease: 'none',
    scrollTrigger: { trigger: '.manifesto', start: 'top 70%', end: 'bottom 60%', scrub: true } })
});
```

### 8. Magnetic button / cursor follower
```js
document.querySelectorAll('[data-magnetic]').forEach(btn => {
  const x = gsap.quickTo(btn, 'x', { duration: 0.4, ease: 'power3' }), y = gsap.quickTo(btn, 'y', { duration: 0.4, ease: 'power3' });
  btn.addEventListener('pointermove', e => { const r = btn.getBoundingClientRect(); x((e.clientX - r.left - r.width / 2) * 0.3); y((e.clientY - r.top - r.height / 2) * 0.3); });
  btn.addEventListener('pointerleave', () => { x(0); y(0); });
});
```
Only under `(hover: hover)`.

### 9. Layout morph (Flip): filters, expanding cards, grid ↔ list
```js
const state = Flip.getState('.grid .card');
grid.classList.toggle('is-list');
Flip.from(state, { duration: 0.6, ease: 'power2.inOut', stagger: 0.03, absolute: true });
```
Load `Flip.min.js` and register `Flip`.

### 10. Count-up stats
```js
gsap.utils.toArray('[data-count]').forEach(el => gsap.from(el, {
  textContent: 0, duration: 1.6, ease: 'power2.out', snap: { textContent: 1 },
  scrollTrigger: { trigger: el, start: 'top 85%', once: true }
}));
```
Give the element `font-variant-numeric: tabular-nums` so it doesn't jitter.

### React-only extras
```tsx
// spring hover tilt (react-spring)
import { useSpring, animated, to } from '@react-spring/web'
const [s, api] = useSpring(() => ({ rotateX: 0, rotateY: 0, scale: 1 }))
<animated.div style={{ transform: to([s.rotateX, s.rotateY, s.scale], (x, y, k) => `perspective(800px) rotateX(${x}deg) rotateY(${y}deg) scale(${k})`) }}
  onPointerMove={e => { const b = e.currentTarget.getBoundingClientRect(); api.start({ rotateY: (e.clientX - b.left - b.width / 2) / 20, rotateX: -(e.clientY - b.top - b.height / 2) / 20, scale: 1.03 }) }}
  onPointerLeave={() => api.start({ rotateX: 0, rotateY: 0, scale: 1 })} />
```
```tsx
// enter/exit (motion)
import { AnimatePresence, motion } from 'motion/react'
<AnimatePresence initial={false}>{open && <motion.div initial={{ opacity: 0, y: 8 }} animate={{ opacity: 1, y: 0 }} exit={{ opacity: 0, y: 4 }} />}</AnimatePresence>
```

## Guardrails (check every one)

- **Reduced motion:** everything lives inside `gsap.matchMedia()`. The reduced branch shows final states, destroys Lenis and drops scrubbing and pinning.
- **Never stuck hidden:** hide with `.js [data-reveal]{visibility:hidden}` only when JS runs, reveal with `autoAlpha`, and keep the 2.5s `setTimeout` fail-safe. Web Animations need `fill:'backwards'` with the final state in CSS, plus a `finish()` timer (see SKILL.md lessons).
- **Refresh after layout changes:** call `ScrollTrigger.refresh()` after fonts load and after images above a pinned section load. Pinned sections need fixed-size media (`width`/`height` or `aspect-ratio`).
- **One frame loop:** Lenis on the GSAP ticker with `autoRaf: false`. Two drivers make scrolling jumpy.
- **Mobile:** no pinning longer than ~150% on phones, no horizontal-scroll hijack, no cursor effects on touch. Check scrolling with a real swipe, not just screenshots.
- **Heavy effects** (WebGL, canvas, video scrub): start them only when visible (IntersectionObserver), pause offscreen, cap device pixel ratio at 2, and give phones a lighter fallback.
- **Performance budget:** transforms and opacity only; `will-change` only on the element that's moving, and only while it moves.
