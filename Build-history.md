# Build history

Public releases of LasGuide and the commits they were built from. LasGuide is free for personal, club, school and other non-commercial use.

This page lists the builds that were published, and the draft or private test builds that are not public downloads. The source repository is private, so GitHub Actions run numbers are given as plain text (a link would not open for everyone). See [Version history](Version-History) for what changed in each public release, [Proposed releases](Proposed-releases) for what is planned, and the [latest release](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest) for current downloads. Draft and private test builds have no download links on this page.

## Draft and private test builds

Times are in Europe/Bucharest (UTC+2). These are not public releases. There are no download links, file names or hashes here.

- Desktop v1.6.4-dev, `0522b74`, 7 December 2026, 10:40 — Private CI test build, not published. Stream clean-up: spurs pruned, seasonal gaps joined, matched to the beta suite.
- Android 1.5.6 test, `764e3ae`, 7 December 2026, 11:51 — Start a new project skips the name box and opens place search; the place becomes the project name, or "Project 1", "Project 2" and so on.
- Android 1.5.5 test, `f4328a5`, 7 December 2026, 09:51 — A new project starts with no steps ticked and nothing left from the previous one; it saves quietly only when a download or export starts.
- Android 1.5.4 test, `0263bf6`, 7 December 2026, 09:13 — USGS and swisstopo aerial photos, OpenTopoMap and aerial photos as fadeable layers, and a clearer Livelox list.
- Android 1.5.3 beta 1 pre-release, `1bc73cc`, 7 December 2026, 08:58 — Pre-release, not shipped. Same build as the 1.5.3 test below: tap the map to place a new project, map picker lines wrap, and Livelox events are a read-only list.
- Android 1.5.3 test, `1bc73cc`, 7 December 2026, 08:53 — Tap to place a new project, one-line map credit, map picker lines wrap, and Livelox events as a read-only list.
- Android 1.5.3 test, `0eacad3`, 7 December 2026, 06:24 — Place a new project by tapping the map, save on the first download, and an offline map tile pack offered for the area.
- Android 1.5.2 test, `332d4c2`, 7 December 2026, 05:37 — This build shipped as 1.5.2. Update dialog spacing, Layers title and opacity labels, Basemap radio buttons, and MapAnt France greyed out when unavailable.
- Android 1.5.2 test, `47451cf`, 6 December 2026, 22:36 — Paper label inside the frame, a "Show paper" chip, opacity shown in Layers, and "Project N" as the default new-project name.
- Android 1.5.2 test, `d24a60a`, 6 December 2026, 22:21 — The paper frame shows in every step, with a hint when the page is larger than the screen.
- Android 1.5.2 test, `d045c38`, 6 December 2026, 21:59 — MapAnt gets its own Layers row, and the status line shows Basic or Expert.
- Android 1.5.2 test, `75b4e9f`, 6 December 2026, 21:22 — Paper frame on the map, IGN France maps, a Projects menu, and MapAnt France handling when its server refuses tiles.
- Android 1.5.2 test, `bbe9a13`, 6 December 2026, 20:48 — Map credit follows the tiles' source, and a design clean-up of chips and the coverage legend.
- Android 1.5.2 test, `9b01580`, 6 December 2026, 20:39 — Beta update prompt, coverage fill fades to an outline when zoomed out, and five design fixes.
- Android 1.5.1 test, `4847410`, 6 December 2026, 19:09 — Beta candidate: tighter step ② list spacing, kept-count titles, About in a ⋮ menu at 360 dp, centred Map and Layers labels, and the desktop icon, header and splash.
- Android 1.5.1 test, `b5168f9`, 6 December 2026, 18:45 — Step ② LiDAR file list uses compact rows, with the file name shortened in the middle so `.laz` stays visible.
- Android 1.5.1 test, `a09294f`, 6 December 2026, 14:28 — Fixes from the light and dark QA run: scrolling Help and About, a single 48 dp action row, two-line status, a 48 dp search field, and a LiDAR coverage legend.
- Android 1.5.1 test, `ba71a29`, 6 December 2026, 12:45 — Map › Livelox events near the area, saved in the `.lgd`. Also includes the MapAnt Spain bounds, tappable done steps, Back, Paper, and LiDAR file sizes in step ②.
- Android 1.5.1 test, `c114445`, 6 December 2026, 12:37 — MapAnt Spain bounds include Menorca, Melilla and Ceuta; done steps stay tappable; Back goes to the previous step; Paper works in every step; step ② lists file names and sizes.
- Android 1.5.1 test, `bb6a72c`, 6 December 2026, 12:12 — Step ② lists the area's LiDAR files (Switzerland, France, Finland, US) and saves the chosen ones in the `.lgd`.
- Android 1.5.1 test, `30f8a66`, 6 December 2026, 12:01 — Step ② keeps the camera; the base map stays lined up with LiDAR outlines when zoomed out. Version name set to 1.5.1.
- Android 1.5.1 test, `08a6fae`, 6 December 2026, 11:49 — Two-finger pan while drawing in ①, 20 km area cap, clearer offline and timeout messages, unsaved New area. Version name still 1.5.0.
- Desktop v1.6.3-dev, `06c46e6`, 5 December 2026, 15:13 — Earlier draft test build, not published. Tighter Tune and Compare, streams on the map with seasonal and solid sliders, Merge/Crop/DEM as steps, and Find LiDAR asks you to save the project first. (That draft was still tagged as a v1.5.6-dev test build; the notes and commit are v1.6.3-dev.)
- Desktop v1.5.5-dev, `5baad1a`, 27 November 2026, 10:36 — Draft test build, not published. Fixes for the preview and Find LiDAR blockers.

