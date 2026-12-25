# Latest ad scan

- Generated: `2026-12-25T20:11:07Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2121**
- Unique content hashes scanned or reused: **1414**
- High-confidence detections: **18**
- Published filter rules (total): **14**
- Fixed filters: **14**
- Dynamic chunk filters: **0**

> Filter rules are emitted only for explicitly approved detector signatures in isolated lazy-loaded chunks. `main.js` is never blocked automatically. When a signature disappears, its rule is removed rather than retaining a potentially stale chunk ID.

## Current detections

| Environment | Detector | Chunk | Source file | Evidence |
|---|---|---:|---|---|
| `bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `bloxd.io` | `adinplay-video-adapter` | `107` | `bundles/bloxd.io/chunks/js/107.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `bloxd.io` | `aditude-instream-adapter` | `222` | `bundles/bloxd.io/chunks/js/222.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `admob-mobile-adapter` | `220` | `bundles/bloxd.io/chunks/js/220.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `coolmathgames-video-adapter` | `219` | `bundles/bloxd.io/chunks/js/219.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `107` | `bundles/preprod.bloxd.io/chunks/js/107.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `preprod.bloxd.io` | `aditude-instream-adapter` | `222` | `bundles/preprod.bloxd.io/chunks/js/222.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `220` | `bundles/preprod.bloxd.io/chunks/js/220.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `coolmathgames-video-adapter` | `219` | `bundles/preprod.bloxd.io/chunks/js/219.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `107` | `bundles/staging.bloxd.io/chunks/js/107.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `staging.bloxd.io` | `aditude-instream-adapter` | `222` | `bundles/staging.bloxd.io/chunks/js/222.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `220` | `bundles/staging.bloxd.io/chunks/js/220.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `coolmathgames-video-adapter` | `219` | `bundles/staging.bloxd.io/chunks/js/219.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |

## Filter rules

No rules were generated. The published list remains fail-open.

## Changes from previous scan

### Changed
- `{"chunk_id": "107", "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "81da4607e9f407a7aabac6e87f20b2cc0e036c9d5657f7d4587ce2da6348eaac", "path": "bundles/bloxd.io/chunks/js/107.js", "to_sha256": "c2c0cb2caecdc9eac14b6ae6e7eded523b79ced4a00a32fbdab835e32fa5d8e0"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "8942cdf5141b61b367b206b479d454f7e655272f062757524ecfeb2f29389935", "path": "bundles/bloxd.io/main.js", "to_sha256": "de76e9c0e304e4c8e62de44abebe2b1e1bc8462cad48951c84ef0446ff3b40d5"}`
- `{"chunk_id": "222", "detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from_sha256": "dc5edc3f3db31c4f9e4e245fce7c9029a9a018491d0ca4e5ce1b0464ef246cff", "path": "bundles/bloxd.io/chunks/js/222.js", "to_sha256": "0aec738a2ed663a390b3297aa0dbf3f92b466cc77d3c2fcc6806f15eac7aa3d1"}`
- `{"chunk_id": "220", "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "c3a5cf8102a2b9804ea621bfadd49eb12457873de6e68127f2582f9d6a897548", "path": "bundles/bloxd.io/chunks/js/220.js", "to_sha256": "06d32d86573bfdeed9017e52d9a6ebf912dcf9a7d4020866e14422aae0c6aade"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "8942cdf5141b61b367b206b479d454f7e655272f062757524ecfeb2f29389935", "path": "bundles/bloxd.io/main.js", "to_sha256": "de76e9c0e304e4c8e62de44abebe2b1e1bc8462cad48951c84ef0446ff3b40d5"}`
- `{"chunk_id": "219", "detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from_sha256": "8fe52ea8645ca95b4612afea465820b4513c36019e05280484103119efa39449", "path": "bundles/bloxd.io/chunks/js/219.js", "to_sha256": "446212656f50ca51e55c8fef1b5886a6ba55965fd8e0d58f02ebfe8d54e6b4df"}`
- `{"chunk_id": "107", "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "81da4607e9f407a7aabac6e87f20b2cc0e036c9d5657f7d4587ce2da6348eaac", "path": "bundles/staging.bloxd.io/chunks/js/107.js", "to_sha256": "c2c0cb2caecdc9eac14b6ae6e7eded523b79ced4a00a32fbdab835e32fa5d8e0"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "8942cdf5141b61b367b206b479d454f7e655272f062757524ecfeb2f29389935", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "de76e9c0e304e4c8e62de44abebe2b1e1bc8462cad48951c84ef0446ff3b40d5"}`
- `{"chunk_id": "222", "detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from_sha256": "dc5edc3f3db31c4f9e4e245fce7c9029a9a018491d0ca4e5ce1b0464ef246cff", "path": "bundles/staging.bloxd.io/chunks/js/222.js", "to_sha256": "0aec738a2ed663a390b3297aa0dbf3f92b466cc77d3c2fcc6806f15eac7aa3d1"}`
- `{"chunk_id": "220", "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "c3a5cf8102a2b9804ea621bfadd49eb12457873de6e68127f2582f9d6a897548", "path": "bundles/staging.bloxd.io/chunks/js/220.js", "to_sha256": "06d32d86573bfdeed9017e52d9a6ebf912dcf9a7d4020866e14422aae0c6aade"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "8942cdf5141b61b367b206b479d454f7e655272f062757524ecfeb2f29389935", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "de76e9c0e304e4c8e62de44abebe2b1e1bc8462cad48951c84ef0446ff3b40d5"}`
- `{"chunk_id": "219", "detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "8fe52ea8645ca95b4612afea465820b4513c36019e05280484103119efa39449", "path": "bundles/staging.bloxd.io/chunks/js/219.js", "to_sha256": "446212656f50ca51e55c8fef1b5886a6ba55965fd8e0d58f02ebfe8d54e6b4df"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
