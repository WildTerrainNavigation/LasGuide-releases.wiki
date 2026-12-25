# Proposed releases

Roadmap as of 11 December 2026. Plans can change; nothing here is a promised date. See [Version history](Version-History) for what has already shipped, [Build history](Build-history) for published commits and build run numbers, and the [latest release](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest) for downloads.

LasGuide is free for personal, club, school and other non-commercial use. The current **published** build is **1.8.4** (25 December 2026) for Windows, Mac and Linux, and Android **1.5.10** (17 December 2026). 1.6.4 was published on 10 December 2026. 1.6.2 was published on 30 November 2026. 1.6.0, 1.6.1 and 1.5.9 were published on 29 November 2026. 1.5.6, 1.5.7 and 1.5.8 were published on 28 November 2026. **1.6.3** is written up in [Version history](Version-History#v163-2026-12-06) and was published on 7 December 2026.

## Shipped

Shipped releases are listed in [Version history](Version-History). Items that used to be listed here as "committed for 1.5.6" have shipped:

- **1.5.6:** the clearer workflow (③ LiDAR analysis and the pause before the map file), the LiDAR quality readout, LiDAR marsh (308), the contour-interval picker, the preview legend strip, Livelox events with a date filter, Wales and North Carolina coverage, the 1 km timing check, and the layout and stability fixes. → [Version history](Version-History#v156-2026-11-28)
- **1.5.7:** one Files › Settings window with seven tabs. → [Version history](Version-History#v157-2026-11-28) · [Settings and options](Settings-and-Advanced-Options)
- **1.5.8:** the analysis settings drive the saved map (vegetation, cliffs, marsh, knolls, form lines, templates and streams). → [Version history](Version-History#v158-2026-11-28) · [Analysis Suite](Analysis-Suite#what-changes-the-saved-map)
- **1.5.9:** Vegetation and streams first, no Preview square, a pinned tune bar, a 20 m minimum stream, Sprint 1:3000, and the "Planned for LasGuide 1.5.7" legend line removed. → [Version history](Version-History#v159-2026-11-29)
- **1.6.0:** one folder per project (`las/`, `work/`, `logs/`), reused outputs, England Defra catalogue, Castilla y León PNOA-LiDAR auto-download. → [Version history](Version-History#v160-2026-11-29) · [Project files and folders](Project-Files-and-Folders)
- **1.6.1:** Compare defaults to Original (pullautin) and Changed, Tune sliders on a reserved row, Revert, Vegetation from an adopted DEM, the progress bar finishes on every task, and a failed save no longer looks frozen. → [Version history](Version-History#v161-2026-11-29) · [The workflow](Workflow) · [Help Guide](Help-Guide)
- **1.6.2:** the Tune vegetation legend is fixed to four columns, with two rows of two on a narrow panel; the save preview shows **Save to:** and has bigger Save and Cancel buttons; the live greens now update while you drag the Tune sliders. Projects are format 2, and a finished step is not run again when nothing it depends on changed. Compare uses the names Original and Your changes. → [Version history](Version-History#v162-2026-11-30) · [The workflow](Workflow) · [Help Guide](Help-Guide)
- **1.6.3 (published 7 December 2026):** one Tune panel, each analysis tool in its own view, Compare on **Before** and **Your changes**, live boulder detection, the Water tool (seasonal and solid streams, minimum length, smallest lake), and one clean-up question. **Files › Free up space** and the automatic clean-up tick are gone. → [Version history](Version-History#v163-2026-12-06) · [Help Guide](Help-Guide)
- **1.6.4 (published 10 December 2026):** one blue button, the Layers picker in the right panel, stream clean-up (spurs pruned, gaps joined, natural curves), boulders on slopes, the cliff angle and scattered trees (404) written into the map, a coverage map in Find LiDAR with more countries, and project folders and suggested file names without the date. → [Version history](Version-History#v164-2026-12-10)
- **1.8.4 (published 25 December 2026):** bug fixes from the 1.8.3 playtest: the tile maps stay after a saved map so Rerun all steps and Make map can write the .omap again, Windows dialog, preview and Support fixes, Save project with no project open, and Find LiDAR picks for large places and after MapAnt Estonia. → [Version history](Version-History#v184-2026-12-25)
- **1.8.3 (published 23 December 2026):** Replace keeps the old saved map until the new one is saved, clearer settings wording about the saved map, and fixes for the hidden preview and project folders. → [Version history](Version-History#v183-2026-12-23)
- **1.8.2 (published 21 December 2026):** park selection and project names in Find LiDAR, CRS handling for files without a header CRS, multi-tile results and reruns, Luxembourg MapAnt output, and crash-recovery restore. → [Version history](Version-History#v182-2026-12-21)
- **1.8.1 (published 20 December 2026):** more Find LiDAR coverage and official pages (New Brunswick direct download, Nova Scotia, Hungary, Portugal, Latin America, Lithuania, Ireland, Iceland, Hong Kong and Taiwan), official-page countries offered directly in Find LiDAR, and fixes for the 1.8.0 playtest, layout and Tune problems. → [Version history](Version-History#v181-2026-12-20)
- **1.8.0 (published 18 December 2026):** Terrain presets and Suggest from data in Tune, more Find LiDAR coverage (Slovenia, Czechia, Belgium, Italy, Slovakia, Australia, Austria, South Korea, South Africa, Japan), and MapAnt Estonia and New Zealand. → [Version history](Version-History#v180-2026-12-18)
- **1.7.3 (published 18 December 2026):** MapAnt as the full map for an area up to 8 km on each side, or as the Compare reference when the LiDAR is newer or better (a Swedish MapAnt map is not saved as the full map); a Searching dialog and a list of folders whose LiDAR and related run files use space in Clean up old projects; and **Show:** checkboxes that repaint Compare straight away. → [Version history](Version-History#v173-2026-12-18)
- **1.7.2 (published 18 December 2026):** the map is finished with the default settings in Beginner and Expert, and **Make map** shows a preview of the map file with **Save**, **Back to tune**, **Preview again** and **Cancel**. → [Version history](Version-History#v172-2026-12-18)
- **1.7.1 (published 18 December 2026):** live previews render only inside a 500×500 m preview area, lower peak memory on large projects, and fixes for saving and restoring projects and for Compare. → [Version history](Version-History#v171-2026-12-18)
- **1.7.0 (published 17 December 2026):** bug fixes on top of 1.6.9. The startup screen no longer stays over the map, a run checks free disk space, and Beginner uses the same steps and step names as Expert. → [Version history](Version-History#v170-2026-12-17)
- **1.6.5 (published 11 December 2026):** a **Show:** row of checkboxes in place of the overlay chips, a Basemap picker, a cleaner preview of sparse tiles, stream lines that follow the zoom and stay off the edge of the data, faster redraws, Openness made from the DEM itself, and a Tune pane that fits narrow windows. → [Version history](Version-History#v165-2026-12-11) · [Help Guide](Help-Guide)
- 1.5.5 and earlier: the Analysis Suite, Compare, Simple mode's five tasks, in-app update install, Clean up old projects, the built-in elevation grid, and the items in [Version history](Version-History#v155-2026-11-27).

## Coming in a later version

These controls are in 1.6.5 but **grey, with the tip "Coming in a later version"**. They do not work yet and do not change the map.

- **Form line position** (Expert, Contours).
- **Extra contours** (template, not ISOM).
- **Add the roofs found in the points to OpenStreetMap's buildings (521)**. Buildings on a LasGuide map come from OpenStreetMap.

**Boulder detection** and **Isolated trees** (Expert, 417, since 1.6.4) are no longer on this list. Both are live and off to start (boulder detection: sensitivity 50, small boulders from 0.8 m). Found boulders are written as 204 and 205; lone trees are written as 417.

Since 1.6.4 no Tune control is preview only: **Rough open land with scattered trees (404)** and the cliff angle are written into the saved map. The **Canopy cover** marker (where forest starts) drives the open-land edge that is written into the saved map.

## Known issues

- With Find LiDAR open and the text size at 125%, the Map type box is a few pixels too narrow for Sprint 1:4000 (ISSprOM), so the last letters can clip. This is planned for a later design pass.
- OpenStreetMap water and LiDAR streams can both appear on the same map.
- The LiDAR availability legend no longer says "Planned for LasGuide 1.5.7". That line was removed in 1.5.9.
- Step caching and the portable project-file format shipped in **1.6.2** (projects are format 2; a finished LiDAR analysis, LiDAR preparation or map file is not run again when nothing it depends on changed). They were not in 1.5.7, 1.5.8, 1.5.9, 1.6.0 or 1.6.1.

## Later (not scheduled)

Ideas that are not lined up for a release yet. These are plans, not promises.

- Rubber-sheeting old maps to known landmarks.
- Vegetation height map; Sentinel-2 vegetation comparison.
- Streams from terrain and GPS; official trails.
- Field pack and finished map sheet; DSM / canopy-height tools; park PDF overlay.
- Park finder colors and runner routes (beyond the outlines already shipped).
- More countries and regions (Eastern Europe, other German states, Spain, NZ/Australia, Japan, Latin America, more US states and Canadian provinces).
- How-to video. (The coverage map shipped in Find LiDAR in 1.6.4.)
- Live Livelox routes (only after rights checks).
- Color / height ramps (cut from an earlier release).

## Not planned

Paid Apple code signing, NOAA or state "order then download" flows as the default, and a new email-update signup are not on the roadmap. Direct downloads and the in-app update check remain the intended approach.

## After each release

Shipped work moves into [Version history](Version-History). Plans on this page are updated so deferred items and the later list stay honest. A proposal is not shipped until it appears in the published release notes and on the [latest release](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest).
