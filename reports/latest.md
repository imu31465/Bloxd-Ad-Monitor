# Latest ad scan

- Generated: `2026-12-22T17:52:55Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2118**
- Unique content hashes scanned or reused: **1412**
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
| `bloxd.io` | `aditude-instream-adapter` | `219` | `bundles/bloxd.io/chunks/js/219.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `admob-mobile-adapter` | `217` | `bundles/bloxd.io/chunks/js/217.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `coolmathgames-video-adapter` | `216` | `bundles/bloxd.io/chunks/js/216.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `106` | `bundles/preprod.bloxd.io/chunks/js/106.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `preprod.bloxd.io` | `aditude-instream-adapter` | `219` | `bundles/preprod.bloxd.io/chunks/js/219.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `217` | `bundles/preprod.bloxd.io/chunks/js/217.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `coolmathgames-video-adapter` | `216` | `bundles/preprod.bloxd.io/chunks/js/216.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `106` | `bundles/staging.bloxd.io/chunks/js/106.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `staging.bloxd.io` | `aditude-instream-adapter` | `219` | `bundles/staging.bloxd.io/chunks/js/219.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `217` | `bundles/staging.bloxd.io/chunks/js/217.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `coolmathgames-video-adapter` | `216` | `bundles/staging.bloxd.io/chunks/js/216.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |

## Filter rules

No rules were generated. The published list remains fail-open.

## Changes from previous scan

### Moved
- `{"detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from": ["206"], "to": ["219"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from": ["204", "bundles/bloxd.io/main.js"], "to": ["217", "bundles/bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from": ["203"], "to": ["216"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "preprod.bloxd.io", "from": ["206"], "to": ["219"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from": ["204", "bundles/preprod.bloxd.io/main.js"], "to": ["217", "bundles/preprod.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "preprod.bloxd.io", "from": ["203"], "to": ["216"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from": ["206"], "to": ["219"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from": ["204", "bundles/staging.bloxd.io/main.js"], "to": ["217", "bundles/staging.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from": ["203"], "to": ["216"]}`
### Changed
- `{"chunk_id": "106", "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "bc9e1513adcb39f0cbbf5576aa28723804e90481b92c3dbd41f01e0743717dbe", "path": "bundles/bloxd.io/chunks/js/106.js", "to_sha256": "5f8fe405a618565751c3d8177330914624e3935bf2441a3625320f60f70364d0"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "d593594ed4c41401dd7b32f4d9a328f9358ede0353f68807eb1cfddac886c198", "path": "bundles/bloxd.io/main.js", "to_sha256": "fed9c1ac310f330b897ae928713b7bf205915f5fd4728cc5a2e8b8c0da154c59"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "d593594ed4c41401dd7b32f4d9a328f9358ede0353f68807eb1cfddac886c198", "path": "bundles/bloxd.io/main.js", "to_sha256": "fed9c1ac310f330b897ae928713b7bf205915f5fd4728cc5a2e8b8c0da154c59"}`
- `{"chunk_id": "106", "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "bc9e1513adcb39f0cbbf5576aa28723804e90481b92c3dbd41f01e0743717dbe", "path": "bundles/preprod.bloxd.io/chunks/js/106.js", "to_sha256": "dff2d2142206e1e60a1a2e5700ec69cf1afc1c8703357bf58c7061815110ec37"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "d593594ed4c41401dd7b32f4d9a328f9358ede0353f68807eb1cfddac886c198", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "4aaaf26f3b136ce9853f77cc71b9a00ddb00f550f4e17929d8453063ccaa167d"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from_sha256": "d593594ed4c41401dd7b32f4d9a328f9358ede0353f68807eb1cfddac886c198", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "4aaaf26f3b136ce9853f77cc71b9a00ddb00f550f4e17929d8453063ccaa167d"}`
- `{"chunk_id": "106", "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "bc9e1513adcb39f0cbbf5576aa28723804e90481b92c3dbd41f01e0743717dbe", "path": "bundles/staging.bloxd.io/chunks/js/106.js", "to_sha256": "5f8fe405a618565751c3d8177330914624e3935bf2441a3625320f60f70364d0"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "d593594ed4c41401dd7b32f4d9a328f9358ede0353f68807eb1cfddac886c198", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "fed9c1ac310f330b897ae928713b7bf205915f5fd4728cc5a2e8b8c0da154c59"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "d593594ed4c41401dd7b32f4d9a328f9358ede0353f68807eb1cfddac886c198", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "fed9c1ac310f330b897ae928713b7bf205915f5fd4728cc5a2e8b8c0da154c59"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
