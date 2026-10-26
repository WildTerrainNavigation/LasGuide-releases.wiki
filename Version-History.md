# Version History

What's new in each release, newest first. Each line is **Area: change**, with a link to the page that explains it. Downloads are on the [releases page](https://github.com/wdickin/LasGuide-releases/releases).

## v1.3.5 (2026-10-26)
*LasGuide: the new name, cleaner .omap maps, faster lakes, and Select before Crop. Windows only: on macOS and Linux, stay on v1.3.3.* Built from commit `27a3175`.

- **New name:** Karttapullautin GUI is now **LasGuide**. Your settings, logs, recent projects and tile cache move over on first start, and the installer upgrades the old install in place. A splash screen shows while it starts, and About links to lasguide.app. → [About](About)
- **Select and Crop:** **① Select area** is the default tool. **② Crop area** stays greyed out until tiles are selected. A *Tiles ready* hint, an FYI line with *Got it*, clearer legend labels and tooltips walk you through it. The crop panel no longer covers Steps. → [Crop and Map Types](Crop-and-Map-Types)
- **.omap:** knolls and depressions use ISOM 2017-2 codes (112, 115) on forest maps; sprint keeps ISSprOM 2019-2 (109, 111). Index contours (102) and form lines (103) are in every map, at the right spacing for each map type, sprint included. Only the current run's tiles and the templates over your map area or crop are included, so files are much smaller. → [Export to OOM](Export-to-OOM)
- **Cliffs:** clean, untagged 202 lines that run alongside contours and form lines and never cross them. Some come out shorter or are left out where they would cross, mostly along lake edges.
- **0.2 m contours** are added to the .omap's templates automatically, in front of the map at 50%.
- **"Created with LasGuide" stamp:** the .omap's map notes (OOM: **Map › Map notes**) start with *Created with LasGuide v1.3.5 · lasguide.app*, the date, the LiDAR source, the scale and the contour interval.
- **Rotation popup** fits small laptop screens, and shows *Adjust georeferencing reference point* greyed out, as OOM does.
- **Lakes and ponds:** much faster on big areas (about 39 minutes down to about 2 on a large test map), with progress the whole way. Lakes that cross a tile edge now come out as one water area instead of being cut off at the edge.
- **OpenStreetMap:** on big areas, keeps the parts that arrived and retries only the missing ones. If a part still fails, it says so plainly, and **Retry OpenStreetMap layer** is in the Finished window.
- **Find LiDAR:** after the download, *Writing the tiles* replaces the false *Stalled* message. A second window no longer fails with a TLS certificate error.
- **Look:** the taskbar icon is the detailed thumbnail map. Headings keep their large bold font after switching to the dark theme. With the finder docked, the dataset list shows Year and Quality, and the map toolbar uses two rows.
- **Fixed:** pullauta no longer shows *Not installed* when it is there; a mouse-wheel error in the log after a panel closed.
- **Known limits:** areas bigger than about 5×5 km can be slow or fail, so keep each run to 5×5 km or smaller for now (automatic split and merge is coming in 1.3.6). → [Large Areas](Large-Areas). On very large areas the preview may say *image is too large to preview*; the map files are still made.

## v1.3.4 (2026-10-22)
*Save your map straight to OpenOrienteering Mapper, plus a batch of fixes. Windows only: on macOS and Linux, stay on v1.3.3.* Built from commit `5d72e39`.

