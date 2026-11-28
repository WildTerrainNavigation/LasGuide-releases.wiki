# Proposed releases

Roadmap as of 28 November 2026. Plans can change; nothing here is a promised date. See [Version history](Version-History) for what has already shipped, [Build history](Build-history) for published commits and build run numbers, and the [releases page](https://github.com/WildTerrainNavigation/LasGuide-releases/releases) for downloads.

LasGuide is free for personal, club, school and other non-commercial use. The current **published** build is **1.5.8** (28 November 2026) for Windows, Mac and Linux. 1.5.6, 1.5.7 and 1.5.8 were all published on 28 November 2026.

## Shipped

Shipped releases are listed in [Version history](Version-History). Items that used to be listed here as "committed for 1.5.6" have shipped:

- **1.5.6:** the clearer workflow (③ LiDAR analysis and the pause before the map file), the LiDAR quality readout, LiDAR marsh (308), the contour-interval picker, the preview legend strip, Livelox events with a date filter, Wales and North Carolina coverage, the 1 km timing check, and the layout and stability fixes. → [Version history](Version-History#v156-2026-11-28)
- **1.5.7:** one Files › Settings window with seven tabs. → [Version history](Version-History#v157-2026-11-28) · [Settings and options](Settings-and-Advanced-Options)
- **1.5.8:** the analysis settings drive the saved map (vegetation, cliffs, marsh, knolls, form lines, templates and streams). → [Version history](Version-History#v158-2026-11-28) · [Analysis Suite](Analysis-Suite#what-changes-the-saved-map-in-158)
- 1.5.5 and earlier: the Analysis Suite, Compare, Simple mode's five tasks, in-app update install, Clean up old projects, the built-in elevation grid, and the items in [Version history](Version-History#v155-2026-11-27).

## Coming in a later version

These controls are in the 1.5.8 window but **grey, with the tip "Coming in a later version"**. They do not work yet and do not change the map.

- **Isolated trees** (Expert, Vegetation).
- **Form line position** (Expert, Contours).
- **Extra contours** (template, not ISOM).
- **Boulder detection**, its sensitivity and the small-boulder size.
- **Add the roofs found in the points to OpenStreetMap's buildings (521)**. Buildings on a LasGuide map come from OpenStreetMap.

Two controls work only in the preview in 1.5.8 and are not written to the saved map: **Open land with scattered trees (402)** and the forest-start canopy limit.

## Known issues in 1.5.8

- With Find LiDAR open and the text size at 125%, the Map type box is a few pixels too narrow for Sprint 1:4000 (ISSprOM), so the last letters can clip. This is planned for a later design pass.
- OpenStreetMap water and LiDAR streams can both appear on the same map.
- The LiDAR availability legend still reads "Planned for LasGuide 1.5.7" although no regions are marked planned. The 1.5.8 release notes list it as a known issue with a fix planned for 1.5.9.
- England Find LiDAR used an Environment Agency lookup that returned **404** in 1.5.5. None of the 1.5.6, 1.5.7 or 1.5.8 release notes lists a fix, so treat it as still open.
- Step caching and the portable project-file format are not in 1.5.8. The 1.5.6 notes said they were planned for 1.5.7; they did not ship in 1.5.7 or 1.5.8.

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
