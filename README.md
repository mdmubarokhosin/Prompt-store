<div align="center">

# Prompt Store

**A curated, open-source collection of 15 complete, production-grade AI prompts that build stunning interactive web experiences — car configurators, virtual try-ons, scroll-driven landing pages and more. Copy a prompt, paste it into your AI coding agent, and build.**

[![Validate repository docs](https://github.com/mdmubarokhosin/Prompt-store/actions/workflows/markdown-validation.yml/badge.svg)](https://github.com/mdmubarokhosin/Prompt-store/actions/workflows/markdown-validation.yml)
![Prompts](https://img.shields.io/badge/prompts-15-6c5ce7)
![Categories](https://img.shields.io/badge/categories-4-00b894)
![Format](https://img.shields.io/badge/format-Markdown--only-0984e3)
![Platform](https://img.shields.io/badge/platform-GitHub--native-2d3436)

*Every prompt is preserved complete and unaltered, with a demo video and full documentation.*

</div>

---

## Table of Contents

- [About This Repository](#about-this-repository)
- [Featured Projects](#featured-projects)
- [Complete Project Directory](#complete-project-directory)
- [Categories](#categories)
- [How to Use](#how-to-use)
- [Repository Documentation](#repository-documentation)
- [Contributing](#contributing)
- [License and Credits](#license-and-credits)

---

## About This Repository

**Prompt Store** collects the exact, super-detailed prompts behind fifteen fully specified interactive web pages. Each project folder contains one complete AI prompt — layout maths, colour tokens, animation timings, responsive breakpoints, acceptance checklists and the exact CDN URLs of every asset — plus a genuine demo video of the finished page.

This repository is intentionally **GitHub-native and Markdown-only**. There is no website, no app, no backend: GitHub's own interface, Markdown rendering and Copy buttons are the entire user experience. The [Master Guide](MASTER_GUIDE.md) documents the permanent rules for maintaining it.

Every prompt is published under a strict [preservation policy](MASTER_GUIDE.md#7-original-prompt-preservation-policy): the original text is never shortened, rewritten or replaced — it is presented verbatim inside a copyable code block.

---

## Featured Projects

Six highlights across the collection:

| Project | What the prompt builds |
|---|---|
| **[VANTA R Configurator](prompts/autoforge/README.md)** | A four-step sports-car configurator with circle-reveal paint changes, a 2.23× wheel zoom and an interior dive — one fixed viewport, every transition measured from the reference reel. |
| **[MAISON EDIT Try-On](prompts/maison/README.md)** | A three-column fashion web app where tops, skirts, shoes and bags mix across 81 combinations on a pixel-registered canvas-compositor model. |
| **[KALAPA Coconut Kaya](prompts/kalapa/README.md)** | A scroll-driven, four-state landing page around one 3D jar that never swaps — WebCodecs-scrubbed hero film, lid-drop callouts, flavour carousel, story video. |
| **[Facet Glass Hero](prompts/facet/README.md)** | A WebGL hero shattered into thick smoked-glass shards: content printed on the glass, cursor tilt, and a shatter transition into a definitions view. |
| **[LEAF / STILL Matcha](prompts/stone-mill-matcha/README.md)** | Four beats, one continuous scroll-scrubbed film — a stone mill explodes, matcha pours, the brew drips, and the shop appears. |
| **[VirtualFit Try-On Arc](prompts/virtualfit/README.md)** | A visionOS-style spatial try-on: a frosted-glass garment arc, a glowing scan-line try-on, and a custom TRY ON / DRAG cursor. |

---

## Complete Project Directory

All **15 projects** in the repository — none omitted:

| # | Project | Category | One-line focus |
|---|---|---|---|
| 1 | [VANTA R — Sports-Car Configurator](prompts/autoforge/README.md) | [Automotive & Configurators](categories/automotive-and-product-configurators.md) | Four-step configurator with circle-reveal transitions |
| 2 | [Berrybell Creamery — Parfait Builder](prompts/berrybell/README.md) | [Food & Beverage](categories/food-and-beverage.md) | Seven-click parfait built from chained pour clips |
| 3 | [Casebook — Detective Journal Hero](prompts/casebook/README.md) | [Heroes & Landing Pages](categories/heroes-and-landing-pages.md) | Interactive 3D sketchbook with a clue-revealing magnifier |
| 4 | [Facet — "Designed in glass" Hero](prompts/facet/README.md) | [Heroes & Landing Pages](categories/heroes-and-landing-pages.md) | Website shattered into iridescent WebGL glass shards |
| 5 | [ORREL — Fitting Room](prompts/fitting-room/README.md) | [Fashion & E-Commerce](categories/fashion-and-e-commerce.md) | Glass wardrobe rail with live try-on and shader recolour |
| 6 | [KALAPA — Coconut Kaya](prompts/kalapa/README.md) | [Food & Beverage](categories/food-and-beverage.md) | Four scroll-driven states around one persistent 3D jar |
| 7 | [Aero Drift — Sneaker Selector](prompts/kicklab/README.md) | [Fashion & E-Commerce](categories/fashion-and-e-commerce.md) | 12-colourway sneaker hero with console-game UI cues |
| 8 | [MAISON EDIT — Build Your Look](prompts/maison/README.md) | [Fashion & E-Commerce](categories/fashion-and-e-commerce.md) | Three-column try-on app, 81 outfit combinations |
| 9 | [Iris — AI Assistant Robot Hero](prompts/sakura/README.md) | [Heroes & Landing Pages](categories/heroes-and-landing-pages.md) | Three.js robot mascot that follows your cursor |
| 10 | [Saltline Builders — Cliff House](prompts/saltline/README.md) | [Heroes & Landing Pages](categories/heroes-and-landing-pages.md) | Sketch-to-villa scroll story with a decoded build film |
| 11 | [LEAF / STILL — Stone Mill Matcha](prompts/stone-mill-matcha/README.md) | [Food & Beverage](categories/food-and-beverage.md) | One continuous scroll-scrubbed film across four beats |
| 12 | [VELL — Character Creator Studio](prompts/vellcraft/README.md) | [Fashion & E-Commerce](categories/fashion-and-e-commerce.md) | Virtual styling studio with scan-line outfit swaps |
| 13 | [VELLUM — Turntable Shop](prompts/vellum/README.md) | [Fashion & E-Commerce](categories/fashion-and-e-commerce.md) | Drag-to-turn 360° model with live dress recolour |
| 14 | [VEYRA — EV Design Study](prompts/veyra/README.md) | [Automotive & Configurators](categories/automotive-and-product-configurators.md) | Byte-for-byte reproduction of a pinned interactive release |
| 15 | [VirtualFit — Spatial Try-On Arc](prompts/virtualfit/README.md) | [Fashion & E-Commerce](categories/fashion-and-e-commerce.md) | visionOS-style glass arc with scan-line try-on |

> Naming note: project folders keep their original names from the repository's first commit (for example, the *Iris* robot prompt lives in `prompts/sakura/`). The full old-to-new path mapping and every known naming discrepancy is documented in [PROJECT_AUDIT_REPORT.md](PROJECT_AUDIT_REPORT.md).

---

## Categories

Browse by theme — every project appears in exactly one primary category:

- **[Fashion & Apparel E-Commerce](categories/fashion-and-e-commerce.md)** — virtual try-ons, garment rails, product pickers and styling studios (6 projects)
- **[Food & Beverage Brands](categories/food-and-beverage.md)** — brand landing pages for fictional artisanal products (3 projects)
- **[Automotive & Product Configurators](categories/automotive-and-product-configurators.md)** — vehicle configurators and interactive car showcases (2 projects)
- **[Heroes & Landing Pages](categories/heroes-and-landing-pages.md)** — single-screen interactive heroes and scroll-story landing pages (4 projects)

---

## How to Use

1. **Browse** the repository — start from the [directory above](#complete-project-directory) or a [category](#categories).
2. **Open a project folder** under [`prompts/`](prompts/) — each folder is one project.
3. **Read the project documentation** — every project README summarizes the experience, features and technology stack.
4. **Locate the complete AI prompt** — section 10 of every project README, *"Complete Original AI Prompt"*.
5. **Use GitHub's Copy button** on the code block — the prompt is preserved verbatim for one-click copying.
6. **Paste the prompt into your preferred AI coding agent** (Claude Code, Cursor, Copilot Workspace, Codex, or similar) in an empty folder.
7. **Customize project-specific information** when necessary — brand names, copy and prices are safe to change; the hot-linked asset URLs and measured animation timings are calibrated to each other, so change them only deliberately.

---

## Repository Documentation

| Document | Purpose |
|---|---|
| [MASTER_GUIDE.md](MASTER_GUIDE.md) | Permanent rulebook for maintainers and future AI agents |
| [PROJECT_AUDIT_REPORT.md](PROJECT_AUDIT_REPORT.md) | Full audit of the original repository and the reorganization plan |
| [CONTENT_VALIDATION_REPORT.md](CONTENT_VALIDATION_REPORT.md) | Validation results for the final repository |
| [CHANGELOG.md](CHANGELOG.md) | Meaningful repository changes |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute a new prompt or improvement |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Contributor code of conduct |
| [SECURITY.md](SECURITY.md) | How to report security problems responsibly |

---

## Contributing

Prompt submissions, documentation improvements and bug reports are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) for the required folder structure, README formatting rules and prompt preservation requirements, then open a pull request using the provided template. Good first issues are labelled in the issue tracker.

---

## License and Credits

**License status:** no SPDX license has been published for this repository yet. Until the owner adds one, the default copyright terms apply: all rights reserved by the repository owner ([@mdmubarokhosin](https://github.com/mdmubarokhosin)). The prompts may be read, studied and used personally from this page; redistribution or reuse beyond that awaits an explicit license.

**Credits:**

- All 15 prompts and demo videos originate from the repository owner's initial commit (`16a8ea4`, 2026-12-17) and are preserved here unaltered.
- External assets referenced *inside* the prompts (Higgsfield CDN media, Google Fonts, jsDelivr libraries) remain the property of their respective providers and are not stored in this repository.
- The [VEYRA](prompts/veyra/README.md) prompt references an external project, [amirmushichge/veyra-interactive-car](https://github.com/amirmushichge/veyra-interactive-car) @ `v1.0.0`; that project keeps its own license and attribution.

---

<div align="center">

**[Prompt Store](#prompt-store)** · [All Projects](#complete-project-directory) · [Categories](#categories) · [Master Guide](MASTER_GUIDE.md) · [Contributing](CONTRIBUTING.md)

<sub>Prompt Store — a GitHub-native, Markdown-only AI prompt collection.</sub>

</div>
