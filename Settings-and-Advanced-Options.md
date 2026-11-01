# Settings and Advanced Options

Where settings are kept, how **▸ Show advanced options** works, recent projects, the theme, and where the app stores its files.

## Where to find it
- **▸ Show advanced options** at the bottom of each tab (Map, Reproject, Merge/Crop, Hillshade).
- The toolbar has 8 controls since v1.3.8: **Project ▾**, **Add LiDAR ▾**, **Find LiDAR…**, **Simple / Advanced**, **Open results**, then **View ▾** and **Help ▾** on the right. Recent projects, New window and Windows are under **Project ▾**, Theme under **View ▾**, the file and data source checks under **Add LiDAR ▾**, and Report a problem and Suggest a feature under **Help ▾**.

![The toolbar: Project, Add LiDAR, Find LiDAR…, Simple / Advanced, Open results, View, Help](images/v138-toolbar.jpg)

![The Project menu in v1.3.9: New project…, Open recent, Open output folder, New window and Windows](images/v139-menu-project.jpg)

![The View menu in v1.3.9: Steps panel, Layers panel, Log, Show all panels, Theme, Text size, Collapse and Expand all sections](images/v139-menu-view.jpg)

*Screenshots from before v1.3.8 show the old toolbar (Recent, Theme, Windows and Feedback as separate buttons). The actions are the same; they moved into the menus named here.*

## Steps

**1. Show or hide advanced options.** Each tab shows the essential settings first. Click **▸ Show advanced options** to see the rest. The app remembers this per tab, and when values differ from the defaults, the toggle says how many (for example *▸ Show advanced options (2 changed from default)*).
![Map tab advanced options with callouts 1-10](images/simple-map-advanced-options-annotated.png)
See [Simple Mode](Simple-Mode#steps) for what each numbered control does.

**2. Reopen a recent project, or its results.**
![Recent menu open with callouts 1-3: the Recent button, a project with its mode, date and result, and its submenu with Open project and Show results](images/recent-menu-annotated.png)
1. **Project ▾ › Open recent** (the **Recent ▾** clock before v1.3.8) lists your last 10 projects (input files, output folder, mode, CRS choices).
2. Each project shows its files, mode, date and time, and how the last run ended (*ok*). Point at one to open its submenu.
3. **Open project** loads its files and settings again. **Show results…** reopens the Finished window of its last run, without running anything.

Projects whose files are gone drop out, and **Clear list** empties the menu.

**3. Look at an earlier run's results.**
![The Finished window reopened from Open recent → Show results, with callouts 1-3: the summary line, the elapsed time and estimate, and the list of output files](images/recent-show-results-annotated.png)
**Show results…** opens the same Finished window you saw at the end of the run, built from the saved list of output files.
1. The summary line. It shows the real tile count from the output folder (for example *3 of 4 tiles processed*).
2. The elapsed time and the estimate from the original run, and the output folder.
3. The output files that are still on disk. **Open selected**, **Open output folder**, **Open map** and **View log** work as usual.

If some files were moved or deleted, the window says how many are missing. If none are left, or the run's file list wasn't saved, a short message says so instead of opening an empty list.

**4. Choose light or dark.**
![The Theme menu open in the light theme, with Same as system, Light (picked) and Dark](images/v138-theme-menu-light.jpg)
![The same Theme menu in the dark theme, with Dark picked](images/v138-theme-menu-dark.jpg)
**View ▾ › Theme** → **Same as system** (default), **Light** or **Dark**. It applies right away and is remembered.

**5. Other toolbar menus.**
- **Project ▾ › New project…** clears the file list, crop area and results. It always asks first. Nothing is deleted from disk. **Project ▾** also has **Open recent**, **Open output folder**, **New window** (Ctrl+N) and **Windows**, which lists the open app windows by project and brings the one you pick to the front. A fourth window asks first, because each map run uses a lot of memory. An unsaved project is listed as *Untitled project (window N)*.
- **Add LiDAR ▾** → **Add files…**, **Add folder…**, the **Include subfolders** tick, **Check file origin…** and **Check data sources…**. → [Help menu](Help-Menu#check-file-origin)
- **View ▾** → the panels (Steps, Layers, Log), **Show all panels**, **Theme**, **Text size**, and **Collapse / Expand all sections**. The rotation tip after an .omap save and the 1:N scale setting moved to the Map options (v1.3.9).
- **Help ▾** → About LasGuide, Report a problem…, Suggest a feature, Copy diagnostics and Open logs folder. → [Help menu](Help-Menu)
- **Open results** is greyed out until a map has been made.

**6. Edit the pullauta ini (experts).** Map tab → advanced options → **Edit ini…** opens pullauta's settings file. **Reset ini** restores the app's own short default ini. **pullauta defaults** resets only the elevation and form line fields.

## Options
| Setting | Where | Default |
|---|---|---|
| Simple / Advanced | Top left | Simple on first launch, then remembered |
| Show advanced options (per tab) | Bottom of each tab | Collapsed, then remembered |
| Theme | **View ▾ › Theme**: Same as system, Light or Dark (remembered). The environment variable `KP_THEME=light` or `KP_THEME=dark` still forces one. | Same as system |
| Override file CRS | Reproject tab | Off, **never saved** between sessions |
| Recent projects | Project ▾ › Open recent | Last 10 |

## Where files live
| What | Where |
|---|---|
| `settings.json`, `pullauta(.exe)`, `pullauta_base.ini`, `work/` | Next to the app if that folder is writable (portable, installed Windows app). Otherwise, and **always on macOS**, the per-user data folder below. |
| Per-user data folder (map tile cache `tile_cache/`, `logs/`) | Windows `%LOCALAPPDATA%\LasGuide` · macOS `~/Library/Application Support/KarttapullautinGUI` · Linux `~/.local/share/KarttapullautinGUI` (or `$XDG_DATA_HOME`) |
| `recent_projects.json` | Windows `%APPDATA%\LasGuide` · macOS `~/Library/Application Support/KarttapullautinGUI` · Linux `~/.config/KarttapullautinGUI` |
| `work/input` | Links or copies of the checked files under unique lowercase names (your originals are never changed) |
| `work/prep` | Reprojected / merged / cropped LAZ |

macOS and Linux are on v1.3.3, which still uses the old folder name `KarttapullautinGUI`.

The log shows *Working folder:* and *Map tile cache:* at startup. `work/` can get big, so clear it from **Work folder** (Map tab, advanced options).

**Keep intermediate files** (Map tab, advanced options, off by default, v1.3.9). When it is off, LasGuide deletes the run's working files after a successful run. It deletes only files inside the run's own work folders, and never deletes your LiDAR files, the .omap, the merged map, *LasGuide map info.txt*, or the DXF files when **Also keep DXF files** is ticked. When the alignment check after the run fails or doesn't run, the files are kept anyway and the log says so, so you can find out what went wrong. → [Accuracy checks](Accuracy-Checks)

![Map options, advanced: Keep intermediate files, unticked, under Also keep DXF files](images/v139-keep-intermediate-checkbox.jpg)

## Notes and tips
- Settings you change in Advanced are kept when you switch to Simple, but not used there.
- Environment switches for testing: `KP_THEME`, and `KP_SELFTEST=1` (see [Log and Diagnostics](Log-and-Diagnostics)).

## See also
[Simple Mode](Simple-Mode) · [Advanced Mode](Advanced-Mode) · [Log and Diagnostics](Log-and-Diagnostics)
