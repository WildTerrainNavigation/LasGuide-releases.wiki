# Crop and map types

> **Select vs. Crop.** **Select** grabs an area and brings in the 2×2 km tiles that cover it, shown with a solid blue outline. **Crop** trims those tiles down to just what you need, shown with a dashed red-orange line, and anything outside it is left off the map.

![Select vs. Crop on the 2×2 km grid: the selected tile has a solid blue outline, the crop area is the dashed red-orange line; finished tiles are green, a running tile purple, a failed tile magenta and tiles not run yet dark gray](images/v139-tile-colours-2x2-grid.jpg)
*Blue = selected tile. Dashed red-orange = crop area. Both have a thin white edge so they show on aerial photos too.*

## Where downloads are saved

LiDAR from **Find LiDAR…** (USGS, NOAA, Kentucky, Pennsylvania, New York, NRCan and LidarBC) is saved in the same layout: a `USGS-LiDAR` folder in your home folder by default, then a subfolder for that project, as 2×2 km tiles. Those files stay there after they are added to the file list; **① Select area** picks which of them to map. European downloads use a separate `lidar` folder, not `USGS-LiDAR`. You can change the folder with **Save to** in the finder. Full details: [Finding LiDAR](Finding-LiDAR#where-downloads-are-saved).

## Crop area
First pick your tiles with **① Select area**. Then map toolbar › **② Crop area (optional)** (grayed out until tiles are selected), then **Box** (drag) or **Polygon** (click corners; double-click, Enter or click the first corner to finish).

![Drawing a crop polygon](images/v133-crop-draw.jpg)

- Only points inside are kept. The map and contours are blank outside the crop and outside your data.
- Your drawn crop always wins over the finder's search area. **Clear crop** clears both.
- **Clear crop and selection** drops everything picked at once: the polygon being drawn, the crop and the selected tiles. It's there in Basic mode too.
- **Files › New project…** starts over after asking. Nothing is deleted from disk.

![New project asks first; Cancel is the default](images/v133-new-project-warning.jpg)


### Step by step
![The map toolbar: basemap list, Opacity at 70 %, hillshade toggle, Check alignment, Fit, ① Select area (on), Box, ② Crop area (optional), Clear crop, Clear crop and selection, and the hint line under it](images/v139-map-toolbar.jpg)

**1. Select your tiles with ① Select area, then press ② Crop area (optional) and pick Box or Polygon.** The map zooms to your files first. A note at the bottom of the map says what to do.

**2. Draw.**
- **Box:** left-click and drag.
- **Polygon:** click to add corners. A dashed line follows the pointer. Finish with a double-click, **Enter**, or a click on the first corner. **Backspace** removes the last corner. **Esc** or right-click cancels.
- **A polygon that crosses itself** keeps its corners: the crossing edges are drawn black with a yellow edge and the label reads "area: – (crosses itself)". Fix the corners and double-click to finish.

  ![A self-crossing crop polygon: the crossing edges black with a yellow edge, and "area: – (crosses itself)"](images/v144-bowtie-area-label.jpg)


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
Process options › **Map type**:

![Process options in v1.5.2, with Map type Forest 1:10000 (ISOM), a complete Rerun… button, and contour interval 5 m](images/v152-process-options.png)


| Map type | Contour interval | Symbols |
|---|---|---|
| Forest 1:10000 (ISOM) | 5 m | 100 % (the default) |
| Forest 1:15000 (ISOM) | 5 m | OpenOrienteering Mapper's ISOM 2017-2 1:15000 set |
| Forest 1:7500 (ISOM) | 5 m | 150 % enlargement |
| Sprint 1:4000 (ISSprOM) | 2.5 m | sprint size |

Typing your own interval sets the map type to Custom. **Forest 1:15000 (ISOM)** uses OpenOrienteering Mapper's own ISOM 2017-2 1:15000 symbol set. The legend lists each ISOM number and name once (for example "101 Contour").

The basemap list above the map can show OpenStreetMap, [MapAnt](MapAnt) orienteering maps, **Livelox events (world)**, or [LiDAR availability](LiDAR-availability), so you can compare with the area you are drawing.

## Lakes and ponds
After each run, water found in the LiDAR is shown in blue (**Water (detected)** layer). No contours or open land are drawn on water. Detection is on by default (Map tab, advanced: **Detect lakes and ponds**). See [Export to OOM](Export-to-OOM).

## See also
[Merge and crop](Merge-and-Crop) · [Finding LiDAR](Finding-LiDAR) · [Export to OOM (.omap)](Export-to-OOM)
