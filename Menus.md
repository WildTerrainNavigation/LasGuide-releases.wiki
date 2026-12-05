# Menus and toolbar

The top bar has four menus — **Files**, **View**, **Analysis** and **Help** — plus the **Expert mode** switch. **SUPPORT LASGUIDE** sits on the right when support is available.

With **Expert mode: Off** some Expert-only items are hidden. They come back when you turn Expert mode on. LasGuide remembers your choice.

These pages describe LasGuide **1.6.2**. Some screenshots are from earlier versions and say so.

![LasGuide 1.6.2 on first launch with Expert mode off](images/main-start-card-light.png)
*LasGuide 1.6.2 on first launch with Expert mode off. The How to start card offers three ways in: **Find area on map**, **Use my own LiDAR files** and **Find LiDAR for an area**. OpenStreetMap shows behind it. Taken from LasGuide 1.6.2 on a Linux test machine with sample data (Helsingborg). The window looks the same on Windows and Mac.*

![Expert mode on, after a vegetation analysis](images/main-expert-tune-light.png)
*Expert mode on, after a vegetation analysis. The step bar reads **Select area, Extract map data, LiDAR analysis, Build map file**. The Layers pane on the right holds **Undo**, **Redo**, **Export as template**, the state line (**Changed, not saved**) and the Tune controls. The log line at the bottom shows a test folder. Taken from LasGuide 1.6.2 on a Linux test machine with sample data (Helsingborg). *

## Toolbar

| Control | What it does |
|---|---|
| **Files ▾** | New, open, recent or save a project; add `.laz`/`.las` files or a folder; run Extract map data again; rerun at a different scale; open the output folder; clean up working files or old projects; work offline; free up space; Settings; Exit; and (in Expert mode) the file checks. |
| **View ▾** | Show or hide panels, zoom to your area, theme, text size, language, collapse or expand sections, close Compare, **Find LiDAR…**, and (in Expert mode) New window / Windows. |
| **Analysis ▾** | In Expert mode: Generate DEM, Hillshade, Contours, Slope, Depressions and Vegetation. In Expert mode Off this one item switches Expert mode on. → [Analysis Suite](Analysis-Suite) |
| **Help ▾** | About LasGuide, user guide, Support LasGuide, report a problem, suggest a feature, usage counts, and (in Expert mode) diagnostics and the logs folder. → [Help menu](Help-Menu) |
| **Expert mode: Off / On** | Off is the everyday path: from LiDAR or Find LiDAR to a map with safe defaults (Find LiDAR → Extract map data → Make map → Adjust map → Output). On shows every step and option (reproject, merge/crop, hillshade, Raster DEM, analysis tools). |
| **SUPPORT LASGUIDE** | Opens the PayPal Donate page (one-time, monthly or yearly). Hidden when support is not available. Same action as **Help › Support LasGuide**. LasGuide stays free for non-commercial use. |