## Published builds

Times are in Europe/Bucharest (UTC+2).

### 1.8.4 (Windows, Mac and Linux) — current latest

[Download v1.8.4](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.8.4)

- Released 25 December 2026, 10:28 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64
- Source commit `a02fd41c2e86549d98b61b66c33fe02868428228` (`a02fd41`), the tip of `cursor/lasguide-183-hotfix-4760`

### 1.8.3 (Windows, Mac and Linux)

[Download v1.8.3](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.8.3)

- Released 23 December 2026, 07:22 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64

### 1.8.2 (Windows, Mac and Linux)

[Download v1.8.2](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.8.2)

- Released 21 December 2026, 22:41 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64

### 1.8.1 (Windows, Mac and Linux)

[Download v1.8.1](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.8.1)

- Released 21 December 2026, 07:28 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64
- Source commit `75ad51a07a0dc112d9d04e907d1497f170f94228` (`75ad51a`), the tip of `feature/1.8.1`

### 1.8.0 (Windows, Mac and Linux)

[Download v1.8.0](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.8.0)

- Released 18 December 2026, 10:42 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64

### 1.7.3 (Windows, Mac and Linux)

[Download v1.7.3](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.7.3)

- Released 18 December 2026, 06:20 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64
- Commit `2b82e429d22804224fd1ae807a4b406cb1e35951` (`2b82e42`)
- Build run number: 50220208033

### 1.7.2 (Windows, Mac and Linux)

[Download v1.7.2](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.7.2)

- Released 18 December 2026, 04:08 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64
- Commit `2df94b1f0cce33865b91919eca629720c64c834d` (`2df94b1`)
- Build run number: 50202121687

### 1.7.1 (Windows, Mac and Linux)

[Download v1.7.1](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.7.1)

- Released 18 December 2026, 01:55 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64
- Commit `98819b9668e28161e31a3fd1946eff5ca387437a` (`98819b9`)
- Build run number: 50181196566

### 1.7.0 (Windows, Mac and Linux)

[Download v1.7.0](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.7.0)

- Released 17 December 2026, 15:49 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64
- Commit `3a695bf5dc03aedcc5e0a2a2baba77a5021e1b08` (`3a695bf`)
- Build run number: 50058942350

### 1.6.9 (Windows, Mac and Linux)

