# ORREL — Fitting Room

> Slide a glass wardrobe rail; every piece that reaches the model is put on her.

**[Prompt Store](../../README.md)** › **[Fashion & Apparel E-Commerce](../../categories/fashion-and-e-commerce.md)** › ORREL — Fitting Room

---

## 1. Project Title

**ORREL — Fitting Room** — prompt `fitting-room` in the Prompt Store collection.

## 2. Short Description

A one-screen virtual fitting room for the invented fashion label **ORREL**. Eighteen garments hang as frosted-glass cards on rails to the model's left and right; sliding the rail brings a garment to her and a line of light sweeps down her body replacing what she wears. Six swatches recolour whatever she is wearing, live.

## 3. Project Overview

The scene is a bright daylight loft with the generated model full height in the centre. The rail position is a single wrapped number counting pieces; cards swing on spring physics against rail movement and settle to the nearest whole piece. Try-on works by compositing only the model's column of the selected garment image over the room, feathered at the edges. Because every garment is photographed vivid green on purpose, a WebGL shader separates and rebuilds the fabric in any of six colours with its own shading and sheen — and repaints the rail cards and floor reflection with the same rule. The prompt includes performance rules (draw only while animating, transforms only) and responsive layouts down to phones.

## 4. Project Category

[Fashion & Apparel E-Commerce](../../categories/fashion-and-e-commerce.md)

## 5. Preview / Demo

The project's genuine demo reel, committed with the original prompt, plays the full interaction:

[Watch the demo video — `fitting-room.mp4` (1600x900, 2.5 MB)](assets/fitting-room.mp4)

*(GitHub opens the video in its built-in player. No external demo URL, YouTube link or static screenshot exists for this project, so none is shown — the video above is the only genuine preview.)*

## 6. Screenshots Gallery

No static screenshots are stored in this repository for this project — the demo video above is the genuine preview. Want to add screenshots? Please read [CONTRIBUTING.md](../../CONTRIBUTING.md) first.

## 7. Key Features

- Wardrobe rail of 18 frosted-glass cards with momentum drag, per-card swing springs and wrap-around
- Try-on sweep: a warm light line travels head-to-feet, swapping the garment column mid-sweep
- Green-screen shader recolours the garment with per-fabric shading, sheen and leftover-green cleanup
- Six swatches (Black, Cream, Sky, Rust, Olive, Violet) with per-piece colour memory, repainting cards and reflection
- Glass product bar with name/price, sizes XS-XL, swatches and a cart fly-to-bag animation
- Reduced-motion fallback and strict performance rules (redraw only while a sweep or colour change runs)

## 8. Technology Stack

Only technologies explicitly named by the original prompt are listed:

- **HTML / CSS / Vanilla JavaScript** — one HTML file, one WebGL canvas, no framework and no libraries
- **WebGL shader** — chroma-key garment separation and recolour inside the model column
- **Font** — Outfit 300-600 (Google Fonts)
- **Assets** — 22 Higgsfield-hosted images (18 model poses, 3 garment sheets, 1 fallback) through the images.higgs.ai resizer

## 9. Original Project Information

