# Expert mode

Expert mode (**Expert mode: On**) shows the full workflow on the step bar: **① Select area** → **② Extract map data** → **③ LiDAR analysis** → **④ Build map file**, then **Declination…** and **Results**. The Run progress chips still follow the preparation steps (**Info**, **Reproject**, **Merge**, **Crop**, **Hillshade**, **DEM**, **Map**), which you can turn on or off.

The [Analysis Suite](Analysis-Suite) — **Generate DEM**, **Hillshade**, **Contours**, **Slope**, **Depressions**, **Vegetation**, **Advanced ▾** Whitebox tools, sliders, **Compare**, and the template ticks — is available in Expert mode once **Build map file** is green.

Screenshots on this page are from an earlier version; labels may differ in 1.5.5. A 1.5.5 screenshot of the analysis row still needs capturing.

## Where to find it
Set **Expert mode** to **On** in the top bar.

## Steps

**1. Switch to Expert.**
![Expert mode with callouts 1-6: mode switch, step strip, the tabs, the crop tool, Align, Start](images/advanced-overview-annotated.png)
*A few labels in the screenshot may differ; the names below are the ones in the app.*
1. **Expert mode: On** is selected.
2. The **Run progress** chips in the left panel show each step's state: ○ off, ● on and waiting, ◌ queued, a turning circle (◐ ◓ ◑ ◒) running, ✔ done, ✖ failed, – skipped. Click a chip to jump to its tab. What each color means, including the top step bar, is in [Getting started](Getting-Started#what-the-colors-mean).
3. The process tabs: **Map**, **Reproject**, **Merge/Crop**, **Hillshade**, and **Raster DEM** (with an optional **DEM** step after Hillshade).
4. **Crop** in the map toolbar lets you draw a crop box or polygon on the map, once tiles are selected with **① Select area** ([Crop and map types](Crop-and-Map-Types), [Merge and crop](Merge-and-Crop)).
5. **Align** in the map toolbar makes a quick hillshade and lays it over the basemap with the tile outlines.
6. **③ LiDAR analysis** (or **▶ Start** on the last tab) runs every preparation step that's switched on. Analysis tools and **④ Build map file** come after that — see [Analysis Suite](Analysis-Suite).

**2. Set the Expert-only Process options.**
![Map tab in Expert mode with callouts 1-5 on the map step, Detect buildings, the UTM guard and Copy prepared LAZ](images/advanced-map-advanced-options-annotated.png)
These only show in Expert:
1. **Make the orienteering map**: uncheck it to prepare data only (reproject, crop, hillshade) without making a map.
2. Use **Align** in the map toolbar to check whether the files sit in the right place.
3. **Detect buildings (experimental pullauta feature)**: off by default.
4. **Only run on UTM in meters (guard)**: blocks feet and lat/lon files when Reproject is off.
5. **Copy prepared LAZ to output folder**: keeps the reprojected/cropped LAZ next to the maps.

In both modes, the Map tab's **▸ Show advanced options** also has **Keep working files** (off: the work files are deleted after a run) and **Detect lakes and ponds (blue water)** (on), with the rest listed in [Simple mode](Simple-Mode#options).

**3. Work through the tabs.** Each run-step tab has **Next ▸** at the bottom (Enter does the same), and on the last run-step tab (Hillshade, in Expert mode) it becomes **▶ Start**. The run-step tabs are [Reproject to UTM](Reproject-to-UTM), [Merge and crop](Merge-and-Crop) and [Hillshade](Hillshade). [Map generation](Map-Generation) stays on the first tab. [Raster DEM](#raster-dem) is a tools tab: it has **Generate DEM** at the top, not Start, and Next or Enter there never starts a run.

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
| Info | **Info / CRS…** button | – | [File info and CRS](File-Info-and-CRS) |
| Reproject | Reproject to UTM before processing | On | [Reproject to UTM](Reproject-to-UTM) |
| Merge/Crop | Merge all tiles into one file · Crop to extent (CRS after reprojection): | Off · Off | [Merge and crop](Merge-and-Crop) |
| Hillshade | Make hillshade (ground DEM → PNG + world file) | Off | [Hillshade](Hillshade) |
| DEM (optional) | Make a DEM after each run (expert DEM step) | Off | [DEM generation](DEM-Generation) |
| Map | Make the orienteering map | On | [Map generation](Map-Generation) |
| Map (advanced) | Detect buildings (experimental pullauta feature) | Off | [Map generation](Map-Generation) |
| Map (advanced) | Only run on UTM in meters (guard) | On | this page |
| Map (advanced) | Copy prepared LAZ to output folder | Off | this page |
| Map (advanced) | Keep working files | Off | [Simple mode](Simple-Mode#options) |
| Map (advanced) | Detect lakes and ponds (blue water) | On | [Crop and map types](Crop-and-Map-Types#lakes-and-ponds) |

## Notes and tips
- Before reprojecting, **Start** checks that each file's CRS fits where its data lies. A wrong header stops the run with a suggested CRS ([US State Plane data](US-State-Plane-Data)).
- Each tab shows the essential settings first. **▸ Show advanced options** shows the rest and says how many values you changed from the defaults.
- **View ▾ › Theme** picks **Same as system**, **Light** or **Dark**.

![Expert mode in the dark theme, with a finished tile over OpenStreetMap](images/dark-theme-advanced.png)

## Raster DEM
In Expert mode, the left panel also has a **Raster DEM** tab. **Generate DEM** makes one GeoTIFF elevation grid and one hillshade from the LiDAR files you added, into the results folder you are looking at (or the newest results folder that already holds a map), and adds that DEM to the Raster DEM list. **Generate DEM** and **Grid size (m)** sit at the top of the tab; there is no Start button here. After it finishes, **Open folder** shows those files. An optional **DEM** step on the Run progress strip (off by default) makes the DEM after each map run; tick **Make a DEM after each run (expert DEM step)** or click the chip. **Download WhiteboxTools…** can fetch WhiteboxTools if you want contours from a DEM; a progress window runs during the download, and a failed download offers Retry. DEM files stay separate from LiDAR and are never sent to pullauta. Details: [DEM generation](DEM-Generation) and [DEMs and Karttapullautin](DEMs-and-Karttapullautin#3-generate-dem).

![Expert mode in v1.5.3: the DEM chip after Hillshade, and Generate DEM with Grid size on the Raster DEM tab (no Start button)](images/v152-expert-dem-step.png)

Turning Expert mode on can show a **Faster Expert runs** tip if slower options (hillshade, fine contours, merge, and similar) are already on. You can keep them, or turn these off. The same advice is available any time from **Process options › … › Optimize for speed…**.

![Faster Expert runs tip when switching to Expert](images/v145-advanced-advice.jpg)

## See also
[Simple mode](Simple-Mode) · [Settings and options](Settings-and-Advanced-Options) · [Large areas](Large-Areas)
