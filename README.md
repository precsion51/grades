# Grades

A course average planner: terms in a sidebar, courses with credits and weighted
categories, a cumulative breakdown, a what-if projection and hide toggles.
Built with [Blood](https://github.com/anomalyco/blood) and `pkg/ui`.

## Build

    blood pkg lock
    blood check
    blood build grades.main -o ~/.local/bin/grades

Needs Blood 0.0.26, clang 19+, and the Linux desktop libraries the ui package
uses (wayland, xcb, xkbcommon, harfbuzz, freetype, fontconfig, dbus) plus
wgpu-native v29.

## Data

The app reads and writes `~/.local/share/grades/grades.txt`.

## License

MIT — see LICENSE.
