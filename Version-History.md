# Version history

What changed in each release, newest first. The newest **published** desktop release is **1.8.4** (25 December 2026). The current Android companion is **1.5.10** (17 December 2026). Published downloads are on the [latest release](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest) and on [android-v1.5.10](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.10). The other pages describe the app as it works now and do not name a version. Some pictures are older; their captions say what the window does now.

LasGuide is free for non-commercial use. Greyed controls marked **Coming in a later version** are not working features yet. In 1.6.3 that list was Isolated trees, Form line position, Extra contours and roofs. Boulder detection works, and since 1.6.4 so does Isolated trees (417).

## v1.8.4 (2026-12-25)
*What's new in 1.8.4: bug fixes from the 1.8.3 playtest: saved tile maps kept for Rerun and Make map, Windows dialog and preview fixes, Save project with no project open, and Find LiDAR place picks. Published 25 December 2026: [v1.8.4](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.8.4).*

LasGuide is free for non-commercial use.

### Save
- After a saved map, the tile maps stay in the project folder. File › Rerun all steps, then Build map file › Make map, can write the .omap again. Cleanup no longer deletes those tile maps.

### Windows
- After a save, the rotate dialog and the step tip wait until the Finished window is closed. They no longer open on top of it and block clicks.
- Closing Preview before save no longer closes the app.
- Support LasGuide opens the browser without freezing the window.
- In Preview before save, Save responds at once and shows that the map is being saved.

### Projects
- Save project with no project open does not write the project into the folder the program runs from.

### Find LiDAR
- Picking a large place such as Tokyo puts the area on that place, not in the ocean at the centre of a bounding box that reaches distant islands.
- After MapAnt Estonia, picking Wellington switches the map to MapAnt New Zealand and moves the view there.

## v1.8.3 (2026-12-23)
*What's new in 1.8.3: safer Replace when saving a map, clearer settings wording, and fixes for the preview and project folders. Published 23 December 2026: [v1.8.3](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.8.3).*

LasGuide is free for non-commercial use.

### Save
- Replace on Build map file, and Make map → Replace, keeps the old saved .omap, .ocd and .crt until the new map is saved. The old map is then moved to a backup. If the new save fails or is cancelled, the old saved map stays in place.
- A finished map waiting in a preview folder is named by its real path. Closing the preview does not say nothing was saved when that map is still there, and opening the project again still offers Save.

### Settings
- Keep working files after a run, and Also keep DXF files, say they do not protect the saved map.
- Map files are no longer described as never overwritten. Replace moves the old saved map to a backup.
- A blank Default output folder does not keep the last project's folder.

### Preview
- If Preview before save is open but hidden, restoring the minimized main window brings that preview back and it can take clicks.

### Projects
- A new area or tile is not saved into the previous or currently open project's folder. Adding a tile does not overwrite another project's .lgd.

## v1.8.2 (2026-12-21)
*What's new in 1.8.2: fixes for Find LiDAR and parks, project folders, CRS handling, multi-tile results, MapAnt output and crash recovery. Published 21 December 2026: [v1.8.2](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.8.2).*

LasGuide is free for non-commercial use.

### Find LiDAR, parks, and project folders
- Clicking a visible park boundary on OpenStreetMap now selects the park even when Crop + Box mode is active, and keeps your current map layer and zoom instead of switching to LiDAR availability and zooming out.
- New projects saved after picking a named park now default to the park name (for example `Raven_Rock_State_Park.lgd`) instead of the raw LiDAR dataset slug.
- New-project Save As now defaults to the parent projects folder instead of opening inside a previous project's folder.
- Fixed Find LiDAR panel layout at 1024×540 (`Save project…`, the area line, and park buttons stay unclipped), replaced the confusing diagonal arrow icon next to Pan with `Full`, and auto-hid Find LiDAR while Compare is open.

### Multi-tile, CRS, MapAnt, and recovery fixes
- Centralized `.crs.json` sidecar CRS lookup so files without a LAS header CRS (such as Czechia DMR 5G) keep their projected CRS across the UTM check, preview overlays, alignment check, `.omap` export, and `.prj` files.
- Excluded class-9 water and class-18 noise from automatic ground marking and added a warning when a tile is mostly water with no usable ground.
- Separated non-fatal warnings (such as missing OpenStreetMap data) from tile failures in the Results window so clean multi-tile runs report accurate tile counts.
- Fixed reruns after retrying OSM so step ④ Build map file runs cleanly and `LasGuide map info.txt` keeps the save step, alignment check, and source CRS.
- Fixed Luxembourg MapAnt full-map output so it writes to its own folder instead of a previous project's `Output:` folder.
- Fixed crash-recovery restore of an unsaved session with finished tiles so ④ Build map file is enabled.

## v1.8.1 (2026-12-20)
*What's new in 1.8.1: more Find LiDAR coverage and official pages, and fixes for the 1.8.0 playtest, layout and Tune problems. Published 20 December 2026: [v1.8.1](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.8.1).*

LasGuide is free for non-commercial use.

