# Version history

What changed in each release, newest first. The current desktop release is **1.6.2** (30 November 2026). The current Android companion is **1.5.1 beta** (6 December 2026). Downloads are on the [latest release](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest) and on [android-v1.5.1](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.1). Pages that still show 1.5.5 screenshots say so in their captions; [The workflow](Workflow), the [Help Guide](Help-Guide), [Analysis Suite](Analysis-Suite) and [Vegetation analysis](Vegetation-analysis) describe 1.6.2, with a short note of what changed after 1.6.1.

LasGuide is free for non-commercial use. Greyed controls marked **Coming in a later version** are not working features yet.

## Android 1.5.1 beta (2026-12-06)
*What's new in Android 1.5.1 beta: the LiDAR file list in step ②, nearby Livelox events, areas capped at 20 km, and the desktop look. Published 6 December 2026 as a sideload (not in the Play Store). Built from commit `4847410`. Downloads on [android-v1.5.1](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.1).*

LasGuide Android is free for non-commercial use. This beta is signed with a new key, so it does not install over 1.5.0: export your `.lgd` projects, uninstall 1.5.0, install 1.5.1, then use **Map › Open map**.

- **② Find LiDAR:** lists the files that cover the area, with names and sizes, for Switzerland, France, Finland and the United States. Tick the files to keep; the `.lgd` carries them to desktop.
- **Livelox:** **Map › Livelox events near this area** keeps nearby public events with the project.
- **① Area and ③ Map data:** drag a box with handles or draw a polygon; two-finger pan; areas are capped at 20 km; map data is cut to the drawn shape. **Redraw area**, **Get map data** and a **Paper** action are on the map.
- **Offline:** notes and export need no GPS fix or location permission.
- **Look:** launcher icon, splash and header logo match LasGuide desktop; Export, Help, About and the step chips have icons.
- **On a phone:** at 360 dp, Export, Help and About move into a ⋮ menu if they would clip; Help and About scroll; status wraps to two lines; targets stay at least 48 dp.

## Android 1.5.0 (2026-12-05)
*What's new in Android 1.5.0: a four-step path (Area, Find LiDAR, Map data, Send to desktop), a world view and place search, MapAnt as a visual basemap, and a `.lgd` that carries the crop to LasGuide desktop. Published 5 December 2026 as a sideload (not in the Play Store). Built from commit `6f95a1d`. Downloads on [android-v1.5.0](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.0).*

