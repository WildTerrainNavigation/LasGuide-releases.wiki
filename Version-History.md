# Version History

What changed in each release, newest first: the current release in full, older ones in short. The rest of the wiki describes the current version. Downloads are on the [releases page](https://github.com/wdickin/LasGuide-releases/releases).

## v1.3.5 (2026-10-26)
*LasGuide: the new name, cleaner .omap maps, faster lakes, and Select before Crop. Windows only: on macOS and Linux, stay on v1.3.3.* Built from commit `27a3175`.

- **New name:** Karttapullautin GUI is now **LasGuide**. Your settings, logs, recent projects and tile cache move over on first start, and the installer upgrades the old install in place. A splash screen shows while it starts, and About links to lasguide.app. → [About](About)
- **Select and Crop:** **① Select area** is the default tool. **② Crop area** stays greyed out until tiles are selected. A *Tiles ready* hint, an FYI line with *Got it*, clearer legend labels and tooltips walk you through it. The crop panel no longer covers Steps. → [Crop and Map Types](Crop-and-Map-Types)
- **.omap:** forest maps use ISOM 2017-2 and sprint maps ISSprOM 2019-2 (small knolls 109, small depressions 111 in both). Rough open land is 403, and undergrowth (407, 409), marsh from OpenStreetMap (308) and optional magnetic north lines (601) are new. Index contours (102) and form lines (103) are in every map, at the right spacing for each map type, sprint included. Only the current run's tiles and the templates over your map area or crop are included, so files are much smaller. → [Export to OOM](Export-to-OOM)
- **Cliffs:** clean, untagged 202 lines that run alongside contours and form lines and never cross them. Some come out shorter or are left out where they would cross, mostly along lake edges.
- **0.2 m contours** are added to the .omap's templates automatically, in front of the map at 50%.
- **"Created with LasGuide" stamp:** the .omap's map notes (OOM: **Map › Map notes**) start with *Created with LasGuide v1.3.5 · lasguide.app*, the date, the LiDAR source, the scale and the contour interval.
- **Rotation popup** fits small laptop screens, and shows *Adjust georeferencing reference point* greyed out, as OOM does.
- **Lakes and ponds:** much faster on big areas (about 39 minutes down to about 2 on a large test map), with progress the whole way. Lakes that cross a tile edge now come out as one water area instead of being cut off at the edge.
- **OpenStreetMap:** on big areas, keeps the parts that arrived and retries only the missing ones. If a part still fails, it says so plainly, and **Retry OpenStreetMap layer** is in the Finished window.
- **Find LiDAR:** after the download, *Writing the tiles* replaces the false *Stalled* message. A second window no longer fails with a TLS certificate error.
- **Look:** the taskbar icon is the detailed thumbnail map. Headings keep their large bold font after switching to the dark theme. With the finder docked, the dataset list shows Year and Quality, and the map toolbar uses two rows.
- **Fixed:** pullauta no longer shows *Not installed* when it is there; knoll tops are no longer saved as buildings; a mouse-wheel error in the log after a panel closed.
- **Removed:** the optional PDAL path. Reprojection uses the built-in engine.
- **Known limits:** areas bigger than about 5×5 km can be slow or fail, so keep each run to 5×5 km or smaller for now (automatic split and merge is coming in 1.3.6). → [Large Areas](Large-Areas). On very large areas the preview may say *image is too large to preview*; the map files are still made.

## v1.3.4 (2026-10-22)
Save as .omap for OpenOrienteering Mapper, OpenStreetMap layers as ISOM DXF / GeoJSON, exact polygon crop and **Clear crop and selection**. Includes the v1.3.3.1 hotfix (Theme menu, readable menus, **‹ Back** in the finder). Windows only.

## v1.3.3 (2026-10-19)
Light and dark themes, map types (Forest 1:10000 / 1:7500, Sprint 1:4000), Canada (NRCan, LidarBC) in the finder, lake and pond detection, and the PolyForm Noncommercial license. The current release for macOS and Linux.

## v1.3.2 (2026-10-18)
"Clip" became **Crop**, with box or polygon. Slow work moved to the background so the window doesn't freeze, crash logs and **Copy diagnostics** on the next start, and ⚡ fast USGS download.

## v1.3.1 (2026-10-18)
Safer feet handling in Simple mode, a resizable File info window, automatic CPU cores, a run-time estimate next to **▶ Start**, **Show results…** for earlier runs, and the control-flag app icon.

## v1.3.0 (2026-10-18)
Windows installer and macOS disk images. Simple mode reprojects US feet and lat/lon data automatically, and Start checks each file's CRS against where the data lies.

## v1.2.0 (2026-10-18)
First public ready-to-run builds for Windows, macOS and Linux, with the Info → Reproject → Merge → Clip → Hillshade → Map workflow, Simple and Advanced modes and the live map.

## Coming next
Planned for v1.3.6: automatic split and merge for areas bigger than about 5×5 km. New builds appear on the [releases page](https://github.com/wdickin/LasGuide-releases/releases).
