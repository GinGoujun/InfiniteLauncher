<div align="center">

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · **English** · [日本語](README.ja.md) · [한국어](README.ko.md)

<br/>

<img src="assets/app_icon.png" width="112" height="112" alt="Infinite Launcher Icon" />

# Infinite Launcher

**A Pageless, Infinitely Expandable Spatial Canvas Launcher for Android**  
*Wide-Angle Galaxy Zoom · One-Handed Gyroscope Aiming · Crystal Liquid Glass Optics · Material You · 5 Built-in Languages*

[![Release](https://img.shields.io/github/v/release/GinGoujun/InfiniteLauncher?label=Latest%20Release&color=0ea5e9&style=flat-square)](https://github.com/GinGoujun/InfiniteLauncher/releases/latest)
[![Android](https://img.shields.io/badge/Android-10%2B%20(Liquid%20Glass%2013%2B)-22c55e?style=flat-square&logo=android&logoColor=white)](https://github.com/GinGoujun/InfiniteLauncher/releases)
[![Size](https://img.shields.io/badge/APK-~1.65%20MB-6366f1?style=flat-square)](https://github.com/GinGoujun/InfiniteLauncher/releases/latest)
[![Languages](https://img.shields.io/badge/Languages-5%20(ZH%2FTW%2FEN%2FJA%2FKO)-f59e0b?style=flat-square)](#multi-language-support)
[![Compose](https://img.shields.io/badge/Jetpack%20Compose-AGSL%20Shader-38bdf8?style=flat-square)](https://github.com/GinGoujun/InfiniteLauncher)

[Download v1.1 Release](https://github.com/GinGoujun/InfiniteLauncher/releases/latest) · [Live Demos](#live-demos) · [Dual Visual Themes](#dual-visual-themes-liquid-glass--material-you) · [Layouts & Shapes](#flexible-shapes--spatial-layouts) · [Download Mirrors](#download--installation)

</div>

---

## Why Infinite Launcher?

Traditional Android launchers trap your apps inside flat, paginated grids and rigid docks. **Infinite Launcher** replaces pages with a single **360° boundless spatial canvas**:

- **See Everything at a Glance**: Double-tap the canvas or pinch to zoom seamlessly between a crisp close-up view and a wide-angle galaxy of 75+ apps—with customizable default focal distance.
- **One-Handed Gyroscope Aiming**: Press and hold the bottom liquid button to zoom out, tilt your wrist to glide the targeting reticle over any app or widget, release to launch instantly, or slide up to cancel.
- **Crystal Liquid Glass × Material You Dual Theme**: Powered by Android 13+ AGSL `RuntimeShader` spherical-lens refraction with chromatic dispersion, jelly spring physics, and a **360° custom RGB color wheel**—or switch in one tap to clean, ultra-light Material You cards.
- **Featherweight & Zero-Idle Power**: Just **~1.65 MB** APK with a demand-driven zero-idle frame engine (0% idle/background CPU), zero ads, zero tracking, and zero background drain.

---

## Live Demos

> Recorded live on **v1.0 Release** with hardware rendering across 75+ icons:

<div align="center">
<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/demo_wide_zoom.gif" width="240" alt="Wide-Angle Zoom & Spatial Pan Demo" />
      <br/>
      <b>Wide-Angle Zoom & Free Pan</b>
      <br/>
      <sub>Double-tap or pinch between close-up and full galaxy view with smooth edge depth scaling</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/demo_gyro_select.gif" width="240" alt="Gyroscope Aiming Demo" />
      <br/>
      <b>Gyroscope Wrist Aiming</b>
      <br/>
      <sub>Hold the bottom button, tilt gently to lock onto any app or widget, release to open</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/demo_liquid_glass.gif" width="240" alt="Liquid Glass & RGB Color Wheel Demo" />
      <br/>
      <b>Liquid Glass × 360° RGB Wheel</b>
      <br/>
      <sub>Real-time optical lens refraction, live full-UI color morphing, and jelly liquid controls</sub>
    </td>
  </tr>
</table>
</div>

---

## Dual Visual Themes (Liquid Glass × Material You)

Switch instantaneously between two complete UI design systems inside **System & About**:

- **Crystal Liquid Glass (Recommended · Android 13+)**:
  - Physical spherical-cap edge refraction (distortion-free center with subtle chromatic dispersion along curved rims), `28 dp` frosted blur, `24 dp` lens thickness, and `128%` vibrancy boost—all tunable live with one-tap reset.
  - **Smart Light-Wallpaper Text Protection**: Automatically detects system and gallery wallpaper luminance, softly dimming bright highlights and applying subtle text depth so labels stay razor-sharp on bright wallpapers.
  - **360° Custom RGB Color Wheel**: Alongside Dynamic Wallpaper Color and 6 curated Material Design palettes, slot #8 opens a full 360° RGB color wheel with a Brightness (`V`) slider and live `#RRGGBB` hex readout—synchronized across switches, sliders, and accent buttons.
- **Material You Minimal Cards (All Android 10+ Devices)**:
  - High-contrast dark surfaces, clean motion hierarchy, and wallpaper-driven accent colors with minimal GPU overhead.

<div align="center">
<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/shot_liquid_glass_settings.png" width="240" alt="Crystal Liquid Glass Settings" />
      <br/>
      <b>Crystal Liquid Glass</b>
      <br/>
      <sub>28dp Blur · 24dp Rim Height · 128% Saturation</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/shot_rgb_color_wheel.png" width="240" alt="360-degree Custom RGB Color Wheel" />
      <br/>
      <b>360° Custom RGB Wheel</b>
      <br/>
      <sub>Full-spectrum picker + V slider + live Hex code</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/shot_material_you.png" width="240" alt="Material You Theme" />
      <br/>
      <b>Material You Cards</b>
      <br/>
      <sub>Clean dark hierarchy · universal compatibility</sub>
    </td>
  </tr>
</table>
</div>

---

## Flexible Shapes & Spatial Layouts

Starts with the iconic **Classic Circle + Honeycomb Galaxy**, and adapts effortlessly to your taste:

- **Classic Circle ↔ Squircle**: Synchronizes shapes across app icons, folders, built-in widgets, and the gyroscope targeting reticle.
- **Honeycomb Staggered ↔ Square Grid**: Toggle between organic hexagonal honeycomb clusters and crisp rectilinear grids.
- **One-Tap Color Petal Sort**: Extracts dominant colors from app icons and arranges them into rainbow color petals around the center (while preserving pinned apps and `2×2` large tiles).

<div align="center">
<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/shot_circle_home.png" width="190" alt="Circle Honeycomb Home" />
      <br/>
      <b>Circle · Honeycomb</b>
      <br/>
      <sub>Default spatial canvas</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/shot_circle_wide.png" width="190" alt="Wide-Angle Galaxy" />
      <br/>
      <b>Wide-Angle Galaxy</b>
      <br/>
      <sub>All apps in one view</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/shot_squircle_hex.png" width="190" alt="Squircle Honeycomb" />
      <br/>
      <b>Squircle · Honeycomb</b>
      <br/>
      <sub>Synced widgets & icons</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/shot_circle_square_grid.png" width="190" alt="Circle Square Grid" />
      <br/>
      <b>Circle · Square Grid</b>
      <br/>
      <sub>Structured symmetry</sub>
    </td>
  </tr>
</table>
</div>

---

## 1:1 Built-in Precision Widgets & Native AppWidgets

Long-press any empty spot on the canvas to open the **Liquid Glass 1:1 Live-Rendered Widget Drawer**. Pick `2×2`, `3×2`, or `4×2` sizes to preview live before dragging directly onto the canvas with snap-preview bounds and synchronized zoom scaling:

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/shot_widgets.png" width="260" alt="Liquid Glass Widget Drawer" />
      <br/>
      <b>1:1 Live Preview Widget Drawer</b>
      <br/>
      <sub>Built-in precision widgets + native Android AppWidgets</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/shot_gyro_aim.png" width="260" alt="Gyroscope Targeting Reticle" />
      <br/>
      <b>Adaptive Gyroscope Reticle</b>
      <br/>
      <sub>Matches circle/squircle shape and targets widgets too</sub>
    </td>
  </tr>
</table>
</div>

- **Digital Clock & Analog Clock**: Independent minimalist styles across multiple sizes.
- **Vinyl Music Player**: Controls active system media playback (Previous / Play-Pause / Next) with a spinning vinyl record; long-press the top-left badge to bind your favorite default music player.
- **Live Weather**: Silent 10-minute background refresh with GPS or custom manual city search (temperature, feels-like, humidity, and wind).
- **Battery Gauge & Quick Notes**: Real-time level, temperature, and voltage; tap to edit your daily checklist.
- **Native System AppWidgets**: Full hosting for third-party Android widgets.

---

## Gesture Quick Reference

| Gesture / Action | Behavior |
| :--- | :--- |
| **Single-Finger Pan** | Explore the 360° infinite canvas with soft rubber-band boundaries |
| **Double-Tap Canvas / Pinch** | Smoothly toggle **Close-Up ↔ Wide-Angle Galaxy** |
| **Tap Bottom Liquid Button** | Recenter to default hub app (or toggle wide view) |
| **Long-Press Bottom Button** | Activate **Gyroscope Aiming**; release to launch, slide up to cancel |
| **Long-Press Empty Space** | Open the **Widget Drawer** (with one-tap shortcut to Launcher Settings) |
| **Long-Press Any Icon** | Edit mode: drag & drop, stack into folders, pin in place, open App Info, resize to `2×2`, or drag up to uninstall |
| **Two-Finger Assisted Drag** | Hold an icon with one finger while panning the canvas with a second finger |
| **Top Translucent Search Orb** | Instant search with A–Z quick-jump index bar, live highlighting, and configurable visibility |

---

## Multi-Language Support

Includes **5 full built-in UI languages** (follows system locale by default; switches live without restart under *Settings → System & About → Language*):

- 简体中文 (Simplified Chinese) · 繁體中文 (Traditional Chinese) · English · 日本語 (Japanese) · 한국어 (Korean)

---

## Download & Installation

- **Signed Official Release**: `v1.1` (consistent release keystore—future updates install cleanly over existing data without losing your layout)
- **Requirements**: Android 10 (API 29)+ · **Liquid Glass real-time optical shader requires Android 13 (API 33)+**

| Mirror | Link | Notes |
| :--- | :--- | :--- |
| **GitHub Releases (Recommended)** | [Download InfiniteLauncher-v1.1-release.apk](https://github.com/GinGoujun/InfiniteLauncher/releases/latest) | Official direct APK + in-app update checker |
| **123Pan** | [Open Download Link](https://1814865514.share.123pan.cn/123pan/YYjcVv-vsieH?pwd=ginn#) | Code: `ginn` |
| **Baidu Netdisk** | [Open Download Link](https://pan.baidu.com/s/15fmN1rKDTHNk5OT7xbIvhA?pwd=ginn) | Code: `ginn` |
| **Quark Drive** | [Open Download Link](https://pan.quark.cn/s/2ae201b7d08f) | Direct link |

---

## Author & Feedback

- **Author**: Gin
- **Email**: `huang_315039795@qq.com`
- **Issues & Suggestions**: Please open an issue on [GitHub Issues](https://github.com/GinGoujun/InfiniteLauncher/issues).

If you enjoy **Infinite Launcher**, consider giving the repository a **Star**!