LasGuide Android is free for non-commercial use. The phone plans the project; [LasGuide](https://lasguide.app) on the desktop finds the LiDAR, analyses it and makes the map.

- **Steps:** ① Area (drag a rectangle, or use the visible or printable area), ② Find LiDAR (a rough country-level coverage guide; the desktop finds and downloads the tiles), ③ Map data (OpenStreetMap for the whole box, then offline; you can skip this), ④ Send to desktop (save a `.lgd` for the desktop, or an `.omap` for OpenOrienteering Mapper, with a preview before it is written). Done steps get a tick; the next step is highlighted. Field notes stay as their own tab. On a narrow phone the four labels shrink to fit one row.
- **World view and search:** pinch out to the whole world. Search a place name, coordinates, or a UTM reference. Layers has LiDAR coverage, MapAnt coverage, and pins for projects saved on this phone.
- **MapAnt:** Spain, Luxembourg or France can be used as a basemap on top of OpenStreetMap. MapAnt is a visual reference, not LiDAR. Orange boxes on the world view mark coverage for Spain, Luxembourg, France, Finland and Switzerland; live tiles, once you zoom in, stay Spain, Luxembourg and France.
- **Project files:** the `.lgd` writes the captured area as the crop the desktop will use. Save as `.omap` cuts everything to that area. Drawings sit under the map's paths and are included in the `.omap`.
- **Updates:** on every open (at most once an hour) the app checks for a newer published Android release. Drafts, previews and desktop releases are ignored.
- **Also in this release:** dark mode follows the system; hints are a banner at the top of the map; Draw and Notes toolbars keep Select, Undo, Redo, Finish, Delete and Done on a second row; Search, Close, and Map / Notes / GPS / Layers are at least 48 dp tall; the area box is a dashed blue outline with a white halo.
- **Not in this release:** the vegetation density overlay and sliders. Vegetation codes 405, 406, 408 and 410 remain as labels on field notes.

## v1.6.2 (2026-11-30)
*What's new in 1.6.2: the Tune vegetation legend is fixed to four columns, with two rows of two on a narrow panel so every word stays whole; the save preview shows a **Save to:** line and has bigger Save and Cancel buttons; the live greens now update while you drag the Tune sliders. Published 30 November 2026 for Windows, Mac and Linux. Built from commit `97a8425`.*

![What's new in 1.6.2 window](images/whats-new-1-6-2-light.png)
*The What's new in 1.6.2 window lists the changes in plain words: Expert Start pauses so you can tune, Make map starts the map program the first time, Compare uses the names Original and Your changes, three density cuts, and the Save preview. Taken from LasGuide 1.6.2 on a Linux test machine.*

- In Expert mode, **Start** prepares the LiDAR and then pauses so you can tune the layers. The right panel becomes **Tune**, and **Make map** starts the map program the first time, then writes the map file. With Expert mode off, **Start** is still one click.
- Tune vegetation has three density cuts: Runnable forest (405), Slow running (406), Walk (408) and Fight (410), default 30 / 60 / 85. The Default, More runnable and Less runnable presets set all three. A fixed legend above the bar always shows the four words with the ISOM code underneath in grey, at any width. When the panel is too narrow for four columns, the legend switches to two rows of two so every word stays whole. A **Green opacity** slider (default 70 %) sets how strongly the greens cover the map. Dragging a cut or the opacity redraws the map at once, including over the Vegetation preview and in a Compare pane showing Vegetation. After Vegetation, a line shows how much of the area is each of the four classes; the shares add up to 100.
- Before an `.omap` is saved, a preview shows exactly what Save writes: the objects inside the capture-area frame, the scale, symbol set, coordinate system, object count, approximate size, and a **Save to:** line with the folder and file name. **Save** and **Cancel** sit at the top. Cancel writes nothing. The automatic save with Expert mode off skips the preview.
- Projects are format 2. A finished LiDAR analysis, LiDAR preparation or map file is not run again when nothing it depends on changed, so a project can be saved, closed, opened and continued. **File > Save** (Ctrl+S) overwrites the current project; **Save As** always asks where to put it. Old `.lgd` files open and are upgraded on the next save.
- Compare uses the names **Original** and **Your changes**, and the source file name is a hover tip. The Help menu item is **Help Guide**. **Analysis > Export vegetation density…** writes the density PNG with a world file.
- About, the status bar and the Windows setup say 1.6.2.
- **Not in this release:** Boulder detection is still marked "Coming in a later version". Isolated trees is stored only.

Downloads: the [latest release](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest).

## v1.6.1 (2026-11-29)
*What's new in 1.6.1: Compare is easier to read and to trust, Vegetation runs from a DEM already in the folder, and the progress bar finishes on every task. Published 29 November 2026 for Windows, Mac and Linux. Built from commit `7aa66cb`.*

- **Compare defaults.** When both exist, including after a project is opened, the left pane starts as **Original (pullautin)** and the right pane as **Changed**. Those names are the dropdowns (a narrow pane may show only **Original** or **Changed**). → [The workflow](Workflow#8-read-compare) · [Help Guide](Help-Guide)
- **Swap** exchanges the two layers, their pictures, captions and dropdowns.
- Each dropdown shows the layer it names, or a short “isn't made yet — press …” note, instead of a blank tile grid. A Vegetation picture that only covers a preview square is not used as the whole-area layer on a multi-tile map. After a restore, leftover pictures from the previous project are not kept under a new name.
- **Tune.** Vegetation and Slope sliders, with **Update** and **Revert**, sit in a reserved row under CREATE / ANALYSE and no longer cover Generate DEM. In a Compare header, **Tune…** is a gear icon at 1024 and 1280 px. The Tune Vegetation slider moves the two forest-density markers and leaves the canopy-cover marker alone. **Revert** restores the sliders from when Tune was opened, or from the last Update, and refreshes the markers and the preview.
- **Vegetation after a restore.** Opening a project adopts the DEM already in the folder, so Vegetation can run without making contours from the DEM again.
- **Progress and save.** The bottom progress bar reaches 100 % when a step finishes successfully. Cancel or a failed step clears the bar, the busy status and the locked controls. A failed `.omap` save no longer leaves the window looking frozen on **Saving the .omap…**.
- Large LasGuide-generated images can still be opened for export, Compare and preview (the pixel cap is only raised inside a scoped helper). Very large background images copied into an `.omap` are downscaled, with a note in the log.
- At 1024 px, Compare keeps zoom, link and Exit Compare off the maps; “marker”, “the interval” and “Extracted map data – not extracted” wrap instead of clipping mid-word. Dropdowns keep whole words (**Analysis**, **Original**).
- About, the status bar and the Windows setup say 1.6.1.
- **Not in this release:** boulder detection is still marked “Coming in a later version”. The optional false-stream filter was not started.

## v1.6.0 (2026-11-29)
*What's new in 1.6.0: one folder per project, reused outputs, and Find LiDAR fixes for England and parts of Spain. Published 29 November 2026 for Windows, Mac and Linux. Built from commit `6b354c8`.*

- **Project folders.** Each new project gets its own folder, named from the area and the date (for example `devils-lake_2026-11-29`). Map files sit at the top; LiDAR, working files and logs go in `las/`, `work/` and `logs/` beside them. In a 1.6.0 folder, the DEM and hillshade are written under `work/dem` and `work/hillshade`. Opening an older project, or a `LasGuide YYYY-MM-DD HHMM` folder, leaves its files where they are. → [Project files and folders](Project-Files-and-Folders)
- If the output folder is Downloads, Desktop, Documents or the home folder, new projects go under a LasGuide folder there.
- **Reused outputs.** A rerun of the same files and crop skips files that are still valid and rebuilds only missing or stale ones.
- **Find LiDAR.** England uses the current Defra survey catalogue (the previous lookup returned 404). Castilla y León in Spain can auto-download PNOA-LiDAR 2×2 km tiles; elsewhere in Spain, Find LiDAR opens the CNIG Centro de Descargas. → [Finding LiDAR](Finding-LiDAR)
- Vegetation and the map-program clip check stream dense clouds, so a large tile no longer peaks at several gigabytes of RAM just to draw the analysis.
- About, the status bar and the Windows setup say 1.6.0.

## v1.5.8 (2026-11-28)
*What's new in 1.5.8: the analysis settings now drive the saved map. Published 28 November 2026 for Windows, Mac and Linux. Built from commit `145f86b`.*

- **Analysis drives the saved map.** The settings in the analysis pane change the `.omap`, not only the Preview square and Compare. → [Analysis Suite](Analysis-Suite#what-changes-the-saved-map-in-158) · [Vegetation analysis](Vegetation-analysis#what-changes-the-saved-map-in-158)
- **Vegetation:** forest density and the open-land edge change the vegetation the map program draws, and the darker vegetation bands in the `.omap`.
- **Cliffs:** Cliff angle sets how steep a slope has to be to be drawn as a cliff. The slider and the Expert field stay in step.
- **Marsh:** sensitivity is applied when the map is saved. Setting it to 0 removes marsh from the last run.
- **Knolls, form lines and templates:** Knoll sensitivity reaches the map program. The **Small knolls** and **Form lines** check boxes, and the **Templates** choices (hillshade, map image, 0.2 m contours, field-check notes), are saved in the `.omap`.
- **Streams:** the Streams setting draws LiDAR streams as ISOM **306**, and **305** where a larger area drains in.
- **Saved settings:** reopening a run restores every analysis setting (marsh, cliffs, form lines, knolls, boulders and templates), not only a short list.
- **Hillshade:** a hillshade made in the LiDAR file's own coordinate system is moved onto the map's coordinate system, so it lines up with the map.
- **Coming in a later version (grey, not working yet):** **Isolated trees** and **Form line position**. **Extra contours**, **boulder detection** and **roofs** stay grey as in 1.5.6. **Open land with scattered trees (402)** and the forest-start canopy limit still change the preview only, not the saved map.
- **Known issues:** with Find LiDAR open and the text size at 125%, the Map type box is a few pixels too narrow for Sprint 1:4000 (ISSprOM), so the last letters can clip. OpenStreetMap water and LiDAR streams can both appear on the same map. The LiDAR availability legend still reads "Planned for LasGuide 1.5.7" (no regions are marked planned); the release notes list this for a later fix.
- About, the status bar and the Windows setup say 1.5.8.

## v1.5.7 (2026-11-28)
*What's new in 1.5.7: one Settings window. Published 28 November 2026 for Windows, Mac and Linux. Built from commit `a07fc76`.*

- **Files › Settings is one window** for program settings, save locations and defaults, with seven tabs: **General**, **Folders & saving**, **Map defaults**, **Processing**, **Tools**, **Network & data** and **Advanced**. **OK**, **Apply**, **Cancel** and **Reset to defaults** sit together at the top and stay visible when the window is short; only the settings scroll. → [Settings and options](Settings-and-Advanced-Options)
- **Default output folder** (Settings › Folders & saving): a new project starts with this output folder. When it is empty, the last project's folder stays, as before.
- **Tools tab:** says whether WhiteboxTools and the map program are found, with the version and the path, and has **Set up…**, **Locate a copy…** and **Download latest**.
- **Reset to defaults** fills in LasGuide's defaults and saves nothing until you press OK or Apply. Your language and the usage-count choice stay as they are.
- **Advanced tab** can show the tips and questions again, and can clear the learned run timings.
- The Settings category list takes its colours from the theme palette, so the selected row stays readable in light and dark mode.
- **Map defaults:** **Paint building blocks on the map image (experimental, Expert mode only)** paints the blocks onto the map image in Expert mode. It is not saved in the `.omap`; buildings in the `.omap` come from OpenStreetMap. In the narrow Process options panel the same box reads **Paint building blocks (experimental)**, with the Expert-only wording in its tooltip.
- **Processing:** **Forced zone** and **Hemisphere** stay grey unless **UTM zone** is **Force zone**. The **Processor cores** label greys with its field when cores are chosen automatically.
- **Release tools** (not something you see in the app): a clip-guard test checks that labels and buttons stay fully visible at the usual window sizes and text sizes; a screenshot tool packs the release screens in one command; a publish script prepares the GitHub release from a checked folder.
- **Known issue:** the 125% text-size Map type clip described under 1.5.8.
- About, the status bar and the Windows setup say 1.5.7.

## v1.5.6 (2026-11-28)
*What's new in 1.5.6: a clearer workflow (③ LiDAR analysis, a pause before the map file), a compact LiDAR quality readout, LiDAR marsh (308), a contour-interval picker, Livelox events with a date filter, Wales and North Carolina coverage, and many layout and stability fixes. Published 28 November 2026 for Windows, Mac and Linux. Built from commit `bd7f468`. A 1.5.6 cheat sheet (PDF) is attached to that release.*

- **Window and layout:** a 1024 px-wide Expert window keeps the top bar on screen (SUPPORT LASGUIDE, Map files, Declination…, and the scale box). **ISOM 2017-2** and **ISSprOM 2019-2** stay whole at 1024 px; if the symbol name does not fit, the step names shorten and the Crop / Map time guess moves onto its own row. Forest density percentages sit on their own row. Opening a project or changing the output folder shows layer ticks for DEM, hillshade, contours, analysis and map files already on disk. Opacity, the Preview square Style box and the preview legend were rearranged so they stay on screen at 1024 px. Main action buttons sit high in the pane or pinned outside the scrolling list.
- **Workflow and button states:** the step that preps the data is named **③ LiDAR analysis** (short label **③ LiDAR**). **Make map** stays grey until LiDAR analysis has finished successfully for the current files and area. After ③ finishes, Expert mode pauses on the Adjust / analysis-suite panel with a green **Make map** button, so you can review quality, marsh, lakes and contours first; without that pause the run goes from LiDAR to the map file in one click. **Extract map data** is green only when there are LiDAR files and an area. → [The workflow](Workflow)
- **Adjust and preview:** a compact **LiDAR quality readout** (pulse and ground density, ground-under-canopy reach, a leaf-on/off hint when GPS time is present, whether class 6 buildings and class 9 water exist, and a High / Medium / Low confidence line). **LiDAR marsh (308)** from a 1 m grid with one 1–10 sensitivity slider (6 is the usual start); OpenStreetMap wetlands stay a second 308 source, still marked for a field check. A compact **preview legend strip**. A **contour-interval picker** (1, 2, 2.5, 5 or 10 m). The preview-square lake detector draws flat class-9 and low-return lakes. Contours on a feet-unit DEM no longer fail because rasterio is missing. In 1.5.6 the analysis sliders changed the preview square and Compare only; that changed in 1.5.8.
- **Tooltips and Pan:** plain tooltips for each Find LiDAR step and button (and why it is grey), the Make map button, and the Compare pickers. A tooltip that cannot sit below-right of the pointer flips to the left. The Pan tool has an open-hand cursor and a matching closed hand while you drag. Controls with no engine yet (boulder detection, Extra contours every, roofs) stay grey with the tip **Coming in a later version**; the Extra contours interval field is hidden.
- **Livelox:** clicking events on the map opens **Events here**, with a two-handle date filter, a 0.5 / 1 / 2 / 5 km radius, and the same name on the same day grouped as N parts. Find LiDAR no longer freezes while Livelox events load. The app never holds a Livelox API key.
- **Find LiDAR and coverage:** **Wales** as a Raster DEM (Natural Resources Wales / Welsh Government DTM, Open Government Licence v3.0, from DataMapWales). **North Carolina** open NOAA/USGS COPC downloads. The 1 km timing check uses a North Carolina density (about 6.3 points/m²; Simple mode on one core is about 4 minutes). Continue and Download say what happens next and are green when usable. Alaska and Hawaii: the "heights may be ellipsoidal" note no longer shows when the file names its vertical datum, a USGS dataset with no coordinate system listed is no longer guessed as US-feet State Plane, and Alaska datasets with an ESRI index code show their units and a working coordinate-system sidecar.
- **Stability:** opening or starting a project while a job runs shows one message (Cancel the job or Keep waiting); Extract map data reads points on a background thread; the gap at tile joins, including a 13 px white crop margin, is filled; the Find LiDAR download-stop label says Cancelled; Generate DEM only asks to replace results this project's own files made; the edge trim keeps a `.laz` compressed; a Windows system colour no longer crashes the Layers legend at start-up.
- **Dark mode:** the No basemap chip, the preview legend and "Done – shown on map" use dark-theme colours.
- **Problem reports:** similar reports are grouped on the problem-report page (same version, operating system and first line). That release did not deploy the report Worker.
- **Not in 1.5.6:** step caching and the portable project-file format (the 1.5.6 notes said they were planned for 1.5.7; they are not in the 1.5.7 or 1.5.8 notes either).
- About, the status bar and the Windows setup say 1.5.6.

## v1.5.5 (2026-11-27)
*What's new in 1.5.5: an in-app update install, tighter Find LiDAR search and cancel, the Analysis Suite and Compare, Simple mode's five tasks, project template ticks, Fight / no-go as ISOM 411, and Files › Clean up old projects…. Published 27 November 2026 for Windows, Mac and Linux. Built from commit 5bc88e5. Downloads on [v1.5.5](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.5).*

- **Updates:** an available update installs inside the app again.
- **Find LiDAR:** the search stays on the rectangle you drew and uses the country under that rectangle (or the country you picked). Cancel stops the search instead of closing the window; Back returns to the previous step; Continue starts the search. A border-crossing rectangle is searched for every country it touches. Where there is no source, the line says "No country here. Use your own LiDAR files (Files › Add files…)." A catalogue that does not answer in 60 seconds is named, with Retry.
- **Simple mode** has five tasks: **Find LiDAR**, **Extract map data**, **Make map**, **Adjust map**, and **Output**. Make map uses the default templates (hillshade, map image, 0.2 m contours, and field check notes). Analysis tools stay in Expert mode. → [Simple mode](Simple-Mode)
- **Analysis Suite:** **Generate DEM**, **Hillshade**, **Contours**, **Slope**, **Depressions** and **Vegetation** share one job queue. **Cancel** stops the running tool. A newer run of the same tool replaces the one that is waiting. The analysis row stays while **Build map file** is green. Slope, Depressions and Vegetation say Done only after that tool has finished. → [Analysis Suite](Analysis-Suite)
- **Compare** opens a split inside the main window. The right side is **Live (your settings)**; the left is **Saved**, or **Before last change** when an earlier map exists. Lists show only layers that exist. Pan and zoom stay linked until you turn the link off. Esc, **Exit Compare**, or **View › Close Compare** leaves it. → [Analysis Suite](Analysis-Suite#4-compare)
- **Templates and 411:** template ticks (**Hillshade**, **Map image**, **0.2 m contours**, **Field check notes**) belong to the project and default to on. **Add Fight / no-go as ISOM 411 on the map** is off by default. Isolated trees have no symbol number until they are field-checked.
- **Files › Clean up old projects…** lists old project folders at or above the size you set, skips the open project and the recent list, and moves ticked folders to the recycle bin after you confirm.
- **Map:** the Pan button is an open hand. The step bar shows the scale, for example **Scale: Forest (1:7,500)**. Unmerged tile pictures go in `tiles/`. **Files › Free up space…** can remove `tiles/` after a finished merge. The preview square can be 200, 400, 600 or 800 m and is rebuilt from the project files when you move a slider. At a 1024 px-wide window in Expert mode, the Layers pane no longer crowds out the map, so the crop-draw hint stays off the area you are drawing.
- **Elevation grid:** Generate DEM uses the built-in engine. There is no separate engine to install. An older settings file that still names another engine is read as the built-in one.
- **Streams:** the threshold is the area of land that drains into the stream, from 1,000 m² to 50 ha, starting at 1 ha. Below 1 ha the number is in square metres; at 1 ha and above it is in hectares.
- **About** says Wild Terrain Navigation is the company that designs and supports LasGuide. About, the status bar and the Windows setup say 1.5.5.
- **Not in 1.5.5** (moved to 1.5.6): contour pick; Wales and North Carolina LiDAR coverage; the Livelox date slider; problem-report grouping; the preview legend strip; a lake detector the size of the preview square; the 1 km timing check; the gap at tile joins; and several Find LiDAR / queue label fixes. → [Proposed releases](Proposed-releases)

## v1.5.4 (2026-11-19)
*What's new in 1.5.4: Find LiDAR for Luxembourg, Czechia, Poland and Brandenburg, MapAnt Luxembourg, a clearer OCAD symbols note, merged_map.png, lakes that no longer have contours drawn through them, and the Windows install folder under your own Programs directory. Downloads on [v1.5.4](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.4).*

Built from commit 6b8a0c2.

- **Find LiDAR:** a country dropdown for sources outside the US or Canada. **Luxembourg**, **Czechia**, **Poland** and **Brandenburg** download in the app. The Netherlands, New Zealand and Rhineland-Palatinate still open the official page. Place search always says what happened (type a name, Searching…, or no match). → [Finding LiDAR](Finding-LiDAR)
- **Basemaps:** **MapAnt Luxembourg** zooms to the country over OpenStreetMap (tiles from mapant-lasguide.orienteering.lu; credit: Administration du cadastre et de la topographie). → [MapAnt maps](MapAnt)
- **OCAD symbols:** objects in the `.ocd` are tagged with ISOM 2017-2 numbers. LasGuide cannot ship OCAD's official symbol set, so the Symbol Box can look empty until you use **Map → Symbol Set Conversion** in OCAD. A `.crt` table and a short how-to note are saved next to the map. → [OCAD symbols](OCAD‐symbols)
- **Names and folders:** a merged map is saved as `merged_map.png` (an older `merged_pullauta.png` is still listed). The Windows installer keeps a new install in `%LOCALAPPDATA%\Programs\LasGuide`. The map step does not name the map engine in the UI.
- **Maps:** contours and form lines stop at the shoreline, so a contour no longer runs straight across a lake. Exported maps say "Made with LasGuide · lasguide.app" in the margin. **Open output folder** is the blue button; **Open template map** opens the template picture.
- **Look:** distance boxes show the unit in the number (for example "5 m").

## v1.5.3
*What's new in 1.5.3: Latvia and Estonia in Find LiDAR, a tighter Find LiDAR step 1, Livelox events for any search area, MapAnt over OpenStreetMap, a Symbol set choice with IOF-matching OCAD symbols, and a clearer WhiteboxTools download. Built from commit 630e8d8. 1.5.3 shipped; 1.5.4 and 1.5.5 follow above.*

- **Find LiDAR:** **Draw area** and **Clear** sit on one row; **Continue** and **Cancel** sit under the Area line, not in a bar at the bottom of step 1. Steps 2 and 3 still use the pinned footer. Livelox events are listed for any search area, not only a park. A search always ends with a visible result (data, no LiDAR found, or couldn't reach the source, with Try again). **Latvia** and **Estonia** download in the app with no account. → [Finding LiDAR](Finding-LiDAR)
- **Basemaps:** MapAnt Spain, Finland and Switzerland zoom to the country and are drawn on top of OpenStreetMap at the Opacity slider. OpenStreetMap loads on a fresh start, behind the How to start? card. The false "Offline – basemap tiles not loading" bar over a loaded map is gone. The LiDAR availability layer marks what LasGuide itself downloads, including Latvia and Estonia as Excellent. → [MapAnt maps](MapAnt) · [LiDAR availability](LiDAR-availability)
- **Maps:** new maps start at **Forest 1:7500**; an area over 5 km² is suggested as 1:10000, and you can change it any time. **Symbol set** on the Map tab (Automatic, ISOM 2017-2 or ISSprOM 2019-2). LasGuide writes its own IOF symbol sets; a `.crt` cross-reference table is saved next to the `.omap` and `.ocd`. Vegetation and other areas are filled again in the `.ocd`. Printing opens on LasGuide's page. → [Crop and map types](Crop-and-Map-Types) · [Export to OOM](Export-to-OOM)
- **Raster DEM:** the tab no longer has a Start button; **Generate DEM** and the grid size sit at the top. Start stays on the last run-step tab (Hillshade in Expert mode). Generate DEM writes into the results you are looking at, or the newest results folder that already holds a map. **Download WhiteboxTools…** shows progress and a Retry on failure. → [DEM generation](DEM-Generation)

## v1.5.2 (2026-11-16)
*What's new in 1.5.2: Find LiDAR for more countries, a clearer finder, MapAnt and worldwide Livelox basemaps, Forest 1:15000, a vegetation preview, and an Expert DEM step. Downloads on [v1.5.2](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.2).*

Built from commit ffa2eca.

- **Find LiDAR:** Step 1 is **1 Search or select**. Done steps are green and take you back; the current step is marked; a gray step says what to do first. **Continue** / **Download** and **Cancel** stay in a bar at the bottom. The next action you can run is green when it is ready. Place search works worldwide. → [Finding LiDAR](Finding-LiDAR)
- **New in-app downloads** (no account needed): Switzerland (swissSURFACE3D and swissALTI3D), France (IGN LiDAR HD and its 0.5 m MNT), Germany (North Rhine-Westphalia and Bavaria only), and the United Kingdom (Scotland, and England plus its 1 m DTM; Wales is not covered). Elevation grids go to the Raster DEM list, not the LiDAR files. Sweden and Denmark still need their free logins; the Netherlands and Norway still open the official page. → [Finding LiDAR](Finding-LiDAR)
- **Basemaps:** **MapAnt Spain**, **MapAnt Finland** and **MapAnt Switzerland** in the map preview (CC BY 4.0, credited on the map and in About). **Livelox events (world)** clusters orienteering events worldwide. → [MapAnt maps](MapAnt)
- **Start-up:** the **How to start?** card sits on the map and offers three ways in: **Find area on map**, your own LiDAR files, or **Find LiDAR**. → [Getting started](Getting-Started)
- **Maps:** new map type **Forest 1:15000 (ISOM)**; 1:10000 stays the default. **Build map options** in Layers fold open and shut, and **Also save .ocd (OCAD)** can be turned off. The title block says "Made with the help of LasGuide" and can use Letter, Legal, 11×17, A4 or A3 paper. → [Crop and map types](Crop-and-Map-Types) · [Export to OOM](Export-to-OOM)
- **Vegetation preview:** **Results ▾ › Vegetation preview…** shows the vegetation with sliders. This is a preview only; the saved map uses the usual splits. → [Vegetation analysis](Vegetation-analysis)
- **Expert DEM:** an optional **DEM** step right after Hillshade (off by default; click the chip or tick **Make a DEM after each run**). **Download WhiteboxTools…** can fetch WhiteboxTools (MIT licence) from whiteboxgeo.com. → [DEM generation](DEM-Generation)
- **Step bar:** **Open** is now **Results**. Actions you can run (Start, Continue, LiDAR analysis) are green when they are ready; **Results** and other open actions are blue when they are ready; unavailable actions stay gray. **Files › Clean up working files automatically**. → [Menus](Menus#step-bar)

## v1.5.1 (2026-11-12)
*What's new in 1.5.1: European LiDAR inside Find LiDAR, Rerun at another scale, cleaner map files, and a simpler Report a problem form. Downloads on [v1.5.1](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.1).*

Built from commit e4a7dd2.

- **Find LiDAR:** European national LiDAR is inside **Find LiDAR**, not a separate menu. The country is taken from the area you search. Sweden, Finland and Denmark can be listed and downloaded in the app (Denmark still uses your own free Datafordeler API key for that session only; Sweden still uses a free Geotorget account). For the Netherlands, Switzerland, France and Norway, a result row opened the official download page (Switzerland, France and more later moved to in-app download in 1.5.2). **Save to** defaults to a `lidar` folder in your home directory for European results. US and Canada still default to `USGS-LiDAR`.
- **Map scale and title block:** the chosen scale is shown on the step bar. **Rerun…** builds the map again at a different scale, reusing the last run's prepared files. Title-block parts have tick boxes.
- **OpenStreetMap:** after **② Extract map data** finishes, **③ LiDAR analysis** is the next step. Areas are clipped to the crop.
- **Running a map:** the run-time estimate uses the crop, not the whole tiles. **Generate DEM** also grids the crop. Tiles left out by the crop are skipped, not marked failed.
- **Map files:** the map is named **LasGuide YYYY-MM-DD 1-10000**. The `.ocd` is written beside the `.omap`. **Open** on the step bar (renamed **Results** in 1.5.2) shows the last run's Finished files, with **Results folder** and **Logs folder** on the arrow beside it.
- **Report a problem** needs no sign-in. You can attach a log; user names and home folders are taken out, and you can see what will be sent before you press Send.
- **Projects from the phone:** opening a project made on LasGuide Android shows the area on the desktop.

## v1.5.0 (2026-11-11)
*What's new in 1.5.0: language packs download again, tile-join gaps are closed, and Generate DEM writes into the current run folder. Downloads on [v1.5.0](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.0).*

Built from commit 07c5ea6.

- **Language packs** download again (GitHub's current download host is accepted). Packs published with 1.4.8 do not need to be downloaded again if they are already on your computer.
- **Map joins:** a 1-pixel gap along neighbouring 2 km tile edges is closed when the map pictures are stitched.
- **Finished window:** a long warnings list scrolls, and the buttons stay in view. Repeated "crop box doesn't overlap" lines are grouped.
- **Generate DEM:** if you have already made a map in this session, the grid and hillshade go into that run folder (`dem/` and `hillshade/` there).
- **Projects:** opening a project whose LiDAR path has moved looks in `LiDAR-library`, `USGS-LiDAR` and `lidar` for the same file name. Your files are never renamed or moved.

## v1.4.9 (2026-11-11)
*What's new in 1.4.9: Generate DEM, an OCAD `.ocd` next to the `.omap`, an update check at every start, Open logs folder on the step bar, and Support LasGuide. Downloads on [v1.4.9](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.4.9).*

- **Generate DEM (Raster DEM tab):** builds one GeoTIFF elevation grid (DTM) and one hillshade, plus a slope image if that option is on, from the LiDAR files you added. They go into the results folder (`dem/` and `hillshade/`). Large areas stay at the hillshade resolution (1 m by default) and are tiled and merged, not coarsened. Progress shows in the window, and you can cancel. It doesn't change your map. When it finishes, an **Open folder** link opens the results folder.
- **Map files:** **Build map file** also writes an OCAD 12 **.ocd** next to the `.omap`. Both have the same symbols, colors, objects and georeferencing, including the title block and legend as real objects. When a merged hillshade is in the results folder, the `.omap` and `.ocd` use that one image instead of one hillshade per tile. **Files › Save legend & title block…** is removed.
- **Updates:** if update checks are on, LasGuide looks for an update every time it starts. **Skip this version** and **Remind me later** still work. The About checkbox is **Check for updates when LasGuide starts**. **Update now** starts the new Setup with a clean environment.
- **Open logs folder:** a button beside **Open results** on the step bar. It works before a map exists.
- **Support LasGuide** (About, the Help menu and the top bar) opens the PayPal Donate page, with one-time, monthly and yearly options. There is no payment form in the app. A small prompt on the first open of each version says LasGuide is free for non-commercial use, with **Donate**, **Close** and **Don't show this again**. The old **Buy me a coffee** popup is gone.
- **Fixes:** when a large area is split into tiles, points outside a tile are dropped, not folded onto the tile edge, so the joined elevation grid has no false rim.

## v1.4.8 (2026-11-10)
*What's new in 1.4.8: Basic and Expert modes, faster elevation grids, Denmark LiDAR, language packs, a vector title block, Show parks with Livelox events, and disk-space checks. Windows download on [v1.4.8](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.4.8); Mac and Linux are on [v1.4.7](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.4.7).*

- **Basic and Expert:** Simple and Advanced are now **Basic** and **Expert** (switch: **Expert mode**). Basic hides the log and shows a short readout of stage, time elapsed, time left and tile progress; **View › Log** still shows the full log.
- **Faster elevation grids (Expert):** hillshade and other grids can use several processor cores. Optional **PDAL** engine if it is already installed; otherwise the built-in engine is used. Core use is limited so large, dense files are less likely to run out of memory.
- **Raster DEM tab:** its own icon and a **?** linking to [DEMs and pullauta](DEMs-and-pullauta). Leads with **Use my own DEM**; Generate DEM from your LiDAR is marked for a later version.
- **European LiDAR:** **Denmark** lists and downloads tiles with your own free Datafordeler API key (used for that session only, not saved). Netherlands, Switzerland, France and Norway open the official download page. Sweden still needs a free Geotorget account.
- **Languages:** **View › Language** downloads Spanish, French, Swedish, Norwegian, Danish, Finnish and Icelandic packs when you pick them. With Work offline on, LasGuide stays in English if a pack is not already downloaded.
- **Legend and title block:** vegetation labelled **Slow run 406**, **Walk 408** and **Fight 410**; the title block is written as real vector objects in the `.omap`, with a single "LiDAR: source" credit.
- **Find LiDAR:** **Show parks** draws park outlines on the main map and lists that park's Livelox events (past events grayed out). The basemap list adds **LiDAR availability**.
- **Working files and disk space:** **Keep working files** (off by default) deletes each tile's working files after the map is saved; your LiDAR, map and settings are kept. Free disk space is checked before a run and before saving.
- **About and usage counts:** About lists what this version can search or download. Optional **Share anonymous usage counts** (Help) is off unless you turn it on, and in this release counts stay on your computer.
- **Fixes:** Work offline is in the **Files** menu; the rotate-to-magnetic-north dialog shows the angle first; Finished window and result banner agree on tile counts; merge errors show the real reason; dark mode no longer leaves some boxes plain white.

## v1.4.7 (2026-11-09)
*What's new in 1.4.7: Work offline fixes, Finland and Sweden LiDAR downloads, Support button, About and Find LiDAR polish. Windows, Mac (Apple Silicon and Intel) and Linux x86_64 downloads on [v1.4.7](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.4.7).*

- **Work offline:** height check and OpenStreetMap layer are skipped steps (not warnings), with retry buttons in Finished; basemap tiles are not downloaded while offline; the log stays responsive; run-time estimate shows a range and grows with point count.
- **Add folder…:** always includes subfolders. **Map options** renamed **Process options**, with **Optimize for speed…** any time.
- **Support:** quiet **SUPPORT LASGUIDE** (top right) and Help / About open a short popup with optional **Buy me a coffee** (PayPal). Donations are optional; LasGuide stays free for non-commercial use.
- **About and updates:** About fits small screens and says this version covers US, Canada, Finland and Sweden plus your own files. Startup update check at most once a day (can be turned off).
- **Menus:** Find LiDAR under **View** with a Find park tick box; **Files › Run Extract map data again** when OSM data is missing; flatter top bar.
- **European LiDAR:** **Files › Download European LiDAR…** for Finland (CSC Funet, no account) and Sweden (Lantmäteriet; free Geotorget account needed to download). License credit written next to the tiles. Denmark, Netherlands, Switzerland, France and Norway not yet included.
- **Raster DEM:** tab shows Generate DEM (later optional plugin) and Use my own DEM (analysis).

## v1.4.6 (2026-11-09)
*What's new in 1.4.6: DEM contours, slope map, legend and title block, park outlines on the main map, and a language menu. Windows download; Mac and Linux builds are on [v1.4.5](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.4.5).*

- **DEM contours:** when WhiteboxTools is set up and a GeoTIFF DEM is listed, **Make contours from DEM…** writes a shapefile next to the DEM. DEM files stay separate from LiDAR.
- **Support (optional):** quiet **Support LasGuide…** in Help and About opens paypal.me/wildterrainnav. Donations are optional; LasGuide stays free for non-commercial use.
- **Slope map:** Hillshade tab option **Also make slope map** writes a steepness PNG with a degrees color key (purple at/above the cliff threshold).
- **Legend and title block:** **Files → Save legend & title block…** writes a margin card (title, scale, bar, contour interval, magnetic north, symbols, credits).
- **Crop undo:** **Undo crop** on the map toolbar; shorter **Crop** / **Clear all** / **Align** labels.
- **Park outlines:** Find a park draws real park polygons on the main map; **Use as LiDAR area** keeps that outline. Nearby Livelox events stay linked.
- **Language:** **View › Language** (English catalog). More languages are planned later.
- **Fixes:** DEM heights in feet convert to meters before contours; title-block wording and scale bar; slope key matches the cliff threshold; About and Find LiDAR say **View › Work offline**.

## v1.4.5 (2026-11-09)
*What's new in 1.4.5: clearer steps, one Files menu, Advanced mode switch, DEM tab, and Check file help. Windows, Mac (Apple Silicon and Intel) and Linux x86_64 downloads on [v1.4.5](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.4.5).*

- **Step names:** ① Select area › ② Extract map data › ③ LiDAR analysis › ④ Build map file. View › **Advanced processing panel** shows or hides the left panel.
- **Files menu:** one menu for new/open/save project, Add files, Add folder, Find LiDAR, Find a park, output folder and file checks. Work offline, New window and Windows are under **View**.
- **Advanced mode:** one On/Off switch (remembered) instead of separate Simple and Advanced buttons.
- **Advice:** switching to Advanced can tip you if slower options are already on; Keep them, or Turn these off.
- **Declination:** stays gray until a `.omap` is in the output folder.
- **Raster DEM:** new Advanced tab for elevation-grid GeoTIFF files, separate from LiDAR. Optional WhiteboxTools path. Contour export from a DEM arrived in 1.4.6.
- **Check file origin…:** in the Files menu, with a **How this check works** explanation.

## v1.4.4 (2026-11-04)
*What's new in 1.4.4: Livelox events and national forests in the park finder, a close button on the start card, and clearer crop drawing. Windows only: on macOS and Linux, stay on v1.3.3.*

- **Start card:** **How to start?** has a × button (Esc works too), so you can start selecting on the map right away. In a 1024 px window its buttons stack so the whole card fits.
- **National forests:** the park finder also lists 149 US national forests near cities, in pieces of up to 5×5 km (PAD-US 4.1).
- **Livelox events:** pick a park and the finder lists [Livelox](https://www.livelox.com/) orienteering events in or near it, newest first, with past events grayed. Double-click one to open it on livelox.com. The list is updated daily. Orienteering events: Livelox (livelox.com).
- **Drawing a crop:** the yellow how-to box moves to the top of the map when it would cover the crop, and a click hides it. A polygon that crosses itself shows "area: – (crosses itself)".

## v1.4.3 (2026-11-04)
*What's new in 1.4.3: menus that follow Simple and Advanced, and a park finder. Windows only: on macOS and Linux, stay on v1.3.3.*

- **Menus:** in Simple, the Project, Add LiDAR and Help menus show only the everyday entries. Advanced adds New window and Windows (Project), Check file origin… and Check data sources… (Add LiDAR), and Copy diagnostics and Open logs folder (Help). Ctrl+N still opens a new window. Project menu order: New project…, Open project…, Open recent, Save project….
- **Park finder:** **Add LiDAR › Find a park…** searches about 21,000 US state parks, state forests, recreation areas and local parks by name (add a state, e.g. "umstead nc"). The park outline becomes the Find LiDAR search area. Works offline (PAD-US 4.1, USGS).
- **Area labels:** the finder shows the park area; Find LiDAR shows the box area (North/South/East/West) around it.
- **Find LiDAR layout:** the box corners sit in two rows and Clear sits under Draw the box, so everything fits a 1024 px wide window.

## v1.4.2 (2026-11-04)
*What's new in 1.4.2: save and open projects, new map colors, and symbols on the steps. Windows only: on macOS and Linux, stay on v1.3.3.*

- **Projects:** **Project › Save project…** (Ctrl+S) saves your setup as a small .lgd file: input files and folders, the crop, the OpenStreetMap choice, the output folder, Simple/Advanced and the map settings. **Project › Open project…** (Ctrl+O) brings it back. If a file or folder has moved, LasGuide names it and opens the rest. A project file never holds passwords or keys.
- **Map colors:** the selected area is red and the crop outline is dashed blue. A crop shape that crosses itself shows the crossing edges as a thick black line with a yellow edge.
- **Step bar:** small symbols on ② OSM layers, ③ Start and ④ .omap.
- **Behind the scenes:** build-server tests that sometimes failed for timing reasons now give the same result every time.

## v1.4.1 (2026-11-03)
*What's new in 1.4.1: OpenStreetMap you can count on, accuracy checks in the Finished window, Update now installs the update, and one step bar at the top. Windows only: on macOS and Linux, stay on v1.3.3.*

- **OpenStreetMap:** a run no longer goes online for OpenStreetMap. Every map and block uses the file that ② OSM layers downloaded, so a slow or busy server can't stop a run. ② OSM layers and the LiDAR download check the connection for 3 seconds first and offer **Run offline steps only**. A new ⓘ next to ② explains the step. With Work offline on, the Layers panel and status bar say what the run will use.
- **Accuracy checks:** the Finished window shows *Accuracy checks: PASS* (or FAIL), with **Details** for each check in cm. *LasGuide map info.txt* uses the same words.
- **Updates:** on Windows, **Update now** downloads the installer, checks it against SHA256SUMS.txt and runs it; if anything goes wrong it opens the download page. Save your work first.
- **Layout:** one step bar at the top (① Select area › ② OSM layers › ③ Start › ④ .omap, Declination… on the right); one Select area button; the Steps section is now *Run progress*.
- **Smaller fixes:** the Declination window shows the template explanation again (missing in 1.4.0); Find LiDAR picks the ★ set for you; Field check notes has a mouseover.

## v1.4.0 (2026-11-02)
*What's new in 1.4.0: an OpenStreetMap step, one folder per run, templates at the right size in Mapper, and privacy fixes. Windows only: on macOS and Linux, stay on v1.3.3.*

- **OSM layers step:** a new step bar (① Select area › ② OSM layers › ③ Start › ④ .omap) downloads OpenStreetMap data once for the whole area, with Retry if it fails. **Project › Work offline** turns off all online requests.
- **One folder per run:** each run saves into `LasGuide YYYY-MM-DD HHMM`, with the .omap named `LasGuide YYYY-MM-DD.omap` (never overwritten). The folder keeps only the .omap, its templates and *LasGuide map info.txt*.
- **Fixed:** templates in the .omap opened at the wrong size in OpenOrienteering Mapper. Each template now carries its position and pixel size.
- **.omap:** new **Field check notes** option adds a blank see-through template (25 cm pixels) at the top of Mapper's template list. The ④ .omap step saves the .omap again without remaking the map; the Declination window then opens and explains each template.
- **Map symbols:** Index contours have their own Layers row; Forest is split into Light, Fight and No go.
- **Texas:** Find LiDAR also checks TxGIO for the newest set.
- **Privacy:** the .omap no longer contains your folder path. The About box lists what goes online (OpenStreetMap Overpass, map data © OpenStreetMap contributors, ODbL; TxGIO in Texas; the height check).

## v1.3.9 (2026-11-01)
*Maps that line up, contours that join across tiles, and tidier menus. Windows only: on macOS and Linux, stay on v1.3.3.*

- **Maps line up:** your data keeps its own datum (a NAD83 file stays in NAD83 UTM). The run stops before it starts when files use different projections, when LasGuide can't tell which one they use, or when a file has no ground points, and gives you plain options. Heights in feet are found and converted. After each run the log and *LasGuide map info.txt* give the alignment check in cm. → [Accuracy checks](Accuracy-Checks)
- **Contours and big areas:** contours in the .omap join across tile edges (they used to stop up to 3 m short), the merged 0.2 m template has no white line along the joins, and the .omap gets one merged template for the whole area. After a merge, the log says whether any tile join has a gap. → [Large areas](Large-Areas)
- **After a run:** **Declination…** has its own button by the run clock, and the declination window opens by itself once the .omap is saved. → [Export to OOM](Export-to-OOM#magnetic-north). New **Keep intermediate files** option (off by default): working files are deleted after a successful run, and kept when the alignment check fails or doesn't run. → [Settings](Settings-and-Advanced-Options#where-files-live)
- **Find LiDAR:** picks the newest set you can download directly; a newer set that is only on a website gets a plain link. Long names are shortened in the middle. Fast downloads write 2 × 2 km tiles. → [Finding LiDAR](Finding-LiDAR), [How US LiDAR download works](Finding-and-Downloading-US-LiDAR)
- **Map and menus:** the selection is blue and the crop is dashed red-orange; tiles are 2 × 2 km. The **Layers** panel is split into **OSM options and import** and **.omap options**, with a legend toggle and an info icon. **New window** and **Windows** moved to **Project ▾**, **Check file origin…** and **Check data sources…** to **Add LiDAR ▾**, the rotation popup and the 1:N scale to the Map options. **About** has a **Report a problem…** button.
- **Privacy:** to spot heights in feet, LasGuide sends up to 5 latitude/longitude points per LiDAR file (up to 3 files) to api.open-meteo.com (Copernicus DEM), or up to 3 points to the USGS Elevation Point Query Service if that fails. Nothing else is sent. Set `LASGUIDE_OFFLINE=1` to skip the check. **Report a problem…** now also takes out coordinates written with colons or letters.
- **Known limits:** **Report a problem…** can't spot a name written all in lower case or all in capitals, or a coordinate with a unit (45.52 m); read the form before you send it. Contour joining closes gaps up to 3 m; form lines that end in the overlap between tiles are left as they are.

## v1.3.8 (2026-11-01)
A shorter toolbar (13 controls to 8: **Project ▾**, **Add LiDAR ▾**, **Find LiDAR…**, **Simple / Advanced**, **Open results**, **View ▾**, **Help ▾**), one **⋯** menu in the log header, and smaller clean-ups. Windows only.

## v1.3.7 (2026-10-27)
The automatic .omap of a big area uses the single `OUT/merged/merged.png` as its map picture instead of one per block, and **Report a problem…** takes out degrees-minutes-seconds coordinates whole. Windows only.

## v1.3.6 (2026-10-26)
Big areas just work: files bigger than 2.5 km on a side are cut into blocks of about 2 × 2 km, mapped side by side and merged into one map in `OUT/merged/`. The .omap is saved after every run and carries an origin code (**Help › Check file origin…**). Very big map previews work. New **Help** menu: **Report a problem…**, update check and **Check data sources…**. Windows only. In this version a split area's .omap had one background picture per block (fixed in v1.3.7). → [Large areas](Large-Areas), [Help menu](Help-Menu)

## v1.3.5 (2026-10-26)
The new name **LasGuide**, cleaner .omap maps (ISOM 2017-2 / ISSprOM 2019-2, undergrowth, marsh from OpenStreetMap, magnetic north lines, the *Created with LasGuide* stamp), cliffs that never cross contours, much faster lakes and ponds, OpenStreetMap retries, and **① Select area** before **② Crop area**. The optional PDAL path was removed. Windows only.

## v1.3.4 (2026-10-22)
Save as .omap for OpenOrienteering Mapper, OpenStreetMap layers as ISOM DXF / GeoJSON, exact polygon crop and **Clear crop and selection**. Includes the v1.3.3.1 hotfix (Theme menu, readable menus, **‹ Back** in the finder). Windows only.

## v1.3.3 (2026-10-19)
Light and dark themes, map types (Forest 1:10000 / 1:7500, Sprint 1:4000), Canada (NRCan, LidarBC) in the finder, lake and pond detection, and the PolyForm Noncommercial license. At the time, this was the current release for macOS and Linux; later releases again shipped all three platforms together.

## v1.3.2 (2026-10-18)
"Clip" became **Crop**, with box or polygon. Slow work moved to the background so the window doesn't freeze, crash logs and **Copy diagnostics** on the next start, and ⚡ fast USGS download.

## v1.3.1 (2026-10-18)
Safer feet handling in Simple mode, a resizable File info window, automatic CPU cores, a run-time estimate next to **▶ Start**, **Show results…** for earlier runs, and the control-flag app icon.

## v1.3.0 (2026-10-18)
Windows installer and macOS disk images. Simple mode reprojects US feet and lat/lon data automatically, and Start checks each file's CRS against where the data lies.

## v1.2.0 (2026-10-18)
First public ready-to-run builds for Windows, macOS and Linux, with the Info → Reproject → Merge → Clip → Hillshade → Map workflow, Simple and Advanced modes and the live map.

## Coming next
**1.5.6 is not published yet.** There is no 1.5.6 download on the [releases page](https://github.com/WildTerrainNavigation/LasGuide-releases/releases). What is already in the unpublished 1.5.6 development source, and what is still later, is on [Proposed releases](Proposed-releases).
