<div align="center">

<a href="README.md">English</a> · <a href="README.es.md">Español</a>

<br />

<img src="assets/banner/potflix-banner.png" alt="POTFLIX 27 banner" width="100%" />

# POTFLIX 27

**A dark, red-accented PotPlayer skin inspired by streaming-player minimalism.**

<p>
  <a href="#preview">Preview</a> ·
  <a href="#install">Install</a> ·
  <a href="#customize">Customize</a> ·
  <a href="#changelog">Changelog</a> ·
  <a href="#credits">Credits</a>
</p>

<p>
  <img src="https://img.shields.io/badge/version-27-e50914?style=for-the-badge" alt="Version 27" />
  <img src="https://img.shields.io/badge/downloads-TODO-141414?style=for-the-badge" alt="Downloads TODO" />
  <img src="https://img.shields.io/badge/stars-TODO-141414?style=for-the-badge" alt="Stars TODO" />
  <img src="https://img.shields.io/badge/issues-TODO-141414?style=for-the-badge" alt="Issues TODO" />
</p>

</div>

---

**POTFLIX 27** is a skin (`.dsf`) for **PotPlayer**, built as a fork of **DRK 25** and inspired by the look of the Netflix video player.

> **Disclaimer:** This project is an independent fan-made skin inspired by the Netflix player interface. It is **not** affiliated with, endorsed by, or sponsored by Netflix. No official Netflix logo is used in this theme or repository.

### Highlights

- **Rounded corners** that automatically adapt to your Windows accent color.
- **Red progress bars** and active highlight selectors for clear visual navigation.
- **Custom typography** styled for a clean, modern UI.
- **Quick access** to toggle subtitles or switch audio languages in a single click, plus right-click access to advanced options.
- **Integrated bottom controls** consolidated into a single centered bar.
- **Web link quality selector** to switch video quality when playing URLs.
- **Smooth hover zoom animations** on interface icons.
- **Dedicated music & audio mode** with windowed controls and fullscreen track title display.
- **Improved icon sharpness** tuned for QHD displays.
- **Dark menus and control panel** with a red highlight selector.

---

## Preview

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/home.png" alt="Home screen showing the POTFLIX logo" />
      <br />
      <sub><strong>Home / Logo screen</strong> — Minimal idle view with bottom playback controls</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/video-mode.png" alt="Video playback mode" />
      <br />
      <sub><strong>Video mode</strong> — Red seek bar, centered controls, and quick-access icons</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/music-mode.png" alt="Music and audio mode" />
      <br />
      <sub><strong>Music mode</strong> — Dedicated audio interface with visualizer and playback controls</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/context-menu.png" alt="Right-click context menu" />
      <br />
      <sub><strong>Context menu</strong> — Dark menu styling with red highlight selector</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/control-panel.png" alt="Control panel equalizer view" />
      <br />
      <sub><strong>Control panel</strong> — Dark panel with red equalizer sliders and active tab highlight</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/stream-menu.png" alt="Web stream quality and audio menu" />
      <br />
      <sub><strong>Menus / Stream selector</strong> — Video quality and audio track selection for web links</sub>
    </td>
  </tr>
</table>

---

## Install

1. Download **`theme/potflix-27.dsf`** (or download the latest release archive once published: `TODO:`).
2. Copy `potflix-27.dsf` into your PotPlayer `Skins` folder:
   ```text
   C:\Program Files\DAUM\PotPlayer\Skins
   ```
   *(If PotPlayer is installed elsewhere or in portable mode, use its own `Skins` folder.)*
3. Open **PotPlayer**, right-click the player window, and go to **Skins** → select **`potflix-27.dsf`**.
4. *(Optional)* To set the matching idle background logo, follow the steps under [Customize](#customize).

---

## Customize

### Background wallpaper (Logo)

The repository includes an optional idle background image at `assets/wallpaper/potflix-27.png` (1920×1080).

1. Navigate to the PotPlayer `Logos` folder (default):
   ```text
   C:\Program Files\DAUM\PotPlayer\Logos
   ```
2. Delete any previous logos inside that folder *(optional)*.
3. Copy `assets/wallpaper/potflix-27.png` into that directory.
4. Open **PotPlayer**, press **`F5`** to open **Preferences**, go to **General → Logo**, and select **`potflix-27.png`** as your default background.

### Border accent color

The skin does not include separate color presets inside the `.dsf`. However, its rounded window corners **automatically adapt to your Windows accent color** (configured in Windows personalization settings).

---

## Changelog

Recent updates recorded for **POTFLIX 27**:

- **2026-12-26:** Resized video and audio controls for better scaling across window sizes; rebuilt the music & audio interface from scratch (fixing multi-resolution bugs, completing windowed controls, and showing track title in fullscreen); improved icon sharpness for QHD displays; updated menus, submenus, and control panel to dark backgrounds with red highlights.
- **2026-11-15:** Added a quality selector button for web links (URLs); refined button styling; added smooth zoom hover animations on icons; fixed circular timeline markers auto-hiding when moving the cursor away.

See the full history in **[CHANGELOG.md](CHANGELOG.md)**.

---

## Credits

- **Author:** `TODO:`
- **Base skin:** Fork of **DRK 25** (original author and redistribution permission unknown; see [CREDITS.md](CREDITS.md))
- **DeviantArt:** `TODO:`
- **License:** No `LICENSE` file is included (`TODO:`) because the original author and redistribution terms of **DRK 25** are unknown.

See **[CREDITS.md](CREDITS.md)** for full details and **[CONTRIBUTING.md](CONTRIBUTING.md)** if you want to report an issue or suggest improvements.
