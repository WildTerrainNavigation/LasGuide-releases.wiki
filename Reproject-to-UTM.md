# Reproject to UTM

Converts your LiDAR files to UTM in meters, X/Y and Z, so pullauta draws the map at the right scale. Your original files aren't changed.

## Where to find it
**Expert** mode → **Reproject** tab, or click the **Reproject** chip in **Run progress**. Simple mode does the same automatically for feet and lat/lon files, with fixed defaults.

## Steps

**1. Open the Reproject tab and its advanced options.**
![Reproject tab with all options shown, numbered 1-13](images/reproject-tab-annotated.png)
For most data you only need number 1. The rest is for special cases.
1. **Reproject to UTM before processing**: on by default. The line below it explains the automatic choice: UTM zone from the data, ETRS89 in Europe, WGS84 elsewhere, and feet converted to meters.
2. **Your area is in zone 18N, 4 km from the zone 17 edge.** The app says which UTM zone your tiles will go to, and how close they are to the next zone.
3. **▸ Show advanced options / ▾ Hide advanced options** shows or hides everything below.
4. **Target datum:** *Auto (ETRS89 in Europe)*, *ETRS89 (258xx)* or *WGS84 (326xx/327xx)*.
5. **UTM zone:** *Auto – one zone for batch* (default), *Auto – per tile*, or *Force zone →*.
6. **Force:** zone number and N/S. Only active when **Force zone →** is chosen.
7. **Source CRS (if none in file):** an EPSG code (for example `EPSG:2271`), a preset, or a WKT/PROJ string. It's used for files with no CRS, or for all files when 8 is checked.
8. **Override file CRS**: ignores the CRS stored in the files and uses the Source CRS for all of them. **Not saved between sessions.** While it's on, a warning bar with **Turn off** shows under the file list.
9. **No vertical CRS → Z in XY unit (ft)**: if a file has no height system, its heights are assumed to use the X/Y unit. Keep it on for US feet data.
10. **Precision (m):** 0.01 (1 cm, default) or 0.001.
11. **Use PDAL if on PATH**: uses PDAL if it's installed. Otherwise the built-in engine runs, with the same results.
12. **PROJ network grids (online)**: downloads datum-shift grids for sub-meter datum changes.
13. **Next ▸** goes to Merge/Crop.

**2. Press ▶ Start.** The **Reproject** chip shows a turning circle (◒) while it runs, then ✔ with a count. Each file's status becomes *reprojected*.
![Run in progress with the Reproject chip done and the next step running](images/hillshade-running.png)
When the Reproject chip shows ✔ 1/1, the reprojected file is in `work/prep/utm/` and the next step has started.

### Run it again
**3. A second run skips tiles that are already done.** If a tile's reprojected file is already in `work/prep/utm/` (same name, and not older than your original file), the app reuses it instead of reprojecting again. The log says so:
![Log drawer with callout 1 on the line "…laz: already reprojected (…laz) – skipped"](images/reproject-skipped-log-annotated.png)
1. *NAME.laz: already reprojected (NAME.laz) – skipped*. The next line shows the step finishing in 0.0 s.

If you change the original file, its new date makes the app reproject it again. To force a fresh reprojection, delete `work/prep/utm/`.

## Options
| Label | What it does | Default |
|---|---|---|
| Reproject to UTM before processing | Turns the step on. | On |
| Target datum: | Datum of the UTM output. *Auto* gives ETRS89 (EPSG:258xx) in Europe and WGS84 (EPSG:326xx/327xx) elsewhere. | Auto (ETRS89 in Europe) |
| UTM zone: | *Auto – one zone for batch* keeps neighboring tiles in one CRS. If the tiles are too far apart to share a zone, the app switches to per tile and logs a warning. *Auto – per tile* and *Force zone →* are the other choices. | Auto – one zone for batch |
| Force: | Zone 1-60 and N/S for *Force zone →*. | Disabled (32 N) |
| Source CRS (if none in file): | CRS for files without one, or for all files with Override. | Empty |
| Override file CRS | Use the Source CRS instead of the file header. Not saved. | Off |
| No vertical CRS → Z in XY unit (ft) | Without a vertical CRS, heights use the X/Y unit. | On |
| Precision (m): | Coordinate resolution of the new files. | 0.01 |
| Use PDAL if on PATH | Uses PDAL when it's installed. | On (only used if PDAL is found) |
| PROJ network grids (online) | Downloads exact datum-shift grids from cdn.proj.org. Without them, offsets of up to about 1-2 m can remain. | Off |

## What the app reads from your files
The source CRS comes from the file header: OGC WKT VLRs, EPSG GeoTIFF keys, vertical CRS keys, and "user-defined" GeoTIFF projections (common in US ArcGIS/LP360 exports). X/Y in feet (ft or ftUS) become meters through the projection. Z is scaled by the vertical unit: US survey foot ×0.3048006096, international foot ×0.3048. A compound source such as `EPSG:6543+6360` (NC State Plane ftUS + NAVD88 ftUS) becomes UTM + NAVD88 in meters (for example `EPSG:32618 + EPSG:5703`).

Output: `work/prep/utm/<tile>.laz`, LAS 1.4, same point format and attributes, the new CRS as an OGC WKT VLR.

## Notes and tips
- **Measured results** with USGS tiles: King County WA (ftUS) Z median 18.54 ft → 5.65 m. NC Duplin County (ftUS) 112.96 ft → 34.43 m. Both are exactly ×3.28 ([processing log](US-State-Plane-Data#what-we-tested)).
- Heights are only converted for units, not between vertical datums (for example NAVD88 stays NAVD88).
- Before reprojecting, Start checks that each file's CRS fits its location. See [US State Plane data](US-State-Plane-Data#wrong-header-crs).

## See also
[File info and CRS](File-Info-and-CRS) · [US State Plane data](US-State-Plane-Data) · [Merge and crop](Merge-and-Crop)