The numbered steps, plus **Declination…** and **Map files**, sit on the [step bar](#step-bar) under this toolbar, not on the top bar.

## Step bar

**Expert mode Off** uses five everyday tasks:

**① Find LiDAR** → **② Extract map data** → **③ Make map** → **④ Adjust map** → **⑤ Output**, then **Declination…** and **Map files**.

**Expert mode On** uses four expert steps:

**① Select area** → **② Extract map data** → **③ LiDAR analysis** → **④ Build map file**, then **Scale**, **Declination…**, the **symbol set** list, and **Map files**.

| Control | What it does |
|---|---|
| **Declination…** | Magnetic north here today, and how to turn the map to it in OpenOrienteering Mapper (uses the last saved `.omap`, else the map centre). |
| **Scale** (Expert) | The map type / scale for this run (for example Forest 1:7,500). Change it here, then use **Files › Rerun at a different scale…** to run again on already prepared LiDAR. |
| **Symbol set** (Expert) | The symbol set written into the map file. It follows the scale until you pick one. |
| **Map files** | Opens the finished map files from the last run (grey until a map exists). The **▾** next to it opens a short menu: **Results folder**, **Logs folder**, and **Vegetation preview…**. |

![Map files ▾](images/menu-map-files-1-6-2.png)
*Map files ▾: **Results folder**, **Logs folder** and **Vegetation preview…**. **Logs folder** can be opened before a map is made; **Results folder** and **Vegetation preview…** stay grey until a map has been made, and Vegetation preview also needs the vegetation picture from that run. Taken from LasGuide 1.6.2 on a Linux test machine.*

## Files

![Files menu, Expert mode off](images/menu-files-simple-1-6-2.png)
*Files menu, Expert mode off: includes **Save** (Ctrl+S) and **Save As…**; the file checks are hidden.*

![Files menu, Expert mode on](images/menu-files-expert-1-6-2.png)
*Files menu, Expert mode on: the same items plus **Check file origin…** and **Check data sources…** at the end.*

| Item | What it does | Off | On |
|---|---|---|---|
| **New project…** | Asks first. Clears the file list, crop and results. Nothing is deleted from disk. Cancel is the default. | ✓ | ✓ |
| **Open project…** (Ctrl+O) | Opens a saved `.lgd` project. | ✓ | ✓ |
| **Open recent** | Recent projects. Each has **Open project** and **Show results…**. **Clear list** empties the list. If a project is not there, use **Open project…**. | ✓ | ✓ |
| **Save project…** (Ctrl+S) | Saves the setup as a `.lgd` file. What the file stores, and how folders are laid out, is on [Project files and folders](Project-Files-and-Folders). | ✓ | ✓ |
| **Add files…** | Pick individual `.laz` / `.las` files. | ✓ | ✓ |
| **Add folder…** | Add every `.laz` / `.las` in a folder and its subfolders. Subfolders are always included. This is only in the Files menu, not on the Input files panel. | ✓ | ✓ |
| **Run Extract map data again** | Downloads OpenStreetMap for the selected area again (same action as **② Extract map data** when you want a fresh download). | ✓ | ✓ |
| **Rerun at a different scale…** | Runs the map again at the map type chosen in Process options, using this run's already prepared LiDAR. Merge, crop and download are not repeated. Change the map type first, then click. Needs a finished run whose prepared LiDAR is still on disk. | ✓ | ✓ |
| **Open output folder** | Opens the folder where maps are written. | ✓ | ✓ |
| **Clean up working files** | Clears leftover working files in LasGuide's own folder (per-tile pictures, DXF and GeoJSON, the merge folder). They are only needed for Retry OpenStreetMap or saving the map file again. Map files in the run folder are not touched. Grey when there is nothing to clear — the status line then says so. | ✓ | ✓ |
| **Clean up old projects…** | Scans Downloads, Documents, Desktop and folders next to recent projects for LasGuide output folders (a folder counts when it contains `LasGuide map info.txt`). You set a size threshold (default 1 GB), tick folders and send them to the Recycle Bin / Trash. The current and recent project folders are skipped. Nothing is deleted permanently from this dialog. | ✓ | ✓ |
| **Clean up working files automatically** | When on, LasGuide clears leftover working files after a run without asking. **Clean up working files** is still there to clear them now. | ✓ | ✓ |
| **Work offline** | Turns off online requests (height check, OpenStreetMap download, Find LiDAR, language packs, update check, and similar). Basemap tiles already on disk still show. | ✓ | ✓ |
| **Free up space…** | Deletes leftover intermediates (unmerged tiles after a successful merge, and work-folder scratch). The DEM, hillshade, analysis, the merged map, map files and your LiDAR files are kept. If there is nothing to delete, only the status line says so. | ✓ | ✓ |
| **Settings…** | Opens Settings, a window with seven pages in a list on the left: **General** (theme, text size, language, Expert mode, updates and privacy, Work offline), **Folders & saving**, **Map defaults**, **Processing**, **Tools** (**WhiteboxTools** — set up, locate or check the free terrain tool used for Contours and the Advanced tools — and the map program download), **Network & data** and **Advanced**. → [Settings and options](Settings-and-Advanced-Options) | ✓ | ✓ |
| **Exit** | Closes this LasGuide window. | ✓ | ✓ |
| **Check file origin…** | Says whether an `.omap` was made by LasGuide and whether it has been edited since. → [Help menu](Help-Menu#check-file-origin) | — | ✓ |
| **Check data sources…** | Which LiDAR download services this computer can reach. → [Help menu](Help-Menu#check-data-sources) | — | ✓ |

![New project confirmation](images/dialog-new-project.png)
*New project asks first. Cancel is the default. Nothing is deleted from disk.*

![Files › Settings… in 1.6.2 is a window with seven pages in a list on the left](images/dialog-settings-1-6-2.png)
***Files › Settings…** in 1.6.2 is a window with seven pages in a list on the left: **General**, **Folders & saving**, **Map defaults**, **Processing**, **Tools**, **Network & data** and **Advanced**. **General** is shown: theme, text size, language, Expert mode, updates and privacy, and **Work offline**. Taken from LasGuide 1.6.2 on a Linux test machine.*

![Settings, Tools page: WhiteboxTools and the map program](images/dialog-settings-tools-1-6-2.png)
*The **Tools** page: **WhiteboxTools** (**Set up…**, **Locate a copy…**, **Check again**) and the **Map program** download, which LasGuide also runs by itself on the first run. WhiteboxTools is used for **Contours** and the **Advanced** tools, not for Generate DEM or the CREATE **Slope** button. Setup lives here, not on the Analysis row. Taken from LasGuide 1.6.2 on a Linux test machine.*

![Clean up old projects](images/dialog-cleanup-old.png)
*Files › Clean up old projects…. The default threshold is 1 GB; this capture lowered it so a small example folder would appear. Tick a folder, then **Delete…** sends it to the Trash.*

### Add files… and Add folder…

**Add files…** lets you pick one or more `.laz` or `.las` files. **Add folder…** asks for a folder and loads every `.laz`/`.las` in that folder and in folders inside it. There is no separate "include subfolders" option: subfolders are always included.

These commands are on the **Files** menu only. The **Input files** panel has tools for the list you already loaded (**Info / CRS…**, **Remove**, **Clear**, **Refresh**) and for the output folder (**Browse…**, **Open**), but not Add folder.

On an empty window, **How to start? › Use my own LiDAR files** is the same as **Add files…**.

## View

![View menu, Expert mode off](images/menu-view-simple-1-6-2.png)
*View menu, Expert mode off: includes **Find LiDAR…**, but not New window / Windows.*

![View menu, Expert mode on](images/menu-view-expert-1-6-2.png)
*View menu, Expert mode on: adds **New window** (Ctrl+N) and **Windows** at the end.*

| Item | What it does | Off | On |
|---|---|---|---|
| **Advanced processing panel** | Shows or hides the left panel (Run progress, Input files, Process options). | ✓ | ✓ |
| **Layers panel** | Shows or hides the Layers panel on the right. → [Layers](Layers) | ✓ | ✓ |
| **Log** | Shows or hides the log section. | ✓ | ✓ |
| **Show all panels** | Turns the three panels above back on. | ✓ | ✓ |
| **Zoom to your area** | Zooms the map to the selected or loaded area. Grey until an area or tiles are present. | ✓ | ✓ |
| **Theme** | **Same as system**, **Light** or **Dark**. | ✓ | ✓ |
| **Text size** | **Small**, **Normal** or **Large**. | ✓ | ✓ |
| **Language** | Language for the menus and buttons. English is built in; other language packs download when you pick them (needs internet, and respects **Files › Work offline**). After you change it, LasGuide asks **Restart now** or **Later**. The menus update straight away; the rest of the window updates after a restart. | ✓ | ✓ |
| **Collapse all sections** | Collapses every section in the left panel. The same links sit above the left panel. | ✓ | ✓ |
| **Expand all sections** | Expands them again. | ✓ | ✓ |
| **Close Compare** | Leaves the Compare split view in the main window. You can also use **✕ Exit Compare** on the Compare header, or Esc (Esc does not close it while you are drawing a box or a polygon). → [Analysis Suite](Analysis-Suite#compare) | ✓ | ✓ |
| **Find LiDAR…** | Search and download public LiDAR for an area (United States, Canada, parts of Europe and the UK). Tick **Show parks** inside the finder to search parks by name. → [Finding LiDAR](Finding-LiDAR) | ✓ | ✓ |
| **New window** (Ctrl+N) | Opens another LasGuide window. | — | ✓ |
| **Windows** | Lists open windows by project and brings one to the front. An unsaved project is listed as *Untitled project (window N)*. The app asks first when you open a 4th window, because each run uses a lot of memory. | — | ✓ |

![View › Theme](images/menu-view-theme-1-6-2.png)
*View › Theme: **Same as system**, **Light** or **Dark**.*

## Analysis

The **Analysis** menu is new in the 1.5.x Expert workflow. The same tools also sit on the Analysis row under the step bar, once **④ Build map file** is the green step and the window is tall enough (about 780 px or more). On a short window the row is hidden so the map keeps room; the menu still opens the same tools.

![Analysis menu, Expert mode off](images/menu-analysis-simple-1-6-2.png)
*Analysis menu, Expert mode off: **Switch to Expert for analysis tools**.*

![Analysis menu, Expert mode on](images/menu-analysis-expert-1-6-2.png)
*Analysis menu, Expert mode on: **Generate DEM**, **Hillshade**, **Contours**, **Slope**, **Depressions**, **Vegetation** and **Export vegetation density…**. Items stay grey until each tool can run (Generate DEM is the usual first step; Slope, Depressions and Vegetation need a DEM).*

| Item | What it does | Off | On |
|---|---|---|---|
| **Switch to Expert for analysis tools** | Turns **Expert mode** on, then the CREATE tools appear. | ✓ | — |
| **Generate DEM** | Builds a ground-model grid for the selected area. | — | ✓ when LiDAR is ready |
| **Hillshade** | Shaded relief from the DEM. | — | ✓ after a DEM (or when a hillshade already exists) |
| **Contours** | Contours from the DEM (this one uses WhiteboxTools — use **Files › Settings…** if it is not installed). | — | ✓ after a DEM, when WhiteboxTools is ready |
| **Slope** | Steepness from the DEM, gentle green to steep red. | — | ✓ after a DEM |
| **Depressions** | Low spots found in the DEM. | — | ✓ after a DEM |
| **Vegetation** | Vegetation picture from the point cloud, with density and canopy sliders in the Layers / adjusters panel. | — | ✓ after a DEM |

**Compare ◧**, the template ticks (Hillshade, Map image, 0.2 m contours, Field check notes) and **Add Fight / no-go as ISOM 411 on the map** are not in this menu: they live on the Analysis row and the right-hand panel. Full walk-through: [Analysis Suite](Analysis-Suite).

![Expert mode with Compare open](images/analysis-row-compare-light.png)
*Expert mode with Compare open. The CREATE tools sit on the left of the row (**Generate DEM, Hillshade, Contours, Advanced, Slope, Depressions, Vegetation**); **Exit Compare** sits under ANALYSE. The panes are **Original** (left) and **Your changes** (right); here they show test fills, not a finished map. The Layers bar says **Saved for Make map**. The hint **Whitebox not found – Set up** means WhiteboxTools is not installed on this machine; only **Contours** and the **Advanced** tools need it (Generate DEM and the CREATE **Slope** button do not). The project name, Output field and log line are from the test machine. Taken from LasGuide 1.6.2 on a Linux test machine with sample data (Helsingborg). *

## Help

→ Full page: [Help menu](Help-Menu)

![The Help menu in 1.6.2 with Expert mode on adds Copy diagnostics and Open logs folder](images/menu-help-expert-1-6-2.png)
*The Help menu in 1.6.2 with Expert mode on adds **Copy diagnostics** and **Open logs folder**. Those two also live in About and on the log's **…** menu.*

| Item | What it does | Off | On |
|---|---|---|---|
| **About LasGuide** | Version, licence, credits, **Check for updates**, **Support LasGuide**, **Copy diagnostics**, **Open logs folder**. | ✓ | ✓ |
| **User guide** | Opens [Getting started](Getting-Started) in your browser. | ✓ | ✓ |
| **Support LasGuide** | Opens the PayPal page. LasGuide stays free for non-commercial use. | ✓ | ✓ |
| **Report a problem…** | An in-app form. No sign-in. You can attach a log. | ✓ | ✓ |
| **Suggest a feature** | Opens the idea form on GitHub. | ✓ | ✓ |
| **Copy diagnostics** | Copies a report for a bug report to the clipboard. | — | ✓ |
| **Open logs folder** | Opens the folder with `lasguide.log` and the crash logs. Also on the **Map files** ▾ menu, and works before a map is made. | — | ✓ |
| **Share anonymous usage counts** | Opt-in counts of features used. Off unless you say yes. | ✓ | ✓ |
| **What usage counts share…** | Explains what is and isn't included, and lets you turn the counts on or off. | ✓ | ✓ |

## Input files context menu

Right-click a file in the list:

| Item | What it does |
|---|---|
| **Info / CRS…** | Same as the button. |
| **Choose location…** | If a file has no coordinate system, pick a place so LasGuide can assign one. |
| **Open containing folder** | Opens the folder that holds that file. |
| **Remove from list** | Same as **Remove**. Nothing is deleted from disk. |

## Run progress

The **Run progress** section in the left panel shows chips for the process steps. In Expert mode Off you only see **Map**. Click a chip to open its tab. In Expert mode, click **Merge** or **Crop** to turn that step on or off.

What each color and mark means: [Getting started](Getting-Started#what-the-colors-mean).

**Merge** joins LiDAR tiles into one file before mapping. That is separate from the 2×2 km tiles the Select step brings in, and from the map merge at the end of a multi-tile run. Full explanation: [What Merge does](Merge-and-Crop#what-merge-does).

## Process options

The **Process options** section has a **…** menu with **Optimize for speed…**, which suggests turning off slower options (for example a multidirectional hillshade or a very small contour interval). The same advice can appear once when you first turn **Expert mode** on.

![Faster Expert runs, shown when you switch Expert mode on with slower options already on (multidirectional hillshade, 0.2 m detail contours)](images/faster-expert-runs-dialog-light.png)
***Faster Expert runs**, shown when you switch Expert mode on with slower options already on (multidirectional hillshade, 0.2 m detail contours). **Turn these off** gives a quicker first run; **Keep them** leaves your choices. **Don't advise again** stops the message.*

Each tab has **▸ Show advanced options** / **▾ Hide advanced options**, and **Next ▸** at the bottom (on the last visible tab this becomes **▶ Start**).

Useful buttons on the tabs:

| Control | Where | What it does |
|---|---|---|
| **Download latest** | Map | Downloads the newest pullauta (the map engine). |
| **pullauta defaults** | Map, advanced options | Resets the elevation and form-line fields. |
| **Edit ini…** | Map, advanced options | Opens pullauta's settings file for expert edits. |
| **Reset ini** | Map, advanced options | Goes back to the app's default ini. |
| **Work folder** | Map, advanced options | Opens the app's working folder (temporary files, not the output folder). |
| **Choose location…** | Reproject | Assigns a coordinate system when a file doesn't have one. |
| **Change area…** | Merge/Crop | Draws or changes the crop on the main map (the same drawing as Find LiDAR's **Draw area**). |
| **Fill from data** | Merge/Crop | Sets the crop box to the combined extent of the ticked tiles. |
| **Generate DEM** | Raster DEM | Makes one GeoTIFF elevation grid and one hillshade in the results folder, and adds it to the Raster DEM list. Same idea as **Analysis › Generate DEM**. → [DEM generation](DEM-Generation) |
| **Open folder** | Raster DEM, after Generate DEM | Opens the folder with those DEM files. |
| **WhiteboxTools…** | Process options › …, and **Files › Settings…** | Set up, update or locate WhiteboxTools. Needed for **Analysis › Contours** and the **Advanced ▾** tools. |

## Layers panel

The right-hand pane changes with the mode. With **Expert mode off**, the **Layers** pane (**View › Layers panel**) shows OpenStreetMap import, ISOM map-symbol toggles, templates, and **Build map options** (including **Save as .omap…** and **Also save .ocd (OCAD)**). In Expert mode the right-hand pane is **Tune** (the analysis adjusters), not Build map options; turn Expert mode off to change those ticks. To write the map file in Expert, press **Make map** or **④ Build map file**, or use **Map files** once a map exists. **Save as .omap…** is the same action as **④ Build map file** / **⑤ Output**. Full description: [Layers](Layers).

The map toolbar above the preview has the **basemap** list (OpenStreetMap, Satellite (Esri), OpenTopoMap, Topo (Esri), LiDAR availability, Livelox events (world), MapAnt for Spain, Finland, Switzerland and Luxembourg, and Blank (offline)), an **Opacity** slider, and chips for Hillshade, Square, Vegetation, Water, Cliffs, and **Zoom to your area**.

![The basemap list on the map toolbar](images/menu-basemap-1-6-2.png)
*The basemap list on the map toolbar: **OpenStreetMap**, **Satellite (Esri)**, **OpenTopoMap**, **Topo (Esri)**, **LiDAR availability**, **Livelox events (world)** and the MapAnt entries for Spain, Finland, Switzerland and Luxembourg. MapAnt entries are comparison basemaps, not LiDAR sources. They sit on OpenStreetMap at the Opacity slider. In 1.6.2 Find LiDAR does not ask you to pick MapAnt instead of LiDAR — switch the basemap here if you want to compare.*

## Log section

The **▾ Log** section has a **…** menu: **Copy diagnostics**, **Save log…** and **Clear log**. → [Log and diagnostics](Log-and-Diagnostics)

![The Log drawer open at the bottom of the window in 1.6.2, Expert mode on](images/panel-log-1-6-2.png)
*The Log drawer open at the bottom of the window in 1.6.2, Expert mode on. Taken from LasGuide 1.6.2 on a Linux test machine.*

## Bottom bar

| Control | What it does |
|---|---|
| **Cancel** | Stops the run. Finished tiles are kept. Grey until a run starts. |
| Progress and clock | Show how far the run has got and elapsed time. |
| Status line | Short messages. The right side shows the app version and how many CPU cores are in use. |

## Finished window

Opens at the end of a run (if **Show the Finished window after a run** is on), or from **Map files**.

| Button | What it does |
|---|---|
| **Open map** | Opens the finished map image (the default button). **Open unfinished map** appears if the map did not finish. |
| **Open selected file** | Opens the file picked in the list with its usual program. |
| **Open output folder** | Opens the run's output folder. |
| **View log** | Writes this run's on-screen log to a file and opens it. |
| **Close** | Closes the window. |
| **Retry OpenStreetMap layer** | Shown if the OpenStreetMap download failed; fetches just that layer again. |
| **Run height check now** | Shown if the height check was skipped (for example with Work offline on). |

## On macOS

The app window still has **Files / View / Analysis / Help**. macOS also shows its own menu bar at the top of the screen, including **About LasGuide**. Pullauta is **not** bundled on Mac: the first **③ LiDAR analysis** / **Make map** downloads it (needs network once), unless `pullauta` is already on your PATH or next to the app. Builds are unsigned or ad-hoc signed, so Gatekeeper warns the first time — right-click → **Open**, or **System Settings → Privacy & Security → Open Anyway**. → [Installation](Installation#macos)

## See also

[Help menu](Help-Menu) · [Analysis Suite](Analysis-Suite) · [Layers](Layers) · [Finding LiDAR](Finding-LiDAR) · [Settings and options](Settings-and-Advanced-Options) · [Simple mode](Simple-Mode) · [Expert mode](Advanced-Mode) · [Getting started](Getting-Started) · [Project files and folders](Project-Files-and-Folders)
