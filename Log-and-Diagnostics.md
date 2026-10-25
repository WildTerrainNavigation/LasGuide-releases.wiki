# Log and Diagnostics

Every run is logged on screen and to a file. **Copy diagnostics** puts everything a bug report needs on the clipboard.

## Where to find it
- **Log ▴ / Log ▾** at the bottom right opens or closes the log drawer.
- **About** (top right, or the app menu on macOS) shows the version, build and log file.

## Steps

**1. Open the log drawer.**
![Log drawer with callouts 1-4: Log toggle, Clear, Copy diagnostics, Save log](images/log-drawer-annotated.png)
The log is color-coded: green for success, red for errors, gray for details, each line with a time.
1. **Log ▾** hides the drawer again (**Log ▴** opens it). It starts closed on small screens.
2. **Clear** empties the on-screen log (the log file keeps everything).
3. **Copy diagnostics** copies a report: app version and build, Python, OS, library versions, PROJ data, settings, and the last log lines. Paste it into a bug report.
4. **Save log…** saves the on-screen log to a file you choose.

**2. Find the log file in About.**
![About dialog with callouts 1-4: version and build, log file path, Open log folder, Copy diagnostics](images/about-dialog-annotated.png)
1. **Version** and build. Release builds show the commit and build date, for example *1.3.1 (b636ae8, built 2026-10-18)*. This screenshot was run from source, so it says *(unknown)*. From v1.3.3, About also opens with the app's license (free for personal, club, school and other non-commercial use).
2. **Log file:** the full path of `karttapullautin-gui.log`. The file is rotated at 1 MB, and 3 old copies are kept.
3. **Open log folder** opens that folder.
4. **Copy diagnostics**, the same as in the log drawer.

## Where the log file is
`logs/karttapullautin-gui.log` in the per-user data folder:
- Windows: `%LOCALAPPDATA%\KarttapullautinGUI\logs\`
- macOS: `~/Library/Application Support/KarttapullautinGUI/logs/`
- Linux: `~/.local/share/KarttapullautinGUI/logs/`

## Crash logs and session restore
If the app crashes, it leaves logs behind in the same `logs` folder:
- Python errors (main window, background jobs, button handlers) go to the crash log.
- Native crashes go to `crash-native.log`, and print output to `stdio.log`.
- Every button click is logged before it runs, so the last line shows what you clicked.
- If the window stops responding for more than 5 s, a stack dump is written there too.

On the next start the app says **"The app closed unexpectedly last time."** with **Copy diagnostics** and **Open log**. Send the diagnostics with your bug report (**Feedback ▾ → Report a bug**).

Your session (files, crop area, settings) is saved as soon as a run ends and restored at the next start. **Resume run** appears only when a run was really interrupted.

## Options
| Label | What it does | Default |
|---|---|---|
| Verbose (raw) log (Map tab, advanced options) | Shows pullauta's raw output in the log. | Off |
| Log ▴ / Log ▾ | Opens or closes the drawer. | Open, closed on short screens |

## Notes and tips
- **Unexpected errors** are logged with the full details and shown in a short "Something went wrong" message that points to the log file and Copy diagnostics. They no longer disappear silently.
- **Self-test:** start the app with the environment variable `KP_SELFTEST=1`. It runs headless, writes a small LAZ, reprojects it, writes `selftest.txt` and exits with 0 (pass) or 1. CI uses this.
- The first log lines at startup list the app version, Python, OS, library versions, PROJ data folder, LAZ backends, working folder and tile cache.

**3. Reopen the results of an earlier run.** You don't need the log to find an old run's files. Use **Recent ▾ → your project → Show results…** to reopen its Finished pop-up, with **View log** and **Open output folder**. See [Settings and Advanced Options](Settings-and-Advanced-Options#steps).

## See also
[FAQ and Troubleshooting](FAQ) · [Settings and Advanced Options](Settings-and-Advanced-Options)
