# Accuracy checks

LasGuide checks every run to make sure your map lands in the right place and has the right heights. **You don't have to do anything.** All the checks run by themselves, as part of the normal run. You only see a question when something looks wrong, and a short report in the log at the end.

This page explains what LasGuide checks, in the order it happens, and where you can read the results.

## Where to find it
There's no separate button. The checks run every time you press **▶ Start**, in [Simple mode](Simple-Mode) and in [Expert mode](Advanced-Mode). The results show up in two places:
- the **log** (the **▾ Log** section at the bottom of the window, or **View ▾ › Log**), see [Log and diagnostics](Log-and-Diagnostics);
- the file **LasGuide map info.txt** in your output folder, next to your map.

## A few words first
- **Coordinate system (CRS):** the rule that says where a pair of numbers (x, y) sits on the Earth. Examples: *North Carolina State Plane (feet)* or *UTM zone 17N (meters)*.
- **Datum:** the model of the Earth's shape that a coordinate system is built on. The US uses **NAD83**. GPS and most web maps use **WGS84**. Europe uses **ETRS89**.
- **Converting (reprojecting):** turning the file's coordinates into UTM in meters, which is what the mapping engine needs. → [Reproject to UTM](Reproject-to-UTM)
- **PROJ:** the free, widely used library that does the coordinate maths. LasGuide uses it through the Python library *pyproj*. It does the converting; LasGuide does not write its own maths for it.

## What happens during a run

### 1. LasGuide reads the file's labels
Each LiDAR file has a header, a short label at the start of the file. LasGuide reads only this header, not the points, so it takes a moment. From the header it learns:
- the **coordinate system**, and where that came from (the file itself, the USGS download notes, or the system you picked);
- the **units** for x and y: meters, feet, or US survey feet;
- the **height units**. If the file says nothing about heights, LasGuide assumes they use the same unit as x and y. This is the usual case in US data.

The log then shows one plain line for each group of files, for example:

> Found 12 files in EPSG:6543 NAD83(2011) / North Carolina (ftUS): coordinates in US survey feet, heights: no vertical system in the file, assumed US survey feet like XY. Converting to NAD83(2011) / UTM zone 17N (EPSG:6346): same datum, no datum shift; Z × 0.3048006096. Expected accuracy: exact (under 1 mm).

### 2. The checks before the run
Before any mapping starts, LasGuide runs these checks. They take a few seconds for each file.

| Check | What LasGuide does | What you see if it fails |
|---|---|---|
| **Is the conversion accurate enough?** | Asks PROJ which conversion it will use, and how accurate PROJ says that conversion is. | A question, *Datum conversion is not accurate enough*, when PROJ only has a rough guess, gives no accuracy, or says the conversion is worse than 0.5 m. |
| **Do the units agree?** | Compares the units in different parts of the header. | A question, *The file's units are uncertain*. |
| **Do the files belong together?** | Checks that all files use the same coordinate system and height units. | A question, *The files are not all the same*. |
| **Round trip** | Converts a grid of 21 × 21 points across the file to the map's system and back again, then measures how far each point moved. They should come back within 1 mm. | Between 1 mm and 5 cm: a note in the log, and the run goes on. Over 5 cm: a question, *The conversion does not come back to the same place*. This usually means the data is outside the area its coordinate system is made for. |
| **Footprint** | Checks that a tile's name matches where its points are (for example, *e306_n4317* means 306 km east, 4317 km north), and that your crop area overlaps the data. | A question, *The tile name does not match where the data is* or *The crop area is not on the data*. |
| **Ground points** | Reads a sample of the points and counts the ground points. The LiDAR provider marks these as *class 2*. The map's contours, slopes and cliffs are built only from ground points. | No ground points: a question, *No ground points in the file*. Very few ground points under forest: a question, *Very few ground points under the forest*. Low point density: a note in the log. |
| **Height check (feet or meters?)** | Compares the file's ground heights with a world height model. See below. | A question, *The heights look like feet*. |

#### The height check, step by step
Some US files store heights in feet but don't say so. Without a fix, every contour comes out 3.28 times too close together, and the 0.2 m contours turn into a gray sheet. This check catches that.
1. LasGuide picks **up to 5 spots** inside each file and finds the middle ground height at each spot. It checks at most 3 files, so **at most 15 spots** per run.
2. It sends the latitude and longitude of those spots to **Open-Meteo** (api.open-meteo.com). Open-Meteo looks them up in the **Copernicus height model**, a free height map of the whole world. If Open-Meteo doesn't answer, LasGuide sends up to 3 of the spots for each file to the **USGS elevation service** (epqs.nationalmap.gov) instead.
3. **Only the latitude and longitude of those spots is sent.** No files, no names, nothing else. Open-Meteo says it keeps its web server logs, which can hold these coordinates, for 90 days.
4. LasGuide compares the two sets of heights:
   - If the file's heights are about **3.28 times** the model's heights, or they match the model much better once they are read as feet, the heights are in feet.
   - The world model measures the top of the trees in forest, so the plain ratio can come out lower than 3.28. That's why LasGuide also does the second comparison.
   - If the heights are more than 25 m off but not 3.28 times off, you get a note in the log. The heights may be measured from a different zero level. The contours are still right; only the height labels move.
5. If the heights look like feet, LasGuide asks you what to do. Pick **Convert heights from feet to meters** and LasGuide multiplies every height by 0.3048 (by 0.3048006 in North America, where data uses US survey feet), then starts again.

The world model is rough, often several meters off. That's fine here: the check only has to spot heights that are 3.28 times too big. **It never moves anything on your map.**

