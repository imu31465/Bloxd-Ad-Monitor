# Latest ad scan

- Generated: `2026-12-15T07:50:05Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2124**
- Unique content hashes scanned or reused: **1416**
- High-confidence detections: **18**
- Published filter rules (total): **14**
- Fixed filters: **14**
- Dynamic chunk filters: **0**

> Filter rules are emitted only for explicitly approved detector signatures in isolated lazy-loaded chunks. `main.js` is never blocked automatically. When a signature disappears, its rule is removed rather than retaining a potentially stale chunk ID.

## Current detections

| Environment | Detector | Chunk | Source file | Evidence |
|---|---|---:|---|---|
| `bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `bloxd.io` | `adinplay-video-adapter` | `106` | `bundles/bloxd.io/chunks/js/106.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `bloxd.io` | `aditude-instream-adapter` | `197` | `bundles/bloxd.io/chunks/js/197.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `admob-mobile-adapter` | `195` | `bundles/bloxd.io/chunks/js/195.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `coolmathgames-video-adapter` | `194` | `bundles/bloxd.io/chunks/js/194.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `106` | `bundles/preprod.bloxd.io/chunks/js/106.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `preprod.bloxd.io` | `aditude-instream-adapter` | `197` | `bundles/preprod.bloxd.io/chunks/js/197.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `195` | `bundles/preprod.bloxd.io/chunks/js/195.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `coolmathgames-video-adapter` | `194` | `bundles/preprod.bloxd.io/chunks/js/194.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `106` | `bundles/staging.bloxd.io/chunks/js/106.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `staging.bloxd.io` | `aditude-instream-adapter` | `197` | `bundles/staging.bloxd.io/chunks/js/197.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `195` | `bundles/staging.bloxd.io/chunks/js/195.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `coolmathgames-video-adapter` | `194` | `bundles/staging.bloxd.io/chunks/js/194.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |

## Filter rules

No rules were generated. The published list remains fail-open.

## Changes from previous scan

### Moved
- `{"detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from": ["194"], "to": ["197"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from": ["192", "bundles/bloxd.io/main.js"], "to": ["195", "bundles/bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from": ["191"], "to": ["194"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "preprod.bloxd.io", "from": ["194"], "to": ["197"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from": ["192", "bundles/preprod.bloxd.io/main.js"], "to": ["195", "bundles/preprod.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "preprod.bloxd.io", "from": ["191"], "to": ["194"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from": ["194"], "to": ["197"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from": ["192", "bundles/staging.bloxd.io/main.js"], "to": ["195", "bundles/staging.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from": ["191"], "to": ["194"]}`
### Changed
- `{"chunk_id": "106", "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "5925801b3f591e52e5fa30b3302ab29c6eb56f84d8c9c520de315ed18ad0b3d8", "path": "bundles/bloxd.io/chunks/js/106.js", "to_sha256": "0d25fb835deae1dfab437878d8bceb613a0e89335a60f3eb26ed2e451c030478"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "7a8500280cf4958e3f430dd28b88947a8a1641bc0d470e3eef7f72d6d450d0b2", "path": "bundles/bloxd.io/main.js", "to_sha256": "e343660b792c290122075ebbf618808e60e6fc934ac39d84937099bf50963266"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "7a8500280cf4958e3f430dd28b88947a8a1641bc0d470e3eef7f72d6d450d0b2", "path": "bundles/bloxd.io/main.js", "to_sha256": "e343660b792c290122075ebbf618808e60e6fc934ac39d84937099bf50963266"}`
- `{"chunk_id": "106", "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "5925801b3f591e52e5fa30b3302ab29c6eb56f84d8c9c520de315ed18ad0b3d8", "path": "bundles/preprod.bloxd.io/chunks/js/106.js", "to_sha256": "a9b0deeab7a6c775bf7ca6af41c7d94ea1c9359bc2fdc9934feb4a7f65d665d4"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "7a8500280cf4958e3f430dd28b88947a8a1641bc0d470e3eef7f72d6d450d0b2", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "e95419de4c0c810c01b95db876f454cd0c7ceea50c1cb26650d7125962e953e7"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from_sha256": "7a8500280cf4958e3f430dd28b88947a8a1641bc0d470e3eef7f72d6d450d0b2", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "e95419de4c0c810c01b95db876f454cd0c7ceea50c1cb26650d7125962e953e7"}`
- `{"chunk_id": "106", "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "5925801b3f591e52e5fa30b3302ab29c6eb56f84d8c9c520de315ed18ad0b3d8", "path": "bundles/staging.bloxd.io/chunks/js/106.js", "to_sha256": "0d25fb835deae1dfab437878d8bceb613a0e89335a60f3eb26ed2e451c030478"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "7a8500280cf4958e3f430dd28b88947a8a1641bc0d470e3eef7f72d6d450d0b2", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "e343660b792c290122075ebbf618808e60e6fc934ac39d84937099bf50963266"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "7a8500280cf4958e3f430dd28b88947a8a1641bc0d470e3eef7f72d6d450d0b2", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "e343660b792c290122075ebbf618808e60e6fc934ac39d84937099bf50963266"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
