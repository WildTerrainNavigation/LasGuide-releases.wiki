# Installation

Download a ready-to-run build for Windows, macOS or Linux. You don't need Python.

## Where to find it
All builds are on the public [releases page](https://github.com/wdickin/karttapullautin-gui-releases/releases/latest). Each release also has a `SHA256SUMS.txt` file for checking downloads.

| System | File | Notes |
|---|---|---|
| Windows 10/11 64-bit, **installer (recommended)** | `KarttapullautinGUI-v1.3.4-Setup-x64.exe` | Installs for your user only. No admin rights needed. |
| Windows 10/11 64-bit, portable | `KarttapullautinGUI-v1.3.4-windows-x64.zip` | One file inside: `KarttapullautinGUI.exe`. No install. |
| macOS, Apple Silicon (M1 and later) | `KarttapullautinGUI-v1.3.3-macos-arm64.dmg` (or `.zip`) from [v1.3.3](https://github.com/wdickin/karttapullautin-gui-releases/releases/tag/v1.3.3) | Unsigned: see below. |
| macOS, Intel | `KarttapullautinGUI-v1.3.3-macos-intel.dmg` (or `.zip`) from v1.3.3 | Unsigned: see below. |
| Linux x86_64 (Ubuntu 22.04+ / Debian 12+) | `KarttapullautinGUI-v1.3.3-linux-x86_64.tar.gz` from v1.3.3 | One file inside: `KarttapullautinGUI`. |

> **v1.3.4 is Windows only.** On macOS and Linux, stay on [v1.3.3](https://github.com/wdickin/karttapullautin-gui-releases/releases/tag/v1.3.3) for now. It has everything except the .omap export and the v1.3.4 fixes.

> The v1.3.4 files, the installer and the app window still use the old name, Karttapullautin GUI (for example `KarttapullautinGUI-v1.3.4-Setup-x64.exe` and the install folder below). They are the same app as LasGuide.

> The installer screenshots below come from the real v1.3.0 installer (later installers have the same pages), run under Wine on Linux, so the window frame looks a little different from Windows. TODO: replace them with captures from a real Windows 11 PC, including the SmartScreen prompt.

## Steps

### Windows, installer
**1. Run the installer.** Download `KarttapullautinGUI-v1.3.4-Setup-x64.exe` and double-click it. If **SmartScreen** says "Windows protected your PC", click **More info**, then **Run anyway**. The app isn't code-signed yet.
> TODO: screenshot of the SmartScreen prompt on real Windows.

**2. Choose the install mode.**
![Inno Setup "Select Install Mode" dialog with "Install for me only (recommended)" highlighted](images/install-01-mode.png)
This is the first window you'll see. Click **Install for me only (recommended)**. It needs no admin rights. "Install for all users" asks for an administrator password.

**3. Check the folder.**
![Select Destination Location page showing the default folder under AppData\Local\Programs\Karttapullautin GUI](images/install-02-destination.png)
The default folder is `C:\Users\<you>\AppData\Local\Programs\Karttapullautin GUI`. Keep it and click **Next**.

**4. Pick extra tasks.**
![Select Additional Tasks page with two unchecked options and the Next button, numbered 1-3](images/install-03-tasks-annotated.png)
1. **Create a desktop shortcut**: off by default.
2. **Open .laz / .las files with Karttapullautin GUI**: off by default. Check it if you want to double-click LiDAR files to open them in the app.
3. **Next** takes you to the summary.

**5. Install.**
![Ready to Install page listing the destination folder, with the Install button](images/install-04-ready.png)
Check the summary and click **Install**. It takes a few seconds.

**6. Finish.**
![Completing the Karttapullautin GUI Setup Wizard page with "Launch Karttapullautin GUI" checked](images/install-05-finish.png)
Leave **Launch Karttapullautin GUI** checked and click **Finish**. Next time, start the app from the Start menu.

**7. First launch.**
![The app's main window right after installing: Simple mode, an empty file list, and "Not installed – will be downloaded on Start" in the pullauta box](images/install-06-first-launch.png)
The app opens in **Simple** mode with an empty file list. The **pullauta** box says it isn't installed yet. It downloads automatically when you first press **Start**. The map area also shows **How do you want to start?** with two buttons: **Use my own LiDAR files** or **Find LiDAR for an area** (see [Finding LiDAR](Finding-LiDAR)). Carry on with [Getting Started](Getting-Started).

To uninstall, use **Settings → Apps → Installed apps**. The uninstaller also removes what the app created in its folder, plus its map-tile cache and logs.

### Windows, portable
1. Download `KarttapullautinGUI-v1.3.4-windows-x64.zip` and unzip it to a folder you can write to, such as `Documents\KarttapullautinGUI`.
2. Double-click `KarttapullautinGUI.exe`. If SmartScreen warns, click **More info → Run anyway**. You'll see the same first window as in step 7 above.

The portable app keeps its settings and `work` folder next to the `.exe` if that folder is writable (see [Settings and Advanced Options](Settings-and-Advanced-Options#where-files-live)).

### macOS
1. Download the `.dmg` that matches your Mac: **arm64** for Apple Silicon, **intel** for Intel. To check, open  → About This Mac.
2. Open the `.dmg` and drag **KarttapullautinGUI** onto **Applications**.
   > TODO: screenshot of the dmg window, which needs a real Mac.
3. **The first time only:** in Applications, **right-click (or Ctrl-click) the app → Open**, then click **Open** again. The builds aren't signed or notarized by Apple, so a normal double-click shows "unidentified developer" or "can't be opened". If there's no Open button (newer macOS), go to **System Settings → Privacy & Security** and click **Open Anyway**. Or run this in Terminal: `xattr -dr com.apple.quarantine /Applications/KarttapullautinGUI.app`
   > TODO: screenshot of the Gatekeeper prompt and confirm the wording on macOS 15. Needs a real Mac.
4. The app opens.
   ![The v1.3.0 app on macOS Apple Silicon (CI test run) in Advanced mode with a test tile over Helsinki](images/macos-arm64-v1.3.0.png)
   This is v1.3.0 on an Apple Silicon Mac from the automatic CI test. The window and controls are the same as on Windows, with the macOS menu bar on top.

### Linux
```sh
tar xzf KarttapullautinGUI-v1.3.3-linux-x86_64.tar.gz
./KarttapullautinGUI
```
You need a desktop session (X11 or Wayland). Tk is bundled, and the binary needs glibc 2.35 or newer (Ubuntu 22.04 or later). The window looks like the screenshots in [Getting Started](Getting-Started), which were taken on Linux.

## The app icon
![The v1.3.1 app icon at 256, 48, 32 and 16 pixels: an orange and white orienteering control flag with a punch pin](images/app-icon.png)
From v1.3.1 the app's icon is an **orange and white orienteering control flag** with a pin punch. Look for it in the Start menu, on the taskbar, in the Dock on macOS, and on the desktop shortcut if you made one. If you still see the old icon after updating, Windows may be showing a cached copy. Unpin and pin the app again, or sign out and back in.

## First start: pullauta download
The release builds don't include `pullauta`. The first time you press **Start**, the app downloads the right pullauta build for your system from the [Karttapullautin releases](https://github.com/karttapullautin/karttapullautin/releases), which needs internet access. After that, the **pullauta** box on the Map tab shows the installed version and has a **Download latest** button.

## See also
[Getting Started](Getting-Started) · [FAQ and Troubleshooting](FAQ) · [Version History](Version-History)
