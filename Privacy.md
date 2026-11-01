# Privacy

## Private by design
**All processing happens on your own computer.** LasGuide is a desktop app, not a web service. Your LiDAR files, maps and projects never get uploaded anywhere. There's no account, no sign-in and no cloud.

**What goes online, and why:**
- Downloading the public LiDAR tiles you select, and the free pullauta map engine on first run.
- Map background tiles (OpenStreetMap, OpenTopoMap, Esri) while you browse.
- A quick height check before a run: a few map coordinates go to an elevation service (Open-Meteo, with USGS as backup) to tell feet from meters. Nothing else is sent. Set `LASGUIDE_OFFLINE=1` to skip it.
- Checking for updates, and the bug report form, which only sends if you choose to.

No personal data is collected, and nothing is tracked.

## See also
[Accuracy checks](Accuracy-Checks) · [Help menu](Help-Menu) · [Feedback and License](Feedback-and-License) · [Installation](Installation)
