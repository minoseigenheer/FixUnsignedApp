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

1. Download **`FixUnsignedApp.zip`** from the [latest release](../../releases/latest) and unzip it, **or** clone this repo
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

## Disclaimer

This tool is provided **as-is**, without warranty of any kind. By using **Fix Unsigned App** or any app signed with it, you accept full responsibility for any consequences. The author takes no responsibility for:

- Damage to your system, data, or files
- Security risks arising from running unsigned or re-signed applications
- Any harm caused by apps that were fixed or signed using this utility

Always verify the source and integrity of any application before running it. Use at your own risk.

## License

MIT
