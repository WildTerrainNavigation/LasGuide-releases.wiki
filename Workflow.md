# The workflow: from LiDAR to a saved map

How a map is made in LasGuide, in the right order, and what to wait for so the app stays responsive. LasGuide is **free** for non-commercial use. Site: [lasguide.app](https://lasguide.app).

These pages describe LasGuide **1.6.2**. Hover over any button in the app for a short tip. A grey button's tip says what is missing.

**What's new in 1.6.2.** The Tune vegetation legend is fixed to four columns, with two rows of two on a narrow panel so every word stays whole. Before an `.omap` is saved, a preview shows a **Save to:** line with the folder and file name, and has bigger **Save** and **Cancel** buttons at the top. The live greens now update while you drag the Tune sliders. Compare uses the names **Original** and **Your changes**. In Expert mode, **Start** prepares the LiDAR and then pauses so you can tune the layers; the right panel becomes **Tune**, and **Make map** starts the map program the first time, then writes the map file. With Expert mode off, **Start** is still one click.

A shorter reminder of the same path is the [Help Guide](Help-Guide). This page is the thorough walkthrough: the order of the steps, how long they usually take, how to use **Tune**, **Update**, **Revert** and **Compare**, and what to do if something seems stuck. The step detail below was first written for 1.6.1 and checked against 1.6.2; Compare shows **Original** and **Your changes**.

## Overview

1. **Get LiDAR** — download it with **Find LiDAR**, or add your own `.laz` / `.las` files.
2. **Extract map data** (optional) — roads, paths, buildings and water from OpenStreetMap.
3. **LiDAR analysis** — this prepares the data and builds the first map picture (the untouched pullauta render). In **Basic** mode the map file is saved straight afterwards. In **Expert** mode the run **pauses** so you can check and tune the layers first.
4. In Expert mode: **Generate DEM**, then the analysis pictures you want (**Hillshade**, **Vegetation**, **Slope**, and so on). **Vegetation** runs on its own; you do not need another **Contours** pass first.
5. **Tune** the vegetation and streams, and use **Compare** to see the original map next to your changes.
6. **Make map** / **④ Build map file** — save the `.omap` (and `.ocd`, unless you turned that off).
7. Open the result in OpenOrienteering Mapper or OCAD, and check it in the field.

```mermaid
flowchart TD
    start[Open LasGuide] --> find[1 Get LiDAR: Find LiDAR, or add your own files]
    find --> osm[2 Extract map data: optional, needs internet]
    osm --> lidar[3 LiDAR analysis: prepares the data and the first map picture]
    lidar --> mode{Expert mode?}
    mode -->|Off: Basic| auto[The map file is saved straight away]
    mode -->|On: Expert| pause[Pause: nothing is saved yet]
    pause --> dem[Generate DEM first]
    dem --> tools[Vegetation, Hillshade, Slope, Depressions — Contours is optional]
    tools --> tune[Tune, Update or Revert, and Compare]
    tune --> make[Press Make map]
    make --> saved[Map file saved: .omap and .ocd]
    auto --> saved
    saved --> out[Open the files, then Declination if you want the map turned to magnetic north]
```

The one rule that prevents most frustration: **wait until the current step has finished before you start the next one.** The bottom progress bar fills to the end when a step succeeds, and any **Updating…** badge on Compare goes away when the picture is ready. While those are showing, leave the heavy buttons alone and use **Cancel** only if you want to stop.

## Basic and Expert

The **Expert mode** toggle is at the top of the window. Switch it any time. Your files and area stay.

| | **Basic** (Expert mode: Off) | **Expert** (Expert mode: On) |
|---|---|---|
| Step bar | **Find LiDAR** › **Extract map data** › **Make map** › **Adjust map** › **Output** | **① Select area** › **② Extract map data** › **③ LiDAR analysis** › **④ Build map file**, then **Scale**, the symbol set, **Declination…**, **Map files** |
| After the LiDAR step | Carries on and saves the map file for you | **Stops and waits.** Nothing is saved until you press **Make map** |
| Analysis tools | Hidden. **Analysis ▾** has one item that switches Expert on | Shown: **Generate DEM**, **Hillshade**, **Contours**, **Slope**, **Depressions**, **Vegetation**, **Compare** |
| Templates | The four defaults every time: hillshade, map image, 0.2 m contours, field check notes | You tick which ones go in the map file |
| Good for | A first map, safe defaults | Checking the ground, tuning vegetation, extra layers |

Older wiki pages may still say **Simple** for Basic. They are the same mode: **Expert mode: Off**.

## What the colours mean, and what to wait for

A **green** button is the one thing LasGuide wants you to press next, and it is ready now. A **grey** button is not available yet — hover it and the tip says what is missing. **Blue** means an open action is ready (for example **Map files** after a map exists). There is only one green action at a time.

While a step runs:

- The bottom **progress bar** moves, and a status line names the step (for example **Vegetation: computing… 42 %**, or **Updating Vegetation… 42 %** in the Layers bar). In 1.6.1 the bar **reaches 100 %** when the step finishes successfully — including Generate DEM, merge, hillshade, staging and the `.omap` save. **Cancel** or a failed step clears the bar, the busy status and the locked controls.
- In **Compare**, a small **Updating…** badge sits over the last good picture while a new one is prepared. In 1.6.1 that badge **clears** when the picture is ready, if the render fails, or when a newer picture replaces it. The last picture stays on screen in the meantime — the pane should not go blank.
- In **Layers**, the pinned bar at the top says **Updating…**, then **Saved for Make map** with the time. **Saved to map ✓** (with the file name and time) appears only after **Make map** has rewritten the map file with those settings. A new project says **No analysis yet**. If a tune fails, the bar says **Couldn't update** and offers **Add a LiDAR file…** or **Run again**.

### What not to click while a step is running

- Do not press **Make map**, **③ LiDAR analysis**, **Generate DEM**, **Vegetation**, or another CREATE tool again until the progress bar has filled and **Updating…** has gone. If you do, LasGuide may queue the click, or show **Wait for the current job to finish (or cancel it) first.** Choose **Keep waiting**, or **Cancel the job** if you really want to stop.
- Do not open or start another project, and do not quit, while a job is running. The same “job is running” message appears and offers to cancel.
- You can still pan and zoom the map, and you can press **Cancel** on the bottom bar (or on the analysis activity strip) to stop the current job. Finished tiles and files are kept.
- You can drag a vegetation marker to preview a change, but then **wait for Updating… to clear** before dragging again or pressing **Update**. Rapid clicks while a large area is still rendering are what make the window feel stuck.

When in doubt, wait. A 1 km patch often finishes in a couple of minutes; a large area can take much longer. The window should stay usable. If the bar has not moved for a long time and **Cancel** does not respond, see [If it seems frozen](#if-it-seems-frozen).

---

## Step by step, from a .laz file to a saved map

### 1. Start LasGuide

Leave **Expert mode: Off** for a first map, or turn it **On** if you already know you want to tune vegetation and compare layers.

On first launch, a **How to start?** card offers **Use my own LiDAR files**, **Find LiDAR for an area**, or **Find area on map**. You can also use **Files › Add files…**, **Files › Add folder…**, or **View › Find LiDAR…**.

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

**Output:** is filled in when you add files. From 1.6.0, a new project gets its own folder named from the area and the date (for example `devils-lake_2026-11-29`). Map files sit at the top of that folder; LiDAR, working files and logs go in `las/`, `work/` and `logs/` beside them. A rerun of the same files and crop reuses the folder and skips outputs that are still valid. Opening an older project leaves its files where they are. More: [Project files and folders](Project-Files-and-Folders).

### 4. Extract map data (optional)

**② Extract map data** downloads roads, paths, buildings and water for this area from OpenStreetMap. It needs internet. You can **Skip this step**; the map is still made, without those features. **Files › Work offline** skips the download. Buildings on the saved map come from OpenStreetMap, not from the LiDAR.

Press this **before** **③ LiDAR analysis** if you want those features in the map. The download is kept, so a later run of the same area should not have to fetch it again.

**How long:** usually under a minute for a typical club-map area; longer if the area is large or the network is slow.

**While it runs:** wait for it to finish. If it fails, you can skip it and still make the map, or use **Run Extract map data again**.

### 5. LiDAR analysis (and, in Basic, Make map)

This is the main processing step. It prepares the files and builds the first orienteering map picture — the untouched pullauta render that Compare later calls **Original**.

- In **Basic**, press **Make map**. The run carries on and saves the map file when it finishes.
- In **Expert**, press **③ LiDAR analysis**. When it finishes, LasGuide **stops**. A green **Make map** button is pinned above the Layers pane, with the note *LiDAR analysis is done. Review the layers, then make the map.* Nothing is saved until you press that button (or **④ Build map file**, which is the same action).

The app shows a rough time estimate before you start (and updates it during the run). The first estimates on a new PC can be rough; they get closer after a few runs on your computer.

**How long, roughly:**

- A **1 km test patch** is often a few minutes in Basic.
- On an 8-core test computer, a **10 × 10 km** area took about **8 minutes**. Your time depends on your cores, memory and the density of the LiDAR.
- LasGuide asks first before areas over **20 × 20 km**, or runs estimated at over about **1 hour**. It splits large areas into about 2 × 2 km blocks and merges them at the end.
- A rerun of the same files and crop is often much quicker, because still-valid files are reused.

**While it runs:** watch the progress bar and the Run progress chips (Info, Reproject, Merge, Crop, Hillshade, Map). **Cancel** stops the run; finished tiles are kept. Do not start **Generate DEM** or **Make map** again until this step has finished and the bar is full. If you cancelled, the status says to press **③ LiDAR analysis** to start again and finish the rest.

In Expert mode, this is the pause where the rest of this page earns its keep.

### 6. Generate the DEM, then the analysis pictures (Expert)

The Analysis row appears under the steps once **④ Build map file** is the green step and the window is tall enough. If the row is hidden (a short window), use the **Analysis** menu instead — the tools are the same.

Run **Generate DEM** first. The other CREATE tools stay grey until they have that elevation grid, with the tip **Needs a DEM. Run Generate DEM first**. **Generate DEM** is built in; it does not need WhiteboxTools. In a 1.6.0 (and later) project folder, the DEM and hillshade are written under `work/dem` and `work/hillshade`.

Opening a project **adopts the DEM already in the folder**, so Vegetation can run from that elevation grid and your LiDAR without making contours from the DEM again.

Then run only the pictures you want:

| Tool | What it is for | Notes |
|---|---|---|
| **Generate DEM** | The bare-ground height grid every other layer is made from | Do this first. |
| **Hillshade** | Trails, paths, small knolls, ditches and earthbanks, as light and shadow | From the DEM. Also a template tick for the map file. |
| **Vegetation** | How thick the forest is: runnability, and which way runners will flow | Needs the DEM, and your LiDAR files to compute. **Does not need Contours.** The button stays grey only until a DEM is ready (the tip is **Needs a DEM. Run Generate DEM first**). If LiDAR files are missing, the button is available, but the update fails with **Couldn't update: add a LiDAR file first** and **Add a LiDAR file…**. Press **Vegetation** on its own. |
| **Slope** | Steepness in colour. Steep bands point to cliffs, bank edges and gully sides | From the DEM. |
| **Depressions** | Pits, gullies, ditches and hollows | From the DEM. |
| **Contours** | Contour lines from the DEM, as a separate analysis layer | **Optional.** This is the only CREATE tool that needs **WhiteboxTools**. It is *not* a required step before Vegetation. If the app says **Whitebox not found**, use **Set up** on the analysis row or **Files › Settings…**. |

**Vegetation does not need another contours-from-DEM pass.** If you already have the DEM, press **Vegetation** and wait for that picture to finish. You do not have to run **Contours** first, and you do not have to run **Contours** again after you change a vegetation setting. The Vegetation picture itself still draws brown guide contours (and blue streams) from the same DEM as part of its own render. That is not the CREATE **Contours** tool.

Each tool can be cancelled. Run a tool again only if you want to replace its own picture. The map file, your LiDAR, and the other analysis pictures stay.

**How long, roughly:** **Generate DEM** is often tens of seconds to a few minutes, depending on the area. **Hillshade**, **Slope** and **Depressions** are usually shorter once the DEM exists. **Vegetation** on a whole area of several kilometres uses a coarser grid so it finishes in seconds rather than freezing the app; a small area is typically a few seconds. Moving a vegetation or stream marker after that redraws from data already in memory, in a fraction of a second. **Contours** (Whitebox) can take longer. Watch the progress bar for the real figure.

**While it runs:** wait for the bar to reach 100 % and for **Updating…** to clear. If you click another analysis tool in the meantime, it may be queued (**Queued (1)** in the status). That is all right, but it is easier to wait and click once.

### 7. Tune the layers

The **Layers** pane on the right is where you adjust the map. **Vegetation** and **Water** stay open at the top in Expert mode (in Basic the water heading is **Streams**). Everything else — slope, depressions, terrain, contours, cliffs, buildings, templates and so on — sits under one **More layers** heading. The project remembers whether that heading is open.

![Tune pause and Compare on a real LiDAR map, light theme](images/compare-tune-real-map-1-6-2-light.png#gh-light-mode-only)
![Tune pause and Compare on a real LiDAR map, dark theme](images/compare-tune-real-map-1-6-2-dark.png#gh-dark-mode-only)
*The Tune pause on a real map, in LasGuide 1.6.2 with Expert mode on. After **Start**, LasGuide prepared the LiDAR and paused: the right-hand pane is **Tune** ("LiDAR analysis is done. Tune the layers, then press Make map.") with the green **Make map** button, **Undo**, **Redo**, **Export as template** and the Vegetation presets. Compare opened by itself, with **Vegetation** on the left and **Your changes** on the right. The map is a real LiDAR tile (Big Arm, Montana, 11 MB), not a test fill. The Output folder name is from the test machine. Taken from LasGuide 1.6.2 on a Linux test machine. Shown in the light and the dark theme.*

**Undo**, **Redo** and **Export as template** sit in a bar pinned at the top, above the scroll, with the state line (**Updating…** / **Saved for Make map** / **Saved to map ✓**).

#### Vegetation cuts

These are the limits that matter. They are the coloured handles on the bars, not the older “pink limits” wording.

- **Forest density: drag the three cuts** — Runnable forest (405), Slow running (406), Walk (408) and Fight (410), default 30 / 60 / 85. A fixed legend above the bar always shows the four words with the ISOM code underneath in grey. When the panel is too narrow for four columns, the legend switches to two rows of two so every word stays whole. Fight reaches the `.omap` only when **Add Fight / no-go as ISOM 411 on the map** is on.
- **Green opacity** (default 70 %) — sets how strongly the greens cover the map. Dragging a cut or the opacity redraws the map at once.
- **Canopy cover: drag the marker where forest starts** — the limit between open ground and forest. Hover it for the same kind of tip. This marker also drives the open-land edge written into the saved map.

Optional ticks: **Open land with scattered trees (402)** (preview and Compare only — see below); in Expert, **Add Fight / no-go as ISOM 411 on the map** (off by default; saved when ticked). **Isolated trees**, **Form line position**, **Extra contours**, boulder detection and roofs from LiDAR are grey, with the tip **Coming in a later version** — they do not change the map yet.

**Streams** (under the **Water** heading in Expert) sets how much land must drain to a point before a stream is drawn. Higher draws fewer streams.

A drag previews the change in **Compare**. That preview is **not** the saved map file. Press **Update** (see below) to keep the settings for the next **Make map**. The map file itself changes only when you press **Make map**.

Which controls reach the saved `.omap` in 1.6.2:

| Control | On **Make map** |
|---|---|
| **Forest density** (three cuts, default 30 / 60 / 85: Runnable forest 405, Slow running 406, Walk 408 and Fight 410) | **Saved.** Changes the vegetation the map program draws, and the darker vegetation bands in the `.omap`. Fight reaches the `.omap` only when **Add Fight / no-go as ISOM 411 on the map** is on. |
| **Canopy cover** (the marker where forest starts) | **Saved.** The marker you drag also drives the open-land edge the map program uses. |
| **Streams**, cliff angle, marsh, knolls, form lines, templates | **Saved.** |
| **Add Fight / no-go as ISOM 411 on the map** | **Saved** when ticked. |
| **Open land with scattered trees (402)** | **Preview and Compare only.** Open yellow on the saved map is 403. |
| **Isolated trees**, **Form line position**, **Extra contours**, boulder detection, roofs from LiDAR | **Coming in a later version.** Grey; they do not change the map yet. |

#### The Tune row, Update and Revert

**Vegetation** and **Slope** sliders, with **Update** and **Revert**, sit in a reserved row under the CREATE / ANALYSE tools. They do not cover **Generate DEM**. In a Compare header, **Tune…** shrinks to a gear icon (at both 1024 and 1280 px) so the word is not clipped; click the gear to show the Tune row.

- **Update** keeps what the bars show now. Compare redraws the changed side. The Layers bar then says **Saved for Make map**. This still does not rewrite the `.omap` — press **Make map** when you are ready to save.
- **Revert** restores the sliders from when Tune was opened, or from the last **Update**, and refreshes the Forest density and Canopy cover markers, related thresholds (including Streams), and the map preview (including Compare). If there is nothing to go back to, the status says **Nothing to revert**. This is a 1.6.1 fix; in 1.6.0 Revert could appear to do nothing.

The Tune row’s **Vegetation** slider moves the three **Forest density** cuts (Runnable forest 405, Slow running 406, Walk 408 and Fight 410) and leaves the **Canopy cover** marker alone. Drag the Canopy cover marker in Layers to set where forest starts. A **Green opacity** slider (default 70 %) sets how strongly the greens cover the map; the live greens update while you drag.

After **Update**, you can keep tuning, or go to Compare and then **Make map**.

### 8. Read Compare

**Compare ◧** (under ANALYSE, or from the Analysis menu) splits the map in two, inside the main window. It is the best way to see what a setting change did.

Each pane has a dropdown that names the layer it shows:

- When both exist, including after you reopen a project, the **left** dropdown starts as **Original** — the untouched map as the map engine (pullauta) first made it — and the **right** dropdown starts as **Your changes** — your current settings. The source file name is a hover tip.
- Those names are the dropdown values. They replace the earlier default wording (**Saved** / **Live (your settings)**, and the older list names **Original map** and **Analysis (unsaved)**).

Each side’s dropdown lists the layers that already exist. Typical names are **Original**, **Your changes**, **Vegetation**, **Map**, **Hillshade**, **Slope**, **Depressions**, **DEM**, **Contours**, and **Before last change** (only after a real earlier map). Hover a picker for a one-line reminder of what that layer helps you find. You can still put, for example, Hillshade on one side and Vegetation on the other. If a chosen layer has no picture yet, the pane says it isn’t made yet and which button to press, instead of a blank tile grid. A Vegetation picture that only covers a preview square is not used as the whole-area layer on a multi-tile map.

Other Compare controls, on the shared row above both panes:

- **Linked** — both sides pan and zoom together. Click it to move them separately (**Not linked**).
- **⇄** — swaps the two sides: the pictures, captions and dropdowns go together, so each pane still matches its dropdown. This is a 1.6.1 fix.
- **✕ Exit Compare** (or **Esc**, or **View › Close Compare**) leaves Compare. Esc does not close it while you are in the middle of drawing a box or a polygon.
- **Tune…** (the gear icon in a Compare header) shows the Tune row.

At a narrow window (about 1024 px), the zoom +/− controls, **Linked**, swap and **Exit Compare** stay off the maps. You can drag the small handle on the divider to resize the split.

After you reopen a project, each pane shows the layer its dropdown names — not a leftover picture from last time. If a side has nothing to show yet, it may say **Press Generate DEM to fill this side.**

### 9. Save the map

When you are happy with the layers, press the green **Make map** button (or **④ Build map file**, or **③ Make map** in Basic). This writes the map file into the project folder: the `.omap`, and the `.ocd` unless you turned **Also save .ocd (OCAD)** off. The ticked templates (hillshade, map image, 0.2 m contours, field check notes) go in as georeferenced pictures beside it. **Keep those pictures next to the map file**, or the templates will not open in the right place.

![Preview before save: scale, symbol set, coordinates, size, a picture of the map, and a Save to line](images/save-preview-dialog-light.png)
*Preview before save: the scale, symbol set, coordinates and size of the map, a picture of what will be written, and a **Save to:** line with the folder and file name. **Save** and **Cancel** are large. The folder name shown is from a test run. Taken from LasGuide 1.6.2 on a Linux test machine.*

In Expert mode you can change the template ticks under **More layers**. In Basic the four defaults are always used.

**How long:** often shorter than the first LiDAR analysis, because the run’s files are already there. Wait for the progress bar to fill, and for the Layers bar to say **Saved to map ✓**.

If the save fails, the status is cleared — it no longer stays on **Saving the .omap…** — and the window should not look frozen. The progress bar, the busy status and the locked controls are cleared. Check **Help › Open logs folder**, then try **Make map** again.

### 10. Open the result

- **Map files** (or **⑤ Output**) turns blue and opens the finished files. The ▾ menu offers **Results folder**, **Logs folder** and **Vegetation preview…**.
- **Declination…** turns blue once a `.omap` exists. It shows how to turn the map to magnetic north in OpenOrienteering Mapper.
- Open the `.omap` in OpenOrienteering Mapper. If you open the `.ocd` in OCAD and the Symbol Box looks empty, that is expected — use **Map → Symbol Set Conversion** with your ISOM 2017 set. → [OCAD symbols](OCAD‐symbols)
- Then check the map in the field. LasGuide does not replace field checking: LiDAR cannot tell you how runnable a patch feels, or whether a feature is prominent enough to map.

**Files › Save project…** writes a small `.lgd` file so you can come back to the same area, files and settings. **Files › Open project…** (or **Files › Open recent**) restores them, including a finished LiDAR analysis when the run is still valid, so **Make map** is ready again. The DEM already in the folder is adopted, so you can press **Vegetation** without making contours from the DEM again.

---

## If it seems frozen

Most of the time the app is still working. Check these, in order:

1. **Look at the bottom progress bar and the Layers state line.** If they are moving, or if Compare shows **Updating…** over the last picture, wait. Large areas take time. Vegetation on several kilometres should still finish in seconds, not minutes; LiDAR analysis and **Make map** can take many minutes.
2. **Do not click the same green button again.** Extra clicks queue work or open the “job is running” message.
3. **Press Cancel** on the bottom bar. Finished tiles are kept. Then run the step again.
4. If a dialog says **Wait for the current job to finish (or cancel it) first**, choose **Keep waiting**, or **Cancel the job** if you want to stop.
5. If a tune failed, the Layers bar says **Couldn't update** with **Run again** or **Add a LiDAR file…**. Use that button, rather than starting a different tool.
6. **✕ Exit Compare** (or Esc) if the split view is in the way. Your settings stay.
7. **Revert**, then **Update**, if a slider change left Compare looking wrong.
8. Reopen the project with **Files › Open project…** or **Open recent**. A finished LiDAR analysis from 1.5.9 and later is remembered when the run is still valid, and the DEM in the folder is adopted.
9. If the window does not respond to **Cancel** and the bar has not moved for a long time, use **Help › Open logs folder** and **Help › Report a problem…**. **Help › Copy diagnostics** is the most useful thing to include. Force-quit only as a last resort; reopen the project afterwards rather than starting a new folder for the same files.

Things that used to lock the window, and should not in 1.6.1:

- Extract map data no longer freezes the window while it reads cached points (fixed in 1.5.6).
- Vegetation on a large area no longer tries to render every cell at full detail (fixed in 1.5.9).
- The progress bar should fill to the end, and the **Updating…** overlay should clear, when a step finishes (fixed in 1.6.1).
- A failed `.omap` save no longer leaves the window looking frozen on **Saving the .omap…** (fixed in 1.6.1). The status, the bar and the locked controls are cleared.

---

## Common pitfalls

| Problem | What to do |
|---|---|
| A button is grey | Hover it. The tip says what is missing (no area, no files, no DEM yet, LiDAR analysis not finished, and so on). |
| **Continue to choose your data** is grey | Set an area first: **Draw area**, search a place, or pick a park. |
| **Vegetation** (or Slope, Depressions, Hillshade, Contours) is grey | Run **Generate DEM** first, or reopen the project so the DEM already in the folder is adopted. Vegetation does **not** need **Contours**. |
| Vegetation looks like contours, or Compare shows the wrong picture | In 1.6.1, after a restore, each pane should match its dropdown. Exit Compare and open it again, or pick the layer once more from the dropdown. Check the dropdowns so you know which side is **Original** and which is **Your changes**. |
| I ran **Contours** because I thought vegetation needed it | You can skip that. **Contours** is an optional Whitebox layer. Press **Vegetation** on its own after the DEM is ready. |
| The Tune Vegetation slider seemed to move the forest edge | In 1.6.1 it moves only the two **Forest density** markers. Drag the **Canopy cover** marker in Layers to set where forest starts. |
| **Revert** did nothing | In 1.6.1 it should restore the previous settings and redraw. If you have not pressed **Update** yet and you have not moved the sliders since Tune opened, there may be nothing to revert (**Nothing to revert**). |
| The progress bar stops short of full, or **Updating…** stays up | Wait a moment. In 1.6.1 the bar should fill and the badge should clear when the picture is ready. If they stay stuck, **Cancel**, then run the step again. |
| **Make map** looked frozen on **Saving the .omap…** | In 1.6.1 a failed save clears that status, the progress bar and the locked controls. Check the log, then try **Make map** again. |
| **Extract map data** fails | It needs internet. Skip it, or retry. **Files › Check data sources…** shows which services this computer can reach. |
| A tile appears in the ocean, or the map is far too big | Wrong CRS, or feet mapped as metres. Use the **CRS check** offer, or keep **Reproject to UTM before processing** on (Basic does this for you). → [US State Plane data](US-State-Plane-Data) |
| **Declination…** or **Map files** is grey | Save the map first (**Make map** / **④ Build map file**). |
| **Contours** will not run | It needs WhiteboxTools. Use **Set up** if the app says **Whitebox not found**. This does not block Vegetation. |
| The `.ocd` Symbol Box looks empty in OCAD | Expected. **Map → Symbol Set Conversion** with your ISOM 2017 set. → [OCAD symbols](OCAD‐symbols) |
| Windows SmartScreen or “unidentified developer” on a Mac | The builds are not code-signed. Windows: **More info → Run anyway**. Mac: right-click → **Open**. → [Installation](Installation) |
| “The app closed unexpectedly last time.” | **Copy diagnostics** and **Open log**, then **Help › Report a problem…**. |

---

## FAQ

### What is the right order, in one list?

Get LiDAR → (optional) Extract map data → LiDAR analysis → in Expert, Generate DEM, then Vegetation and any other pictures you want → tune with the markers, **Update** or **Revert**, and **Compare** → **Make map** → open the files. You never need to run **Contours** just to get vegetation.

### Do I have to use Expert mode?

No. Basic (Expert mode: Off) takes you from files to a saved map with the default templates. Turn Expert on when you want to inspect hillshade, tune vegetation, or compare the original map with your changes.

### Why does Expert mode stop after LiDAR analysis?

So you can look at the layers and tune them before anything is saved. The green **Make map** button stays pinned above Layers until you press it. Basic does not pause.

### What is “Original”?

The first map picture, as the map engine (pullauta) made it, before you changed vegetation, streams or other settings. When both pictures exist, Compare opens with **Original** on the left and **Your changes** on the right, including after you reopen a project, so you always have a fair baseline. Those names are the dropdowns on each pane, and the source file name is a hover tip.

### Can I compare two layers that are not the original and the changed map?

Yes. Use each pane’s dropdown (Hillshade, Vegetation, Slope, and the other layer names). The dropdown names follow the panes if you swap.

### I already made contours in LiDAR analysis. Why is there a Contours button?

**③ LiDAR analysis** builds the orienteering map, including its contours. The CREATE tool **Contours** is a separate optional layer drawn from the DEM with WhiteboxTools. It is useful for checking the ground model. It is not a step you must repeat to generate vegetation.

### I moved a vegetation marker. Has my map file changed?

Not yet. The preview and Compare update, and after **Update** the settings are kept for the next **Make map**. The `.omap` changes only when you press **Make map**. The Layers bar says **Saved for Make map** until then, and **Saved to map ✓** afterwards.

### How long will this take?

Look at the estimate in the app before you press the green button. As a rough guide: a 1 km test patch is often a few minutes; a 10 × 10 km area took about 8 minutes on an 8-core test computer; vegetation on an area already in memory updates in a fraction of a second. The first run on a new PC also downloads the map engine.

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
