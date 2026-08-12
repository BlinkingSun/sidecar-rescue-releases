# Sidecar Rescue

Sidecar Rescue fixes an iPad that refuses to reconnect as a Sidecar display, by restarting the stuck Sidecar process on the iPad — no iPad reboot.

**[Download the latest release](../../releases/latest)** — a signed, notarized macOS disk image.

![Main window](img/app-main.png)

## Install

1. Download `SidecarRescue-<version>.dmg` from [Releases](../../releases/latest).
2. Open the disk image and drag **Sidecar Rescue** to Applications.
3. Launch it. The disk image is signed with a Developer ID and notarized by Apple, so it opens without security warnings.

## Use

1. Connect the iPad to the Mac with a USB cable.
2. Open Sidecar Rescue. When the iPad will not reconnect as a display, it shows **Fix Connection** — click it.
3. When prompted, retry Screen Mirroring from Control Center (or System Settings → Displays).

When Sidecar is already working, the app shows a green "connected" screen with no Fix button — there is nothing to repair. The Fix button appears only when there is a stuck process to clear.

## Requirements

| Requirement | Detail |
|-------------|--------|
| USB | iPad connected by a data-capable cable. Works with no extra software. |
| Developer Mode | Settings → Privacy & Security → Developer Mode on the iPad (enabling it requires a one-time restart). |
| macOS | macOS 14 or later, Apple Silicon. |
| Wi-Fi (optional) | Reconnecting over Wi-Fi instead of USB uses Apple's command-line device tools, which ship with Xcode. USB needs none. |

## What it does

Sidecar sessions on the iPad are brokered by a long-lived process (`SidecarRelay`), with the display responder launched per session. When the iPad refuses to reconnect, that stack is in a stale or hung state. Sidecar Rescue inspects it over USB and restarts the stuck part: if the display responder is present it cycles just that; if it is absent it resets the stale broker. iOS relaunches what it needs on the next connection attempt.

The app never touches a working display: while a Sidecar session is live, the repair actions are hidden, and the built-in USB repair only runs while the display is disconnected.

## Notes

- This repository hosts the releases only. If your iPad connects and then drops after a short time, that is a transport problem (Wi-Fi or a network filter), not the reconnect fault this app repairs — a USB connection is the reliable path.

## License

MIT
