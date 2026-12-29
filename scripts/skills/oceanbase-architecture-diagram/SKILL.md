---
name: oceanbase-architecture-diagram
description: Generate clean, color-coded Draw.io (diagrams.net) XML code for OceanBase distributed database cluster architecture diagrams. NEVER generate raster images, PNGs, or SVG/HTML canvases—ONLY output raw Draw.io mxGraphModel XML text. Use whenever the user asks to draw, create, or design an OceanBase architecture diagram, cluster topology, multi-zone deployment, arbitration service layout, read-only replica zone, OBProxy SQL routing diagram, or tenant/partition replica placement.
---
# OceanBase Architecture Diagram

Generate production-ready Draw.io (`mxGraphModel`) XML code for OceanBase distributed database deployments with enforced pixel-accurate geometry, custom vector icons, pastel tenant containers, dashed log-stream frames, bold Leader/Follower/Read-Only partition badges, and OBProxy SQL routing.

## CRITICAL OUTPUT & ANTI-IMAGE RULES

- **NEVER call `image_generation_tool` or generate PNG/JPEG/SVG raster images.** Even when the user says "Draw me an OceanBase database architecture diagram", your deliverable is strictly **Draw.io (`mxGraphModel`) XML text** inside an `xml` code block.
- **NEVER generate HTML/React web canvas previews** unless explicitly asked for a web app.
- **ALWAYS load `references/template_2f1a.xml` first** before writing any XML so the exact icons, styles, and coordinates are preserved.

## When to Use

- The user asks to draw, design, or generate an OceanBase cluster architecture diagram (whether or not they explicitly say "Draw.io" or "XML").
- The user wants to visualize OceanBase Zones, OBServers, Tenants, Partition Replicas (Leader/Follower/Read-Only), OBProxy SQL routing, or an Arbitration Service (`仲裁服务`).

## Phase 1: Interactive Scoping Questions

Before generating any Draw.io XML, ALWAYS ask the user these 4 concise questions first (unless the user has already explicitly provided all 4 answers in their prompt—specifically check if Question 4 about special zone roles was answered):

1. **Number of Zones:** How many zones are in the cluster? (e.g., 3 zones for standard high availability, or 4 zones when adding a dedicated Read-Only Zone)
2. **OBServers per Zone:** How many OBServer nodes are deployed in each zone? (e.g., 2, 3, or 4 OBServers per zone)
3. **Number of Tenants (1 to 3 max):** How many user tenants should be illustrated? (Provide options: **1**, **2**, or **3** tenants maximum, alongside `Tenant_SYS` where applicable)
4. **Special Zone Roles (Arbitration Service / Read-Only Replica):**
   - Should any zone (e.g., `ZONE_3`) be configured as an **Arbitration Zone / Arbitration Service (`仲裁服务`)** (for 2F1A deployments)?
   - Should any zone (e.g., `ZONE_3` or `ZONE_4`) host **Read-Only Replicas (`只读副本`)** with a Read-Only eye icon indicator?

Wait for the user's answers before generating the XML. Do NOT call any image generation tool while waiting.

## Phase 2: Load Reference Template & Enforce Exact Geometry

**MANDATORY BEFORE GENERATING XML:** Read `references/template_2f1a.xml` to load the canonical baseline XML template. Copy its exact icon primitives, style attributes, spacing ratios, and font sizes—never improvise or omit icons, dashed frames, or padding.

### 1. Canvas & Global Typography

- **Root `<mxGraphModel>`:** `dx="1041" dy="1391" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1360" pageHeight="1145" math="0" shadow="0"` (adjust `pageWidth` / `pageHeight` proportionally only if 4+ zones or 4+ OBServers exceed bounds; for 4 zones of `width="330"` with `60px` gaps, set `pageWidth="1600"` and widen `obproxy-group` to `width="1500"`).
- **Font Family:** Set `fontFamily=Helvetica;` on **every** text-bearing `mxCell`.

### 2. Tier 1: Application Cards (3-Cell Composite)

