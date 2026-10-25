# Version History

What's new in each release, newest first. Each line is **Area: change**, with a link to the page that explains it. Downloads are on the [releases page](https://github.com/wdickin/karttapullautin-gui-releases/releases).

## v1.3.5 (in development)
*Smaller, correctly coded .omap files, and fixes from Will's report.*

- **.omap:** knolls and depressions use ISOM 2017-2 codes (112, 115) on forest maps; sprint keeps ISSprOM 2019-2 (109, 111). OpenStreetMap features are included with their ISOM codes. Only the current run's tiles are exported, and shapes are simplified, so files are much smaller. Progress and time left are shown while saving. → [Export to OOM](Export-to-OOM)
- **Lakes and ponds:** shows progress and time left, and runs about 4× faster.
- **Find LiDAR:** after the download, *Writing the tiles* replaces the false *Stalled* message. A second window no longer fails with a TLS certificate error.
- **Look:** headings keep their large bold font after switching to the dark theme. With the finder docked, the dataset list shows Year and Quality, and the map toolbar uses two rows so the basemap name and the Opacity slider stay visible.
- **Fixed:** a mouse-wheel error in the log after a panel closed.

## v1.3.4
*Windows only. The Mac stays on v1.3.3.*

- **Save as .omap…** on the Results panel. → [Export to OOM](Export-to-OOM)
- **OpenStreetMap as ISOM:** roads, paths, buildings and water drawn with ISOM symbols.
- **Clear crop and selection:** one toolbar button drops the polygon being drawn, the crop and the selected tiles. → [Crop and Map Types](Crop-and-Map-Types)
- **Theme ▾ menu:** System, Light or Dark, remembered.
- **Finder:** a **Back** button returns from the dataset list to the search. → [Finding LiDAR](Finding-LiDAR)

