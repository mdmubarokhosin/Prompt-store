# VEYRA — Electric Vehicle Design Study

> Reproduce a pinned interactive EV showcase release, byte-for-byte.

**[Prompt Store](../../README.md)** › **[Automotive & Product Configurators](../../categories/automotive-and-product-configurators.md)** › VEYRA — Electric Vehicle Design Study

---

## 1. Project Title

**VEYRA — Electric Vehicle Design Study** — prompt `veyra` in the Prompt Store collection.

## 2. Short Description

A coding-agent prompt to reproduce the finished **VEYRA** interactive scene from a pinned public release (v1.0.0 of the veyra-interactive-car repository): a single interactive scene with a framed media plane, four hotspots, contextual menus, two technical detail views and a compact footer — a faithful reproduction task, not a fresh redesign.

## 3. Project Overview

The prompt is written as an implementation contract. It pins the release ZIP, reference screenshots and asset base, then locks the visual contract (Space Grotesk 400 only, a studio palette, one shared 1672:941 image plane, one white 3px frame), the asset contract (release media with unchanged bytes, case-exact filenames), and the interaction contract (four image-relative hotspots, hover-video playback rules with forward/reverse handling, the overview-entering-detail-returning state machine, and independent paint/wheel menus). It prescribes pnpm verification commands, multi-viewport browser checks, honest reporting of limitations, and forbids inventing media, enabling dormant features, or publishing anything.

## 4. Project Category

[Automotive & Product Configurators](../../categories/automotive-and-product-configurators.md)

## 5. Preview / Demo

The project's genuine demo reel, committed with the original prompt, plays the full interaction:

[Watch the demo video — `veyra-electric.mp4` (1920x1412, 4.3 MB)](assets/veyra-electric.mp4)

*(GitHub opens the video in its built-in player. No external demo URL, YouTube link or static screenshot exists for this project, so none is shown — the video above is the only genuine preview.)*

## 6. Screenshots Gallery

No static screenshots are stored in this repository for this project — the demo video above is the genuine preview. Want to add screenshots? Please read [CONTRIBUTING.md](../../CONTRIBUTING.md) first.

## 7. Key Features

- Four image-relative hotspots — Drive (25%, 48%), Battery (64%, 72%), Paint (55%, 51%), Wheels (48%, 71%) — with hover/focus hover-videos
- Canvas-composited hover playback: four off-DOM video elements, decode-gated frames, forward/reverse clip handoffs, never a black clearing frame
- overview-entering-detail-returning state machine with timing guards and reduced-motion support
- Drive and Battery detail views with component points, driver explanations, Back control and Escape return
- Paint (five finishes) and wheel (three designs) menus as independent render alternatives
- Verification flow: pnpm verify:reference / test / build, plus 1440x900, 1280x720 and 390x844 browser checks

## 8. Technology Stack

Only technologies explicitly named by the original prompt are listed:

- **Runtime** — Node.js 22+ with pnpm 10.15.1 and a frozen lockfile
- **Framework** — React + TypeScript (App.tsx, HoverVideo.tsx, content.ts) served by Vite on port 5220
- **Font** — Space Grotesk, weight 400 only — release font import, no synthetic bold
- **Assets** — the pinned release's public/media directory, bytes unchanged; no external generation providers

## 9. Original Project Information

