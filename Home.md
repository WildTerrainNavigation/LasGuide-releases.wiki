# LasGuide wiki

**Point cloud in. Orienteering map out.**

LasGuide walks you from raw LiDAR to a finished orienteering map, step by step.

**LasGuide** is a desktop app for Windows, Mac and Linux, free for non-commercial use. The current release is **1.6.2** (30 November 2026): the Tune vegetation legend is fixed to four columns, with two rows of two on a narrow panel; the save preview shows **Save to:** and has bigger Save and Cancel buttons; the live greens now update while you drag the Tune sliders. What's in each release: [Version history](Version-History). It turns LiDAR point clouds (`.laz` / `.las`) into a first orienteering base map. You don't need LAStools or the command line. The app can also reproject, merge, crop and hillshade your data first, and it shows every tile on a live map. (The map engine credit is in [About](About).)

It's for orienteering mappers, course setters and clubs who have LiDAR data and want a usable contour and vegetation base map to finish in OCAD or OpenOrienteering Mapper.

## Purpose and goal
Will Dickinson created LasGuide because he saw a need for it in the orienteering community. The goal is to let club mappers, teachers and volunteers make their own LiDAR base maps without a command line, GIS software or the cloud.

LasGuide is free for non-commercial use. It is not for sale and has no subscription. It uses the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0), so commercial use needs Will's written permission (see [Feedback and license](Feedback-and-License)). Will also runs [Wild Terrain Navigation](https://wildterrainnav.com), the company that designs and supports LasGuide.

![The main window in Simple mode in 1.5.5, with the How to start card over OpenStreetMap](images/menu-main-simple-howto.png)
*The main window in **1.5.5** Simple mode (Expert mode Off): **Files / View / Help** at the top, **Expert mode** Off and **SUPPORT LASGUIDE**, the five-task step bar (**Find LiDAR**, **Extract map data**, **Make map**, **Adjust map**, **Output**), then **Declination…** and **Map files**. On an empty window OpenStreetMap loads behind the **How to start?** card (**Find area on map**, **Use my own LiDAR files**, or **Find LiDAR for an area**). New maps start at Forest 1:7500. Full menu list: [Menus](Menus).*

![The main window in Simple mode in 1.5.5, after the How to start card is closed](images/menu-main-simple.png)
*The same window with the start card closed. Input files and settings are on the left, a live map in the middle, and **Layers** on the right. The step bar shows the scale, for example **Scale: Forest (1:7,500)**.*

## Find the data. Draw your desired area. Let LasGuide make the map.
1. **Find the data:** [Finding LiDAR](Finding-LiDAR), or add your own `.laz` / `.las` files.
2. **Draw your desired area:** [Crop and map types](Crop-and-Map-Types).
3. **Let LasGuide make the map:** [Map generation](Map-Generation). In Expert mode, use the [Analysis Suite](Analysis-Suite) before you build the file.

> **Select vs. Crop.** **Select** grabs an area and brings in the 2×2 km tiles that cover it, shown with a solid red outline. **Crop** trims those tiles down to just what you need, shown with a dashed blue line, and anything outside it is left off the map.

## Quick start
New to the app? Start here:
1. [Installation](Installation): Windows installer or portable, macOS, Linux.
2. [Getting started](Getting-Started): your first map in Simple mode. [The workflow](Workflow) explains each step, the green button and the analysis tools. Keep the [Help Guide](Help-Guide) to hand for the step names, the right order after LiDAR analysis, Tune, Compare and common fixes. For every control, default and range, see [Features and settings](Features-and-Settings). Terms are in the [glossary](Glossary).
3. No data yet? [Find LiDAR for an area](Finding-LiDAR) (US, Canada, parts of Europe and the UK).
4. Using US data? Read [Working with US State Plane data](US-State-Plane-Data) first.

## Main topics

| Get started | Prepare the data | Make the map | Help |
|---|---|---|---|
| [Installation](Installation) | [File info and CRS](File-Info-and-CRS) | [Map generation](Map-Generation) | [FAQ and troubleshooting](FAQ) |
| [Getting started](Getting-Started) · [Help Guide](Help-Guide) · [Features and settings](Features-and-Settings) | [Reproject to UTM](Reproject-to-UTM) | [Analysis Suite](Analysis-Suite) | [Log and diagnostics](Log-and-Diagnostics) |
| [Simple mode](Simple-Mode) | [Merge and crop](Merge-and-Crop) | [Hillshade](Hillshade) | [Glossary](Glossary) |
| [Expert mode](Advanced-Mode) | [US State Plane data](US-State-Plane-Data) | [Large areas](Large-Areas) | [Version history](Version-History) |
| [Finding LiDAR](Finding-LiDAR) | [Crop and map types](Crop-and-Map-Types) | [Export to OOM (.omap)](Export-to-OOM) · [OCAD symbols](OCAD‐symbols) | [Menus](Menus) · [Help menu](Help-Menu) |

## Screens and steps
Need help with one part of the window? Each step on the step bar, each Run progress chip and each tab has its own page:

**Info** → [File info and CRS](File-Info-and-CRS) · **Reproject** → [Reproject to UTM](Reproject-to-UTM) · **Merge** / **Crop** → [Merge and crop](Merge-and-Crop) and [Crop and map types](Crop-and-Map-Types) · **Hillshade** → [Hillshade](Hillshade) · **Map** → [Map generation](Map-Generation) · **Analysis** → [Analysis Suite](Analysis-Suite) · **Layers** → [Layers](Layers) · **Save as .omap** → [Export to OOM (.omap)](Export-to-OOM) · **Find LiDAR…** → [Finding LiDAR](Finding-LiDAR) · **▾ Log** → [Log and diagnostics](Log-and-Diagnostics) · **Raster DEM** → [DEM generation](DEM-Generation) · **Declination…** → [Export to OOM](Export-to-OOM#magnetic-north) · **Files / View / Help** → [Menus](Menus) · [Help menu](Help-Menu)

Also: [Accuracy checks](Accuracy-Checks) · [MapAnt maps](MapAnt) · [How US LiDAR download works](Finding-and-Downloading-US-LiDAR) · [Feedback and license](Feedback-and-License) · [Privacy](Privacy) · [About LasGuide](About)

## Downloads
The current release is **v1.6.2**. Ready-to-run builds for Windows, Mac and Linux are on the [latest release](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest): `LasGuide-Setup-x64.exe`, `LasGuide-windows-x64.zip`, `LasGuide-macos-arm64.dmg` and `.zip`, `LasGuide-macos-x86_64.dmg` and `.zip`, `LasGuide-linux-x86_64`, and `SHA256SUMS.txt`. How to install: [Installation](Installation). What changed: [Version history](Version-History). What's next: [Proposed releases](Proposed-releases). For analysis tools, Compare, templates and Fight 411, see [Analysis Suite](Analysis-Suite). Background: [Vegetation analysis](Vegetation-analysis).

**Android companion (preview):** LasGuide maps on your phone, with GPS and field notes. See [Android companion](Android-companion).

*The main window, menus, Find LiDAR, Analysis Suite, Layers, project-file dialogs and About screenshots on this wiki are mostly from **1.5.5**; the text describes **1.6.2**. The Settings window (new in 1.5.7) has no screenshot on the wiki yet. Layout shots from 1.6.1 are on the [Help Guide](Help-Guide) and [the workflow](Workflow); captions say so, and a few labels differ (Compare in 1.6.2 says **Your changes**, not **Changed**). Some older step-page shots remain (for example Crop, Raster DEM, MapAnt Spain, Vegetation preview, and the Windows installer); captions say so, and labels there may differ from the app.*
