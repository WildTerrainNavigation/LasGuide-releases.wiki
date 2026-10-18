# File Info and CRS

A lasinfo-style view of each tile: point count, LAS version, extent, coordinate system (CRS), units, the suggested UTM zone, and whether it's ready for pullauta.

## Where to find it
**Info / CRS…** next to the file list, in both modes. It's also the **Info** chip in Advanced mode.

## Steps

**1. Open Info / CRS… with your tiles ticked.**
![Info / CRS window for a North Carolina tile with callouts 1-8](images/info-crs-nc-annotated.png)
1. **Table:** one row per file, with **File**, **Points**, **CRS**, **XY unit**, **Z → m** (height factor to meters), **Target UTM**, and **pullauta-ready**.
2. **Details** for the selected file: size, LAS version, point format, scale/offset, min/max, CRS and *where it came from* (here "GeoTIFF keys (EPSG + vertical)"), units, area, center lat/lon, suggested UTM zone, and the WKT.
3. **Summary** of all located tiles and a one-zone suggestion (here UTM 18N = EPSG:32618).
4. **Show centre in OpenStreetMap** opens the tile center in your browser.
5. **Count point classes** makes a quick pass over the points and lists class counts, including whether ground (class 2) exists.
6. **Check alignment on web map** opens a Leaflet page with source and UTM footprints, hillshades and maps over OSM or satellite.
7. **Use extent for clip** (Advanced) copies the extent to the Clip fields.
8. **Draw clip area on map…** (Advanced) opens the clip dialog.

**2. Read the pullauta-ready column.**
| Value | Meaning |
|---|---|
| yes (UTM, metres) | Ready as it is. |
| OK (metres, not UTM) | Metric grid such as State Plane (m) or ETRS-TM35FIN. pullauta works with it. |
| no – feet/degrees, reproject first | Feet or lat/lon. Simple reprojects it for you. In Advanced, keep Reproject on. |
| unknown – no CRS | Set a **Source CRS** on the Reproject tab. |
| ⚠ CRS looks wrong – see below | The header CRS doesn't fit where the points are. See step 3. |

**3. Spot a wrong header.**
![Info / CRS for a Pennsylvania tile whose header says meters: warning in the CRS column, a CRS CHECK line suggesting EPSG:2271, and a summary warning](images/info-crs-pa-wrong-header-annotated.png)
1. The CRS cell starts with **⚠**, and pullauta-ready says *⚠ CRS looks wrong – see below*.
2. The details include a **⚠ CRS CHECK** line. Here the tile center lands at lat 41.15, lon −61.63 (the Atlantic), outside the area where *NAD83 / Pennsylvania North* is used, and it suggests **EPSG:2271 (NAD83 / Pennsylvania North (ftUS))** with *Override file CRS*.
3. The summary says how many files are placed outside their CRS's area.

## Notes and tips
- The CRS source is shown in brackets: *WKT VLR (LASF_Projection)*, *GeoTIFF keys (EPSG)*, *GeoTIFF keys (EPSG + vertical)*, or *user (override)*.
- If the details say *[user (override)]*, **Override file CRS** is on. Check that's what you want. A warning bar with **Turn off** also shows under the file list.

## See also
[US State Plane data](US-State-Plane-Data) · [Reproject to UTM](Reproject-to-UTM) · [Glossary](Glossary)
