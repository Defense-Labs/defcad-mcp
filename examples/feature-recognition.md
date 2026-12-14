# Worked Example: B-Rep Feature Recognition & Functional Labeling

This walkthrough shows how an external coding or CAD agent uploads a non-ITAR mechanical part (`mounting_bracket.step`) via `cad_upload_init`, extracts machining features with `recognize_features`, and classifies functional regions with `functional_labels`.

## Tools Used

- `cad_upload_init`
- `recognize_features`
- `functional_labels`
- `cad_job_status` (if the heavy job exceeds the 15-second inline grace window)

---

## Step 1: Initialize a BYO STEP Upload

Request a presigned upload URL for `mounting_bracket.step` (184,320 bytes):

```json
{
  "tool": "cad_upload_init",
  "arguments": {
    "filename": "mounting_bracket.step",
    "format": "step",
    "content_length_bytes": 184320
  }
}
```

Example response:

```json
{
  "status": "ok",
  "upload_id": "550e8400-e29b-41d4-a716-446655440001",
  "format": "step",
  "max_bytes": 67108864,
  "expires_at": "2026-12-15T12:00:00Z",
  "upload_url": "https://mcp.defcad.com/v1/mcp/uploads/eyJ...",
  "method": "PUT",
  "instructions": "Upload raw bytes with HTTP PUT (e.g. curl -T <file> '<upload_url>'), then pass upload_id to analysis/drawing tools."
}
```

Upload the raw STEP file from your local workspace:

```bash
curl -fsSL -T ./cad/mounting_bracket.step "https://mcp.defcad.com/v1/mcp/uploads/eyJ..."
```

> Uploads support up to **64 MiB** and expire after **24 hours**. Keep your geometry in `step`, `stp`, `iges`, or `igs` so every B-Rep analysis and drawing tool can process it cleanly.

---

## Step 2: Run B-Rep Feature Recognition (`recognize_features`)

Pass the `upload_id` as `{ "kind": "upload", "upload_id": "..." }`:

```json
{
  "tool": "recognize_features",
  "arguments": {
    "source": {
      "kind": "upload",
      "upload_id": "550e8400-e29b-41d4-a716-446655440001"
    },
    "body_id": "mounting_bracket",
    "method": "rules",
    "limit": 40
  }
}
```

If processing finishes within 15 seconds, the tool returns the feature graph inline; otherwise it returns `{ "status": "running", "job_id": "...", "poll_after_s": 5 }` and you poll `cad_job_status`.

Example result summary:

```json
{
  "status": "succeeded",
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "tool": "recognize_features",
  "elapsed_ms": 1420,
  "result": {
    "status": "ok",
    "body_id": "mounting_bracket",
    "faces": 64,
    "features": [
      {
        "id": "hole_01",
        "kind": "through_hole",
        "face_indices": [12, 13],
        "locators": {
          "centroid_mm": [15.0, 20.0, 6.0],
          "axis": [0.0, 0.0, 1.0],
          "radius_mm": 3.3,
          "bbox_mm": [11.7, 16.7, 0.0, 18.3, 23.3, 12.0]
        }
      },
      {
        "id": "pocket_01",
        "kind": "blind_pocket",
        "face_indices": [24, 25, 26, 27, 28],
        "locators": {
          "centroid_mm": [45.0, 20.0, 8.5],
          "normal": [0.0, 0.0, 1.0],
          "bbox_mm": [30.0, 10.0, 5.0, 60.0, 30.0, 12.0]
        }
      }
    ]
  }
}
```

Each `face_indices` entry is a **0-based OCCT face index** paired with 3D geometric `locators` (`centroid_mm`, `axis`/`normal`, `radius_mm`, `bbox_mm`), allowing downstream CAM scripts or CAD agents to target exact faces without guessing topology names.

---

## Step 3: Classify Functional Regions (`functional_labels`)

To classify part role and functional zones across one or more bodies (supports `step`, `stp`, `iges`, `igs`, `stl`, or `glb`):

```json
{
  "tool": "functional_labels",
  "arguments": {
    "bodies": [
      {
        "body_id": "mounting_bracket",
        "label": "Aluminum Mounting Bracket",
        "source": {
          "kind": "upload",
          "upload_id": "550e8400-e29b-41d4-a716-446655440001"
        }
      }
    ],
    "mode": "ask"
  }
}
```

## Polling Long-Running Jobs

If any heavy compute call returns `"status": "running"`, poll `cad_job_status`:

```json
{
  "tool": "cad_job_status",
  "arguments": {
    "job_id": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```
