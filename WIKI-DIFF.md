# Wiki 1.6.4 draft: diff summary

Branch wiki-1.6.4, local only. Nothing pushed. Releases and README not touched.
Source of truth: CHANGELOG.md v1.6.4 on WildTerrainNavigation/LasGuide fix/164-one-primary @ ec89a49, plus the code at ec89a49 for UI labels.
1.6.4 is not published (latest public desktop release is v1.6.3), so the draft says "not published yet" instead of calling 1.6.4 the current release.

## Page by page
- **Version-History.md**: new section "v1.6.4 (not published yet)" at the top of the desktop list: one blue button, Layers picker, streams, Basic/Expert Tune controls, cliffs, scattered trees 404, boulders, Find LiDAR coverage map and countries, saving, undated folders and names, Help update check, not in this version. Source commit ec89a49.
- **Proposed-releases.md**: new "Next release" section for 1.6.4 (not published). Removed the "preview only" claim for scattered trees (402). "Coverage map" removed from the later list. Roadmap date 10 December 2026.
- **Help-Guide.md, Workflow.md, Project-Files-and-Folders.md, Menus.md (Save As), Finding-LiDAR.md**: project folders, and Save/Save As suggested names, no longer carry the date (devils-lake, then devils-lake_2). Save asks Continue in <folder> / New folder / Cancel when the folder exists. Old dated folders still open.
- **"Dated run folder"** wording in FAQ, Large-Areas, Map-Generation, Merge-and-Crop, Project-Files-and-Folders, DEM-Generation and Export-to-OOM now says "project folder". Older LasGuide YYYY-MM-DD HHMM folders are described as older folders that still open.
- **Scattered trees**: Analysis-Suite, Features-and-Settings, Glossary, Help-Guide, Layers, Vegetation-analysis, Workflow, FAQ, Proposed-releases now say Rough open land with scattered trees (404) is saved: 404 on rough open land (403), 402 only on open land (401).
- **Cliff angle**: Analysis-Suite, Glossary, Help-Guide say it is a template setting written into the map file.
- **One blue button**: Workflow, Getting-Started, Advanced-Mode, Analysis-Suite, Features-and-Settings, Help-Guide, Layers, Home, Finding-LiDAR. "④ is green" became "④ is the current step".
- **Layers picker / short window**: Analysis-Suite (text and mermaid), Advanced-Mode, Features-and-Settings, Menus, Workflow, FAQ, Settings-and-Advanced-Options, DEM-Generation, Simple-Mode. Whitebox notice is in the Advanced tools menu.
- **Map files -> Output files** (shortens to Files at 1024 px): Menus, Help-Menu, Export-to-OOM, Features-and-Settings, Getting-Started, Glossary, Layers, Map-Generation, Settings-and-Advanced-Options, Simple-Mode, Vegetation-analysis.
- **Streams**: slider names Seasonal streams from / Solid streams from (Expert adds the code), one decimal; new "How the streams are drawn (1.6.4)" list in Features-and-Settings.
- **Boulders**: Features-and-Settings, plane fit on slopes, off until turned on.
- **Saving**: Export-to-OOM new "Saving a map file (1.6.4)": no overwrite of a map open or rescaled in Mapper, templates beside the map, progress and Cancel, faster lake saves, review an unsaved map file.
- **Merge-and-Crop**: crop box that misses the data; re-process question comes first.
- **Finding-LiDAR**: coverage map section (four states, blue/gold/green/grey); Netherlands, New Zealand, Quebec, Wales download in the app; new rows for Lithuania, Córdoba, Ontario, Portugal, Belgium, German states, Slovenia, Italian regions, Japan; Hungary, Lower Saxony, Argentina national paid or on request.
- **LiDAR-availability.md**: note that the Find LiDAR coverage map uses the four states; New Zealand now downloads in the app.
- **Layers.md**: Tune list stays below the pinned bar; Field check button.
- **Help-Menu.md**: Help > Check for updates… with Include beta versions.
- **Links**: fixed 13 broken internal anchors (Workflow pause, Analysis-Suite 1.5.8, Build-history v1.5.x, Home). None left.
- **_Footer.md**: 2026-12-10, marked 1.6.4 draft, not pushed.

## Not changed on purpose
- Home and Installation "current release is v1.6.3": 1.6.4 is not published.
- Historical entries in Version-History and Build-history (what 1.6.0/1.6.3 did).
- Build-history: no published 1.6.4 build to log.
- Android pages.

## Screenshots that need re-shooting (from 1.6.4)
- images/screens/main-window.png (Home, Menus, Workflow): step bar shows Map files, old button colours.
- images/screens/tune-pane.png (Advanced-Mode, Help-Guide, Menus, Vegetation-analysis, Workflow): old stream slider names, 402 tick, green Make map.
- images/screens/layers-pane.png (Help-Guide, Layers): "one green button", old tool row.
- images/screens/compare-view.png (Analysis-Suite, Help-Guide, Menus, Workflow): old tool row under the steps, no Layers picker.
- images/menu-map-files-1-6-2.png (Menus): button renamed Output files.
- images/step-bar-expert-light.png (Export-to-OOM): Map files, green buttons.
- images/screens/analysis-menu.png (Analysis-Suite, Menus): Whitebox notice moved.
- images/screens/find-lidar.png (Finding-LiDAR): no coverage map, dated suggested name.
- images/menu-help-expert-1-6-2.png and menu-help-simple-1-6-2.png (Help-Menu, Feedback-and-License, Menus): missing Check for updates….
- images/expert-dem-step-1-6-2.png (DEM-Generation): old CREATE row.
- images/screens/about.png (About, Feedback-and-License, Help-Menu): version still 1.6.3.
- New shots wanted: Save "This project folder already exists" dialog; a short 1024 x 540 window with the picker in the panel header and Files; Find LiDAR coverage map legend.
