# Settings and options

Where settings are kept, how **▸ Show advanced options** works, recent projects, the theme, and where the app stores its files.

These pages describe LasGuide **1.5.5**.

## Where to find it

- **Files › Settings…** opens a small Settings window. In 1.5.5 it holds **WhiteboxTools…** (download, locate or update the tool used for **Analysis › Contours**). Other options are not in this window: they live under View, Files, Process options and Layers.

![Files › Settings… (WhiteboxTools)](images/dialog-settings.png)

- **▸ Show advanced options** at the bottom of each tab (Map, and in Expert: Reproject, Merge/Crop, Hillshade, and Raster DEM).
- The top bar is **Files ▾**, **View ▾**, **Analysis ▾**, **Help ▾**, the **Expert mode** On/Off switch and **SUPPORT LASGUIDE**. **Map files** and **Declination…** are on the step bar. The arrow beside **Map files** has **Results folder**, **Logs folder** and **Vegetation preview…**. Full list: [Menus](Menus).

![Files menu in Expert mode](images/menu-files-expert.png)

![View menu in Expert mode Off](images/menu-view-simple.png)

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

**6. WhiteboxTools.** **Files › Settings…** or the hint on the Analysis row. Needed for **Analysis › Contours** (contours from a DEM). A download is about 24 MB (v2.4.0).

## Where files live

The `.lgd` project file, the run folder, the app work folder, and the three cleanup commands are explained in [Project files and folders](Project-Files-and-Folders). Your original LiDAR is never changed.

## Notes and tips

- Settings you made in Expert are kept when you switch back to Expert mode Off; they are just not used.
- **Files › Work offline** turns off online requests but still shows basemap tiles already on disk.

## See also

[Menus](Menus) · [Help menu](Help-Menu) · [Analysis Suite](Analysis-Suite) · [Layers](Layers) · [Project files and folders](Project-Files-and-Folders) · [Simple mode](Simple-Mode) · [Expert mode](Advanced-Mode)
