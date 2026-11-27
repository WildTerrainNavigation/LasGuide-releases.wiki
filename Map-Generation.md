# Map generation

Makes the orienteering base map from the prepared tiles. It writes a map PNG, vegetation images and DXF vectors for each tile. (The map-engine credit is in [About](About).)

A merged run saves the finished picture as `merged_map.png` (an older `merged_pullauta.png` is still listed). Unmerged tile pictures go in `tiles/`.

## Where to find it
The **Map** tab and **Map** chip, in both modes. In Simple mode it is reached from the **Make map** and **Output** tasks. In Expert mode it is **④ Build map file**, after the [Analysis Suite](Analysis-Suite).

## Steps

**1. Set the map options.** Pick the **Map type:** **Forest 1:7500 (ISOM)** (the default for new maps), **Forest 1:10000 (ISOM)** (suggested when the area is over 5 km²), **Forest 1:15000 (ISOM)** or **Sprint 1:4000 (ISSprOM)**. Each one sets the contour interval (5 m / 5 m / 5 m / 2.5 m), index contours (every 5th) and pullauta's symbol scale. **Symbol set** (under Map type) is Automatic by default: ISOM 2017-2 for forest maps, ISSprOM 2019-2 for Sprint. You can pick either set for any map type; scale and contours stay as the map type sets them. LasGuide writes its own IOF symbol sets. If you type your own interval, the map type becomes *Custom*. See the numbered screenshots in [Simple mode](Simple-Mode#steps): **Contour interval (m):**, **Form lines:**, and the advanced options. The line **Using N of M cores** tells you how many tiles pullauta will work on at once. The app sets this for your PC: about one less than your CPU cores, and fewer if memory is short (each pullauta process needs about 2 GB). To change it, open **▸ Show advanced options** and set **CPU cores to use:**.

**2. Choose form lines.**
![The same area with Form lines Off (left) and Extra in flat areas (right)](images/formlines-off-vs-extra.png)
*Left: **Off**, so contours are drawn at half the interval with no form lines. Right: **Extra in flat areas**, with dashed form lines added in gentle terrain.* **Normal (pullauta default)** is in between.

