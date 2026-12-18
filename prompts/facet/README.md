# Facet — "Designed in glass" WebGL Hero

> A dark website shattered into thick smoked-glass shards that shatter again on click.

**[Prompt Store](../../README.md)** › **[Heroes & Landing Pages](../../categories/heroes-and-landing-pages.md)** › Facet — "Designed in glass" WebGL Hero

---

## 1. Project Title

**Facet — "Designed in glass" WebGL Hero** — prompt `facet` in the Prompt Store collection.

## 2. Short Description

A one-screen WebGL hero for the fictional real-time material studio **Facet**. The page is dark glass shattered into thick smoked shards floating on black; the content is printed on the shards, the whole slab tilts toward the cursor, the shard under the pointer lifts and tips, and "Read paper" shatters the page into a five-terms definitions view.

## 3. Project Overview

Everything is drawn in code — there are no images. Each piece is an extruded rounded polygon with an iridescent MeshPhysicalMaterial; the cut pattern drifts on slow sines, points push away from the cursor, and the geometry rebuilds about 45 times per second. A lavender cursor glow is injected into the glass shader, the printed page is a canvas texture sliced per shard, and a transparent DOM copy mapped by homography keeps the text selectable with real hit areas. Clicking Read paper flies every piece off with tumble physics; the Back sliver — itself a leaning glass shard — reassembles it.

## 4. Project Category

[Heroes & Landing Pages](../../categories/heroes-and-landing-pages.md)

## 5. Preview / Demo

The project's genuine demo reel, committed with the original prompt, plays the full interaction:

[Watch the demo video — `facet-glass-hero.mp4` (1440x960, 2.4 MB)](assets/facet-glass-hero.mp4)

*(GitHub opens the video in its built-in player. No external demo URL, YouTube link or static screenshot exists for this project, so none is shown — the video above is the only genuine preview.)*

## 6. Screenshots Gallery

No static screenshots are stored in this repository for this project — the demo video above is the genuine preview. Want to add screenshots? Please read [CONTRIBUTING.md](../../CONTRIBUTING.md) first.

## 7. Key Features

- Extruded smoked-glass shards with iridescent MeshPhysicalMaterial (clearcoat, thin bright rims, green/violet sheen on hover)
- Live cut pattern: five drifting cells that breathe, pushed away by the cursor so the hovered cell grows; geometry rebuilt ~45x/s
- Cursor glow injected into the glass shader via onBeforeCompile
- Page content printed to a canvas texture and sliced per shard; text rides along when pieces fly
- Homography-mapped DOM text layer — selectable text, blue selection box, real link hit areas
- Shatter and reassemble transitions with per-piece stagger, tumble and ease-out-back return; static HTML fallback for reduced motion / no WebGL

## 8. Technology Stack

Only technologies explicitly named by the original prompt are listed:

- **HTML / CSS / Vanilla JavaScript** — plain page, no build step
- **three.js 0.169.0** — via jsDelivr import map, plus RoomEnvironment from the addons
- **Renderer** — ACES filmic tone mapping, DPR capped at 2, PMREM environment at 0.42 intensity
- **Font** — Inter variable woff2 (400-600)
- **Media** — no images at all — all content drawn in code

## 9. Original Project Information

