# LasGuide wiki

**Point cloud in. Orienteering map out.**

LasGuide walks you from raw LiDAR to a finished orienteering map, step by step.

**LasGuide** is a desktop app for Windows, macOS and Linux. It turns LiDAR point clouds (`.laz` / `.las`) into a first orienteering base map using [Karttapullautin](https://github.com/karttapullautin/karttapullautin) (`pullauta`). You don't need LAStools or the command line. The app can also reproject, merge, clip and hillshade your data first, and it shows every tile on a live map.

It's for orienteering mappers, course setters and clubs who have LiDAR data and want a usable contour and vegetation base map to finish in OCAD or OpenOrienteering Mapper.

![The v1.3.5 main window in Simple mode: input files and map options on the left, the map with "How do you want to start?" and the ① Select area button in the middle, the Layers panel on the right](images/v135-start-screen.jpg)
*The main window (v1.3.5): input files and settings on the left, a live map in the middle, **Layers** on the right, **▶ Start** at the bottom. On an empty window, pick **Use my own LiDAR files** or **Find LiDAR for an area**. **① Select area** at the top right of the map picks your tiles; when they are ready, press Start.*

## Find the data. Draw your desired area. Let LasGuide make the map.
1. **Find the data:** [Finding LiDAR](Finding-LiDAR), or add your own `.laz` / `.las` files.
2. **Draw your desired area:** [Crop and Map Types](Crop-and-Map-Types).
3. **Let LasGuide make the map:** [Map Generation (pullauta)](Map-Generation).

> **FYI: Select vs. Crop.** **Select** grabs an area and brings in the 1×1 km tiles that cover it, shown with a cyan outline. **Crop** trims those tiles down to just what you need, shown with a dashed orange line, and anything outside it is left off the map.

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
| [Simple Mode](Simple-Mode) | [Merge and Clip](Merge-and-Clip) | [Large Areas](Large-Areas) | [Glossary](Glossary) |
| [Advanced Mode](Advanced-Mode) | [US State Plane data](US-State-Plane-Data) | [Settings and Advanced Options](Settings-and-Advanced-Options) | [Version History](Version-History) |
| [Finding LiDAR](Finding-LiDAR) | [Crop and Map Types](Crop-and-Map-Types) | [Export to OOM (.omap)](Export-to-OOM) | |

## Screens and steps
Need help with one part of the window? Each step in the step strip and each tab has its own page:

**Info** → [File Info and CRS](File-Info-and-CRS) · **Reproject** → [Reproject to UTM](Reproject-to-UTM) · **Merge** / **Crop** → [Merge and Clip](Merge-and-Clip) and [Crop and Map Types](Crop-and-Map-Types) · **Hillshade** → [Hillshade](Hillshade) · **Map** → [Map Generation](Map-Generation) · **Layers** → [Export to OOM (.omap)](Export-to-OOM) · **Find LiDAR…** → [Finding LiDAR](Finding-LiDAR) · **Log ▴** / **About** → [Log and Diagnostics](Log-and-Diagnostics)

## What's new
The latest release is **v1.3.5** (Windows): the new LasGuide name, cleaner .omap maps (cliffs that don't cross contours, index contours and form lines, a *Created with LasGuide* stamp, 0.2 m contours as a template), much faster lake detection, and Select before Crop. In v1.3.4: **Save as .omap…** for OpenOrienteering Mapper. Earlier in v1.3.2–v1.3.3: the LiDAR finder for the US and Canada, polygon crop, map types (Forest 1:10000 / 1:7500, Sprint 1:4000), light and dark themes, lake detection and crash logs. See [Version History](Version-History).

Pages on the newer features: [Finding LiDAR](Finding-LiDAR) · [Crop and Map Types](Crop-and-Map-Types) · [Export to OOM (.omap)](Export-to-OOM) · [Feedback and License](Feedback-and-License) · [About LasGuide](About)

## Downloads
Ready-to-run builds are on the [releases page](https://github.com/wdickin/LasGuide-releases/releases/latest). v1.3.5 is for Windows only. On macOS and Linux, use [v1.3.3](https://github.com/wdickin/LasGuide-releases/releases/tag/v1.3.3).

*The main-window screenshot above is from v1.3.5 (commit `27a3175`). Screenshots named `v134-…` are from v1.3.4 (commit `5d72e39`): the main window, Find LiDAR, Layers, the Finished window and the Theme menu. Step and tab screenshots are from v1.3.1 (commit `b636ae8`) on Linux in the light theme, unless a caption says otherwise, so some labels there still say *Clip* where the app now says *Crop*. The installer and macOS screenshots are from v1.3.0.*
