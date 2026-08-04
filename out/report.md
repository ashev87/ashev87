# syte Report — Konrad-Wolf-Straße 96, 13055 Berlin
### Extraction report · 2026-08-04

## TL;DR / lead with what matters
- **This is not an invoice** — it's a **syte Report**, an AI-generated real-estate
  development-potential analysis for a plot in Berlin-Hohenschönhausen. So there is
  **no ZUGFeRD / Factur-X / XRechnung XML** to find (checked explicitly: zero embedded
  files). Phase 2 is therefore sourced from the visual text layer, which is clean and reliable.
- **The upload banner said 49 pages — that's wrong. The file has 28 pages.**
- **The only genuinely hard content is the financial calculation on pp. 13–16.** Those are
  **vector-drawn tables** (no PDF table structure, faint/absent ruling lines). Automatic
  table extraction (pdfplumber) fails on them. I reconstructed them from the text layer and
  **verified every value against 200-DPI page renders plus internal arithmetic** (column
  sums reconcile to the euro). Treat them as a high-confidence reconstruction, not a native export.
- **Image export caveat:** the 17 raster images are clean **map/aerial tiles**, but the
  orange plot outlines, north arrows, scale bars and labels you see on the map pages are
  **separate vector overlays** — they are *not* in the extracted rasters. For the fully
  composed visual you need the page renders (`out/images/pages/`).

## What the document is
A **syte Report** produced by **syte GmbH** (`www.syte.ms`, software
`@syte-tech/pdf-report-service`, PDF engine `pdf-lib`) for:

| | |
|---|---|
| Address | **Konrad-Wolf-Straße 96, 13055 Berlin** |
| Parcel ID | `DEBE11YYH00007uX` (Flurstück 181) |
| Report date ("Stand") | **4.8.2026** → 2026-08-04 |
| Plot area | 592 m² · built 125 m² · use: Wohnbaufläche |
| Existing main building | Wohnhaus, ~1953 (class 1946–1960), 303 m² BGF, height 19,1 m, energy class **H** |

Structure: cover (p1) → plot master data (p3) → building master data (p4) →
sustainability/energy (p5) → **AI build-out potential** (p6) → expert maps (pp7–12) →
**project-development financial calculation, 3 scenarios** (pp13–16) → glossary (pp17–20) →
geodata source citations (pp21–28).

## Phase 1 — Recon
| Property | Finding |
|---|---|
| Pages | 28 · uniform A4 portrait (595.9 × 842.9 pt = 210 × 297 mm) |
| Text layer | **Real / digital** (39,022 chars, avg 1,394/pg, no empty pages) — no OCR needed |
| Encryption | None · permissions effectively unrestricted |
| Producer / Creator | `pdf-lib` / `@syte-tech/pdf-report-service` |
| Created = Modified | 2026-08-04 14:35:58 UTC (single generation, never re-edited) |
| Fonts | All embedded subsets (NeueMachina, Patron, LiberationSans) |
| Tooling | poppler-utils uninstallable (network policy) → **PyMuPDF + pdfplumber** used throughout |

## Phase 2 — Fields
`out/fields.json` — **68 fields** with the requested schema
(`field, value, type, page, source, confidence, raw`) plus added `normalized`/`unit` values
(ISO dates, decimal-point numbers, EUR amounts) kept **alongside** the verbatim `raw`.
A **`needs_review`** array (4 entries) flags the ambiguous items rather than silently picking one.

Nothing was inferred or completed — values absent from the document are absent from the JSON.

## Phase 3 — Tables
`out/tables/` (7 CSVs). Row × col counts for sanity-checking:

| File | Rows | Cols | Notes |
|---|---|---|---|
| `table_p3-5_pv_monthly_kwh.csv` | 12 | 4 | Monthly PV yield: plot / Wohnhaus / Lagerhalle. Sums reconcile to headline annuals. |
| `table_p3_stammdaten_grundstueck.csv` | 20 | 2 | Plot master data |
| `table_p4_stammdaten_gebaeude.csv` | 13 | 3 | Two buildings side-by-side |
| `table_p5_nachhaltigkeit.csv` | 10 | 2 | Whole-plot energy / PV |
| `table_p6_ki_baupotenzial.csv` | 6 | 8 | current / +KI / min / max / total / Δ% per metric |
| `table_p13-16_projektentwicklung_merged.csv` | 63 | 9 | **Merged multi-page table** (see below) |

**Multi-page merge:** pages 13–16 are **one continuous 3-scenario table**
(*Bestand* / *Nachverdichtung und Sanierung* / *Neubau*) split across four pages by section
(Flächen → Kosten → Mieterträge/Förderungen → Rendite/Residualwert), with a repeating
"Kostenprognose Grundstück" footer row on each page. I merged them into a single CSV, keeping
a `section` column and the `page` of origin, and preserving the small grey **unit-rate
prefixes** (e.g. `€/m² 1.800 €`, `Faktor 3`, `26 %`) in dedicated `*_basis` columns so no
information is lost.

**Headline financial result (residual land value = max profitable purchase price):**

