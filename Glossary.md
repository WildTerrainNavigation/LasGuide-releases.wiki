# Glossary

| Term | Meaning |
|---|---|
| **LAS / LAZ** | The standard file format for LiDAR point clouds. LAZ is the compressed version. The app reads both (`.las`, `.laz`, in any letter case). |
| **LiDAR** | Airborne laser scanning. Millions of measured points (ground, vegetation, buildings) used to make terrain models and maps. |
| **Point class** | A number on each point saying what it is: 2 = ground, 3-5 = low/medium/high vegetation, 6 = building, 7 = low noise, 9 = water. **Count point classes** in Info / CRS lists them. |
| **CRS** | Coordinate reference system: how the X/Y/Z numbers map to places on Earth, and their units. |
| **EPSG code** | A standard ID for a CRS, for example `EPSG:2271` (Pennsylvania North, US feet) or `EPSG:32618` (UTM zone 18N). A compound code like `EPSG:6543+6360` combines a horizontal and a vertical CRS. |
| **UTM** | Universal Transverse Mercator: 60 zones, 6° wide, coordinates in meters. pullauta works best in UTM. |
| **State Plane (SPCS)** | The US state coordinate systems. Many states use feet. Montana's is in meters. |
| **ftUS (US survey foot)** | 1200/3937 m = 0.3048006096 m. Used in most US State Plane LiDAR. |
| **ft (international foot)** | Exactly 0.3048 m. Used by some states and counties. |
| **NAVD88** | The North American vertical datum used for US heights (EPSG:5703 in meters, 6360 in US feet). |
| **Reproject** | Converting coordinates from one CRS to another, here to UTM in meters. |
| **DEM** | Digital elevation model: a grid of ground heights made from the ground points. |
| **Hillshade** | A shaded relief image made from the DEM, as if lit by the sun. It's used as a mapping template. |
| **pullauta / Karttapullautin** | A free program (GPL-3.0) that makes orienteering base maps (contours, vegetation, cliffs) from LiDAR. This app is a front end for it. |
| **Block** | A piece of about 2 × 2 km that LasGuide cuts a big file into before mapping. The blocks are merged back into one map in `OUT/merged/`. → [Large Areas](Large-Areas) |
| **Tile** | A 2×2 km square of LiDAR. **Select** brings in the tiles your area touches, LasGuide maps them one by one and merges them into one map in `OUT/merged/`. → [Large Areas](Large-Areas#how-tiles-become-one-map) |
| **Contour interval** | The height step between contour lines. 5 m is standard for ISOM forest maps. |
| **Form lines** | Extra dashed contours between the normal ones that show small terrain shapes. They're drawn only where needed. |
| **Index contour** | A thicker contour, usually every 5th line. |
| **ISOM** | International Specification for Orienteering Maps (forest maps, typically 1:15 000 or 1:10 000, with 1:7 500 allowed for some classes). |
| **ISSprOM** | International Specification for Sprint Orienteering Maps (1:4 000 or 1:3 000). |
| **World file (`.pgw`)** | A small text file next to a PNG that tells OCAD or OOM where the image sits on the map. |
| **DXF** | A vector drawing format. pullauta writes contours, form lines, knolls and so on as DXF to import into OCAD or OOM. |
| **Gatekeeper** | The macOS check that blocks unsigned apps on first open (right-click → Open). |
| **SmartScreen** | The Windows check that warns about unsigned programs (More info → Run anyway). |

## See also
[US State Plane data](US-State-Plane-Data) · [FAQ and Troubleshooting](FAQ)
