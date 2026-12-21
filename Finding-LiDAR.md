# Finding LiDAR (US, Canada, Europe and the UK)

**View › Find LiDAR…** searches public LiDAR for the area you pick and, where LasGuide can, downloads it in the app. Only the sources that cover your area are asked.

In **Expert mode: Off**, the first everyday step is **① Find LiDAR**, and the **How to start?** card has the same **Find LiDAR for an area** button. In **Expert mode: On**, use **View › Find LiDAR…** (or How to start, if the card is still open). The finder itself is the same in both modes.

**Save the project first.** On a new project, Find LiDAR shows a banner: "Save your project first so LiDAR goes into its own folder", with **Save project…** and a dismiss ×. You can dismiss it and keep working. Before any download, an unsaved project is still asked to save. There is no "download anyway". Cancel leaves everything as it was. After you save, tiles go into that project's `las/` folder. The suggested name is the area or dataset, with no date (for example `mt-statewide-p3-5-b21.lgd`). If that folder already exists, Save asks **Continue in mt-statewide-p3-5-b21**, **New folder** (`mt-statewide-p3-5-b21_2`) or **Cancel**. If the project file is not already in its own folder, download offers to move it. A folder inside OneDrive, Dropbox, Google Drive or iCloud Drive gets a warning, at most once per project. The picture below does not show that banner.

![Find LiDAR beside the map, at step 1 Search or select](images/screens/find-lidar.png)
*Find LiDAR beside the map, at step 1 **Search or select**: place search, **Show parks**, **Draw area**, and the steps **2 Choose your data** and **3 Download**.*

```mermaid
flowchart TD
    open[How to start, or View > Find LiDAR, or step 1 Find LiDAR] --> finder[Finder docks beside the map]
    finder --> step1[1 Search or select]
    step1 --> how{How do you set the area?}
    how --> place[Search for a place]
    how --> draw[Draw area on the map — box or polygon]
    how --> corners[Type box corners]
    how --> parks[Tick Show parks and search a park by name]
    place --> area[Area set — Continue turns blue]
    draw --> area
    corners --> area
    parks --> buffer[Use park outline + buffer]
    buffer --> area
    area --> livelox[Livelox events in this area listed]
    livelox --> step2[2 Choose your data]
    step2 --> src{What did the search find?}
    src -->|Tiles or a DEM for this country| pick[Recommended dataset is already ticked]
    src -->|Nothing in this area| none[No LiDAR found — try a bigger box or your own files]
    src -->|Network failed| fail[Could not reach the source — Try again]
    pick --> mapantNote[Optional: switch the map basemap to MapAnt if that country has one — this is a comparison basemap, not a Find LiDAR download]
    mapantNote --> step3[3 Download]
    step3 --> kind{What arrived?}
    kind -->|Point cloud .laz / .las| files[Tiles are added to the file list and left in Save to]
    kind -->|National elevation grid| dem[Grid is added to the Raster DEM list]
    files --> nextStep[Continue with Extract map data, then Make map or LiDAR analysis]
    dem --> nextStep
```

