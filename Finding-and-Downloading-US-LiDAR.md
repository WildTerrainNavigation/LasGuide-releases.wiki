# How US LiDAR finding and download works

How LasGuide finds LiDAR for an area in the United States, and how it downloads it reliably. This page is for anyone who wants to know how it works, including teams building their own LiDAR pipelines. LasGuide is a desktop app, free for non-commercial use. This page describes how LasGuide works. It doesn't include the app's source code.

For the step-by-step use of the finder in the app, see [Finding LiDAR](Finding-LiDAR).

## In plain words
- **You draw a box. LasGuide asks every free source that covers it, all at the same time:** the USGS (the national 3DEP program), NOAA Digital Coast, and the state programs of Kentucky, Pennsylvania and New York.
- **It suggests the best set (★):** the newest one you can download directly, then the densest. Sets that you can only order on a website are shown grayed out, with a link. You choose which set to download.
- **It downloads only your area whenever it can.** The USGS keeps a second copy of its LiDAR on Amazon's cloud, in a format called **EPT** (Entwine Point Tiles). With EPT, LasGuide fetches only the small pieces that touch your box, several at a time. That's usually much faster than the main USGS download server (rockyweb.usgs.gov), which only sends whole tiles.
- **If the fast copy fails, LasGuide uses the slower USGS server instead,** and tells you so. Downloads from that server pick up where they stopped, retry by themselves, and notice when the server goes quiet.
- **Every downloaded file is checked:** that it opens, that it sits where it should, and that its heights are in meters, not feet. → [Accuracy checks](Accuracy-Checks)

## Where to find it
**Files › Find LiDAR…**, or **Find LiDAR for an area** on an empty window. **Files › Check data sources…** (Expert) tests whether your computer can reach every source.

---

## For developers

### 1. Search: which sources, in what order
LasGuide searches every source that covers the box **at the same time**, one thread per source. One failing source never hides the others.

| Source | What LasGuide queries | What it gets |
|---|---|---|
| USGS 3DEP | The National Map (TNM) Access API, `tnmaccess.nationalmap.gov/api/v1/products`, with dataset *Lidar Point Cloud (LPC)*, format LAZ and the box, paged 500 items at a time | Every LAZ tile in the box, with its URL, size and bounding box |
| USGS 3DEP metadata | The 3DEP Elevation Index (WESM) on `index.nationalmap.gov`, layer 8, an envelope query | For each work unit: project, collection start and end dates, quality level (QL), spec, horizontal and vertical CRS |
| NOAA Digital Coast | The Data Access Viewer mission search, then each mission's tile index (`tileindex_*.gpkg` on NOAA's public S3 bucket, cached for 30 days) | Missions with year, QL and point spacing; per-tile extents and `.copc.laz` URLs |
| Kentucky (KyFromAbove) | The state's ArcGIS tile index service | Per-tile year and the S3 URL of each statewide phase (phases 2 and 3, `.copc.laz`) |
| Pennsylvania (PASDA) | PASDA's ArcGIS tile index (USGS PA 17 County 2024 QL1) | Whole `.laz` tile links |
| New York (NYS GIS) | The state's LAS index service, one *identify* request across all collections | Whole `.las` tile links |

How the USGS results become data sets:
- TNM tiles are grouped by **work unit**: the folder name before `/LAZ/` in each tile URL, for example `WI_Brown_2_2020`.
- The WESM attributes are joined on that work-unit name. That gives the year (from the collection end date), the QL and the CRS codes.
- A transient USGS failure (no connection, timeout, HTTP 5xx, unreadable JSON) is retried **once**, after 3 seconds. If the USGS still fails, the log says so, and the list is built from the other sources.
- When the USGS has answered, slower sources get a short grace period (NOAA 20 s, for its first tile-index fetch). After that they are skipped for this search.

