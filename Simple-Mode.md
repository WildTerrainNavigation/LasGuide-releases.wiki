# Simple mode (Expert mode Off)

The everyday path: from LiDAR files or Find LiDAR to a map, with safe defaults. The map engine is **pullauta**. Use this for your first maps. Analysis tools, reproject, merge/crop, hillshade and Raster DEM stay hidden until you turn Expert mode on.

These pages describe LasGuide **1.6.2**. Some screenshots are from earlier versions and say so.

```mermaid
flowchart TD
    off[Expert mode: Off] --> bar[Find LiDAR → Extract map data → Make map → Adjust map → Output]
    bar --> defaults[Default templates every build: hillshade, map image, 0.2 m contours, field check notes]
    defaults --> out[".omap and .ocd"]
    off --> analysis[Analysis menu: Switch to Expert for analysis tools]
```

![LasGuide 1.6.2 on first launch with Expert mode off](images/main-start-card-light.png)
*LasGuide 1.6.2 on first launch with Expert mode off. The How to start card offers three ways in: **Find area on map**, **Use my own LiDAR files** and **Find LiDAR for an area**. OpenStreetMap shows behind it. Taken from LasGuide 1.6.2 on a Linux test machine with sample data (Helsingborg). The window looks the same on Windows and Mac.*

## Where to find it

Set **Expert mode** to **Off** in the top bar. The app remembers your choice, and the first launch opens with Expert mode off.

## Steps

The step bar is **① Find LiDAR** → **② Extract map data** → **③ Make map** → **④ Adjust map** → **⑤ Output**, then **Declination…** and **Map files**.

Only the **Map** step chip and the **Map** tab are shown in the left panel.

1. **Contour interval (m):** 5 by default.
2. **Show the Finished window after a run**: on by default.
3. **Re-process tiles that already have a map** runs finished tiles again. Their old files are moved to a backup folder first.
4. **Using N of M cores** shows how many tiles pullauta works on at once.
5. **Form lines:** Off / Normal (pullauta default) / Extra in flat areas.
6. **Download latest** gets the newest pullauta release.
7. **▸ Show advanced options** opens the rest of the settings: CPU cores, **Also keep DXF files**, **Keep working files**, **Detect lakes and ponds**, **Add OpenStreetMap roads and water (ISOM)**, **0.2 m detail contours**, **Edit ini…**, **Reset ini**, **Work folder**, and similar. Most people never need them.

Then add files or use Find LiDAR, and press **③ Make map**. In 1.5.6 Basic mode carries straight on from the LiDAR step to the map file; only Expert mode pauses for the analysis tools. → [The workflow](Workflow). See [Getting started](Getting-Started) for the walkthrough.

## What Simple mode does for you

- **Feet or lat/lon files** are reprojected to UTM in meters automatically before mapping. Each tile gets its own UTM zone, and X/Y and Z go from feet to meters. Simple mode always uses these built-in defaults, never the hidden Expert settings. The Finished window says how many files were reprojected.
- **Feet data never runs as-is.** Simple mode doesn't offer **Run anyway** for data in US survey feet, international feet, or with a wrong header. It reprojects the data, or it stops and asks.
- **Wrong header CRS:** if a file's CRS puts it somewhere its coordinates can't be, the **CRS check** dialog stops the run and offers the CRS that fits. There is no **Run anyway** button in this mode.
- **Metric non-UTM grids** (for example Montana State Plane in meters, ETRS-TM35FIN, SWEREF99 TM) run as they are, without a question.
- **No CRS at all:** the **UTM check** dialog warns that the units can't be checked (**Cancel** / **Run anyway**). To set the CRS, use Expert → Reproject → **Source CRS**.
- Templates for the map file are always the defaults (hillshade, map image, 0.2 m contours, field check notes). There is no checklist in this mode. → [Analysis Suite](Analysis-Suite)

## Options

| Label | What it does | Default |
|---|---|---|
| Contour interval (m): | Contour interval in meters. Choose 1, 2, 2.5, 5 or 10, or type a value. "5 m suits pullauta's form lines best." | 5 |
| Form lines: | **Off**, **Normal (pullauta default)**, **Extra in flat areas**. | Normal (pullauta default) |
| Show the Finished window after a run | Shows the Finished window with the output list. | On |
| Re-process tiles that already have a map | Runs finished tiles again and backs up their old files. | Off |
| CPU cores to use: | Tiles processed in parallel. Shown as *Using N of M cores*. | About one less than your CPU cores, limited by memory |
| Also keep DXF files (the .omap has them) | Keeps the `.dxf` files in the output folder as well as in the `.omap`. | Off |
| Keep working files | Keeps the work files after a run. When off they are tidied. → [Project files and folders](Project-Files-and-Folders) | Off |
| Rotation popup after saving .omap | Shows the map rotation (declination) after the `.omap` is saved. | On |
| Detect lakes and ponds (blue water) | Finds water in the LiDAR and shows it in blue. | On |
| Add OpenStreetMap roads and water (ISOM) | Adds OSM roads, paths, buildings and water as ISOM layers. Needs internet. | On |
| 0.2 m detail contours (template PNG) | Makes an extra detail-contour template. | On as a default export template in 1.6.2 everyday builds |
| Open output folder when done | Opens the folder after a run. | Off |
| Detailed log | Shows pullauta's own messages. | Off |

## Menus in Simple mode

The top menus are **Files / View / Analysis / Help**. They show the everyday entries, including **Files › Work offline**, **Files › Clean up working files**, **View › Find LiDAR…**, **Analysis › Switch to Expert for analysis tools**, **Help › User guide** and the usage-count items. Expert mode adds the file checks, New window / Windows, the CREATE analysis tools, and diagnostics. **Open logs folder** also sits on **Map files ▾**. Full list: [Menus](Menus).

![Files menu, Expert mode off](images/menu-files-simple-1-6-2.png)
*Files menu, Expert mode off: includes **Save** (Ctrl+S) and **Save As…**; the file checks are hidden.*

## Notes and tips

- Simple and Expert are the same program. Switching only hides or shows controls, and no setting is reset. Settings you made in Expert (reproject, crop, hillshade) are kept but **ignored** in Simple mode.
- Map layers are switched in the [Layers](Layers) panel on the right. The basemap list is on the map toolbar.

## See also

[Getting started](Getting-Started) · [Expert mode](Advanced-Mode) · [Finding LiDAR](Finding-LiDAR) · [Menus](Menus) · [Map generation](Map-Generation) · [Settings and options](Settings-and-Advanced-Options)
