# Simple Mode

Runs **Karttapullautin only** on the ticked files, with safe defaults. Use it for your first maps.

## Where to find it
The **Simple** button at the top left of the window, next to **Advanced**. The selected mode has a ✓ and is filled with the accent color. The app remembers your choice, and the first launch opens in Simple.

## Steps

**1. Switch to Simple and check the Map tab.**
![Simple mode Map tab with numbered callouts 1-9 on the mode switch, hint, contour interval, completion pop-up, re-process, form lines, pullauta box, Download latest and the advanced options toggle](images/simple-map-tab-annotated.png)
In Simple mode only the **Map** step chip and the **Map** tab are shown.
1. **✓ Simple** is the selected mode.
2. The hint **runs Karttapullautin only** confirms what Start will do.
3. **Contour interval (m):** 5 by default.
4. **Show completion pop-up** shows the Finished window at the end.
5. **Re-process tiles that already have output (old files → backup folder)** runs finished tiles again.
6. **Form lines:** Off / Normal (pullauta default) / Extra in flat areas.
7. The **pullauta** box shows the installed pullauta version and its path.
8. **Download latest** gets the newest pullauta release.
9. **▸ Show advanced options** opens the rest of the settings (step 2).

**2. (Optional) Open the advanced options.**
![Map tab advanced options in Simple mode with callouts 1-9: Processes, plain DXF, open folder, verbose log, elevation and form line settings, pullauta defaults, Edit ini, Reset ini, Work folder](images/simple-map-advanced-options-annotated.png)
These are the same in both modes. Most people never need them.
1. **Processes:** how many tiles pullauta works on at once.
2. **Write plain .dxf files (output_dxf=1)**: on by default.
3. **Open output folder when done**: off by default.
4. **Verbose (raw) log** shows pullauta's own output in the log.
5. **Elevation and form lines (pullauta ini)**: fine-tuning. Hover over a field for help.
6. **pullauta defaults** resets those fields.
7. **Edit ini…** opens pullauta's settings file for expert edits.
8. **Reset ini** goes back to the app's default ini.
9. **Work folder** opens the app's working folder.

**3. Add files and press ▶ Start.** See [Getting Started](Getting-Started) for the full walkthrough with screenshots of the run and the Finished pop-up.

## What Simple does for you
- **Feet or lat/lon files** are reprojected to UTM in meters automatically before mapping. Each tile gets its own UTM zone, and X/Y and Z go from feet to meters. Simple always uses these built-in defaults, never the hidden Advanced settings. The Finished pop-up says how many files were reprojected.
- **Wrong header CRS:** if a file's CRS puts it somewhere its coordinates can't be, the **CRS check** dialog stops the run and offers the CRS that fits ([US State Plane data](US-State-Plane-Data)).
- **Metric non-UTM grids** (for example Montana State Plane in meters, ETRS-TM35FIN, SWEREF99 TM) run as they are, without a question.
- **No CRS at all:** the **UTM check** dialog warns that the units can't be checked (**Cancel** / **Run anyway**). To set the CRS, use Advanced → Reproject → **Source CRS**.

## Options
| Label | What it does | Default |
|---|---|---|
| Contour interval (m): | Contour interval in meters. Choose 1, 2, 2.5, 5 or 10, or type a value. "5 m suits pullauta's form lines best." | 5 |
| Form lines: | **Off** (contours at half the interval, no form lines), **Normal (pullauta default)**, **Extra in flat areas** (more form lines). | Normal (pullauta default) |
| Show completion pop-up | Shows the Finished window with the output list. | On |
| Re-process tiles that already have output (old files → backup folder) | Runs finished tiles again and backs up their old files. | Off |
| Processes: | Tiles processed in parallel. | Number of CPU cores, at most 4 |
| Write plain .dxf files (output_dxf=1) | Writes `.dxf` as well as `.dxf.bin`. | On |
| Open output folder when done | Opens the folder after a run. | Off |
| Verbose (raw) log | Shows pullauta's own messages. | Off |

## Notes and tips
- Simple and Advanced are the same program. Switching only hides or shows controls, and no setting is reset. Settings you made in Advanced (reproject, clip, hillshade) are kept but **ignored** in Simple.
- In Simple, the map preview shows tile outlines and finished maps, with **Layers ▾**, **Opacity** and **Fit**.

## See also
[Advanced Mode](Advanced-Mode) · [Map Generation](Map-Generation) · [Settings and Advanced Options](Settings-and-Advanced-Options)