| Field | Value |
|---|---|
| Original folder (commit `16a8ea4`) | `Veyra/` |
| Original file | `Veyra/README.md` (147 lines) |
| Prompt language | English |
| Demo video | `assets/veyra-electric.mp4` (1920x1412, 6.3 s, 4.3 MB) |
| First published | 2026-12-17, commit `16a8ea4` ("prompt added") |
| Repository | [mdmubarokhosin/Prompt-store](https://github.com/mdmubarokhosin/Prompt-store) |

**Original-content note:** Depends on an external pinned release (github.com/amirmushichge/veyra-interactive-car v1.0.0) — an external reference preserved verbatim from the original prompt.

## 10. Complete Original AI Prompt

The original prompt is preserved **complete and unaltered** below. Use GitHub's **Copy** button in the top-right corner of the block, then paste it into your AI coding agent.

````
# Recreate VEYRA — complete coding-agent prompt

You are an implementation agent with access to a terminal, filesystem and browser. Create and run the approved VEYRA automotive website in my local workspace. Complete the implementation and verification; do not stop at a plan.

## Objective and source of truth

Reproduce the finished interactive scene from this public release:

- Repository: https://github.com/amirmushichge/veyra-interactive-car
- Approved tag: `v1.0.0`
- Source ZIP: https://github.com/amirmushichge/veyra-interactive-car/archive/refs/tags/v1.0.0.zip
- Desktop reference: https://raw.githubusercontent.com/amirmushichge/veyra-interactive-car/v1.0.0/docs/images/desktop.png
- Phone reference: https://raw.githubusercontent.com/amirmushichge/veyra-interactive-car/v1.0.0/docs/images/mobile.png
- Asset base: https://raw.githubusercontent.com/amirmushichge/veyra-interactive-car/v1.0.0/public/media/

The reference source, media and stylesheet are authoritative. This is a faithful reproduction task. Obtain the pinned release and reuse its implementation. Do not substitute a freshly invented landing page, a different car, a simulated video, a new UI system or newly generated imagery. Do not claim that a text-only generative reconstruction is identical to the reference.

If Git/network tools are unavailable, explain the precise blocker and ask me to provide the release ZIP. Do not make a visually unrelated placeholder and call the task complete.

## Bootstrap

1. Inspect the current directory. If it already contains this project, read its instructions and check the working tree before making changes. Preserve local work. If the directory contains a different project, create a clearly named child directory; do not overwrite it or reset its Git history.
2. In a clean workspace, clone the tag:

```sh
git clone --branch v1.0.0 https://github.com/amirmushichge/veyra-interactive-car.git
cd veyra-interactive-car
git switch -c my-veyra
```

3. Read `AGENTS.md`, `README.md`, `docs/ARCHITECTURE.md`, `docs/MEDIA.md` and `docs/VERIFICATION.md`. Inspect both reference screenshots.
4. Use Node.js 22 or later and pnpm 10.15.1. Install pnpm if needed with the environment's normal package-manager mechanism. Keep the release dependency versions and lockfile. Do not introduce new application libraries.
5. Run:

```sh
pnpm install --frozen-lockfile
pnpm test
pnpm verify:reference
pnpm build
pnpm dev
```

6. Use http://127.0.0.1:5220/ as the local preview. If another process occupies it, identify the process and reuse it only if it serves this exact project. Do not kill unrelated processes. Use one deliberate alternate port only if necessary and report it clearly.

If adapting into another toolchain is explicitly required by my environment, first get the original Vite release running. Preserve the same React components, CSS, content and asset bytes; isolate framework plumbing from the reference behaviour. Report that the result is an adaptation if any reference files differ.

## Product and page

VEYRA is a fictional independent electric-vehicle design study. The page title is `VEYRA — Electric, inside out.` It is a single interactive scene with a lightweight header, title row, framed media, four hotspots, contextual menus, two technical detail views and a compact footer.

The header shows the `VEYRA` wordmark, `Electric vehicle design` on sufficiently wide screens, and `Independent concept`. The overview title is `Electric, inside out.` Supporting copy reads `Explore beneath the surface.` and `Select a point to begin.`

The footer has four aligned text groups: Electric drive, Battery architecture, Body finishes, Wheel designs. Preserve their exact text from App.tsx. A slim baseline shows `VEYRA — Design study` and the current scene's supporting sentence. Appearance menus temporarily replace the footer notes visually, leaving the car unobstructed.

Do not add buy buttons, prices, range estimates, performance specifications, brand claims, navigation sections, testimonials, cards or a contact form. Do not turn the page into a multi-screen marketing site. There is no runtime 3D model, no scroll-scrubbing timeline and no looping autoplay background.

## Visual contract

- Font: Space Grotesk, weight 400 only. Use the release font import. No synthetic bold.
- Primary colours: studio `#6b879d`, sky `#708fa2`, white `#ffffff`, muted text `#e1eaf0`, panel `#35586e`, electric green `#edff39`, dark accent text `#10190c`, thin white-alpha lines.
- The wordmark has restrained kerning. The title hierarchy comes from size and spacing, not heavier font weights.
- One shared image plane holds media and hotspots at a nominal 1672:941 ratio. Preserve the existing measurement formula and CSS variables.
- One white 3px outer frame encloses all media states; radius 16px on larger screens and 12px on phones. It must not alter media coordinates. No feather masks, background recolouring or duplicated blurred car silhouettes.
- Preserve the full visible car, both wheels, open hood and ground shadow.
- Hotspots are 48px interaction targets with compact electric-green discs, dark thin plus icons and restrained hover labels. Keep keyboard focus visible.
- Appearance panels use a consistent blue surface, 12px radius, thin border and readable labels. The panel stays outside the vehicle image, below the frame.
- Desktop header/title/media/footer align to the same measured width. At widths at most 900px, use the release stacked layout, 20px side margins and a two-column text footer.
- At desktop heights at most 780px, technical descriptions flow below the media. Do not shrink or move the image during entry/return to accommodate them.

Reuse `src/index.css` in full. These notes explain its intent; they do not replace the precise reference rules.

## Asset contract

Use the release's `public/media` directory with unchanged bytes. All assets are supplied. Keep filenames and nested paths case-exact.

Active exterior: `exterior-polished.png`.

Hover pairs:

- Drive: `hood-hover-forward.mp4`, `hood-hover-reverse.mp4`.
- Battery: `battery-hover-forward.mp4`, `battery-hover-reverse.mp4`.

Active technical images: `drive-blue.png`, `battery-blue.png`.

Paint: original exterior for Studio Silver; `config/electric-green.png`, `config/lime-green.png`, `config/sky-blue.png`, `config/graphite.png` for the remaining four choices.

Wheels: original exterior for Multi-spoke; `config/wheels-aero.png` for Aero Disc; `config/wheels-forged.png` for Sport Forged.

Keep earlier/dormant stills in the release too. `optics` and disabled detail-flight clip metadata in `content.ts` are not active features. Do not enable them or fabricate their missing videos.

Do not resize, recompress, retime, recolour or regenerate approved media. Do not send assets to an external generation provider during reproduction. Prefer local files served by Vite; do not leave playback dependent on temporary provider URLs.

## Interaction contract

There are exactly four overview points:

- Drive at x=25%, y=48%: hover/focus opens the hood; click enters the drive detail.
- Battery at x=64%, y=72%: hover/focus reveals the battery; click enters its detail.
- Paint at x=55%, y=51%: opens body-colour selection.
- Wheels at x=48%, y=71%: opens wheel selection.

Coordinates are image-relative. Do not position them against the whole screen.

### Hover playback

Retain `HoverVideo.tsx` exactly. It uses four off-DOM video elements and one canvas. Show frames only after decoding. Hold the last displayed frame at every handoff. Distinguish the currently settled pose from the latest desired hotspot.

Finish the active short forward clip before reversing. Finish its reverse before starting another system. Do not seek in the middle of independently retimed forward/reverse files to guess a matching pose. Rapid pointer changes update the desired target rather than starting overlapping playback.

On detail entry, freeze the currently visible hover frame until the opaque cutaway covers it. Reset only after that handoff. Preserve failure handling, the watchdog, cleanup and reduced-motion behaviour. Never introduce a black clearing frame.

### Detail navigation

Keep `overview → entering → detail → returning → overview` and the release's timing and guards. Do not trigger transitions while loading, already transitioning, or configuring appearance.

Drive and Battery each show their existing title, description, three component points/list entries and driver-oriented explanation. Click a point or list row to toggle its explanation. Keep the Back control and Escape return. Keep screen-reader status, focus handling and disabled states.

Click-to-detail is the approved CSS zoom/crossfade into a still image. Do not replace it with a new generated flight.

### Appearance

Only one mode is active at a time. On opening Paint or Wheels, stop requesting a hover pose and wait for the authored return to the neutral car. Show the selected appearance only when neutral and decoded. Do not place an appearance render over an open hood or X-ray frame.

Keep original hover/focus ownership, pointer corridor, pin-on-selection behaviour, leave timer, close timing and Escape. Disable unrelated points while the panel is active/closing. On close, restore the original car and unlock the other functions. Paint and wheel choices are independent render alternatives, not a combined configuration engine.

The menu must remain reachable from its point and must not cover the body or wheels. Preserve the desktop horizontal dock and phone-sized compact dock. Do not introduce an invisible full-page click blocker to keep it open.

## Verification

Treat the release source/media hashes as the reference test. If `pnpm verify:reference` fails during exact reproduction, identify why and restore the correct files. Do not regenerate the manifest just to pass.

Run existing unit checks and the production build. Inspect the actual browser, not just the source. At minimum check 1440x900, 1280x720 and 390x844; also check 1920x1080, 768x1024 and around 360px when the environment allows.

Exercise: default scene; every paint and wheel option; close and reopen; hood opening and return; battery reveal and return; rapid travel between system points; entry/return for both detail views; annotation toggles; Tab/Enter/Escape; pointer travel from hotspot to displaced menu; reduced motion. Verify no horizontal overflow, clipped primary controls, black endpoint, lost wheel, scale jump or video playing over an appearance selection.

Compare desktop and phone screenshots against the supplied references at matching viewport sizes. Allow normal browser/font rasterisation differences; do not claim pixel identity across every OS. Note any testing limits honestly, especially physical iOS/Safari and real touch devices.

Read known limitations before reporting a newly discovered regression. The reference contains an appearance-close focus race that can leave focus on the body; do not silently change behaviour in a reproduction task. Flag it and keep any future fix separately scoped.

## Optional LTX workflow

Do not use LTX to complete the reproduction. The files are already bundled. If I separately request new media, read `docs/LTX_API.md` and use https://console.ltx.io/api-keys for my own key. Never request that I paste the key into the conversation or expose it in a VITE_ variable.

Prepare a local dry run first. A paid submission needs my authorization for the specific cost and input upload. Keep outputs in `generated/`, preserve the saved job ID and resume interrupted polling instead of submitting twice. New generation cannot reproduce the approved image/video bytes deterministically.

## Finish

Return the working local preview URL, location of the project, release tag used, verification results and any real limitations. Keep the site running for review. Do not publish a website, push to my GitHub, create an account or incur generation charges unless I separately request that action. Preserve the repository license and attribution.
````

## 11. How to Use This Prompt

1. Read the sections above for a fast summary of what the prompt builds.
2. Copy the **Complete Original AI Prompt** with GitHub's Copy button.
3. Paste it into your AI coding agent (Claude Code, Cursor, Copilot Workspace, Codex, or similar) in an empty working folder.
4. Let the agent produce the files exactly as specified — the deliverable is a faithful reproduction of the pinned v1.0.0 release, verified with pnpm test / verify:reference / build.
5. Open the result in a browser and check the prompt's own acceptance checklist and breakpoints.
6. Customise what you need: brand names, copy, prices and colour values can be changed safely; the hot-linked asset URLs and the measured animation timings are calibrated to each other, so change them only deliberately.

## 12. Important Notes

- This prompt depends on an external repository and tag: github.com/amirmushichge/veyra-interactive-car @ v1.0.0. That project is outside this Prompt Store; its availability was not verified during the audit.
- The prompt explicitly forbids using LTX generation to complete the reproduction, forbids exposing API keys, and requires preserving the source repository's license and attribution.
- The prompt above is the original document from commit `16a8ea4`, preserved verbatim. Improvements or corrections are tracked in the repository's audit report, never silently edited into the prompt.
- All CDN assets referenced by the prompt (images, videos, fonts, models) are hot-linked from their original providers; none are stored in this repository.

## 13. Related Projects

[autoforge](../autoforge/README.md), [facet](../facet/README.md)

## 14. Back to Prompt Store

[Back to Prompt Store](../../README.md) · [Browse all categories](../../README.md#categories) · [Master Guide](../../MASTER_GUIDE.md)
