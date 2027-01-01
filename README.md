# YPOverlay

**English** · [Українська](README.uk.md)

Free overlays for iRacing: 24 of them, from standings and fuel to shift lights and stream alerts. Every function is open to everybody: no paid version, no account.

**[⬇ Download the latest version](https://github.com/epaschenko/YPOverlay-releases/releases/latest)**

[YouTube](https://www.youtube.com/@KerbMode) · [Twitch](https://www.twitch.tv/kerbmode) · [Discord](https://discord.gg/4dgAR8AYNg)

![Standings, Relative and Head 2 Head](images/race.png)

*All pictures here come from the demo race built into the app: the drivers are made up.*

## How it works

YPOverlay is a Windows app that lives in the tray. It reads the telemetry iRacing itself publishes on your PC and draws transparent windows over the game. Clicks go through them and they never take the focus from the sim.

1. **Start** `YPOverlay.exe`. The settings window opens and a YP icon appears in the tray.
2. **Choose overlays** in the list on the left. Each has its own page: columns, colours, size, opacity, refresh rate, when to show it.
3. **Arrange them.** F6 switches in turn: hide → arrange → show. While arranging, drag an overlay with the mouse, scale it with the wheel, nudge it with the arrow keys.
4. **Drive.** Overlays appear by themselves in the situations and session types you ticked.

You can set everything up without iRacing: tray → **Demo race (preview)**.

Ten overlays are on from the start; the rest wait for a tick. **OBS** in the lists below means that the overlay also has a page for your stream.

## The overlays

### The race around you

| Overlay | What it shows |
|---|---|
| **Standings** · OBS | The field by class: positions, gaps, last and best laps, pit status, licence, iRating with the expected change, places won and lost; optionally car make, country, tyres, top speed and flags |
| **Relative** · OBS | The cars around you on the track with gaps in seconds; cars a lap ahead or behind are coloured |
| **Head 2 Head** · OBS | You against the car ahead and the car behind in your class, sector by sector: green is won, red is lost |
| **Track map** · OBS | The track, learned from your own lap, with all cars, corner numbers, the pit lane and where you would come out after a stop |
| **Flat map** · OBS | The same lap as a straight line |
| **Spotter** | Bars for a car beside you, a warning about an incident or a yellow flag ahead |
| **Traffic indicator** | A faster class coming from behind: who it is and how far away |

### Strategy

![Fuel calculator, pit helper, track map, weather and traffic](images/strategy.png)

| Overlay | What it shows |
|---|---|
| **Fuel calculator** · OBS | Usage per lap, laps and time left, how much to add to finish; can share the data with teammates |
| **Fuel economy** | Where to lift off to meet a fuel target, and whether you are meeting it |
| **Pit helper** | Speed against the limit, distance to your box, the stop timer, the service ordered |
| **Weather** · OBS | Wind relative to the car, temperatures and their trend, rain, how wet the track is, rubber |

### Driving

![Pedal graph, inputs, shift lights, delta, balance, G-G, wheel slip and FFB](images/driving.png)

| Overlay | What it shows |
|---|---|
| **Inputs** · OBS | Pedals, gear, speed, RPM, wheel, ABS; the wheel can be your own picture |
| **Inputs graph** | Pedal history, speed in every corner and, if you turn it on, your iRacing best lap drawn underneath |
| **Delta bar** · OBS | The difference to your session best, personal best, optimal or last lap, with the predicted lap time |
| **Shift lights** · OBS | A strip of RPM lights; with the car data downloaded from its settings page, the LEDs, colours and RPM of your own car. Can also drive the LEDs of an Asetek wheel through RaceHub |
| **Balance** | Understeer and oversteer in degrees of steering |
| **G-G diagram** | The friction circle of your car and how much of the grip you use |
| **Wheel slip** | Wheelspin, locking and ABS, lap by lap |
| **FFB Max Force** | The force feedback strength that suits this car and track, from your own laps |

### Stream and extras

![Alerts, Twitch chat and heart rate](images/stream.png)

| Overlay | What it shows |
|---|---|
| **Alerts** · OBS only | Cards that pop up one at a time: overtakes, best laps, incidents, flags, pit stops, the result. Each event has its own switch |
| **Garage cover** · OBS only | Hides your setup from viewers while the garage is open |
| **Twitch chat** · OBS | The chat of a channel, read without signing in |
| **Heart rate** · OBS | Your pulse from a Bluetooth chest strap (Polar H9 / H10 and alike) |
| **Debug info** | Numbers that help to find the cause of stutter |

There is also **Race control**, a window of its own: a live list of cars and a log of incidents from which you can jump to the replay (when you are out of the car).

## Make it yours

![One table in eight of the 26 styles](images/styles.jpg)

- **26 styles and 24 colour themes**: from plain and compact to carbon, neon and the look of iRacing's own windows. Every colour can be changed.
- **Profiles** for practice, qualifying and race, switched by hand or by the session type.
- **Columns** of the tables, and the values in their headers and footers: pick them and drag them into your order.
- **A hotkey for every overlay**: a key or a button of the wheel, button box or gamepad.
- English and Ukrainian interface, km/h or mph.

## Overlays in OBS

1. Settings → **General** → **Streaming (OBS)** → **Enable the server**.
2. Open an overlay in the **Stream overlays** block, turn it on and copy its URL (`http://localhost:8186/overlay/…`).
3. In OBS: Sources → + → **Browser**, paste the URL and set the size shown on that page.

These are separate copies with their own columns and a transparent background: viewers can see something different from what you see.

## Install

**You need:** Windows 10 / 11 x64, the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) (x64; the installer tells you if it is missing) and iRacing in **windowed or borderless** mode: overlays cannot be seen over exclusive full screen.

1. Open the [latest release](https://github.com/epaschenko/YPOverlay-releases/releases/latest).
2. Download `YPOverlay_Setup_<version>.exe` and run it. It needs no administrator rights.
3. Or take `YPOverlay_<version>.zip`, unpack it anywhere and run `YPOverlay.exe`.

The files have no code-signing certificate, so Windows SmartScreen may say "Unknown publisher": **More info** → **Run anyway**.

**To update**, close YPOverlay and run the installer of the new version. Your settings stay: they live in `%AppData%\YPOverlay`, apart from the program.

## Good to know

- **Some cars are missing?** Raise **Max Cars** in iRacing's graphics options: the sim may send data only for that many cars.
- **The track map is empty?** Drive one full lap: the app learns the track from it and remembers it.
- **Your data** stays on your PC. The app goes online only for what you use: Twitch chat and the shift-light data. Team fuel sharing is on by default, but only in your local network: in a team session it sends your name, lap times and fuel to teammates' YPOverlay there. You can turn it off in General.
- **A question, a bug, an idea?** Write in [Discord](https://discord.gg/4dgAR8AYNg).

---

This repository holds only the builds: the "Source code" archives of a release contain nothing but this page. YPOverlay is not affiliated with iRacing. Car makes and logos belong to their owners.
