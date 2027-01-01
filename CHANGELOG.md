# Changelog — Loca (app)

The Loca macOS app, installed with `brew install --cask loca`. The engine (`loca-engine`)
has its own changelog at <https://github.com/idonuntius/loca-engine/blob/main/CHANGELOG.md>.

## 0.1.2 — 2027-01-01

- **Fixed:** error messages at the bottom of the window disappeared after a few seconds (or
  almost immediately), before the cause could be read. Errors now stay until you close them
  with ×, and their text can be selected and copied. Confirmations still fade out on their own.
- Teleporting on iOS 27 devices needs `loca-engine` 0.1.4 or newer (`brew upgrade loca-engine`,
  or use **Update** in the app when offered).

## 0.1.1 — 2026-10-15

- **Fixed:** clicking the map did nothing on macOS 26 (only double-click zoom worked), so no
  point could be selected. A single click now drops the selection pin again.
- **Added:** when a newer `loca-engine` is published, Loca offers **Update** at the top of its
  window, runs the Homebrew upgrade, and restarts the engine.
- The app now reports its real version (it showed `1.0` before).

## 0.1.0 — 2026-10-05

- First public release.
