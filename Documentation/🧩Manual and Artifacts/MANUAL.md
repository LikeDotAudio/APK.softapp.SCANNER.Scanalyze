# SCANNER.Scanalyze user manual

## Purpose
This repository is a pointer. It once held a manifest for the **Scanalyze** screen. The project retired the manifest.
The screen is now the **Scanalyze** tab of the Scanalyzer application.

## Before you start
- You need a folder of sound files, or use the public demo pack in the application.

## Start
1. Open the **Scanalyzer** application.
2. Select the **SCANALYZE** tab.
3. Select **Scan a New Directory...** to pick your folder.
4. Or select **Sample samples for sampling** to load the demo pack.
5. Wait for the scan to complete.

## The screen
![Scanalyze tab shown on its own](../📸Shots/scanalyze-solo.png)

The picture shows the tab opened on its own with `?solo=1#/scanalyze`.

| Part | Function |
|---|---|
| Scan buttons | Read a folder and measure each sound file. |
| Demo button | Loads 30 music and 30 effect records from the sample pack. |
| Footer | Plays, downloads and examines the selected sample. |

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| This folder has no tile | It has no manifest | Open the Scanalyzer application. |
| The screen shows a 404 page | The web front is not built | Ask the operator to build the web front. |
| "Cloud Database: Offline" | No database answers | Continue. Local scans do not need the database. |

## Limits
- This repository holds no code. The Scanalyzer repository holds the screen.
