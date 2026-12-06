# DEM generation

LasGuide is a desktop app, free for non-commercial use. **Generate DEM** turns the LiDAR files you have ticked into one bare-earth height grid and one hillshade for the whole area. It does not change your orienteering map: contours, vegetation and cliffs still come from the [Map](Map-Generation) step.

For what a DEM is, and how this differs from the orienteering map built by pullauta, see [DEMs and pullauta](DEMs-and-pullauta).

## What it makes

On the **Raster DEM** tab (Expert mode), **Generate DEM** writes these files. **Generate DEM** and **Grid size (m)** sit at the top of the tab. This tab is a tools tab, not a run step: it has no **▶ Start**, and Next or Enter here never starts a map run. When the DEM is made, it is also added to the Raster DEM list (the same list as **Use my own DEM**). The same **Generate DEM** action is also the first CREATE tool on the [Analysis](Analysis-Suite#why-generate-dem-is-in-two-places) row.

| File | What it is |
| --- | --- |
| `dem/<name>_dtm.tif` | A GeoTIFF of bare-earth heights (a DTM). The heights are already georeferenced inside the file. If the LiDAR has a coordinate system, a matching `.prj` is written next to it. If you ticked one LiDAR file, `<name>` is that file’s name. If you ticked several, the file is called `dem/merged_dtm.tif`. |
| `hillshade/<name>_hillshade.png` | One shaded-relief picture for the same area, plus a world file (`.pgw`) and a `.prj` so it lines up in OCAD, OpenOrienteering Mapper or QGIS. |

If **Also make slope map** is on (Hillshade tab), a slope picture is written next to the hillshade as well (`<name>_slope.png`, with its own `.pgw` and `.prj`).

The cell size is the **Resolution** on the Hillshade tab: **1 m** by default (you can pick 0.5, 1, 2 or 3 m). Large areas **stay at that size**. The work is split into chunks, run using your **Processor cores** setting, then joined into the one grid and the one hillshade, so you do not get a coarser picture and the finished files have no tile seams. **Multidirectional (softer shadows)** is also read from the Hillshade tab (on by default).

This is not sent to pullauta.

## Where the files go

**If you have already made a map in this session,** the files go into the results you are looking at (`dem/` and `hillshade/` in that run folder).

**If you have not yet made a map in this session** (a fresh start or an opened project), the DEM goes into the newest results folder in the Output folder that already holds a map, not into the Output folder itself. Generate DEM never makes a new results folder.

```
<that results folder>/
  dem/<name>_dtm.tif
  dem/<name>_dtm.prj
  hillshade/<name>_hillshade.png
  hillshade/<name>_hillshade.pgw
  hillshade/<name>_hillshade.prj
```

After a normal map run, LasGuide tidies the dated folder in Output and keeps only the `.omap`, its templates and the map info. The other run files are **moved** (not deleted) to the app data folder:

- Windows: `%LOCALAPPDATA%\LasGuide\runs\<run folder name>\`
- macOS: `~/Library/Application Support/LasGuide/runs/<run folder name>/`
- Linux: `~/.local/share/LasGuide/runs/<run folder name>/`

So if you click Generate DEM after a map has finished and been tidied, the DEM and hillshade usually land in that `runs` folder, not next to the `.omap` you see in Output. That is easy to miss.

**How to find them.** When Generate DEM finishes, the status line names the two files and an **Open folder** link appears. That opens the folder that actually contains `dem/` and `hillshade/`. The log also prints the full path. You can also paste the `runs` path above into your file manager, or use **Open logs folder** and go up one folder, then into `runs`.

If **Keep working files** was ticked, the tidy does not run, and the DEM stays in the dated folder in Output, next to the `.omap`. If you start a new project (or clear the file list), Generate DEM again uses the newest results folder in Output that already holds a map, and still does not write into the Output folder itself.

![Generate DEM running: the button is gray and the status says Making the DEM and hillshade…](images/generate-dem-running.jpg)

![Generate DEM finished: the status names the two files, with the Open folder link](images/generate-dem-done.jpg)

## What the crop does

If you have drawn a crop, Generate DEM grids that crop, not the whole tile. Without a crop, the grid covers the extent of the LiDAR files you have ticked. If those files are still in feet, the cell size follows the file’s units.

## Expert DEM step

In Expert mode, an optional **DEM** step sits on the Run progress strip right after Hillshade (off by default). Click the chip, or tick **Make a DEM after each run (expert DEM step)** under Generate DEM. After the map is made, LasGuide makes the DEM and its hillshade from the same LiDAR into the output’s `dem` folder.

![Expert mode in 1.6.2](images/expert-dem-step-1-6-2.png)
*Expert mode in 1.6.2: **Generate DEM** is the first button on the CREATE row, and the optional DEM step shows as **Map terrain** on the Run progress strip, right after **Hillshade** (off by default). The CREATE tools are grey here because no LiDAR is loaded. Taken from LasGuide 1.6.2 on a Linux test machine.*

![The Raster DEM tab in 1.6.2](images/expert-dem-tab-1-6-2.png)
*The Raster DEM tab in 1.6.2: **Generate DEM** and **Grid size** (1.0 m) at the top with no Start button on this tab, the tick **Make a DEM after each run (expert DEM step)**, and **Use my own DEM (analysis)** below. **Generate DEM** is grey because no LiDAR is loaded. Taken from LasGuide 1.6.2 on a Linux test machine.*

## Reusing a DEM, or loading your own

Generate DEM always builds a new grid from the LiDAR files you have ticked. It does not reuse a DEM that is already on disk, and it overwrites the same file names if you run it again with the same files and the same destination.

To use a DEM you already have (a national elevation grid, or a `_dtm.tif` from an earlier Generate DEM), go to **Use my own DEM** on the same Raster DEM tab and click **Add DEM file…**. That list is only for making contours (when WhiteboxTools is set up). It is not saved in the project file (`.lgd`), and those files are never sent to pullauta.

When you later save a `.omap` / `.ocd`, LasGuide uses this **one** hillshade as the background only if the `dem/` and `hillshade/` pair sits in the same folder it is reading the run from. After a tidied map run, that is the `runs` folder above. It then copies the hillshade next to the `.omap`. You can also load the hillshade PNG yourself in OpenOrienteering Mapper or OCAD (it has a world file), or import the GeoTIFF into OCAD as a DEM, or open it in QGIS.

## Disk space, and deleting old DEMs

Unlike a map run, Generate DEM does not check free space first. The elevation grid is an uncompressed GeoTIFF: about 100 MB for 5 × 5 km at 1 m, and more for a larger area or a finer cell size, plus the hillshade picture. If the disk fills up, the job fails and a message says it could not generate the DEM; the log has the details. Free some space and try again.

LasGuide does not delete these files for you. They stay until you remove them:

- If they were written into the Output folder, you can delete that `dem/` folder, and the matching Generate DEM files in `hillshade/` (`*_dtm`’s companion `*_hillshade` and, if you made one, `*_slope`).
- After a tidied map run they usually sit under the `runs` folder paths above. You can delete a dated folder in `runs/` that you no longer need. That does not delete the `.omap` already saved in Output. Leave a run’s `runs` folder alone if you still want to **Retry OpenStreetMap** or save the `.omap` again from that run.

## What tools are needed

**Nothing extra for Generate DEM.** LasGuide already includes what it needs to build the height grid and the hillshade. It does not download or bundle GDAL, and it does not download or bundle WhiteboxTools.

**WhiteboxTools** is optional and MIT-licensed. It is used for contours from a raster DEM, and for the Expert **Advanced ▾** tools. Generate DEM and the CREATE **Slope** button do not need it. On the Raster DEM tab, **Download WhiteboxTools…** fetches WhiteboxTools (about 25 MB) from [whiteboxgeo.com](https://www.whiteboxgeo.com/download-whiteboxtools/) after LasGuide checks for an internet connection. Only the tool and its licence are kept. It is not part of the LasGuide installer. You can still use **Choose WhiteboxTools…** if you already have it. You do not need it to generate the DEM or to view the hillshade.

A progress window shows the download (for example "Downloading WhiteboxTools… 0.5 of 8.0 MB") and you can Cancel. The window stays responsive. On success, LasGuide says WhiteboxTools is ready, the Raster DEM status line shows the installed path, and **Make contours from DEM…** is enabled when a DEM is loaded. On failure, a plain error names the reason and offers **Retry**, **Open page** and **Cancel**.

![Download WhiteboxTools dialog: MIT licence, about 25 MB, from whiteboxgeo.com, with Download, Open page and Cancel](images/v152-wbt-download.png)
*The download dialog. The “Saved in” path in this shot is from the test capture.*

![Download WhiteboxTools progress window with a determinate bar and Cancel](images/v153-wbt-progress.png)
*Progress during a test capture (the download was paused, not a real 8 MB file).*

![WhiteboxTools download failed, with a plain error, Retry, Open page and Cancel](images/v153-wbt-error-retry.png)
*Error with Retry, from a test capture that mocked a failed secure connection.*

In LasGuide 1.5.5, **Generate DEM** uses the built-in engine only. There is no separate engine to install, and there is no PDAL choice on the Hillshade tab. An older settings file that still names another engine is read as the built-in one.

## How to use the results

1. **Look at the hillshade.** Open `*_hillshade.png` (use **Open folder** to get there). That is the picture of the ground.
2. **Make contours from the grid** (optional). On the same Raster DEM tab, under **Use my own DEM**, add the `.tif` with **Add DEM file…**. If WhiteboxTools is set up, **Make contours from DEM…** writes a shapefile next to the DEM, using the contour interval from the Map tab. Feet heights are converted to meters first. The DEM is never sent to pullauta.
3. **Use them as templates.** Load the hillshade PNG (it has a world file) in OpenOrienteering Mapper or OCAD as a georeferenced template. You can also import the GeoTIFF into OCAD as a DEM, or open it in QGIS.

To just *see* the result, you only need step 1. Loading the `.tif` into the Raster DEM tab is only for making contours from it.

## How this compares with PDAL, LAStools and OCAD

| | How the ground model is made |
| --- | --- |
| **LasGuide (built-in)** | Ground points (class 2). In each square at the chosen resolution (1 m by default) it keeps the lowest ground height, then fills empty squares from their neighbours. If a file has no ground class, it uses the lowest point in each square. It makes the ground model (DTM) only, plus a hillshade. Included with LasGuide; nothing extra to install. |
| **PDAL** | A separate free tool, not included with LasGuide, and not used by Generate DEM in 1.5.5. It also uses ground points, and by default takes a distance-weighted average (IDW) in each square, which is a bit smoother. |
| **LAStools** | `blast2dem` builds a triangle mesh (TIN) from ground points and turns that into a grid. `lasground` can reclassify ground. Full use is a paid license. |
| **OCAD** | The DEM Import Wizard makes a DTM and a DSM, and from them hill shading, slope, vegetation height, intensity, classification and feature maps. It is part of the paid OCAD program. |

LasGuide does not make a DSM. The map does not need one, because pullauta reads vegetation from the LiDAR points directly. Optional extra views are listed under [Later work](#later-work).

## Later work

Generate DEM, Hillshade and Contours are already in the [Analysis Suite](Analysis-Suite) in 1.5.5, and a DEM made after a map run is written into that run folder. These items are still later work, not promises:

- Intensity and classification maps, with a slider for the color ramp
- A vegetation-height view (top surface minus ground)
- A feature map that counts every LiDAR point in a height band you choose above the ground, so boulders, stone walls, fences and tree trunks show up as bumps

## Troubleshooting

**The button does nothing / stays gray.**  
**Generate DEM** stays gray until you have ticked at least one LiDAR file **and** chosen an Output folder, and until no other job is running. It will not run with an empty file list. If it is started with no files or no folder, a message says: “Add LiDAR files and choose a results folder first.”

**“(4 tiles merged)” in the status.**  
That is not the number of LiDAR files you added. For a large area (more than about 5 × 5 km at 1 m), LasGuide splits the work into chunks so it can keep the 1 m cell size, then joins those chunks into the one GeoTIFF and the one hillshade. “(4 tiles merged)” means four of those work chunks were joined. A few small files over a modest area will not show that line, even if you added four files. The name `merged_dtm.tif` is a different thing: that only means more than one LiDAR file was used.

**I can’t find the files.**  
Use the **Open folder** link under the status line after it finishes. After a map run they often sit in the app data `runs` folder, not next to the `.omap`. See [Where the files go](#where-the-files-go).

**The DEM is larger than my crop.**  
That’s expected. See [What the crop does](#what-the-crop-does).

**This didn’t change my map.**  
That’s expected. Generate DEM only writes the grid and the hillshade. Run the Map step for contours, vegetation and cliffs.

## See also

[DEMs and pullauta](DEMs-and-pullauta) · [Analysis Suite](Analysis-Suite#why-generate-dem-is-in-two-places) · [Hillshade](Hillshade) · [Map generation](Map-Generation) · [Project files and folders](Project-Files-and-Folders) · [Expert mode](Advanced-Mode)
