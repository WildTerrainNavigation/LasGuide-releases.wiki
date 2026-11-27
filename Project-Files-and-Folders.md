# Project files and folders

What a **LasGuide project** (`.lgd`) file remembers, where files are written on disk, what the `.omap` and `.ocd` still need as linked templates, and how to reclaim space with **Clean up working files**, **Free up space…** and **Clean up old projects…**.

LasGuide is free for personal, club, school and other non-commercial use.

These pages describe LasGuide **1.5.5**.

```mermaid
flowchart TD
    src["Your LiDAR .laz / .las — never changed"] --> add[Add files, Add folder, or Find LiDAR]
    add --> lgd["Save project .lgd — setup only, not a copy of the points"]
    add --> work["App work folder: input, prep, blockmerge, osm_selection.json"]
    add --> run["Run folder: LasGuide YYYY-MM-DD HHMM"]
    work --> run
    run --> dem["dem/ and hillshade/ and analysis/"]
    run --> pics["Map PNG + .pgw + .prj, vegetation, 0.2 m contours, field notes"]
    run --> map["LasGuide ....omap and .ocd"]
    run --> info["LasGuide map info.txt"]
    pics --> map
    map --> oom[Open in Mapper or OCAD — templates must stay next to the map file]
    run --> extras["_work, tiles, water, merged, pullauta temps"]
    extras --> cleanWork["Files > Clean up working files / automatic clean — extras in the app folder"]
    extras --> freeSpace["Files > Free up space — leftover intermediates; keeps DEM, hillshade, analysis, merged map, LiDAR, map files"]
    run --> old["Files > Clean up old projects — whole output folders that contain LasGuide map info.txt, sent to Trash"]
```

![Clean up old projects](images/dialog-cleanup-old.png)
*Files › Clean up old projects…. A folder counts when it contains `LasGuide map info.txt`. The default threshold is 1 GB; this capture used a lower threshold so a small example folder would appear. **Delete…** sends ticked folders to the Recycle Bin / Trash — nothing is deleted permanently from this dialog.*

## What a .lgd project file saves

**Files › Save project…** writes a small JSON file with the extension `.lgd` (for example `trail.lgd`). **Files › Open project…** (or Ctrl+O) reads it back. It is a snapshot of how you set the job up, not a copy of the LiDAR or the map.

It stores:

| Part | What is in it | Exact keys |
|---|---|---|
| Header | That this is a LasGuide project, the file format version, the app version that saved it, and the date and time | `format` (`lasguide-project`), `version` (1), `app_version`, `saved` |
| The selected area | Input folders (each with its path and whether it is ticked), extra files, any files you unchecked or hid, and that subfolders are included | `area.folders` (each entry is `[path, ticked]`), `area.files`, `area.unchecked`, `area.hidden`, `area.recursive` |
| The crop | Whether crop is on, the box, its coordinate system, an optional polygon, mask-to-crop, and keep-inside | `crop.clip`, `clip_w`, `clip_s`, `clip_e`, `clip_n`, `clip_crs`, `clip_polygon`, `clip_mask`, `clip_inside` |
| OpenStreetMap | Only the on/off choice, not the downloaded streets themselves | `osm` (true or false) |
| Output folder | The folder you chose (the run then creates a dated folder inside it) | `output_dir` |
| Mode | Basic or Expert | `mode` |
| Map settings | Contour interval, map type, buildings, DXF, hillshade, water detection, reprojection and merge choices, and the elevation / form-line numbers | `settings` (keys below) |

**Settings keys** stored under `settings`: `contour_interval`, `map_type`, `detectbuildings`, `keep_dxf`, `run_pullauta`, `utm_guard`, `save_prepared`, `reproject`, `source_crs`, `target_datum`, `zone_mode`, `force_zone`, `force_hemisphere`, `xy_scale`, `z_uses_xy_unit`, `proj_network`, `merge`, `show_done_popup`, `hillshade`, `detect_water`, `detail_contours`, `hs_res`, `hs_multi`, `slope`, `cliff_deg`, `dem_engine`, and the pullauta form-line fields as `kp_zoffset`, `kp_indexcontours`, `kp_formline`, `kp_formlinesteepness`, `kp_formlineaddition`, `kp_minimumgap`, `kp_dashlength`, `kp_gaplength`.

