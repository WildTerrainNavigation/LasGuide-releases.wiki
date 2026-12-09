# Getting started: your first map

Make a first orienteering base map from LiDAR in a few minutes. Leave **Expert mode** **Off** for the everyday path. LasGuide is free for non-commercial use.

These pages describe the first-map path. The step-by-step order after LiDAR analysis — Tune, Compare, and what to wait for — is on [The workflow](Workflow). A short reminder is the [Help Guide](Help-Guide).

![The main window on first launch, Expert mode off](images/screens/basic-mode.png)
*The main window on first launch with Expert mode off (Basic). The How to start card offers three ways in: **Find area on map**, **Use my own LiDAR files** and **Find LiDAR for an area**.*

```mermaid
flowchart TD
    start[Open LasGuide — Expert mode Off] --> howto[How to start?]
    howto --> own[Use my own LiDAR files]
    howto --> find[Find LiDAR for an area]
    howto --> map[Find area on map — zoom in, draw, or Show parks]
    own --> files[Tiles appear in the file list]
    find --> finder[View > Find LiDAR — search, choose data, download]
    finder --> files
    map --> files
    files --> osm[2 Extract map data]
    osm --> make[3 Make map]
    make --> adjust[4 Adjust map]
    adjust --> out[5 Output — .omap and .ocd]
    out --> ocad[If the OCAD Symbol Box looks empty: Map > Symbol Set Conversion > OK]
```

## What you need

- One or more `.laz` or `.las` tiles with **ground points (class 2)**. Most national LiDAR downloads have them, including USGS 3DEP. Or use [Find LiDAR](Finding-LiDAR) to download public data for an area.
- Internet access the first time, for the pullauta download and the map background.

## Steps

**1. Start the app.** Leave **Expert mode: Off**. The step bar is **① Find LiDAR** → **② Extract map data** → **③ Make map** → **④ Adjust map** → **⑤ Output**, then **Declination…** and **Output files**.

1. **Files › Add folder…** adds every `.laz`/`.las` in a folder and in folders inside it. This is only on the Files menu, not on the Input files panel.
2. **Files › Add files…** picks single files. **How to start? › Use my own LiDAR files** is the same command.
3. **View › Find LiDAR…** (or **How to start? › Find LiDAR for an area**, or **① Find LiDAR**) searches for public LiDAR and, where LasGuide can, downloads it. → [Finding LiDAR](Finding-LiDAR)
4. **How to start? › Find area on map** lets you zoom in, draw, or tick **Show parks** and click a park. **×** or Esc dismisses the card.
5. **Output:** is where results go. It's filled in when you add files.
6. **Map type** starts at Forest 1:7500 (ISOM). **Symbol set** is Automatic (ISOM 2017-2) until you pick otherwise. **Contour interval:** 5 m is the best start for pullauta's form lines.
7. **③ Make map** is grey until a file is checked.

Full menus: [Menus](Menus).

**2. Add your tiles or download an area.** Open **Files › Add files…** or finish a Find LiDAR download. The map moves to your files. Each file gets a row; the **Use** box checks it in or out. The tile is drawn as an outline on the map (**dark gray** if it has not been run yet). Click it, or drag a box, and it is selected with a **solid red** outline. Check it is in the right place. If it lands in the ocean, see [File info and CRS](File-Info-and-CRS).

The **ⓘ** button (**Info / CRS…**) shows each file's coordinate system and units. **Using N of M cores** is how many tiles run at once (change it under **▸ Show advanced options**).

**3. Extract map data, then make the map.** Press **② Extract map data** if you want OpenStreetMap roads, water and buildings in the map (needs internet; skipped when **Files › Work offline** is on). Then press **③ Make map**. Feet and lat/lon files are reprojected to UTM in meters first. The first run also downloads pullauta.

**Cancel** on the bottom bar stops the run. Finished tiles are kept.

