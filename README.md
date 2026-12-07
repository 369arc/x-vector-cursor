# X-Vector Cursor

A minimal eight-point star cursor for your desktop environment.<br>
B/W tone contrast to stay readable on black and white pages.

## Variants

**X-Vector** — white core, black outline. Built for dark desktops; the outline
keeps it readable on light pages.

<p align="center">
  <img src="previews/x-vector-black.png" width="160" alt="X-Vector on black">
  <img src="previews/x-vector-white.png" width="160" alt="X-Vector on white">
  <img src="previews/x-vector-gray.png" width="160" alt="X-Vector on gray">
</p>

**X-Vector-Inverse** — black core, white outline. Built for light desktops;
the outline keeps it readable on dark pages.

<p align="center">
  <img src="previews/x-vector-inverse-black.png" width="160" alt="X-Vector-Inverse on black">
  <img src="previews/x-vector-inverse-white.png" width="160" alt="X-Vector-Inverse on white">
  <img src="previews/x-vector-inverse-gray.png" width="160" alt="X-Vector-Inverse on gray">
</p>

**X-Vector-Meta** — rhombic horizontal and vertical axes, the classic X
diagonals, and an eight-point centre. Built for dark desktops.

<p align="center">
  <img src="previews/x-vector-meta-black.png" width="160" alt="X-Vector-Meta on black">
  <img src="previews/x-vector-meta-white.png" width="160" alt="X-Vector-Meta on white">
  <img src="previews/x-vector-meta-gray.png" width="160" alt="X-Vector-Meta on gray">
</p>

**X-Vector-Meta-Inverse** — the Meta geometry with inverted tones. Built for
light desktops.

<p align="center">
  <img src="previews/x-vector-meta-inverse-black.png" width="160" alt="X-Vector-Meta-Inverse on black">
  <img src="previews/x-vector-meta-inverse-white.png" width="160" alt="X-Vector-Meta-Inverse on white">
  <img src="previews/x-vector-meta-inverse-gray.png" width="160" alt="X-Vector-Meta-Inverse on gray">
</p>

**X-Vector-Link** — rhombic horizontal and vertical axes with the four axial
separators bridged, so the arms meet the centre. Built for dark desktops.

<p align="center">
  <img src="previews/x-vector-link-black.png" width="160" alt="X-Vector-Link on black">
  <img src="previews/x-vector-link-white.png" width="160" alt="X-Vector-Link on white">
  <img src="previews/x-vector-link-gray.png" width="160" alt="X-Vector-Link on gray">
</p>

**X-Vector-Link-Inverse** — the Link geometry with inverted tones. Built
for light desktops.

<p align="center">
  <img src="previews/x-vector-link-inverse-black.png" width="160" alt="X-Vector-Link-Inverse on black">
  <img src="previews/x-vector-link-inverse-white.png" width="160" alt="X-Vector-Link-Inverse on white">
  <img src="previews/x-vector-link-inverse-gray.png" width="160" alt="X-Vector-Link-Inverse on gray">
</p>

**X-Vector-Cross** — only the main horizontal and vertical axes, with no
diagonal arms. Built for dark desktops.

<p align="center">
  <img src="previews/x-vector-cross-black.png" width="160" alt="X-Vector-Cross on black">
  <img src="previews/x-vector-cross-white.png" width="160" alt="X-Vector-Cross on white">
  <img src="previews/x-vector-cross-gray.png" width="160" alt="X-Vector-Cross on gray">
</p>

**X-Vector-Cross-Inverse** — the Cross geometry with inverted tones. Built
for light desktops.

<p align="center">
  <img src="previews/x-vector-cross-inverse-black.png" width="160" alt="X-Vector-Cross-Inverse on black">
  <img src="previews/x-vector-cross-inverse-white.png" width="160" alt="X-Vector-Cross-Inverse on white">
  <img src="previews/x-vector-cross-inverse-gray.png" width="160" alt="X-Vector-Cross-Inverse on gray">
</p>

Preview tiles use a 36×36 canvas: the 28 px cursor plus 4 px breathing room on every side.

## Design

