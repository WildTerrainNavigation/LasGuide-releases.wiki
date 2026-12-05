# Settings and options

Where settings are kept, how **▸ Show advanced options** works, recent projects, the theme, and where the app stores its files.

This page describes LasGuide **1.5.8**. The Settings window below is new in **1.5.7**.

## Where to find it

- **Files › Settings…** opens the **Settings window** (1.5.7 and later), described in the next section. In 1.5.5 and 1.5.6 this window only held the WhiteboxTools setup.

- **▸ Show advanced options** at the bottom of each tab (Map, and in Expert: Reproject, Merge/Crop, Hillshade, and Raster DEM).
- The top bar is **Files ▾**, **View ▾**, **Analysis ▾**, **Help ▾**, the **Expert mode** On/Off switch and **SUPPORT LASGUIDE**. **Map files** and **Declination…** are on the step bar. The arrow beside **Map files** has **Results folder**, **Logs folder** and **Vegetation preview…**. Full list: [Menus](Menus).

![Files menu, Expert mode on](images/menu-files-expert-1-6-2.png)
*Files menu, Expert mode on: the same items plus **Check file origin…** and **Check data sources…** at the end.*

![View menu, Expert mode off](images/menu-view-simple-1-6-2.png)
*View menu, Expert mode off: includes **Find LiDAR…**, but not New window / Windows.*

## The Settings window (1.5.7 and later)

**Files › Settings…** is one window for the program settings, save locations and defaults. A list of seven tabs is on the left and one pane on the right: **General**, **Folders & saving**, **Map defaults**, **Processing**, **Tools**, **Network & data** and **Advanced**.

**OK**, **Apply**, **Cancel** and **Reset to defaults** are one group at the very top of the window. They stay visible even when the window is short: only the settings below them scroll. **OK** saves and closes, **Apply** saves and stays open, **Cancel** drops what you changed. The window edits its own copies of the values, so nothing changes until you press OK or Apply.

**Reset to defaults** asks first, then fills in LasGuide's defaults and saves nothing until you press **OK** or **Apply**. Your **language** and your **usage-count choice** stay as they are.

*(The Settings window is shown on the [Menus](Menus) page; the list below is from the 1.5.8 app.)*

| Tab | What is on it |
|---|---|
| **General** | **Appearance:** Theme (Same as system, Light, Dark) and Text size. **Language and mode:** Language, and the Expert mode switch (the same one as on the toolbar). **Updates and privacy:** Check for updates when LasGuide starts; Share anonymous usage counts (off unless you turn it on; no file names, map data, locations or personal details); Show the support note when a new version opens. **Network:** Work offline. |
| **Folders & saving** | **Default output folder:** a new project starts with this output folder; when it is empty the last project's folder stays. **After a run:** Show the Finished window; Open the output folder when done; Clean up working files automatically; Keep working files (needed to remake the map file later); Also keep DXF files; Copy prepared LAZ to the output folder. **On this computer:** the Logs folder and the App data folder (caches, language packs), each with **Open**, and Recent projects with **Clear list**. Log and cache folders are fixed in this version. Map files are named from the area and the scale, and an existing file is never overwritten. |
| **Map defaults** | **Map:** Map type, Symbol set, Form lines (Off, Normal, Extra in flat areas). **Layers:** Detect lakes and ponds (blue water); Add OpenStreetMap roads and water (ISOM); 0.2 m detail contours (template PNG); and **Paint building blocks on the map image (experimental, Expert mode only)**. **Map file:** Paper size, Keep small vegetation, Include cliffs, Field-check notes, Smooth to curves, Rotation popup after saving the .omap, and Map scale bar as 1:N too. |
| **Processing** | **Processor cores:** Choose processor cores automatically, or a number. **Reproject:** Reproject to UTM in meters, Target datum, UTM zone, Forced zone and Hemisphere. **Merge and hillshade:** Merge all tiles into one file, Make hillshade, Multidirectional hillshade, Hillshade resolution, Slope map with the hillshade. **Map program:** Make the orienteering map, and Only run on UTM in meters (guard). |
| **Tools** | **WhiteboxTools:** says whether it is found, with the version and the path; **Set up…**, **Locate a copy…** and **Check again**. **Map program (pullauta):** says whether it is found, with the version and the path; **Download latest**. |
| **Network & data** | **Online:** Work offline (the same setting as on the General tab) and PROJ network grids (online, slower). **Find LiDAR:** Add a buffer around a chosen park, Park buffer (m), Show parks in Find LiDAR. |
| **Advanced** | **Log:** Detailed log. **Tips and remembered answers:** **Show tips and questions again** and **Clear learned timings**. These two act at once; LasGuide learns the timings again on the next runs. |

