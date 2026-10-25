# Export to OpenOrienteering Mapper (.omap)

**Save as .omap…** (v1.3.4) writes the finished map as an [OpenOrienteering Mapper](https://www.openorienteering.org/apps/mapper/) file with real, editable objects, not a picture. It's on the **Results** panel after a run.

## The Layers panel (v1.3.4)
In v1.3.4, **Save as .omap…** and **Export checked layers…** are at the bottom of the **▾ Layers** panel on the right of the window.

![The Layers panel: map symbols with ISOM codes, Templates, the Tile outlines legend, and the Export checked layers and Save as .omap buttons](images/v134-layers-panel.jpg)

**1. Pick what to show.** The checkboxes only change the preview on the map, not your saved files.
- **Map symbols (ISOM):** contours, form lines, vegetation, open land, cliffs and rocks, water, buildings. The number is the ISOM symbol code (for example 401 = open land).
- **Templates:** the finished map image, the tile outlines and **Water (detected)**.
- **Tile outlines** legend: ○ To process, ◐ Running, ✓ Done, ⚠ Failed, ▭ Selected.

**2. Export checked layers…** saves the checked layers as separate DXF / GeoJSON files.

**3. Save as .omap…** writes a ready-to-open OOM map in a new `omap-<time>` folder:
- Contours, index contours, form lines, small knolls and depressions, cliffs, lakes and ponds, open land, green vegetation and buildings, on ISOM 2017-2 symbols (ISSprOM 2019-2 for Sprint).
- The scale follows the map type: 1:10000, 1:7500 or 1:4000. See [Map Generation](Map-Generation).
- Georeferenced in its UTM zone, grid north up. The hillshade and the map image come along as georeferenced templates.
- Only the crop area is included.

Open the `.omap` file in OpenOrienteering Mapper and start mapping.

### Layers options
| Label | What it does | Default |
|---|---|---|
| Map symbol checkboxes | Show or hide each symbol on the map preview | All on |
| Finished map image | Shows pullauta's map image on the map | On |
| Tile outlines | Shows each tile's outline and status | On |
| Water (detected) | Shows lakes and ponds the app found in the LiDAR | On |

### Layers notes
- Contours and form lines share one brown in the map image, so they hide together there. The DXF and .omap files keep them apart.
- **Vegetation is traced automatically** from pullauta's vegetation image. Check it in the field.
- **OpenStreetMap layers:** roads, paths, buildings and water from OSM are saved as ISOM / ISSprOM DXF and GeoJSON, cut to your crop area, and listed in the Finished window.
- **Lakes and ponds** come from LAS class 9 (water) or from flat areas with no returns. The smallest kept is 100 m² (Sprint) or 500 m² (Forest).
- Magnetic north isn't in the .omap yet (planned for v1.3.5). Rotate the map in OOM if you need it.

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

## See also
[Map Generation](Map-Generation) · [Crop and Map Types](Crop-and-Map-Types) · [Glossary](Glossary)
