# Fix Unsigned App

A minimal macOS drag-and-drop utility that fixes unsigned or quarantined `.app` bundles in one click — no Terminal required.

## The Problem

Apps downloaded outside the Mac App Store are often blocked by macOS Gatekeeper with errors like:

- *"App can't be opened because it is from an unidentified developer"*
- *"App is damaged and can't be opened"*
- Code signature invalid crash on launch

## What It Does

Drop any `.app` onto **Fix Unsigned App** and it runs three fixes automatically:

| Step | Command | Why |
|------|---------|-----|
| 1 | `xattr -d com.apple.quarantine` (recursive) | Strips the quarantine flag macOS sets on downloaded files |
| 2 | `chmod -R u+rwX` + `chflags -R nouchg` | Ensures all files are writable before re-signing |
| 3 | `codesign --force --deep --sign -` | Applies a local ad-hoc signature so macOS accepts the bundle |

A single confirmation dialog is shown before anything runs. No password required.

## Usage

**Drag & drop** — drag your `.app` onto `FixUnsignedApp.app` in Finder.

**Double-click** — opens a file picker so you can browse for the app.

## Installation

1. Download or clone this repo
2. Move `FixUnsignedApp.app` to `/Applications` or keep it on your Desktop
3. First launch: right-click → **Open** (to bypass Gatekeeper for *this* utility itself)

## How It's Built

A plain shell script wrapped in a minimal macOS `.app` bundle — no Xcode, no dependencies, no runtime required.

```
FixUnsignedApp.app/
└── Contents/
    ├── Info.plist          # declares .app as accepted document type (drag-and-drop)
    ├── MacOS/
    │   └── FixUnsignedApp  # the shell script
    └── Resources/
        └── AppIcon.icns    # generated with Pillow + iconutil
```

## License

MIT
