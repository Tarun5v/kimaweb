<p align="center">
  <img src="assets/kima-banner.png" alt="KIMA — hands-free scrolling for Android" width="100%">
</p>

<p align="center">
  <a href="https://tarun5v.github.io/kimaweb/">Website</a>
  ·
  <a href="https://github.com/Tarun5v/KIMA/releases/tag/v1.8">Download KIMA</a>
  ·
  <a href="https://github.com/Tarun5v/KIMA">Android app repository</a>
</p>

## About KIMA

KIMA lets you scroll through your Android phone with gentle head movements. It is designed to make everyday scrolling easier when your hands are busy.

- **Hands-free scrolling:** Tilt your head up or down to scroll.
- **On-device processing:** Face tracking runs on your phone; camera frames are not saved.
- **Android 7.0+:** Built for Android phones running Android 7.0 or newer.
- **Free and open source:** The Android app is MIT licensed.

## Get started

1. Download and install the APK from the [latest KIMA release](https://github.com/Tarun5v/KIMA/releases/tag/v1.8).
2. If Android restricts accessibility for the installed APK, open **Settings → Apps → KIMA → More (⋮) → Allow restricted settings**. Follow the on-screen prompts. [Google’s Android Help guide](https://support.google.com/android/answer/12623953?hl=en)
3. Open KIMA and tap **Accessibility**.
4. In Android Settings, choose **KIMA**, enable the accessibility service, and tap **Allow**.
5. Return to KIMA, allow camera access, and follow the in-app prompts.
6. Open a scrollable screen and tilt your head gently up or down.

## This repository

This repository contains the static KIMA landing page:

- `index.html` — page content and links
- `styles.css` — responsive layout and visual styling
- `assets/` — KIMA logo and README banner

The site is published with GitHub Pages at [tarun5v.github.io/kimaweb](https://tarun5v.github.io/kimaweb/).

### Demo footage

The phone demo uses short clips from Pexels. [Rocky shoreline by Vasilis Karkalas](https://www.pexels.com/video/30698938/) · [Forest waterfall by Şahin Durmaz](https://www.pexels.com/video/13044932/) · [Alpine lake by Kostiantyn Zavhorodnii](https://www.pexels.com/video/37062719/)

### Preview locally

From the repository root, run:

```sh
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

Changes pushed to `main` are published through GitHub Pages.
