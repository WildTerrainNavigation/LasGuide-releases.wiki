# Installation

Download a ready-to-run build for Windows, macOS or Linux. You don't need Python. Everything runs on your own computer: see [Privacy](Privacy) for what goes online.

## Where to find it
All builds are on the public [releases page](https://github.com/wdickin/LasGuide-releases/releases/latest). Each release also has a `SHA256SUMS.txt` file for checking downloads.

| System | File | Notes |
|---|---|---|
| Windows 10/11 64-bit, **installer (recommended)** | `LasGuide-v1.4.1-Setup-x64.exe` | Installs for your user only. No admin rights needed. |
| Windows 10/11 64-bit, portable | `LasGuide-v1.4.1-windows-x64.zip` | One file inside: `LasGuide.exe`. No install. |
| macOS, Apple Silicon (M1 and later) | `KarttapullautinGUI-v1.3.3-macos-arm64.dmg` (or `.zip`) from [v1.3.3](https://github.com/wdickin/LasGuide-releases/releases/tag/v1.3.3) | Unsigned: see below. |
| macOS, Intel | `KarttapullautinGUI-v1.3.3-macos-intel.dmg` (or `.zip`) | Unsigned: see below. |
| Linux x86_64 (Ubuntu 22.04+ / Debian 12+) | `KarttapullautinGUI-v1.3.3-linux-x86_64.tar.gz` | One file inside: `KarttapullautinGUI`. |

`LasGuide-Setup-x64.exe` and `LasGuide-windows-x64.zip` are the same Windows files without the version number.

> **The current version, v1.4.1, is Windows only.** On macOS and Linux, use [v1.3.3](https://github.com/wdickin/LasGuide-releases/releases/tag/v1.3.3) for now. It doesn't have the .omap export, and it still uses the old name, Karttapullautin GUI (`KarttapullautinGUI`).

> The installer screenshots below are from the v1.3.6 installer (`LasGuide-v1.3.6-Setup-x64.exe`). They were taken under Wine on Linux, so the fonts and window frame look a little different from Windows.

## Steps

### Windows, installer
**1. Run the installer.** Download `LasGuide-v1.4.1-Setup-x64.exe` and double-click it. If **SmartScreen** says "Windows protected your PC", click **More info**, then **Run anyway**. The app isn't code-signed.

**2. Choose the install mode.**
![The "Select install mode" dialog: "LasGuide can be installed for you only, or for all users", with "Install for me only (recommended)" highlighted](images/v136-install-01-mode.png)
This is the first window you'll see. Click **Install for me only (recommended)**. It needs no admin rights. "Install for all users" asks for an administrator password.

**3. Check the folder.**
![Select Destination Location page: "Where should LasGuide be installed?" with the default folder under AppData\Local\Programs\LasGuide](images/v136-install-02-destination.png)
The default folder is `C:\Users\<you>\AppData\Local\Programs\LasGuide`. Keep it and click **Next**. If Karttapullautin GUI is already installed, the installer upgrades it in its existing folder, and your settings, logs, recent projects and tile cache move over on first start.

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
![The main window in Simple mode: input files and map options on the left, the map with "How do you want to start?" in the middle, the Layers panel on the right](images/v135-start-screen.jpg)
*The main window (shown from v1.3.5). Since v1.3.8 the toolbar is shorter: Project, Add LiDAR, Find LiDAR…, Simple / Advanced, Open results, View and Help.*
The app opens in **Simple** mode with an empty file list. The **pullauta** box says it isn't installed yet. It downloads automatically when you first press **Start**. The map area also shows **How do you want to start?** with two buttons: **Use my own LiDAR files** or **Find LiDAR for an area** (see [Finding LiDAR](Finding-LiDAR)). Carry on with [Getting Started](Getting-Started).

To uninstall, use **Settings → Apps → Installed apps**. The uninstaller also removes what the app created in its folder, plus its map-tile cache and logs.

### Windows, portable
1. Download `LasGuide-v1.4.1-windows-x64.zip` and unzip it to a folder you can write to, such as `Documents\LasGuide`.
2. Double-click `LasGuide.exe`. If SmartScreen warns, click **More info → Run anyway**. You'll see the same first window as in step 7 above.

The portable app keeps its settings and `work` folder next to the `.exe` if that folder is writable (see [Settings and Advanced Options](Settings-and-Advanced-Options#where-files-live)).

### macOS
1. Download the `.dmg` that matches your Mac: **arm64** for Apple Silicon, **intel** for Intel. To check, open  → About This Mac.
2. Open the `.dmg` and drag **KarttapullautinGUI** onto **Applications**.
3. **The first time only:** in Applications, **right-click (or Ctrl-click) the app → Open**, then click **Open** again. The builds aren't signed or notarized by Apple, so a normal double-click shows "unidentified developer" or "can't be opened". If there's no Open button (newer macOS), go to **System Settings → Privacy & Security** and click **Open Anyway**. Or run this in Terminal: `xattr -dr com.apple.quarantine /Applications/KarttapullautinGUI.app`
4. The app opens.
   ![The app on macOS Apple Silicon (CI test run) in Advanced mode with a test tile over Helsinki](images/macos-arm64-v1.3.0.png)
   An Apple Silicon Mac in the automatic CI test (an earlier build). The window and controls are the same as on Windows, with the macOS menu bar on top.

### Linux
```sh
tar xzf KarttapullautinGUI-v1.3.3-linux-x86_64.tar.gz
./KarttapullautinGUI
```
You need a desktop session (X11 or Wayland). Tk is bundled, and the binary needs glibc 2.35 or newer (Ubuntu 22.04 or later). The window looks like the screenshots in [Getting Started](Getting-Started), which were taken on Linux.

## Updating
From v1.3.6, LasGuide checks for a newer version when it starts and asks once: **Update now**, **Remind me later** or **Skip this version**. Nothing is installed without you. From v1.4.1, on Windows, **Update now** downloads the new installer, checks it against the published SHA256SUMS.txt, runs it and closes LasGuide, so save your work first. If anything goes wrong, it opens the download page instead. **Help › About LasGuide → Check for updates** checks right away. → [Help menu](Help-Menu#update-check)

To update, run the new installer over the old one, or unzip the new portable zip. Your settings, logs, recent projects and tile cache are kept.

## The app icon
The app's icon is a **small map thumbnail with a compass**. Look for it in the Start menu, in the Dock on macOS, and on the desktop shortcut if you made one. If Windows shows an old icon, it may be a cached copy: unpin and pin the app again, or sign out and back in.

## First start: pullauta download
The release builds don't include `pullauta`. The first time you press **Start**, the app downloads the right pullauta build for your system from the [Karttapullautin releases](https://github.com/karttapullautin/karttapullautin/releases), which needs internet access. After that, the **pullauta** box on the Map tab shows the installed version and has a **Download latest** button.

## See also
[Getting Started](Getting-Started) · [FAQ and Troubleshooting](FAQ) · [Version History](Version-History)
