# Proposed releases

Roadmap as of 11 November 2026. Plans can change; nothing here is a promised date. See [Version history](Version-History) for what has already shipped, [Build history](Build-history) for published commits, build run numbers and recorded budgets, and the [releases page](https://github.com/wdickin/LasGuide-releases/releases) for downloads.

LasGuide is free for personal, club, school and other non-commercial use. Current public Windows build is **1.4.8**. Mac and Linux builds are on **1.4.7**.

## Shipped

### 1.4.5 (Windows, Mac and Linux)

[Download v1.4.5](https://github.com/wdickin/LasGuide-releases/releases/tag/v1.4.5)

- Clearer step names: Select area → Extract map data → LiDAR analysis → Build map file.
- One **Files** menu for projects, adding LiDAR, Find LiDAR, Find a park, and file checks. Work offline and New window live under **View**.
- One **Advanced mode** On/Off switch (remembered).
- A short tip when you turn Advanced on with slower options already set (hillshade, fine contours, merge, and similar).
- Declination stays grey until a `.omap` is ready.
- New Advanced **Raster DEM** tab for elevation-grid GeoTIFF files, kept separate from LiDAR (optional WhiteboxTools path).
- **Check file origin…** in Files, with a "How this check works" explanation.
- Unsigned Mac (Apple Silicon and Intel) and Linux x86_64 packages on the same release.

### 1.4.6 (Windows, 9 November 2026)

[Download v1.4.6](https://github.com/wdickin/LasGuide-releases/releases/tag/v1.4.6)

- Make contours from a DEM (Advanced, when WhiteboxTools is set up).
- Optional **Support LasGuide…** in Help and About (PayPal).
- Optional slope map next to hillshade, with a degrees colour key.
- **Files → Save legend & title block…** (scale, bar, contour interval, magnetic north, symbols, credits).
- **Undo crop** on the map toolbar; shorter Crop / Clear all / Align labels.
- Park finder draws real park outlines on the main map; **Use as LiDAR area** keeps that outline.
- **View › Language** (English catalog ready for later translation packs).
- Fixes for DEM heights in feet, title-block wording, and the slope key.

### 1.4.7 (Windows, Mac and Linux, 9 November 2026)

[Download v1.4.7](https://github.com/wdickin/LasGuide-releases/releases/tag/v1.4.7)

- **Work offline** fixes: height check and OpenStreetMap layer become skipped steps you can retry later; basemap tiles are not downloaded while offline; the window stays responsive during long runs; run-time estimates show a range and grow with point count.
- **Add folder…** always includes subfolders.
- **SUPPORT LASGUIDE** button (top right) with an optional "Buy me a $5 coffee" PayPal link. Donations are optional; LasGuide stays free.
- About fits small screens and says what this version covers (US, Canada, Finland, Sweden, plus your own `.laz`/`.las`). Startup update check at most once a day.
- **Map options** renamed **Process options**, with **Optimize for speed…** any time you want it.
- Cleaner top bar; Find LiDAR under **View** with a Find park tick box; rerun Extract map data from Files when needed.
- **Files › Download European LiDAR…** for **Finland** (no account) and **Sweden** (free Geotorget account for downloads). Denmark, Netherlands, Switzerland, France and Norway are not yet included.
- Raster DEM tab shows Generate DEM (later plugin) and Use my own DEM (analysis).

### 1.4.8 (Windows, 10 November 2026)

[Download v1.4.8](https://github.com/wdickin/LasGuide-releases/releases/tag/v1.4.8)

- **Basic** and **Expert** modes (was Simple and Advanced); Basic shows a short progress readout instead of the log.
- Faster elevation grids on several cores, with optional PDAL if it is already installed.
- **Denmark** LiDAR download with your own free Datafordeler key; Netherlands, Switzerland, France and Norway open the official download page.
- Language packs (Spanish, French, Swedish, Norwegian, Danish, Finnish, Icelandic) downloaded when you pick them.
- Title block written as real map objects in the `.omap`; vegetation labelled **Slow run 406**, **Walk 408**, **Fight 410**.
- **Show parks** in Find LiDAR, with that park's Livelox events; a **LiDAR availability** basemap.
- Disk-space checks before a run and before saving; working files cleaned up after the map is saved.

## Planned

### 1.4.9 (Windows, in testing)

Being tested now. Contents can still change before release.

- **Generate DEM** from your LiDAR: one GeoTIFF elevation grid and one hillshade, built in tiles on several cores and joined into one file.
- **Build map file** also writes an OCAD 12 **.ocd** next to the `.omap`, with the title block and legend as real objects.
- Update check every time LasGuide starts (Skip this version and Remind me later still work).
- **Open logs folder** button next to Open results.
- **Support LasGuide** opens a PayPal page with one-time, monthly and yearly options, plus a small prompt once per new version that you can turn off.
- **Android preview:** [android-v1.4.9-preview](https://github.com/wdickin/LasGuide-releases/releases/tag/android-v1.4.9-preview). A free sideload app to open a LasGuide map on your phone, see your GPS position and add field notes. See [Android companion](Android-companion).

### 1.5.0

Plans for after 1.4.9. Order and contents can change.

- Fix thin gaps that can appear where tiles join in the merged map image.
- Warn before a run if there will not be room to save the map file.
- `.omap` gets OpenStreetMap hiking paths as ISOM paths, using the path width from OpenStreetMap when it is given (505 wide, 506 normal, 507 small).
- **Work offline**: a clear note on the map when only saved tiles are shown, and the map fills in as soon as you go back online.
- Find LiDAR: a clearer **Search** button, park outlines shown on the map when **Show parks** is on, and a **More info** button for each Livelox event.
- A tooltip on the download folder explaining where files go and that tiles already downloaded are reused.
- One colour for "running" everywhere, and a small colour key next to Run progress.
- LiDAR availability map: a link explaining how ratings are checked, click a region to see its sources, "Checks coming soon" for regions not yet checked, and South America added.
- A short **What's new** note the first time a new version opens.
- Opt-in anonymous launch count (off until you say yes).

### After 1.5.0

- Vegetation analysis for the runner-blocking greens (ISOM 406 slow run, 408 walk, 410 fight). See [Vegetation analysis](Vegetation-analysis).
- European LiDAR inside Find LiDAR, with direct downloads for more countries.
- Livelox events grouped by year, with a link to each event's routes on Livelox.
- Feedback form.
- Newer Mac and Linux builds.

## Later (not scheduled)

Ideas that are not lined up for a release yet. These are plans, not promises.

- Rubber-sheeting old maps to known landmarks.
- Vegetation height map; Sentinel-2 vegetation comparison.
- Streams from terrain and GPS; official trails.
- Field pack and finished map sheet; DSM / canopy-height tools; park PDF overlay.
- Park finder colours and runner routes (beyond the outlines already shipped).
- More countries and regions (Eastern Europe, England, Spain, NZ/Australia, Japan, Latin America, more US states and Canadian provinces).
- Feedback form; coverage map; how-to video; wiki comparison page.
- Live Livelox routes (only after rights checks).
- Colour / height ramps (cut from an earlier release).

## Not planned

Paid Apple code signing, NOAA or state "order then download" flows as the default, and a new email-update signup are not on the roadmap. Direct downloads and the in-app update check remain the intended approach.

## After each release

Shipped work moves into [Version history](Version-History). Plans on this page are updated so deferred items and the later list stay honest. A proposal is not shipped until it appears in the release notes.
