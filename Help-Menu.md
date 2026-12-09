# Help menu

**Help ▾** has About, the Help Guide, problem reports, feature ideas, Support LasGuide and usage counts. In **Expert mode**, it also has **Copy diagnostics** and **Open logs folder**. The full **Files / View / Analysis / Help** list is on [Menus](Menus).

![The Help menu with Expert mode on adds Copy diagnostics and Open logs folder after Suggest a feature](images/menu-help-expert-1-6-2.png)
*The Help menu with Expert mode on adds **Copy diagnostics** and **Open logs folder** after **Suggest a feature**.*

| Item | What it does |
|---|---|
| **About LasGuide** | Version, build, licence, credits, the height check, log file, **Check for updates**, **Support LasGuide**, **Copy diagnostics**, **Open logs folder** and **Close**. → [Log and diagnostics](Log-and-Diagnostics) |
| **Help Guide** | Opens [Getting started](Getting-Started) in your browser. The same page is this wiki's [Help Guide](Help-Guide). |
| **Support LasGuide** | Opens the LasGuide PayPal page (one-time, monthly or yearly). There is no payment form in the app. LasGuide stays free for non-commercial use. Same as **SUPPORT LASGUIDE** on the top bar and the button in About. |
| **Report a problem…** | Opens a form in the app. No sign-in. You can attach a log. See below. |
| **Suggest a feature** | Opens the idea form on GitHub. |
| **Copy diagnostics** | Copies a report for a bug report to the clipboard (Expert mode). Also on the log's **…** menu and in About. → [Log and diagnostics](Log-and-Diagnostics) |
| **Open logs folder** | Opens the folder with `lasguide.log` and the crash logs (Expert mode in this menu). The same item is on the **Output files** ▾ menu on the step bar, and works before a map is made. |
| **Share anonymous usage counts** | Opt-in counts of features used. Off unless you say yes. Also in About, labelled **Share anonymous usage counts (off unless you say yes)**. |
| **What usage counts share…** | Explains what is and isn't included, and lets you turn the counts on or off. |
| **Check for updates…** | Checks right now. The window has an **Include beta versions** tick, off until you turn it on; that choice is saved. If no beta is available, nothing about a beta is shown. A beta is offered only when it is newer than your version and newer than the newest stable release. |

## Support prompt

The first time you open a new version, a small window says "LasGuide is free for non-commercial use. If it helps you make maps, please consider supporting it." with **Donate**, **Close** and **Don't show this again**. **Donate** opens the same PayPal page. The prompt won't appear again until the next version. Tick **Don't show this again** to hide it for good.

## About LasGuide

![About](images/screens/about.png)
*About: the version and build, the licence text (free for personal, club, school and other non-commercial use; commercial use needs written permission from Wild Terrain Navigation), links to the **PolyForm Noncommercial License 1.0.0**, the **Commercial use request** form, **Report a problem…**, **Suggest a feature** and **lasguide.app**, the credits (the map engine is credited as pullauta, GPL-3.0, a separate program), and the folded-out **Privacy, data sources and licences** section. The buttons are **Check for updates**, **Support LasGuide**, **Open logs folder**, **Copy diagnostics** and **Close**.*

| Control in About | What it does |
|---|---|
| **Check for updates when LasGuide starts** | On by default. Respected by **Files › Work offline**. |
| **Share anonymous usage counts** | Same opt-in as the Help menu item. |
| **Privacy, data sources and licences** | Folds open the list of LiDAR sources, third-party software and the pullauta credit. |
| **Check for updates** | Checks right now and always tells you the answer. |
| **Support LasGuide** | Same PayPal page as the top-bar button. |
| **Open logs folder** | Same as **Help › Open logs folder**. |
| **Copy diagnostics** | Same as **Help › Copy diagnostics**. |

The two file checks live under **Files ▾** in Expert mode:

| Item | What it does |
|---|---|
| **Check file origin…** | Says whether an `.omap` was made by LasGuide and whether it has been edited since. |
| **Check data sources…** | Says which LiDAR download services this computer can reach right now. |

## Report a problem

**Help › Report a problem…** opens a form in the app. You do not need to sign in.

![Report a problem form](images/dialog-report-problem.png)

**Attach a log file…** lets you choose a log (the current one, or any other). User names and home folders are taken out, and you can see what will be sent before you press Send. Offline, the report is saved so it can be sent later. Each new report, including the attached log, is stored on LasGuide's private reports page only; nothing is emailed, and there is no GitHub link.

## Check file origin

Every .omap LasGuide saves has an origin code in its map notes (OOM: **Map › Map notes**), under the *Created with LasGuide* stamp: the app version, the date and a short code worked out from the map objects.

**Files › Check file origin…** opens an .omap and tells you in plain words which of these it is:

- **Made by LasGuide, not edited:** the map objects still match the origin code.
- **Made by LasGuide, edited since:** objects were moved, added or deleted. That's normal once you work on the map in OpenOrienteering Mapper.
- **No LasGuide stamp:** it wasn't saved by LasGuide, or its map notes were removed.
- A map file made with **LasGuide Android** is recognised as saved by LasGuide.

OpenOrienteering Mapper 0.9.5 keeps the code when it saves the file again, and a re-save without changes still shows *not edited*. The code shows whether a map was edited, but it isn't a tamper-proof signature.

## Check data sources

**Files › Check data sources…** checks in a few seconds whether this computer can reach the LiDAR download services LasGuide uses, and says which ones are reachable, slow or down: USGS (National Map, 3DEP project index, 3DEP point clouds on Amazon), NOAA (Digital Coast, coastal LiDAR files on Amazon), NRCan, LidarBC, KyFromAbove (Kentucky), PASDA (Pennsylvania) and NYS GIS (New York).

Use it when a download in [Finding LiDAR](Finding-LiDAR) fails or hangs. It shows whether a service answers, not whether it has data for your area. A source that is down only matters if your area's data comes from it; most outages are over within a few hours.

## Update check

LasGuide checks for a newer version when it starts (unless you turn that off in About, or **Files › Work offline** is on). If there is one, it asks once:

- **Update now** (Windows): downloads the new installer from the releases page, checks it against the published SHA256SUMS.txt, runs it and closes LasGuide. Save your work first. A file that doesn't match is deleted and never run. If anything goes wrong, it opens the download page in your browser instead. Nothing is installed unless you press it.
- **Remind me later** asks again the next day.
- **Skip this version** doesn't ask again until the next version after it.

The prompt also has a **What's new in this version** link to the release notes.

With no internet, it says nothing. **Help › About LasGuide → Check for updates** checks right away and always tells you the answer. About also has **Check for updates when LasGuide starts**. The check needs GitHub; on networks that block it, LasGuide simply doesn't ask. To install the update, see [Installation](Installation).

## See also

[Log and diagnostics](Log-and-Diagnostics) · [Feedback and license](Feedback-and-License) · [FAQ and troubleshooting](FAQ) · [Menus](Menus)