### Paint building blocks (experimental, Expert mode only)

Settings › Map defaults has **Paint building blocks on the map image (experimental, Expert mode only)**. It paints building blocks onto the **map image** in Expert mode. It is **not saved in the `.omap`**. Buildings in the `.omap` come from OpenStreetMap, not from the LiDAR points (see the [Glossary](Glossary)). In the narrow **Process options** panel the same box is shortened to **Paint building blocks (experimental)**, and its tooltip carries the rest: Expert mode only, not saved in the `.omap`, and buildings in the `.omap` come from OpenStreetMap.

### Forced zone, Hemisphere and Processor cores

- **Forced zone** and **Hemisphere** are grey and cannot be edited unless **UTM zone** is set to **Force zone**. With **Auto – one zone for batch** the app picks the zone itself, and the hint under Forced zone says: *Used only when UTM zone is 'Force zone'.*
- The **Processor cores** label greys out together with its number box while **Choose processor cores automatically** is ticked. Untick it to type a number.

## Steps

**1. Show or hide advanced options.** Each tab shows the essential settings first. Click **▸ Show advanced options** to see the rest. The app remembers this per tab, and when values differ from the defaults, the toggle says how many (for example *▸ Show advanced options (2 changed from default)*). See [Simple mode](Simple-Mode#steps) for the Map tab fields.

**2. Reopen a recent project, or its results.** **Files › Open recent** lists your last projects (input files, output folder, mode, CRS choices). Each has **Open project** and **Show results…**. **Show results…** reopens the Finished window of its last run, without running anything. Projects whose files are gone drop out, and **Clear list** empties the menu.

**3. Choose light or dark, text size and language.** **View ▾ › Theme** → **Same as system** (default), **Light** or **Dark**. **Text size** is Small, Normal or Large. **Language** downloads a language pack when you pick one (needs internet, and respects **Files › Work offline**). After a language change, LasGuide asks **Restart now** or **Later**.

**4. Other toolbar menus.** Full tables: [Menus](Menus).

- **Files › New project…** clears the file list, crop area and results. It always asks first. Nothing is deleted from disk.
- **Files** also has **Open output folder**, **Clean up working files**, **Clean up old projects…**, **Work offline**, **Free up space…**, **Settings…**, and in Expert **Check file origin…** / **Check data sources…**. → [Project files and folders](Project-Files-and-Folders) · [Help menu](Help-Menu#check-file-origin)
- **View ▾** → the panels, **Show all panels**, **Zoom to your area**, **Theme**, **Text size**, **Language**, **Collapse / Expand all sections**, **Close Compare** and **Find LiDAR…**. In Expert: **New window** (Ctrl+N) and **Windows**.
- **Analysis ▾** → in Expert the CREATE tools; in Expert mode Off, **Switch to Expert for analysis tools**. → [Analysis Suite](Analysis-Suite)
- **Help ▾** → About, user guide, Support LasGuide, Report a problem…, Suggest a feature, usage counts; in Expert also Copy diagnostics and Open logs folder. → [Help menu](Help-Menu)
- **Map files** (step bar) is grey until a map has been made, and stays grey while a run is in progress. When it is ready it is blue.
- **Expert mode** On/Off. Off is the everyday view. On shows every step and option. Turning it on can show a **Faster Expert runs** tip if slower options are already on.

**5. Edit the pullauta ini (experts).** Map tab → advanced options → **Edit ini…** opens pullauta's settings file. **Reset ini** restores the app's own short default ini. **pullauta defaults** resets only the elevation and form line fields.

**6. WhiteboxTools.** **Files › Settings… › Tools** or the hint on the Analysis row. Needed for **Analysis › Contours** (contours from a DEM) and the **Advanced ▾** tools. Generate DEM and the CREATE **Slope** button do not need it. A download is about 24 MB (v2.4.0).

## Where files live

The `.lgd` project file, the run folder, the app work folder, and the three cleanup commands are explained in [Project files and folders](Project-Files-and-Folders). Your original LiDAR is never changed.

## Notes and tips

- Settings you made in Expert are kept when you switch back to Expert mode Off; they are just not used.
- **Files › Work offline** turns off online requests but still shows basemap tiles already on disk.

## See also

[Menus](Menus) · [Help menu](Help-Menu) · [Analysis Suite](Analysis-Suite) · [Layers](Layers) · [Project files and folders](Project-Files-and-Folders) · [Simple mode](Simple-Mode) · [Expert mode](Advanced-Mode)
