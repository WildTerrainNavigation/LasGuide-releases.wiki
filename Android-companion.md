# Android companion

The LasGuide Android companion is free for non-commercial use. It runs on your phone: you mark an area, check roughly where LiDAR exists, download OpenStreetMap data, add field notes, and send a `.lgd` project to [LasGuide](https://lasguide.app) on the desktop, which finds the LiDAR, analyses it and makes the map.

**The published Android download is 1.5.1 beta.** It is a sideload, not in the Play Store, and it is signed with a new key: if you have 1.5.0, export your `.lgd` projects first, uninstall 1.5.0, then install this one and open the project with **Map › Open map**. Desktop **1.6.2** is out for Windows, Mac and Linux. You do not need an account, and your project does not sync to a server.

Website: [lasguide.app](https://lasguide.app).

## Download

Get it from the [android-v1.5.1](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.1) release, or download the [APK](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/download/android-v1.5.1/LasGuide-Android.apk) directly.


- Android 7 or newer
- SHA-256: `f32bff6ce210ded19988bf2886ec2505e1f53ab2ba823fd16c597c10b82972b4`

**Install on your phone**

1. Open the APK on the phone.
2. Allow **Install unknown apps** for the app you used to open it (Files, Chrome, or similar).
3. Tap **Install**.
4. If Play Protect warns you, open **More details** and tap **Install anyway**.

## Install troubleshooting

If the download hangs, disappears, or the install is blocked, try the matching step below.

**Brave browser.** Brave may block the APK download. Turn **Shields** off for github.com, or tap **Download anyway**. You can also open the download link in Chrome or Samsung Internet instead.

After the file has downloaded, Brave may show an **Install and create shortcut** sheet that says "This app cannot be installed." That is Brave's web-app shortcut, not the real installer. Close it, then open the APK from **My Files › Downloads**.

**Samsung phones.** Auto Blocker can stop apps that do not come from an app store. Go to **Settings › Security and privacy › Auto Blocker**, turn it off to install, then turn it back on afterwards.

**Install unknown apps.** Allow **Install unknown apps** for the app you open the APK from (My Files, or the browser you used). Then go back and tap **Install**.

**Play Protect.** If Play Protect warns you, tap **More details**, then **Install anyway**. This is a sideload, so it is not in the Play Store.

**"This file type can't be previewed."** Some chat or file apps cannot preview an APK. Tap **Open in another app**, then pick **Package installer**.

## What it does

The app opens on the OpenStreetMap view, centred on the last known position if you have allowed location. You can start a new project without a map file. Everything saves as you go, and the last project reopens when you start the app.

The phone plans the project. LasGuide desktop downloads the LiDAR, analyses it and makes the map. Opening a project made on the phone in the desktop app shows the area so you can pick LiDAR. The desktop does not show drawings or notes from that file; save as `.omap` if you want the drawings in Mapper. On another phone, use **Map › Open map › Open a LasGuide project (.lgd)**.

It works offline once the project — and any OpenStreetMap or MapAnt tiles you have already viewed — are on the phone.

Dark mode follows the system setting; the map itself stays light. The launcher icon, splash screen and header logo match LasGuide desktop.

You can work offline: notes and export need no GPS fix or location permission. Notes and GPS appear once ④ Send to desktop is done.

### The steps

The steps sit at the top. The next step is green; done steps get a ✓. **Scale** and the symbol set sit under that row. **Save / Export** is in the title bar. The four steps are **① Area › ② Find LiDAR › ③ Map data › ④ Send to desktop**. (On the desktop the Expert bar still uses ① Select area › ② Extract map data › ③ LiDAR analysis › ④ Build map file; see [The workflow](Workflow).)

![The 1.5.0 main screen, with the four-step bar (Area done, Find LiDAR next, Map data done, Send to desktop waiting), Scale 1:15 000 and ISOM 2017-2, the search field, a first-run tip for Find LiDAR, the LiDAR coverage legend, and Map, Notes, GPS and Layers at the bottom](images/android/01-step-bar-1-5-0.png)

*Taken from LasGuide 1.5.0: the step bar and the first-run tip for ② Find LiDAR.*

1. **① Area** — Drag a box with resize handles (pan is off while you do; pinch still zooms; two fingers pan), draw a polygon, or use the visible or printable area. Areas are capped at 20 km. **Redraw area** sits on the map, and **Paper** is on the area summary in every step. The box is a dashed blue outline. **Preview** shows OpenStreetMap, topo and MapAnt inside it. You have to zoom in on the project before you can capture an area.

![The project area as a dashed blue box around the map data, with the size chip "1.00 km × 1.00 km" under the search field](images/android/03-area-box-1-5-0.png)

*① Area: the dashed blue box and the size chip under Search.*

2. **② Find LiDAR** — Turns on the LiDAR coverage layer around your area. It is a rough country-level guide, not exact tiles. Where a public list exists (Switzerland, France, Finland and the United States), it lists the LiDAR files that cover your area with names and sizes. Tick the files to keep in the project; LasGuide desktop downloads those. Select all becomes Clear all, and the title shows the kept count, for example “3 of 4 files · 116 MB”. Spain is covered by the MapAnt basemap and the coverage layer. **Map › Livelox events near this area** keeps nearby public Livelox events in the project for desktop. Otherwise LasGuide desktop finds and downloads the actual tiles.

![Find LiDAR after a tap: the map zoomed out over Finland, with the LiDAR coverage legend (Excellent to Not assessed) sitting above the map credit](images/android/02-find-lidar-1-5-0.png)

*② Find LiDAR: coverage on, zoomed out, with the legend above the credit.*

3. **③ Map data** — Optional. Downloads OpenStreetMap roads, paths, buildings, water and parks for the drawn area (concave shapes included, drawn only inside it) as ISOM or ISSprOM symbols, then works offline. You can skip it, run it again, or rescale only. Scale can be 1:4 000, 1:5 000, 1:7 500, 1:10 000 or 1:15 000 (ISSprOM 2019-2 at 1:4 000 and 1:5 000; ISOM 2017-2 otherwise). Extract and Preview refuse a box over 20 km: you can **Shrink to 20 km** or draw a smaller one. The download times out after 90 seconds and has **Cancel**.

4. **④ Send to desktop** — **Save / Export** a `.lgd` project for LasGuide desktop (and for another phone), an `.omap` for OpenOrienteering Mapper (with a preview before saving, optionally zipped with a MapAnt picture), and field notes as GPX, CSV or ZIP. The step ticks only after the file is written or shared.

### Map, Notes, GPS and Layers

The buttons at the bottom are **Map**, **Notes**, **GPS** and **Layers** (plus **Draw** in Expert mode). Tap a group to open its menu. Long-press repeats that group's last-used tool.

- **Map** — **Basemap: OpenStreetMap or MapAnt…** (OpenStreetMap, or MapAnt Spain, Luxembourg or France drawn on top of it). MapAnt gives rendered tiles only: it is a visual reference, not LiDAR. **Open map** can open a folder, a PNG or JPG with its world file, a new project, a `.lgd`, or a recent project, and can attach a LasGuide map to the project you already have (**Map › Open map › Attach a LasGuide map**). **Livelox events near this area**. **Export field notes**.
- **Notes** — point, line or freehand notes. **Photo note at my position** stores the direction the camera faced (true and magnetic). **Vegetation check at my position** lets you mark Runnable forest 405, Slow running 406, Walk 408 or Fight 410, and whether the map is correct or the map is wrong. You can still long-press the map to drop a pin.
- **GPS** — **My location**, **Record GPX track**, **Compass** (true and magnetic bearing to a note), and **Open in Organic Maps**.
- **Layers** — show, hide, fade and reorder layers. **Mode: Basic → Expert** (Basic is the default). Under **World view**, the LiDAR coverage, MapAnt coverage and LasGuide maps toggles described below.

![The Layers dialog, with Notes, Orienteering (OSM), OpenStreetMap, and the World view toggles for LiDAR coverage, MapAnt coverage and LasGuide maps. There is no vegetation density entry](images/android/05-layers-1-5-0.png)

*Taken from LasGuide 1.5.0: Layers, no vegetation density entries (that feature is not in this release).*

### Expert mode

**Layers › Mode** adds:

- **Draw** (once ③ Map data is in): pick an ISOM symbol, then Point, Line, Area, Rectangle or Freehand. Select, Undo, Redo, Finish, Delete and Done stay on the lower row. Drawings save with the project and go into the `.omap`.
- **Measure distance and area**.
- **Load DEM (.asc)**, which can show elevation and slope at your GPS position, and **Height profile along a line**.
- **Add template…** — a PNG or JPG with its world file, or a DEM `.asc`. GeoTIFF is not supported on the phone.

### World view and search

Pinch out past the project (about 8,000 km on the project map) and the map switches to a world map, drawn from OpenStreetMap tiles. Pinch back in over the project to return to the usual map. In **Layers**, under **World view**, you can turn on:

- **LiDAR coverage** — a rough country-level guide, with grades Excellent, Good, Fair, Poor, Unknown and Not assessed. Country outlines are from Natural Earth. The on-screen legend says "Rough country-level guide, not exact tiles."
- **MapAnt coverage** — extents for Spain, Luxembourg, France, Finland and Switzerland. MapAnt gives rendered tiles only, not LiDAR. Live MapAnt tiles are only for Spain, Luxembourg and France, and only once you have zoomed in. Finland and Switzerland show as outlines.
- **LasGuide maps** — pins and footprints of projects saved on this phone. Tap a pin to open it.

Search accepts a place name, decimal or DMS coordinates, or a UTM reference (zone and hemisphere, for example `34S 412345 6123456`). Place-name search uses Nominatim, and only when you tap **Search** — there is no search-as-you-type, and requests are limited to one per second. A single hit jumps to that place, the status line says **Showing** and the name, and the pin is labelled. Results are © OpenStreetMap contributors.

![Search for De Hoop Nature Reserve: the status line says Showing De Hoop Nature Reserve, the result sheet names the place, and a labelled search pin sits on the map](images/android/04-search-1-5-0.png)

*A single search hit jumps to the place, with a labelled pin and "Showing …". The World view chip is hidden while search is open.*

### Updates

The app checks for updates when it opens. If a newer Android release with an APK is on the [LasGuide-releases](https://github.com/WildTerrainNavigation/LasGuide-releases/releases) page, it asks you. You can skip that version, or download the update; Android will ask you to confirm the install (you may need to allow **Install unknown apps**). If the release notes include a `sha256:` line, the app checks the file before installing. Drafts, previews and desktop releases are not offered.

### Known limits

- You have to zoom in on the project before you can capture an area.
- Extract and Preview refuse a box over 20 km. You can **Shrink to 20 km**, or draw a smaller one.
- The OpenStreetMap download times out after 90 seconds and has **Cancel**.

### Credits and About

Credits on the map: © OpenStreetMap contributors; Livelox for event listings; swisstopo, IGN and NLS Finland where their file lists are used; MapAnt coverage when those boxes are shown; OpenTopoMap when that basemap, or the topo layer in Preview, is showing; and Natural Earth for the LiDAR coverage outlines.

The **About** screen states the version (1.5.1), the commit, that the app is free for non-commercial use, and the website [lasguide.app](https://lasguide.app). **Help** in About opens this page.

![The About screen: LasGuide 1.5.0 (screenshot), free for non-commercial use, website lasguide.app, and the start of the licences](images/android/06-about-1-5-0.png)

*Taken from LasGuide 1.5.0: About, with the version, the website lasguide.app, and the line that the app is free for non-commercial use.*

Map data © OpenStreetMap contributors ([ODbL](https://www.openstreetmap.org/copyright)). Contours are not part of the OpenStreetMap conversion; they come from LiDAR in the desktop app.

## Previous preview


See also the [releases page](https://github.com/WildTerrainNavigation/LasGuide-releases/releases), [The workflow](Workflow), and [MapAnt maps](MapAnt).
