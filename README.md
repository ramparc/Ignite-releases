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
search, your apps, what's playing and one-tap car actions. One tap on the Ignite key turns all
of it off and hands the car back to its own settings; another tap brings it all back.

<p align="center">
  <img src="screens/home-screen-bar.webp" width="760" alt="The home-screen bar">
</p>

This page holds the signed app builds (**[download the latest](../../releases/latest)**); the
car's Update button checks here. The source code is private.

> Not affiliated with, endorsed by, or supported by BYD. Use at your own risk, and set it up
> while parked. Made and tested on a right-hand-drive Sealion 7 Dynamic (India).

## Contents

- [New in 2.7.0](#new-in-270)
- [What it does](#what-it-does)
- [The home-screen bar](#the-home-screen-bar)
- [The Ignite key: tap and hold](#the-ignite-key-tap-and-hold)
- [On the instrument cluster](#on-the-instrument-cluster)
- [On the head-up display](#on-the-head-up-display)
- [Service mode](#service-mode)
- [The tabs](#the-tabs): [Sunshade](#sunshade) · [Climate](#climate) · [Seats](#seats) ·
  [Maps](#maps) · [Trips](#trips) · [Hotspot](#hotspot) · [Home Screen](#home-screen) ·
  [System](#system)
- [Install and first setup](#install-and-first-setup)
- [Something not working?](#something-not-working)
- [Updates](#updates)
- [Privacy](#privacy)
- [Thanks](#thanks)

## New in 2.7.0

- **Dual stays the way you chose.** Setting the temperature makes the car switch Dual on by
  itself, so Ignite now sets Dual last and checks that it stays. With **Keep**, a choice made on
  the car's own A/C screen stays as it is.
- **A temperature that's already right isn't sent again,** so the car has nothing to react to.
- **The home-screen bar hides over BYD's car settings** (the car button at the bottom), which
  doesn't tell Android it has opened.

### Added in 2.6

- **Car Tweaks** (System tab): **Speed-limit change tone off** and **Over-limit warning off**
  (the car turns them back on at every start; Ignite switches them off again), and **DRL off in
  P**: the daytime running lights go off 2 s after you shift to P and come back on the moment
  you leave P.
- **Google Maps on the head-up display:** on cars with a HUD, the next turn, the distance to it
  and the road while a route runs, and the distance to the destination until the first turn.
- **Actions in your order:** tap them on the Home Screen tab in the order you want; each gets
  a number. New actions: **Split Screen** (your two apps side by side) and **DRL off in P**.
- **One app and Split screen** are separate choices at car start, so switching keeps both;
  **Off** clears them.
- **What Ignite does on this car now** (System tab): every function with ON, OFF or N/A at a
  glance, and the same list in every log report.
- **Service mode** (System tab): for a service visit, your chosen apps and Ignite disappear from
  the car's screens; tap Auto-rotate 6 times to bring them back. See [Service mode](#service-mode).
- **Steadier screens:** the song card stays after a car restart, Google Maps goes on only when
  the navigation view is open, and the home-screen bar hides the moment another app opens. The
  sunshade's handle is thicker and easier to grab.

Every change is in the [release notes](../../releases).

## What it does

| | |
|---|---|
| ☀️ **Sunshade** | Open between your times (to the amount you choose), closed the rest of the time. |
| ❄️ **Climate** | A Day and an Evening setting: A/C on or off, temperature, fan speed and Dual. |
| 💺 **Seats** | Driver and co-driver seat ventilation by time of day; co-driver only when someone sits there. |
| 🗺️ **Maps** | Google Maps' own map on the instrument cluster, in the small box or full screen, the way CarPlay does it, and shared with CarPlay and BYD maps: the cluster follows the app on screen. |
| 🧭 **Head-up display** | On cars with a HUD: Google Maps' next turn, the distance to it and the road, the way CarPlay does it. |
| 🎵 **Music** | What's playing (YouTube Music or any music app) on the home-screen bar with play and skip buttons, and on the cluster's music card. |
| 📈 **Trips** | Every drive and charge logged by itself: kWh per 100 km, cost in your own currency (45 to pick from), in km or miles (or as the car shows), AC or DC, and what a fuel car would have cost (km/l, L/100 km or mpg). |
| 📶 **Hotspot** | Keeps the car on your phone's hotspot: joins at every start, rejoins fast after a drop. |
| 🏠 **Home screen** | A bar with the Ignite key, Google Maps search, the outside temperature, five apps, what's playing and Actions, in the size and see-through you pick; your apps open at car start (one full screen, or two side by side). |
| 🔑 **Ignite key** | One tap turns everything Ignite does on or off, so the car's own settings take over; hold it to open Ignite. |
| ⚡ **Actions** | Up to 20 one-tap actions in your own order, from "close the sunshade" to "Split Screen" and "drive home". |
| 🛠️ **Car Tweaks** | Speed-limit change tone off, over-limit warning off, and the daytime running lights off while parked in P. |
| 🧰 **Service mode** | For a service visit: the apps you choose and Ignite disappear from the car's screens; Auto-rotate tapped 6 times brings them back. |
| 🩺 **Report a problem** | Ignite tests itself and the car, shows what looks wrong, and sends the logs to its developer with a report ID. |

Ignite acts only when something changes (the car switching on, a set time arriving, someone
sitting down). If you change something by hand, it stays that way until the next change.

## The home-screen bar

A widget card that floats on the car's home screen only (it hides when another app is in
front). Hold and drag anywhere on it to move it. Switch it on, and choose what's in it, on the
[Home Screen](#home-screen) tab.

- **The Ignite key** (Ignite's own icon, on the left): **tap it to turn Ignite on or off**;
  **hold it to open Ignite** (see [The Ignite key](#the-ignite-key-tap-and-hold)). A green dot
  means Ignite is on.
- **Actions** (the lightning bolt, on the right): your one-tap car controls.
- **Search Google Maps**: tap and type right on the bar. **Enter** shows Google's list of
  matches, **Go** navigates to the top one, and Home, Work and your recent places drop down
  for one tap. **×** or Back closes it.
- **The outside temperature**, from the car, in the search box.
- **Up to five apps** with their own icons, and **+** to choose them.
- **Now playing**: while music plays (YouTube Music or any other music app), the song, artist,
  cover and ⏮ ⏯ ⏭ show under the apps. Tap the song to open the app. The row folds away 3
  minutes after a pause.
- **Your size and look** (Home Screen tab): **Size** 70%, 80%, 90% or 100%, and
  **See-through** Off, 20%, 40% or 60%, so the wallpaper shows through the bar's card.

<p align="center">
  <img src="screens/home-screen-bar-looks.webp" width="760" alt="The bar at full size, and at 80% with 40% see-through over a wallpaper">
</p>

<p align="center">
  <img src="screens/home-screen-bar-music.webp" width="760" alt="The bar with Now playing: cover, song, artist and play controls">
</p>

<p align="center">
  <img src="screens/home-screen-bar-typing.webp" width="760" alt="Typing in the bar: Home, Work and recent places drop down">
</p>

**Actions.** Tap Actions for your one-tap actions, in the order you picked them on the Home
Screen tab (up to six in one column, more in two). **Split Screen** opens your two apps side by
side, and **DRL off in P** switches that Car Tweak on or off.

<p align="center">
  <img src="screens/home-screen-bar-actions.webp" width="760" alt="The bar with Actions open: close sunshade, A/C, Split Screen, DRL off in P, seat fan, drive home">
</p>

## The Ignite key: tap and hold

The key on the left of the home-screen bar is Ignite's own switch:

- **Tap: Ignite off.** Everything Ignite does stops and the car's own settings take over. Only
  the dimmed key stays on the bar, with a red dot.
- **Tap again: Ignite on.** The bar unfolds and everything you set in Ignite runs at once, as
  at car start.
- **Hold for about half a second: Ignite opens**, in under a second, even right after you've
  switched apps.

<p align="center">
  <img src="screens/ignite-key-tap-hold.webp" width="760" alt="The Ignite key: tap to turn Ignite off, tap again to turn it on, hold to open Ignite">
</p>

**Ignite off.** One tap on the Ignite key hands everything back to the car: Google Maps and
the song come off the cluster, the HUD clears, the daytime running lights come back on, nothing
changes at car start or on a timer (sunshade, climate, seats, chimes, apps), and the hotspot
keeper leaves Wi-Fi alone. The bar shrinks to the dimmed
key (grey, with a red dot); tap it again and the bar unfolds, and everything set in Ignite runs
as at car start: hotspot, sunshade, climate, seats, chimes, apps, and Google Maps on the
cluster. Ignite stays off, through car restarts, until you turn it back on. The same switch
is at the top of Ignite's screen and on Ignite's notification in the car's notification shade,
and at car start a short message reminds you that Ignite is off. The background helper and the debugging connection stay on,
so nothing needs setting up again.

<p align="center">
  <img src="screens/home-screen-bar-off.webp" width="760" alt="Ignite off: only the dimmed Ignite key shows">
</p>

**At car start** the three dots on the key light up one by one as Ignite works through its
steps (hotspot, sunshade, climate, seats, apps), then the key glows green for a few seconds.

<p align="center">
  <img src="screens/ignite-key-start.webp" width="760" alt="The Ignite key's dots during car start">
</p>

## On the instrument cluster

**Google Maps** in the cluster's navigation box (or full screen), like CarPlay: Ignite puts
it there for every drive or only while a route runs ([Maps](#maps) tab).

<p align="center">
  <img src="screens/cluster-map.webp" width="760" alt="Google Maps in the cluster's navigation box (made-up map)">
</p>

**The song you're playing** on the cluster's music card: name, artist and progress, for
YouTube Music and other apps the car doesn't show there itself ([Home Screen](#home-screen)
tab).

<p align="center">
  <img src="screens/cluster-song.webp" width="760" alt="The song from YouTube Music on the cluster's music card">
</p>

<sub>Photos from a Sealion 7; the map in the first one is drawn in, so no real streets show.</sub>

### Sharing the cluster with CarPlay and BYD maps

The cluster has three **map slots**: 1 for BYD's own maps, 2 for CarPlay, 3 for Android Auto.
Ignite picks one for Google Maps by itself:

- **Slot 1** on cars without BYD's own maps. On cars that have BYD maps, it keeps slot 1 for
  its own map even with no route, so Google Maps goes in **CarPlay's slot 2** there (while
  CarPlay isn't using it). Slot 3 stays black on the Sealion 7, so Ignite never uses it and the
  Maps tab doesn't show it.
- **Picking a slot yourself:** tap slot 1 or 2 on the Maps tab to always use it; tap it again
  for automatic.
- **One route at a time:** a CarPlay route takes the cluster, and Google Maps comes back by
  itself when CarPlay's route ends.
- **Two routes at once** (CarPlay and Google Maps): the cluster follows the app on the big
  screen. Bring CarPlay to the front and the cluster shows CarPlay's route; open Google Maps
  and it shows Google's again. The home screen or any other app in front changes nothing. On
  cars with a HUD, the head-up display follows too: CarPlay's turns while CarPlay is in front,
  Google's when Google Maps is.
- **No free slot:** Ignite waits and puts Google Maps on as soon as a slot frees up.
- **Route ended:** on cars with BYD maps, the car closes the cluster's map view when a route
  ends. Ignite opens it again at once, so Google Maps stays on the cluster between routes (or,
  with **Only while a route is running**, opens it at the next route). If you close the view
  yourself, it stays closed, and Ignite never opens the map into a closed view.
- **After a car start** the map is back as soon as the cluster and the car's debugging
  connection are ready (from about 10 s), if the navigation view was open.

The [Maps](#maps) tab shows each slot as **Free** or **In use** (green for Google Maps, amber
for another app).

> **Known limit:** after Google Maps has had the cluster, BYD's CarPlay app sometimes needs
> **Start** tapped again in CarPlay before its route shows on the cluster. That happens inside
> the CarPlay app, not in Ignite.

## On the head-up display

On cars with a **head-up display (HUD)**, Ignite shows Google Maps' route on it while you
drive, the way BYD's CarPlay does:

- **The next turn**: its arrow, the distance to it (counting down as you drive) and the road.
- **At the start of a route**, before the first turn, the distance to the destination.
- **Ignite off** or **the route ends**: the HUD clears.
- **Two routes at once** (CarPlay and Google Maps): the HUD shows the route of the app in front
  on the big screen, the same as the cluster (with Google Maps on the cluster switched on).

Switch it on or off with **HUD navigation** on the [Maps](#maps) tab. Cars without a HUD show
it as **N/A** on the System tab. Road names go only to the HUD, never into Ignite's log.

## Service mode

For a service visit: the apps you choose, and Ignite itself, disappear from the car's screens,
and the car goes back to its own settings.

<p align="center">
  <img src="screens/service-mode-steps.webp" width="900" alt="Service mode in six steps: Start, the screen restarts, hidden; tap Auto-rotate 6 times, the screen restarts, back">
</p>

1. **System tab → Service mode → Choose apps:** tick the apps to hide. Only apps you installed
   are listed; the car's own apps always stay.

   <p align="center">
     <img src="screens/service-mode-card.webp" width="640" alt="The Service mode card at the bottom of the System tab">
   </p>

2. **Start Service mode → Start.** Ignite switches the apps off (they keep their data and
   settings), hides its own icon, the home-screen bar and its notification, takes Google Maps
   off the cluster and hands everything back to the car. **The car's screen then restarts once**
   (about a minute), because BYD's app drawer only rereads its list of apps when the screen
   starts up. Service mode stays on through car restarts. The dialog says all this before you
   start:

   <p align="center">
     <img src="screens/service-mode-start.webp" width="640" alt="The Start Service mode dialog, with the way back highlighted">
   </p>

3. **To bring everything back:** open the car's swipe-down panel and **tap Auto-rotate 6 times,
   about half a second apart**. The car's screen does nothing with that button, so nobody
   notices. Ignite switches the apps back on, **the screen restarts once more**, and **"Ignite
   is on again"** pops up.

Good to know:

- **Take a photo of your app drawer first.** BYD's app drawer forgets where apps were (and
  folders made of them) while they're hidden, and adds them back at the end.
- **Shortcuts you pinned to BYD's home screen stay.** Remove them with Edit first if you want
  them gone.
- **Wireless debugging stays on**, so there's always a backup (see below).
- The apps are hidden from the screens, not removed: **Settings › Apps** still lists them.

### If the knock doesn't work

In a shell app on the car (such as atvTools), run this; it does exactly what the knock does
(apps back, then the screen restarts):

```
am start-foreground-service -n io.github.ramparc.ignite/.StartService --es action service_end
```

If even that does nothing, bring things back by hand, one line at a time, then restart the screen:

```
pm list packages -d
pm enable <each package listed that you hid>
pm enable io.github.ramparc.ignite/.MainActivity
svc power reboot
```

## The tabs

At the top of every tab: the **status** of the last car start (what Ignite set), and the
tabs. Most tabs have an **Apply** button that applies just that tab right now.

### Sunshade

![Sunshade tab](screens/tab-sunshade.webp)

- **Open & Close Sunshade** — the schedule on or off.
- **Open from … to …** — when it's open (default 5:30 pm to 7 am); closed the rest of the time.
- **Open by** — how far it opens, from a little (10%) to fully open.
- **Sunshade now** — where it is now and the outside temperature. **Swipe the picture** left to
  open or right to close, and the real sunshade moves to where you let go; or use **Open, Stop,
  Close**.
- Applied when the car switches on, and when a set time arrives while you drive.

### Climate

![Climate tab](screens/tab-climate.webp)

- **Day** and **Evening**, each with its own times, **A/C On or Off**, temperature
  (**−/+**, 17–33 °C), **fan speed** (1–7, or **Keep** to leave the fan as the car has it) and
  **Dual** (On: driver and passenger temperatures apart, Off: one temperature, or **Keep** to
  leave it as you set it on the car's A/C screen).
  The one in use now is marked **NOW**.
- **Now** — what the car reports: outside temperature, A/C, set temperature and fan.
- Set at car start, and when Day or Evening begins while you drive.

### Seats

![Seats tab](screens/tab-seats.webp)

- **Driver** (right) and **Co-driver** (left), each with **two time slots** and **Off, Low or
  High** for each, for example High from 7 am to 5 pm and Low from 5 pm to 7 am. Off outside
  both slots.
- **Only when someone sits there** (co-driver) — uses the seat sensor: off while the seat is
  empty.
- The seat drawing shows the air flowing, gently for Low and stronger for High, and **Now**
  shows what the seat is doing.

### Maps

![Maps tab](screens/tab-maps-slots.webp)

- **Show Google Maps on the cluster** — every drive (switch off to leave the cluster to the
  car). **Only while a route is running** puts it on when Google Maps starts navigating and
  takes it off when the route ends or you arrive.
- **HUD navigation** — on cars with a head-up display: Google Maps' next turn, the distance to
  it and the road on the HUD while a route runs (at the start, the distance to the destination
  until the first turn). Cars without a HUD show it as N/A on the System tab.
- **Cluster view: Off, Small, Full** — the car's own Instrument Navigation Display setting
  (also on the steering-wheel buttons): the small box or the whole cluster.
- **Route in Google Maps** — time and distance left, and arrival time.
- **Open Google Maps** and **Show on cluster now**.
- **Small box on the cluster** — nudge the box edges until the map fills the box exactly.
  **What happened** lists every step with the cluster. **End the route** ends navigation and
  takes the map off the cluster.
- **Map slot on the cluster** — slots 1 BYD maps and 2 CarPlay, each **Free** or
  **In use** (green: Google Maps; amber: another app). Ignite picks the slot itself; see
  [Sharing the cluster](#sharing-the-cluster-with-carplay-and-byd-maps).

> **Google Maps for the car:** Ignite's cluster map uses **Maps Car**, Google Maps for cars
> (Android Automotive) made to run on BYD head units with the
> [Google Maps Automotive patches](https://github.com/fangkampanat/google-maps-automotive-patches) by **fangkampanat**, built on
> Morphe and MicroG-RE. Follow that page to patch your own
> copy of Google Maps (Android Automotive) and install it on the car. Many thanks to
> fangkampanat and the Morphe and MicroG-RE developers: the map on the cluster wouldn't be
> possible without their work.

### Trips

![Trips tab](screens/tab-trips.webp)

- **Battery now** — %, range, kWh left, odometer, and whether the car is parked, driving or
  charging.
- **Trips** — km this month, kWh per 100 km, money spent, and every drive (from car start to
  car off) with its distance, time, kWh and cost.
- **Charging** — kWh and cost this month, every charge with its % and kWh, and what a fuel
  car would have cost. Tap **AC** or **DC** on a charge to change it.
- **Your prices** — home (AC) and fast-charger (DC) price per kWh, fuel price and a fuel
  car's economy (km/l, L/100 km or mpg), your **currency** and **units**, and your **variant** (Dynamic 71.8 kWh · 7 kW, or Premium/Performance
  82.56 kWh · 11 kW). **Save prices**.
- Saved on the car as trips.csv and charges.csv; no places are recorded.

### Hotspot

![Hotspot tab](screens/tab-hotspot.webp)

- **Hotspot status** — connected or not, signal, how long, **drops today**, the average and
  last time to rejoin, and today's drops one by one; **Internet ok** when the phone's own data
  works. **Pause for 30 min** leaves Wi-Fi alone for a while.
- **Your hotspot** — the name and password, **saved and locked** so they can't be changed by
  accident. **Add new hotspot** searches for networks and replaces it.
- Ignite joins it at every car start and after every drop, and keeps an iPhone hotspot from
  dropping the car when it's idle.

### Home Screen

![Home Screen tab](screens/tab-home-screen.webp)

- **Apps at car start** — **Off**, **One app** or **Split screen**. Tap a half of the screen
  picture to choose its app, **Swap sides**, and set how long after car start they open
  (8 s by default). **One app** and **Split screen** are separate choices: One app can be any app
  (one of the pair or a third one), and switching between them keeps both. **Off** clears them all.
  Nothing opens if CarPlay or Android Auto is already on the screen.
- **Home-screen bar** — switch it on (**Allow it** if Android still needs to permit it),
  **Choose apps** (up to five), your **Home and Work addresses** for one-tap places, and
  **Move the bar back** to its first spot.

![Home Screen tab: Music and the actions](screens/tab-home-screen-ignite-key.webp)

- **Music** — **Now playing on the bar** and **Song on the cluster** (both on by default):
  the song, artist and progress on the cluster's music card, for apps the car doesn't show
  there itself. The car's own music (radio, USB, Bluetooth) and Amazon Music are left to
  the car. The line under each switch says what it's doing now. Covers on the cluster come only
  from the car's own music (Bluetooth, CarPlay, Amazon Music, radio): the cluster opens pictures
  only from its own storage, which apps can't reach.

- **Actions** — choose what Actions lists: open, half open or close the sunshade ·
  A/C on or off, cooler or warmer · fan slower or faster · driver or co-driver seat fan · end
  the route · map on the cluster · drive home or to work · join the phone hotspot · speed
  chimes off · DRL off in P on or off · Split Screen (opens the Split screen pair
  from the Apps card side by side) · open Ignite. Tap them in the order you want them: each gets a number, and that's their
  order in the list. Tap one again to take it out.

### System

![System tab](screens/tab-system.webp)

- **Car connection, Background helper, Wireless debugging, Hotspot keeper** — green when all
  is well.
- **Grant access** (right under Hotspot keeper) — needed once: lets Ignite start with the car,
  open apps in split screen, keep the car on your hotspot and put Google Maps on the cluster.
- **What Ignite does on this car now** — every function at a glance with ON, OFF or N/A (not
  offered by this car) and its settings in a few words. The log report carries the same list.
- **Car Tweaks** — three switches for things the car turns back on by itself:
  **Speed-limit change tone off** and **Over-limit warning off** (the car turns them back on at
  every start; Ignite switches them off again), and **DRL off in P** (the daytime running lights
  go off after 2 s in P and come back on the moment you leave P, the car moves or switches off;
  never off while the car can drive).
- **Updates** — shows when a newer version is out; **Install** puts it on the car.
- **Log** — the newest lines of Ignite's log, the hotspot log, or **Problems only**.
- **Service mode** — at the bottom: see [Service mode](#service-mode).

## Install and first setup

You need a BYD Sealion 7 (Android 11) with **wireless debugging (ADB, port 5555)** on in the
car's developer settings. For Google Maps on the cluster, install **Maps Car** with the
[Google Maps Automotive patches](https://github.com/fangkampanat/google-maps-automotive-patches) first (see [Maps](#maps)).

1. Download **Ignite-x.y.apk** from [Releases](../../releases/latest) and install it on the
   head unit (with an APK installer app, or `adb install Ignite-x.y.apk`).
2. Open **Ignite** and allow the **run in background** prompt.
3. On the **System** tab tap **Grant access**. The car asks **"Allow USB debugging?"**: tick
   **Always allow** and tap **Allow**. **Car connection**, **Background helper** and
   **Wireless debugging** turn green.
4. Set up the tabs you want. Climate and Seats work from the start with sensible defaults.
5. Tap the **Ignite key** off and on again to try the whole start-up, then switch the car off
   and on.

Each release lists its SHA-256, so you can check the download.

## Something not working?

Tap **Report a problem** (System tab, Log card, or add it to **Actions**). In a few seconds
Ignite checks itself and runs its tests: the cluster map at route ends and car starts, Small
and Full switching, the map slot, split screen, the Ignite key, the background helper, and the
car's units and region. It shows what looks wrong. Add a line about what happened if you like
and tap **Send**: it goes to the developer (see Privacy for what's left out) with a report ID
like `IG-7K2QXM`, along with the **What Ignite does on this car now** list; mention the ID if
you post about the problem. A copy is saved on the car in its Download folder. This helps most
with cars that differ from the one Ignite was made on: other countries, left-hand drive, miles
or °F, a HUD, or BYD's own maps installed.

<p align="center">
  <img src="screens/report-a-problem.webp" width="760" alt="Report a problem: testing, what it found, sent">
</p>

## Updates

The **Updates** card on the System tab (and a dot on the tab) shows when a newer version is
out. Ignite looks a minute after each car start and every few hours; **Check for updates**
looks now. **Install x.y** downloads it from this page, checks its SHA-256 and installs it over the car's own
debugging: Ignite closes for a few seconds and comes back with your settings.

## Privacy

- **Almost no internet:** the hotspot keep-alive (a tiny request to Google's standard
  connectivity check every 30 s while on your hotspot), the update check, and a log report
  when you send one. No accounts, ads, analytics or trackers.
- **Log reports only when you tap Send** (**Report a problem**): Ignite's
  logs, the built-in tests (cluster map, slots, split screen, Ignite key), your switches, the
  car's software version, its language and time-zone setting, its country (from the time zone
  and mobile network, never its position), its unit settings, the driving side, which apps
  are open, your currency and units, and which map apps are installed go to Ignite's developer
  as a text file in a private Discord channel (or by email through Formspree
  if that can't be reached). Nothing else identifies you or your car. Your hotspot name and password, network
  addresses, places, road names and the car's VIN are left out, and a copy stays on the car (Download
  folder).
- **Your hotspot password** stays in Ignite's private settings and goes only to the car's own
  Wi-Fi command. It is never logged.
- **No locations:** places you search go straight to Google Maps; trips hold only times, km,
  battery and kWh; logs hold no places, song names or passwords. Location permission is only how Android
  lets an app see Wi-Fi networks.
- **Wireless debugging stays on** because Ignite needs it; the switch on the System tab turns
  it off. Never allow a device you don't recognise when the car asks.
- **The background helper** is a small script Ignite puts on the car to keep itself running.
  Stop it with `touch /data/local/tmp/ignite_watchdog.disabled`.
- **Every release is built and signed by GitHub Actions**, and lists its SHA-256 so you can
  check the download.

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

[Hotspot Keeper](https://github.com/ramparc/Hotspot-Keeper) is built into Ignite (the
Hotspot tab); while the separate Hotspot Keeper app is installed, Ignite's keeper stays off
and the Hotspot tab offers to uninstall it.

**Credits:** the way to read the car's command numbers and to arrange apps in split screen on
BYD head units was first published by the open-source
[BYD Nag Killer](https://github.com/jasoisjaso/byd-nag-killer) app (MIT). Ignite's code is its
own.

**License:** MIT.
