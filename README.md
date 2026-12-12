# Web Studio

An AI skill that builds cinematic, award-level websites from a one-line request.

It works with Claude Code, Claude.ai and any AI assistant that can follow written instructions. You say what the site is for; it asks a few questions, picks a real reference design and one signature moment, builds with a proven toolkit, then screenshots its own work and fixes what it finds.

## Made with Web Studio: NOCTURNE

A 10-page brand site for a fictional pocket synthesizer, built by an AI using this skill. Every page is a place in one 3D world. You can play the instrument in the browser, configure it with a live price, hear a sound library, and travel through the story of how it was made. Arabic (right-to-left), three quality levels, reduced motion and a no-3D fallback are built in.

![The NOCTURNE configurator: the device changes colour live](media/nocturne-configure.gif)

▶ **[Watch the full 84-second walkthrough](media/nocturne-demo.mp4)** (MP4, 10 MB, with sound)

![NOCTURNE desktop pages: home, product, studio, configurator, sound library, story](media/nocturne-desktop-1.jpg)
![NOCTURNE desktop pages: journal, article, support, waitlist, 404](media/nocturne-desktop-2.jpg)

<img src="media/nocturne-mobile.jpg" alt="NOCTURNE on phones: all eleven pages" width="720">

*All brand names, people, prices and content in NOCTURNE are fictional sample content.*

## What it does

1. **Intake:** asks how to fill the content.
   - **Surprise me:** the AI invents everything, marked as sample content.
   - **I'll give you everything:** you fill in a questionnaire, and nothing is invented.
   - **Just the essentials:** you answer 5 questions, and the rest become `[placeholders]`.
2. **Brief:** turns your answers into an agency-style creative brief.
3. **Direction:** starts from a real reference design (MotionSites, Godly), picks one signature moment, and sets type, colour, spacing and motion values.
   - **Product Studio (product sites):**
     - researches the product online, and asks you for close-up photos and dimensions if that isn't enough;
     - models the product with your real logos and labels as textures;
     - checks the model against your photos with a ghost overlay until the outlines match;
     - builds one key frame in 2–3 variants on a review page, where you pick one, rotate the model, pin comments and tune colours with sliders, and revises until you approve;
     - gets a rough animatic of the timing and camera path approved;
     - builds the final animation as live 3D or an Apple-style frame sequence;
     - saves a reusable product kit for next time.
4. **Toolkit:** three build tracks:
   - **A:** a single-file static site (GSAP + Lenis).
   - **B:** React with shadcn/ui, React Bits, Watermelon UI, Uilora and Uiverse.
   - **B+:** a persistent React Three Fiber 3D world.
5. **Assets:** free photos, icons, fonts and components from a catalogue of 40+ sources, with credits.
6. **Build:** section recipes, copy rules and a quality bar covering phones, accessibility, speed and SEO.
7. **Review:** screenshots at phone and desktop sizes, a 10-point score, and fixes.
8. **Deliver:** the files, screenshots, and a list of everything to replace.

## Files

| File | What's in it |
|---|---|
| `SKILL.md` | The workflow the AI follows |
| `catalog.md` | Photos, illustrations, icons, fonts, colour tools, templates |
| `references/stacks.md` | Build tracks, starter code, setup commands, shipping a static and a one-file version |
| `references/motion.md` | GSAP, Lenis, react-spring and motion, with 10 tested recipes and guardrails |
| `references/components.md` | React Bits, Watermelon UI, Uilora, Uiverse/Galaxy, shadcn/ui |
| `references/three-d.md` | Persistent 3D worlds with React Three Fiber, and custom models with Sculta |
| `references/product-animation.md` | Product Studio: research, close-ups, photo textures, ghost-overlay accuracy check, review page, animatic, live 3D or frame sequence, product kit |
| `references/inspiration.md` | Reference galleries and optional outside tools |

## Install

**Claude Code:** copy this folder to `~/.claude/skills/web-studio/`.

```bash
git clone https://github.com/spectra142/web-studio ~/.claude/skills/web-studio
```

**Claude.ai:** zip the folder and upload it as a skill in Settings → Capabilities.

**Any other AI:** give it `SKILL.md`, `catalog.md` and the `references/` folder.

**Optional:** it works best with the MotionSites web-builder skill installed alongside it. Without it, it falls back to its own rules.

## Add your own API keys (recommended)

The skill works without any keys: it browses the photo sites instead. With your own free keys it searches photos much faster and credits photographers automatically. **Use your own keys. Nothing in this repo contains anyone's keys.**

| Service | Get a free key | Environment variable |
|---|---|---|
| Pixabay | Sign in, then open [pixabay.com/api/docs](https://pixabay.com/api/docs/). Your key is shown on the page. | `PIXABAY_API_KEY` |
| Unsplash | Confirm your account email, then go to [unsplash.com/oauth/applications](https://unsplash.com/oauth/applications) → **New Application** and copy the **Access Key**. | `UNSPLASH_ACCESS_KEY` |
| Pexels | [pexels.com/api](https://www.pexels.com/api/) (new keys were paused in December 2026, so check if they're available again). | `PEXELS_API_KEY` |

**Where to put them** (pick one):

- **Claude Code:** add them to `~/.claude/settings.json`, then start a new session:
  ```json
  {
    "env": {
      "PIXABAY_API_KEY": "your-key-here",
      "UNSPLASH_ACCESS_KEY": "your-key-here"
    }
  }
  ```
- **Any terminal-based AI:** add them to your shell profile (`~/.bashrc`, `~/.zshrc`), then open a new terminal:
  ```bash
  export PIXABAY_API_KEY="your-key-here"
  export UNSPLASH_ACCESS_KEY="your-key-here"
  ```
- **Chat-only AIs** (no terminal): skip the keys. The skill browses the sites instead.

**Keep them private:**
- Never paste a key into a chat, a README or a commit.
- Never put one in a website's code, because anyone can read it there.
- If a key leaks, create a new one on the service's site.

## Notes

- Third-party libraries, components and assets keep their own licences. The skill tells the AI to credit each one in a `CREDITS.md` file.
- Some optional tools it mentions (Uilora Pro, Kombai, Tweakit) need your own account. The skill never signs up for you.
