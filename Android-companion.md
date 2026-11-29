# Android companion

The LasGuide Android companion is free for non-commercial use. It puts a LasGuide map on your phone, shows your GPS position, and lets you drop field notes.

**The published Android download is still the 1.4.9 preview 2.** It is a sideload preview, not in the Play Store. Desktop **1.5.8** is out for Windows, Mac and Linux. Nothing syncs to a server, and you do not need an account.

Test builds that are not released yet go further: they open on a world map, let you capture an area, extract OpenStreetMap data, and save a project for the desktop app. Those builds are described [below](#in-test-builds-not-released-yet). They are not a published Android release.

Website: [lasguide.app](https://lasguide.app).

## Download

Get it from the [android-v1.4.9-preview2](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.4.9-preview2) release, or download the [APK](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/download/android-v1.4.9-preview2/LasGuide-v1.4.9-preview2.apk) directly.

- Android 7 or newer
- SHA-256: `40598cc968e4c577ebe7bb9523c92d9d96507d284accbd5978f9eccbd6016a89`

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

**Play Protect.** If Play Protect warns you, tap **More details**, then **Install anyway**. This is a sideload preview, so it is not in the Play Store.

**"This file type can't be previewed."** Some chat or file apps cannot preview an APK. Tap **Open in another app**, then pick **Package installer**.

## The 1.4.9 preview

This is what the published preview does. The screens below are from that preview. Test builds use a different layout, described later on this page.

### What it does

- Opens a LasGuide map export: the PNG or JPG plus its world file (for example `.pgw`). An optional `.prj` file sets the coordinate system; if it is missing, you can type the UTM zone.
- Shows your live GPS position on the map.
- Lets you long-press to drop field notes, then export them as GPX or CSV.
- Can draw an optional OpenStreetMap base layer under the LasGuide map, with a slider for how strongly the map shows through. Tiles you have already viewed are kept on the phone, so that layer still works without a signal.
- Opens your current position, or any note, in [Organic Maps](https://organicmaps.app/).

It works offline. Once the map — and any OpenStreetMap tiles you have already viewed — are on the phone, you do not need a signal.

Map data © OpenStreetMap contributors.

### The screens

These shots are from the 1.4.9 preview, on a test phone, with a sample Autzen Stadium map. The numbered labels match the list under each picture. In this preview the buttons at the bottom are **Open map**, **My location** and **Export notes**.

#### Open a map

![The opening screen, with numbered callouts: 1 the hint to open a map folder, 2 Open a LasGuide map to begin, 3 Open map, 4 My location, 5 Export notes](images/android/01-open-annotated.jpg)

1. The hint at the top: open a LasGuide map folder (the PNG plus its `.pgw` world file).
2. The empty map area, until you open a file.
3. **Open map** — pick the folder that holds your export.
4. **My location** — turn on the GPS position.
5. **Export notes** — save your field notes as GPX or CSV.

#### A LasGuide map on the phone

![A LasGuide map loaded, with callouts: 1 map file and CRS, 2 long-press to drop a field note, 3 the map export, 4 Open map, 5 My location, 6 Export notes](images/android/02-map-loaded-annotated.jpg)

1. The file you opened, and its coordinate system (here NAD83 / UTM zone 10N).
2. A reminder: long-press the map to drop a field note.
3. The LasGuide map export itself.
4. **Open map**
5. **My location**
6. **Export notes**

#### Your GPS and a field note

![The map with a blue GPS dot west of the stadium and a red field-note pin inside the stadium oval, plus the file and accuracy line and the three bottom buttons](images/android/03-gps-and-note-annotated.jpg)

1. The map file and coordinate system, plus your GPS accuracy (5 m in this test).
2. **Your GPS** — the blue dot, here just west of the stadium.
3. **Field note** — the red pin. In this test it sits inside the stadium oval (a note titled "West stadium entrance").
4. **Open map**
5. **My location**
6. **Export notes**

#### OpenStreetMap under the map

![The LasGuide map drawn over an OpenStreetMap base layer, with callouts on the file and CRS line, the GPS dot, the field-note pin inside the stadium, the OpenStreetMap credit, the OSM Map toggle, the opacity slider, Open in Organic Maps, and the Open map, My location and Export notes buttons](images/android/04-osm-base-annotated.jpg)

This is the same Autzen map with the OpenStreetMap layer turned on. The stadium oval and the roads around it line up.

1. **Map file and CRS** — the export you opened, and its coordinate system.
2. **Your GPS** — the blue dot, west of the stadium.
3. **Field note** — the red pin, inside the stadium oval.
4. **© OpenStreetMap contributors** — credit for the base map.
5. **OSM Map** — turn the OpenStreetMap layer on or off.
6. The **opacity** slider — how strongly the LasGuide map shows over the base layer.
7. **Open in Organic Maps** — send your current position to Organic Maps (or to another maps app, if Organic Maps is not installed).
8. **Open map**
9. **My location**
10. **Export notes**

Tiles you have already viewed are stored on the phone, so this layer still appears when you have no signal. The rest of the app works offline with the layer turned off, or with only those cached tiles.

#### Open a note in Organic Maps

![The field-note dialog for West stadium entrance, with callouts: 1 Field note, 2 the note text, 3 Open in Organic Maps, 4 Delete, Cancel and Save](images/android/05-organic-maps-action-annotated.jpg)

1. The **Field note** dialog.
2. The note text — here "West stadium entrance".
3. **Open in Organic Maps** — open this note's position in Organic Maps.
4. **Delete**, **Cancel** and **Save**.

The same **Open in Organic Maps** action is also in the bar under the map, for your current GPS position.

### What the 1.4.9 preview does not include

- It is not in the Play Store. You sideload the APK yourself.
- There is no account and no sync between the phone and the desktop app. Copy the map folder to the phone, and export notes when you want them on the computer.
- It does not open on a world map, capture an area, extract OpenStreetMap data, or save a `.lgd` or `.omap`. Those are in [test builds](#in-test-builds-not-released-yet) that are not released yet.
- Elevation, slope or a height profile from a DEM is not in this preview. Expert mode in the test builds can load a DEM (`.asc`) and show those. LiDAR analysis still runs in the desktop app; see [DEMs and pullauta](DEMs-and-pullauta#lighter-analysis-on-the-android-app).

## In test builds (not released yet)

These features are in test builds that are not released yet. They are not in the 1.4.9 preview you can download today, and they are not a published Android release. The layout is different: a step bar at the top, **Save / Export** in the title bar, and **Map**, **Notes**, **GPS** and **Layers** at the bottom (plus **Draw** in Expert mode). Dark mode follows the system setting; the map itself stays light.

**It starts on the map.** The app opens on the OpenStreetMap view, centred on the last known position. You can start a new project without a map file. Everything saves as you go, and the last project reopens when you start the app.

**The steps** sit at the top, in this order: **① Select area** › **② Extract map data** › **③ Analysis** › **④ Build map file**. The next step is highlighted; done steps get a ✓. **Scale** and the symbol set (ISOM 2017-2 or ISSprOM 2019-2) sit on that bar.

**① Select area.** Drag a rectangle on the map (pan is off while you do; pinch still zooms), or use the visible or printable area. The box stays on top of every layer. **Preview** shows the OpenStreetMap features it will capture, with topo and MapAnt, before you extract or save.

**② Extract map data.** Downloads OpenStreetMap roads, paths, water, buildings and open land for the area once, and draws them as ISOM or ISSprOM symbols at 1:4 000, 1:5 000, 1:7 500, 1:10 000 or 1:15 000. The converted map is saved in the project and then works offline. You can skip this step, run Extract again, or rescale the symbols only. If a side of the box is over 2.1 km, Extract and Preview are blocked. A dialog offers **Shrink to 2.1 km**, which shrinks the box around its centre, or **Draw a smaller area**. Downloading OpenStreetMap data times out after 90 seconds, and the **Downloading OpenStreetMap…** dialog has a **Cancel** button.

**③ Analysis.** Opens after ②, or after **Skip this step**. Use it for layers, field notes and checks. LiDAR analysis itself runs in the LasGuide desktop app on the `.lgd` from ④.

**④ Build map file** opens **Save / Export**:

- **Save .lgd to a folder** or **Share .lgd…** — a LasGuide project for the desktop app and for another phone (**Map › Open map › Open a LasGuide project (.lgd)**).
- **Save as .omap (Mapper)** — an OpenOrienteering Mapper file. If a MapAnt basemap is showing, you can also save the `.omap` with that picture as a `.zip`.
- **Export field notes (GPX / CSV / ZIP)** — notes, and a ZIP that can include the track and photos.

On the desktop (1.5.1 and later), opening a project made on the phone shows the area so you can pick LiDAR. The desktop does not show drawings or notes from that file; save as `.omap` if you want the drawings in Mapper.

**Map, Notes, GPS and Layers.** Tap a group to open its menu. Long-press repeats that group's last-used tool.

- **Map** — **Basemap: OpenStreetMap or MapAnt…** (OpenStreetMap, or MapAnt Spain, Luxembourg or France drawn on top of it; MapAnt is a visual reference, not LiDAR). **Open map** can open a folder, a PNG or JPG with its world file, a new project, a `.lgd`, or a recent project, and can attach a LasGuide map to the project you already have. **Export field notes**.
- **Notes** — point, line or freehand notes. **Photo note at my position** stores the direction the camera faced (true and magnetic). **Vegetation check at my position** uses the three runner-blocking greens (ISOM 406 slow run, 408 walk and 410 fight), marked as map correct or map wrong. You can still long-press the map to drop a pin.
- **GPS** — **My location**, **Record GPX track**, **Compass** (true and magnetic bearing to a note), and **Open in Organic Maps**.
- **Layers** — show, hide, fade and reorder layers. **Mode: Basic → Expert** (Basic is the default). **Open vegetation density…**, and the world-view toggles below.

**Expert mode** (Layers › Mode) adds:

- **Draw** (once ③ Analysis is open): pick an ISOM symbol, then Point, Line, Area, Rectangle or Freehand. Select, Undo, Redo, Finish, Delete and Done stay on the lower row. Drawings save with the project and go into the `.omap`.
- **Measure distance and area**.
- **Load DEM (.asc)**, which can show elevation and slope at your GPS position, and **Height profile along a line**.
- **Add template…** — a PNG or JPG with its world file, or a DEM `.asc`. GeoTIFF is not supported on the phone.

**World view.** Pinch out past the project (about 8,000 km on the project map; the 1.4.9 preview stopped at about 45 km) and the map switches to a world map, drawn from OpenStreetMap tiles in Web Mercator. In **Layers**, under **World view**, you can turn on:

- **LiDAR coverage** — a rough country-level guide, with grades Excellent, Good, Fair, Poor, Unknown and Not assessed. Country outlines are from Natural Earth.
- **MapAnt coverage** — extents for Spain, Luxembourg, France, Finland and Switzerland. Live MapAnt tiles are only for Spain, Luxembourg and France, and only once you have zoomed in. Finland and Switzerland show as outlines.
- **LasGuide maps** — pins and footprints of projects saved on this phone. Tap a pin to open it.

Search accepts a place name, decimal or DMS coordinates, or a UTM reference (zone and hemisphere, for example `34S 412345 6123456`). Place-name search uses Nominatim, and only when you tap **Search** — there is no search-as-you-type, and requests are limited to one per second. Zoom back in over the project and you return to the usual UTM map.

**Vegetation sliders.** **Open vegetation density…** opens a mid-story vegetation-density PNG and its `.pgw` world file. Sliders recolour it on the phone: **Open / 406**, **406 / 408** and **408 / 410**, plus **Opacity**. The default cuts are 30, 60 and 85 percent, with opacity at 70 percent. **Reset to defaults** puts those values back.

**In-app update.** Test builds can check GitHub Releases about once a day when the phone is online. If a newer version is found, an **Update available** prompt can download it, check a SHA-256 checksum when the release notes include one, and install it. You can choose **Later**. This prompt is not in the 1.4.9 preview, and it is not turned on in a published Android release.

**Known limits** in these test builds: you have to zoom in on the project before you can capture an area, and the **World view** chip sits under the search bar.

**Credits** in these test builds: MapAnt; OpenTopoMap (when that basemap, or the topo layer in Preview, is showing); Natural Earth (LiDAR coverage outlines); and © OpenStreetMap contributors.

## Still being worked on

A preview of the `.ocd` (OCAD) file, before you save it, is being worked on. It is not in the 1.4.9 preview, and it is not in the test builds yet.

OpenStreetMap data © OpenStreetMap contributors ([ODbL](https://www.openstreetmap.org/copyright)). Contours are not part of the OSM conversion; they come from LiDAR in the desktop app.

See also [Proposed releases](Proposed-releases), the [releases page](https://github.com/WildTerrainNavigation/LasGuide-releases/releases), [DEMs and pullauta](DEMs-and-pullauta), and [MapAnt maps](MapAnt).
