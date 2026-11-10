# Proposed releases

Roadmap as of 9 November 2026. Plans can change; nothing here is a promised date. See [Version history](Version-History) for what has already shipped, [Build history](Build-history) for published commits, build run numbers and recorded budgets, and the [releases page](https://github.com/wdickin/LasGuide-releases/releases) for downloads.

LasGuide is free for personal, club, school and other non-commercial use. Current public Windows build is **1.4.7**. Mac and Linux builds are on **1.4.5**.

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

### 1.4.7 (Windows, 9 November 2026)

[Download v1.4.7](https://github.com/wdickin/LasGuide-releases/releases/tag/v1.4.7)

- **Work offline** fixes: height check and OpenStreetMap layer become skipped steps you can retry later; basemap tiles are not downloaded while offline; the window stays responsive during long runs; run-time estimates show a range and grow with point count.
- **Add folder…** always includes subfolders.
- **SUPPORT LASGUIDE** button (top right) with an optional "Buy me a $5 coffee" PayPal link. Donations are optional; LasGuide stays free.
- About fits small screens and says what this version covers (US, Canada, Finland, Sweden, plus your own `.laz`/`.las`). Startup update check at most once a day.
- **Map options** renamed **Process options**, with **Optimize for speed…** any time you want it.
- Cleaner top bar; Find LiDAR under **View** with a Find park tick box; rerun Extract map data from Files when needed.
- **Files › Download European LiDAR…** for **Finland** (no account) and **Sweden** (free Geotorget account for downloads). Denmark, Netherlands, Switzerland, France and Norway are not yet included.
- Raster DEM tab shows Generate DEM (later plugin) and Use my own DEM (analysis).

## Planned

### 1.4.8

Plans for after 1.4.7. Order and contents can change.

- A vector title box inside the `.omap` (scale, scale bar, legend, credit as real map objects; `.ocad` too if practical).
- Opt-in anonymous usage stats (off until you say yes; no personal data; privacy note first).
- International LiDAR availability as a map layer (same kind of dropdown as OpenStreetMap), with a colour-blind-safe quality grade.
- Design polish (text clipping on small screens, dark-mode contrast, missing-files dialog, and similar).
- More languages (Spanish, French, and Scandinavian / Nordic packs).
- LiDAR downloads for Denmark, Netherlands, Switzerland, France, and Norway.
- Rotate the map so magnetic north is up.
- Real OCAD `.ocd` export (only after it is tested; `.omap` stays the safe default).
- Hillshade and contour settings panels.
- A Karttapullautin accuracy check (difference map and table).
- Faster multi-core DEM work.
- Park colours and routes; feedback form; Simple/Basic mode polish.
- Newer Mac and Linux public builds on the releases page (1.4.5 packages already ship).

### 1.4.9

Plans for after 1.4.8. Order and contents can change.

- **Android preview available:** [android-v1.4.9-preview](https://github.com/wdickin/LasGuide-releases/releases/tag/android-v1.4.9-preview). A free sideload app: open a LasGuide map on your phone, see your GPS position, add field notes, and turn on an optional OpenStreetMap layer. See [Android companion](Android-companion) for what the preview does and what is planned next (field tools, Basic and Expert modes, and opening a phone area file on the desktop). The full 1.4.9 release is expected after 1.4.8.
- Vegetation analysis for the three runner-blocking greens (ISOM 406 slow run, 408 walk and 410 fight), from the density of LiDAR returns between 0.3 and 3 m. See [Vegetation analysis](Vegetation-analysis).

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
