# Karttapullautin GUI wiki

**Karttapullautin GUI** is a desktop app for Windows, macOS and Linux. It turns LiDAR point clouds (`.laz` / `.las`) into a first orienteering base map using [Karttapullautin](https://github.com/karttapullautin/karttapullautin) (`pullauta`). You don't need LAStools or the command line. The app can also reproject, merge, clip and hillshade your data first, and it shows every tile on a live map.

It's for orienteering mappers, course setters and clubs who have LiDAR data and want a usable contour and vegetation base map to finish in OCAD or OpenOrienteering Mapper.

![The main window in Simple mode with one LiDAR tile loaded: file list on the left, the tile's red outline on the map, Start at the bottom](images/gs-02-file-loaded.png)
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
The latest release is **v1.3.1**: Simple mode never runs feet data as-is, a run-time estimate next to **▶ Start**, CPU cores set for your PC, a resizable File info window, **Recent → Show results…**, and a new app icon. See [Version History](Version-History).

## Downloads
Ready-to-run builds for Windows, macOS and Linux are on the [releases page](https://github.com/wdickin/karttapullautin-gui-releases/releases/latest).

*Screenshots in this wiki are from v1.3.1 (commit `b636ae8`) on Linux in the light theme, unless a caption says otherwise. The installer and macOS screenshots are from v1.3.0.*
