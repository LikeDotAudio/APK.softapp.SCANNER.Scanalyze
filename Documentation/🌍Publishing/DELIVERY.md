# Delivery — SCANNER.Scanalyze

- **Build:** none. The screen is built with SCANALYZER.Like.audio's `Web_Front`
  (`npm run build`, and in the APK.audio root CI `npx vite build --base ./`).
- **Ships:** as part of the `PODS/POD.THIN/Softapps` tree — the APK.audio root `ci.yml` deploy
  to apk.audio and the WEB.Frontend-Assets image (`COPY ["PODS/POD.THIN/Softapps", …]`). The
  live window is the Scanalyze window on apk.audio, which the OS builds from
  `OS/Scanalyzer Scan/display.json`.
- **Test:** `python3 -m json.tool display.json` (the wiki's [SMOKE](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md) result).
- **Not automated:** no workflow in this repo; nothing checks this `display.json` against the
  OS copy, so the two drift unnoticed.