**3. Press ▶ Start and follow pullauta.**
![pullauta running: Hillshade chip done, Map chip running 0/1, status "Pullauta: tile 1 of 1 running…", log lines from pullauta](images/map-pullauta-running-annotated.png)
1. The previous step (here **Hillshade**) is ✔ done.
2. The **Map** chip shows a turning circle (◒) and *0/1* tiles done. The chip colors and the top step bar colors are explained in [Getting started](Getting-Started#what-the-colors-mean).
3. The status bar shows *Pullauta: tile N of M running…*.
4. The log shows pullauta's progress (*Identifying dotknolls*, *Vegetation generation*, …).

**4. Check the result.**
![The Finished window: "Finished with warnings", the warning line, output files grouped under the tile (map PNG first, OSM to ISOM DXF, Other files folded), and the buttons Open map, Open selected file, Open output folder, View log and Close](images/v134-finished-window.jpg)
*The Finished window. Files are grouped by tile, with the map PNG first and the rest under **Other files**. **Open map** is the main button. **Open selected file** turns on once you pick a file. This test run finished with a warning (*no contours*: the tile had no ground points), so check the warning line and **View log** when you see one.*

The screenshot below is from an earlier build and shows the same information as one flat list.
![Finished window after an Expert run, with callout 1 on the elapsed time and estimate, listing map PNGs, DXFs, the hillshade and the prepared LAZ](images/map-finished-annotated.png)
The Finished window lists every output file. A run with Hillshade on also lists the hillshade PNG.
1. **Elapsed** is how long the run took. The **estimate** you saw next to **▶ Start** is in brackets after it (here *Elapsed 0:07 (estimated ~14 s)*). Each run teaches the app how fast your PC is, so later estimates get closer.

![Finished map over OpenStreetMap with callouts 1-4 on Layers, Opacity, Fit and the tile (earlier build)](images/map-overlays-annotated.png)
1. **Layers** picks what's drawn: footprints, map, hillshade. In this earlier build it was a menu in the map toolbar. Now it's the **Layers** panel on the right of the map.
2. **Opacity** fades the overlay to compare with the basemap.
3. **Fit** zooms to all tiles.
4. The finished map inside the tile's green (done) outline. Click a tile for its info and outputs.

## Options
| Label | What it does | Default |
|---|---|---|
| Contour interval (m): | Contour interval. "5 m suits pullauta's form lines best." With Form lines Off, contours are drawn at half this interval. | 5 |
| Form lines: | Off / Normal (pullauta default) / Extra in flat areas. | Normal (pullauta default) |
| Make the map (pullauta) | (Expert) Uncheck it to prepare data only. The prepared LAZ files are then copied to `<output>/prepared_laz`. | On |
| Show the Finished window after a run | Finished window. | On |
| Re-process tiles that already have a map | Runs finished tiles again (old files go to a backup folder). | Off |
| CPU cores to use: | Parallel tiles, shown as *Using N of M cores*. Setting it yourself turns off the automatic choice. | About one less than your CPU cores, limited by memory (about 2 GB per process) |
| Detect buildings (experimental pullauta feature) | (Expert) pullauta's experimental building detection. | Off |
| Also keep DXF files (the .omap has them) | Keeps the `.dxf` files in the output folder. Without it they stay in the work folder. | Off |
| Keep working files | Keeps the work files after a run. | Off |
| Only run on UTM in meters (guard) | (Expert) Blocks feet/lat-lon input when Reproject is off. | On |
| Elevation offset (m): | Added to every height before contours are made (to match a benchmark). | 0 |
| Index contours (m, form lines Off): | Index contour interval, used only with Form lines Off. | 12.5 |
| Form line mode (0/1/2): | pullauta `formline`. | 2 |
| Form line steepness: | More form lines when bigger. *Extra in flat areas* sets 0.55. | 0.37 |
| Form line extra length: · Minimum gap: · Dash length: · Gap length: | pullauta form line tuning. | 17 · 30 · 60 · 12 |
| Edit ini… / Reset ini | Edit or reset pullauta's ini file. | – |

## Output files (per tile)
`NAME.png` and `NAME_depr.png` with `.pgw` world files, `NAME_vege.png`, `NAME_undergrowth.png`, and DXF vectors `NAME_contours`, `_contours03`, `_c2g`, `_c3g`, `_dotknolls`, `_formlines`, `_detected` as `.dxf` (in the output folder with *Also keep DXF files*, otherwise in the work folder; the `.omap` has them either way).

![Map crop of the Circle K hog farm in Duplin County, NC: long barns as black building blocks](images/out-nc-hog-farm-map.png)
*North Carolina, Duplin County: the hog barns appear as crisp black blocks. The waste lagoons have no ground returns, so they show as open land without a water symbol.*

![Map of tile 247410 on Wild Horse Island, Montana](images/out-montana-wild-horse-map.png)
*Wild Horse Island, Montana (EPSG:6514, meters). The lake stays white.*

## Notes and tips
- **Where the LiDAR stays.** Mapping does not move your downloaded files. Tiles from **Find LiDAR…** stay in their download folder (by default `USGS-LiDAR\<project>` in your home folder, the same layout for USGS, NOAA, state and Canada sources). European downloads stay in the `lidar` folder they were saved to. The maps themselves are written to your **Output** folder. → [Finding LiDAR](Finding-LiDAR#where-downloads-are-saved)
- **Lakes and ponds** found in the LiDAR are kept free of contours, form lines and open land, and are saved as `water/<tile>_water.geojson` and `.dxf` (Map tab, advanced: **Detect lakes and ponds (blue water)**, on by default).
- **Old data with no ground points:** the app marks ground itself before pullauta runs, and says so in plain words.
- **One map for the whole area:** a run with two or more tiles or blocks also writes `OUT/merged/` (`merged.png`, `merged_vege.png` and the merged DXFs). The automatic .omap uses `merged.png` as its one background picture. → [Large areas](Large-Areas)
- To finish the map in OpenOrienteering Mapper, open the `.omap` that every run saves automatically. **Layers › Save as .omap…** has the other options. See [Export to OOM (.omap)](Export-to-OOM).
- **How long will it take?** Look at the estimate next to **▶ Start** before you press it. See [Getting started](Getting-Started#steps) and the [FAQ](FAQ#how-long-will-a-run-take).
- pullauta skips a tile when `NAME.png` already exists. Use the Re-process option to run it again.
- pullauta only reads lowercase `.laz/.las`. The app copies or links your files under lowercase names in `work/input`, so you don't have to rename anything.
- pullauta's PNGs come out at 0.4233 m per pixel (seen in all test runs). TODO: confirm the intended print scale/dpi with pullauta's docs and explain it for 1:7 500 / 1:10 000 printing ([Large areas](Large-Areas)).

## See also
[Basic mode](Simple-Mode) · [Hillshade](Hillshade) · [Export to OOM (.omap)](Export-to-OOM) · [Large areas](Large-Areas) · [Settings and options](Settings-and-Advanced-Options)
