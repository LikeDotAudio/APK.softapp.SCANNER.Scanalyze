# Principles — SCANNER.Scanalyze

This repository is one manifest, `display.json`, describing the Scanalyze screen of
SCANALYZER.Like.audio as a window of the APK.audio OS. Ecosystem rules are in the APK.audio
root `Documentation/🏛Philosophy/` (`Soft Apps/readme.Soft Apps.md`); cited, not copied.

## 1. One build, many windows

The screen is not a copy of the Scanalyzer: `display.json` `app` frames the shared build with
`?solo=1#/scanalyze`. What `?solo=1` means is defined once, in the Scanalyzer's
`Web_Front/src/soloWindow.ts`.

## 2. Push sideways, not inward

A solo window asks the shell to open the window that owns the next screen instead of
switching its own tab (`soloWindow.ts` `handOffToWindow`; the OS side is
`OS/Scanalyzer/hand-off/scanalyzer-hand-off.js`, which maps `scanalyze` to the display id
`Scanalyzer_Scan`, the `id` here).

## 3. One stack per repo

The screen is its own repository, registered as a submodule in
`SCANALYZER.Like.audio/.gitmodules`, and listed in the suite's `06_SCANNERS/` hub by symlink.

## Where it breaks these

- **Nothing reads this `display.json`.** `list_displays()` in `WEB.OsApi/SRC/server.py` reads
  only the OS folder, and `walk_project()` stops at `SCANALYZER.Like.audio` because its
  `display.json` names an `entry` (`Web_Front/desktop.py`) that marks it as an application. The window the OS draws comes from
  `OS/Scanalyzer Scan/display.json`, a second copy that has drifted: it lacks `arraysIn`,
  `dataOut` and `dataChannels` and carries a different `description`. Which copy is the
  source is an open owner decision.
