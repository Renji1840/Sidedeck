<p align="center"><img src="images/logo.png" width="96" alt=""></p>
<h1 align="center">Sidedeck</h1>
<p align="center">Control your Windows PC from your iPad or Android tablet</p>
<p align="center"><a href="https://github.com/Renji1840/Sidedeck/releases/latest/download/Sidedeck-Setup.exe"><b>Download for Windows</b></a></p>

![Music page on the tablet](images/music.png)

Sidedeck puts buttons and widgets for your PC on your tablet: music, volume, apps, games, projects, files. You arrange your pages in the Windows app and the tablet follows right away. There is nothing to install on the tablet, everything goes through your own network.

Every page is yours to build: size, color, icon, position and action of every button. [See how](#make-it-yours).

## Install

1. Download [Sidedeck-Setup.exe](https://github.com/Renji1840/Sidedeck/releases/latest/download/Sidedeck-Setup.exe) and open it.
2. Pick your options, then click **Install**. Windows asks for your permission once.
3. Choose what you want to do with it: dev, games, music... Your pages are prepared with the apps found on your PC.
4. Scan the QR code with your tablet. It connects by itself.
5. Add it to the Home Screen, the tablet shows you how in three taps.

<img src="images/installer.png" width="320" alt="The installer"> <img src="images/welcome.png" width="480" alt="Choosing your pages">

The guide then offers to link the accounts you need, and you can skip all of it. Spotify needs no login: your playlists come from the Spotify app on your PC.

**Windows says "Windows protected your PC"?** The app has no paid signature, so Windows does not know its publisher. Click **More info**, then **Run anyway**.

### Open it like an app

Sidedeck is designed to be opened from the Home Screen, in full screen and without the browser bars.

| | iPad, in Safari | Android, in Chrome |
|---|---|---|
| 1 | Tap **Share** | Tap the **⋮** menu |
| 2 | Choose **Add to Home Screen** | Choose **Add to Home screen** |
| 3 | Open Sidedeck from its icon | Open Sidedeck from its icon, then tap the screen for full screen |

The icon is already connected, there is no code to type.

### On the PC

Sidedeck runs quietly next to the clock, in the hidden icons. Click its icon to open the editor, right-click to quit or to choose if it starts with Windows. Closing the window does not stop it.

The app is in English or French. It follows your Windows language, and you can change it in the settings.

### Keep the screen on

In your tablet's display settings, choose the longest delay before sleep.

## Make it yours

Nothing is fixed. Build your pages in the editor on your PC and the tablet updates as you go.

![The editor, with a button being edited](images/editor.png)

- **Size and position**: drag a button to move it, pull its edges to make it any size, from a small key to the whole page.
- **Color and icon**: pick a color, then one of hundreds of icons or the icon of an app.
- **Action**: open or close an app, open a site, start a playlist, send a keyboard shortcut, type text, run a command, change page, or chain several actions with one tap.
- **Widgets**: player, volume, calendar, notes, timer, games, projects and more, mixed with your buttons.
- **Pages**: as many as you want, each with its own name and icon. A page can follow the app open on your PC.
- **Screens**: check how it looks in full screen, half screen or portrait, for your tablet model.

A page built from scratch for streaming:

![A custom page on the tablet](images/custom.png)

## What you can do

| | |
|---|---|
| **Buttons** | Apps, websites, keyboard shortcuts, text, commands, several actions at once |
| **Music** | Player, lyrics, playlists, volume of each app, audio output |
| **Games** | Library, play time, Discord, ping, graphics card |
| **Dev** | Projects, Docker, pull requests, builds, tickets, Claude Code sessions |
| **Daily** | Weather, calendar, tasks, notes, timer, clipboard, files, notifications |
| **Second screen** | Your tablet extends the Windows desktop, with touch or mouse |

## A look at the pages

Sample content. These are starting points, change anything you like.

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
