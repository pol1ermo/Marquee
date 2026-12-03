<p align="center"><img src="images/marquee-icon.png" width="128" height="128" alt="Marquee icon"></p>

<h1 align="center">Marquee</h1>

<p align="center">Your MacBook's notch as a small control centre.<br>
Move the pointer onto the notch and it opens; move away and it melts back into the bezel.</p>

<p align="center"><a href="https://github.com/pol1ermo/Marquee/releases/latest"><b>Download the latest version</b></a></p>

## What it does

- **Music**: title, cover and controls for whatever is playing, a live waveform that follows the sound (Spotify and Apple Music), and synced karaoke-style lyrics.
- **Calendar**: your next events, a countdown in the notch before a meeting, one-click *Join* for video calls, and quick add / edit / delete.
- **Shelf + AirDrop**: drag files onto the notch. The left half sends them by AirDrop, the right half keeps a copy on a shelf for later.
- **Mirror**: a quick camera check. The camera is only on while that tab is open.
- **Air** *(optional)*: CO₂, temperature, humidity and pressure from an Aranet4 sensor. Off until you switch it on in Settings.
- **Read-outs**: volume, brightness, charger and headphone battery appear inside the notch instead of the big system overlay.
- **Updates**: Marquee looks for a new version once a day and installs it from Settings in one click.

## Install

1. Download **Marquee-&lt;version&gt;.dmg** from the [latest release](https://github.com/pol1ermo/Marquee/releases/latest) and open it.
2. Drag **Marquee** onto **Applications**, then open it from Applications.
3. The first time, macOS says it can't verify the app: Marquee isn't notarised by Apple. Click **Done**, open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**. You only do this once.

Opened straight from the disk image, Marquee offers a **Move to Applications** button in its Settings that does step 2 for you.

**Needs** a Mac with Apple silicon (M1 or newer) and macOS 14.2 or newer. It is made for MacBooks with a notch; on a screen without one, a small pill at the top stands in for it. The optional Liquid Glass look needs macOS 26 or newer.

## Permissions

Every permission is optional. Without one, only the feature that needs it stays off.

| Permission | Used for |
| --- | --- |
| Accessibility | The volume / brightness read-out, scrolling in Settings, the in-notch AirDrop device list |
| Calendar | Upcoming events and the meeting countdown |
| Bluetooth | Headphone battery when they connect; the optional Aranet4 sensor |
| System Audio Recording | The live music waveform (asked when Spotify or Music first plays) |
| Camera | The Mirror tab, only while it is open |

## Updates

When a new version is out, the Settings tab gets a small dot and Settings shows **Update**: one click downloads it, checks that it is signed by Marquee's author and restarts the app. Your settings and the permissions you granted carry over. **Settings → Updates** has *Check now* and a switch to stop the daily check; the menu-bar capsule has *Check for Updates…* too.

## Privacy

- No account, no analytics, no ads. Marquee collects nothing.
- **Synced lyrics** (on by default): to find lyrics, the title, artist and length of the song that is playing are sent to lrclib.net, kugou.com and music.163.com (Kugou's search uses plain http). Switch *Synced lyrics* off in Settings and nothing is sent.
- **Update check**: once a day Marquee downloads a small file from github.com to see whether a newer version exists. Switch off *Check automatically* in Settings → Updates to stop it.
- Sound and camera pictures never leave your Mac and are never saved.
- Files you drop on the Shelf are copied to `~/Library/Application Support/Marquee/Shelf`.

## Uninstall

Quit Marquee (menu-bar capsule → Quit Marquee) and move it from Applications to the Trash. Leftovers you can also delete:

- `~/Library/Application Support/Marquee` (Shelf files)
- `~/Library/Caches/Marquee` (lyrics cache)
- `~/Library/Preferences/com.polermo.marquee.plist`

## Licence

Marquee is © 2026 Polermo, all rights reserved. It includes open-source work from [mediaremote-adapter](https://github.com/ungive/mediaremote-adapter) (BSD-3-Clause), [DynamicNotchKit](https://github.com/MrKai77/DynamicNotchKit) (MIT) and [AudioCap](https://github.com/insidegui/AudioCap) (BSD-2-Clause); their licence texts are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) and inside the app.
