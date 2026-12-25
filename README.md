# Spatial Geometry MCP (`com.spatialmathlab/spatial-geometry-verifier`)

> **Other workbooks just print “12. C.” Ours draw *why*—and fold it halfway online.**

Client integration examples, Official MCP Registry manifest (`server.json`), and stateless JSON-RPC quickstarts for **`com.spatialmathlab/spatial-geometry-verifier` `v1.0.0`** — a zero-login, read-only **Streamable HTTP (`2026-07-28`)** deterministic 3D geometry verifier hosted at `https://mcp.spatialmathlab.com/mcp`.

---

## Entity Identity & Disambiguation

- **Publisher**: **Spatial Math Lab** (`https://go.spatialmathlab.com/`)
- **Author**: **Abel Lee** (Amazon Author ID `B0HX9LFD7Z` · `https://www.amazon.com/author/abellee`)
- **What this project IS**: Independent K–8 paper-first spatial geometry workbooks (ages 8–11, US Grades 3–5 & UK Key Stage 2 Years 4–6) paired with a stateless, zero-login 3D visual verifier and public MCP endpoint.
- **What this project is NOT**:
  - Not affiliated with `milenastrahova/SpatialMathLab` (an Unreal Engine 5 C++ 3D math plugin repository on GitHub).
  - Not affiliated with **Orbtic** or any wooden camera-block hardware toy.
  - Not affiliated with any standardized testing agency or third-party publisher.

---

## Live Published Paperback Catalog (Ages 8–11 · 106 Pages · 126 Verified Puzzles)

| Volume | Title | ISBN-13 | Amazon ASIN | MCP Tool | Free Browser 3D Demo |
| :---: | :--- | :---: | :---: | :--- | :--- |
| **Vol. 1** | *3D Cube Nets, Folding & Spatial Reasoning Workbook for Ages 8-11* | `9798154161159` | [`B0HX98ZTB3`](https://www.amazon.com/dp/B0HX98ZTB3) | `verify_cube_net` | `https://go.spatialmathlab.com/s/b1-demo` |
| **Vol. 3** | *Paper Folding, Hole Punching & Mirror Symmetry Workbook for Ages 8-11* | `9798155746713` | [`B0HXB32217`](https://www.amazon.com/dp/B0HXB32217) | `verify_paper_fold_punch` | `https://go.spatialmathlab.com/s/b3-demo` |
| **Vol. 4** | *3D Block Counting, Hidden Cubes & Orthographic Views Workbook for Ages 8-11* | `9798155754534` | [`B0HXD265JL`](https://www.amazon.com/dp/B0HXD265JL) | `verify_hidden_blocks_orthographic` | `https://go.spatialmathlab.com/s/b4-demo` |

---

## Remote MCP Endpoint & Available Tools

- **Endpoint**: `POST https://mcp.spatialmathlab.com/mcp`
- **Transport**: Stateless Streamable HTTP (`MCP protocolVersion: 2026-07-28`)
- **Authentication**: None required (anonymous read-only, zero tracking, zero student accounts)
- **Registry Manifest**: [`server.json`](./server.json)

| Tool Name | Exact Mathematical Solver | Primary Use Case |
| :--- | :--- | :--- |
| `verify_cube_net` | Exact right-handed `SO(3, Z)` integer rotation-matrix spanning-tree verifier | Detects whether 6 edge-connected grid squares fold into a closed cube; reports exact colliding face pairs (`2x2` / `C-cup` traps), missing faces, and opposite face pairs. |
| `verify_paper_fold_punch` | Exact `D4` LIFO Euclidean crease-reflection verifier over `[0, 1]^2` | Unfolds 1–4 orthogonal or 45-degree diagonal creases (`y=x`, `y=1-x`) in strict LIFO order, returning exact unfolded hole coordinates and merged crease-edge semicircle notches. |
| `verify_hidden_blocks_orthographic` | Exact gravity-supported 3D voxel tensor & orthographic projection verifier | Computes total cubes, layer-by-layer floor counts, hidden support cube `[row, col, layer]` coordinates, bounding-box cavity deficits, and Top/Front/Right orthographic views. |

---

## Quickstart & Client Configuration

- **Zero-dependency `curl` & Python standard-library examples** (with live-verified JSON responses): [`examples/quickstart_curl_and_python.md`](./examples/quickstart_curl_and_python.md)
- **Claude Desktop, Cursor & VS Code GitHub Copilot MCP configs**: [`examples/mcp_client_configs.json`](./examples/mcp_client_configs.json)

---

## License

The client integration documentation and example scripts in this repository are licensed under the [MIT License](./LICENSE). The Spatial Math Lab printed workbooks, geometric proofs, and hosted verification service remain copyright © 2026 Abel Lee / Spatial Math Lab.
