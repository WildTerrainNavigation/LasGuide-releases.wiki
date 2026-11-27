# Getting started: your first map in Simple mode

Make a first orienteering base map from a LiDAR tile in a few minutes. The example uses one USGS 3DEP tile from Duplin County, North Carolina. It's in US survey feet (NAD83(2011) / North Carolina ftUS), so you'll also see the automatic conversion to meters.

In LasGuide 1.5.5, Simple mode (**Expert mode: Off**) uses five tasks: **Find LiDAR**, **Extract map data**, **Make map**, **Adjust map**, and **Output**. The walkthrough and screenshots below are still from v1.5.3 and use the older step-bar labels (including **③ LiDAR analysis**). The ideas are the same: add files or find LiDAR, select the area, run the map, then open the `.omap` or `.ocd`. A fresh 1.5.5 walkthrough still needs capturing. Analysis tools are in [Expert mode](Advanced-Mode) — see [Analysis Suite](Analysis-Suite).

## What you need
- One or more `.laz` or `.las` tiles with **ground points (class 2)**. Most national LiDAR downloads have them, including USGS 3DEP.
- Internet access the first time, for the pullauta download and the map background.

## Steps

A few labels in the screenshots may differ from the app; the text uses the names you see in the app.

**1. Start the app.**
![The main window on first launch in Simple mode in v1.5.3: Expert mode Off, the How to start? card on the map, and OpenStreetMap loading behind the card](images/v152-how-to-start.png)
The app opens in **Simple** mode with an empty file list. OpenStreetMap loads behind the **How to start?** card. The map starts where you last left it. On the very first launch it makes a rough guess from your computer's time zone (here Europe). New maps start at **Forest 1:7500 (ISOM)**; the scale **1:7500** is on the right of the step bar.
1. **Expert mode: Off** is selected. Leave it.
2. **Files › Add folder…** adds every `.laz`/`.las` in a folder and in folders inside it. This is only on the Files menu, not on the Input files panel.
3. **Files › Add files…** picks single files. You can mix files from several folders.
4. **View › Find LiDAR…** searches for public LiDAR for an area and, where LasGuide can, downloads it ([Finding LiDAR](Finding-LiDAR)). That includes the United States, Canada, several European countries and parts of the UK.
5. **Output:** is where results go. It's filled in when you add files.
6. **Map type** starts at Forest 1:7500 (ISOM). **Symbol set** is Automatic (ISOM 2017-2) until you pick otherwise. **Contour interval (m):** 5 m is the best start for pullauta's form lines.
7. **Using 7 of 8 cores** in the status bar: how many tiles pullauta works on at once. The app picks this for your PC. You can change it under the Map tab's advanced options.
8. **How to start?** shows while the file list is empty. The card sits on the map, with the basemap visible behind it. Click **×** or **Got it** (or press Esc) to close it. It offers three ways in: **Find area on map** (zoom in, draw, or turn on **Show parks** and click a park), **Use my own LiDAR files** (the same as **Files › Add files…**), and **Find LiDAR for an area** (the same as **View › Find LiDAR…**).

9. **③ LiDAR analysis** (and **▶ Start** on the Map tab) is grayed out until a file is checked.
10. The log: the **▾ Log** section at the bottom of the window, or **View ▾ › Log** ([Log and diagnostics](Log-and-Diagnostics)).

**2. Add your tiles.**
![One tile loaded: file list row, tile outline on the map, selection summary, Info / CRS button, the cores line, Start and the run-time estimate, numbered 1-7](images/gs-02-file-loaded-annotated.png)
Open **Files › Add files…** and pick your tiles. The map moves to your files.
1. Each file gets a row. The **Use** box checks it in or out (Space works too), and **Status** says *to process*.
2. The tile is drawn as an outline on the map: **dark gray** for a tile not run yet. Click it, or use **① Select area** in the map toolbar, and it's selected with a **solid red** outline ([Crop and map types](Crop-and-Map-Types)). Check it's in the right place. If it lands in the ocean, see [File info and CRS](File-Info-and-CRS).
3. The line under the list shows how many files are selected and their total size.
4. The **ⓘ** button (**Info / CRS…**) above the file list shows each file's coordinate system and units ([File info and CRS](File-Info-and-CRS)).
5. **Using N of M cores** is how many tiles run at once. Change it under **▸ Show advanced options** → **CPU cores to use:**.
6. **③ LiDAR analysis** is now active.
7. The **run-time estimate** (here *~2 s*) says roughly how long the run will take.

