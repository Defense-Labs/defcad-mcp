# Worked Example: Anthropometric Ergonomic Fit Check

This walkthrough evaluates a handheld industrial tool handle (`ergo_handle.step`, `use: "tool"`) against anthropometric hand-contact targets using `hand_targets` and `ergonomic_check` on server-side OpenCASCADE (OCCT).

## Tools Used

- `hand_targets`
- `cad_upload_init`
- `ergonomic_check`
- `cad_job_status` (if computation exceeds the 15-second inline grace window)

---

## Step 1: Retrieve Anthropometric Targets (`hand_targets`)

Query design rules and target dimensions for a 50th-percentile male hand wearing light work gloves (`zone: "power_grip"`, `use: "tool"`):

```json
{
  "tool": "hand_targets",
  "arguments": {
    "zone": "power_grip",
    "use": "tool",
    "hand": {
      "sex": "male",
      "percentile": 50,
      "gloves": "light"
    }
  }
}
```

`hand_targets` returns the anthropometric target envelope (`targets`), design `rules`, and reference `sources` for the chosen zone (`power_grip`, `trigger_face`, `finger_window`, or `contact_edges`).

---

## Step 2: Upload the Handle B-Rep (`cad_upload_init`)

Initialize an upload for `ergo_handle.step` (`format: "step"` — `ergonomic_check` requires B-Rep `STEP`/`STP`/`IGES`/`IGS` geometry and rejects mesh formats such as `STL`/`GLB`):

```json
{
  "tool": "cad_upload_init",
  "arguments": {
    "filename": "ergo_handle.step",
    "format": "step",
    "content_length_bytes": 245760
  }
}
```

Upload the file via `curl -fsSL -T ./cad/ergo_handle.step "<upload_url>"` using the returned `upload_url`, noting the `upload_id`.

---

## Step 3: Run Server-Side OCCT Ergonomic Check (`ergonomic_check`)

Evaluate the handle geometry against the same hand specification, supplying `forward` and `up` orientation unit vectors for the part's coordinate frame:

```json
{
  "tool": "ergonomic_check",
  "arguments": {
    "zone": "power_grip",
    "use": "tool",
    "source": {
      "kind": "upload",
      "upload_id": "550e8400-e29b-41d4-a716-446655440021"
    },
    "hand": {
      "sex": "male",
      "percentile": 50,
      "gloves": "light"
    },
    "forward": [1.0, 0.0, 0.0],
    "up": [0.0, 0.0, 1.0]
  }
}
```

Example result:

```json
{
  "status": "succeeded",
  "job_id": "550e8400-e29b-41d4-a716-446655440099",
  "tool": "ergonomic_check",
  "elapsed_ms": 980,
  "result": {
    "status": "ok",
    "zone": "power_grip",
    "use": "tool",
    "hand": {
      "sex": "male",
      "percentile": 50,
      "gloves": "light"
    },
    "pass": true,
    "results": {
      "circumference_mm": 112.4,
      "width_mm": 32.1,
      "depth_mm": 43.8,
      "grip_length_mm": 98.0
    }
  }
}
```

If `ergonomic_check` returns `"status": "running"`, poll `cad_job_status(job_id)` until `"status": "succeeded"`.

---

## Step 4: Check Contact Edges or Finger Window (Optional)

You can run follow-up checks on the same `upload_id` (valid for 24 hours) for:

- `zone: "contact_edges"` with `region: [xmin, xmax, ymin, ymax, zmin, zmax]` to inspect sharp-edge radii in the palm contact zone.
- `zone: "finger_window"` with `finger_hand` and `ceiling` to verify gloved clearance inside an enclosure opening.
