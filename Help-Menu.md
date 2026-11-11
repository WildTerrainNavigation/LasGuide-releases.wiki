# Help menu

**Help ▾** has About, the user guide, problem reports, feature ideas, Support LasGuide and usage counts. In **Expert mode**, it also has **Copy diagnostics** and **Open logs folder**. The full **Files / View / Help** list is on [Menus](Menus).

| Item | What it does |
|---|---|
| **About LasGuide** | Version, build, license, credits, the height check, log file, **Check for updates**, **Support LasGuide**, **Copy diagnostics**, **Open logs folder** and **Close**. → [Log and diagnostics](Log-and-Diagnostics) |
| **User guide** | Opens [Getting started](Getting-Started) in your browser. |
| **Support LasGuide** | Opens the LasGuide PayPal page (one-time, monthly or yearly). There is no payment form in the app. LasGuide stays free for non-commercial use. Same as **SUPPORT LASGUIDE** on the top bar and the button in About. |
| **Report a problem…** | Opens a bug form on GitHub with the app version, OS and the last step and last error filled in. See below. |
| **Suggest a feature** | Opens the idea form on GitHub. |
| **Copy diagnostics** | Copies a report for a bug report to the clipboard (Expert mode). Also on the log's **…** menu and in About. → [Log and diagnostics](Log-and-Diagnostics) |
| **Open logs folder** | Opens the folder with `lasguide.log` and the crash logs (Expert mode in this menu). The same control also sits on the step bar in both modes, and works before a map is made. |
| **Share anonymous usage counts** | Opt-in counts of features used. Off unless you say yes. Also in About, labelled **Share anonymous usage counts (off unless you say yes)**. |
| **What usage counts share…** | Explains what is and isn't included, and lets you turn the counts on or off. |

![SUPPORT LASGUIDE on the right of the top bar](images/toolbar-support.jpg)

## Support prompt

The first time you open a new version, a small window says "LasGuide is free for non-commercial use. If it helps you make maps, please consider supporting it." with **Donate**, **Close** and **Don't show this again**. **Donate** opens the same PayPal page. The prompt won't appear again until the next version. Tick **Don't show this again** to hide it for good.

![The support prompt: the message, Don't show this again, Donate and Close](images/support-prompt.jpg)

## About LasGuide

![About LasGuide: version, license, credits, update and usage-count options, and the buttons Check for updates, Support LasGuide, Open logs folder, Copy diagnostics and Close](images/about.jpg)
*About dialog. **Work offline** is **Files › Work offline**.*

The two checks live under **Files ▾** in Expert mode:

| Item | What it does |
|---|---|
| **Check file origin…** | Says whether an `.omap` was made by LasGuide and whether it has been edited since. |
| **Check data sources…** | Says which LiDAR download services this computer can reach right now. |

![Files menu in Expert mode, including Check file origin… and Check data sources…](images/menu-files-expert.jpg)

## Report a problem

**Help › Report a problem…** opens the bug form in your browser with the app version, operating system and the last step and last error already filled in. You write what happened.

Before it fills in the form, LasGuide takes out file paths and file names, anything in quotes, names (such as a place or project name), your user and computer name, email addresses, coordinates and numbers with 5 or more digits. Versions, step counts and sizes with a unit (2.5 km, 36 MiB) stay.

You see the form before anything is sent. GitHub needs a free account to send it. Read it first: LasGuide can't spot a name written all in lower case or all in capitals, or a coordinate written with a unit (45.52 m).

## Check file origin

Every .omap LasGuide saves has an origin code in its map notes (OOM: **Map › Map notes**), under the *Created with LasGuide* stamp: the app version, the date and a short code worked out from the map objects.

**Files › Check file origin…** opens an .omap and tells you in plain words which of these it is:

- **Made by LasGuide, not edited:** the map objects still match the origin code.
- **Made by LasGuide, edited since:** objects were moved, added or deleted. That's normal once you work on the map in OpenOrienteering Mapper.
- **No LasGuide stamp:** it wasn't saved by LasGuide, or its map notes were removed.

![Check file origin: Made by LasGuide, not edited; Made by LasGuide, edited since; No LasGuide stamp](images/v136-check-file-origin.jpg)

OpenOrienteering Mapper 0.9.5 keeps the code when it saves the file again, and a re-save without changes still shows *not edited*. The code shows whether a map was edited, but it isn't a tamper-proof signature.

## Check data sources

**Files › Check data sources…** checks in a few seconds whether this computer can reach the LiDAR download services LasGuide uses, and says which ones are reachable, slow or down: USGS (National Map, 3DEP project index, 3DEP point clouds on Amazon), NOAA (Digital Coast, coastal LiDAR files on Amazon), NRCan, LidarBC, KyFromAbove (Kentucky), PASDA (Pennsylvania) and NYS GIS (New York).

![Check data sources: 9 of 10 LiDAR data sources are reachable, NRCan not answering right now](images/v136-data-sources.jpg)

Use it when a download in [Finding LiDAR](Finding-LiDAR) fails or hangs. It shows whether a service answers, not whether it has data for your area. A source that is down only matters if your area's data comes from it; most outages are over within a few hours.

## Update check

LasGuide checks for a newer version when it starts (unless you turn that off in About, or **Files › Work offline** is on). If there is one, it asks once:

- **Update now** (Windows): downloads the new installer from the releases page, checks it against the published SHA256SUMS.txt, runs it and closes LasGuide. Save your work first. A file that doesn't match is deleted and never run. If anything goes wrong, it opens the download page in your browser instead. Nothing is installed unless you press it.
- **Remind me later** asks again the next day.
- **Skip this version** doesn't ask again until the next version after it.

The prompt also has a **What's new in this version** link to the release notes.

![Update available prompt with Save your work first, What's new in this version, Update now, Remind me later, Skip this version](images/v141-update-prompt.jpg)

With no internet, it says nothing. **Help › About LasGuide → Check for updates** checks right away and always tells you the answer. About also has **Check for updates when LasGuide starts**. The check needs GitHub; on networks that block it, LasGuide simply doesn't ask. To install the update, see [Installation](Installation).

## See also

[Log and diagnostics](Log-and-Diagnostics) · [Feedback and license](Feedback-and-License) · [FAQ and troubleshooting](FAQ) · [Menus](Menus)
