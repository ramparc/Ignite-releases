<p align="center">
  <img src="screens/icon.webp" width="120" alt="Ignite app icon">
</p>

<h1 align="center">Ignite</h1>

<p align="center"><b>Your car, ready the moment you switch on.</b></p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/ramparc/Ignite-releases?label=download&color=3B82F6" alt="Download the latest release"></a>
  <img src="https://img.shields.io/badge/Android-11-22C55E" alt="Android 11">
  <img src="https://img.shields.io/badge/made%20for-BYD%20Sealion%207-6B7280" alt="Made for the BYD Sealion 7">
</p>

Ignite is an app for the **BYD Sealion 7**'s own screen (DiLink, Android 11). Every time the
car switches on, it sets the sunshade, the A/C and the ventilated seats your way, joins your
phone's hotspot, opens your apps, and puts Google Maps and the song you're playing on the
instrument cluster. Then it stays out of the way: a small bar on the home screen gives you
search, your apps, what's playing and one-tap car actions.

<p align="center">
  <img src="screens/home-screen-bar-music.webp" width="760" alt="The home-screen bar with Now playing">
</p>

This page holds the signed app builds (**[download the latest](../../releases/latest)**); the
car's Update button checks here. The source code is private.

> Not affiliated with, endorsed by, or supported by BYD. Use at your own risk, and set it up
> while parked. Made and tested on a right-hand-drive Sealion 7 Dynamic (India).

## What it does

| | |
|---|---|
| ☀️ **Sunshade** | Open between your times (to the amount you choose), closed the rest of the time. |
| ❄️ **Climate** | A Day and an Evening setting: A/C on or off, temperature and fan speed. |
| 💺 **Seats** | Driver and co-driver seat ventilation by time of day; co-driver only when someone sits there. |
| 🗺️ **Maps** | Google Maps' own map on the instrument cluster, in the small box or full screen, the way CarPlay does it. |
| 🎵 **Music** | What's playing (YouTube Music or any music app) on the home-screen bar with play and skip buttons, and on the cluster's music card. |
| 📈 **Trips** | Every drive and charge logged by itself: kWh per 100 km, cost in rupees, AC or DC, and what petrol would have cost. |
| 📶 **Hotspot** | Keeps the car on your phone's hotspot: joins at every start, rejoins fast after a drop. |
| 🏠 **Home screen** | A bar with Google Maps search, the outside temperature, five apps, what's playing and the Ignite key; your apps open at car start (one full screen, or two side by side). |
| 🔑 **Ignite key** | Up to 18 one-tap actions, from "close the sunshade" to "drive home". |

Ignite acts only when something changes (the car switching on, a set time arriving, someone
sitting down). If you change something by hand, it stays that way until the next change.

## The home-screen bar

A widget card on the car's home screen (it hides when another app is in front). Hold and drag
anywhere on it to move it.

- **The Ignite key**: tap it for your one-tap actions; hold it to open Ignite.
- **Search Google Maps** right on the bar, with Home, Work and recent places one tap away.
- **The outside temperature**, from the car.
- **Up to five apps**, and **+** to choose them.
- **Now playing**: while music plays, the cover, song, artist, progress and ⏮ ⏯ ⏭. Tap the
  song to open the app.

<p align="center">
  <img src="screens/ignite-key-list.webp" width="760" alt="The Ignite key's list of one-tap actions">
</p>

## On the instrument cluster

**Google Maps** in the cluster's navigation box (or full screen), like CarPlay: for every drive,
or only while a route runs.

<p align="center">
  <img src="screens/cluster-map.webp" width="760" alt="Google Maps in the cluster's navigation box (made-up map)">
</p>

