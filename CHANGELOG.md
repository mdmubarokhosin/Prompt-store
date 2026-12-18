# Changelog

All meaningful changes to this repository are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project aims to record only changes that actually happened — no invented historical releases.

---

## [Unreleased]

Nothing currently staged. Future changes will be listed here until the next dated release.

## [1.0.0] — 2026-12-18 · Repository Reorganization

The first documented structural release. Based entirely on the original content commit `16a8ea4` ("prompt added", 2026-12-17) — **no prompts were added, removed, or altered in this release**.

### Added

- Root `README.md` — professional repository homepage: header with factual badges, clickable Table of Contents, Featured Projects, the complete 15-project directory, category links, usage instructions, documentation index, contribution section, license status and footer. *(The repository previously had no root README at all.)*
- `MASTER_GUIDE.md` — permanent rulebook for maintainers and future AI agents: project identity, GitHub-only architecture, folder structure, README template, preservation policy, link and naming conventions, validation checklist, change management and packaging instructions. Protected by an absolute preservation rule.
- `PROJECT_AUDIT_REPORT.md` — full audit of the original repository: structure, complete project/README/prompt/media inventories, categories identified, organisational problems, preservation requirements, final structure and the old→new path mapping.
- `CONTENT_VALIDATION_REPORT.md` — results of the actually executed validation checks (Markdown integrity, relative link resolution, media integrity, verbatim prompt preservation, ZIP verification).
- `CHANGELOG.md` — this file.
- `CONTRIBUTING.md` — contribution workflow, required folder structure, README formatting rules, prompt preservation requirements, media requirements, PR process and quality expectations.
- `CODE_OF_CONDUCT.md` — contributor code of conduct with enforcement guidelines.
- `SECURITY.md` — security reporting policy using GitHub's private vulnerability reporting (no private contact invented).
- `categories/` — four category index files created from the actual content: `fashion-and-e-commerce.md` (6 projects), `food-and-beverage.md` (3), `automotive-and-product-configurators.md` (2), `heroes-and-landing-pages.md` (4).
- Structured project READMEs for **all 15 projects** following the 14-section template, each embedding its **complete original prompt verbatim** inside a copyable fenced code block, linking its genuine demo video, and documenting original-folder provenance and any naming discrepancies (e.g. the Sakura folder vs. the Iris prompt subject).
- `.github/ISSUE_TEMPLATE/` — `bug_report.md`, `prompt_request.md`, `documentation.md`.
- `.github/PULL_REQUEST_TEMPLATE.md` — contribution checklist.
- `.github/workflows/markdown-validation.yml` — lightweight, dependency-free (Python stdlib only) documentation-quality check: project README completeness, relative link resolution, media existence, directory coverage and placeholder scan.

### Changed

- Repository layout: the fifteen project folders moved from the repository root into `prompts/<slug>/`, each with an `assets/` subfolder holding its demo video. Original folder names with spaces were normalised to lowercase-hyphenated slugs (`Fitting Room` → `fitting-room`, `Stone Mill Matcha` → `stone-mill-matcha`); the complete mapping is recorded in `PROJECT_AUDIT_REPORT.md`.
- Demo videos moved into their project folders (`prompts/<slug>/assets/`, original filenames preserved) and linked from their project READMEs — they were previously unreferenced by anything.

### Preserved (unchanged)

- All 15 original prompts — byte-for-byte, verified by automated comparison of the embedded blocks against the original commit's files.
- All 15 demo videos — unmodified, original filenames kept (including `Vellum Free Fashion 3D AI Website Template MotionSites.mp4`).
- All original content details, including meta lines, external references and known naming mismatches, documented rather than "corrected".

### Deliberately not added

- `LICENSE` — no license may be chosen on the owner's behalf without authorisation; the README documents the actual status instead.
- `assets/logo|banners|shared/` — no genuine shared branding assets exist; empty directories are not created.
- Any website, application code, build system or dependencies — the project stays GitHub-native and Markdown-only.

---

[1.0.0]: https://github.com/mdmubarokhosin/Prompt-store
[Unreleased]: https://github.com/mdmubarokhosin/Prompt-store
