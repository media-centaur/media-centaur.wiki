# Android TV App

The Media Centaur TV app shows your install's own pages on an Android TV, driven by the remote, and plays the library's files with a built-in player at the panel's native resolution and HDR. Pair it once; after that it works as the computer does — resume, the next episode, progress and the finish prompt, under the [profile](Profiles) picked on the TV. How playback behaves on the TV: [Playback → On a paired TV](Playback#on-a-paired-tv). The remote's keys: [Keyboard & Gamepad](Keyboard-and-Gamepad#on-a-paired-tv-during-playback).

## Requirements

| | |
|---|---|
| TV | Android TV or Google TV, Android 8.0 or newer. Tested on a Sony Bravia (Google TV, Android 12). |
| Media Centaur | An install with the **Remote players** feature on (the default; [Settings → Feature Flags](Settings-Reference#feature-flags)) and **Settings → Players**, listening on the network: `bind = "0.0.0.0"` in the [configuration file](Configuration-File), then restart the service. The Pair card says so while the install still listens on `127.0.0.1` only. |
| Network | The TV and the computer on the same network. Files stream over it at their original bitrate; a 4K release needs a link that carries it (wired or a strong WiFi). |

## Install

The app is not on the Play Store yet. Download `media-centaur-tv-<version>-release.apk` from the [latest release](https://github.com/media-centaur/media-centaur-android/releases/latest) and install it on the TV in one of two ways.

**From a computer with `adb`** (Android's platform tools):

1. On the TV: Settings → System → About → press **Build** seven times to turn on Developer options, then Settings → System → Developer options → **ADB debugging** on. Note the TV's IP address under Settings → Network & Internet.
2. On the computer:

   ```sh
   adb connect <tv-ip>:5555        # accept the prompt on the TV
   adb install media-centaur-tv-<version>-release.apk
   ```

**From a USB stick:**

1. Copy the APK to a USB stick and plug it into the TV.
2. Open the stick with a file manager app from the Play Store (the TV has none built in). The first time, the TV asks to allow that app to install unknown apps: Settings → Apps → Security & restrictions → **Unknown sources**.
3. Open the APK and choose **Install**.

The app appears on the TV's home screen as **Media Centaur**.

## First run

1. Open the app. It asks for the **address of the computer running Media Centaur**: the address shown on the Pair card, `<ip>:<port>` (`192.168.1.5:2160`, say). Press **Connect**.
2. On the computer, open **Settings → Players** and press **Start pairing**. A six-digit code shows; it works for five minutes.
3. On the TV, enter a name for it and the code, and press **Pair**.

The TV then shows the profile picker, and the install's pages after it. A paired TV stays paired until it is removed under Settings → Players; removing it sends the TV back to the pairing page. Switching the **Remote players** feature off does the same for every TV at once: the pairing page then says the feature is off, and the TVs are admitted again when it is switched back on.

## On a phone

The same APK installs on an Android phone (Android 8.0 or newer) on the same network, from version 0.2.0. Download the APK on the phone from the [latest release](https://github.com/media-centaur/media-centaur-android/releases/latest), open it and choose **Install**; the first time, the phone asks to allow your browser to install unknown apps. Then pair it as in [First run](#first-run). Each paired phone or TV is its own player under **Settings → Players**.

On a phone the app runs full screen with the status and navigation bars hidden (swipe from an edge to show them for a moment), and the screen stays on while the app is open. You browse holding the phone upright: the pages lay out for its width, and the main navigation is a bar along the bottom — **Home**, **Library**, **Search**, **Social** and, with more than one profile, the profile switcher. The watchlist is reached through *See all* on Search's Watchlist shelf and Home's Coming Up. Review, Downloads, Apps, Status and Settings are not on the phone; use them on the computer or the TV. Every button and row is sized for a finger.

Starting a title turns the phone to landscape for the length of the viewing; it turns back when the viewing ends. A tap on the picture shows the controls:

| Touch | Does |
|---|---|
| **←** at the top left | Leaves the viewing (the same as the phone's own Back) |
| The button in the middle | Pauses or plays |
| **10** on either side of it | Ten seconds back or forward |
| The progress bar | A tap jumps to that point; press and drag to scrub, with the time over the thumb, and the film seeks when you let go |
| The sliders button at the top right | Opens the player's menu: audio, subtitles and picture |
| Outside the menu | Closes it |

A TV shows none of these touch controls; a tablet browses as you hold it.

## When the install can't be reached

From version 0.4.3, if the computer running Media Centaur does not answer (it is off, or the device is on another network or has its Wi-Fi off), the app shows **Can't reach Media Centaur** with the address it tried. It keeps trying by itself and opens as soon as the install answers. **Try again** retries at once. **Change address** goes back to the address screen with the current address filled in, for an address that was mistyped or has changed.

From version 0.4.5 the same screen appears, with *certificate not trusted* as the reason, when the address leads to a site whose certificate the device does not trust, such as a router's own page.

## When the address belongs to something else

From version 0.4.5, with Media Centaur 2.20.7 or newer on the computer, the app checks that the page it loaded is Media Centaur's. If the address reaches another device or program, the app shows **This address isn't Media Centaur** with the address it tried; choose **Change address** and correct it, including the number after the colon. Against Media Centaur older than 2.20.7 the app shows this screen for the right address too: update Media Centaur first.

## Links to other sites

From version 0.4.5 a link that leads off Media Centaur, such as one to GitHub, opens in the device's browser. On a TV with no browser the link does nothing.

## Leaving the app during a film

From version 0.4.3 the device is a player only while the app is in front. Pressing Home, switching to another app or turning the screen off pauses what is playing, and the install shows the device as disconnected straight away. Come back and the film is where you left it, paused. After a minute away the install stops treating the film as playing; coming back later still finds it paused on the device, and the install picks it up again.

## Updates

The app does not update itself. Install the new release's APK the same way; it replaces the installed app and keeps the pairing. The install's own updates (Settings → **Update now**) do not touch the TV.
