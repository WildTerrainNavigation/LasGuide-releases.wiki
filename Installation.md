# Installation

Download a ready-to-run build for Windows, macOS or Linux. You don't need Python. Everything runs on your own computer: see [Privacy](Privacy) for what goes online.

## Where to find it
The current release is **v1.6.2** (30 November 2026). All builds are on the public [latest release](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest). Each release also has a `SHA256SUMS.txt` file for checking downloads. The current files are named exactly: `LasGuide-Setup-x64.exe`, `LasGuide-windows-x64.zip`, `LasGuide-macos-arm64.dmg`, `LasGuide-macos-arm64.zip`, `LasGuide-macos-x86_64.dmg`, `LasGuide-macos-x86_64.zip`, `LasGuide-linux-x86_64` and `SHA256SUMS.txt`.

| System | File | Notes |
|---|---|---|
| Windows 10/11 64-bit, **installer (recommended)** | `LasGuide-Setup-x64.exe` | Installs for your user only. No admin rights needed. Always the latest Windows release. |
| Windows 10/11 64-bit, portable | `LasGuide-windows-x64.zip` | One file inside: `LasGuide.exe`. No install. Always the latest Windows release. |
| macOS, Apple Silicon (M1 and later) | `LasGuide-macos-arm64.dmg` (or `.zip`) | Always the latest Mac release. Unsigned: see below. |
| macOS, Intel | `LasGuide-macos-x86_64.dmg` (or `.zip`) | Always the latest Mac release. Unsigned: see below. |
| Linux x86_64 (Ubuntu 22.04+ / Debian 12+) | `LasGuide-linux-x86_64` | Always the latest Linux release. Mark executable and run. |

> These are the always-latest names on the [latest release](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest). The file names carry no version number, so `https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest/download/<name>` always gets the newest build. The About box, the status bar and the Windows setup show the version (1.6.2 now). Windows, Mac and Linux are all on the same current release.

> The installer screenshots below were taken under Wine on Linux, so the fonts and window frame look a little different from Windows.

## Steps

### Windows, installer
**1. Run the installer.** Download `LasGuide-Setup-x64.exe` from the [releases page](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest) and double-click it. If **SmartScreen** says "Windows protected your PC", click **More info**, then **Run anyway**. The app isn't code-signed.

**2. Choose the install mode.**
![The "Select install mode" dialog: "LasGuide can be installed for you only, or for all users", with "Install for me only (recommended)" highlighted](images/v136-install-01-mode.png)
This is the first window you'll see. Click **Install for me only (recommended)**. It needs no admin rights. "Install for all users" asks for an administrator password.

**3. Check the folder.**
![Select Destination Location page: "Where should LasGuide be installed?" with the default folder under AppData\Local\Programs\LasGuide](images/v136-install-02-destination.png)
The default folder is `C:\Users\<you>\AppData\Local\Programs\LasGuide`. Keep it and click **Next**. If an older LasGuide install is already present, the installer upgrades it in its existing folder, and your settings, logs, recent projects and tile cache move over on first start.

**4. Pick extra tasks.**
![Select Additional Tasks page with two unchecked options, "Create a desktop shortcut" and "Open .laz / .las files with LasGuide", and the Next button](images/v136-install-03-tasks.png)
1. **Create a desktop shortcut**: off by default.
2. **Open .laz / .las files with LasGuide**: off by default. Check it if you want to double-click LiDAR files to open them in the app.
3. **Next** takes you to the summary.

**5. Install.**
![Ready to Install page: "Setup is now ready to begin installing LasGuide on your computer", listing the destination folder, with the Install button](images/v136-install-04-ready.png)
Check the summary and click **Install**. It takes a few seconds.

**6. Finish.**
![Completing the LasGuide Setup Wizard page with "Launch LasGuide" checked](images/v136-install-05-finish.png)
Leave **Launch LasGuide** checked and click **Finish**. Next time, start the app from the Start menu.

