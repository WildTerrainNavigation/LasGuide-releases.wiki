# The workflow: from LiDAR to a saved map

How a map is made in LasGuide, step by step, and what each button colour means. LasGuide is free for non-commercial use.

These pages describe LasGuide **1.5.6**. Hover over any button in the app for a short plain-words tip. The tips also say why a button is grey.

## The short version

1. **Find LiDAR** (or add your own `.laz` / `.las` files).
2. **Extract map data** (optional): roads, paths, buildings and water from OpenStreetMap.
3. **LiDAR analysis.** This step prepares the data for the analysis tools and for Make map. Basic mode goes straight on to the map. Expert mode **pauses** here so you can use the analysis tools.
4. **Make map**: save the map file (`.omap`, and `.ocd` unless you turned it off).
5. **Open the result** in OpenOrienteering Mapper, or OCAD.

```mermaid
flowchart TD
    start[Open LasGuide] --> find[1 Find LiDAR: area, data, download]
    own[Or add your own .laz / .las files] --> osm
    find --> osm[2 Extract map data: optional, needs internet]
    osm --> lidar[3 LiDAR analysis: prepares the data for the analysis tools and Make map]
    lidar --> mode{Expert mode?}
    mode -->|Basic: Off| auto[The map file is saved straight away]
    mode -->|Expert: On| pause[Pause: use the analysis tools. Green Make map is pinned above the layers]
    pause --> tools[Compare, tune vegetation, check hillshade, slope, depressions]
    tools --> make[Press Make map]
    make --> saved[Map file saved: .omap and .ocd]
    auto --> saved
    saved --> out[Open the files, then Declination if you want the map turned to magnetic north]
```

## Basic and Expert

| | **Basic** (Expert mode: Off) | **Expert** (Expert mode: On) |
|---|---|---|
| Step bar | ① Find LiDAR › ② Extract map data › ③ Make map › ④ Adjust map › ⑤ Output | ① Select area › ② Extract map data › ③ LiDAR analysis › ④ Build map file |
| After the LiDAR step | Carries on and saves the map file for you | **Stops and waits.** Nothing is saved yet |
| Analysis tools | Hidden. **Analysis ▾** has one item that switches Expert on | Shown: Generate DEM, Hillshade, Contours, Slope, Depressions, Vegetation, Compare |
| Templates | The four defaults every time | You tick which ones go in the map file |
| Good for | A first map, safe defaults | Checking the ground, tuning vegetation, extra layers |

The **Expert mode** toggle is at the top of the window. Switch it any time. Your files and area stay.

## Find LiDAR, step by step

**View › Find LiDAR…** (or **① Find LiDAR**) opens a three-step finder next to the map. The steps sit at the top. The buttons for the current step sit just under them, always in view, so they never scroll away.

| Step | What you do | Main button | Grey means |
|---|---|---|---|
| **1 Search or select** | Search a place, **Draw area** (click, then drag a box on the map), type corners, or tick **Show parks** and pick a park | **Continue to choose your data** | No area yet. Set one first. Also grey while a search runs |
| **2 Choose your data** | Pick a dataset. The ★ one is already picked | **Download the files** | No dataset chosen, or no tile ticked, or this set has no direct download |
| **3 Download** | Wait. Each tile shows speed and time left | **Cancel** (finished tiles are kept) | – |

When something goes wrong the same row shows plain buttons:

- **Retry the search** searches the same area again.
- **Retry the download** downloads again. Finished tiles are not fetched twice.
- **‹ Back** goes back one step with your area kept. **‹ Change area** goes to step 1.
- **Close** closes the finder. Files that already finished are kept.

More: [Finding LiDAR](Finding-LiDAR).

## What the green button means

A **green** button is the one thing LasGuide wants you to press next, and it is ready now. A **grey** button is not available yet. Hover over it and the tip says what is missing. **Blue** means an open action is ready (for example **Map files** after a map exists).

There is only one green action at a time:

- **Continue to choose your data** is green once an area is set.
- **Download the files** is green once a dataset is chosen.
- **Make map** is green once the LiDAR is analysed.
- A green step chip or button also shows a step that is running right now.

