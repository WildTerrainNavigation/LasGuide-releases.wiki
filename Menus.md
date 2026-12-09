# Menus and toolbar

The top bar has four menus — **Files**, **View**, **Analysis** and **Help** — plus the **Expert mode** switch. **SUPPORT LASGUIDE** sits on the right when support is available.

With **Expert mode: Off** some Expert-only items are hidden. They come back when you turn Expert mode on. LasGuide remembers your choice.

![The main window on first launch, Expert mode on](images/screens/main-window.png)
*The main window on first launch, with Expert mode on. The How to start card offers three ways in: **Find area on map**, **Use my own LiDAR files** and **Find LiDAR for an area**. OpenStreetMap shows behind it. The step bar is **Select area**, **Extract map data**, **LiDAR analysis** and **Build map file**.*

![The Tune pane after LiDAR analysis, with Compare open](images/screens/tune-pane.png)
*The Tune pane after LiDAR analysis, with Compare open. Vegetation stays pinned: **Default**, **More runnable** and **Less runnable**, the density bar, **Green opacity**, and **Update** / **Revert**. The left pane is **Before**, the right pane is **Your changes**, and both show Hillshade. The status line says to tune the layers, then press Make map.*

## Toolbar

| Control | What it does |
|---|---|
| **Files ▾** | New, open, recent or save a project; add `.laz`/`.las` files or a folder; run Extract map data again; rerun at a different scale; open the output folder; clean up working files or old projects; work offline; free up space; Settings; Exit; and (in Expert mode) the file checks. |
| **View ▾** | Show or hide panels, zoom to your area, theme, text size, language, collapse or expand sections, close Compare, **Find LiDAR…**, and (in Expert mode) New window / Windows. |
| **Analysis ▾** | In Expert mode: Generate DEM, Hillshade, Contours, Slope, Depressions and Vegetation. In Expert mode Off this one item switches Expert mode on. → [Analysis Suite](Analysis-Suite) |
| **Help ▾** | About LasGuide, Help Guide, Support LasGuide, report a problem, suggest a feature, usage counts, and (in Expert mode) diagnostics and the logs folder. → [Help menu](Help-Menu) |
| **Expert mode: Off / On** | Off is the everyday path: from LiDAR or Find LiDAR to a map with safe defaults (Find LiDAR → Extract map data → Make map → Adjust map → Output). On shows every step and option (reproject, merge/crop, hillshade, Raster DEM, analysis tools). |
| **SUPPORT LASGUIDE** | Opens the PayPal Donate page (one-time, monthly or yearly). Hidden when support is not available. Same action as **Help › Support LasGuide**. LasGuide stays free for non-commercial use. |

