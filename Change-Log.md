# Change Log

This page lists changes and improvements made to Center Cursor on Screen.

---

## Version 1.3.0 (20 February 2023)

### Changes

#### System Tray

* Added **Copy Display Monitor Info to Clipboard**.
* Monitor coordinate information can now be copied directly to the clipboard.

#### Monitor Thumbnails

* Monitor thumbnails are now updated when the application window is resized.

---

## Version 1.2.0 (7 November 2022)

### Changes

#### Hotkeys

* A popup notification is now displayed if one or more hotkeys cannot be registered.
* This helps identify conflicts with other applications using the same keyboard shortcuts.

---

## Version 1.1.0 (3 November 2022)

**Important:**
Due to issues with the previous installer, uninstall the existing version before installing this release.

### Application

* New application icon.
* Application limited to a single running instance.

  * This resolves issues with re-registering hotkeys.
* Hotkeys updated:

  * `CTRL + ALT + 1`
  * `CTRL + ALT + 2`
  * `CTRL + ALT + 3`
  * `CTRL + ALT + 4`
* Number pad keys can now also be used.
* Updated About window.

### Installer

* Installer now defaults to the x64 Program Files folder.

* Installation logs are now saved in:

  `%programdata%\Center Mouse on Screen\Installation Logs`

* Installer detects if the application is already running and stops.

* Installer offers to automatically start the application when the user logs in.

* Installer offers to launch the application after the installation has finished.

### System Tray

* Added a new context menu to the system tray (Notification Area).

Available options:

* About
* Automatically Start
* Display Monitor Coordinate Info
* Exit

---

## Version 1.0.0 (20 June 2022)

### Initial Release

* First public release of Center Cursor on Screen.
* Move the mouse cursor to the center of a selected monitor using global hotkeys.
* Support for multiple monitors.
* Minimize to the system tray.
