# Simple mode

In LasGuide 1.5.5, Simple mode (**Expert mode: Off**) walks you through five tasks: **Find LiDAR**, **Extract map data**, **Make map**, **Adjust map**, and **Output**. The app remembers your choice, and the first launch opens with Expert mode off.

**Make map** always uses the default templates: hillshade, map image, 0.2 m contours, and field check notes. There is no template checklist in Simple mode, and the Analysis Suite stays in Expert mode (the message is **Switch to Expert for analysis tools**). **Extract map data** downloads OpenStreetMap for this area; you can skip it, and the map is still made. With **Work offline** on, that download is skipped. **Adjust map** shows a live preview square (200, 400, 600 or 800 m).

The rest of this page still describes the Map tab options and the automatic reprojection rules, with screenshots from an earlier version. Some labels in those pictures (including "Basic mode") may differ from 1.5.5. For analysis tools, Compare, and the Expert template ticks, see [Analysis Suite](Analysis-Suite) and [Expert mode](Advanced-Mode).

## Where to find it
Set **Expert mode** to **Off** in the top bar. The app remembers your choice, and the first launch opens with Expert mode off.

## Steps

**1. Switch to Basic and check the Map tab.**
![Basic mode Map tab with numbered callouts 1-10 on the mode switch, hint, contour interval, Finished window option, re-process, cores line, form lines, pullauta box, Download latest and the advanced options toggle](images/simple-map-tab-annotated.png)
In Simple mode the task list and the **Map** step chip and the **Map** tab are shown. A few labels in the screenshot may differ; the names below are the ones in the app.
1. **Expert mode: Off** is the selected mode.
2. The hint line in the screenshot is gone. Hover over the mode control for the same tip: *from LiDAR files to a map in one click, with safe defaults*.
3. **Contour interval (m):** 5 by default.
4. **Show the Finished window after a run**: on by default.
5. **Re-process tiles that already have a map** runs finished tiles again. Their old files are moved to a backup folder first.
6. **Using N of M cores** shows how many tiles pullauta works on at once, out of your PC's CPU cores.
7. **Form lines:** Off / Normal (pullauta default) / Extra in flat areas.
8. The **pullauta** box shows the installed pullauta version and its path.
9. **Download latest** gets the newest pullauta release.
10. **▸ Show advanced options** opens the rest of the settings (step 2). Here it's open, so it reads **▾ Hide advanced options**.

**2. (Optional) Open the advanced options.**
![Map tab advanced options in Basic mode with callouts 1-10: CPU cores, the cores line, DXF files, open folder, detailed log, elevation and form line settings, pullauta defaults, Edit ini, Reset ini, Work folder](images/simple-map-advanced-options-annotated.png)
These are the same in both modes. Most people never need them.
1. **CPU cores to use:** how many tiles pullauta works on at once. The app sets it for your PC. Type or pick another number to override it.
2. **Using N of M cores** updates as you change **CPU cores to use:**.
3. **Also keep DXF files (the .omap has them)**: off by default. The `.dxf` files are always made in the work folder; tick this to keep them in the output folder too.
4. **Open output folder when done**: off by default.
5. **Detailed log** shows pullauta's own output in the log.
6. **Elevation and form lines (pullauta ini)**: fine-tuning. Hover over a field for help.
7. **pullauta defaults** resets those fields.
8. **Edit ini…** opens pullauta's settings file for expert edits.
9. **Reset ini** goes back to the app's default ini.
10. **Work folder** opens the app's working folder.

> *Using N of M cores* sits on its own line under the CPU cores box, so the value boxes stay visible at the default panel width.

In 1.5.5 the **Cliff angle** control is on the panel in Simple mode as well as Expert. The current list also has options the screenshot doesn't show: **Keep working files**, **Rotation popup after saving .omap**, **Map scale bar as 1:N too**, **Detect lakes and ponds (blue water)**, **Add OpenStreetMap roads and water (ISOM)** and **0.2 m detail contours (template PNG)**. See the table below.

**3. Add files and run the Simple tasks through to Output**, or in an older layout press the map-run control. See [Getting started](Getting-Started) for the walkthrough. Screenshots of the five-task Simple mode still need capturing on a 1.5.5 build.

