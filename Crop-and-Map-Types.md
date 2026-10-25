# Crop and map types

## Crop area
Map toolbar › **Crop area**, then **Box** (drag) or **Polygon** (click corners; double-click, Enter or click the first corner to finish). You can draw it before adding any files.

![Drawing a crop polygon](images/v133-crop-draw.jpg)

- Only points inside are kept. The map and contours are blank outside the crop and outside your data.
- Your drawn crop always wins over the finder's search area. **Clear crop** clears both.
- **Clear crop and selection** (v1.3.4) drops everything picked at once: the polygon being drawn, the crop and the selected tiles. It's there in Simple mode too.
- **New project** (toolbar) starts over after asking. Nothing is deleted from disk.

![New project asks first; Cancel is the default](images/v133-new-project-warning.jpg)

## Map type
Map tab › **Map type**:

| Map type | Contour interval | Symbols |
|---|---|---|
| Forest 1:10000 (ISOM) | 5 m | 100 % |
| Forest 1:7500 (ISOM) | 5 m | 150 % enlargement |
| Sprint 1:4000 (ISSprOM) | 2.5 m | sprint size |

Typing your own interval sets the map type to Custom.

## Lakes and ponds
After each run, water found in the LiDAR is shown in blue (**Water (detected)** layer). No contours or open land are drawn on water.
