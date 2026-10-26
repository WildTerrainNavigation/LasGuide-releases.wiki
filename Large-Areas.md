# Large Areas

How to handle a typical club project: about **10 × 10 km**, mapped for **1:7 500** or 1:10 000.

> **Known limit:** areas bigger than about 5 × 5 km can be slow or fail. Keep each run to 5 × 5 km or smaller for now. On very large areas the map preview may say *image is too large to preview*; the map files are still made.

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
- **Scale 1:7 500:** Map tab → **Map type** → **Forest 1:7500 (ISOM, 150% enlargement)** sets pullauta's symbol scale to 0.75. The .omap export uses 1:7500 too. → [Map Generation](Map-Generation)
- **Size warnings:** a run-time estimate shows next to **▶ Start**. When you download with [Finding LiDAR](Finding-LiDAR), an area over 5 × 5 km or a download over 1 GB gets a size and time warning and a **Use a 1 km test area in the middle** button.
- **Downloading big areas:** a USGS "draw an area and download" start screen is on the main branch but not in a release yet. Document it when it ships.

## See also
[Map Generation](Map-Generation) · [Merge and Clip](Merge-and-Clip) · [Hillshade](Hillshade) · [FAQ and Troubleshooting](FAQ)
