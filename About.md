# About LasGuide

**Point cloud in. Orienteering map out.**

LasGuide walks you from raw LiDAR to a finished orienteering map, step by step.

**Find the data. Draw your desired area. Let LasGuide make the map.**

Formerly called Karttapullautin GUI.

## Project history
- **2020–2022:** Started working on project outlines in wild-terrain navigation.
- **2024:** First large forest map, in South Carolina.
- **2025–2026:** Mapping in North Carolina.

The orienteering community needed two things: an easy way to run Karttapullautin (the program that turns LiDAR into an orienteering map), and an easy way to search for LiDAR data. I had the technical background to understand those needs, so I built LasGuide, a free app that does both.

## The name
LAS is the standard LiDAR file format, and `.laz` is compressed LAS. Hence the name: a guide for your LAS files.

## How it works
LasGuide finds or opens your LiDAR, prepares it (file info, reprojection to UTM, merge, crop, hillshade) and then makes the map with [pullauta (Karttapullautin)](https://github.com/karttapullautin/karttapullautin). pullauta is a separate program under the GPL-3.0. It is not part of LasGuide's license.

## License
Free for personal, club, school and other non-commercial use under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). Commercial use needs written permission. See [Feedback and License](Feedback-and-License).

## Links
- Website: [lasguide.app](https://lasguide.app)
- [Download the latest release](https://github.com/wdickin/LasGuide-releases/releases/latest)
- [Feedback and License](Feedback-and-License)
- [Getting Started](Getting-Started)
