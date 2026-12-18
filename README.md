# Omarchical Impulse — Clock

The original Illogical Impulse clock in Omarchy: horizontal time/date, the
original stacked vertical clock, and the original hover popup with full date,
system uptime and up to five pending tasks from the shared ii profile.

Plugin ID: `omarchical-impulse.clock`.

## Install and update

Install [Omarchical Impulse Runtime](https://github.com/tslove923/omarchical-impulse-runtime)
first. **Control Center is optional**; clock-only use does not take notification
ownership or start quick settings or night light.

```sh
./bin/install
```

This migrates `trevor.ii-clock` in place, preserving its bar section, index and
inline settings (`format`, `dateFormat`, `showDate`). Otherwise it adds the clock
to `centerEnd`. The upstream presentation has no ISO-week suffix. No unrelated
bar settings, tasks or profile data are overwritten. The old checkout and a
configuration backup remain available.

Run `./bin/install` again after pulling clock/runtime updates. It restarts both
QML engines and verifies the running source identity; rescan alone is insufficient.
`./bin/uninstall` removes only this clock and retains the runtime and other elements.

## Behavior and architecture

The Omarchy adapter reserves space and sends per-screen geometry/settings to the
shared runtime. The upstream `ClockWidget.qml`, `VerticalClockWidget.qml` and
`ClockWidgetPopup.qml` provide the actual UI. Minimal, hash-locked compatibility
properties preserve per-widget formats and position the upstream popup next to
the native surface on each bar edge. The popup uses original Todo and DateTime
services, not generated sample content. Clock hover receives native pointer input;
physical drag interactions remain unverified.

The clock follows fullscreen/bar hiding, expires stale geometry, and swaps
original renderers on orientation changes. Fonts and colors retain upstream ii's
presentation. The vertical layout is wider internally than some narrow host bars;
long custom date formats may extend beyond a narrow side-bar slot.

## Verification

```sh
bash tests/wrapper-smoke.sh "$PWD" /path/to/omarchy/shell
python3 ../omarchical-impulse-runtime/tests/verify-source.py
python3 ../omarchical-impulse-runtime/tests/clock-smoke.py
python3 ../omarchical-impulse-runtime/tests/clock-popup-smoke.py
```

Private profile/bus tests cover clock-only selection, existing notification-owner
coexistence, repeated orientation changes, custom formats, popup edges, and actual
surface hide/restore. Synthetic hover verifies popup construction without moving
the user's pointer. Physical hover and multi-monitor hotplug are separate checks.
