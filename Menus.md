# Menus and toolbar

The top bar has three menus — **Files**, **View** and **Help** — plus the **Advanced mode** switch and **Open results**. Project actions, adding LiDAR and Find LiDAR live under **Files**.

In **Simple** mode (Advanced mode: Off) some Advanced-only items are hidden. They come back when you switch Advanced on.

![The main window in Simple mode: Files, View and Help menus, Advanced mode Off, step bar Select area → Extract map data → LiDAR analysis → Build map file](images/v145-linux-main.jpg)
*Empty window on Linux. The same menus appear on Windows and macOS.*

![Simple mode with a file loaded](images/v145-simple-main.jpg)
*Simple mode after adding a tile — same Files / View / Help bar.*

## Toolbar buttons

| Control | What it does |
|---|---|
| **Files ▾** | Projects, adding LiDAR, Find LiDAR, Find a park, output folder, Save legend & title block, and (in Advanced) the file checks. |
| **View ▾** | Panels, theme, text size, Language, Work offline, and (in Advanced) New window / Windows. |
| **Help ▾** | About, problem reports, feature ideas, Support LasGuide, and (in Advanced) diagnostics. |
| **Advanced mode** On/Off | Switches Simple ↔ Advanced. LasGuide remembers your choice. Turning Advanced on can show a short tip if slower options are already set. |
| **Open results** | Reopens the last run's Finished window. Grey until a map has been made. |
| Step bar **① Select area › ② Extract map data › ③ LiDAR analysis › ④ Build map file** | The four steps of a run. Green means that step is running now; gray means it is not available yet. Full color key: [Getting Started](Getting-Started#what-the-colors-mean). |
| **Declination…** | Shows the map rotation for the `.omap`. Grey until a `.omap` is in the output folder. |

## Files

![Files menu in Advanced mode: New/Open/Save project, Add files/folder, Find LiDAR, Find a park, Include subfolders, Open output folder, Check file origin, Check data sources](images/v145-menu-files-advanced.jpg)

| Item | What it does | Simple | Advanced |
|---|---|---|---|
| **New project…** | Clears the file list, crop and results after asking. Nothing is deleted from disk. | ✓ | ✓ |
| **Open project…** (Ctrl+O) | Opens a saved `.lgd` project. | ✓ | ✓ |
| **Open recent** | Last 10 projects; each has **Open project** and **Show results…**. | ✓ | ✓ |
| **Save project…** (Ctrl+S) | Saves the setup as a `.lgd` file. | ✓ | ✓ |
| **Add files…** | Pick individual `.laz` / `.las` files. | ✓ | ✓ |
| **Add folder…** | Add every `.laz` / `.las` in a folder. | ✓ | ✓ |
| **Find LiDAR…** | Search and download free US and Canada LiDAR for an area. → [Finding LiDAR](Finding-LiDAR) | ✓ | ✓ |
| **Find a park…** | Search US parks by name; use the outline as the Find LiDAR area. | ✓ | ✓ |
| **Include subfolders** | When adding a folder, also search folders inside it. | ✓ | ✓ |
| **Open output folder** | Opens the folder where maps are written. | ✓ | ✓ |
| **Save legend & title block…** | Writes a margin card (title, scale, bar, contour interval, magnetic north, symbols, credits). Windows first. | ✓ | ✓ |
| **Check file origin…** | Says whether an `.omap` was made by LasGuide and edited since. → [Help menu](Help-Menu#check-file-origin) | — | ✓ |
| **Check data sources…** | Which LiDAR download services this computer can reach. → [Help menu](Help-Menu#check-data-sources) | — | ✓ |

In Simple the Files menu stops at **Open output folder** / **Save legend & title block…** (no file checks).

![Files menu in Simple mode](images/v145-menu-files-simple.jpg)

## View

![View menu in Advanced mode: panels, Theme, Text size, Collapse/Expand, Work offline, New window, Windows](images/v145-menu-view-advanced.jpg)

| Item | What it does | Simple | Advanced |
|---|---|---|---|
| **Advanced processing panel** | Shows or hides the left panel (was "Steps panel"). | ✓ | ✓ |
| **Layers panel** | Shows or hides the Layers panel on the right. | ✓ | ✓ |
| **Log** | Shows or hides the log drawer. | ✓ | ✓ |
| **Show all panels** | Turns the three panels above back on. | ✓ | ✓ |
| **Theme** | **Same as system**, **Light** or **Dark**. | ✓ | ✓ |
| **Text size** | Makes the UI text larger or smaller. | ✓ | ✓ |
| **Language** | Language for the UI (English catalog; more languages planned). Windows first. | ✓ | ✓ |
| **Collapse all sections** | Collapses every section in the left panel. | ✓ | ✓ |
| **Expand all sections** | Expands them again. | ✓ | ✓ |
| **Work offline** | Turns off online requests (height check, OSM download, Find LiDAR, update check, and similar). | ✓ | ✓ |
| **New window** (Ctrl+N) | Opens another LasGuide window. | — | ✓ |
| **Windows** | Lists open windows by project and brings one to the front. | — | ✓ |

In Simple the View menu stops at **Work offline** (no New window / Windows). Ctrl+N still opens a new window.

![View menu in Simple mode, ending at Work offline](images/v145-menu-view-simple.jpg)

## Help

| Item | What it does | Simple | Advanced |
|---|---|---|---|
| **About LasGuide** | Version, build, license, height-check note, **Report a problem…** and **Check for updates**. | ✓ | ✓ |
| **Report a problem…** | Opens a bug form on GitHub with version and last step filled in. | ✓ | ✓ |
| **Suggest a feature** | Opens the idea form on GitHub. | ✓ | ✓ |
| **Support LasGuide…** | Optional PayPal tip; LasGuide stays free. Windows first. | ✓ | ✓ |
| **Copy diagnostics** | Copies a support report to the clipboard. → [Log and Diagnostics](Log-and-Diagnostics) | — | ✓ |
| **Open logs folder** | Opens the folder with `lasguide.log` and crash logs. | — | ✓ |

Details: [Help menu](Help-Menu).

![About LasGuide. The About text may still say "Project › Work offline"; the real menu item is **View › Work offline**.](images/v145-about-1.4.5.jpg)
*About dialog. Use **View › Work offline** (not Project).*

## Map toolbar (useful buttons)

Above the map, once you have a selection:

| Button | What it does |
|---|---|
| **Crop** (or **Crop area**) | Draw a box or polygon to trim the tiles. Selection stays solid; crop is dashed. |
| **Undo crop** | Undoes the last crop change. |
| **Clear crop** | Removes the crop only. |
| **Clear all** (or **Clear crop and selection**) | Removes both. |
| **Align** | Check alignment of the map. |
| Basemap / **Opacity** | Pick the background map and how strong it is. |

## Dark theme

![Advanced mode On in the dark theme](images/v145-dark-advanced.jpg)

## On macOS

The app window still has **Files / View / Help**. macOS also shows its own menu bar at the top of the screen. Pullauta is **not** bundled on Mac: the first **Start** downloads it (needs network once), unless `pullauta` is already on your PATH or next to the app. Builds are unsigned or ad-hoc signed, so Gatekeeper warns the first time — right-click → **Open**, or **System Settings → Privacy & Security → Open Anyway**. → [Installation](Installation#macos)

![LasGuide on macOS Apple Silicon (CI). Advanced mode On, with the Faster Advanced runs tip.](images/v145-macos-arm64-main.jpg)

## See also

[Help menu](Help-Menu) · [Settings and Advanced Options](Settings-and-Advanced-Options) · [Simple Mode](Simple-Mode) · [Advanced Mode](Advanced-Mode) · [Getting Started](Getting-Started)