| Scenario | Residual land value | Rendite p.a. | Total cost | Rent p.a. |
|---|---|---|---|---|
| Bestand (hold) | **672.748 €** | 4,35 % | 809.857 € | 35.211 € |
| Nachverdichtung + Sanierung | **533.534 €** | 4,47 % | 3.458.951 € | 145.682 € |
| Neubau (new build) | **78.047 €** | 3,95 % | 3.996.876 € | 157.693 € |

*All prices net. Source disclaimer (p16): "Die Kalkulationen … stellen die Werte nur eine
Einschätzung dar. Die syte GmbH schließt jegliche Haftung … aus."*

## Phase 4 — Images
**17 raster XObjects**, all **PNG / ICCBased RGB / 8 bpc**, each **with an alpha soft-mask
companion**. Inventory:

| Range | Dims | Content |
|---|---|---|
| p1 | 1398×680 | cover hero (aerial/context) |
| p3, p4 | 674–1398×560 | plot & building locator maps |
| p5, p6 | 676×680 | energy heatmap · 3D KI massing |
| p7–p12 | 1036×820 | expert maps (Schwarzplan, Satellit, GRZ1, GFZ, BMZ, heights, plot age, Baualtersklasse, PV Globalstrahlung, Nutzung, KI potential) |

Extraction (`out/images/`): for each I wrote **both** the original-encoding base PNG
(`img_x{ref}_p{n}.png`) **and** an alpha-composited `..._rgba.png` (the usable single file).

Honest quality assessment:
- **All 17 are legitimate full map/aerial tiles** (≥ 674 px). **None** are sub-100px bullets,
  line artifacts, or decorative fragments — the report's bullets/icons/logos are all **vector**,
  so they correctly do **not** appear in the raster inventory.
- **Every image is paired with a soft-mask (alpha) companion** — a naive `pdfimages`-style
  export would have produced 34 confusing files (image + mask). The `_rgba.png` versions
  bake the transparency in.
- **No image is sliced into strips** — each map is a single clean object.
- **Key caveat (already flagged in TL;DR):** the extracted rasters are the **base map layer
  only**. Plot boundaries, "N" compass, "10 m" scale and "syte App" labels are **vector
  overlays** rendered on top and are **not** in these files.

**Vector graphics** (charts/diagrams/tables that do *not* exist as rasters): the KI-potential
bar charts (p6), the energy diagram (p5) and the entire financial calculation layout (pp13–16)
are drawn as vector paths. I rendered those pages to PNG at **200 DPI** in
`out/images/pages/` (pp 1, 3, 4, 5, 6, 13, 14, 15, 16) — this is the correct approach for
vector content and is also what preserves the composed maps.

## Phase 5 — Everything else
| Item | Result |
|---|---|
| AcroForm / XFA form fields | **None found** (not a form PDF; 0 widgets) |
| Annotations / comments / highlights | **None found** (0 annotations) |
| Embedded file attachments | **None found** |
| ZUGFeRD / Factur-X / XRechnung XML | **None found** — and not expected (this is a report, not an invoice) |
| Bookmarks / outline | **None found** (0 TOC entries; a printed "Inhalt" page exists on p2 but no PDF outline) |
| Hyperlinks | **307 links / 279 distinct URIs** → `out/hyperlinks.csv`. Breakdown: 238 geodata-portal citations, 16 syte.ms app deep-links (carry the parcel ID), 8 licence links, 2 KfW funding links, 15 other. |
| Digital signatures | **None found** (unsigned) |
| Optional content groups (layers) | **None found** |
| Embedded JavaScript | **None found** (reported, nothing to execute) |
| XMP metadata | **None** (no XMP packet; only the basic docinfo dictionary) |
| Redaction check | **Clean** — no black boxes / no hidden text under overlays; text layer contains only what's visible |

## Phase 6 — Deliverables (in `out/`)
```
out/
├── fields.json                              68 fields + needs_review
├── report.md                                this file
├── hyperlinks.csv                           307 links
├── _fulltext.txt                            raw text dump (all 28 pages)
├── tables/                                  7 CSVs (see Phase 3)
├── images/                                  17 rasters ×2 (base + _rgba) = 34 files
│   └── pages/                               9 page renders @200 DPI (vector content + composed maps)
└── attachments/                             empty (no embedded files exist)
```

## Things worth a second look
1. **Three different "age" values** — `Alter des Grundstücks 1992` (p3),
   `Baualtersklasse 1946–1960` (p4), `Baujahr 1953` (p13, used in the calc). Likely: 1992 =
   parcel record, 1953 = estimated building year. Kept all verbatim, not reconciled.
2. **KI BGF potential:** point estimate **+737 m²** sits at the *low* end of the stated
   interval **+676 … +1.600 m²**. Consistent with the source but unusual; noted.
3. **Financial tables are reconstructed** from a vector layout (see Phase 3). High confidence
   (arithmetic reconciles), but not a native table export — the honest caveat.
4. **Berlin plot with high AI-assessed upside:** BGF potential +244 % (303 → 1.040 m²), yet
   the *Neubau* residual land value (78.047 €) is far below *Bestand* (672.748 €) because new-
   build cost (~4,0 M€) nearly consumes the sale proceeds — the report effectively argues
   "hold/refurbish beats demolish-and-rebuild" at this location.
