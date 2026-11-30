# Vendored files

Copied into the repo on 2026-11-30 so the showcase makes no requests outside its own folder:
it works on an offline or internal network, and opens from a CD as `standalone.html`
(built by `tools/build_standalone.py`).

| File | What | Origin | Licence | SHA-256 |
|---|---|---|---|---|
| `d3.min.js` | d3 v7.9.0 (map drawing) | npm package `d3`, `dist/d3.min.js` | ISC (`LICENSE-d3.txt`) | `f2094bbf6141b359722c4fe454eb6c4b0f0e42cc10cc7af921fc158fceb86539` |
| `world.geojson` | 177 country outlines, ISO3 ids | github.com/holtzy/D3-graph-gallery `DATA/world.geojson`, commit 8f12759 (2026-08-01) | MIT (`LICENSE-world-geojson.txt`) | `e8796f1162d7dfa96ccf36047960fe5d40806eb243272da4048153d049fc5f8f` |

The page previously loaded d3 7.8.5 from cdnjs and the same geojson from
raw.githubusercontent.com, plus Google Fonts. Fonts now fall back to the system monospace
and sans-serif faces.
