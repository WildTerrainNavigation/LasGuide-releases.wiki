# Analysis Suite

LasGuide is free for non-commercial use.

In **Expert mode**, after you have extracted map data, the Analysis Suite lets you build an elevation grid, run landform and vegetation tools, compare layers side by side, then tick the templates you want in the `.omap` / `.ocd`.

**Simple mode** does not show these tools (the message is **Switch to Expert for analysis tools**). Simple **Make map** always uses the default templates: hillshade, map image, 0.2 m contours, and field check notes. Turn **Expert mode** **On** for the Analysis Suite.

This page describes LasGuide 1.5.5 as implemented on the `v1.5.5-dev` branch. Screenshots of the analysis row, Compare, and the template list still need capturing on a green 1.5.5 build; none are linked here yet.

## How the flow works

```mermaid
flowchart TD
    start[Open LasGuide] --> mode{Expert mode?}
    mode -->|Off: Simple| simple[Five tasks: Find LiDAR, Extract map data, Make map, Adjust map, Output]
    simple --> simpleOut[Make map uses the default templates]
    simpleOut --> export[Output: .omap and .ocd]
    mode -->|On: Expert| steps["Step bar: Select area → Extract map data → LiDAR analysis → Build map file"]
    steps --> extract[Extract map data]
    extract --> ready[Build map file turns green]
    ready --> tools[Analysis tools row and the Analysis menu]
    tools --> create[CREATE: Generate DEM, Hillshade, Contours, Slope, Depressions, Vegetation]
    tools --> advanced["Advanced ▾: Whitebox tools · Expert mode"]
    tools --> analyse[ANALYSE: sliders, Update, Revert, Compare]
    create --> demNeed{Needs a DEM?}
    demNeed -->|Generate DEM: no| runTool[Run the tool]
    demNeed -->|Hillshade, Contours, Slope, Depressions, Vegetation: yes| genFirst[Generate DEM first]
    genFirst --> runTool
    advanced --> runTool
    runTool --> queue[One job queue — Cancel stops the running tool]
    queue --> outputs["Georeferenced PNG in dem/, hillshade/, or analysis/"]
    analyse --> compare["Compare: split view, Saved vs Live"]
    outputs --> templates["Templates: Hillshade, Map image, 0.2 m contours, Field check notes"]
    compare --> templates
    templates --> fight{"Add Fight / no-go as ISOM 411 on the map?"}
    fight --> export
```

## Step by step

### 1. Switch to Expert and prepare the area

1. Set **Expert mode** to **On** in the top bar.
2. Use the step bar: **① Select area** → **② Extract map data** → **③ LiDAR analysis** → **④ Build map file**, then **Declination…** and **Results**. The step bar also shows the map scale, for example **Scale: Forest (1:7,500)** or **Scale: Custom (1:10,000)**.
3. Draw or load an area, add LiDAR (or use **Find LiDAR…**), and run **Extract map data**. You need LiDAR for the analysis tools that read the point cloud, and a DEM for most of the CREATE tools.

The analysis tool row stays visible while **Build map file** is green (and the window is tall enough). If the window is short, the row can hide; the **Analysis** menu still opens the same tools. **Compare** keeps the row visible even in a short window, and in Simple mode, so you can leave Compare.

### 2. CREATE tools

These are the tools on the analysis row:

| Tool | What it does | Before you run it | Where the picture goes |
|---|---|---|---|
| **Generate DEM** | Builds the elevation grid (the **Go** button). | LiDAR for the area. This tool does not need an existing DEM. | `dem/` (for example `*_dtm.tif`) |
| **Hillshade** | Shaded relief from the elevation grid. | A DEM. | `hillshade/` |
| **Contours** | Contours from the elevation grid (WhiteboxTools **ContoursFromRaster**; this control shows a WBT badge). | A DEM, and WhiteboxTools installed. | with the other contour / DEM outputs |
| **Slope** | Slope picture. | A DEM. | `analysis/slope.png` (plus `.pgw` and `.prj` world files) |
| **Depressions** | Depression picture. | A DEM. | `analysis/depressions.png` |
| **Vegetation** | Vegetation picture, with the Vegetation / Slope sliders in the ANALYSE group. | A DEM. | `analysis/vegetation.png` |

**Generate DEM** is the first CREATE tool to run if you do not already have a grid. Hillshade, Contours, Slope, Depressions and Vegetation stay unavailable until a DEM is ready. A tool says **Done** only after that tool has actually finished — starting a new project and running **Generate DEM** no longer marks Slope, Depressions or Vegetation as done.

