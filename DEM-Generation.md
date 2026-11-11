# DEM generation

LasGuide is a desktop app, free for non-commercial use. **Generate DEM** turns the LiDAR files you have ticked into one bare-earth height grid and one hillshade for the whole area. It does not change your orienteering map: contours, vegetation and cliffs still come from the [Map](Map-Generation) step.

For what a DEM is, and how this differs from Karttapullautin, see [DEMs and Karttapullautin](DEMs-and-Karttapullautin).

## What it makes

On the **Raster DEM** tab (Expert mode), **Generate DEM** writes two main files into the folder you set as **Output:**

| File | What it is |
| --- | --- |
| `dem/<name>_dtm.tif` | A GeoTIFF of bare-earth heights (a DTM). If you ticked one LiDAR file, `<name>` is that file’s name. If you ticked several, the file is called `dem/merged_dtm.tif`. |
| `hillshade/<name>_hillshade.png` | One shaded-relief picture for the same area, plus a world file (`.pgw`) and a `.prj` so it lines up in OCAD, OpenOrienteering Mapper or QGIS. |

If **Also make slope map** is on (Hillshade tab), a slope picture is written next to the hillshade as well.

The cell size is the **Resolution** on the Hillshade tab: **1 m** by default (you can pick 0.5, 1, 2 or 3 m). Large areas **stay at that size**. The work is split into chunks, run using your **Processor cores** setting, then joined into the one grid and the one hillshade, so you do not get a coarser picture and the finished files have no tile seams.

This is not sent to Karttapullautin.

## Where the files go

The files go into the **Output:** folder itself:

```
<your Output folder>/
  dem/<name>_dtm.tif
  hillshade/<name>_hillshade.png
  hillshade/<name>_hillshade.pgw
  hillshade/<name>_hillshade.prj
```

They are **not** written into the dated run folder that a map run creates (for example `LasGuide 2026-11-11 0845`). So if **Output:** is your Downloads folder, you will find `Downloads/dem/` and `Downloads/hillshade/` — not a folder inside that day’s map run.

After it finishes, the status line names the two files, and an **Open folder** link appears. That opens the Output folder in your file manager, so you can open the hillshade or copy the files from there.

![Generate DEM running: the button is gray and the status says Making the DEM and hillshade…](images/generate-dem-running.jpg)

![Generate DEM finished: the status names the two files, with the Open folder link](images/generate-dem-done.jpg)

