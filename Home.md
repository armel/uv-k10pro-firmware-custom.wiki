> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k10pro-firmware-custom/wiki/).

# About this firmware

This firmware is the port of the F4HWN custom firmware to the **Quansheng UV-K10 Pro**. It shares its code base with the [firmware for the UV-K1 and UV-K5 V3](https://github.com/armel/uv-k1-k5v3-firmware-custom): the microcontroller (PY32F071) and the transceiver (BK4829) are the same, but the board, the keypad and the memory layout are not. The port is the joint work of Johan F4WAT ([@jdenoy](https://github.com/jdenoy)) and Armel F4HWN ([@armel](https://github.com/armel)). It builds on the UV-K1 / UV-K5 V3 firmware by [@muzkr](https://github.com/muzkr) and [@armel](https://github.com/armel), with the help of [@mrkusypl](https://github.com/mrkusypl) and of everyone who has contributed to the project from time to time.

> [!CAUTION]
> Do not flash a UV-K1 or UV-K5 V3 image on a UV-K10 Pro, or the other way round. The two firmwares do not start at the same address, and the boards are wired differently.

What is specific to the UV-K10 Pro:

* a GNSS receiver, with the `GPS` menus and the GPS Info and GPS Map apps
* dedicated `A/B`, `V/M` and `BAND` keys, and a third, blue side key that you can assign
* two keypad profiles, selected with the `KeyMap` menu: `K1` follows the UV-K1 shortcuts, `K10` follows the legends printed on the keys
* an RGB backlight, adjusted with the `SetRGB` menu
* a 4 MB external Flash, twice the size of the UV-K1's

Starting with `v8.0.0`, the firmware has a single official edition, `Fusion`. It holds the general-purpose feature set, RescueOps and the overlay-app platform. The former `Service` edition is gone: [AirCopy](./AirCopy) is now an overlay app, and the full external-Flash backup, restore and factory reset are part of Fusion, through [UV Studio](./UV-Studio).

If you are new to the firmware, a good reading order is: [Getting started](./Getting-started), [Programming with CHIRP](./Programming-with-CHIRP) if you manage the radio from a computer, [Radio operation](./Radio-operation), [Scanning](./Scanning), [Menu](./Menu), then [Button functions](./Button-functions). If you prefer visual walkthroughs, see [Videos and tutorials](./Videos-and-tutorials).

If you are upgrading from an earlier build, see [Recent changes](./Recent-changes).

> [!WARNING]
> THIS FIRMWARE HAS NO REAL BRAIN. PLEASE USE YOUR OWN.
> Use this firmware entirely at your own risk. There is absolutely no guarantee that it will work in any way, shape, or form on your radio(s). It may even brick your radio(s), in which case you would need to buy another radio.
>
> You have been warned.
> That said, have fun.

## Start here

* New to the firmware: [Getting started](./Getting-started)
* Upgrading from an earlier build: [Recent changes](./Recent-changes)
* Prefer video walkthroughs: [Videos and tutorials](./Videos-and-tutorials)
* Want to view or control the radio, flash firmware and its assets, manage Multiboot or overlay apps, back up calibration, inspect RF activity, or use the recovery tools: [UV Studio](./UV-Studio)
* Want to program the radio from a computer: [Programming with CHIRP](./Programming-with-CHIRP)
* Want to understand scanning: [Scanning](./Scanning#memory-channels-scanning)
* Want to understand the status bar: [Radio operation](./Radio-operation#status-bar)
* Want to find a transmitter: [FoxHunt](./Fox-Hunt)
* Want to run a Morse beacon: [Beacon](./Beacon)
* Want to decode keyed-carrier Morse: [CW Decode](./App-CW-Decode)
* Want to send manually keyed carrier Morse: [CW Keyer](./App-CW-Keyer)
* Want to connect a passive USB-C straight key or paddle: [CW USB](./App-CW-USB)
* Want reusable or automatic Morse messages: [CW Mem](./App-CW-Mem), [CW Mem Edit](./App-CW-Mem-Edit), or [CW QSO Auto](./App-CW-QSO-Auto)
* Want to send a ZVEI or CCIR sequential call: [ToneCall](./App-ToneCall)
* Want to browse the active memory bank by scan list or index: [ChannelBook](./App-ChannelBook)
* Want to scan all assigned 406 MHz beacon channels: [Scan 406](./App-Scan-406)
* Want to receive pager, AIS, marine DSC, inland-waterway ATIS, or radiosonde data: [POCSAG RX](./App-POCSAG-RX), [AIS RX](./App-AIS-RX), [DSC RX](./App-ATIS-DSC-RX), [ATIS RX](./App-ATIS-RX), or [Sonde](./App-Sonde)
* Want to receive or send APRS: [APRS](./App-APRS)
* Want to use the PMR446 channels: [PMR446](./App-PMR446)
* Want to listen to shortwave and the amateur HF bands: [HF](./App-HF)
* Want to see your position, the satellites, or an offline map: [GPS Info](./App-GPS-Info) and [GPS Map](./App-GPS-Map)
* Want to keep a log of the radio activity: [RF Log](./App-RF-Log)
* Want to use APRSdroid or another KISS client through USB-C: [KISS TNC](./App-KISS-TNC)
* Want to inspect demodulated receive audio: [AF Scope](./App-AF-Scope) and [AF Spectro](./App-AF-Spectro)
* Want to copy channels, settings, or compatible radio data: [AirCopy](./AirCopy)
* Want to keep several firmware versions and separate configurations on one radio: [Multiboot and Multiconfig](./Multiboot-and-Multiconfig)
* Want to install overlay apps: [Overlay apps](./Overlay-apps)
* Want to find an app and open its documentation: [Application catalog](./Overlay-applications)
* Want to explore specialized features: [Advanced features](./Advanced-features)
* Looking for hidden settings: [Menu](./Menu#hidden-menu)
* Running into a problem: [Troubleshooting](./Troubleshooting)

## Videos

You can also use the [F4HWN YouTube channel](https://www.youtube.com/@f4hwn) as a companion to this wiki.

Many videos are in French, but subtitles can often be enabled, and some videos may also offer English dubbing. For a short explanation of how to use the channel together with the written documentation, see [Videos and tutorials](./Videos-and-tutorials).

## Chapters

* [Getting started](./Getting-started)
* [Recent changes](./Recent-changes)
* [Videos and tutorials](./Videos-and-tutorials)
* [UV Studio](./UV-Studio)
* [Programming with CHIRP](./Programming-with-CHIRP)
* [Troubleshooting](./Troubleshooting)
* [Radio operation](./Radio-operation)
* [Scanning](./Scanning)
* [Menu](./Menu)
* [Button functions](./Button-functions)
* [Advanced features](./Advanced-features)
* [FoxHunt](./Fox-Hunt)
* [Beacon](./Beacon)
* [AirCopy](./AirCopy)
* [Multiboot and Multiconfig](./Multiboot-and-Multiconfig)
* [Overlay apps](./Overlay-apps)
* [Application catalog](./Overlay-applications)
* [Spectrum analyzer](./Spectrum-analyzer)
* [Broadcast FM overlay app](./FM-broadcast-radio-receiver)
