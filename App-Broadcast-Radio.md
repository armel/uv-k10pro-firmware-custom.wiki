> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k10pro-firmware-custom/wiki/App-Broadcast-Radio/).

# FM/AM Radio

This page documents the `FM/AM Radio` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!NOTE]
> On the UV-K10 Pro, `UP` / `DOWN` are the `LEFT` / `RIGHT` keys.

`FM/AM Radio` receives broadcast FM and broadcast AM (long, medium, and short wave) in one app. It was written by Johan F4WAT.

![FM/AM Radio on the medium-wave band](images/broadcastradio.png)

> [!IMPORTANT]
> AM needs an `Si4732` receiver, which is not fitted to a standard radio. Without it, FM works on the `BK1080` chip and the AM page shows `SI4732 ABSENT`.

If you only want FM, the [Broadcast FM](./FM-broadcast-radio-receiver) app is enough. Both apps answer the `FM RADIO` action. If both are installed, the one with the lowest number in the launcher opens.

## Controls

`F`, then `BAND`, switches between the FM and AM pages.

| Key | FM page | AM page |
| --- | --- | --- |
| `0` to `9` | frequency in MHz, or memory number | frequency in kHz, or memory number |
| `UP` / `DOWN` | tune, or change memory | same |
| `*` | scan to the next station | same |
| `F`, then `*` | scan the band and fill the 48 memories | same |
| `M` | save the frequency, or delete the memory | same; also confirms a typed frequency |
| `BAND` | FM band | `LW`, `MW`, or `SW` |
| `V/M` | frequency or memory mode | same |
| `A/B` | choose `BK1080` or `Si4732` | step: 1, 5, 9, or 10 kHz |
| `EXIT` | cancel the entry, then quit | same |

> [!CAUTION]
> The automatic scan replaces the 48 memories of the current page.

The app keeps 48 FM and 48 AM memories of its own, separate from those of the Broadcast FM app. It reopens on the last page and frequency.

With the `Si4732`, the FM page also shows RDS: the station name and its text. For USB, LSB, and CW, use the [HF](./App-HF) app.

## Related pages

* [Broadcast FM](./FM-broadcast-radio-receiver)
* [HF](./App-HF)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
