# Proposed releases

Roadmap as of 11 November 2026. Plans can change; nothing here is a promised date. See [Version history](Version-History) for what has already shipped, [Build history](Build-history) for published commits, build run numbers and recorded budgets, and the [releases page](https://github.com/wdickin/LasGuide-releases/releases) for downloads.

LasGuide is free for personal, club, school and other non-commercial use. The current public build is **1.4.9** for Windows, Mac and Linux.

## Shipped

Shipped releases are listed in [Version history](Version-History).

## Planned

### 1.5.0

Plans for after 1.4.9. Order and contents can change.

- Fix thin gaps that can appear where tiles join in the merged map image.
- Warn before a run if there will not be room to save the map file.
- `.omap` gets OpenStreetMap hiking paths as ISOM paths, using the path width from OpenStreetMap when it is given (505 wide, 506 normal, 507 small).
- **Work offline**: a clear note on the map when only saved tiles are shown, and the map fills in as soon as you go back online.
- Find LiDAR: a clearer **Search** button, park outlines shown on the map when **Show parks** is on, and a **More info** button for each Livelox event.
- A tooltip on the download folder explaining where files go and that tiles already downloaded are reused.
- One color for "running" everywhere, and a small color key next to Run progress.
- LiDAR availability map: a link explaining how ratings are checked, click a region to see its sources, "Checks coming soon" for regions not yet checked, and South America added.
- A short **What's new** note the first time a new version opens.
- Opt-in anonymous launch count (off until you say yes).

### After 1.5.0

- Vegetation analysis for the runner-blocking greens (ISOM 406 slow run, 408 walk, 410 fight). See [Vegetation analysis](Vegetation-analysis).
- European LiDAR inside Find LiDAR, with direct downloads for more countries.
- Livelox events grouped by year, with a link to each event's routes on Livelox.
- Feedback form.

## Later (not scheduled)

Ideas that are not lined up for a release yet. These are plans, not promises.

- Rubber-sheeting old maps to known landmarks.
- Vegetation height map; Sentinel-2 vegetation comparison.
- Streams from terrain and GPS; official trails.
- Field pack and finished map sheet; DSM / canopy-height tools; park PDF overlay.
- Park finder colors and runner routes (beyond the outlines already shipped).
- More countries and regions (Eastern Europe, England, Spain, NZ/Australia, Japan, Latin America, more US states and Canadian provinces).
- Feedback form; coverage map; how-to video; wiki comparison page.
- Live Livelox routes (only after rights checks).
- Color / height ramps (cut from an earlier release).

## Not planned

Paid Apple code signing, NOAA or state "order then download" flows as the default, and a new email-update signup are not on the roadmap. Direct downloads and the in-app update check remain the intended approach.

## After each release

Shipped work moves into [Version history](Version-History). Plans on this page are updated so deferred items and the later list stay honest. A proposal is not shipped until it appears in the release notes.
