# Latest ad scan

- Generated: `2026-12-31T11:39:19Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2139**
- Unique content hashes scanned or reused: **1426**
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

### Changed
- `{"chunk_id": "109", "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "7e6719fb7f9a9caa5f5a7b1dbe845856d0bde192cba2dd9c731c3928bdeb17a0", "path": "bundles/bloxd.io/chunks/js/109.js", "to_sha256": "b24207687405621dc25925c8c976e5a9ecd0b15f919f5f3c1d0ecf442da1af75"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "404517a5434a547c0d6bc6e2c27cd979de316a632679ba17e61d235900b462b2", "path": "bundles/bloxd.io/main.js", "to_sha256": "9c1b6a7556c952bbae7315410adfce876dfbd5d68c9ac7c7ea1d0d74580c1388"}`
- `{"chunk_id": "226", "detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from_sha256": "e3382c0c1cbfe43e26db007eca7264ee18054b18e60692155ed0755749138f14", "path": "bundles/bloxd.io/chunks/js/226.js", "to_sha256": "e12ee694b60a4174cd943d632a594062e14ac9d45904bd66bc5820a79f01159e"}`
- `{"chunk_id": "224", "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "992434712d0655423372763fe062e74f99fe488049ada4c1441da82cb65f1c3f", "path": "bundles/bloxd.io/chunks/js/224.js", "to_sha256": "95972c7937f0d602557f99300fabcda858ed424ddbc021deec5596bc047cc56a"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "404517a5434a547c0d6bc6e2c27cd979de316a632679ba17e61d235900b462b2", "path": "bundles/bloxd.io/main.js", "to_sha256": "9c1b6a7556c952bbae7315410adfce876dfbd5d68c9ac7c7ea1d0d74580c1388"}`
- `{"chunk_id": "223", "detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from_sha256": "ccbf2829a98b0bc982981faf2d561417c55b1ea2b654f59f25574ccda9e256d3", "path": "bundles/bloxd.io/chunks/js/223.js", "to_sha256": "f3ff25b14f22c44f0a657ebe19bfc1ce4360fb99c021258b480ba72d198ce303"}`
- `{"chunk_id": "109", "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "7e6719fb7f9a9caa5f5a7b1dbe845856d0bde192cba2dd9c731c3928bdeb17a0", "path": "bundles/staging.bloxd.io/chunks/js/109.js", "to_sha256": "b24207687405621dc25925c8c976e5a9ecd0b15f919f5f3c1d0ecf442da1af75"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "404517a5434a547c0d6bc6e2c27cd979de316a632679ba17e61d235900b462b2", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "9c1b6a7556c952bbae7315410adfce876dfbd5d68c9ac7c7ea1d0d74580c1388"}`
- `{"chunk_id": "226", "detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from_sha256": "e3382c0c1cbfe43e26db007eca7264ee18054b18e60692155ed0755749138f14", "path": "bundles/staging.bloxd.io/chunks/js/226.js", "to_sha256": "e12ee694b60a4174cd943d632a594062e14ac9d45904bd66bc5820a79f01159e"}`
- `{"chunk_id": "224", "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "992434712d0655423372763fe062e74f99fe488049ada4c1441da82cb65f1c3f", "path": "bundles/staging.bloxd.io/chunks/js/224.js", "to_sha256": "95972c7937f0d602557f99300fabcda858ed424ddbc021deec5596bc047cc56a"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "404517a5434a547c0d6bc6e2c27cd979de316a632679ba17e61d235900b462b2", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "9c1b6a7556c952bbae7315410adfce876dfbd5d68c9ac7c7ea1d0d74580c1388"}`
- `{"chunk_id": "223", "detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "ccbf2829a98b0bc982981faf2d561417c55b1ea2b654f59f25574ccda9e256d3", "path": "bundles/staging.bloxd.io/chunks/js/223.js", "to_sha256": "f3ff25b14f22c44f0a657ebe19bfc1ce4360fb99c021258b480ba72d198ce303"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
