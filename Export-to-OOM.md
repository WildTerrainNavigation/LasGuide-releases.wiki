# Export to OpenOrienteering Mapper (.omap)

LasGuide writes the finished map as an [OpenOrienteering Mapper](https://www.openorienteering.org/apps/mapper/) file with real, editable objects, not a picture.

The .omap is **saved automatically at the end of every run**, with no extra dialogs, in a new `omap-<time>` folder in the output folder. The log shows its path. **Save as .omap…** in the **.omap options** section at the bottom of the **▾ Layers** panel (open it with **View ▾ → Layers panel**) is still there for other options, such as **Add magnetic north lines**. Before the first run it is grayed out, and its tooltip says *Run the map first.* **④ Build map file** on the step bar does the same thing from the last run's files, without running pullauta again.

## The Layers panel
![The Layers panel: OSM options and import at the top, Map symbols (ISOM) with the preview-only note, Templates, the ▾ Legend, and .omap options with Save as .omap… at the bottom](images/v139-layers-simple-light.jpg)
*Layers panel from an earlier version. In v1.5.3 the legend uses red for selected tiles and dashed blue for the crop; the shot may still show the old colours.*

The panel has these sections, top to bottom:

**1. OSM options and import.** **Add OSM layers** adds the OpenStreetMap layers for your area (© OpenStreetMap contributors), and the section lists what the last import brought in, group by group.

**2. Pick what to show.** The checkboxes under **Map symbols (ISOM)** only change the preview on the map, not your saved files.
- **Map symbols (ISOM):** contours, form lines, vegetation, open land, cliffs and rocks, water, buildings. The number is the ISOM symbol code (for example 401 = open land). The ⓘ next to the heading explains why contours and form lines hide together in the preview.
- **Templates:** the finished map image, the tile outlines and **Water (detected)**.
- **▾ Legend** opens a small legend that lists only the tile states on the map right now, for example ◐ Running, ✓ Done, **Selected tiles (2×2 km)** in red and **Crop (map edge)** in dashed blue.
- In **Expert** mode the panel also has **Hillshade** and **Original-CRS outlines**.

**3. .omap options** (the settings for the saved file): **Save as .omap…**, **Add magnetic north lines**, **Keep small vegetation**, **Include cliffs**, **Smooth to curves** and **Field check notes**.

![The same panel in Expert mode, dark theme, with Hillshade and Original-CRS outlines](images/v139-layers-advanced-dark.jpg)
*Also from an earlier version.*

**4. The .omap** (saved after every run, or with **Save as .omap…**) is a ready-to-open OOM map in a new `omap-<time>` folder:
- Contours, index contours, form lines, small knolls and depressions, cliffs, lakes and ponds, open land, green vegetation and buildings, on LasGuide's own IOF symbol sets: ISOM 2017-2 for forest maps, ISSprOM 2019-2 for Sprint (or whichever **Symbol set** you picked on the Map tab).
- The scale follows the map type: 1:10000, 1:7500 or 1:4000. See [Map generation](Map-Generation).
- Georeferenced in its UTM zone, grid north up. The hillshade and the map image come along as georeferenced templates.
- Only the crop area and this run's tiles are included. For split big areas, the background map is the one merged picture. It is copied into the `omap-<time>` folder next to the .omap, with its world file. If there is no usable merged map, you get one picture per block. The hillshade and the 0.2 m detail contours are still one per block. → [Large areas](Large-Areas)
- The 0.2 m detail contours are added as a template, in front of the map at 50%.
- The map notes (OOM: **Map › Map notes**) start with *Created with LasGuide*, the date, the LiDAR source, the scale and the contour interval, plus an origin code. **Files › Check file origin…** uses it to tell whether the file was made by LasGuide and edited since. → [Help menu](Help-Menu#check-file-origin)

Open the `.omap` file in OpenOrienteering Mapper and start mapping.

### Layers options
| Label | What it does | Default |
|---|---|---|
| Map symbol checkboxes | Show or hide each symbol on the map preview | All on |
| Finished map image | Shows pullauta's map image on the map | On |
| Tile outlines | Shows each tile's outline and status | On |
| Water (detected) | Shows lakes and ponds the app found in the LiDAR | On |
| Save as .omap… | Writes the `.omap` from the finished map (same as **④ Build map file**) | – |
| Add magnetic north lines | Adds magnetic north lines to the `.omap` | Off |
| Keep small vegetation | Keeps small vegetation symbols | On |
| Include cliffs | Includes cliff symbols | On |
| Smooth to curves | Converts contour lines to curves | On |
| Field check notes | Adds a field-check notes layer | Off |

### Layers notes
- Contours and form lines share one brown in the map image, so they hide together there. The DXF and .omap files keep them apart.
- **Vegetation is traced automatically** from pullauta's vegetation image. Check it in the field.
- **OpenStreetMap layers:** roads, paths, buildings and water from OSM are saved as ISOM / ISSprOM DXF and GeoJSON, cut to your crop area, and listed in the Finished window.
- **Lakes and ponds** come from LAS class 9 (water) or from flat areas with no returns. The smallest kept is 100 m² (Sprint) or 500 m² (Forest).

## Build map file and Save as .omap…

**④ Build map file** on the step bar, and **Save as .omap…** at the bottom of the Layers panel, write the map again from the finished run. Set the .omap options (magnetic north, small vegetation, cliffs, smooth curves, field check notes) before you click either one.

The saved `.omap` includes a title block (title, scale, contour interval, magnetic north, legend and credits) as map objects you can move or hide in OpenOrienteering Mapper. The title block says "Made with the help of LasGuide" (on by default; the tick is labelled **LasGuide credit**). It can use Letter, Legal, 11×17, A4 or A3 paper, and LasGuide says which of those the area fits at the chosen scale. If the map already fits the page, the title block shares that page and any covered parts are moved into free space. The `.omap` also carries print setup for that paper, landscape, one sheet centred on the map and title block, at the map's scale, so File › Print in OpenOrienteering Mapper opens on LasGuide's page. The `.ocd` gets the same part of the map and a "LasGuide page" print rectangle for OCAD. There is no separate **Save legend & title block…** menu item. **Build map options** in the Layers panel fold open and shut, and **Also save .ocd (OCAD)** can be turned off.

A symbol table (`<map name>.crt`) and a short how-to note are saved next to the `.omap` and `.ocd` and listed in the Finished window. In OpenOrienteering Mapper, a cross-reference table can be used with Symbols › Replace symbol set. In OCAD, the official symbols are not applied just because those files are in the folder. If the Symbol Box looks empty, use **Map → Symbol Set Conversion** — see [Using LasGuide maps in OCAD: symbols](OCAD‐symbols).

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

![The step bar: Declination… sits after ④ Build map file](images/step-bar.jpg)

![The declination window: the angle to rotate by, the steps in OpenOrienteering Mapper and Copy angle](images/declination-dialog.jpg)

Tick **Add magnetic north lines** under **.omap options** on the Layers panel before saving to get 601 lines (450 m apart for ISOM, 120 m for ISSprOM). They are drawn along magnetic north, so they are upright after the rotation.

## OCAD

**Build map file** also writes an OCAD 12 `.ocd` next to the `.omap`, unless you turn off **Also save .ocd (OCAD)** in Build map options. It has the same objects, colors and georeferencing, including the title block and legend, and each object is tagged with its ISOM 2017-2 symbol number. Open it directly in OCAD.

> **Symbol Box looks empty?** That is expected until you load OCAD's official set. In OCAD go to **Map → Symbol Set Conversion**, pick your ISOM 2017 symbol set (for example `Orienteering Map ISOM 2017 10 000.ocd`) and the CRT file `ISOM 2000 to ISOM 2017.ocdCrt`, then click **OK**. The Symbol Box fills with the official symbols. Full steps and a screenshot: [Using LasGuide maps in OCAD: symbols](OCAD‐symbols).

## See also
[Map generation](Map-Generation) · [Analysis Suite](Analysis-Suite) · [OCAD symbols](OCAD‐symbols) · [Crop and map types](Crop-and-Map-Types) · [Glossary](Glossary)

## Symbol set

The .omap uses OpenOrienteering Mapper's own symbol sets, unchanged (Mapper commit 2b6fe4c, GPL-3.0-or-later):
ISOM 2017-2 1:10000 for Forest 1:10000 and 1:7500, ISOM 2017-2 1:15000 for Forest 1:15000 (OpenOrienteering Mapper's own symbol set), and ISSprOM 2019-2 1:4000 for Sprint. Our layers are coded
in ISOM 2017-2; for sprint they are translated with Mapper's "ISOM 2017-2-ISSprOM 2019.crt" (for example 202 Cliff
becomes 202.3, and 301.4 bank line becomes 301.6). Pick the set with the map type (Forest / Sprint).
