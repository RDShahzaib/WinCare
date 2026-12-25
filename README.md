# WinCare

A free Windows 10 and 11 care app. It shows what slows your PC down, fixes what it can and checks the result. Install it with `WinCare-Setup.exe`, or run the single `WinCare.exe` without installing. No command window.

## What it does

| Page | Use |
|---|---|
| Overview | Live CPU, memory, standby memory and disk, with a graph |
| Processes | What uses the CPU, and what each COM Surrogate is really doing |
| Health check | About 30 checks with a score, one-click fixes, and tools for internet, disk, memory, battery, large files, virus definitions, clock and crash history |
| Bottleneck | Measures CPU, graphics, memory and disk together, also while you play, and names the part that holds the PC back |
| Windows repair | DISM and SFC with fallbacks and a verified result |
| Cleanup | Temporary files, crash reports and update downloads. Advanced: browser, app and shader caches, Recycle Bin, old logs, dumps and Windows components |
| Quick fixes | Thumbnail cache, power plan, drive optimize, virus scan |
| Background | Optional service that clears low-priority standby memory |
| Activity log | Everything the app did, and why something failed |

## Install

1. Download [**WinCare-Setup.exe**](https://github.com/RDShahzaib/WinCare/releases/latest/download/WinCare-Setup.exe).
2. Open it and choose **Yes**. It needs administrator rights to repair Windows.

To use WinCare without installing, download [WinCare.exe](https://github.com/RDShahzaib/WinCare/releases/latest/download/WinCare.exe) instead. To remove an installed WinCare, use **Settings > Apps > Installed apps**. This also removes its background service.

The files are not code-signed, so SmartScreen may warn you. Needs .NET Framework 4.8, which is part of Windows 11 and of Windows 10 version 1903 or newer.

To try it without changing anything, use **About > Open demo**.

## Updates

WinCare looks for a new GitHub release when it starts and every 6 hours. You choose when to install. The download is checked against GitHub's SHA-256 first, and if the new version cannot start, the previous one comes back.

## Download count

The number at the top of the app is the total of all downloads that GitHub counted for the release files. Updates count too, so it is not the number of people. WinCare sends no data about its users.

## When a repair step fails

DISM is tried normally, then after a Windows Update reset, then with a Windows ISO. SFC runs up to 3 times. WinCare says "healthy" only when DISM and SFC both report no damage. Otherwise it tells you the next step.

## Questions and ideas

Use [Discussions](https://github.com/RDShahzaib/WinCare/discussions).

## License

[MIT](LICENSE), Copyright (c) 2026 Shahzaib Aqeel
