# vCleanup - Version history

All notable changes to vCleanup. Newest first.

## 1.0.5 - 2026-12-07
### New
- Daily update task: with silent install on, the "vCleanup Update" task installs new versions once a day (about 13:00) even when vCleanup is not running - runs later if the PC was off, only on AC power and with a network connection
- The task is created and removed with the silent-install switch, and removed when vCleanup is uninstalled

## 1.0.4 - 2026-12-07
### New
- Silent auto-install (Settings > Updates): updates are downloaded and verified in the background, then installed while vCleanup runs in the tray or when you close it - never during a scan or clean
- A "vCleanup updated" tray message after a background update; the update check also runs while vCleanup is in the tray
### Improved
- The update setup is checked again (size and SHA-256) right before it starts

## 1.0.3 - 2026-12-07
### New
- What's New page: the full version history inside the app, opened automatically after an update
- User Guide: complete offline guide with screenshots (F1, Help button, About page) plus a PDF copy
- Online User Guide and changelog on GitHub
### Improved
- Wider file names in the Junk Cleaner and Privacy preview list

## 1.0.2 - 2026-12-07
### New
- Settings page: start with Windows (no UAC prompt at sign-in), tray icon, minimize or close to the tray
- Desktop and Start menu shortcut switches
- Accent colours (Teal, Blue, Purple, Pink, Orange, Green) and choice of start page
- Low disk space alert from the tray icon
- History retention (30 days to forever) and Reset settings
### Fixed
- Updates now come from the correct GitHub repository (kpvairam/vCleanup)

## 1.0.1 - 2026-12-07
### New
- About page: developer, version, features and update controls
- Automatic updates from GitHub Releases, signed and checksum-verified before they run
### Fixed
- The app did not open ("System.Windows.Style is not a valid value for property Foreground")
- Developer name "Vairamuthu" in the file properties and installer

## 1.0.0 - 2026-12-07
### New
- First release
- Junk Cleaner: Windows temp, caches, crash dumps, Windows Update leftovers, browser caches (Chrome, Edge, Brave, Vivaldi, Arc, Firefox), developer and app caches
- Analyze first: every file listed before anything is removed, with Safe / Review / Caution badges
- Privacy cleaner: browser history and cookies, recent files, jump lists, Run and search history, clipboard, DNS cache
- Startup Apps manager, Uninstaller with leftover scan, Registry cleaner with .reg backups
- Large Files and Duplicate finder, Disk Health (SMART health, temperature, wear)
- Scheduled Auto Clean and History & Undo