| Field | Value |
|---|---|
| Original folder (commit `16a8ea4`) | `Fitting Room/` |
| Original file | `Fitting Room/README.md` (105 lines) |
| Prompt language | English |
| Demo video | `assets/fitting-room.mp4` (1600x900, 7.0 s, 2.5 MB) |
| First published | 2026-12-17, commit `16a8ea4` ("prompt added") |
| Repository | [mdmubarokhosin/Prompt-store](https://github.com/mdmubarokhosin/Prompt-store) |

## 10. Complete Original AI Prompt

The original prompt is preserved **complete and unaltered** below. Use GitHub's **Copy** button in the top-right corner of the block, then paste it into your AI coding agent.

```
# Fitting Room — slide a glass wardrobe rail and every piece that reaches the model is put on her (exact recreation prompt)

Build a one-screen virtual fitting room for an invented fashion label called **ORREL**. One HTML file, vanilla JavaScript, one WebGL canvas, no framework and no libraries. No real brands and no real people: the model is generated.

The idea: a model stands full height in the middle of a bright daylight loft. Eighteen garments hang as frosted glass cards on a rail to her left and right. Sliding the rail (scroll, drag, arrows, or clicking a card) brings a garment to her, and a line of light sweeps down her body replacing what she wears with that piece. Six swatches recolour whatever she is wearing, live. There is no headline; the scene is the message.

## Assets (use these exact URLs)

Eighteen pictures of the same room and the same model in the same pose, one per garment (16:9, 2688 px). In every one the garment is vivid green on purpose, so the page can recolour it. The first is also the room picture the canvas draws.

1. Satin slip dress: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_073722_dd173ff7-c0f4-421c-bdab-6f01002405d9.png&w=2688&q=90
2. Wrap midi dress: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_073824_a22812ac-69e9-461d-96b6-c767871bdbcd.png&w=2688&q=90
3. Blazer dress: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_073902_df0b1ff5-1179-4120-84be-793343eb2712.png&w=2688&q=90
4. Halter column gown: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_073940_f0a002c4-7167-4ee9-9a66-b2f3390c7b22.png&w=2688&q=90
5. Puff-sleeve mini: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_074022_6c8dcd73-03ae-4f87-9cfe-f35782882689.png&w=2688&q=90
6. Wide-leg jumpsuit: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_074120_877a97d8-e3d5-470a-8314-9fe3230f809e.png&w=2688&q=90
7. Belted shirt dress: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_074218_ad9af521-76d1-4031-b66b-fa148c40fc34.png&w=2688&q=90
8. Belted trench: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_074337_350d1224-16a9-41a4-a225-559d50f2053f.png&w=2688&q=90
9. Off-shoulder midi: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_074420_5371186c-308f-441d-bb9c-e45209e0ccdb.png&w=2688&q=90
10. Tailored suit: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_074458_427d8494-ec90-4123-b786-fe6f9abb8ad2.png&w=2688&q=90
11. Ribbed knit dress: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_074536_688e5e35-952c-4d50-8ddf-4e5c76e42f12.png&w=2688&q=90
12. Tiered maxi dress: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_074611_85ec7755-eda4-4cd0-8688-878520320351.png&w=2688&q=90
13. One-shoulder gown: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_074727_40cb8e4e-8fc0-4217-9b85-6c784920787b.png&w=2688&q=90
14. Corset tea dress: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_074805_f2be0e01-6872-4e47-959d-db652851a15a.png&w=2688&q=90
15. Cowl satin maxi: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_074843_440a825e-e404-4f87-b421-624529ce537c.png&w=2688&q=90
16. Bubble mini: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_074921_8709d38e-dcdf-4e90-9325-65aae9070482.png&w=2688&q=90
17. Ruched midi: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_075002_eb4457ec-c4da-45b3-be9f-dcf82aeee655.png&w=2688&q=90
18. Cape evening gown: https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_075040_336ec9af-11e7-40e0-bc59-afa5843bc67b.png&w=2688&q=90

Three garment sheets (21:9, the same eighteen pieces on hangers on white, also green; every rail card is a crop of one of these):

19. Sheet 1 (pieces 1–7): https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_074257_dd7bbd52-e8cd-4c93-b0b5-f86ee06ca366.png&w=2400&q=88
20. Sheet 2 (pieces 8–12): https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_074649_2a3433dd-5c4e-4bf8-83a4-1075198d6a2b.png&w=2400&q=88
21. Sheet 3 (pieces 13–18): https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_075118_b1869f8e-6f96-4fee-8f81-9dfb0cb46e61.png&w=2400&q=88
22. Small copy of picture 1 (plain-image fallback under the canvas): https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20261204_073722_dd173ff7-c0f4-421c-bdab-6f01002405d9.png&w=1600&q=80
23. Google Font: Outfit 300, 400, 500, 600. Stylesheet: https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600&display=swap

Total media: 22 images, 1 font family, no video. Icons are inline SVG.

## Colours, type, sizing

- Page background #DAD6D0 (only seen before the picture loads). All interface text white with a soft grey-blue text shadow so it reads on the bright room. Dark slate #2E3947 for text on white pills.
- Font: Outfit.
- The page never scrolls. Design at 1600 px wide with 1 rem = 10 px; root font-size is the smaller of viewport-width / 160 and viewport-height / 90, capped at 14 px.
- "Glass" everywhere means: a diagonal white gradient (42 % → 20 % → 32 % opacity), a 1 px white-85 % inner edge, a soft inner top highlight and a soft grey-blue drop shadow. No backdrop blur; the room is already softly out of focus.

## The room and the model

The room picture is 2688 × 1520: a bright loft with tall windows and a soft city view on the right, a pale polished floor with sun streaks, a sofa and plants, all softly blurred, and the model sharp in the exact centre, full height (head about 12 % from the top, feet about 86 %), with a faint reflection below her. The picture always covers the window (scaled 3 % larger than cover) and is centred on her. It drifts up to about 0.9 rem against the cursor.

## Layout

- **Brand**, top left: "ORREL", 2.6 rem, weight 500, letter-spacing .3 em.
- **Navbar**, a glass pill centred at the top (4.8 rem tall): Shop (active, underlined), Collections, About, then search, account and bag icons. The bag has a small white counter that pops in.
- **Progress ticks**, centred under the navbar: eighteen short white-40 % dashes; the one for the piece she wears is longer and solid white.
- **Rail**: two glass bars at 24.6 rem from the top, one from the left edge and one from the right edge, each stopping 21 rem short of the centre, so the rail never crosses her.
- **Garment cards**: glass cards 13.4 × 29 rem with a 2.2 rem radius, each hanging from the rail by a white outlined coat-hanger shape. Three are visible either side of her.
- **Arrows**: round 8.4 rem glass buttons at the left and right edges, vertically centred.
- **Product bar**, a glass pill centred 1.6 rem from the bottom, below her feet (8.4 rem tall): the piece's name over its price; a divider; six round swatches; a divider; "Size:" with round XS S M L XL buttons (M selected: white fill); a round glass cart button.

## The rail (core interaction 1)

- The rail position is one number that counts pieces; it wraps around all eighteen.
- A card's place comes from its distance d to the rail position: cards sit at 21 rem from the centre for distance 1, then every 16.6 rem further out. Between distance 1 and 0 a card slides in toward her, shrinks to 62 % and fades out, so the piece at the centre has no card: she is wearing it. Cards beyond distance 3.4 fade out. Farther cards are slightly smaller.
- Ways to move it: mouse wheel or trackpad (adds velocity), dragging anywhere on the scene (one piece per 16.6 rem of drag, with momentum, friction 0.94 per frame), the two arrows, the left/right keys, or clicking a card, which glides the rail by the shortest way so that card arrives at her (0.5 s plus 0.16 s per piece).
- When nothing is pushing it, the rail eases to the nearest whole piece.
- **Swing**: every card hangs from a pivot above its hanger and swings against the rail's movement (up to ±16°) with a spring (stiffness 0.08, damping 0.86), so the row sways and settles.
- Cards lift 0.6 rem and grow 3 % on hover. Cards also drift a little against the cursor, farther ones more.

## The try-on (core interaction 2)

- From each of the eighteen pictures only the model's column is kept (from 37 % to 63 % across, full height) as a texture; the canvas draws picture 1 as the room and, over that column, the column of the piece she wears, feathered 8 % at both sides.
- When the rail settles within a third of a piece of a new position, that piece is put on: a soft horizontal line of warm white light travels from above her head to below her feet in about 0.6 s; above the line she already wears the new piece, below it the old one.
- The bar's name and price slide up into place for the new piece, its swatch becomes selected, and the tick moves.

## Live colour (core interaction 3)

Every garment is green in the pictures so it can be separated from skin, hair and the room. In the shader, inside the model's column:
- key = (green − max(red, blue)) ÷ green; the garment mask rises smoothly from key 0.03 to 0.16.
- Where the mask is on, the pixel is rebuilt from the fabric's own shading v (its green value): colour × (0.46 + 1.06 v) + v³ × 0.36 for the sheen.
- Leftover green on edges, hair and in the floor reflection is removed by limiting green to 0.54 × (red + blue).

Fabric colours (linear multipliers) and swatches: Black .04 .04 .05 (#111114), Cream .95 .89 .78 (#EFE5D2), Sky .46 .68 .90 (#8FC0EA), Rust .62 .25 .14 (#A3482B), Olive .44 .46 .21 (#7B7D3A), Violet .56 .36 .75 (#9A62C4). Each piece starts in its own colour and remembers the one chosen for it. Choosing a swatch eases her garment to it and repaints that piece's card on the rail with the same rule. The reflection on the floor follows.

The rail cards are painted the same way from the sheets: the crop for each piece is drawn into the card, green becomes the piece's colour, and the white paper becomes transparent so only the garment and its wooden hanger remain.

## The pieces (name, price, starting colour)

Satin Slip Dress $563 black · Wrap Midi Dress $612 rust · Blazer Dress $740 cream · Halter Column Gown $980 violet · Puff-Sleeve Mini $448 sky · Wide-Leg Jumpsuit $690 olive · Belted Shirt Dress $520 sky · Belted Trench $618 cream · Off-Shoulder Midi $498 black · Tailored Suit $860 sky · Ribbed Knit Dress $380 rust · Tiered Maxi Dress $590 olive · One-Shoulder Gown $1,240 cream · Corset Tea Dress $890 rust · Cowl Satin Maxi $760 black · Bubble Mini $640 violet · Ruched Midi $540 olive · Cape Evening Gown $1,480 sky.

## Other interactions

- Sizes toggle.
- The cart button turns white for a moment and a small glowing white dot flies in an arc from it up to the bag icon; the bag counter pops and counts up.
- Placeholder links do nothing.

## Performance rules

- Redraw the canvas only while a sweep or a colour change is running.
- Cards move with transforms only; no blur filters anywhere.
- With reduced motion: no sweep (the piece simply changes), no swing, no drift.

## Responsive

- Squarer windows (narrower than 1.3 : 1): root scale viewport-width / 112; only the active nav link shows; cards sit 17 rem from the centre with 15 rem spacing and two show per side; arrows shrink.
- Phones (narrower than 8 : 10): root scale viewport-width / 46; the picture is scaled so she fills the height; the rail bars and arrows hide; smaller cards, one per side; the product bar becomes a rounded panel with the swatches on their own row.
```

## 11. How to Use This Prompt

1. Read the sections above for a fast summary of what the prompt builds.
2. Copy the **Complete Original AI Prompt** with GitHub's Copy button.
3. Paste it into your AI coding agent (Claude Code, Cursor, Copilot Workspace, Codex, or similar) in an empty working folder.
4. Let the agent produce the files exactly as specified — the deliverable is one HTML file with one WebGL canvas and no libraries.
5. Open the result in a browser and check the prompt's own acceptance checklist and breakpoints.
6. Customise what you need: brand names, copy, prices and colour values can be changed safely; the hot-linked asset URLs and the measured animation timings are calibrated to each other, so change them only deliberately.

## 12. Important Notes

- All 18 garment images are deliberately vivid green so the shader can recolour them — the prompt explains the exact keying maths.
- Prices, names and starting colours for all 18 pieces are listed in the prompt and are part of the specification.
- The prompt above is the original document from commit `16a8ea4`, preserved verbatim. Improvements or corrections are tracked in the repository's audit report, never silently edited into the prompt.
- All CDN assets referenced by the prompt (images, videos, fonts, models) are hot-linked from their original providers; none are stored in this repository.

## 13. Related Projects

[vellum](../vellum/README.md), [virtualfit](../virtualfit/README.md)

## 14. Back to Prompt Store

[Back to Prompt Store](../../README.md) · [Browse all categories](../../README.md#categories) · [Master Guide](../../MASTER_GUIDE.md)
