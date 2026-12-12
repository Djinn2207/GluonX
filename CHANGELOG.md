# Changelog

## [0.12.0] - 2026-12-12

### New
- **More stores:** games from Ubisoft Connect, the EA app and Xbox / PC Game Pass can now appear in your library. These three are new and have not been tested widely yet: if a game is missing or does not start, please [open an issue](https://github.com/Djinn2207/GluonX/issues).
- **Borderless window:** remove the border of a running game and stretch it across the screen. Set the game to windowed mode at your desktop resolution first. You find it in the 3D settings, under the Window tab, and GluonX remembers your choice for each game. It does not work with games running as administrator.

### Fixed
- Games no longer disappear from the library when a store cannot be read or a drive is disconnected.
- Uninstalled Steam, Epic and GOG games are now removed from the library. Play time and launch settings are kept.
- A problem with one store no longer stops the scan of the others.
- When a game cannot start, you now see why, including from the sidebar.
- Play time is saved while you play, not only when the game closes.
- Emulator downloads from GitHub are now verified before installation.

### Changed
- The installer now installs GluonX for the current user only, without administrator rights.
- The battery charging icon in the overlay now matches your theme.

**Upgrading:** if you installed an earlier version for all users of the PC, uninstall it before installing this one.
## [0.11.1] - 2026-12-10

### Changed
- Steam games: if Steam is not running, GluonX starts it in the background (steam.exe -silent, tray only) and waits until it is ready before launching the game, so the Steam library window no longer opens. If Steam is already running nothing changes. Set the environment variable `GLUONX_STEAM_WINDOW=1` to get the previous behavior.

## [0.11.0] - 2026-12-09

### Added
- App right-click menu, replacing the WebView one (Back, Reload, Inspect): in text fields it offers Cut, Copy, Paste and Select all, on selected text it offers Copy, and elsewhere nothing appears. It uses the style of the app's popups, so it follows theme and colors. The Library card menu stays its own. In development, Shift + right-click still opens the WebView menu.
- Library: custom order. Drag a card to the spot you want (a bar shows where it will land, the grid scrolls at the edges, `Esc` cancels). The order starts from what you see at that moment, with a "Custom" entry in the Sort menu and an "Undo" that restores the previous order. The order is saved in the settings (`game_order`), also works with filters on, new games go to the end, and you can go back to A–Z, Most played or Last played whenever you like. Saved views also remember "Custom".
- Overlay › System › Audio, without administrator privileges: output volume and mute, default output selection, microphone volume and mute, per-application volume and mute (like the Windows mixer, with system sounds).
- New `launcher-audio` crate (Windows only, Core Audio/COM, `unsafe` confined to `win.rs` and `policy.rs`). Switching the output uses `IPolicyConfig`, an interface Microsoft does not document: if a Windows version changes it, only that button stops working.

### Changed
- The overlay is a full-screen page with a darkened background, Steam-style: clock, session and "Exit game" at the top left, game title in the center, "Back to game" at the top right, icon dock at the bottom. Panels are windows you drag by the title bar, they can stay open together and remember position and state when the overlay reopens (before, it was a bar centered at the top).
- Overlay › System: removed power plan and Game Mode.
- Daemon protocol is now version 25 (system state and actions with audio): the old daemon restarts by itself.
- GPU overlay is read-only: removed power limit and clock cap, which required administrator privileges. Load, temperature, video memory, power, clock and fan remain.
- The overlay now takes focus (keyboard and mouse); `Esc` closes it and focus returns to the game. Pinned elements (HUD) stay click-through.
- Game 3D settings: removed the NVIDIA driver text about administrator privileges and backup (it was not correct in general).

### Fixed
- Missing "In game": games with a direct executable (added by hand, emulators, executable chosen in the profile) never reported their start and stayed on "starting"; now they show as running as soon as the process starts.
- Path-based tracker: if the game was already running before being started from the launcher, after 10 seconds without new processes it adopts it instead of failing to recognize it; the maximum start wait goes from 180 to 300 seconds and the close tolerance from 15 to 30 seconds (games that go through an internal launcher or restart).
- Audio mixer: programs with several processes (Discord, browsers) appear once, and volume/mute apply to all of their processes.
- Microphone mute is also applied to the default communications device, with a check that the driver accepted it.
- Running games: the interface now resyncs with the daemon on open, after a reconnection and when the window returns to the foreground, so a missed event no longer leaves the game as "not running".
- Game settings: NVIDIA driver reads run on a separate thread, the graphics card list has an 8-second wait limit, and system commands (PowerShell) are terminated after 20 seconds instead of waiting forever. An empty graphics card list is no longer remembered.

### Removed
- Commands `gpu_set_power`, `gpu_reset_power`, `gpu_set_clock_cap`, `gpu_reset_clock_cap` (interface and Tauri). Per-game power and clock on the game page are unchanged.

## [0.10.0] - 2026-12-09

### Added
- "Sidebar enabled" switch in Settings (Sidebar group): when on, the sidebar opens with the app and with the hotkey; when off, it never appears and closes right away. It replaces "Open when the app starts".
- Manual image search: "Search images..." on the game page shows up to 4 SteamGridDB results with a preview. The choice also holds for automatic searches; "Back to automatic" removes it.
- Name and description can be edited by hand for games and apps ("Edit name and description"): scans and searches do not change them, and they can be reset.
- Fixed description, developer and genre for the emulators in the catalog, instead of the text of a game with the same name.

### Changed
- Emulator images are searched with a proper name (for example "Dolphin Emulator"): before, "Dolphin" found an Atari game.
- Daemon protocol is now version 24: the old daemon restarts by itself.

### Fixed
- Dolphin: the download no longer fails with the site's 403 error (requests to dolphin-emu.org now identify as a browser).

### Changed
- Requests to Wikipedia now identify as `GluonX/<version>` (previously `launcher/0.1`).
- `.gitignore` and `.gitattributes` with uniform LF line endings (the last line was CRLF and the rule for `pc-catalog.json` might not apply); the temporary files `vite.config.ts.timestamp-*.mjs` are now ignored too.

## [0.8.3] - 2026-12-07

### Changed
- Interface performance, without changing the look of the themes:
  - card posters are downscaled to 360×540 before being shown (about a third of the memory), with at most three downscales in parallel; the URLs of replaced images are released;
  - in libraries with more than 120 games, off-screen cards are neither laid out nor drawn (`content-visibility`);
  - blurs (`backdrop-filter`) removed from card buttons, bars and dialogs; they remain in the Glass theme;
  - effects that redrew on every frame (animated borders and bars of Neon and Dark, pulsing glow, Glass aurora, Terminal and Neon flicker) are now static; light bands and stars advance in steps;
  - animations are also paused when the main window loses focus (before, only when hidden or minimized);
  - Big Picture polls the daemon every 40 ms only if it sees a controller (otherwise every 0.7 s), and not when the window is in the background;
  - page transitions are skipped with more than 250 games in view.

## [0.8.2] - 2026-12-07

### Changed
- Title bar: logo without background in front of the name, which stays written "GluonX" (before, the theme showed it in all caps).

## [0.8.1] - 2026-12-07

### Changed
- Program name: **GluonX** (pronounced "Gluonics"), always with a capital X. Updated the window title, title bar, tray, overlay windows and sidebar, Tauri's `productName` and the page title.
- New icon: two crossed ring blades with three quarks in the center. Small version (thicker stroke) for 16-48 px, full version from 64 px up. SVG sources in `assets/brand/`.
- Data and cache folder is now `GluonX`, app identifier `dev.djinn2207.gluonx`, daemon channel `gluonx-daemon`. The crates and executables keep the old name (`launcher-daemon`, `launcher-ui`).

## [0.8.0] - 2026-12-06

First numbered release. It summarizes development up to this point.

### Added
- Library with Steam, Epic, GOG and manually added games; tabs (Library, Emulation, Recomp), categories, filters and saved views, search.
- Daemon separate from the interface: game launching, tracking of sessions and playtime, scanning, covers and metadata.
- Per-game launch profiles: arguments, wrappers, environment variables, GPU power and clock limits, **custom executable** ("Change executable" button in the game page and in the profile).
- Emulators: installation, updates with latest-version check, ROM import.
- Recompiled games (Recomp).
- NVIDIA panel, GPU overlay and in-game HUD, sidebar.
- Controllers: direct reading of the DualShock 4 and a mapper to keyboard and mouse.
- Game statistics (streaks, game of the month, yearly recap).
- Dialogs integrated in the window instead of browser ones.
- **Big Picture**: full-screen mode for the couch, with top bar, rows by category, statistics, settings and controller support.
- Customizable themes, colors, fonts and animations.
- Startup screen that shows loading errors.
- Version number visible in Settings > Data.
