# LasGuide wiki

**Point cloud in. Orienteering map out.**

LasGuide walks you from raw LiDAR to a finished orienteering map, step by step.

**LasGuide** is a free desktop app. Windows is on **1.4.7**; Mac and Linux downloads are on **1.4.5** — see [Version History](Version-History). It turns LiDAR point clouds (`.laz` / `.las`) into a first orienteering base map using [Karttapullautin](https://github.com/karttapullautin/karttapullautin) (`pullauta`). You don't need LAStools or the command line. The app can also reproject, merge, crop and hillshade your data first, and it shows every tile on a live map.

It's for orienteering mappers, course setters and clubs who have LiDAR data and want a usable contour and vegetation base map to finish in OCAD or OpenOrienteering Mapper.

## Purpose and goal
Will Dickinson created LasGuide because he saw a need for it in the orienteering community. The goal is to let club mappers, teachers and volunteers make their own LiDAR base maps without a command line, GIS software or the cloud.

LasGuide is free. It is not for sale and has no subscription. It uses the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0), so commercial use needs Will's written permission (see [Feedback and License](Feedback-and-License)). Will also runs [Wild Terrain Navigation](https://wildterrainnav.com).

![The main window in Simple mode: Files, View and Help menus, Advanced mode Off, How to start card on the map, Layers on the right](images/v145-linux-main.jpg)
*The main window: **Files / View / Help** at the top, **Advanced mode** On/Off, the step bar (**Select area → Extract map data → LiDAR analysis → Build map file**), input files and settings on the left, a live map in the middle, **Layers** on the right. On an empty window, pick **Use my own LiDAR files** or **Find LiDAR for an area**. Full menu list: [Menus](Menus).*

## Find the data. Draw your desired area. Let LasGuide make the map.
1. **Find the data:** [Finding LiDAR](Finding-LiDAR), or add your own `.laz` / `.las` files.
2. **Draw your desired area:** [Crop and Map Types](Crop-and-Map-Types).
3. **Let LasGuide make the map:** [Map Generation (pullauta)](Map-Generation).

> **Select vs. Crop.** **Select** grabs an area and brings in the 2×2 km tiles that cover it, shown with a solid red outline. **Crop** trims those tiles down to just what you need, shown with a dashed blue line, and anything outside it is left off the map.

## Quick start
New to the app? Start here:
1. [Installation](Installation): Windows installer or portable, macOS, Linux.
2. [Getting Started](Getting-Started): your first map in Simple mode.
3. No data yet? [Find LiDAR for an area](Finding-LiDAR) (US and Canada, free).
4. Using US data? Read [Working with US State Plane data](US-State-Plane-Data) first.

## Main topics

| Get started | Prepare the data | Make the map | Help |
|---|---|---|---|
| [Installation](Installation) | [File Info and CRS](File-Info-and-CRS) | [Map Generation (pullauta)](Map-Generation) | [FAQ and Troubleshooting](FAQ) |
| [Getting Started](Getting-Started) | [Reproject to UTM](Reproject-to-UTM) | [Hillshade](Hillshade) | [Log and Diagnostics](Log-and-Diagnostics) |
| [Simple Mode](Simple-Mode) | [Merge and Crop](Merge-and-Crop) | [Large Areas](Large-Areas) | [Glossary](Glossary) |
| [Advanced Mode](Advanced-Mode) | [US State Plane data](US-State-Plane-Data) | [Settings and Advanced Options](Settings-and-Advanced-Options) | [Version History](Version-History) |
| [Finding LiDAR](Finding-LiDAR) | [Crop and Map Types](Crop-and-Map-Types) | [Export to OOM (.omap)](Export-to-OOM) | [Menus](Menus) · [Help menu](Help-Menu) |

## Screens and steps
Need help with one part of the window? Each step in the step strip and each tab has its own page:

**Info** → [File Info and CRS](File-Info-and-CRS) · **Reproject** → [Reproject to UTM](Reproject-to-UTM) · **Merge** / **Crop** → [Merge and Crop](Merge-and-Crop) and [Crop and Map Types](Crop-and-Map-Types) · **Hillshade** → [Hillshade](Hillshade) · **Map** → [Map Generation](Map-Generation) · **Layers** → [Export to OOM (.omap)](Export-to-OOM) · **Find LiDAR…** → [Finding LiDAR](Finding-LiDAR) · **▾ Log** → [Log and Diagnostics](Log-and-Diagnostics) · **Files / View / Help** → [Menus](Menus) · [Help menu](Help-Menu)

Also: [Accuracy checks](Accuracy-Checks) · [Finding and Downloading US LiDAR](Finding-and-Downloading-US-LiDAR) · [Feedback and License](Feedback-and-License) · [Privacy](Privacy) · [About LasGuide](About)

## Downloads
Ready-to-run builds are on the [releases page](https://github.com/wdickin/LasGuide-releases/releases/latest). Windows has **1.4.7**; Mac and Linux are on **1.4.5** — see [Version History](Version-History). What changed in each release is in [Version History](Version-History). Download counts as they stood on 10 November 2026, before the release pages were re-created and GitHub's counters restarted at zero, are on [Download history](Download-history). What is planned next is on [Proposed releases](Proposed-releases). Published commits, build run numbers and recorded budgets are on [Build history](Build-history). How LasGuide will detect runner-blocking vegetation in 1.4.9 is explained on [Vegetation analysis](Vegetation-analysis). How a DEM differs from Karttapullautin, and the pros and cons of each, is explained on [DEMs and Karttapullautin](DEMs-and-Karttapullautin).

**Android companion (preview):** LasGuide maps on your phone, with GPS and field notes. See [Android companion](Android-companion).

*Some older screenshots remain on step pages; labels may say *Clip* where the app says *Crop*, or show an earlier **Project / Add LiDAR** toolbar. The hero shot and [Menus](Menus) page show the current menus.*
