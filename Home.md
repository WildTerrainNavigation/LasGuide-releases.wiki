# Karttapullautin GUI wiki

**Karttapullautin GUI** is a desktop app for Windows, macOS and Linux. It turns LiDAR point clouds (`.laz` / `.las`) into a first orienteering base map using [Karttapullautin](https://github.com/karttapullautin/karttapullautin) (`pullauta`). You don't need LAStools or the command line. The app can also reproject, merge, clip and hillshade your data first, and it shows every tile on a live map.

It's for orienteering mappers, course setters and clubs who have LiDAR data and want a usable contour and vegetation base map to finish in OCAD or OpenOrienteering Mapper.

![The main window (v1.3.3) with two LiDAR tiles loaded: file list on the left, the tiles' red outlines on the map, Start at the bottom](images/v133-main-window.jpg)
*The main window: input files and settings on the left, a live map of your tiles on the right, **▶ Start** at the bottom.*

## Quick start
New to the app? Start here:
1. [Installation](Installation): Windows installer or portable, macOS, Linux.
2. [Getting Started](Getting-Started): your first map in Simple mode.
3. Using US data? Read [Working with US State Plane data](US-State-Plane-Data) first.

## Main topics

| Get started | Prepare the data | Make the map | Help |
|---|---|---|---|
| [Installation](Installation) | [File Info and CRS](File-Info-and-CRS) | [Map Generation (pullauta)](Map-Generation) | [FAQ and Troubleshooting](FAQ) |
| [Getting Started](Getting-Started) | [Reproject to UTM](Reproject-to-UTM) | [Hillshade](Hillshade) | [Log and Diagnostics](Log-and-Diagnostics) |
| [Simple Mode](Simple-Mode) | [Merge and Clip](Merge-and-Clip) | [Large Areas](Large-Areas) | [Glossary](Glossary) |
| [Advanced Mode](Advanced-Mode) | [US State Plane data](US-State-Plane-Data) | [Settings and Advanced Options](Settings-and-Advanced-Options) | [Version History](Version-History) |

## Screens and steps
Need help with one part of the window? Each step in the step strip and each tab has its own page:

**Info** → [File Info and CRS](File-Info-and-CRS) · **Reproject** → [Reproject to UTM](Reproject-to-UTM) · **Merge** / **Clip** → [Merge and Clip](Merge-and-Clip) · **Hillshade** → [Hillshade](Hillshade) · **Map** → [Map Generation](Map-Generation) · **Log ▴** / **About** → [Log and Diagnostics](Log-and-Diagnostics)

## What's new
The current version, **v1.3.3** (released 2026-10-19, [download](https://github.com/wdickin/karttapullautin-gui-releases/releases/latest)), adds: Canada (NRCan) and BC (LidarBC) LiDAR in the finder, lakes and ponds, a soft-grey dark mode, map types (Forest / Sprint), park outline as the crop area, **New project**, **Feedback ▾**, **Windows ▾**, and old LiDAR with no ground points now makes a map. See [Version History](Version-History).

New pages: [Finding LiDAR](Finding-LiDAR) · [Crop and Map Types](Crop-and-Map-Types) · [Feedback and License](Feedback-and-License)

## Downloads
Ready-to-run builds for Windows, macOS and Linux are on the [releases page](https://github.com/wdickin/karttapullautin-gui-releases/releases/latest).

*The Home, Finding LiDAR, Crop and Map Types and Feedback and License screenshots are from v1.3.3. Other screenshots in this wiki are from v1.3.1 (commit `b636ae8`) on Linux in the light theme, unless a caption says otherwise. The installer and macOS screenshots are from v1.3.0.*
