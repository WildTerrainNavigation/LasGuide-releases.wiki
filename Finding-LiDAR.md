# Finding LiDAR (US, Canada and Europe)

The finder searches seven free sources at the same time: **USGS 3DEP** and **NOAA Digital Coast** for the whole United States, the state programs of **Kentucky (KyFromAbove)**, **Pennsylvania (PASDA)** and **New York (NYS GIS)**, and **NRCan CanElevation** and **LidarBC** in Canada. Only the sources that cover your area are asked. Outside the United States and Canada, use **Files › Download European LiDAR…**: Finland, Sweden and Denmark download in the app (Sweden needs a free Geotorget account and Denmark a free Datafordeler key), and for the Netherlands, Switzerland, France and Norway it opens the official download page. Or add your own LiDAR files. For a worldwide picture of where free national LiDAR is easier to get, and how those ratings are checked, see [LiDAR availability](LiDAR-availability).

**View › Find LiDAR…** opens the finder beside the map. Draw or type your area, press **Find**, pick a dataset and press **Download** (at the top of the list). **Back** returns from the dataset list to the search so you can change the area. After the download, the finder shows *Writing the tiles* while it saves your area to disk; that step uses no network.

> **Select vs. Crop.** **Select** grabs an area and brings in the 2×2 km tiles that cover it, shown with a solid blue outline. **Crop** trims those tiles down to just what you need, shown with a dashed red-orange line, and anything outside it is left off the map.

![The finder: Download at the top, the dataset list below, more options under ▸ Expert options](images/v133-finder-download-top.jpg)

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
- On an empty window: **How to start?** → **Find LiDAR for an area (US, Canada and parts of Europe, free)**. That button opens the US and Canada finder. For European national portals, use **Files › Download European LiDAR…**.
- Any time: **View › Find LiDAR…**.

The finder docks beside the map, so you can still see and draw on the map.

## Steps
**1. Area: draw or search your area.**
Search for a place (for example a park name), or draw a box or polygon on the map. If the place is a park or reserve with an OpenStreetMap outline, you can pick **Use park outline + 100 m buffer**. The buffer can be changed. A crop area you already drew is used as the search area.