### Find LiDAR coverage and downloads
- Added verified national and regional LiDAR coverage and official download pages for New Brunswick (direct download), Nova Scotia, Hungary, Portugal, Latin America, Lithuania, Ireland, Iceland, Hong Kong and Taiwan.
- Fixed Quebec routing (including Mont-Tremblant) and updated moved official portals for Thuringia and South Tyrol.
- Official-page countries are now offered directly in Find LiDAR.
- Fixed Stop search / Find LiDAR cancel so cancelling stops cleanly instead of leaving a search running.

### Playtest, layout and Tune fixes
- Fixed Windows and Linux 1.8.0 GUI playtest bugs, including freezes, Compare layout alignment, and keeping **Skip analysis** whole beside **Make map** at 1024×540.
- Fixed Tune-pane layout oscillation and kept the LiDAR quality line inside the 1024×540 Tune pane.
- Kept Open land visible in Beginner mode and fixed stream-slider repaints so the map stays still while adjusting streams.
- Stopped creating project folders on disk before Save project is chosen.
- The free-space check now estimates from the files a run actually keeps.

## v1.8.0 (2026-12-18)
*What's new in 1.8.0: terrain presets and Suggest from data in Tune, more Find LiDAR and MapAnt coverage, and fixes. Published 18 December 2026: [v1.8.0](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.8.0).*

LasGuide is free for non-commercial use.

### Tune presets and Suggest from data
- A Terrain preset at the top of the analysis panel sets every tool at once: Open farmland, Mixed forest, Rocky/steep, Wetland or Urban park.
- Each tool keeps its own presets, named for the terrain. Vegetation: Open, Mixed, Dense. Water: Dry, Normal, Wet. Cliffs: Gentle, Normal, Rugged. Mixed and Normal are the settings the sliders already start on.
- Choosing a tool's preset after a terrain preset changes only that tool.
- The sliders sit under Fine-tune. It starts closed in Beginner and open in Expert. Dragging a slider sets that tool to Custom.
- A preset refreshes the 500 m live preview straight away.
- With Compare open, presets are one dropdown. Outside Compare they are buttons.
- Suggest from data in the Tune panel estimates starting settings from the loaded map data.

### Find LiDAR and MapAnt coverage
- Added verified national LiDAR coverage and official download pages for Slovenia, Czechia, Belgium, Italy, Slovakia, Australia, Austria, South Korea and South Africa, and updated the official Japan LiDAR page.
- Fixed Find LiDAR keeping a stale country when the selected place or map centre changes.
- Added MapAnt Estonia and New Zealand, and updated MapAnt Luxembourg to its official host.

### Fixes
- Fixed the Whitebox checkbox swallowing clicks so the tick follows each click.
- Fixed Knolls & depressions and other Advanced rows staying on *(running…)* after finishing.
- Fixed Show parks re-listing on every redraw.
- Fixed re-running Make map after lowering the first density limit on a cropped run when using kept prepared LiDAR.
- Fixed 1024×540 window layout issues and playtest bugs.

## Android 1.5.5 (2026-12-07)
*What's new in Android 1.5.5: a new project starts clean, paper and scale carry over from your last project, a shorter status line while you place a project, and quiet saving when a download starts. Published 7 December 2026 as a sideload (not in the Play Store). Built from commit `66efc85`. Downloads on [android-v1.5.5](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.5).*

LasGuide Android is free for non-commercial use. If you have 1.5.0, export your `.lgd` projects and uninstall it first; 1.5.1 and later install over each other.

- **A new project starts clean:** none of the four steps is ticked, and no area, LiDAR selection, map data or desktop-sent flag is left over. Cancel, or reopening the earlier project, brings its own ticks, area and paper back.
- **Paper and scale:** a new project opens with the paper and scale you used last (A4 at 1:15 000 the first time). Each project keeps its own.
- **Status line:** while you place a project it reads like "Umstead State Park · 1:15 000 · UTM 17N · Expert · Tap the map to place the project." The long instructions stay in the green banner.
- **Saving:** a new project is saved quietly, under the name you gave, only when a map-data or LiDAR file-list download starts, or when you export a `.lgd` or `.omap`. Drawing, changing paper or scale, menus, Notes, GPS, Livelox, the step chips and Back do not ask you to save.

## Android 1.5.4 (2026-12-07)
*What's new in Android 1.5.4: USGS and swisstopo aerial photos, OpenTopoMap and aerial photos as fadeable layers, and a clearer Livelox list. Published 7 December 2026 as a sideload (not in the Play Store). Built from commit `0263bf6`. Downloads on [android-v1.5.4](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.4).*

LasGuide Android is free for non-commercial use.

- **Aerial photos:** USGS aerial photos for the US (including Alaska and Hawaii) and swisstopo aerial photos for Switzerland, next to IGN aerial for France, in the Basemap list.
- **Topo and aerial as layers:** fade OpenTopoMap or aerial photos over the basemap from Layers, each with its own slider, saved with the project. They need a connection and are not saved for offline use.
- **Livelox list:** only events within the stated distance are listed, the list shows when there is more to scroll, and it says when it was updated.
- **MapAnt message:** tap it anywhere to close it. About credits USGS and swisstopo.

