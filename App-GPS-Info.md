> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k10pro-firmware-custom/wiki/App-GPS-Info/).

# GPS Info

This page documents the `GPSInfo` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!NOTE]
> On the UV-K10 Pro, `UP` / `DOWN` are the `LEFT` / `RIGHT` keys.

`GPS Info` shows what the GNSS receiver of the radio knows: date, time, position, altitude, and the satellites it sees. Use it to follow a first fix or to find a place with enough open sky.

![GPS Info showing the satellites in the sky](images/gpsinfo.png)

Set `GPS` to `ON` in the menu first. You can also open the app with a key assigned to the `GPS INFO` action. Without a GNSS receiver, or with `GPS` off, the app shows `NO GNSS`.

## Pages

`M` or `*` goes to the next page.

| Page | Content |
| --- | --- |
| Position | local date and time, latitude, longitude, altitude, time zone, and satellites used / in view |
| Sky | a map of the sky, north up: squares are GPS or QZSS satellites, diamonds are BeiDou |
| GPS, BeiDou | one signal bar per satellite, one page per system in view |

On the sky and signal pages, a filled marker or bar is a satellite used in the fix. A hollow one is only in view. `UP` / `DOWN` select a satellite and show its number, direction, elevation, and signal level.

The status line shows `3D FIX`, `2D FIX`, `FIX`, `NO FIX`, or `NO DATA` when the receiver sends nothing.

`EXIT` first releases the selected satellite, then returns to the position page, then quits.

## Notes

* Local time follows the `GpsTZ` and `GpsDST` menus.
* The receiver of the UV-K10 Pro uses GPS, QZSS, and BeiDou. It does not receive GLONASS or Galileo.
* A first fix can take several minutes. Stay outdoors with a clear view of the sky. If all the signals drop at once, suspect interference.

## Related pages

* [GPS Map](./App-GPS-Map)
* [GeoNav](./App-GeoNav)
* [Menu](./Menu)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
