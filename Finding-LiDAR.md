# Finding LiDAR (USGS, NRCan, BC)

**Toolbar › Find LiDAR…** opens the finder beside the map. Draw or type your area, press **Find**, pick a dataset and press **Download** (at the top of the list). **Back** (v1.3.4) returns from the dataset list to the search so you can change the area. After the download, the finder shows *Writing the tiles* while it saves your area to disk; that step uses no network.

![The finder: Download at the top, the dataset list below, more options under ▸ Advanced options](images/v133-finder-download-top.jpg)

| Where | Source | How it downloads |
|---|---|---|
| United States | USGS 3DEP | ⚡ Fast: only your area, from Amazon's free copy. Otherwise whole tiles from USGS. |
| Canada | Natural Resources Canada (NRCan) | Fast: only your area. Heights are CGVD2013. |
| British Columbia | LidarBC (tagged **BC**) | Whole tiles (the size is shown first), then only your crop area is kept. Projects that NRCan also has are shown once, from NRCan. |

- Results show the year and point density. Newer is usually better.
- **Old US data (before 2010):** the finder links to NOAA Digital Coast, which may have newer LiDAR for the same area.
- Old LiDAR with **no ground points** (for example USGS 2001 in North Carolina) still works: the app marks the ground itself and says so in the log. → [FAQ](FAQ#troubleshooting)
- **Search a park:** a park or reserve with an OpenStreetMap outline offers **Use park outline + 100 m buffer** as the crop area. → [Crop and Map Types](Crop-and-Map-Types)
