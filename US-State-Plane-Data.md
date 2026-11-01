# Working with US State Plane data

Most US LiDAR (USGS 3DEP and state programs) comes in a **State Plane** coordinate system, often in **US survey feet**, with heights in feet too. pullauta needs **meters**. This page explains what the app does with that data and what to look out for.

## The short version
- **Simple mode:** feet data is reprojected to UTM in meters automatically. You don't need to do anything.
- **Advanced mode:** keep **Reproject to UTM before processing** on (it's the default).
- **If a tile lands in the wrong place** (the ocean, another state), the file header is wrong. Use the **CRS check** dialog's **Use EPSG:xxxx** button, or set **Source CRS** + **Override file CRS**.

## Feet vs meters
| Unit | Factor to meters | Seen in |
|---|---|---|
| US survey foot (ftUS) | 0.3048006096 | WA, PA, NC test data |
| International foot (ft) | 0.3048 | Some county and state deliveries |
| Meter | 1 | Montana State Plane (EPSG:6514) |

If feet data were mapped as if it were meters, the map would come out **3.28× too large**, with contours and vegetation all wrong. The app prevents this: Simple reprojects automatically, and the Advanced guard blocks it.

## Wrong header CRS
Some older files store the wrong CRS. The PA statewide 2006-2008 tiles say *NAD83 / Pennsylvania North* in **meters** (EPSG:32128), but the coordinates are really in US feet (EPSG:2271).

**1. The tile shows up in the wrong place.** On the map it lands in the Atlantic. **ⓘ Info / CRS…** marks it with ⚠ and suggests the CRS that fits:
![Info / CRS window flagging the Pennsylvania tile's CRS as wrong and suggesting EPSG:2271](images/info-crs-pa-wrong-header-annotated.png)
1. ⚠ in the CRS column. 2. The **CRS CHECK** line with the suggested EPSG:2271. 3. The summary warning.

**2. Press ▶ Start: the CRS check stops the run.**
![CRS check dialog in Simple mode with callouts 1-3: the message, Use EPSG:2271 and Cancel](images/crs-check-dialog-annotated.png)
1. The message: the CRS doesn't fit where the coordinates are, so reprojecting would put the map in the wrong UTM zone. It also names the CRS that fits.
2. **Use EPSG:2271** uses that CRS as the source for this run. **This is usually the right choice.**
3. **Cancel** stops so you can check the data.

In **Advanced** mode the dialog also has **Run anyway**, which runs with the header as it is. Only use it if you're sure. **Simple** mode never offers it for feet data, as in this screenshot.

**3. Or set it by hand (Advanced):** Reproject tab → ▸ Show advanced options → **Source CRS (if none in file):** `EPSG:2271` and check **Override file CRS**. Override isn't saved between sessions, and a warning bar with **Turn off** reminds you while it's on.

**What the difference looks like:**

| Header CRS trusted (wrong) | EPSG:2271 override (right) |
|---|---|
| ![Hillshade with the wrong header CRS: the tile is 3.28× too big and coarse at 2.4 m cells](images/out-pa-wrong-header-hillshade.png) | ![Hillshade with EPSG:2271: correct size, sharp terrain at 1 m cells](images/out-pa-override-2271-hillshade.png) |
| Wrong UTM zone (20N), 11.5 km wide instead of 3.1 km, auto-coarsened to 2.4 m. | UTM 18N, 3 142 m wide, 1 m cells. |

## What we tested
Real USGS 3DEP tiles were run through the app on 2026-10-18 (see the processing log in the review folder):

| Area | Header CRS | What happened | Lesson |
|---|---|---|---|
| King County, WA (2021) | EPSG:6597 + 6360, ftUS, WKT | Z ×0.3048006096. Median 18.54 ft → 5.65 m. | Standard US feet data works automatically. |
| Pennsylvania statewide N (2006-08) | Header EPSG:32128 (**m**), data really EPSG:2271 (**ftUS**) | Lands in the Atlantic if trusted. CRS check suggests EPSG:2271. | Older data may have **wrong headers**. Always check the map position. |
| Wild Horse Island, MT (2021) | EPSG:6514 + 5703, **meters** | Runs as metric State Plane without a question. Z ×1. | Montana State Plane is metric. No feet conversion is needed. Flathead Lake has almost no returns, so it shows flat and white. |
| Duplin County hog farms, NC (2014) | EPSG:6543 ftUS, GeoTIFF keys only, vertical unit key = ftUS | Built as compound 6543 + 6360. Median 112.96 ft → 34.43 m. Barns crisp. | Heights in feet are handled from the vertical-unit key. Lagoons have no water class or ground returns, so they map as open land. |

## Notes and tips
- **Batching tiles from different states:** with *Auto – one zone for batch*, tiles too far apart for one zone are switched to per-tile zones with a log warning. Better: run each area separately.
- **Classes 17/18** in some NC deliveries are ground-level, not bridge or noise. The app's class names may be misleading there.
- **Vertical datum:** heights stay in the source datum (NAVD88). Only the units change.

## See also
[Reproject to UTM](Reproject-to-UTM) · [File Info and CRS](File-Info-and-CRS) · [FAQ and Troubleshooting](FAQ) · [Glossary](Glossary)
