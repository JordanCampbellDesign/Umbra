# Changelog

## Unreleased

- LG UltraFine and other Apple-protocol monitors: a monitor that wakes with its screen black now turns back on. Before, macOS could still report the old brightness while the backlight was off, and Umbra sent that same value again, which changed nothing. Umbra now steps the brightness by 1% and back after launch, wake, screen wake, reconnect and BlackOut restore, so macOS sends a real update to the monitor.

## 1.0.6

- BlackOut: a monitor that Umbra disconnected now comes back after Umbra quits, crashes or updates. Before, Umbra could forget the monitor at launch, and macOS could not find it either. Umbra now keeps the monitor on its list until the monitor is back online, and retries for about 10 seconds at launch. "Turn all displays back on" also tries again.
- BlackOut: a display turns back on with the same method that turned it off. Before, a monitor put in standby with the DDC power hotkey could stay in standby when you turned it on from the menu.

## 1.0.5

- Sync mode: if macOS "Automatically adjust brightness" is on, the menu and Settings > Modes now say so. That setting lets the light sensor change the built-in display, and Sync copies the change to every monitor. The notice has a button that opens Displays settings.
- Settings > Modes > Sync > "Monitors ignore auto-brightness" (also a button in the notice): monitors stop following the light sensor's changes to the built-in display. Changes you make with Umbra's sliders or the brightness keys still sync. Changes from Control Center don't sync while this is on, because Umbra can't tell them apart from the sensor's.

## 1.0.4

- Settings > General > Appearance: keep Umbra's windows light or dark, or match macOS (the default).
- `UMBRA_DEMO=1 umbra render <folder>` draws the screenshots with an example desk, in light or dark (`UMBRA_DARK=1`), without changing your settings.

## 1.0.3

- Umbra now notices when a monitor ignores its changes. If the monitor still reports its old brightness after a change, the menu says so and offers software dimming. If the monitor can't report its brightness at all, Umbra asks once whether the screen changed and remembers your answer. Found on a Samsung C27F390 connected over HDMI.
- `umbra set <display> method auto|ddc|gamma|appleNative|network` picks how Umbra controls a display.
- `umbra state` shows whether Umbra has the Accessibility permission, which the brightness and volume keys need.
- The UI test script clears the last run's results first, so it runs more than once.

## 1.0.2

- Optional, anonymous monitor diagnostics (off by default) to help fix monitors that don't work, and "Report a problem with a monitor", which opens a pre-filled GitHub issue.
- VoiceOver: icon-only buttons (Settings, Quit, each display's power button, mute) have spoken names, and sliders read as "Brightness, 51 percent".
- Fix: monitors whose range isn't 0 to 100 (for example 0 to 255) couldn't reach full brightness. Umbra now learns each control's range when a monitor connects, and Settings > Displays has a manual override.
- Fix: after a fast slider drag, slow monitor firmware could stay on an older brightness than the slider shows. Umbra now re-sends the final value once the drag ends.
- Fix: an external monitor could come back without DDC control after a wake or reconnect. Umbra now checks again for a few seconds.
- Fix: Umbra could give an unrelated screen another monitor's DDC link. Links now need a matching vendor or product unless the pairing is certain.
- Tested against a DDC monitor simulator, a zoo of 2,000 simulated monitors, and virtual screens, so fixes are checked without the monitor.

## 1.0.1

- Away mode: after no input for a time you choose, screens fade down, then turn black, while the Mac stays awake. Any input wakes them. Options to leave one screen on, wait for video, and put DDC monitors in standby. `umbra away now|off|status`.
- Fix the BlackOut hint in Settings, which named the wrong hotkey for turning displays back on.
- Sync mode listens for brightness changes instead of checking twice a second, so Umbra wakes the Mac far less often while idle.
- Smaller download: the app is 3.1 MB (was 5.8 MB) and the DMG is under 1 MB (was 2.1 MB).
- `umbra state` prints the app's state as JSON, and `umbra set <display> offset <value>` sets the Sync offset.

## 1.0.0

First public release.

- Brightness, contrast, volume, mute, input, and power for external monitors over DDC on Apple Silicon.
- Apple Native control for the built-in display and Apple displays, software dimming for everything else, and a network relay option.
- Adaptive modes: Manual, Sync, Location, Clock, and Sensor. Umbra remembers the mode for each desk setup.
- BlackOut to turn screens off and on, FaceLight, Night Mode, Cleaning Mode, sub-zero dimming, and XDR Brightness.
- Screen arrangement with a 15-second undo.
- Siri and Shortcuts actions, Control Center and menu bar controls, a CLI, and `umbra://` links.
- Spring-based fades: each change of target adds one closed-form spring, so fades never jump.
- Scroll over the menu bar icon, or hold ⌃⌥ and scroll, to change brightness.
- Main window, welcome screen, and explanations before every permission prompt.
