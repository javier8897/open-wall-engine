# open-wall-engine
Lightweight, desktop-agnostic animated and interactive wallpaper engine for Linux (Wayland &amp; X11).
# OpenWall Engine

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Platform](https://img.shields.io/badge/platform-Linux%20(Wayland%20%7C%20X11)-lightgrey.svg)
![Status](https://img.shields.io/badge/status-In%20Development-orange.svg)

A lightweight, open-source, desktop-agnostic animated and interactive wallpaper engine designed for Linux distributions.

## Motivation

While dynamic wallpapers are popular on other operating systems, Linux users often face fragmentation: existing tools are either tied to a specific Desktop Environment (GNOME, KDE), lack proper Wayland support, or struggle on immutable/gaming-focused distributions.

**OpenWall Engine** aims to solve this by providing a unified rendering backend that works seamlessly across compositors while keeping CPU and GPU overhead minimal.

## Planned Features

- **Universal Compatibility:** Native support for both **Wayland** (`wlr-layer-shell` / portals) and **X11**.
- **Multiple Wallpaper Formats:** Support for looping videos (hardware-accelerated), WebGL/HTML5 scenes, and GLSL shaders.
- **Smart Resource Management:** Automatic pause when windows are maximized, fullscreen apps/games are running, or the device switches to battery power.
- **Universal Packaging:** First-class support for **Flatpak** and **AppImage** to run cleanly on both traditional and immutable distros.

## Architecture Overview

- **Core / Daemon:** Manages display detection, power states, and background rendering surfaces.
- **Renderer:** Hardware-accelerated playback via `mpv` / `GStreamer` / `WebKitGTK` (or custom OpenGL/Vulkan surface).
- **UI Client:** Clean desktop interface for browsing, configuring, and importing local or community wallpapers.

## Roadmap

- [x] Project architecture & repository setup
- [ ] Basic Wayland & X11 background layer rendering prototype
- [ ] Hardware-accelerated video playback integration
- [ ] Auto-pause detection on fullscreen / battery mode
- [ ] GUI manager & Flatpak manifest

## Contributing

Contributions, ideas, and feedback are welcome! Feel free to open an issue to discuss features or compositor compatibility.

## License

Distributed under the MIT License. See `LICENSE` for more information.
