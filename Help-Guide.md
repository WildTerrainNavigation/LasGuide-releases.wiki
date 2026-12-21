# Help Guide

A short reminder of the workflow. LasGuide is free for non-commercial use. Site: [lasguide.app](https://lasguide.app). Hover any button in the app for a short tip; a grey button's tip says what is missing. Full walkthrough: [The workflow](Workflow).

**PDF:** [LasGuide Help Guide (latest PDF)](https://github.com/WildTerrainNavigation/LasGuide-releases/blob/main/docs/LasGuide-Help-Guide-latest.pdf) · [older guides](https://github.com/WildTerrainNavigation/LasGuide-releases/tree/main/docs/archive)

The Tune vegetation legend is four columns, or two rows of two on a narrow panel. The live greens update while you drag the Tune markers. Compare opens on **Before** and **Your changes**. Before an `.omap` is saved, **Make map** shows a preview of the map file, with **Save**, **Back to tune**, **Preview again** and **Cancel**. The Help menu item is **Help Guide**.

## The four steps (Expert mode: On)

```mermaid
flowchart LR
    find[Find LiDAR] --> extract[Extract map data]
    extract --> lidar[LiDAR analysis]
    lidar --> build[Make map: finished with the default settings]
    build --> tune{Open tuning suite?}
    tune -->|Yes| adj[Generate DEM, Tune, Save for Make map or Revert, and Compare]
    adj --> prev
    tune -->|No| prev[Preview: Save, Back to tune, Preview again, Cancel]
    prev --> field[Field check]
    field --> oom[Open in Mapper or OCAD]
```

| Step | What it does |
|---|---|
| **① Select area** | Drag a box (or a polygon) on the map. LasGuide brings in every 2×2 km tile the box touches. |
| **② Extract map data** | Optional. Downloads roads, paths, buildings and water from OpenStreetMap. Needs internet. You can skip it. |
| **③ LiDAR analysis** | Prepares the data and the first map picture (the untouched pullauta render). The map is then finished with the default settings in Beginner and Expert. |
| **④ Build map file** | Saves the map (`.omap`, and `.ocd` unless you turned that off). Shows a preview first. **Save** in the preview keeps the map file. Same action as the blue **Make map** button. |

Then check the map in the field, and finish it in OpenOrienteering Mapper or OCAD.

In **Beginner** (Expert mode: Off) the step names are the same as Expert: **Select area**, **Extract map data**, **LiDAR analysis** and **Build map file**. Beginner only shows fewer menus. Older pages may still say **Simple** for Basic.

## The right order after LiDAR analysis (Expert)

1. **Generate DEM** first. The other tools stay grey until they have that elevation grid (**Needs a DEM. Run Generate DEM first**). The one blue button reads **Generate DEM** until a DEM exists, then **Make map**.
2. Press **Vegetation** on its own when you want the vegetation picture. **You do not need to run Contours first**, and you do not need to run Contours again after a restore or a vegetation change. Opening a project adopts the DEM already in the folder. Each tool opens its own panel. **All layers** brings the overview back.
3. Tune in the right-hand pane. Vegetation stays pinned (presets, density bar, area line, **Green opacity**). **Save for Make map** and **Revert** sit in the Tune bar.
4. Use **Compare** to see **Before** next to **Your changes**.
5. Press **Make map** when you are ready, check the preview, and press **Save**. The progress strip in the status bar names the step. The Layers bar says **Saved to map ✓** only after the map file is written.

The Vegetation picture itself still draws brown guide contours as part of its own render. That is not the CREATE **Contours** tool (the optional Whitebox layer).

## Tune, Save for Make map and Revert

![The Tune pane after LiDAR analysis, with Compare open](images/screens/tune-pane.png)
*The Tune pane after LiDAR analysis, with Compare open. Vegetation stays pinned: **Default**, **More runnable** and **Less runnable**, the density bar, **Green opacity**, and **Save for Make map** / **Revert**. The left pane is **Before**, drawn on the OpenStreetMap basemap; the right pane is **Vegetation**, the same picture with the vegetation greens. The status line says to tune the layers, then press Make map.*

- Tune is one panel on the right. There is no second slider row above the map. Switching Tune tools clears the panel.
- In a narrow window (about 1024 px wide with Compare open) the Tune pane keeps its buttons and labels whole: side-by-side buttons stack, long labels wrap, and the header reads **Vegetation**. The Default / More runnable / Less runnable buttons and the legend are still tight at that width.
- **Save for Make map** keeps the current values for the next **Make map**. It does not rewrite the `.omap`.
- **Revert** restores the values from when Tune was opened, or from the last Save for Make map, and refreshes the markers and the preview. If there is nothing to go back to, the status says **Nothing to revert**.
- The density markers set Runnable forest (405), Slow running (406), Walk (408) and Fight (410), default **30 / 60 / 85**. A fixed legend above the bar always shows the four words with the ISOM code underneath in grey; on a narrow panel it uses two rows of two so every word stays whole. **Green opacity** (default **70 %**) sets how strongly the greens cover the map. Drag the **Canopy cover** marker to set where forest starts. Fight reaches the `.omap` only when **Add Fight / no-go as ISOM 411 on the map** is on.

## Compare

When vegetation is ready, Compare opens with **Before** on the left (the saved vegetation picture) and **Your changes** on the right (the same picture with the greens of the current settings).

![Compare open after a LiDAR analysis](images/screens/compare-view.png)
*Compare open after a LiDAR analysis, with **Linked** and **Exit Compare**. The Layers pane on the right is closed, so only the Compare split is shown. The left pane is **Before**, drawn on the OpenStreetMap basemap; the right pane, set to **Vegetation**, adds the vegetation greens.*

- **⇄** swaps the pictures, captions and dropdowns together.
- The divider between the panes is 44 px tall, and the whole strip drags. A pane set to **Map**, **Original map** or **Map before last setting change** shows the saved map with its saved streams.
- Each dropdown lists layers that already exist (**Vegetation**, **Map**, **Hillshade**, **Slope**, and so on). If a layer is not made yet, the pane says so instead of showing a blank grid.
- Leave Compare with **Exit Compare**, **Esc**, or **View › Close Compare**. Esc leaves **Full-screen map** (F11) first. The mouse wheel zooms the right pane about the pointer.

## Show: checkboxes

One **Show:** row of checkboxes above the map: **Hillshade**, **Vegetation**, **Slope**, **Water**, **Streams** and **Cliffs**. A ticked box is on. A click redraws the picture at once from the layers LasGuide already has, with no new analysis. In linked Compare a checkbox changes both panes; unlinked, it changes the right pane. The checkboxes only change what you see, never the map file, and they are saved with the project. A checkbox with nothing to show is greyed, and its tip says why; click it and LasGuide offers to run the analysis that makes it (**Generate DEM**, **Vegetation** or **Slope**). Beside them the **Basemap** picker (**None** or **OpenStreetMap**) replaces the old **No basemap** button.

## Layers: Vegetation and Water

![The All layers pane after a LiDAR analysis, with Compare open](images/screens/layers-pane.png)
*The **All layers** pane after a LiDAR analysis, with Compare open. **DEM**, **Hillshade** and **Vegetation** are done; **Contours**, **Slope** and **Depressions** have not been run. The one blue button is **Make map**.*

**Forest density** and **Canopy cover** are written into the saved map when you press **Make map**. **Rough open land with scattered trees (404)** is written into the saved map: 404 on rough open land (403), and 402 only on open land (401). The **cliff angle** is a template setting and is written into the map file too. **Add Fight / no-go as ISOM 411** is saved when ticked.

## What to wait for

- The progress strip in the bottom status bar names the running step and its percent, and it holds **Cancel**. When nothing is running it takes no space. Cancel or a failed step clears the strip and the locked controls.
- Compare’s **Updating…** badge clears when the picture is ready.
- A long status line or time estimate ends in **…**; hover it to read the whole text.
- After **Save for Make map**, the Layers bar says **Saved for Make map**. **Saved to map ✓** appears only after **Make map**.
- If a save fails, the **Saving the .omap…** status is cleared, and the window should not look frozen. Check the log, then try again.
- Wait until the current step has finished before you start the next one. Prefer **Cancel**, then retry, over force-quitting. Full list: [If it seems frozen](Workflow#if-it-seems-frozen).

## Find LiDAR in three steps

**View › Find LiDAR…** opens **Find LiDAR for an area** beside the map: **1 Search or select** → **2 Choose your data** → **3 Download**. **Continue to choose your data** stays grey until you set an area. **Cancel** keeps finished tiles. More: [Finding LiDAR](Finding-LiDAR).

England uses the current Defra survey catalogue. Castilla y León in Spain can auto-download PNOA-LiDAR tiles.

## Project folders

A new project gets its own folder named from the area, with no date (for example `devils-lake`; `devils-lake_2` if that name is taken). If the folder already exists, Save asks **Continue in devils-lake**, **New folder** or **Cancel**. Map files sit at the top; LiDAR, working files and logs go in `las/`, `work/` and `logs/` beside them. Escape or the window close button on that question is **Cancel**. Opening a project (Ctrl+O) hides the "Save your project first" offer and shows the **Output** folder straight away. Opening an older project, including a dated folder such as `devils-lake_2026-11-29`, leaves its files where they are; nothing is renamed. More: [Project files and folders](Project-Files-and-Folders).

## Common gotchas

| Problem | What to do |
|---|---|
| **Vegetation** is grey | Run **Generate DEM** first, or reopen the project so the DEM in the folder is adopted. You do **not** need **Contours**. |
| I ran **Contours** to get vegetation | You can skip that. Press **Vegetation** on its own after the DEM is ready. |
| **Revert** seemed to do nothing | It restores the last Save for Make map, or the sliders from when Tune opened. **Nothing to revert** means there is nothing to go back to. |
| Compare looks blank, or the wrong picture | Pick the layer from the dropdown. After a restore, each pane should match its dropdown. |
| The window feels stuck | Read the progress strip in the status bar. **Cancel**, then retry. A failed save clears **Saving the .omap…** from the screen. → [If it seems frozen](Workflow#if-it-seems-frozen) |
| A button is grey | Hover it. The tip says what is missing. |

---

## See also

[The workflow](Workflow) · [Getting started](Getting-Started) · [Features and settings](Features-and-Settings) · [Analysis Suite](Analysis-Suite) · [Layers](Layers) · [Vegetation analysis](Vegetation-analysis) · [Project files and folders](Project-Files-and-Folders) · [FAQ](FAQ) · [Glossary](Glossary)
