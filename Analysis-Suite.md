# Analysis Suite

The Make map adjusters: Tune sliders, Compare, and the tool rows for vegetation, streams, cliffs, and the rest. pullauta is the LiDAR analysis that builds the map, and it is not the analysis suite.

The Analysis Suite is an **Expert mode** set of tools for building a DEM and extra pictures (hillshade, contours, slope, depressions, vegetation), comparing them in a split view, choosing which pictures go into the map file as templates, and optionally writing the darkest vegetation as ISOM 411.

In **Expert mode: Off**, **Analysis ▾** has one item: **Switch to Expert for analysis tools**. Everyday mapping still uses the default templates (hillshade, map image, 0.2 m contours, field check notes) when you reach **③ LiDAR analysis** / **④ Build map file**. There is no checklist in that mode, and the ticks are not remembered from it.

Compare, Tune and the right order after a restore are described below and in [The workflow](Workflow). Compare opens on **Before** and **Your changes**. The Tune vegetation legend is four columns, or two rows of two on a narrow panel. The live greens update while you drag the markers. Tune is one panel on the right. Which settings reach the saved map is in [What changes the saved map](#what-changes-the-saved-map).

![Compare open after a LiDAR analysis](images/screens/compare-view.png)
*Compare open after a LiDAR analysis, with **Linked** and **Exit Compare**. The Layers pane on the right is closed, so only the Compare split is shown. The left pane is **Before**, drawn on the OpenStreetMap basemap; the right pane, set to **Vegetation**, adds the vegetation greens.*

## How the flow works

```mermaid
flowchart TD
    start[Open LasGuide] --> mode{Expert mode?}
    mode -->|Off| simple[Everyday steps: Select area, Extract map data, LiDAR analysis, Build map file]
    simple --> simpleTpl[Make map uses the default templates]
    simpleTpl --> export[Output: .omap and .ocd]
    mode -->|On| steps[Select area → Extract map data → LiDAR analysis → Build map file]
    steps --> pick[Layers picker at the top of the right panel: All layers, Generate DEM, Hillshade, Contours, Slope, Depressions, Water, Vegetation]
    pick --> short{Short window?}
    short -->|Yes, about 1024 x 540| head[Picker sits in the panel header]
    short -->|No| demFirst
    head --> demFirst[Generate DEM first — the other tools need that grid]
    demFirst --> analyse[Compare: Before and Your changes]
    analyse --> templates[Template ticks: Hillshade, Map image, 0.2 m contours, Field check notes]
    templates --> fight[Add Fight / no-go as ISOM 411 — off by default]
    fight --> export
```

In Expert mode the analysis layers are one **Layers ▾** picker at the top of the right panel, not a row under the steps. It lists **All layers**, **Generate DEM**, **Hillshade**, **Contours**, **Slope**, **Depressions**, **Water** and **Vegetation**, plus Compare and the Advanced tools, and appears when **④ Build map file** is the current step, with Compare on, or when the project already has a built map. In a short window (about 1024 × 540) the picker moves into the panel's header strip, so the sliders keep their room. The **Analysis** menu has the same tools. With Expert mode off, the menu stays as **Switch to Expert for analysis tools**.

WhiteboxTools is not a CREATE button. **Contours** (contours from the DEM) and the **Advanced ▾** tools are the ones that need it. Set it up from **Files › Settings…** (or the "Whitebox not found – Set up" notice in the **Advanced ▾** tools menu (only when WhiteboxTools is missing)).

## Step by step

### 1. Switch to Expert and prepare the area

1. Turn **Expert mode** on (or choose **Analysis › Switch to Expert for analysis tools**).
2. **① Select area** — draw or load an area, or use [Find LiDAR](Finding-LiDAR).
3. **② Extract map data** — OpenStreetMap for the area, if you want those layers in the map.
4. Run **③ LiDAR analysis** far enough that **④ Build map file** is the current step, so the Layers picker and adjusters appear. The map is finished with the default settings; the tuning suite opens only if you choose **Open tuning suite**, or **Back to tune** in the preview. **Make map** shows a preview, and **Save** keeps the map file. → [The workflow](Workflow#5-lidar-analysis-and-in-basic-make-map)

### 2. CREATE tools

Run **Generate DEM** first. The others stay grey until they have what they need.

| Tool | What it writes | Notes |
|---|---|---|
| **Generate DEM** | A bare-earth GeoTIFF, a hillshade, and (if **Also make slope map** is on) a slope picture, under `dem/` and `hillshade/` (or `work/dem` and `work/hillshade` in a project folder) | Built-in; does not need WhiteboxTools. Same action as the **Raster DEM** tab; see [below](#why-generate-dem-is-in-two-places). |
| **Hillshade** | A shaded-relief PNG + world file under `hillshade/` | From the DEM. Also a template tick for the map file. |
| **Contours** | Contour vectors from the DEM | The only CREATE tool that launches WhiteboxTools (`ContoursFromRaster`). |
| **Slope** | `analysis/slope.png` (and world file) | Gentle green to steep red. Toggle it from the Layers panel too. |
| **Depressions** | `analysis/depressions.png` | Low spots in the DEM. Toggle it from the Layers panel too. |
| **Water** | Streams, marsh and lakes on the preview and in the `.omap` | **Seasonal streams from** (default 1 ha), **Solid streams from** (default 5 ha), minimum stream length (default 20 m), marsh (default 6) and smallest lake. See [Features and settings](Features-and-Settings#water). |
| **Vegetation** | `analysis/vegetation.png` (or `work/…/vegetation.png` in a project folder) | Needs the DEM, not Contours. Opening a project adopts the DEM already in the folder. Tune forest density and canopy cover in the Tune pane, then Save for Make map. |

Each tool can be cancelled. Finished tiles are kept. Run a tool again to replace its own files only — the map file, your LiDAR, and other analysis pictures stay.

**Advanced ▾** in the Layers picker is the WhiteboxTools entry (grey until Whitebox is installed). Further Whitebox tools stay behind **Files › Settings…** / **Whitebox setup**. The **Analysis** menu lists the six CREATE tools above, not a separate Advanced or Compare item.

## Why Generate DEM is in two places

**Generate DEM** appears in two places in Expert mode: on the left **Raster DEM** tab, and in the **Layers ▾** picker on the right panel (and in the **Analysis** menu). Both buttons run the same action. They write a bare-earth GeoTIFF (`*_dtm.tif`) and a hillshade (`*_hillshade.png`) into the run's `dem/` and `hillshade/` folders (`work/dem` and `work/hillshade` in a project folder). If **Also make slope map** is on (Hillshade tab), they also write a slope picture (`*_slope.png`) next to the hillshade. If you have drawn a crop, they grid that crop, not the whole tile. The **Raster DEM** tab also has **Grid size** (the same setting as Hillshade › Advanced) and **Open folder**.

It comes first in the picker because **Hillshade**, **Contours**, **Slope**, **Depressions** and **Vegetation** stay grey until they have that grid (tip: **Needs a DEM. Run Generate DEM first**). The Vegetation picture also draws brown guide contours and blue streams from the same DEM as part of its own render. After Vegetation has run, moving a vegetation or stream marker redraws from data already in memory.

**WhiteboxTools** is needed only for **Contours** and the **Advanced ▾** tools, which read the DEM GeoTIFF. **Generate DEM**, **Hillshade**, **Slope**, **Depressions** and **Vegetation** are built in. Set WhiteboxTools up from **Files › Settings…** or the "Whitebox not found – Set up" notice in the **Advanced ▾** tools menu (only when WhiteboxTools is missing).

File names, folders and the crop: [DEM generation](DEM-Generation).

### 3. Running, cancelling and running again

The status line names the tool that is running and, when a tool is grey, why it is blocked. **Cancel** on the bottom bar stops the current job. To replace a picture, run that CREATE tool again; LasGuide asks if results already exist in this folder.

Results also appear in the Layers panel under "Results appear here after you run a tool. Tick to show, untick to hide."

### 4. Compare

**Compare ◧** in the Layers picker opens a split view **inside the main window**, not a separate window.

- When vegetation is ready, the **left** pane starts as **Before** (the saved vegetation picture) and the **right** pane as **Your changes** (the current greens).
- Each side’s dropdown lists the layers that already exist. Typical names are **Before**, **Your changes**, **Vegetation**, **Map**, **Hillshade**, **Slope**, **Depressions**, **DEM** and **Contours**. If a chosen layer has no picture yet, the pane says it isn’t made yet and which button to press, instead of a blank tile grid.
- Each side draws what **its own** dropdown names. After a restore, leftover pictures from the previous project are not kept under a new name.
- Pan and zoom stay **Linked** until you turn the link off. The divider between the panes is 44 px tall; the handle resizes the split, and the whole strip drags. **⇄** swaps the two sides: pictures, captions and dropdowns go together.
- **Linked** and swap sit on the map toolbar. In a short window, **Exit Compare** comes back.
- Tune is the right-hand pane. There is no slider row under the tools. **Save for Make map** and **Revert** are in the Tune bar.
- Both sides show the area you are mapping.
- The basemap dropdown is hidden while Compare is on. Each pane header chooses its source.
- Leave Compare with **✕ Exit Compare**, **View › Close Compare**, or **Esc** (Esc does not close it while you are in the middle of drawing a box or a polygon). You can also leave from a short window, from step 3, and from Expert mode Off.

A shot of Compare is on the [Help Guide](Help-Guide).

**MapAnt** (Spain, Finland, Switzerland, Luxembourg, Estonia and New Zealand) is a [basemap](Layers#basemaps) on the main map preview, drawn over OpenStreetMap at the Opacity slider. Compare itself lists finished analysis and map pictures, not MapAnt as a layer of its own.

### 5. Templates, Fight 411, and export

Before **④ Build map file**, check the template ticks on the analysis panel (Expert). A new project starts from the defaults. A saved project keeps the ticks you chose. In Expert mode Off the same four defaults are always used; there is no checklist.

| Template tick | Default | What is written |
|---|---|---|
| **Hillshade** | On | Shaded relief as a georeferenced background picture (PNG + `.pgw` / `.prj`) next to the map file |
| **Map image** | On | The finished map picture as a template |
| **0.2 m contours** | On | A grey guide for fine landforms, not ISOM symbols |
| **Field check notes** | On | A nearly blank georeferenced layer for drawing field notes in Mapper |

These templates are added to the `.omap` / `.ocd` as background pictures. The `.omap` and `.ocd` still need those PNG + world files beside them — do not throw the pictures away if you want the templates to open in the right place.

**Add Fight / no-go as ISOM 411 on the map** is an Expert option and is **off** by default. When you tick it, the darkest vegetation band is written as ISOM 411. **Isolated trees** (Expert) is live and off to start: when you tick it, lone trees are drawn as ISOM 417 (prominent large tree) on the preview and written into the map file. **Boulder detection** is live and off to start.

Then run **④ Build map file**. Unless you turn off **Also save .ocd (OCAD)** in [Layers](Layers#build-map-options), LasGuide writes both the `.omap` and the `.ocd`. If you open the `.ocd` in OCAD and the Symbol Box looks empty, use **Map → Symbol Set Conversion**: pick your ISOM 2017 symbol set and the ISOM 2000 to ISOM 2017 CRT, then click **OK**. → [Using LasGuide maps in OCAD: symbols](OCAD‐symbols)

<a id="what-changes-the-saved-map-in-158"></a>
## What changes the saved map

Most sliders and ticks in the analysis pane also change the map file you save. Run **④ Build map file** after you move them. If you reopen a project or a run, every analysis setting comes back as you left it (marsh, cliffs, form lines, knolls, boulders and templates).

| Control (Expert, analysis pane) | What it does |
|---|---|
| **Forest density** (three cuts, default 30 / 60 / 85: Runnable forest 405, Slow running 406, Walk 408 and Fight 410) | **Saved.** Changes the vegetation the map program draws, and the darker vegetation bands in the `.omap`. A fixed legend above the bar shows the four words with the ISOM code underneath in grey; on a narrow panel it uses two rows of two. A **Green opacity** slider (default 70 %) sets how strongly the greens cover the map. Fight reaches the `.omap` only when **Add Fight / no-go as ISOM 411 on the map** is on. |
| **Open-land edge** | **Saved.** Changes the vegetation the map program draws. |
| **Cliff angle** | **Saved, as a template setting.** Build map file keeps only the cliff ticks at least as steep as the angle, so the saved map shows the same cliffs as the preview. Ticks with no ground within 2 m, or beside a building or water, are left out. Cliffs stay ISOM 202. |
| **Marsh sensitivity** (1–10, 6 is the usual start) | **Saved.** Applied when the map is saved. Setting it to 0 removes marsh from the last run. |
| **Knoll sensitivity** | **Saved.** Reaches the map program. |
| **Small knolls, depressions, pits and gullies** and **Form lines** check boxes | **Saved** in the `.omap`. |
| **Templates:** Hillshade, Map image, 0.2 m contours, Field check notes | **Saved** in the `.omap` as background pictures (see above). |
| **Seasonal streams from** (default 1 ha) and **Solid streams from** (default 5 ha) | **Saved.** The preview and the `.omap` use the same streams. Minimum stream length defaults to **20 m** (5–100 m). |
| **Add Fight / no-go as ISOM 411 on the map** | **Saved** when ticked. |
| **Canopy cover** (the marker where forest starts) | **Saved.** The marker you drag also drives the open-land edge the map program uses. |
| **Rough open land with scattered trees (404)** | **Saved.** 404 on rough open land (403); 402 only on open land (401), as ISOM sets out. |
| **Boulder detection** | **Saved** when on. Off to start. Sensitivity **50** (0–100). Small boulders from **0.8 m**. Written as 204 and 205 (from 2 m). |
| **Smallest lake or pond (301)** | **Saved.** Default is the map type's own minimum (Forest 500 m², Sprint 100 m²). The slider can only raise that floor, up to 2 ha. |
| **Isolated trees** (Expert) | **Saved** when on. Off to start. Lone trees are drawn as 417 on the preview and written into the map file. |
| **Form line position**, **Extra contours**, and **Add the roofs found in the points to OpenStreetMap's buildings** | **Coming in a later version.** Grey and disabled. Buildings on the map come from OpenStreetMap. |

A hillshade made in the LiDAR file's own coordinate system is moved onto the map's coordinate system, so it lines up with the map. The progress strip in the status bar names the running step; a failed `.omap` save clears the **Saving the .omap…** status and the locked controls. Vegetation does not need the **Contours** tool. Before an `.omap` is saved, a preview shows a **Save to:** line and has large Save and Cancel buttons. A map with nothing on it is not saved.

**Known issues.** OpenStreetMap water and LiDAR streams can both appear on the same map. With Find LiDAR open and the text size at 125%, the Map type box can be a few pixels too narrow for Sprint 1:4000 (ISSprOM), so the last letters can clip.

## Tuner defaults and decision rules

This section lists the starting values of the Analysis Suite adjusters and how the presets and **Suggest from data** move them. The numbers come from the 1.8.4 code (`adjusters.py`, `tune_presets.py`, `tune_suggest.py`). A new project starts from these values. A saved project keeps the values you chose.

### Starting values in 1.8.4

| Tool | Control | Default in 1.8.4 | Range or notes |
|---|---|---|---|
| Vegetation | Forest density cuts | 30 / 60 / 85 | Slow running from 30, walk from 60, fight from 85 |
| Vegetation | Canopy: open-land edge / forest edge | 20 / 50 | The forest edge 50 matches pullauta's green / white split |
| Vegetation | Green opacity | 70 % | Changes the picture, not the saved map |
| Vegetation | Rough open land with scattered trees (404) | Off | |
| Vegetation | Isolated trees (417) | Off | Expert |
| Vegetation | Add Fight / no-go as ISOM 411 | Off | Expert |
| Watercourses | Seasonal streams from | 1 ha | Slider 0.1–50 ha |
| Watercourses | Solid streams from | 5 ha | Five times the seasonal start; never below it |
| Watercourses | Minimum stream length | 20 m | 5–100 m |
| Ponds and marsh | Smallest lake or pond (301) | The map type's own minimum | Forest 500 m², Sprint 100 m²; the slider only raises it, up to 2 ha |
| Ponds and marsh | Marsh sensitivity | 6 | 0–10; 0 removes marsh |
| Cliffs | Cliff angle | 35° | Slider 20–60° |
| Contours | Contour shift | 0 m | |
| Contours | Knoll sensitivity | 50 | 0–100 |
| Contours | Form line sensitivity | 37 | Matches the saved form-line steepness 0.37 |
| Contours | Form line position | 50 | Middle of the slider; coming in a later version |
| Contours | Small knolls, depressions, pits and gullies | On | |
| Contours | Form lines | On | |
| Depressions | Smallest depth | 0.5 m | 0.2–2 m |
| Depressions | Smallest size | 9 m² | 9–200 m² |
| Boulders | Boulder detection | Off | Sensitivity 50 (0–100); small boulders from 0.8 m |
| Templates | Hillshade, Map image, 0.2 m contours, Field check notes | All on | |

### Presets in 1.8.4

Each tool with sliders has three preset buttons. **Normal** (or **Mixed** for vegetation) is the starting value, so pressing it changes nothing. When the sliders match no preset, the row shows **Custom**.

| Tool | Presets |
|---|---|
| Vegetation | **Open**: cuts 45 / 75 / 92, forest edge 70. **Mixed**: 30 / 60 / 85, forest edge 50. **Dense**: 18 / 40 / 70, forest edge 35. Open land stays at 20. |
| Watercourses | **Dry**: seasonal 5 ha, solid 25 ha, shortest stream 40 m. **Normal**: 1 ha, 5 ha, 20 m. **Wet**: 0.5 ha, 2.5 ha, 5 m. |
| Ponds and marsh | **Dry**: lakes from 2,000 m², marsh 3. **Normal**: map type's smallest lake, marsh 6. **Wet**: map type's smallest lake, marsh 9. |
| Cliffs | **Gentle**: 50°. **Normal**: 35°. **Rugged**: 25°. |
| Contours | **Smooth**: knoll 25, form lines 20. **Normal**: knoll 50, form lines 37. **Detailed**: knoll 75, form lines 60. Shift stays 0 and form line position stays 50. |
| Depressions | **Smooth**: from 1.0 m deep and 50 m². **Normal**: 0.5 m and 9 m². **Pitted**: 0.2 m and 9 m². |
| Boulders | **Sparse**: 25. **Normal**: 50. **Stony**: 75. |

### Suggest from data in 1.8.4

**Suggest from data** previews values for one tool at a time. **Accept suggestion** keeps the preview; **Revert suggestion** puts the sliders back. A missing fact keeps that control's starting value. Nothing is saved until you accept.

- **Map scale:** 1:15,000 when the area is over 4 km², 1:10,000 at or under 4 km².
- **Vegetation:** more open land moves the cuts toward **Open**; more closed canopy moves them toward **Dense**. Half open gives **Mixed**. With no data it stays **Mixed**.
- **Watercourses, ponds and marsh:** dry ground suggests seasonal streams from 5 ha and marsh 3; wet ground suggests seasonal from 0.5 ha and marsh 9. Solid streams stay five times the seasonal start. The shortest stream goes from 40 m (dry) to 5 m (wet). When lake sizes are known, the smallest pond comes from the small end of those sizes.
- **Cliffs:** the 85th percentile of slopes of at least 15°, in whole degrees, kept between 20° and 60°. With fewer than eight steep samples it stays at 35°.
- **Contours:** smoother ground suggests fewer knolls and form lines (knoll 25, form lines 20); rougher ground suggests more (75 and 60). The shift stays 0.
- **Boulders:** 0 pointy spots per hectare suggests 25, 4 per hectare suggests 50, and 12 or more suggests 75.
- **DEM grid:** 5 m when point spacing is 5 m or more; 2 m when the area is over 4 km² or spacing is 2 m or more; 0.5 m when spacing is under 0.6 m on a small area; otherwise 1 m.

### Planned for 1.9.0 (not in 1.8.4)

These are the 1.9.0 Analysis Suite rules agreed on 24 December 2026. They are **not** in the published 1.8.4.

- **Order of the tools:** Vegetation and Water & Dry Ditches come first, because most mappers change them on most maps. Contours (already set by Karttapullautin, usually not needed) and Hillshade / Boulders & Pits (field-check candidates, only the significant ones get checked) are secondary and optional.
- **Change highlights:** features added or grown compared with the default are marked with a light purple shade, not a line, so the shape of the change is visible. Features removed or shrunk are marked orange (`#E86F00`).
- **Cliffs (ISOM 202):** untagged cliffs on the map are single lines that follow the contour. The two staggered wavy lines are only for the cliff icon. No cliff tags.
- **Form lines (ISOM 2017-2, symbol 103):** short dashed brown lines, usually not continuous, only where extra information is needed between contours, such as a small dip on flat ground. They are not used as intermediate contours.
- **Depressions (ISOM 111):** where depressions are highly concentrated, only the deepest ones within about a 100 m radius are kept, about two and at most six.
- **Local workflow:** everything runs locally with no cloud account, changes can be rolled back, and the results export as clean georeferenced layers for OpenOrienteering Mapper. A local Gratic export is planned; there is no online "Open in Gratic".

## What each tool helps you find

Hillshade shows trails, paths, small knolls, ditches and earthbanks. Vegetation shows runnability and which way runners will flow. Slope points to cliffs and bank edges, Depressions to pits and gullies, Contours to the shape of the ground, Water to streams and marsh. The full list, with a use case for each, is in [The workflow](Analysis-Suite#what-each-tool-helps-you-find). In Compare mode, hover over a side picker for the same hint.

## See also

[Menus](Menus#analysis) · [Layers](Layers) · [Expert mode](Advanced-Mode) · [Simple mode](Simple-Mode) · [Export to OpenOrienteering Mapper](Export-to-OOM) · [OCAD symbols](OCAD‐symbols) · [Vegetation analysis](Vegetation-analysis) · [DEM generation](DEM-Generation) · [Hillshade](Hillshade) · [Map generation](Map-Generation) · [Project files and folders](Project-Files-and-Folders)
