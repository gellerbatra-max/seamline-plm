# Seamline PLM

Product Lifecycle Management module of the **Seamline** apparel software bundle.
One self-contained file — **double-click `SeamlinePLM.html`** to run it in any browser. No install, no server; the library autosaves in the browser between sessions.

## What it manages

1. **Styles** — the heart of the library. Cards with front-view sketches, season, category and a colored status workflow (Concept → Development → Sampling → Approved → Production / Dropped). Each style opens into a full detail page with editable header, colorways picked from your palettes, and three tabs:
   - **Bill of Materials** — modeled on the factory's standardized BOM sheet: lines grouped into the real sections (Fabrics · Lace/Embroidery · Strip Cuts · Elastic/Tape · Trims/Components · Label/Transfers · Thread · Packaging), each with position, material (article № + composition from the library), spec/width, size split, cutting direction (1–4 legend), net consumption, wastage % (3% default) and auto gross, UOM and remarks — plus a per-colorway **colour matrix** view (colour name · colour ref № · supplier ref №). No pricing: costs are calculated in the separate costing tool by design.
   - **Measurements** — points-of-measure table with base size, linear grade and tolerance; the full graded size run is computed per category (alpha sizes for garments, band sizes for bras).
   - **CAD · Markers** — drop a `.seamline.json` file saved from **Seamline Marker** and PLM measures it independently: marker length, utilization %, garments, ratio, and **fabric consumption per garment**, plus a to-scale mini-marker thumbnail. One click applies the consumption to the BOM's fabric line — nested reality feeds the BOM's net consumption.
2. **Materials** — fabrics, laces, strip cuts, elastics, trims, labels, threads and packaging with detail, supplier article №, composition, color, width and supplier. Inline editing; deletion is blocked while a material is used.
3. **Palettes & Seasons** — named color palettes (feed style colorways) and the season list.

**Save / Open** exports and reloads the whole library as JSON.

## The bundle

| Module | Role | AccuMark analog |
|---|---|---|
| Seamline Studio | pattern design (PDS) | Pattern Design |
| [Seamline Marker](https://gellerbatra-max.github.io/seamline-marker/) | marker making + cut planning | Easy Marking / Easy Plan |
| **Seamline PLM** | styles · BOM · measurements · CAD link | YuniquePLM integration |

The Marker → PLM link mirrors the AccuMark ↔ YuniquePLM integration mapped in the parent folder's charts (`PLM_Charts.md`): "whole marker → PLM" becomes the marker-file import; "material lookup ← PLM" becomes the shared materials library feeding the BOM.
