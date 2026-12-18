# PROJECT_AUDIT_REPORT.md

**Repository:** [mdmubarokhosin/Prompt-store](https://github.com/mdmubarokhosin/Prompt-store)
**Audit date:** 2026-12-18
**Audited commit:** `16a8ea47f2973e192d4504c98b2b153337ea16fa` — "আপডেট: prompt added" (2026-12-17 22:30:18 +0800, the only commit on `main`)
**Audit scope:** every file in the repository, verified against the actual working tree (`git clone` + full-file reads + `ffprobe` media checks).

---

## 1. Original repository structure

The original repository is flat — fifteen project folders at the root, nothing else. There is no root `README.md`, no `LICENSE`, no `.gitignore`, no `.github/` folder, no categories, and no documentation of any kind.

```
Prompt-store/
├── Autoforge/
│   ├── README.md            (the AI prompt — 289 lines)
│   └── vanta-r-configurator.mp4
├── Berrybell/
│   ├── README.md            (148 lines)
│   └── parfait-builder.mp4
├── Casebook/
│   ├── README.md            (254 lines)
│   └── casebook-v2.mp4
├── Facet/
│   ├── README.md            (75 lines)
│   └── facet-glass-hero.mp4
├── Fitting Room/
│   ├── README.md            (105 lines)
│   └── fitting-room.mp4
├── Kalapa/
│   ├── README.md            (422 lines)
│   └── kalapa-coconut-kaya.mp4
├── Kicklab/
│   ├── README.md            (237 lines)
│   └── variant-select-store.mp4
├── Maison/
│   ├── README.md            (352 lines, ~69 KB — the largest)
│   └── outfit-builder-hero-edge.mp4
├── Sakura/
│   ├── README.md            (179 lines)
│   └── sakura-qr-tree-hero.mp4
├── Saltline/
│   ├── README.md            (329 lines)
│   └── cliff-house-build.mp4
├── Stone Mill Matcha/
│   ├── README.md            (319 lines)
│   └── stone-mill-matcha.mp4
├── Vellcraft/
│   ├── README.md            (525 lines — the longest)
│   └── style-studio-hero.mp4
├── Vellum/
│   ├── README.md            (77 lines)
│   └── Vellum Free Fashion 3D AI Website Template MotionSites.mp4
├── Veyra/
│   ├── README.md            (147 lines)
│   └── veyra-electric.mp4
└── VirtualFit/
    ├── README.md            (178 lines)
    └── virtualfit-arc-hero.mp4
```

**Repository size:** ~89 MB total on disk (~45 MB of video payloads + ~44 MB `.git` history). No hidden files, no dotfiles, no other branches (`main` only).

## 2. What the repository actually contains

Each `README.md` **is** the project's asset: a complete, extremely detailed "exact recreation prompt" written for an AI coding agent to rebuild a specific fictional web page pixel-by-pixel (layout maths, colour tokens, animation timings, and the exact CDN URLs of every image/video/font the page loads). The `README.md` files are therefore the prompt inventory and the project inventory at the same time. Nothing else exists in the repository.

## 3. Complete project inventory (15 projects, all accounted for)

| # | Original folder | Prompt subject (from the README title/body) | Demo video | Video verified (H.264) | Lines |
|---|---|---|---|---|---|
| 1 | `Autoforge` | **VANTA R** — four-step sports-car configurator with circle-reveal transitions | `vanta-r-configurator.mp4` (1440×810, 7.0 s) | Yes | 289 |
| 2 | `Berrybell` | **Berrybell Creamery — Parfait Builder** (7-click parfait construction) | `parfait-builder.mp4` (1440×810, 7.0 s) | Yes | 148 |
| 3 | `Casebook` | **Casebook** — game-menu hero for a detective's case journal (interactive 3D sketchbook) | `casebook-v2.mp4` (1440×810, 7.0 s) | Yes | 254 |
| 4 | `Facet` | **Facet — "Designed in glass" hero** (WebGL smoked-glass shard hero) | `facet-glass-hero.mp4` (1440×960, 6.5 s) | Yes | 75 |
| 5 | `Fitting Room` | **ORREL Fitting Room** — glass wardrobe rail with live garment try-on | `fitting-room.mp4` (1600×900, 7.0 s) | Yes | 105 |
| 6 | `Kalapa` | **KALAPA Coconut Kaya** — scroll-driven 4-state landing page with a real 3D jar | `kalapa-coconut-kaya.mp4` (1440×810, 7.0 s) | Yes | 422 |
| 7 | `Kicklab` | **Aero Drift** — sneaker colourway selector hero with console-game UI cues | `variant-select-store.mp4` (1440×810, 7.0 s) | Yes | 237 |
| 8 | `Maison` | **MAISON EDIT** — build-your-look virtual try-on (81 combinations) | `outfit-builder-hero-edge.mp4` (1600×900, 7.0 s) | Yes | 352 |
| 9 | `Sakura` | **Iris — Smart AI Assistant** dark hero with an interactive 3D robot mascot (Three.js) | `sakura-qr-tree-hero.mp4` (1920×1412, 6.2 s) | Yes | 179 |
| 10 | `Saltline` | **Saltline Builders — Cliff House Build** (sketch-to-villa scroll story) | `cliff-house-build.mp4` (1440×810, 7.0 s) | Yes | 329 |
| 11 | `Stone Mill Matcha` | **LEAF / STILL — Stone Mill Matcha** (four-beat scroll film landing page) | `stone-mill-matcha.mp4` (1440×810, 7.0 s) | Yes | 319 |
| 12 | `Vellcraft` | **VELL — character creator / virtual styling studio** | `style-studio-hero.mp4` (1600×900, 7.0 s) | Yes | 525 |
| 13 | `Vellum` | **VELLUM Turntable Shop** — drag a light ring to turn the model 360° | `Vellum Free Fashion 3D AI Website Template MotionSites.mp4` (1600×900, 7.0 s) | Yes | 77 |
| 14 | `Veyra` | **VEYRA** — electric-vehicle design-study site (reproduction of a pinned external release) | `veyra-electric.mp4` (1920×1412, 6.3 s) | Yes | 147 |
| 15 | `VirtualFit` | **VirtualFit: Spatial Try-On Arc** (visionOS-style try-on hero) | `virtualfit-arc-hero.mp4` (1600×900, 7.0 s) | Yes | 178 |

Every original folder is preserved; no project was dropped, merged, or rewritten. **15/15 accounted for.**

## 4. Existing README inventory

All 15 `README.md` files were read in full. Their structure is inconsistent:

- 8 files open with a `#` title that names the prompt (e.g. `# VANTA R: four-step sports-car configurator...`).
- 3 files (Autoforge, Berrybell, Casebook) additionally carry the meta line *"Give me the superdetailed exact prompt to recreate this page exactly as it is..."* — a leftover of how the prompt was produced. It is preserved verbatim inside the prompt text.
- 4 files (Sakura, Vellum, Veyra, plus Facet in style) start directly with the instruction body; Sakura and Vellum have **no `#` title line at all**.
- 6 files contain their own ``` fenced code blocks (Kicklab, Maison, Stone Mill Matcha, Vellcraft, Veyra, VirtualFit) — relevant when wrapping prompts in copyable blocks.
- None of the READMEs reference their demo video, any image, or any other repository file. There are **zero internal links in the original repository**.

## 5. Existing media inventory

- **15 `.mp4` demo videos**, one per project, verified playable with `ffprobe` (all H.264, ~6.2–7.0 s each, 1440×810 up to 1920×1412).
- **0 images, 0 GIFs, 0 screenshots, 0 logos, 0 banners** are stored in the repository.
- **0 YouTube / Vimeo links** exist anywhere. No video IDs exist that could be turned into thumbnail embeds.
- All other media referenced by the prompts is **hot-linked** (Higgsfield CloudFront CDN via `images.higgs.ai` resizer, Google Fonts, jsDelivr). None of it is stored locally, so none of it had to be reorganised.

## 6. Categories identified (from actual prompt content)

| Category | Projects | Basis |
|---|---|---|
| Fashion & apparel e-commerce | Fitting Room (ORREL), Kicklab (Aero Drift sneakers), Maison (MAISON EDIT), Vellcraft (VELL styling studio), Vellum (VELLUM turntable shop), VirtualFit (spatial try-on) | Virtual try-on, garment rails, product pickers, styling studios |
| Food & beverage brands | Berrybell (dessert creamery), Kalapa (coconut-jam brand), Stone Mill Matcha (matcha brand) | Brand landing pages for fictional food products |
| Automotive & product configurators | Autoforge (VANTA R car configurator), Veyra (EV design study) | Vehicle configurator / interactive car showcase |
| Heroes & landing pages | Casebook (detective journal hero), Facet (glass material-studio hero), Sakura (Iris AI-assistant hero), Saltline (homebuilder landing page) | Single-screen interactive heroes and scroll-story landing pages |

Every project maps to exactly one primary category (4 categories × 15 projects). No project was forced into an unrelated category.

## 7. Duplicate or overlapping content

- **No duplicate prompts found.** All 15 prompts describe distinct pages; no content overlaps between files.
- Thematically similar prompts exist (three virtual try-on pages: Fitting Room / Maison / VirtualFit; two green-screen recolour techniques: Fitting Room / Vellum) — these are related, not duplicates. They are cross-linked under "Related Projects" instead of being merged.
- No duplicate media files exist.

## 8. Broken links or missing resources / organisational problems

1. **No root `README.md`** — a visitor landing on the repository sees only a flat list of opaque folder names.
2. **Demo videos are orphaned assets.** None of the 15 videos is referenced by any README; nothing in the repository surfaces them.
3. **No LICENSE** — no licensing information exists anywhere. No license may be invented on the owner's behalf; this must be documented instead (default copyright terms apply).
4. **Inconsistent folder naming** — `Fitting Room` and `Stone Mill Matcha` contain spaces; one video filename contains spaces (`Vellum Free Fashion 3D AI Website Template MotionSites.mp4`). Spaces work on GitHub but make Markdown links fragile and inconsistent.
5. **Folder names do not always match prompt subjects** — e.g. `Sakura` contains the *Iris AI-assistant robot hero* prompt; `Autoforge` contains *VANTA R*; `Kicklab` contains *Aero Drift*; `Vellcraft` contains *VELL*. Renaming folders to match prompt subjects would destroy the only traceable link to the original commit history naming, so folder names are preserved and the mapping is documented instead.
6. **No metadata** — no category, tech stack, or feature summary exists for any project; nothing helps a visitor decide which prompt to read.
7. **No community/health files** — no CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, CHANGELOG, issue/PR templates, or CI.
8. **Hot-linked assets cannot be verified as permanent.** Every prompt depends on `images.higgs.ai` / CloudFront / jsDelivr URLs that are outside this repository's control. This is by design of the prompts (they say "never re-host") and is preserved as-is; flagged here as an inherent risk, not a defect to fix.
9. **One external project dependency** — the Veyra prompt pins an external GitHub release (`amirmushichge/veyra-interactive-car` tag `v1.0.0`). It is preserved verbatim; its availability could not be verified during this audit and is listed as unverifiable, not broken.
10. **No secrets, credentials, tokens, or private configuration files** were found anywhere in the repository (checked: all URLs are public CDN endpoints; the Veyra prompt explicitly forbids pasting API keys).

## 9. Content preservation requirements

- Every one of the 15 prompts must survive **byte-for-byte complete** — no deletion, shortening, rewriting, or re-wording. This includes the meta line in Autoforge/Berrybell/Casebook and the missing titles in Sakura/Vellum.
- The 15 demo videos must be preserved unmodified, including their original filenames.
- Prompt text that contains errors or naming mismatches (e.g. Sakura) must be preserved as-is and documented separately — never silently corrected inside the prompt.
- The original commit's folder names must remain traceable, so a documented old→new path mapping is required.

## 10. Proposed final structure

```
Prompt-store/
├── README.md                      ← new professional homepage (was missing)
├── MASTER_GUIDE.md                ← new permanent rulebook
├── PROJECT_AUDIT_REPORT.md        ← this file
├── CONTENT_VALIDATION_REPORT.md   ← new, written after validation
├── CHANGELOG.md                   ← new, documents this reorganisation only
├── CONTRIBUTING.md                ← new
├── CODE_OF_CONDUCT.md             ← new
├── SECURITY.md                    ← new
├── prompts/
│   ├── autoforge/                 ├── kalapa/
│   │   ├── README.md              │   ├── README.md
│   │   └── assets/                │   └── assets/
│   │       └── vanta-r-configurator.mp4
│   ├── berrybell/                 ├── kicklab/
│   ├── casebook/                  ├── maison/
│   ├── facet/                     ├── sakura/
│   ├── fitting-room/              ├── saltline/
│   ├── stone-mill-matcha/         ├── vellcraft/
│   ├── vellum/                    ├── veyra/
│   └── virtualfit/
├── categories/
│   ├── fashion-and-e-commerce.md
│   ├── food-and-beverage.md
│   ├── automotive-and-product-configurators.md
│   └── heroes-and-landing-pages.md
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.md
    │   ├── prompt_request.md
    │   └── documentation.md
    ├── PULL_REQUEST_TEMPLATE.md
    └── workflows/
        └── markdown-validation.yml
```

Deliberately **not** created: `assets/logo/`, `assets/banners/`, `assets/shared/` (no genuine branding assets exist — creating the folders would violate the "no empty directories" rule), a `LICENSE` file (no license can be chosen on the owner's behalf without authorisation), and any website/application code (the project is GitHub-native Markdown only).

## 11. Path mapping (old → new, to be applied in Phase 3)

| Original path | Final path | Change and reason |
|---|---|---|
| `Autoforge/README.md` | `prompts/autoforge/README.md` | Moved under `prompts/`; rewritten as a structured project README **embedding the complete original prompt verbatim in a copyable code block** |
| `Autoforge/vanta-r-configurator.mp4` | `prompts/autoforge/assets/vanta-r-configurator.mp4` | Video moved into its project's `assets/`; filename unchanged |
| `Berrybell/…` | `prompts/berrybell/…` | same pattern |
| `Casebook/…` | `prompts/casebook/…` | same pattern |
| `Facet/…` | `prompts/facet/…` | same pattern |
| `Fitting Room/…` | `prompts/fitting-room/…` | Space → hyphen; URL-safe naming |
| `Kalapa/…` | `prompts/kalapa/…` | same pattern |
| `Kicklab/…` | `prompts/kicklab/…` | same pattern |
| `Maison/…` | `prompts/maison/…` | same pattern |
| `Sakura/…` | `prompts/sakura/…` | same pattern; **folder name preserved despite the Iris prompt mismatch** (documented in §12) |
| `Saltline/…` | `prompts/saltline/…` | same pattern |
| `Stone Mill Matcha/…` | `prompts/stone-mill-matcha/…` | Space → hyphen; URL-safe naming |
| `Vellcraft/…` | `prompts/vellcraft/…` | same pattern |
| `Vellum/…` | `prompts/vellum/…` | same pattern; video filename kept exactly as-is (spaces preserved) to avoid touching media |
| `Veyra/…` | `prompts/veyra/…` | same pattern |
| `VirtualFit/…` | `prompts/virtualfit/…` | same pattern |

## 12. Known content discrepancies (documented, not "fixed")

| Where | Observation | Action taken |
|---|---|---|
| `Sakura` | Folder and video are named "sakura(-qr-tree-hero)", but the prompt describes **"Iris — Smart AI Assistant"**, a dark hero with a 3D robot. The prompt never mentions "Sakura" or a QR tree. | Prompt preserved verbatim; folder/video names preserved; project README titled by the prompt's own subject ("Iris") with the discrepancy noted in *Original Project Information*. |
| `Autoforge`, `Kicklab`, `Vellcraft`, `Maison`, `Vellum` | Folder names differ from prompt subjects (VANTA R, Aero Drift, VELL, MAISON EDIT, VELLUM). | Same treatment: names preserved, mapping documented. |
| Autoforge, Berrybell, Casebook | First body line is the meta-instruction "Give me the superdetailed exact prompt…", not prompt content proper. | Preserved verbatim inside the prompt block — removal would alter the original document. |
| Sakura, Vellum | No `#` heading line. | Original text untouched; the structured README supplies titles. |

## 13. Changes planned and their reasons (executed in Phases 3–5)

| # | Planned change | Reason |
|---|---|---|
| 1 | Move all projects into `prompts/<project>/` with `assets/` subfolders for the videos | Implements the recommended architecture; folders and video filenames stay traceable |
| 2 | Generate a structured README for every project (14-section template) embedding the complete original prompt verbatim in a fenced copyable block | Professional presentation + GitHub-native Copy button, zero prompt alteration |
| 3 | Create 4 category index files based on the actual content groups | Discovery/navigation; categories follow content, not guesses |
| 4 | Create a professional root `README.md` (header, TOC, featured projects, full directory, categories, how-to-use, contribution, license status, footer) | The repository had no homepage at all |
| 5 | Add `MASTER_GUIDE.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `CHANGELOG.md` | Mandated open-source documentation; CHANGELOG records only this reorganisation (no invented history) |
| 6 | Add `.github/` issue templates, PR template, and a stdlib-only Python link/validation workflow | Community health + lightweight automated checks; no external dependencies |
| 7 | Write `CONTENT_VALIDATION_REPORT.md` from **actually executed** checks | Proves preservation and link integrity without claiming unperformed checks |
| 8 | Package `Prompt-Store-Final.zip` (excluding `.git/`) | Mandated final deliverable |
| 9 | Do **not** create a LICENSE | No license may be selected on the owner's behalf; README states the actual status instead |
| 10 | Do **not** push to GitHub from this environment | No authorised GitHub write access is available here; changes are delivered as a verified ZIP, reported honestly |

---
*End of audit. Every statement above reflects checks actually performed on commit `16a8ea4` of mdmubarokhosin/Prompt-store.*
