# LX Monitor

LX Monitor watches **Art-Net** and **sACN (E1.31)** lighting traffic on your network. It shows which universes are in use, who is sending them (rate, lost packets, multiple-source warning), the 512 channel values as bars, and a 30-second history graph for any channel. It also finds sACN universes by discovery and lists Art-Net nodes.

**Download the latest version from [Releases](../../releases/latest).**

## Windows

Needs Windows 10 or 11 (64-bit).

- **`LX Monitor Setup <version>.exe`** is the installer.
- **`LX Monitor-<version>-win.zip`** needs no install: unzip and run.

The builds are not code-signed yet. The first time you run one, Windows SmartScreen may say "Windows protected your PC". Click **More info ▸ Run anyway**. Windows Firewall will ask about network access: allow it on private networks, or no packets arrive.

## Mac

Apple silicon (M1 and newer). Download **`LX Monitor-<version>-arm64-mac.zip`**, unzip, and drag LX Monitor to Applications.

The build is not notarised yet. The first time, right-click the app and choose **Open**. Allow the **Local Network** prompt (or switch it on under System Settings ▸ Privacy & Security ▸ Local Network), then restart the app. Without it, sACN multicast is blocked.

## Using it

Pick the network connected to your lighting system, then choose a universe to see its channels. Click a channel for its details and 30-second graph. The app checks once a day for new versions and shows a banner when there is one.