Place at `y="24"` (e.g., `App 1` at `x="315"`, `App 2` at `x="765"`). Every Application node MUST consist of 3 cells relative to `(X, Y)`:

- **Card (`appN-box`):** `width="135" height="48"` at `(X, Y)` — `rounded=1;arcSize=12;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#cbd5e1;strokeWidth=1.2;`
- **Cisco PC Icon (`appN-icon`):** `width="32" height="26"` at `(X+17, Y+10)` — `shape=mxgraph.cisco.computers_and_peripherals.pc;html=1;pointerEvents=1;dashed=0;fillColor=#0284c7;strokeColor=#1e3a8a;strokeWidth=1.5;`
- **Label (`appN-label`):** `width="65" height="30"` at `(X+59, Y+9)` — `text;html=1;strokeColor=none;fillColor=none;align=left;verticalAlign=middle;whiteSpace=wrap;rounded=0;fontSize=16;fontStyle=1;fontColor=#1e293b;fontFamily=Helvetica;`

### 3. Tier 2: OBProxy Cluster & 7-Cell Composite OBProxy Cards

- **Vertical gap from Tier 1 (`y=72`) to Tier 2 (`y=116`):** `44px`.
- **Group Container (`obproxy-group`):** `x="35" y="116" width="1110" height="98"`, value `"OBProxy Cluster (SQL Routing Layer)"`, style: `rounded=1;arcSize=6;whiteSpace=wrap;html=1;fillColor=#f0f9ff;strokeColor=#7dd3fc;strokeWidth=1.5;fontColor=#0369a1;fontSize=14;fontStyle=1;verticalAlign=top;align=left;spacingLeft=18;spacingTop=10;fontFamily=Helvetica;`
- **OBProxy Cards (`obpN-card`):** `width="160" height="48"` at `y="150"` (evenly spaced at `x="135"`, `x="510"`, `x="885"` for 3 proxies). Style: `rounded=1;arcSize=12;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#bae6fd;strokeWidth=1.2;`
- **Custom 5-Node Cross-Mesh Icon inside each OBProxy card at `(X, Y)`:**
  - Center circle (`obpN-c`): `width="12" height="12"` at `(X+34, Y+18)` — `ellipse;whiteSpace=wrap;html=1;aspect=fixed;fillColor=#0284c7;strokeColor=none;`
  - Top-left dot (`obpN-tl`): `width="7" height="7"` at `(X+23, Y+7)` — `ellipse;whiteSpace=wrap;html=1;aspect=fixed;fillColor=#1e3a8a;strokeColor=none;`
  - Top-right dot (`obpN-tr`): `width="7" height="7"` at `(X+50, Y+7)` — `ellipse;whiteSpace=wrap;html=1;aspect=fixed;fillColor=#1e3a8a;strokeColor=none;`
  - Bottom-left dot (`obpN-bl`): `width="7" height="7"` at `(X+23, Y+34)` — `ellipse;whiteSpace=wrap;html=1;aspect=fixed;fillColor=#1e3a8a;strokeColor=none;`
  - Bottom-right dot (`obpN-br`): `width="7" height="7"` at `(X+50, Y+34)` — `ellipse;whiteSpace=wrap;html=1;aspect=fixed;fillColor=#1e3a8a;strokeColor=none;`
  - Diagonal line 1 (`obpN-l1`): edge `source="obpN-tl" target="obpN-br"` — `endArrow=none;html=1;strokeColor=#0284c7;strokeWidth=1.5;`
  - Diagonal line 2 (`obpN-l2`): edge `source="obpN-tr" target="obpN-bl"` — `endArrow=none;html=1;strokeColor=#0284c7;strokeWidth=1.5;`
- **OBProxy Label (`obpN-label`):** `width="80" height="30"` at `(X+67, Y+9)` — `text;html=1;strokeColor=none;fillColor=none;align=left;verticalAlign=middle;whiteSpace=wrap;rounded=0;fontSize=16;fontStyle=1;fontColor=#1e293b;fontFamily=Helvetica;`

### 4. Tier 3: Zones, OBServers, Tenants, Dashed Frames & Partition Pills

