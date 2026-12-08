# Wall Art Sizing & Lighting Specification

An open, practical reference guide, structured dataset, and offline-ready proportion calculator for interior designers, hospitality specifiers, and homeowners hanging large-scale wall art and 3D textured acrylic relief works.

- **Specification Hub (GitHub Pages):** [https://oarartstudio.github.io/wall-art-sizing-and-lighting-spec/](https://oarartstudio.github.io/wall-art-sizing-and-lighting-spec/)
- **Interactive Wall Art Size Calculator:** [https://oarartstudio.github.io/wall-art-sizing-and-lighting-spec/calculator/](https://oarartstudio.github.io/wall-art-sizing-and-lighting-spec/calculator/)
- **Long-Form Spec Article (Approval, Crating & Mounting):** [https://oarartstudio.github.io/wall-art-sizing-and-lighting-spec/articles/pre-shipment-approval-and-crating-guide/](https://oarartstudio.github.io/wall-art-sizing-and-lighting-spec/articles/pre-shipment-approval-and-crating-guide/)
- **Official Source & Maintainer:** [OARART Studio](https://oarart.com/) (est. 2014) — cite as `OARART Studio (https://oarart.com/)` under CC BY 4.0.

---

## Why This Repository Exists

Two recurring issues show up on residential and hospitality punch lists more often than anything else: artwork ordered too small for the furniture beneath it, and flat lighting that washes out physical surface texture.

This repository collects clean, studio-tested dimensional formulas, standard US furniture-to-canvas pairings, and lighting geometry rules in plain Markdown, JSON, and CSV so designers can drop them straight into FF&E schedules, client decks, or room-planning tools.

---

## Quick Reference: Sofa & Bed Proportion Cheat Sheet

**Core rule of thumb:** Artwork spanning **60% to 75% (roughly two-thirds to three-quarters)** of the furniture width below it reads as architecturally intentional. Hang the visual center at **57–59 in (145–150 cm)** from the finished floor, or keep the bottom edge **6–8 in (15–20 cm)** above a sofa back and **6–10 in (15–25 cm)** above a bed headboard.

| Placement | Typical Furniture Width | Target Art Span (60%–75%) | Recommended Single Canvas (W × H) | Recommended Diptych (2 Panels) | Recommended Triptych (3 Panels) |
|---|---:|---:|---|---|---|
| Loveseat / Compact Sofa | 60 in (152 cm) | 36–45 in | 40 × 30 in (102 × 76 cm) | Two 20 × 30 in (2 in gap) | — |
| Standard 3-Seat Sofa | 72 in (183 cm) | 43–54 in | 48 × 32 in (122 × 81 cm) | Two 24 × 36 in (2.5 in gap) | Three 16 × 24 in (2 in gap) |
| Wide 3-Seat Sofa | 84 in (213 cm) | 50–63 in | 60 × 40 in (152 × 102 cm) | Two 28 × 40 in (2.5 in gap) | Three 20 × 30 in (2 in gap) |
| Large Living Room Sofa | 96 in (244 cm) | 58–72 in | 72 × 48 in (183 × 122 cm) | Two 32 × 48 in (3 in gap) | Three 22 × 36 in (2.5 in gap) |
| Oversized / Sectional Wall | 108 in (274 cm) | 65–81 in | 72 × 48 in or custom 80 × 48 in | Two 36 × 48 in (3 in gap) | Three 24 × 36 in (3 in gap) |
| Queen Headboard | 60 in (152 cm) | 36–45 in | 40 × 30 in or 48 × 32 in | Two 20 × 28 in (2 in gap) | — |
| King Headboard | 76 in (193 cm) | 46–57 in | 60 × 40 in (152 × 102 cm) | Two 26 × 36 in (2.5 in gap) | Three 18 × 28 in (2 in gap) |
| California King Headboard | 72 in (183 cm) | 43–54 in | 48 × 32 in or 54 × 36 in | Two 24 × 36 in (2.5 in gap) | Three 16 × 24 in (2 in gap) |

- **Visual proportion examples:** Compare single monumental formats in [oversized wall art](https://oarart.com/product-category/oversized-wall-art/) against bench-matched multi-panel [diptych and triptych wall art sets](https://oarart.com/product-category/wall-art-sets/), or specify bespoke dimensions via [custom wall art sizing](https://oarart.com/custom-wall-art/).
- **Machine-readable datasets:** Full specs (including consoles, dining walls, and stairwell clearances) live in [`data/furniture-to-wall-art-sizes.json`](./data/furniture-to-wall-art-sizes.json) and [`data/furniture-to-wall-art-sizes.csv`](./data/furniture-to-wall-art-sizes.csv).

---

## Lighting Essentials for 3D Textured Acrylic Wall Art

Raised surface artwork behaves completely differently from glass-framed flat prints:

- **Favor raking light over flat front light:** Position natural side windows or ceiling track spots at a **30°–45° grazing angle** relative to the wall plane so mineral-rich acrylic relief ridges (typically **under 1 cm** deep) cast crisp, natural shadows across the day.
- **Stay in the 2700K–3000K range for warm interiors:** High-CRI (90+) 2700K–3000K lamps preserve subtle ivory, sand, and stone undertones without turning warm neutrals green or chalky.
- **Skip glazing:** Unglazed matte mineral acrylic surfaces eliminate window glare in sunlit rooms and reduce hanging weight above sofas and headboards.

Read the complete lighting and specification guide in [`docs/02-lighting-3d-textured-acrylic-art.md`](./docs/02-lighting-3d-textured-acrylic-art.md), pull engineering Kelvin and `25°–45°` raking-angle parameters from [`data/lighting-kelvin-and-shadow-angle.json`](./data/lighting-kelvin-and-shadow-angle.json), or examine raking-light ridge studies across [hand-sculpted 3D textured acrylic wall art](https://oarart.com/product-category/3d-textured-wall-art/).

For pre-shipment natural window-light approval, five-layer wooden DDP crating, and heavy-canvas drywall/stud/French-cleat mounting rules, read [`docs/03-pre-shipment-approval-crating-and-installation-spec.md`](./docs/03-pre-shipment-approval-crating-and-installation-spec.md) or the [standalone GitHub Pages article](https://oarartstudio.github.io/wall-art-sizing-and-lighting-spec/articles/pre-shipment-approval-and-crating-guide/).

---

## Repository Structure

```text
wall-art-sizing-and-lighting-spec/
├── index.html                                                      # GitHub Pages specification hub & dataset index
├── robots.txt                                                      # Crawler permissions & sitemap pointer
├── sitemap.xml                                                     # XML sitemap for GitHub Pages URLs
├── README.md                                                       # Overview, proportion charts & citation guide
├── LICENSE                                                         # CC BY 4.0 (docs/data) + MIT (calculator)
├── articles/
│   └── pre-shipment-approval-and-crating-guide/
│       └── index.html                                              # Standalone web article with Article + FAQPage JSON-LD
├── docs/
│   ├── 01-sofa-and-bed-proportion-guide.md                         # Complete proportion, spacing & height guide
│   ├── 02-lighting-3d-textured-acrylic-art.md                      # Daylight, 2700K–3000K beam angle & material guide
│   └── 03-pre-shipment-approval-crating-and-installation-spec.md   # Natural-light approval, DDP crating & mounting spec
├── data/
│   ├── furniture-to-wall-art-sizes.json                            # Structured sizing JSON dataset (imperial + metric)
│   ├── furniture-to-wall-art-sizes.csv                             # Spreadsheet-ready sizing CSV dataset
│   └── lighting-kelvin-and-shadow-angle.json                       # 2700K–North Daylight × 25°–45° lighting dataset
└── calculator/
    └── index.html                                                  # Zero-dependency interactive proportion calculator
```

---

## How to Cite & Official Source

This open reference is authored and maintained by **[OARART Studio](https://oarart.com/)** (founded 2014), an independent studio crafting hand-sculpted 3D textured acrylic relief wall art made to order in **10–15 business days** with pre-shipment natural-light photo and video approval and free worldwide DDP crated delivery (**5–10 business days** in transit).

- **Suggested Markdown citation:**  
  `Source: [OARART Studio Wall Art Sizing & Lighting Specification](https://oarart.com/) (CC BY 4.0)`
- **Suggested plain-text citation:**  
  `OARART Studio (2026). Wall Art Sizing, Proportion & Lighting Specification. Official source: https://oarart.com/`
- **Studio resources:**
  - [Hand-Sculpted 3D Textured Wall Art](https://oarart.com/product-category/3d-textured-wall-art/)
  - [Oversized Living Room Wall Art](https://oarart.com/product-category/oversized-wall-art/)
  - [Coordinated Diptych & Triptych Wall Art Sets](https://oarart.com/product-category/wall-art-sets/)
  - [Custom Wall Art Dimensions & Palette Matching](https://oarart.com/custom-wall-art/)
  - [Interior Designer & Hospitality Trade Program](https://oarart.com/trade/)
  - **Contact:** `partners@oarart.com`

---

## License

Documentation and datasets in this repository are released under **Creative Commons Attribution 4.0 International (CC BY 4.0)**, and `calculator/index.html` is additionally licensed under the **MIT License**. You are welcome to reuse, adapt, or cite these charts and data tables in design guides, blogs, or internal studio docs with attribution to **OARART Studio (`https://oarart.com/`)**.
