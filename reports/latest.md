# Latest ad scan

- Generated: `2026-12-01T05:10:53Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2148**
- Unique content hashes scanned or reused: **1432**
- High-confidence detections: **18**
- Published filter rules (total): **14**
- Fixed filters: **14**
- Dynamic chunk filters: **0**

> Filter rules are emitted only for explicitly approved detector signatures in isolated lazy-loaded chunks. `main.js` is never blocked automatically. When a signature disappears, its rule is removed rather than retaining a potentially stale chunk ID.

## Current detections

| Environment | Detector | Chunk | Source file | Evidence |
|---|---|---:|---|---|
| `bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `bloxd.io` | `adinplay-video-adapter` | `169` | `bundles/bloxd.io/chunks/js/169.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `bloxd.io` | `aditude-instream-adapter` | `171` | `bundles/bloxd.io/chunks/js/171.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `admob-mobile-adapter` | `168` | `bundles/bloxd.io/chunks/js/168.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `coolmathgames-video-adapter` | `167` | `bundles/bloxd.io/chunks/js/167.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `169` | `bundles/preprod.bloxd.io/chunks/js/169.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `preprod.bloxd.io` | `aditude-instream-adapter` | `171` | `bundles/preprod.bloxd.io/chunks/js/171.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `168` | `bundles/preprod.bloxd.io/chunks/js/168.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `coolmathgames-video-adapter` | `167` | `bundles/preprod.bloxd.io/chunks/js/167.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `169` | `bundles/staging.bloxd.io/chunks/js/169.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `staging.bloxd.io` | `aditude-instream-adapter` | `171` | `bundles/staging.bloxd.io/chunks/js/171.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `168` | `bundles/staging.bloxd.io/chunks/js/168.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `coolmathgames-video-adapter` | `167` | `bundles/staging.bloxd.io/chunks/js/167.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |

## Filter rules

No rules were generated. The published list remains fail-open.

## Changes from previous scan

### Moved
- `{"detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from": ["173", "bundles/bloxd.io/main.js"], "to": ["169", "bundles/bloxd.io/main.js"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from": ["175"], "to": ["171"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from": ["172", "bundles/bloxd.io/main.js"], "to": ["168", "bundles/bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from": ["171"], "to": ["167"]}`
- `{"detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from": ["173", "bundles/preprod.bloxd.io/main.js"], "to": ["169", "bundles/preprod.bloxd.io/main.js"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "preprod.bloxd.io", "from": ["175"], "to": ["171"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from": ["172", "bundles/preprod.bloxd.io/main.js"], "to": ["168", "bundles/preprod.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "preprod.bloxd.io", "from": ["171"], "to": ["167"]}`
- `{"detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from": ["173", "bundles/staging.bloxd.io/main.js"], "to": ["169", "bundles/staging.bloxd.io/main.js"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from": ["175"], "to": ["171"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from": ["172", "bundles/staging.bloxd.io/main.js"], "to": ["168", "bundles/staging.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from": ["171"], "to": ["167"]}`
### Changed
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "c955b69951d38f18cf4d2e1faf57a8f0eca96c52af191f360e5d2c1bb1eb07ae", "path": "bundles/bloxd.io/main.js", "to_sha256": "79c81bac0eea6fd4edf6e8e64167072c3e77cd51219737f9e4ed9cc501faf72e"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "c955b69951d38f18cf4d2e1faf57a8f0eca96c52af191f360e5d2c1bb1eb07ae", "path": "bundles/bloxd.io/main.js", "to_sha256": "79c81bac0eea6fd4edf6e8e64167072c3e77cd51219737f9e4ed9cc501faf72e"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "9efe4370c7a52060d4b264a058b1d5ced2a3605f9124d3eed9af623bffbb8c51", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "46bc75c84cbce772db6b83816479e28bf12eaf62101904091aefef08ace43048"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from_sha256": "9efe4370c7a52060d4b264a058b1d5ced2a3605f9124d3eed9af623bffbb8c51", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "46bc75c84cbce772db6b83816479e28bf12eaf62101904091aefef08ace43048"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "c955b69951d38f18cf4d2e1faf57a8f0eca96c52af191f360e5d2c1bb1eb07ae", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "79c81bac0eea6fd4edf6e8e64167072c3e77cd51219737f9e4ed9cc501faf72e"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "c955b69951d38f18cf4d2e1faf57a8f0eca96c52af191f360e5d2c1bb1eb07ae", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "79c81bac0eea6fd4edf6e8e64167072c3e77cd51219737f9e4ed9cc501faf72e"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