**MapAnt** (Spain, Finland, Switzerland, Luxembourg, Estonia and New Zealand) is **not** a choice inside Find LiDAR. It is a comparison [basemap](Layers#basemaps) on the main map. If your area is in one of those countries, you can switch the basemap to MapAnt after (or while) you search, to compare the orienteering map with the LiDAR area. Find LiDAR still downloads LiDAR or a national elevation grid; it does not ask “use MapAnt instead of building from LiDAR.”

In the United States and Canada the finder searches these sources at the same time: **USGS 3DEP** and **NOAA Digital Coast** for the whole United States, the state programs of **Kentucky (KyFromAbove)**, **Pennsylvania (PASDA)**, **New York (NYS GIS)** and **Texas (TxGIO)**, and **NRCan CanElevation**, **LidarBC**, **Quebec (MRNF)** and **New Brunswick (GeoNB)** in Canada. Ontario and Nova Scotia open an official page.

In Europe and the UK, the country is taken from the area you search. These download in the app with no account: **Switzerland**, **France**, **Germany** (North Rhine-Westphalia, Bavaria and Brandenburg), **Scotland**, **England**, **Castilla y León** in Spain, **Finland**, **Latvia**, **Estonia**, **Luxembourg**, **Czechia** and **Poland**. **Sweden** still needs a free Geotorget account to download, and **Denmark** a free Datafordeler API key (used for that session only, not saved). The **Netherlands** downloads the AHN 0.5 m terrain grid, **New Zealand** the 1 m terrain grid, and **Quebec** classified LAZ from the public index, all in the app. **Wales** downloads its bare-earth elevation grid (added as a Raster DEM). For **Norway** and **Rhineland-Palatinate**, a result row opens the official download page.

> **England.** Find LiDAR uses the current Defra survey catalogue (`environment.data.gov.uk/tiles/collections/survey/search`). If that search is down, tiles are listed from the National LIDAR Programme FeatureServer or WFS, and each tile still has a public ZIP download. If listing itself fails, the log gives a link to the Defra Survey Data Download. Scotland still downloads in the app. Wales downloads its bare-earth elevation grid (Raster DEM). You can also add your own files with **Files › Add files…**.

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
| Quebec | MRNF – Données lidar du Québec | Downloads classified LAZ in the app from the public index, no account. |
| New Brunswick | GeoNB – lidar point cloud | Downloads 1 km classified LAZ in the app from the GeoNB index, newest flight per cell. |
| Texas | TxGIO (Texas) | The index is searched, but the newest Texas set is listed as a website link to the TxGIO page, not downloaded. USGS 3DEP downloads still apply in Texas. |

- Results show the year and point density. Newer is usually better.
- The same data from two sources (for example NOAA's copy of a USGS project) is shown once.
- **Old US data (before 2010):** the finder also links to the NOAA Digital Coast viewer, which may have newer LiDAR for the same area.
- Old LiDAR with **no ground points** (for example USGS 2001 in North Carolina) still works: the app marks the ground itself and says so in the log. → [FAQ](FAQ#troubleshooting)
- **Search a park:** a park or reserve with an OpenStreetMap outline offers **Use park outline + 100 m buffer** as the crop area. → [Crop and map types](Crop-and-Map-Types)

## Where to find it

- On an empty window: **How to start?** → **Find LiDAR for an area**. That button opens the same finder as **View › Find LiDAR…**.
- **Expert mode Off:** the first step on the step bar is **① Find LiDAR**.
- Any time: **View › Find LiDAR…**.

The finder docks beside the map, so you can still see and draw on the map. On a small screen at 150 % (1024 px wide) the left panel folds away while the finder is open, so the steps and the bottom bar fit; it comes back when you close the panel.

## Steps

**1. Search or select.**

Search for a place, draw an area on the map, or enter the box corners. If the place is a park or reserve with an OpenStreetMap outline, you can pick **Use park outline + 100 m buffer**. The buffer can be changed; the label is **Add a buffer around the area**. A crop area you already drew is used as the search area.

1. The steps across the top: **1 Search or select › 2 Choose your data › 3 Download**. Done steps are green and take you back. The current step is marked. A gray step says what to do first (for example "Set an area first"). After you draw or set an area, the hint says "Press Continue to choose your data."
2. **Draw area** and **Clear** sit on one row. **Continue to choose your data** (green when an area is set) and **Cancel** / **Close** sit in the action row just under the steps, so a scroll never hides them. Hover over a grey button and the tip says why. The next action you can run is the one blue button; unavailable actions stay gray ("Set an area first").
3. One **Draw area** button. In Merge/Crop it is **Change area…** and uses the same drawing on the main map (box or polygon).
4. **Box corners (degrees)** fold away under an arrow and open when you draw or type a box.
5. **Looking for LiDAR outside the US or Canada?** The country list is ready once an area is set ("Country: choose an area first" until then).
6. **Livelox events in this area** is always on step 1, for any search area (not only a park with Show parks on). Before you set an area it says "Pick or draw an area to see Livelox events here." After that it lists published events in the area, including the buffer if it is on, with **View on Livelox** links. While the events file loads it says "Loading Livelox events…"; offline with no cache it says "Livelox events unavailable offline."

**2. Choose your data** and **3. Download** were not recaptured in this screenshot set (they need a live search). The recommended dataset is already picked, **Download** starts step 3, Cancel keeps finished tiles, and **Retry** downloads only the rest.

**2. Choose your data.**

0. **Download the files** is the blue button once a dataset is chosen. It is grey with a tip when nothing is chosen, no tile is ticked, or the set has no direct download.
1. **‹ Back** returns to Search or select with your area kept, so you can change it and search again.
2. The summary says how many tiles and how much data will be downloaded, and to which folder. Each source's credit and licence is shown in the results and in [About](About).
3. The dataset list. **★** marks the recommended one: the newest set you can download directly, with the best density, that covers your whole area. It is picked already, so **Download** is ready straight away. Sheets that only touch the edge of the area are left out, and LasGuide warns when most of the area has no LiDAR.
4. Details for the picked dataset: when it was collected, quality, point density and its **coordinates** in plain words. Feet and State Plane data are converted to UTM for you.
5. **Save to:** the folder for the downloaded tiles. See [Where downloads are saved](#where-downloads-are-saved). Point density, single tiles and fast/full tiles are under **▸ Expert options**.

**3. Download.**

Each tile shows its speed and time left. Cancel keeps the finished tiles, and **Retry the download** downloads only the rest. If a download stops, the row offers **Close**, **Retry the download**, **‹ Back** (to the dataset step) and **‹ Change area** (to step 1). If a search fails, **Retry the search** searches again. **Cancel** while downloading is the same big button as in the other steps. ZIP tiles are unpacked after download. When it's done, LiDAR tiles are added to the file list and left in the **Save to** folder; an elevation grid goes to the Raster DEM list instead. Then continue with **② Extract map data**, and **Make map** or **③ LiDAR analysis**.

A search always ends with a visible result: the data, **"No LiDAR found for this area in …"** with a hint to try a bigger box or your own files, or **"Couldn't reach …"** with **Try again**. Searches time out if a source does not answer.

## Countries that download in LasGuide

These sources download in the app. Each source's credit and licence is shown in the results and in About.

| Where | Source | Notes |
|---|---|---|
| Switzerland | swisstopo swissSURFACE3D point cloud (newest flight per 1 km tile), and swissALTI3D 0.5 m elevation grid | No account needed. |
| France | IGN LiDAR HD point cloud (COPC) and its 0.5 m MNT elevation grid | No account needed. |
| Spain | Castilla y León can auto-download PNOA-LiDAR 2×2 km tiles from the open SCAYLE / ITACyL mirror. Elsewhere in Spain, Find LiDAR opens the CNIG Centro de Descargas | No account needed for Castilla y León. MapAnt Spain is a separate comparison basemap, not this download. |
| Germany | North Rhine-Westphalia (Geobasis NRW), Bavaria (Bayerische Vermessungsverwaltung) and Brandenburg | No account needed. Other German states open their official pages (see below). |
| United Kingdom | Scotland (Scottish Remote Sensing Portal, newest collection per 1 km square) downloads in the app. England uses the current Defra survey catalogue; tiles have a public ZIP download | No account needed for Scotland or England. Wales downloads its bare-earth LiDAR DTM (an elevation grid, added as a Raster DEM). |
| Finland | National Land Survey of Finland (NLS) laser scanning data | No account needed. The data is open. |
| Latvia | LĢIA classified LAS (digitālā augstuma modeļa pamatdati), 1 km sheets, 2013–2019, CC BY 4.0 | No account needed. The files have no coordinate system in them, so LasGuide adds LKS-92 / Latvia TM (EPSG:3059). The files are large and uncompressed, often 200–400 MB per km². |
| Estonia | Maa- ja Ruumiamet LAZ, 1 km sheets, L-EST97 (EPSG:3301) | No account needed. LasGuide takes the newest flight for each sheet. The credit names the data's year, as the licence asks. |
| Luxembourg | Administration du cadastre et de la topographie (ACT) | No account needed. The LiDAR is CC0. MapAnt Luxembourg is a separate comparison basemap, not this download. |
| Czechia | ČÚZK DMR 5G | Downloads in the app. No account needed. |
| Poland | GUGiK | Downloads in the app. No account needed. |
| New Zealand | Toitū Te Whenua LINZ – LiDAR 1 m DEM | Downloads the 1 m terrain grid in the app, no account. The point clouds stay on the LINZ Data Service. |
| Rhineland-Palatinate | Official download page | A result row opens the official page, like Norway.
| Sweden | Lantmäteriet "Laserdata Nedladdning, skog" | Downloading needs a free [Geotorget](https://geotorget.lantmateriet.se/geodataprodukter/laserdata-nedladdning-skog-api) account. Listing tiles works without it. The password is used only for that download and is not saved. |
| Denmark | Datafordeler | Listing and downloading need a free Datafordeler API key. Create a free account and an IT system on [Datafordeler Administration](https://portal.datafordeler.dk), then create an API key there. The key is used only for that download and is not saved. |
| Netherlands | PDOK – AHN 0.5 m terrain grid | Downloads the 0.5 m terrain grid in the app. The AHN point cloud is not in this feed; download the LAZ from [ahn.nl](https://www.ahn.nl/) and use **Files › Add files…**. |
| Quebec | MRNF – Données lidar du Québec | Downloads classified LAZ in the app from the public index, no account. |
| Lithuania, Córdoba (Argentina) | Official pages | A result row opens the official page. |
| Ontario, Portugal, Flanders, Wallonia, Thuringia, Saxony, Hesse, Berlin, Hamburg, Slovenia, Trentino, South Tyrol, Tuscany, Piedmont, Japan | Official pages | A result row opens the official page. Download the LAZ there, then **Files › Add files…**. |
| Hungary, Lower Saxony, Argentina (national) | Paid or on request | Official page. Not a free download. |
| Norway | Official [hoydedata.no](https://hoydedata.no/LaserInnsyn2/) page | A result row opens the official page. Norwegian LiDAR is free, but some datasets on that site need a login (Norge digitalt partners) or can be ordered through a Kartverket distributor. |


## The coverage map

Find LiDAR opens on a coverage map. Its legend, **LiDAR in LasGuide**, has four states, coloured by what LasGuide can do with a survey, not by a grade for the whole country:

| Colour | State | Meaning |
|---|---|---|
| Blue | **Downloads in LasGuide** | LasGuide downloads the tiles in the app. |
| Gold | **Official page** | A result row opens the official page. A paid or on-request survey uses this colour, and its card says so. |
| Green | **Add your own tiles** | Download the files yourself, then **Files › Add files…**. |
| Grey | **No open lidar** | No open LiDAR for this spot. |

A mixed country shows each survey, not one grade for the whole country.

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

![Find a park: searching "umstead" lists William B. Umstead State Park, NC with its park area](images/park-finder.jpg)
*The park-finder screenshots below are from an earlier version; the current finder uses the steps and bottom bar shown above.*

The finder also lists US **national forests** near cities (149 forests, in pieces of up to 5×5 km). **Show parks** can also list bundled parks that intersect a drawn or typed box.

**Livelox events:** step 1 lists [Livelox](https://www.livelox.com/) orienteering events for any search area, not only a picked park. Events are grouped by year with a count. Every event has a **View on Livelox** link. Past events are grayed. The list is refreshed daily and a copy comes with the app, so it also works offline. Orienteering events: Livelox (livelox.com). The map's basemap list also has **Livelox events (world)**. → [MapAnt maps](MapAnt#also-in-the-basemap-list)

![Find a park with Livelox events near William B. Umstead State Park listed below the park, and the Livelox credit. The picture shows an older window.](images/park-finder-livelox.jpg)
*The picture shows an older window.*

Find LiDAR then shows the **box area** (North/South/East/West) around the park, which is larger than the park area itself.

![Find LiDAR with the Umstead outline on the map; the box corners in two rows and the box area below. The picture shows an older window.](images/park-area-in-find-lidar.jpg)
*The picture shows an older window.*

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
  ![Find LiDAR: a newer NOAA set grayed out as Website only, with a plain link above the list; the newest set you can download directly is picked. The picture shows an older window.](images/finder-website-only-row.jpg)
*The picture shows an older window.*
- **Every download is checked** before mapping: the coordinate system, the units, and whether the heights look like feet. → [Accuracy checks](Accuracy-Checks)
- **Search area vs crop area.** The search area is a thin gray outline with its own **Clear**. A crop area you draw on the map is also used as the search area. See [Crop and map types](Crop-and-Map-Types).

## See also

[LiDAR availability](LiDAR-availability) (worldwide ratings and sources) · [MapAnt maps](MapAnt) · [Layers](Layers#basemaps) · [How US LiDAR download works](Finding-and-Downloading-US-LiDAR) · [Crop and map types](Crop-and-Map-Types) · [Getting started](Getting-Started) · [Menus](Menus) · [US State Plane data](US-State-Plane-Data) · [Large areas](Large-Areas) · [Accuracy checks](Accuracy-Checks) · [Project files and folders](Project-Files-and-Folders)
