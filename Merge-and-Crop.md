# Merge and Crop

**Merge** joins all tiles into one file. **Crop** keeps only the points inside (or outside) your crop area, such as your competition area. The area can be a box or a polygon; how to draw it is on [Crop and Map Types](Crop-and-Map-Types).

> **Two kinds of merge.** The **Merge all tiles into one file** option (Advanced, off by default) joins the *LiDAR points* into one big `merged_<id>.laz` before mapping. You rarely need it. The *map* is always merged for you at the end of a run with two or more tiles, in `OUT/merged/`. → [How tiles become one map](Large-Areas#how-tiles-become-one-map)

For whether ticking Merge runs an extra unneeded step, how it relates to the 2×2 km Select tiles, and whether overlapping tiles can leave blank areas, see [What Merge does](Project-Files-and-Folders#what-merge-does).

## Where to find it
**Expert mode** → **Merge/Crop** tab. To draw the area on the map, use **Crop** in the map toolbar or click **Draw crop area on map…**. You can also click the **Merge** or **Crop** chip in **Run progress** to turn that step on or off. Some screenshots say *Clip* where the app says *Crop*.

## Steps

**1. Set up the Merge/Crop tab.**
![The Merge/Crop tab with all options shown, numbered 1-7](images/mergeclip-tab-annotated.png)
1. **Merge all tiles into one file**: writes `merged_<id>.laz`. The tiles must share one CRS, so keep Reproject on.
2. **Crop to extent (CRS after reprojection):** turns cropping on.
3. **Draw crop area on map…** opens the crop dialog (step 2).
4. **Fill from data** fills in the combined extent of the checked tiles.
5. The info line shows the extent and the CRS it's in (here `EPSG:32618`, UTM 18N).
6. **North / West / East / South**: the box edges, in the CRS *after* reprojection.
7. **Keep inside** (default) or **Keep outside**.

**2. Draw the crop area.**
![The crop dialog with callouts 1-8: CRS, size and area estimate, coordinates, keep inside, Full extent, Clear, OK, and the map with the drawn box](images/clip-dialog-annotated.png)
Drag a rectangle on the dialog's map.
1. The CRS the numbers are in.
2. Width × height in that CRS's unit (here *metre*, because Reproject is on), area in m² and km², an estimate of the points kept, and roughly how long the crop will take.
3. The same W/S/E/N fields as the tab (under **▸ Show advanced options**).
4. **Keep inside** / **Keep outside**.
5. **Full extent** resets to all tiles.
6. **Clear** removes the box.
7. **OK** (or Enter) writes the values to the Merge/Crop tab.
8. The map: your box is the red dashed rectangle.

### Crop units
The numbers are always in the CRS the crop runs in, and the size line names its unit. With **Reproject** on, that's UTM in meters. With Reproject off, it's the files' own CRS, so US data shows **US survey foot**:
![The crop dialog with Reproject off for a North Carolina tile, callouts 1-2: the CRS NAD83(2011) / North Carolina (ftUS), and Size 5,000 × 5,000 US survey foot](images/clip-dialog-ftus-annotated.png)
1. The CRS is the file's own: *EPSG:6543 + EPSG:6360 (NAD83(2011) / North Carolina (ftUS) + NAVD88 height (ftUS))*.
2. The size is **5,000 × 5,000 US survey foot**, and the area is still given in m² and km² (2.323 km²).

**3. Press ▶ Start.** The **Merge** and **Crop** chips run after Reproject.

## Options
| Label | What it does | Default |
|---|---|---|
| Merge all tiles into one file | Joins the (reprojected) tiles into `merged_<id>.laz`. | Off |
| Crop to extent (CRS after reprojection): | Keeps points inside/outside the box. | Off |
| Blank the map outside the crop area and the data | Blanks the map and cuts the DXF lines outside the crop shape and the data outline. | On |
| Draw crop area on map… | Opens the crop dialog. | – |
| Fill from data | Sets the box to the combined extent of the tiles. | – |
| North / West / East / South | Box edges in the CRS the crop runs in (meters after reprojection, otherwise the files' own unit). | Empty |
| Keep inside / Keep outside | Which side of the box to keep. | Keep inside |

## Notes and tips
- The merged or cropped file name includes a short ID of the inputs and the extent, so a new extent is processed again instead of reusing old output.
- In testing, two King County tiles were merged and cropped to 1 981 × 849 m (about 3.9 M of 9.0 M points kept) in 12 seconds.
- For big areas you usually *don't* want to merge. See [Large Areas](Large-Areas).

## See also
[Reproject to UTM](Reproject-to-UTM) · [Hillshade](Hillshade) · [Large Areas](Large-Areas)
