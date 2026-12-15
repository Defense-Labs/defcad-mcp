# DEFCAD MCP

**Stateless mechanical CAD intelligence, automated 2D GD&T drawings, and access to the US-verified DEFCAD CAD archive over Model Context Protocol (MCP) Streamable HTTP.**

DEFCAD MCP connects local coding and engineering agents (**Hermes**, **Claude Code**, **Cursor**, **VS Code**, **Windsurf**, **Codex**, **OpenCode**, **Antigravity**, **Grok CLI**) and hosted chats (**claude.ai**, **ChatGPT**) to two capabilities through remote Streamable HTTP endpoints:

1. **Stateless Mechanical CAD Intelligence (Server-Side OCCT):** Upload your own `STEP`, `STP`, `IGES`, `IGS` (plus `STL`/`GLB` for labeling) geometry up to 64 MiB and run B-Rep machining feature recognition, functional zone labeling, automated 2D GD&T manufacturing and assembly drawing packs (`PDF`, `DXF`, `SVG`, `TDP`), illustrated assembly manuals, parametric mechanism templates, and anthropometric ergonomic fit checks.
2. **US-Verified DEFCAD CAD Archive & Knowledge Base:** Search and inspect DEFCAD library entities, provenance, compatibility graphs, technical manuals, archived community threads, and the 3D-printing filament matrix powered by [Alen Knight's GunPrintMatrix](https://www.alenknight.com/GunPrintMatrix/).

> **Docs-only repository:** This repository contains documentation, client setup manifests (`server.json`, `.mcp.json`, `glama.json`, `llms.txt`), and non-ITAR worked examples. It contains zero server source code and zero ITAR-controlled technical data. Manage plans at [https://defcad.com/pricing](https://defcad.com/pricing) and API keys at [https://defcad.com/account/api-keys](https://defcad.com/account/api-keys).

---

## Endpoints

| Surface | Transport | Endpoint | Notes |
| :--- | :--- | :--- | :--- |
| **Free Read-Only Public Catalog** | Stateless Streamable HTTP | `https://mcp.defcad.com/mcp/public` | **No API key required, globally accessible.** Exposes `library_search` & `library_related` over `APPROVED_LIVE` metadata with canonical `https://defcad.com/library/<slug>` links (no downloads or CAD compute). |
| **Full MCP Server** | Streamable HTTP | `https://mcp.defcad.com/mcp` | All **18** tools + `defcad://compliance` resource (Browser OAuth 2.1 or Bearer `dc_pat_...` + GatGPT Pro/Max + US GeoIP) |
| **Read-Only Datalayer & KB** | Streamable HTTP | `https://mcp.defcad.com/mcp/data` | **7** read-only search/inspect/KB/filament tools + `defcad://compliance` resource (Browser OAuth 2.1 or Bearer `dc_pat_...` + GatGPT Pro/Max + US GeoIP) |
| **OAuth Protected Resource Metadata** | HTTPS `GET` | `https://mcp.defcad.com/.well-known/oauth-protected-resource/mcp` (and `.../mcp/data`) | Unauthenticated RFC 9728 discovery metadata |
| **Public Catalog Preview (REST)** | HTTPS `GET` | `https://mcp.defcad.com/v1/public/library/search` & `/v1/public/library/related` | Unauthenticated approved-catalog metadata preview (same shared `PublicCatalogService` as `/mcp/public`) |

---

## Eligibility, Onboarding & API Key Setup

- **Free Read-Only Public Catalog (`/mcp/public`):** No API key, no login, and no GeoIP block required. Returns sanitized `APPROVED_LIVE` metadata and canonical `https://defcad.com/library/<slug>` links so any user or DEFCAD member can browse and open projects on the web immediately.
- **Full & Data MCP (`/mcp`, `/mcp/data`):** Supports **Browser OAuth 2.1** (auto-discovered via RFC 9728 `/.well-known/oauth-protected-resource/mcp` on Claude Code, claude.ai, Cursor, Codex, and ChatGPT) or an `Authorization: Bearer dc_pat_...` API key (for Hermes and header-based clients). Unauthenticated requests return `401 Unauthorized` with an RFC 9728 `WWW-Authenticate` header.

- **US Persons Only & Physical US Location:** Restricted to permitted U.S. jurisdictions. AWS WAF country filtering and per-request gateway MaxMind GeoIP2 state enforcement fail closed on non-U.S. traffic, unresolvable locations, and restricted U.S. states. Determining and complying with applicable state and local law remains the user's responsibility (see [The Plastic Curtain](https://defcad.com/plastic-curtain) and the `defcad://compliance` MCP resource).
- **No VPNs or Offshore Proxies:** Connect directly without a VPN or proxy tunnel so edge and GeoIP2 checks resolve accurately.
- **DEFCAD Account + GatGPT Pro or Max:** Requires an active DEFCAD account (onboarded through DEFCAD's Legio membership process) with an active **GatGPT Pro** or **GatGPT Max** subscription (legacy `gatgpt_individual` plans also remain entitled). Public MCP tool access is independent of GatGPT LLM inference allowance exhaustion.
- **ATF FFL Verification (Item-Gated):** Server-side ATF FFL verification at [https://defcad.com/account/ffl-verification](https://defcad.com/account/ffl-verification) is required to retrieve FFL-restricted catalog items (`regulatory_status = 3`, such as machine-gun conversion devices and destructive devices) via `library_download` and restricted `mechanism_templates`. Non-restricted catalog items (standard firearm frames, receivers, lowers, magazines, accessories, and non-restricted suppressors) are open to non-FFL accounts in permitted U.S. jurisdictions.

### Setup Steps

1. Sign in or create and verify your DEFCAD account at [https://defcad.com/signup](https://defcad.com/signup).
2. Activate a paid DEFCAD membership and **GatGPT Pro or Max** at [https://defcad.com/pricing](https://defcad.com/pricing) (billing management at [https://defcad.com/account/gatgpt/billing](https://defcad.com/account/gatgpt/billing)).
3. Complete ATF FFL verification at [https://defcad.com/account/ffl-verification](https://defcad.com/account/ffl-verification) if you need access to FFL-restricted (`regulatory_status = 3`) catalog items or restricted mechanism templates.
4. Create a `dc_pat_...` bearer API key at [https://defcad.com/account/api-keys](https://defcad.com/account/api-keys) (up to **5 active keys** per entitled account; revoking a key immediately invalidates active sessions and live signed URLs).

---

## Client Quickstart

### Quickstart — Free Read-Only (No API Key)

Connect immediately with zero headers to search the catalog (`library_search`, `library_related`) and get canonical `https://defcad.com/library/<slug>` project links:

#### Hermes (`~/.hermes/config.yaml`)

```yaml
mcp_servers:
  defcad_public:
    url: "https://mcp.defcad.com/mcp/public"
```

#### Claude Code

```bash
claude mcp add --transport http defcad-public https://mcp.defcad.com/mcp/public
```

#### Cursor One-Click Install (Free Read-Only)

[Install Free Read-Only DEFCAD MCP in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=defcad-public&config=eyJ1cmwiOiJodHRwczovL21jcC5kZWZjYWQuY29tL21jcC9wdWJsaWMifQ==)

---

### Full Access — GatGPT Pro / Max (Direct Downloads & CAD Tools)

Replace `<YOUR_DEFCAD_API_KEY>` with your `dc_pat_...` key from [https://defcad.com/account/api-keys](https://defcad.com/account/api-keys) (or authenticate via Browser OAuth 2.1 on supported clients).

#### Hermes (`~/.hermes/config.yaml`)

Add to `~/.hermes/config.yaml` (or register with `hermes mcp add defcad`), then run `/reload-mcp` inside `hermes chat`:

```yaml
mcp_servers:
  defcad:
    url: "https://mcp.defcad.com/mcp"
    headers:
      Authorization: "Bearer <YOUR_DEFCAD_API_KEY>"
```

#### Cursor One-Click Install (GatGPT Pro)

[Install DEFCAD MCP in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=defcad&config=eyJ1cmwiOiJodHRwczovL21jcC5kZWZjYWQuY29tL21jcCIsImhlYWRlcnMiOnsiQXV0aG9yaXphdGlvbiI6IkJlYXJlciA8WU9VUl9ERUZDQURfQVBJX0tFWT4ifX0=)

After clicking the deeplink, replace `<YOUR_DEFCAD_API_KEY>` in the `Authorization` header prompt with your `dc_pat_...` token.

### Claude Code

```bash
claude mcp add --transport http defcad https://mcp.defcad.com/mcp \
  --header "Authorization: Bearer <YOUR_DEFCAD_API_KEY>"
```

Verify the connection inside Claude Code with `/mcp`. For the 7-tool read-only datalayer surface only, point the URL to `https://mcp.defcad.com/mcp/data`.

### Generic `mcp.json` (Cursor / Codex / OpenCode)

Add this to `.cursor/mcp.json`, `~/.cursor/mcp.json`, or your agent's `mcp.json`:

```json
{
  "mcpServers": {
    "defcad": {
      "url": "https://mcp.defcad.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_DEFCAD_API_KEY>"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "defcad": {
      "type": "http",
      "url": "https://mcp.defcad.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_DEFCAD_API_KEY>"
      }
    }
  }
}
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "defcad": {
      "serverUrl": "https://mcp.defcad.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_DEFCAD_API_KEY>"
      }
    }
  }
}
```

---

## 18-Tool Catalog Summary

### Datalayer & Knowledge Base (7 Read-Only Tools on `/mcp` and `/mcp/data`)

| Tool | Mode | Summary | Key Inputs |
| :--- | :--- | :--- | :--- |
| `library_search` | read-only | Search the DEFCAD library across parts, assemblies, blueprints, and metadata with provenance labels. | `query, kind, filters, limit, importable_only` |
| `library_related` | read-only | Traverse related library entities, remixes, versions, and compatibility relationships. | `entity_id, relation, limit` |
| `library_inspect` | read-only | Inspect one library entity across core metadata, provenance, compatibility, assembly, and file sections. | `entity_id, sections, files_query, files_limit` |
| `kb_search` | read-only | Search firearms manuals, field and technical manuals, reference works, archived `r/3D2A` threads, and GunPrintMatrix writeups. | `query, limit, source, facet, document_kind` |
| `kb_fetch` | read-only | Fetch a full knowledge-base document passage with bibliographic metadata and neighboring pages. | `doc_id` |
| `reddit_thread` | read-only | Retrieve an archived `r/3D2A` thread unrolled into its full nested comment tree. | `thread_id` |
| `filament_guide` | read-only | Query 3D-printing filament and material ratings across 8 parts and 13 filaments from [Alen Knight's GunPrintMatrix](https://www.alenknight.com/GunPrintMatrix/). | `part, filament` |

### Library Download, BYO Geometry & Stateless CAD Intelligence (11 Tools on `/mcp`)

| Tool | Mode | Summary | Key Inputs |
| :--- | :--- | :--- | :--- |
| `library_download` | read-only | Mint a 15-minute signed HTTPS `GET` URL for one individual 3D geometry file (`file:<id>`) in the DEFCAD library. Subject to US/state GeoIP2, FFL verification where required, and 200/day · 1,000/month quotas. | `file_id` |
| `cad_upload_init` | upload | Initialize a bring-your-own 3D geometry upload (up to 64 MiB, 24h TTL) returning a presigned `PUT` URL and `upload_id`. Use `step`/`stp`/`iges`/`igs` across all geometry tools; `stl`/`glb` are supported for `functional_labels`. | `filename, format, content_length_bytes` |
| `cad_job_status` | read-only | Poll an asynchronous heavy CAD job by `job_id` and refresh 15-minute signed deliverable URLs when complete. | `job_id` |
| `hand_targets` | read-only | Return anthropometric hand-contact targets and design rules for ergonomic grip and trigger geometry. | `zone, hand, finger_hand, use` |
| `mechanism_templates` | read-only | List or inspect CAD-agnostic mechanism sub-assembly templates with catalog file refs, 4x4 placement matrices, joints, limits, and states. Restricted templates enforce server-side FFL verification. | `template_id, render` |
| `ergonomic_check` | compute | Measure a STEP/IGES B-Rep part on server-side OCCT against anthropometric hand-contact targets. | `zone, source, use, hand, finger_hand, forward, up, grip_source, trigger_source, trigger_face, ceiling, region` |
| `functional_labels` | compute | Identify functional part types and label domain features on STEP/IGES/STL/GLB bodies. | `bodies, mode` |
| `recognize_features` | compute | Recognize machining features (holes, counterbores, pockets, slots, fillets) with 3D geometric locators and 0-based OCCT face indices on STEP/IGES geometry. | `source, body_id, method, limit` |
| `cad_draw` | compute | Generate a 2D GD&T manufacturing drawing pack (`PDF`, `DXF`, `SVG`, `TDP`/review) from STEP/IGES geometry. | `source, process_profile, body_id, title, number, rev, material, sheet_size, units, formats, edit_log, edits, withdraw` |
| `cad_draw_assembly` | compute | Generate a general-assembly drawing pack with numbered balloons and a Bill of Materials (BOM) from STEP/IGES parts. | `parts, bom, title, number, rev, sheet_size, formats, edit_log, edits, withdraw` |
| `cad_draw_assembly_guide` | compute | Generate an illustrated step-by-step assembly manual (`guide.pdf` and `guide.md`) from STEP/IGES parts, BOM, and stages. | `parts, bom, stages, title, number, rev, front, up` |

### Read-Only MCP Resource (on `/mcp` and `/mcp/data`)

- `defcad://compliance` (`text/markdown`) — Factual reference on DEFCAD service access controls (entitlement, Legio onboarding, IP-based GeoIP rules, server-side ATF FFL gating scope) and US federal regulatory context.

---

## Quotas & Operational Limits

All quotas apply per account and are shared across up to **5 active API keys**:

- **Tool Call Rate Limit:** `60` calls/minute (burst capacity `20`)
- **3D Library Downloads (`library_download`):** `200` files/day, `1,000` files/month; `15`-minute signed HTTPS `GET` URLs
- **Heavy Compute Jobs (`ergonomic_check`, `functional_labels`, `recognize_features`, `cad_draw`, `cad_draw_assembly`, `cad_draw_assembly_guide`):** `2` concurrent jobs, `50` heavy jobs/day
- **BYO Geometry Uploads (`cad_upload_init`):** `64 MiB` max per upload (`67,108,864` bytes), `24`-hour TTL
- **Async Grace Window & Deliverables:** `15`-second inline grace window before returning `{ status: "running", job_id }`; `cad_job_status` refreshes `15`-minute signed deliverable `GET` URLs

---

## Worked Examples (Non-ITAR)

- [B-Rep Feature Recognition & Functional Labeling](examples/feature-recognition.md) — Upload a CNC aluminum mounting bracket (`STEP`) and extract holes, counterbores, pockets, 3D locators, and 0-based OCCT face indices.
- [Automated 2D GD&T Drawings & Assembly Packs](examples/drawings.md) — Generate single-part CNC/AM drawings (`PDF`, `DXF`, `SVG`, `TDP`) and a ballooned BOM assembly pack from uploaded `STEP` parts.
- [Filament & Material Selection Matrix](examples/filament-matrix.md) — Query `filament_guide` to compare `PPA-CF`, `CF-Nylon`, `PLA Pro/Plus`, `PETG`, `ABS`, and `ASA` using Alen Knight's GunPrintMatrix.
- [Anthropometric Ergonomic Fit Check](examples/ergonomics.md) — Query `hand_targets` and measure an uploaded handheld power-tool grip (`use: "tool"`) on server-side OCCT.