- **Vertical gap from Tier 2 (`y=214`) to Tier 3 (`y=285`):** `71px` (clears routing arrows).
- **Zone Columns:** `width="330"`, horizontal gap `60px` (`x="35"`, `x="425"`, `x="815"`, and `x="1205"` if 4 zones), starting at `y="285"` (`height="585"` for 3 OBServers/zone; scale Zone height proportionally if OBServer count differs while keeping all Zones equal height).
  - **Full-Replica Zone Style (`ZONE_N (Full Replica)`):** `rounded=1;arcSize=3;whiteSpace=wrap;html=1;fillColor=#f8fafc;strokeColor=#cbd5e1;strokeWidth=1.5;fontColor=#0f172a;fontSize=15;fontStyle=1;verticalAlign=top;align=left;spacingLeft=18;spacingTop=12;fontFamily=Helvetica;`
  - **Arbitration Zone Style (`ZONE_3 (Arbitration Zone)`):** `rounded=1;arcSize=3;whiteSpace=wrap;html=1;fillColor=#F8FAFC;strokeColor=light-dark(#cbd5e1, #a25700);strokeWidth=1.5;fontColor=#92400e;fontSize=15;fontStyle=1;verticalAlign=top;align=left;spacingLeft=18;spacingTop=12;fontFamily=Helvetica;`
  - **Read-Only Zone Style (`ZONE_N (Read-Only Zone)`):** `rounded=1;arcSize=3;whiteSpace=wrap;html=1;fillColor=#ecfeff;strokeColor=#06b6d4;strokeWidth=1.5;fontColor=#155e75;fontSize=15;fontStyle=1;verticalAlign=top;align=left;spacingLeft=18;spacingTop=12;fontFamily=Helvetica;`
    - **Zone Header Read-Only Eye Icon (2-Cell Composite at top-right of Zone `(zoneX + 286, zoneY + 13)`):**
      - Outer Eye Lens (`zN-ro-eye`): `width="26" height="16"` at `(zoneX + 286, zoneY + 13)` — `ellipse;whiteSpace=wrap;html=1;fillColor=#cffafe;strokeColor=#0891b2;strokeWidth=1.8;`
      - Inner Pupil (`zN-ro-pupil`): `width="8" height="8"` at `(zoneX + 295, zoneY + 17)` — `ellipse;whiteSpace=wrap;html=1;aspect=fixed;fillColor=#0e7490;strokeColor=none;`
- **Arbitration Service Card (`z3-arb-card`):** Centered horizontally (`x = zoneX + 70`, `width="181"`) and vertically (`height="100"`) inside `ZONE_3 (Arbitration Zone)`. Value: `"OBServer&#xa;(Arbitration Service)"`. Style: `rounded=1;arcSize=6;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#f59e0b;strokeWidth=2;fontColor=#92400e;fontSize=16;fontStyle=1;verticalAlign=top;align=center;spacingTop=26;shadow=1;fontFamily=Helvetica;`
- **OBServer Cards (`zN-obsM`):**
  - Left/right margin inside Zone: `19px` each side (`x = zoneX + 19`, `width="292"`).
  - Top margin from Zone top (`285`) to first OBServer: `45px` (`y="330"`).
  - Vertical gap between OBServers: `12px`.
  - Height: `214px` when containing **2 stacked Tenants** (`28px` header + `84px` Tenant + `8px` gap + `84px` Tenant + `10px` bottom padding), or `144px` when containing **1 Tenant** (`36px` header + `92px` Tenant + `16px` bottom padding).
  - Style: `rounded=1;arcSize=4;whiteSpace=wrap;html=1;fillColor=#ffffff;strokeColor=#e2e8f0;strokeWidth=1.5;fontColor=#475569;fontSize=13;fontStyle=1;verticalAlign=top;align=left;spacingLeft=14;spacingTop=6;fontFamily=Helvetica;`
