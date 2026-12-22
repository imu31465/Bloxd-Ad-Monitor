# Latest ad scan

- Generated: `2026-12-22T22:31:37Z`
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

### Changed
- `{"chunk_id": "106", "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "5f8fe405a618565751c3d8177330914624e3935bf2441a3625320f60f70364d0", "path": "bundles/bloxd.io/chunks/js/106.js", "to_sha256": "32c9c4bf7b9cf940570c5d3440e42a45160df3b42d8ac525e248651037d68f3e"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "fed9c1ac310f330b897ae928713b7bf205915f5fd4728cc5a2e8b8c0da154c59", "path": "bundles/bloxd.io/main.js", "to_sha256": "6ec801d76ea4384f294ba416cd776026a027345c2dee0ec8eb428793fa590835"}`
- `{"chunk_id": "219", "detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from_sha256": "2fc431827ac5d034ba286e59bc63a2ed78adfc5b87ae4132337d8bb1c8b6df8d", "path": "bundles/bloxd.io/chunks/js/219.js", "to_sha256": "d29e466998ecbf24ba337ae3bcc11fa957052bd57ab98af7bc0b1e5384e2508b"}`
- `{"chunk_id": "217", "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "a700ac9b2fb536e250979aa0900281bb3b76f66baca8511954364440baeef321", "path": "bundles/bloxd.io/chunks/js/217.js", "to_sha256": "18aec4ab663e3392504678d7db15b6632123846728960a88e56ca8223442c272"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "fed9c1ac310f330b897ae928713b7bf205915f5fd4728cc5a2e8b8c0da154c59", "path": "bundles/bloxd.io/main.js", "to_sha256": "6ec801d76ea4384f294ba416cd776026a027345c2dee0ec8eb428793fa590835"}`
- `{"chunk_id": "216", "detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from_sha256": "df3b6011f18ad52a1befb71bbe77a083624a90a661d78982fca3adef11dac18d", "path": "bundles/bloxd.io/chunks/js/216.js", "to_sha256": "65b375e05ddbd56b06c8fed859bdf00cef2d5aa39e5c16e3181eb02ef2ae5eef"}`
- `{"chunk_id": "106", "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "5f8fe405a618565751c3d8177330914624e3935bf2441a3625320f60f70364d0", "path": "bundles/staging.bloxd.io/chunks/js/106.js", "to_sha256": "32c9c4bf7b9cf940570c5d3440e42a45160df3b42d8ac525e248651037d68f3e"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "fed9c1ac310f330b897ae928713b7bf205915f5fd4728cc5a2e8b8c0da154c59", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "6ec801d76ea4384f294ba416cd776026a027345c2dee0ec8eb428793fa590835"}`
- `{"chunk_id": "219", "detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from_sha256": "2fc431827ac5d034ba286e59bc63a2ed78adfc5b87ae4132337d8bb1c8b6df8d", "path": "bundles/staging.bloxd.io/chunks/js/219.js", "to_sha256": "d29e466998ecbf24ba337ae3bcc11fa957052bd57ab98af7bc0b1e5384e2508b"}`
- `{"chunk_id": "217", "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "a700ac9b2fb536e250979aa0900281bb3b76f66baca8511954364440baeef321", "path": "bundles/staging.bloxd.io/chunks/js/217.js", "to_sha256": "18aec4ab663e3392504678d7db15b6632123846728960a88e56ca8223442c272"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "fed9c1ac310f330b897ae928713b7bf205915f5fd4728cc5a2e8b8c0da154c59", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "6ec801d76ea4384f294ba416cd776026a027345c2dee0ec8eb428793fa590835"}`
- `{"chunk_id": "216", "detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "df3b6011f18ad52a1befb71bbe77a083624a90a661d78982fca3adef11dac18d", "path": "bundles/staging.bloxd.io/chunks/js/216.js", "to_sha256": "65b375e05ddbd56b06c8fed859bdf00cef2d5aa39e5c16e3181eb02ef2ae5eef"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
