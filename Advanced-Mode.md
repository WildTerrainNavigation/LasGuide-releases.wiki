# Expert mode

Shows the full LiDAR preparation workflow: **Info → Reproject → Merge → Crop → Hillshade → DEM (optional) → Map**, plus the [Analysis Suite](Analysis-Suite). You can turn each preparation step on or off.

```mermaid
flowchart TD
    on[Expert mode: On] --> bar[Select area → Extract map data → LiDAR analysis → Build map file]
    bar --> prep[Left panel: Info, Reproject, Merge/Crop, Hillshade, Raster DEM, Map]
    bar --> analysis[Analysis menu and Layers picker: Generate DEM, Hillshade, Contours, Slope, Depressions, Vegetation, Compare]
    analysis --> templates[Template ticks and Fight 411]
    templates --> out["Build map file: .omap and .ocd"]
    on --> advice[Faster Expert runs tip if slower options are already on]
```

![The Tune pane after LiDAR analysis, with Compare open](images/screens/tune-pane.png)
*The Tune pane after LiDAR analysis, with Compare open. Vegetation stays pinned: **Default**, **More runnable** and **Less runnable**, the density bar, **Green opacity**, and **Save for Make map** / **Revert**. The left pane is **Before**, drawn on the OpenStreetMap basemap; the right pane is **Vegetation**, the same picture with the vegetation greens. The status line says to tune the layers, then press Make map.*

## Where to find it

Set **Expert mode** to **On** in the top bar, or choose **Analysis › Switch to Expert for analysis tools**.

Turning Expert mode on can show a **Faster Expert runs** tip if slower options (for example a multidirectional hillshade or 0.2 m detail contours) are already on. You can keep them, or turn these off. The same advice is available any time from **Process options › … › Optimize for speed…**.

![Faster Expert runs, shown when you switch Expert mode on with slower options already on (multidirectional hillshade, 0.2 m detail contours)](images/faster-expert-runs-dialog-light.png)
***Faster Expert runs**, shown when you switch Expert mode on with slower options already on (multidirectional hillshade, 0.2 m detail contours). **Turn these off** gives a quicker first run; **Keep them** leaves your choices. **Don't advise again** stops the message.*

## Steps

The step bar is **① Select area** → **② Extract map data** → **③ LiDAR analysis** → **④ Build map file**, then **Scale**, **Declination…**, the **symbol set** list, and **Map files**.

1. The **Run progress** chips in the left panel show each step's state. Click a chip to jump to its tab. What each color means is in [Getting started](Getting-Started#what-the-colors-mean).
2. The process tabs: **Map**, **Reproject**, **Merge/Crop**, **Hillshade**, and **Raster DEM**.
3. **Crop** / **Change area…** in the map toolbar or Merge/Crop tab lets you draw a crop box or polygon on the map, once tiles are selected with **① Select area**. → [Crop and map types](Crop-and-Map-Types)
4. **③ LiDAR analysis** runs the switched-on preparation steps and the map engine. The [Analysis Suite](Analysis-Suite) tools appear in the Layers picker at the top of the right panel once **④ Build map file** is the current step (the **Analysis** menu always works).
4a. **Tuning (optional).** The map is finished with the default settings in Beginner and Expert. The tuning suite opens only if you choose **Open tuning suite**, or **Back to tune** in the preview. A blue **Make map** button does the same as ④ Build map file and shows a preview; **Save** in the preview keeps the map file. → [The workflow](Workflow#5-lidar-analysis-and-in-basic-make-map)
5. **④ Build map file** writes the `.omap` and, unless you turn it off, the `.ocd`.

Expert-only Map options include **Make the map (pullauta)** (uncheck it to prepare data only), **Detect buildings (experimental pullauta feature)** (off), **Only run on UTM in meters (guard)**, and **Copy prepared LAZ to output folder**.

Each run-step tab has **Next ▸** at the bottom (Enter does the same), and on the last run-step tab it becomes **▶ Start**. [Raster DEM](#raster-dem) is a tools tab: it has **Generate DEM** at the top, not Start.

**Cancel** stops the run cleanly. A cancelled run is never reported as a success.

## Options

| Step / tab | Main switch | Default | Page |
|---|---|---|---|
| Info | **Info / CRS…** button | – | [File info and CRS](File-Info-and-CRS) |
| Reproject | Reproject to UTM before processing | On | [Reproject to UTM](Reproject-to-UTM) |
| Merge/Crop | Merge all tiles into one file · Crop to extent | Off · Off | [Merge and crop](Merge-and-Crop) |
| Hillshade | Make hillshade (ground DEM → PNG + world file) | Off | [Hillshade](Hillshade) |
| DEM (optional) | Make a DEM after each run (expert DEM step) | Off | [DEM generation](DEM-Generation) |
| Map | Make the map (pullauta) | On | [Map generation](Map-Generation) |
| Map (advanced) | Detect buildings (experimental pullauta feature) | Off | [Map generation](Map-Generation) |
| Map (advanced) | Only run on UTM in meters (guard) | On | this page |
| Map (advanced) | Copy prepared LAZ to output folder | Off | this page |
| Map (advanced) | Keep working files | Off | [Project files and folders](Project-Files-and-Folders) |
| Map (advanced) | Detect lakes and ponds (blue water) | On | [Crop and map types](Crop-and-Map-Types#lakes-and-ponds) |
| Analysis | Generate DEM, Hillshade, Contours, Slope, Depressions, Vegetation, Compare | After Build map file is the current step | [Analysis Suite](Analysis-Suite) |

## Raster DEM

In Expert mode, the left panel also has a **Raster DEM** tab. **Generate DEM** writes a bare-earth GeoTIFF, a hillshade, and (if **Also make slope map** is on) a slope picture. **Generate DEM** and **Grid size (m)** sit at the top of the tab; there is no Start button here. After it finishes, **Open folder** shows those files. An optional **DEM** step on the Run progress strip (off by default) makes the DEM after each map run. **Files › Settings…** / **WhiteboxTools…** can fetch WhiteboxTools if you want contours from a DEM. DEM files stay separate from LiDAR and are never sent to pullauta. Details: [DEM generation](DEM-Generation). The same action is also on the [Analysis](Analysis-Suite) row.

## Notes and tips

- Before reprojecting, **Start** checks that each file's CRS fits where its data lies. A wrong header stops the run with a suggested CRS ([US State Plane data](US-State-Plane-Data)).
- Each tab shows the essential settings first. **▸ Show advanced options** shows the rest and says how many values you changed from the defaults.
- **View ▾ › Theme** picks **Same as system**, **Light** or **Dark**.
- Full menus, including **New window** and **Windows**: [Menus](Menus).

## See also

[Simple mode](Simple-Mode) · [Analysis Suite](Analysis-Suite) · [Layers](Layers) · [Settings and options](Settings-and-Advanced-Options) · [Large areas](Large-Areas) · [Getting started](Getting-Started)
