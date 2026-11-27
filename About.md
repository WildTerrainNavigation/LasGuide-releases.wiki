# About LasGuide

**Point cloud in. Orienteering map out.**

LasGuide walks you from raw LiDAR to a finished orienteering map, step by step.

**Find the data. Draw your desired area. Let LasGuide make the map.**

## Project history
- **2020–2022:** Started working on project outlines in wild-terrain navigation.
- **2024:** First large forest map, in South Carolina.
- **2025–2026:** Mapping in North Carolina.

The orienteering community needed two things: an easy way to turn LiDAR into an orienteering base map, and an easy way to search for LiDAR data. Will Dickinson built LasGuide, an app that is free for non-commercial use and does both. Wild Terrain Navigation is the company that designs and supports LasGuide.

## The name
LAS is the standard LiDAR file format, and `.laz` is compressed LAS. Hence the name: a guide for your LAS files.

## How it works
LasGuide finds or opens your LiDAR, prepares it (file info, reprojection to UTM, merge, crop, hillshade) and then makes the orienteering map. A separate program, [pullauta (Karttapullautin)](https://github.com/karttapullautin/karttapullautin), is used under GNU GPL v3.0. It is not part of LasGuide's license.

## License
Free for personal, club, school and other non-commercial use under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). Commercial use needs written permission. See [Feedback and license](Feedback-and-License).

## This version

![About LasGuide 1.5.3, with Privacy, data sources and licences expanded](images/v152-about-credits.png)
*About in **v1.5.3** (commit 630e8d8), with **Privacy, data sources and licences** open. In 1.5.5 the window also says that Wild Terrain Navigation designs and supports LasGuide, and the version line reads 1.5.5. A 1.5.5 screenshot still needs capturing.*

## Links
- Website: [lasguide.app](https://lasguide.app)
- [Download the latest release](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest)
- [Feedback and license](Feedback-and-License)
- [Getting started](Getting-Started)
