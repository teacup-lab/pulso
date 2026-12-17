<p align="center">
  <img src="docs/icon.png" width="128" alt="Pulso icon">
</p>

<h1 align="center">Pulso</h1>

<p align="center">A tiny menu bar monitor for Apple Silicon Macs: CPU temperature, CPU and RAM usage, and a colored battery icon.<br>
Plus two handy extras: a work timer, and quit apps when you click the red X.</p>

<p align="center">
  <a href="https://pulsoapp.pages.dev">Website</a> · <a href="../../releases/latest">Download</a> · <a href="https://ko-fi.com/vitorsb">Buy me a coffee ☕</a>
</p>

<p align="center">
  <img src="docs/panel.png" width="320" alt="Pulso panel">
</p>

## Features

- **Menu bar readout:** CPU temperature, CPU usage and RAM usage in small labeled blocks, plus a battery icon that shows the percentage and changes color (green above 50%, yellow from 21% to 50%, red at 20% and below).
- **Panel:** temperature cards for the CPU and battery, usage bars, memory pressure (Normal, Warning, Critical), free disk space for your Mac's drive and any external drives (red when a disk is more than 95% full), battery state, cycle count and health, and system uptime.
- **Work timer:** a **WORK** block in the menu bar with your time for the day. Start, pause and finish your day from the panel. It works like a clock, so it keeps counting with the screen locked or the Mac asleep, until you stop it. It turns green when you reach your daily goal (4 h by default), and the panel shows your last 7 days.
- **Timesheet:** every day you worked, with its start and stop times, right inside the panel. Your hours stay on your Mac. Don't need the timer? Turn it off in Settings.
- **Game Mode timer:** when macOS turns on Game Mode (the rocket in the menu bar), an orange **GAME** block shows how long you've been playing. It turns red with a ⚠️ when the CPU reaches 85 °C or 90% usage. The panel shows the timer and, after you quit the game, how long your last session lasted.
- **Quit apps with the red X:** when you close an app's last window, Pulso quits the app, like on Windows. Finder is never quit, and an app that is asking "Save changes?" stays open. It also works with apps that draw their own window buttons, like Steam. This option is off by default, lives in Settings (the gear) and needs Accessibility permission.
- **Choose what you see:** the gear in the panel opens Settings, with a switch for each item in the menu bar (Game Mode timer, CPU temperature, CPU usage, RAM usage, battery, work timer) and each panel section. Your choices are remembered.
- **Smooth opening:** the menu bar panel fades in and drops down slightly, like other Mac menus.
- **Resizable panel window:** drag the bottom edge to make it shorter and scroll the rest with the trackpad.
- **Open at login.**

Pulso doesn't record your screen, doesn't touch your audio, and doesn't connect to the internet.

## Requirements

- A Mac with Apple Silicon (M1 or later). The temperature sensors it reads only exist on Apple Silicon.
- macOS 13 Ventura or later.

## Install

1. Download `Pulso.dmg` from the [latest release](../../releases/latest) and open it.
2. Drag Pulso to the Applications folder.
3. Pulso isn't signed with a paid Apple Developer ID, so macOS blocks it the first time. Open it once, click **Done**, then go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to Pulso. The installer window shows these steps too.

To use **Quit apps with the red X**, open Settings (the gear in the panel), turn it on, click **Grant Accessibility access…** and turn Pulso on in the list.



## Support

Pulso is free. If it makes your day a little easier, you can [buy me a coffee on Ko-fi](https://ko-fi.com/vitorsb) ☕

## Feedback

Found a bug or have an idea? [Open an issue](../../issues).

## License

Copyright © 2026 Teacup Lab. All rights reserved.

Pulso is free to download and use. The source code is not public. See [LICENSE](LICENSE).