**Advanced ▾** (next to **Contours**, Expert only) opens **Whitebox tools · Expert mode**. These also need a DEM (and WhiteboxTools), except **Vegetation** in this menu, which uses the built-in finder:

- **Relief:** Smoothed contours, Slope, Knolls & depressions, Terrain shape (geomorphons), Cliff candidates, Openness, Ruggedness (TRI), Multiscale TPI, Multi-direction hillshade.
- **Vegetation & water:** Vegetation, Canopy height, Streams & drainage.

Outputs from a Whitebox tool go under `dem/wbt_<key>/`. Finished labels can also appear in Compare once that tool has written a picture.

### 3. Running, cancelling and running again

- Tools share **one job queue**. Only one analysis job runs at a time.
- A newer run of the **same** tool replaces the one that is still waiting.
- **Cancel** stops the tool that is running. While vegetation is stopping, the status says **Cancelling Vegetation…**.
- If you start a step that already has results, LasGuide asks before it replaces them. **Cancel** on that question keeps the old files.
- A failed tool shows one sentence, not a traceback.
- Moving the **Vegetation** sliders can recolour a cached vegetation picture without reading the LiDAR again.
- Analysis pictures are georeferenced: LasGuide writes the `.png` together with `.pgw` and `.prj` world files.

The **ANALYSE** group also has **Update** and **Revert**, plus the vegetation and slope sliders. **Tune…** holds Vegetation and Slope when you are in Compare.

### 4. Compare

**Compare ◧** opens a split view **inside the main window**, not a separate window.

- The **left** side is labelled **Saved**, or **Before last change** when an earlier map already exists. It does not offer “before last change” until that earlier map exists.
- The **right** side is labelled **Live (your settings)** and draws the layer its list names.
- Each list shows only pictures that already exist: **Hillshade**, **DEM**, **Contours**, **Slope**, **Depressions**, **Vegetation**, **Map**, plus any finished Advanced / Whitebox labels. Layers that are still running, queued, failed or blocked are omitted. The default pair prefers Hillshade (then Map, then DEM) on the left, and the newest picture on the right.
- Each side draws what **its own** list names. Vegetation on one side is not replaced by the other side’s picture.
- Pan and zoom stay linked until you turn the link off. Both sides share the same header, zoom buttons, scale bar and resolution, and the project outline is the same shape on both.
- The preview square hides while Compare is on.
- Leave Compare with **Exit Compare**, **View › Close Compare**, or **Esc** (Esc does not close it while you are in the middle of drawing a box or a polygon). You can also leave from a short window, from step 3, and from Simple mode.

**MapAnt** (Spain, Finland, Switzerland, Luxembourg) is a basemap on the main map preview, drawn over OpenStreetMap. Compare itself lists finished analysis and map pictures, not MapAnt as a layer of its own. If MapAnt tiles are not available for your area, they simply do not appear as a basemap choice.

### 5. Templates, Fight 411, and export

Before **④ Build map file**, check the template ticks on the analysis panel (Expert). A new project starts from the defaults. A saved project keeps the ticks you chose.

| Template tick | Default |
|---|---|
| **Hillshade** | On |
| **Map image** | On |
| **0.2 m contours** | On |
| **Field check notes** | On |

These templates are added to the `.omap` / `.ocd` as background pictures (the 0.2 m contours are a gray guide for fine landforms, not ISOM symbols). There is also an **Export as template** button.

**Add Fight / no-go as ISOM 411 on the map** is an Expert option and is **off** by default. When you tick it, the darkest vegetation band is written as ISOM 411. Isolated trees have no symbol number until they are checked in the field.

Then run **④ Build map file**. Unless you turn off **Also save .ocd (OCAD)**, LasGuide writes both the `.omap` and the `.ocd`. If you open the `.ocd` in OCAD and the Symbol Box looks empty, use **Map → Symbol Set Conversion** — see [Using LasGuide maps in OCAD: symbols](OCAD‐symbols).

## See also

[Expert mode](Advanced-Mode) · [Simple mode](Simple-Mode) · [Export to OOM](Export-to-OOM) · [OCAD symbols](OCAD‐symbols) · [Vegetation analysis](Vegetation-analysis) · [DEM generation](DEM-Generation) · [Hillshade](Hillshade) · [Map generation](Map-Generation)
