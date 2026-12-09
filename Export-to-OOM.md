# Export to OpenOrienteering Mapper (.omap)

LasGuide writes the finished map as an [OpenOrienteering Mapper](https://www.openorienteering.org/apps/mapper/) file with real, editable objects, not a picture. Unless you turn off **Also save .ocd (OCAD)**, it also writes an OCAD 12 `.ocd` next to it.

```mermaid
flowchart TD
    run[Make map / LiDAR analysis finishes] --> ticks[Template ticks: hillshade, map image, 0.2 m contours, field check notes]
    ticks --> opts[Build map options: north lines, small vegetation, cliffs, curves, title block, paper, Also save .ocd]
    opts --> build["4 Build map file / 5 Output / Save as .omap"]
    build --> omap["LasGuide ....omap"]
    build --> ocd["LasGuide ....ocd"]
    build --> tpl["PNG + .pgw + .prj templates next to the map file"]
    omap --> oom[Open in OpenOrienteering Mapper]
    ocd --> ocad[Open in OCAD]
    ocad --> crt{Symbol Box empty?}
    crt -->|Yes| conv[Map > Symbol Set Conversion: ISOM 2017 set + ISOM 2000 to ISOM 2017 CRT > OK]
```

The map file is written in the project folder (named from the area, with no date). Older runs used a dated `LasGuide YYYY-MM-DD HHMM` folder, which still opens. **④ Build map file** on the Expert step bar, **Make map** on the Tune pane, **⑤ Output** in Expert mode Off, **Output files**, and **Save as .omap…** in the Layers pane (shown with Expert mode off) all write the same kind of file from the last run, without running pullauta again. Before the first run, **Save as .omap…** is grey and its tooltip says to run the map first. In Expert mode the right-hand pane is **Tune**, not Build map options; turn Expert mode off to change those ticks.


**Saving a map file (1.6.4)**

- LasGuide will not overwrite a map that is open in OpenOrienteering Mapper, or one whose scale was changed there. It says so and leaves the file as it is.
- **Export OOM templates** writes georeferenced images beside the map and does not change the `.omap`.
- Saving shows progress and the elapsed time on the status line and bar. **Cancel** works during a save. Pressing **Build map file** while the preview is open brings the preview forward instead of queuing another save. Build map file no longer asks the Title and legend question twice.
- Saving is much faster on areas with lakes: on a real 2-tile run it went from 46 s to 3 s, and the map file is the same.
- If LasGuide was closed after a map file was finished but before you saved it, opening the project offers **Review it**, **Delete it** or **Not now**. Nothing is written until you press **Save**.

Full option list for the right-hand panel, including title block and paper size: [Layers](Layers#build-map-options).

![The Layers pane with Expert mode off and no LiDAR loaded](images/panel-layers-simple-light.png)
*The Layers pane with Expert mode off and no LiDAR loaded: **OSM options and import**, then **Map symbols (ISOM)** with a colour swatch and the ISOM code for each symbol (Contours 101, Index contours 102, Form lines 103, Slow run 406, Walk 408, Fight 410, Undergrowth 407, Rough open land 403). The tick boxes are preview only: they change what you see here, not your saved files.*

![Build map options at the bottom of the Layers pane](images/layers-build-map-options-1-6-2.png)
*Build map options at the bottom of the Layers pane. With **Expert mode off**, this is the pane, at step **① Find LiDAR** (in Expert mode the right-hand pane holds the Tune controls instead). It shows **Save as .omap…** (grey until a map has been made), the ticks **Add magnetic north lines**, **Keep small vegetation**, **Include cliffs**, **Smooth to curves**, **Field check notes** and **Also save .ocd (OCAD)**, then the **Title block** ticks and the **Paper** size. The **Build map options** heading folds open and shut.*

## What goes into the file

| Source | What | Objects |
|---|---|---|
| pullauta `_contours.dxf` (already smoothed by pullauta: `smoothing`, `curviness` in the ini) | contours, index contours, form lines, depressions | lines |
| pullauta `_dotknolls.dxf` | small knolls and depressions | points |
| pullauta `_c2g` / `_c3g` cliff DXFs | cliffs | lines |
| pullauta `_vege.png` (pullauta has no vegetation DXF) | rough open land, slow running / walk / fight forest | areas, traced and smoothed |
| pullauta `_undergrowth.png` | undergrowth (407 / 409) from the stroke density | areas |
| `water/<tile>_water.geojson` | lakes and ponds | areas |
| OpenStreetMap as ISOM (`<tile>_osm_isom.geojson`) | roads, paths, buildings, water, ditches | lines and areas |
| hillshade and map images | background templates | linked files (not copied in) |

Only the tiles of the run you just made go in. Shapes are simplified to 0.02 mm at map scale for lines (0.2 m on the ground at 1:10000) and 0.1 mm for vegetation, so the file stays small (Autzen sample: 2.8 MB). If a file would be over 150 MB the app warns you.

The status bar shows each step (Vegetation, Contours/cliffs/knolls, OpenStreetMap features, Writing) with % and time left. The button reads **Saving .omap…** while it works.

## Symbol codes

Forest maps use **ISOM 2017-2**. Sprint 1:4000 uses **ISSprOM 2019-2**. These are LasGuide's own sets, made from the IOF specifications (every symbol of the standard, with the IOF colour table). **Symbol set** on the Map tab can override the automatic choice. OpenOrienteering Mapper's symbol files are not shipped with LasGuide.

| Object | ISOM 2017-2 (forest) | ISSprOM 2019-2 (sprint) |
|---|---|---|
| Contour | 101 | 101 |
| Slope line on a depression contour | 101.1 | 101.1 |
| Index contour | 102 | 102 |
| Form line | 103 | 103 |
| Small knoll | 109 | 109 |
| Small depression | 111 | 111 |
| Impassable cliff | 201 | 201 |
| Cliff | 202 | 202 |
| Lake / pond | 301 | 301 |
| Marsh, from OSM `natural=wetland` up to 0.5 ha (check in the field) | 308 | 308 |
| Rough open land (pullauta's pale yellow) | 403 | 403 |
| Vegetation, slow running | 406 | 406 |
| Undergrowth, slow running | 407 | 407 |
| Vegetation, walk | 408 | 408 |
| Undergrowth, walk (density threshold not yet checked on real data) | 409 | 409 |
| Vegetation, fight | 410 | 410 |
| Building | 521 | 521 |
| Magnetic north lines (optional) | 601 | 601 |
| OpenStreetMap roads, paths, ditches… | ISOM code of each feature (e.g. 505, 306; 306 minor/seasonal channels and ditches are flagged for a field check) | same |

**Not made**, because pullauta's output has nothing reliable for them: erosion gullies (107/108), slope lines on form lines (103.1), and marsh from the LiDAR itself. Add these by hand.

**To check in the field**: marsh (308) and the minor/seasonal channels and ditches (306) are in a separate map part called *To check in the field*. The map notes give how many there are.

## Magnetic north

The .omap is written with grid north up. After saving, the results dialog and the map notes (**Map → Map notes**) give the magnetic declination at the map center for today (World Magnetic Model 2025) and the angle to rotate by. In OpenOrienteering Mapper 0.9.6: **Map → Rotate map…**, enter the given **Angle (counter-clockwise)**: negative when magnetic north is west of grid north (eastern US), positive when it is east. Choose **Rotate around: Georeferencing reference point**, tick **Adjust georeferencing declination**, and click OK.

**Declination…** is a button at the right end of the step bar at the top of the window. You can use it at any time, also during a run. It shows the rotation steps for the last saved .omap, or, before there is one, for the middle of the map view. The declination window also opens by itself once the .omap is saved (titled *How it should look in OOM*, with a line on each template image), with **Copy angle**, **Open folder** and **Close** (turn that off with *Rotation popup after saving .omap* in **Process options**).

![The Expert step bar](images/step-bar-expert-light.png)
*The Expert step bar: **① Select area, ② Extract map data, ③ LiDAR analysis, ④ Build map file**, then Scale, the symbol set, **Declination…** and **Output files ▾**. **Declination…** sits after **④ Build map file**. *

![The declination window: the angle to rotate by, the steps in OpenOrienteering Mapper and Copy angle](images/declination-dialog.jpg)

Tick **Add magnetic north lines** under **.omap options** on the Layers panel before saving to get 601 lines (450 m apart for ISOM, 120 m for ISSprOM). They are drawn along magnetic north, so they are upright after the rotation.


## OCAD

**Build map file** also writes an OCAD 12 `.ocd` next to the `.omap`, unless you turn off **Also save .ocd (OCAD)** in Build map options. It has the same symbols, colors, objects and georeferencing, including the title block and legend. Open it directly in OCAD.

If the Symbol Box looks empty in OCAD, use **Map → Symbol Set Conversion**: pick your ISOM 2017 symbol set and the ISOM 2000 to ISOM 2017 CRT, then click **OK**. → [Using LasGuide maps in OCAD: symbols](OCAD‐symbols)

A symbol cross-reference table (`<map name>.crt`) is saved next to the `.omap` and `.ocd` and listed in the Finished window. It maps every symbol of the map's standard to the other one (ISOM 2017-2 ↔ ISSprOM 2019-2), in OpenOrienteering Mapper's format for **Symbols › Replace symbol set**. OCAD has no such file; in OCAD use **Map → Symbol Set Conversion** (or Symbol › Load symbols from… with a map of the other standard).

The `.omap` and `.ocd` still need their template PNG + world files beside them. → [Project files and folders](Project-Files-and-Folders#what-the-map-file-still-needs)


## Symbol set

The .omap uses OpenOrienteering Mapper's own symbol sets, unchanged (Mapper commit 2b6fe4c, GPL-3.0-or-later):
ISOM 2017-2 1:10000 for Forest 1:10000 and 1:7500, ISOM 2017-2 1:15000 for Forest 1:15000 (OpenOrienteering Mapper's own symbol set), and ISSprOM 2019-2 1:4000 for Sprint. Our layers are coded
in ISOM 2017-2; for sprint they are translated with Mapper's "ISOM 2017-2-ISSprOM 2019.crt" (for example 202 Cliff
becomes 202.3, and 301.4 bank line becomes 301.6). Pick the set with the map type (Forest / Sprint).

## See also

[Layers](Layers) · [Analysis Suite](Analysis-Suite) · [Menus](Menus) · [Map generation](Map-Generation) · [OCAD symbols](OCAD‐symbols) · [Crop and map types](Crop-and-Map-Types) · [Project files and folders](Project-Files-and-Folders) · [Glossary](Glossary)

