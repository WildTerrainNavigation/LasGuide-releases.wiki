# Android companion

**Preview available.** The LasGuide 1.4.9 Android companion is a sideload preview. It puts a LasGuide map on your phone, shows your GPS position, and lets you drop field notes. Desktop **1.5.5** is out for Windows, Mac and Linux. The Android app is still the 1.4.9 preview 2.

This preview is not in the Play Store. Nothing syncs to a server, and you do not need an account.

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

**Play Protect.** If Play Protect warns you, tap **More details**, then **Install anyway**. This is a test build, so it is not in the Play Store.

**"This file type can't be previewed."** Some chat or file apps cannot preview an APK. Tap **Open in another app**, then pick **Package installer**.

## What it does

- Opens a LasGuide map export: the PNG or JPG plus its world file (for example `.pgw`). An optional `.prj` file sets the coordinate system; if it is missing, you can type the UTM zone.
- Shows your live GPS position on the map.
- Lets you long-press to drop field notes, then export them as GPX or CSV.
- Can draw an optional OpenStreetMap base layer under the LasGuide map, with a slider for how strongly the map shows through. Tiles you have already viewed are kept on the phone, so that layer still works without a signal.
- Opens your current position, or any note, in [Organic Maps](https://organicmaps.app/).

It works offline. Once the map — and any OpenStreetMap tiles you have already viewed — are on the phone, you do not need a signal.

Map data © OpenStreetMap contributors.

## The screens

These shots are from the preview, on a test phone, with a sample Autzen Stadium map. The numbered labels match the list under each picture.

### Open a map

![The opening screen, with numbered callouts: 1 the hint to open a map folder, 2 Open a LasGuide map to begin, 3 Open map, 4 My location, 5 Export notes](images/android/01-open-annotated.jpg)

1. The hint at the top: open a LasGuide map folder (the PNG plus its `.pgw` world file).
2. The empty map area, until you open a file.
3. **Open map** — pick the folder that holds your export.
4. **My location** — turn on the GPS position.
5. **Export notes** — save your field notes as GPX or CSV.

### A LasGuide map on the phone

![A LasGuide map loaded, with callouts: 1 map file and CRS, 2 long-press to drop a field note, 3 the map export, 4 Open map, 5 My location, 6 Export notes](images/android/02-map-loaded-annotated.jpg)

1. The file you opened, and its coordinate system (here NAD83 / UTM zone 10N).
2. A reminder: long-press the map to drop a field note.
3. The LasGuide map export itself.
4. **Open map**
5. **My location**
6. **Export notes**

### Your GPS and a field note

![The map with a blue GPS dot west of the stadium and a red field-note pin inside the stadium oval, plus the file and accuracy line and the three bottom buttons](images/android/03-gps-and-note-annotated.jpg)

1. The map file and coordinate system, plus your GPS accuracy (5 m in this test).
2. **Your GPS** — the blue dot, here just west of the stadium.
3. **Field note** — the red pin. In this test it sits inside the stadium oval (a note titled "West stadium entrance").
4. **Open map**
5. **My location**
6. **Export notes**

### OpenStreetMap under the map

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

### Open a note in Organic Maps

![The field-note dialog for West stadium entrance, with callouts: 1 Field note, 2 the note text, 3 Open in Organic Maps, 4 Delete, Cancel and Save](images/android/05-organic-maps-action-annotated.jpg)

1. The **Field note** dialog.
2. The note text — here "West stadium entrance".
3. **Open in Organic Maps** — open this note's position in Organic Maps.
4. **Delete**, **Cancel** and **Save**.

The same **Open in Organic Maps** action is also in the bar under the map, for your current GPS position.

## What this preview does not include

- It is not in the Play Store. You sideload the APK yourself.
- There is no account and no sync between the phone and the desktop app. Copy the map folder to the phone, and export notes when you want them on the computer.
- The Android app is still a preview. A full release is planned; see [Proposed releases](Proposed-releases).
- Elevation, slope or a height profile from a DEM is not in this preview. That idea is described on [DEMs and Karttapullautin](DEMs-and-Karttapullautin#lighter-analysis-on-the-android-app).

Planned work for later builds is listed under [What's coming](#whats-coming-planned-not-in-the-current-preview) below.

## What's coming (planned, not in the current preview)

These are plans for later Android builds. They are not in the preview you can download today, and nothing here is a promised date.

**The next build starts on the map.** The app will open straight on the OpenStreetMap view. You can start a new project without a map file. Projects save automatically as you work, and the last one reopens when you start the app.

**Field tools in the next build**

- GPS track recording, saved as GPX
- Compass with true and magnetic bearing to a note
- Distance and area measuring
- Photo notes with direction
- Vegetation check notes for the three runner-blocking greens (ISOM 406 slow run, 408 walk and 410 fight), marked as map correct or map wrong
- Export all of the above as a ZIP

**Basic mode** (the default) is a simple three-step flow, plus your location, notes, track recording and the compass:

1. **Capture area** — mark an area on the map.
2. **Convert to orienteering** — OpenStreetMap roads, paths, water, buildings and open land are drawn as ISOM orienteering symbols, sized for the map scale you choose (1:10,000 or 1:15,000). The converted map is saved in the project and works offline. Tap Convert again to update the area you are looking at.
3. **Save for desktop** — a small area file that the LasGuide desktop app will open so you can pick LiDAR for that area.

**Expert mode** adds more control:

- Multiple template layers (a LasGuide map, a DEM, a GeoTIFF, OpenStreetMap, and the converted orienteering layer). Each layer has show/hide, a transparency slider, and reorder, and those settings are saved with the project.
- DEM height, slope and a height profile. See [DEMs and Karttapullautin](DEMs-and-Karttapullautin#lighter-analysis-on-the-android-app).
- Measuring.
- Later: drawing and editing orienteering symbols, in a similar way to OpenOrienteering Mapper's Android app.

**On the desktop.** LasGuide is planned to get an **Open area from phone** option, so you can load the area file and pick LiDAR for that area.

OpenStreetMap data © OpenStreetMap contributors ([ODbL](https://www.openstreetmap.org/copyright)). Contours are not part of the OSM conversion; they come from LiDAR in the desktop app.

See also [Proposed releases](Proposed-releases), the [releases page](https://github.com/WildTerrainNavigation/LasGuide-releases/releases), and [DEMs and Karttapullautin](DEMs-and-Karttapullautin).
