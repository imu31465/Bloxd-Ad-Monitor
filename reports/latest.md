# Latest ad scan

- Generated: `2026-12-22T03:56:23Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2097**
- Unique content hashes scanned or reused: **699**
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
| `bloxd.io` | `aditude-instream-adapter` | `206` | `bundles/bloxd.io/chunks/js/206.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `admob-mobile-adapter` | `204` | `bundles/bloxd.io/chunks/js/204.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `coolmathgames-video-adapter` | `203` | `bundles/bloxd.io/chunks/js/203.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `106` | `bundles/preprod.bloxd.io/chunks/js/106.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `preprod.bloxd.io` | `aditude-instream-adapter` | `206` | `bundles/preprod.bloxd.io/chunks/js/206.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `204` | `bundles/preprod.bloxd.io/chunks/js/204.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `coolmathgames-video-adapter` | `203` | `bundles/preprod.bloxd.io/chunks/js/203.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `106` | `bundles/staging.bloxd.io/chunks/js/106.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `staging.bloxd.io` | `aditude-instream-adapter` | `206` | `bundles/staging.bloxd.io/chunks/js/206.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `204` | `bundles/staging.bloxd.io/chunks/js/204.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `coolmathgames-video-adapter` | `203` | `bundles/staging.bloxd.io/chunks/js/203.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |

## Filter rules

No rules were generated. The published list remains fail-open.

## Changes from previous scan

### Moved
- `{"detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from": ["112", "bundles/bloxd.io/main.js"], "to": ["106", "bundles/bloxd.io/main.js"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from": ["217"], "to": ["206"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from": ["215", "bundles/bloxd.io/main.js"], "to": ["204", "bundles/bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from": ["214"], "to": ["203"]}`
- `{"detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from": ["112", "bundles/preprod.bloxd.io/main.js"], "to": ["106", "bundles/preprod.bloxd.io/main.js"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "preprod.bloxd.io", "from": ["217"], "to": ["206"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from": ["215", "bundles/preprod.bloxd.io/main.js"], "to": ["204", "bundles/preprod.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "preprod.bloxd.io", "from": ["214"], "to": ["203"]}`
- `{"detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from": ["112", "bundles/staging.bloxd.io/main.js"], "to": ["106", "bundles/staging.bloxd.io/main.js"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from": ["217"], "to": ["206"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from": ["215", "bundles/staging.bloxd.io/main.js"], "to": ["204", "bundles/staging.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from": ["214"], "to": ["203"]}`
### Changed
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "d46c52f5aae5402ecc4514e3c8500e74b41d3319db7aa4900bbf027b716925ed", "path": "bundles/bloxd.io/main.js", "to_sha256": "d593594ed4c41401dd7b32f4d9a328f9358ede0353f68807eb1cfddac886c198"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "d46c52f5aae5402ecc4514e3c8500e74b41d3319db7aa4900bbf027b716925ed", "path": "bundles/bloxd.io/main.js", "to_sha256": "d593594ed4c41401dd7b32f4d9a328f9358ede0353f68807eb1cfddac886c198"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "189fea212940d63bd0bd6c9d90fba86bca6b8d16c469e786b8b2463cd8f6f57c", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "d593594ed4c41401dd7b32f4d9a328f9358ede0353f68807eb1cfddac886c198"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from_sha256": "189fea212940d63bd0bd6c9d90fba86bca6b8d16c469e786b8b2463cd8f6f57c", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "d593594ed4c41401dd7b32f4d9a328f9358ede0353f68807eb1cfddac886c198"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "d46c52f5aae5402ecc4514e3c8500e74b41d3319db7aa4900bbf027b716925ed", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "d593594ed4c41401dd7b32f4d9a328f9358ede0353f68807eb1cfddac886c198"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "d46c52f5aae5402ecc4514e3c8500e74b41d3319db7aa4900bbf027b716925ed", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "d593594ed4c41401dd7b32f4d9a328f9358ede0353f68807eb1cfddac886c198"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
