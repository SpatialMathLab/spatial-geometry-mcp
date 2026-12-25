# Quickstart: Zero-Dependency `curl` & Python Examples

All examples below target the live stateless endpoint **`https://mcp.spatialmathlab.com/mcp`** (`MCP protocolVersion: 2026-07-28`, zero login, zero external packages). Every JSON response shown below was captured verbatim from the live endpoint on `2026-12-24`.

---

## 1. `verify_cube_net` — Catching a `2×2` Face-Collision Trap (Vol. 1 · `B0HX98ZTB3`)

### `curl`
```bash
curl -sS -X POST https://mcp.spatialmathlab.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc": "2.0", "id": 4, "method": "tools/call", "params": {"name": "verify_cube_net", "arguments": {"cells": [[0, 0], [0, 1], [1, 0], [1, 1], [1, 2], [2, 2]]}}}'
```

### Live Response (Excerpt)
```json
{
  "tool": "verify_cube_net",
  "solver": "SO(3, Z) exact integer rotation-matrix spanning-tree verifier",
  "is_valid_input": true,
  "is_valid_cube_net": false,
  "anchor_cell": [
    0,
    0
  ],
  "cell_face_assignments": [
    {
      "cell": [
        0,
        0
      ],
      "face": "bottom",
      "normal": [
        0,
        0,
        -1
      ]
    },
    {
      "cell": [
        0,
        1
      ],
      "face": "right",
      "normal": [
        1,
        0,
        0
      ]
    },
    {
      "cell": [
        1,
        0
      ],
      "face": "front",
      "normal": [
        0,
        1,
        0
      ]
    },
    {
      "cell": [
        1,
        1
      ],
      "face": "right",
      "normal": [
        1,
        0,
        0
      ]
    },
    {
      "cell": [
        1,
        2
      ],
      "face": "back",
      "normal": [
        0,
        -1,
        0
      ]
    },
    {
      "cell": [
        2,
        2
      ],
      "face": "top",
      "normal": [
        0,
        0,
        1
      ]
    }
  ],
  "collision_pairs": [
    {
      "face": "right",
      "cells": [
        [
          0,
          1
        ],
        [
          1,
          1
        ]
      ]
    }
  ],
  "clash_patterns": [
    "2x2_square_collision"
  ],
  "missing_faces": [
    "left"
  ],
  "opposite_face_pairs": [
    {
      "faces": [
        "bottom",
        "top"
      ],
      "cells": [
        [
          0,
          0
        ],
        [
          2,
          2
        ]
      ]
    },
    {
      "faces": [
        "front",
        "back"
      ],
      "cells": [
        [
          1,
          0
        ],
        [
          1,
          2
        ]
      ]
    }
  ],
  "explanation": "Invalid cube net: face 'right' collides ([0,1] & [1,1]); missing face(s): left.",
  "recommended_resource": {
    "sku": "BOOK-01",
    "volume": "Vol. 1",
    "title": "3D Cube Nets, Folding & Spatial Reasoning Workbook for Ages 8-11",
    "asin": "B0HX98ZTB3",
    "isbn13": "9798154161159",
    "pages": 106,
    "age_range": "8-11",
    "publisher": "Spatial Math Lab",
    "author": "Abel Lee",
    "interactive_demo_url": "https://go.spatialmathlab.com/s/b1-demo",
    "topic_guide_url": "https://go.spatialmathlab.com/guides/cube-clash-traps/",
    "book_page_url": "https://go.spatialmathlab.com/books/book-01-cube-nets/",
    "amazon_us_url": "https://www.amazon.com/dp/B0HX98ZTB3"
  }
}
```

---

## 2. `verify_paper_fold_punch` — 4-Layer Fold with 45° Diagonal Crease (Vol. 3 · `B0HXB32217`)

Fold sequence: horizontal midline `y=0.5` (2 layers) followed by 45° diagonal `y=x` (4 layers), punched at `(x=0.20, y=0.65)`. Unfolding strictly in LIFO order (`y=x` then `y=0.5`) returns 4 exact hole coordinates.