Paths are stored as they are (usually full paths). If a file or folder has been moved, renamed or is on a drive that is not connected, Open project still loads the rest and lists the missing ones, with **Find file…** / **Pick folder…**.

**Planned** for a later version: paths inside the project folder would be stored relative to the `.lgd`, so moving that whole folder keeps the links. If a source or project folder has moved, a **Relink folder** prompt would let you pick the new location once and remap every path that sat under the old folder. See [Recommended folder layout](#recommended-folder-layout).

The project file does **not** store:

- The LiDAR points, the map pictures, or the `.omap`
- OpenStreetMap streets, roads or buildings (only the tick box)
- A park name from Find park (if that park was used as the crop, the crop box or polygon is saved, not the park itself)
- Which LiDAR dataset you downloaded, or the download folder
- The **Keep working files** tick (that lives in the app's own settings)
- Keys, tokens or passwords (those are never written to the file)

A separate file, `settings.json` in the app folder, also remembers your last session (files, output folder, theme, and so on) when you next start LasGuide. That is not the same as a `.lgd` you can open later or share.

## Where OpenStreetMap is stored

OpenStreetMap data is **not** saved inside the `.lgd` file, and it is **not** stored as a private copy “per project” in the output folder.

1. **For the current selection (step ② Extract map data).** The download is written to the window's work folder as `osm_selection.json` (the area, the time, and the features). The run cuts each map from this file, so it does not download again. It stays in the work folder and is reused while it still covers the area and is less than 7 days old. A later run in the same window can use it even if you are working offline.
2. **Shared cache.** Each Overpass request is also cached under the app data folder in `osm/`, as a file named `osm_` plus a short hash of the query, with a 7-day life. The same area can be reused across runs without a new download.
3. **On the map, after a run.** The features that fall in the map are written next to that map as `<tile>_osm_isom.dxf` and `<tile>_osm_isom.geojson` (ISOM or ISSprOM symbol codes). Those are outputs, and they may later be moved with the other working files (see below). They are also built into the `.omap`.

## The folder system today

A normal run uses three places: **your output folder**, the app's hidden **work folder**, and (for downloads) a **download folder** you choose. Your original `.las` / `.laz` files are never changed.

```
Your output folder/                          (the path in Output:)
  dem/                                       Generate DEM, only when no map has been made yet in this session
  hillshade/                                 same case: one hillshade for the whole area
  LasGuide 2026-11-11 0845/                  one new folder per run (time is local)
    LasGuide 2026-11-11.omap                 the map file (`.omap`), with the OCAD `.ocd` next to it
    LasGuide map info.txt
    <tile>.png  + .pgw  + .prj               the map picture and its world file
    <tile>_vege.png, <tile>_undergrowth.png,
    <tile>_depr.png                          pictures the .omap uses as templates
    <tile>_osm_isom.dxf / .geojson           OpenStreetMap layer for this tile
    <tile>_contours_0p2m.png                 only if 0.2 m detail contours is on
    hillshade/                               <tile>_hillshade.png + world file (Hillshade tab)
    water/                                   <tile>_water.png, .geojson, .dxf, …
    merged/                                  the joined map (`merged_map.png`), when several tiles were merged
    _work/                                   pullauta's vector DXFs (unless you tick Also keep DXF files)
    prepared_laz/                            only if Copy prepared LAZ is on (Expert)

App work folder/                             next to the app on Windows; always in app data on macOS
  work/1/                                    this window (work/2/ is a second window, and so on)
    input/                                   links or copies of the ticked files (originals untouched)
    prep/                                    reprojected, cropped or split LAZ
      utm/   merged/ or clipped/   ground/   blocks/
    blockmerge/                              scratch while tiles are merged, then removed
    osm_selection.json                       OpenStreetMap for this selection
    pullauta.ini                             the settings for this run
    temp1/, temp1.xyz.bin, …                 pullauta's own temporary files (see cleanup)

Download folders (you choose these; defaults below)
  ~/USGS-LiDAR/<dataset>/                    US / Canada tiles, reused if they are already there
    .ept-<dataset>-…/                        temporary parts for a fast Amazon download; removed when the tiles are written
    .state-tiles/                            whole state tiles, deleted one by one after your crop is cut out
    .lidarbc-tiles/                          same idea for LidarBC
  ~/lidar/   or   <your output folder>/lidar/    EU and other national downloads (the default name is lidar)

App data folder
  Windows:  %LOCALAPPDATA%\LasGuide\
  macOS:    ~/Library/Application Support/LasGuide\
  Linux:    ~/.local/share/LasGuide\
  (older Mac and Linux builds still use the name KarttapullautinGUI)
    logs/lasguide.log                        run log (rotated at 1 MB, 3 old copies)
    tile_cache/                              map background tiles
    osm/                                     OpenStreetMap download cache (7 days)
    footprints/                              data-outline cache
    runs/LasGuide 2026-11-11 0845/           working files moved here after a run;
                                             Generate DEM after a tidied map also writes dem/ and hillshade/ here
    cache/                                   some Find LiDAR caches (for example NOAA)
```

**Work folder** on the Map tab (under **▸ Show advanced options**) opens that work folder in your file manager. It does not empty it. If a previous window was closed, the next start clears that window's leftover work files automatically.


## Recommended folder layout

Yes: keep a **shared source library** of original LiDAR called `LiDAR-library`, with one subfolder per dataset (for example `LiDAR-library/NOAA-NC-2015/` and `LiDAR-library/USGS-MT-statewide/`), and put **all of this map's project files in one folder**, with clearly named subfolders for working files, templates, the `.omap` and the OCAD file.

That matches common practice. QGIS projects sit in a project folder and can use a shared data library (relative paths for files that travel with the project, full paths for the library). Orienteering mapping guides (OCAD and OpenOrienteering Mapper) use one folder per map, with separate places for LiDAR, templates and the finished map. LiDAR tools such as PDAL keep large point-cloud libraries in one stable place and only write project outputs beside the project — they do not copy the source tiles into every job.

This is already close to how the downloader works: tiles go into a shared folder with one subfolder per dataset, and are reused. Today's default name is still `USGS-LiDAR` for US and Canada (NOAA, state and Canada downloads use that same folder), and a separate `lidar/` folder for other countries. The recommended name is `LiDAR-library`, because the files are not always from USGS — North Carolina often comes from NOAA, and European data comes from national agencies. The gap today is that the project file, temporary work, templates, `.omap` and `.ocd` do not live together in one easy-to-browse folder.

### What works today

| What | Where it lives today |
|---|---|
| Original LiDAR | The folder you added, or the download folder: `USGS-LiDAR/<dataset>` for the US/Canada finder (default under your home folder), or `lidar/` for other countries |
| Project file (`.lgd`) | Wherever you saved it. It stores full paths, not paths relative to itself |
| Temporary work (reproject, crop, pullauta temps) | The app's work folder: next to the app on Windows, or in app data on a Mac |
| Templates and pictures (vegetation, hillshade from a map run, water) | Mixed into a new dated folder inside your output folder, for example `LasGuide 2026-11-11 0845` |
| Generate DEM (one grid and one hillshade for the whole area) | Before a map in this session: the Output folder itself (`dem/<file>_dtm.tif` or `dem/merged_dtm.tif`, and `hillshade/`). After a map run: that run’s folder. After the usual tidy, that is the app data `runs/` folder, not next to the `.omap`. Use the **Open folder** link to find them. See [DEM generation](DEM-Generation) |
| `.omap` and map info | The same dated run folder |
| OCAD (`.ocd`) | Saved next to the `.omap`, in that same run folder |
| OpenStreetMap data | A shared 7-day cache in app data `osm/`, plus `osm_selection.json` in the work folder — not in the project |
| Leftover working files after cleanup | Moved to the app data `runs/` folder, which is easy to miss |

Your original `.las` / `.laz` files are never copied into the run folder and are never changed.

### Planned: one project folder per map

This layout is **not in LasGuide 1.5.5**. The table under **What works today** is what the app writes now. A later version would use a shared library named `LiDAR-library` (one subfolder per dataset, including NOAA, USGS and national European sets), and gather everything that belongs to one map into one folder:

```
LiDAR-library/                      shared source library
  NOAA-NC-2015/                     one subfolder per dataset
    tile.laz                        original tiles, reused across maps, never duplicated
  USGS-MT-statewide/

<Map name>/                         one folder per map
  <Map name>.lgd                    the project file
  source/                           this map's own inputs: OpenStreetMap extract,
                                    the Select-area choice and tile list,
                                    optional cropped tiles
  working/                          temporary files, auto-cleaned
  templates/                        background pictures: vegetation, undergrowth,
                                    contours, hillshade, water, DEM
  omap/                             the .omap and the map info text
  ocad/                             the OCAD .ocd
```

Already keep your LiDAR in a folder like USGS-LiDAR? Keep it. You don't need to rename or move anything; projects that point there keep working. LiDAR-library is just a suggested name for new setups.

What would change in the app (planned, not built yet):

- **Save project** would offer to use this folder layout (and could create the subfolders). The output location would be this project folder, not a separate dated dump of mixed files.
- The default download folder would be `LiDAR-library/<dataset>/`, instead of `USGS-LiDAR` and a separate `lidar/` folder. Existing `USGS-LiDAR` or `lidar` folders would still work.
- The `.lgd` would store paths **relative to itself** for anything inside the project folder, and the **full path** for the shared LiDAR library. It would also save the Select-area shape, the tiles you picked and the download folder, then reload them and zoom to the project when you open it.
- OpenStreetMap data for the map would be kept in `source/`, so a project still has its streets after the 7-day shared cache expires.
- Temporary work would go in `working/`, and cleanup would tidy that folder (instead of moving leftovers into the hidden app-data `runs/` folder).
- Map pictures would go in `templates/`. The `.omap` would go in `omap/`, and the `.ocd` in `ocad/`, so the two finished maps are easy to find.
- **If folders have moved.** On open, LasGuide would first try paths relative to the `.lgd` (so moving the whole project folder just works). If a source or project folder is missing, a **Relink folder** prompt would ask for the new location and remap every saved path that sat under the old folder, in one go. Relink will look in your old folder (for example USGS-LiDAR) as well as LiDAR-library, matching files by name. Today's per-file **Find file…** / **Pick folder…** would remain as a fallback.
- **Old `.lgd` files** would still open with their full paths. The next save could rewrite paths in the new style. Existing files on disk would not be rearranged until you save or choose the new layout.

A self-contained copy (for example zipping the project with only the tiles this map used) can come later; the default should not duplicate a whole USGS dataset into every map folder.

## How files move from LiDAR to the map

The steps are the same today and in the planned layout. The folders they read and write would change, as in the table below.

![How files move from LiDAR to the finished map](images/file-flow.png)

```mermaid
flowchart TD
  local[Local .las or .laz files]
  find[Find LiDAR or Select area]
  lib["Shared source library (LiDAR-library)"]
  list[File list in the app]
  lgd[Project file .lgd]
  stage[Stage copies or links]
  prep[Reproject, crop, optional source-file join, auto-split]
  kp[pullauta map engine]
  osm[OpenStreetMap download]
  tmpl[Templates and pictures]
  joinMaps[Join tile maps]
  omapOut[.omap and map info]
  ocdOut[OCAD .ocd]
  extras[DXF and other working files]
  clean[Cleanup after a good run]

  local --> list
  find --> lib
  lib --> list
  list --> lgd
  list --> stage
  stage --> prep
  prep --> kp
  osm --> kp
  kp --> tmpl
  tmpl --> joinMaps
  joinMaps --> omapOut
  joinMaps --> ocdOut
  kp --> extras
  extras --> clean
```

| Step | Reads | Writes today | Writes planned |
|---|---|---|---|
| Local files, or Find LiDAR / Select area | Your LiDAR, or the national service | Shared library: `USGS-LiDAR/<dataset>` or `lidar/` | `LiDAR-library/<dataset>/` (for example `LiDAR-library/NOAA-NC-2015/` or `LiDAR-library/USGS-MT-statewide/`). The `.lgd` also remembers the folder, the area and the tiles you picked |
| Save / open project | The `.lgd` file | The `.lgd` with full paths | Relative paths inside the project folder; full paths for the shared library. Relink folder if a root has moved |
| Stage for a run | Your original LiDAR (never changed) | App work folder `input/` | `project/working/input/` |
| Reproject, crop, merge, split | The staged files | App work folder `prep/` | `project/working/prep/` |
| pullauta | The prepared LAZ | Large temps in the app work folder; pictures into the dated run folder | Temps in `project/working/`; pictures in `project/templates/` |
| Join tile maps (automatic when two or more tiles were mapped) | The per-tile pictures and DXFs | `merged/merged_map.png` in the dated run folder (this is the progress-bar Merge step) | `project/templates/` and the finished maps; see [What Merge does](Merge-and-Crop#what-merge-does) |
| OpenStreetMap | The internet, or the 7-day cache | App data `osm/` and `work/osm_selection.json`; layer files in the run folder | Also kept in `project/source/`; layer files in `project/templates/` |
| Finished maps | Templates and vectors | `.omap` and `.ocd` together in the dated run folder | `project/omap/` and `project/ocad/` |
| Cleanup after a good run | Extras in the run folder | Moved to app data `runs/` (easy to miss). pullauta temps stay until the app is closed | Stay in `project/working/` and are auto-cleaned there |

What the two Merge steps do, and whether ticking Merge can leave blank areas, is on [What Merge does](Merge-and-Crop#what-merge-does).


## What the map file still needs

The `.omap` and `.ocd` are not self-contained pictures. OpenOrienteering Mapper and OCAD look **next to the map file** for template images and their world files:

- The finished map image (`*.png` + `.pgw` + `.prj`)
- Hillshade (`hillshade/` or `*_hillshade.png` + world file), if that template is on
- 0.2 m contours PNG + world file, if that template is on
- Field check notes PNG + world file, if that template is on
- Vegetation / undergrowth pictures the map traces from, when they were written

If you move the `.omap` or `.ocd`, move those PNG + world files with it. **Clean up working files** and **Free up space…** are written so they do **not** delete these templates, the DEM, analysis pictures, the merged map, or your LiDAR. **Clean up old projects…** is different: it can send a **whole output folder** (including the map file and its templates) to the Trash — use it only for folders you no longer need.

## Three ways to reclaim disk space

These are all on **Files ▾**. None of them touches your original `.laz` / `.las` in the folder you added or downloaded it to.

| Command | What it looks at | What it removes | What it keeps |
|---|---|---|---|
| **Clean up working files** | Leftover working files in LasGuide's own folder (per-tile pictures, DXF and GeoJSON, the merge folder), after they were moved out of a tidy run folder | Those working files, after you confirm (or automatically, if the tick is on) | Map files in the run folder, your LiDAR |
| **Clean up working files automatically** | The same set, after a successful run | The same, without asking | The same |
| **Free up space…** | Leftover intermediates: the run's `_work/`, the app work folder's `input/`, `prep/` and `blockmerge/`, and unmerged per-tile files under `tiles/` **only after a successful merge** | Those leftovers, after you confirm | DEM, hillshade, analysis, the merged map, map files (`.omap` / `.ocd`), and your LiDAR |
| **Clean up old projects…** | Downloads, Documents, Desktop and folders next to recent projects, for folders that contain `LasGuide map info.txt` and are at least the size you set (default 1 GB). The current output folder and recent projects are skipped. | Ticked folders, sent to the Recycle Bin / Trash | Everything you did not tick. This can include a finished `.omap` if you tick that folder — check before you delete. |

If **Clean up working files** or **Free up space…** has nothing to do, there is no dialog: the status line says so.

## What gets kept / what gets cleaned up after a run

**Keep working files** is off by default (Map tab, advanced options). The automatic tidy after a run runs only after a run that **saved the `.omap`** and whose **alignment check passed**. If the map file could not be saved, the check failed, or you cancelled, the working files are left as they are so you can see what happened.

Your original LiDAR, in whatever folder you added or downloaded it to, is never deleted by a map run.

| What | When Keep working files is off (default) | When it is on |
|---|---|---|
| Your source `.las` / `.laz` (and other inputs you added) | Always kept, wherever they already were | Kept |
| The `.omap` / `.ocd`, `LasGuide map info.txt`, and the pictures the `.omap` uses | Kept in the run folder | Kept |
| The merged map (`merged/merged_map.png`) | Kept (moved to the app's `runs/` folder with the other extras; never deleted by the tidy) | Stays in the run folder |
| Per-tile map pictures, world files, and OSM `.dxf` / `.geojson` at the top of the run folder | **Several tiles that were merged:** deleted from the run folder after the map file is saved. **One tile:** kept — those pictures *are* the map | Kept |
| DXF vectors (`_contours`, `_formlines`, and so on) | Moved into `_work/`, then the `_work` folder is moved to the app's `runs/` folder. Tick **Also keep DXF files** to leave them in the run folder first; they are still moved out unless **Keep working files** is on | Stay in the run folder |
| `hillshade/`, `water/`, `prepared_laz/` in the run folder | Moved to the app's `runs/` folder, not deleted | Stay in the run folder |
| Work folder `prep/` (reprojected / cropped LAZ) and `blockmerge/` | Deleted after a successful, checked run | Kept |
| Work folder `input/` (staged links or copies) | Copies can be deleted; a link to your original is left (the original is never removed) | Kept |
| `dem/`, `hillshade/` (Generate DEM) and `analysis/` | Kept. **Free up space…** also leaves these alone. | Kept |
| `osm_selection.json` and the shared `osm/` cache | Left in place (reused, up to 7 days) | Left in place |
| pullauta's `temp1/` folder and `temp1.xyz.bin` (unpacked points, often the largest files) | **Not deleted at the end of the run.** They stay in the work folder until you close the app (the next start clears a finished window's work folder) or start another run in the same window | Same — these are pullauta's own temps, not removed by the tick box |
| Download folders (`USGS-LiDAR\…`, `lidar/`, and so on) | Never cleaned by a map run. Hidden `.ept-*`, `.state-tiles` and `.lidarbc-tiles` folders are only used during a download and are removed when that download finishes | — |

Generate DEM writes `dem/` and `hillshade/` into the Output folder only if you have not yet made a map in this session. If you have, they go into that run's folder. After the usual tidy, that folder may be the app data `runs/` folder, so the DEM is not next to the `.omap` in Output. LasGuide does not delete these files; you can remove an old dated folder under `runs/` yourself (that does not delete a `.omap` already saved in Output). Leave a run's `runs` folder alone if you still want to Retry OpenStreetMap or save the `.omap` again from that run. How to find the files: [DEM generation](DEM-Generation).

Two important differences from “keep only the source LiDAR and the final map”:

1. After a good run the **run folder** is tidied so it holds the `.omap`, its pictures and the map info. The other run files are **moved** to the app data folder under `runs/`, not deleted. They still take disk space until you use **Clean up working files** or remove that `runs/` folder yourself.
2. pullauta's **temporary files in the work folder** (especially `temp1/` and `temp1.xyz.bin`) are not part of that tidy-up. They can be several times larger than the source tile and remain until the app is closed or another run overwrites them.

pullauta itself is told `savetempfiles=1` (so the vegetation pictures and vectors are written into the run folder — the `.omap` needs them) and `savetempfolders=0` (so it does not keep a full copy of each tile's internal temp folder). Those two settings are fixed by the app; there is no tick box for them.

## Disk space during a run

Before a run starts, LasGuide checks free space on the output disk and the work-folder disk. It allows about **2 GB** plus **six times** the size of the ticked LiDAR files, and asks **Run anyway** / **Cancel** if that much is not free. It checks again before saving the `.omap`. If the disk fills up during a merge or a save, you get a plain error and the working files are left in place.

There is **no live folder-size display**, and **no cap that stops a run mid-way** if the folders grow. Temporary and per-tile files are **not** deleted after each tile; they are only tidied at the end, as in the table above. (A RAM limit does cap how many cores are used, which is separate from disk space.)

A check run of the sample Autzen tile (about 54 MB of LiDAR, one tile, 11 November 2026, Europe/Bucharest) grew as follows. Sizes were sampled every 2 seconds:

| Time | Work folder | Output folder | Together |
|---|---|---|---|
| Start (file staged) | 54 MB | 0 | 54 MB |
| ~6 s (reproject underway) | 99 MB | 0 | 99 MB |
| ~8 s (hillshade written) | 225 MB | 1 MB | 226 MB |
| ~10–12 s (pullauta unpacking points) | 664–671 MB | 1 MB | 664–672 MB |
| End of processing (true peak) | 672 MB | 25 MB | **697 MB** |
| After the usual tidy-up (prep deleted; run extras moved, not removed) | still ~600 MB, mostly pullauta `temp1/` + `temp1.xyz.bin` | the map pictures in the run folder, plus the same extras in `runs/` | **601 MB still on disk** until the app is closed |

So this one-tile run peaked at about **13 times** the source file, and most of that was still there after the tidy-up, until the work folder is cleared. The pre-run estimate (2 GB + 6× the input) is a cautious minimum, not a live measurement.

Find LiDAR also warns if the download folder's disk has less than about 1.2 times the download size. Whole tiles fetched for a crop (state LiDAR, LidarBC, the fast Amazon copy) are removed from their hidden cache folder once your crop has been cut out.

## Notes and tips

- Pick an output folder with plenty of free space on a fast disk. A run can briefly use several times the size of your LiDAR.
- Keep a shared source library named `LiDAR-library`, with one subfolder per dataset (for example `LiDAR-library/NOAA-NC-2015/` or `LiDAR-library/USGS-MT-statewide/`). Existing tiles are reused, and the files are large. Today's Find LiDAR default is still `USGS-LiDAR/<dataset>` (or `lidar/` for other countries); you can point **Save to** at a `LiDAR-library` folder, and you can keep an existing `USGS-LiDAR` folder as it is. See [Recommended folder layout](#recommended-folder-layout).
- To look at pullauta's temporary files after a run, use **Work folder**. Close the app (or start another run) if you want that folder cleared.
- To keep every working file in the run folder, tick **Keep working files** before you start.
- **Files › New project…** clears the file list, crop and results in the window. It does not delete anything on disk.


## See also

[Menus](Menus#files) · [Finding LiDAR](Finding-LiDAR#where-downloads-are-saved) · [Export to OOM](Export-to-OOM) · [Layers](Layers) · [Analysis Suite](Analysis-Suite) · [Large areas](Large-Areas) · [Getting started](Getting-Started)
