# FAQ and Troubleshooting

Short answers first, then fixes for common problems. Each answer links to the full page.

## FAQ

### My data is in feet (US State Plane). Do I need to convert it?
No. **Simple mode** reprojects feet and lat/lon files to UTM in meters automatically, and the Finished window says so. In **Advanced**, keep **Reproject to UTM before processing** on (the default). → [US State Plane data](US-State-Plane-Data)

### My tile shows up in the ocean (or the wrong state). What's wrong?
The file header has the wrong CRS, for example meters where the data is in US feet. Press **Start**: the **CRS check** offers **Use EPSG:xxxx**, so click it. Or set **Source CRS** and check **Override file CRS** on the Reproject tab. → [US State Plane data: wrong header](US-State-Plane-Data#wrong-header-crs)

### macOS says the app is from an "unidentified developer" or "can't be opened".
The Mac builds aren't signed or notarized. The first time, **right-click the app → Open**, then **Open**. On newer macOS, use **System Settings → Privacy & Security → Open Anyway**. → [Installation](Installation#macos)

### Windows SmartScreen says "Windows protected your PC".
The app isn't code-signed yet. Click **More info → Run anyway**. → [Installation](Installation#windows-installer)

### Where are the logs?
**Help › Open logs folder** opens it. **Help › About LasGuide** shows the log file path and has **Copy diagnostics**. The file is `logs/lasguide.log` in your per-user data folder (Windows `%LOCALAPPDATA%\LasGuide`). → [Log and Diagnostics](Log-and-Diagnostics)

### Can it do a 10 × 10 km area?
Yes. Add all the tiles (or one big file) and press **Start**. From v1.3.6, LasGuide splits big files into blocks of about 2 × 2 km, maps them side by side and merges them into one map in `OUT/merged/`, and the .omap is saved automatically, with the merged map as its single background picture (v1.3.7; before that it had one picture per block). On our 8-core test computer the mapping of a 10 × 10 km area took about 8 minutes. LasGuide asks first before areas over 20 × 20 km or runs over about 1 hour. Finished tiles are skipped if you restart, and **Cancel** works at any time. → [Large Areas](Large-Areas)

### Which scale and contour interval should I use for orienteering?
Pick a **Map type** on the Map tab: Forest 1:10000 or Forest 1:7500 (5 m contours) or Sprint 1:4000 (2.5 m contours). It sets the contour interval and symbol scale, and the .omap uses the same scale. Keep **Form lines: Normal**; pullauta's form lines are tuned for 5 m. → [Map Generation](Map-Generation) · [Glossary](Glossary)

### How long will a run take?
Look next to **▶ Start** before you press it: the app shows a rough estimate such as *~10 min*. It's based on the number of points, the steps you've turned on and the cores in use. The first estimates on a new PC can be well off (in our test, ~2 s for a run that took 10 s), but the app learns from every run on your PC. After a run, the Finished window shows the actual time next to the estimate. → [Getting Started](Getting-Started#steps)

### How many CPU cores does it use?
The Map tab says, for example, *Using 7 of 8 cores*. The app uses about one less than your CPU cores, and fewer if memory is short (about 2 GB per pullauta process). To change it, open **▸ Show advanced options** on the Map tab and set **CPU cores to use:**. → [Map Generation](Map-Generation#options)

### How do I see the results of an earlier run again?
**Project ▾ › Open recent › your project › Show results…** reopens the Finished window with the list of output files, without running anything. → [Settings and Advanced Options](Settings-and-Advanced-Options#steps)

### I don't have LiDAR. Where do I get it?
Use **Find LiDAR for an area**. It searches free USGS 3DEP, NOAA Digital Coast, Kentucky, Pennsylvania and New York data (US) and NRCan / LidarBC data (Canada) for your area and downloads only what you need. → [Finding LiDAR](Finding-LiDAR)

### Can I open the result in OpenOrienteering Mapper?
Yes. From v1.3.6 every run saves a georeferenced OOM map on ISOM symbols automatically, in a new `omap-<time>` folder. **Layers › Save as .omap…** is still there for other options. → [Export to OOM (.omap)](Export-to-OOM)

### Can I tell whether an .omap was made by LasGuide?
Yes. **Add LiDAR › Check file origin…** says whether LasGuide made the file and whether it has been edited since. → [Help menu](Help-Menu#check-file-origin)

### How is LasGuide different from OpenOrienteering Mapper (OOM) and OCAD's Map Wizard?
LasGuide makes the base map. OOM and OCAD are where you draw the finished map.

- **LasGuide** is a free desktop app that turns LiDAR (`.laz` / `.las`) into a first orienteering base map in a few clicks. It can find and download public LiDAR for your area, reprojects it to UTM, and makes the hillshade, contours, form lines and vegetation with pullauta. Big areas are split into blocks and merged back into one map. You get a georeferenced `.omap` on ISOM symbols. LasGuide isn't a map editor.
- **OpenOrienteering Mapper** is a free map editor. It doesn't process LiDAR itself: height data has to be turned into images in other software first, then loaded as a template. LasGuide does that step, so the two work together. Open LasGuide's `.omap` in OOM and start mapping.
- **OCAD** is paid map software with a yearly subscription. Its LiDAR tools (the **DEM Import Wizard** and the **LiDAR Point Cloud Manager**) come with the Orienteering and Mapping Solution editions and work inside OCAD. They import `.las` / `.laz` and make contours, hillshade, slope and vegetation maps as background maps in your OCAD map. The **New Map Wizard** sets up a georeferenced map and can bring in OpenStreetMap and other geodata. If you already map in OCAD, its own tools may be all you need.

| | LasGuide | OOM | OCAD (Orienteering edition) |
|---|---|---|---|
| Cost | Free | Free | Yearly subscription |
| Main job | LiDAR → base map | Drawing the map | Drawing the map, plus LiDAR tools |
| Reads `.laz` / `.las` | Yes | No, it loads finished images or DXF as templates | Yes, DEM Import Wizard |
| Contours, hillshade, vegetation | Yes, with pullauta | No | Yes |
| Big areas | Split and merged automatically | – | An XML script processes the tiles and merges them |
| Draw and edit the map | No, use OOM | Yes | Yes |
| Saves | `.omap`, plus PNG and DXF | `.omap`, `.ocd` | `.ocd` |

LasGuide doesn't write `.ocd` files. To use its map in OCAD, open the `.omap` in OOM and save it as OCAD 12. → [Export to OOM (.omap)](Export-to-OOM#ocad) · [Large Areas](Large-Areas) · [Finding LiDAR](Finding-LiDAR)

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
| The map is 3× too big, contours look odd | Data in feet was mapped as meters (**Run anyway** on feet in Advanced mode) | Run again with Reproject on. In Simple it's automatic. → [US State Plane data](US-State-Plane-Data) |
| A **CRS check** dialog appears at Start | The header CRS doesn't fit the data's location | Click **Use EPSG:xxxx**. → [US State Plane data](US-State-Plane-Data#wrong-header-crs) |
| A **UTM check** dialog: "no CRS … can't be checked" | The file has no CRS | Advanced → Reproject → **Source CRS** with the right EPSG code |
| "pullauta needs coordinates in meters" (Advanced) | Feet/lat-lon with Reproject off, guard on | Check **Reproject to UTM before processing** and press Start again |
| A tile was skipped / nothing new happened | The tile already has `NAME.png` | Check **Re-process tiles that already have output** |
| The log says "already reprojected … – skipped" | The tile was reprojected in an earlier run and hasn't changed | Expected, it saves time. Delete `work/prep/utm/` to force a new reprojection. → [Reproject to UTM](Reproject-to-UTM#run-it-again) |
| I can't find **Clip** or **Draw clip** | It's called **Crop** | Use **Crop area** on the map toolbar or the **Merge/Crop** tab. → [Crop and Map Types](Crop-and-Map-Types) |
| There's no v1.3.9 download for my Mac or Linux PC | v1.3.9 is Windows only | Use [v1.3.3](https://github.com/wdickin/LasGuide-releases/releases/tag/v1.3.3). → [Installation](Installation) |
| "The app closed unexpectedly last time." at start | The app crashed or was killed in the last session | Click **Copy diagnostics** and send it with your report. **Open log** shows the crash log. → [Log and Diagnostics](Log-and-Diagnostics#crash-logs-and-session-restore) |
| The Finished window says *Finished with warnings* and *no contours* | The tile has no ground points, or is flat or water | Check the warning line and **View log**. Try a newer dataset ([Finding LiDAR](Finding-LiDAR)) or a smaller crop area. |
| Hillshade log says "area too large for 1.0 m – using X m" | The area is over 25 M cells | Expected for big areas: the hillshade grid is made coarser. → [Hillshade](Hillshade) |
| A lake or lagoon is streaky, flat or "open land" | No ground returns over water | Expected. Draw water by hand in OCAD/OOM. → [Hillshade](Hillshade#notes-and-tips) |
| "no ground… lowest point per cell" warning | The tile has no class 2 points | Use a classified tile. Check with **Count point classes**. → [File Info and CRS](File-Info-and-CRS) |
| Wrong state or zone in Info / CRS for good files | **Override file CRS** is still on | Click **Turn off** in the yellow bar under the file list |
| Basemap is blank | No internet | The map switches to *Blank (offline)* and keeps working. Tiles are cached. |
| pullauta download fails on first Start | No internet or a firewall | Connect and press **Download latest** on the Map tab |
| "Something went wrong" message | Unexpected error | **Help › Copy diagnostics** and include it in your report |
| A LiDAR search or download fails or hangs | The download service may be down, or your network blocks it | **Add LiDAR › Check data sources…** shows which services this computer can reach. → [Help menu](Help-Menu#check-data-sources) |

Still stuck? Use **Help › Report a problem…**. It opens a bug form with the app version, Windows and the last step and last error filled in (with file names, names and coordinates taken out), and you add what you did. Paste **Help › Copy diagnostics** into it too. → [Help menu](Help-Menu#report-a-problem)

## See also
[Getting Started](Getting-Started) · [Log and Diagnostics](Log-and-Diagnostics) · [Glossary](Glossary)
