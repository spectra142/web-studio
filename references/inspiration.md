# Inspiration and outside tools

Great sites start from great references. This file covers where to look, how to learn from a reference without copying it, and optional outside AI tools to suggest to the user.

## How to use a reference (rules)

1. Look at **3–5** strong sites in the brief's category, then pick **one** to build from (structure, rhythm, signature idea) and at most one more to borrow a single idea from.
2. Write down what makes it work, in values: "headline 120px, tracking −0.04em, bottom-left; full-bleed video; nav is a floating pill; one pinned scroll scene".
3. Rebuild those ideas with the user's brand, copy, palette and media. **Never** copy another site's text, logo, images, brand name or exact code.

## Sources

### MotionSites (if installed as a skill)
Hand-picked, buildable design prompts with real media and a technique library. This is the first choice for structure and signature, because each example is a complete, tested spec. Phase 2 of SKILL.md explains how to use it.

### Godly ([godly.design](https://godly.design))
A daily-curated gallery of the best web design on the internet. Each entry has a screenshot and a link to the live site.
- **Sections:** `/websites` (full sites), `/hero` (hero sections only), `/cta`, `/footer`, `/templates`, `/tools`, `/resources`, `/logos`, `/og-images`, `/icons`.
- **Entries:** `https://godly.design/website/<slug>`, each with an outbound link to the live site.
- **How to use:** for a hero, browse `/hero` and pick 2–3 that match the brief's mood; for a full page, browse `/websites`. Open the live sites to see the motion, since screenshots don't show it. Note the patterns, then close the tab and design.
- **Licence:** it's a gallery of other people's work, so take inspiration only.

### Motion showcases
- **GSAP:** [gsap.com/showcase](https://gsap.com/showcase) (award-winning sites built with GSAP) and [demos.gsap.com](https://demos.gsap.com) (small working demos you can study for a specific effect).
- **Lenis:** [lenis.dev/showcase](https://www.lenis.dev/showcase) (sites with smooth scroll).

### Tweakit ([tweakit.ai](https://tweakit.ai))
A web app catalogue of about 350 ready-made website effects (growing daily) you preview and tweak in an editor: galleries, backgrounds, loading effects, mouse effects, buttons, menus and controls, text effects. It also has free stock image and GIF libraries.
- **What you get:** each asset is self-contained, with no dependencies (browser-native). It's offered for vanilla JS, React and Next.js, and comes with a lifecycle API (`mount<Name>`, `ready`, `update`, `replay`, `pause`, `play`, `getState`, `destroy`), replaceable images and tunable settings. Assets also support reduced motion and work on desktop, tablet and phone. It works in both tracks.
- **Find one:** browse `https://tweakit.ai/storefront/` by category, then open `https://tweakit.ai/en/templates/<slug>/`. The page lists the asset's features, settings and API, and has a live preview at each screen size.
- **Free plan:** 10 credits a day (about 5 assets), no card. Downloading needs the user's account.
- **How to use it here:** when an asset matches the signature you picked, give the user its link to download (signing up and downloading is theirs to do), then wire it in through its `mount…`/`destroy` API. Otherwise, use it for ideas and rebuild the effect with GSAP or a React Bits component.

## Outside AI tools (suggest, never require)

These need the user's own account. Mention them when they fit, give the link or command, and carry on without them. Never create accounts or sign in for the user.

### Kombai ([kombai.com](https://kombai.com))
An "AI design engineer": a design canvas plus code generation in the user's repo, with a "taste agent" for design direction and native Figma import.
- **Ways in:** a desktop app (Windows/macOS/Linux); an IDE extension `kombai.kombai` for VS Code, Cursor, Windsurf and others; plugins for coding agents (`npx skills add kombai-io/agent-plugins --skill work-with-kombai`; Claude Code: search "Kombai" in plugins); an MCP connector `https://agent.kombai.com/mcp` (OAuth) that returns design directions.
- **Free plan:** 300 credits a month. Account required. Figma import and the coding agent are paid features.
- **Suggest it when** the user has Figma designs to turn into code, or wants a second opinion on design direction.

---

## When a source is unreachable
Skip it and use the next one in the same table. Never stall a build on one site. Tell the user in one line which source you skipped.
