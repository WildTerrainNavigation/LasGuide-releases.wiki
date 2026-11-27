# Finding LiDAR (US, Canada, Europe and the UK)

**View › Find LiDAR…** searches public LiDAR for the area you pick and, where LasGuide can, downloads it in the app. Only the sources that cover your area are asked.

In the United States and Canada the finder searches seven sources at the same time: **USGS 3DEP** and **NOAA Digital Coast** for the whole United States, the state programs of **Kentucky (KyFromAbove)**, **Pennsylvania (PASDA)** and **New York (NYS GIS)**, and **NRCan CanElevation** and **LidarBC** in Canada.

In Europe and the UK, the country is taken from the area you search. These download in the app with no account: **Switzerland**, **France**, **Germany** (North Rhine-Westphalia, Bavaria and Brandenburg), the **United Kingdom** (Scotland, and England plus its 1 m DTM; Wales is not covered), **Finland**, **Latvia**, **Estonia**, **Luxembourg**, **Czechia** and **Poland**. **Sweden** still needs a free Geotorget account to download, and **Denmark** a free Datafordeler API key (used for that session only, not saved). For the **Netherlands**, **Norway**, **New Zealand** and **Rhineland-Palatinate**, a result row opens the official download page.


In 1.5.5 the search stays on the rectangle you drew and uses the country under that rectangle (or the country you picked). **Cancel** stops the search instead of closing the window; **Back** returns to the previous step; **Continue** starts the search. A rectangle that crosses a border is searched for every country it touches. Where LasGuide has no source, the line says "No country here. Use your own LiDAR files (Files › Add files…)." If a catalogue does not answer in 60 seconds, the line names it and offers **Retry**.

Place search works worldwide. Places where LasGuide can't download LiDAR say "(no LiDAR download here)". An area outside every supported source says "LasGuide can't download LiDAR files for this area", with the countries it covers. Or add your own LiDAR files. For a worldwide picture of where free national LiDAR is easier to get, see [LiDAR availability](LiDAR-availability).

> **Select vs. Crop.** **Select** grabs an area and brings in the 2×2 km tiles that cover it. **Crop** trims those tiles down to just what you need, and anything outside it is left off the map. See [Crop and map types](Crop-and-Map-Types).

| Where | Source | How it downloads |
|---|---|---|
| United States | USGS 3DEP | ⚡ Fast: only your area, from Amazon's free copy. Otherwise whole tiles from USGS. |
| United States (coasts and more) | NOAA Digital Coast | Only your area, from NOAA's free Amazon copy. Sets NOAA only offers on its website are grayed out as *Website only*, with a plain link; there are no order steps. |
| Kentucky | KyFromAbove | Only your area (cloud-optimized files, phases 2 and 3). |
| Pennsylvania | PASDA (Penn State) | Whole tiles (about 60 MB each), then only your crop area is kept. Replaces the slower USGS copy of the same data. |
| New York | NYS GIS | Whole tiles (often 200 to 400 MB each), then only your crop area is kept. |
| Canada | Natural Resources Canada (NRCan) | Fast: only your area. Heights are CGVD2013. |
| British Columbia | LidarBC (tagged **BC**) | Whole tiles (the size is shown first), then only your crop area is kept. Projects that NRCan also has are shown once, from NRCan. |

