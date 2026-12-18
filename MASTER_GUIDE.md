# MASTER_GUIDE.md — Permanent Project Rulebook

> ## ABSOLUTE PRESERVATION RULE
>
> **NEVER DELETE, RENAME, REPLACE, OR OVERWRITE THIS FILE (`MASTER_GUIDE.md`) WITHOUT EXPLICIT AUTHORIZATION FROM THE REPOSITORY OWNER.**
>
> Every future AI agent and every human maintainer **must read this file completely before making any repository change**. Any future modification must preserve the instructions below and update them only when strictly necessary, recording the change in `CHANGELOG.md`.

---

## Table of Contents

1. [Project Purpose and Identity](#1-project-purpose-and-identity)
2. [GitHub-Only Markdown Repository Architecture](#2-github-only-markdown-repository-architecture)
3. [Complete Folder Structure](#3-complete-folder-structure)
4. [Project README Template](#4-project-readme-template)
5. [Root README Maintenance Rules](#5-root-readme-maintenance-rules)
6. [Category Organization Rules](#6-category-organization-rules)
7. [Original Prompt Preservation Policy](#7-original-prompt-preservation-policy)
8. [Copyable Prompt Formatting Rules](#8-copyable-prompt-formatting-rules)
9. [Media and Screenshot Management Rules](#9-media-and-screenshot-management-rules)
10. [Relative Link Conventions](#10-relative-link-conventions)
11. [Naming Conventions](#11-naming-conventions)
12. [Contribution Guidelines](#12-contribution-guidelines)
13. [Validation Checklist](#13-validation-checklist)
14. [Change Management Rules](#14-change-management-rules)
15. [Repository Packaging Instructions](#15-repository-packaging-instructions)
16. [Future Maintenance Workflow](#16-future-maintenance-workflow)

---

## 1. Project Purpose and Identity

- **Name:** Prompt Store.
- **Identity:** a GitHub-based, open-source **AI prompt collection**. Each "project" is one complete, extremely detailed prompt that instructs an AI coding agent to recreate a specific interactive web page exactly.
- **Audience:** developers and designers who want production-grade reference prompts to copy into AI agents (Claude Code, Cursor, Copilot Workspace, Codex, and similar).
- **Promise to visitors:** every prompt is preserved complete and unaltered, documented with accurate summaries, and copyable with one click from GitHub's native Copy button.
- **Source of truth for history:** commit `16a8ea4` ("prompt added", 2026-12-17) is the original content commit. All original prompts and demo videos come from it.

## 2. GitHub-Only Markdown Repository Architecture

This project is **exclusively** a GitHub-based Markdown repository. It is **NOT** a website, web application, SaaS product, CMS, or software project. GitHub's repository interface and Markdown rendering provide the entire user experience.

**Strictly prohibited — do not create or introduce:**

- Frontend applications (Next.js, React, Vue, Angular, or any other app framework in this repository).
- Application backends (PHP, Laravel, Node.js, Python applications, servers).
- Databases, auth systems, user dashboards, REST/GraphQL APIs, hosting or deployment infrastructure.
- An independent search engine or custom web interface.
- Unnecessary build systems, package managers, or application dependencies.

**Allowed:** Markdown files, repository folders, documentation, images/GIFs/videos as project media, and GitHub-native features (issues, PRs, templates, one lightweight Actions workflow for Markdown validation).

*Note:* prompts may *describe* any technology — that is their content. The rule applies to what is *added to this repository*, not to what the prompts say.

## 3. Complete Folder Structure

```
Prompt-store/
├── README.md                      # repository homepage (root README)
├── MASTER_GUIDE.md                # this rulebook
├── PROJECT_AUDIT_REPORT.md        # audit of the original repository
├── CONTENT_VALIDATION_REPORT.md   # validation results for the final state
├── CHANGELOG.md                   # meaningful repository changes
├── CONTRIBUTING.md                # contribution instructions
├── CODE_OF_CONDUCT.md             # contributor code of conduct
├── SECURITY.md                    # security reporting policy
├── prompts/                       # one folder per project
│   └── <project-slug>/
│       ├── README.md              # structured project README (14 sections)
│       └── assets/                # project-specific media (demo videos)
├── categories/                    # one index file per category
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

**Rules:**

- Do not create empty or unnecessary directories. `assets/logo|banners|shared/` were deliberately **not** created because no genuine shared branding assets exist; create them only when real assets arrive.
- Do not force projects into unrelated categories; create new category files only when real content supports them.
- Keep all internal navigation functional; every list entry must link somewhere that exists.

## 4. Project README Template

Every project README (`prompts/<slug>/README.md`) must keep this exact 14-section structure, in this order:

1. **Project Title** (`#` heading, plus tagline quote and breadcrumb navigation)
2. **Short Description**
3. **Project Overview**
4. **Project Category** (link to the category file)
5. **Preview / Demo** (link to the genuine demo video in `assets/`)
6. **Screenshots Gallery** (honest message if none exist)
7. **Key Features** (derived strictly from the original prompt)
8. **Technology Stack** (only technologies the prompt explicitly names)
9. **Original Project Information** (original folder name, original file, video metadata, first-published commit, discrepancy notes)
10. **Complete Original AI Prompt** (the verbatim prompt in a copyable fenced block — see section 8)
11. **How to Use This Prompt** (numbered steps)
12. **Important Notes** (fidelity note, CDN note, project-specific notes)
13. **Related Projects** (2–3 sibling projects, relative links)
14. **Back to Prompt Store** (links back to root README)

Additional invariants:

- The H1 title may follow the *prompt's own subject* even when the folder name differs (e.g. `prompts/sakura/` is titled "Iris — Smart AI Assistant Hero"); the divergence must be documented in section 9.
- Never claim a demo, video, YouTube link, screenshot or statistic that does not exist in the repository.

## 5. Root README Maintenance Rules

- The root `README.md` is the repository homepage. It must always contain: header (name, tagline, badges), Table of Contents with working anchors, Featured Projects, **the complete project directory (all projects, none omitted)**, Categories, How to Use, Repository Documentation, Contributing, License and Credits, and a footer.
- When a project is added or removed, update: the project count in the header badge, the Complete Project Directory table, the relevant category file, and the Table of Contents if sections change.
- Badges must only state verifiable facts. Do not add star/download/contributor badges, and never add a license badge until a LICENSE file actually exists.
- Every anchor link in the Table of Contents must resolve (GitHub anchors are lowercase, hyphenated, punctuation-stripped).

## 6. Category Organization Rules

- Categories are derived from actual content, never invented ahead of content. Current categories and their members:
  - `fashion-and-e-commerce` — fitting-room, kicklab, maison, vellcraft, vellum, virtualfit
  - `food-and-beverage` — berrybell, kalapa, stone-mill-matcha
  - `automotive-and-product-configurators` — autoforge, veyra
  - `heroes-and-landing-pages` — casebook, facet, sakura, saltline
- Every project must appear in **at least one** category, with an accurate description and a relative link to its README.
- A project may appear in multiple categories when genuinely relevant; link to it from each — never duplicate the prompt itself.
- Each category file ends with a link back to the root README.

## 7. Original Prompt Preservation Policy

**The original AI prompts are the most valuable content in this repository.**

- **Never** delete an existing prompt.
- **Never** rewrite a prompt in a way that changes its original meaning.
- **Never** shorten, summarize, trim or paraphrase an original prompt.
- **Never** remove requirements, instructions, code examples, tables, URLs or important details.
- **Never** replace an original prompt with an AI-generated alternative.
- **Never** silently fix errors inside a prompt. If a prompt contains mistakes or outdated instructions, keep the original text and document suggested improvements separately (audit report, issue, or the README's notes — clearly outside the prompt block).
- **Never** change the purpose of an existing project or invent project features.
- Improvements to *formatting around* the prompt (headings, spacing, navigation, summaries) are allowed and encouraged.
- The canonical copy of every original prompt lives in section 10 of its project README. Do not keep duplicate copies of the same prompt elsewhere in the repository.

## 8. Copyable Prompt Formatting Rules

- The complete original prompt must sit inside a **fenced code block** so GitHub renders its native **Copy** button. Do not place the prompt as plain Markdown outside the block.
- **Fence length:** the outer fence must be longer than any backtick run inside the prompt. Compute it: `max(3, longest run of 3+ backticks in the content + 1)`. As of this writing, six prompts (kicklab, maison, stone-mill-matcha, vellcraft, veyra, virtualfit) contain their own three-backtick fences and therefore use a four-backtick outer fence.
- Do not syntax-highlight the prompt block (a bare fence); prompts are plain text.
- If a prompt is extremely long, the complete consolidated version must still be provided in one block; sectioned sub-blocks may be added *in addition*, never instead.
- Verify after every edit that the embedded text equals the original file content (whitespace-trimmed comparison is the accepted check — see the validation script).

## 9. Media and Screenshot Management Rules

- Preserve genuine project media. Currently that is **one demo `.mp4` per project** in `prompts/<slug>/assets/`, all verified H.264.
- Keep original media filenames (including the spaces in `Vellum Free Fashion 3D AI Website Template MotionSites.mp4`) — renames break traceability; URL-encode spaces in Markdown links (`%20`).
- Use relative image/video paths from the README's location (`assets/<file>`, `../<other-project>/assets/<file>`).
- Project-specific media lives in its project folder; shared branding assets would live under `assets/` — but never create those folders empty.
- Do not use unrelated stock images as project screenshots. Do not invent image URLs. Do not claim a demo where none exists.
- If a project has no static screenshots, the Screenshots Gallery section says so honestly and points to the demo video.
- YouTube-style thumbnail embeds are allowed **only** with a verified real video ID; none exists today, so none are used.
- For large videos, keep linking to the committed file (GitHub streams it from the blob view); do not duplicate media to "save" visitors clicks.

## 10. Relative Link Conventions

- Use **relative Markdown links** for all internal navigation:

| From | To | Correct link |
|---|---|---|
| root `README.md` | project README | `prompts/<slug>/README.md` |
| root `README.md` | category file | `categories/<slug>.md` |
| project README | root README | `../../README.md` |
| project README | category file | `../../categories/<slug>.md` |
| project README | sibling project | `../<other-slug>/README.md` |
| project README | its video | `assets/<file>` (spaces → `%20`) |
| category file | project README | `../prompts/<slug>/README.md` |
| category file | root README | `../README.md` |

- Spaces inside link targets must be percent-encoded.
- External links (https) are used only for genuinely external, verified targets (the GitHub repository itself, the external VEYRA project). Internal navigation must never use absolute GitHub URLs.

## 11. Naming Conventions

- **Project folders:** lowercase, hyphenated, matching the original folder name with spaces replaced by hyphens (`Fitting Room` → `fitting-room`). Original names are preserved inside each README's *Original Project Information* table.
- **Category files:** lowercase, hyphenated, named after the category (`food-and-beverage.md`).
- **Root documents:** exact names — `README.md`, `MASTER_GUIDE.md`, `PROJECT_AUDIT_REPORT.md`, `CONTENT_VALIDATION_REPORT.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`.
- **Media files:** keep the original filenames; do not rename committed videos.
- **README titles:** use the prompt's own subject; where folder and subject differ, document it (see the Sakura/Iris case).
- New project slugs must be unique, lowercase, hyphenated, and stable once published.

## 12. Contribution Guidelines

Contributions follow [CONTRIBUTING.md](CONTRIBUTING.md). Summary:

- New prompts require: a new `prompts/<slug>/` folder, a full 14-section README with the verbatim prompt, a demo video or an honest "preview not available" state, an entry in the root README directory and a category file.
- Documentation changes must keep the structures defined in this guide.
- Every PR uses `.github/PULL_REQUEST_TEMPLATE.md`; the reviewer checklist in section 13 applies.

## 13. Validation Checklist

Run before every merge and before every release packaging. The Actions workflow automates a subset; the rest is manual.

**Automated (`.github/workflows/markdown-validation.yml`, Python stdlib only):**

- [ ] Every `prompts/*/README.md` exists and is non-empty (> 500 characters).
- [ ] Every relative `.md` link inside all Markdown files resolves to an existing file.
- [ ] Every relative image/video path resolves to an existing file.
- [ ] Every project folder contains an `assets/` directory with at least one media file.
- [ ] Every project slug appears in the root README directory table.
- [ ] Every project is covered by at least one category file.
- [ ] No `TODO`, `XXX`, `【…】`, `undefined`, `NaN` placeholders in Markdown.

**Manual:**

- [ ] Each embedded prompt equals its original verbatim content (trimmed comparison).
- [ ] Outer fence length exceeds any inner backtick run (section 8).
- [ ] Root README project count matches the actual number of project folders.
- [ ] Featured Projects, categories and directory entries link correctly.
- [ ] No fake media, invented statistics, or placeholder screenshots were introduced.
- [ ] No application code, dependencies, secrets, or private configuration were added.
- [ ] `CHANGELOG.md` updated for meaningful changes.

Record results honestly in `CONTENT_VALIDATION_REPORT.md` — never report a check as passed if it was not actually performed.

## 14. Change Management Rules

- This is an improvement-over-existing repository, not a rebuild-from-scratch. Understand before changing; map old paths to new paths.
- Do not remove files without verifying their purpose. Do not overwrite files without inspecting their contents.
- If an important ambiguity cannot be resolved from the repository itself, make the **safest non-destructive decision** and document it (audit report or CHANGELOG) rather than silently deleting or inventing information.
- Destructive operations (deleting a project, renaming folders again, changing the prompt policy) require explicit owner authorization and a CHANGELOG entry.
- `MASTER_GUIDE.md` itself may only be updated when necessary, preserving existing instructions (see the preservation rule at the top).

## 15. Repository Packaging Instructions

- The release artifact is **`Prompt-Store-Final.zip`** containing the complete repository.
- **Exclude:** `.git/` history, temporary caches, build outputs, editor files (`Thumbs.db`, `.DS_Store`, `*.swp`), secrets/credentials/private configuration, and unrelated files.
- Verify before delivery: the ZIP exists; it opens; its file listing matches the expected structure; every expected project is included; every prompt is included; `MASTER_GUIDE.md` exists inside it; the latest validated changes are included.
- Example packaging command (run from the repository's *parent* directory):

  ```sh
  zip -r Prompt-Store-Final.zip Prompt-store -x "*/.git/*" "*.DS_Store" "*/__pycache__/*"
  ```

## 16. Future Maintenance Workflow

1. **Read this guide first** — especially the preservation rule at the top.
2. Inspect the current state (`git pull`, review the directory, read the CHANGELOG).
3. Plan changes; record anything destructive for explicit authorization.
4. Implement following sections 4–11 (templates, links, naming).
5. Run the validation checklist (section 13); fix failures at the source, not by patching symptoms.
6. Update `CHANGELOG.md` with a meaningful entry.
7. Package or push; report honestly what was verified and what remains open.

---

*Maintained by the repository owner. Last major revision: 2026-12-18 — initial rulebook written during the repository reorganization (see [CHANGELOG.md](CHANGELOG.md)).*
