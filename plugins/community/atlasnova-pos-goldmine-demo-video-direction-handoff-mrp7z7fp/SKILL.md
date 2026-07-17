# AtlasNova × POS "Goldmine" — Demo Video Direction & Handoff

> Handoff for continuing this work in **Open Design** (code-first, motion from code).
> Read this first, then `SCRIPT.md`, the landing-page design system, and the
> `atlasnova-demo-video` skill. The old `STORYBOARD.md` and `compositions/*` are
> **discarded** (generic, literal, low visual impact). Current best artifact:
> `v4-01-hook.html` (Scene 1 hook), described below.

## What this is
A ~85-90s partner demo film pitching **POS vendor warm leads** (CEO/CPO/GM) on
white-labeling AtlasNova's AI marketing suite. They have seen the website and may
not remember what the product does. Job of the film: reframe (their data =
revenue-driven marketing), prove it, and give one line they repeat internally.
Angle: **Goldmine** — you already own every order; we turn it into a white-label
marketing product. Audience "you" = the POS exec, throughout.

## The bar we are matching (non-negotiable)
Reference: Lovart and "zelios/lovio" product films. Their premium look is
**~80% asset quality + clean layout, ~20% motion** (motion is restrained: fades,
fans, one floating object). Every reference frame carries **real, produced visual
content**: photoreal product/food photography, rendered 3D environments, crafted
3D glass icons, and real product UI. Our earlier attempts failed because they were
**pure CSS gradients + mono text + flat cards, zero real assets** — they read as
tasteful coded slides, never a product film.

**Therefore, hard constraints for this build:**
1. **Build real-fidelity product UI in code** (HTML/CSS). Not abstraction, not
   fake "OrderHub" chrome, not screen-recordings. It must look like a real,
   polished AtlasNova product surface.
2. **Animations come from code** (GSAP/CSS in HyperFrames). No pre-rendered video.
3. **Bring in generated photoreal imagery as assets** — this is on-brand because
   it is literally AtlasNova's output (a restaurant's beautiful social posts, food
   photography, brand kit). Generate via `higgsfield-generate` /
   `higgsfield-product-photoshoot`; place as real `<img>` inside compositions.
4. **Optional 3D/glass hero assets** built in code (WebGL/CSS 3D) for one or two
   hero moments, zelios-style. Use sparingly.
5. Premium comes from **asset fidelity + composition + restraint**, not more effects.

## Aesthetic (source of truth)
- Landing-page design system: fonts **Bricolage Grotesque** (display), **Instrument
  Sans** (body), **Newsreader italic** (emphasis/industry words only), **Spline
  Sans Mono** (system labels). Colors: ink `#0B0F1D`, Atlas cobalt `#2E5BFF`,
  vermilion `#EB6101` (revenue/positive only), sky `#A0D8EF`, lapis `#1E50A2`,
  moon `#EAF4FC`, paper `#FBFBF9`. Glass = translucent + soft blur + thin grey-blue
  border + restrained shadow. Full tokens in the landing-page design system md.
- Aesthetic description (paste): premium editorial "calm intelligent OS," airy,
  oversized grotesk + small mono labels + occasional italic serif, light paper base
  with cool-blue atmosphere, glass as refined UI objects in a real world, sky-like
  drifting color fields (not blobs/lava-lamp), social-native believable imagery,
  disciplined asymmetry on a clear grid. No purple AI gradients, no neon glow.
- **Hard copy rules:** never em dashes on screen; verb-first; status is a fixed
  vocabulary (Working / Needs review / Ready), never a generated sentence.

## Direction (from the `atlasnova-demo-video` skill)
Hybrid, **graphic-led spine with real-UI proof beats**. Decision order per scene:
Message → Evidence → Representation → Composition → Motion → Style (style last).
One shot = one idea = one focal point; protect focal zones; do not animate every
layer. Alternate density (breath / information / acceleration / hero / resolution).
**Motion vocabulary (whole film, 3 primitives):** `mask-and-reveal` (type),
`track-and-focus` (into UI), `assemble-and-propagate` (value beat). Camera locked
except ~2 deliberate push-ins.

## Script (keep; strip em dashes) — see SCRIPT.md, spine = v4 "Can't See the Register"
Chosen opening line: **"Every order your merchants take runs through your platform.
AtlasNova turns that into revenue-driven marketing they can trust."** Target ~85-90s.

## Beat plan (rebuild every beat to the bar above)
0. **Hook / breath** — hero typography over atmospheric sky. Current artifact
   `v4-01-hook.html`: an ocean of live transactions streams in while a monumental
   total ($4.2M "run through your platform, 30 days") counts up, then the field
   recedes into depth and **"Every order runs through _you_."** resolves in front.
   Good direction; still needs real polish + asset richness.
1. **The blind spot** — merchants pay outside tools measuring likes/impressions/
   reach; everything except revenue. Editorial, one empty "Revenue" beat.
2. **The reveal** — revenue-driven marketing white-labeled into your platform;
   brand-swap. **Build real AtlasNova suite UI in code** + a live brand-token morph.
3. **Attribution (money shot)** — post → orders → dollars, traced on **real
   product UI built in code**; one vermilion count-up. The proof.
4. **Suite at work** — a month of content / reviews in owner's voice / listings
   current / ads live. Show **real generated social posts + food photography** as
   the content, in a fanned/spatial arrangement (Lovart-style), UI built in code.
5. **Business case** — new revenue line + stickiness; one big editorial stat.
6. **Close** — AtlasNova wordmark on deep navy sky. Your platform, your brand,
   our engine.

## Technical
- HyperFrames project (`hyperframes.json`, `index.html` root hosts sub-comps in
  `compositions/`). Fonts in `assets/fonts`. Build sub-comps per
  `/hyperframes-core`; preview/render with `npm run dev` / `npm run render`.
- In Open Design: render or preview to **see and polish the motion** (the prior
  session could not — its browser clock was frozen and the CLI would not launch,
  which is why motion was never tuned).

## Scratch files (this session)
`v4-01-hook.html` = current best hook (keep, refine). `v3-01-hook.html`,
`v2-preview.html`, `v2-b2-frame.html`, `v2-hook-preview.html` = superseded
experiments, safe to delete. `index.storyboard-backup.html` was the original
index (already restored to `index.html`).

## First task in Open Design
Rebuild **Scene 1 (hook)** to the reference bar: keep the transaction-ocean →
count-up → line-resolve concept, but raise asset fidelity (consider a crafted
glass/3D focal object or a real generated hero visual), tune the code-driven
motion until it feels like the Lovart/zelios references, and render an MP4 to
judge. Then lock the visual language and move to Scene 2 (build the real product UI
in code) and Scene 3 (attribution money shot).

## Provenance

Formalized by Open Design from candidate 3e7f9659-e33f-417b-816e-553606b01ebb.
