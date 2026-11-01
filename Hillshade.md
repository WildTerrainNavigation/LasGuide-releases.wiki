# Hillshade

Makes a shaded relief image from the ground points, with a world file, for use as a georeferenced template in OCAD or OpenOrienteering Mapper.

## Where to find it
**Advanced** mode → **Hillshade** tab, or the **Hillshade** chip.

## Steps

**1. Turn on the hillshade.**
![Hillshade tab with callouts 1-5: Make hillshade, output note, Resolution, Multidirectional, Start](images/hillshade-tab-annotated.png)
1. **Make hillshade (ground DEM → PNG + world file)**: turns the step on.
2. The output note shows where the files go: `<output>/hillshade/<tile>_hillshade.png` + `.pgw` + `.prj`.
3. **Resolution (m):** cell size: 0.5, 1.0 (default), 2.0 or 3.0. When Reproject is off, the label changes to *Resolution (file units – feet for US ft data):*.
4. **Multidirectional (softer shadows)**: on by default. Off gives the classic single light from the northwest.
5. **▶ Start** (Hillshade is the last tab, so Next becomes Start).

**2. Watch the Hillshade chip.**
![Hillshade step running: the chip shows a turning circle and the status bar names the tile](images/hillshade-running.png)
The chip shows a turning circle (◒) while it runs, and **Cancel** stops it within about a second, even during the gap-filling phase.

**3. Open the result.** The PNG is in the `hillshade` folder of your output folder.
![Hillshade of a Pennsylvania tile after setting the correct CRS (EPSG:2271)](images/out-pa-override-2271-hillshade.png)
*A Pennsylvania tile, reprojected with the correct CRS (EPSG:2271, ftUS). Valleys and ridges are sharp, at 1 m cells.*

## Options
| Label | What it does | Default |
|---|---|---|
| Make hillshade (ground DEM → PNG + world file) | Turns the step on. | Off |
| Resolution (m): | DEM cell size. Very large areas are coarsened automatically (the log says "area too large for 1.0 m – using X m"). | 1.0 |
| Multidirectional (softer shadows) | Blends light from 225°, 270°, 315° and 360°. Off: classic 315° from 45° up. | On |

## How it works
Ground points (class 2) are gridded into a DEM. If a file has no ground class, the lowest point per cell is used and the log warns. Holes are filled, then the shading is drawn.

## Notes and tips
- **Water:** lakes and lagoons usually have no ground returns. They come out flat in the hillshade.
  ![Hillshade over Flathead Lake near Wild Horse Island, Montana: the lake is a flat area](images/out-montana-lake-hillshade.png)
  *Wild Horse Island, Montana: Flathead Lake has almost no returns and is shown flat.*
- The grid holds at most 25 million cells (about 5 × 5 km at 1 m). Bigger areas are coarsened. Process them tile by tile ([Large Areas](Large-Areas)).
- A wrong header CRS makes a far too large, badly stretched hillshade: see [US State Plane data](US-State-Plane-Data).

## See also
[Map Generation](Map-Generation) · [Merge and Crop](Merge-and-Crop) · [Large Areas](Large-Areas)
