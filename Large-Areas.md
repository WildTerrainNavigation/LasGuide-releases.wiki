# Large Areas

How to handle a typical club project: about **10 × 10 km**, mapped for **1:7 500** or 1:10 000.

From v1.3.6, big areas just work. LasGuide splits big files into blocks, maps the blocks side by side and merges them back into one map. You don't need to keep runs small or merge anything yourself.

## How tiles become one map
LasGuide works in tiles of 2×2 km, and you always get one map at the end.

1. **Select.** **① Select area** brings in every 2×2 km tile your box touches. LiDAR from **Find LiDAR…** is saved as 2×2 km tiles on a fixed grid.
2. **Crop (optional).** If you drew a crop area, the points are trimmed to it *before* mapping, so LasGuide doesn't map what you don't need. A polygon crop maps its surrounding box plus a small margin, and the finished map is then trimmed to the exact shape.
3. **Split big files.** Your own files that are bigger than 2.5 km on a side are cut into equal blocks of up to 2×2 km. Normal tiles go as they are.
4. **Map each tile.** pullauta maps one tile at a time. It looks at the neighbouring tiles along each edge, so the edges line up.
5. **Merge into one map.** When there are two or more tiles, LasGuide joins them into one seamless map in `OUT/merged/`: `merged.png`, `merged_vege.png` and the merged DXFs. The separate tile maps are kept too.
6. **The .omap** uses the one merged picture as its background.

Good to know:
- Only this run's tiles are merged, never older maps in the same output folder.
- Very big areas get a smaller `merged.png`, at most 16 000 pixels on the long side (about 6.8 km at 1:10 000), so it still opens in normal image viewers.
- LasGuide asks first before areas over 20 × 20 km or runs over about 1 hour.
- You don't need to merge anything yourself, and you don't need the **Merge** option in the Merge/Crop tab.

## Where to find it
There's no separate screen. Large areas use the normal flow: [Simple Mode](Simple-Mode) or [Advanced Mode](Advanced-Mode) with many tiles checked, or one big file.

## How it works
- **Split:** a file bigger than 2.5 km on a side is cut into equal blocks of about 2 × 2 km before mapping, with no thin slivers at the edges. Normal 1-1.5 km tiles go in as they are.
- **Map:** the blocks are mapped side by side, one per CPU core (fewer when memory is short). Each block looks at its neighbours, so the joins match.
- **Merge:** every run with two or more tiles or blocks ends with one map in `OUT/merged/`. Only this run's tiles are merged, never older maps in the same output folder. The separate tile maps are kept too.
- **.omap:** the OpenOrienteering Mapper file is saved automatically at the end of the run. From v1.3.7 it uses the one merged map picture as its background, so Mapper loads a single picture for the whole area instead of one per block. → [Export to OOM (.omap)](Export-to-OOM)

![Split and merge: one 6 × 6 km file cut into 9 blocks of 2 × 2 km, mapped and merged into one merged.png with no visible seams](images/v136-merged-quicklook.jpg)
*One 6 × 6 km file, cut into 9 blocks of 2 × 2 km, mapped and merged into one `merged.png`.*

![Before and after: v1.3.6 gave the .omap four background pictures, one per block; v1.3.7 gives it one, merged.png](images/v137-omap-template-before-after.png)
*The .omap background for a split area (a 4-block example). Left: v1.3.6, one picture per block. Right: v1.3.7, one picture for the whole area.*

## Steps
1. **Get the data.** Download tiles, or one big file. A 10 × 10 km area is about 100 one-km tiles (Montana), or about 45 tiles of 5 000 ft (North Carolina). [Finding LiDAR](Finding-LiDAR) does this for you.
2. **Add them all with Add LiDAR ▾ › Add folder…** (tick **Include subfolders** first if needed). Check the outlines on the map form one block with no gaps.
   ![Tile outlines on the map](images/gs-02-file-loaded.png)
   Each tile is drawn as an outline. Look for missing tiles before you start.
