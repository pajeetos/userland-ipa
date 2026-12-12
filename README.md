# Userland IPA

An unsigned iOS app that wraps the [Userland](https://userland-liard.vercel.app) website in a full-screen WKWebView. It always loads the latest deployed version, and app-scheme links the site opens (`tiktok://`, `instagram://`, `whatsapp://` …) launch the real installed app.

## Download

GitHub Actions builds the IPA on every push. Get it from the **[latest release](../../releases/latest)** (asset `Userland.ipa`), or from the newest run's **Artifacts** under the [Actions tab](../../actions).

## Install (no computer / no jailbreak)

Sideload with **AltStore**, **SideStore** or **Sideloadly** using your own Apple ID. A free Apple ID expires after 7 days, so you re-sign it weekly; a paid developer account lasts a year.

This is just a web wrapper — it cannot change your real iPhone Home Screen, settings or apps. Everything happens inside Userland.

## Build locally (needs Xcode)

```sh
cd ios
brew install xcodegen
xcodegen generate
open Userland.xcodeproj
```
