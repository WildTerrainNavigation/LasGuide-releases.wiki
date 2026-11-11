# File Info and CRS

A lasinfo-style view of each tile: point count, LAS version, extent, coordinate system (CRS), units, the suggested UTM zone, and whether it's ready for pullauta.

## Where to find it
The **Info / CRS…** button next to the file list, in both modes. You can also right-click a file and choose **Info / CRS…**. It's also the **Info** chip in Expert mode. If a file has no coordinate system, right-click it and choose **Choose location…**, or use **Choose location…** on the Reproject tab.

## Steps

**1. Open Info / CRS… with your tiles checked.**
![File info window for a North Carolina tile with callouts 1-8: the table, details, summary and the five buttons](images/info-crs-nc-annotated.png)
The window opens at a size that fits most screens. Drag its edges to make it bigger or smaller. Its title says how many files are selected.
1. **Table:** one row per file, with **File**, **Points**, **CRS**, **XY unit**, **Z→m** (height factor to meters), **Target UTM**, and **pullauta-ready**. The columns use short values (for example *US ft*, *No (feet)*) and size themselves to fit. If the table is wider than the window, scroll sideways with the bar under it.
2. **Details** for the selected file: size, LAS version, point format, scale/offset, min/max, CRS and *where it came from* (here "GeoTIFF keys (EPSG + vertical)"), units, area, center lat/lon, suggested UTM zone, and the WKT.
3. **Summary** of all located tiles and a one-zone suggestion (here UTM 18N = EPSG:32618).
4. **Show center in OpenStreetMap** opens the tile center in your browser.
5. **Count point classes** makes a quick pass over the points and lists class counts, including whether ground (class 2) exists.
6. **Check alignment on map** makes a quick hillshade and lays it over the basemap with the tile outlines, so you can see whether the files sit in the right place.
7. **Use extent for crop** (Advanced) copies the extent to the crop fields on the Merge/Crop tab.
8. **Draw crop area on map…** (Advanced) opens the crop dialog.

**2. Read the pullauta-ready column.** The table shows a short value. The **pullauta-ready:** line in the details says the same in full.

| Table | Details line (*pullauta-ready: …*) | Meaning |
|---|---|---|
| Yes | yes (UTM, meters) – UTM zone N, meters | Ready as it is. |
| No | yes (meters, not UTM) – projected in meters but not UTM (…) | Metric grid such as Montana State Plane (m) or ETRS-TM35FIN. pullauta works with it, even though the table says *No*. |
| No (feet) | no – feet/degrees, reproject first – units are US survey foot, not meters | Feet or lat/lon. Simple reprojects it for you. In Advanced, keep Reproject on. |
| No (?) | unknown – no CRS – … | Set a **Source CRS** on the Reproject tab. |
| No (CRS?) | not until the CRS is fixed – see the CRS check above | The header CRS doesn't fit where the points are. See step 3. |

**3. Spot a wrong header.**
![Info / CRS for a Pennsylvania tile whose header says meters: warning in the CRS column, a CRS CHECK line suggesting EPSG:2271, and a summary warning](images/info-crs-pa-wrong-header-annotated.png)
1. The CRS cell starts with **⚠**. Scroll the table to the right to see *No (CRS?)* under pullauta-ready.
2. The details include a **⚠ CRS CHECK** line. Here the tile center lands at lat 41.15, lon −61.63 (the Atlantic), outside the area where *NAD83 / Pennsylvania North* is used, and it suggests **EPSG:2271 (NAD83 / Pennsylvania North (ftUS))** with *Override file CRS*.
3. The summary says how many files are placed outside their CRS's area.

## Notes and tips
- On high-resolution screens (for example 150 % scaling on Windows), the rows are tall enough for the text, so nothing is cut off.
- File info reads the file headers in the background, so the window doesn't freeze on big files or network folders.
- The CRS source is shown in brackets: *WKT VLR (LASF_Projection)*, *GeoTIFF keys (EPSG)*, *GeoTIFF keys (EPSG + vertical)*, or *user (override)*.
- If the details say *[user (override)]*, **Override file CRS** is on. Check that's what you want. A warning bar with **Turn off** also shows under the file list.

## See also
[US State Plane data](US-State-Plane-Data) · [Reproject to UTM](Reproject-to-UTM) · [Glossary](Glossary)
