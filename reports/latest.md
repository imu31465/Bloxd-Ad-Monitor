# Latest ad scan

- Generated: `2026-12-12T02:59:31Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2055**
- Unique content hashes scanned or reused: **685**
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
| `bloxd.io` | `aditude-instream-adapter` | `194` | `bundles/bloxd.io/chunks/js/194.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `admob-mobile-adapter` | `192` | `bundles/bloxd.io/chunks/js/192.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `coolmathgames-video-adapter` | `191` | `bundles/bloxd.io/chunks/js/191.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `106` | `bundles/preprod.bloxd.io/chunks/js/106.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `preprod.bloxd.io` | `aditude-instream-adapter` | `194` | `bundles/preprod.bloxd.io/chunks/js/194.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `192` | `bundles/preprod.bloxd.io/chunks/js/192.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `coolmathgames-video-adapter` | `191` | `bundles/preprod.bloxd.io/chunks/js/191.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `106` | `bundles/staging.bloxd.io/chunks/js/106.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `staging.bloxd.io` | `aditude-instream-adapter` | `194` | `bundles/staging.bloxd.io/chunks/js/194.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `192` | `bundles/staging.bloxd.io/chunks/js/192.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `coolmathgames-video-adapter` | `191` | `bundles/staging.bloxd.io/chunks/js/191.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |

## Filter rules

No rules were generated. The published list remains fail-open.

## Changes from previous scan

### Moved
- `{"detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from": ["188"], "to": ["194"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from": ["186", "bundles/bloxd.io/main.js"], "to": ["192", "bundles/bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from": ["185"], "to": ["191"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "preprod.bloxd.io", "from": ["188"], "to": ["194"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from": ["186", "bundles/preprod.bloxd.io/main.js"], "to": ["192", "bundles/preprod.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "preprod.bloxd.io", "from": ["185"], "to": ["191"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from": ["188"], "to": ["194"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from": ["186", "bundles/staging.bloxd.io/main.js"], "to": ["192", "bundles/staging.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from": ["185"], "to": ["191"]}`
### Changed
- `{"chunk_id": "106", "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "b8b82fa2b126ffc03396bff938472ae781f1c8d3ceb77c40120cb0152d628ce9", "path": "bundles/bloxd.io/chunks/js/106.js", "to_sha256": "5925801b3f591e52e5fa30b3302ab29c6eb56f84d8c9c520de315ed18ad0b3d8"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "2cc9daab474801ee77f8e1ff25be72928f46136319a0549a28b48f275e48e95b", "path": "bundles/bloxd.io/main.js", "to_sha256": "7a8500280cf4958e3f430dd28b88947a8a1641bc0d470e3eef7f72d6d450d0b2"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "2cc9daab474801ee77f8e1ff25be72928f46136319a0549a28b48f275e48e95b", "path": "bundles/bloxd.io/main.js", "to_sha256": "7a8500280cf4958e3f430dd28b88947a8a1641bc0d470e3eef7f72d6d450d0b2"}`
- `{"chunk_id": "106", "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "ccd2ec6c7ef964d0104af1c30b47788045f01c753d416d7db615f1270b3d668e", "path": "bundles/preprod.bloxd.io/chunks/js/106.js", "to_sha256": "5925801b3f591e52e5fa30b3302ab29c6eb56f84d8c9c520de315ed18ad0b3d8"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "f7770d08458964bec0216782c1a67e07c739024a5da25e2d7ce3f147eca1b894", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "7a8500280cf4958e3f430dd28b88947a8a1641bc0d470e3eef7f72d6d450d0b2"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from_sha256": "f7770d08458964bec0216782c1a67e07c739024a5da25e2d7ce3f147eca1b894", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "7a8500280cf4958e3f430dd28b88947a8a1641bc0d470e3eef7f72d6d450d0b2"}`
- `{"chunk_id": "106", "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "b8b82fa2b126ffc03396bff938472ae781f1c8d3ceb77c40120cb0152d628ce9", "path": "bundles/staging.bloxd.io/chunks/js/106.js", "to_sha256": "5925801b3f591e52e5fa30b3302ab29c6eb56f84d8c9c520de315ed18ad0b3d8"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "2cc9daab474801ee77f8e1ff25be72928f46136319a0549a28b48f275e48e95b", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "7a8500280cf4958e3f430dd28b88947a8a1641bc0d470e3eef7f72d6d450d0b2"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "2cc9daab474801ee77f8e1ff25be72928f46136319a0549a28b48f275e48e95b", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "7a8500280cf4958e3f430dd28b88947a8a1641bc0d470e3eef7f72d6d450d0b2"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
