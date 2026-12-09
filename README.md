# Desktop Standards

💻 Checklist for building desktop applications (Electron on macOS) that look and behave the same, app after app.

---

If you're missing answers to questions like:

- What should every desktop app have before the first release?
- Where does my app keep its files, and can the user get rid of them?
- Which web habits break the feel of a native app?
- How do I test the app without windows popping up on my screen?

---

## Table of Contents

- [Settings](#settings)
  - [Open at login](#open-at-login)
  - [Data](#data)
  - [Uninstall](#uninstall)
  - [About](#about)
- [Window and Top Bar](#window-and-top-bar)
- [Native Feel](#native-feel)
- [Controls](#controls)
- [Testing](#testing)
- [Packaging](#packaging)
- [README](#readme)
- [Demo](#demo)

## Settings

Settings are a separate view with its own route, not a modal. Every app has the three sections [Data](#data), [Uninstall](#uninstall) and [About](#about), in this order, at the bottom of the settings view. An app that can start with the system has the [Open at login](#open-at-login) option above them.

### Open at login

- [ ] The option is called **Open at login** (Polish UI: **Uruchamiaj przy logowaniu**), never "Launch at login", "Start at login", "Autostart" or "Start with the system", and with no explanation in parentheses. It is a checkbox in a **General** section (Polish: **Ogólne**) of the settings, above Data.
- [ ] A menu bar app (no window of its own, only a tray icon) turns it on at its first launch and leaves a marker in the data folder, so turning it off sticks. An app with a main window keeps it off until the user turns it on.
- [ ] The checkbox shows what the system reports (`app.getLoginItemSettings().openAtLogin`, Tauri: `plugin-autostart` `isEnabled()`), read again when the window gets the focus, because the user can also turn it off in System Settings > General > Login Items.
- [ ] Works only in the packaged app (`app.isPackaged`): a development run would register Electron's own bundle. There the checkbox is disabled with a note (_"Available only in the installed app."_) and the main process refuses to change anything.
- [ ] Every app that can start with the system lets the user turn it off. Registering at every start without the option is not allowed.
- [ ] Uninstall turns it off, so no login item is left pointing at a deleted app.
- [ ] An e2e test checks that a development run shows the checkbox disabled and never calls `setLoginItemSettings`.

### Data

- [ ] One sentence that says where the data lives and in which format (e.g. _"Everything stays on this computer, in plain JSON files."_).
- [ ] A list of **every** place the app leaves on disk, each on its own row:
  - the app bundle (`/Applications/<App>.app`),
  - the data folder (`~/Library/Application Support/<App>`, Electron's `userData`),
  - the preferences file (`~/Library/Preferences/<bundle id>.plist`),
  - caches, logs and anything else the app writes.
- [ ] Paths are shortened with `~` instead of the full home directory.
- [ ] Each row has a **Show in Finder** button (`shell.showItemInFolder`).
- [ ] The main process only reveals paths from its own list; any other path from the renderer is refused.
- [ ] Rows that do not exist on this machine (e.g. no bundle in a development run) are hidden.

### Uninstall

- [ ] One sentence that says what goes away (e.g. _"Moves the app with its data, settings and caches to the Trash, in one dated folder, and quits."_).
- [ ] A red, outlined **Uninstall…** button with a native confirmation dialog (`dialog.showMessageBox`, Cancel as the default button).
- [ ] Every place from the [Data](#data) list is moved to the Trash (`shell.trashItem`), gathered in **one dated folder**, so the Trash shows a single item.
- [ ] [Open at login](#open-at-login) is turned off before the files go.
- [ ] The app quits right after. Chromium writes into `userData` once more while quitting, so a detached process removes what reappears after the app exits.
- [ ] Works only in the packaged app (`app.isPackaged`); a development run refuses.
- [ ] With an isolated data folder (tests, screenshots) the system locations of the real install are never touched.

### About

- [ ] **Version** from `package.json` (`app.getVersion()`), shown with a `v` prefix (`v0.1.0`), the same as in the top bar.
- [ ] **Build**: short commit hash and commit date, `0bd0b23 (2026-11-12 16:31)`, in local time. The hash alone is not enough: the date tells at a glance how old the installed build is. Without git (a source archive) only the hash, or `unknown`.
- [ ] The packaged app reads the build from a `build-info.json` file written before packaging (`predist` script); a development run asks `git log -1`.
- [ ] Tauri: `build.rs` asks git and passes the hash and the commit time (Unix seconds, `git log -1 --format=%ct`) to the app with `cargo:rustc-env`; the backend returns both, the page formats the date in local time.

## Window and Top Bar

- [ ] Hidden title bar (`titleBarStyle: 'hidden'`) with `trafficLightPosition` centered vertically in the top bar.
- [ ] The top bar is **40 px** high and identical on **every** page, subpages included.
- [ ] The app icon (the same one as the Dock icon, not a generic placeholder) sits in the top bar **right before the app name**, about 20 px, decorative (`alt=""`), inside the `h1` with the name.
- [ ] The app version is always visible in the top bar, **right after the app name, on the left** always with a `v` prefix (e.g. `Acme v0.1.0`, muted text), never among the actions on the right.
- [ ] Everything in the top bar is centered vertically: logo, app name, version, navigation and actions share one middle line (`align-items: center`, never `baseline`). An end-to-end test checks that each element's vertical center is within 1 px of the bar's middle.
- [ ] The logo in the top bar is the only `h1`; page titles are `h2`.
- [ ] Cards in one row align their headers and action buttons on the same line; controls share one height.
- [ ] Side panels never scroll horizontally: long text is cut with an ellipsis (`min-width: 0` + `text-overflow: ellipsis`) or wraps. `<fieldset>` needs `min-inline-size: 0`.

## Native Feel

A desktop app is not a web page. A web version of the same app keeps Tab and `:focus-visible` for accessibility.

- [ ] **⌘,** opens the app's settings view from anywhere in the app (also as the "Settings…" item with that accelerator in the app menu).
- [ ] **?** (outside text fields) opens a shortcuts cheat sheet: a native `<dialog>` opened with `showModal()` that lists every shortcut of the app; Esc closes it and returns focus. This is the one allowed modal.
- [ ] **Tab** does not move between controls (a global `keydown` listener with `preventDefault` for Tab).
- [ ] No focus rings after a click (`outline: none` on `:focus` and `:focus-visible`); text fields and selects show focus with their border color.
- [ ] Dates use ISO format only: `YYYY-MM-DD`, `YYYY-MM-DD HH:mm` (24 h). No `toLocaleDateString`.
- [ ] Notifications, if any, are checked in the signed build (see [Packaging](#packaging)).

## Controls

- [ ] A refresh or fetch action keeps its verb while working: _Refresh_ becomes _Refreshing…_ (English `-ing`), _Odśwież_ becomes _Odświeżanie…_ (Polish noun). Always `…`, never `...`. Also in tray menu items.
- [ ] While working the control is `disabled` and `aria-busy="true"`; its icon, if any, spins; an icon-only button also updates `aria-label` and `title`.
- [ ] Every `<select>` uses one shared class with `appearance: none`, its own SVG arrow (`background-position: right 10px center`), `padding-right` of about 28 px and the same height as buttons and text fields. The native macOS arrow sticks to the right edge.

## Testing

- [ ] End-to-end tests with Playwright `_electron`, **always headless**, run locally before every commit and in the `pre-push` hook, not only in CI.
- [ ] Electron has no headless flag: an environment variable set by the test helper (e.g. `<APP>_HEADLESS=1`) gives `show: false`, `backgroundThrottling: false`, `app.dock.hide()` and no tray icon.
- [ ] Tests use an isolated data folder in `tmp/`, never the real `userData`.
- [ ] `npm run ci` runs exactly what the CI workflow runs, and `.husky/pre-push` runs `npm run ci`.
- [ ] Launch the app from scripts with `env -u ELECTRON_RUN_AS_NODE`; a terminal inside an Electron-based editor passes it on and the app exits at once.

## Packaging

- [ ] `npm run install:app` builds the app, quits a running copy, replaces it in `/Applications` and opens it. Run it after every finished change, so the change can be checked by hand in the installed app before deploy and release.
- [ ] Ad hoc signing at least (`"identity": "-"`). An unsigned app gets no notifications on macOS.
- [ ] Native binaries shipped in dependencies (e.g. `ffmpeg-static`) are unpacked from `app.asar` and resolved under `app.asar.unpacked`.
- [ ] The preload script only requires `electron`, `events`, `timers` and `url` (the renderer sandbox). Node work goes to the main process over IPC.
- [ ] Persistent zoom: call `setZoomFactor(1)` after `loadFile` if anything changes the zoom.

## README

- [ ] Header in `<div align="center">`: icon (160 px), `h1` with an emoji, bold tagline, one paragraph, badges.
- [ ] Badges, each on its own line: CI, release workflow, version (`github/v/release` for public repos with releases, static for private ones), platforms (linking to `#requirements-`), framework, app-specific ones, MIT license in green. No tooling badges (test runner, linter, TypeScript).
- [ ] Screenshots showing the app as it looks today, refreshed with every UI change.
- [ ] Screenshots use made-up data only: an isolated `userData` in `tmp/`, stubbed IPC, sample photos. Never real files, paths, logins or emails.
- [ ] Screenshots live in `docs/screenshots/<view>.png` (themed variants `<view>-light.png` / `<view>-dark.png`), never in `screenshots/`, `assets/`, `docs/images/` or the repository root.
- [ ] A banner at `docs/banner.png`: 2560×1280 (2× of the 1280×640 GitHub social preview), under 1 MB.
- [ ] A required `Requirements 💻` section.
- [ ] `Installation 📦` with an `Opening on macOS` subsection (Gatekeeper and `xattr -dr com.apple.quarantine`).
- [ ] Download links point to `releases/latest` with a description of the files, never to a file name with a version number (it breaks with the next release).
- [ ] Technical content (scripts, architecture, testing) lives in `CONTRIBUTING.md`.

## Demo

- [ ] Video or GIF shows the window with its system frame (traffic lights, rounded corners, shadow); `capturePage()` captures neither, so draw them in the composition.
- [ ] A visible cursor travels to each control with easing (`sendInputEvent` `mouseMove` for `:hover` states).
- [ ] The data in the demo makes sense for the app.
- [ ] The recording lives at `docs/demo.gif` (or `docs/demo.mp4`) with the poster at `docs/demo-poster.png`.
- [ ] A static poster cut from the fullest frame links to the GIF.

## License

[The MIT License](https://piecioshka.mit-license.org) @ 2026
