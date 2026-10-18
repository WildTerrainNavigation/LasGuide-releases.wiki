# Advanced Mode

Shows the full LiDAR preparation workflow: **Info → Reproject → Merge → Clip → Hillshade → Map**. You can turn each step on or off.

## Where to find it
The **Advanced** button at the top left.

## Steps

**1. Switch to Advanced.**
![Advanced mode with callouts 1-6: Advanced button, step strip, the four tabs, Draw clip, Browser, Start](images/advanced-overview-annotated.png)
1. **✓ Advanced** is selected.
2. The **step strip** has one chip per step: ○ off, ● on and waiting, a turning circle (◐ ◓ ◑ ◒) running, ✔ done, with a count. Click a chip to jump to its tab.
3. Four tabs: **Map**, **Reproject**, **Merge/Clip**, **Hillshade**.
4. **Draw clip** in the map toolbar lets you drag a clip box on the map ([Merge and Clip](Merge-and-Clip)).
5. **Browser** opens the alignment check in your web browser.
6. **▶ Start** runs every step that's switched on.

**2. Set the Advanced-only Map options.**
![Map tab in Advanced mode with callouts 1-5 on Run pullauta, Open alignment map, Detect buildings, the UTM guard and Copy prepared LAZ](images/advanced-map-advanced-options-annotated.png)
These only show in Advanced:
1. **Run pullauta (map step)**: uncheck it to prepare data only (reproject, clip, hillshade) without making a map.
2. **Open alignment map in browser after run**: opens the web alignment check when the run ends.
3. **Detect buildings (experimental pullauta feature)**: off by default.
4. **Only run on UTM in metres (guard)**: blocks feet and lat/lon files when Reproject is off.
5. **Copy prepared LAZ to output folder**: keeps the reprojected/clipped LAZ next to the maps.

**3. Work through the tabs.** Each tab has **Next ▸** at the bottom (Enter does the same), and on the last visible step it becomes **▶ Start**. The tab pages are [Reproject to UTM](Reproject-to-UTM), [Merge and Clip](Merge-and-Clip), [Hillshade](Hillshade) and [Map Generation](Map-Generation).

**4. Press ▶ Start and follow the chips.**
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
| Merge/Clip | Merge all tiles into one file · Clip to extent (CRS after reprojection): | Off · Off | [Merge and Clip](Merge-and-Clip) |
| Hillshade | Make hillshade (ground DEM → PNG + world file) | Off | [Hillshade](Hillshade) |
| Map | Run pullauta (map step) | On | [Map Generation](Map-Generation) |
| Map (advanced) | Detect buildings (experimental pullauta feature) | Off | [Map Generation](Map-Generation) |
| Map (advanced) | Only run on UTM in metres (guard) | On | this page |
| Map (advanced) | Copy prepared LAZ to output folder | Off | this page |
| Map | Open alignment map in browser after run | Off | [File Info and CRS](File-Info-and-CRS) |

## Notes and tips
- Before reprojecting, **Start** checks that each file's CRS fits where its data lies. A wrong header stops the run with a suggested CRS ([US State Plane data](US-State-Plane-Data)).
- Each tab shows the essential settings first. **▸ Show advanced options** shows the rest and says how many values you changed from the defaults.
- The app follows your system's light or dark setting.

![Advanced mode in the dark theme, with a finished tile over OpenStreetMap](images/dark-theme-advanced.png)

## See also
[Simple Mode](Simple-Mode) · [Settings and Advanced Options](Settings-and-Advanced-Options) · [Large Areas](Large-Areas)
