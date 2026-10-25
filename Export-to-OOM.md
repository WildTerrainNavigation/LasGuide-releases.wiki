# Export to OpenOrienteering Mapper (.omap)

**Save as .omap…** (v1.3.4) writes the finished map as an [OpenOrienteering Mapper](https://www.openorienteering.org/apps/mapper/) file with real, editable objects, not a picture. It's on the **Results** panel after a run.

## What goes into the file

| Source | What | Objects |
|---|---|---|
| pullauta `_contours.dxf` (already smoothed by pullauta: `smoothing`, `curviness` in the ini) | contours, index contours, form lines, depressions | lines |
| pullauta `_dotknolls.dxf` | small knolls and depressions | points |
| pullauta `_c2g` / `_c3g` cliff DXFs | cliffs | lines |
| pullauta `_vege.png` (pullauta has no vegetation DXF) | open land, undergrowth, forest | areas, traced and smoothed |
| `water/<tile>_water.geojson` | lakes and ponds | areas |
| OpenStreetMap as ISOM (`<tile>_osm_isom.geojson`) | roads, paths, buildings, water, ditches | lines and areas |
| hillshade and map images | background templates | linked files (not copied in) |

Only the tiles of the run you just made go in. Shapes are simplified to 0.02 mm at map scale for lines (0.2 m on the ground at 1:10000) and 0.1 mm for vegetation, so the file stays small (Autzen sample: 2.8 MB). If a file would be over 150 MB the app warns you.

The status bar shows each step (Vegetation, Contours/cliffs/knolls, OpenStreetMap features, Writing) with % and time left. The button reads **Saving .omap…** while it works.

## Symbol codes

Forest maps use **ISOM 2017-2**. Sprint 1:4000 uses **ISSprOM 2019-2**.

| Object | Before v1.3.5 | ISOM 2017-2 (forest) | ISSprOM 2019-2 (sprint) |
|---|---|---|---|
| Contour | 101 | 101 | 101 |
| Index contour | 102 | 102 | 102 |
| Form line | 103 | 103 | 103 |
| Small knoll | 109 | **112** | 109 |
| Small depression | 111 | **115** | 111 |
| Impassable cliff | 201 | 201 | 201 |
| Cliff | 202 | 202 | 202 |
| Lake / pond | 301 | 301 | 301 |
| Open land | 401 | 401 | 401 |
| Vegetation, slow running | 406 | 406 | 406 |
| Vegetation, walk | 408 | 408 | 408 |
| Vegetation, fight | 410 | 410 | 410 |
| Building | 521 | 521 | 521 |
| OpenStreetMap roads, paths, ditches… | not exported | ISOM code of each feature (e.g. 505, 305) | same |

## OCAD

The app doesn't write OCAD files. To get an OCAD 12 `.ocd`, open the `.omap` in OpenOrienteering Mapper (free) and use **File → Save as…**, then choose *OCAD version 12*.
