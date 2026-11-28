# LasGuide 1.5.6 cheat sheet

A short reminder of the 1.5.6 workflow. LasGuide is free for non-commercial use. Site: [lasguide.app](https://lasguide.app). Hover any button in the app for a short tip; a grey button's tip says what is missing. Full walkthrough: [The workflow](Workflow).

![The LasGuide 1.5.6 window in Expert mode, after LiDAR analysis, with Make map ready](images/cs-expert-window.png)
*Expert mode: On, after ③ LiDAR analysis. **④ Build map file** is the green step. The **CREATE** and **ANALYSE** tools sit under the steps, and a green **Make map** button is pinned above the Layers pane.*

## The four steps (Expert mode: On)

```mermaid
flowchart LR
    find[Find LiDAR] --> extract[Extract map data]
    extract --> lidar[LiDAR analysis]
    lidar --> mode{Expert mode?}
    mode -->|Off| build[Build map file]
    mode -->|On| pause[Pause: review the layers]
    pause --> build
    build --> field[Field check]
    field --> oom[Open in Mapper or OCAD]
```

| Step | What it does |
|---|---|
| **① Select area** | Drag a box (or a polygon) on the map. LasGuide brings in every 2×2 km tile the box touches. |
| **② Extract map data** | Optional. Downloads roads, paths, buildings and water from OpenStreetMap. Needs internet. You can skip it. |
| **③ LiDAR analysis** | Prepares the data for the analysis tools and for Make map. In Expert mode the run **pauses** here. In Simple mode it carries on and saves the map file. |
| **④ Build map file** | Saves the map (`.omap`, and `.ocd` unless you turned that off). Same action as the green **Make map** button after the pause. |

Then check the map in the field, and finish it in OpenOrienteering Mapper or OCAD.

![The Expert mode step bar: Expert mode On, four steps, Scale, symbol set, Declination and Map files](images/cs-expert-bar.png)
*1 **Expert mode: On**. 2 **① Select area**. 3 **② Extract map data**. 4 **③ LiDAR analysis**. 5 **④ Build map file**. 6 **Scale**. 7 Symbol set (here **ISOM 2017-2**). 8 **Declination…**. 9 **Map files**.*

## Find LiDAR in three steps

**View › Find LiDAR…** (or **Find LiDAR** in Simple mode) opens **Find LiDAR for an area** beside the map.

```mermaid
flowchart LR
    s1[1 Search or select] --> s2[2 Choose your data]
    s2 --> s3[3 Download]
```

![Find LiDAR step 1 with Continue grey, then green once an area is set](images/cs-find-lidar-1-grey.png)
*Step **1 Search or select**, before an area is set. **Continue to choose your data** is grey; the note says **Set an area first**.*

![Find LiDAR step 1 with Continue green and ready](images/cs-find-lidar-1-ready.png)
*The same step once an area is set. **Continue to choose your data** turns green.*

| Step | What you do | Main button | Grey means |
|---|---|---|---|
| **1 Search or select** | Search a place, **Draw area**, type corners, or tick **Show parks** and **Use park outline**. Optional: **Add a buffer around the area**. | **Continue to choose your data** | No area yet (**Set an area first**). Also grey while a search runs. |
| **2 Choose your data** | Pick a dataset. The ★ one is already picked. | **Download the files** | No dataset chosen, no tile ticked, or this set has no direct download. |
| **3 Download** | Wait. Each tile shows speed and time left. | **Cancel** (finished tiles are kept) | — |

![Find LiDAR step 2: Download the files, Back and Cancel](images/cs-find-lidar-2.png)
*Step **2 Choose your data**. **Download the files** is green when a dataset is ready. **‹ Back** keeps your area. **Cancel** closes the finder.*

**Retry the search** / **Retry the download** appear when something goes wrong. **‹ Change area** returns to step 1. **Close** closes the finder; finished files are kept. More: [Finding LiDAR](Finding-LiDAR).

## Scale and symbol set

In 1.5.6 the symbol set sits next to **Scale** on the Expert step bar (see the bar above). Simple mode does not show these two lists on the bar; the same choices live under **Process options**.

**Automatic** (the default, until you pick a set):

- Sprint scales **Scale: 1:4,000** and **Scale: 1:5,000** → **ISSprOM 2019-2**
- Forest scales **Scale: 1:7,500**, **Scale: 1:10,000** and **Scale: 1:15,000** → **ISOM 2017-2**

The step-bar list shows the set in use (**ISOM 2017-2** or **ISSprOM 2019-2**). Pick one to override Automatic; the scale and contour interval stay as the map type sets them. **Process options** also has **Symbol set:** with **Automatic (…)** naming the set it would pick.

## Declination

**Declination…** sits on the step bar after the symbol set. It is grey until a `.omap` has been saved. Then it turns blue and shows magnetic north here today, and how to turn the map to it in OpenOrienteering Mapper.

## Expert vs Simple

The switch is **Expert mode: Off** or **Expert mode: On**, on the left with **Files / View / Analysis / Help**. Switch it any time. Your files and area stay.

| | **Simple** (Expert mode: Off) | **Expert** (Expert mode: On) |
|---|---|---|
| Step bar | **Find LiDAR** · **Extract map data** · **Make map** · **Adjust map** · **Output** | **① Select area** · **② Extract map data** · **③ LiDAR analysis** · **④ Build map file**, then **Scale**, the symbol set, **Declination…**, **Map files** |
| After LiDAR | Carries on and saves the map file | **Stops.** Nothing is saved until you press **Make map** |
| Analysis tools | Hidden. **Analysis ▾** has **Switch to Expert for analysis tools** | Shown once **④ Build map file** is the green step |

![The Simple mode step bar: Expert mode Off and the five tasks](images/cs-simple-bar.png)
*1 **Expert mode: Off**. 2 **Find LiDAR**. 3 **Extract map data**. 4 **Make map**. 5 **Adjust map**. 6 **Output**. 7 **Declination…**. 8 **Map files**.*

## After LiDAR: analysis tools and Make map

In Expert mode, after ③ **LiDAR analysis** finishes, LasGuide stops. A green **Make map** button is pinned above the Layers pane, with the note *LiDAR analysis is done. Review the layers, then make the map.*

```mermaid
flowchart TD
    dem[Generate DEM] --> hs[Hillshade]
    dem --> con[Contours]
    dem --> sl[Slope]
    dem --> dep[Depressions]
    dem --> veg[Vegetation]
    hs --> cmp[Compare]
    con --> cmp
    sl --> cmp
    dep --> cmp
    veg --> cmp
```

The **CREATE** row: **Generate DEM**, **Hillshade**, **Contours**, **Slope**, **Depressions**, **Vegetation**. **Contours** needs WhiteboxTools (the small **WBT** mark). The **ANALYSE** row has **Compare ◧**. **Advanced ▾** sits after Contours.

![The pause after LiDAR analysis: CREATE and ANALYSE tools, and the green Make map button](images/cs-pause-analysis.png)
*1 **Generate DEM**. 2 **Hillshade**. 3 **Contours**. 4 **Slope**. 5 **Depressions**. 6 **Vegetation**. 7 **Compare ◧**. 8 The pause note. 9 **Make map** (same as **④ Build map file**).*

**Compare ◧** splits the map. Each side has a picker (**Hillshade**, **Vegetation**, and the other layer names). **Linked** keeps pan and zoom together. **Tune…** opens the Vegetation and Slope bars. **✕ Exit Compare** (or Esc) closes it.

![Compare mode with Hillshade on the left, Vegetation on the right, Exit Compare and Linked](images/cs-compare.png)
*1 Left picker (**Hillshade**). 2 Right picker (**Vegetation**). 3 **✕ Exit Compare**. 4 Swap. 5 **Linked**.*

## The adjust and remake loop

```mermaid
flowchart LR
    done[LiDAR analysis is done] --> look[Preview square and Compare]
    look --> tune[Tune sliders]
    tune --> look
    look --> make[Make map]
    make --> file[Map file saved]
```

Up to 1.5.6, moving the vegetation, knoll, water or cliff sliders redrew only the **Preview square** and Compare. **From 1.5.8 most of these settings also change the saved map**: forest density, the open-land edge, cliff angle, marsh sensitivity, knoll sensitivity, the Small knolls and Form lines boxes, the Templates and the Streams setting. The **402** tick and the forest-start canopy limit are still preview only. **Isolated trees** and **Form line position** are grey, **Coming in a later version**. **Advanced ▾** Whitebox parameters write tool output files, not symbols in the saved `.omap`. Press **Make map** when you are ready to save. (This sheet's screenshots and step names are from 1.5.6; the 1.5.6 PDF is attached to the v1.5.6 release.)

## Key controls

![The map toolbar: Zoom to your area, Pan, Crop, Clear crop](images/cs-toolbar.png)
*1 **Zoom to your area** (first click fits your crop, search area or tiles; second click fits every tile; after you pan away, the next click jumps back). 2 **Pan** (drag the map; the cursor is an open hand, and closes while you drag). 3 **Crop**. 4 **Box** (or **Polygon**). 5 **Clear crop**. **Undo crop** sits next to it. **① Select area** is on the Expert step bar, not this toolbar.*

![Collapse all and Expand all at the top of the left pane](images/cs-fold.png)
***Collapse all** · **Expand all** fold or open the left-hand sections (Run progress, Input files, Process options, Log). The View menu has the same actions as **Collapse all sections** and **Expand all sections**.*

## Where outputs and logs live

The map file is written into the run folder: the `.omap`, and the `.ocd` unless you turned **Also save .ocd (OCAD)** off in Layers. **Map files** reopens the finished files (grey until a map has been made). The ▾ arrow offers **Results folder**, **Logs folder** and **Vegetation preview…**.

![The Map files button and its menu: Results folder, Logs folder, Vegetation preview](images/cs-map-files-menu.png)
***Map files ▾**: **Results folder**, **Logs folder**, **Vegetation preview…**.*

The sure way to open the logs is **Help › Open logs folder** (also in **Help › About LasGuide**). The file is `lasguide.log` in:

- Windows: `%LOCALAPPDATA%\LasGuide\logs`
- macOS: `~/Library/Application Support/LasGuide/logs/`
- Linux: `~/.local/share/LasGuide/logs/`

## Common gotchas

| Problem | Quick fix |
|---|---|
| A button is grey | Hover it. The tip says what is missing (no area, no files, LiDAR analysis not finished yet, and so on). |
| **Continue to choose your data** is grey | Set an area first: **Draw area**, search a place, type the corners, or pick a park. |
| **Extract map data** fails or is grey | It needs internet (and LiDAR files plus an area). You can skip it; the map is still made, without those OpenStreetMap features. **Files › Work offline** skips the download. |
| Tiles appear in the ocean, or the map is far too big | The file header has the wrong CRS, or feet were mapped as metres. Press start and use the **CRS check** offer, or keep **Reproject to UTM before processing** on (Simple mode does this for you). → [US State Plane data](US-State-Plane-Data) |
| **Declination…** or **Map files** is grey | Save the map first (**Make map** / **④ Build map file**). |
| **Contours** will not run | It needs WhiteboxTools. Use **Set up** on the analysis row if the app says **Whitebox not found**. |
| The `.ocd` Symbol Box looks empty in OCAD | Expected. Run **Map → Symbol Set Conversion** with your ISOM 2017 set. → [OCAD symbols](OCAD‐symbols) |
| Windows SmartScreen or “unidentified developer” on a Mac | The builds are not code-signed. Windows: **More info → Run anyway**. Mac: right-click → **Open**. → [Installation](Installation) |
| A search or download hangs | **Files › Check data sources…** shows which services this computer can reach. Use **Retry the search** or **Retry the download**. |
| “The app closed unexpectedly last time.” | **Copy diagnostics** and **Open log**, then **Help › Report a problem…**. |

## See also

[Features and settings](Features-and-Settings) · [Glossary](Glossary) · [The workflow](Workflow) · [Getting started](Getting-Started) · [Finding LiDAR](Finding-LiDAR) · [Simple mode](Simple-Mode) · [Expert mode](Advanced-Mode) · [Analysis Suite](Analysis-Suite) · [Menus](Menus) · [FAQ](FAQ) · [Log and diagnostics](Log-and-Diagnostics)
