# Worked Example: 3D-Printing Filament & Material Selection Matrix

`filament_guide` provides deterministic, structured polymer ratings across **8 component categories** and **13 engineering filaments** (4-level ratings: `Excellent`, `Good`, `Poor`, `Bad`, plus per-cell engineering trade-off writeups and filament overviews).

> **Attribution:** Data is sourced from [Alen Knight's GunPrintMatrix](https://www.alenknight.com/GunPrintMatrix/). Cite the `provenance.url` field when surfacing recommendations from `filament_guide`.

This tool is available on **both** `https://mcp.defcad.com/mcp` (18 tools) and the read-only `https://mcp.defcad.com/mcp/data` endpoint (7 tools).

---

## Step 1: Discover the Full Matrix Grid

Call `filament_guide` with no arguments to list all valid `part` and `filament` keys and the complete rating matrix:

```json
{
  "tool": "filament_guide",
  "arguments": {}
}
```

Valid `part` keys:

- `Lower Receiver`, `Grip`, `Upper`, `Suppressor`
- `Compensator`, `Handstop`, `Handguard`, `Accessory`

Valid `filament` keys:

- `PLA`, `PLA Pro/Plus`, `PETG`, `PCTG`
- `ABS`, `ASA`, `Polycarbonate`
- `Nylon`, `CF-PLA`, `CF-Nylon`, `PPA-CF`
- `Glass-Filled`, `TPU`

---

## Step 2: Compare Engineering Polymers for One Component Category

Query `part: "Grip"` or `part: "Accessory"` to compare heat deflection, creep resistance, impact toughness, and printability across all 13 filaments:

```json
{
  "tool": "filament_guide",
  "arguments": {
    "part": "Grip"
  }
}
```

Example output structure:

```json
{
  "part": "Grip",
  "ratings": [
    { "filament": "PLA", "rating": "Poor", "summary": "..." },
    { "filament": "PLA Pro/Plus", "rating": "Good", "summary": "..." },
    { "filament": "PETG", "rating": "Good", "summary": "..." },
    { "filament": "CF-Nylon", "rating": "Excellent", "summary": "..." },
    { "filament": "PPA-CF", "rating": "Excellent", "summary": "..." }
  ],
  "provenance": {
    "source": "GunPrintMatrix",
    "url": "https://www.alenknight.com/GunPrintMatrix/",
    "fetched_date": "2026-07-17"
  }
}
```

---

## Step 3: Deep-Dive on a Specific Material + Component Pair

Pass both `part` and `filament` to retrieve the long-form engineering analysis and filament processing overview (nozzle temperatures, moisture drying, annealing behavior, and creep characteristics):

```json
{
  "tool": "filament_guide",
  "arguments": {
    "part": "Accessory",
    "filament": "PPA-CF"
  }
}
```

Example response shape:

```json
{
  "part": "Accessory",
  "filament": "PPA-CF",
  "rating": "Excellent",
  "summary": "...",
  "analysis": "...",
  "filament_overview": "Polyphthalamide (PPA) is a high-temperature aromatic polyamide...",
  "provenance": {
    "source": "GunPrintMatrix",
    "url": "https://www.alenknight.com/GunPrintMatrix/",
    "fetched_date": "2026-07-17"
  }
}
```

---

## Step 4: Evaluate One Filament Across All Categories

Pass only `filament` (for example `"ASA"` for UV/outdoor resistance or `"CF-Nylon"` for elevated-temperature stiffness) to inspect its full overview and suitability across all 8 categories:

```json
{
  "tool": "filament_guide",
  "arguments": {
    "filament": "ASA"
  }
}
```
