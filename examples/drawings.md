# Worked Example: Automated 2D GD&T Drawings & Assembly Packs

This walkthrough demonstrates how an external CAD agent generates a 2D GD&T manufacturing drawing pack (`PDF`, `DXF`, `SVG`, `TDP`, `review.md`) for an industrial sensor housing (`sensor_housing.step`) and a ballooned general-assembly drawing with a Bill of Materials (BOM) when paired with a cover plate (`cover_plate.step`).

## Tools Used

- `cad_upload_init`
- `cad_draw`
- `cad_draw_assembly`
- `cad_job_status`

---

## Step 1: Upload Both STEP Parts

Initialize two uploads (`sensor_housing.step` and `cover_plate.step`) via `cad_upload_init` and `PUT` their raw STEP bytes to each returned `upload_url`:

- `550e8400-e29b-41d4-a716-446655440011` (`sensor_housing.step`)
- `550e8400-e29b-41d4-a716-446655440012` (`cover_plate.step`)

---

## Step 2: Generate a Single-Part CNC GD&T Drawing (`cad_draw`)

Specify `process_profile` explicitly (`"cnc"`, `"am"`, or `"hybrid"`):

```json
{
  "tool": "cad_draw",
  "arguments": {
    "source": {
      "kind": "upload",
      "upload_id": "550e8400-e29b-41d4-a716-446655440011"
    },
    "process_profile": "cnc",
    "body_id": "sensor_housing",
    "title": "Optical Sensor Housing",
    "number": "DWG-1042",
    "rev": "A",
    "material": "6061-T6 Aluminum",
    "sheet_size": "A3",
    "units": "mm",
    "formats": ["pdf", "dxf", "svg"]
  }
}
```

Because drawing generation often runs longer than the **15-second** inline grace window, `cad_draw` typically returns:

```json
{
  "status": "running",
  "job_id": "7f3c9c10-4b2e-4f88-9c31-1234567890ab",
  "tool": "cad_draw",
  "poll_after_s": 5
}
```

Poll `cad_job_status` until `"status": "succeeded"`:

```json
{
  "tool": "cad_job_status",
  "arguments": {
    "job_id": "7f3c9c10-4b2e-4f88-9c31-1234567890ab"
  }
}
```

When complete, `cad_job_status` returns **15-minute signed HTTPS `GET` URLs** for every generated deliverable (`drawing.pdf`, `drawing.dxf`, `drawing.svg`, `tdp.json`, `review.md`, `validation.json`, `layout.json`) plus an inline PNG preview of sheet 1:

```json
{
  "status": "succeeded",
  "job_id": "7f3c9c10-4b2e-4f88-9c31-1234567890ab",
  "tool": "cad_draw",
  "elapsed_ms": 18450,
  "result": {
    "status": "ok",
    "body_id": "sensor_housing",
    "sheet_size": "A3",
    "units": "mm"
  },
  "files": [
    {
      "name": "drawing.pdf",
      "kind": "pdf",
      "size_bytes": 148290,
      "expires_in_s": 900,
      "download_url": "https://mcp.defcad.com/v1/mcp/artifacts/eyJ..."
    },
    {
      "name": "drawing.dxf",
      "kind": "dxf",
      "size_bytes": 91440,
      "expires_in_s": 900,
      "download_url": "https://mcp.defcad.com/v1/mcp/artifacts/eyJ..."
    },
    {
      "name": "drawing.svg",
      "kind": "svg",
      "size_bytes": 62180,
      "expires_in_s": 900,
      "download_url": "https://mcp.defcad.com/v1/mcp/artifacts/eyJ..."
    }
  ]
}
```

---

## Step 3: Iterate on Drawing Edits (Optional)

`cad_draw` returns an `edit_log` and structured `features` list. To refine tolerances, datums, or notes without losing prior decisions, pass `edit_log` back alongside `edits` (or `withdraw` to undo an edit ID).

---

## Step 4: Generate a General-Assembly Drawing with Ballooned BOM (`cad_draw_assembly`)

Combine both parts into a single assembly sheet:

```json
{
  "tool": "cad_draw_assembly",
  "arguments": {
    "parts": [
      {
        "body_id": "sensor_housing",
        "label": "Optical Sensor Housing",
        "number": "P/N 1042-01",
        "source": {
          "kind": "upload",
          "upload_id": "550e8400-e29b-41d4-a716-446655440011"
        }
      },
      {
        "body_id": "cover_plate",
        "label": "Dust Cover Plate",
        "number": "P/N 1042-02",
        "source": {
          "kind": "upload",
          "upload_id": "550e8400-e29b-41d4-a716-446655440012"
        }
      }
    ],
    "bom": [
      { "item": 1, "number": "P/N 1042-01", "description": "Optical Sensor Housing", "qty": 1, "material": "6061-T6" },
      { "item": 2, "number": "P/N 1042-02", "description": "Dust Cover Plate", "qty": 1, "material": "5052-H32" }
    ],
    "title": "Optical Sensor Enclosure Assembly",
    "number": "ASM-1042",
    "rev": "A",
    "sheet_size": "A3",
    "formats": ["pdf", "dxf", "svg"]
  }
}
```

Poll `cad_job_status(job_id)` if the assembly job moves past the 15-second inline window, then fetch the 15-minute signed artifact URLs via `curl` or your agent harness.