More on colours: [Getting started](Getting-Started#what-the-colors-mean).

## The pause after LiDAR (Expert mode)

In Expert mode, after ③ **LiDAR analysis** finishes, LasGuide stops. The Layers pane on the right shows a green **Make map** button above the layers, with the note "LiDAR analysis is done. Review the layers, then make the map." It stays pinned there, so you never scroll to find it.

While paused you can:

- Run **Generate DEM**, **Hillshade**, **Contours**, **Slope**, **Depressions** and **Vegetation** from the Analysis row or the **Analysis** menu.
- Turn on **Compare ◧** to put two views side by side.
- Tune vegetation, streams and cliffs with the Layers sliders. A drag redraws the preview square. **Update** keeps the setting.
- Tick which templates go in the map file.

Nothing is saved until you press **Make map**. It does the same as **④ Build map file**. In Basic mode there is no pause: LasGuide carries straight on to the map file.

## Compare mode

**Compare ◧** (under ANALYSE) splits the map in two. Each side has a picker for what it shows: **Analysis (unsaved)**, **Original map**, **Map**, **Hillshade**, **Slope**, **Depressions**, **Vegetation** or **Map before last setting change**. The left side is the saved or earlier view. The right side is live and redraws as you change settings.

- **Tune…** opens the Vegetation and Slope bars. **Update** keeps what they show. **Revert** goes back to the last kept setting.
- **Linked** means both sides pan and zoom together. Click it to move them separately.
- **⇄** swaps the sides. **✕ Exit Compare** (or Esc) closes it.

Hover over a picker for a one-line reminder of what the chosen layer helps you find.

## What each analysis tool helps you find

Look at the layer for the thing it is good at. Check against the ground in the field.

| Layer | What it helps you find |
|---|---|
| **Hillshade** | Trails, paths, small knolls, ditches and earthbanks, as light and shadow. Often the quickest way to see a faint path under trees |
| **DEM** | Nothing to read on its own. It is the bare-ground height grid every other layer is made from. Generate it first |
| **Contours** | The shape of the ground: spurs, reentrants, hills and steep slopes. Compare them to the map's contours |
| **Slope** | Steepness in colour. Steep bands point to cliffs, bank edges and gully sides |
| **Depressions** | Pits, gullies, ditches and hollows. Use it to check small knolls and depressions before they go on the map |
| **Vegetation** | How thick the forest is. Tune it to see runnability, and which way runners will flow through the forest: along open lanes, around thick patches |
| **Water** | Where the land drains: streams, marsh and lakes. Tune it to see whether a stream or marsh is real |

Up to 1.5.6, moving the vegetation, water or cliff sliders redrew only the **Preview square** and Compare. **From 1.5.8 most analysis settings also change the saved map** when you press **Make map** (forest density, open-land edge, cliff angle, marsh, knolls, form lines, templates and streams); the **402** tick and the forest-start canopy limit are still preview only, and **Isolated trees** and **Form line position** are grey, **Coming in a later version**. Vegetation tuning moves the two limits that split runnable, slow running and walk, and the canopy limit where open ground becomes forest. Use **Compare** to watch the change. Details: [Vegetation analysis](Vegetation-analysis) and [Analysis Suite](Analysis-Suite#what-changes-the-saved-map-in-158).

## Make map and save

**Make map** writes the map file into the run folder: the `.omap`, and the `.ocd` unless you turned **Also save .ocd (OCAD)** off in [Layers](Layers#build-map-options). The ticked templates (hillshade, map image, 0.2 m contours, field check notes) go in as georeferenced pictures beside it. Keep those pictures next to the file.

Afterwards:

- **Declination…** turns blue. It shows how to turn the map to magnetic north.
- **Map files** (or **⑤ Output**) opens the finished files.
- If an `.ocd` Symbol Box looks empty in OCAD, see [OCAD symbols](OCAD‐symbols).

More: [Export to OOM](Export-to-OOM).

## See also

[Cheat sheet](Cheat-Sheet) · [Getting started](Getting-Started) · [Simple mode](Simple-Mode) · [Expert mode](Advanced-Mode) · [Finding LiDAR](Finding-LiDAR) · [Analysis Suite](Analysis-Suite) · [Layers](Layers) · [Vegetation analysis](Vegetation-analysis) · [Hillshade](Hillshade) · [Menus](Menus)