**Offline, or the services don't answer:** the run goes on without the height check. Each lookup gives up after 3 seconds. The log says *Heights not compared with a terrain model (…) – skipped.* Files that state their height units properly don't need this check.

**To turn the height check off,** set the environment variable `LASGUIDE_OFFLINE=1` before you start LasGuide. Then nothing is sent.

#### When a check asks you a question
The run pauses before anything is mapped and shows the question with plain buttons. Each question offers some of these:
- **Cancel the run.** This is the default button. The run stops and nothing is mapped.
- **Continue anyway.** The run goes on as it is.
- **Choose the coordinate system myself** (or **Choose the datum myself**). The run stops, and the log tells you where to set it: **Expert → Reproject**.
- **Convert heights from feet to meters**, **Mark ground automatically**, or **Allow PROJ to download the grid (internet)**. LasGuide applies your choice and starts again.

If a check itself runs into an error, it never stops your run. The log says *Pre-run check skipped* and the run goes on.

### 3. The conversion
LasGuide converts your data to UTM in meters with PROJ.
- **Your data keeps its own datum.** NAD83 data becomes NAD83 UTM, so there is no datum shift and no rough guess. LasGuide only uses WGS84 when the data is already WGS84 or has no datum set.
- Some datums have no UTM version of their own, for example the UK's OSGB36 or the Swiss CH1903+. Data on those goes to ETRS89 in Europe and WGS84 elsewhere, and the check in step 2 judges how accurate that conversion is.
- **Heights become meters** too, with the factor from step 1 or from your choice in step 2.

### 4. The report after the run
The **Finished** window shows one line: **Accuracy checks: PASS** (or **FAIL**) *(limit 0.5 m per step, goal a few cm)*. Press **Details ▸** to see each check with PASS or FAIL and its figure in cm (mm when under 1 cm). *LasGuide map info.txt* has the same lines in the same words.

![The Finished window: Accuracy checks: PASS (limit 0.5 m per step, goal a few cm) with Details ▸. Taken from an earlier version (1.4.1); today's window looks different.](images/v141-finished-accuracy-checks.jpg)
*Taken from an earlier version (1.4.1); today's window looks different.*

When the .omap is saved, LasGuide writes a short report in the log. It starts like this:

> Alignment: PASS – projection accuracy: worst step 15.7 cm (PROJ stated); largest measured offset in the app's own steps: 0.0 mm (limit 0.5 m per step)

The report has two kinds of figure:
- **Projection accuracy (PROJ stated).** This is the accuracy that PROJ's own records give for the **least accurate step** of the conversion. LasGuide doesn't measure it; it's the figure PROJ publishes for that conversion. For example, on a 2015 LiDAR set from Umstead State Park, North Carolina, it was **15.7 cm**. When the data needs no datum shift, it says *exact*.
- **Measured offsets.** These are distances LasGuide measures on your own results. They show how far LasGuide's own steps moved the map:
  - **Reprojection round trip:** from step 2.
  - **Map image georeference:** the map pictures use the same coordinate system as the data.
  - **Merged map vs tiles:** how far each tile sits from its place in the merged map. LasGuide measures this two ways: from the position files (world files), and by matching the picture itself.
  - **.omap georeference:** the .omap uses the same coordinate system as the data.
  - **0.2 m contour template vs map image.**

**Pass or fail:** every figure must be under **0.5 m**. One figure over 0.5 m, or one that can't be worked out, gives **FAIL**. In practice these figures are in centimeters or millimeters.

**What a FAIL does:** it doesn't delete or redo anything. Your .omap is already saved. The report line is red, and the status bar says *Alignment check failed – see the log*. The run is only stopped **before** it starts, by the questions in step 2. LasGuide also keeps the run's working files when the check fails or doesn't run, even if *Keep working files* is off, so you can find out what went wrong. The log says: *Intermediate files kept because the alignment check failed.*

### 5. The merge seam check
When a run has two or more tiles, LasGuide joins them into one map. Then it looks along every join for a gap, which would show up as a thin white line with no map lines in it. It checks the merged map and the merged 0.2 m contour picture. The log says, for example:

> Merge check, map image: 4 tile join(s), no gaps; tiles placed within 0.0 cm of their position.

If it finds a gap, the log says where, and asks you to send a **Report a problem…**. The tile maps themselves are still fine. → [Large areas](Large-Areas)

## Where to read it all later
**LasGuide map info.txt** in your output folder keeps a copy of the important parts:
- the steps that ran;
- the source coordinate system (your LiDAR files) and the target coordinate system (the map);
- the full alignment report, with every figure in cm;
- the magnetic declination for the map.

The log has everything, including each question and the button you picked. **⋯ › Copy diagnostics** in the log copies it for a bug report.

## Why the map can look about 1 m off aerial photos (US)
In the US, LiDAR uses **NAD83**. Web maps and their aerial photos, such as Esri's, use **WGS84**. Today the two sit about **1–2 m apart** in the US. LasGuide keeps your data on NAD83, so when you lay the map over a web map, it can look about 1 m off.

**This isn't an error in your map, and it isn't a measured error.** It's the normal gap between the two datums. Aerial photos also have their own positioning error, often 1–3 m. The report after the run reminds you of both.

When this matters to you, compare your map with other NAD83 data, or with GPS tracks that you have converted to NAD83.

## Good to know
- The checks use only data that's on your computer, except the height check (step 2), which you can turn off. PROJ only goes online for a grid file if you allow it (**Allow PROJ to download the grid**, or **PROJ network grids (online)** in Expert mode).
- LasGuide is free for personal, club, school and other non-commercial use.
- Questions or a strange result? Use **Help › Report a problem…** and see [FAQ and troubleshooting](FAQ). More on the website: lasguide.app.
