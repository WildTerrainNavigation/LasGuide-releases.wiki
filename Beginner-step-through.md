# Beginner step-through

Make a first map with **Expert mode: Off**. The switch is in the top bar, and the first launch opens with Expert mode off. Older pages call this Basic or Simple. LasGuide is free for non-commercial use. Site: [lasguide.app](https://lasguide.app).

The step bar is **① Select area**, **② Extract map data**, **③ LiDAR analysis** and **④ Build map file**, the same steps and names as Expert. It only shows fewer menus. Then **Declination…** and **Output files**. The map is finished with the default settings. **Make map** shows a preview of the map file; **Save** keeps it.

![First launch, Expert mode off](images/screens/basic-mode.png)

*First launch with Expert mode off. **How to start?** offers **Find area on map**, **Use my own LiDAR files** and **Find LiDAR for an area**.*

## 1. Start

Leave **Expert mode: Off**.

- **Find area on map** lets you zoom in, draw, or tick **Show parks** and click a park.
- **Use my own LiDAR files** adds `.laz` or `.las` files already on the computer.
- **Find LiDAR for an area** searches for public LiDAR and, where LasGuide can, downloads it.

**Output:** is where the results go. It is filled in when you add files.

## 2. Add the tiles

Open **Files › Add files…**, or finish a Find LiDAR download. The map moves to the files. Each file gets a row, and the **Use** box checks it in or out. A tile that has not been run is a dark gray outline. Click it, or drag a box, and the selection is a solid red outline.

![Beginner mode with four LiDAR tiles loaded](images/screens/beginner-tiles.png)

*Expert mode off, with four LiDAR tiles on the map. The step bar reads Select area, Extract map data, LiDAR analysis and Build map file.*

## 3. Extract map data, then make the map

Press **② Extract map data** if you want roads, paths, buildings and water from OpenStreetMap. It needs internet, and you can skip it.

Then press **Make map**. Feet and latitude/longitude files are reprojected to UTM in metres first. **Cancel** on the bottom bar stops the run. Finished tiles are kept.

With Expert mode off, LasGuide uses the default templates and saves the `.omap`, and the `.ocd` unless that was turned off.

## 4. Adjust the map, then open the output

**④ Build map file** is where the finished map file is written. **Output files** opens the finished files. To see the Finished window again later, use **Files › Open recent**, then the project, then **Show results…**.

![Beginner mode after the map is made](images/screens/beginner-done.png)

*Expert mode off, after the run. **Run completed** is shown, and **Output files** is the blue button. The picture is split, with **Vegetation**, **Slope** and **Streams** on.*

Then check the map in the field, and finish it in OpenOrienteering Mapper or OCAD.

Turn **Expert mode: On** and choose **Open tuning suite** (or **Back to tune** in the preview) when you want to tune the layers and use Compare.

## See also

[Getting started](Getting-Started) · [Simple mode](Simple-Mode) · [The workflow](Workflow) · [Help Guide](Help-Guide) · [Glossary](Glossary)
