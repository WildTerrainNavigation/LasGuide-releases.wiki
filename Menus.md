# Menus and toolbar

The top bar has three menus — **Files**, **View** and **Help** — plus the **Expert mode** switch. **SUPPORT LASGUIDE** sits on the right when support is available. Project actions, adding LiDAR and the output folder live under **Files**. Finding LiDAR for an area lives under **View**.

With **Expert mode: Off** (Basic) some Expert-only items are hidden. They come back when you turn Expert mode on.

![The main window in Basic mode in v1.5.3: Files, View and Help, the step bar and the How to start card, with OpenStreetMap behind the card](images/v152-how-to-start.png)
*Empty window on Linux. The same menus appear on Windows and macOS.*

![Basic mode with a tile loaded](images/main-window-basic-file.jpg)
*Basic mode after adding a tile — same Files / View / Help bar.*

## Toolbar buttons

| Control | What it does |
|---|---|
| **Files ▾** | New, open, recent or save a project; add `.laz`/`.las` files or a folder; run Extract map data again; open the output folder; work offline; clean up working files; and (in Expert mode) the file checks. |
| **View ▾** | Show or hide panels, theme, text size, language, collapse or expand sections, **Find LiDAR…**, and (in Expert mode) New window / Windows. |
| **Help ▾** | About LasGuide, user guide, Support LasGuide, report a problem, suggest a feature, usage counts, and (in Expert mode) diagnostics and the logs folder. |
| **Expert mode: Off / On** | Off is Simple mode: five tasks (Find LiDAR, Extract map data, Make map, Adjust map, Output) with safe defaults. On is Expert mode: every step and option, including the [Analysis Suite](Analysis-Suite). LasGuide remembers your choice. |
| **SUPPORT LASGUIDE** | Opens the PayPal Donate page (one-time, monthly or yearly). Hidden when support is not available. Same action as **Help › Support LasGuide**. |

