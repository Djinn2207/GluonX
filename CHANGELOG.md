# Changelog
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