- **Export:** **Layers › Save as .omap…** writes a georeferenced OpenOrienteering Mapper map with contours, form lines, knolls, cliffs, lakes, open land, vegetation and buildings on ISOM 2017-2 symbols (ISSprOM 2019-2 for Sprint), at your map type's scale. The hillshade and map image come along as templates. → [Export to OOM (.omap)](Export-to-OOM)
- **Export:** OpenStreetMap roads, paths, buildings and water are saved as ISOM / ISSprOM DXF and GeoJSON, cut to your crop area. → [Layers and .omap Export](Export-to-OOM#layers-notes)
- **Finished window:** no more false "missing on disk" entries. **Open selected file** stays off until you pick a file. **Open results** works for reopened runs. → [Map Generation](Map-Generation#steps)
- **Crop:** a polygon drawn with the mouse crops exactly to the polygon. **Clear crop and selection** clears a polygon in progress or the picked files, and asks before it clears a drawn crop. → [Crop and Map Types](Crop-and-Map-Types)
- **Recent:** opened files show right away, and submenus no longer pile up.
- **Themes:** legend icons and the Finished icon match the light and dark themes.
- **Includes the v1.3.3.1 hotfix:** the Theme menu is no longer blank, all menus are readable in both themes, **Select: All · None** are easier to see, the finder no longer searches Canada for US-only areas (for example north Idaho / Montana), and **‹ Back** / **‹ Change area** let you edit the area and search again. → [Finding LiDAR](Finding-LiDAR)

## v1.3.3 (2026-10-19)
*Light and dark themes, map types, Canada in the finder, lake detection and a license.* Built from commit `a16ee01`.

- **Look:** **Theme ▾** → Same as system, Light or Dark. The dark theme is a softer gray. → [Settings and Advanced Options](Settings-and-Advanced-Options#steps)
- **Map:** **Map type** → Forest 1:10000, Forest 1:7500 (150% enlargement) or Sprint 1:4000. Each one sets the contour interval, index contours and symbol scale. → [Map Generation](Map-Generation#steps)
- **Finder:** Canada (NRCan) and British Columbia (LidarBC) LiDAR, **Use park outline + 100 m buffer**, a NOAA hint for old US data, and Download / Back / Cancel at the top. → [Finding LiDAR](Finding-LiDAR)
- **Water:** lakes and ponds are found in the LiDAR, shown as **Water (detected)** and kept free of contours and open land. → [Export to OOM (.omap)](Export-to-OOM)
- **Old data:** files with no ground points get ground marked by the app instead of a pullauta error. → [Map Generation](Map-Generation#notes-and-tips)
- **Toolbar:** **New project**, **Windows ▾** and **Feedback ▾**. → [Settings and Advanced Options](Settings-and-Advanced-Options#steps)
- **Crop:** a crop area can be drawn before adding files. The finder's search area is its own blue dotted outline. → [Crop and Map Types](Crop-and-Map-Types)
- **License:** About opens with the license: free for personal, club, school and other non-commercial use (PolyForm Noncommercial 1.0.0). → [Log and Diagnostics](Log-and-Diagnostics)
- **Fixed:** a crash after Search in the finder.
- Wording and layout fixes from the v1.3.2 review: fast download says "only your crop area", Choose location reads "lands about 3 km from X", "Crop to extent" isn't cut off, **Resume run** shows only after a real interruption, the Layers legend scrolls, and the opacity value has a fixed width.

## v1.3.2 (2026-10-18)
*No more freezes, crash logs, polygon crop and a faster USGS download.* Built from commit `1209e6c`.

- **Stability:** slow work (file headers, map tiles, hillshade, USGS calls, trimming the map to the crop area) runs in the background, so the window doesn't freeze. File info in Advanced mode no longer hangs. → [File Info and CRS](File-Info-and-CRS)
- **Crash logs:** errors and native crashes are written to the log folder. On the next start the app offers **Copy diagnostics** and **Open log**. → [Log and Diagnostics](Log-and-Diagnostics#crash-logs-and-session-restore)
- **Crop:** "Clip" is now **Crop** everywhere. Draw a **Box** or a **Polygon**, with a drawing hint on the map. Points are cropped to the exact polygon. → [Crop and Map Types](Crop-and-Map-Types)
- **Map:** a **Hillshade** toggle on the map toolbar, no gray slabs outside the data, and the step chips zoom to your files. → [Crop Area](Crop-and-Map-Types#crop-options)
- **Finder:** ⚡ **Fast download** from the Amazon copy of USGS data (only your crop area), live speed and time left, a **Coordinates** column, and a big-area warning with a 1 km test area. → [Finding LiDAR](Finding-LiDAR)
- **Reproject:** US NAD83 data stays on NAD83 UTM (no 4 m datum step). → [Reproject to UTM](Reproject-to-UTM)
- **Choose location:** one choice can be used for all files in a folder that have no location.
- **Review fixes:** *Using N of M cores* on its own line, **Show results** shows the real tile count, better time estimates, "Yes (meters, not UTM)" in File info, and *meters* spelled the US way everywhere.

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
See **v1.3.5 (in development)** at the top for what's already done. Also planned: NOAA Digital Coast 2024 LiDAR in the finder, a map info / README file with your outputs, North Carolina state LiDAR with source scoring, and magnetic north in the .omap and other exports. New builds appear on the [releases page](https://github.com/wdickin/LasGuide-releases/releases).
