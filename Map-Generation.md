# Map generation (pullauta)

Runs pullauta in batch mode on the prepared tiles. It writes a map PNG, vegetation images and DXF vectors for each tile. The engine is credited in [About](About) as pullauta (GPL-3.0).

These pages describe LasGuide **1.6.2**. Some screenshots are from earlier versions and say so.

```mermaid
flowchart TD
    opts[Set map type, symbol set, contour interval, form lines] --> start["Expert mode Off: 3 Make map / Expert mode On: LiDAR analysis"]
    start --> pullauta[pullauta writes per-tile PNG, vegetation, DXF]
    pullauta --> merge{More than one tile?}
    merge -->|Yes| merged["merged/ — one background picture for the .omap"]
    merge -->|No| one[The tile PNG is the map picture]
    merged --> build[Build map file / Output]
    one --> build
    build --> files[".omap and .ocd + template PNG and world files"]
    files --> oom[Open in OpenOrienteering Mapper]
    files --> ocad[Open in OCAD — Symbol Set Conversion if the Symbol Box is empty]
```

## Where to find it

The **Map** tab and **Map** chip, in both modes. In Expert mode Off it's the only process step. Start it from **③ Make map** (Off) or **③ LiDAR analysis** (On), or **▶ Start** on the Map tab.

## Steps

**1. Set the map options.** Pick the **Map type:** **Forest 1:7500 (ISOM)** (the default for new maps), **Forest 1:10000 (ISOM)** (suggested when the area is over 5 km²), **Forest 1:15000 (ISOM)** or **Sprint 1:4000 (ISSprOM)**. Each one sets the contour interval (5 m / 5 m / 5 m / 2.5 m), index contours (every 5th) and pullauta's symbol scale. **Symbol set** (under Map type, and on the Expert step bar) is Automatic by default: ISOM 2017-2 for forest maps, ISSprOM 2019-2 for Sprint. You can pick either set for any map type; scale and contours stay as the map type sets them. If you type your own interval, the map type becomes *Custom*. **Files › Rerun at a different scale…** runs the map again at a new type using already prepared LiDAR. The line **Using N of M cores** tells you how many tiles pullauta will work on at once.

**2. Choose form lines.** **Off**, **Normal (pullauta default)** or **Extra in flat areas**.

**3. Press ▶ Start** (or **③ Make map** / **③ LiDAR analysis**) **and follow pullauta.** The status bar shows *Pullauta: tile N of M running…*. The first run also downloads pullauta. Chip colors are explained in [Getting started](Getting-Started#what-the-colors-mean).

**4. Check the result** in the Finished window, then open the `.omap` from **Map files** / **⑤ Output** / **④ Build map file**. See [Export to OOM](Export-to-OOM) and [Layers](Layers).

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
- **One map for the whole area:** a run with two or more tiles or blocks also writes `merged_map.png`, the matching vegetation picture and the merged DXFs into a `merged/` folder inside the dated run folder. The automatic .omap uses `merged_map.png` as its one background picture. → [Large areas](Large-Areas)
- To finish the map in OpenOrienteering Mapper, open the `.omap` that every run saves automatically. **Layers › Save as .omap…** has the other options. See [Export to OOM (.omap)](Export-to-OOM).
- **How long will it take?** Look at the estimate next to **▶ Start** before you press it. See [Getting started](Getting-Started#steps) and the [FAQ](FAQ#how-long-will-a-run-take).
- pullauta skips a tile when `NAME.png` already exists. Use the Re-process option to run it again.
- pullauta only reads lowercase `.laz/.las`. The app copies or links your files under lowercase names in `work/input`, so you don't have to rename anything.

## See also
[Simple mode](Simple-Mode) · [Expert mode](Advanced-Mode) · [Analysis Suite](Analysis-Suite) · [Layers](Layers) · [Hillshade](Hillshade) · [Export to OOM](Export-to-OOM) · [Project files and folders](Project-Files-and-Folders) · [Large areas](Large-Areas) · [Settings and options](Settings-and-Advanced-Options)
