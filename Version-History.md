# Version History

What's new in each release, newest first. Each line is **Area: change**, with a link to the page that explains it. Downloads are on the [releases page](https://github.com/wdickin/karttapullautin-gui-releases/releases).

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

## Coming next (on main, not released yet)
These are in the source repository but not in a release. They'll move into a version section when they ship.
- **Start screen:** "Find USGS LiDAR for an area": draw an area, choose your data, resumable download, hand-off clipped to the box.
- **Reproject:** the UTM zone grid on the map, the chosen zone and footprint, a one-line explanation and a zone picker.
- **Simple mode:** blocks "Run anyway" on feet data, skips an up-to-date reprojection, and clip units (commit labeled "v1.3.1").
- **Map:** the app's own minimal pullauta ini template.

TODO: confirm the scope of v1.3.1 / v1.4 with the maintainer before publishing this section.
