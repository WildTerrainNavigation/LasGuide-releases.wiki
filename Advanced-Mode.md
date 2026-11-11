# Advanced Mode

Shows the full LiDAR preparation workflow: **Info → Reproject → Merge → Crop → Hillshade → Map**. You can turn each step on or off.

## Where to find it
Set **Expert mode** to **On** in the top bar.

## Steps

**1. Switch to Advanced.**
![Expert mode with callouts 1-6: mode switch, step strip, the tabs, the crop tool, Align, Start](images/advanced-overview-annotated.png)
*A few labels in the screenshot may differ; the names below are the ones in the app.*
1. **Expert mode: On** is selected.
2. The **Run progress** chips (the step strip in the left panel) show each step's state: ○ off, ● on and waiting, ◌ queued, a turning circle (◐ ◓ ◑ ◒) running, ✔ done, ✖ failed, – skipped. Click a chip to jump to its tab. What each color means, including the top step bar, is in [Getting Started](Getting-Started#what-the-colors-mean).
3. Four tabs: **Map**, **Reproject**, **Merge/Crop**, **Hillshade**.
4. **Crop** in the map toolbar lets you draw a crop box or polygon on the map, once tiles are selected with **① Select area** ([Crop and map types](Crop-and-Map-Types), [Merge and Crop](Merge-and-Crop)).
5. **Align** in the map toolbar makes a quick hillshade and lays it over the basemap with the tile outlines.
6. **③ LiDAR analysis** (or **▶ Start** on the last tab) runs every step that's switched on.

**2. Set the Advanced-only Map options.**
![Map tab in Expert mode with callouts 1-5 on the map step, Detect buildings, the UTM guard and Copy prepared LAZ](images/advanced-map-advanced-options-annotated.png)
These only show in Advanced:
1. **Make the map (pullauta)**: uncheck it to prepare data only (reproject, crop, hillshade) without making a map.
2. Use **Align** in the map toolbar to check whether the files sit in the right place.
3. **Detect buildings (experimental pullauta feature)**: off by default.
4. **Only run on UTM in meters (guard)**: blocks feet and lat/lon files when Reproject is off.
5. **Copy prepared LAZ to output folder**: keeps the reprojected/cropped LAZ next to the maps.

In both modes, the Map tab's **▸ Show advanced options** also has **Keep working files** (off: the work files are deleted after a run) and **Detect lakes and ponds (blue water)** (on), with the rest listed in [Simple Mode](Simple-Mode#options).

**3. Work through the tabs.** Each tab has **Next ▸** at the bottom (Enter does the same), and on the last visible step it becomes **▶ Start**. The tab pages are [Reproject to UTM](Reproject-to-UTM), [Merge and Crop](Merge-and-Crop), [Hillshade](Hillshade), [Map Generation](Map-Generation) and [Raster DEM](#raster-dem).

**4. Press ③ LiDAR analysis and follow the chips.**
![Run in progress: Info and Reproject chips done, Hillshade chip running, status bar "Hillshade tile…", progress 95 %, Cancel](images/hillshade-running-annotated.png)
1. ✔ **Reproject 1/1**: done.
2. ◒ **Hillshade**: running.
3. The status bar shows the current step and tile.
4. Percent and elapsed time.
5. **Cancel** stops the run cleanly. A cancelled run is never reported as a success.

## Options
| Step / tab | Main switch | Default | Page |
|---|---|---|---|
| Info | **Info / CRS…** button | – | [File Info and CRS](File-Info-and-CRS) |
| Reproject | Reproject to UTM before processing | On | [Reproject to UTM](Reproject-to-UTM) |
| Merge/Crop | Merge all tiles into one file · Crop to extent (CRS after reprojection): | Off · Off | [Merge and Crop](Merge-and-Crop) |
| Hillshade | Make hillshade (ground DEM → PNG + world file) | Off | [Hillshade](Hillshade) |
| Map | Make the map (pullauta) | On | [Map Generation](Map-Generation) |
| Map (advanced) | Detect buildings (experimental pullauta feature) | Off | [Map Generation](Map-Generation) |
| Map (advanced) | Only run on UTM in meters (guard) | On | this page |
| Map (advanced) | Copy prepared LAZ to output folder | Off | this page |
| Map (advanced) | Keep working files | Off | [Simple Mode](Simple-Mode#options) |
| Map (advanced) | Detect lakes and ponds (blue water) | On | [Crop and map types](Crop-and-Map-Types#lakes-and-ponds) |

## Notes and tips
- Before reprojecting, **Start** checks that each file's CRS fits where its data lies. A wrong header stops the run with a suggested CRS ([US State Plane data](US-State-Plane-Data)).
- Each tab shows the essential settings first. **▸ Show advanced options** shows the rest and says how many values you changed from the defaults.
- **View ▾ › Theme** picks **Same as system**, **Light** or **Dark**.

![Expert mode in the dark theme, with a finished tile over OpenStreetMap](images/dark-theme-advanced.png)

## Raster DEM
In Expert mode, the left panel also has a **Raster DEM** tab. **Generate DEM** makes one GeoTIFF elevation grid and one hillshade from the LiDAR files you added, in the results folder. After it finishes, **Open folder** shows those files. DEM files stay separate from LiDAR and are never sent to pullauta. Details: [DEMs and Karttapullautin](DEMs-and-Karttapullautin#3-generate-dem).

![Raster DEM tab: Add DEM file, optional WhiteboxTools, contour export](images/v145-dem-tab.jpg)

Turning Expert mode on can show a **Faster Advanced runs** tip if slower options (hillshade, fine contours, merge, and similar) are already on. You can keep them, or turn these off. The same advice is available any time from **Process options › … › Optimize for speed…**.

![Faster Advanced runs tip when switching to Advanced](images/v145-advanced-advice.jpg)

## See also
[Simple Mode](Simple-Mode) · [Settings and Advanced Options](Settings-and-Advanced-Options) · [Large Areas](Large-Areas)
