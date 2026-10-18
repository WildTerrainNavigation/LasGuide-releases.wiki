# Merge and Clip

**Merge** joins all tiles into one file. **Clip** keeps only the points inside (or outside) a rectangle, such as your competition area.

## Where to find it
**Advanced** mode → **Merge/Clip** tab. To draw the box on the map, use **Draw clip** in the map toolbar, right-drag on the map, or click **Draw clip area on map…**.

## Steps

**1. Set up the Merge/Clip tab.**
![Merge/Clip tab with all options shown, numbered 1-7](images/mergeclip-tab-annotated.png)
1. **Merge all tiles into one file**: writes `merged_<id>.laz`. The tiles must share one CRS, so keep Reproject on.
2. **Clip to extent (CRS after reprojection):** turns clipping on.
3. **Draw clip area on map…** opens the clip dialog (step 2).
4. **Fill from data** fills in the combined extent of the ticked tiles.
5. The info line shows the extent and the CRS it's in (here `EPSG:32618`, UTM 18N).
6. **North / West / East / South**: the box edges, in the CRS *after* reprojection.
7. **Keep inside** (default) or **Keep outside**.

**2. Draw the clip area.**
![Clip dialog with callouts 1-8: CRS, size and area estimate, coordinates, keep inside, Full extent, Clear, OK, and the map with the drawn box](images/clip-dialog-annotated.png)
Drag a rectangle on the dialog's map.
1. The CRS the numbers are in.
2. Width × height, area in m² and km², and an estimate of the points kept.
3. The same W/S/E/N fields as the tab (under **▸ Show advanced options**).
4. **Keep inside** / **Keep outside**.
5. **Full extent** resets to all tiles.
6. **Clear** removes the box.
7. **OK** (or Enter) writes the values to the Clip tab.
8. The map: your box is the red dashed rectangle.

**3. Press ▶ Start.** The **Merge** and **Clip** chips run after Reproject.

## Options
| Label | What it does | Default |
|---|---|---|
| Merge all tiles into one file | Joins the (reprojected) tiles into `merged_<id>.laz`. | Off |
| Clip to extent (CRS after reprojection): | Keeps points inside/outside the box. | Off |
| Draw clip area on map… | Opens the clip dialog. | – |
| Fill from data | Sets the box to the combined extent of the tiles. | – |
| North / West / East / South | Box edges in meters, in the output CRS. | Empty |
| Keep inside / Keep outside | Which side of the box to keep. | Keep inside |

## Notes and tips
- The merged or clipped file name includes a short ID of the inputs and the extent, so a new extent is processed again instead of reusing old output.
- In testing, two King County tiles were merged and clipped to 1 981 × 849 m (about 3.9 M of 9.0 M points kept) in 12 seconds.
- For big areas you usually *don't* want to merge. See [Large Areas](Large-Areas).

## See also
[Reproject to UTM](Reproject-to-UTM) · [Hillshade](Hillshade) · [Large Areas](Large-Areas)