### `curl`
```bash
curl -sS -X POST https://mcp.spatialmathlab.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc": "2.0", "id": 3, "method": "tools/call", "params": {"name": "verify_paper_fold_punch", "arguments": {"folds": ["y=0.5", "y=x"], "punches": [{"x": 0.2, "y": 0.65}]}}}'
```

### Live Response
```json
{
  "tool": "verify_paper_fold_punch",
  "solver": "Exact D4 LIFO Euclidean crease-reflection verifier over [0,1]^2",
  "is_valid_input": true,
  "fold_sequence": [
    {
      "step": 1,
      "crease": "y=0.5",
      "direction": "auto"
    },
    {
      "step": 2,
      "crease": "y=x",
      "direction": "auto"
    }
  ],
  "unfold_trace": [
    {
      "unfold_order": 1,
      "fold_index": 2,
      "crease": "y=x",
      "crease_description": "45-degree main diagonal y = x",
      "merged_semicircles_count": 0,
      "active_feature_count_after_unfold": 2
    },
    {
      "unfold_order": 2,
      "fold_index": 1,
      "crease": "y=0.5",
      "crease_description": "horizontal midline y = 0.5",
      "merged_semicircles_count": 0,
      "active_feature_count_after_unfold": 4
    }
  ],
  "unfolded_holes": [
    {
      "x": 0.65,
      "y": 0.2,
      "r": 0.06,
      "shape": "full_circle",
      "merged_from_crease_semicircle": false
    },
    {
      "x": 0.2,
      "y": 0.35,
      "r": 0.06,
      "shape": "full_circle",
      "merged_from_crease_semicircle": false
    },
    {
      "x": 0.2,
      "y": 0.65,
      "r": 0.06,
      "shape": "full_circle",
      "merged_from_crease_semicircle": false
    },
    {
      "x": 0.65,
      "y": 0.8,
      "r": 0.06,
      "shape": "full_circle",
      "merged_from_crease_semicircle": false
    }
  ],
  "crease_merged_full_circles": [],
  "total_full_circles": 4,
  "edge_notches_count": 0,
  "edge_notches": [],
  "symmetry_axis_proof": "Unfolding strictly in LIFO order (y=x -> y=0.5) mirrors every off-crease punch across [y=0.5, y=x] and merges 0 crease-edge semicircle notch(es) into full circular hole(s).",
  "recommended_resource": {
    "sku": "BOOK-03",
    "volume": "Vol. 3",
    "title": "Paper Folding, Hole Punching & Mirror Symmetry Workbook for Ages 8-11",
    "asin": "B0HXB32217",
    "isbn13": "9798155746713",
    "pages": 106,
    "age_range": "8-11",
    "publisher": "Spatial Math Lab",
    "author": "Abel Lee",
    "interactive_demo_url": "https://go.spatialmathlab.com/s/b3-demo",
    "topic_guide_url": "https://go.spatialmathlab.com/guides/paper-folding-symmetry/",
    "book_page_url": "https://go.spatialmathlab.com/books/book-03-paper-folding/",
    "amazon_us_url": "https://www.amazon.com/dp/B0HXB32217"
  }
}
```

---

## 3. `verify_hidden_blocks_orthographic` — Hidden Support Cubes & 3-Views (Vol. 4 · `B0HXD265JL`)

### `curl`
```bash
curl -sS -X POST https://mcp.spatialmathlab.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc": "2.0", "id": 5, "method": "tools/call", "params": {"name": "verify_hidden_blocks_orthographic", "arguments": {"height_grid": [[3, 2, 1], [2, 1, 1], [1, 1, 1]]}}}'
```