[Download v1.6.9](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.6.9)

- Released 14 December 2026, 11:16 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64
- Commit `99ff9c9b8e0552581efac34ccc4bcf38fd32f37a` (`99ff9c9`)
- Build run number: 49236761608

### 1.6.8 (Windows, Mac and Linux)

[Download v1.6.8](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.6.8)

- Released 14 December 2026, 00:04 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64
- Commit `91c2d12b82c9f1c70eb3294bfeeedda4474c994c` (`91c2d12`)
- Build run number: 49163551959

### 1.6.7 (Windows, Mac and Linux)

[Download v1.6.7](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.6.7)

- Released 13 December 2026, 17:12 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64
- Commit `bd16348a0777d1361fa6ac687abccaca4e3862b7` (`bd16348`)
- Build run number: 49119947248

### 1.6.6 (Windows, Mac and Linux)

[Download v1.6.6](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.6.6)

- Released 13 December 2026, 04:23 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64
- Commit `b8d24f2f4462c5f95752d7d4bf2a17cd5a593ff0` (`b8d24f2`)
- Build run number: 49050793593

### 1.6.5 (Windows, Mac and Linux)

[Download v1.6.5](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.6.5)

- Released 11 December 2026, 05:46 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64
- Commit `4cfb9b6ded321b2cdbbf383812fb780155d0fe6f` (`4cfb9b6`)
- Build run number: 48691879618 (attempt 1 failed only on the macOS Intel build; attempt 2 reran only that job and passed, staging included)

### 1.6.4 (Windows, Mac and Linux)

[Download v1.6.4](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.6.4)

- Released 10 December 2026, 03:00 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64
- Commit `eb9bc84e42986a6cbff0f0b4f2133014b997a561` (`eb9bc84`)
- Build run number: 48439132319

### 1.6.3 (Windows, Mac and Linux)

[Download the latest release](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest)

- Released 7 December 2026, 08:44 (UTC+2)
- Platforms: Windows x64, Mac (Apple silicon and Intel), Linux x86_64
- Commit `3b32b778c0f61104af87231c6a4cf21d5ba1b421` (`3b32b77`)
- Build run number: 47759168916

### 1.5.10 (Android) — current Android

[Download android-v1.5.10](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.10)

- Released 17 December 2026, 16:51 (UTC+2)
- Platforms: Android 7 or later (sideload, not in the Play Store)
- Commit: not recorded on this page
- Build run number: not recorded on this page

### 1.5.9 (Android)

[Download android-v1.5.9](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.9)

- Released 17 December 2026, 14:04 (UTC+2)
- Platforms: Android 7 or later (sideload, not in the Play Store)
- Commit: not recorded on this page
- Build run number: not recorded on this page

### 1.5.8 (Android)

[Download android-v1.5.8](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.8)

- Released 17 December 2026, 09:04 (UTC+2)
- Platforms: Android 7 or later (sideload, not in the Play Store)
- Commit: not recorded on this page
- Build run number: not recorded on this page

### 1.5.7 (Android)

[Download android-v1.5.7](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.7)

- Released 17 December 2026, 07:31 (UTC+2)
- Platforms: Android 7 or later (sideload, not in the Play Store)
- Commit: not recorded on this page
- Build run number: not recorded on this page

### 1.5.5 (Android)

[Download android-v1.5.5](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.5)

- Released 7 December 2026, 10:57 (UTC+2)
- Platforms: Android 7 or later (sideload, not in the Play Store)
- Commit `66efc856270af40b1127df6411ea4c855e1efc60` (`66efc85`)
- Build run number: not recorded on this page

### 1.5.4 (Android)

[Download android-v1.5.4](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.4)

- Released 7 December 2026, 09:29 (UTC+2)
- Platforms: Android 7 or later (sideload, not in the Play Store)
- Commit `0263bf6311bac0be91931a743564344c5eec961d` (`0263bf6`)
- Build run number: not recorded on this page

### 1.5.2 beta (Android)

[Download android-v1.5.2](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.2)

