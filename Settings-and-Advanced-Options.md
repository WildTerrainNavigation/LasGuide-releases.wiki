# Settings and Advanced Options

Where settings are kept, how **▸ Show advanced options** works, recent projects, the theme, and where the app stores its files.

## Where to find it
- **▸ Show advanced options** at the bottom of each tab (Map, Reproject, Merge/Clip, Hillshade).
- **Recent ▾** (the clock), **Theme ▾**, **Windows ▾**, **Feedback ▾** and **Help ▾** in the toolbar.
- **New project** at the left of the toolbar.

## Steps

**1. Show or hide advanced options.** Each tab shows the essential settings first. Click **▸ Show advanced options** to see the rest. The app remembers this per tab, and when values differ from the defaults, the toggle says how many (for example *▸ Show advanced options (2 changed from default)*).
![Map tab advanced options with callouts 1-10](images/simple-map-advanced-options-annotated.png)
See [Simple Mode](Simple-Mode#steps) for what each numbered control does.

**2. Reopen a recent project, or its results.**
![Recent menu open with callouts 1-3: the Recent button, a project with its mode, date and result, and its submenu with Open project and Show results](images/recent-menu-annotated.png)
1. **Recent ▾** lists your last 10 projects (input files, output folder, mode, CRS choices).
2. Each project shows its files, mode, date and time, and how the last run ended (*ok*). Point at one to open its submenu.
3. **Open project** loads its files and settings again. **Show results…** reopens the Finished pop-up of its last run, without running anything.

Projects whose files are gone drop out, and **Clear list** empties the menu.

**3. Look at an earlier run's results.**
![The Finished pop-up reopened from Recent → Show results, with callouts 1-3: the summary line, the elapsed time and estimate, and the list of output files](images/recent-show-results-annotated.png)
**Show results…** opens the same Finished pop-up you saw at the end of the run, built from the saved list of output files.
1. The summary line. It shows the real tile count from the output folder (for example *3 of 4 tiles processed*).
2. The elapsed time and the estimate from the original run, and the output folder.
3. The output files that are still on disk. **Open selected**, **Open output folder**, **Open map** and **View log** work as usual.

If some files were moved or deleted, the pop-up says how many are missing. If none are left, or the run's file list wasn't saved, a short message says so instead of opening an empty list.

**4. Choose light or dark.**
![The Theme menu open in the light theme, with Same as system, Light (picked) and Dark](images/v134-theme-menu-light.jpg)
![The same Theme menu in the dark theme, with Dark picked](images/v134-theme-menu-dark.jpg)
**Theme ▾** → **Same as system** (default), **Light** or **Dark**. It applies right away and is remembered.

**5. Other toolbar buttons.**
- **New project** clears the file list, crop area and results. It always asks first. Nothing is deleted from disk.
- **Windows ▾** lists the open app windows by project and brings the one you pick to the front. A fifth window asks first, because each map run uses a lot of memory.
- **Feedback ▾** → **Report a bug** (with the app version and OS filled in) or **Suggest a feature**.
- **Help ▾** → About LasGuide, Report a problem…, Copy diagnostics, Open logs folder, Check file origin… and Check data sources…. → [Help menu](Help-Menu)

**6. Edit the pullauta ini (experts).** Map tab → advanced options → **Edit ini…** opens pullauta's settings file. **Reset ini** restores the app's own short default ini. **pullauta defaults** resets only the elevation and form line fields.

## Options
| Setting | Where | Default |
|---|---|---|
| Simple / Advanced | Top left | Simple on first launch, then remembered |
| Show advanced options (per tab) | Bottom of each tab | Collapsed, then remembered |
| Theme | **Theme ▾** menu: System, Light or Dark (remembered). The environment variable `KP_THEME=light` or `KP_THEME=dark` still forces one. | System |
| Override file CRS | Reproject tab | Off, **never saved** between sessions |
| Recent projects | Recent ▾ | Last 10 |

## Where files live
| What | Where |
|---|---|
| `settings.json`, `pullauta(.exe)`, `pullauta_base.ini`, `work/` | Next to the app if that folder is writable (portable, installed Windows app). Otherwise, and **always on macOS**, the per-user data folder below. |
| Per-user data folder (map tile cache `tile_cache/`, `logs/`) | Windows `%LOCALAPPDATA%\LasGuide` · macOS `~/Library/Application Support/KarttapullautinGUI` · Linux `~/.local/share/KarttapullautinGUI` (or `$XDG_DATA_HOME`) |
| `recent_projects.json` | Windows `%APPDATA%\LasGuide` · macOS `~/Library/Application Support/KarttapullautinGUI` · Linux `~/.config/KarttapullautinGUI` |
| `work/input` | Links or copies of the checked files under unique lowercase names (your originals are never changed) |
| `work/prep` | Reprojected / merged / clipped LAZ |

macOS and Linux are on v1.3.3, which still uses the old folder name `KarttapullautinGUI`.

The log shows *Working folder:* and *Map tile cache:* at startup. `work/` can get big, so clear it from **Work folder** (Map tab, advanced options).

## Notes and tips
- Settings you change in Advanced are kept when you switch to Simple, but not used there.
- Environment switches for testing: `KP_THEME`, and `KP_SELFTEST=1` (see [Log and Diagnostics](Log-and-Diagnostics)).

## See also
[Simple Mode](Simple-Mode) · [Advanced Mode](Advanced-Mode) · [Log and Diagnostics](Log-and-Diagnostics)