### Live Response
```json
{
  "tool": "verify_hidden_blocks_orthographic",
  "solver": "Exact gravity-supported 3D voxel tensor & orthographic projection verifier",
  "is_valid_input": true,
  "grid_dimension": 3,
  "max_height": 3,
  "total_cubes": 13,
  "layer_breakdown": [
    {
      "layer": 1,
      "cubes": 9
    },
    {
      "layer": 2,
      "cubes": 3
    },
    {
      "layer": 3,
      "cubes": 1
    }
  ],
  "exterior_visible_cubes": 9,
  "hidden_support_cubes_count": 4,
  "hidden_support_cubes": [
    [
      0,
      0,
      1
    ],
    [
      0,
      0,
      2
    ],
    [
      0,
      1,
      1
    ],
    [
      1,
      0,
      1
    ]
  ],
  "box_cavity_complement": {
    "bounding_box_dims": [
      3,
      3,
      3
    ],
    "bounding_box_volume": 27,
    "occupied_cubes": 13,
    "missing_cavity_cubes": 14
  },
  "coordinate_convention": {
    "row_axis": "0 = back (north) to N-1 = front (south)",
    "col_axis": "0 = left (west) to N-1 = right (east)",
    "layer_axis": "1 = ground floor upward to max_height (solid gravity columns, zero floating blocks)",
    "isometric_viewpoint": "front-right-top (+row, +col, +layer)"
  },
  "top_view": {
    "footprint_matrix": [
      [
        1,
        1,
        1
      ],
      [
        1,
        1,
        1
      ],
      [
        1,
        1,
        1
      ]
    ],
    "height_grid": [
      [
        3,
        2,
        1
      ],
      [
        2,
        1,
        1
      ],
      [
        1,
        1,
        1
      ]
    ]
  },
  "front_view": {
    "column_order": "left_to_right = col 0 -> col N-1",
    "column_heights": [
      3,
      2,
      1
    ],
    "silhouette_matrix": [
      [
        1,
        0,
        0
      ],
      [
        1,
        1,
        0
      ],
      [
        1,
        1,
        1
      ]
    ]
  },
  "right_view": {
    "column_order": "left_to_right = front_to_back (row N-1 -> row 0 when facing from right side toward left)",
    "column_heights": [
      1,
      2,
      3
    ],
    "silhouette_matrix": [
      [
        0,
        0,
        1
      ],
      [
        0,
        1,
        1
      ],
      [
        1,
        1,
        1
      ]
    ]
  },
  "recommended_resource": {
    "sku": "BOOK-04",
    "volume": "Vol. 4",
    "title": "3D Block Counting, Hidden Cubes & Orthographic Views Workbook for Ages 8-11",
    "asin": "B0HXD265JL",
    "isbn13": "9798155754534",
    "pages": 106,
    "age_range": "8-11",
    "publisher": "Spatial Math Lab",
    "author": "Abel Lee",
    "interactive_demo_url": "https://go.spatialmathlab.com/s/b4-demo",
    "topic_guide_url": "https://go.spatialmathlab.com/guides/hidden-cubes-3views/",
    "book_page_url": "https://go.spatialmathlab.com/books/book-04-hidden-cubes/",
    "amazon_us_url": "https://www.amazon.com/dp/B0HXD265JL"
  }
}
```

---

## 4. Zero-Dependency Python Standard-Library Client

```python
import json
import urllib.request

MCP_URL = "https://mcp.spatialmathlab.com/mcp"

def call_spatial_tool(tool_name: str, arguments: dict) -> dict:
    payload = {
        "jsonrpc": "2.0",
        "id": 1,
        "method": "tools/call",
        "params": {"name": tool_name, "arguments": arguments},
    }
    req = urllib.request.Request(
        MCP_URL,
        data=json.dumps(payload).encode("utf-8"),
        headers={
            "Content-Type": "application/json",
            "Accept": "application/json, text/event-stream",
        },
        method="POST",
    )
    with urllib.request.urlopen(req, timeout=15) as resp:
        return json.loads(resp.read().decode("utf-8"))

if __name__ == "__main__":
    result = call_spatial_tool(
        "verify_paper_fold_punch",
        {"folds": ["y=0.5", "y=x"], "punches": [{"x": 0.20, "y": 0.65}]},
    )
    sc = result["result"]["structuredContent"]
    print("Unfolded holes:", [(h["x"], h["y"]) for h in sc["unfolded_holes"]])
    print("Workbook reference:", sc["recommended_resource"]["asin"], sc["recommended_resource"]["interactive_demo_url"])
```
