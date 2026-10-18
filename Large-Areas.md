# Large Areas

How to handle a typical club project: about **10 × 10 km**, mapped for **1:7 500** or 1:10 000.

## Where to find it
There's no separate screen. Large areas use the normal flow: [Simple Mode](Simple-Mode) or [Advanced Mode](Advanced-Mode) with many tiles checked.

## Steps
1. **Download tiles, not one huge file.** A 10 × 10 km area is about 100 one-km tiles (Montana), or about 45 tiles of 5 000 ft (North Carolina).
2. **Add them all with Add folder…** (check *subfolders* if needed). Check the outlines on the map form one block with no gaps.
   ![Tile outlines on the map: red = waiting, blue = running, green = done](images/gs-02-file-loaded.png)
   Each tile is drawn as an outline. Look for missing tiles before you start.
3. **Leave Merge off.** pullauta works per tile and writes one PNG + DXF set per tile. Merging 10 × 10 km into one file makes a very large LAZ.
4. **Clip only to the competition area**, with a margin, if you don't need the whole block ([Merge and Clip](Merge-and-Clip)).
5. **Check Processes:** The Map tab shows *Using N of M cores*. The app picks about one less than your CPU cores and fewer if memory is short, so you rarely need to change it (advanced options on the Map tab).
6. **Press ▶ Start.** The bottom bar shows tiles done (*Pullauta: tile 3/8 done, 2 running*), elapsed time and a rough time left. **Cancel** works at any point. Finished tiles are kept and skipped next time.
7. **Combine the per-tile PNGs** in OCAD or OpenOrienteering Mapper as georeferenced templates (each PNG has a `.pgw` world file).

## Options
| Label | What it does for big areas | Default |
|---|---|---|
| Processes: | More tiles in parallel. Each used about 0.5-1.3 GB of RAM in testing; the automatic choice allows about 2 GB each. | About one less than your CPU cores, limited by memory |
| Re-process tiles that already have output | Leave it off so a restarted run continues where it stopped. | Off |
| Resolution (m): (Hillshade) | The grid holds at most 25 M cells (≈5 × 5 km at 1 m). Larger merged areas are coarsened automatically. | 1.0 |
| UTM zone: | *Auto – one zone for batch* keeps all tiles in one zone, so they line up. | Auto – one zone for batch |

## Notes and tips
- Measured in testing: 1-1.5 km tiles take about 5-15 s each for pullauta and about 0.5-1.3 GB of RAM. TODO: measure a full 10 × 10 km run (about 100 tiles) on a typical laptop and note the time and disk space.
- `work/` can get big. Clear it from **Work folder** when you're done.
- **Scale 1:7 500:** TODO. The app has **no map-scale setting** in v1.3.1. pullauta's output is the same whatever your print scale. Document how to use the output for 1:7 500 (symbol sizes and print dpi) once the planned scale option exists.
- **Size warnings:** v1.3.1 shows a run-time estimate next to **▶ Start**, so you can see roughly how long a big run will take before you start it. There's still no size warning except the hillshade coarsening. TODO: add here when a warning ships.
- **Downloading big areas:** a USGS "draw an area and download" start screen is on the main branch but not in a release yet. Document it when it ships.

## See also
[Map Generation](Map-Generation) · [Merge and Clip](Merge-and-Clip) · [Hillshade](Hillshade) · [FAQ and Troubleshooting](FAQ)
