# Troubleshooting Section

*New content will be added gradually.*

## Table of content

* [Building](#Building)
* [Web (PWA)](#Web-PWA)
* [Desktop](#Desktop)
  * [General](#General)
  * [Microsoft Windows](#Microsoft-Windows)
  * [Apple macOS](#Apple-macOS)
  * [Linux](#Linux)
* [Mobile](#Mobile)
  * [Apple iPhone](#Apple-iPhone)
  * [Android](#Android)

## Building

* **Cannot build a project on any platform, analyzer shows a lot of errors.**

> Your version of Dart SDK most likely enforces null-safety, not all dependencies support it yet. Try to downgrade the Dart SDK version and building it with the flag: ``--no-sound-null-safety``

* **Device Preview doesn't show off any device (just icon).**

> Flutter SVG package doesn't work without SKIA on the web. Use this flag for proper SVGs showing: ``--no-sound-null-safety --dart-define=FLUTTER_WEB_USE_SKIA=true``

## Web (PWA)

* **Browser hangs or does not respond when exporting icons.**

> Unfortunately, Flutter blocks the UI thread (when resizing images) in the web version, because no Isolates are available here. So yeah, this is normal behavior at the moment, anyway — exporting usually takes a few dozen seconds at max.

* **Drag and drop or language search in the settings menu does not work.**

> Your browser is not likely to be Chrome, Flutter's support for Firefox and other non-Chromium browsers is currently limited. Please try to open a web-page in Chrome v83 or newer.

* **Issue info Тriangle's tooltip showing unexpected character.**

> Flutter Web with SKIA enabled, cannot show special symbols as ℹ️ yet.

* **Page does not open or opens an empty page.**

> You are most likely to use Internet Explorer, Safari, etc. These browsers are not supported in Flutter Web. Please try to open a web-page in Chrome v83 or newer.

## Desktop

### General

* **I've exported the icons again, but the old version of the archive is in the folder.**

> Most likely the archive with icons is used by the system or opened in another program, please close all programs that use the archive and try again.

### Microsoft Windows

### Apple macOS

### Linux

## Mobile

### Apple iPhone

### Android
