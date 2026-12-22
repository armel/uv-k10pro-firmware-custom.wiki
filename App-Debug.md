> 🌐 **Translate**  
> Automatic translation is available via Google Translate: [Open translated version](https://translate.google.com/translate?sl=auto&u=https://github.com/armel/uv-k10pro-firmware-custom/wiki/App-Debug/).

# Debug

This page documents the `Debug` overlay application for Fusion in firmware `v8.0.0`. Install the app version matching the running firmware with [UV Studio](./UV-Studio#apps), then launch it from `F + 7`.

> [!NOTE]
> On the UV-K10 Pro, `UP` / `DOWN` are the `LEFT` / `RIGHT` keys.

`Debug` is for app developers. It shows how much stack the last apps used and how the RAM is laid out. The measures need a firmware built with the stack probe (`ENABLE_STACK_PROBE`), and API level 5.

| Page | Content |
| --- | --- |
| `LAST` | one of the last eight app launches, the newest first: stack used (`DEPTH`, `LAUNCH`, `TOTAL`), stack available (`BUDGET`), and what was left (`MARGIN`) |
| `WORST` | the smallest margin since power-on, with and without APRS reception |
| `RAM` | the memory layout of the running firmware and the current stack figures |

`M` goes to the next page, and `1`, `2`, `3` open one directly. On `LAST`, `UP` / `DOWN` choose the launch.

![LAST page of Debug](images/debug-last.png)

![WORST page of Debug](images/debug-worst.png)

![RAM page of Debug](images/debug-ram.png)

`MARGIN` shows `REACHED` when the app used all its stack. `0` clears the records.

> [!NOTE]
> The measure is a minimum: memory that was reserved but never written looks free. Keep a safety margin.

## Related pages

* [Writing an overlay app](./Writing-an-overlay-app)
* [SystemInfo](./App-SystemInfo)
* [Application catalog](./Overlay-applications)
* [Installing and managing overlay apps](./Overlay-apps)
