# Latest ad scan

- Generated: `2026-12-30T17:58:48Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2139**
- Unique content hashes scanned or reused: **713**
- High-confidence detections: **18**
- Published filter rules (total): **14**
- Fixed filters: **14**
- Dynamic chunk filters: **0**

> Filter rules are emitted only for explicitly approved detector signatures in isolated lazy-loaded chunks. `main.js` is never blocked automatically. When a signature disappears, its rule is removed rather than retaining a potentially stale chunk ID.

## Current detections

| Environment | Detector | Chunk | Source file | Evidence |
|---|---|---:|---|---|
| `bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `bloxd.io` | `adinplay-video-adapter` | `109` | `bundles/bloxd.io/chunks/js/109.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `bloxd.io` | `aditude-instream-adapter` | `226` | `bundles/bloxd.io/chunks/js/226.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `admob-mobile-adapter` | `224` | `bundles/bloxd.io/chunks/js/224.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `coolmathgames-video-adapter` | `223` | `bundles/bloxd.io/chunks/js/223.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `109` | `bundles/preprod.bloxd.io/chunks/js/109.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `preprod.bloxd.io` | `aditude-instream-adapter` | `226` | `bundles/preprod.bloxd.io/chunks/js/226.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `224` | `bundles/preprod.bloxd.io/chunks/js/224.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `coolmathgames-video-adapter` | `223` | `bundles/preprod.bloxd.io/chunks/js/223.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `109` | `bundles/staging.bloxd.io/chunks/js/109.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `staging.bloxd.io` | `aditude-instream-adapter` | `226` | `bundles/staging.bloxd.io/chunks/js/226.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `224` | `bundles/staging.bloxd.io/chunks/js/224.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `coolmathgames-video-adapter` | `223` | `bundles/staging.bloxd.io/chunks/js/223.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |

## Filter rules

No rules were generated. The published list remains fail-open.

## Changes from previous scan

### Moved
- `{"detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from": ["108", "bundles/bloxd.io/main.js"], "to": ["109", "bundles/bloxd.io/main.js"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from": ["225"], "to": ["226"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from": ["223", "bundles/bloxd.io/main.js"], "to": ["224", "bundles/bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from": ["222"], "to": ["223"]}`
- `{"detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from": ["108", "bundles/preprod.bloxd.io/main.js"], "to": ["109", "bundles/preprod.bloxd.io/main.js"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "preprod.bloxd.io", "from": ["225"], "to": ["226"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from": ["223", "bundles/preprod.bloxd.io/main.js"], "to": ["224", "bundles/preprod.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "preprod.bloxd.io", "from": ["222"], "to": ["223"]}`
- `{"detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from": ["108", "bundles/staging.bloxd.io/main.js"], "to": ["109", "bundles/staging.bloxd.io/main.js"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from": ["225"], "to": ["226"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from": ["223", "bundles/staging.bloxd.io/main.js"], "to": ["224", "bundles/staging.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from": ["222"], "to": ["223"]}`
### Changed
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "d649b5c35b3e6867df8e9ea6237d1eb3e19ce9b228e2bfdb708cb183091e70cb", "path": "bundles/bloxd.io/main.js", "to_sha256": "404517a5434a547c0d6bc6e2c27cd979de316a632679ba17e61d235900b462b2"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "d649b5c35b3e6867df8e9ea6237d1eb3e19ce9b228e2bfdb708cb183091e70cb", "path": "bundles/bloxd.io/main.js", "to_sha256": "404517a5434a547c0d6bc6e2c27cd979de316a632679ba17e61d235900b462b2"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "42d2588548809f3007779bfc67d0752d034c510aa141671d858fb9a56d0ffc05", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "404517a5434a547c0d6bc6e2c27cd979de316a632679ba17e61d235900b462b2"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from_sha256": "42d2588548809f3007779bfc67d0752d034c510aa141671d858fb9a56d0ffc05", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "404517a5434a547c0d6bc6e2c27cd979de316a632679ba17e61d235900b462b2"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "d649b5c35b3e6867df8e9ea6237d1eb3e19ce9b228e2bfdb708cb183091e70cb", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "404517a5434a547c0d6bc6e2c27cd979de316a632679ba17e61d235900b462b2"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "d649b5c35b3e6867df8e9ea6237d1eb3e19ce9b228e2bfdb708cb183091e70cb", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "404517a5434a547c0d6bc6e2c27cd979de316a632679ba17e61d235900b462b2"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
