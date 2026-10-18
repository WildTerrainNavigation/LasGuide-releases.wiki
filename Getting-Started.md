# Getting Started: your first map in Simple mode

Make a first orienteering base map from a LiDAR tile in a few minutes. The example uses one USGS 3DEP tile from Duplin County, North Carolina. It's in US survey feet (NAD83(2011) / North Carolina ftUS), so you'll also see the automatic conversion to meters.

## What you need
- One or more `.laz` or `.las` tiles with **ground points (class 2)**. Most national LiDAR downloads have them, including USGS 3DEP.
- Internet access the first time, for the pullauta download and the map background.

## Steps

**1. Start the app.**
![Main window on first launch in Simple mode, with numbered callouts on the mode switch, Add folder, Add files, Output, Contour interval, Start and Log](images/gs-01-launch-empty-annotated.png)
The app opens in **Simple** mode with an empty file list and a map of your last view.
1. **✓ Simple** is selected. Leave it.
2. **Add folder…** adds every `.laz`/`.las` in a folder. Tick **subfolders** first to search below it.
3. **Add files…** picks single files. You can mix files from several folders.
4. **Output:** is where results go. It's filled in when you add files.
5. **Contour interval (m):**: 5 m is the best start for pullauta's form lines.
6. **▶ Start** is grayed out until a file is ticked.
7. **Log ▴** opens the log drawer.

**2. Add your tiles.**
![One tile loaded: file list row, red tile outline on the map, selection summary, Info / CRS button and Start, numbered 1-5](images/gs-02-file-loaded-annotated.png)
Click **Add files…** and pick your tile(s).
1. Each file gets a row. The **Use** box ticks it in or out (Space works too), and **Status** says *to process*.
2. The tile is drawn as a **red outline** on the map. Check it's in the right place. If it lands in the ocean, see [File Info and CRS](File-Info-and-CRS).
3. The line under the list shows how many files are selected and their total size.
4. **Info / CRS…** shows each file's coordinate system and units ([File Info and CRS](File-Info-and-CRS)).
5. **▶ Start** is now active.

**3. Press Start.** Press **▶ Start** or Ctrl+Enter. Feet and lat/lon files are reprojected to UTM in meters first:
![Run in progress: Map chip waiting, file status "reprojecting", status bar "Reprojecting tile…", progress 17 %, Cancel, numbered 1-5](images/gs-03-reprojecting-annotated.png)
1. The **Map** chip shows ◌ (waiting) while the data is prepared.
2. The file's **Status** changes to *reprojecting*, and its outline turns blue.
3. The status bar says what's happening in plain words, with the tile name and points done.
4. Percent and elapsed time.
5. **Cancel** stops the run at any point.

**4. pullauta makes the map.**
![pullauta running: status bar "Pullauta: tile 1 of 1 running…" and a blue tile outline](images/gs-04-pullauta-running.png)
The status changes to *Pullauta: tile 1 of 1 running…*. The first run also downloads pullauta (about a second). In testing, this 1.5 km tile took 9 seconds from Start to Finished, including the reprojection.

**5. Read the Finished pop-up.**
![Finished pop-up: summary lines, list of output files, and buttons Open selected, Open output folder, Open map, View log, numbered 1-6](images/gs-05-finished-annotated.png)
1. Summary: tiles processed, elapsed time, output folder, and a note when files were **reprojected to UTM automatically**.
2. Every file that was written: map PNGs, DXF vectors, and the prepared LAZ.
3. **Open selected** opens the file you clicked in the list.
4. **Open output folder** opens the folder in Explorer, Finder or your file manager.
5. **Open map** opens the main map PNG.
6. **View log** opens the log.

**6. Check the map on the basemap.**
![The finished map drawn over OpenStreetMap inside a green (done) tile outline](images/gs-06-map-overlay.png)
Close the pop-up. The finished map is drawn over the basemap inside a **green** (done) outline, so you can check it lines up with roads and buildings.

## What you get
For each tile, in the output folder: `NAME.png` (the map), `NAME_depr.png` (with depressions), `NAME_vege.png`, `NAME_undergrowth.png`, `.pgw` world files, and DXF vectors (`_contours`, `_c2g`, `_c3g`, `_dotknolls`, `_formlines`, …). Load the PNG with its `.pgw` as a georeferenced template in OCAD or OpenOrienteering Mapper.

![Part of the finished map at a Duplin County hog farm: long barns as black blocks, contours and vegetation](images/out-nc-hog-farm-map.png)
*A crop of the map: the long hog barns come out as black building blocks.*

## Notes and tips
- Your original files are never changed. The app works on links or copies in its `work` folder.
- pullauta skips tiles that already have a finished PNG. To run them again, tick **Re-process tiles that already have output (old files → backup folder)**.
- If the result looks 3× too big or the contours look odd, the units were wrong. See [US State Plane data](US-State-Plane-Data).

## See also
[Simple Mode](Simple-Mode) · [Map Generation](Map-Generation) · [Advanced Mode](Advanced-Mode) · [FAQ and Troubleshooting](FAQ)
