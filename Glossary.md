# Glossary

Plain-words definitions of the terms used in LasGuide. LasGuide is free for non-commercial use. Site: [lasguide.app](https://lasguide.app).

Terms are grouped by topic. Items marked **Coming in a later version** are greyed in the app and do not work yet. Where a setting changes the saved map and where it only changes the preview is explained in [Analysis Suite](Analysis-Suite#what-changes-the-saved-map).

## LiDAR and point clouds

| Term | Meaning |
|---|---|
| **LiDAR** | Airborne laser scanning. A plane or drone measures millions of points (ground, vegetation, buildings) that are used to make terrain models and maps. |
| **Point cloud** | The set of measured points. Each point has an X, Y and height (Z), and a class. |
| **LAS / LAZ** | The standard file formats for LiDAR point clouds. LAZ is the compressed version. LasGuide reads both (`.las`, `.laz`, any letter case). |
| **Point class** | A number on each point saying what it is: 2 = ground, 3–5 = low, medium and high vegetation, 6 = building, 7 = low noise, 9 = water. **Count point classes** in Info / CRS lists them. |
| **Point density / pulse density** | How many LiDAR points (or laser pulses) fall in a square metre. Higher density usually gives finer vegetation and ground detail. The **LiDAR quality** readout shows pulse and ground density. |
| **Ground density and ground-under-canopy reach** | How many points hit bare ground, and how much of the forest the laser got through to the ground. Low reach means the ground model under dense trees is less certain. |
| **Leaf-on / leaf-off** | Whether the survey was flown with leaves on the trees or off. Leaf-off data usually has more ground points under deciduous forest. The quality readout gives a hint when GPS time is present. |
| **Quality level (QL)** | A USGS label for LiDAR density and accuracy (QL0 and QL1 are denser than QL2 and QL3). Shown when you choose a US dataset. |
| **Tile (block)** | A 2×2 km square of LiDAR. **① Select area** brings in the tiles your box touches; big single files are cut into tiles of the same size. LasGuide maps them one by one and merges them. |
| **Find LiDAR** | The panel that searches for open LiDAR for an area you draw (US, Canada, and parts of Europe and the UK) and downloads it. See [Finding LiDAR](Finding-LiDAR). |
| **Crop** | Trimming the tiles down to just the area you need. Shown on the map as a dashed blue line; anything outside it is left off the map. |
| **Select** | Grabbing an area and bringing in the 2×2 km tiles that cover it. Shown on the map as a solid red outline. Select first, then Crop. |
| **Merge** | Joining several tiles into one file (Settings › Processing › Merge all tiles into one file). Downloaded Find LiDAR tiles are already joined automatically. |

## Coordinates and datums

| Term | Meaning |
|---|---|
| **CRS** | Coordinate reference system: how the X/Y/Z numbers map to places on Earth, and their units. |
| **EPSG code** | A standard ID for a CRS, for example `EPSG:2271` (Pennsylvania North, US feet) or `EPSG:32618` (UTM zone 18N). A compound code like `EPSG:6543+6360` combines a horizontal and a vertical CRS. |
| **UTM** | Universal Transverse Mercator: 60 zones, 6° wide, coordinates in metres. The map program works best in UTM. |
| **UTM zone, Forced zone and Hemisphere** | **UTM zone** is **Auto – one zone for batch** by default, so LasGuide picks the zone. Choose **Force zone** to set the zone number (**Forced zone**) and **Hemisphere** (N or S) yourself. In Settings › Processing those two fields are grey unless **Force zone** is chosen. |
| **State Plane (SPCS)** | The US state coordinate systems. Many states use feet. Montana's is in metres. |
| **ftUS (US survey foot)** | 1200/3937 m = 0.3048006096 m. Used in most US State Plane LiDAR. |
| **ft (international foot)** | Exactly 0.3048 m. Used by some states and counties. |
| **Datum** | The reference surface that coordinates or heights are measured from. **Target datum** in Processing is **Auto (keep the data's datum)** by default. |
| **NAD83** | A common North American horizontal datum. Reproject keeps the data on its own datum (NAD83 stays NAD83). |
| **NAVD88** | The North American vertical datum used for US heights (EPSG:5703 in metres, 6360 in US feet). |
| **Reproject** | Converting coordinates from one CRS to another, here to UTM in metres. On by default. |
| **PROJ network grids** | Optional online grids that make some datum shifts more exact. Off by default; slower. Settings › Network & data. |
| **Declination** | The angle between true north and magnetic north here today. **Declination…** shows how to turn the map to magnetic north in Mapper, after a `.omap` is saved. |

## Terrain: DEM, hillshade, contours and landforms

| Term | Meaning |
|---|---|
| **DEM** | Digital elevation model: a grid of heights. In LasGuide, **Generate DEM** writes a bare-ground grid (a DTM) as a GeoTIFF. |
| **DTM** | A DEM of bare ground only: the ground under the trees. This is what **Generate DEM** writes. |
| **DSM** | Digital surface model: a grid of the first surface the laser hits (tree tops, roofs), not bare ground. |
| **CHM / canopy height** | Canopy height model: DSM minus DTM, or a similar measure of how tall the vegetation is. The Advanced menu has **Canopy height** (needs a DEM and WhiteboxTools). |
| **GeoTIFF** | A TIFF image that carries its map coordinates, used for DEMs and some analysis layers. |
| **Hillshade** | A shaded relief picture made from a DEM, as if lit by the sun. Useful for seeing trails, knolls, ditches and earthbanks. **Multidirectional hillshade** lights it from several directions. A hillshade made in the file's own coordinate system is moved onto the map's coordinate system so it lines up. |
| **Slope** | How steep the ground is. The **Slope** layer helps you find steep ground, cliffs and earthbanks. |
| **Contours** | Lines joining points of equal height. The **Contour interval** is the height step between them: 5 m is the usual interval for ISOM forest maps; sprint types use 2.5 m. The Contours panel can pick 1, 2, 2.5, 5 or 10 m. ISOM 101. |
| **Index contour** | A thicker contour, usually every 5th line. ISOM 102. |
| **Form lines** | Extra dashed contours between the normal ones that show small terrain shapes. Drawn only where the slope needs them. Presets: **Off**, **Normal** (default), **Extra in flat areas**. ISOM 103. The **Form lines** check box is saved in the `.omap`. **Form line position** (where a form line sits between two contours) is **Coming in a later version**. |
| **Knolls (109 / 111)** | Small hills drawn as knoll symbols. They come from the map program (pullauta). **Knoll sensitivity** and the **Small knolls, depressions, pits and gullies** check box reach the saved `.omap`. |
| **Depressions, pits and gullies** | Small hollows in the ground. The **Depressions** tool highlights them. |
| **Cliffs** | Steep ground drawn as cliff symbols. **Cliff angle** sets how steep a slope has to be (default 35°, range 20–60). It is a template setting and is written into the saved map: only cliff ticks at least that steep are kept, drawn as 202. **Include cliffs** (Settings › Map defaults) turns them on or off in the map file. |
| **Boulders (204 / 205)** | Single boulders and boulder fields. **Boulder detection** is off to start. Sensitivity is 0–100 (default 50). **Small boulders** start from 0.8 m (ISOM's own minimum is 1 m). Found boulders are written as 204 and 205 from 2 m. |
| **Extra contours** | A template of extra fine contours (not an ISOM symbol). Greyed: **Coming in a later version**. |
| **Streams (304 / 305 / 306)** | Water channels found from where the land drains. **Seasonal streams from** is the area that drains to a dashed stream (1,000 m² to 50 ha, starting at **1 ha**). **Solid streams from** is where that stream turns solid (default **5 ha**, never below the seasonal start). **Minimum stream length** is 5–100 m in 5 m steps, **20 m** to start. The map rule can ask for a longer line than the slider. A large stream is 304. A channel on low, flat ground is 305. A small channel high on a hill is 306. |
| **Marsh (308)** | Wet open ground. **LiDAR marsh** is found from low returns and flat, low ground; one sensitivity from 1 to 10 (6 is the usual start). OpenStreetMap wetlands stay a second 308 source, still marked for a field check. A setting of 0 removes marsh from the last run. |
| **Lakes and ponds (blue water)** | Flat class-9 and low-return areas drawn as water. Contours stop at the shoreline. |

## Vegetation

| Term | Meaning |
|---|---|
| **Vegetation classes** | ISOM / ISSprOM sort ground cover by how much it slows you down. **401** open land; **402** open land with scattered trees; **403** rough open land; **404** rough open land with scattered trees; **405** forest, runnable; **406** slow running; **407** slow running, good visibility; **408** walk; **409** walk, good visibility; **410** fight; **411** fight / no-go (the Expert tick **Add Fight / no-go as ISOM 411 on the map** writes the darkest band as 411). |
| **Forest density** | How thick the lower vegetation is to run through. Three density cuts: Runnable forest (405), Slow running (406), Walk (408) and Fight (410), default 30 / 60 / 85. A fixed legend above the bar always shows the four words with the ISOM code underneath in grey; on a narrow panel it uses two rows of two so every word stays whole. A **Green opacity** slider (default 70 %) sets how strongly the greens cover the map. The density cuts change the saved map. Fight reaches the `.omap` only when **Add Fight / no-go as ISOM 411 on the map** is on. |
| **Canopy** | The tree crowns. **Canopy cover** is the marker where forest starts (default 70). It is saved, and it drives the open-land edge written into the `.omap`. **Rough open land with scattered trees (404)** is saved: 404 on rough open land, 402 only on open land. |
| **Scattered trees (402 / 404)** | Official ISOM signs: 402 is open land with scattered trees, 404 is rough open land with scattered trees. The Tune tick **Rough open land with scattered trees (404)** writes 404 on rough open land (403) and 402 only on open land (401). |
| **Isolated trees (417)** | A single tall tree standing clear of the forest. The **Isolated trees** tick (Expert, Tune, off to start) is live: when it is on, Build map file draws ISOM 417 (prominent large tree) at each lone tree, and the preview shows the same. It needs LiDAR with vegetation classes. |
| **Fight / no-go (411)** | The darkest vegetation band, written as ISOM 411 only if you tick **Add Fight / no-go as ISOM 411 on the map** (Expert, off by default). |
| **Undergrowth** | Brambles, heather, low bushes or slash that slow you down but leave visibility good. |

## Map files and symbols

| Term | Meaning |
|---|---|
| **ISOM** | International Specification for Orienteering Maps (forest maps). LasGuide uses **ISOM 2017-2**. |
| **ISSprOM** | International Specification for Sprint Orienteering Maps. LasGuide uses **ISSprOM 2019-2**. The official scale is 1:4,000. 1:3,000 and 1:5,000 are also map types. |
| **ISOM / ISSprOM symbol numbers** | The official numbers for map signs, for example 101 contour, 103 form line, 109 / 111 knolls, 305 / 306 water channels, 308 marsh, 401 open land, 402 open land with scattered trees, 403 rough open land, 405–408 runnable to walk forest, 411 fight / no-go, 204 / 205 boulders, 521 buildings. |
| **Map type** | The map scale and style: Forest 1:7500 (the default), 1:10000 or 1:15000 (ISOM, 5 m contours), or Sprint 1:3000, 1:4000 or 1:5000 (ISSprOM, 2.5 m contours). |
| **Symbol set** | Which IOF symbol set is written. **Automatic** follows the map type. |
| **`.omap`** | The OpenOrienteering Mapper map file. **Make map** / **④ Build map file** writes it into the run folder. |
| **OOM / Mapper** | OpenOrienteering Mapper, the free editor where you finish the base map. |
| **`.ocd`** | The OCAD 12 map file. Written next to the `.omap` unless you turn **Also save .ocd (OCAD)** off. |
| **OCAD** | A commercial orienteering map editor. If the Symbol Box looks empty, use **Map → Symbol Set Conversion**. |
| **DXF** | A vector drawing format. The map program writes contours, form lines, knolls and so on as DXF to import into Mapper or OCAD. |
| **World file (`.pgw`)** | A small text file next to a PNG that tells Mapper or OCAD where the image sits on the map. |
| **Template** | A background picture added to the `.omap` / `.ocd`. The four **Templates** are **Hillshade**, **Map image**, **0.2 m contours** (a grey guide for fine landforms, not ISOM symbols) and **Field check notes** (a nearly blank layer for notes). The PNG and world files must stay beside the map file. The Templates choices are saved in the `.omap`. |
| **Buildings (521)** | ISOM 521. Buildings on a LasGuide map come from OpenStreetMap, downloaded in **② Extract map data**, not from a LiDAR building finder. Adding roofs found in the points to those buildings is **Coming in a later version**. |
| **Paint building blocks (experimental)** | An Expert-mode box (Settings › Map defaults, and shortened in Process options) that paints building blocks onto the **map image**. It is not saved in the `.omap`. |

## Programs and data sources

| Term | Meaning |
|---|---|
| **pullauta (the map program)** | Also called KP (Karttapullautin). KP is the LiDAR analysis that builds the map from the point cloud. The program LasGuide runs to build the orienteering map (contours, vegetation, cliffs) from LiDAR. It is a separate program under the GPL-3.0, credited in [About](About). The first run may download it (needs internet once); Settings › Tools shows whether it is found and has **Download latest**. |
| **WhiteboxTools** | A separate terrain-tools package (from whiteboxgeo.com) used for some analysis, notably **Contours** and the **Advanced ▾** items. It is not bundled; Settings › Tools has **Set up…** and **Locate a copy…**. Advanced Whitebox parameters write tool output files; they do not change symbols in the saved `.omap`. |
| **MapAnt** | Ready-made orienteering maps, shown as a comparison basemap over OpenStreetMap. Credited on the map and in About. They are not LiDAR downloads. See [MapAnt maps](MapAnt). |
| **OpenStreetMap (OSM)** | The map data used for **② Extract map data** (roads, paths, buildings and water) and for the basemap. Data © OpenStreetMap contributors (ODbL). |
| **Livelox** | A site that lists orienteering events. Find LiDAR can show **Livelox events in this area** (or near a park) once you have set an area. Event data from livelox.com. |
| **Basemap** | The picture under the map: OpenStreetMap, MapAnt, LiDAR availability, or **None** (the **Basemap** picker on the map toolbar). |
| **Show: checkboxes** | The row above the map that turns Hillshade, Vegetation, Slope, Water, Streams and Cliffs on or off. A click redraws the picture at once, changes only what you see and never the map file, and is saved with the project. |

## The window and the workflow

| Term | Meaning |
|---|---|
| **Beginner (Expert mode: Off)** | The **Expert mode** switch, turned off. Older pages call this **Basic** or **Simple**. It goes from LiDAR to a map with safe defaults. The step bar is **Find LiDAR**, **Extract map data**, **Make map**, **Adjust map** and **Output**. The run does not pause to tune. |
| **Expert mode** | The **Expert mode** switch, turned on. It shows every step, pauses after LiDAR analysis, and shows the analysis tools. |
| **Step bar** | The row under the top menus. Basic: **Find LiDAR** › **Extract map data** › **Make map** › **Adjust map** › **Output**, then **Declination…** and **Output files**. Expert: **① Select area** › **② Extract map data** › **③ LiDAR analysis** › **④ Build map file**, then **Scale**, the symbol set, **Declination…** and **Output files**. |
| **LiDAR analysis (③)** | The step that prepares the data (reproject, merge, crop, hillshade, terrain). In Expert mode it pauses afterwards so you can use the analysis tools before **Make map**. |
| **Make map** | The button that builds the map file. It stays grey until LiDAR analysis has finished successfully for the current files and area. |
| **Run progress** | The chips in the left panel (**Info**, **Reproject**, **Merge**, **Crop**, **Hillshade**, **Map terrain**, **Map**) that show each preparation step's state. **Map terrain** is the DEM step. |
| **Process options** | The panel with the Map tab and the Expert tabs (Reproject, Merge / Crop, Hillshade, Raster DEM). |
| **Analysis Suite** | The Make map adjusters: Tune sliders, Compare, and the tool rows for vegetation, streams, cliffs, and the rest. KP (pullauta) is the LiDAR analysis that builds the map, and it is not the analysis suite. See [Analysis Suite](Analysis-Suite). |
| **Compare ◧** | Side-by-side views inside the main window. The left pane starts as **Original** (the reference map) and the right as **Live (your settings)**. **Linked** keeps pan and zoom together. The wheel zooms the right pane about the pointer. **⇄** swaps the pictures, captions and dropdowns. |
| **Original** | Compare's left pane: the reference map. |
| **Live (your settings)** | Compare's right pane: the map with the settings you are looking at now. |
| **Highlight changes** | Marks what changed between the Compare panes. |
| **Show raw** | Shows the reference picture pixel for pixel. It starts off. |
| **Tune** | The right-hand pane. Vegetation stays pinned. **Save for Make map** and **Revert** sit in the Tune bar. |
| **Revert** | Restores the sliders from when Tune was opened, or from the last **Save for Make map**, and refreshes the markers and the preview. **Nothing to revert** means there is nothing to go back to. |
| **Help Guide** | The short reminder of the workflow. A longer walkthrough is [The workflow](Workflow). |
| **Layers** | The right-hand panel with the layer ticks, opacity sliders and the analysis controls. |
| **Settings window** | **Files › Settings…**: seven tabs, with OK, Apply, Cancel and Reset to defaults pinned at the top. See [Settings and options](Settings-and-Advanced-Options). |
| **Default output folder** | The folder a new project starts with (Settings › Folders & saving). |
| **Work offline** | Turns off update checks and new map-data downloads. Maps can still be made from LiDAR already on your computer. |
| **`.lgd` project** | The small file **Files › Save project…** writes: how you set the job up, not a copy of the points or the map. |
| **Results folder (Output)** | The folder set in **Output:** where maps, DEMs and hillshades are written. **Output files** reopens the last run's finished files. |
| **Finished window** | The window shown after a run, listing the output files. **Show results…** under Open recent reopens it. |
| **Coming in a later version** | The tip on greyed controls that do not work yet: Form line position, Extra contours and roofs. Boulder detection and Isolated trees are not on this list. |
| **Gatekeeper** | The macOS check that blocks unsigned apps on first open (right-click → **Open**). |
| **SmartScreen** | The Windows check that warns about unsigned programs (**More info → Run anyway**). |

## See also
[Beginner step-through](Beginner-step-through) · [Help Guide](Help-Guide) · [Features and settings](Features-and-Settings) · [The workflow](Workflow) · [Analysis Suite](Analysis-Suite) · [Settings and options](Settings-and-Advanced-Options) · [US State Plane data](US-State-Plane-Data) · [FAQ](FAQ)
