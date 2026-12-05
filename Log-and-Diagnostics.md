# Log and diagnostics

Every run is logged on screen and to a file. **Copy diagnostics** puts everything a bug report needs on the clipboard.

## Where to find it
- The **▾ Log** section at the bottom of the window opens or closes the log. **View ▾ › Log** does the same.
- **Help ▾ → About LasGuide** shows the version, build and log file. On macOS, **About LasGuide** is also in the app menu. **Help ▾** also has **User guide**, **Support LasGuide**, **Report a problem…**, **Suggest a feature**, and (in Expert mode) **Copy diagnostics** and **Open logs folder**. **Open logs folder** also sits on the step bar in both modes. → [Help menu](Help-Menu)

## Steps

**1. Open the log.**
![The log drawer in 1.6.2](images/log-drawer-annotated-1-6-2.png)
*The log drawer in 1.6.2: **1** the **▾ Log** header, which folds the log open and shut, and **2** the **…** menu with **Copy diagnostics**, **Save log…** and **Clear log**.*
The log is color-coded: green for success, red for errors, gray for details, each line with a time.
1. The log is the **▾ Log** section: click its header (or **View ▾ › Log**) to fold or open it. It starts closed on small screens. The header has one **…** menu with the three actions below.
2. **… › Clear log** empties the on-screen log (the log file keeps everything).
3. **… › Copy diagnostics** copies a report: app version and build, Python, OS, library versions, PROJ data, settings, and the last log lines. Paste it into a bug report.
4. **… › Save log…** saves the on-screen log to a file you choose.

![The ⋯ menu in the log header: Copy diagnostics, Save log…, Clear log. Taken from an earlier version (1.3.8); today's window looks different.](images/v138-log-menu.jpg)
*Taken from an earlier version (1.3.8); today's window looks different.*

**2. Find the log file in About.**
![Help ▾ › About LasGuide shows the version and build, the licence, the credits and the update check](images/dialog-about-1-6-2.png)
***Help ▾ › About LasGuide** shows the version and build, the licence, the credits and the update check. The buttons at the bottom are **Check for updates**, **Support LasGuide**, **Open logs folder**, **Copy diagnostics** and **Close**; the log file path is further down the scroll area. Taken from LasGuide 1.6.2 on a Linux test machine.*
**Help ▾ › About LasGuide** shows:
1. The name, the tagline *Point cloud in. Orienteering map out.* and the **version** with its build.
2. The license (free for personal, club, school and other non-commercial use) with links: **PolyForm Noncommercial License 1.0.0**, **Commercial use request**, **Report a problem…**, **Suggest a feature** and **lasguide.app**.
3. Third-party software, map tiles, and the **Height check (online)** section, which says exactly what the height check sends ([Privacy](Privacy)).
4. **Log file:** the full path of `lasguide.log`. The file is rotated at 1 MB, and 3 old copies are kept.
5. The buttons **Check for updates**, **Open logs folder** (opens that folder), **Copy diagnostics** (the same as in the log) and **Close**.

## Where the log file is
`logs/lasguide.log` in the per-user data folder:
- Windows: `%LOCALAPPDATA%\LasGuide\logs\`
- macOS: `~/Library/Application Support/LasGuide/logs/`
- Linux: `~/.local/share/LasGuide/logs/`

The easiest way to get there is **Open logs folder** on the step bar.

## Crash logs and session restore
If the app crashes, it leaves logs behind in the same `logs` folder:
- Python errors (main window, background jobs, button handlers) go to the crash log.
- Native crashes go to `crash-native.log`, and print output to `stdio.log`.
- Every button click is logged before it runs, so the last line shows what you clicked.
- If the window stops responding for more than 5 s, a stack dump is written there too.

On the next start the app says **"The app closed unexpectedly last time."** with **Copy diagnostics** and **Open log**. Send the diagnostics with your bug report (**Help › Report a problem…**).

Your session (files, crop area, settings) is saved as soon as a run ends and restored at the next start. **Resume run** appears only when a run was really interrupted.

## Options
| Label | What it does | Default |
|---|---|---|
| Detailed log (Map tab, advanced options) | Shows pullauta's raw output in the log. | Off |
| ▾ Log section · View ▾ › Log | Opens or closes the log. | Open, closed on short screens |

## Notes and tips
- **Unexpected errors** are logged with the full details and shown in a short "Something went wrong" message that points to the log file and Copy diagnostics.
- **Self-test:** start the app with the environment variable `KP_SELFTEST=1`. It runs headless, writes a small LAZ, reprojects it, writes `selftest.txt` and exits with 0 (pass) or 1. CI uses this.
- The first log lines at startup list the app version, Python, OS, library versions, PROJ data folder, LAZ backends, working folder and tile cache.

**3. Reopen the results of an earlier run.** You don't need the log to find an old run's files. Use **Files › Open recent › your project › Show results…** to reopen its Finished window, with **View log** and **Open output folder**. See [Settings and options](Settings-and-Advanced-Options#steps).

## See also
[FAQ and troubleshooting](FAQ) · [Settings and options](Settings-and-Advanced-Options)
