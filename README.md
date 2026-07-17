# Seamline PLM

Product Lifecycle Management module of the **Seamline** apparel software bundle.
One self-contained file — **double-click `SeamlinePLM.html`** to run it in any browser. No install, no server; the library autosaves in the browser between sessions.

## What it manages

1. **Styles** — the heart of the library. Cards with front-view sketches, season, category and a colored status workflow (Concept → Development → Sampling → Approved → Production / Dropped). Each style opens into a full detail page with editable header, colorways picked from your palettes, and three tabs:
   - **Bill of Materials** — three-part BOM lines (placement · material · qty · waste %), priced live from the Materials library with per-line and per-garment cost rollup.
   - **Measurements** — points-of-measure table with base size, linear grade and tolerance; the full graded size run is computed per category (alpha sizes for garments, band sizes for bras).
   - **CAD · Markers** — drop a `.seamline.json` file saved from **Seamline Marker** and PLM measures it independently: marker length, utilization %, garments, ratio, and **fabric consumption per garment**, plus a to-scale mini-marker thumbnail. One click applies the consumption to the BOM's fabric line — nested reality feeds the cost sheet.
2. **Materials** — fabrics, elastics, trims, threads, accessories with detail, color, width, unit price and supplier. Inline editing; every price change re-costs all BOMs. Deletion is blocked while a material is used.
3. **Palettes & Seasons** — named color palettes (feed style colorways) and the season list.

**Save / Open** exports and reloads the whole library as JSON.

## The bundle

| Module | Role | AccuMark analog |
|---|---|---|
| Seamline Studio | pattern design (PDS) | Pattern Design |
| [Seamline Marker](https://gellerbatra-max.github.io/seamline-marker/) | marker making + cut planning | Easy Marking / Easy Plan |
| **Seamline PLM** | styles · BOM · measurements · CAD link | YuniquePLM integration |

The Marker → PLM link mirrors the AccuMark ↔ YuniquePLM integration mapped in the parent folder's charts (`PLM_Charts.md`): "whole marker → PLM" becomes the marker-file import; "material lookup ← PLM" becomes the shared materials library feeding the BOM.
