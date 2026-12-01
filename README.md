# MacOS Style Dock (Windows 10)

A floating, hardware-accelerated macOS-style dock for **Windows 10** built for [Windhawk](https://windhawk.net/).
Hides the stock Windows 10 taskbar and renders a Direct2D dock driven directly by `explorer.exe` (`CTaskListWnd`).

Ported from and inspired by Zach Vaughn's Windows 11 [MacOS Style Dock](https://github.com/zachvdev) (`macos-style-dock`, GPL-3.0).

## Features
- **Dock Only**: Hides the Windows 10 taskbar and renders a floating frosted-glass dock on each monitor.
- **Frosted Glass & macOS Border**: Configurable backdrop blur/opacity, macOS inner glow, highlight/shadow rim, or custom colors.
- **VSync Magnification**: Smooth `DwmFlush`-paced icon magnification with neighbor spreading.
- **Squircle Tiles & Dividers**: Optional macOS squircle wrapping, high-res icons, running indicators, progress bars, overlay badges, and custom dividers.
- **Mac-style Grouped Preview Shelf**: Multi-window thumbnail shelf above the dock with click-to-switch, middle-click actions, and close buttons (or native Windows thumbnails).
- **Integrated Power Module**: Sculpted macOS-style Power button on the right side of the dock (`Lock`, `Sleep`, `Hibernate`, `Restart`, `Shut Down`, `Sign Out`), compact Popover Menu or floating Glass Cards styles, adjustable opacity/theme, in-glass confirmation, and 3 icon themes (**macOS Crimson**, **Obsidian Graphite**, **Anodized Silver**).
- **Native Shell Integration**: Click to launch/switch/minimize, middle-click for new instance, right-click for Jump Lists & context menus, drag-to-reorder, and `Hybrid` / `On` / `Off` auto-hide.

## Installation (Manual via Windhawk)
1. Install [Windhawk](https://windhawk.net/).
2. Click **Create a new mod** in Windhawk.
3. Paste the full contents of [`macos-style-dock-win10.wh.cpp`](./macos-style-dock-win10.wh.cpp) into the editor.
4. Click **Compile mod**, then enable it.

> **Compatibility Note**: Disable other taskbar/dock mods (such as `mac-island-dock` or `macos-style-dock`) before enabling this mod so multiple mods do not hook the same `explorer.exe` methods.

## License
Licensed under **GPL-3.0** (see [`LICENSE`](./LICENSE)), matching the upstream [MacOS Style Dock](https://github.com/zachvdev) project.