| Field | Value |
|---|---|
| Original folder (commit `16a8ea4`) | `Facet/` |
| Original file | `Facet/README.md` (75 lines) |
| Prompt language | English |
| Demo video | `assets/facet-glass-hero.mp4` (1440x960, 6.5 s, 2.4 MB) |
| First published | 2026-12-17, commit `16a8ea4` ("prompt added") |
| Repository | [mdmubarokhosin/Prompt-store](https://github.com/mdmubarokhosin/Prompt-store) |

## 10. Complete Original AI Prompt

The original prompt is preserved **complete and unaltered** below. Use GitHub's **Copy** button in the top-right corner of the block, then paste it into your AI coding agent.

```
# Prompt: Facet "Designed in glass" hero

Build a one-screen **WebGL hero for a fictional real-time material studio, Facet**. The page is a dark website shattered into **thick smoked-glass shards** floating on black. The content is printed on the shards. The whole slab tilts toward the cursor, the shard under the pointer lifts and tips, and "Read paper →" shatters the page to reveal a second view. Use plain HTML, CSS and JS with three.js 0.169.0 from jsDelivr (import map, plus `RoomEnvironment` from the addons). No build step and no images: all content is drawn in code. Font: Inter (variable woff2, 400–600).

## Scene and scale

- **Background:** #050507.
- **Camera:** perspective, fov 30°, placed so that 1 world unit = 1 CSS px at z = 0.
- **Renderer:** ACES filmic tone mapping, DPR capped at 2.
- **Environment:** PMREM RoomEnvironment, `environmentIntensity` .42, plus a soft white-blue key light from the top-left.
- **Page block:** centred, with side margins of 5.5 % of the width and top/bottom margins of 8.5 % of the height (16 px on phones).
  - The block is a **nav slab** (10.8 % of the block height) above a **14 px gap** and a **shard panel** (the rest).
  - Layout scale: S = blockWidth / 1730.

## The glass

- **Construction:** every piece is an `ExtrudeGeometry` of a rounded polygon.
  - Corner radius 20·S, depth 13·S, bevel 2.6·S with 3 segments.
  - The outline is inset by half the gap, so pieces sit 14·S apart.
- **Material:** MeshPhysicalMaterial.
  - color #17171b, roughness .36, clearcoat .7, clearcoatRoughness .12, specularIntensity .7.
  - Iridescence .55 (IOR 1.3, thickness 250–650 nm), rising to 1.0 together with envMapIntensity 1 → 1.9 while a piece is hovered.
  - The result: dark charcoal faces, soft studio gradients, thin bright rims, and a green/violet sheen when a piece tips toward the light.
- **Cursor glow:** a soft lavender emission injected into the glass shader via `onBeforeCompile`: `vec3(.42,.37,.62) · .16 · exp(−1.6·(d/300S)²)` around the pointer's world position. It fades in and out with the pointer.

## The cut pattern (live)

- **Cells:** five cells measured from the reference, in panel-normalised coordinates (x right, y down).
  - Edge points: top .22, .515, .84; bottom .34, .865.
  - Inner junctions: J0 (.385,.72), J1 (.48,.62), J2 (.716,.49).
  - A = TL·tAB·J0·bAD·BL (hero), B = tAB·tBC·J1·J0, C = tBC·tCE·J2·J1, D = J0·J1·J2·bDE·bAD, E = tCE·TR·BR·bDE·J2.
- **Drift:** every point drifts on its own slow sine (x ±.03; junctions also y ±.05; periods ≈10–20 s).
- **Cursor push:** points within .6 of the pointer are pushed away by up to .05, so the cell under the cursor grows.
- **Rebuild:** geometry is rebuilt about 45×/s.
- **Portrait screens:** the pattern is transposed so the hero cell sits on top.

## Content printed on the glass

- **Page image:** one canvas (DPR ≥1.5) of the whole panel. Each cell carries a `ShapeGeometry` of its own outline just above its top face, with UVs mapped to its original page position. A lifted or flying shard takes its slice of the text with it, and the seams read like refraction.
- **Panel content:**
  - Eyebrow "REAL-TIME MATERIAL STUDIO": 11·S px, tracking .2em, 38 % white, at 13.5 % of the height.
  - Headline "Designed / in glass.": Inter 500, size min(7.8 % of panel width, 20 % of height), tracking −.045em, leading .97, a #dcdce0→#bdbdc3 vertical gradient.
  - Two-line sub "Author dispersion, transmission, and refraction in the browser. Live / previews, real materials.": 55 % white.
  - "Open studio" light pill (116×40·S, radius 6). It **turns green #36d67e on hover**.
  - "Read paper →" link (underlines on hover).
  - "© Facet Lab" bottom-left and "KHR_materials_dispersion" bottom-right, 11·S px at 34 % white.
- **Nav slab:** square mark + "Facet", links "Studio · Materials · Pricing" (60 % white, brighten on hover), "Sign in" right.
- **Text layer:** a transparent DOM copy of all text is mapped onto the tilted panel with a homography (`matrix3d` from the panel's four projected corners). Text is selectable (blue selection box) and buttons and links are real hit areas.

## Interaction

- **Global tilt:** the block rotates as if pressed at the pointer: rotateY = x·7° − 1.2°, rotateX = −y·5.5° + .8°. It is smoothed with a 0.3 s exponential and eases back when the pointer leaves the window.
- **Hover:** a raycast picks the piece under the pointer (cells and nav). It springs (k 170, c 19) up 50·S toward the camera (nav 32·S) and tips up to ±.24 rad, with the edge nearest the pointer dipping away. Neighbours stay put.
- **Shatter (click "Read paper →"):**
  - Every piece, nav first, flies off in 0.72 s with ease-in cubic, with a small stagger per piece.
  - Each piece gets an outward and downward velocity plus 420–800·S toward the camera, gravity, and 2.0–3.6 rad of tumble about a random axis. The printed text rides along.
  - From 0.28 s the definitions view fades in on black over 0.4 s. Its type scales with viewport width, measured from the reference:
    - The column starts at 32.4 % W and is 33.9 % W wide. The title baseline sits at 35.9 % H.
    - Title "Real-time glass, in five terms.": Inter 650, 1.36 vw, tracking −.022em, white.
    - Five paragraphs (Iridescence, Index of refraction, Dispersion, Transmission, Roughness): .73 vw on a 1.72 line height, 60 % white, with the bold term in white + an em dash. Gaps are 1.05 vw.
  - The **"← Back" sliver** is a thin dark smoked-glass shard, the same material as the cells with iridescence .35 and no cursor glow.
    - Outline: viewport fractions (.147,.243) (.252,.169) (.287,.277) (.151,.258), with rounded corners, an 11·k extrusion and a bright bevel (k = W/1918).
    - It leans in 3D: rotateY −.16 (left end further away) and rotateX .08. It has a slow idle wobble (±.03–.04 rad at ≈1 Hz) and tips up to .14 rad toward the pointer on hover.
    - "← Back" is .66 vw Inter 500, white, centred at (.219 W, .238 H). It turns lavender #b9abff on hover.
    - It grows in from .3 s after the click and shrinks away on Back.
- **Back:** the definitions fade out in 0.25 s and the sliver shrinks away. The pieces fly back along the same paths in 0.72 s with ease-out-back (a slight overshoot), nav first, then a 30 ms stagger.
- **Load:** the page enters with the same fly-in.
- **Reduced motion / no WebGL:** a static styled HTML version.

## Acceptance check (1440×960)

- The dark glass shards and nav slab look thick, with bright hairline rims and black gaps. The headline is printed across the cuts.
- Moving the mouse tilts the whole slab, and the hovered shard lifts, tips, gains a sheen and glows lavender under the cursor.
- The cut lines slowly breathe.
- "Read paper →" shatters everything, with the text flying on the shards, into the five-terms view. "← Back" reassembles it.
- **Content:** no real brands or logos.
```

## 11. How to Use This Prompt

1. Read the sections above for a fast summary of what the prompt builds.
2. Copy the **Complete Original AI Prompt** with GitHub's Copy button.
3. Paste it into your AI coding agent (Claude Code, Cursor, Copilot Workspace, Codex, or similar) in an empty working folder.
4. Let the agent produce the files exactly as specified — the deliverable uses three.js 0.169.0 from jsDelivr with no build step.
5. Open the result in a browser and check the prompt's own acceptance checklist and breakpoints.
6. Customise what you need: brand names, copy, prices and colour values can be changed safely; the hot-linked asset URLs and the measured animation timings are calibrated to each other, so change them only deliberately.

## 12. Important Notes

- The acceptance check is written for a 1440x960 viewport.
- The prompt requires zero real brands or logos in the content.
- The prompt above is the original document from commit `16a8ea4`, preserved verbatim. Improvements or corrections are tracked in the repository's audit report, never silently edited into the prompt.
- All CDN assets referenced by the prompt (images, videos, fonts, models) are hot-linked from their original providers; none are stored in this repository.

## 13. Related Projects

[sakura](../sakura/README.md), [casebook](../casebook/README.md)

## 14. Back to Prompt Store

[Back to Prompt Store](../../README.md) · [Browse all categories](../../README.md#categories) · [Master Guide](../../MASTER_GUIDE.md)
