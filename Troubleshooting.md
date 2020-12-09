# Troubleshooting Section

*New content will be added gradually.*

## Table of content

* [General](#General)
* [Building](#Building)
* [Web (PWA)](#Web-PWA)
* [Desktop](#Desktop)
  * [General](#Desktop)
  * [Microsoft Windows](#Microsoft-Windows)
  * [Apple macOS](#Apple-macOS)
  * [Linux](#Linux)
* [Mobile](#Mobile)
  * [Apple iPhone](#Apple-iPhone)
  * [Android](#Android)

## General

* **What is the name of a generated archive (with icons)?**

> `icons.zip`

## Building

* **Cannot build a project on any platform, analyzer shows a lot of errors.**

> Your version of Dart SDK most likely enforces null-safety, not all dependencies support it yet. Try to downgrade the Dart SDK version and building it with the flag: ``--no-sound-null-safety``

* **Device Preview doesn't show off any device (just icon).**

> Flutter SVG package doesn't work without SKIA on the web. Use this flag for proper SVGs showing: ``--no-sound-null-safety --dart-define=FLUTTER_WEB_USE_SKIA=true``

## Web (PWA)

The web version of this project exists only for evaluation purposes. Flutter for the web is still not in perfect condition and the only benefit of the PWA version (at the moment) is the presence of drag and drop. Please try the [native version](https://github.com/tsinis/app_icon_tools/releases) for your OS —  its performance is several times higher than the PWA.

* **Browser hangs or does not respond when exporting icons.**

> Unfortunately, Flutter blocks the UI thread (when resizing images) in the web version, because no Isolates are available here. So yeah, this is normal behavior at the moment, anyway — exporting usually takes a few dozen seconds at max.

* ** Бrowser suspects the downloaded archive with icons.**

> There are no binaries or libraries in the archive, only pictures and configuration files. Build a project from the source code and check for yourself.

* **Drag and drop or language search in the settings menu does not work.**

> Your browser is not likely to be Chrome, Flutter's support for Firefox and other non-Chromium browsers is currently limited. Please try to open a web-page in Chrome v83 or newer.

* **Issue info Тriangle's tooltip showing unexpected character.**

> Flutter Web with SKIA enabled, cannot show special symbols as ℹ️ yet.

* **Page does not open or opens an empty page.**

> You are most likely to use Internet Explorer, Safari, etc. These browsers are not supported in Flutter Web. Please try to open a web-page in Chrome v83 or newer.

* **Where can I find my generated archive with icons?**

> To find the default location of the “Downloads” folder, please use these [official instructions](https://support.google.com/chrome/answer/95759?co=GENIE.Platform%3DDesktop&hl=en).

## Desktop

### General

* **I've exported the icons again, but the old version of the archive is in the folder.**

> Most likely the archive with icons is used by the system or opened in another program, please close all programs that use the archive and try again.

### Microsoft Windows

* **Where can I find my generated archive with icons?**

> To find the default location of the “Downloads” folder, please use these [official instructions](https://support.microsoft.com/en-us/windows/find-my-downloads-in-windows-10-de903ee9-7d37-256b-9145-f0f016c5aed8). For Windows 10, 8, 7 and Vista usually, it's: `\Users\<username>\Downloads`

### Apple macOS

* **Where can I find my generated archive with icons?**

> To find the default location of the “Downloads” folder, please use these [official instructions](https://support.apple.com/en-gb/guide/mac-help/glos170bc29a/11.0/mac/11.0). Usually, it's: `/Users/<username>/Downloads`

### Linux

* **Where can I find my generated archive with icons?**

> To find the default location of the “Downloads” folder, please use these [official Ubuntu instructions](https://askubuntu.com/questions/608320/where-is-my-download-folder). Usually, it's: /`home/<username>/Downloads`

## Mobile

### Apple iPhone

### Android
