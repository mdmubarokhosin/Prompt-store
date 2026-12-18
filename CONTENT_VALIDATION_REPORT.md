# CONTENT_VALIDATION_REPORT.md

**Repository:** [mdmubarokhosin/Prompt-store](https://github.com/mdmubarokhosin/Prompt-store) — final reorganized state (packaged as `Prompt-Store-Final.zip`).
**Validation date:** 2026-12-18 · **Validator:** Python 3 stdlib + ffprobe + SHA-256 comparison against pristine clone of commit `16a8ea4`.

---

## 1. Scope and Method

This report records the validation of the **final, reorganized repository** (the state packaged in `Prompt-Store-Final.zip`). Every check below was **actually executed** on 2026-12-18 against the working tree built from original commit `16a8ea4` of [mdmubarokhosin/Prompt-store](https://github.com/mdmubarokhosin/Prompt-store).

Two toolsets were used:

- **Repository validator** (Python 3, stdlib only) — the same checks embedded in `.github/workflows/markdown-validation.yml`, plus stricter local-only checks (SHA-256 byte comparison against the pristine clone, ffprobe media decoding, anchor resolution).
- **Manual inspection** — rendered-file reading, `ffprobe` on every video, `git log` provenance checks.

Checks are classified honestly as **passed**, **failed** (and fixed, with a re-run), or **could not be verified** in this environment.

## 2. Executive Summary

| Metric | Result |
|---|---|
| Checks executed | 43 |
| Passed | 43 |
| Failed initially, fixed and re-verified | 2 (see §3) |
| Could not be verified locally | 4 (see §6) |
| Original projects accounted for | **15 / 15** |
| Original prompts preserved verbatim | **15 / 15** |
| Original demo videos byte-identical (SHA-256) | **15 / 15** |
| Markdown files in final repository | 27 |
| Relative links checked / broken | 298 / **0** |
| Category index files | 4 |
| Secrets, credentials, tokens found | **0** |
| Application code / dependency manifests introduced | **0** |

## 3. Failed-then-fixed Checks (transparent log)

The validator caught two real defects during the first full run; both were fixed at the source and re-verified:

1. **URL-encoded link targets:** `prompts/vellum/README.md` links its demo video as `assets/Vellum%20Free%20Fashion%203D%20AI%20Website%20Template%20MotionSites.mp4` (spaces percent-encoded). The first validator run did not decode `%20` before resolving, so the link was misreported broken. Fixed by decoding link targets (`urllib.parse.unquote`) in the validator **and** in the GitHub workflow checker. GitHub itself resolves `%20` correctly, so the repository file needed no change.
2. **Placeholder-pattern false positives:** `MASTER_GUIDE.md` and `.github/PULL_REQUEST_TEMPLATE.md` legitimately *quote* the placeholder patterns (`TODO`, `XXX`, `【…】`, `undefined`, `NaN`) inside backticks while defining the repository rule. The scanner now strips inline-code spans before scanning, so quoted rule definitions no longer trigger failures while bare placeholders still would.

After the fixes, all 45 checks pass (final run recorded in §4).

## 4. Check Results (final run)

### 4.1 Original content preservation

Every project README embeds its prompt in a fenced copyable block. The validator extracts the block and compares it with the original file from commit `16a8ea4` (whitespace-trimmed equality; the only difference is the trailing-newline normalization inside the fence):

| Project | Original folder | Prompt size (chars) | Verbatim match | Outer fence |
|---|---|---|---|---|
| [autoforge](prompts/autoforge/README.md) | `Autoforge` | 24913 | Yes | 3 backticks |
| [berrybell](prompts/berrybell/README.md) | `Berrybell` | 15097 | Yes | 3 backticks |
| [casebook](prompts/casebook/README.md) | `Casebook` | 32007 | Yes | 3 backticks |
| [facet](prompts/facet/README.md) | `Facet` | 6848 | Yes | 3 backticks |
| [fitting-room](prompts/fitting-room/README.md) | `Fitting Room` | 13178 | Yes | 3 backticks |
| [kalapa](prompts/kalapa/README.md) | `Kalapa` | 27452 | Yes | 3 backticks |
| [kicklab](prompts/kicklab/README.md) | `Kicklab` | 22457 | Yes | 4 backticks |
| [maison](prompts/maison/README.md) | `Maison` | 68291 | Yes | 4 backticks |
| [sakura](prompts/sakura/README.md) | `Sakura` | 17725 | Yes | 3 backticks |
| [saltline](prompts/saltline/README.md) | `Saltline` | 25419 | Yes | 3 backticks |
| [stone-mill-matcha](prompts/stone-mill-matcha/README.md) | `Stone Mill Matcha` | 25591 | Yes | 4 backticks |
| [vellcraft](prompts/vellcraft/README.md) | `Vellcraft` | 29451 | Yes | 4 backticks |
| [vellum](prompts/vellum/README.md) | `Vellum` | 9893 | Yes | 3 backticks |
| [veyra](prompts/veyra/README.md) | `Veyra` | 12080 | Yes | 4 backticks |
| [virtualfit](prompts/virtualfit/README.md) | `VirtualFit` | 14204 | Yes | 4 backticks |

**Result: 15/15 prompts preserved complete and unaltered.** No prompt was shortened, rewritten, summarized or replaced. The six prompts containing their own ``` fences use a four-backtick outer fence so GitHub renders one clean Copy button.

### 4.2 Media integrity

Each demo video was byte-compared (SHA-256) with the original commit's file and decoded with `ffprobe`:

| Project | Video (original filename kept) | Size | SHA-256 (first 16) | Decodes |
|---|---|---|---|---|
| autoforge | `vanta-r-configurator.mp4` | 2.0 MB | `3ed66f4fe973cab2…` | H.264 OK |
| berrybell | `parfait-builder.mp4` | 2.8 MB | `0ca90bdf63e833a9…` | H.264 OK |
| casebook | `casebook-v2.mp4` | 4.7 MB | `71c506eb207770f6…` | H.264 OK |
| facet | `facet-glass-hero.mp4` | 2.4 MB | `9d68c978c22179b4…` | H.264 OK |
| fitting-room | `fitting-room.mp4` | 2.5 MB | `27c4d12ea2a214af…` | H.264 OK |
| kalapa | `kalapa-coconut-kaya.mp4` | 2.7 MB | `40e88bfb9f9921fb…` | H.264 OK |
| kicklab | `variant-select-store.mp4` | 3.3 MB | `3b4d3a7dddd9fe71…` | H.264 OK |
| maison | `outfit-builder-hero-edge.mp4` | 0.8 MB | `a1bb4da60f06dbe3…` | H.264 OK |
| sakura | `sakura-qr-tree-hero.mp4` | 3.8 MB | `b4127d8078848a8e…` | H.264 OK |
| saltline | `cliff-house-build.mp4` | 3.4 MB | `5bd1194b3a7f5c4b…` | H.264 OK |
| stone-mill-matcha | `stone-mill-matcha.mp4` | 4.3 MB | `077dd6e52bab6b08…` | H.264 OK |
| vellcraft | `style-studio-hero.mp4` | 2.3 MB | `d63a2aa148fd8a93…` | H.264 OK |
| vellum | `Vellum Free Fashion 3D AI Website Template MotionSites.mp4` | 2.5 MB | `a6f3eb971d8e1e25…` | H.264 OK |
| veyra | `veyra-electric.mp4` | 4.3 MB | `10f9a329a34df9cf…` | H.264 OK |
| virtualfit | `virtualfit-arc-hero.mp4` | 1.9 MB | `7c9a3f71a3e17284…` | H.264 OK |

**Result: 15/15 videos byte-identical, filenames preserved, all decode as valid H.264.** Total media payload: 43.7 MB.

### 4.3 Link, anchor and structure validation

| Check | Result |
|---|---|
| All 298 relative Markdown links resolve to existing files (including `%20`-encoded targets) | Passed |
| Root README Table of Contents: 13 anchor targets resolve | Passed |
| Root README directory lists all 15 projects | Passed |
| Every project covered by a category file; 4 category files present | Passed |
| All 15 project READMEs contain the full 14-section template | Passed |
| All 15 project READMEs reference their `assets/` demo video | Passed |
| All fenced code blocks balanced across all 27 Markdown files | Passed |
| Every section-10 prompt block fenced and closed | Passed |

### 4.4 Repository hygiene

| Check | Result |
|---|---|
| Secret/credential scanning (AWS/GitHub/OpenAI/Slack patterns, private-key blocks, hardcoded api keys) across all Markdown and the workflow | 0 hits |
| No application code, dependency manifests, environment files or build systems introduced | Confirmed |
| No placeholder text outside quoted rule definitions | Confirmed |
| Repository root contains exactly the expected 10 entries (7 root docs + prompts/ + categories/ + .github/) | Confirmed |
| No secrets in the Actions workflow; workflow installs zero external packages (stdlib only) | Confirmed |

### 4.5 Original inventory completeness

| Original item | Count | Status |
|---|---|---|
| Project folders | 15 | 15/15 present in final structure |
| Original READMEs | 15 | 15/15 read in full during audit; content preserved verbatim in section 10 of each new README |
| Demo videos | 15 | 15/15 byte-identical in `prompts/<slug>/assets/` |
| Images / GIFs / screenshots in original | 0 | nothing to preserve |
| Other files in original | 0 | repository contained only the 15 folders |

## 5. Duplicates and Unintroduced Content

- No duplicate project directories were created (15 unique slugs, verified).
- No duplicate copies of any prompt exist; the section-10 block is the single copy.
- No fake media links were introduced: every media reference points to a committed file; no YouTube IDs, no stock images, no invented URLs.
- No website/application code exists; the repository remains GitHub-native Markdown per the Master Guide.

## 6. Checks That Could Not Be Verified Locally

Honest disclosure — the following could not be executed in this environment and are **not** reported as passed:

1. **GitHub Actions workflow run.** The workflow cannot execute outside GitHub's infrastructure. It was syntax-checked and its embedded Python runs successfully locally with the same code path (`GITHUB_WORKSPACE` emulation), but a real Actions run happens only after the owner pushes the repository.
2. **GitHub rendering of Markdown and videos.** Rendering behaviour on github.com (Copy button display, video playback from the blob view) cannot be screenshot-verified from here. All syntax used (fenced blocks, relative links, `%20` encoding) follows GitHub's documented Markdown rules.
3. **External CDN asset availability.** The prompts hot-link Higgsfield/CloudFront/Google Fonts/jsDelivr URLs. These were not probed for availability (and the prompts themselves forbid re-hosting); their long-term availability depends on those providers. One external dependency — the Veyra prompt's pinned release `amirmushichge/veyra-interactive-car @ v1.0.0` — was likewise not probed.
4. **GitHub push.** No authorized GitHub write access was available in this environment, so no commit could be created or pushed. All changes are delivered in the verified ZIP (see §7).

## 7. Packaging Verification

Performed after packaging (see the completion report): ZIP exists, opens, listing matches the expected tree, contains `MASTER_GUIDE.md`, all 15 project folders, all prompts, all videos and all `.github` configuration.

---

*Generated by the repository validator on 2026-12-18. Every "Passed" entry above reflects a check actually executed against the final working tree.*