**7. First launch.**
![LasGuide 1.6.2 on first launch with Expert mode off](images/main-start-card-light.png)
*LasGuide 1.6.2 on first launch with Expert mode off. The How to start card offers three ways in: **Find area on map**, **Use my own LiDAR files** and **Find LiDAR for an area**. OpenStreetMap shows behind it. Taken from LasGuide 1.6.2 on a Linux test machine with sample data (Helsingborg). The window looks the same on Windows and Mac.*
The app opens with **Expert mode: Off** (Simple mode) and an empty file list. The first run downloads pullauta automatically when you press **③ Make map**. The map area also shows **How to start?** with three ways in: **Find area on map**, **Use my own LiDAR files**, or **Find LiDAR for an area** (see [Finding LiDAR](Finding-LiDAR)). Carry on with [Getting started](Getting-Started).

To uninstall, use **Settings → Apps → Installed apps**. The uninstaller also removes what the app created in its folder, plus its map-tile cache and logs.

### Windows, portable
1. Download `LasGuide-windows-x64.zip` from the [releases page](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest) and unzip it to a folder you can write to, such as `Documents\LasGuide`.
2. Double-click `LasGuide.exe`. If SmartScreen warns, click **More info → Run anyway**. You'll see the same first window as in step 7 above.

The portable app keeps its settings and `work` folder next to the `.exe` if that folder is writable (see [Settings and options](Settings-and-Advanced-Options#where-files-live)).

### macOS
1. Download the `.dmg` that matches your Mac from the [latest release](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest): **LasGuide-macos-arm64.dmg** for Apple Silicon, **LasGuide-macos-x86_64.dmg** for Intel. To check, open → About This Mac.
2. Open the `.dmg` and drag `LasGuide.app` onto **Applications**.
3. **The first time only:** in Applications, **right-click (or Ctrl-click) LasGuide → Open**, then click **Open** again. The builds aren't signed or notarized by Apple (ad-hoc / unsigned), so a normal double-click shows "unidentified developer" or "can't be opened". If there's no Open button (newer macOS), go to **System Settings → Privacy & Security** and click **Open Anyway**. Or run this in Terminal: `xattr -dr com.apple.quarantine /Applications/LasGuide.app`
4. The app opens. The window has the same **Files / View / Help** menus as on Windows; macOS also shows its own menu bar at the top of the screen.
   ![LasGuide on macOS Apple Silicon](images/v145-macos-arm64-main.jpg)
   *On Apple Silicon (CI smoke run). Menus match Windows; see [Menus](Menus).*
5. **pullauta on Mac:** it is **not** bundled. The first time you press **Start**, LasGuide downloads the matching pullauta for your CPU. That needs network once (unless `pullauta` is already on your PATH or next to the app).

### Linux
```sh
chmod +x LasGuide-linux-x86_64
./LasGuide-linux-x86_64
```
Download `LasGuide-linux-x86_64` from the [latest release](https://github.com/WildTerrainNavigation/LasGuide-releases/releases/latest). You need a desktop session (X11 or Wayland). Tk is bundled, and the binary needs glibc 2.35 or newer (Ubuntu 22.04 or later). The window looks like the screenshots in [Getting started](Getting-Started), which were taken on Linux.

## Updating
LasGuide checks for a newer version when it starts and asks once: **Update now**, **Remind me later** or **Skip this version**. Nothing is installed without you. On Windows, **Update now** downloads the new installer, checks it against the published SHA256SUMS.txt, runs it and closes LasGuide, so save your work first. If anything goes wrong, it opens the download page instead. **Help › About LasGuide → Check for updates** checks right away. → [Help menu](Help-Menu#update-check)

To update, run the new installer over the old one, or unzip the new portable zip. Your settings, logs, recent projects and tile cache are kept.

## The app icon
The app's icon is a **small map thumbnail with a compass**. Look for it in the Start menu, in the Dock on macOS, and on the desktop shortcut if you made one. If Windows shows an old icon, it may be a cached copy: unpin and pin the app again, or sign out and back in.

## First start: pullauta download
The release builds don't include `pullauta` (on Windows the download is the same; on **Mac** pullauta is never bundled). The first time you press **③ Make map** (or **Start** in Expert mode), the app downloads the right pullauta build for your system from the [pullauta releases](https://github.com/karttapullautin/karttapullautin/releases), which needs internet access once. After that, the **pullauta** box on the Map tab shows the installed version and has a **Download latest** button. If you already have `pullauta` on your PATH or next to the app, that copy is used instead.

## See also
[Getting started](Getting-Started) · [FAQ and troubleshooting](FAQ) · [Version history](Version-History)
