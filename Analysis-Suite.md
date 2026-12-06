# Analysis Suite

The Analysis Suite is an **Expert mode** set of tools for building a DEM and extra pictures (hillshade, contours, slope, depressions, vegetation), comparing them in a split view, choosing which pictures go into the map file as templates, and optionally writing the darkest vegetation as ISOM 411.

In **Expert mode: Off**, **Analysis ▾** has one item: **Switch to Expert for analysis tools**. Everyday mapping still uses the default templates (hillshade, map image, 0.2 m contours, field check notes) when you reach **③ Make map** / **⑤ Output**. There is no checklist in that mode, and the ticks are not remembered from it.

This page describes LasGuide **1.6.2**. The screenshots are from **1.6.2**; Compare, Tune and the right order after a restore are described below and in [The workflow](Workflow). In 1.6.2, Compare uses the names **Original** and **Your changes**, the Tune vegetation legend is fixed to four columns (two rows of two on a narrow panel), and the live greens update while you drag the Tune sliders. Which settings reach the saved map is in [What changes the saved map](#what-changes-the-saved-map-in-158).

![Expert mode with Compare open](images/analysis-row-compare-light.png)
*Expert mode with Compare open. The CREATE tools sit on the left of the row (**Generate DEM, Hillshade, Contours, Advanced, Slope, Depressions, Vegetation**); **Exit Compare** sits under ANALYSE. The panes are **Original** (left) and **Your changes** (right); here they show test fills, not a finished map. The Layers bar says **Saved for Make map**. The hint **Whitebox not found – Set up** means WhiteboxTools is not installed on this machine; only **Contours** and the **Advanced** tools need it (Generate DEM and the CREATE **Slope** button do not). The project name, Output field and log line are from the test machine. Taken from LasGuide 1.6.2 on a Linux test machine with sample data (Helsingborg).*

![Analysis menu, Expert mode on](images/menu-analysis-expert-1-6-2.png)
*Analysis menu, Expert mode on: **Generate DEM**, **Hillshade**, **Contours**, **Slope**, **Depressions**, **Vegetation** and **Export vegetation density…**. Items stay grey until each tool can run. Taken from LasGuide 1.6.2 on a Linux test machine.*

## How the flow works

```mermaid
flowchart TD
    start[Open LasGuide] --> mode{Expert mode?}
    mode -->|Off| simple[Everyday steps: Find LiDAR, Extract map data, Make map, Adjust map, Output]
    simple --> simpleTpl[Make map uses the default templates]
    simpleTpl --> export[Output: .omap and .ocd]
    mode -->|On| steps[Select area → Extract map data → LiDAR analysis → Build map file]
    steps --> green{Build map file is the green step, and the window is tall enough?}
    green -->|No: short window| menu[Use Analysis menu — the row stays hidden so the map has room]
    green -->|Yes| row[Analysis row appears under the steps]
    menu --> create
    row --> create[CREATE: Generate DEM, Hillshade, Contours, Slope, Depressions, Vegetation]
    create --> demFirst[Generate DEM first — the other tools need that grid]
    demFirst --> analyse[ANALYSE: Compare split view in the main window]
    analyse --> templates[Template ticks: Hillshade, Map image, 0.2 m contours, Field check notes]
    templates --> fight[Add Fight / no-go as ISOM 411 — off by default]
    fight --> export
```

The Analysis row is shown only while **④ Build map file** is the green step **and** the window is at least about 780 px tall. Compare can stay open in a shorter window, and from Simple mode, so you can still leave it. The **Analysis** menu always has the CREATE tools in Expert mode.

WhiteboxTools is not a CREATE button. **Contours** (contours from the DEM) and the **Advanced ▾** tools are the ones that need it. Set it up from **Files › Settings…** (or the "Whitebox not found – Set up" hint on the Analysis row).

## Step by step

### 1. Switch to Expert and prepare the area

1. Turn **Expert mode** on (or choose **Analysis › Switch to Expert for analysis tools**).
2. **① Select area** — draw or load an area, or use [Find LiDAR](Finding-LiDAR).
3. **② Extract map data** — OpenStreetMap for the area, if you want those layers in the map.
4. Run **③ LiDAR analysis** far enough that **④ Build map file** is the green step, so the Analysis row and adjusters appear. In 1.5.6 the run stops there on purpose: a green **Make map** button is pinned above the layers, and nothing is saved until you press it. → [The workflow](Workflow#the-pause-after-lidar-expert-mode)

### 2. CREATE tools

Run **Generate DEM** first. The others stay grey until they have what they need.

| Tool | What it writes | Notes |
|---|---|---|
| **Generate DEM** | A bare-earth GeoTIFF and hillshade under the run's `dem/` and `hillshade/` folders | Built-in; does not need WhiteboxTools. Same action as the **Raster DEM** tab; see [below](#why-generate-dem-is-in-two-places). |
| **Hillshade** | A shaded-relief PNG + world file under `hillshade/` | From the DEM. Also a template tick for the map file. |
| **Contours** | Contour vectors from the DEM | The only CREATE tool that launches WhiteboxTools (`ContoursFromRaster`). |
| **Slope** | `analysis/slope.png` (and world file) | Gentle green to steep red. Toggle it from the Layers panel too. |
| **Depressions** | `analysis/depressions.png` | Low spots in the DEM. Toggle it from the Layers panel too. |
| **Vegetation** | `analysis/vegetation.png` (or `work/…/vegetation.png` in a 1.6.0 folder) | Needs the DEM, not Contours. Opening a project adopts the DEM already in the folder. Tune forest density and canopy cover with the markers in Layers or the Tune row, then Update. |

Each tool can be cancelled. Finished tiles are kept. Run a tool again to replace its own files only — the map file, your LiDAR, and other analysis pictures stay.

**Advanced ▾** on the Analysis row is the WhiteboxTools entry (grey until Whitebox is installed). Further Whitebox tools stay behind **Files › Settings…** / **Whitebox setup**. In 1.5.5 the Analysis menu itself lists the six CREATE tools above, not a separate Advanced or Compare item.

## Why Generate DEM is in two places

**Generate DEM** appears in two places in Expert mode: on the left **Raster DEM** tab, and as the first CREATE button on the Analysis row (and in the **Analysis** menu). Both buttons run the same action. They write one bare-earth GeoTIFF and one hillshade into the run's `dem/` and `hillshade/` folders (`work/dem` and `work/hillshade` in a 1.6.0 folder). If you have drawn a crop, they grid that crop, not the whole tile. The **Raster DEM** tab also has **Grid size** (the same setting as Hillshade › Advanced) and **Open folder**.

It sits first on the CREATE row because **Hillshade**, **Contours**, **Slope**, **Depressions** and **Vegetation** stay grey until they have that grid (tip: **Needs a DEM. Run Generate DEM first**). The Vegetation picture also draws brown guide contours and blue streams from the same DEM as part of its own render. After Vegetation has run, moving a vegetation or stream marker redraws from data already in memory.

**WhiteboxTools** is needed only for **Contours** and the **Advanced ▾** tools, which read the DEM GeoTIFF. **Generate DEM**, **Hillshade**, **Slope**, **Depressions** and **Vegetation** are built in. Set WhiteboxTools up from **Files › Settings…** or the "Whitebox not found – Set up" hint on the Analysis row.

File names, folders and the crop: [DEM generation](DEM-Generation).

### 3. Running, cancelling and running again

The status line names the tool that is running and, when a tool is grey, why it is blocked. **Cancel** on the bottom bar stops the current job. To replace a picture, run that CREATE tool again; LasGuide asks if results already exist in this folder.

Results also appear in the Layers panel under "Results appear here after you run a tool. Tick to show, untick to hide."

### 4. Compare

**Compare ◧** on the Analysis row opens a split view **inside the main window**, not a separate window.

- When both exist, including after a project is opened, the **left** dropdown starts as **Original** (the untouched pullauta map) and the **right** dropdown starts as **Your changes** (your current settings). The source file name is a hover tip. These names replace the earlier default wording (**Saved** / **Live (your settings)**, and the older list names **Original map** and **Analysis (unsaved)**).
- Each side’s dropdown lists the layers that already exist. Typical names are **Original**, **Your changes**, **Vegetation**, **Map**, **Hillshade**, **Slope**, **Depressions**, **DEM**, **Contours**, and **Before last change** (only after a real earlier map). Layers that are still running, queued, failed or blocked are omitted. If a chosen layer has no picture yet, the pane says it isn’t made yet and which button to press, instead of a blank tile grid.
- Each side draws what **its own** dropdown names. After a restore, leftover pictures from the previous project are not kept under a new name.
- Pan and zoom stay **Linked** until you turn the link off. A small handle on the divider resizes the split. **⇄** swaps the two sides: pictures, captions and dropdowns go together.
- **Linked**, swap and **✕ Exit Compare** sit on a shared row above both panes, off the maps, including at 1024 px.
- In a Compare header, **Tune…** is a gear icon; click it to show the Tune row (Vegetation and Slope sliders, **Update** and **Revert**) under CREATE / ANALYSE. Those sliders no longer cover **Generate DEM**.
- The preview square hides while Compare is on: both sides already show the whole area.
- The basemap dropdown is hidden while Compare is on. Each pane header chooses its source.
- Leave Compare with **✕ Exit Compare**, **View › Close Compare**, or **Esc** (Esc does not close it while you are in the middle of drawing a box or a polygon). You can also leave from a short window, from step 3, and from Expert mode Off.

A 1.6.2 shot of Compare is on the [Help Guide](Help-Guide).

**MapAnt** (Spain, Finland, Switzerland, Luxembourg) is a [basemap](Layers#basemaps) on the main map preview, drawn over OpenStreetMap at the Opacity slider. Compare itself lists finished analysis and map pictures, not MapAnt as a layer of its own.

### 5. Templates, Fight 411, and export

Before **④ Build map file**, check the template ticks on the analysis panel (Expert). A new project starts from the defaults. A saved project keeps the ticks you chose. In Expert mode Off the same four defaults are always used; there is no checklist.

| Template tick | Default | What is written |
|---|---|---|
| **Hillshade** | On | Shaded relief as a georeferenced background picture (PNG + `.pgw` / `.prj`) next to the map file |
| **Map image** | On | The finished map picture as a template |
| **0.2 m contours** | On | A grey guide for fine landforms, not ISOM symbols |
| **Field check notes** | On | A nearly blank georeferenced layer for drawing field notes in Mapper |

These templates are added to the `.omap` / `.ocd` as background pictures. The `.omap` and `.ocd` still need those PNG + world files beside them — do not throw the pictures away if you want the templates to open in the right place.

**Add Fight / no-go as ISOM 411 on the map** is an Expert option and is **off** by default. When you tick it, the darkest vegetation band is written as ISOM 411. Isolated trees have no symbol number until they are checked in the field. In 1.5.8 the **Isolated trees** box is grey with the tip **Coming in a later version**; it does nothing yet.

Then run **④ Build map file**. Unless you turn off **Also save .ocd (OCAD)** in [Layers](Layers#build-map-options), LasGuide writes both the `.omap` and the `.ocd`. If you open the `.ocd` in OCAD and the Symbol Box looks empty, use **Map → Symbol Set Conversion**: pick your ISOM 2017 symbol set and the ISOM 2000 to ISOM 2017 CRT, then click **OK**. → [Using LasGuide maps in OCAD: symbols](OCAD‐symbols)

## What changes the saved map in 1.5.8 (still true in 1.6.2)

Up to 1.5.6, the sliders and ticks in the analysis pane changed only the **Preview square** and **Compare**. **From 1.5.8, most of them also change the map file you save.** Run **④ Build map file** after you move them. If you reopen a project or a run, every analysis setting comes back as you left it (marsh, cliffs, form lines, knolls, boulders and templates), not only a short list.

| Control (Expert, analysis pane) | What it does in 1.5.8 |
|---|---|
| **Forest density** (three cuts, default 30 / 60 / 85: Runnable forest 405, Slow running 406, Walk 408 and Fight 410) | **Saved.** Changes the vegetation the map program draws, and the darker vegetation bands in the `.omap`. A fixed legend above the bar shows the four words with the ISOM code underneath in grey; on a narrow panel it uses two rows of two. A **Green opacity** slider (default 70 %) sets how strongly the greens cover the map. Fight reaches the `.omap` only when **Add Fight / no-go as ISOM 411 on the map** is on. |
| **Open-land edge** | **Saved.** Changes the vegetation the map program draws. |
| **Cliff angle** | **Saved.** Sets how steep a slope has to be to be drawn as a cliff. The slider and the Expert field stay in step. |
| **Marsh sensitivity** (1–10, 6 is the usual start) | **Saved.** Applied when the map is saved. Setting it to 0 removes marsh from the last run. |
| **Knoll sensitivity** | **Saved.** Reaches the map program. |
| **Small knolls, depressions, pits and gullies** and **Form lines** check boxes | **Saved** in the `.omap`. |
| **Templates:** Hillshade, Map image, 0.2 m contours, Field check notes | **Saved** in the `.omap` as background pictures (see above). |
| **Streams** setting | **Saved.** Draws LiDAR streams as ISOM **306**, and **305** where a larger area drains in. |
| **Add Fight / no-go as ISOM 411 on the map** | **Saved** when ticked (as before). |
| **Canopy cover** (the marker where forest starts) | **Saved.** The marker you drag also drives the open-land edge the map program uses. |
| **Open land with scattered trees (402)** | **Preview only.** It still changes the Preview square and Compare, not the saved map. Open yellow on the saved map is 403. |
| **Isolated trees** and **Form line position** | **Coming in a later version.** Grey and disabled in 1.5.8; they do not work yet. |
| **Extra contours**, **boulder detection** (and its sensitivity and size), and **Add the roofs found in the points to OpenStreetMap's buildings** | **Coming in a later version.** Grey and disabled, as in 1.5.6. Buildings on the map come from OpenStreetMap. |

Also new in 1.5.8: a hillshade made in the LiDAR file's own coordinate system is moved onto the map's coordinate system, so it lines up with the map.

**Also from 1.6.1:** the bottom progress bar reaches 100 % when a step finishes; a failed `.omap` save no longer leaves the window looking frozen on **Saving the .omap…**. Vegetation does not need the CREATE **Contours** tool.

**Also in 1.6.2:** the Tune vegetation legend stays four columns, or two rows of two on a narrow panel, so every word stays whole; the live greens now update while you drag the Tune sliders; before an `.omap` is saved, a preview shows a **Save to:** line and has bigger Save and Cancel buttons.

**Known issues.** OpenStreetMap water and LiDAR streams can both appear on the same map. With Find LiDAR open and the text size at 125%, the Map type box can be a few pixels too narrow for Sprint 1:4000 (ISSprOM), so the last letters can clip.

## What each tool helps you find

Hillshade shows trails, paths, small knolls, ditches and earthbanks. Vegetation shows runnability and which way runners will flow. Slope points to cliffs and bank edges, Depressions to pits and gullies, Contours to the shape of the ground, Water to streams and marsh. The full list, with a use case for each, is in [The workflow](Workflow#what-each-analysis-tool-helps-you-find). In Compare mode, hover over a side picker for the same hint.

## See also

[Menus](Menus#analysis) · [Layers](Layers) · [Expert mode](Advanced-Mode) · [Simple mode](Simple-Mode) · [Export to OOM](Export-to-OOM) · [OCAD symbols](OCAD‐symbols) · [Vegetation analysis](Vegetation-analysis) · [DEM generation](DEM-Generation) · [Hillshade](Hillshade) · [Map generation](Map-Generation) · [Project files and folders](Project-Files-and-Folders)
