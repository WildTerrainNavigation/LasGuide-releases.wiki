# Help Guide

A short reminder of the workflow. LasGuide is free for non-commercial use. Site: [lasguide.app](https://lasguide.app). Hover any button in the app for a short tip; a grey button's tip says what is missing. Full walkthrough: [The workflow](Workflow).

The Tune vegetation legend is four columns, or two rows of two on a narrow panel. The live greens update while you drag the Tune markers. Compare opens on **Before** and **Your changes**. Before an `.omap` is saved, a preview shows a **Save to:** line and has large **Save** and **Cancel** buttons. The Help menu item is **Help Guide**.

## The four steps (Expert mode: On)

```mermaid
flowchart LR
    find[Find LiDAR] --> extract[Extract map data]
    extract --> lidar[LiDAR analysis]
    lidar --> mode{Expert mode?}
    mode -->|Off: Basic| build[Build map file]
    mode -->|On: Expert| pause[Pause: Generate DEM, then Vegetation and other pictures]
    pause --> tune[Tune, Update or Revert, and Compare]
    tune --> build
    build --> field[Field check]
    field --> oom[Open in Mapper or OCAD]
```

| Step | What it does |
|---|---|
| **① Select area** | Drag a box (or a polygon) on the map. LasGuide brings in every 2×2 km tile the box touches. |
| **② Extract map data** | Optional. Downloads roads, paths, buildings and water from OpenStreetMap. Needs internet. You can skip it. |
| **③ LiDAR analysis** | Prepares the data and the first map picture (the untouched pullauta render). In Expert mode the run **pauses** here. In Basic it carries on and saves the map file. |
| **④ Build map file** | Saves the map (`.omap`, and `.ocd` unless you turned that off). Same action as the green **Make map** button after the pause. |

Then check the map in the field, and finish it in OpenOrienteering Mapper or OCAD.

In **Basic** (Expert mode: Off) the step names are **Find LiDAR**, **Extract map data**, **Make map**, **Adjust map** and **Output**. Older pages may still say **Simple** for Basic.

## The right order after LiDAR analysis (Expert)

1. **Generate DEM** first. The other tools stay grey until they have that elevation grid (**Needs a DEM. Run Generate DEM first**). The one green button reads **Generate DEM** until a DEM exists, then **Make map**.
2. Press **Vegetation** on its own when you want the vegetation picture. **You do not need to run Contours first**, and you do not need to run Contours again after a restore or a vegetation change. Opening a project adopts the DEM already in the folder. Each tool opens its own panel. **All layers** brings the overview back.
3. Tune in the right-hand pane. Vegetation stays pinned (presets, density bar, area line, **Green opacity**). **Update** and **Revert** sit in the Tune bar.
4. Use **Compare** to see **Before** next to **Your changes**.
5. Press **Make map** when you are ready. The progress strip in the status bar names the step. The Layers bar says **Saved to map ✓** only after the map file is written.

![Preview before save: scale, symbol set, coordinates, size, a picture of the map, and a Save to line](images/save-preview-dialog-light.png)
*Preview before save: the scale, symbol set, coordinates and size of the map, a picture of what will be written, and a **Save to:** line with the folder and file name. **Save** and **Cancel** are large. The folder name shown is from a test run.*

The Vegetation picture itself still draws brown guide contours as part of its own render. That is not the CREATE **Contours** tool (the optional Whitebox layer).

## Tune, Update and Revert

![Tune pause and Compare on a real LiDAR map, light theme](images/compare-tune-real-map-1-6-2-light.png#gh-light-mode-only)
![Tune pause and Compare on a real LiDAR map, dark theme](images/compare-tune-real-map-1-6-2-dark.png#gh-dark-mode-only)
*The Tune pause on a real map, with Expert mode on. After **Start**, the right-hand pane is **Tune** ("LiDAR analysis is done. Tune the layers, then press Make map.") with **Undo**, **Redo**, **Export as template** and the Vegetation presets. Compare is open. The map is a real LiDAR tile (Big Arm, Montana, 11 MB), not a test fill. The Output folder name is from the test machine. The picture labels the left pane by the layer; Compare opens on **Before** and **Your changes**. The one green button is **Make map** only after a DEM exists. Shown in the light and the dark theme.*

![The older Tune row](images/tune-row-compare-1-6-2.png)
*The picture shows the older Tune row, with **Vegetation** and **Slope** sliders under the tools. Those controls are now in the Tune pane: Vegetation stays pinned at the top, and **Update** and **Revert** sit in the Tune bar. The hint **Whitebox not found – Set up** means the optional WhiteboxTools add-on is not installed; **Set up** is under Files › Settings… › Tools.*

- Tune is one panel on the right. There is no second slider row above the map.
- **Update** keeps the current values for the next **Make map**. It does not rewrite the `.omap`.
- **Revert** restores the values from when Tune was opened, or from the last Update, and refreshes the markers and the preview. If there is nothing to go back to, the status says **Nothing to revert**.
- The density markers set Runnable forest (405), Slow running (406), Walk (408) and Fight (410), default **30 / 60 / 85**. A fixed legend above the bar always shows the four words with the ISOM code underneath in grey; on a narrow panel it uses two rows of two so every word stays whole. **Green opacity** (default **70 %**) sets how strongly the greens cover the map. Drag the **Canopy cover** marker to set where forest starts. Fight reaches the `.omap` only when **Add Fight / no-go as ISOM 411 on the map** is on.

## Compare

When vegetation is ready, Compare opens with **Before** on the left (the saved vegetation picture) and **Your changes** on the right (the same picture with the greens of the current settings).

![Compare, with the older left-pane name](images/compare-original-your-changes-light.png)
*The picture shows the older Compare names: **Original** on the left and **Your changes** on the right, with **Linked**, swap and **Exit Compare** on the row above the panes. Compare now opens on **Before** and **Your changes**, and entering Compare hides the file panels and the Log. The Layers pane shows **Saved for Make map** and the **More runnable** preset with markers at 45 %, 75 % and 92 %. The panes here are test fills, not a finished map.*

- **⇄** swaps the pictures, captions and dropdowns together.
- Each dropdown lists layers that already exist (**Vegetation**, **Map**, **Hillshade**, **Slope**, and so on). If a layer is not made yet, the pane says so instead of showing a blank grid.
- Leave Compare with **Exit Compare**, **Esc**, or **View › Close Compare**. Esc leaves **Full-screen map** (F11) first. The mouse wheel zooms the right pane about the pointer.

## Layers: Vegetation and Water

![The Layers pane in Expert mode after a vegetation analysis, with the Tune controls](images/panel-layers-tune-light.png)
*The Layers pane in Expert mode after a vegetation analysis, with the Tune controls: presets, the **Forest density** bar with three markers, the four-word legend (**Runnable forest 405, Slow running 406, Walk 408, Fight 410**) and **Green opacity**. **Isolated trees** stays grey (**Coming in a later version**). The picture shows boulder detection grey; it is off until you turn it on.*

**Forest density** and **Canopy cover** are written into the saved map when you press **Make map**. **Open land with scattered trees (402)** is still preview and Compare only (open yellow on the saved map is 403). **Add Fight / no-go as ISOM 411** is saved when ticked.

## What to wait for

- The progress strip in the bottom status bar names the running step and its percent, and it holds **Cancel**. When nothing is running it takes no space. Cancel or a failed step clears the strip and the locked controls.
- Compare’s **Updating…** badge clears when the picture is ready.
- After **Update**, the Layers bar says **Saved for Make map**. **Saved to map ✓** appears only after **Make map**.
- If a save fails, the **Saving the .omap…** status is cleared, and the window should not look frozen. Check the log, then try again.
- Wait until the current step has finished before you start the next one. Prefer **Cancel**, then retry, over force-quitting. Full list: [If it seems frozen](Workflow#if-it-seems-frozen).

## Find LiDAR in three steps

**View › Find LiDAR…** opens **Find LiDAR for an area** beside the map: **1 Search or select** → **2 Choose your data** → **3 Download**. **Continue to choose your data** stays grey until you set an area. **Cancel** keeps finished tiles. More: [Finding LiDAR](Finding-LiDAR).

England uses the current Defra survey catalogue. Castilla y León in Spain can auto-download PNOA-LiDAR tiles.

## Project folders

A new project gets its own folder named from the area and the date (for example `devils-lake_2026-11-29`). Map files sit at the top; LiDAR, working files and logs go in `las/`, `work/` and `logs/` beside them. Opening an older project leaves its files where they are. More: [Project files and folders](Project-Files-and-Folders).

## Common gotchas

| Problem | What to do |
|---|---|
| **Vegetation** is grey | Run **Generate DEM** first, or reopen the project so the DEM in the folder is adopted. You do **not** need **Contours**. |
| I ran **Contours** to get vegetation | You can skip that. Press **Vegetation** on its own after the DEM is ready. |
| **Revert** seemed to do nothing | It restores the last Update, or the sliders from when Tune opened. **Nothing to revert** means there is nothing to go back to. |
| Compare looks blank, or the wrong picture | Pick the layer from the dropdown. After a restore, each pane should match its dropdown. |
| The window feels stuck | Read the progress strip in the status bar. **Cancel**, then retry. A failed save clears **Saving the .omap…** from the screen. → [If it seems frozen](Workflow#if-it-seems-frozen) |
| A button is grey | Hover it. The tip says what is missing. |

---

## See also

[The workflow](Workflow) · [Getting started](Getting-Started) · [Features and settings](Features-and-Settings) · [Analysis Suite](Analysis-Suite) · [Layers](Layers) · [Vegetation analysis](Vegetation-analysis) · [Project files and folders](Project-Files-and-Folders) · [FAQ](FAQ) · [Glossary](Glossary)