- **28 px** nominal size.
- Four main axes: **24 px** at the 28 px size (2 px margin on every side for the outline).
- Four diagonals: **14 px**.
- `X-Vector`: white **1 px** core; black **1 px** outline.
- `X-Vector-Inverse`: black **1 px** core; white **1 px** outline.
- `X-Vector-Meta`: rhombic axes; **3 px** rhombus core with a **1 px** outline
  at the 28 px size; the centre is an eight-point figure (a 3×3 square plus a
  5 px rhombus). The diagonals stay the classic X.
- `X-Vector-Link`: the same geometry as Meta, with the four axial
  separators bridged by one core pixel. The arms meet the centre and read as a
  compact hub; the diagonals and the outer contour stay unchanged.
- `X-Vector-Cross`: only the two main axes. The diagonal arms are omitted, so
  the cursor is a clean plus/cross at the same 24 px span.
- Meta and Link geometry snap to whole pixels. A rotated 1×1 square is smaller
  than a pixel at 28 px and would average to gray, so the smallest crisp
  rhombus is used instead. No anti-aliasing is applied.
- Linux themes carry both XCursor and hyprcursor data. The hyprcursor SVG is
  built from 1×1 rects on the 28 px grid with `shape-rendering="crispEdges"`
  and `resize_algorithm = nearest`, so Hyprland gets the same crisp pixel art
  without bitmap resampling.
- No centre dot.
- Static XCursor; no motion trail and no per-click animation (XCursor cannot
  receive global mouse-button events).

All eight variants are two-tone cursors. On a matching background one layer
disappears, while the other keeps the star visible. `X-Vector`,
`X-Vector-Meta`, `X-Vector-Link` and `X-Vector-Cross` favor dark desktops; the
four `-Inverse` variants favor light ones. On mid-gray both layers are visible —
the unavoidable compromise of a two-tone cursor.

The text cursor is a three-stripe vertical sandwich, 8 px shorter than the
nominal cursor. `X-Vector` uses black-white-black; the inverse uses
white-black-white. Both survive dark and light input fields.

## Platforms

| Platform | Format | Guide |
| --- | --- | --- |
| Linux | XCursor + native Hyprland hyprcursor | [Linux setup](docs/linux.md) |
| Windows | `.cur` + PowerShell installer | [Windows setup](platforms/windows/README.md) |
| macOS | Mousecape `.cape` | [macOS setup](platforms/macos/README.md) |

X-Vector is native on Linux. Each theme directory contains both the XCursor
tree for GTK, Qt and XWayland and a hyprcursor tree for Hyprland. Hyprland uses
the SVG-based native cursor; the XCursor copy remains the fallback for other
applications. Windows and macOS use converted formats generated from the same
star geometry.

## Release

Current version: **1.3.0** — Linux, Windows and macOS packages, including the
`Meta` family and its `Link` variant.
Older releases are deprecated; use the latest one.
See [CHANGELOG.md](CHANGELOG.md) for details.

## Install

### Linux

The generated XCursor themes are committed, so Python is only needed when
rebuilding.

```bash
git clone https://github.com/369arc/x-vector-cursor.git
cd x-vector-cursor
./install.sh
```

The script installs all eight variants and applies `X-Vector`. To apply the
Meta star:

```bash
./install.sh X-Vector-Meta
```

For the Link variant:

```bash
./install.sh X-Vector-Link
```

For the Cross variant:

```bash
./install.sh X-Vector-Cross
```

For the inverse variants, pass `X-Vector-Inverse`, `X-Vector-Meta-Inverse`,
`X-Vector-Link-Inverse` or `X-Vector-Cross-Inverse`.

For Hyprland, GNOME, KDE Plasma, XFCE, Cinnamon, MATE, generic X11, GTK and
Flatpak instructions, see [docs/linux.md](docs/linux.md).

### Windows

Windows cannot load XCursor themes. Use the generated `.cur` package and the
PowerShell installer: [platforms/windows/README.md](platforms/windows/README.md).

### macOS

macOS needs a Mousecape cape: [platforms/macos/README.md](platforms/macos/README.md).

## Build

Requires Python 3 and `hyprcursor-util` (from the `hyprcursor` package) for the
native Hyprland output.

```bash
./build.sh
```

This regenerates all eight XCursor themes, their native hyprcursor data, and the
Windows/macOS assets in `platforms/`.

## Uninstall

```bash
./uninstall.sh
```

This removes the Linux themes. See the Windows and macOS guides for their
uninstall steps.

## License

MIT. X-Vector is an original cursor design.
