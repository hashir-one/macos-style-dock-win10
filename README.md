# MacOS Style Dock (Windows 10)

A floating, hardware-accelerated macOS-style dock for **64-bit Windows 10 (`x86-64`)** built for [Windhawk](https://windhawk.net/).
Hides the native Windows 10 taskbar (`Shell_TrayWnd` and secondary taskbars) and renders a Direct2D dock driven directly by `explorer.exe` (`CTaskListWnd`).

Ported from and inspired by Zach Vaughn's Windows 11 [MacOS Style Dock](https://github.com/zachvdev/MacOS-Style-Dock) (`macos-style-dock`, GPL-3.0).

## Screenshots
![Floating macOS-style dock on Windows 10](./screenshots/dock-desktop.jpg)

![Grouped Preview Shelf above the dock](./screenshots/dock-preview-shelf.jpg)

![Icon magnification, label tooltip, and Preview Shelf](./screenshots/dock-magnify-preview.jpg)

![Integrated Power Module in Glass Cards layout](./screenshots/dock-power-cards.jpg)

![Integrated Power Module in macOS Popover Menu layout](./screenshots/dock-power-popover.jpg)

## Features
- **Dock Only**: Hides the stock Windows 10 taskbar and renders a floating dock on each monitor. *(Note: this also hides the Start button, notification-area tray icons, and clock — use `Win`, `Win+A`, or `Win+B` to access them.)*
- **Translucent Glass & macOS Border**: Configurable light/dark/system/custom backdrop opacity (with an optional **Raise Low Opacity for Readability** lift, since Windows 10 layered windows do not support behind-window DWM blur), macOS inner edge glow, highlight/shadow rim, or custom border colors.
- **VSync Magnification**: Smooth `DwmFlush`-paced icon magnification with neighbor spreading.
- **Squircle Tiles & Dividers**: Optional macOS squircle wrapping, high-res icons, running indicators, progress bars, overlay badges, and custom dividers.
- **Mac-style Grouped Preview Shelf**: Multi-window thumbnail shelf above the dock with click-to-switch, middle-click actions, and close buttons (or native Windows thumbnails).
- **Integrated Power Module**: Sculpted macOS-style Power button on the right side of the dock (`Lock`, `Sleep`, `Hibernate`, `Restart`, `Shut Down`, `Sign Out`), compact Popover Menu or floating Glass Cards styles, adjustable opacity/theme, in-glass confirmation, and 3 icon themes (**macOS Crimson**, **Obsidian Graphite**, **Anodized Silver**).
- **Native Shell Integration**: Click to launch/switch/minimize, middle-click for new instance, right-click for Jump Lists & context menus, drag-to-reorder on the dock, drag-and-drop shortcuts/apps onto the dock to pin, and `Hybrid` / `On` / `Off` auto-hide. *(In `Hybrid` mode, dragging a window so its title bar would sit behind the dock gently shifts it upward to stay accessible.)*

## Important Notes
- **Windows auto-hide setting**: While enabled, the mod turns on Windows' `"Automatically hide the taskbar"` setting (even in `Off` mode, where the dock registers its own AppBar strip) so the hidden stock taskbar does not reserve an extra 40 px bottom gap, and restores your previous setting on clean unload. If `explorer.exe` crashes or loses power and you then disable or remove the mod before loading it again, toggle **"Automatically hide the taskbar"** back off in Windows Settings.
- **Conflicts**: Disable other taskbar/dock mods (such as `mac-island-dock` or `macos-style-dock`) before enabling this mod so multiple mods do not hook the same `explorer.exe` methods.

## Installation (Manual via Windhawk)
1. Install [Windhawk](https://windhawk.net/).
2. Click **Create a new mod** in Windhawk.
3. Paste the full contents of [`macos-style-dock-win10.wh.cpp`](./macos-style-dock-win10.wh.cpp) into the editor.
4. Click **Compile mod**, then enable it.

## License
Licensed under **GPL-3.0** (see [`LICENSE`](./LICENSE)), matching the upstream [MacOS Style Dock](https://github.com/zachvdev/MacOS-Style-Dock) project.