The four numbered steps, plus **Declination…** and **Results**, sit on the [step bar](#step-bar) under this toolbar, not on the top bar. In Expert mode the [Analysis Suite](Analysis-Suite) tools sit on the analysis row (while **Build map file** is green) and in the **Analysis** menu.

## Files

![Files menu in Expert mode](images/menu-files-expert.jpg)
*Expert mode Files menu. **Save legend & title block…** in this screenshot has since been removed; the title block and legend are now part of the map file. **Find a park…** and **Include subfolders** are no longer menu items.*

| Item | What it does | Simple | Expert |
|---|---|---|---|
| **New project…** | Clears the file list, crop and results after asking. Nothing is deleted from disk. | ✓ | ✓ |
| **Open project…** (Ctrl+O) | Opens a saved `.lgd` project. | ✓ | ✓ |
| **Open recent** | Recent projects. Each has **Open project** and **Show results…**. **Clear list** empties the list. If a project is not there, use **Open project…**. | ✓ | ✓ |
| **Save project…** (Ctrl+S) | Saves the setup as a `.lgd` file. What the file stores, and how folders are laid out, is on [Project files and folders](Project-Files-and-Folders). | ✓ | ✓ |
| **Add files…** | Pick individual `.laz` / `.las` files. | ✓ | ✓ |
| **Add folder…** | Add every `.laz` / `.las` in a folder and its subfolders. This is only in the Files menu, not on the Input files panel. The Input files panel's **Open** / **Browse…** buttons are for the output folder. | ✓ | ✓ |
| **Run Extract map data again** | Downloads OpenStreetMap for the selected area again (same action as **② Extract map data** when you want a fresh download). | ✓ | ✓ |
| **Open output folder** | Opens the folder where maps are written. | ✓ | ✓ |
| **Work offline** | Turns off online requests (height check, OpenStreetMap download, Find LiDAR, language packs, update check, and similar). Basemap tiles already on disk still show. | ✓ | ✓ |
| **Clean up working files automatically** | When on, LasGuide clears leftover working files after a run without asking. **Files › Clean up working files** is still there to clear them now (gray when there is nothing to clear). Map files in the run folder are not touched. | ✓ | ✓ |
| **Clean up old projects…** | Lists old LasGuide project folders at or above the size you set, skips the project you have open and the recent list, and moves the ones you tick to the recycle bin after you confirm. Nothing is deleted permanently. | ✓ | ✓ |
| **Free up space…** | After a finished merge, can remove the `tiles/` folder and shows how big it is. If the merge did not finish, `tiles/` stays. | ✓ | ✓ |
| **Check file origin…** | Says whether an `.omap` was made by LasGuide and edited since. → [Help menu](Help-Menu#check-file-origin) | — | ✓ |
| **Check data sources…** | Which LiDAR download services this computer can reach. → [Help menu](Help-Menu#check-data-sources) | — | ✓ |

In Simple mode the Files menu does not include the Expert file checks (**Check file origin…**, **Check data sources…**).

![Files menu in Simple mode](images/menu-files-basic.jpg)
*The Files menu. **Save legend & title block…** in this screenshot has since been removed; the title block and legend are now part of the map file.*

### Add files… and Add folder…

**Add files…** lets you pick one or more `.laz` or `.las` files. **Add folder…** asks for a folder and loads every `.laz`/`.las` in that folder and in folders inside it. There is no separate "include subfolders" option: subfolders are always included.

These commands are on the **Files** menu only. The **Input files** panel has tools for the list you already loaded (**Info / CRS…**, **Remove**, **Clear**, **Refresh**) and for the output folder (**Browse…**, **Open**), but not Add folder.

On an empty window, **How to start? › Use my own LiDAR files** is the same as **Add files…**.

## View

![View menu in Expert mode](images/v145-menu-view-advanced.jpg)
*Expert mode View menu. **Find LiDAR…** is at the end of this menu. **Work offline** is under **Files**, not View.*

| Item | What it does | Simple | Expert |
|---|---|---|---|
| **Advanced processing panel** | Shows or hides the left panel (Run progress, Input files, Process options). | ✓ | ✓ |
| **Layers panel** | Shows or hides the Layers panel on the right. | ✓ | ✓ |
| **Log** | Shows or hides the log section. | ✓ | ✓ |
| **Show all panels** | Turns the three panels above back on. | ✓ | ✓ |
| **Theme** | **Same as system**, **Light** or **Dark**. | ✓ | ✓ |
| **Text size** | **Small**, **Normal** or **Large**. | ✓ | ✓ |
| **Language** | Language for the menus and buttons. English is built in; other language packs download when you pick them (needs internet, and respects **Files › Work offline**). After you change it, LasGuide asks **Restart now** or **Later**. The menus update straight away; the rest of the window updates after a restart. | ✓ | ✓ |
| **Collapse all sections** | Collapses every section in the left panel. The same links sit above the left panel. | ✓ | ✓ |
| **Expand all sections** | Expands them again. | ✓ | ✓ |
| **Close Compare** | Leaves the Compare split view. You can also press Esc (unless you are mid-draw) or use **Exit Compare**. → [Analysis Suite](Analysis-Suite#4-compare) | ✓ | ✓ |
| **Find LiDAR…** | Search and download public LiDAR for an area (United States, Canada, parts of Europe and the UK). Tick **Show parks** inside the finder to search US parks by name. → [Finding LiDAR](Finding-LiDAR) | ✓ | ✓ |
| **New window** (Ctrl+N) | Opens another LasGuide window. | — | ✓ |
| **Windows** | Lists open windows by project and brings one to the front. An unsaved project is listed as *Untitled project (window N)*. The app asks first when you open a 4th window, because each run uses a lot of memory. | — | ✓ |

In Simple mode the View menu includes **Find LiDAR…** but not New window / Windows. Ctrl+N still opens a new window.

![View menu in Simple mode](images/menu-view.jpg)

### Find LiDAR…

**View › Find LiDAR…** opens the finder beside the map. On an empty window, **How to start? › Find LiDAR for an area** does the same. The country is taken from the area you search: the United States, Canada, several European countries (including Latvia and Estonia) and parts of the UK download in the app where LasGuide can. On step 1, Continue and Cancel sit under the Area line; Livelox events are listed for any search area. Details: [Finding LiDAR](Finding-LiDAR).

## Help

| Item | What it does | Simple | Expert |
|---|---|---|---|
| **About LasGuide** | Version, license, credits, **Check for updates**, **Support LasGuide**, **Copy diagnostics**, **Open logs folder** and **Close**. → [Help menu](Help-Menu) | ✓ | ✓ |
| **User guide** | Opens the Getting Started wiki page in your browser. | ✓ | ✓ |
| **Support LasGuide** | Optional PayPal tip; LasGuide stays free for non-commercial use. Same action as the **SUPPORT LASGUIDE** button. | ✓ | ✓ |
| **Report a problem…** | Opens a form in the app. No sign-in. You can attach a log; user names and home folders are taken out, and you can see what will be sent before you press Send. | ✓ | ✓ |
| **Suggest a feature** | Opens the idea form on GitHub. | ✓ | ✓ |
| **Copy diagnostics** | Copies a support report to the clipboard. → [Log and diagnostics](Log-and-Diagnostics) | — | ✓ |
| **Open logs folder** | Opens the folder with `lasguide.log` and crash logs. The same button also sits on the step bar in both modes, and works before a map is made. | — | ✓ |
| **Share anonymous usage counts** | Opt-in counts of features used, with no file paths or map areas. Off unless you say yes. | ✓ | ✓ |
| **What usage counts share…** | Explains what the counts include, and lets you turn them on or off. | ✓ | ✓ |

Details: [Help menu](Help-Menu).

![About LasGuide 1.5.3, with Privacy, data sources and licences expanded](images/v152-about-credits.png)
*About in v1.5.3. **Work offline** is **Files › Work offline**.*

## Step bar

The step bar sits under the top menus:

**① Select area › ② Extract map data ⓘ › ③ LiDAR analysis › ④ Build map file**, then **Declination…** and **Results**. The map scale (for example **1:10000**) sits on the right of the bar.

![The step bar in v1.5.3: steps ① to ④, Declination…, Results and the map scale 1:7500](images/v152-step-bar.png)

| Control | What it does |
|---|---|
| **① Select area** | Drag on the map to pick your area. LasGuide brings in every 2×2 km tile the box touches. This is a map tool, not a progress light: it can stay highlighted after you have files. Color key: [Getting started](Getting-Started#what-the-colors-mean). |
| **② Extract map data** | Downloads OpenStreetMap roads, paths, buildings and water for the whole selection and shows them on the map. After a successful download it shows a check mark, and a later run uses that data (no new download). Use **Files › Run Extract map data again** for a fresh download. Gray and marked *(off)* when **Work offline** is on, or when no area is selected. |
| **ⓘ** (beside ②) | Explains why the OpenStreetMap step is needed. |
| **③ LiDAR analysis** | Starts the map run on the checked files (the same as **▶ Start** on the last Process options tab, or Ctrl+Enter). Gray when no files are ticked, or while another step is running. |
| **④ Build map file** | Saves the `.omap` again from the finished map, using the **.omap options** in the Layers panel. Pullauta is not run again. Gray until a map has been made. |
| **Declination…** | Shows the map rotation for the `.omap`. Gray until a `.omap` is in the output folder. → [Export to OOM](Export-to-OOM#magnetic-north) |
| **Results** | Reopens the last run's Finished window. Gray until a map has been made; blue when it is ready. Stays gray while LiDAR analysis runs. The arrow beside it has **Results folder** and **Logs folder**, each enabled only when that folder exists. |
| **Results folder** / **Logs folder** | On the **Results** menu. **Logs folder** also stays in Help, and works before a map is made. |

## How to start?

While the file list is empty, a card on the map asks **How to start?** OpenStreetMap loads behind the card.

| Control | What it does |
|---|---|
| **Find area on map** | Zoom in, draw, or turn on **Show parks** and click a park. |
| **Use my own LiDAR files (.laz / .las on this computer)** | Same as **Files › Add files…**. |
| **Find LiDAR for an area** | Same as **View › Find LiDAR…**. |
| **Show parks** | On the card, lists parks in view. The same tick is inside Find LiDAR. |
| **×** / **Got it** | Closes the card (Esc does the same) so you can select on the map right away. |

## Map toolbar

Above the map:

| Button | What it does | Simple | Expert |
|---|---|---|---|
| Basemap list | Background map: OpenStreetMap, **MapAnt Spain / Finland / Switzerland**, **Livelox events (world)**, **LiDAR availability**, and others. → [MapAnt maps](MapAnt) · [LiDAR availability](LiDAR-availability) | ✓ | ✓ |
| **Layers ▾** | Toggles on the map: **Tile footprints**, **Map overlays**, **Water (detected)**, **Scale as 1:N**. Expert mode also has **Source-CRS footprints** and **Hillshade overlays**. These are display switches, not the **Layers panel** on the right. | ✓ | ✓ |
| **Opacity** | How strong the overlays are, shown as a percent. | ✓ | ✓ |
| **Hillshade overlay** | Show or hide the gray shaded relief on the map. Disabled until a hillshade exists (run Hillshade, Generate DEM, or **Align**). | — | ✓ |
| **Align** | Makes a quick hillshade and lays it with the tile outlines over the basemap, so you can see whether the files sit in the right place. | — | ✓ |
| **Fit** | Zooms the map to all tiles (or to the selected area when there is one). | ✓ | ✓ |
| **Box** / **Polygon** | Shape used when you draw a select or crop area. | — | ✓ |
| **Crop** | Trim the tiles down to just what you need. Only the area inside the dashed line goes on the map. Disabled until an area is selected. This is not numbered ②; ② is Extract map data. | — | ✓ |
| **Clear crop** | Removes the drawn crop box or polygon and the finder's search area. | — | ✓ |
| **Undo crop** | Puts back the previous crop box or polygon. | — | ✓ |
| **Clear all** | Drops the polygon being drawn, the drawn crop (asks first) and the files picked in the list. Nothing is deleted from disk. | ✓ | ✓ |

## Input files panel

The left-hand **Input files (LAZ/LAS)** section manages the list and the output folder. Adding files is on the **Files** menu.

| Control | What it does |
|---|---|
| **Info / CRS…** | Coordinate system, units and point counts of the ticked tiles. → [File info and CRS](File-Info-and-CRS) |
| **Remove** | Takes the selected rows off the list. Nothing is deleted from disk. |
| **Clear** | Empties the file list, after asking. Nothing is deleted from disk. |
| **Refresh** | Scans the folders again for new or changed files. |
| **Use: All / None** | Ticks or unticks every file for the next run. |
| **Output:** + **Browse…** | Chooses the output folder (where maps are written). |
| **Open** | Shows that output folder in the file manager. Same idea as **Files › Open output folder**. |
| **Re-make them** | Shown when some tiles already have a map and would be skipped. Turns on **Re-process tiles that already have a map**. |
| **Turn off** | Shown when a CRS override is active; turns the override off. |

Right-click a file in the list:

| Item | What it does |
|---|---|
| **Info / CRS…** | Same as the button. |
| **Choose location…** | If a file has no coordinate system, pick a place so LasGuide can assign one. |
| **Open containing folder** | Opens the folder that holds that file. |
| **Remove from list** | Same as **Remove**. |

## Run progress

The **Run progress** section in the left panel shows chips for **Info**, **Reproject**, **Merge**, **Crop**, **Hillshade** and **Map**. In Basic you only see **Map**. Click a chip to open its tab. In Expert mode, click **Merge** or **Crop** to turn that step on or off.

What each color and mark means: [Getting started](Getting-Started#what-the-colors-mean).

**Merge** joins LiDAR tiles into one file before mapping. That is separate from the 2×2 km tiles the Select step brings in, and from the map merge at the end of a multi-tile run. Full explanation: [What Merge does](Merge-and-Crop#what-merge-does).

## Process options

The **Process options** section has a **…** menu with **Optimize for speed…**, which suggests turning off slower options (for example hillshade or a very small contour interval).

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
| **Draw crop area on map…** | Merge/Crop | Opens the crop dialog. |
| **Fill from data** | Merge/Crop | Sets the crop box to the combined extent of the ticked tiles. |
| **Generate DEM** | Raster DEM | Makes one GeoTIFF elevation grid and one hillshade in the results folder, and adds it to the Raster DEM list. → [DEM generation](DEM-Generation) |
| **Open folder** | Raster DEM, after Generate DEM | Opens the folder with those DEM files. |

## Layers panel

The right-hand **Layers** panel (View › Layers panel) is explained in [Export to OOM](Export-to-OOM#the-layers-panel). The main button is **Save as .omap…**, which is the same action as **④ Build map file**.

## Log section

The **▾ Log** section has a **…** menu: **Copy diagnostics**, **Save log…** and **Clear log**. → [Log and diagnostics](Log-and-Diagnostics)

## Bottom bar

| Control | What it does |
|---|---|
| **Cancel** | Stops the run. Finished tiles are kept. Gray until a run starts. |
| Progress and clock | Show how far the run has got and elapsed time. |
| Status line | Short messages. The right side shows the app version and how many CPU cores are in use. |

## Finished window

Opens at the end of a run (if **Show the Finished window after a run** is on), or from **Results**.

| Button | What it does |
|---|---|
| **Open map** | Opens the finished map image (the default button). **Open unfinished map** appears if the map did not finish. |
| **Open selected file** | Opens the file picked in the list with its usual program. |
| **Open output folder** | Opens the run's output folder. |
| **View log** | Writes this run's on-screen log to a file and opens it. |
| **Close** | Closes the window. |
| **Retry OpenStreetMap layer** | Shown if the OpenStreetMap download failed; fetches just that layer again. |
| **Run height check now** | Shown if the height check was skipped (for example with Work offline on). |

## Dark theme

![Expert mode On in the dark theme](images/v145-dark-advanced.jpg)

## On macOS

The app window still has **Files / View / Help**. macOS also shows its own menu bar at the top of the screen, including **About LasGuide**. Pullauta is **not** bundled on Mac: the first **③ LiDAR analysis** downloads it (needs network once), unless `pullauta` is already on your PATH or next to the app. Builds are unsigned or ad-hoc signed, so Gatekeeper warns the first time — right-click → **Open**, or **System Settings → Privacy & Security → Open Anyway**. → [Installation](Installation#macos)

![LasGuide on macOS Apple Silicon](images/v145-macos-arm64-main.jpg)

## See also

[Help menu](Help-Menu) · [Settings and options](Settings-and-Advanced-Options) · [Basic mode](Simple-Mode) · [Expert mode](Advanced-Mode) · [Getting started](Getting-Started) · [Project files and folders](Project-Files-and-Folders)