## What Simple does for you
- **Feet or lat/lon files** are reprojected to UTM in meters automatically before mapping. Each tile gets its own UTM zone, and X/Y and Z go from feet to meters. Simple always uses these built-in defaults, never the hidden Expert settings. The Finished window says how many files were reprojected.
- **Feet data never runs as-is.** Simple mode doesn't offer **Run anyway** for data in US survey feet, international feet, or with a wrong header. It reprojects the data, or it stops and asks.
- **Wrong header CRS:** if a file's CRS puts it somewhere its coordinates can't be, the **CRS check** dialog stops the run and offers the CRS that fits ([US State Plane data](US-State-Plane-Data#wrong-header-crs)):

  ![CRS check dialog in Basic mode with callouts 1-3: the message, Use EPSG:2271 and Cancel. There is no Run anyway button](images/crs-check-dialog-annotated.png)
  1. The message names the file, its header CRS and the CRS its coordinates fit. The last line says Basic mode can't run feet data as it is.
  2. **Use EPSG:2271** uses the CRS that fits for this run. This is almost always right.
  3. **Cancel** stops so you can check the data.
- **Metric non-UTM grids** (for example Montana State Plane in meters, ETRS-TM35FIN, SWEREF99 TM) run as they are, without a question.
- **No CRS at all:** the **UTM check** dialog warns that the units can't be checked (**Cancel** / **Run anyway**). To set the CRS, use Expert → Reproject → **Source CRS**.

## Options
| Label | What it does | Default |
|---|---|---|
| Contour interval (m): | Contour interval in meters. Choose 1, 2, 2.5, 5 or 10, or type a value. "5 m suits pullauta's form lines best." | 5 |
| Form lines: | **Off** (contours at half the interval, no form lines), **Normal (pullauta default)**, **Extra in flat areas** (more form lines). | Normal (pullauta default) |
| Show the Finished window after a run | Shows the Finished window with the output list. | On |
| Re-process tiles that already have a map | Runs finished tiles again and backs up their old files. | Off |
| CPU cores to use: | Tiles processed in parallel. Shown as *Using N of M cores*. | About one less than your CPU cores, limited by memory (about 2 GB per process) |
| Also keep DXF files (the .omap has them) | Keeps the `.dxf` files in the output folder as well as in the `.omap`. | Off |
| Keep working files | Keeps the work files after a run. When off they're deleted. | Off |
| Rotation popup after saving .omap | Shows the map rotation (declination) after the `.omap` is saved. | On |
| Map scale bar as 1:N too | Shows the map preview's scale bar as a 1:N ratio as well. | Off |
| Detect lakes and ponds (blue water) | Finds water in the LiDAR and shows it in blue. | On |
| Add OpenStreetMap roads and water (ISOM) | Adds OSM roads, paths, buildings and water as ISOM layers. Needs internet. | On |
| 0.2 m detail contours (template PNG) | Makes an extra detail-contour template. | Off |
| Open output folder when done | Opens the folder after a run. | Off |
| Detailed log | Shows pullauta's own messages. | Off |

## Menus in Basic

The top menus are **Files / View / Help**. In Basic they show the everyday entries, including **Files › Work offline**, **View › Find LiDAR…**, **Help › User guide**, **Help › Support LasGuide** and the usage-count items. Expert mode adds **Check file origin…** and **Check data sources…** (Files), **New window** and **Windows** (View), and **Copy diagnostics** and **Open logs folder** (Help). **Open logs folder** also sits on the step bar in both modes. Full list: [Menus](Menus).

![Files menu in Basic mode](images/menu-files-basic.jpg)
*The Files menu. **Save legend & title block…** in this screenshot has since been removed; the title block and legend are now part of the map file.*

## Notes and tips
- Basic and Expert are the same program. Switching only hides or shows controls, and no setting is reset. Settings you made in Expert (reproject, crop, hillshade) are kept but **ignored** in Basic.
- In Basic, the map preview shows tile outlines and finished maps. The map toolbar has the basemap list, **Layers**, **Opacity**, **Fit** and **Clear all**. **① Select area** sits on the step bar. Expert mode adds **Hillshade overlay**, **Align**, **Box / Polygon**, **Crop**, **Clear crop** and **Undo crop**. Map layers are switched in the **Layers** panel on the right. Full list: [Menus](Menus#map-toolbar).

## See also
[Expert mode](Advanced-Mode) · [Map generation](Map-Generation) · [Settings and options](Settings-and-Advanced-Options)