- **Tenant Cards (`zN-tM-bg`):**
  - Left/right margin inside OBServer: `16px` each side (`x = obsX + 16`, `width="260"`).
  - Height: `84px` (when 2 stacked in 1 OBServer) or `92px` (when single in 1 OBServer).
  - Style base: `rounded=1;arcSize=8;whiteSpace=wrap;html=1;strokeWidth=1.5;fontSize=13;fontStyle=1;verticalAlign=top;spacingTop=5;fontFamily=Helvetica;`
  - Omit `Tenant_SYS` from a Read-Only Zone unless explicitly requested (system metadata uses full/arbitration replicas).
- **Dashed Log-Stream Frame (`zN-tM-dash`):**
  - Left/right margin inside Tenant card: `18px` each side (`x = tenantX + 18`, `width="224"`).
  - Geometry: `y = tenantY + 26, height="48"` (inside `84px` Tenant) or `y = tenantY + 28, height="52"` (inside `92px` Tenant).
  - Style: `rounded=1;arcSize=10;whiteSpace=wrap;html=1;fillColor=#ffffff;fillOpacity=65;strokeColor=<tenantStrokeColor>;strokeWidth=1.2;dashed=1;dashPattern=5 5;`
- **Partition Pills (`P1`, `P2`, `RS`, etc.):**
  - Dimensions: `width="76" height="30"`
  - Horizontal positions inside `224px` dashed frame: Left pill at `x = dashX + 20`, Right pill at `x = dashX + 128` (`20px` outer margins, `32px` gap between pills).
  - Vertical position inside dashed frame: `y = dashY + 9` (in `48px` frame) or `y = dashY + 11` (in `52px` frame).
  - **Read-Only Partition Pill (3-Cell Composite with Eye Icon at `(pillX, pillY)`):**
    - Pill Box (`zN-tM-pK`): `width="76" height="30"` at `(pillX, pillY)` — `rounded=1;arcSize=20;whiteSpace=wrap;html=1;fillColor=#0891b2;strokeColor=#0e7490;strokeWidth=1.5;fontColor=#ffffff;fontSize=13;fontStyle=1;align=left;spacingLeft=32;fontFamily=Helvetica;` (value `"P1"`, `"P2"`, etc.).
    - Miniature White Eye Lens (`zN-tM-pK-eye`): `width="16" height="10"` at `(pillX + 10, pillY + 10)` — `ellipse;whiteSpace=wrap;html=1;fillColor=none;strokeColor=#ffffff;strokeWidth=1.5;`
    - Miniature White Pupil (`zN-tM-pK-pupil`): `width="4" height="4"` at `(pillX + 16, pillY + 13)` — `ellipse;whiteSpace=wrap;html=1;aspect=fixed;fillColor=#ffffff;strokeColor=none;`

### 5. Tier 4: Bottom Title & Legend

- **Title (`diagram-title`):** Placed `62px` below Zone bottom (`y = zoneBottom + 62`, e.g., `y="932"`), centered horizontally across all Zones (`width="640" height="30"`), style: `text;html=1;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;whiteSpace=wrap;rounded=0;fontSize=18;fontStyle=1;fontColor=#0f172a;fontFamily=Helvetica;`
- **Legend Row (`y = titleY + 48`, e.g., `y="980"`):**
  - `SQL Routing` arrow: `60px` horizontal line (`strokeColor=#0284c7;strokeWidth=1.6;endArrow=classic;`) + `95x30` label (`fontSize=14;fontColor=#334155;fontFamily=Helvetica;`).
  - Color swatches (`Leader`, `Follower`, `Arbitration` when enabled, and `Read-Only` when enabled): `width="56" height="32"` (`rounded=1;arcSize=20;strokeWidth=1.5;`) spaced cleanly with `10px` gap to their `fontSize=14` labels and `30px` gap between legend items.
  - When `Read-Only` is enabled, include a `56x32` Cyan swatch (`fillColor=#0891b2;strokeColor=#0e7490;strokeWidth=1.5;`) centered with a miniature white eye icon (`width="18" height="11"` outer ellipse + `width="5" height="5"` inner pupil) followed by `"Read-Only"` (`width="85" height="30"`).

## Phase 3: Color Palette & Routing Rules

