> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k10pro-firmware-custom/wiki/App-GPS-Map/).

# GPS Map

This page documents the `GPSMap` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!NOTE]
> On the UV-K10 Pro, `UP` / `DOWN` are the `LEFT` / `RIGHT` keys.

`GPS Map` shows an offline map with roads, paths, railways, water, buildings, points of interest, and names. It can follow your position with the GNSS receiver. No network is needed once the map is on the radio.

![GPS Map showing streets and buildings](images/gpsmap.png)

## Prepare a map

The app does not contain a map. Create one with [UV Studio](https://armel.github.io/uvstudio/):

1. Start the radio normally and connect it.
1. Open the GPS map tool and choose the area and the zoom levels.
1. Generate the map and send it to the radio.

The map has its own `640 KiB` zone in external Flash, so it takes no room from your apps. A new map replaces the previous one. A map made in an old format is refused: generate it again.

## Controls

| Key | Action |
| --- | --- |
| `*` / `F`, then `*` | next or previous zoom level |
| `2`, `8`, `4`, `6` | move up, down, left, right |
| `1`, `3`, `7`, `9` | move diagonally |
| `5` | follow the GPS position; without a fix, return to the centre of the map |
| `A/B` | show or hide the buildings |
| `V/M` | detail: `C` everything, `R` without paths, `E` also without minor roads |
| `BAND` | names: `A` all, `V` towns and places, `R` roads, `-` none |
| `EXIT` | quit |

While the app follows your position, it recentres every second, marks your direction, and leaves a short trail. Moving the map by hand stops the following.

## Related pages

* [UV Studio](./UV-Studio)
* [GPS Info](./App-GPS-Info)
* [GeoNav](./App-GeoNav)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
