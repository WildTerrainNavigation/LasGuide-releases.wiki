# FAQ and troubleshooting

Short answers first, then fixes for common problems. Each answer links to the full page.

## FAQ

### My data is in feet (US State Plane). Do I need to convert it?
No. **Simple mode** (Expert mode Off) reprojects feet and lat/lon files to UTM in meters automatically, and the Finished window says so. In **Expert**, keep **Reproject to UTM before processing** on (the default). → [US State Plane data](US-State-Plane-Data)

### My tile shows up in the ocean (or the wrong state). What's wrong?
The file header has the wrong CRS, for example meters where the data is in US feet. Press **Start**: the **CRS check** offers **Use EPSG:xxxx**, so click it. Or set **Source CRS** and check **Override file CRS** on the Reproject tab. → [US State Plane data: wrong header](US-State-Plane-Data#wrong-header-crs)

### macOS says the app is from an "unidentified developer" or "can't be opened".
The Mac builds aren't signed or notarized. The first time, **right-click the app → Open**, then **Open**. On newer macOS, use **System Settings → Privacy & Security → Open Anyway**. → [Installation](Installation#macos)

### Windows SmartScreen says "Windows protected your PC".
The app isn't code-signed yet. Click **More info → Run anyway**. → [Installation](Installation#windows-installer)

### Where are the logs?
**Help › Open logs folder** opens it. **Help › About LasGuide** shows the log file path and has **Copy diagnostics**. The file is `logs/lasguide.log` in your per-user data folder (Windows `%LOCALAPPDATA%\LasGuide`). → [Log and diagnostics](Log-and-Diagnostics)

### Can it do a 10 × 10 km area?
Yes. Add all the tiles (or one big file) and press **Start**. LasGuide splits big files into blocks of about 2 × 2 km, maps them side by side and merges them into one map as `merged_map.png` in a `merged/` folder inside the project folder, and the .omap is saved automatically, with the merged map as its single background picture. On our 8-core test computer the mapping of a 10 × 10 km area took about 8 minutes. LasGuide asks first before areas over 20 × 20 km or runs over about 1 hour. Finished tiles are skipped if you restart, and **Cancel** works at any time. → [Large areas](Large-Areas)

### Which scale and contour interval should I use for orienteering?
Pick a **Map type** on the Map tab: new maps start at **Forest 1:7500** (5 m contours); Forest 1:10000, Forest 1:15000, Sprint 1:4000 (2.5 m contours), or Custom are also available. An area over 5 km² is suggested as 1:10000, and you can change it any time. It sets the contour interval and symbol scale, and the .omap uses the same scale. Keep **Form lines: Normal**; pullauta's form lines are tuned for 5 m. → [Map generation](Map-Generation) · [Glossary](Glossary)

### How long will a run take?
Look next to **▶ Start** before you press it: the app shows a rough estimate such as *~10 min*. It's based on the number of points, the steps you've turned on and the cores in use. The first estimates on a new PC can be well off (in our test, ~2 s for a run that took 10 s), but the app learns from every run on your PC. After a run, the Finished window shows the actual time next to the estimate. → [Getting started](Getting-Started#steps)

### How many CPU cores does it use?
The Map tab says, for example, *Using 7 of 8 cores*. The app uses about one less than your CPU cores, and fewer if memory is short (about 2 GB per pullauta process). To change it, open **Files › Settings… › Processing** (untick **Choose processor cores automatically**), or **▸ Show advanced options** on the Map tab and set **CPU cores to use:**. → [Map generation](Map-Generation#options)

### How do I see the results of an earlier run again?
**Files › Open recent › your project › Show results…** reopens the Finished window with the list of output files, without running anything. → [Settings and options](Settings-and-Advanced-Options#steps)

### I don't have LiDAR. Where do I get it?
Use **Find LiDAR for an area**. It searches public LiDAR for your area — the United States (USGS 3DEP, NOAA Digital Coast, Kentucky, Pennsylvania and New York), Canada (NRCan / LidarBC), several European countries and parts of the UK — and, where LasGuide can, downloads it in the app. → [Finding LiDAR](Finding-LiDAR)

### I opened the .ocd in OCAD and the Symbol Box looks empty.
That is expected. LasGuide tags each object with its ISOM 2017-2 number, but it cannot ship OCAD's official symbol set. In OCAD go to **Map → Symbol Set Conversion**, pick your ISOM 2017 set (for example `Orienteering Map ISOM 2017 10 000.ocd`) and the CRT file `ISOM 2000 to ISOM 2017.ocdCrt`, then click **OK**. The Symbol Box fills with the official symbols. → [Using LasGuide maps in OCAD: symbols](OCAD‐symbols)

### Can I open the result in OpenOrienteering Mapper?
Yes. Every run saves a georeferenced OOM map on ISOM symbols automatically, in a new `omap-<time>` folder. **Layers › Save as .omap…** is still there for other options. → [Export to OOM (.omap)](Export-to-OOM)

### Can I tell whether an .omap was made by LasGuide?
Yes. **Files › Check file origin…** says whether LasGuide made the file and whether it has been edited since. → [Help menu](Help-Menu#check-file-origin)

### How is LasGuide different from OOM, OCAD or LAStools in QGIS?
LasGuide makes the orienteering base map from LiDAR; OOM and OCAD are where you draw the finished map, and LAStools in QGIS is a general GIS toolkit. → [How LasGuide compares](How-LasGuide-Compares) has a side-by-side table and when to use which.

### What's the difference between a DEM and the orienteering map?
A DEM is a grid of heights, good for contours, hillshade and slope. LasGuide also builds the orienteering map from the raw LiDAR points, including vegetation. → [DEMs and pullauta](DEMs-and-pullauta#faq-dem-vs-pullauta).

### Where are the settings?
**Files › Settings…** opens one window with seven tabs: General, Folders & saving, Map defaults, Processing, Tools, Network & data and Advanced. OK, Apply, Cancel and Reset to defaults are at the top. Nothing is saved until you press OK or Apply. → [Settings and options](Settings-and-Advanced-Options#the-settings-window)

### I moved a vegetation, cliff, knoll or marsh slider. Does it change my map?
Yes: most analysis settings are written into the saved map when you press **Make map** / **④ Build map file**. **Forest density** and **Canopy cover** (the marker where forest starts) reach the saved map; **Rough open land with scattered trees (404)** is saved too (404 on rough open land, 402 only on open land), and so is the cliff angle. The live greens update while you drag the Tune sliders. → [Analysis Suite](Analysis-Suite#what-changes-the-saved-map) · [The workflow](Workflow#7-tune-the-layers)

### Why are Form line position, Extra contours and roofs grey?
They are not working features yet. They are shown greyed, with the tip **Coming in a later version**, and they do not change the map. Boulder detection and, since 1.6.4, **Isolated trees** (Expert) are not on this list: both work and are off until you turn them on. Isolated trees draws lone trees as 417. → [Proposed releases](Proposed-releases#coming-in-a-later-version)

### Why are Forced zone and Hemisphere grey in Settings?
They only apply when **UTM zone** is set to **Force zone**. With **Auto – one zone for batch** LasGuide picks the zone for you. The **Processor cores** number is grey while **Choose processor cores automatically** is ticked. → [Settings and options](Settings-and-Advanced-Options#forced-zone-hemisphere-and-processor-cores)

### Does LasGuide find buildings from the LiDAR?
No. Buildings on the saved map come from OpenStreetMap (ISOM 521). Settings › Map defaults has an experimental, Expert-only box, **Paint building blocks on the map image**, that paints blocks on the map picture; it is not saved in the `.omap`. → [Glossary](Glossary)

### Does LasGuide replace field checking?
No. LasGuide gets you a base map faster, so you spend less time preparing at your desk and more time in the field. LiDAR shows the shape of the ground and the vegetation height, but it can't tell how runnable a forest is, how visible a feature is, or whether a boulder or pit is prominent enough to map. Use the LasGuide map as a starting point, then walk the area to check each feature's position, its prominence and how well it can be seen, and add or remove features as needed.

### Do I need LAStools, PDAL or Python?
No. Everything is built in.

### Does the app change my original files?
No. It works on links or copies in its `work` folder and writes new files to your output folder.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Log says "no ground points marked (class 2)" | Old LiDAR (e.g. USGS 2001) without a ground class | Nothing to do: the app marks the ground itself. The map may be rougher; newer LiDAR is better. → [Finding LiDAR](Finding-LiDAR) |
| "pullauta couldn't build the ground model for this data" | pullauta stopped on this data | Try a smaller crop or newer LiDAR. If it keeps happening, **Help › Report a problem…**. |
| The map is 3× too big, contours look odd | Data in feet was mapped as meters (**Run anyway** on feet in Expert mode) | Run again with Reproject on. In Simple mode it's automatic. → [US State Plane data](US-State-Plane-Data) |
| A **CRS check** dialog appears at Start | The header CRS doesn't fit the data's location | Click **Use EPSG:xxxx**. → [US State Plane data](US-State-Plane-Data#wrong-header-crs) |
| A **UTM check** dialog: "no CRS … can't be checked" | The file has no CRS | Expert → Reproject → **Source CRS** with the right EPSG code |
| "pullauta needs coordinates in meters" (Expert) | Feet/lat-lon with Reproject off, guard on | Check **Reproject to UTM before processing** and press Start again |
| A tile was skipped / nothing new happened | The tile already has `NAME.png` | Check **Re-process tiles that already have output** |
| The log says "already reprojected … – skipped" | The tile was reprojected in an earlier run and hasn't changed | Expected, it saves time. Delete `work/prep/utm/` to force a new reprojection. → [Reproject to UTM](Reproject-to-UTM#run-it-again) |
| I can't find **Clip** or **Draw clip** | It's called **Crop** | Use **Crop area** on the map toolbar or the **Merge/Crop** tab. → [Crop and map types](Crop-and-Map-Types) |
| "The app closed unexpectedly last time." at start | The app crashed or was killed in the last session | Click **Copy diagnostics** and send it with your report. **Open log** shows the crash log. → [Log and diagnostics](Log-and-Diagnostics#crash-logs-and-session-restore) |
| The Finished window says *Finished with warnings* and *no contours* | The tile has no ground points, or is flat or water | Check the warning line and **View log**. Try a newer dataset ([Finding LiDAR](Finding-LiDAR)) or a smaller crop area. |
| Hillshade log says "area too large for 1.0 m – using X m" | The area is over 25 M cells | Expected for big areas: the hillshade grid is made coarser. → [Hillshade](Hillshade) |
| A lake or lagoon is streaky, flat or "open land" | No ground returns over water | Expected. Draw water by hand in OCAD/OOM. → [Hillshade](Hillshade#notes-and-tips) |
| "no ground… lowest point per cell" warning | The tile has no class 2 points | Use a classified tile. Check with **Count point classes**. → [File info and CRS](File-Info-and-CRS) |
| Wrong state or zone in Info / CRS for good files | **Override file CRS** is still on | Click **Turn off** in the yellow bar under the file list |
| Basemap is blank | No internet | The map switches to *Blank (offline)* and keeps working. Tiles are cached. |
| pullauta download fails on first Start | No internet or a firewall | Connect and press **Download latest** on the Map tab, or in **Files › Settings… › Tools** |
| "Something went wrong" message | Unexpected error | **Help › Copy diagnostics** and include it in your report |
| A LiDAR search or download fails or hangs | The download service may be down, or your network blocks it | **Files › Check data sources…** shows which services this computer can reach. → [Help menu](Help-Menu#check-data-sources) |

Still stuck? Use **Help › Report a problem…**. It opens a bug form with the app version, Windows and the last step and last error filled in (with file names, names and coordinates taken out), and you add what you did. Paste **Help › Copy diagnostics** into it too. → [Help menu](Help-Menu#report-a-problem)

### Why is Generate DEM on the Raster DEM tab and in the Layers picker?

They are the same action. Both write a bare-earth GeoTIFF, a hillshade, and (if **Also make slope map** is on) a slope picture. The left **Raster DEM** tab is the tools path, with **Grid size** and **Open folder**. The Layers picker puts **Generate DEM** first because the other CREATE tools need its grid. **Contours** and **Advanced** also need WhiteboxTools, which read that GeoTIFF. → [Why Generate DEM is in two places](Analysis-Suite#why-generate-dem-is-in-two-places)

### Vegetation is grey after I reopen a project, or I had to remake contours to get vegetation

Opening a project adopts the DEM already in the folder. Press **Vegetation** on its own; you do not need the CREATE **Contours** tool. If the button is still grey, hover it — it stays grey only until a DEM is ready. → [The workflow](Workflow#6-generate-the-dem-then-the-analysis-pictures-expert)

### The window looked frozen on “Saving the .omap…” or the progress bar never finished

The bottom progress bar reaches 100 % when a step finishes successfully. Cancel or a failed step clears the bar, the busy status and the locked controls. A failed `.omap` save clears the **Saving the .omap…** status. Check **Help › Open logs folder**, then try **Make map** again. Prefer **Cancel**, then retry, over force-quitting. → [If it seems frozen](Workflow#if-it-seems-frozen)

## See also
[Getting started](Getting-Started) · [Log and diagnostics](Log-and-Diagnostics) · [Glossary](Glossary)