## v1.3.3 (released 2026-10-19)
See the [release notes](https://github.com/wdickin/karttapullautin-gui-releases/releases/tag/v1.3.3).
*Canada and BC LiDAR, lakes and ponds, dark mode, and old LiDAR that just works.*

- **Find LiDAR:** Canada (NRCan) and British Columbia (LidarBC) next to USGS. Download is at the top of the finder, and old US results link to NOAA. → [Finding LiDAR](Finding-LiDAR)
- **Old LiDAR with no ground points** (e.g. USGS 2001): the app marks the ground itself and says so. If pullauta still stops, the message is plain. → [FAQ](FAQ#troubleshooting)
- **Crop:** draw before adding files; your crop wins over the search area; park outline + 100 m buffer. → [Crop and Map Types](Crop-and-Map-Types)
- **Map type:** Forest 1:10000, Forest 1:7500, Sprint 1:4000. **Lakes and ponds** in blue, no contours on water. → [Crop and Map Types](Crop-and-Map-Types#map-type)
- **Look:** light / dark theme (**Theme ▾**), soft-grey dark mode, readable step chips.
- **Toolbar:** **New project** (asks first), **Feedback ▾**, **Windows ▾**. → [Feedback and License](Feedback-and-License)
- **License:** free for non-commercial use (PolyForm Noncommercial 1.0.0). → [Feedback and License](Feedback-and-License#license)
- **Fixed:** a crash after Search in the finder.

## v1.3.2
*Fast USGS download, crop with a box or polygon, no freezes, one window per project.* See the [release notes](https://github.com/wdickin/karttapullautin-gui-releases/releases/tag/v1.3.2).

## v1.3.1 (2026-10-18)
*Safer feet handling in Simple mode, a sharper File info window, a smarter map start, automatic CPU cores and a run-time estimate.* Built from commit `b636ae8`.

- **Simple mode:** never offers "Run anyway" for data in feet (US survey feet, international feet, or a wrong header CRS). It reprojects the data, or stops and offers the CRS that fits. → [Simple Mode](Simple-Mode#what-simple-does-for-you)
- **Reproject:** tiles that are already reprojected and up to date (same name, not older than the source file) are skipped, so a second run starts sooner. → [Reproject to UTM](Reproject-to-UTM#run-it-again)
- **Clip:** the size estimate names the unit of the CRS it's in (for example *US survey foot*) instead of always saying meters. → [Merge and Clip](Merge-and-Clip#clip-units)
- **File info:** the window can be resized, the columns use short values, there's a horizontal scroll bar, and the summary wraps. Rows are no longer cut off on high-resolution screens (in the Finished list too). → [File Info and CRS](File-Info-and-CRS)
- **Map preview:** starts at the files you loaded, otherwise at the last position you used, otherwise at a rough guess from your computer's time zone. → [Getting Started](Getting-Started#steps)
- **Speed:** the number of pullauta processes is set for your PC (about one less than your CPU cores, limited by memory at about 2 GB per process) and shown as *Using N of M cores*. You can change it under advanced options. → [Map Generation](Map-Generation#options)
- **Run-time estimate:** a rough time (for example *~10 min*) shows next to **▶ Start** before you press it. It learns from your runs on this PC, and the Finished pop-up shows the actual time next to the estimate. → [Getting Started](Getting-Started#steps)
- **Recent:** **Recent ▾ → project → Show results…** reopens the Finished pop-up of an earlier run without running it again. → [Settings and Advanced Options](Settings-and-Advanced-Options#steps)
- **Look:** new app icon, an orange and white orienteering control flag. → [Installation](Installation#the-app-icon)
- **Wording:** US English in messages (*check*, *center*, *color*). A few labels still say "metres".
- **Also in this build** (not listed in the release notes):
  - **Start:** an empty window shows **How do you want to start?** with **Use my own LiDAR files** and **Find USGS LiDAR for an area**, and there's a **Find USGS…** button by the file list. → [Getting Started](Getting-Started#steps)
  - **Reproject:** the tab says which UTM zone your area is in and how far it is from the zone edge. → [Reproject to UTM](Reproject-to-UTM#steps)
  - **Map:** **Reset ini** restores the app's own short pullauta ini, and the contour hint has its own row. → [Settings and Advanced Options](Settings-and-Advanced-Options#steps)

## v1.3.0 (2026-10-18)
*Windows installer, easier first run, safer US data.* Built from commit `6433031`.

- **Installation:** Windows installer. It installs for your user by default (no admin rights needed), adds a Start-menu shortcut, and uninstalls from Apps & features. Opening `.laz` files with the app is optional and off by default. → [Installation](Installation)
- **Installation:** macOS disk images. Open the `.dmg` and drag the app to Applications. → [Installation](Installation#macos)
- **Simple mode:** US data in feet and lat/lon files is reprojected to UTM in meters automatically, instead of asking you to "Run anyway". → [Simple Mode](Simple-Mode)
- **All tabs:** each step shows the essential settings first. "Show advanced options" remembers your choice and says how many hidden values you changed. → [Settings and Advanced Options](Settings-and-Advanced-Options)
- **Map:** choose form lines (Off / Normal / Extra in flat areas) and set the elevation offset. pullauta's form line settings are under advanced options, with tooltips and a reset to pullauta defaults. → [Map Generation](Map-Generation)
- **Look:** light and dark themes, an app icon, recent projects and an About dialog. → [Settings and Advanced Options](Settings-and-Advanced-Options)
- **Map preview:** tile outlines on every basemap, and map tiles are loaded politely. Progress is meaningful, and Cancel works during download, alignment and the hillshade step. A cancelled run is never reported as a success. → [Hillshade](Hillshade)
- **Reproject:** before reprojecting, Start checks that each file's CRS is actually used where the data lies. A wrong header (for example meters where the data is in US feet) stops the run and offers the CRS that fits, instead of silently landing in the wrong UTM zone. Every US State Plane zone (NAD83 and NAD83(2011), meters and feet) is tested. → [US State Plane data](US-State-Plane-Data#wrong-header-crs)
- **Finished pop-up:** readable tile names and an honest completion message (cancelled tiles aren't called failed, and one elapsed time is shown everywhere). A re-process option keeps a backup. → [Map Generation](Map-Generation)
- **Support:** About shows the exact version and build, the app keeps a log file (its path is shown in About), and "Copy diagnostics" copies a report for bug reports. Unexpected errors are logged instead of disappearing. → [Log and Diagnostics](Log-and-Diagnostics)
- **Display:** clearer on high-resolution screens and in both themes. Text scales with the display, low-contrast text is fixed, and the Simple/Advanced switch is clearer.
- **Speed:** faster pullauta runs, with multi-threaded LAZ decompression and no more copies of pullauta's temporary folders. "Detect buildings" (experimental in pullauta) moved to Advanced.
- **Uninstall:** removes everything the app created in its folder, plus its map-tile cache and logs.
- Many smaller fixes.

## v1.2.0 (2026-10-18)
*First public ready-to-run builds.* Built from commit `3f05d49`.

- **Installation:** builds for Windows 10/11 64-bit (zip), macOS Apple Silicon and Intel (zip), and Linux x86_64 (tar.gz). The Mac builds are unsigned (right-click → Open). On Windows, SmartScreen may warn (More info → Run anyway). → [Installation](Installation)
- **Workflow:** Info → Reproject to UTM → Merge → Clip → Hillshade → Map (pullauta), with each step optional. Simple and Advanced modes, the File info / CRS view, and the live map preview. → [Advanced Mode](Advanced-Mode)
- TODO: the v1.2.0 release notes list only downloads. Add the feature list from the repo history if needed.

## Coming next
Features that are on the main branch but not released yet are listed here. There are none right now. New builds appear on the [releases page](https://github.com/wdickin/karttapullautin-gui-releases/releases).