## Android 1.5.2 beta (2026-12-07)
*What's new in Android 1.5.2 beta: a paper frame on the map, IGN maps for France, a Projects menu, and Layers that show each layer's opacity. Published 7 December 2026 as a sideload (not in the Play Store). Built from commit `332d4c2`. Downloads on [android-v1.5.2](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.2).*

LasGuide Android is free for non-commercial use. This beta is signed with a new key, so it does not install over 1.5.0: export your `.lgd` projects, uninstall 1.5.0, install it, then use **Map › Open map**. 1.5.1 installs over in place.

- **Paper frame:** the printable page sits on the map with its label inside the frame. When the page is larger than the screen, a **Show paper** chip zooms to it. Hide it under **Layers › Paper frame**.
- **IGN France:** IGN Plan and IGN aerial maps (© IGN).
- **Projects:** the Map menu is titled Projects, and the top-bar menu has **New project**. An empty new-project name becomes the next unused "Project N".
- **Layers:** a "Layers" title, each layer's opacity ("100 %", or "Off") beside its name, and a tick that stays in step with the slider.
- **MapAnt France:** marked unavailable, and greyed out in the Basemap list, when its server refuses tiles. The status line names Basic or Expert.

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

## v1.7.3 (2026-12-18)
*What's new in 1.7.3: MapAnt as the full map or as the Compare reference, and a Searching dialog and LiDAR space list in Clean up old projects. Published 18 December 2026: [v1.7.3](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.7.3).*

LasGuide is free for non-commercial use.

### MapAnt
- MapAnt can be the full map for a selected area. The map and the saved file credit MapAnt. LasGuide does not say it made that map, and the MapAnt file is not sent to Make map.
- A MapAnt full map can be up to 8 km on each side.
- Spain saves MapAnt's OpenOrienteering Mapper file for the area and writes the MapAnt Spain credit into it.
- Finland, Switzerland and Luxembourg can be saved as a display of that MapAnt map, still credited to MapAnt.
- When LiDAR for the area is newer or better, Compare can show MapAnt on one side and the new map on the other. The new map is credited to the LiDAR source and LasGuide. MapAnt is the reference.
- If LiDAR is missing, or it is available but not newer or better, MapAnt can still be the full map. That choice is also there after Compare.
- A Swedish MapAnt map is not saved as the full map.

### Old projects
- Clean up old projects shows a Searching dialog while it looks. The dialog closes when the search finishes, is cancelled, or the window closes.
- The search lists folders whose LiDAR and related run files are using space. It looks in the lidar folder, Downloads, Documents, Desktop, folders next to recent projects, and the LasGuide work folder. It only lists them.

### Compare
- Ticking or unticking a **Show:** checkbox repaints Compare straight away.

## v1.7.2 (2026-12-18)
*What's new in 1.7.2: the map is finished with the default settings, and Make map shows a preview before the map file is saved. Published 18 December 2026: [v1.7.2](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.7.2).*

LasGuide is free for non-commercial use.

### Finishing the map
- The map is finished with the default settings in Beginner and Expert. The tuning suite opens only if you choose **Open tuning suite**, or **Back to tune** in the preview.
- **Make map** shows a preview of the map file, with **Save**, **Back to tune**, **Preview again** and **Cancel**. **Preview again** shows the preview again without making the map again, unless form line sensitivity changed or the first density limit was lowered.
- After a cropped run, lowering the first density limit makes the map again from the prepared LiDAR.
- The Finished window waits until **Save** in the preview keeps the map file.
- The ④ step keeps its finished tick when the tuning suite opens after the map file was saved.

## v1.7.1 (2026-12-18)
*What's new in 1.7.1: live previews render only inside a 500×500 m preview area, lower peak memory on large projects, and fixes for saving and restoring projects and for Compare. Published 18 December 2026: [v1.7.1](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.7.1).*

LasGuide is free for non-commercial use.

- **Memory and live previews:** live previews in LiDAR analysis and Compare render only inside the 500×500 m preview area, which follows the visible map view, with a notice explaining that applied changes run on the whole map chunk by chunk. Vegetation processing and LiDAR reads run in smaller chunks to lower peak memory on large multi-tile projects.
- **Projects:** saving an empty project and then adding or downloading the first tiles keeps the saved project path, so the save banner does not return and Save does not create a duplicate folder ending in _2. Session restore keeps the open project path.
- **Compare and map layers:** Compare keeps the finished baseline locked on the left, keeps sharp native detail on zoom, and keeps Highlight changes accurate. Cliffs draw as a single thin line on top with no tags or ticks; depressions, streams, boulders, multidirectional hillshade, contours Show on map, and official ISOM symbols are updated.

## Android 1.5.10 (2026-12-17)
*What's new in Android 1.5.10: Enter runs the search in the web preview, and the web preview ⋮ menu closes as expected. The phone app itself is unchanged from 1.5.9. Published 17 December 2026 as a sideload (not in the Play Store). Downloads on [android-v1.5.10](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.10).*

LasGuide Android is free for non-commercial use. If you have 1.5.0, export your projects and uninstall it first; 1.5.1 and later install over each other.

