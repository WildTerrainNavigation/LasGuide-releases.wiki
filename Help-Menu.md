# Help menu

**Help ▾** has About, problem reports, feature ideas and diagnostics. The full **Files / View / Help** list is on [Menus](Menus). In **Simple** mode, Help shows only About, Report a problem… and Suggest a feature; **Copy diagnostics** and **Open logs folder** appear in **Advanced**.

| Item | What it does |
|---|---|
| **About LasGuide** | Version, build, license, the height check and its credits, log file, **Report a problem…** and **Check for updates**. → [Log and Diagnostics](Log-and-Diagnostics) |
| **Report a problem…** | Opens a bug form on GitHub with the app version, OS and the last step and last error filled in. See below. |
| **Suggest a feature** | Opens the idea form on GitHub. |
| **Copy diagnostics** | Copies a report for a bug report to the clipboard (Advanced). → [Log and Diagnostics](Log-and-Diagnostics) |
| **Open logs folder** | Opens the folder with `lasguide.log` and the crash logs (Advanced). |

![About LasGuide 1.4.5](images/v145-about-1.4.5.jpg)
*About in v1.4.5. If the text says **Project › Work offline**, use **View › Work offline** — that is the real menu item.*

The two checks live under **Files ▾** in Advanced (they were under **Add LiDAR ▾** before v1.4.5, and under Help before v1.3.9):

| Item | What it does |
|---|---|
| **Check file origin…** | Says whether an `.omap` was made by LasGuide and whether it has been edited since. |
| **Check data sources…** | Says which LiDAR download services this computer can reach right now. |

![Files menu in Advanced (v1.4.5), including Check file origin… and Check data sources…](images/v145-menu-files-advanced.jpg)

## Report a problem
**Help › Report a problem…** opens the bug form in your browser with the app version, Windows and the last step and last error already filled in. You write what happened.

Before it fills in the form, LasGuide takes out file paths and file names, anything in quotes, names (such as a place or project name), your user and computer name, email addresses, coordinates and numbers with 5 or more digits. Versions, step counts and sizes with a unit (2.5 km, 36 MiB) stay.

You see the form before anything is sent. GitHub needs a free account to send it. Read it first: LasGuide can't spot a name written all in lower case or all in capitals, or a coordinate written with a unit (45.52 m).

Before v1.3.8 the same form was under **Feedback ▾ → Report a bug**; that button is gone. → [Feedback and License](Feedback-and-License)

## Check file origin
Every .omap LasGuide saves has an origin code in its map notes (OOM: **Map › Map notes**), under the *Created with LasGuide* stamp: the app version, the date and a short code worked out from the map objects.

**Files › Check file origin…** opens an .omap and tells you in plain words which of these it is:
- **Made by LasGuide, not edited:** the map objects still match the origin code.
- **Made by LasGuide, edited since:** objects were moved, added or deleted. That's normal once you work on the map in OpenOrienteering Mapper.
- **No LasGuide stamp:** it wasn't saved by LasGuide, or its map notes were removed. Files from v1.3.5 say they have the plain stamp only.

![Check file origin: Made by LasGuide, not edited; Made by LasGuide, edited since; No LasGuide stamp](images/v136-check-file-origin.jpg)

OpenOrienteering Mapper 0.9.5 keeps the code when it saves the file again, and a re-save without changes still shows *not edited*. The code shows whether a map was edited, but it isn't a tamper-proof signature.

## Check data sources
**Files › Check data sources…** checks in a few seconds whether this computer can reach the LiDAR download services LasGuide uses, and says which ones are reachable, slow or down: USGS (National Map, 3DEP project index, 3DEP point clouds on Amazon), NOAA (Digital Coast, coastal LiDAR files on Amazon), NRCan, LidarBC, KyFromAbove (Kentucky), PASDA (Pennsylvania) and NYS GIS (New York).

![Check data sources: 9 of 10 LiDAR data sources are reachable, NRCan not answering right now](images/v136-data-sources.jpg)

Use it when a download in [Finding LiDAR](Finding-LiDAR) fails or hangs. It shows whether a service answers, not whether it has data for your area. A source that is down only matters if your area's data comes from it; most outages are over within a few hours.

## Update check
LasGuide checks for a newer version when it starts. If there is one, it asks once:
- **Update now** (v1.4.1, Windows): downloads the new installer from the releases page, checks it against the published SHA256SUMS.txt, runs it and closes LasGuide. Save your work first. A file that doesn't match is deleted and never run. If anything goes wrong, it opens the download page in your browser instead. Nothing is installed unless you press it.
- **Remind me later** asks again the next day.
- **Skip this version** doesn't ask again until the next version after it.

The prompt also has a **What's new in this version** link to the release notes.

![LasGuide 1.4.1 is available. You have 1.4.0. Save your work first, What's new in this version, Update now, Remind me later, Skip this version](images/v141-update-prompt.jpg)

With no internet, it says nothing. **Help › About LasGuide → Check for updates** checks right away and always tells you the answer. The check needs GitHub; on networks that block it, LasGuide simply doesn't ask. To install the update, see [Installation](Installation).

## See also
[Log and Diagnostics](Log-and-Diagnostics) · [Feedback and License](Feedback-and-License) · [FAQ and Troubleshooting](FAQ)
