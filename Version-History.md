# Version History

What changed in each release, newest first: the current release in full, older ones in short. The rest of the wiki describes the current version. Downloads are on the [releases page](https://github.com/wdickin/LasGuide-releases/releases).

## v1.3.8 (2026-11-01)
*A shorter toolbar and some clean-ups. Windows only: on macOS and Linux, stay on v1.3.3.*

- **The toolbar went from 13 controls to 8:** **Project ▾**, **Add LiDAR ▾**, **Find LiDAR…**, **Simple / Advanced**, **Open results**, then **View ▾** and **Help ▾** on the right. Nothing was removed: New project, Open recent and Open output folder are under **Project**; Add files, Add folder and Include subfolders under **Add LiDAR**; the panels, Theme, Text size, New window and Windows under **View**; and Report a problem, Suggest a feature (was Feedback), Copy diagnostics and the checks under **Help**. **Find LiDAR…** shows its name. → [Settings and Advanced Options](Settings-and-Advanced-Options)
- **Log header:** one **⋯** menu (Copy diagnostics, Save log…, Clear log) instead of three buttons. → [Log and Diagnostics](Log-and-Diagnostics)
- **Smaller things:** **Open results** says in its tooltip why it is greyed out; the map option reads **Make the map (pullauta)**; the cores line is not shown twice; the Rotate help names OpenOrienteering Mapper, and **Copy** gives the angle as shown (`-10.70`); the Find LiDAR steps mark the current step with a dot.
- **Known limit:** **Report a problem…** does not take out coordinates in degrees, minutes and seconds written with colons or letters (`45:31:23 N`, `45d31m23sN`). Read the form before you send it. → [Help menu](Help-Menu#report-a-problem)

## v1.3.7 (2026-10-27)
The automatic .omap of a big area uses the single `OUT/merged/merged.png` as its map picture instead of one per block, and **Report a problem…** takes out degrees-minutes-seconds coordinates whole. Windows only.

## v1.3.6 (2026-10-26)
Big areas just work: files bigger than 2.5 km on a side are cut into blocks of about 2 × 2 km, mapped side by side and merged into one map in `OUT/merged/`. The .omap is saved after every run and carries an origin code (**Help › Check file origin…**). Very big map previews work. New **Help** menu: **Report a problem…**, update check and **Check data sources…**. Windows only. In this version a split area's .omap had one background picture per block (fixed in v1.3.7). → [Large Areas](Large-Areas), [Help menu](Help-Menu)

## v1.3.5 (2026-10-26)
The new name **LasGuide**, cleaner .omap maps (ISOM 2017-2 / ISSprOM 2019-2, undergrowth, marsh from OpenStreetMap, magnetic north lines, the *Created with LasGuide* stamp), cliffs that never cross contours, much faster lakes and ponds, OpenStreetMap retries, and **① Select area** before **② Crop area**. The optional PDAL path was removed. Windows only.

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
New builds appear on the [releases page](https://github.com/wdickin/LasGuide-releases/releases).
