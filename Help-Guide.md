# LasGuide 1.6.2 Help Guide

A short reminder of the 1.6.2 workflow. LasGuide is **free** for non-commercial use. Site: [lasguide.app](https://lasguide.app). Hover any button in the app for a short tip; a grey button's tip says what is missing. Full walkthrough: [The workflow](Workflow).

## What's new in 1.6.2

The Tune vegetation legend is fixed to four columns, with two rows of two on a narrow panel so every word stays whole. Before an `.omap` is saved, a preview shows a **Save to:** line with the folder and file name, and has bigger **Save** and **Cancel** buttons at the top. The live greens now update while you drag the Tune sliders. Compare uses the names **Original** and **Your changes**. The Help menu item is **Help Guide**.

The rest of this page is the walkthrough first written for 1.6.1 (the Tune row and gear, Compare, Vegetation after a restore). Layout shots below were taken in 1.6.1, so some labels differ (Compare may still show **Changed**).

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

1. **Generate DEM** first. The other CREATE tools stay grey until they have that elevation grid (**Needs a DEM. Run Generate DEM first**).
2. Press **Vegetation** on its own when you want the vegetation picture. **You do not need to run Contours first**, and you do not need to run Contours again after a restore or a vegetation change. Opening a project adopts the DEM already in the folder.
3. Tune with the **Forest density** and **Canopy cover** markers in Layers, or with the Tune row, then **Update** or **Revert**.
4. Use **Compare** to see **Original** next to **Your changes**.
5. Press **Make map** when you are ready. Wait for the bottom progress bar to reach 100 % and for the Layers bar to say **Saved to map ✓**.

The Vegetation picture itself still draws brown guide contours as part of its own render. That is not the CREATE **Contours** tool (the optional Whitebox layer).

## Tune, Update and Revert

![The CREATE tools, with Vegetation and Slope sliders plus Update and Revert on a reserved row underneath, so Generate DEM stays clear](images/v161-tune-row.png)
*1.6.1 layout: the Tune sliders sit in a reserved row under CREATE / ANALYSE and no longer cover **Generate DEM**. This is a layout shot; some tools are grey because no DEM has been made yet.*

- **Vegetation** and **Slope** sliders, with **Update** and **Revert**, sit in that reserved row.
- In a Compare header, **Tune…** is a gear icon (at 1024 and 1280 px) so the word is not clipped. Click it to show the Tune row.
- **Update** keeps the current slider values for the next **Make map**. It does not rewrite the `.omap`.
- **Revert** restores the sliders from when Tune was opened, or from the last Update, and refreshes the markers and the preview. If there is nothing to go back to, the status says **Nothing to revert**.
- The Tune **Vegetation** slider moves the three **Forest density** cuts: Runnable forest (405), Slow running (406), Walk (408) and Fight (410), default 30 / 60 / 85. A fixed legend above the bar always shows the four words with the ISOM code underneath in grey; on a narrow panel it uses two rows of two so every word stays whole. A **Green opacity** slider (default 70 %) sets how strongly the greens cover the map. Drag the **Canopy cover** marker in Layers to set where forest starts. Fight reaches the `.omap` only when **Add Fight / no-go as ISOM 411 on the map** is on.

## Compare

When both pictures exist, including after you reopen a project, Compare opens with **Original** on the left and **Your changes** on the right. Those names are the dropdowns, and the source file name is a hover tip.

![Compare with Original on the left and Changed on the right, Linked, swap, the Tune gear and Exit Compare on the shared row above the panes](images/v161-compare-original-changed.png)
*1.6.1 Compare layout: **Original** (short for **Original (pullautin)**) and **Changed**, with **Linked**, swap, the Tune gear and **✕ Exit Compare** on the shared row. The panes in this shot are placeholders, not a finished map.*

- **⇄** swaps the pictures, captions and dropdowns together.
- Each dropdown lists layers that already exist (**Vegetation**, **Map**, **Hillshade**, **Slope**, and so on). If a layer is not made yet, the pane says so instead of showing a blank grid.
- **Linked**, swap and **Exit Compare** stay off the maps, including at 1024 px. Leave Compare with **✕ Exit Compare**, **Esc**, or **View › Close Compare**.

## Layers: Vegetation and Water

![The Layers pane with Vegetation markers at the top and the Water heading underneath in Expert mode](images/v161-layers-vegetation-water.png)
*1.6.1 Layers pane in Expert mode: **Vegetation** and **Water** stay open at the top. In Basic the water heading is **Streams**. **Isolated trees** is grey (Coming in a later version). This layout shot shows **No analysis yet** because no project files were loaded.*

**Forest density** and **Canopy cover** are written into the saved map when you press **Make map**. **Open land with scattered trees (402)** is still preview and Compare only (open yellow on the saved map is 403). **Add Fight / no-go as ISOM 411** is saved when ticked.

## What to wait for

- The bottom progress bar **reaches 100 %** when a step finishes successfully. Cancel or a failed step clears the bar, the busy status and the locked controls.
- Compare’s **Updating…** badge clears when the picture is ready.
- After **Update**, the Layers bar says **Applied ✓ saved for Make map**. **Saved to map ✓** appears only after **Make map**.
- If a save fails, the status no longer stays on **Saving the .omap…**, and the window should not look frozen. Check the log, then try again.
- Wait until the current step has finished before you start the next one. Prefer **Cancel**, then retry, over force-quitting. Full list: [If it seems frozen](Workflow#if-it-seems-frozen).

## Find LiDAR in three steps

**View › Find LiDAR…** opens **Find LiDAR for an area** beside the map: **1 Search or select** → **2 Choose your data** → **3 Download**. **Continue to choose your data** stays grey until you set an area. **Cancel** keeps finished tiles. More: [Finding LiDAR](Finding-LiDAR).

From 1.6.0, England uses the current Defra survey catalogue (the older lookup had returned 404). Castilla y León in Spain can auto-download PNOA-LiDAR tiles.

## Project folders (from 1.6.0)

A new project gets its own folder named from the area and the date (for example `devils-lake_2026-11-29`). Map files sit at the top; LiDAR, working files and logs go in `las/`, `work/` and `logs/` beside them. Opening an older project leaves its files where they are. More: [Project files and folders](Project-Files-and-Folders).

## Common gotchas

| Problem | What to do |
|---|---|
| **Vegetation** is grey | Run **Generate DEM** first, or reopen the project so the DEM in the folder is adopted. You do **not** need **Contours**. |
| I ran **Contours** to get vegetation | You can skip that. Press **Vegetation** on its own after the DEM is ready. |
| **Revert** seemed to do nothing | It restores the last Update, or the sliders from when Tune opened. **Nothing to revert** means there is nothing to go back to. |
| Compare looks blank, or the wrong picture | Pick the layer from the dropdown. After a restore, each pane should match its dropdown. |
| The window feels stuck | Wait for the bar to fill. **Cancel**, then retry. A failed save no longer leaves **Saving the .omap…** on screen. → [If it seems frozen](Workflow#if-it-seems-frozen) |
| A button is grey | Hover it. The tip says what is missing. |

---

## See also

[The workflow](Workflow) · [Getting started](Getting-Started) · [Features and settings](Features-and-Settings) · [Analysis Suite](Analysis-Suite) · [Layers](Layers) · [Vegetation analysis](Vegetation-analysis) · [Project files and folders](Project-Files-and-Folders) · [FAQ](FAQ) · [Glossary](Glossary)
