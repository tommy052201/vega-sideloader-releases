# Vega Sideloader

A small Windows app to install any `.vpkg` on a Fire TV running **Vega OS** (for example the Fire TV Stick 4K Select).
Pick your Fire TV, pick a package (a file, or a link), see the package info, install. Updating an app that is
already installed keeps its data.

> Unofficial. Not affiliated with or endorsed by Amazon. "Vega", "Fire TV" and "Amazon" belong to their owners.
> Only install packages you trust.

The interface is available in **English and Italian** (follows the Windows language; switch with the selector at the top right).

## Download and install

Get **VegaSideloader-Setup.exe** from the [latest release](../../releases/latest) and run it. No administrator rights are needed for the app itself.

The file is not code-signed yet, so Windows SmartScreen shows "Windows protected your PC": click **More info > Run anyway**.

The installer:

1. copies the app to `%LOCALAPPDATA%\Programs\VegaSideloader`, adds Start menu / desktop shortcuts and an entry in Windows **Settings > Apps**;
2. prepares the environment right away: enables WSL if missing (Windows asks for administrator approval and may need a restart; after the restart open the app and press **Set up environment**), then downloads the base system and the Vega SDK.

The app checks this page for new versions and updates itself. An update replaces only the app: the environment is never downloaded again.

## Uninstall

Windows **Settings > Apps > Vega Sideloader > Uninstall**. If you leave the box ticked, the wizard also removes the private Linux environment and the Vega SDK (frees several GB). The Windows WSL feature is left alone because other programs may use it. Inside the app, **Remove environment** frees the space without uninstalling the app.

## How it works

Amazon's Vega SDK runs on Linux, so the app keeps its own private Linux environment (a dedicated WSL distro called
`VegaSideloader`) with the Vega SDK inside. You do not configure WSL or the SDK yourself. Data lives in `%LOCALAPPDATA%\VegaSideloader`.

1. **Environment**: set up by the installer; the **Set up environment** button repairs or retries it. Downloads about 300 MB for the base system plus the Vega SDK from Amazon (several GB).
2. **Fire TV**: scans your network for devices with the debug port (5555) open and lets you choose. It never connects
   to a device you did not pick.
3. **App**: choose a `.vpkg` file, drop one on the window, or paste a direct link. The app shows title, id, version,
   build number, size and icon.
4. **Install**: installs on the selected TV. Installing over an existing version updates it and keeps its data.

## Enable debugging on the TV (first time)

1. Settings > My Fire TV > Developer Options (if missing: Settings > My Fire TV > About, select the device name 7 times).
2. Turn on **Developer Mode** and set **Connection Mode** to **TCP/IP**.
3. If the TV shows a pairing code, press **Authorize TV** in the app and enter the code.
4. PC and TV must be on the same network.

## Requirements

- Windows 10 (2004+) or Windows 11, 64-bit, with virtualization enabled.
- About 12 GB of free disk space for the environment (the Vega SDK alone is about 7 GB). The Vega SDK collects telemetry by default, as described by Amazon.
- Amazon documents the Vega SDK for native Ubuntu and macOS; running it in WSL is not officially supported by Amazon.