- Released 7 December 2026, 05:45 (UTC+2)
- Platforms: Android 7 or later (sideload, not in the Play Store)
- Commit `332d4c2251e43e70af8596a4d7b149f0962b0463` (`332d4c2`)
- Build run number: not recorded on this page

### 1.5.1 beta (Android)

[Download android-v1.5.1](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.1)

- Released 6 December 2026, 19:44 (UTC+2)
- Platforms: Android 7 or later (sideload, not in the Play Store)
- Commit `4847410002ea0f91011f1b346c0fdfc9f88adf2a` (`4847410`)
- Build run number: not recorded on this page

### 1.5.0 (Android)

[Download android-v1.5.0](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/android-v1.5.0)

- Released 5 December 2026, 15:23 (UTC+2)
- Platforms: Android 7 or later (sideload, not in the Play Store)
- Commit `6f95a1d663f446d746976f1bd9c879b4b2f098fa` (`6f95a1d`)
- Build run number: not recorded on this page

### 1.6.2 (Windows, Mac and Linux)

[Download the latest release](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest)

- Released 30 November 2026
- Platforms: Windows (installer and portable zip), macOS (Apple Silicon and Intel, dmg and zip), Linux x86_64
- Commit `97a8425f0eb976c54f6fd9b458911e1822619400` (`97a8425`)
- Build run number: not recorded on this page

### 1.6.1 (Windows, Mac and Linux)

[Download v1.6.1](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.6.1)

- Released 29 November 2026
- Platforms: Windows (installer and portable zip), macOS (Apple Silicon and Intel, dmg and zip), Linux x86_64
- Commit `7aa66cb65c53e89fb20a480d8feca6d02c9dc28a` (`7aa66cb`)
- Build run number: not recorded on this page

### 1.6.0 (Windows, Mac and Linux)

[Download v1.6.0](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.6.0)

- Released 29 November 2026
- Platforms: Windows (installer and portable zip), macOS (Apple Silicon and Intel, dmg and zip), Linux x86_64
- Commit `6b354c8b82754f97c4ddd0e47e13b27a2a3fbca4` (`6b354c8`)
- Build run number: not recorded on this page

### 1.5.9 (Windows, Mac and Linux)

[Download v1.5.9](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.9)

- Released 29 November 2026, 06:36 (UTC+2)
- Platforms: Windows (installer and portable zip), macOS (Apple Silicon and Intel, dmg and zip), Linux x86_64
- Commit `9f82b6ea848627ba77788e1abe793fc249a6b45c` (`9f82b6e`)
- Build run number: not recorded on this page

### 1.5.8 (Windows, Mac and Linux)

[Download v1.5.8](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.8)

- Released 28 November 2026, 18:30 (UTC+2)
- Platforms: Windows (installer and portable zip), macOS (Apple Silicon and Intel, dmg and zip), Linux x86_64
- Commit `145f86bf87aafcc457382618018e0f16d0fbe517` (`145f86b`)
- Build run number: not recorded on this page

### 1.5.7 (Windows, Mac and Linux)

[Download v1.5.7](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.7)

- Released 28 November 2026, 18:10 (UTC+2)
- Platforms: Windows, macOS (Apple Silicon and Intel), Linux x86_64
- Commit `a07fc761349d28cc463e9ae49c55089d016f724a` (`a07fc76`)
- Build run number: not recorded on this page

### 1.5.6 (Windows, Mac and Linux)

[Download v1.5.6](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.6)

- Released 28 November 2026, 11:14 (UTC+2)
- Platforms: Windows, macOS (Apple Silicon and Intel), Linux x86_64. A 1.5.6 cheat sheet (PDF) is attached.
- Commit `bd7f468abeec544fa94dfc7e45d4b60fac6028a5` (`bd7f468`)
- Build run number: not recorded on this page

### 1.5.5 (Windows, Mac and Linux)

[Download v1.5.5](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.5)

