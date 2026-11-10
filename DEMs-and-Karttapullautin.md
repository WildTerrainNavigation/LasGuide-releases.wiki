# DEMs and Karttapullautin

LasGuide is a free desktop app. For a normal orienteering base map it runs [Karttapullautin](https://github.com/karttapullautin/karttapullautin) (`pullauta`) on your LiDAR points, which gives you contours, vegetation, cliffs and a map image together. It can also work from a **DEM**: a grid of heights, used today for hillshade and (on Windows 1.4.6 and 1.4.7) for slope and optional DEM contours.

This page explains what a DEM is, how Karttapullautin builds contours and vegetation from the raw points, how that differs from a DEM-based workflow, and the pros and cons of each. Items that are **planned** and not in the current public release are marked as such. Windows is on **1.4.7**; Mac and Linux downloads are on **1.4.5**. See [Version History](Version-History).

Both paths work **offline**, from files already on your computer.

## What a DEM, a DTM, a DSM and a CHM are

A **DEM** (digital elevation model) is a regular grid of heights: one number in every cell, like a checkerboard laid over the ground. A typical orienteering cell size is about 1 m. [1][2]

People use “DEM” in two ways, which is why the other three letters matter:

| Term | What the grid records |
| --- | --- |
| **DTM** (digital terrain model) | The **bare earth**: soil and rock only, with trees and buildings taken off. Most national “DEM” downloads are this. [1] |
| **DSM** (digital surface model) | The **first surface** the laser (or radar) hit: treetops, roofs, or bare ground in the open. [2] |
| **CHM** (canopy height model) | **DSM minus DTM**: how tall that surface is above the ground. [2] |
| **DEM** (general term) | Any of the above. In USGS products, “DEM” usually means the bare-earth grid, so it is a DTM. [1] |

A LiDAR **point cloud** is different. It is not a grid. It is millions of individual returns: ground, leaves, branches, roofs. Intermediate returns between the treetop and the ground are what tell you about undergrowth. A DTM and a DSM throw those mid-height hits away. [7]

![Cross-section of a hillside: a teal DSM line follows treetops and a shed roof, a brown DTM line follows the bare ground, and the gap between them is the canopy-height model](images/dsm-dtm-chm.png)

A CHM is useful if you want to know how tall the forest is. It is **not** the same as orienteering greens. A 20 m pine stand with clean trunks can be white forest; a 2 m thicket can be fight. Height alone cannot tell those apart. The greens depend on how *dense* the vegetation is in the first few metres, which you get from the point cloud, not from a CHM. [4][5][6][7] See [Vegetation analysis](Vegetation-analysis) for how LasGuide plans to classify those greens in 1.4.9.

## How Karttapullautin works

Karttapullautin is a free program that turns a LAS, LAZ or XYZ point cloud into an orienteering base map: two 600 dpi PNG images (one with depressions marked, one without), vegetation rasters, and DXF vectors for contours, form lines, knolls and cliffs, ready to finish in OCAD or OpenOrienteering Mapper. [3]

![Two pipelines: Karttapullautin goes from a point cloud to vegetation, contours and cliffs, and map files; a DEM path goes from a point cloud or a national DEM to a ground grid, then to contours, hillshade and slope](images/dem-pipelines.png)

In outline, this is what it does.

**1. Read the points.** You give it a LiDAR file. LasGuide prepares the tiles and then runs `pullauta` for you, so you do not need the command line. [3]

**2. Build a ground model.** Ground returns become a height model of the bare earth. If a file has no ground class, LasGuide marks ground itself before Karttapullautin runs, and says so in the log.

**3. Find knolls, then draw contours.** Karttapullautin looks for small, distinct knolls. It then smooths the ground model (more in flat areas, less on steep slopes), adjusts those knolls so a contour will catch them, traces the contour lines at your interval, and smooths and simplifies the lines. You set the interval (LasGuide’s forest map types use 5 m; sprint uses 2.5 m), the smoothing, how “curvy” the lines are, and how picky knoll detection is. Form lines — dashed extra contours in gentler terrain — can be added between the main lines. Depressions can be marked, and one of the two PNG maps draws them in a distinct colour so you can tell a pit from a knoll. [3][4]

**4. Pick cliffs from steep slopes.** It looks for places where the ground drops sharply, measured as vertical drop over one metre of horizontal distance. There are two sizes: a smaller, passable cliff and a larger, impassable one. In ground that is already steep it draws fewer cliffs, so a hillside does not go solid black. You can re-run only the cliff step if the result looks too busy or too sparse. [3][4]

**5. Estimate vegetation from mid-height density.** This is the part a DEM cannot do. Karttapullautin counts laser hits in height bands above the ground and compares that count with hits that reached near the ground (by default, below about 0.9 m). A higher ratio means a darker green. The default settings put almost all of their weight between about 1 and 2.65 m — the layer that gets in a runner’s way — with only a little above that, and a special case for short, dense thickets. Yellow open land is where almost all the hits are very low. A separate threshold draws undergrowth stripes (the 407 / 409 style). Overlapping flight lines, which have two or three times the usual point density, can be balanced so they do not come out as fake green stripes. If the greens look wrong you can re-run only the vegetation step and then re-render the map. [4][5]

There is no universal table that turns a point ratio into “60 % of normal running speed.” You are expected to tune the shades against a forest you know. A study that compared Karttapullautin greens with a field-checked map found that even after local tuning, exact class agreement stayed modest, and settings did not transfer cleanly from one forest to another. [8] A field check remains essential.

**6. Write the map.** The PNG maps, the vegetation and undergrowth images, and the DXF vectors land in the output folder (in LasGuide, also inside the automatic `.omap`). [3]

## How a DEM-based workflow differs

A DEM workflow starts from a height grid, not from every laser return.

Typical products from a **DTM** (bare-earth grid):

- **Contours**, traced from the grid at any interval you like
- **Hillshade**, a shaded relief image, as if the ground were lit by the sun
- **Slope**, a picture of how steep the ground is, which can hint at cliffs
- **Elevation** at a point, or a height profile along a line — a simple lookup in the grid

From a **DSM** as well as a DTM you can also make a **CHM**, which shows canopy and building height, as in the diagram above. [2]

What you do **not** get from a DTM alone is vegetation that a runner would recognise. The mid-height returns are gone. A CHM tells you height, not density, so it is a poor stand-in for 406, 408 and 410. [6][7]

You can also start without a point cloud at all. Many countries publish a national DTM (and sometimes a DSM) as a downloadable grid. That is smaller than a LAS file, often already tiled, and enough for contours, hillshade and slope. It is not enough for Karttapullautin, which needs the points.

### What LasGuide does today, and what is planned

**In the current public release**

- The usual map — contours, vegetation, cliffs, PNG and DXF — still comes from **Karttapullautin**. That is the main path. See [Map Generation](Map-Generation).
- A **built-in ground DEM** is made from class-2 points (or the lowest point per cell, if there is no ground class) and used for **hillshade**. See [Hillshade](Hillshade).
- On **Windows 1.4.6 and 1.4.7**, an optional **slope** map can be made next to the hillshade, and **contours can be written from a GeoTIFF DEM** when WhiteboxTools is set up. The Raster DEM tab keeps those elevation-grid files separate from your LiDAR. Mac and Linux public builds are still on **1.4.5**, which has the Raster DEM tab but not the later DEM-contour and slope tools.

**Planned — not in the current public release**

- **1.4.8:** a faster, multi-core built-in DEM, and an optional **PDAL** engine if PDAL is installed on your computer. You will not need PDAL; the built-in engine remains the default.
- A later **in-app DEM plugin**, for richer DEM products (the Raster DEM tab already has a “Generate DEM (later plugin)” placeholder).
- **1.4.9:** [vegetation analysis](Vegetation-analysis) for the three runner-blocking greens, from point density between 0.3 and 3 m, with sliders you can tune. This uses the point cloud, not a DEM alone.
- **Lighter DEM analysis on the Android app** — elevation at your position, slope, and a height profile. This is an idea, not in the [current preview](Android-companion).

## Pros and cons

| | Karttapullautin, from the point cloud | DEM-based |
| --- | --- | --- |
| **Detail** | Uses every return, so small knolls, mid-height vegetation and sharp drops can be kept and then generalised for an orienteering map. | Limited by the cell size (often 1 m). Small features can be lost or rounded off. |
| **Speed** | Slower. It reads the whole point cloud and builds vegetation and cliffs as well as contours. | Faster once you have a grid. Hillshade, slope and simple contours are cheap. (A faster built-in DEM path is planned for 1.4.8.) |
| **File size** | LAS and LAZ files are large — often hundreds of megabytes or more per tile. | A DEM of a few kilometres at 1 m is a small raster, typically a few megabytes. |
| **Tweakability** | Many settings: green shades, height zones, cliffs, smoothing, curviness, knolls, form lines. You can re-run vegetation or cliffs on their own. | Fewer orienteering-specific knobs. You mainly choose interval, smoothing and (for hillshade) the light. |
| **What you need** | The point cloud. A DTM plus a DSM is not a substitute, because the mid-height returns are missing. [7] | Works with a downloaded national DEM even when the LAS is unpublished or too large to keep. |
| **Vegetation** | Strong: greens, yellow and undergrowth come from mid-height density. Still needs local tuning and a field check. [4][5][8] | A DTM alone gives none. A CHM shows height, not runnability. Best vegetation still needs the points. |
| **On a phone** | Point clouds are too heavy for a phone to process. | A DEM is small enough for elevation, slope and a height profile on the phone. That is **planned**, not in the current Android preview. |

For a normal orienteering base map, start with Karttapullautin in LasGuide. Add a DEM when you want a hillshade or slope under the map, when you only have a national elevation grid, or when you want a light file for later use on a phone.

## Lighter analysis on the Android app

**Planned — not in the current preview.**

A DEM is a small grid, so a phone can use it without processing raw LiDAR. The ideas under consideration are:

- **Elevation at your position** — look up the cell under your GPS point
- **Slope** under your feet, from the neighbouring cells
- **A height profile** along a line you draw, or along a recorded track

These would all work offline, from a DEM you copy onto the phone next to the map. They are not in the [Android companion](Android-companion) preview, which today opens a LasGuide map, shows your GPS position, lets you drop field notes, and can draw an optional OpenStreetMap layer.

## FAQ: DEM vs Karttapullautin

### Which should I use?

For a normal orienteering base map, use Karttapullautin (the Map step in LasGuide). That is the path that gives you contours, vegetation, cliffs and a map image together. Use a DEM as well when you want hillshade or slope, when you only have a national elevation grid, or when you want a small file for the phone later.

### Why are Karttapullautin contours smoother or rougher than DEM contours?

Karttapullautin does not only trace a grid. It smooths the ground model (more in flat areas), lifts distinct knolls so a contour will catch them, then smooths the lines. The result is tuned for orienteering readability, and you can change the smoothing, curviness and knoll settings. A typical DEM contour is a more literal trace of the cells, so it can look jagged at 1 m, or, if it is heavily smoothed afterwards, it can wash out small knolls. [3][4]

### Can I use a national DEM without LiDAR points?

Yes, for contours, hillshade, slope and elevation. No, for Karttapullautin itself, and no for useful runnability greens. Karttapullautin needs the point cloud. If your agency also publishes a DSM, DSM minus DTM gives you a CHM (canopy height), which is still not the same as the greens. [1][7]

### Which is faster?

A ready-made DEM is faster for hillshade and simple contours. Karttapullautin is slower because it reads every point and also builds vegetation and cliffs. LasGuide 1.4.8 is planned to make the built-in DEM path faster, with more than one core and an optional PDAL engine. That is not in the current public release.

### Which gives vegetation?

Karttapullautin does: greens, yellow open land and undergrowth stripes, from mid-height point density. A DTM gives none. A CHM gives height, not density. The [vegetation analysis](Vegetation-analysis) planned for 1.4.9 also uses the point cloud.

### Does it work offline?

Yes. Both paths run from files already on your computer. In LasGuide, **View › Work offline** (or **Files › Work offline** in earlier builds) stops the app from reaching the network. Cached maps and files you already have still work.

### Can the phone app use DEMs?

Not yet. Elevation at your position, slope and a height profile from a DEM are an idea for later. The current [Android preview](Android-companion) shows the map, your GPS position and field notes, and works offline. It does not read a DEM.

### What is a CHM, and can I use it for the greens?

A CHM (canopy height model) is DSM minus DTM: how tall the surface is above the ground. It is useful for forest height. It is not a good source for 406, 408 and 410, because those symbols are about how much the vegetation slows a runner, which depends on density in the first few metres, not on how tall the trees are. [2][6][7]

### Do I need WhiteboxTools or PDAL?

No, not for the usual map or for hillshade. Those are built in. WhiteboxTools is optional today, and only for writing contours from a GeoTIFF DEM on Windows 1.4.6 and 1.4.7. An optional PDAL engine is planned for 1.4.8; you will not have to install it.

## Sources

1. U.S. Geological Survey, *The National Map Seamless Digital Elevation Model Specifications*, Techniques and Methods 11-B9. A USGS DEM is a bare-earth (DTM) raster, “excluding trees, buildings, and any other surface objects,” suitable for general mapping and contour generation. [PDF](https://pubs.usgs.gov/tm/11b9/tm11B9.pdf)
2. OCAD, [DEM](https://ocad.com/wiki/ocad/en/index.php?title=DEM) and [DEM Import Wizard](https://ocad.com/wiki/ocad/en/index.php?title=DEM_Import_Wizard). First return approximates a DSM, last return a DTM; their difference is object or vegetation height. A 1 m grid is described as appropriate for orienteering base maps. Hillshade, slope and contours are standard DEM products.
3. Karttapullautin, [project README](https://github.com/karttapullautin/karttapullautin/blob/master/README.md): inputs (LAS, LAZ, XYZ), 600 dpi PNG maps with and without depressions, DXF contours, knolls and cliffs, and the commands to re-run vegetation or cliffs only.
4. Karttapullautin, default settings in [`pullauta.default.ini`](https://github.com/karttapullautin/karttapullautin/blob/master/pullauta.default.ini): contour interval, smoothing, curviness, knolls, form lines, depression drawing, cliff height thresholds, vegetation zones, `greenground`, `greenshades`, yellow and undergrowth parameters.
5. Jarkko Ryyppö, vegetation-mapping guide (why mid-height hits, roughly 0.5–5 m, are compared with near-ground hits; how to iterate the greens). German translation: [Vegetationskartierung.pdf](https://ol-in-baden.de/karten/Vegetationskartierung.pdf).
6. Terje Mathisen, *[Using Lidar point clouds for Orienteering base map generation](https://www.tmsw.no/mapping/basemap_generation.html)*. Runnability from the relative share of low and medium vegetation returns, not from canopy height alone.
7. Martin Hore / British Orienteering, *Creating Base Map Templates in OOM from LiDAR and other Sources*, March 2021. A DTM and a DSM ignore intermediate returns; runnability needs those mid-height hits. [PDF](https://www.britishorienteering.org.uk/document/e7823ecc894e5b1a55b716b381d35b12.pdf/Creating%20Base%20Map%20Templates%20in%20OOM%20from%20LiDAR%20and%20other%20Sources.v2.pdf)
8. Dušan Petrovič, *Automatically Generated Vegetation Density Maps with LiDAR Survey for Orienteering Purpose*, Proc. ICA 1, 92, 2018. Karttapullautin versus a field-checked map; local calibration is required. [PDF](https://ica-proc.copernicus.org/articles/1/92/2018/ica-proc-1-92-2018.pdf) · [doi:10.5194/ica-proc-1-92-2018](https://doi.org/10.5194/ica-proc-1-92-2018)
9. OCAD, [LiDAR Point Cloud Manager](https://ocad.com/wiki/ocad/en/index.php?title=LiDAR_Point_Cloud_Manager). Near-ground vegetation for a vegetation base map is treated as ground to 3 m, which is a point-cloud density product, not a CHM.

See also [Vegetation analysis](Vegetation-analysis), [Hillshade](Hillshade), [Map Generation](Map-Generation) and the [Android companion](Android-companion).