- **Language:** Crisp English labels by default (`App 1`, `OBProxy`, `ZONE_1 (Full Replica)`, `ZONE_3 (Arbitration Zone)`, `ZONE_3 (Read-Only Zone)`, `OBServer 1`, `OBServer&#xa;(Arbitration Service)`, `Tenant_1`, `Tenant_SYS`, `Leader`, `Follower`, `Arbitration`, `Read-Only`) unless the user requests Chinese.
- **Tenant Colors:**
  - `Tenant_1`: `fillColor=#eef2ff;strokeColor=#6366f1;fontColor=#1e1b4b;`
  - `Tenant_SYS`: `fillColor=#f5f3ff;strokeColor=#8b5cf6;fontColor=#2e1065;`
  - `Tenant_2`: `fillColor=#f0fdfa;strokeColor=#14b8a6;fontColor=#115e59;`
  - `Tenant_3`: `fillColor=#fff7ed;strokeColor=#f97316;fontColor=#7c2d12;`
- **Partition Pill Colors:**
  - **Leader (`主副本`):** `rounded=1;arcSize=20;whiteSpace=wrap;html=1;fillColor=#0284c7;strokeColor=#0369a1;strokeWidth=1.5;fontColor=#ffffff;fontSize=13;fontStyle=1;shadow=1;fontFamily=Helvetica;`
  - **Follower (`从副本`):** `rounded=1;arcSize=20;whiteSpace=wrap;html=1;fillColor=#10b981;strokeColor=#047857;strokeWidth=1.5;fontColor=#ffffff;fontSize=13;fontStyle=1;fontFamily=Helvetica;`
  - **Read-Only (`只读副本`):** `rounded=1;arcSize=20;whiteSpace=wrap;html=1;fillColor=#0891b2;strokeColor=#0e7490;strokeWidth=1.5;fontColor=#ffffff;fontSize=13;fontStyle=1;align=left;spacingLeft=32;fontFamily=Helvetica;` (paired with the 2-cell miniature white eye icon on the left side of the pill).
  - Distribute Leaders symmetrically across full-replica Zones only (Read-Only Replicas never act as Paxos Leaders).
- **Arbitration Legend Swatch:** `rounded=1;arcSize=20;whiteSpace=wrap;html=1;fillColor=#fffbeb;strokeColor=#f59e0b;strokeWidth=1.5;`
- **Connectors:**
  - **App -> OBProxy:** `endArrow=classic;html=1;strokeColor=#0284c7;strokeWidth=1.6;exitX=0.25/0.75;exitY=1;exitDx=0;exitDy=0;entryX=0.75/0.25;entryY=0;entryDx=0;entryDy=0;`
  - **OBProxy -> Full-Replica Zones:** `endArrow=classic;html=1;strokeColor=#0284c7;strokeWidth=1.4;opacity=80;exitX=0.35/0.65;exitY=1;exitDx=0;exitDy=0;entryX=<distinct 0.35..0.68>;entryY=0;entryDx=0;entryDy=0;`
  - **OBProxy -> Read-Only Zones:** `endArrow=classic;html=1;strokeColor=#0891b2;strokeWidth=1.4;dashed=1;dashPattern=5 4;opacity=85;exitX=0.5/0.65;exitY=1;exitDx=0;exitDy=0;entryX=<distinct 0.35..0.68>;entryY=0;entryDx=0;entryDy=0;` (dashed cyan arrows indicate weak-consistency / read-only SQL routing).
  - Do NOT connect OBProxy arrows to `ZONE_3 (Arbitration Zone)` or directly into individual partitions, and do NOT draw cross-zone dashed arrows unless explicitly requested.

## Phase 4: XML Validation & Output

- Ensure every `mxCell` has a strictly unique `id`, valid XML escaping (`&amp;`, `&lt;`, `&gt;`), and proper Z-order (background containers first, inner cards/icons/pills second, edges last).
- Output the complete `<mxGraphModel>` XML in a single `xml` code block with no truncation, followed by a brief summary of the topology and instructions to import into Draw.io.
