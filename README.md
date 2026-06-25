# scoop-codexbar

[![Tests](https://github.com/dontcallmejames/scoop-codexbar/actions/workflows/ci.yml/badge.svg)](https://github.com/dontcallmejames/scoop-codexbar/actions/workflows/ci.yml)
[![Excavator](https://github.com/dontcallmejames/scoop-codexbar/actions/workflows/excavator.yml/badge.svg)](https://github.com/dontcallmejames/scoop-codexbar/actions/workflows/excavator.yml)

A [Scoop](https://scoop.sh) bucket for [CodexBar](https://github.com/dontcallmejames/CodexBar-Windows) — a Windows 11 system-tray app that shows your AI coding-provider usage (Codex, Claude, Cursor, Gemini, GitHub Copilot) at a glance. Tokens never leave your machine.

## Install

```pwsh
scoop bucket add codexbar https://github.com/dontcallmejames/scoop-codexbar
scoop install codexbar
```

This installs the portable build and adds a **CodexBar** Start Menu shortcut.

## Updating

```pwsh
scoop update codexbar
```

Updates are managed by Scoop. CodexBar's in-app **Install update** button installs a separate, non-Scoop copy into `%LOCALAPPDATA%\Programs\CodexBar` — if you installed via Scoop, ignore that button and update with `scoop update` instead.

## Uninstall

```pwsh
scoop uninstall codexbar
```

Your settings live in `%APPDATA%\CodexBar` and are left untouched by install and uninstall.

## Notes

- 64-bit Windows only.
- The manifest tracks new stable releases automatically (Scoop `checkver` plus the Excavator action); pre-release builds are ignored.
- App source and issues: [dontcallmejames/CodexBar-Windows](https://github.com/dontcallmejames/CodexBar-Windows).
