# Vega Sideloader

A small Windows app to install any `.vpkg` on a Fire TV running **Vega OS** (for example the Fire TV Stick 4K Select).
Pick your Fire TV, pick a package (a file, or a link), see the package info, install. Updating an app that is
already installed keeps its data.

> Unofficial. Not affiliated with or endorsed by Amazon. "Vega", "Fire TV" and "Amazon" belong to their owners.
> Only install packages you trust.

## Download

Get `VegaSideloader.exe` from the [latest release](../../releases/latest). No installer: it is a single file.
The app checks this page for new versions and can update itself.

## How it works

Amazon's Vega SDK runs on Linux, so the app keeps its own private Linux environment (a dedicated WSL distro called
`VegaSideloader`) and installs the Vega SDK inside it the first time you press **Set up environment**.
You do not configure WSL or the SDK yourself. Everything lives in `%LOCALAPPDATA%\VegaSideloader`.

1. **Environment**: one-time setup. Needs the "Windows Subsystem for Linux" feature (the app offers to enable it;
   that needs administrator rights and a restart). Downloads about 300 MB for the base system plus the Vega SDK from
   Amazon (several GB). **Remove everything** deletes the private environment and all downloaded files; then delete the `.exe`.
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

## Integrity

Each release includes `VegaSideloader.exe.sha256`.

