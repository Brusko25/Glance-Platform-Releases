# Glance Platform

One manager for clean, movable desktop tiles.

**[Download Glance Platform 2.0.15](https://github.com/Brusko25/Glance-Platform-Releases/releases/tag/v2.0.15)** · [User guide](USER_GUIDE.md) · [Release notes](CHANGELOG.md)

Glance Platform brings Finance, LLM Usage, Plex, Investments, Weather, Storage, System Resources, Cameras, Proton VPN, SABnzbd, qBittorrent, Messages, Clock and Notes into a shared desktop tile system. Liquid Icons adds optional liquid backgrounds, from oil puddles and water spills to glass and neon, behind Windows desktop icons, which snap together and jiggle when you drop an icon. Tiles have matching options and right-click menus and run independently. Every tile resizes freely from any side or corner and lays its content out to the size you give it. Custom desktops give a monitor (or all of them) its own arrangement of tiles and program windows, swapped in and out with a keyboard shortcut. The manager handles installation, placement, the tray and a local Marketplace.

![Glance tiles snapped together on the desktop](images/v2.0.15/desktop.png)

## Get started

1. Download **Glance-Platform-2.0.15-Setup.exe** from the release page. If Glance is running, choose Quit Glance before running Setup.
2. Run setup to install Glance for your Windows account, with a Start menu entry and an optional desktop shortcut.
3. If Windows asks for administrator permission for the bundled CPU sensor, approve it to show CPU temperature in Plex. Glance installs either way, and you can add the sensor later with Settings → Repair CPU temperature.
4. Open Glance from the Start menu or its shortcut and install the tiles you want from Marketplace.

Prefer a portable copy? Download the Windows ZIP, extract the entire folder, and run Start Glance.cmd. Try Glance.cmd opens sample tiles in a separate workspace.

Requires Windows 10/11 and .NET Framework 4.8. The installer and portable ZIP are unsigned. Setup registers Glance in Windows Installed apps / Add or remove programs; uninstall keeps your saved tile data.

## Included

| Tile | Based on |
| --- | --- |
| Finance | Glance Finance 2.6.6 |
| LLM Usage | Glance LLM Usage 2.2.1 |
| Plex | Glance Plex 2.3.0 |
| Investments | Webull balances, holdings and open P/L through your own Webull API keys |
| Local Weather | Worldwide city or postal-code search, current conditions and a 10-day forecast |
| Storage | Every internal and USB drive with a usage bar and its free space |
| System Resources | CPU, memory, GPU, network and disk activity, turning amber and red when something is working hard |
| Cameras | Live video from your home cameras (Tapo and other RTSP cameras), straight to your PC without the internet; buttons to turn a camera, send it home and switch its spotlight |
| Proton VPN | Whether Proton VPN is connected and to which server, the forwarded port (and whether qBittorrent uses it), live traffic, and the app's own buttons; read from the Proton VPN app on your PC |
| SABnzbd | What SABnzbd is downloading now and what finished or failed, found on your PC without setup |
| qBittorrent | qBittorrent itself in a tile (its own Web UI, live from qBittorrent on your PC), so it can stay minimized |
| Messages | Text from your PC through your Android phone (Google Messages for web): drag in a picture or paste a screenshot |
| Clock and Notes | Local time and a saved scratchpad |
| Liquid Icons | Optional liquid backgrounds that flow together around desktop icons: 13 adjustable looks, from oil and water to glass, mercury and neon (Windows 11 24H2 or newer) |

The release notes list the version of every included tile. The installer and Windows ZIP include all fifteen tile packages. Separate Finance, Usage and Plex packages, a creator kit in the ZIP, and SHA-256 checksums are also provided.

**Settings → Platform updates** checks GitHub for the main app. **My Tiles → Update all installed tiles** installs newer bundled or local catalog packages while preserving settings and positions. Platform updates refresh existing Glance shortcut icons and apply newer bundled tiles when their automatic-update preference is enabled.

Drag any side of a tile to any size and shape, and drag a corner to zoom its text and pictures from 75% to 200% (hold Ctrl on a corner to resize instead; every bundled tile also has a scale slider in its options); right-click → Size to fit gives the size its content needs. Plex reads CPU temperature through the included sensor component without a separate monitoring app, showing Celsius to the left of Fahrenheit. Windows administrator permission is required to set up that component; readings depend on CPU support.

**Options → Style** offers ready-made looks (Classic, Glow, Compact Grey, Midnight, Neon, Paper and more), background colors, borders and corner shapes. Preview your choices, then apply them to one tile or all installed tiles. Accounts, notes, locations and desktop positions stay unchanged. Shared Desktop controls and tile-specific tabs follow the Finance options layout. Minimize tucks the manager into the tray beside the clock. Your account connections and saved tile data stay on your PC.

Investments requires your own approved Webull API access for Webull syncing.

## Custom desktops

Build a whole screen out of tiles and program windows, give it a keyboard shortcut, and swap it in on one monitor or all of them. Press the shortcut again and every window goes back where it was. Set them up in the Glance window → **Desktop** → **Custom Desktops**. Three examples, each a full 1440p monitor:

**Home server:** downloads, cameras, system, storage, Plex and AI usage, with a row of market charts.

![Custom desktop: SABnzbd, Investments and Weather on top, two cameras around System Resources, LLM Usage, Storage and Plex, and eight Finance charts along the bottom](images/v2.0.15/desktop-home-server.jpg)

**Markets:** eight large charts, investments, the weather, a clock and a note.

![Custom desktop: eight Finance charts in two rows, with Investments, Weather, Clock and Notes below](images/v2.0.15/desktop-markets.png)

**Camera wall:** four cameras, with the time, the weather, system and storage down the side.

![Custom desktop: four cameras (Driveway, Front Door, Backyard, Street) with Clock, Weather, System Resources and Storage](images/v2.0.15/desktop-cameras.jpg)

![Glance window: the Custom Desktops list with three desktops and their shortcuts](images/v2.0.15/custom-desktops.png) ![Setting up a custom desktop: its monitor, shortcut, background and tiles](images/v2.0.15/custom-desktop-editor.png)

The downloads, readings and accounts in these pictures are sample data and the camera pictures are free stock photos (Pexels); the market charts and the weather were live public data.

## Save and load your setups

Lay out your tiles, then **Desktop → Save setup…** keeps them under a name you choose: everything (every tile's place, size and look on all your monitors, and your custom desktops), or only one monitor. Save as many as you like. **Load setup…** shows a picture of what each one does before you load it, and can put back everything or only one monitor. Setups are files on your PC, so they survive a reinstall and can be copied to another one.

![Load setup: three setups, and a picture of what the chosen one puts on the desktop](images/v2.0.15/load-setup.png)

![Save setup: everything, the left monitor or the right monitor, and a name](images/v2.0.15/save-setup.png)

The setups in these pictures are samples.

## Glow

**Style → Layout → Glow** makes tiles black, with the color in the icons, the values and the bars. Tiles that touch share one faint outline, so they read as one block of information. System Resources, Storage, LLM Usage and Proton VPN draw their own Glow rows; the other tiles keep theirs on the black background.

![Glow: System Resources over LLM Usage, Storage beside them and Proton VPN under them, as one black block](images/v2.0.15/glow.png)

## Camera buttons

Point at a camera and a row of buttons appears, like the Tapo app's. The light bulb turns the camera's spotlight on (its glass lights up) and off; hold an arrow to turn the camera; the house sends it back to its home point, and the house with a plus saves where it points now as home. Scroll to zoom into the picture, right-drag to steer like a joystick, double-click for full screen.

![A camera with its buttons: the spotlight (lit), the arrows, home and set home](images/v2.0.15/camera-buttons.jpg)

The readings and the VPN server in these pictures are sample data; the camera picture is a free stock photo (Pexels). The Proton VPN buttons show the pictures of the Proton VPN app installed on the PC.

## Create tiles with AI

Describe the tile you want in **Create Tiles → Create with AI** and choose **Copy AI prompt**. Paste it into any AI chat, such as ChatGPT, Claude or Gemini; the prompt tells the AI everything it needs about Glance tiles. Then choose **Build from AI reply…** and paste the answer. Glance compiles it on your PC, checks it and adds it to your Marketplace, where you review what it can access before installing. If the build fails, one click copies the errors back for the AI to fix. AI-written tiles run with your Windows account's access, like any tile.

Marketplace currently browses bundled tiles and a local catalog. Public submissions and online tile hosting are planned. This repository hosts public documentation and release downloads; application implementation is maintained separately.

## Screenshots

Real captures of Glance Platform 1.6.0 on Windows 11. The tiles use the Classic layout with a black background, rounded corners and **Merge snapped tiles**, so touching tiles share one outline. All names, drives, streams, accounts and usage are sample data; the market charts and the Seattle weather were live public data at capture time.

![Glance Plex with three streams and Tdarr working](images/v2.0.15/plex.png) ![System Resources over LLM Usage](images/v2.0.15/system-usage.png) ![Storage](images/v2.0.15/storage.png) ![Investments over Weather](images/v2.0.15/investments-weather.png)

![Finance charts snapped in a row](images/v2.0.15/finance.png)

![Glance window: My Tiles](images/v2.0.15/manager.png)
![Glance window: Marketplace](images/v2.0.15/marketplace.png)
![Glance window: Style for all tiles](images/v2.0.15/style.png)
![Glance window: Settings and Platform updates](images/v2.0.15/settings.png)

![System Resources options](images/v2.0.15/system-options.png)
![Liquid Icons looks with synthetic desktop icons](images/v2.0.15/liquid-icons.png)

![Create with AI](images/v2.0.15/create.png)
![Building a tile from an AI reply](images/v2.0.15/ai-build.png)