In **Expert mode: On**, the run pauses after the LiDAR step so you can use the analysis tools. A blue **Make map** button is pinned above the layers. Expert mode Off carries straight on to the map file. → [The workflow](Workflow#5-lidar-analysis-and-in-basic-make-map)

**4. Read the Finished window, then open the map file.** **⑤ Output** / **Output files** opens the finished `.omap` (and `.ocd`, unless you turned that off). To see the Finished window again later, use **Files › Open recent › your project › Show results…**.

If you open the `.ocd` in OCAD and the Symbol Box looks empty, use **Map → Symbol Set Conversion**: pick your ISOM 2017 symbol set and the ISOM 2000 to ISOM 2017 CRT, then click **OK**. → [Using LasGuide maps in OCAD: symbols](OCAD‐symbols)

### What the colors mean

The top step bar and the **Run progress** chips use color differently: a blue button and a green chip do not mean the same thing.

**The step bar** (in Expert mode Off: **① Find LiDAR › ② Extract map data › ③ Make map › ④ Adjust map › ⑤ Output**; in Expert mode On: **① Select area › ② Extract map data › ③ LiDAR analysis › ④ Build map file**), and the action buttons:

- Only one button is filled at a time: the next thing to press, in **blue** (for example **Start**, **Continue to choose your data**, **③ Make map** or **Download the files**). Green is never a filled button. Hover over a grey one and the tip says why it is grey. In Basic the active task is an outlined chip, and nothing is filled while a step runs.
- A finished step on the step bar is a plain button with a green tick, and later steps are grey. While **Make map** is on screen, the **④** step shows it is current with a blue outline instead of a second blue button. **① Select area** / **① Find LiDAR** is a map or finder tool: when it is on and nothing else is running, it can look highlighted in blue.
- **Gray** means the step or button is not available right now, not that it is finished. ② is gray when **Work offline** is on, or when no area is selected. ③ is gray when no files are ticked, and while another step is running. **Output files** and **Declination…** stay gray until a map has been made.
- After OpenStreetMap data for the area is already downloaded, ② also shows a check mark.

**The Run progress chips** (**Info**, **Reproject**, **Merge**, **Crop**, **Hillshade**, **Map**). These sit in the left-hand **Run progress** section (Expert mode). In Expert mode Off you only see the **Map** chip. Click a chip to open its tab. In Expert mode, click **Merge** or **Crop** to turn that step on or off. What **Merge** does: [What Merge does](Merge-and-Crop#what-merge-does). The mark and the color go together:

| Mark | Color | Meaning |
|---|---|---|
| ○ | Gray | Off — this step is turned off, or there is nothing to do yet. The chip also says *– off*. |
| ● | Quiet green-gray in light mode, blue-gray in dark mode | On and waiting, before a run starts. |
| ◌ | Amber / cream | Queued — this step will run, and is waiting its turn. |
| ◐ (a turning circle) | Pale green in light mode, dark blue in dark mode | Running now. A count such as *0/1* is the tiles done so far. |
| ✔ | Green | Done. |
| ✖ | Red | Failed. |
| – | Gray | Skipped — it was queued, but the run ended before it ran. The chip also says *– skipped*. |

In dark mode a running chip is blue, not green. Green on a chip means done. On the top step bar, a green tick means done, and the next button to press is the one blue button.

The first estimates on a new PC are rough. The app learns from every finished run on your PC, so the estimates get closer.

## What you get

For each tile, in the run folder: the map PNG and its `.pgw` world file, vegetation and undergrowth pictures, `LasGuide map info.txt`, and the `.omap` / `.ocd`. Load the `.omap` in OpenOrienteering Mapper; the hillshade and the map image come along as georeferenced templates next to it. See [Project files and folders](Project-Files-and-Folders) and [Export to OOM](Export-to-OOM).

## Notes and tips

- Your original files are never changed. The app works on links or copies in its `work` folder.
- pullauta skips tiles that already have a finished PNG. To run them again, check **Re-process tiles that already have output**.
- If the result looks 3× too big or the contours look odd, the units were wrong. See [US State Plane data](US-State-Plane-Data).
- Analysis tools (Slope, Vegetation, Compare…) are in [Expert mode](Advanced-Mode) / [Analysis Suite](Analysis-Suite). Everyday mode still writes the default templates.

## See also

[Simple mode](Simple-Mode) · [Finding LiDAR](Finding-LiDAR) · [Menus](Menus) · [Layers](Layers) · [Map generation](Map-Generation) · [Export to OOM](Export-to-OOM) · [Expert mode](Advanced-Mode) · [Project files and folders](Project-Files-and-Folders) · [FAQ and troubleshooting](FAQ)
