# Changelog
## [0.17.0] - 2026-12-26

### Added
- Big Picture has every section of the app, made for a controller: game page, library grid with search, on-screen keyboard, hold A for the menu and to move covers, cover size and background options.
- File manager for the controller: copy, cut, paste, new folder, rename, move to the Recycle Bin. It also picks files, folders, backups and reports.
- The right stick scrolls pages and lists.
- Confirmation before leaving Big Picture.

### Changed
- Console style for the game page, Emulation, Recomp, Offers, Statistics and Settings; theme effects show in Big Picture too.

### Fixed
- A game started from Big Picture no longer opens behind it.
- Big Picture: squeezed covers, cut rows, stretched round buttons, page windows under the bars, the keyboard losing the selection.

## [0.16.0] - 2026-12-26

### Added
- Library sidebar, resizable, with drag and drop reordering shared with the cover grid, and its options in Settings → Appearance.
- Emulation: add a game to a specific emulator, with launch presets.
- Emulation: a Scan folder page (subfolders included) for ROMs, pick the console for each and copy or move them into GluonX.
- Emulator details with developer, license, disk space and official website; an emulator can be removed without losing its saves.

### Changed
- New game page: compact header, tabs, actions in a "more" menu; the sidebar stays visible.
- New emulation page: list against the edge with status icons, emulator sheet with Overview, Games and Setup tabs.
- Animations for opening, closing and reordering the sidebar.
- Emulation: the Folders page is now a small menu next to the title; added games are copied unless you choose to move them.
- The main window starts at 1080x720 and cannot be made smaller, except on small screens.

### Fixed
- The on-screen sidebar no longer opens when an unrelated setting is changed.

## [0.15.0] - 2026-12-26

### Added
- Experimental in-game overlay, turned on per game, with pinned items and keyboard input.
- Debug mode: developer tools open only after entering a code.

### Changed
- Game settings are organised in categories.

### Removed
- Per-game GPU power and clock limits.

### Fixed
- Saving the launch profile no longer turns off the borderless window.
- The executable field in the game settings is one line tall again.

### Known limitations
- The controller is not blocked while the in-game overlay is open.
- The in-game overlay injects code into the game: do not use it with anti-cheat or in multiplayer games you are not sure about.

## [0.14.0] - 2026-12-24

### Added
- Settings are organised in pages with a side menu and icons.
- The Emulation page is a compact list of emulators with the selected one’s details beside it.
- The library is backed up automatically on the first start of a new version.
- A window shows what changed after an update.
- Manual games with the same name are kept apart; titles are limited to 120 characters.
- Background of the main window: the theme’s own, a solid color or a two-color gradient.
- Backup and restore of library, playtime and settings in a single file.
- Problem report: a text file with the version and the service logs.
- Resolution and refresh rate are put back when a game closes.
- Each theme keeps its own colors and background when you switch, until you reset them.
- Clearer names for the color settings.
- More theme colors can be changed: secondary text, top bars, sidebar, buttons, warnings and errors.
- The sidebar tab can be dragged along its screen edge, or locked where it is.
- Options to hide the sidebar tab during a game (it returns when the game is suspended) and over full screen apps, both on by default.

### Fixed
- Only one background service is started when several requests arrive together.
- Errors of the background service are now written to its log, one whole line at a time.
- A backup can no longer be saved over the library in use.
- The boot screen texts now come from the translation dictionaries.
- The sidebar sits flush with the screen edge unless an auto-hidden taskbar is on that side.

## [0.13.1] - 2026-12-24

### Added
- Steam and GOG accounts in Settings → Account, with the account names shown there and in Offers.
- Account section in Settings, where the Epic account is linked and unlinked.
- The Steam account is now linked in Settings → Account (your own API key).
- Optional GOG account link to mark the games you already own (unofficial access).
- «In your library» for Steam: games found on this PC, or the whole library with your own API key.
- Offers open in the Steam or Epic app when installed.
- Notice when a store sign-in has expired.

### Security
- The Epic session is encrypted with the Windows user account.

### Fixed
- Statistics keep the sessions of manual games, ROMs and recomps after they are removed.
- Owned Epic games are recognised also when the promotion lists them under other ids.
- The installer closes the background service before replacing it.

## [0.13.0] - 2026-12-23

### Added
- Offers page with the games that are free to keep on Steam, Epic and GOG, one section per store.
- Free DLC is told apart from games and shows the game it requires.
- Filters for stores, games and DLC; the choice is saved.
- Upcoming free games on Epic.
- Alerts for new free games: title bar bell, in-app message and system notification, checked at startup and every 3 hours, also from the tray. Each offer is announced once while it lasts.
- Optional Epic account link to mark the games you already own (unofficial access; the session is stored unencrypted on this PC).
- Prime Gaming section with a button that opens Amazon Luna.

## [0.12.7] - 2026-12-22

### Added
- Warning on a suspended game that still holds more than 30% of the video memory.

## [0.12.6] - 2026-12-22

### Added
- Suspend and resume a running game from its page and from the overlay (up to two suspended games). Suspended time is not counted as playtime.
- Stop button next to "Running" on the game page.

## [0.12.5] - 2026-12-12

### Added
- Steam achievements in the game page, with names, descriptions and unlock dates.
- By default they are read from the Steam files on this PC: no setup, works offline and with a private profile. They are as recent as the last Steam sync on this PC.
- Optional sources: your own Steam Web API key, or your public profile (experimental: Steam may limit these requests).
- Settings > Integrations: one page for the SteamGridDB key and the Steam achievement source.

### Changed
- The "Game images" settings section is now part of "Integrations".

## [0.12.0] - 2026-12-12

### Release setup
- The installer is per-user, offers English first, refuses downgrades and shows the freeware license.
- Release builds are stripped and optimised; releases are created as drafts after the tests pass.

### Added
- Ubisoft Connect connector: installed games are read from the Windows registry and start through Ubisoft Connect.
- EA app connector: games are found from their `installerdata.xml` and start through the EA app (Steam copies stay with Steam).
- Xbox / PC Game Pass connector: installed games are read from the Windows apps and start without opening the Xbox app.
- Quiet start of the store is used where the store supports it (Steam, Epic); the EA app and Ubisoft Connect have none.

### Fixed
- A Steam folder that cannot be reached (disk not connected, registry not readable, library not readable) is reported as a scan error instead of "no games", so Steam games no longer leave the library.
- Launch errors of games started from the sidebar are shown in the sidebar.
- A store that cannot be read, or a drive that is not connected, no longer makes games leave the library.
- Emulator downloads from GitHub are checked against the published SHA-256.
- A game that fails to start now shows the reason.
- Steam, Epic and GOG games no longer installed leave the library (play time and profile are kept).
- A store that fails to scan no longer stops the others.
- Play time is saved while the game runs, not only when it closes.

### Changed
- Removing the GPU preference no longer depends on the Windows language; emulator titles are matched without language-specific words.
- Borderless window setting moved from the overlay header to the 3D settings (new `Window` tab), available in the game page and in the overlay 3D panel, for any graphics card.
- Overlay: the battery charging emoji is replaced by an SVG bolt that follows the theme.
- The whole repository is now in English (code, comments, messages, scripts, documents). Italian lives only in the dictionaries `locales/it.ts`, `srv.ts` and `nv.ts`; the daemon and shell messages are translated for Italian users from `srv.ts`.
- The language-badge script and workflow now have English names: `scripts/languages.ps1` (parameter `-Publish`) and the `Languages` workflow; the bar image is `assets/languages.svg`.

### Added
- `scripts/check-english.mjs` and an «English only» CI job that fail when Italian appears outside the dictionaries.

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
