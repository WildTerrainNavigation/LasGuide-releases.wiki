# Help and how-to: Android and web preview

This page walks you through the LasGuide Android companion one step at a time, with a picture for each screen. It also shows the web preview, which puts the same Android and iPhone screens in your browser. The companion is free for non-commercial use. For what every button does, see [Android companion](Android-companion).

The pictures come from the web preview, so they show the phone screens in a browser, not a photo of a phone. Where the installed app looks or works differently, the text says so.

## Before you start

- An Android phone with Android 7 or newer.
- LasGuide desktop on a computer, from [lasguide.app](https://lasguide.app). The phone plans the project. The desktop downloads the LiDAR, analyses it and makes the map.
- No account. Your project stays on the phone and is not synced to a server.

## Install the Android app

The app is a sideload. It is not in the Play Store.

1. Open the [releases page](https://github.com/WildTerrainNavigation/LasGuide-releases/releases) on the phone.
2. Open the newest release whose name starts with **LasGuide Android**, then tap `LasGuide-Android.apk`.
3. Open the downloaded file. If Android asks, allow **Install unknown apps** for the app you opened it from (Files, Chrome or similar).
4. Tap **Install**. If Play Protect warns you, tap **More details**, then **Install anyway**.

If the download or install is blocked, see [Install troubleshooting](Android-companion#install-troubleshooting).

![The Get the phone app card: plan the project on your Android phone, then make the map in LasGuide desktop, with Download LasGuide-Android.apk and Not now](images/android-help/get-the-app-prompt.png)

*The **Get the phone app** card in the web preview links to the same APK as the release.*

## The main screen

The four steps sit at the top: **① Area › ② Find LiDAR › ③ Map data › ④ Send to desktop**. The next step is green, and a done step gets a ✓. The status line under the steps names the project, scale, UTM zone and Basic or Expert. **Help**, **About** and the ⋮ menu are in the title bar. **Map**, **Notes**, **GPS** and **Layers** are along the bottom.

![The main screen: Help, About and the ⋮ menu in the title bar, the four steps with ① Area selected, the status line, the dashed blue project area with the A4 page frame, the area bar with Preview, Paper and Clear, and Map, Notes and Layers at the bottom](images/android-help/main-screen.png)

*The main screen with a project open. The dashed blue box is the project area, and the thin frame inside is the printable page.*

In the installed app, **Notes** and **GPS** appear on the bottom bar once ④ Send to desktop is done. The web preview shows **Notes** from the start and has no **GPS** button.

## Start a project

1. Tap **Map**. The menu is titled **Projects**.
2. Tap **Start a new project**. The place search opens with the keyboard up. If you pick a place, that becomes the project name. If you just tap the map, it is named "Project 1", "Project 2", and so on.
3. Search for the place, or pan and zoom to it.
4. Tap the map to place the project.

A new project starts with none of the four steps ticked. It is saved under its name as soon as a map-data or LiDAR file-list download starts, or when you export.

![The Projects menu: Start a new project, Open a project or map…, Livelox events near this area…, Close project and Recent files](images/android-help/projects-menu.png)

*Map opens the **Projects** menu.*

![The Start a new project dialog: it uses OpenStreetMap as the base, you tap the map to place the project after Create, with a name field and Cancel and Create](images/android-help/new-project.png)

*An older **Start a new project** dialog with a name field. Now the place search opens instead, and the name is optional.*

![Placing a project called Umsteadpark: the green banner says to tap the map to place it, with Cancel, and the search field shows Umsteadpark](images/android-help/iphone-place.png)

*After **Create**, a green banner asks you to tap the map. You can search first (iPhone view in the web preview).*

### Search and place

Type a place name, decimal or DMS coordinates, or a UTM reference (for example `34S 412345 6123456`), then tap **Search**. There is no search-as-you-type. A single hit jumps to the place. A search result only moves the map; you still tap the map to place the project.

![A search for Glacier National Park: the result sheet says Search result, zooms here, does not place the project, under the green placement banner](images/android-help/search-result.png)

*A search result moves the map but does not place the project.*

## Step ① Area

1. Tap **① Area**.
2. Tap **Draw box**, then drag a box on the map. Drag its corners to resize it. Or use **Use this window** for the area on screen.
3. For any other shape, switch to **Trace shape** (a polygon) and tap the corners. **Use what's on screen** and **Printable area** are there too.
4. Tap **Done**.

Pan is off while you draw; pinch still zooms. Areas are capped at 20 km. The size chip at the top right shows the box size, and **Paper** sets the page size and scale.

![Step 1: select the map area, with Draw box and Use this window on the bar at the bottom](images/android-help/area-step1.png)

*With no area yet, ① Area offers **Draw box** and **Use this window**.*

![Drawing a box: the dashed blue box with the page frame, and the draw bar with Box, Trace shape, Use what's on screen and Printable area, plus Cancel, Clear and Done](images/android-help/area-draw-box.png)

*Drawing the area. **Done** keeps it.*

![The Step 1 help card: drag on the map to draw a box, then drag its corners to resize it, or switch to Polygon and tap the corners](images/android-help/area-help.png)

*The **?** on the draw bar explains the gestures.*

## Step ② Find LiDAR

Tap **② Find LiDAR**. It turns on the LiDAR coverage layer, a rough country-level guide, not exact tiles. Where a public file list exists (Switzerland, France, Finland and the United States), the app lists the LiDAR files that cover your area.

1. Wait while the list loads.
2. Tick the files to keep in the project. LasGuide desktop downloads those later.
3. Tick an aerial imagery layer if you want one with the project.
4. Tap **Save with project**.

![Listing LiDAR files from IGN, with a spinner, over the project area](images/android-help/lidar-searching.png)

*The file list loads.*

![The LiDAR files dialog for a US area: 3 files, 2 ticked, USGS and NOAA Digital Coast, with USGS NAIP aerial imagery, and Cancel and Save with project](images/android-help/lidar-files-us.png)

*A US area: files from USGS and NOAA, with each file's year and size.*

![The LiDAR files dialog for France: three LiDAR HD tiles from IGN, two ticked, and IGN BD ORTHO aerial imagery](images/android-help/lidar-files-france.png)

*A French area: LiDAR HD tiles from IGN.*

![After Save with project: the status line says 2 saved, 2 LiDAR files with the project, and a note that the files and aerial imagery are saved with the project](images/android-help/lidar-saved.png)

*After **Save with project** the status line counts the saved files. In the web preview the note says (mock), because nothing is saved.*

## Step ③ Map data

This step is optional. Tap **③ Map data** to download OpenStreetMap roads, paths, buildings, water and parks for the area and draw them with orienteering symbols. It needs internet once, then works offline. You can skip it and still send the project to the desktop.

Extract and Preview refuse an area over 20 km; tap **Shrink to 20 km** or draw a smaller one. The download times out after 90 seconds and has **Cancel**.

![③ Map data selected on the step bar, with the project area and page frame on the map](images/android-help/map-data-step.png)

*③ Map data on the step bar.*

![The Download map tiles? card: a small offline pack of OpenStreetMap tiles, and MapAnt where it covers the area, at zoom 13 to 15, at most 2 500 tiles, with Not now and Download](images/android-help/offline-tiles.png)

*The app can offer a small offline pack of map tiles for the area.*

## Step ④ Send to desktop

Tap **④ Send to desktop**, or **Export** in the ⋮ menu.

- **Send to desktop (.lgd)** saves the project for LasGuide desktop, or for another phone.
- **Open in Mapper (.omap)** saves a map for OpenOrienteering Mapper. Tick the imagery layers to save next to it as templates, then tap **Open in Mapper** or **Save as…**.
- **Field notes (GPX, CSV, ZIP)** saves your notes.

The step ticks only after the file is written or shared. On the desktop, open the `.lgd` to see the area and pick LiDAR. The desktop does not show drawings or notes from the `.lgd`; save an `.omap` if you want the drawings in Mapper.

![The Export menu: Send to desktop (.lgd), Open in Mapper (.omap) and Field notes (GPX, CSV, ZIP), with Cancel](images/android-help/export-menu.png)

*The Export menu.*

![Imagery layers for Mapper: tick satellite imagery, aerial photos, OpenTopoMap and the LasGuide map to save beside the .omap as templates, with Save as… and Open in Mapper](images/android-help/export-omap-layers.png)

*Choose the imagery to save beside the `.omap`.*

In the web preview, **Open in Mapper** downloads an empty `.omap` that is only georeferenced at the project centre, and asks you to move it into the **OOMapper** folder. The installed app saves the full map straight into **OOMapper**.

## Help and About

**Help** in the title bar lists short tips for each step. In the installed app, **Open the wiki** opens the [Android companion](Android-companion) page. In the web preview, **Help** shows a short note about the preview instead.

**About** shows the version, the commit, that the app is free for non-commercial use, the website [lasguide.app](https://lasguide.app), a language setting, an opt-in for anonymous usage counts (off by default), and the licences and map credits.

![The web preview's Help card: a test preview of the Android screens, not the app itself](images/android-help/help.png)

*Help in the web preview. The installed app shows its tips here.*

![The About card: LasGuide Android with its commit, field companion for LasGuide orienteering maps, free for non-commercial use, website lasguide.app, Language, Share anonymous usage counts unticked, and the licences](images/android-help/about.png)

*About.*

![The ⋮ menu: New project, Expert mode, Export, Help, About and Get LasGuide for desktop](images/android-help/overflow-menu.png)

*The ⋮ menu also has **Expert mode**, **Export**, **Help** and **About**.*

## Layers and the base map

**Layers** shows, hides, fades and reorders layers. Each row has a tick, a slider and up and down arrows. **World view › Paper frame** shows or hides the printable page. **Map** or **Layers** picks the base map: OpenStreetMap, OpenTopoMap, IGN Plan or IGN aerial for France, USGS aerial for the US, swisstopo aerial for Switzerland, or MapAnt for Spain, Luxembourg or France. MapAnt is a rendered picture, not LiDAR.

![The Layers sheet: Notes, Rough phone contours, Satellite imagery, Aerial photos, OpenTopoMap and IGN Plan, each with a tick, an opacity slider and up and down arrows, and World view with Paper frame, then Done](images/android-help/layers.png)

*Layers.*

![The Basemap list: OpenStreetMap, IGN Plan (France) selected, IGN aerial (France), OpenTopoMap, USGS aerial (US), swisstopo aerial (Switzerland), Sentinel-2 cloudless and MapAnt Spain](images/android-help/basemap.png)

*The base map list.*

## Notes

Tap **Notes** for the notes bar. **Point** drops a note where you tap. **Line** draws a line note: tap vertices, then double-tap or **Finish**. **Freehand** draws as you drag, and **Eraser** removes a whole freehand sketch. **Select**, **Undo**, **Redo**, **Delete** and **Done** are on the lower row. You can also long-press the map to drop a pin.

![The notes bar with Point, Line, Freehand and Eraser, Select, Undo, Redo, Finish, Delete and Done, and a tip that explains point, line and freehand notes](images/android-help/notes-bar.png)

*The notes bar, with its first-use tip.*

## Expert mode: Draw, Freehand, Eraser and Undo

Turn on **Expert mode** in the ⋮ menu or in **Layers › Mode**. Once ③ Map data is in, **Draw** joins the bottom bar.

1. Tap **Draw**.
2. On the **Vector** side, pick an ISOM symbol, then **Point**, **Line**, **Area**, **Rectangle** or **Freehand**.
3. Draw on the map. **Finish** ends a line or area, and **Done** closes the bar.

Drawings save with the project and go into the `.omap`.

![The Draw bar on the Vector side: symbol 505, Vector, Freehand, Point, Line, Area and Rectangle, with Select, Undo, Redo, Finish, Delete and Done, and the first-use tip for finger gestures](images/android-help/draw-vector.png)

*The Draw bar on the Vector side, with its first-use tip.*

### Freehand

1. Tap **Freehand** on the Draw bar (or on the notes bar).
2. Pick a line width and a colour.
3. Drag on the map to draw a stroke.

Widths are Thin, Medium, Thick and Extra thick. Freehand uses its own width and colour, not an ISOM symbol, and the Draw and Notes bars share them. In the installed app, **Width** and **Colour** are buttons that open a short list. The web preview shows the widths and colours as swatches on the bar instead.

![Freehand on the Draw bar: a thin black zigzag and a thick red zigzag on the map, with the Width and Colour swatches below, Thick and Red picked](images/android-help/freehand.png)

*Two freehand strokes, one thin and black, one thick and red (web preview swatches).*

### Eraser and Undo

**Eraser** removes a whole stroke when you drag across it. **Undo** brings it back, and **Redo** removes it again.

![After the Eraser: only the black zigzag is left; the red stroke is gone](images/android-help/freehand-eraser.png)

*Dragging the Eraser across the red stroke removed all of it.*

![After Undo: the red stroke is back next to the black one, and Redo is available](images/android-help/freehand-undo.png)

***Undo** brought the red stroke back.*

## Try it in the web preview

The web preview at [lasguide-android-preview.pages.dev](https://lasguide-android-preview.pages.dev) shows the Android and iPhone screens in a browser. It needs no login or install. It mirrors the published Android app, so you can try the steps before you install, or show someone how the app works. It is a preview: it does not save projects, download LiDAR, or make maps.

1. Open [lasguide-android-preview.pages.dev](https://lasguide-android-preview.pages.dev) in a browser on a computer or a phone.
2. Close the **Get the phone app** card with **Not now**, or download the APK from it.
3. Use the screens as you would on a phone. The pictures on this page come from it.
4. Tap **☰ Preview** at the top left to switch between the **Android** and **iPhone** views, or to open the APK link. The same menu also has **Android tablet** and **iPad** views.

![The web preview in a desktop browser: the Android screen in the middle of the page, and the ☰ Preview button at the top left](images/android-help/web-preview-page.png)

*The web preview in a browser, Android view.*

![The ☰ Preview menu open: LasGuide Android design preview with its version, the APK link and SHA-256, and the Android, iPhone, Android tablet and iPad buttons](images/android-help/web-preview-menu.png)

*The **☰ Preview** menu with the APK link and the device buttons: Android, iPhone, Android tablet and iPad.*

### Android view and iPhone view

The Android view is the default. The iPhone view shows the same steps and menus drawn the iPhone way: a status bar and home indicator, segmented step buttons, bottom sheets instead of centred cards, toggles instead of tick boxes in **Layers**, and icons on the bottom bar. There is no iPhone app. On an iPhone, the **Get the phone app** card says so; the app runs on Android phones.

![The web preview in the iPhone view: the iPhone screen in the middle of the page](images/android-help/iphone-page.png)

*The web preview, iPhone view.*

![The iPhone view: status bar with 9:41, segmented steps Area, LiDAR, Map data and Desktop, the project area, and icons for Map, Notes and Layers](images/android-help/iphone-main.png)

*iPhone view: the main screen.*

![The iPhone view's Get the phone app sheet: LasGuide for phones is an Android app, these iPhone screens are a design preview, there is no iPhone app, with Download LasGuide-Android.apk and Not now](images/android-help/iphone-get-the-app.png)

*iPhone view: the **Get the phone app** sheet says there is no iPhone app.*

![The iPhone view's LiDAR files sheet: three LiDAR HD files from IGN, two ticked, and IGN BD ORTHO aerial imagery, with Cancel and Save with project](images/android-help/iphone-lidar-files.png)

*iPhone view: ② Find LiDAR as a bottom sheet.*

![The iPhone view's Export sheet: Send to desktop (.lgd), Open in Mapper (.omap), Field notes (GPX, CSV, ZIP) and Cancel](images/android-help/iphone-export.png)

*iPhone view: ④ Send to desktop.*

![The iPhone view's Layers sheet with toggle switches, opacity sliders and arrows, and Paper frame under World view](images/android-help/iphone-layers.png)

*iPhone view: Layers uses toggles.*

![The iPhone view's ⋯ menu: New project, Expert mode, Export, Help, About and Get LasGuide for desktop](images/android-help/iphone-menu.png)

*iPhone view: the ⋯ menu.*

![The iPhone view's Freehand: a thin black zigzag and a thick red zigzag, with the Width and Colour swatches](images/android-help/iphone-freehand.png)

*iPhone view: Freehand.*

![The iPhone view's Help sheet: a test preview of iPhone-sized screens, not an iPhone app](images/android-help/iphone-help.png)

*iPhone view: Help.*

### Where the preview differs from the installed app

- It runs in a browser and saves nothing. LiDAR **Save with project** is marked (mock).
- **Open in Mapper** downloads an empty `.omap`, georeferenced at the project centre, and you move it into **OOMapper** yourself. The app saves the full map there.
- Freehand **Width** and **Colour** are swatches on the bar. In the app they are buttons that open a short list.
- **Help** shows a note about the preview. In the app it shows tips and **Open the wiki**.
- **Notes** shows from the start and there is no **GPS** button. In the app, **Notes** and **GPS** appear once ④ Send to desktop is done.
- The iPhone view is a design preview only. There is no iPhone app.

See also [Android companion](Android-companion), [Beginner step-through](Beginner-step-through) and the [releases page](https://github.com/WildTerrainNavigation/LasGuide-releases/releases).
