# 🔭 SCANNER.Scanalyze

**Wiki:** [Documentation/README.md](Documentation/README.md) — principles, architecture, delivery.

The **Scanalyze** screen of [SCANALYZER.Like.audio](../README.md), described as one
window of the APK.audio OS. This repository holds no code: it is one file,
`display.json`, that names the screen and points at the Scanalyzer build which draws it.

Repository: `LikeDotAudio/APK.softapp.SCANNER.Scanalyze`, registered as the submodule
`SCANNER.Scanalyze` in `SCANALYZER.Like.audio/.gitmodules`.

## What the screen does

The screen itself is the `scanalyze` tab of the Scanalyzer web front
(`SCANALYZER.Like.audio/Web_Front/src/components/ScanalyzeTab/ScanalyzeTab.tsx`):

- You pick a folder. The tab lists what is in it before reading anything, counts the
  audio files the engine can decode, and counts the `.PEAK` sidecars already beside them.
- A `.PEAK` sidecar stamped with the current analyzer version is absorbed as-is; a missing,
  older or unreadable one means that file is analyzed.
- Analysis runs in the `wasm_analyzer` WebAssembly engine, one Web Worker per
  `navigator.hardwareConcurrency` (`Web_Front/src/wasmWorker.ts`).
- Each finished file writes its own `.PEAK` sidecar beside the audio (where the browser
  offers the File System Access API), and the folder root gets
  `sample_cloud_manifest.json` covering the whole folder.
- In a browser, results are also posted in batches to `./api/upload_peak.php`, and the
  tab shows the stored, skipped and error counts the server answers with. **Load from
  database** reads `./api/get_peaks.php`. In the Tauri desktop build the tab hands the
  scan to `TauriScan.tsx` and uploads nothing itself.

## How the OS opens it

`display.json`'s `app` frames the shared build with one screen selected:

```
APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/scanalyze
```

`?solo=1` is the contract in `Web_Front/src/soloWindow.ts`: draw this one screen with no
tab strip, and ask the shell to open a sibling window, such as the Examiner, instead of
switching tabs. The shell answers through `{ apkos: 'scanalyzer', … }` messages on the
parent frame, handled by `APK:OS/Scanalyzer/hand-off/scanalyzer-hand-off.js`, which maps
`scanalyze` to the display id `Scanalyzer_Scan`.

The window in the OS menu comes from `APK:OS/Scanalyzer Scan/display.json`: same id,
name, icon, group and `app`. `list_displays()` in
`APK:PODS/POD.THIN/WEB.OsApi/SRC/server.py` reads only `APK:OS/*`. The Softapps walker
(`walk_project()`) stops at `SCANALYZER.Like.audio`, because its `display.json` names an
`entry` (`Web_Front/desktop.py`) that marks it as an application, so it never reaches this folder. No reader in the tree loads this repository's
`display.json` today; it is a description of the screen, kept next to the suite.

## The manifest

| Key | Value | Read by |
|---|---|---|
| `id` | `Scanalyzer_Scan` | the hand-off map, the OS display of the same id |
| `name`, `icon` | Scanalyze, 🔭 | — |
| `group`, `subGroup`, `stage` | Scanalyzer, `1 · Scan`, `10` | — |
| `kind`, `class` | `web`, `execution` | — |
| `app` | the solo URL above | — |
| `arraysIn` | `folder_file_handles` | nothing in the tree; describes the picked folder |
| `dataOut` | `peak_records`, `corpus_summary` | nothing in the tree; describes the `.PEAK` records and the manifest |
| `dataChannels` | `APK.audio/Gui/Display/Scanalyzer_Scan`, `apkos/scanalyzer/handoff` | nothing in the tree; the first is the display's `topic`, the second names the `postMessage` hand-off, not a bus topic |
| `topic` | `APK.audio/Gui/Display/Scanalyzer_Scan` | — |
| `autostart` | `false` | — |

## Build, run, test

There is nothing to build here. The screen is built with the web front
(`SCANALYZER.Like.audio/Web_Front`, `npm run build` into `dist/`); see that README.
The only check this repository supports is that the manifest parses:

```bash
python3 -m json.tool display.json
```

## Philosophy

- **One build, many windows.** The screen is not a copy of the Scanalyzer. It frames the
  shared `dist/` with `?solo=1#/scanalyze` (`display.json` `app`,
  `Web_Front/src/soloWindow.ts`).
- **Push sideways, not inward.** In solo mode a screen asks the shell to open the next
  window rather than swapping its own contents under a title that no longer matches
  (`Web_Front/src/soloWindow.ts`, `APK:OS/Scanalyzer/hand-off/scanalyzer-hand-off.js`).
- **The result lives next to the data.** Each file's analysis is a `.PEAK` sidecar beside
  the audio, written as it finishes, so a stopped scan has already kept its work
  (`ScanalyzeTab.tsx`, `startAnalysis`).
- **Never redo identical work.** A sidecar from the same engine version is absorbed, not
  recomputed. A stale or unreadable one is recomputed, never trusted (`ScanalyzeTab.tsx`,
  `discover` and the chunked sidecar read).
- **Look before reading.** The folder is counted from file handles before any bytes are
  read, so a 40k-file library draws at once instead of hanging (`ScanalyzeTab.tsx`,
  `discover`).
- **Report the outcome, not the attempt.** An upload batch checks `res.ok` and shows the
  stored and skipped counts the server returns, and its error, instead of firing and
  forgetting. This is *refusal over fabrication* applied to a database write
  (`ScanalyzeTab.tsx`, `flushDbBatch`).
- **One stack per repo.** This screen is its own repository and submodule, never folded
  into the suite (`SCANALYZER.Like.audio/.gitmodules`).

## Roadmap

There is no `Documentation/Plans` here. Plans for the Scanalyzer are cards in
`APK:Documentation/🛣Roadmap/roadmap.htm`.

## Licence

MIT, as the rest of APK.audio.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
