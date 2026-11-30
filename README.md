<p align="center">
  <img src="assets/logo.png" alt="ShizuDroid logo" width="160">
</p>

<h1 align="center">ShizuDroid</h1>

<p align="center">
  Gaming performance tweaks, a safe debloater, private DNS, a screen recorder and 15 system tools for Android.<br>
  Powered by Shizuku. No root needed. By MRK.
</p>

<p align="center">
  Free &bull; No ads &bull; No account &bull; No telemetry &bull; MIT License
</p>

---

## Contents

- [What it does](#what-it-does)
- [Download](#download)
- [Requirements](#requirements)
- [Shizuku setup](#shizuku-setup)
- [Boost tab](#boost-tab)
- [Games tab](#games-tab)
- [System tab](#system-tab)
- [Settings tab](#settings-tab)
- [Screen Recorder](#screen-recorder)
- [Floating Monitor and Game FPS](#floating-monitor-and-game-fps)
- [Smooth Guard](#smooth-guard)
- [Reboot behavior](#reboot-behavior)
- [Privacy](#privacy)
- [Safety](#safety)
- [Support the project](#support-the-project)
- [Credits and license](#credits-and-license)

---

## What it does

| Area | What you get |
|---|---|
| Boost | One-tap Low, Medium and High presets, live memory, temperature, CPU and swap gauges |
| Games | Pick your games, freeze apps you do not need, force stop apps, see top CPU users |
| System | 15 tools: screen recorder, CPU, Wi-Fi, network mapper, GPS, battery, floating monitor, FPS, widgets, benchmark, hardware tests, task manager, permissions and more |
| Settings | 17 gaming tweaks, device scan, quick actions, a Canta-style debloater, private DNS, restore |
| Support | Buy me a coffee button with an InstaPay QR |

---

## Download

Get the latest APK from the **Releases** page of this repository (the Releases link on the right side of the repo page). Each release lists the files below. You only need **one** of them.

| File | Who it is for |
|---|---|
| **ShizuDroid-arm64-v8a.apk** | **Recommended.** Almost every phone and tablet made in the last 8 years (64-bit ARM). If you are not sure, pick this one. |
| **ShizuDroid-armeabi-v7a.apk** | Older phones with a 32-bit ARM processor, or devices that run a 32-bit Android build. |
| **ShizuDroid-x86_64.apk** | 64-bit emulators (Android Studio, BlueStacks, LDPlayer and similar) and Chromebooks or tablets with an Intel or AMD processor. |
| **ShizuDroid-x86.apk** | Older 32-bit x86 emulators and devices. Rarely needed. |

**Not sure which one you have?** Install `arm64-v8a`. If Android says the app is not compatible with your device, try `armeabi-v7a`. All versions have the same features. Only the processor type is different.

**How to install**
1. Download the APK that matches your device.
2. Open it. If Android asks, allow your browser or file manager to install unknown apps.
3. Tap Install.
4. Set up Shizuku (see below) and open ShizuDroid.

You can install a newer version over the old one without losing your settings, as long as it comes from the same release source.

---

## Requirements

- Android 5.0 or newer.
- Shizuku for tweaks, debloating, freezing, force stop and the Shizuku-only details in the System tab.
- The System tab opens and works without Shizuku. Shizuku only adds detail and actions.
- Some features need a newer Android version. They are greyed out or hidden on devices that do not support them.

## Shizuku setup

1. Download and install Shizuku (v13.6.0): https://github.com/RikkaApps/Shizuku/releases/download/v13.6.0/shizuku-v13.6.0.r1086.2650830c-release.apk
2. Start Shizuku using wireless debugging or ADB.
3. Open ShizuDroid, tap the red Setup pill in the header (or open the menu and choose Shizuku setup), then tap Allow ShizuDroid.

When Shizuku is connected, the Setup pill turns into the Buy me a coffee pill.

---

## Boost tab

The home screen of the app.

- **Boost Now** applies your selected tweaks and clears background apps in one tap.
- **Low, Medium and High presets** switch a ready-made set of tweaks on and apply them.
  - **Low:** faster animations, Do Not Disturb, hidden pop-up notifications.
  - **Medium:** Low plus high refresh rate, Game Mode, Battery Saver off, adaptive power saver off, stable ping mode, Wi-Fi low latency and faster touch.
  - **High:** Medium plus steady clock speeds, background throttle, Adaptive Battery off, steady brightness, freeze cached apps, keep background processes and window blurs off. High also fully precompiles your chosen games so they start faster. The first run is slow, later runs skip games that are already compiled.
- **Live gauges** for memory, battery temperature, CPU load and swap, each with a short history.
- **Games and frozen apps** card shows your pinned games and suspended apps at a glance.
- **Top CPU use** lists the installed apps using the most CPU right now.

## Games tab

- Add or remove games. Game Mode is applied to the apps you pick when the Game Mode tweak is on.
- Freeze an app to suspend it until you unfreeze it. Frozen apps stop using CPU and notifications.
- Force stop an app from its sheet. Games are allowed. The keyboard, launcher and Shizuku are protected and cannot be stopped.
- See live CPU use per app.

---

## System tab

Fifteen tools in one grid. Tap a tool to open it, tap the back button to return.

| Tool | What it shows or does |
|---|---|
| **Screen Recorder** | 60 to 120 fps game recording, see [Screen Recorder](#screen-recorder) |
| **CPU Analysis** | SoC, hardware, ABIs, cores, clocks, governor and load |
| **Root Check** | Looks for su and Magisk and shows the Shizuku mode. Never runs su automatically |
| **Wi-Fi Scanner** | Connection details, signal, link speed, channel congestion bars and up to 40 nearby networks with security type |
| **Network Mapper** | Finds devices on your own subnet (up to 254 hosts), shows IP, MAC when Android allows it, tags this phone and the gateway, and probes common ports and hostnames per device |
| **GPS Tools** | Latitude, longitude, altitude, speed, accuracy, bearing, fix age and a satellite list. Copy coordinates button. Nothing is stored or sent |
| **USB Check** | Connected devices and connection state |
| **Battery Monitor** | Level, temperature, power in watts and health |
| **Floating Monitor** | A draggable overlay with CPU, RAM, battery temperature and FPS |
| **Game FPS** | Frame rate of a running game, min, average, max and 1% low |
| **Widgets** | Battery and system info home-screen widgets with theme and transparency options |
| **Benchmark Labs** | Single-thread, multi-thread, memory and storage scores, compared with your previous run |
| **Hardware Tests** | Display colours and dead pixels, multi-touch pad, vibration, speaker tones, flashlight, sensors with live values, hardware buttons |
| **Task Manager** | Processes sorted by RAM or CPU |
| **Permissions** | What each app can access, grouped by permission, with revoke for non-system apps and a way to restore |

Everything degrades gracefully. When Android blocks a file or command, the tool shows "Not available" instead of crashing.

---

## Settings tab

### Device scan
Checks which tweaks your phone supports. Unsupported tweaks are greyed out. If you apply tweaks before scanning, the app scans first. After a tweak is applied it is read back, and a tweak your phone ignores is undone and switched off.

### Tweaks
Switch a tweak on to apply it right away. Switch it off to undo it.

| Tweak | Effect | Notes |
|---|---|---|
| Game Mode: performance | May improve frame rate | Android 12+, supported devices and games only |
| High refresh rate | Smoother if the game supports it | More heat and battery use |
| Do Not Disturb | Fewer interruptions while playing | |
| Stable ping mode | Stops background scans and idle mobile data on Wi-Fi | Network switching may be slower |
| Faster animations (0.5x) | Quicker menus | Does not change in-game frame rate |
| Turn off window blurs | Less GPU work in system menus | Android 12+ |
| Hide pop-up notifications | Banners no longer cover the game | |
| Steady clock speeds | Fixed performance mode | Device dependent, more heat, turn off after playing |
| Background throttle | Limits installed apps in the background | Messages may arrive late |
| Wi-Fi low latency | Asks Wi-Fi to prioritise speed over power saving | Lower ping in online games |
| Battery Saver off | Stops Battery Saver from slowing the CPU and frame rate | |
| Adaptive power saver off | Stops automatic power saving from limiting performance | |
| Adaptive Battery off | Stops apps being slowed by battery learning | Uses a bit more battery |
| Steady brightness | Turns off auto brightness so the screen does not dim mid-game | |
| Faster touch response | Shorter long-press delay for quicker taps and holds | |
| Freeze cached apps | Pauses apps you are not using | Helps low-end devices, Android 11+ |
| Keep background processes | Stops Android killing helper processes, fewer stutters | Android 12+ |

### Quick actions
- **Freeze heavy:** force-stops installed apps using 5% CPU or more.
- **Kill background:** clears background apps.
- **Trim memory:** asks running apps to release memory.
- **Clear caches:** clears temporary app caches.
- **Restart phone:** restarts the device. Shizuku must be started again afterwards.

### Restore settings
Puts back original values. Choose tweaks, frozen apps, disabled bloatware, DNS or game modes, or restore everything at once.

### Restore after reboot
On: restore original values after a reboot. Off: reapply your selected tweaks.

### Debloater
Finds preinstalled bloatware on any phone, in the style of Canta. Every system app is listed with a safety level.

| Level | Meaning |
|---|---|
| Recommended | Safe to remove |
| Advanced | Removes a feature. You are asked to confirm |
| Expert | Unknown vendor app that may matter. Extra warning before disabling |
| Unsafe | Core system apps. Shown but locked, never touched |

Apps are disabled, not uninstalled. Switch them back on from the Off tab, or use Restore. The list is built in and nothing is downloaded.

### Private DNS
- Presets: AdGuard (blocks ads and trackers), Cloudflare (fast and private), Google (reliable and fast), Quad9 (blocks malicious domains).
- Custom DNS: enter an IP like `1.1.1.1` on any Android 5+, or a hostname on Android 9+ with Shizuku.
- On older versions ShizuDroid uses a small local VPN that captures only DNS lookups and forwards them to the server you chose. All other traffic stays outside the VPN. Nothing is logged or stored.
- Restore original puts your DNS back.

---

## Screen Recorder

Found in the System tab. Records your screen to an MP4 saved in your gallery.

- **Frame rate:** 60, 90 or 120 fps.
- **Resolution:** native, 1080p, 720p or 480p, keeping your screen shape.
- **Bitrate:** 6, 12, 20, 32 or 50 Mbps.
- **Orientation:** auto, landscape or portrait.
- **Sound:** in-game sound (Android 10+), microphone, both or neither.
- The screen shows what you will really get, and warns when your video encoder limits the size or frame rate, or when the frame rate does not divide your screen refresh rate evenly.
- For the least lag use 720p, 60 fps and 12 Mbps.

**Floating record button**
- Start and stop from a draggable overlay button, or stop from the notification.
- **Keep record button out of video:** hides and locks the button while recording.
- **Button while recording:** Normal, Dead button (ignores taps and cannot move) or Pass-through (the game gets the touches).
- **Locked button visibility:** invisible, 15% or 40%.
- Tap the button's spot 3 times quickly to use it for 10 seconds.
- **Show floating monitor in video:** optionally keep the performance overlay in your clip.

## Floating Monitor and Game FPS

- The monitor shows CPU, RAM, battery temperature and FPS in a small overlay you can drag. Each value can be hidden, and the update interval is 1 or 2 seconds. Its position is remembered.
- CPU load on many devices needs Shizuku. It shows n/a otherwise.
- Game FPS with Shizuku reads the game's frames from the system compositor and shows min, average, max and 1% low. Without Shizuku it shows the display rate instead, and labels it as such.

## Smooth Guard

Active with the High preset only. It never reads, injects into or changes the game.

1. **Memory guard:** clears background apps when the game is first seen or RAM is low, at most once a minute.
2. **Heat forecast:** looks at temperature and its trend over the last minute and projects 3 minutes ahead.
3. **Session learning:** after at least a minute of play, a stuttery or hot session lowers the game's render scale one step for the next launch. A smooth, cool session raises it again. It never changes mid-game. Needs Android 13+, and the game must honour it.

---

## Reboot behavior

Tweak values are restored or reapplied after a reboot, once Shizuku runs again. Disabled bloatware, frozen apps and Private DNS stay as you set them until you restore them. Open the app after restarting Shizuku.

## Privacy

No account, no ads, no telemetry. ShizuDroid works on your device only. The only network traffic is DNS lookups, sent to the DNS server you choose, when you turn DNS on. The Wi-Fi scanner, network mapper and GPS tools store nothing and send nothing. The network mapper only scans your own subnet.

## Safety

Use at your own risk. Tap Restore (3-dot menu, Settings or Debloat) before uninstalling ShizuDroid or clearing its data. Force stop, kill and cache trimming are one-time actions and cannot be undone. Gains are not guaranteed and depend on your device and the game.

---

## Support the project

ShizuDroid is free. If it helps your games run smoother, tap the **Buy me a coffee** pill in the header and scan the InstaPay QR with GCash, Maya or any bank app that supports QR Ph. You can also save the QR to your gallery. Pick 1, 3 or 5 cups for a suggested amount, or send any amount you like. Thank you.

Questions, bugs or feedback: gelladomrk@gmail.com. Please include your phone model and Android version. If the app crashes, open the menu, choose Last crash log, copy it and include it in your message.

## Credits and license

Made by MRK. Not affiliated with Shizuku, Google or any game publisher. Uses the Shizuku API (Apache License 2.0). Released under the MIT License, see [LICENSE](LICENSE).
