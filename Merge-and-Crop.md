# Merge and crop

**Crop** keeps only the points inside (or outside) your crop area, such as your competition area. The area can be a box or a polygon; how to draw it is on [Crop and map types](Crop-and-Map-Types).

## What Merge does

Two different steps both use the word **Merge**. They are easy to mix up.

**1. The run-progress step, “Merging the tiles”** (automatic). After the map engine has made a map for each tile, including the 2 km auto-tiles, LasGuide stitches those finished pictures and DXF lines into one map. It writes `merged_map.png`, the matching vegetation picture and the merged DXFs into a `merged/` folder inside the project folder. It does **not** join your original `.las` / `.laz` files. It runs on its own whenever two or more tiles were mapped, in Simple and Expert mode, whether or not the checkbox below is ticked. It is skipped if only one tile was mapped, or if you cancel (the separate tile maps are kept).

**2. The Expert checkbox, “Merge all tiles into one file”** (optional, off by default, Merge/Crop tab). This is a different, earlier step. It joins the source LiDAR files into one `.laz` file before mapping (`work/prep/merged/`). It is meant for a small area, so the engine can map the tiles as one piece. It is not used in Simple mode.

The 2 km auto-tiling is separate again: if a file is wider or taller than about 2.5 km, LasGuide splits it into about 2 km blocks, maps each block, then always does step 1 to join the finished maps. So the progress-bar Merge is for those auto-tiles (and any other multi-tile run). It is not a merge of “unloaded” or leftover source files.

If you tick the Expert checkbox on a **large** area (about 2.5 km or more on a side), work happens twice, and the first pass is mostly wasted: the source files are joined into one `.laz`, then auto-tiling splits that file back into 2 km blocks, then step 1 still joins the tile maps at the end. On a **small** area (under about 2.5 km) the checkbox only does the source-file join, and step 1 is skipped because there is only one map.

### Do missing-data areas go blank?

No. Joining overlapping tiles does not punch holes in the overlap. In the overlap, both tiles' points are kept, so you get more data, not less.

Where LiDAR is actually missing (a gap between tiles, or an empty corner of the combined rectangle), neither kind of Merge fills the hole, and the Expert checkbox can make that hole more awkward:

- Pullauta builds a ground model over the whole bounding box of the file it is mapping. Across a no-data gap it may **invent contours** rather than leave the area blank. LasGuide only blanks the map to the crop shape and the data outline when **Crop** is on and **Blank the map outside the crop area and the data** is ticked (that box is on by default for cropped runs). The Merge checkbox alone does not turn that mask on.
- If a gap or an irregular shape (for example an L of tiles) leaves a whole edge of the ground model empty, pullauta can stop with "part of the ground model is empty".
- So on a messy footprint, ticking Merge can hurt: made-up contours in the gaps, or a failed run — not useful blank patches.

With Merge off (the usual path, including Simple mode):

- The 2 km auto-tiles do not overlap in the files (each point is in exactly one block). Pullauta reads the neighbouring block as an edge buffer, so the joins should match, not show a blank strip. A leftover 0.5–3 m contour gap at the tile edge is closed later when the `.omap` is saved.
- The automatic "Merging the tiles" step only stitches the finished pictures. It does not fill missing LiDAR.
- A real hole in the data can still get invented terrain unless Crop and the blank-to-data option are on (water detection can also treat a void as water).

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
- For tiling a large job, see [Large areas](Large-Areas).

- A **Crop** box that does not overlap the data ends the run with "The crop box doesn't overlap the data, so no points were kept…". Before 1.6.4 the run raised an error and never ended.
- The "All tiles already have a map. Re-process them?" question comes first, before any pre-processing or cropping. **Cancel** leaves everything as it was.

## See also
[Reproject to UTM](Reproject-to-UTM) · [Hillshade](Hillshade) · [Large areas](Large-Areas)