**2. Choose your data.**
![The Find LiDAR panel docked beside the map at the "Choose your data" step: Download, Back and Cancel at the top, one recommended dataset, its date, quality and coordinates, and the Save to folder](images/v134-finder-choose-data.jpg)
1. The steps across the top: **1 Area › 2 Choose your data › 3 Download**.
2. **Download**, **‹ Back** and **Cancel** are always at the top. **‹ Back** returns to the Area step with your area kept, so you can change it and search again.
3. The summary says how many tiles and how much data will be downloaded, and to which folder.
4. The dataset list. **★** marks the recommended one: the newest set you can download directly, with the best density, that covers your whole area. It is picked already, so **Download** is ready straight away; size and coverage are on each row's second line. Long names are shortened in the middle; hover for the full name. **⚡ Fast** marks datasets with a fast copy (see Notes).
5. Details for the picked dataset: when it was collected, quality, point density and its **coordinates** in plain words (for example *State Plane (MT), meters (EPSG:6514)*). Feet and State Plane data are converted to UTM for you.
6. **Save to:** the folder for the downloaded tiles. Each dataset goes in its own subfolder inside it. The default is `USGS-LiDAR` in your home folder, and NOAA, state and Canada downloads use that same layout. Point density, single tiles and fast/full tiles are under **▸ Expert options**. See [Where downloads are saved](#where-downloads-are-saved).

**3. Download.**
Each tile shows its speed and time left, for example *Tile 1 of 2: NAME · 3.1 MB of 189.9 MB · 2.4 MB/s · about 1 min 20 s left*. Cancel keeps the finished tiles, and **Retry** downloads only the rest. When it's done, the tiles are added to the file list, cropped to your area, and left in the **Save to** folder. Then press **③ LiDAR analysis**.

## Where downloads are saved

**Find LiDAR…** (United States and Canada) uses the same folder layout for every source: USGS, NOAA Digital Coast, Kentucky, Pennsylvania, New York, NRCan and LidarBC.

The default **Save to** folder is `USGS-LiDAR` in your home folder, for example `C:\Users\YourName\USGS-LiDAR` on Windows. You can change this before you download. Each dataset is saved in its own subfolder, named after the project:

- USGS: the project name, for example `WI_Brown_2_2020`
- NOAA: a name starting with `NOAA_`
- Kentucky, Pennsylvania and New York: a name starting with `KY_`, `PA_` or `NY_`
- Canada: the NRCan project name, or a name starting with `BC_` for LidarBC

The `.laz` tiles you map with are written in that subfolder, usually as 2×2 km tiles on a fixed grid. After the download, LasGuide adds those files to the file list. The originals stay in that folder; they are not moved into the Output folder.

If you download the same USGS tiles again, a file that is already there and the right size is skipped. A download that was cut off picks up where it stopped. The fast Amazon copy, and NOAA, Kentucky and NRCan, fetch only the points in your area and write fresh 2×2 km tiles (they do not reuse an earlier crop of a different area). For Pennsylvania, New York and LidarBC, whole tiles are downloaded first, then cropped; a leftover partial file is resumed.

A small `lasguide_source.json` note is saved next to the tiles so the map info can credit the source. USGS whole-tile downloads may also get a small `.usgs-crs.json` helper file when the tile itself has no coordinate system in its header.

Hidden folders whose names start with a dot (for example `.ept-…`, `.state-tiles`, `.lidarbc-tiles`) may appear while a download runs. They hold unfinished pieces so a retry can continue. Those pieces are deleted once the 2×2 km tiles are written. NOAA also keeps a tile index for 30 days in the app data folder (on Windows, under `%LOCALAPPDATA%\LasGuide\noaa`). You can ignore these.

**European LiDAR** is different. **Files › Download European LiDAR…** does not use `USGS-LiDAR`. The default folder is a `lidar` folder inside your Output folder, or `lidar` in your home folder if Output is empty, for example `C:\Users\YourName\lidar`. The files go straight into that folder (not a project subfolder), and a short `LiDAR-credit.txt` is written next to them. A finished file of the right size is skipped; a cancelled download resumes where it stopped. You can download Finland, Sweden and Denmark this way. The Netherlands, Switzerland, France and Norway open the official website instead. Finland's tile index is kept for 30 days in the app data `cache` folder, or in a `.lasguide-cache` folder in your home folder if that isn't set.


## Download European LiDAR

**Files › Download European LiDAR…** is the European counterpart to **View › Find LiDAR…**. Pick a country, set or reuse a crop area (**Use crop area**), press **List tiles**, then **Download**. **Close** leaves the window; **Cancel download** stops a download in progress (finished files are kept). For some countries you may need a free login, or the official order page (**Open the official order page**). See [Where downloads are saved](#where-downloads-are-saved) for the folder it uses.

### Finland
No account needed. The National Land Survey of Finland (NLS) laser scanning data is open.

### Sweden
Downloading needs a free [Geotorget](https://geotorget.lantmateriet.se/geodataprodukter/laserdata-nedladdning-skog-api) account with access to "Laserdata Nedladdning, skog". Listing tiles works without it. The password is used only for that download and is not saved.

### Denmark
Listing and downloading need a free Datafordeler API key. Create a free account and an IT system on [Datafordeler Administration](https://portal.datafordeler.dk), then create an API key there. The key is used only for that download and is not saved.

### Netherlands
LasGuide opens the official [AHN](https://www.ahn.nl/) site so you can download tiles there. The data is free. There is no in-app login.

### Switzerland
LasGuide opens the official [swisstopo swissSURFACE3D](https://data.geo.admin.ch/browser/index.html#/collections/ch.swisstopo.swisssurface3d) page so you can download tiles there. The data is free open government data. There is no in-app login.

### France
LasGuide opens the official [IGN LiDAR HD](https://geoservices.ign.fr/lidarhd) page so you can download tiles there. The data is free under the Etalab 2.0 Open License. There is no in-app login.

### Norway
LasGuide opens the official [hoydedata.no](https://hoydedata.no/LaserInnsyn2/) page. Norwegian LiDAR is free, but some datasets on that site need a login (Norge digitalt partners) or can be ordered through a Kartverket distributor.

## Show parks (US)

**Show parks** is a tick box inside **View › Find LiDAR…**, not a separate menu item. When it is on, the search finds US parks and draws their outlines on the map. Type a park's name, and a state if you like (e.g. "umstead nc"). Each row shows the name, state, type and park area. Big parks are split into pieces of up to 5×5 km, marked "(part)". Pick one and click **Use park outline +** with a buffer in meters: that outline becomes the Find LiDAR search area. The park lists come with the app (PAD-US 4.1, USGS), so this works offline.

![Find a park: searching "umstead" lists William B. Umstead State Park, NC with its park area](images/v143-park-finder.jpg)

The finder also lists US **national forests** near cities (149 forests, in pieces of up to 5×5 km).

**Livelox events:** when you pick a park, the bottom of the window lists [Livelox](https://www.livelox.com/) orienteering events in or near it, newest first. Past events are grayed and marked "(past)". Double-click an event to open it on livelox.com. The list is refreshed daily and a copy comes with the app, so it also works offline. Orienteering events: Livelox (livelox.com).

![Find a park with Livelox events near William B. Umstead State Park listed below the park, and the Livelox credit](images/v144-park-finder-livelox.jpg)

Find LiDAR then shows the **box area** (North/South/East/West) around the park, which is larger than the park area itself.

![Find LiDAR with the Umstead outline on the map; the box corners in two rows and the box area below](images/v143-park-area-in-find-lidar.jpg)

## Options
| Label | What it does | Default |
|---|---|---|
| Show parks | When on, the place search finds US parks and draws their outlines on the map | Off |
| Use park outline + 100 m buffer | Uses the park's outline, plus a buffer, as the crop area | 100 m |
| Draw the box on the map | Draw the search area on the main map | – |
| Clear (area) | Clears the search area (not the crop) | – |
| Find LiDAR | Searches the catalogues for the drawn or typed area | – |
| Fast download (Amazon copy, only your crop area) | Downloads only the parts of the files inside your area | On when a ⚡ copy exists |
| Use a 1 km test area in the middle | For big areas: try a small piece first | – |
| Switch to fast download | Shown when a normal USGS download is slower than 500 KB/s and a fast copy exists | – |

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
[LiDAR availability](LiDAR-availability) (worldwide ratings and sources) · [How US LiDAR download works](Finding-and-Downloading-US-LiDAR) (how it works, for developers) · [Crop and map types](Crop-and-Map-Types) · [Getting started](Getting-Started) · [US State Plane data](US-State-Plane-Data) · [Large areas](Large-Areas) · [Accuracy checks](Accuracy-Checks)
