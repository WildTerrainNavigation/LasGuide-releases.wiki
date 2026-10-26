# Version History

What changed in each release, newest first: the current release in full, older ones in short. The rest of the wiki describes the current version. Downloads are on the [releases page](https://github.com/wdickin/LasGuide-releases/releases).

## v1.3.6 (2026-10-26)
*Big areas just work: automatic split and merge, the .omap saved after every run, an origin code in every .omap, and a Help menu that reports problems, checks for updates and checks the LiDAR services. Windows only: on macOS and Linux, stay on v1.3.3.*

- **Big areas:** files bigger than 2.5 km on a side are cut into equal blocks of about 2 × 2 km, mapped side by side (one per CPU core, fewer when memory is short), and merged without seams. → [Large Areas](Large-Areas)
- **One map:** every run with two or more tiles or blocks ends with `OUT/merged/`: `merged.png`, `merged_vege.png` and the merged DXFs. Only this run's tiles are merged. Very big areas get a smaller `merged.png` (at most 16 000 pixels on the long side).
- **.omap saved automatically** after every run, with no extra dialogs. **Layers › Save as .omap…** is still there for other options. → [Export to OOM](Export-to-OOM)
- **Size check:** before areas larger than 20 × 20 km, or runs that would take more than about 1 hour on your computer, LasGuide asks first. On our 8-core test computer a 10 × 10 km area (1.2 billion points) took about 8 minutes to map.
- **Origin code:** every .omap has an origin code in its map notes. **Help › Check file origin…** says whether LasGuide made a file and whether it has been edited since. → [Help menu](Help-Menu#check-file-origin)
- **Big previews:** the map preview no longer says *image is too large to preview*. A 24 000 × 24 000 pixel map shows up in about 15 s.
- **Report a problem:** **Help › Report a problem…** opens the bug form with the app version, Windows and the last step and last error filled in, with file names, names and coordinates taken out. → [Help menu](Help-Menu#report-a-problem)
- **Update check:** at start, LasGuide asks once when a newer version is out (**Update now**, **Remind me later**, **Skip this version**). **About › Check for updates** checks right away. → [Help menu](Help-Menu#update-check)
- **Check data sources:** **Help › Check data sources…** shows which LiDAR download services (USGS, NOAA, NRCan, LidarBC, Kentucky, Pennsylvania, New York) this computer can reach. → [Help menu](Help-Menu#check-data-sources)
- **Smaller fixes:** **① Select area** and **② Crop area** look like buttons, with a clear blue "on" state in the light theme too. Counts say "1 tile" or "3 tiles" instead of "tile(s)". About shows the real version and build. After **Clear**, the map no longer jumps to the last added file.
- **Known limits:** for split areas the .omap uses one background picture per block instead of the single merged picture. The sharper zoomed-in preview is only made for map pictures up to about 150 million pixels. The origin code shows whether a map was edited, but it isn't a tamper-proof signature. **Check data sources…** shows whether a service answers, not whether it has data for your area. **Report a problem…** can't spot a name written all in lower case or all in capitals, or a coordinate written with a unit, so read the form before you send it.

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
