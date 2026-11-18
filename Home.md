# LasGuide wiki

**Point cloud in. Orienteering map out.**

LasGuide walks you from raw LiDAR to a finished orienteering map, step by step.

**LasGuide** is a desktop app for Windows, Mac and Linux, free for non-commercial use. What's in each release: [Version history](Version-History). It turns LiDAR point clouds (`.laz` / `.las`) into a first orienteering base map using [Karttapullautin](https://github.com/karttapullautin/karttapullautin) (`pullauta`). You don't need LAStools or the command line. The app can also reproject, merge, crop and hillshade your data first, and it shows every tile on a live map.

It's for orienteering mappers, course setters and clubs who have LiDAR data and want a usable contour and vegetation base map to finish in OCAD or OpenOrienteering Mapper.

## Purpose and goal
Will Dickinson created LasGuide because he saw a need for it in the orienteering community. The goal is to let club mappers, teachers and volunteers make their own LiDAR base maps without a command line, GIS software or the cloud.

LasGuide is free for non-commercial use. It is not for sale and has no subscription. It uses the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0), so commercial use needs Will's written permission (see [Feedback and license](Feedback-and-License)). Will also runs [Wild Terrain Navigation](https://wildterrainnav.com).

![The main window in Basic mode in v1.5.3: Files, View and Help menus, the Expert mode switch, SUPPORT LASGUIDE, the step bar, and the How to start card with OpenStreetMap behind it](images/v152-how-to-start.png)
*The main window in v1.5.3: **Files / View / Help** at the top, **Expert mode** On/Off and **SUPPORT LASGUIDE**, the step bar (**Select area → Extract map data → LiDAR analysis → Build map file**, then **Declination…** and **Results**, shown below), input files and settings on the left, a live map in the middle, **Layers** on the right. On an empty window OpenStreetMap loads behind the **How to start?** card, which offers **Find area on map**, **Use my own LiDAR files**, or **Find LiDAR for an area**. New maps start at Forest 1:7500. Full menu list: [Menus](Menus).*

![The step bar: steps ① to ④, Declination…, Results and the map scale](images/v152-step-bar.png)

## Find the data. Draw your desired area. Let LasGuide make the map.
1. **Find the data:** [Finding LiDAR](Finding-LiDAR), or add your own `.laz` / `.las` files.
2. **Draw your desired area:** [Crop and map types](Crop-and-Map-Types).
3. **Let LasGuide make the map:** [Map generation (pullauta)](Map-Generation).

> **Select vs. Crop.** **Select** grabs an area and brings in the 2×2 km tiles that cover it, shown with a solid red outline. **Crop** trims those tiles down to just what you need, shown with a dashed blue line, and anything outside it is left off the map.

## Quick start
New to the app? Start here:
1. [Installation](Installation): Windows installer or portable, macOS, Linux.
2. [Getting started](Getting-Started): your first map in Basic mode.
3. No data yet? [Find LiDAR for an area](Finding-LiDAR) (US, Canada, parts of Europe and the UK).
4. Using US data? Read [Working with US State Plane data](US-State-Plane-Data) first.

## Main topics

| Get started | Prepare the data | Make the map | Help |
|---|---|---|---|
| [Installation](Installation) | [File info and CRS](File-Info-and-CRS) | [Map generation (pullauta)](Map-Generation) | [FAQ and troubleshooting](FAQ) |
| [Getting started](Getting-Started) | [Reproject to UTM](Reproject-to-UTM) | [Hillshade](Hillshade) | [Log and diagnostics](Log-and-Diagnostics) |
| [Basic mode](Simple-Mode) | [Merge and crop](Merge-and-Crop) | [Large areas](Large-Areas) | [Glossary](Glossary) |
| [Expert mode](Advanced-Mode) | [US State Plane data](US-State-Plane-Data) | [Settings and options](Settings-and-Advanced-Options) | [Version history](Version-History) |
| [Finding LiDAR](Finding-LiDAR) | [Crop and map types](Crop-and-Map-Types) | [Export to OOM (.omap)](Export-to-OOM) | [Menus](Menus) · [Help menu](Help-Menu) |

## Screens and steps
Need help with one part of the window? Each step on the step bar, each Run progress chip and each tab has its own page:

**Info** → [File info and CRS](File-Info-and-CRS) · **Reproject** → [Reproject to UTM](Reproject-to-UTM) · **Merge** / **Crop** → [Merge and crop](Merge-and-Crop) and [Crop and map types](Crop-and-Map-Types) · **Hillshade** → [Hillshade](Hillshade) · **Map** → [Map generation](Map-Generation) · **Layers** → [Export to OOM (.omap)](Export-to-OOM) · **Find LiDAR…** → [Finding LiDAR](Finding-LiDAR) · **▾ Log** → [Log and diagnostics](Log-and-Diagnostics) · **Raster DEM** → [DEM generation](DEM-Generation) · **Declination…** → [Export to OOM](Export-to-OOM#magnetic-north) · **Files / View / Help** → [Menus](Menus) · [Help menu](Help-Menu)

Also: [Accuracy checks](Accuracy-Checks) · [MapAnt maps](MapAnt) · [How US LiDAR download works](Finding-and-Downloading-US-LiDAR) · [Feedback and license](Feedback-and-License) · [Privacy](Privacy) · [About LasGuide](About)

## Downloads
Ready-to-run builds for Windows, Mac and Linux are on the [releases page](https://github.com/wdickin/LasGuide-releases/releases/latest). What changed: [Version history](Version-History). What's next: [Proposed releases](Proposed-releases). Background reading: [DEMs and Karttapullautin](DEMs-and-Karttapullautin) and [Vegetation analysis](Vegetation-analysis) (a preview is in this version; fuller analysis is still planned).

**Android companion (preview):** LasGuide maps on your phone, with GPS and field notes. See [Android companion](Android-companion).

*Screenshots of the main window, the step bar, Find LiDAR, MapAnt, Livelox, Symbol set, the Raster DEM tab, WhiteboxTools, select vs crop and About are from **v1.5.3** (commit 630e8d8, 17 November 2026). Some older step-page screenshots remain (Getting Started walkthrough after launch, Layers panel, theme menus, installers); labels there may differ from the app.*
