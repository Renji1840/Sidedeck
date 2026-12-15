<p align="center"><img src="images/logo.png" width="96" alt=""></p>
<h1 align="center">Sidedeck</h1>
<p align="center">Control your Windows PC from your iPad or Android tablet</p>
<p align="center"><a href="https://github.com/Renji1840/Sidedeck/releases/latest/download/Sidedeck-Setup.exe"><b>Download for Windows</b></a></p>

![Music page on the tablet](images/music.png)

Sidedeck puts buttons and widgets for your PC on your tablet: music, volume, apps, games, projects, files. You arrange your pages in the Windows app and the tablet follows right away. There is nothing to install on the tablet, everything goes through your own network.

> The app is only available in French for now.

## Install

1. Download [Sidedeck-Setup.exe](https://github.com/Renji1840/Sidedeck/releases/latest/download/Sidedeck-Setup.exe) and open it.
2. Pick your options, then click **Installer**. Windows asks for your permission once.
3. Choose what you want to use it for: dev, games, music... Your pages are prepared with the apps found on your PC.
4. Scan the QR code with your tablet.

<img src="images/installer.png" width="320" alt="The installer"> <img src="images/welcome.png" width="480" alt="Choosing your pages">

The guide then offers to link the accounts you need, and you can skip all of it. Spotify needs no login: your playlists come from the Spotify app on your PC.

**Windows says "Windows protected your PC"?** The app has no paid signature, so Windows does not know its publisher. Click **More info**, then **Run anyway**.

### On iPad

Scan the code or open the address in Safari, then tap **Share** and **Add to Home Screen**. Open the app from the Home Screen and enter the code shown on your PC.

### On Android

Scan the code or open the address in Chrome, then tap the screen: Sidedeck goes full screen.

### Keep the screen on

In your tablet's display settings, choose the longest delay before sleep.

## What you can do

| | |
|---|---|
| **Buttons** | Apps, websites, folders, keyboard shortcuts, text, commands, several actions at once |
| **Music** | Player, lyrics, playlists, volume of each app, audio output |
| **Games** | Library, play time, Discord, ping, graphics card |
| **Dev** | Projects, Docker, pull requests, builds, tickets, Claude Code sessions |
| **Daily** | Weather, calendar, tasks, notes, timer, clipboard, files, notifications |
| **Second screen** | Your tablet extends the Windows desktop, with touch or mouse |

## A look at the pages

Sample content, every page can be rearranged.

### Music

![Music page](images/music.png)

### Screen mirroring

Your PC screen on the tablet, with touch. It can also work as a second screen.

![Screen page](images/screen.png)

### Games

![Games page](images/games.png)

### Dev

![Dev page](images/dev.png)

### Claude Code

![Claude Code page](images/claude.png)

### Daily

![Daily page](images/daily.png)

### PC control

![PC control page](images/pc.png)

## Requirements

- Windows 11, 64-bit (Windows 10 has not been tested)
- Chrome or Edge on the PC
- An iPad or a recent Android tablet, on the same network as the PC

## Your data

- Your pages and settings stay on your PC.
- The tablet and the PC talk directly over your network, without encryption. Use Sidedeck on a network you trust, not on public Wi-Fi.
- Only tablets that have the code can connect. You can disconnect them all from the settings.
- Some widgets use an online service: weather, lyrics, GitHub, Bitbucket, Shortcut, Discord. Without these widgets, nothing is sent to them.
- Once a day, the app asks GitHub if there is a new version.

## What the installer adds

- The app, in `%LOCALAPPDATA%\Programs\Sidedeck`
- A firewall rule for port 8787, limited to your local network
- If you keep the second screen option, the virtual display driver and its settings in `C:\VirtualDisplayDriver`

To remove everything: **Settings**, **Apps**, **Sidedeck**, **Uninstall**.

## Thanks to

[Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver), [Node.js](https://nodejs.org), [Lucide](https://lucide.dev), [ws](https://github.com/websockets/ws), [node-ical](https://github.com/jens-maus/node-ical), [LRCLIB](https://lrclib.net). Their licenses are in the app's `licences` folder.
