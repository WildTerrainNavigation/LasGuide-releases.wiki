# Settings and Advanced Options

Where settings are kept, how **▸ Show advanced options** works, recent projects, the theme, and where the app stores its files.

## Where to find it
- **▸ Show advanced options** at the bottom of each tab (Map, Reproject, Merge/Clip, Hillshade).
- **Recent ▾** and **About** at the top right.

## Steps

**1. Show or hide advanced options.** Each tab shows the essential settings first. Click **▸ Show advanced options** to see the rest. The app remembers this per tab, and when values differ from the defaults, the toggle says how many (for example *▸ Show advanced options (2 changed from default)*).
![Map tab advanced options with callouts 1-9](images/simple-map-advanced-options-annotated.png)
See [Simple Mode](Simple-Mode#steps) for what each numbered control does.

**2. Reopen a recent project.**
![Recent menu open, listing the last projects with mode and date, plus Clear list](images/recent-menu.png)
**Recent ▾** lists your last 10 projects (input files, output folder, mode, CRS choices) with their mode and date. Click one to reopen it. Projects whose files are gone drop out, and **Clear list** empties it.

**3. Edit the pullauta ini (experts).** Map tab → advanced options → **Edit ini…** opens pullauta's settings file. **Reset ini** restores the app's default. **pullauta defaults** resets only the elevation and form line fields.

## Options
| Setting | Where | Default |
|---|---|---|
| Simple / Advanced | Top left | Simple on first launch, then remembered |
| Show advanced options (per tab) | Bottom of each tab | Collapsed, then remembered |
| Theme | Follows the system light/dark setting. Set the environment variable `KP_THEME=light` or `KP_THEME=dark` to force one. | System |
| Override file CRS | Reproject tab | Off, **never saved** between sessions |
| Recent projects | Recent ▾ | Last 10 |

## Where files live
| What | Where |
|---|---|
| `settings.json`, `pullauta(.exe)`, `pullauta_base.ini`, `work/` | Next to the app if that folder is writable (portable, installed Windows app). Otherwise, and **always on macOS**, the per-user data folder below. |
| Per-user data folder (map tile cache `tile_cache/`, `logs/`) | Windows `%LOCALAPPDATA%\KarttapullautinGUI` · macOS `~/Library/Application Support/KarttapullautinGUI` · Linux `~/.local/share/KarttapullautinGUI` (or `$XDG_DATA_HOME`) |
| `recent_projects.json` | Windows `%APPDATA%\KarttapullautinGUI` · macOS `~/Library/Application Support/KarttapullautinGUI` · Linux `~/.config/KarttapullautinGUI` |
| `work/input` | Links or copies of the ticked files under unique lowercase names (your originals are never changed) |
| `work/prep` | Reprojected / merged / clipped LAZ |

The log shows *Working folder:* and *Map tile cache:* at startup. `work/` can get big, so clear it from **Work folder** (Map tab, advanced options).

## Notes and tips
- Settings you change in Advanced are kept when you switch to Simple, but not used there.
- Environment switches for testing: `KP_THEME`, and `KP_SELFTEST=1` (see [Log and Diagnostics](Log-and-Diagnostics)).

## See also
[Simple Mode](Simple-Mode) · [Advanced Mode](Advanced-Mode) · [Log and Diagnostics](Log-and-Diagnostics)