**① Select area.** With many tiles, drag on the map with **① Select area** (the default map tool) to pick your area. LasGuide brings in every 2×2 km tile the box touches, shown with a solid red outline. With no files loaded yet, the same drag opens **Find LiDAR…** for that area. To trim the tiles further, turn on Expert mode and use **Crop** on the map toolbar ([Crop and map types](Crop-and-Map-Types)).

**3. Check the estimate, then press Start.**
![The bottom bar: Start, the run-time estimate next to it, and Cancel, numbered 1-3](images/start-bar-eta-annotated.png)
1. **③ LiDAR analysis** (or Ctrl+Enter, or **▶ Start** on the Map tab) runs every checked file.
2. The **estimate** is worked out from the number of points, the steps that will run and the cores in use. It's shown as *~45 s*, *~10 min* or *~2 h*, and changes when you add files or change settings.
3. **Cancel** becomes active once the run starts.

There is one step bar at the top under the toolbar. It reads **① Select area › ② Extract map data › ③ LiDAR analysis › ④ Build map file**, then **Declination…** and **Results**. The map scale (for example **1:10000**) sits on the right of the bar. The bottom bar keeps only **Cancel**, the run's progress and the status bar. **Results** shows the last run's finished files again; the arrow beside it has **Results folder** and **Logs folder**. **Declination…** shows the map rotation for the `.omap` ([Export to OOM](Export-to-OOM)). Full list: [Menus](Menus#step-bar).

![The step bar in v1.5.3: steps ① to ④, Declination…, Results and the map scale 1:7500](images/v152-step-bar.png)

### What the colors mean

The top step bar and the **Run progress** chips use color differently: a green button and a green chip do not mean the same thing.

**The step bar** (**① Select area › ② Extract map data › ③ LiDAR analysis › ④ Build map file**), and the action buttons:

- **Green** on an action you can run (**Start**, **Continue**, **③ LiDAR analysis**, **Download**) means that action is ready. While a step is running, that running step is also shown in green. Only one of ②, ③ or ④ is running at a time: ② while OpenStreetMap downloads, ③ during the LiDAR analysis, and ④ while the map file is being saved.
- **Blue** on **Results** and other open actions means that action is ready (for example a finished run you can open). **① Select area** is a map tool: when it is on and nothing else is running, it can look highlighted in blue.
- **Gray** means the step or button is not available right now, not that it is finished. ② is gray and says *(off)* when **Work offline** is on, or when no area is selected. ③ is gray when no files are ticked, and while another step is running. ④, **Results** and **Declination…** stay gray until a map has been made, and **Results** and **Declination…** stay gray while LiDAR analysis runs.
- After OpenStreetMap data for the area is already downloaded, ② also shows a check mark.

**The Run progress chips** (**Info**, **Reproject**, **Merge**, **Crop**, **Hillshade**, **Map**). These sit in the left-hand **Run progress** section (Expert mode). In Basic mode you only see the **Map** chip. Click a chip to open its tab. In Expert mode, click **Merge** or **Crop** to turn that step on or off. What **Merge** does: [What Merge does](Merge-and-Crop#what-merge-does). The mark and the color go together:

| Mark | Color | Meaning |
|---|---|---|
| ○ | Gray | Off — this step is turned off, or there is nothing to do yet (for **Info**, no files are ticked). The chip also says *– off*. |
| ● | Quiet green-gray in light mode, blue-gray in dark mode | On and waiting, before a run starts. |
| ◌ | Amber / cream | Queued — this step will run, and is waiting its turn. |
| ◐ (a turning circle) | Pale green in light mode, dark blue in dark mode | Running now. A count such as *0/1* is the tiles done so far. |
| ✔ | Green | Done. |
| ✖ | Red | Failed. |
| – | Gray | Skipped — it was queued, but the run ended before it ran. The chip also says *– skipped*. |

In dark mode a running chip is blue, not green. Green on a chip means done. On the top step bar, green means that action is ready or that step is running now; blue means an open action such as **Results** is ready.


The first estimates on a new PC are rough. In our test the first run was estimated at ~2 s and took 10 s. The app learns from every finished run on your PC, so the estimates get closer.

Feet and lat/lon files are reprojected to UTM in meters first:
![Run in progress: Map chip waiting, file status "reprojecting", status bar "Reprojecting tile…", progress 17 %, Cancel, numbered 1-5](images/gs-03-reprojecting-annotated.png)
1. The **Map** chip shows ◌ (waiting) while the data is prepared.
2. The file's **Status** changes to *reprojecting*, and its outline turns **purple** while it runs.
3. The status bar says what's happening in plain words, with the tile name and points done.
4. Percent and elapsed time.
5. **Cancel** stops the run at any point.

**4. pullauta makes the map.**
![pullauta running: status bar "Pullauta: tile 1 of 1 running…" and the running tile's outline](images/gs-04-pullauta-running.png)
The status changes to *Pullauta: tile 1 of 1 running…*. The first run also downloads pullauta (about a second). In testing, this 1.5 km tile took 10 seconds from Start to Finished, including the reprojection.

**5. Read the Finished window.**
![Finished window: tiles processed, elapsed time with the estimate, list of output files, and buttons Open selected, Open output folder, Open map, View log, numbered 1-7](images/gs-05-finished-annotated.png)
1. How many tiles were processed.
2. **Elapsed** time (with pullauta's share), then the **estimate** in brackets, so you can compare them, and the output folder. The line below says when files were **reprojected to UTM automatically**.
3. Every file that was written: map PNGs, DXF vectors, and the prepared LAZ.
4. **Open selected** opens the file you clicked in the list.
5. **Open output folder** opens the folder in Explorer, Finder or your file manager.
6. **Open map** opens the main map PNG.
7. **View log** opens the log.

To see this window again later, use **Files › Open recent › your project › Show results…** ([Settings and options](Settings-and-Advanced-Options#steps)).

**6. Check the map on the basemap.**
![The finished map drawn over OpenStreetMap inside a green (done) tile outline](images/gs-06-map-overlay.png)
Close the Finished window. The finished map is drawn over the basemap inside a **green** (done) outline, so you can check it lines up with roads and buildings.

## What you get
For each tile, in the output folder: `NAME.png` (the map), `NAME_depr.png` (with depressions), `NAME_vege.png`, `NAME_undergrowth.png`, `.pgw` world files, and DXF vectors (`_contours`, `_c2g`, `_c3g`, `_dotknolls`, `_formlines`, …). Load the PNG with its `.pgw` as a georeferenced template in OCAD or OpenOrienteering Mapper.

![Part of the finished map at a Duplin County hog farm: long barns as black blocks, contours and vegetation](images/out-nc-hog-farm-map.png)
*A crop of the map: the long hog barns come out as black building blocks.*

## Notes and tips
- Your original files are never changed. The app works on links or copies in its `work` folder.
- pullauta skips tiles that already have a finished PNG. To run them again, check **Re-process tiles that already have output (old files → backup folder)**.
- If the result looks 3× too big or the contours look odd, the units were wrong. See [US State Plane data](US-State-Plane-Data).

## See also
[Basic mode](Simple-Mode) · [Map generation](Map-Generation) · [Expert mode](Advanced-Mode) · [FAQ and troubleshooting](FAQ)