If you later save a `.omap` / `.ocd` from a map run, LasGuide will use this **one** hillshade as the background only when that `dem/` and `hillshade/` pair sits in the **same** folder as the map run. Today that means the dated run folder, not the parent Output folder. A later change will save the DEM into the project folder (see [Coming next](#coming-next)).

## What tools are needed

**Nothing extra for Generate DEM.** LasGuide already includes what it needs to build the height grid and the hillshade. It does not download or bundle GDAL, and it does not download or bundle WhiteboxTools.

**WhiteboxTools** is optional, MIT-licensed, and only used if you want contours from a raster DEM. You download it yourself from [whiteboxgeo.com](https://www.whiteboxgeo.com/download-whiteboxtools/), then use **Choose WhiteboxTools…** on the Raster DEM tab (or **Open download page…**) to point LasGuide at the `whitebox_tools` program. It is not part of the LasGuide installer. You do not need it to generate the DEM or to view the hillshade.

**PDAL** is also optional, and also not included. In Expert mode, the Hillshade tab has a **DEM engine** choice. The built-in engine is the default and is always available. If PDAL is installed on your computer you can pick it; if it is missing, the choice is grayed out and LasGuide keeps using the built-in engine.

## How to use the results

1. **Look at the hillshade.** Open `*_hillshade.png` (use **Open folder** to get there). That is the picture of the ground.
2. **Make contours from the grid** (optional). On the same Raster DEM tab, under **Use my own DEM**, add the `.tif` with **Add DEM file…**. If WhiteboxTools is set up, **Make contours from DEM…** writes a shapefile next to the DEM, using the contour interval from the Map tab. Feet heights are converted to meters first. The DEM is never sent to Karttapullautin.
3. **Use them as templates.** Load the hillshade PNG (it has a world file) in OpenOrienteering Mapper or OCAD as a georeferenced template. You can also import the GeoTIFF into OCAD as a DEM, or open it in QGIS.

To just *see* the result, you only need step 1. Loading the `.tif` into the Raster DEM tab is only for making contours from it.

## How this compares with PDAL, LAStools and OCAD

| | How the ground model is made |
| --- | --- |
| **LasGuide (built-in)** | Ground points (class 2). In each square at the chosen resolution (1 m by default) it keeps the lowest ground height, then fills empty squares from their neighbours. If a file has no ground class, it uses the lowest point in each square. It makes the ground model (DTM) only, plus a hillshade. Free, and nothing extra to install. |
| **PDAL** | Free and optional, not included with LasGuide. If it is installed, the Expert mode Hillshade tab **DEM engine** can use it. It also uses ground points, and by default takes a distance-weighted average (IDW) in each square, which is a bit smoother. It is slower to set up. |
| **LAStools** | `blast2dem` builds a triangle mesh (TIN) from ground points and turns that into a grid. `lasground` can reclassify ground. Full use is a paid license. |
| **OCAD** | The DEM Import Wizard makes a DTM and a DSM, and from them hill shading, slope, vegetation height, intensity, classification and feature maps. It is part of the paid OCAD program. |

LasGuide does not make a DSM. The map does not need one, because Karttapullautin reads vegetation from the LiDAR points directly. Optional extra views are on the [Coming next](#coming-next) list.

## Coming next

These are planned, and are not in the app yet:

- The DEM saved into the project folder, so it lives with the map instead of in the Output folder
- The hillshade shown on the map, with a one-click **Make contours from this** button
- Intensity and classification maps, with a slider for the color ramp
- A vegetation-height view (top surface minus ground)
- A feature map that counts every LiDAR point in a height band you choose above the ground, so boulders, stone walls, fences and tree trunks show up as bumps

## Troubleshooting

**The button does nothing / stays gray.**  
**Generate DEM** stays gray until you have ticked at least one LiDAR file **and** chosen an Output folder, and until no other job is running. It will not run with an empty file list. If it is started with no files or no folder, a message says: “Add LiDAR files and choose a results folder first.”

**“(4 tiles merged)” in the status.**  
That is not the number of LiDAR files you added. For a large area (more than about 5 × 5 km at 1 m), LasGuide splits the work into chunks so it can keep the 1 m cell size, then joins those chunks into the one GeoTIFF and the one hillshade. “(4 tiles merged)” means four of those work chunks were joined. A few small files over a modest area will not show that line, even if you added four files. The name `merged_dtm.tif` is a different thing: that only means more than one LiDAR file was used.

**Disk space.**  
Unlike a map run, Generate DEM does not check free space first. The elevation grid is an uncompressed GeoTIFF: about 100 MB for 5 × 5 km at 1 m, and more for a larger area, plus the hillshade picture. If the disk fills up, the job fails and a message says it could not generate the DEM; the log has the details. Free some space and try again.

**The DEM doesn’t match a crop or a reprojected copy.**  
Generate DEM reads the LiDAR files you have ticked, as they are — not a crop, and not a reprojected copy from a map run. If those files are still in feet, the “1 m” cell size follows the file’s units.

**This didn’t change my map.**  
That’s expected. Generate DEM only writes the grid and the hillshade. Run the Map step for contours, vegetation and cliffs.

## See also

[DEMs and Karttapullautin](DEMs-and-Karttapullautin) · [Hillshade](Hillshade) · [Map generation](Map-Generation) · [Project files and folders](Project-Files-and-Folders) · [Expert mode](Advanced-Mode)
