# SCANNER.Scanalyze — retired

**Retired 2026-10-30 (LOOSE-scanner-scanalyze-display-unread, owner's decision).** This repository is kept as a pointer; it holds no manifest and no code. The GitHub repository is kept, never deleted.

Its `display.json` (id `Scanalyzer_Scan`) was read by nothing: the Launch Pad walker stops at `SCANALYZER.Like.audio`, whose own `display.json` names an entry, and the file duplicated the OS display of the same id.

## Where it lives now

- **The window:** the Scanalyzer application (OS display `Scanalyzer`), which opens on its **Scanalyze** tab. The solo window `Scanalyzer_Scan` was removed on 2026-11-11.
- **The screen's code:** the `scanalyze` tab of `SCANALYZER.Like.audio/Web_Front` (`src/components/ScanalyzeTab/ScanalyzeTab.tsx`), framed solo as `APK:Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/dist/index.html?solo=1#/scanalyze`.

The last `display.json` and README are at commit `15aa73d` of this repository.

**Wiki:** [Documentation/README.md](Documentation/README.md)

---

*MIT Licence, as the rest of APK.audio.*

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->

## Documentation

- [Manual](Documentation/🧩Manual%20and%20Artifacts/MANUAL.md)
- [Contracts](Documentation/🤝Standards%20and%20Protocols/CONTRACTS.md)
- [Character](Documentation/🏛Philosophy/CHARACTER.md)
- [Development ideas](Documentation/💡Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)