- **Enter searches in the web preview:** in the place search of the web test preview, pressing Enter (the keyboard's Search key) runs the search and moves the map, the same as tapping the result row.
- **The web preview ⋮ menu closes:** in the Android and Android tablet views of the web test preview, the ⋮ menu closes when you tap outside it, tap ⋮ again or press Escape, and choosing Expert mode closes it too.

## Android 1.5.9 (2026-12-17)
*What's new in Android 1.5.9: Freehand has its own width and colour, an Eraser, tablet layouts, more zoom, and note text on the map. Published 17 December 2026 as a sideload (not in the Play Store). Downloads on [android-v1.5.9](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.9).*

LasGuide Android is free for non-commercial use.

- **Freehand width and colour:** in Draw (Expert) and in Notes, Freehand no longer uses an ISOM symbol. Pick **Width** (Thin, Medium, Thick or Extra thick) and a colour (Default, Red, Blue, Green, Orange or Purple).
- **Eraser:** tap a stroke or drag across strokes to remove whole freehand strokes. **Undo** and **Redo** reverse it.
- **Tablets and zoom:** on tablets, dialogs, map cards and button rows are kept to a comfortable width and centred. The map zooms in 8 times further than before.
- **Notes:** a note's text is drawn next to its pin while the Notes layer is shown.

## Android 1.5.8 (2026-12-17)
*What's new in Android 1.5.8: Get Mapper when OpenOrienteering Mapper is not installed. Published 17 December 2026 as a sideload (not in the Play Store). Downloads on [android-v1.5.8](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.8).*

LasGuide Android is free for non-commercial use.

- **Get Mapper:** after an .omap is saved, if OpenOrienteering Mapper is not on the phone, LasGuide says so and offers **Get Mapper**, which opens Mapper's download page, with **Close**.

## Android 1.5.7 (2026-12-17)
*What's new in Android 1.5.7: an optional project name, nine languages, park outlines, NOAA Digital Coast in US LiDAR lists, aerial imagery and imagery templates for Mapper, Recent files, and opt-in usage counts. Published 17 December 2026 as a sideload (not in the Play Store). Downloads on [android-v1.5.7](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.7).*

LasGuide Android is free for non-commercial use. If you have 1.5.0, export your projects and uninstall it first.

- **Name is optional:** Start a new project opens the place search. A picked place becomes the project name; otherwise it is "Project 1", "Project 2", and so on.
- **Nine languages**, with an in-app language picker in About.
- **Park outlines:** picking a park draws its OpenStreetMap outline as a dashed green line, with **Buffer (m)** (default 100) and **Use park outline**.
- **US LiDAR lists** also include NOAA Digital Coast.
- **Aerial imagery** and visible imagery layers can be saved beside the .omap as templates. Finished .omap files are saved in the OOMapper folder.
- **Recent files:** the last 10 saved projects and .omap exports.
- **New layers:** Sentinel-2 satellite imagery and **Rough phone contours** (contours 101 and index contours 102).
- **Opt-in usage counts**, off by default, and **Get LasGuide for desktop** in the ⋮ menu.

## v1.7.0 (2026-12-17)
*What's new in 1.7.0: bug fixes on top of 1.6.9. The startup screen no longer stays over the map after tiles are added. A run checks free disk space before it starts. Beginner uses the same steps and step names as Expert. Save, Start fresh and New project keep the project in the right folder. Published 17 December 2026 as the full release: [v1.7.0](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.7.0).*

LasGuide is free for non-commercial use.

- **Startup:** the "Loading LiDAR tools…" screen no longer stays over the map after tiles are added.
- **Disk space:** before a run starts, LasGuide checks the free space on the work drive. If there is not enough, it warns you and lets you stop.
- **Beginner and Expert:** Beginner uses the same steps and step names as Expert: 1 Select area, 2 Extract map data, 3 LiDAR analysis, 4 Build map file. It only shows fewer menus.
- **Projects:** Save writes the project where the Save dialog showed. Start fresh after a crash starts a new project outside the old project folder. New project clears the old project's output folder, title, hillshade, DEM and steps.
- **Select area:** tighter worldwide LiDAR coverage outlines, and Show parks appears after a search.

## v1.6.9 (2026-12-14)
*What's new in 1.6.9: analysis tools in their own rows, 17 new languages, and a cleaner Compare reference pane. Published 14 December 2026: [v1.6.9](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.6.9).*

LasGuide is free for non-commercial use.

- **Analysis panel:** every analysis tool has its own row, with its check mark, Run / Re-run, and a menu with the same options as the Analysis menu.
- **Languages:** 17 new languages, 25 with English. LasGuide picks the system language on first start.
- **Compare:** the reference map side is redrawn for the window you are looking at, with clean lines. Show raw shows the exact reference picture.
- **Sprint:** ISSprOM 2019-2 is only offered at sprint scales, 1:6,000 or more detailed.

## v1.6.8 (2026-12-14)
*What's new in 1.6.8: a crisper Compare right pane, Highlight changes, and streams that follow the valley floor. Published 14 December 2026: [v1.6.8](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.6.8).*

LasGuide is free for non-commercial use.

- **Compare:** the right pane draws the window you are looking at, crisply, in the reference map's colours. Highlight changes paints what your settings changed.
- **Streams:** streams follow the valley floor. Seasonal 306 stays above solid, and streams stay off roads.
- **Help:** small ? circles beside settings open a short note.

## v1.6.7 (2026-12-14)
*What's new in 1.6.7: startup on Tk 9, Cancel that does not freeze the window, and Smooth to curves on by default. Published 14 December 2026: [v1.6.7](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.6.7).*

LasGuide is free for non-commercial use.

- **Reliability:** LasGuide starts on Tk 9 again. Cancel stops the map program in the background instead of freezing the window.
- **Compare:** the reference map is on the left and your live changes are on the right.
- **Map file:** Smooth to curves is on by default. The .omap and .ocd use the official ISOM 2017-2 and ISSprOM 2019 symbol sets.

## v1.6.6 (2026-12-13)
*What's new in 1.6.6: Beginner shows Make map and starts the run, and large areas no longer freeze on the Watercourses sliders or Compare zoom. Published 13 December 2026: [v1.6.6](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.6.6).*

LasGuide is free for non-commercial use.

- **Beginner:** with files loaded, the Make map button is on screen and starts the run.
- **Large areas:** the Watercourses sliders and Compare zoom no longer freeze the window.
- **Compare:** Show: Hillshade works on Compare panes, and the pane dropdown names what the pane shows.

## v1.6.5 (2026-12-11)
*What's new in 1.6.5: a Show: row of checkboxes in place of the overlay chips, a cleaner preview, stream lines that follow the zoom, faster redraws, Openness without a paid extension, and a Tune pane that fits narrow windows. Published 11 December 2026 as the stable release: [v1.6.5](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.6.5).*

LasGuide is free for non-commercial use.

- **Show: checkboxes.** One **Show:** row of checkboxes above the map: **Hillshade**, **Vegetation**, **Slope**, **Water**, **Streams** and **Cliffs**. A ticked box is on. A click redraws the picture at once from the layers LasGuide already has, with no new analysis. In linked Compare a checkbox changes both panes; unlinked, it changes the right pane. The checkboxes only change what you see, never the map file, and they are saved with the project. A checkbox with nothing to show is greyed, and its tip says why; click it and LasGuide offers to run the analysis that makes it (**Generate DEM**, **Vegetation** or **Slope**). Beside them the **Basemap** picker (**None** or **OpenStreetMap**) replaces the old **No basemap** button.
- **Cleaner preview.** A square preview of a sparse tile no longer shows blue lake speckle or a pale wash over dry ground; a real lake is still found and the saved map is unchanged. The hillshade in the analysis picture leaves flat ground clear, so vegetation colours keep their look. A Compare pane set to **Map**, **Original map** or **Map before last setting change** shows the saved map with its saved streams, not the live analysis layers.
- **Streams.** Each line is drawn at its map width for the map scale (0.27 mm for 304 and 305, 0.18 mm for 306) in screen pixels, at least 1 px (2 px for 304) and at most 4 px for 304 and 3 px for 305 and 306, so zoomed out to 1 km the streams no longer swamp the map and seasonal 306 stays dashed. Small stream 305 is drawn as thick as dashed 306, so 306 is the lighter line by its gaps. A stream is not drawn along the edge of the data (a tile seam or a no-data edge): a straight run of 50 m or more within 25 m of the edge is left out, and a stream that crosses into the edge is kept. The other rules are unchanged: seasonal 306 sits above solid, a stream never steps down to a lighter symbol downstream, no streams along roads, and the minimum lengths apply.
- **Faster.** Panning, zooming and ticking a **Show:** checkbox redraw the stream lines much faster. Moving a vegetation or canopy slider no longer re-traces the streams, and dragging a Tune slider traces them once, when the drag pauses.
- **Openness.** The **Openness** layer no longer stops with "see Log": LasGuide now makes it from the DEM itself, with no paid Whitebox extension.
- **Narrow windows.** At 1024 px wide with Compare open, the 200 px Tune pane keeps its buttons and labels whole: side-by-side buttons (**Run again**, **Use this step**, **Change area**, **Fill from data**) stack when they do not fit, "100 %" keeps its width, **Done – shown on map** wraps, and Undo / Redo turn to smaller arrows. The Tune header reads **Vegetation** (the full name is in a tooltip). The Vegetation preset buttons and legend are still tight at that width. The layer picker and the Whitebox tools menu open inside the window. The **Show:** checkboxes and **Linked** get their own row under the toolbar. A long status line or time estimate ends in "…" with the full words in a tooltip, the progress strip and its **Cancel** stay whole, and long Tune labels wrap. The "Tiles ready" hint goes away once a run starts.
- **Compare and Tune.** The split handle between the Compare panes is 44 px tall, and the whole divider strip drags. Switching Tune tools clears the panel. **Show advanced options** puts its changed count on a second line. A skipped step in the step bar shows its short name with no dangling dash.
- **Opening and dialogs.** Opening a project (Ctrl+O) hides the "Save your project first" offer and shows the **Output** folder straight away. Escape or the window close button on **Folder already exists** is **Cancel**. The UTM, CRS and "Already processed" questions are translated.

## v1.6.4 (2026-12-10)
*What's new in 1.6.4: only one blue button at a time, cleaner streams, the cliff angle and scattered trees written into the map, a coverage map in Find LiDAR, and project folders without the date. Stable release, no beta. Published 10 December 2026 as the stable release: [v1.6.4](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.6.4).*

LasGuide is free for non-commercial use.

- **One blue button.** Only one button is filled at a time: the next thing to press, in blue. A finished step in the bar is a plain button with a green tick, later steps are grey, and green is never a filled button. In Tune the blue button is **Generate DEM**, then **Make map**. While Make map is on screen, the ④ step shows a blue outline instead of a second blue button. When no step is left, **Output files** (was **Map files**) is the blue one. In Basic the active task is an outlined chip.
- **Layers picker.** The analysis layers are one **Layers ▾** picker at the top of the right panel, not a row under the steps. In a short window (about 1024 × 540) it sits in the panel's header strip. At a 1024 px-wide window **Output files** shortens to **Files**, and the hint beside the tool buttons stays on one line ("Whitebox not found – Set up" is not cut off). The Whitebox notice only appears in the **Advanced ▾** tools menu.
- **Streams.** Areas between the stops are shown to one decimal (7.9 ha). The sliders read **Seasonal streams from** and **Solid streams from**; Expert adds the code. Short side spurs are pruned, a dashed stream that stops and starts again is one line, dashed gaps are joined along the flow for at most 500 m, streams bend with the valley, and parallel streams are kept only in two deep valleys. Seasonal stays above solid, and streams stay off roads.
- **Basic and Expert in Tune.** Basic (Expert mode off) keeps two controls in each place: forest density and open land, the two stream sliders, cliff angle, and marsh. Minimum stream length, the smallest lake, canopy, isolated trees and fight are Expert settings. Basic shows the class name without the ISOM code; Expert adds it.
- **Cliffs.** The cliff angle is a template setting and is written into the map file: Build map file keeps only the cliff ticks at least as steep as the angle, so the saved map matches the preview. Ticks with no ground within 2 m, or beside a building or water, are left out. Cliffs stay 202.
- **Vegetation.** **Rough open land with scattered trees (404)** is written into the map: 404 on rough open land (403), 402 only on open land (401). Vegetation uses one density for the preview and the map file. **Isolated trees** (Expert, off to start) is live: when it is on, lone trees are drawn as 417 on the preview and written into the map file.
- **Boulders.** A boulder on a slope is measured above a plane fit to the ground around it, so a 1.5 m bump is still found. A wide hump is not a boulder. Boulders are off until you turn them on.
- **Find LiDAR.** Opens on a coverage map with four states: Downloads in LasGuide, Official page, Add your own tiles and No open lidar (blue, gold, green, grey). New Zealand and the Netherlands download their terrain grids, Quebec downloads from the public index, and Wales downloads its elevation grid. Lithuania, Córdoba, Ontario, Portugal, Flanders, Wallonia, several German states, Slovenia, Italian regions and Japan are official pages; Hungary, Lower Saxony and Argentina national are paid or on request.
- **Saving.** A map open in OpenOrienteering Mapper, or rescaled there, is not overwritten. Saving shows progress and Cancel works; saves on areas with lakes are much faster (46 s to 3 s on a real 2-tile run). An unsaved finished map file is offered for review when the project opens (Review it / Delete it / Not now). Build map file no longer asks the Title and legend question twice.
- **Project folders.** New project folders, and the suggested Save / Save As names, have no date, for example `devils-lake`, then `devils-lake_2`. If the folder already exists, Save asks **Continue in devils-lake**, **New folder** or **Cancel**. Older dated folders are not renamed and still open. A new unsaved project no longer goes into an earlier day's folder for the same tiles.
- **Other.** **Run progress**, **Input files** and **Process options** fold to a one-line summary once finished. **Help › Check for updates…** can include beta versions (off until you turn it on). A Crop box that misses the data ends the run with a plain message. Changing **Smallest lake or pond** no longer crashes. Closing LasGuide stops its background workers first.
- **Not in this version:** the Fewer / Default / More slider rebuild. Basic still uses the existing sliders.

## v1.6.3 (2026-12-06)
*What's new in 1.6.3: one Tune panel, each analysis tool in its own view, Compare on Before and Your changes, live boulder detection, and a Water tool for streams and lakes. Published 7 December 2026 for Windows, Mac and Linux. Built from commit `3b32b77` (`3b32b778c0f61104af87231c6a4cf21d5ba1b421`). [Download v1.6.3](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.6.3).*

LasGuide is free for non-commercial use. There is no new screenshot for this version in the wiki. The pictures on the other pages are from 1.6.2, and those pages say what moved.

- **One Tune panel.** Tune lives only in the Layers pane on the right. The Vegetation and Slope sliders above the map are gone, and so is the second 70 % opacity there. **Update** and **Revert** sit in the pinned Tune bar (44 px). Vegetation (presets, the density bar, the area line and **Green opacity**) stays pinned; Open land and canopy, Streams, Cliffs and Boulders scroll under it. **Green opacity** (default **70 %**, saved with the project) sets how strong the greens are. The map's Overlay opacity no longer fades them a second time. After vegetation is computed, **CREATE › Vegetation** opens Tune. → [Vegetation analysis](Vegetation-analysis) · [Features and settings](Features-and-Settings)
- **Each analysis button opens its own panel.** Hillshade, Contours, Slope, Depressions, Vegetation, Generate DEM and each Advanced item open their own view: the tool's name, only its controls, and Run / Show pinned at the top. **All layers**, at the left of the tool row, brings the overview back. The open panel's button looks selected. All layers is a chain: Merge › Crop › DEM › Hillshade › Contours › Slope › Depressions › Vegetation. Each step has a tick and a state (Done, Computing, Queued, Off, Stale, Failed or Not run yet). A step that is off is skipped. Run on a step first runs the earlier steps that are on and not done. → [Analysis Suite](Analysis-Suite)
- **One tool row and one progress strip.** CREATE and ANALYSE are one row, with no headings. The one green button reads **Generate DEM** until there is a DEM, then **Make map**. Update, Export as template and Compare are no longer green. The progress strip sits in the bottom status bar, beside the status and the cores line (for example "Updating vegetation… 42% · 0:14"), and it holds the only **Cancel**. With nothing to say it takes no space. While a layer computes, the green button waits and says so ("Wait for Vegetation (42%)").
- **Compare and full screen.** Compare opens on **Before** (the saved vegetation picture) and **Your changes**. Entering Compare hides the file panels and the Log. **Full-screen map** (the ⤢ button, **View › Full-screen map**, or F11) hides the file panels; Esc restores them, and Esc leaves full screen before it leaves Compare. The mouse wheel and + / − on the right pane zoom about the pointer. A project from a saved run keeps its vegetation. Runs saved before 1.6.3 say "Run Vegetation again to see Tune changes on the map". → [The workflow](Workflow#8-read-compare) · [Help Guide](Help-Guide)
- **Streams and boulders.** **Minimum stream length** is 5–100 m in 5 m steps, **20 m** to start. The preview and the `.omap` use the same value. The map rules can ask for more than the slider: a dashed stream (306) is at least 2.75 mm on the paper (41 m at 1:15 000; at 1:10 000 and 1:7 500 the symbol is drawn at 150 %, so the floor is still 41 m, not 27.5 m). A solid line (304 / 305) is at least 1 mm. **Boulder detection** is live and **off** to start: sensitivity 0–100 (default **50**), and **Small boulders** from **0.8 m** (ISOM minimum 1 m). Found boulders show on the preview and are written as **204** and **205** (from 2 m). Streams show on the main map. The **Streams** chip next to Water shows or hides them, and stays grey until there are streams to draw.
- **Water tool.** On the tool row, next to Depressions and Vegetation, and under **Analysis › Water**. It holds **Seasonal 306 starts at** (1,000 m² to 50 ha, **1 ha** to start), **Solid 304 from** (same scale, **5 ha** to start; solid is never below where seasonal starts), the minimum stream length, marsh (308, default **6**) and **Smallest lake or pond (301)** (100 m² to 2 ha). The lake control can only raise the map type's own minimum (Forest **500 m²**, Sprint **100 m²**). Tune › Water points at this tool. With Expert mode off, the controls stay in Tune. Make map writes the streams and lakes the preview shows. A project saved before keeps its streams (solid from five times its seasonal start) and every lake. → [Features and settings](Features-and-Settings)
- **Save the project before a LiDAR download.** An unsaved project shows a banner: "Save your project first so LiDAR goes into its own folder." There is no "download anyway". A `.lgd` that is not already in its own folder is offered a move. A folder inside OneDrive, Dropbox, Google Drive or iCloud Drive gets a warning, at most once per project. → [Finding LiDAR](Finding-LiDAR) · [Project files and folders](Project-Files-and-Folders)
- **Folders and logs.** Save As and a map run name the folder from the area and the date (for example `devils-lake_2026-12-05`). If that name exists, `_2` or `_3` is added. Existing folders are never renamed. A project in a 1.6.0 folder also writes `logs/run_YYYY-MM-DD_HHMM.log`. The app-wide log is unchanged. Cleanup never deletes `logs/`.
- **Clean-up.** **Files › Free up space** is gone. **Files › Clean up working files…** asks one question and names the size it frees. After Make map, working files are deleted unless **Keep working files after a run** is ticked (Settings › Folders & saving, and Process options). The old "Clean up working files automatically" tick is gone. Clean-up only removes working files in the project's `work/` folder and LasGuide's own runs folder. **Clean up old projects** confirms with **Move to Recycle Bin**. → [Project files and folders](Project-Files-and-Folders) · [Settings and options](Settings-and-Advanced-Options)
- **Also in this release.** A finished step in the top bar gets a green tick; the current step stays blue. In Expert mode the Analysis menu, the tool row and the Layers sidebar wait until **④ Build map file** is green, or the project already has a built map. A map with nothing on it is not saved. A failed OpenOrienteering Mapper save is shown, not only written to the log. On Windows, Update waits longer for the checksum file and tries twice more, and never runs a file that does not match. The title says "(window 2)" only while another LasGuide window is open. On a 1024-wide window the tool-row hint wraps instead of being cut off, and the Tune panel scrolls properly. About, the status bar and the Windows setup say 1.6.3.
- **Still later:** Isolated trees, Form line position, Extra contours and roofs stay grey, with the tip **Coming in a later version**. **Open land with scattered trees (402)** is still preview only.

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

## v1.5.9 (2026-11-29)
*What's new in 1.5.9: Vegetation and streams come first, the Preview square is gone, the tune bar says when a change is really saved, and Sprint 1:3000 is a map type. Published 29 November 2026 (06:36 UTC+2) for Windows, Mac and Linux. Built from commit `9f82b6e` (`9f82b6ea848627ba77788e1abe793fc249a6b45c`). Downloads on [v1.5.9](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.9).*

LasGuide is free for non-commercial use.

- **Layers.** Vegetation and Stream courses come first and open, and they are first in the Compare picker. Every other layer sits under one collapsed **More layers** heading. The project remembers whether that heading is open.
- **No Preview square.** The Square chip, the Preview square tick, Square size and Style are removed. LiDAR quality stays under More layers. The tuning render fills the Compare view, and Vegetation runs on the whole area.
- **Pinned tune bar.** Undo, Redo and Export as template sit above the scroll. A change says **Updating…**, then **Applied ✓ saved for Make map**. **Saved to map ✓** (with the file name) appears only after Make map has rewritten the map file. A failure offers **Add a LiDAR file…** or **Run again**.
- Moving a vegetation or stream slider redraws from the gridded LiDAR already in memory. A channel shorter than **20 m** from its head is left out (1.5.8 only dropped pieces under about 6 m).
- Reopening a project brings back a finished LiDAR analysis made from that project's own files and crop, including a 1.5.8 project whose run folder is still there, and it brings back the map view. The same files and the same crop reuse their run folder. The OpenStreetMap download from Extract map data is kept outside the working folder.
- **Sprint 1:3000 (ISSprOM)** sits next to 1:4000 and 1:5000: 2.5 m contours, index every 12.5 m, saved at scale 3000. The default map type is still Forest 1:7500 (ISOM). ISSprOM 2019-2's official scale is 1:4000; 1:3000 is the usual enlargement.
- The analysis render no longer sticks on "Regenerating…" when a setting changes while it is still running. The merge check no longer reports a gap at a short join between thin edge tiles. The LiDAR availability legend no longer says "Planned for LasGuide 1.5.7". Greyed CREATE buttons say "Needs a DEM. Run Generate DEM first".
- **Coming in a later version (grey in 1.5.9):** Isolated trees, Form line position, Extra contours, boulder detection and roofs, as in 1.5.8. Boulder detection works from 1.6.3.
- **Known issue in 1.5.9:** in a narrow Compare view, Exit Compare could sit over the right pane's layer dropdown. That was fixed in 1.6.0.
- About, the status bar and the Windows setup say 1.5.9.

## v1.5.8 (2026-11-28)
*What's new in 1.5.8: the analysis settings now drive the saved map. Published 28 November 2026 for Windows, Mac and Linux. Built from commit `145f86b`.*

- **Analysis drives the saved map.** The settings in the analysis pane change the `.omap`, not only the Preview square and Compare. → [Analysis Suite](Analysis-Suite#what-changes-the-saved-map) · [Vegetation analysis](Vegetation-analysis#what-changes-the-saved-map)
- **Vegetation:** forest density and the open-land edge change the vegetation the map program draws, and the darker vegetation bands in the `.omap`.
- **Cliffs:** Cliff angle sets how steep a slope has to be to be drawn as a cliff. The slider and the Expert field stay in step.
- **Marsh:** sensitivity is applied when the map is saved. Setting it to 0 removes marsh from the last run.
- **Knolls, form lines and templates:** Knoll sensitivity reaches the map program. The **Small knolls** and **Form lines** check boxes, and the **Templates** choices (hillshade, map image, 0.2 m contours, field-check notes), are saved in the `.omap`.
- **Streams:** the Streams setting draws LiDAR streams as ISOM **306**, and **305** where a larger area drains in.
- **Saved settings:** reopening a run restores every analysis setting (marsh, cliffs, form lines, knolls, boulders and templates), not only a short list.
- **Hillshade:** a hillshade made in the LiDAR file's own coordinate system is moved onto the map's coordinate system, so it lines up with the map.
- **Coming in a later version (grey, not working yet):** **Isolated trees** and **Form line position**. **Extra contours**, **boulder detection** and **roofs** stay grey as in 1.5.6. **Open land with scattered trees (402)** and the forest-start canopy limit still change the preview only, not the saved map.
- **Known issues in 1.5.8:** with Find LiDAR open and the text size at 125%, the Map type box is a few pixels too narrow for Sprint 1:4000 (ISSprOM), so the last letters can clip. OpenStreetMap water and LiDAR streams can both appear on the same map. The LiDAR availability legend in this release still read "Planned for LasGuide 1.5.7". That line was removed in 1.5.9.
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
