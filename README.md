# Jet Lag: Hide + Seek

Downloads for the Jet Lag: Hide + Seek desktop app, and the map data it downloads.

## Get the app

Open the [latest release](https://github.com/piperdaniel1/jetlag-sim-releases/releases/latest) and download the file for your computer:

| Computer | File |
|---|---|
| Windows | `jetlag-hide-seek-<version>-win-x64.exe` (installer) |
| Mac with Apple silicon (M1 and newer) | `jetlag-hide-seek-<version>-mac-arm64.dmg` |
| Intel Mac | `jetlag-hide-seek-<version>-mac-x64.dmg` |
| Arch Linux | `jetlag-hide-seek-<version>-linux-x64.pacman`, then `sudo pacman -U <file>` |
| Any Linux | `jetlag-hide-seek-<version>-linux-x86_64.AppImage`, then `chmod +x` it and run it |

The builds aren't signed yet, so the first launch shows a warning:

- **macOS:** right-click the app in Applications, choose **Open**, then **Open** again.
- **Windows:** on the SmartScreen box, click **More info**, then **Run anyway**.

## Maps

Maps aren't in the installer. In the app, choose **Host a game**: maps you don't have yet are greyed out with a **Download** button. Each map downloads once and stays on your computer. Joining someone's game downloads their map for you.

The map data lives in the releases tagged `chunk-<map>-v<version>`.

## Street View

Street View needs your own Google Maps key. In the app, open **Settings** and paste it under **Google Maps key**. You can get one from the [Google Cloud console](https://console.cloud.google.com/google/maps-apis/credentials) with the Maps JavaScript API and Street View Static API turned on. Without a key you walk on the map instead. In multiplayer, players use the host's key.
