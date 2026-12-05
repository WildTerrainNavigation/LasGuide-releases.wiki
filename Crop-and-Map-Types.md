# Crop and map types

> **Select vs. Crop.** **Select** grabs an area and brings in the 2×2 km tiles that cover it, shown with a solid red outline (#d32f2f). **Crop** trims those tiles down to just what you need, shown with a dashed blue line (#1e6fd9), and anything outside it is left off the map.

![Two LiDAR tiles in v1.5.3, not yet run (dark gray file outlines). The crop is the dashed blue line; the ground outside it is dimmed](images/v153-select-vs-crop-map.png)
*Dashed blue (#1e6fd9) = crop area. Selected 2×2 km tiles are solid red (#d32f2f). Tiles not run yet are dark gray, a running tile is purple, a finished tile is green and a failed tile is magenta. The Output path in the full window is from the test capture.*

![The same view in the v1.5.3 main window, with Crop on in Expert mode. Taken from an earlier version (1.5.3); today's window looks different.](images/v153-select-vs-crop.png)
*Taken from an earlier version (1.5.3); today's window looks different.*

## Where downloads are saved

LiDAR from **Find LiDAR…** (USGS, NOAA, Kentucky, Pennsylvania, New York, NRCan and LidarBC) is saved in the same layout: a `USGS-LiDAR` folder in your home folder by default, then a subfolder for that project, as 2×2 km tiles. Those files stay there after they are added to the file list; **① Select area** picks which of them to map. European downloads use a separate `lidar` folder, not `USGS-LiDAR`. You can change the folder with **Save to** in the finder. Full details: [Finding LiDAR](Finding-LiDAR#where-downloads-are-saved).

## Crop area
First pick your tiles with **① Select area**. Then map toolbar › **② Crop area (optional)** (grayed out until tiles are selected), then **Box** (drag) or **Polygon** (click corners; double-click, Enter or click the first corner to finish).

![Drawing a crop polygon. Taken from an earlier version (1.3.3); today's window looks different.](images/v133-crop-draw.jpg)
*Taken from an earlier version (1.3.3); today's window looks different.*

- Only points inside are kept. The map and contours are blank outside the crop and outside your data.
- Your drawn crop always wins over the finder's search area. **Clear crop** clears both.
- **Clear crop and selection** drops everything picked at once: the polygon being drawn, the crop and the selected tiles. It's there in Simple mode too.
- **Files › New project…** starts over after asking. Nothing is deleted from disk.

![New project asks first; Cancel is the default. Taken from an earlier version (1.3.3); today's window looks different.](images/v133-new-project-warning.jpg)
*Taken from an earlier version (1.3.3); today's window looks different.*


### Step by step
![The map toolbar in 1.6.2, Expert mode on](images/map-toolbar-light.png)
*The map toolbar in 1.6.2, Expert mode on: basemap list and **Opacity** (70 %), the **Hillshade, Vegetation, Water** and **Cliffs** toggles, **No basemap**, the alignment check, **Zoom to your area**, **Pan**, **Box** / Polygon, **Crop**, **Clear crop**, **Undo crop** and **Clear all**. Taken from LasGuide 1.6.2 on a Linux test machine with sample data (Helsingborg). *

**1. Select your tiles with ① Select area, then press ② Crop area (optional) and pick Box or Polygon.** The map zooms to your files first. A note at the bottom of the map says what to do.

**2. Draw.**
- **Box:** left-click and drag.
- **Polygon:** click to add corners. A dashed line follows the pointer. Finish with a double-click, **Enter**, or a click on the first corner. **Backspace** removes the last corner. **Esc** or right-click cancels.
- **A polygon that crosses itself** keeps its corners: the crossing edges are drawn black with a yellow edge and the label reads "area: – (crosses itself)". Fix the corners and double-click to finish.

  ![A self-crossing crop polygon: the crossing edges black with a yellow edge, and "area: – (crosses itself)". Taken from an earlier version (1.4.4); today's window looks different.](images/v144-bowtie-area-label.jpg)
*Taken from an earlier version (1.4.4); today's window looks different.*


The area shows in m² or ha. A polygon needs at least 3 corners and its edges can't cross.

**3. Press ▶ Start.** Points are cropped to the exact shape (not just a rectangle around it). The crop area is saved with your settings and session.

**To start over:** **Clear crop and selection** on the map toolbar clears a polygon you're drawing and the files picked in the list. It asks before it removes a drawn crop area.

### Crop options
| Label | What it does | Default |
|---|---|---|
| Box / Polygon | The shape you draw | Box |
| Opacity | How strongly the map overlay (hillshade, map image) covers the basemap | 70 % |
| Hillshade toggle | Shows or hides the hillshade on the map. Grayed out until a hillshade exists | Remembered |
| Check alignment (crosshair) | Makes a quick hillshade and lays it over the basemap with the tile outlines, so you can see whether the files sit in the right place | – |

### Crop notes
- To pick the search area for [Finding LiDAR](Finding-LiDAR), drag with **① Select area** before adding any files.
- If the crop area is somewhere else (not over your files), the Merge/Crop tab says *"⚠ Your crop box is somewhere else (about N km from these files). Redraw?"* and Start stops before doing any work.
- Use the basemap list (OpenStreetMap, [MapAnt](MapAnt), Livelox events, and others) to see trails, roads or a reference orienteering map while you draw.

## Map type
Process options › **Map type**. New maps start at **Forest 1:7500 (ISOM)**. If the area is over 5 km² (the crop, the search area, or else the ticked tiles), LasGuide suggests **Forest 1:10000 (ISOM)** with a short note; you can change it any time. Once you pick a map type yourself, LasGuide does not change it again.

Under Map type is **Symbol set**: **Automatic** (the default) follows the map type — ISOM 2017-2 for forest maps, ISSprOM 2019-2 for Sprint 1:4000. You can also pick ISOM 2017-2 or ISSprOM 2019-2 for any map type; scale and contours stay as the map type sets them. LasGuide writes its own IOF symbol sets (not OpenOrienteering Mapper's bundled files). The set used is shown in the log, the Finished window and the map info file.

![Process options in v1.5.3, with Map type Forest 1:7500 (ISOM) and the Symbol set list open: Automatic (ISOM 2017-2), ISOM 2017-2 and ISSprOM 2019-2. Taken from an earlier version (1.5.3); today's window looks different.](images/v152-process-options.png)
*Taken from an earlier version (1.5.3); today's window looks different.*


| Map type | Contour interval | Symbols |
|---|---|---|
| Forest 1:7500 (ISOM) | 5 m | 150 % enlargement (the default for new maps) |
| Forest 1:10000 (ISOM) | 5 m | 100 % (suggested when the area is over 5 km²) |
| Forest 1:15000 (ISOM) | 5 m | ISOM 2017-2 at 1:15000 |
| Sprint 1:4000 (ISSprOM) | 2.5 m | ISSprOM 2019-2 at sprint size |

Typing your own interval sets the map type to Custom. The legend lists each ISOM or ISSprOM number and name once (for example "101 Contour").

The basemap list above the map can show OpenStreetMap, [MapAnt](MapAnt) orienteering maps, **Livelox events (world)**, or [LiDAR availability](LiDAR-availability), so you can compare with the area you are drawing.

## Lakes and ponds
After each run, water found in the LiDAR is shown in blue (**Water (detected)** layer). No contours or open land are drawn on water. Detection is on by default (Map tab, advanced: **Detect lakes and ponds**). See [Export to OOM](Export-to-OOM).

## See also
[Merge and crop](Merge-and-Crop) · [Finding LiDAR](Finding-LiDAR) · [Export to OOM (.omap)](Export-to-OOM)
