# Privacy

## Private by design
**All processing happens on your own computer.** LasGuide is a desktop app, not a web service. Your LiDAR files, maps and projects never get uploaded anywhere. There's no account, no sign-in and no cloud.

**What goes online, and why:**
- **LiDAR downloads:** the public LiDAR tiles you pick, and the free pullauta map engine on the first run.
- **LiDAR search:** **Find LiDAR…** sends the search area to the public LiDAR services it covers: USGS, NOAA, the Kentucky, Pennsylvania and New York state portals, NRCan, LidarBC, and the European and UK services listed in [Finding LiDAR](Finding-LiDAR) (including Sweden, Finland, Denmark, Switzerland, France, Germany, Scotland, Latvia, Estonia, Luxembourg, Czechia and Poland, plus official-page links such as the Netherlands, Norway, New Zealand and Rhineland-Palatinate).
- **Support prompt:** the first time you open a new version, a small window asks if you'd like to support LasGuide. It sends nothing. **Donate** opens the PayPal page in your browser, and **Don't show this again** hides the prompt for good.
- **Check data sources…** (in **Files ▾**, Expert) contacts each of those services to see whether it can be reached.
- **Place search:** a place or park name you type (in **Find LiDAR…** or the CRS picker) goes to OpenStreetMap Nominatim.
- **Map background tiles** (OpenStreetMap, OpenTopoMap, Esri) while you browse the map.
- **OpenStreetMap layers:** **Add OpenStreetMap roads and water (ISOM)** is on by default. It sends the map area to the public OpenStreetMap Overpass servers to get the roads, paths, buildings and water. Untick it in the Map tab's advanced options to turn it off.
- **Height check:** before a run, a few map coordinates go to an elevation service (Open-Meteo, with USGS as backup) to tell feet from meters. Nothing else is sent. Setting `LASGUIDE_OFFLINE=1` skips only this check. Everything else above still goes online.
- **Update check:** a few seconds after each launch, the app sends one request to GitHub to see whether there's a newer version. Only the app version is sent. Untick **Check for updates when LasGuide starts** in About, or turn on **Files › Work offline**, to stop it.
- **Bug reports:** **Help › Report a problem…** opens a form in the app. You do not need a GitHub account or any other sign-in. You can attach a log, review what will be sent, and press Send. User names and home folders are taken out. Offline, the report is saved so it can be sent later. Each report is stored on LasGuide's private reports page only; nothing is emailed, and there is no GitHub link. → [Help menu](Help-Menu#report-a-problem)

No personal data is collected, and there's no analytics or tracking. Like any website, the services you reach see your IP address.

## See also
[Accuracy checks](Accuracy-Checks) · [Help menu](Help-Menu) · [Feedback and license](Feedback-and-License) · [Installation](Installation)