The numbered steps, plus **Declination…** and **Output files**, sit on the [step bar](#step-bar) under this toolbar, not on the top bar.

## Step bar

**Expert mode Off** uses five everyday tasks:

**① Find LiDAR** → **② Extract map data** → **③ Make map** → **④ Adjust map** → **⑤ Output**, then **Declination…** and **Output files**.

**Expert mode On** uses four expert steps:

**① Select area** → **② Extract map data** → **③ LiDAR analysis** → **④ Build map file**, then **Scale**, **Declination…**, the **symbol set** list, and **Output files**.

| Control | What it does |
|---|---|
| **Declination…** | Magnetic north here today, and how to turn the map to it in OpenOrienteering Mapper (uses the last saved `.omap`, else the map centre). |
| **Scale** (Expert) | The map type / scale for this run (for example Forest 1:7,500). Change it here, then use **Files › Rerun at a different scale…** to run again on already prepared LiDAR. |
| **Symbol set** (Expert) | The symbol set written into the map file. It follows the scale until you pick one. |
| **Output files** | Opens the finished map files from the last run (grey until a map exists). At a 1024 px-wide window with a wide font, the button shortens to **Files**; its tooltip keeps the full name. The **▾** next to it opens a short menu: **Results folder**, **Logs folder**, and **Vegetation preview…**. |

![Output files ▾](images/menu-map-files-1-6-2.png)
*Output files ▾: **Results folder**, **Logs folder** and **Vegetation preview…**. **Logs folder** can be opened before a map is made; **Results folder** and **Vegetation preview…** stay grey until a map has been made, and Vegetation preview also needs the vegetation picture from that run.*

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
| **Save** (Ctrl+S) | Overwrites the current `.lgd`. If no project file is open yet, this is Save As. | ✓ | ✓ |
| **Save As…** (Ctrl+Shift+S) | Always asks where to save, and that file becomes the current project. The suggested name is the area or dataset, with no date (`_2`, `_3` if taken). If the project folder already exists, it asks **Continue in <folder>**, **New folder** or **Cancel**. | ✓ | ✓ |
| **Add files…** | Pick individual `.laz` / `.las` files. | ✓ | ✓ |
| **Add folder…** | Add every `.laz` / `.las` in a folder and its subfolders. Subfolders are always included. This is only in the Files menu, not on the Input files panel. | ✓ | ✓ |
| **Run Extract map data again** | Downloads OpenStreetMap for the selected area again (same action as **② Extract map data** when you want a fresh download). | ✓ | ✓ |
| **Rerun at a different scale…** | Runs the map again at the map type chosen in Process options, using this run's already prepared LiDAR. Merge, crop and download are not repeated. Change the map type first, then click. Needs a finished run whose prepared LiDAR is still on disk. | ✓ | ✓ |
| **Rerun all steps** | Runs every step again, even when a finished step could have been reused. | ✓ | ✓ |
| **Open output folder** | Opens the folder where maps are written. | ✓ | ✓ |
| **Clean up working files…** | Asks one question and names the size it frees (**Cancel** and **Delete 120 MB**). It removes working files in the project's `work/` folder and LasGuide's own runs folder. Maps, the `.lgd`, `las/`, your LiDAR, the DEM, hillshade, analysis files, the merged map and `logs/` are kept. If there is nothing to clear, only the status line says so. | ✓ | ✓ |
| **Clean up old projects…** | Lists old project folders at or above the size you set (default 1 GB). The open project and the recent list are skipped. **Move to Recycle Bin…** confirms with Cancel (focused) and **Move to Recycle Bin**. The message says everything inside goes too. The picture below is older and the button still reads Delete…. | ✓ | ✓ |
| **Work offline** | Turns off online requests (height check, OpenStreetMap download, Find LiDAR, language packs, update check, and similar). Basemap tiles already on disk still show. | ✓ | ✓ |
| **Settings…** | Opens Settings, a window with seven pages in a list on the left: **General** (theme, text size, language, Expert mode, updates and privacy, Work offline), **Folders & saving**, **Map defaults**, **Processing**, **Tools** (**WhiteboxTools** — set up, locate or check the free terrain tool used for Contours and the Advanced tools — and the map program download), **Network & data** and **Advanced**. → [Settings and options](Settings-and-Advanced-Options) | ✓ | ✓ |
| **Exit** | Closes this LasGuide window. | ✓ | ✓ |
| **Check file origin…** | Says whether an `.omap` was made by LasGuide and whether it has been edited since. → [Help menu](Help-Menu#check-file-origin) | — | ✓ |
| **Check data sources…** | Which LiDAR download services this computer can reach. → [Help menu](Help-Menu#check-data-sources) | — | ✓ |

![New project confirmation](images/dialog-new-project.png)
*New project asks first. Cancel is the default. Nothing is deleted from disk.*

![Files › Settings…](images/screens/settings.png)
*Files › Settings… is a window with seven pages in a list on the left: **General**, **Folders & saving**, **Map defaults**, **Processing**, **Tools**, **Network & data** and **Advanced**.*

![Settings, Tools page: WhiteboxTools and the map program](images/dialog-settings-tools-1-6-2.png)
*The **Tools** page: **WhiteboxTools** (**Set up…**, **Locate a copy…**, **Check again**) and the **Map program** download, which LasGuide also runs by itself on the first run. WhiteboxTools is used for **Contours** and the **Advanced** tools, not for Generate DEM or the CREATE **Slope** button. Setup lives here; the "Whitebox not found – Set up" notice is only in the **Advanced ▾** tools menu.*

![Clean up old projects](images/screens/cleanup-old.png)
*Files › Clean up old projects…. A folder counts when it contains `LasGuide map info.txt`. The default threshold is 1 GB. The button is **Move to Recycle Bin…**.*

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
| **Full-screen map** (F11) | Hides the file panels so the map can use the width. Esc restores them. Esc leaves full screen before it leaves Compare. The ⤢ button on the map toolbar does the same. | ✓ | ✓ |
| **Show all panels** | Turns the panels back on. | ✓ | ✓ |
| **Zoom to your area** | Zooms the map to the selected or loaded area. Grey until an area or tiles are present. | ✓ | ✓ |
| **Theme** | **Same as system**, **Light** or **Dark**. | ✓ | ✓ |
| **Text size** | **Small**, **Normal** or **Large**. | ✓ | ✓ |
| **Language** | Language for the menus and buttons. English is built in; other language packs download when you pick them (needs internet, and respects **Files › Work offline**). After you change it, LasGuide asks **Restart now** or **Later**. The menus update straight away; the rest of the window updates after a restart. | ✓ | ✓ |
| **Collapse all sections** | Collapses every section in the left panel. The same links sit above the left panel. | ✓ | ✓ |
| **Expand all sections** | Expands them again. | ✓ | ✓ |
| **Close Compare** | Leaves the Compare split view. You can also use **Exit Compare**, or Esc (Esc leaves full screen first, and it does not close Compare while you are drawing a box or a polygon). → [Analysis Suite](Analysis-Suite#4-compare) | ✓ | ✓ |
| **Find LiDAR…** | Search and download public LiDAR for an area (United States, Canada, parts of Europe and the UK). Tick **Show parks** inside the finder to search parks by name. → [Finding LiDAR](Finding-LiDAR) | ✓ | ✓ |
| **New window** (Ctrl+N) | Opens another LasGuide window. | — | ✓ |
| **Windows** | Lists open windows by project and brings one to the front. An unsaved project is listed as *Untitled project (window N)*. The app asks first when you open a 4th window, because each run uses a lot of memory. | — | ✓ |

![View › Theme](images/menu-view-theme-1-6-2.png)
*View › Theme: **Same as system**, **Light** or **Dark**.*

## Analysis

The **Analysis** menu is part of the Expert workflow. It appears when **④ Build map file** is the current step, or the project already has a built map. The same tools are in the **Layers ▾** picker at the top of the right panel, which sits in the panel header in a short window.

![Analysis menu, Expert mode off](images/menu-analysis-simple-1-6-2.png)
*Analysis menu, Expert mode off: **Switch to Expert for analysis tools**.*

![Analysis menu, Expert mode on](images/screens/analysis-menu.png)
*The Analysis menu with Expert mode on, including **Water** between Depressions and Vegetation. Items stay grey until each tool can run.*

| Item | What it does | Off | On |
|---|---|---|---|
| **Switch to Expert for analysis tools** | Turns **Expert mode** on, then the CREATE tools appear. | ✓ | — |
| **Generate DEM** | Builds a ground-model grid for the selected area. | — | ✓ when LiDAR is ready |
| **Hillshade** | Shaded relief from the DEM. | — | ✓ after a DEM (or when a hillshade already exists) |
| **Contours** | Contours from the DEM (this one uses WhiteboxTools — use **Files › Settings…** if it is not installed). | — | ✓ after a DEM, when WhiteboxTools is ready |
| **Slope** | Steepness from the DEM, gentle green to steep red. | — | ✓ after a DEM |
| **Depressions** | Low spots found in the DEM. | — | ✓ after a DEM |
| **Water** | Streams, marsh and the smallest lake, in one panel. The picture above does not show it. | — | ✓ after a DEM |
| **Vegetation** | Vegetation picture from the point cloud. Opens Tune once vegetation has been computed. | — | ✓ after a DEM |
| **Export vegetation density…** | Writes the mid-story density PNG (8-bit greyscale) with a world file. | — | ✓ when a vegetation result exists |

**Compare ◧**, the template ticks (Hillshade, Map image, 0.2 m contours, Field check notes) and **Add Fight / no-go as ISOM 411 on the map** are not in this menu: they live in the **Layers ▾** picker and the right-hand panel. Full walk-through: [Analysis Suite](Analysis-Suite).

![Compare open after a LiDAR analysis](images/screens/compare-view.png)
*Compare open after a LiDAR analysis: **Before** on the left and **Your changes** on the right, with **Linked** and **Exit Compare**. The **All layers** pane is on the right. Both panes show the vegetation picture over Hillshade.*

## Help

→ Full page: [Help menu](Help-Menu)

![The Help menu with Expert mode on adds Copy diagnostics and Open logs folder](images/menu-help-expert-1-6-2.png)
*The Help menu with Expert mode on adds **Copy diagnostics** and **Open logs folder**. Those two also live in About and on the log's **…** menu.*

| Item | What it does | Off | On |
|---|---|---|---|
| **About LasGuide** | Version, licence, credits, **Check for updates**, **Support LasGuide**, **Copy diagnostics**, **Open logs folder**. | ✓ | ✓ |
| **Help Guide** | Opens [Getting started](Getting-Started) in your browser. | ✓ | ✓ |
| **Support LasGuide** | Opens the PayPal page. LasGuide stays free for non-commercial use. | ✓ | ✓ |
| **Report a problem…** | An in-app form. No sign-in. You can attach a log. | ✓ | ✓ |
| **Suggest a feature** | Opens the idea form on GitHub. | ✓ | ✓ |
| **Copy diagnostics** | Copies a report for a bug report to the clipboard. | — | ✓ |
| **Open logs folder** | Opens the folder with `lasguide.log` and the crash logs. Also on the **Output files** ▾ menu, and works before a map is made. | — | ✓ |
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
| **Generate DEM** | Raster DEM | Writes a bare-earth GeoTIFF, a hillshade, and (if **Also make slope map** is on) a slope picture, and adds the DEM to the Raster DEM list. Same action as **Analysis › Generate DEM**. → [DEM generation](DEM-Generation) |
| **Open folder** | Raster DEM, after Generate DEM | Opens the folder with those DEM files. |
| **WhiteboxTools…** | Process options › …, and **Files › Settings…** | Set up, update or locate WhiteboxTools. Needed for **Analysis › Contours** and the **Advanced ▾** tools. |

## Layers panel

The right-hand pane changes with the mode. With **Expert mode off**, the **Layers** pane (**View › Layers panel**) shows OpenStreetMap import, ISOM map-symbol toggles, templates, and **Build map options** (including **Save as .omap…** and **Also save .ocd (OCAD)**). In Expert mode the right-hand pane is **Tune** (the analysis adjusters), not Build map options; turn Expert mode off to change those ticks. To write the map file in Expert, press **Make map** or **④ Build map file**, or use **Output files** once a map exists. **Save as .omap…** is the same action as **④ Build map file** / **⑤ Output**. Full description: [Layers](Layers).

The map toolbar above the preview has the **basemap** list (OpenStreetMap, Satellite (Esri), OpenTopoMap, Topo (Esri), LiDAR availability, Livelox events (world), MapAnt for Spain, Finland, Switzerland and Luxembourg, and Blank (offline)), an **Opacity** slider, and chips for Hillshade, Square, Vegetation, Water, Cliffs, and **Zoom to your area**.

![The basemap list on the map toolbar](images/menu-basemap-1-6-2.png)
*The basemap list on the map toolbar: **OpenStreetMap**, **Satellite (Esri)**, **OpenTopoMap**, **Topo (Esri)**, **LiDAR availability**, **Livelox events (world)** and the MapAnt entries for Spain, Finland, Switzerland and Luxembourg. MapAnt entries are comparison basemaps, not LiDAR sources. They sit on OpenStreetMap at the Opacity slider. Find LiDAR does not ask you to pick MapAnt instead of LiDAR — switch the basemap here if you want to compare.*

## Log section

The **▾ Log** section has a **…** menu: **Copy diagnostics**, **Save log…** and **Clear log**. → [Log and diagnostics](Log-and-Diagnostics)

![The Log drawer open at the bottom of the window, Expert mode on](images/panel-log-1-6-2.png)
*The Log drawer open at the bottom of the window, Expert mode on.*

## Bottom bar

| Control | What it does |
|---|---|
| **Cancel** | Stops the run. Finished tiles are kept. Grey until a run starts. |
| Progress strip | Words, a bar and a clock, in this status bar, only while a job has something to say. Example: "Updating vegetation… 42% · 0:14". |
| Status line | Short messages. While a layer computes it stays at **Ready**. The right side shows how many CPU cores are in use and the version. |

## Finished window

Opens at the end of a run (if **Show the Finished window after a run** is on), or from **Output files**.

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
