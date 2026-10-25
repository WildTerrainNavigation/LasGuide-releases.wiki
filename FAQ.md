# FAQ and Troubleshooting

Short answers first, then fixes for common problems. Each answer links to the full page.

## FAQ

### My data is in feet (US State Plane). Do I need to convert it?
No. **Simple mode** reprojects feet and lat/lon files to UTM in meters automatically, and the Finished pop-up says so. In **Advanced**, keep **Reproject to UTM before processing** on (the default). → [US State Plane data](US-State-Plane-Data)

### My tile shows up in the ocean (or the wrong state). What's wrong?
The file header has the wrong CRS, for example meters where the data is in US feet. Press **Start**: the **CRS check** offers **Use EPSG:xxxx**, so click it. Or set **Source CRS** and check **Override file CRS** on the Reproject tab. → [US State Plane data: wrong header](US-State-Plane-Data#wrong-header-crs)

### macOS says the app is from an "unidentified developer" or "can't be opened".
The Mac builds aren't signed or notarized. The first time, **right-click the app → Open**, then **Open**. On newer macOS, use **System Settings → Privacy & Security → Open Anyway**. → [Installation](Installation#macos)

### Windows SmartScreen says "Windows protected your PC".
The app isn't code-signed yet. Click **More info → Run anyway**. → [Installation](Installation#windows-installer)

### Where are the logs?
**About** shows the log file path and has **Open log folder** and **Copy diagnostics**. The file is `logs/karttapullautin-gui.log` in your per-user data folder (Windows `%LOCALAPPDATA%\KarttapullautinGUI`). → [Log and Diagnostics](Log-and-Diagnostics)

### Can it do a 10 × 10 km area?
Yes. Add all the tiles, leave **Merge** off, and let pullauta run tile by tile. You get one map PNG + DXF set per tile, finished tiles are skipped if you restart, and **Cancel** works at any time. → [Large Areas](Large-Areas)

### Which scale and contour interval should I use for orienteering?
Start with **5 m contours** and **Form lines: Normal**. pullauta's form lines are tuned for 5 m. The app doesn't set a map scale. You choose 1:10 000, 1:7 500 (forest) or 1:4 000 (sprint) later in OCAD or OpenOrienteering Mapper, when you draw to ISOM or ISSprOM. → [Map Generation](Map-Generation) · [Glossary](Glossary)

### How long will a run take?
Look next to **▶ Start** before you press it: the app shows a rough estimate such as *~10 min*. It's based on the number of points, the steps you've turned on and the cores in use. The first estimates on a new PC can be well off (in our test, ~2 s for a run that took 10 s), but the app learns from every run on your PC. After a run, the Finished pop-up shows the actual time next to the estimate. → [Getting Started](Getting-Started#steps)

### How many CPU cores does it use?
The Map tab says, for example, *Using 7 of 8 cores*. The app uses about one less than your CPU cores, and fewer if memory is short (about 2 GB per pullauta process). To change it, open **▸ Show advanced options** on the Map tab and set **Processes:**. → [Map Generation](Map-Generation#options)

### How do I see the results of an earlier run again?
**Recent ▾ → your project → Show results…** reopens the Finished pop-up with the list of output files, without running anything. → [Settings and Advanced Options](Settings-and-Advanced-Options#steps)

### I don't have LiDAR. Where do I get it?
Use **Find LiDAR for an area**. It searches free USGS (US) and NRCan / LidarBC (Canada) data for your area and downloads only what you need. → [Finding LiDAR](Finding-LiDAR)

### Can I open the result in OpenOrienteering Mapper?
Yes. From v1.3.4, **Layers › Save as .omap…** writes a georeferenced OOM map on ISOM symbols. → [Export to OOM (.omap)](Export-to-OOM)

### Do I need LAStools, PDAL or Python?
No. Everything is built in. PDAL is used only if it's already installed (**Use PDAL if on PATH**).

### Does the app change my original files?
No. It works on links or copies in its `work` folder and writes new files to your output folder.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Log says "no ground points marked (class 2)" | Old LiDAR (e.g. USGS 2001) without a ground class | Nothing to do: the app marks the ground itself. The map may be rougher; newer LiDAR is better. → [Finding LiDAR](Finding-LiDAR) |
| "pullauta couldn't build the ground model for this data" | pullauta stopped on this data | Try a smaller crop or newer LiDAR. If it keeps happening, **Feedback ▾ → Report a bug**. |
| The map is 3× too big, contours look odd | Data in feet was mapped as meters (a version before v1.3.0, or **Run anyway** on feet in Advanced mode) | Run again with Reproject on. In Simple it's automatic. → [US State Plane data](US-State-Plane-Data) |
| A **CRS check** dialog appears at Start | The header CRS doesn't fit the data's location | Click **Use EPSG:xxxx**. → [US State Plane data](US-State-Plane-Data#wrong-header-crs) |
| A **UTM check** dialog: "no CRS … can't be checked" | The file has no CRS | Advanced → Reproject → **Source CRS** with the right EPSG code |
| "pullauta needs coordinates in meters" (Advanced) | Feet/lat-lon with Reproject off, guard on | Check **Reproject to UTM before processing** and press Start again |
| A tile was skipped / nothing new happened | The tile already has `NAME.png` | Check **Re-process tiles that already have output** |
| The log says "already reprojected … – skipped" | The tile was reprojected in an earlier run and hasn't changed | Expected, it saves time. Delete `work/prep/utm/` to force a new reprojection. → [Reproject to UTM](Reproject-to-UTM#run-it-again) |
| The app freezes when you open **Info / CRS…** in Advanced mode (v1.3.1 only) | A layout loop in the File info buttons | Update to v1.3.2 or later. → [File Info and CRS](File-Info-and-CRS#notes-and-tips) |
| I can't find **Clip** or **Draw clip** | Renamed to **Crop** in v1.3.2 | Use **Crop area** on the map toolbar or the **Merge/Crop** tab. → [Crop and Map Types](Crop-and-Map-Types) |
| There's no v1.3.4 download for my Mac or Linux PC | v1.3.4 was built for Windows only | Use [v1.3.3](https://github.com/wdickin/karttapullautin-gui-releases/releases/tag/v1.3.3). → [Installation](Installation) |
| "The app closed unexpectedly last time." at start | The app crashed or was killed in the last session | Click **Copy diagnostics** and send it with your report. **Open log** shows the crash log. → [Log and Diagnostics](Log-and-Diagnostics#crash-logs-and-session-restore) |
| The Finished window says *Finished with warnings* and *no contours* | The tile has no ground points, or is flat or water | Check the warning line and **View log**. Try a newer dataset ([Finding LiDAR](Finding-LiDAR)) or a smaller crop area. |
| Hillshade log says "area too large for 1.0 m – using X m" | The area is over 25 M cells | Expected for big merged areas. Process per tile instead. → [Hillshade](Hillshade) |
| A lake or lagoon is streaky, flat or "open land" | No ground returns over water | Expected. Draw water by hand in OCAD/OOM. → [Hillshade](Hillshade#notes-and-tips) |
| "no ground… lowest point per cell" warning | The tile has no class 2 points | Use a classified tile. Check with **Count point classes**. → [File Info and CRS](File-Info-and-CRS) |
| Wrong state or zone in Info / CRS for good files | **Override file CRS** is still on | Click **Turn off** in the yellow bar under the file list |
| Basemap is blank | No internet | The map switches to *Blank (offline)* and keeps working. Tiles are cached. |
| pullauta download fails on first Start | No internet or a firewall | Connect and press **Download latest** on the Map tab |
| "Something went wrong" message | Unexpected error | **About → Copy diagnostics** and include it in your report |

Still stuck? Copy the diagnostics (**About → Copy diagnostics**) and send them with a description of what you did. Or use **Feedback ▾ → Report a bug**, which fills in the app version and OS for you.

## See also
[Getting Started](Getting-Started) · [Log and Diagnostics](Log-and-Diagnostics) · [Glossary](Glossary)