3. **Crop only to the competition area**, with a margin, if you don't need the whole block ([Merge and Crop](Merge-and-Crop)). You don't need **Merge**: the tiles are combined into one map at the end anyway.
4. **Check CPU cores to use:** the Map tab shows *Using N of M cores*. The app picks about one less than your CPU cores and fewer if memory is short, so you rarely need to change it (advanced options on the Map tab).
5. **Press ▶ Start.** For an area larger than 20 × 20 km, or a run that would take more than about 1 hour on your computer, LasGuide asks first (**Start anyway** or **Cancel**). The bottom bar shows tiles done, elapsed time and a rough time left. **Cancel** works at any point. Finished tiles are kept and skipped next time.
6. **Open the result.** The merged map is in `OUT/merged/`, and the `.omap` in a new `omap-<time>` folder in the output folder (the log shows its path). **Open output folder** in the Finished window takes you there. Open the `.omap` in OpenOrienteering Mapper and start mapping. The background map picture is already in place.

## What you get in OUT/merged/
| File | What it is |
|---|---|
| `merged.png` | Contours and the full map, with a world file. Very big areas get a smaller picture (at most 16 000 pixels on the long side) so it opens in normal image viewers. |
| `merged_vege.png` | Vegetation. |
| merged DXFs | Contours, cliffs and the other pullauta vectors for the whole area. |

## Options
| Label | What it does for big areas | Default |
|---|---|---|
| CPU cores to use: | More tiles or blocks in parallel. Each used about 0.5-1.3 GB of RAM in testing; the automatic choice allows about 2 GB each. | About one less than your CPU cores, limited by memory |
| Re-process tiles that already have output | Leave it off so a restarted run continues where it stopped. | Off |
| Resolution (m): (Hillshade) | The grid holds at most 25 M cells (≈5 × 5 km at 1 m). Larger areas are coarsened automatically. | 1.0 |
| UTM zone: | *Auto – one zone for batch* keeps all tiles in one zone, so they line up. | Auto – one zone for batch |

## Notes and tips
- **How long?** On our 8-core test computer, mapping a 10 × 10 km area (1.2 billion points) took about 8 minutes in 2 × 2 km blocks, and a 6 × 6 km area went from **Start** to a finished .omap in about 7 minutes. Your time depends on your cores and memory; the estimate next to **▶ Start** is worked out for your computer.
- **Preview:** the map preview shows very big maps too (a 24 000 × 24 000 pixel map takes about 15 s). The sharper zoomed-in preview is made for map pictures up to about 150 million pixels; bigger maps keep the normal preview when you zoom in.
- **.omap backgrounds:** after a split run, the .omap (v1.3.7 and newer) uses the single `merged.png` as its map picture. LasGuide copies it into the `omap-<time>` folder next to the .omap, with its world file (and its projection file when there is one). The log says *One map image for the whole area*. The hillshade and the 0.2 m detail contours are still one picture per block. If there is no usable merged map (for example only one block, or `merged.png` is older than the blocks or doesn't cover them), the .omap keeps one picture per block, as in v1.3.6.
- **Tile joins (v1.3.9):** contours in the .omap are joined across tile edges (gaps up to 3 m), and the merged 0.2 m template has no white line along the joins. After a merge, the log says whether any join has a gap. → [Accuracy checks](Accuracy-Checks)
  ![Contours at a tile edge in the .omap: stopped short before, joined after](images/v139-contour-join-before-after.jpg)
- **Over 20 × 20 km** works, but takes a long time.
- `work/` can get big. Clear it from **Work folder** when you're done. From v1.3.9 the run's working files are deleted after a successful run unless **Keep intermediate files** is ticked. → [Settings and Advanced Options](Settings-and-Advanced-Options#where-files-live)
- **Scale 1:7 500:** Map tab → **Map type** → **Forest 1:7500 (ISOM, 150% enlargement)** sets pullauta's symbol scale to 0.75. The .omap uses 1:7500 too. → [Map Generation](Map-Generation)
- **Downloading big areas:** when you download with [Finding LiDAR](Finding-LiDAR), an area over 5 × 5 km or a download over 1 GB gets a size and time warning and a **Use a 1 km test area in the middle** button.

## See also
[Map Generation](Map-Generation) · [Merge and Crop](Merge-and-Crop) · [Hillshade](Hillshade) · [Export to OOM (.omap)](Export-to-OOM) · [FAQ and Troubleshooting](FAQ)
