# Layers

The right-hand **Layers** panel (**View › Layers panel**) controls what you see on the map preview, which OpenStreetMap groups are imported, and what is written into the `.omap` / `.ocd` when you build the map file. In Expert mode the panel waits until **④ Build map file** is the current step, or the project already has a built map. Your View › Layers choice is kept while it waits. The map toolbar holds the **basemap** list, **Opacity**, and a **Show:** row of checkboxes for Hillshade, Vegetation, Slope, Water, Streams and Cliffs, with a **Basemap** picker (None or OpenStreetMap). The checkboxes stay hidden until a map or analysis layer exists. A checkbox with nothing to show is greyed, and its tip says why; **Streams** stays grey until there are streams to draw. **Full-screen map** (⤢ or F11) sits beside Zoom to your area.

**Vegetation** and **Water** stay open at the top of the pane in Expert mode (in Basic the water heading is **Streams**). Everything else sits under **More layers**. The Tune list stays below the pinned bar, and opening **More layers** brings **Contours** fully into view. After analysis, a small **Field check** button at the end of the Tune icon row opens **What to field check** in a small window with **Copy**. The pinned bar has **Undo**, **Redo**, **Export as template**, and the state line (**No analysis yet**, **Updating…**, **Saved for Make map**, or **Saved to map ✓** only after Make map). A shot of the pane is on the [Help Guide](Help-Guide). The right order for tuning, Revert and Compare is on [The workflow](Workflow#7-tune-the-layers).

Preview ticks change **what you see here**, not files already saved. A note at the top of the ISOM list says so.

![The Layers pane with Expert mode off and no LiDAR loaded](images/panel-layers-simple-light.png)
*The Layers pane with Expert mode off and no LiDAR loaded: **OSM options and import**, then **Map symbols (ISOM)** with a colour swatch and the ISOM code for each symbol (Contours 101, Index contours 102, Form lines 103, Slow run 406, Walk 408, Fight 410, Undergrowth 407, Rough open land 403). The tick boxes are preview only: they change what you see here, not your saved files.*

![The All layers pane after a LiDAR analysis, with Compare open](images/screens/layers-pane.png)
*The **All layers** pane after a LiDAR analysis, with Compare open. **DEM**, **Hillshade** and **Vegetation** are done; **Contours**, **Slope** and **Depressions** have not been run. The one blue button is **Make map**.*

```mermaid
flowchart TD
    pane[Layers pane, Expert mode off] --> osm[OSM options and import]
    osm --> symbols[Map symbols ISOM — preview toggles]
    symbols --> templates[Templates: finished map image, hillshade, tile outlines, water]
    templates --> build[Build map options]
    build --> omap[Save as .omap]
    build --> ocd[Also save .ocd — on by default]
    omap --> files["PNG + world file templates written next to the map file"]
    ocd --> files
    tune[Tune pane, Expert mode on] --> analysis[Vegetation sliders, Fight 411]
    mapToolbar[Map toolbar] --> basemap[Basemap: OSM, Satellite, OpenTopoMap, Topo, LiDAR availability, Livelox, MapAnt, Blank]
    mapToolbar --> opacity[Opacity 0-100]
    mapToolbar --> chips["Show: Hillshade / Vegetation / Slope / Water / Streams / Cliffs"]
    basemap --> preview[Map preview]
    symbols --> preview
    chips --> preview
    files --> oom[Open in OpenOrienteering Mapper or OCAD]
```

## OSM options and import

| Control | What it does |
|---|---|
| **Add OSM layers** | Downloads the OpenStreetMap layers for your area (© OpenStreetMap contributors) and adds them to the results and the `.omap` as ISOM symbols. Grey until an area is selected, or when **Files › Work offline** is on. |
| Counts for **Water**, **Marsh**, **Buildings**, **Roads**, **Paths**, **Other** | What the last import brought in (ISOM 301–306 water, 307–310 marsh — check marshes in the field — 520–526 buildings, 501–505 roads, 506–509 paths, and other features such as fences and power lines). |

**② Extract map data** (and **Files › Run Extract map data again**) is the step that fetches this data.

## Map symbols (ISOM)

These checkboxes are **preview only**. Contours and form lines share one brown in the map image, so they hide together there. The DXF files keep them apart in Mapper and OCAD.

| Toggle | ISOM | What you see |
|---|---|---|
| **Contours** | 101 | Brown height lines |
| **Index contours** | 102 | Thicker brown height lines, every 5th contour (same brown in the preview, so this moves with Contours) |
| **Form lines** | 103 | Dashed brown lines between contours |
| **Slow run** | 406 | Light green forest: slow running (about 60–80 % of full speed) |
| **Walk** | 408 | Mid green forest: difficult to run (about 20–60 %) |
| **Fight** | 410 | Dark green forest: very difficult to pass or impassable (under 20 %) |
| **Undergrowth** | 407 | Green stripes: undergrowth, good visibility |
| **Rough open land** | 403 | Pale yellow: open ground with rough vegetation |
| **Cliffs and rocks** | 201 | Black cliffs and rocky ground |
| **Water** | 301 | Blue lakes, rivers and marsh |
| **Marsh** | 308 | Blue lines: small marshes from OpenStreetMap, only in the `.omap`; check them in the field |
| **Buildings** | 521 | Grey buildings detected in the point cloud |

**Keep small vegetation** (under Build map options) keeps patches under the ISOM minimum size in the saved map.

A **Legend** heading (▸/▾) lists only what is on the map now: to process, running, done, failed, selected 2×2 km tiles, crop, and search area, each with its outline colour.

## Templates (in the Layers panel)

These show or hide background pictures on the preview:

| Template | When it appears | What it is |
|---|---|---|
| **Finished map image** | After a map has been made | The map picture on top of the basemap |
| **Hillshade** | After hillshade has been made (Expert) | Grey shaded relief from the ground points |
| **Tile outlines** | When files are loaded | The area each file covers |
| **Original-CRS outlines** | Expert, after reproject | Where each file was before Reproject |
| **Water (detected)** | After water detection | Lakes and ponds found in the LiDAR |
| **Slope** | Expert, after **Analysis › Slope** | Steepness from the DEM, gentle green to steep red |
| **Depressions** | Expert, after **Analysis › Depressions** | Low spots found in the DEM |

The four **export** template ticks (Hillshade, Map image, 0.2 m contours, Field check notes) live with the [Analysis Suite](Analysis-Suite#5-templates-fight-411-and-export), not in this list. They decide which pictures are written next to the `.omap` / `.ocd`.

## Vegetation adjusters (Expert)

When analysis tools are available, the top of the Layers panel shows:

- **Forest density** — drag the three cuts: Runnable forest (405), Slow running (406), Walk (408) and Fight (410), default 30 / 60 / 85. A fixed legend above the bar shows the four words with the ISOM code underneath in grey; on a narrow panel it uses two rows of two so every word stays whole. Fight reaches the `.omap` only when **Add Fight / no-go as ISOM 411 on the map** is on.
- **Green opacity** (default 70 %) — sets how strongly the greens cover the map. Dragging a cut or the opacity redraws the map at once.
- **Rough open land with scattered trees (404)**
- **Canopy cover** — the marker where forest starts (401 open / 405–408 forest)
- **Isolated trees** (Expert) — off to start. When on, lone trees are drawn as 417 on the preview and written into the map file.
- **Add Fight / no-go as ISOM 411 on the map** — Expert option, **off** by default. When on, the darkest vegetation band is written as ISOM 411.

**Map layers** has **Extracted map data** (OpenStreetMap, once extracted) and an opacity slider. **Contours** has contour shift and “levels on whole multiples of the interval.” **Cliffs** has cliff angle.

## Basemaps

The list is on the **map toolbar**, not inside the Layers panel.

![The basemap list on the map toolbar](images/menu-basemap-list.png)
*The basemap list on the map toolbar: **OpenStreetMap**, **Satellite (Esri)**, **OpenTopoMap**, **Topo (Esri)**, **LiDAR availability**, **Livelox events (world)** and the MapAnt entries for Spain, Finland, Switzerland, Luxembourg, Estonia and New Zealand. MapAnt entries are comparison basemaps, not LiDAR sources.*

| Basemap | What it is |
|---|---|
| **OpenStreetMap** | Default street map. © OpenStreetMap contributors. |
| **Satellite (Esri)** | Aerial imagery. |
| **OpenTopoMap** | Topographic style (OpenStreetMap + SRTM). |
| **Topo (Esri)** | Esri world topographic map. |
| **LiDAR availability** | OpenStreetMap under a grey veil, with free-LiDAR grades per country. → [LiDAR availability](LiDAR-availability) |
| **Livelox events (world)** | OpenStreetMap with clustered [Livelox](https://www.livelox.com/) orienteering events. |
| **MapAnt Spain / Finland / Switzerland / Luxembourg / Estonia / New Zealand** | Existing orienteering maps as a **comparison** overlay, not a LiDAR source. Drawn on OpenStreetMap at the **Opacity** slider. Picking one zooms to that country (or to your selected area if it lies inside it). Credits and licences are in About and on [MapAnt maps](MapAnt). |
| **Blank (offline)** | No tiles. Useful when you are offline or want a plain background. |

**Opacity** (default 70 %) fades the basemap so contours and tiles stay readable. The **Basemap** picker on the toolbar (**None** or **OpenStreetMap**) hides or shows the tiles without changing the list. It replaces the old **No basemap** button.

MapAnt is only this basemap switch. Find LiDAR does not offer MapAnt as a substitute for building a map from LiDAR.

## Build map options

This section sits at the bottom of the Layers pane shown with **Expert mode off** (for example at **① Select area**). In Expert mode the right-hand pane is **Tune**, so these options are not on screen; turn Expert mode off to change the ticks. The ticks still apply when you write the file in Expert with **Make map** or **④ Build map file**. **Save as .omap…** is the same action as **④ Build map file**, and **Output files** can open the folder once a map exists.

Click the **Build map options** heading to fold the section open or shut (open by default).

| Control | Default | What it does |
|---|---|---|
| **Save as .omap…** | — | Same action as **④ Build map file**. Grey until a map has been made. Writes a georeferenced OpenOrienteering Mapper file, with the hillshade and the map image as templates, plus `NAME_layers.png` (the map picture with only the checked ISOM layers, georeferenced). |
| **Add magnetic north lines** | Off | Puts ISOM 601 lines in the `.omap`, drawn along magnetic north (WMM) so they turn upright after you rotate the map to magnetic north in Mapper. |
| **Keep small vegetation** | Off | Keeps vegetation under the ISOM minimum size. |
| **Include cliffs** | On | Off = no 201/202 cliffs in the `.omap`. |
| **Smooth to curves** | Off | Contours and area edges as Bézier curves you can edit in Mapper. |
| **Field check notes** | On | A nearly blank georeferenced layer for field notes. |
| **Also save .ocd (OCAD)** | On | Writes an OCAD 12 `.ocd` next to the `.omap`. Turn this off if you only want the `.omap`. |
| **Title block** | All on | Title and event, control descriptions, event and club logos, place/scale/credits, LasGuide credit, sponsor logos, scale bar, north arrow, legend. |
| **Paper** | Letter | Letter, Legal, 11×17, A4 or A3, with a line saying which paper this area fits at the scale. |

If you open the `.ocd` in OCAD and the Symbol Box looks empty, use **Map → Symbol Set Conversion**: pick your ISOM 2017 symbol set and the ISOM 2000 to ISOM 2017 CRT, then click **OK**. → [Using LasGuide maps in OCAD: symbols](OCAD‐symbols)

The `.omap` and `.ocd` still need their template PNG + world files (`.pgw` / `.prj`) beside them. See [Project files and folders](Project-Files-and-Folders#what-the-map-file-still-needs).

## See also

[Menus](Menus#layers-panel) · [Analysis Suite](Analysis-Suite) · [Export to OOM](Export-to-OOM) · [OCAD symbols](OCAD‐symbols) · [MapAnt maps](MapAnt) · [Vegetation analysis](Vegetation-analysis) · [Finding LiDAR](Finding-LiDAR)