- Results show the year and point density. Newer is usually better.
- The same data from two sources (for example NOAA's copy of a USGS project) is shown once.
- **Old US data (before 2010):** the finder also links to the NOAA Digital Coast viewer, which may have newer LiDAR for the same area.
- Old LiDAR with **no ground points** (for example USGS 2001 in North Carolina) still works: the app marks the ground itself and says so in the log. → [FAQ](FAQ#troubleshooting)
- **Search a park:** a park or reserve with an OpenStreetMap outline offers **Use park outline + 100 m buffer** as the crop area. → [Crop and map types](Crop-and-Map-Types)

## Where to find it
- On an empty window: **How to start?** → **Find LiDAR for an area**. That button opens the same finder as **View › Find LiDAR…**.
- Any time: **View › Find LiDAR…**.

The finder docks beside the map, so you can still see and draw on the map. On a small screen at 150 % (1024 px wide) the left panel folds away while the finder is open, so the steps and the bottom bar fit; it comes back when you close the panel.

## Steps
**1. Search or select.**
![The Find LiDAR panel at step 1 in v1.5.3: Draw area and Clear on one row, green Continue and Cancel under the Area line, and Livelox events in this area](images/v152-find-lidar-search.png)
Search for a place, draw an area on the map, or enter the box corners. If the place is a park or reserve with an OpenStreetMap outline, you can pick **Use park outline + 100 m buffer**. The buffer can be changed; the label is **Add a buffer around the area**. A crop area you already drew is used as the search area.
1. The steps across the top: **1 Search or select › 2 Choose your data › 3 Download**. Done steps are green and take you back. The current step is marked. A gray step says what to do first (for example "Set an area first"). After you draw or set an area, the hint says "Press Continue to choose your data."
2. **Draw area** and **Clear** sit on one row. **Continue** (green when an area is set) and **Cancel** sit right under the "Area: … km²" line. There is no bar pinned to the bottom of this step. Steps 2 and 3 still use the pinned footer. The next action you can run is green when it is ready; unavailable actions stay gray.
3. One **Draw area** button. In Merge/Crop it is **Change area…** and uses the same drawing on the main map (box or polygon).
4. **Box corners (degrees)** fold away under an arrow and open when you draw or type a box.
5. **Livelox events in this area** is always on step 1, for any search area (not only a park with Show parks on). Before you set an area it says "Pick or draw an area to see Livelox events here." After that it lists published events in the area, including the buffer if it is on, with **View on Livelox** links. While the events file loads it says "Loading Livelox events…"; offline with no cache it says "Livelox events unavailable offline."

![Livelox events in this area on Find LiDAR step 1, with a year group and View on Livelox links](images/v153-livelox-events-box.png)
*A Helsingborg search in v1.5.3, from the worldwide Livelox events file that comes with the app.*

**2. Choose your data.**
![The Find LiDAR panel at Choose your data for a box in Switzerland: step 1 is green (done), swissALTI3D DTM 0.5 m is recommended, with the licence and a note that edge sheets were left out](images/v152-find-lidar-switzerland.png)
*A Switzerland search, with **swissALTI3D** (the 0.5 m elevation grid) recommended. Elevation grids go to the Raster DEM list, not to the LiDAR files. The Save-to path in this shot is from the test capture, not a typical user folder. Step 2 still uses the pinned footer (Download, Back, Cancel). The left-hand process options in this shot are from v1.5.2; in v1.5.3 the default map type is Forest 1:7500 and a Symbol set list sits under it.*
1. **‹ Back** returns to Search or select with your area kept, so you can change it and search again.
2. The summary says how many tiles and how much data will be downloaded, and to which folder. Each source's credit and licence is shown in the results and in [About](About).
3. The dataset list. **★** marks the recommended one: the newest set you can download directly, with the best density, that covers your whole area. It is picked already, so **Download** is ready straight away. Sheets that only touch the edge of the area are left out, and LasGuide warns when most of the area has no LiDAR.
4. Details for the picked dataset: when it was collected, quality, point density and its **coordinates** in plain words. Feet and State Plane data are converted to UTM for you.
5. **Save to:** the folder for the downloaded tiles. See [Where downloads are saved](#where-downloads-are-saved). Point density, single tiles and fast/full tiles are under **▸ Expert options**.

**3. Download.**
Each tile shows its speed and time left. Cancel keeps the finished tiles, and **Retry** downloads only the rest. **Cancel** while downloading is the same big button as in the other steps. ZIP tiles are unpacked after download. When it's done, LiDAR tiles are added to the file list and left in the **Save to** folder; an elevation grid goes to the Raster DEM list instead. Then press **③ LiDAR analysis**.

A search always ends with a visible result: the data, **"No LiDAR found for this area in …"** with a hint to try a bigger box or your own files, or **"Couldn't reach …"** with **Try again**. Searches time out if a source does not answer.

![Find LiDAR step 2: a UK (Scotland) search that found data, with the credit and Download ready](images/v153-uk-search-found-panel.png)
*UK (Scotland) found state, from a test capture with mocked lookup results (not a live download).*

![No LiDAR found for this area in United Kingdom (Scotland)](images/v153-uk-search-no-results-panel.png)
*No-results state, mocked lookup.*

![Couldn't reach United Kingdom (Scotland): no connection, with Try again](images/v153-uk-search-error-panel.png)
*Error state, mocked lookup.*

## Countries that download in LasGuide

These sources download in the app. Each source's credit and licence is shown in the results and in About.

| Where | Source | Notes |
|---|---|---|
| Switzerland | swisstopo swissSURFACE3D point cloud (newest flight per 1 km tile), and swissALTI3D 0.5 m elevation grid | No account needed. |
| France | IGN LiDAR HD point cloud (COPC) and its 0.5 m MNT elevation grid | No account needed. |
| Germany | North Rhine-Westphalia (Geobasis NRW), Bavaria (Bayerische Vermessungsverwaltung) and Brandenburg | No account needed. Rhineland-Palatinate opens the official page. Other German states are not in the app. |
| United Kingdom | Scotland (Scottish Remote Sensing Portal, newest collection per 1 km square) and England (Environment Agency National LIDAR Programme, 5 km tiles, plus the 1 m DTM) | No account needed. Wales is not covered. |
| Finland | National Land Survey of Finland (NLS) laser scanning data | No account needed. The data is open. |
| Latvia | LĢIA classified LAS (digitālā augstuma modeļa pamatdati), 1 km sheets, 2013–2019, CC BY 4.0 | No account needed. The files have no coordinate system in them, so LasGuide adds LKS-92 / Latvia TM (EPSG:3059). The files are large and uncompressed, often 200–400 MB per km². |
| Estonia | Maa- ja Ruumiamet LAZ, 1 km sheets, L-EST97 (EPSG:3301) | No account needed. LasGuide takes the newest flight for each sheet. The credit names the data's year, as the licence asks. |
| Luxembourg | Downloads in the app (from 1.5.4) | No account needed. |
| Czechia | Downloads in the app (from 1.5.4) | No account needed. |
| Poland | Downloads in the app (from 1.5.4) | No account needed. |
| Sweden | Lantmäteriet "Laserdata Nedladdning, skog" | Downloading needs a free [Geotorget](https://geotorget.lantmateriet.se/geodataprodukter/laserdata-nedladdning-skog-api) account. Listing tiles works without it. The password is used only for that download and is not saved. |
| Denmark | Datafordeler | Listing and downloading need a free Datafordeler API key. Create a free account and an IT system on [Datafordeler Administration](https://portal.datafordeler.dk), then create an API key there. The key is used only for that download and is not saved. |
| Netherlands | Official [AHN](https://www.ahn.nl/) site | A result row opens the official page. The data is free. There is no in-app login. |
| Norway | Official [hoydedata.no](https://hoydedata.no/LaserInnsyn2/) page | A result row opens the official page. Norwegian LiDAR is free, but some datasets on that site need a login (Norge digitalt partners) or can be ordered through a Kartverket distributor. |
| New Zealand | Official download page | A result row opens the official page. There is no in-app tile index LasGuide can read. |

## Where downloads are saved

**Find LiDAR…** uses one folder layout for the United States and Canada: USGS, NOAA Digital Coast, Kentucky, Pennsylvania, New York, NRCan and LidarBC.

The default **Save to** folder for those sources is `USGS-LiDAR` in your home folder, for example `C:\Users\YourName\USGS-LiDAR` on Windows. You can change this before you download. Each dataset is saved in its own subfolder, named after the project:

- USGS: the project name, for example `WI_Brown_2_2020`
- NOAA: a name starting with `NOAA_`
- Kentucky, Pennsylvania and New York: a name starting with `KY_`, `PA_` or `NY_`
- Canada: the NRCan project name, or a name starting with `BC_` for LidarBC

The `.laz` tiles you map with are written in that subfolder, usually as 2×2 km tiles on a fixed grid. After the download, LasGuide adds those files to the file list. The originals stay in that folder; they are not moved into the Output folder.

If you download the same USGS tiles again, a file that is already there and the right size is skipped. A download that was cut off picks up where it stopped. The fast Amazon copy, and NOAA, Kentucky and NRCan, fetch only the points in your area and write fresh 2×2 km tiles (they do not reuse an earlier crop of a different area). For Pennsylvania, New York and LidarBC, whole tiles are downloaded first, then cropped; a leftover partial file is resumed.

A small `lasguide_source.json` note is saved next to the tiles so the map info can credit the source. USGS whole-tile downloads may also get a small `.usgs-crs.json` helper file when the tile itself has no coordinate system in its header.

Hidden folders whose names start with a dot (for example `.ept-…`, `.state-tiles`, `.lidarbc-tiles`) may appear while a download runs. They hold unfinished pieces so a retry can continue. Those pieces are deleted once the 2×2 km tiles are written. NOAA also keeps a tile index for 30 days in the app data folder (on Windows, under `%LOCALAPPDATA%\LasGuide\noaa`). You can ignore these.

**European and UK downloads** use a different default: a `lidar` folder in your home folder, for example `C:\Users\YourName\lidar`. (US and Canada still default to `USGS-LiDAR`.) A short credit file is written next to the tiles. A finished file of the right size is skipped; a cancelled download resumes where it stopped. An elevation grid (for example swissALTI3D or the England 1 m DTM) goes to the Raster DEM list, not to the LiDAR files. Finland's tile index is kept for 30 days in the app data `cache` folder, or in a `.lasguide-cache` folder in your home folder if that isn't set.

## Show parks (US)

**Show parks** is a tick box inside **View › Find LiDAR…**, and also on the **How to start?** card, not a separate menu item. When it is on, the search finds US parks and draws their outlines on the map. Type a park's name, and a state if you like (e.g. "umstead nc"). Each row shows the name, state, type and park area. Big parks are split into pieces of up to 5×5 km, marked "(part)". Pick one and click **Use park outline +** with a buffer in meters: that outline becomes the Find LiDAR search area. The park lists come with the app (PAD-US 4.1, USGS), so this works offline. A park name with no match falls back to the place search.

![Find a park: searching "umstead" lists William B. Umstead State Park, NC with its park area](images/v143-park-finder.jpg)
*The park-finder screenshots below are from an earlier version; the current finder uses the steps and bottom bar shown above.*

The finder also lists US **national forests** near cities (149 forests, in pieces of up to 5×5 km). **Show parks** can also list bundled parks that intersect a drawn or typed box.

**Livelox events:** step 1 lists [Livelox](https://www.livelox.com/) orienteering events for any search area, not only a picked park. Events are grouped by year with a count. Every event has a **View on Livelox** link. Past events are grayed. The list is refreshed daily and a copy comes with the app, so it also works offline. Orienteering events: Livelox (livelox.com). The map's basemap list also has **Livelox events (world)**. → [MapAnt maps](MapAnt#also-in-the-basemap-list)

![Find a park with Livelox events near William B. Umstead State Park listed below the park, and the Livelox credit](images/v144-park-finder-livelox.jpg)

Find LiDAR then shows the **box area** (North/South/East/West) around the park, which is larger than the park area itself.

![Find LiDAR with the Umstead outline on the map; the box corners in two rows and the box area below](images/v143-park-area-in-find-lidar.jpg)

## Options
| Label | What it does | Default |
|---|---|---|
| Show parks | When on, the place search finds US parks and draws their outlines on the map | Off |
| Use park outline + 100 m buffer | Uses the park's outline, plus a buffer, as the crop area | 100 m |
| Draw area | Draw the search area on the main map (box or polygon) | – |
| Box corners (degrees) | Type the search box; folded away until you draw or type a box | Folded |
| Add a buffer around the area | Expands the search or park outline by this many meters | 100 m |
| Clear | Clears the search area (not the crop) | – |
| Continue / Download | Goes to the next step, or starts the download when data is chosen | – |

## Notes and tips
- **Fast download (⚡).** Many USGS projects have a copy on Amazon's public servers. The app reads only the parts that touch your area and writes 2 × 2 km tiles in UTM meters (NAD83(2011) / UTM in the US). It's often much faster: about 5 MB/s against about 0.1 MB/s from the USGS server in one test.
- **Big areas.** For an area over 5 × 5 km (25 km²) or a download over 1 GB, the finder gives the size and a rough time, and offers **Use a 1 km test area in the middle**. See [Large areas](Large-Areas).
- **Canada.** NRCan downloads only your area (cloud-optimized files). LidarBC tiles are downloaded whole (often several hundred MB each), then cropped. Output is NAD83(CSRS) / UTM with CGVD2013 heights.
- **US states.** Kentucky and Pennsylvania tiles are in state plane feet; the app converts state data to UTM meters (NAD83(2011) / UTM of your area, NAVD88 heights in meters).
- **Old US data.** If the newest USGS data is from before 2010, the finder also links to the **NOAA Digital Coast** viewer, which may have newer LiDAR.
- **Website-only data.** When a newer set is only on a website (for example a NOAA set you have to order), the finder still picks the newest set it can download directly, shows the newer one grayed out as *Website only*, and gives a plain link to it above the list.
  ![Find LiDAR: a newer NOAA set grayed out as Website only, with a plain link above the list; the newest set you can download directly is picked](images/v139-finder-website-only-row.jpg)
- **Every download is checked** before mapping: the coordinate system, the units, and whether the heights look like feet. → [Accuracy checks](Accuracy-Checks)
- **Search area vs crop area.** The search area is a thin gray outline with its own **Clear**. A crop area you draw on the map is also used as the search area. See [Crop and map types](Crop-and-Map-Types).

## See also
[LiDAR availability](LiDAR-availability) (worldwide ratings and sources) · [MapAnt maps](MapAnt) · [How US LiDAR download works](Finding-and-Downloading-US-LiDAR) (how it works, for developers) · [Crop and map types](Crop-and-Map-Types) · [Getting started](Getting-Started) · [US State Plane data](US-State-Plane-Data) · [Large areas](Large-Areas) · [Accuracy checks](Accuracy-Checks)
