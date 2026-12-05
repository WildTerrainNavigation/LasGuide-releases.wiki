# Large areas

How to handle a typical club project: about **10 × 10 km**, mapped for **1:7 500** or 1:10 000.

Big areas just work. LasGuide splits big files into blocks, maps the blocks side by side and merges them back into one map. You don't need to keep runs small or merge anything yourself.

## How tiles become one map
LasGuide works in tiles of 2×2 km, and you always get one map at the end.

1. **Select.** **① Select area** brings in every 2×2 km tile your box touches. LiDAR from **Find LiDAR…** is saved as 2×2 km tiles on a fixed grid, in a project subfolder of `USGS-LiDAR` in your home folder by default (the same layout for USGS, NOAA, state and Canada sources). European downloads use a `lidar` folder instead. Those files stay there; the maps go to the Output folder. → [Finding LiDAR](Finding-LiDAR#where-downloads-are-saved)
2. **Crop (optional).** If you drew a crop area, the points are trimmed to it *before* mapping, so LasGuide doesn't map what you don't need. A polygon crop maps its surrounding box plus a small margin, and the finished map is then trimmed to the exact shape.
3. **Split big files.** Your own files that are bigger than 2.5 km on a side are cut into equal blocks of up to 2×2 km, with no thin slivers at the edges. Normal tiles go as they are.
4. **Map each tile.** pullauta maps the tiles side by side, one per CPU core (fewer when memory is short). Each tile looks at its neighbours along each edge, so the joins match.
5. **Merge into one map.** When there are two or more tiles, LasGuide joins them into one seamless map in the dated run folder: `merged/merged_map.png`, the matching vegetation picture and the merged DXFs. The separate tile maps are kept too.
6. **The .omap** is saved automatically at the end of the run. It uses the one merged picture as its background, so Mapper loads a single picture for the whole area. → [Export to OOM (.omap)](Export-to-OOM)

Good to know:
- Only this run's tiles are merged, never older maps in the same output folder.
- Very big areas get a smaller `merged_map.png`, at most 16 000 pixels on the long side (about 6.8 km at 1:10 000), so it still opens in normal image viewers.
- LasGuide asks first before areas over 20 × 20 km or runs over about 1 hour.
- You don't need to merge anything yourself, and you don't need the **Merge** option in the Merge/Crop tab.

![Split and merge: one 6 × 6 km file cut into 9 blocks of 2 × 2 km, mapped and merged into one map with no visible seams](images/v136-merged-quicklook.jpg)
*One 6 × 6 km file, cut into 9 blocks of 2 × 2 km, mapped and merged into one `merged_map.png`. This capture is from an earlier build; the current filename is `merged_map.png`.*

![Before and after: older builds gave the .omap four background pictures, one per block; current builds give it one, merged_map.png](images/v137-omap-template-before-after.png)
*The .omap background for a split area (a 4-block example). Left: one picture per block (older). Right: one picture for the whole area (current).*

## Where to find it
There's no separate screen. Large areas use the normal flow: [Simple mode](Simple-Mode) or [Expert mode](Advanced-Mode) with many tiles checked, or one big file.

## Steps
1. **Get the data.** Download tiles, or one big file. A 10 × 10 km area is about 100 one-km tiles (Montana), or about 45 tiles of 5 000 ft (North Carolina). [Finding LiDAR](Finding-LiDAR) does this for you.
2. **Add them all with Files › Add folder…** (tick **Include subfolders** first if needed). Check the outlines on the map form one block with no gaps.
![Tile outlines on the map after four tiles are added (Expert mode off)](images/gs-02-file-loaded-1-6-2.png)
*Tile outlines on the map after four tiles are added (Expert mode off). These are small synthetic test tiles near Helsingborg, used only to show the outlines. Taken from LasGuide 1.6.2 on a Linux test machine.*
   Each tile is drawn as an outline. Look for missing tiles before you start.
3. **Crop only to the competition area**, with a margin, if you don't need the whole block ([Merge and crop](Merge-and-Crop)). You don't need **Merge**: the tiles are combined into one map at the end anyway.
4. **Check CPU cores to use:** the Map tab shows *Using N of M cores*. The app picks about one less than your CPU cores and fewer if memory is short, so you rarely need to change it (advanced options on the Map tab).
5. **Press ▶ Start.** For an area larger than 20 × 20 km, or a run that would take more than about 1 hour on your computer, LasGuide asks first (**Start anyway** or **Cancel**). The bottom bar shows tiles done, elapsed time and a rough time left. **Cancel** works at any point. Finished tiles are kept and skipped next time.
6. **Open the result.** The merged map is `merged_map.png` in the `merged/` folder inside the dated run folder, and the `.omap` is in that same run folder (the log shows its path). **Open output folder** in the Finished window takes you there. Open the `.omap` in OpenOrienteering Mapper and start mapping. The background map picture is already in place.

## What you get in the run folder's `merged/`
| File | What it is |
|---|---|
| `merged_map.png` | Contours and the full map, with a world file. Very big areas get a smaller picture (at most 16 000 pixels on the long side) so it opens in normal image viewers. |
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
- **.omap backgrounds:** after a split run, the .omap uses the single `merged_map.png` as its map picture. LasGuide copies it into the `omap-<time>` folder next to the .omap, with its world file (and its projection file when there is one). The log says *One map image for the whole area*. The hillshade and the 0.2 m detail contours are still one picture per block. If there is no usable merged map (for example only one block, or `merged_map.png` is older than the blocks or doesn't cover them), the .omap keeps one picture per block.
- **Tile joins:** contours in the .omap are joined across tile edges (gaps up to 3 m), and the merged 0.2 m template has no white line along the joins. After a merge, the log says whether any join has a gap. → [Accuracy checks](Accuracy-Checks)
  ![Contours at a tile edge in the .omap: stopped short before, joined after](images/v139-contour-join-before-after.jpg)
- **Over 20 × 20 km** works, but takes a long time.
- `work/` can get big. Clear it from **Work folder** when you're done. The run's working files are deleted after a successful run unless **Keep working files** is ticked. → [Settings and options](Settings-and-Advanced-Options#where-files-live)
- **Scale 1:7 500:** Map tab → **Map type** → **Forest 1:7500 (ISOM, 150% enlargement)** sets pullauta's symbol scale to 0.75. The .omap uses 1:7500 too. → [Map generation](Map-Generation)
- **Downloading big areas:** when you download with [Finding LiDAR](Finding-LiDAR), an area over 5 × 5 km or a download over 1 GB gets a size and time warning and a **Use a 1 km test area in the middle** button.

## See also
[Map generation](Map-Generation) · [Merge and crop](Merge-and-Crop) · [Hillshade](Hillshade) · [Export to OOM (.omap)](Export-to-OOM) · [FAQ and troubleshooting](FAQ)
