---
name: oceanbase-architecture-diagram
description: Generate OceanBase Database architecture diagrams as draw.io XML (.drawio) files following this repository's conventions.
type: prompt
whenToUse: When the user asks to draw, create, or update an architecture diagram of an OceanBase cluster or its components (OBProxy, OBServer, zones, RootService, Paxos replication, storage, OCP, KMS, NTP).
---

# OceanBase Architecture Diagram

Produce diagrams as draw.io XML (`.drawio`, mxGraph format). They open directly
in draw.io desktop or diagrams.net. Do not use Mermaid unless the user
explicitly asks for it.

## File placement and naming

- Diagrams go in `diagrams/` with lowercase snake_case names, e.g.
  `diagrams/oceanbase_cluster_architecture.drawio`.
- Follow the `file-naming` skill for anything outside `diagrams/`.

## Canonical reference

`diagrams/oceanbase_cluster_architecture.drawio` is the canonical example.
Match its structure, palette, and edge semantics for any new diagram.

## Standard component layers (top to bottom)

1. **Client & Access Layer** — Applications (JDBC/OBCI), Tools
   (obclient/DBeaver) → Load Balancer (SLB/HAProxy/F5) → OBProxy instances
   (ODP, SQL routing by tablet location).
2. **OceanBase Cluster** — three Zones (IDC-A/B/C), each holding an OBServer
   with tenant units and leader/follower tablets (MEMStore + SSTable).
   RootService (cluster metadata, load balancing, resource management) runs on
   one OBServer. Zones are linked by clog/redo Paxos replication (dashed,
   bidirectional).
3. **Storage** — per-OBServer data disk (SSTables, LSM-tree major/minor
   compaction) and clog disk (redo/commit logs).
4. **Ecosystem & Ops** — OCP (deploy/monitor/backup-restore), NTP time sync
   (GTS, clock skew < 100 ms), external KMS (e.g. HashiCorp Vault for TDE keys).

## Styling conventions

- Font: `fontFamily=Segoe UI;fontSize=11..13`; containers bold
  (`fontStyle=1`), top-aligned labels.
- Layer colors:
  - Client nodes: `fillColor=#ffffff;strokeColor=#3b82f6`
  - OBProxy nodes: `fillColor=#ffffff;strokeColor=#7c3aed`
  - OBServer nodes: `fillColor=#ffffff;strokeColor=#0d9488`
  - RootService: `fillColor=#fffbeb;strokeColor=#d97706;fontColor=#78350f`
  - Storage: `fillColor=#ecfdf5;strokeColor=#059669;fontColor=#064e3b`
  - Ops: `fillColor=#ffffff;strokeColor=#64748b;fontColor=#334155`
- Container fills: client `#eff6ff`/`#93c5fd`, cluster `#f0fdfa`/`#5eead4`,
  zone `#ffffff`/`#99f6e4`, storage `#f0fdf4`/`#86efac`, ops
  `#f8fafc`/`#cbd5e1`.
- Edge colors follow their source layer: purple `#7c3aed` (proxy routing),
  teal `#0d9488` (Paxos replication, `dashed=1;startArrow=block`),
  amber `#d97706` (RootService heartbeats, dashed), green `#059669`
  (storage, dashed), gray `#64748b` (ops, dashed).
- Edges use `edgeStyle=orthogonalEdgeStyle;rounded=1;html=1;endArrow=block;endFill=1`.

## XML rules

- Root structure: `<mxfile>` → `<diagram>` → `<mxGraphModel>` → `<root>`
  with mandatory cells `id="0"` and `id="1"` (parent chain).
- Every vertex/edge is an `mxCell` with `parent="1"`; vertices carry
  `vertex="1"` plus an `mxGeometry` (x, y, width, height); edges carry
  `edge="1"`, `source`, `target`, and `<mxGeometry relative="1" as="geometry"/>`.
- Escape XML entities inside `value` attributes: `<br>` as `&lt;br&gt;`,
  `&` as `&amp;`, `<` as `&lt;` (write `&amp;lt;` when the literal text
  itself must show a `<`).
- After writing the file, validate it parses as XML and that every edge's
  `source`/`target` id resolves to an existing cell.