> **Google Maps for the car:** Ignite's cluster map uses **Maps Car**, Google Maps for cars
> (Android Automotive) made to run on BYD head units with the
> [Google Maps Automotive patches](https://github.com/fangkampanat/google-maps-automotive-patches) by **fangkampanat**, built on
> Morphe and MicroG-RE. Follow that page to patch your own
> copy of Google Maps (Android Automotive) and install it on the car. Many thanks to
> fangkampanat and the Morphe and MicroG-RE developers: the map on the cluster wouldn't be
> possible without their work.

**The song you're playing** on the cluster's music card: name, artist and progress, for
YouTube Music and other apps the car doesn't show there itself.

<p align="center">
  <img src="screens/cluster-song.webp" width="760" alt="The song from YouTube Music on the cluster's music card">
</p>

<sub>Photos from a Sealion 7; the map in the first one is drawn in, so no real streets show.</sub>

## A look inside

**Maps:** the map on the cluster, the cluster view (Off, Small, Full), the route in Google Maps,
and the small box's edges.

<p align="center">
  <img src="screens/tab-maps.webp" width="760" alt="Maps tab">
</p>

**Trips:** every drive and charge, with kWh per 100 km and cost.

<p align="center">
  <img src="screens/tab-trips.webp" width="760" alt="Trips tab">
</p>

**Home Screen:** the music switches and the Ignite key's actions.

<p align="center">
  <img src="screens/tab-home-screen-ignite-key.webp" width="760" alt="Home Screen tab: Music and the Ignite key">
</p>

## Install and first setup

You need a BYD Sealion 7 (Android 11) with **wireless debugging (ADB, port 5555)** on in the
car's developer settings. For Google Maps on the cluster, install **Maps Car** with the
[Google Maps Automotive patches](https://github.com/fangkampanat/google-maps-automotive-patches) first (see above).

1. Download **Ignite-x.y.apk** from [Releases](../../releases/latest) and install it on the
   head unit (with an APK installer app, or `adb install Ignite-x.y.apk`).
2. Open **Ignite** and allow the **run in background** prompt.
3. On the **System** tab tap **Grant access**. The car asks **"Allow USB debugging?"**: tick
   **Always allow** and tap **Allow**. **Car connection**, **Background helper** and
   **Wireless debugging** turn green.
4. Set up the tabs you want. Climate and Seats work from the start with sensible defaults.
5. Pick **Ignite now** on the Ignite key to try the whole start-up, then switch the car off
   and on.

Each release lists its SHA-256, so you can check the download.

## Updates

The **Updates** card on the System tab shows when a newer version is out. Ignite looks a minute
after each car start and every few hours; **Check for updates** looks now. **Install x.y**
downloads it from this page, checks its SHA-256 and installs it: Ignite closes for a few
seconds and comes back with your settings.

## Privacy

- **Almost no internet:** the hotspot keep-alive (a tiny request to Google's standard
  connectivity check every 30 s while on your hotspot) and the update check. No accounts, ads,
  analytics or trackers.
- **Your hotspot password** stays in Ignite's private settings and goes only to the car's own
  Wi-Fi command. It is never logged.
- **No locations:** places you search go straight to Google Maps; trips hold only times, km,
  battery and kWh; logs hold no places, song names or passwords.
- **Wireless debugging stays on** because Ignite needs it; the switch on the System tab turns
  it off. Never allow a device you don't recognise when the car asks.
- Every release is built and signed by GitHub Actions.

## Thanks

- **jasoisjaso**, developer of [Nag Killer](https://github.com/jasoisjaso/byd-nag-killer):
  his app is what inspired Ignite, and Ignite's background helper, which keeps it running
  after the car stops it, brings it back after a restart and spots the car switching on,
  is based on his code, as are the car's debugging connection and split screen (used under
  the MIT licence; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)).
- **fangkampanat** for the [Google Maps Automotive patches](https://github.com/fangkampanat/google-maps-automotive-patches), which bring Google Maps
  for cars (Maps Car) to BYD head units: it's the map Ignite puts on the cluster.
- The **Morphe** and **MicroG-RE** developers, whose work
  those patches are built on.

These are separate projects, not part of Ignite and not made by its developer; see their
pages for how to install them and their licences.
