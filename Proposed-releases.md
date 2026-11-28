# Proposed releases

Roadmap as of 27 November 2026. Plans can change; nothing here is a promised date. See [Version history](Version-History) for what has already shipped, [Build history](Build-history) for published commits and build run numbers, and the [releases page](https://github.com/WildTerrainNavigation/LasGuide-releases/releases) for downloads.

LasGuide is free for personal, club, school and other non-commercial use. The current **published** build is **1.5.5** (27 November 2026) for Windows, Mac and Linux. **1.5.6 is not published yet.** There is no `v1.5.6` release on the [releases page](https://github.com/WildTerrainNavigation/LasGuide-releases/releases). Do not expect these items in the 1.5.5 download.

## Shipped

Shipped releases are listed in [Version history](Version-History). 1.5.5 includes the Analysis Suite, Compare, Simple mode's five tasks, in-app update install, Clean up old projects, the built-in elevation grid, and the other items in [Version history](Version-History#v155). 1.5.4 included Luxembourg, Czechia, Poland and Brandenburg in Find LiDAR, MapAnt Luxembourg, the OCAD symbol-loading note, merged_map.png, and the correction that LasGuide does not ship OCAD's official symbols.

## Committed for 1.5.6 (not published yet)

These items are in the unpublished 1.5.6 development source as of 27 November 2026 (Africa/Blantyre, UTC+2). They are **not** in the published 1.5.5 app. Order and wording can still change before a release, and nothing here is a promise that a 1.5.6 build will appear on a given date.

**Errors and stability**

- The gap at tile joins, including a 13 px white crop margin, is filled so the tiles meet.
- At a 1024 px-wide window in Expert mode, the step bar keeps Map files on screen past ISOM 2017-2. Vegetation percent labels no longer collide with the next caption in a narrow panel. The first Log line is fully visible. SUPPORT LASGUIDE and the Crop / Map time guess stay inside the window. The scale box keeps the "Scale: " prefix, and Declination keeps its full name. Forest density percentages sit on their own row above the band names.
- Opening or starting a new project while a job is running shows one message, with Cancel the job or Keep waiting. The repeated "wait for the current job" message does not stack.
- Extract map data reads points on a background thread, so the window stays responsive.
- The Find LiDAR download-stop label says Cancelled when you stop a download, and names a real failure separately.
- Lake and pond detection no longer skips the step when the marsh slider is read from a background thread.
- Long side-pane labels are rewrapped in short turns, so the window stays responsive.
- Opening a project or changing the output folder shows layer ticks for DEM, hillshade, contours, analysis and map files already on disk. A new project still hides leftover results until you run a tool.

**Preview, contours and timing**

- The preview legend strip is a compact colour key for vegetation, slope and water. It sits next to the square, not in the map picture.
- Contour pick: the Contours panel has a contour-interval picker (1, 2, 2.5, 5 or 10 m). Changing it updates the live preview square and stays in step with Process options and the saved project.
- The 1 km timing check uses a North Carolina density (about 6.3 points/m²). Find LiDAR shows that estimate next to Use a 1 km test area.

**Livelox and Find LiDAR coverage**

- The Livelox date slider: clicking events on the map opens Events here, with a two-handle date filter, a 0.5 / 1 / 2 / 5 km radius, and the same name on the same day grouped as N parts. Event data from Livelox (livelox.com). The app never holds a Livelox API key.
- Wales: Natural Resources Wales / Welsh Government DTM, Open Government Licence v3.0, from DataMapWales (2020–2023 1 m first, then the historic archive), added as a Raster DEM.
- North Carolina: open NOAA/USGS COPC downloads. The signed-in Spatial Data Download site is never offered as a file.

**Analysis and reports**

- The preview-square lake detector draws flat class-9 and low-return lakes live in the preview, next to streams and marsh. A sloped gap is not painted as a lake.
- LiDAR marsh (308) uses a 1 m grid and a single 1–10 sensitivity slider (6 is the usual start). OpenStreetMap wetlands stay a second 308 source, still marked for a field check.
- The Adjust panel has a compact LiDAR quality readout (pulse and ground density, ground-under-canopy reach, a leaf-on/off hint when GPS time is present, building and water classes, and a confidence line). It stays short at a 1024 px-wide window.
- Grouping on the problem-report page gathers similar reports (same version, operating system, and first line). Archive, delete and trim are unchanged. The public Worker that would show that grouping online has not been deployed.

**Workflow and tooltips**

- In Expert mode the run pauses after the LiDAR step so you can use the analysis tools. A green Make map button is pinned above the layers. Basic mode carries straight on to the map file.
- Find LiDAR buttons read Continue to choose your data, Download the files, Retry the search and Retry the download. They are green when ready and grey when locked, and a tip says why.
- Plain tooltips on each Find LiDAR step, the Expert toggle, Make map, and the Compare pickers. The Compare pickers say what each layer helps you find.
- The Pan tool has an open-hand cursor (flat white palm, thick black outline) and a matching closed hand while you drag.

## Still open for 1.5.6 (not in the development source yet)

- England Find LiDAR still uses the Environment Agency lookup that returns **404** in 1.5.5. That endpoint has not been changed in the 1.5.6 development source.

## Later (not scheduled)

Ideas that are not lined up for a release yet. These are plans, not promises.

- Rubber-sheeting old maps to known landmarks.
- Vegetation height map; Sentinel-2 vegetation comparison.
- Streams from terrain and GPS; official trails.
- Field pack and finished map sheet; DSM / canopy-height tools; park PDF overlay.
- Park finder colors and runner routes (beyond the outlines already shipped).
- More countries and regions (Eastern Europe, other German states, Spain, NZ/Australia, Japan, Latin America, more US states and Canadian provinces).
- Coverage map; how-to video.
- Live Livelox routes (only after rights checks).
- Color / height ramps (cut from an earlier release).

## Not planned

Paid Apple code signing, NOAA or state "order then download" flows as the default, and a new email-update signup are not on the roadmap. Direct downloads and the in-app update check remain the intended approach.

## After each release

Shipped work moves into [Version history](Version-History). Plans on this page are updated so deferred items and the later list stay honest. A proposal is not shipped until it appears in the published release notes and on the [releases page](https://github.com/WildTerrainNavigation/LasGuide-releases/releases).
