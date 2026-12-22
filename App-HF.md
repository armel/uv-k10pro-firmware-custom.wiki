> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k10pro-firmware-custom/wiki/App-HF/).

# HF

This page documents the `HF` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!NOTE]
> On the UV-K10 Pro, `UP` / `DOWN` are the `LEFT` / `RIGHT` keys.

`HF` is a continuous receiver from 150 kHz to 26.1 MHz, in AM, USB, LSB, and CW. It was written by Johan F4WAT.

![HF on a medium-wave broadcast station](images/hf.png)

> [!IMPORTANT]
> This app needs an `Si4732` receiver, which is not fitted to a standard radio.

`HF` only receives. To listen to broadcast stations with memories and an automatic scan, use [FM/AM Radio](./App-Broadcast-Radio) instead.

## Screen

* the mode, then the name of the band, such as `40m HAM`, `41m BC`, or `MW BC`
* the frequency in MHz. The digit changed by `UP` / `DOWN` is underlined
* the S-meter, then the signal level and the signal-to-noise ratio
* the settings: bandwidth (`BW`), soft mute (`SM`), automatic volume (`AVC`), and tuning step (`STEP`)

![HF in LSB on the 40 m amateur band](images/hf-ssb.png)

## Controls

| Key | Action |
| --- | --- |
| `UP` / `DOWN` | tune by one step; hold to repeat |
| `*` | type a frequency in kHz, then press `*` again to confirm or `EXIT` to cancel |
| `0` | change the mode: AM, USB, LSB, CW |
| `F` | change the tuning step |
| `BAND` | change the bandwidth |
| blue side key | soft mute: off, 10 dB, or 20 dB |
| `A/B` | automatic volume on or off, in USB, LSB, and CW |
| `M` | show the list of keys |
| `EXIT` or `PTT` | quit |

The mode, frequency, and settings are saved.

> [!NOTE]
> When you go from AM to USB, the app loads a program into the Si4732 and shows `SSB INIT`. Wait for the frequency to come back before you press another key.

## Settings

| Setting | AM | USB / LSB | CW |
| --- | --- | --- | --- |
| Step | 1, 5, 10, 25, 50, or 100 kHz | 10, 50, 100, or 500 Hz, 1 or 5 kHz | same as USB / LSB |
| Bandwidth | 1, 2, 3, or 4 kHz | 1.2, 2.2, or 3 kHz | 0.5 or 1 kHz |

* **Bandwidth**: a wide filter sounds more natural. A narrow one removes noise and nearby stations.
* **Soft mute**: lowers the audio when the signal is weak, to reduce the hiss. Turn it off (`SM0`) to copy a weak station.
* **Automatic volume**: keeps weak and strong stations at a similar level. Leave it on (`AVC1`) in most cases.

In CW, tune until you hear a tone of about 700 Hz. The app does not decode Morse.

## Related pages

* [FM/AM Radio](./App-Broadcast-Radio)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
