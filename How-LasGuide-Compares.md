# How LasGuide compares

LasGuide does one job: it turns LiDAR into a first orienteering base map, with no GIS skills needed. LAStools in QGIS and OCAD can do much more, so the real question is which one fits the job in front of you.

## At a glance

| | LasGuide | LAStools in QGIS | OCAD (Orienteering edition) |
|---|---|---|---|
| Cost | Free for non-commercial use; not for sale | QGIS is free. Some LAStools are free; the rest need a paid license for commercial, government or production use | Yearly subscription, about CHF 150 a year |
| Runs on | Windows, macOS and Linux (all on the current 1.5.5 release) | QGIS on Windows, macOS and Linux. LAStools itself is for Windows and Linux | Windows (Mac through Windows in a virtual machine) |
| Orienteering-ready output | Yes: an `.omap` on ISOM 2017-2 or ISSprOM symbols | No: general rasters and vector files, no orienteering symbols | Yes, inside your OCAD map |
| Finds and downloads LiDAR | Yes, for the US, Canada, and the European and UK sources in [Finding LiDAR](Finding-LiDAR) | No, you bring your own files | You bring your own files |
| Map opens with background images ready | Yes: hillshade, map image and 0.2 m contours, already placed | No, you load each raster yourself | Yes: the DEM Import Wizard loads its results as background maps |
| Skill needed | None beyond the basics: pick an area, press Start | GIS know-how: choosing and chaining tools and settings | OCAD know-how; the wizard walks you through it |
| Where processing happens | On your computer | On your computer | On your computer |

## LAStools in QGIS
[LAStools](https://rapidlasso.de/lastools-as-qgis-plugin/) is a fast, powerful LiDAR toolkit from rapidlasso, and the QGIS plugin puts it in the Processing Toolbox. It's built for any LiDAR job: ground classifying, tiling, DEMs, contours and much more.

Good to know:
- The tools that do the heavy lifting (for example ground classifying and DEMs) need a license for commercial, government or production use. Without one, larger runs come out slightly distorted on purpose, with a little noise or diagonal lines. That's fine for testing, but not for a final map.
- It has no orienteering symbols. You build the map yourself from its outputs.

**Use it when** you already work in GIS and want full control over every step.

## OCAD
[OCAD](https://www.ocad.com/en/orienteering/) is the long-standing paid program for drawing orienteering maps. Its **DEM Import Wizard** reads `.las` / `.laz` and makes contours, hillshade, slope and vegetation maps, and loads them straight into your OCAD map as background maps. The **LiDAR Point Cloud Manager** looks closer at vegetation.

**Use it when** you already map in OCAD. Its own LiDAR tools may be all you need.

## Free options you may meet
- **QGIS on its own:** since QGIS 3.32, the built-in point cloud tools (based on PDAL) can filter LiDAR and export it to rasters. Making an orienteering map from those is still up to you.
- **OpenOrienteering Mapper (OOM):** a free map editor for Windows, macOS, Linux and Android. It doesn't process LiDAR, but it opens LasGuide's `.omap` directly.

## What's inside LasGuide's .omap
Open the `.omap` in OOM and everything is already set up.

**Templates (background images), already georeferenced and in place:**
- the **hillshade**, at the back
- the **finished map image** from pullauta, at 50%: one picture for the whole area, even when a big area was split into blocks
- the **0.2 m detail contours**, in front of the map at 50%, so the map still shows through

Only images that overlap your map area (or crop) are included. They're copies in the `omap-<time>` folder, so your originals are never touched.

**Map notes** (OOM: **Map › Map notes**), so you always know where the map came from:
- *Created with LasGuide*, the version and the creation date
- the LiDAR source, the scale and the contour interval
- the map type and the symbol set
- a reminder that vegetation needs checking in the field, plus how many objects are waiting in the **To check in the field** part
- the magnetic declination for your area, with the steps to turn the map to magnetic north in OOM
- an origin code that **Check file origin…** uses → [Help menu](Help-Menu#check-file-origin)

## They work together
LasGuide isn't a map editor, and it doesn't try to replace one. It makes the base map, and you finish it in the editor you like:
- **OOM:** open the `.omap` and start mapping.
- **OCAD:** LasGuide writes an OCAD 12 `.ocd` next to the `.omap`. Open it in OCAD. → [Export to OOM](Export-to-OOM#ocad)

## Coming soon
LasGuide already finds lakes and ponds in the LiDAR. Next, it will find **streams and more water** from the LiDAR too. This is planned, not out yet, so watch the [Version history](Version-History).

## See also
[FAQ](FAQ) · [Export to OOM (.omap)](Export-to-OOM) · [Finding LiDAR](Finding-LiDAR) · [Privacy](Privacy) · [Home](Home#purpose-and-goal)
