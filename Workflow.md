# The workflow: from LiDAR to a saved map

How a map is made in LasGuide, in the right order, and what to wait for so the app stays responsive. LasGuide is free for non-commercial use. Site: [lasguide.app](https://lasguide.app).

Hover over any button in the app for a short tip. A grey button's tip says what is missing.

The map is finished with the default settings in Beginner and Expert. The tuning suite opens only if you choose **Open tuning suite**, or **Back to tune** in the preview. **Make map** shows a preview of the map file, with **Save**, **Back to tune**, **Preview again** and **Cancel**. The Finished window waits until **Save** in the preview keeps the map file. To tune first, open the tuning suite: the right panel becomes **Tune**, and the one blue button reads **Generate DEM** until a DEM exists, then **Make map**. With Expert mode off, **Start** is still one click. The Tune vegetation legend is four columns, or two rows of two on a narrow panel. The live greens update while you drag the markers. Compare opens on **Before** and **Your changes**. Before an `.omap` is saved, the preview shows a **Save to:** line.

A shorter reminder of the same path is the [Help Guide](Help-Guide). This page is the thorough walkthrough: the order of the steps, how long they usually take, how to use **Tune**, **Save for Make map**, **Revert** and **Compare**, and what to do if something seems stuck.

## Overview

1. **Get LiDAR** — download it with **Find LiDAR**, or add your own `.laz` / `.las` files.
2. **Extract map data** (optional) — roads, paths, buildings and water from OpenStreetMap.
3. **LiDAR analysis** — this prepares the data and builds the first map picture (the untouched pullauta render). The map is then finished with the default settings in Beginner and Expert, and **Make map** shows a preview before the file is saved. To check and tune the layers first, choose **Open tuning suite**.
4. In Expert mode: **Generate DEM**, then the analysis pictures you want (**Hillshade**, **Vegetation**, **Slope**, and so on). **Vegetation** runs on its own; you do not need another **Contours** pass first.
5. **Tune** the vegetation and streams, and use **Compare** to see the original map next to your changes.
6. **Make map** / **④ Build map file** — check the preview, then **Save** the `.omap` (and `.ocd`, unless you turned that off).
7. Open the result in OpenOrienteering Mapper or OCAD, and check it in the field.

```mermaid
flowchart TD
    start[Open LasGuide] --> find[1 Get LiDAR: Find LiDAR, or add your own files]
    find --> osm[2 Extract map data: optional, needs internet]
    osm --> lidar[3 LiDAR analysis: prepares the data and the first map picture]
    lidar --> make0[Make map: finished with the default settings]
    make0 --> choice{Tune first?}
    choice -->|Yes: Open tuning suite or Back to tune| dem[Generate DEM first]
    dem --> tools[Vegetation, Hillshade, Slope, Depressions — Contours is optional]
    tools --> tune[Tune, Save for Make map or Revert, and Compare]
    tune --> make[Press Make map]
    choice -->|No| preview[Preview of the map file: Save, Back to tune, Preview again, Cancel]
    make --> preview
    preview --> saved[Save keeps the map file: .omap and .ocd]
    saved --> out[Open the files, then Declination if you want the map turned to magnetic north]
```

The one rule that prevents most frustration: **wait until the current step has finished before you start the next one.** The progress strip in the status bar names the step, and any **Updating…** badge on Compare goes away when the picture is ready. While those are showing, leave the heavy buttons alone and use **Cancel** only if you want to stop.

## Basic and Expert

The **Expert mode** toggle is at the top of the window. Switch it any time. Your files and area stay.

| | **Basic** (Expert mode: Off) | **Expert** (Expert mode: On) |
|---|---|---|
| Step bar | **① Select area** › **② Extract map data** › **③ LiDAR analysis** › **④ Build map file** | **① Select area** › **② Extract map data** › **③ LiDAR analysis** › **④ Build map file**, then **Scale**, the symbol set, **Declination…**, **Output files** |
| After the LiDAR step | Finishes the map with the default settings | Finishes the map with the default settings. The tuning suite opens only if you choose **Open tuning suite** |
| Analysis tools | Hidden. **Analysis ▾** has one item that switches Expert on | Shown: **Generate DEM**, **Hillshade**, **Contours**, **Slope**, **Depressions**, **Vegetation**, **Compare** |
| Templates | The four defaults every time: hillshade, map image, 0.2 m contours, field check notes | You tick which ones go in the map file |
| Good for | A first map, safe defaults | Checking the ground, tuning vegetation, extra layers |

Older wiki pages may still say **Simple** for Basic. They are the same mode: **Expert mode: Off**.

## What the colours mean, and what to wait for

Only one button is filled at a time: the next thing to press, in **blue**. A finished step on the step bar is a plain button with a green tick, and later steps are grey. Green is never a filled button. While **Make map** is on screen, the **④** step shows it is current with a blue outline instead of a second blue button, and Make map turns grey while the map file is being made. When no step is left, **Output files** is the blue one. A **grey** button is not available yet; hover it and the tip says what is missing.

While a step runs:

- A long status line or time estimate ends in **…** with the full words in a tooltip, and re-fits after a resize.
- The progress strip in the bottom status bar names the step (for example **Updating vegetation… 42%**). It holds the clock and the only **Cancel**. When nothing is running it takes no space. The status line stays at **Ready** while a layer computes. **Cancel** or a failed step clears the strip and the locked controls.
- In **Compare**, a small **Updating…** badge sits over the last good picture while a new one is prepared. That badge **clears** when the picture is ready, if the render fails, or when a newer picture replaces it. The last picture stays on screen in the meantime — the pane should not go blank.
- In **Layers**, the pinned bar at the top says **Updating…**, then **Saved for Make map** with the time. **Saved to map ✓** (with the file name and time) appears only after **Make map** has rewritten the map file with those settings. A new project says **No analysis yet**. If a tune fails, the bar says **Couldn't update** and offers **Add a LiDAR file…** or **Run again**.

### What not to click while a step is running

- Do not press **Make map**, **③ LiDAR analysis**, **Generate DEM**, **Vegetation**, or another analysis tool again until the progress strip has cleared and **Updating…** has gone. While a layer computes, the blue button waits and says so (**Wait for Vegetation (42%)**). If you start something else, LasGuide may show **Wait for the current job to finish (or cancel it) first.** Choose **Keep waiting**, or **Cancel the job** if you really want to stop.
- Do not open or start another project, and do not quit, while a job is running. The same “job is running” message appears and offers to cancel.
- You can still pan and zoom the map, and you can press **Cancel** on the bottom bar (or on the analysis activity strip) to stop the current job. Finished tiles and files are kept.
- You can drag a vegetation marker to preview a change, but then **wait for Updating… to clear** before dragging again or pressing **Save for Make map**. Rapid clicks while a large area is still rendering are what make the window feel stuck.

When in doubt, wait. A 1 km patch often finishes in a couple of minutes; a large area can take much longer. The window should stay usable. If the bar has not moved for a long time and **Cancel** does not respond, see [If it seems frozen](#if-it-seems-frozen).

---

## Step by step, from a .laz file to a saved map

### 1. Start LasGuide

Leave **Expert mode: Off** for a first map, or turn it **On** if you already know you want to tune vegetation and compare layers.

On first launch, a **How to start?** card offers **Use my own LiDAR files**, **Find LiDAR for an area**, or **Find area on map**. You can also use **Files › Add files…**, **Files › Add folder…**, or **View › Find LiDAR…**.

![The main window on first launch, Expert mode on](images/screens/main-window.png)
*The main window on first launch, with Expert mode on. The How to start card offers three ways in: **Find area on map**, **Use my own LiDAR files** and **Find LiDAR for an area**. OpenStreetMap shows behind it. The step bar is **Select area**, **Extract map data**, **LiDAR analysis** and **Build map file**.*

The first run on a new computer also downloads the map engine (pullauta). That needs internet once.

**How long:** opening the app is immediate. The first-run engine download depends on your network.

### 2. Get LiDAR

You need one or more `.laz` or `.las` tiles, preferably with ground points (class 2). Your original files are never changed. LasGuide works on links or copies.

**If you already have files:** **Files › Add files…** or **Files › Add folder…**. The map moves to your tiles. Tick **Use** on the files you want. If a tile appears in the ocean or the wrong place, the file header may have the wrong coordinate system — see [File info and CRS](File-Info-and-CRS) and [US State Plane data](US-State-Plane-Data).

**If you need to download files:** **View › Find LiDAR…** (or **① Find LiDAR** in Basic, or **① Select area** plus the finder in Expert) opens a three-step finder beside the map:

| Step | What you do | Main button | Grey means |
|---|---|---|---|
| **1 Search or select** | Search a place, **Draw area** (click, then drag a box on the map), type corners, or tick **Show parks** and pick a park. Optional: **Add a buffer around the area**. | **Continue to choose your data** | No area yet. Also grey while a search runs |
| **2 Choose your data** | Pick a dataset. The ★ one is already picked. Tick the tiles you want. | **Download the files** | No dataset chosen, no tile ticked, or this set has no direct download |
| **3 Download** | Wait. Each tile shows speed and time left. | **Cancel** (finished tiles are kept) | — |

If something goes wrong: **Retry the search** or **Retry the download**. **‹ Back** keeps your area. **‹ Change area** returns to step 1. **Close** closes the finder; finished files are kept.

**How long:** a search is usually seconds to a minute. The download depends on the catalogue and how many tiles you ticked — watch the per-tile time left. More: [Finding LiDAR](Finding-LiDAR).

**While it runs:** do not close the finder and start another search on the same area. **Cancel** is fine.

### 3. Choose the area, map type and crop

**Map type** starts at **Forest 1:7500 (ISOM)** (5 m contours). Other choices: Forest 1:10000 and 1:15000, and Sprint 1:3000, 1:4000 and 1:5000 (ISSprOM, 2.5 m contours). This sets the contour interval and the symbol size. **Symbol set** is **Automatic** until you pick one (ISOM 2017-2 for forest scales, ISSprOM 2019-2 for sprint).

In Expert mode, **① Select area** lets you drag a box or a polygon. **Crop** on the map toolbar cuts the run to that area. Crop does not happen until you turn it on. A 1 km test patch in the middle of a large area is a good first run — the app can show a typical time for that patch.

**Output:** is filled in when you add files. A new project gets its own folder named from the area, with no date (for example `devils-lake`; `devils-lake_2` if that name is taken). If the folder already exists, Save asks **Continue in devils-lake**, **New folder** or **Cancel**. Map files sit at the top of that folder; LiDAR, working files and logs go in `las/`, `work/` and `logs/` beside them. A rerun of the same files and crop reuses the folder and skips outputs that are still valid. Opening an older project leaves its files where they are. More: [Project files and folders](Project-Files-and-Folders).

### 4. Extract map data (optional)

**② Extract map data** downloads roads, paths, buildings and water for this area from OpenStreetMap. It needs internet. You can **Skip this step**; the map is still made, without those features. **Files › Work offline** skips the download. Buildings on the saved map come from OpenStreetMap, not from the LiDAR.

Press this **before** **③ LiDAR analysis** if you want those features in the map. The download is kept, so a later run of the same area should not have to fetch it again.

**How long:** usually under a minute for a typical club-map area; longer if the area is large or the network is slow.

**While it runs:** wait for it to finish. If it fails, you can skip it and still make the map, or use **Run Extract map data again**.

### 5. LiDAR analysis (and, in Basic, Make map)

This is the main processing step. It prepares the files and builds the first orienteering map picture. Compare later calls the saved vegetation picture **Before**.

- In **Beginner** and **Expert**, the map is finished with the default settings. The tuning suite opens only if you choose **Open tuning suite**, or **Back to tune** in the preview.
- **Make map** (or **④ Build map file**, which is the same action) shows a preview of the map file, with **Save**, **Back to tune**, **Preview again** and **Cancel**. The map file is kept when you press **Save**.

![A run in progress, Expert mode on](images/screens/run-progress.png)
*A run in progress, with Expert mode on: **③ LiDAR analysis** is the current step, and the status bar reads **Pre-processing…**. The tile outline is on the OpenStreetMap basemap. Tune is closed.*

The app shows a rough time estimate before you start (and updates it during the run). The first estimates on a new PC can be rough; they get closer after a few runs on your computer.

**How long, roughly:**

- A **1 km test patch** is often a few minutes in Basic.
- On an 8-core test computer, a **10 × 10 km** area took about **8 minutes**. Your time depends on your cores, memory and the density of the LiDAR.
- LasGuide asks first before areas over **20 × 20 km**, or runs estimated at over about **1 hour**. It splits large areas into about 2 × 2 km blocks and merges them at the end.
- A rerun of the same files and crop is often much quicker, because still-valid files are reused.

**While it runs:** watch the progress strip and the Run progress chips (Info, Reproject, Merge, Crop, Hillshade, Map). **Cancel** stops the run; finished tiles are kept. Do not start **Generate DEM** or **Make map** again until this step has finished. If you cancelled, the status says to press **③ LiDAR analysis** to start again and finish the rest.

To tune the layers, choose **Open tuning suite**. The next sections describe it.

### 6. Generate the DEM, then the analysis pictures (Expert)

The **Layers ▾** picker appears at the top of the right panel once **④ Build map file** is the current step. In a short window it sits in the panel header. The **Analysis** menu has the same tools.

Run **Generate DEM** first. The other CREATE tools stay grey until they have that elevation grid, with the tip **Needs a DEM. Run Generate DEM first**. **Generate DEM** is built in; it does not need WhiteboxTools. In a project folder, the DEM, hillshade and (if you asked for it) slope picture are written under `work/dem` and `work/hillshade`.

Opening a project **adopts the DEM already in the folder**, so Vegetation can run from that elevation grid and your LiDAR without making contours from the DEM again.

Then run only the pictures you want:

| Tool | What it is for | Notes |
|---|---|---|
| **Generate DEM** | The bare-ground height grid every other layer is made from | Do this first. |
| **Hillshade** | Trails, paths, small knolls, ditches and earthbanks, as light and shadow | From the DEM. Also a template tick for the map file. |
| **Vegetation** | How thick the forest is: runnability, and which way runners will flow | Needs the DEM, and your LiDAR files to compute. **Does not need Contours.** The button stays grey only until a DEM is ready (the tip is **Needs a DEM. Run Generate DEM first**). If LiDAR files are missing, the button is available, but the update fails with **Couldn't update: add a LiDAR file first** and **Add a LiDAR file…**. Press **Vegetation** on its own. |
| **Slope** | Steepness in colour. Steep bands point to cliffs, bank edges and gully sides | From the DEM. |
| **Depressions** | Pits, gullies, ditches and hollows | From the DEM. |
| **Contours** | Contour lines from the DEM, as a separate analysis layer | **Optional.** This is the only CREATE tool that needs **WhiteboxTools**. It is *not* a required step before Vegetation. If the app says **Whitebox not found**, use **Set up** in the **Advanced ▾** tools menu or **Files › Settings…**. |

**Vegetation does not need another contours-from-DEM pass.** If you already have the DEM, press **Vegetation** and wait for that picture to finish. You do not have to run **Contours** first, and you do not have to run **Contours** again after you change a vegetation setting. The Vegetation picture itself still draws brown guide contours (and blue streams) from the same DEM as part of its own render. That is not the CREATE **Contours** tool.

Each tool can be cancelled. Run a tool again only if you want to replace its own picture. The map file, your LiDAR, and the other analysis pictures stay.

**How long, roughly:** **Generate DEM** is often tens of seconds to a few minutes, depending on the area. **Hillshade**, **Slope** and **Depressions** are usually shorter once the DEM exists. **Vegetation** on a whole area of several kilometres uses a coarser grid so it finishes in seconds rather than freezing the app; a small area is typically a few seconds. Moving a vegetation or stream marker after that redraws from data already in memory, in a fraction of a second. **Contours** (Whitebox) can take longer. Watch the progress strip for the real figure.

**While it runs:** wait for the bar to reach 100 % and for **Updating…** to clear. If you click another analysis tool in the meantime, it may be queued (**Queued (1)** in the status). That is all right, but it is easier to wait and click once.

### 7. Tune the layers

The **Layers** pane on the right is where you adjust the map. **Vegetation** and **Water** stay open at the top in Expert mode (in Basic the water heading is **Streams**). Everything else — slope, depressions, terrain, contours, cliffs, buildings, templates and so on — sits under one **More layers** heading. The project remembers whether that heading is open.

![The Tune pane after LiDAR analysis, with Compare open](images/screens/tune-pane.png)
*The Tune pane after LiDAR analysis, with Compare open. Vegetation stays pinned: **Default**, **More runnable** and **Less runnable**, the density bar, **Green opacity**, and **Save for Make map** / **Revert**. The left pane is **Before**, drawn on the OpenStreetMap basemap; the right pane is **Vegetation**, the same picture with the vegetation greens. The status line says to tune the layers, then press Make map.*

**Undo**, **Redo** and **Export as template** sit in a bar pinned at the top, above the scroll, with the state line (**Updating…** / **Saved for Make map** / **Saved to map ✓**).

In Basic (Expert mode off), Tune keeps two controls in each place: **forest density** and **open land**, the two stream sliders, **cliff angle**, and **marsh**. **Minimum stream length**, **Smallest lake or pond**, **Canopy cover**, **Isolated trees** and **Fight** are Expert settings. Basic shows the class name without the ISOM code (the code is in the tooltip); Expert puts the code back in the line.

In a narrow window (about 1024 px wide with Compare open) the Tune pane is only about 200 px wide, and it keeps its buttons and labels whole: side-by-side buttons (**Run again**, **Use this step**, **Change area**, **Fill from data**) stack when they do not fit, "100 %" keeps its width, **Done – shown on map** wraps, long labels (contour position, building source) wrap, and **Undo** / **Redo** turn to smaller arrows so **Export** fits. The header reads **Vegetation**; the full name, **Tune vegetation**, is a tooltip. The Default / More runnable / Less runnable buttons and the legend are still tight at that width. Switching Tune tools clears the panel, so one tool's text does not stay under another's.

#### Vegetation cuts

These are the limits that matter. They are the coloured handles on the bars.

- **Forest density: drag the three cuts** — Runnable forest (405), Slow running (406), Walk (408) and Fight (410), default 30 / 60 / 85. A fixed legend above the bar always shows the four words with the ISOM code underneath in grey. When the panel is too narrow for four columns, the legend switches to two rows of two so every word stays whole. Fight reaches the `.omap` only when **Add Fight / no-go as ISOM 411 on the map** is on.
- **Green opacity** (default 70 %) — sets how strongly the greens cover the map. Dragging a cut or the opacity redraws the map at once.
- **Canopy cover: drag the marker where forest starts** — the limit between open ground and forest. Hover it for the same kind of tip. This marker also drives the open-land edge written into the saved map.

Optional ticks: **Rough open land with scattered trees (404)** (saved: 404 on rough open land, 402 only on open land); in Expert, **Add Fight / no-go as ISOM 411 on the map** (off by default; saved when ticked). **Boulder detection** is live and off to start. In Expert, **Isolated trees** is live and off to start: when it is on, lone trees are drawn as 417 on the preview and written into the map file. **Form line position**, **Extra contours** and roofs from LiDAR are grey, with the tip **Coming in a later version** — they do not change the map yet.

**Streams** (under the **Water** heading in Expert) sets how much land must drain to a point before a stream is drawn. Higher draws fewer streams.

A drag previews the change in **Compare**. That preview is **not** the saved map file. Press **Save for Make map** (see below) to keep the settings for the next **Make map**. The map file itself changes only when you press **Make map**.

Which controls reach the saved `.omap`:

| Control | On **Make map** |
|---|---|
| **Forest density** (three cuts, default 30 / 60 / 85: Runnable forest 405, Slow running 406, Walk 408 and Fight 410) | **Saved.** Changes the vegetation the map program draws, and the darker vegetation bands in the `.omap`. Fight reaches the `.omap` only when **Add Fight / no-go as ISOM 411 on the map** is on. |
| **Canopy cover** (the marker where forest starts) | **Saved.** The marker you drag also drives the open-land edge the map program uses. |
| **Streams**, cliff angle, marsh, knolls, form lines, templates | **Saved.** |
| **Add Fight / no-go as ISOM 411 on the map** | **Saved** when ticked. |
| **Rough open land with scattered trees (404)** | **Saved.** 404 on rough open land (403); 402 only on open land (401). |
| **Boulder detection** | **Saved** when on. Off to start. Sensitivity 50. Small boulders from 0.8 m. Written as 204 and 205. |
| **Isolated trees** (Expert) | **Saved** when on. Off to start. Lone trees are drawn as 417 on the preview and written into the map file. |
| **Form line position**, **Extra contours**, roofs from LiDAR | **Coming in a later version.** Grey; they do not change the map yet. |

#### Save for Make map and Revert

**Save for Make map** and **Revert** sit in the Tune bar on the right. Vegetation stays pinned at the top of that pane.

- **Save for Make map** keeps what the bars show now. Compare redraws the changed side. The Layers bar then says **Saved for Make map**. This still does not rewrite the `.omap` — press **Make map** when you are ready to save.
- **Revert** restores the sliders from when Tune was opened, or from the last **Save for Make map**, and refreshes the Forest density and Canopy cover markers, related thresholds (including Streams), and the map preview (including Compare). If there is nothing to go back to, the status says **Nothing to revert**.

The density markers set the three **Forest density** cuts (Runnable forest 405, Slow running 406, Walk 408 and Fight 410) and leave the **Canopy cover** marker alone. Drag the Canopy cover marker to set where forest starts. **Green opacity** (default 70 %) sets how strongly the greens cover the map. The map's Overlay opacity does not fade them a second time. The live greens update while you drag.

After **Save for Make map**, you can keep tuning, or go to Compare and then **Make map**.

### 8. Read Compare

**Compare ◧** (under ANALYSE, or from the Analysis menu) splits the map in two, inside the main window. It is the best way to see what a setting change did.

![Compare open after a LiDAR analysis](images/screens/compare-view.png)
*Compare open after a LiDAR analysis, with **Linked** and **Exit Compare**. The Layers pane on the right is closed, so only the Compare split is shown. The left pane is **Before**, drawn on the OpenStreetMap basemap; the right pane, set to **Vegetation**, adds the vegetation greens.*

Each pane has a dropdown that names the layer it shows:

- When vegetation is ready, the **left** pane starts as **Before** (the saved vegetation picture) and the **right** pane as **Your changes** (the current greens). The source file name is a hover tip. An older saved run says "Run Vegetation again to see Tune changes on the map" until you run Vegetation.
- Those names are the dropdown values.

Each side’s dropdown lists the layers that already exist. Typical names are **Before**, **Your changes**, **Vegetation**, **Map**, **Hillshade**, **Slope**, **Depressions**, **DEM** and **Contours**. Hover a picker for a one-line reminder of what that layer helps you find. You can still put, for example, Hillshade on one side and Vegetation on the other. If a chosen layer has no picture yet, the pane says it isn’t made yet and which button to press, instead of a blank tile grid. A Vegetation picture that only covers one tile is not used as the whole-area layer on a multi-tile map.

Other Compare controls, on the shared row above both panes:

- **Show:** — a row of checkboxes: **Hillshade**, **Vegetation**, **Slope**, **Water**, **Streams** and **Cliffs**. A ticked box is on. A click redraws the picture at once from the layers LasGuide already has, with no new analysis. In linked Compare a checkbox changes both panes; unlinked, it changes the right pane. The checkboxes only change what you see, never the map file, and they are saved with the project. A checkbox with nothing to show is greyed, and its tip says why; click it and LasGuide offers to run the analysis that makes it (**Generate DEM**, **Vegetation** or **Slope**). Beside them the **Basemap** picker (**None** or **OpenStreetMap**) replaces the old **No basemap** button.

- **Linked** — both sides pan and zoom together. Click it to move them separately (**Not linked**).
- **⇄** — swaps the two sides: the pictures, captions and dropdowns go together, so each pane still matches its dropdown.
- **✕ Exit Compare** (or **Esc**, or **View › Close Compare**) leaves Compare. Esc does not close it while you are in the middle of drawing a box or a polygon.
- Tune is the pane beside the maps.

At a narrow window (about 1024 px), the zoom +/− controls, **Linked**, swap and **Exit Compare** stay off the maps. You can drag the small handle on the divider to resize the split.

After you reopen a project, each pane shows the layer its dropdown names — not a leftover picture from last time. If a side has nothing to show yet, it may say **Press Generate DEM to fill this side.**

### 9. Save the map

When you are happy with the layers, press the blue **Make map** button (or **④ Build map file**). **Make map** shows a preview of the map file, with **Save**, **Back to tune**, **Preview again** and **Cancel**. **Save** writes the map file into the project folder: the `.omap`, and the `.ocd` unless you turned **Also save .ocd (OCAD)** off. The ticked templates (hillshade, map image, 0.2 m contours, field check notes) go in as georeferenced pictures beside it. **Keep those pictures next to the map file**, or the templates will not open in the right place.

In Expert mode you can change the template ticks under **More layers**. In Basic the four defaults are always used.

**How long:** often shorter than the first LiDAR analysis, because the run’s files are already there. Wait for the progress strip to clear, and for the Layers bar to say **Saved to map ✓**.

If the save fails, the **Saving the .omap…** status is cleared and the window should not look frozen. The progress strip and the locked controls are cleared. Check **Help › Open logs folder**, then try **Make map** again. A map with nothing on it is not saved: tick **Keep working files after a run**, then **Files › Rerun all steps**.

### 10. Open the result

- **Output files** turns blue and opens the finished files. The ▾ menu offers **Results folder** and **Logs folder**.
- **Declination…** turns blue once a `.omap` exists. It shows how to turn the map to magnetic north in OpenOrienteering Mapper.
- Open the `.omap` in OpenOrienteering Mapper. If you open the `.ocd` in OCAD and the Symbol Box looks empty, that is expected — use **Map → Symbol Set Conversion** with your ISOM 2017 set. → [OCAD symbols](OCAD‐symbols)
- Then check the map in the field. LasGuide does not replace field checking: LiDAR cannot tell you how runnable a patch feels, or whether a feature is prominent enough to map.

**Files › Save project…** writes a small `.lgd` file so you can come back to the same area, files and settings. **Files › Open project…** (or **Files › Open recent**) restores them, including a finished LiDAR analysis when the run is still valid, so **Make map** is ready again. The DEM already in the folder is adopted, so you can press **Vegetation** without making contours from the DEM again.

---

## If it seems frozen

Most of the time the app is still working. Check these, in order:

1. **Look at the progress strip and the Layers state line.** If they are moving, or if Compare shows **Updating…** over the last picture, wait. Large areas take time. Vegetation on several kilometres should still finish in seconds, not minutes; LiDAR analysis and **Make map** can take many minutes.
2. **Do not click the same blue button again.** Extra clicks queue work or open the “job is running” message.
3. **Press Cancel** on the bottom bar. Finished tiles are kept. Then run the step again.
4. If a dialog says **Wait for the current job to finish (or cancel it) first**, choose **Keep waiting**, or **Cancel the job** if you want to stop.
5. If a tune failed, the Layers bar says **Couldn't update** with **Run again** or **Add a LiDAR file…**. Use that button, rather than starting a different tool.
6. **✕ Exit Compare** (or Esc) if the split view is in the way. Your settings stay.
7. **Revert**, then **Save for Make map**, if a slider change left Compare looking wrong.
8. Reopen the project with **Files › Open project…** or **Open recent**. A finished LiDAR analysis is remembered when the run is still valid, and the DEM in the folder is adopted.
9. If the window does not respond to **Cancel** and the bar has not moved for a long time, use **Help › Open logs folder** and **Help › Report a problem…**. **Help › Copy diagnostics** is the most useful thing to include. Force-quit only as a last resort; reopen the project afterwards rather than starting a new folder for the same files.

These should not lock the window:

- Extract map data stays responsive while it reads cached points.
- Vegetation on a large area uses a coarser grid so the app stays responsive.
- The progress strip clears, and the **Updating…** overlay clears, when a step finishes.
- A failed `.omap` save clears the **Saving the .omap…** status, the bar and the locked controls.

---

## Common pitfalls

| Problem | What to do |
|---|---|
| A button is grey | Hover it. The tip says what is missing (no area, no files, no DEM yet, LiDAR analysis not finished, and so on). |
| **Continue to choose your data** is grey | Set an area first: **Draw area**, search a place, or pick a park. |
| **Vegetation** (or Slope, Depressions, Hillshade, Contours) is grey | Run **Generate DEM** first, or reopen the project so the DEM already in the folder is adopted. Vegetation does **not** need **Contours**. |
| Vegetation looks like contours, or Compare shows the wrong picture | After a restore, each pane should match its dropdown. Exit Compare and open it again, or pick the layer once more from the dropdown. The left pane is **Before** and the right is **Your changes**. |
| I ran **Contours** because I thought vegetation needed it | You can skip that. **Contours** is an optional Whitebox layer. Press **Vegetation** on its own after the DEM is ready. |
| The Tune Vegetation slider seemed to move the forest edge | It moves only the two **Forest density** markers. Drag the **Canopy cover** marker in Layers to set where forest starts. |
| **Revert** did nothing | It should restore the previous settings and redraw. If you have not pressed **Save for Make map** yet and you have not moved the sliders since Tune opened, there may be nothing to revert (**Nothing to revert**). |
| The progress strip stays up, or **Updating…** stays up | Wait a moment. The strip and the badge should clear when the picture is ready. If they stay stuck, **Cancel**, then run the step again. |
| **Make map** looked frozen on **Saving the .omap…** | A failed save clears that status, the progress strip and the locked controls. Check the log, then try **Make map** again. |
| **Extract map data** fails | It needs internet. Skip it, or retry. **Files › Check data sources…** shows which services this computer can reach. |
| A tile appears in the ocean, or the map is far too big | Wrong CRS, or feet mapped as metres. Use the **CRS check** offer, or keep **Reproject to UTM before processing** on (Basic does this for you). → [US State Plane data](US-State-Plane-Data) |
| **Declination…** or **Output files** is grey | Save the map first (**Make map** / **④ Build map file**). |
| **Contours** will not run | It needs WhiteboxTools. Use **Set up** if the app says **Whitebox not found**. This does not block Vegetation. |
| The `.ocd` Symbol Box looks empty in OCAD | Expected. **Map → Symbol Set Conversion** with your ISOM 2017 set. → [OCAD symbols](OCAD‐symbols) |
| Windows SmartScreen or “unidentified developer” on a Mac | The builds are not code-signed. Windows: **More info → Run anyway**. Mac: right-click → **Open**. → [Installation](Installation) |
| “The app closed unexpectedly last time.” | **Copy diagnostics** and **Open log**, then **Help › Report a problem…**. |

---

## FAQ

### What is the right order, in one list?

Get LiDAR → (optional) Extract map data → LiDAR analysis → **Make map** → preview → **Save**. To tune first, choose **Open tuning suite**: Generate DEM, then Vegetation and any other pictures you want → tune with the markers, **Save for Make map** or **Revert**, and **Compare** → **Make map** → open the files. You never need to run **Contours** just to get vegetation.

### Do I have to use Expert mode?

No. Basic (Expert mode: Off) takes you from files to a saved map with the default templates. Turn Expert on when you want to inspect hillshade, tune vegetation, or compare the original map with your changes.

### Does Expert mode stop after LiDAR analysis?

No. The map is finished with the default settings in Beginner and Expert. To look at the layers and tune them, choose **Open tuning suite**, or **Back to tune** in the preview. The map file is kept when you press **Save** in the preview.

### What is “Before”?

The saved vegetation picture, before the greens of the settings you are looking at now. Compare opens with **Before** on the left and **Your changes** on the right, including after you reopen a project. The source file name is a hover tip.

### Can I compare two layers that are not the original and the changed map?

Yes. Use each pane’s dropdown (Hillshade, Vegetation, Slope, and the other layer names). The dropdown names follow the panes if you swap.

### I already made contours in LiDAR analysis. Why is there a Contours button?

**③ LiDAR analysis** builds the orienteering map, including its contours. The CREATE tool **Contours** is a separate optional layer drawn from the DEM with WhiteboxTools. It is useful for checking the ground model. It is not a step you must repeat to generate vegetation.

### I moved a vegetation marker. Has my map file changed?

Not yet. The preview and Compare update, and after **Save for Make map** the settings are kept for the next **Make map**. The `.omap` changes only when you press **Make map**. The Layers bar says **Saved for Make map** until then, and **Saved to map ✓** afterwards.

### How long will this take?

Look at the estimate in the app before you press the blue button. As a rough guide: a 1 km test patch is often a few minutes; a 10 × 10 km area took about 8 minutes on an 8-core test computer; vegetation on an area already in memory updates in a fraction of a second. The first run on a new PC also downloads the map engine.

### The window feels stuck. Should I quit?

Usually no. See [If it seems frozen](#if-it-seems-frozen). Prefer **Cancel**, then retry, over force-quitting.

### Does LasGuide change my original .laz files?

No. It works on links or copies, and writes new files into the project folder.

### Where are the logs?

**Help › Open logs folder** (also in **Help › About LasGuide**). The file is `lasguide.log` in your per-user data folder (Windows: `%LOCALAPPDATA%\LasGuide\logs`).

### Does this replace field checking?

No. LasGuide gets you a base map faster. Walk the area before you publish a map.

### I want a short version of this page

See the [Help Guide](Help-Guide). Hover any button in the app for a one-line tip.

---

## See also

[Help Guide](Help-Guide) · [Getting started](Getting-Started) · [Basic mode](Simple-Mode) · [Expert mode](Advanced-Mode) · [Finding LiDAR](Finding-LiDAR) · [Analysis Suite](Analysis-Suite) · [Layers](Layers) · [Vegetation analysis](Vegetation-analysis) · [Hillshade](Hillshade) · [DEM generation](DEM-Generation) · [DEMs and pullauta](DEMs-and-pullauta) · [Map generation](Map-Generation) · [Project files and folders](Project-Files-and-Folders) · [Export to OOM](Export-to-OOM) · [OCAD symbols](OCAD‐symbols) · [Menus](Menus) · [FAQ](FAQ)
