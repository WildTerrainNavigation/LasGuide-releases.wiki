# MapAnt maps

MapAnt maps work well as a quick reference, and as a basemap in LasGuide while you decide what to map. They are ready-made orienteering maps, credited on the map and in About, and they are not LiDAR downloads.

Processing the raw LiDAR yourself is better when you want a map you can adjust. In LasGuide you choose the contour interval, the vegetation thresholds, the crop, and the latest survey — control you do not have over a ready-made MapAnt tile.

## Where to find it

The basemap list above the map, next to **Opacity**. Pick **MapAnt Spain**, **MapAnt Finland**, **MapAnt Switzerland**, **MapAnt Luxembourg**, **MapAnt Estonia** or **MapAnt New Zealand**. The chosen MapAnt layer zooms to that country (or to the selected area, if it lies in that country) and is drawn on top of OpenStreetMap at the Opacity slider, not on a white world map.

![MapAnt Spain, zoomed to the country and drawn over OpenStreetMap, with Portugal, France and North Africa still visible around it](images/mapant-spain-over-osm-map.png)
*MapAnt Spain over OpenStreetMap. MapAnt Spain (mapant.es) © MapAnt ES, CC BY 4.0. Derived from LiDAR-PNOA and BTN25 © Instituto Geográfico Nacional, and OpenStreetMap (ODbL).*

![MapAnt Switzerland in the basemap list, showing an orienteering map around Schwarzenburg](images/mapant-switzerland.png)
*MapAnt Switzerland around Schwarzenburg, used as a basemap in LasGuide. MapAnt Switzerland (mapant.ch) © MapAnt CH / OCAD AG, CC BY 4.0. Source data © swisstopo. Reprojected to Web Mercator by LasGuide.*

## How MapAnt is made

Most MapAnt projects use pullauta, the same map engine LasGuide runs, to turn national LiDAR into contours, cliffs and vegetation. Each project then adds roads, paths, water and buildings from national topographic maps or OpenStreetMap, using its own settings and often an older survey. That is why a LasGuide run on fresh LiDAR can look different, and more up to date, than the MapAnt map for the same forest.

| MapAnt | How it is made | What you can get from it |
|---|---|---|
| Finland ([mapant.fi](https://www.mapant.fi/about.php)) | pullauta, the original MapAnt (2016), plus National Land Survey topographic data | Map tiles (WMTS/WMS), PNG or KMZ export |
| Norway ([mapant.no](https://mapant.no/)) | pullauta and LAStools, plus Kartverket FKB data | Map tiles, georeferenced PNG export |
| Estonia ([MapAnt ee](https://routegadget.net/ee/about.php), beta) | pullauta (Rust version), merged with Land Board base maps | WMS, georeferenced PNG export. **MapAnt Estonia** is a basemap in LasGuide. |
| Spain ([mapant.es](https://mapant.es)) | pullauta and LAStools, plus BTN25, SIGPAC and OpenStreetMap | Map tiles, GeoTIFF, OpenOrienteering Mapper file, GeoJSON, and the raw pullauta output files |
| Sweden ([GoKartor](https://www.gokartor.se/licens/)) | pullauta for contours, finished in OCAD | Private non-commercial viewing; other use needs a licence |
| Switzerland ([mapant.ch](https://mapant.ch)) | OCAD, not pullauta, from swisstopo data | Map tiles, georeferenced tiles for OCAD |
| France ([mapant.fr](https://mapant.fr/blog/cassini-pour-les-nuls)) | Started with pullauta; now Cassini, a tool inspired by it | Map tiles |
| Luxembourg ([mapant.orienteering.lu](https://mapant.orienteering.lu/)) | pullauta; in LasGuide the tiles come from mapant.orienteering.lu | Map tiles. **MapAnt Luxembourg** is a basemap in LasGuide. |
| New Zealand ([omap.nz](https://omap.nz)) | pullauta | Map tiles. **MapAnt New Zealand** is a basemap in LasGuide. |
| Germany ([mapant-germany](https://github.com/grst/mapant-germany)) | pullauta | Map tiles (vector tiles, non-commercial licence). Not a basemap in LasGuide. |

The full list of projects is on [mapant.net](https://mapant.net/).

### Can LasGuide use MapAnt data in its analysis?

Not as input. LasGuide's analysis step needs a LiDAR point cloud, and no MapAnt site publishes one. MapAnt gives you a finished map, so in LasGuide it is a visual reference you compare by eye.

MapAnt Spain is the one exception that matches LasGuide's own files. Its Download menu offers the stored pullauta output: vegetation and cliff images and contour DXF files, the same kinds of file a LasGuide run writes. You can open those next to your own run to cross-check contours and vegetation. Spain's settings and survey year will differ from yours, so treat it as a second opinion, not ground truth.

## Credits

The MapAnt layers in LasGuide are licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), except where a project states otherwise. The same credit appears on the map and under **Privacy, data sources and licences** in [About](About):

- **MapAnt Spain** ([mapant.es](https://mapant.es)): © MapAnt ES. Derived from LiDAR-PNOA and BTN25 © Instituto Geográfico Nacional, and OpenStreetMap (ODbL).
- **MapAnt Finland** ([mapant.fi](https://mapant.fi)): laser scanning and Topographic Database data © National Land Survey of Finland (MML).
- **MapAnt Switzerland** ([mapant.ch](https://mapant.ch)): © MapAnt CH / OCAD AG; source data © swisstopo; reprojected to Web Mercator by LasGuide.
- **MapAnt Luxembourg**: tiles from mapant.orienteering.lu. Credit: Administration du cadastre et de la topographie (ACT). If the tiles cannot be loaded securely, the map says so and keeps the credit and the zoom.
- **MapAnt Estonia** (mapantee.gokartor.se): based on LiDAR and the Basic map © Estonian Land Board 2024. Reprojected to Web Mercator by LasGuide.
- **MapAnt New Zealand** (omap.nz): contains data sourced from the LINZ Data Service, licensed for reuse under CC BY 4.0. Reprojected to Web Mercator by LasGuide.

## Also in the basemap list

**Livelox events (world)** draws [Livelox](https://www.livelox.com/) orienteering events on OpenStreetMap, clustered by count (blue under 10, yellow under 100, red above). Clusters split as you zoom in; a click zooms to them, and a single event shows its name, date and a **View on Livelox** link. Until the worldwide events file has downloaded, or if it can't be, the layer shows the US events.

![Livelox events (world) in the basemap list, with colored clusters of event counts](images/livelox-world.png)
*Livelox events (world). Orienteering events: Livelox (livelox.com).*

The list also includes **OpenStreetMap** and **LiDAR availability**. → [LiDAR availability](LiDAR-availability)

## See also

[Finding LiDAR](Finding-LiDAR) · [Crop and map types](Crop-and-Map-Types) · [Getting started](Getting-Started) · [About](About)
