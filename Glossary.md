# Glossary

Short definitions used in LasGuide 1.5.6. The app is free for non-commercial use. Site: [lasguide.app](https://lasguide.app).

| Term | Meaning |
|---|---|
| **LAS / LAZ** | The standard file format for LiDAR point clouds. LAZ is the compressed version. LasGuide reads both (`.las`, `.laz`, any letter case). |
| **LiDAR** | Airborne laser scanning. Millions of measured points (ground, vegetation, buildings) used to make terrain models and maps. |
| **Point class** | A number on each point saying what it is: 2 = ground, 3–5 = low/medium/high vegetation, 6 = building, 7 = low noise, 9 = water. **Count point classes** in Info / CRS lists them. |
| **Point density** | How many LiDAR points fall in a square metre. Higher density usually gives finer vegetation and ground detail. |
| **CRS** | Coordinate reference system: how the X/Y/Z numbers map to places on Earth, and their units. |
| **EPSG code** | A standard ID for a CRS, for example `EPSG:2271` (Pennsylvania North, US feet) or `EPSG:32618` (UTM zone 18N). A compound code like `EPSG:6543+6360` combines a horizontal and a vertical CRS. |
| **UTM** | Universal Transverse Mercator: 60 zones, 6° wide, coordinates in metres. The map program works best in UTM. |
| **State Plane (SPCS)** | The US state coordinate systems. Many states use feet. Montana's is in metres. |
| **ftUS (US survey foot)** | 1200/3937 m = 0.3048006096 m. Used in most US State Plane LiDAR. |
| **ft (international foot)** | Exactly 0.3048 m. Used by some states and counties. |
| **NAD83** | A common North American horizontal datum. Reproject keeps the data on its own datum (NAD83 stays NAD83). |
| **NAVD88** | The North American vertical datum used for US heights (EPSG:5703 in metres, 6360 in US feet). |
| **Reproject** | Converting coordinates from one CRS to another, here to UTM in metres. On by default. |
| **DEM** | Digital elevation model: a grid of heights. In LasGuide, **Generate DEM** writes a bare-ground grid (a DTM) as a GeoTIFF. |
| **DTM** | A DEM of bare ground only — the ground under the trees. This is what **Generate DEM** writes. |
| **DSM** | Digital surface model: a grid of the first surface the laser hits (tree tops, roofs), not bare ground. |
| **CHM / canopy height** | Canopy height model: DSM minus DTM, or a similar measure of how tall the vegetation is. The Advanced menu has **Canopy height** (needs a DEM and WhiteboxTools). |
| **GeoTIFF** | A TIFF image that carries its map coordinates, used for DEMs and some analysis layers. |
| **Hillshade** | A shaded relief picture made from a DEM, as if lit by the sun. Useful for seeing trails, knolls, ditches and earthbanks. |
| **The map program (pullauta)** | The program LasGuide runs to build the orienteering map (contours, vegetation, cliffs) from LiDAR. It is a separate program under GPL-3.0. The credit is in [About](About). The first run may download it (needs internet once). |
| **WhiteboxTools** | A separate tools package (from whiteboxgeo.com) used for some analysis, notably **Contours** and the **Advanced ▾** items. It is not bundled; **Whitebox setup** / **Download WhiteboxTools…** fetches it once. **Contours** shows a small **WBT** mark. In 1.5.6, Advanced Whitebox parameters write tool output files; they do not change symbols in the saved `.omap`. |
| **Tile (block)** | A 2×2 km square of LiDAR. **① Select area** brings in the tiles your box touches; big single files are cut into tiles of the same size. LasGuide maps them one by one and merges them. |
| **Contour interval** | The height step between contour lines. 5 m is the usual interval for ISOM forest maps; sprint types use 2.5 m. |
| **Form lines** | Extra dashed contours between the normal ones that show small terrain shapes. Drawn only where the slope needs them. Presets: **Off**, **Normal** (default), **Extra in flat areas**. |
| **Knolls (109 / 111)** | Small knoll symbols in the saved `.omap`. They come from the map program (pullauta) at a fixed sensitivity (0.6). The Expert knoll slider is preview / Compare only in 1.5.6; it does not change those saved knolls. |
| **Index contour** | A thicker contour, usually every 5th line. |
| **Canopy** | The tree crowns. The canopy slider sets where open ground (ISOM 401) becomes forest (405–408) in the preview. Default edge: 70. Preview / Compare only in 1.5.6. |
| **Undergrowth / forest density** | How thick the lower vegetation is to run through. The density slider splits ISOM 405, 406 (slow running) and 408 (walk). Defaults: 30 and 60. |
| **ISOM** | International Specification for Orienteering Maps (forest maps). LasGuide uses **ISOM 2017-2**. |
| **ISSprOM** | International Specification for Sprint Orienteering Maps. LasGuide uses **ISSprOM 2019-2** at 1:4,000 and 1:5,000. |
| **ISOM / ISSprOM symbol codes** | The official numbers for map signs, for example 101 contours, 103 form lines, 109/111 knolls, 401 open land, 402 open land with scattered trees, 403 rough open land, 405–408 runnable to walk forest, 411 fight/no-go, 308 marsh, 204/205 boulders, 521 buildings. |
| **Open land with scattered trees (402)** | An official ISOM sign. In 1.5.6 the **402** tick is preview / Compare only; it is not written to the saved `.omap`. Open yellow on the saved map is 403. |
| **Isolated trees** | An Expert tick. In 1.5.6 it is preview / Compare only, and is not written to the saved `.omap`. |
| **World file (`.pgw`)** | A small text file next to a PNG that tells Mapper or OCAD where the image sits on the map. |
| **DXF** | A vector drawing format. The map program writes contours, form lines, knolls and so on as DXF to import into Mapper or OCAD. |
| **`.omap`** | The OpenOrienteering Mapper map file. **Make map** / **④ Build map file** writes it into the run folder. |
| **`.ocd`** | The OCAD 12 map file. Written next to the `.omap` unless you turn **Also save .ocd (OCAD)** off. |
| **OOM / Mapper** | OpenOrienteering Mapper, the free editor where you finish the base map. |
| **OCAD** | A commercial orienteering map editor. If the Symbol Box looks empty, use **Map → Symbol Set Conversion**. |
| **OpenStreetMap (OSM)** | The map data used for **② Extract map data** (roads, paths, buildings and water) and for the basemap. Buildings on a LasGuide map come from this download, not from a LiDAR building finder. Data © OpenStreetMap contributors (ODbL). |
| **Preview square** | The adjustable square on the map. In 1.5.6, moving vegetation, knoll, water or cliff sliders, or the 402 and isolated-trees ticks, redraws only this square (and Compare). That is a preview: it does not change the saved map file. Sizes: 200, 400, 600 (default) or 800 m. |
| **Compare ◧** | Side-by-side views of two layers. **Linked** keeps pan and zoom together. **Tune…** opens the Vegetation and Slope bars. |
| **Livelox** | A site that lists orienteering events. Find LiDAR can show **Livelox events in this area** (or near a park) once you have set an area. |
| **Quality level (QL)** | A USGS label for LiDAR density and accuracy (QL0/QL1 denser than QL2/QL3). Shown when you choose a US dataset. |
| **Declination** | The angle between true north and magnetic north here today. **Declination…** shows how to turn the map to magnetic north in Mapper, after a `.omap` is saved. |
| **Simple / Expert mode** | The **Expert mode** switch. Off (Simple) goes from LiDAR to a map with safe defaults, in five tasks. On shows every step, pauses after LiDAR analysis, and shows the analysis tools. |
| **Step bar** | The row under the top menus. Simple: **Find LiDAR** › **Extract map data** › **Make map** › **Adjust map** › **Output**, then **Declination…** and **Map files**. Expert: **① Select area** › **② Extract map data** › **③ LiDAR analysis** › **④ Build map file**, then **Scale**, the symbol set, **Declination…** and **Map files**. |
| **Run progress** | The chips in the left panel (**Info**, **Reproject**, **Merge**, **Crop**, **Hillshade**, **Map terrain**, **Map**) that show each preparation step's state. **Map terrain** is the DEM step. |
| **Results folder (Output)** | The folder set in **Output:** where maps, DEMs and hillshades are written. **Map files** reopens the last run's finished files. |
| **Gatekeeper** | The macOS check that blocks unsigned apps on first open (right-click → **Open**). |
| **SmartScreen** | The Windows check that warns about unsigned programs (**More info → Run anyway**). |

## See also
[Cheat sheet](Cheat-Sheet) · [Features and settings](Features-and-Settings) · [The workflow](Workflow) · [US State Plane data](US-State-Plane-Data) · [FAQ](FAQ)
