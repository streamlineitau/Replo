<img width="2560" height="1280" alt="Replo · GitHub banner 1280×640" src="https://github.com/user-attachments/assets/ff938d3a-fabb-4573-8835-2e2673796b17" />


<p align="center">
  <img src="images/banner.png" alt="Replo: record your mouse and keyboard, play it back with one key" width="100%">
</p>

# Replo

Replo records what you do with your mouse and keyboard on Windows and plays it back with one key: once, a set
number of times, for a set length of time, or until you stop it. It's free to use.

## Download

**[Download Replo.exe](https://github.com/streamlineitau/Replo/releases/latest/download/Replo.exe)** for
Windows 10 or 11 (64-bit). There's no installer: put `Replo.exe` anywhere and open it.

- Replo needs Microsoft's free [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0).
  If it isn't installed, Replo tells you and links to the download.
- Replo isn't code-signed yet, so Windows may show "Windows protected your PC" the first time. Click
  **More info**, then **Run anyway**.

## Using it

Replo is a small bar that floats over your screen. Drag it anywhere by any part of it.

| | |
|---|---|
| **F7** | Start / stop recording |
| **F8** | Start / stop playback |
| ● **Record** | Start / stop recording |
| **▾** next to Record | Choose what to record: Keyboard, Mouse click, Delay, Mouse move |
| ▶ **Play** | Start / stop playback |
| Shield | Restart Replo as administrator, needed to record or play back in programs that run as administrator (and many games) |
| ☰ | The menu |

The menu:

- **File**: new, open and save recordings (`.rms` files). Recordings made with ReMouse open too, and you can drag a
  file onto the bar to open it.
- **Speed**: play back from 1/8x to 8x.
- **Repeat**: repeat a set number of times, for a length of time, or until stopped, with an optional pause
  between runs.
- **Hotkeys**: use other keys, or key combinations, instead of F7 and F8.
- **Always on top**: keep the bar above other programs, even when you click on them.
- **About**

Your current recording is kept automatically and is still there the next time you open Replo. Settings are stored in
`%APPDATA%\Replo`.

## Licence

Replo is free to use, but it is not open source. You may not copy, change or redistribute it. See
[LICENSE.md](LICENSE.md).

© 2026 Streamline Information Technology Pty Ltd.