- Released 27 November 2026, 15:17 (UTC+2)
- Platforms: Windows, macOS (Apple Silicon and Intel), Linux x86_64
- Commit `5bc88e59968fd9573daff6a1ed9a2ab6dd11c8a8` (`5bc88e5`)
- Build run 45991731123, attempt 2, success

### 1.5.4 (Windows, Mac and Linux)

[Download v1.5.4](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.4)

- Released 19 November 2026, 12:55 (UTC+2)
- Platforms: Windows, macOS (Apple Silicon and Intel), Linux x86_64
- Commit `6b8a0c2` (named in [Version history](Version-History#v154-2026-11-19))
- Build run: not recorded on the public release

### 1.5.3 (Windows, Mac and Linux)

[Download v1.5.3](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.3)

- Released 18 November 2026, 07:20 (UTC+2)
- Platforms: Windows, macOS (Apple Silicon and Intel), Linux x86_64
- Commit `630e8d8` (named in [Version history](Version-History#v153))
- Build run: not recorded on the public release

### 1.5.2 (Windows, Mac and Linux)

[Download v1.5.2](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.2)

- Released 16 November 2026, 22:43 (UTC+2)
- Platforms: Windows, macOS (Apple Silicon and Intel), Linux x86_64
- Commit `ffa2eca` (named in [Version history](Version-History#v152-2026-11-16))
- Build run: not recorded on the public release

### 1.5.1 (Windows, Mac and Linux)

[Download v1.5.1](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.1)

- Released 12 November 2026, 12:10 (UTC+2)
- Platforms: Windows, macOS (Apple Silicon and Intel), Linux x86_64
- Commit `e4a7dd2` (named in [Version history](Version-History#v151-2026-11-12))
- Build run: not recorded on the public release

### 1.5.0 (Windows, Mac and Linux)

[Download v1.5.0](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.5.0)

- Released 11 November 2026, 11:27 (UTC+2)
- Platforms: Windows, macOS (Apple Silicon and Intel), Linux x86_64
- Commit `07c5ea6` (named in the public release notes)
- Build run: not recorded on the public release

### 1.4.9 (Windows, Mac and Linux)

[Download v1.4.9](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.4.9)

- Released 11 November 2026, 08:25
- Platforms: Windows, macOS (Apple Silicon and Intel), Linux x86_64
- Commit and build runs: not recorded yet

### 1.4.8 (Windows)

[Download v1.4.8](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.4.8)

- Released 10 November 2026, 22:56
- Platforms: Windows (plus the language packs)
- Commit and build run: not recorded yet

### 1.4.7 (Windows)

[Download v1.4.7](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.4.7)

- Released 9 November 2026, 21:36
- Commit `ac1af7891b927bbbc61aaae4b75d0e619764cab4` (`ac1af78`)
- Platforms: Windows
- Build run 42679454187, 9 November 2026, 21:02–21:28, success

### 1.4.6 (Windows)

[Download v1.4.6](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.4.6)

- Released 9 November 2026, 18:36
- Commit `6f709aa4481b4434de5d9dd7bb418ff7124d63f2` (`6f709aa`)
- Platforms: Windows
- Build run 42583055641, 9 November 2026, 10:01–10:26, success

### 1.4.5 (Windows, Mac and Linux)

[Download v1.4.5](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/tag/v1.4.5)

- Windows released 9 November 2026, 07:10; Mac and Linux added the same day, 21:16
- Windows commit `299a419bdde1c9eaebea4c19e2a51559d2fdf2a9` (`299a419`)
- Mac and Linux were built in run 42573810160 from commit `9c8ad6255e753b643af59bf4f7bf47b26aa40749` (`9c8ad62`). The release notes name commit `913d97b600932031e4f7b8af37e56b3fc0e08cf0` (`913d97b`), which is documentation on top of that build.
- Platforms: Windows, macOS (Apple Silicon and Intel), Linux x86_64
- Windows build run 42563076371, 9 November 2026, 06:40–07:06, success
- Mac and Linux build run 42573810160, 9 November 2026, 08:33–08:58, success
