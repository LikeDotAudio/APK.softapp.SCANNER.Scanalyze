# Architecture — SCANNER.Scanalyze

## What is here

`display.json` and this wiki. No code, no build.

| Key | Value | Meaning |
|---|---|---|
| `id` | `Scanalyzer_Scan` | the display id the OS hand-off map uses for `scanalyze` |
| `group` / `subGroup` / `stage` | Scanalyzer / `1 · Scan` / `10` | menu placement (stage 10, Device Under Test) |
| `kind` / `class` | `web` / `execution` | a framed web page that runs work |
| `app` | `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/scanalyze` | the Scanalyzer build, one screen |
| `arraysIn` / `dataOut` | `folder_file_handles` / `peak_records`, `corpus_summary` | what the screen takes and makes |
| `dataChannels`, `topic` | `APK.audio/Gui/Display/Scanalyzer_Scan`, `apkos/scanalyzer/handoff` | the display topic; the `postMessage` hand-off (not a bus topic) |

## How the screen works

The screen is the Scanalyzer's `scanalyze` tab
(`SCANALYZER.Like.audio/Web_Front/src/components/ScanalyzeTab/ScanalyzeTab.tsx`): pick a
folder, count audio and `.PEAK` sidecars, reuse sidecars from the current engine version,
analyse the rest in `wasmWorker.ts` workers, write a `.PEAK` beside each file. The suite's
[architecture page](../../../Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/ARCHITECTURE.md)
has the full flow.

## How it is opened

The OS menu entry comes from `PODS/POD.THIN/OS/Scanalyzer Scan/display.json` (same `id` and
`app`), not from this file — see [PRINCIPLES](../%F0%9F%8F%9BPhilosophy/PRINCIPLES.md),
*Where it breaks these*.

Check: `python3 -m json.tool display.json`.