### 2. Picking the newest set you can download directly
- **Duplicates removed:** two collections flown within a year of each other that cover at least 80% of the same part of the box are shown once. A typical case is NOAA's copy of a USGS collection. The better one is kept.
- **Ranking:** newest year first, then point density (from the QL, or from NOAA's point spacing), then the source (USGS, then NOAA, then state), then coverage of the box, then the smaller download.
- **Coverage:** a set that covers at least 90% of the box beats one that covers less. If no single set covers 90%, LasGuide recommends a combination: the best set for its part, plus the sets that fill the rest.
- **Order-only sets** (listed by NOAA or a state but not directly downloadable, such as NOAA's 2024 North Carolina statewide mission) are shown grayed out with a link to the website. They are never recommended. If one is newer than the recommended set, the reason says *newest you can download*.
- **Cloud copies first:** once LasGuide knows which USGS sets have an EPT copy (see step 3), a set that only exists as whole tiles on rockyweb drops below any cloud set that covers the area.
- The ★ marks the recommendation. **The user still picks the set and presses Download.** The app never starts a download on its own.

### 3. EPT: yes, LasGuide uses the USGS 3DEP EPT copy
LasGuide reads the public USGS EPT bucket at `s3-us-west-2.amazonaws.com/usgs-lidar-public/` directly over HTTPS. It uses plain Python (HTTP requests, laspy with the lazrs decoder, and pyproj). **It doesn't use PDAL or Entwine.**

**Finding the EPT copy for a TNM data set** (runs in the background while the list is shown; ⚡ marks the hits):
1. It tries these names, in order: the work unit (from the tile URLs), then the TNM data set key, then the project name. It skips names like *legacy*.
2. For each name, it fetches `<name>/ept.json`. A 403 or 404 means there is no copy under that name. It accepts only `dataType` LAZ with a JSON hierarchy.
3. **S3 names are case-sensitive, and TNM's names often differ in case** (`TN_MEMPHIS_2011` vs `TN_Memphis_2011`). When no exact name exists, LasGuide lists the bucket's top-level folders once per session (ListObjectsV2 with `delimiter=/`, following continuation tokens), caches the list, and matches the names ignoring case.

**Downloading only the box:**
1. The box (longitude and latitude) is converted to the EPT's own coordinate system, read from `ept.json` (`srs.wkt`, or authority plus code). The box edges are densified so the converted box isn't too small.
2. The octree is walked from `ept-hierarchy/0-0-0-0.json`. A sub-hierarchy page (a node marked `-1`) is fetched **only when its bounds touch the box**. The result is every node with points that touches the box. The point counts give a size estimate (about 13 bytes per point) before anything is downloaded.
3. The matching `ept-data/<D-X-Y-Z>.laz` nodes are downloaded with **6 parallel threads**, one HTTP session, a 10 s connect and 60 s read timeout, and **4 retries per node** with exponential back-off (2, 4, 8, 16 s, with jitter).
4. **Resume per node:** each node is written to a `.part` file, renamed when it's complete, and kept in a cache folder for that data set and box. A cancelled or failed download fetches only the missing nodes next time. The cache is deleted once the tiles are written.
5. Each node is decoded, its points are cropped to the exact box (or to a park outline), and the points are written to **2 × 2 km tiles** as LAS 1.4, point format 6, `.laz`. Classification, returns, intensity, scan angle, GPS time, user data, point source ID, the overlap flag and the scanner channel are kept.

**Coordinates from EPT:**
- Inside the US, the tiles are written in **NAD83(2011) / UTM** for the box's zone. Heights are NAVD88 in meters when WESM gives a vertical CRS. EPT heights are already in meters, so they are copied unchanged.
- The USGS made its EPT copies from the NAD83(2011) tiles with a zero-shift NAD83(2011) → WGS 84 step (also PROJ's default). So LasGuide treats the EPT longitude and latitude as NAD83(2011) and applies **only the map projection, with no datum shift**.
- Checked against the original USGS tile, this gives back the USGS coordinates: median difference 0.45 cm, maximum 1.2 cm, which is the rounding of the two files.
- Applying a "true" WGS 84 → NAD83(2011) shift (about 1.3 m in Wisconsin, 2020) would move the points *away* from the USGS tiles, so LasGuide doesn't do it.

**If the EPT download fails for any reason** (no copy, a missing hierarchy page or node, retries used up), LasGuide falls back to the whole USGS tiles from rockyweb by itself. The log line says *the fast Amazon copy failed (…); downloading the USGS tiles instead*, and the window says so too.

### 4. Whole tiles from rockyweb.usgs.gov (the fallback)
On our test machine, rockyweb sent about 120 KB/s (October 2026). It often drops the first TLS handshake, and sometimes stops sending in the middle of a file. LasGuide works around this:
- **One tile at a time**, streamed in 64 KB chunks, with a 10 s connect timeout.
- **Resume with HTTP Range:** each tile is written to `<name>.part`. A retry asks for `Range: bytes=<have>-`.
  - If the server ignores the Range (sends a 200) or starts at the wrong byte, LasGuide truncates the file and starts over.
  - A **416** isn't retried blindly. If the `.part` already matches the server's size (from `Content-Range: */N`, or a HEAD request), the tile is complete. Otherwise the partial file is stale: it is deleted and the tile restarts from byte 0, and that same Range is never asked for twice.
- **The server's size wins over the catalog's size.** TNM's `sizeInBytes` can be out of date, so the totals are corrected from `Content-Range` or `Content-Length`. A file that is shorter than expected is retried; one that is longer is deleted and restarted.
- **Stall detection:** if no bytes arrive for 30 s (the socket read timeout, or only empty keep-alive chunks), LasGuide drops the connection and resumes with a Range request, up to 3 times per tile. Then it stops with a clear message and keeps the finished part, so **Retry** resumes later.
- **Retries:** every other error, including TLS/SSL failures and connection resets, is retried 4 times with exponential back-off (about 2, 4, 8 and 16 s, ±20% jitter). Cancel works during the waits.
- **Already downloaded:** a final file whose size matches the catalog is skipped. One whose size doesn't match is turned back into a `.part` and checked against the server.
- **Integrity:** the USGS tiles come with no checksum that LasGuide can check. Instead, each finished file must open as LAZ and its first points must decode. A damaged file is deleted, so it is never resumed, and then reported.
- **Offer to switch:** if rockyweb runs under 500 KB/s for more than 10 s and an EPT copy exists, the window offers **Switch to fast download**.
- **Optional thinning** to 8, 4 or 2 points/m² after download, to save disk space.

### 5. NOAA and the state sources
- **NOAA Digital Coast and Kentucky:** the files are cloud-optimized (`.copc.laz`). LasGuide reads only the parts inside the box with HTTP range requests (laspy's COPC reader), retrying 2 times per file. Heights are converted to meters by the same rule as a file opened from disk: a vertical CRS in feet, GeoTIFF vertical units, or, with no vertical CRS, the XY unit when that is feet. Earlier builds copied NOAA heights unchanged, so a State Plane mission in feet came out 3.28 times too tall.
- **Pennsylvania (PASDA) and New York:** whole tiles are downloaded one at a time (2 retries each), then cropped to the box. Each whole tile is deleted once it has been read. PASDA replaces the USGS duplicate of the same collection because it's much faster. PASDA files need the LASzip backend to decode.
- Every source writes the same output: **2 × 2 km tiles in NAD83(2011) / UTM, heights NAVD88 in meters.**

### 6. After the download: reprojection and the feet check
The downloaded tiles go into the normal run. Before mapping, LasGuide checks the CRS and units of every file, the conversion accuracy, the footprint, the ground points, and whether the heights look like feet. It does the feet check by comparing a few ground heights with the Copernicus height model. → [Accuracy checks](Accuracy-Checks) and [Reproject to UTM](Reproject-to-UTM)

### 7. Sources by state
| Where | Source | What LasGuide queries | Website |
|---|---|---|---|
| All 50 states | USGS 3DEP | TNM Access API: `https://tnmaccess.nationalmap.gov/api/v1/products`<br>3DEP project index (WESM): `https://index.nationalmap.gov/arcgis/rest/services/3DEPElevationIndex/MapServer`<br>3DEP point clouds, EPT (Amazon): `https://s3-us-west-2.amazonaws.com/usgs-lidar-public/` | https://apps.nationalmap.gov/lidar-explorer/ |
| US coasts, Great Lakes, territories | NOAA Digital Coast | Data Access Viewer: `https://coast.noaa.gov/dataviewer/`<br>Coastal LiDAR files (Amazon): `https://noaa-nos-coastal-lidar-pds.s3.amazonaws.com/` | https://coast.noaa.gov/dataviewer/ |
| Kentucky | KyFromAbove | `https://kygisserver.ky.gov/arcgis/rest/services/WGS84WM_Services/KY_Data_Tiles_PointCloud_WGS84WM/MapServer` | https://kyfromabove.ky.gov/ |
| Pennsylvania (17 counties, 2024) | PASDA | `https://maps.pasda.psu.edu/ArcGIS/rest/services/pasda/USGS_PA_17County_D2024/MapServer` | https://www.pasda.psu.edu/ |
| New York | NYS GIS | `https://orthos.its.ny.gov/arcgis/rest/services/vector/las_indexes/MapServer` | https://gis.ny.gov/lidar |

For Canada, LasGuide also uses NRCan CanElevation and LidarBC. → [Finding LiDAR](Finding-LiDAR)

**Checking the sources:** **Files › Check data sources…** sends one short request to each service, all at the same time, with a 4 s connect and 6 s read timeout. It reports in plain words which services are up, slow (over 3 s) or down. LasGuide's tests fail if this table and the app's list of sources disagree.

### Tips for a nationwide (Mapant-style) pipeline
These come from what LasGuide learned the hard way:
- **Prefer EPT over rockyweb** wherever a copy exists, and fetch only the octree nodes you need. Fetch the hierarchy lazily: only the sub-pages that touch your area.
- **Map TNM work units to EPT names** using the folder before `/LAZ/` in the tile URLs. Fall back to a case-insensitive match against one bucket listing.
- **Don't apply a WGS 84 → NAD83(2011) datum shift to the USGS EPT data** if you want it to match the USGS tiles. Treat the longitude and latitude as NAD83(2011).
- For rockyweb, plan for **Range resume, stall timeouts, handling 416 responses and catalog sizes that are out of date.** Retry TLS handshake failures.
- **Check heights for feet**, especially in State Plane data with no vertical CRS.
