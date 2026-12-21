# Latest ad scan

- Generated: `2026-12-21T06:55:21Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2181**
- Unique content hashes scanned or reused: **1454**
- High-confidence detections: **18**
- Published filter rules (total): **14**
- Fixed filters: **14**
- Dynamic chunk filters: **0**

> Filter rules are emitted only for explicitly approved detector signatures in isolated lazy-loaded chunks. `main.js` is never blocked automatically. When a signature disappears, its rule is removed rather than retaining a potentially stale chunk ID.

## Current detections

| Environment | Detector | Chunk | Source file | Evidence |
|---|---|---:|---|---|
| `bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `bloxd.io` | `adinplay-video-adapter` | `112` | `bundles/bloxd.io/chunks/js/112.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `bloxd.io` | `aditude-instream-adapter` | `217` | `bundles/bloxd.io/chunks/js/217.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `admob-mobile-adapter` | `215` | `bundles/bloxd.io/chunks/js/215.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `coolmathgames-video-adapter` | `214` | `bundles/bloxd.io/chunks/js/214.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `112` | `bundles/preprod.bloxd.io/chunks/js/112.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `preprod.bloxd.io` | `aditude-instream-adapter` | `217` | `bundles/preprod.bloxd.io/chunks/js/217.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `215` | `bundles/preprod.bloxd.io/chunks/js/215.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `coolmathgames-video-adapter` | `214` | `bundles/preprod.bloxd.io/chunks/js/214.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `112` | `bundles/staging.bloxd.io/chunks/js/112.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `staging.bloxd.io` | `aditude-instream-adapter` | `217` | `bundles/staging.bloxd.io/chunks/js/217.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `215` | `bundles/staging.bloxd.io/chunks/js/215.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `coolmathgames-video-adapter` | `214` | `bundles/staging.bloxd.io/chunks/js/214.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |

## Filter rules

No rules were generated. The published list remains fail-open.

## Changes from previous scan

### Changed
- `{"chunk_id": "112", "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "a195b10c307cb7c78df9528cd470c38866e63426b78f079f5591befd318ee143", "path": "bundles/bloxd.io/chunks/js/112.js", "to_sha256": "0d8df11a8dee787a0395be028db1908536d9eca0f08d58f99eb28b9caff6e030"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "189fea212940d63bd0bd6c9d90fba86bca6b8d16c469e786b8b2463cd8f6f57c", "path": "bundles/bloxd.io/main.js", "to_sha256": "d46c52f5aae5402ecc4514e3c8500e74b41d3319db7aa4900bbf027b716925ed"}`
- `{"chunk_id": "217", "detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from_sha256": "202757129e3aab13c0b7d6e679fb71e4b271c8c5f2a445d220bd8fbcb7139fb1", "path": "bundles/bloxd.io/chunks/js/217.js", "to_sha256": "20662ece23e8c31ede0ddccd378de8bdd94e83e59b00f6a256e3085f544d1470"}`
- `{"chunk_id": "215", "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "8c221cea128fcf785a9a8722e59214d8c1038f6fe39d188bf8e8584e52fbf735", "path": "bundles/bloxd.io/chunks/js/215.js", "to_sha256": "2ca8cb9576d5c6c7ecd598769df3f89e3575084cf3d75bbfb3482fba6fb6d62c"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "189fea212940d63bd0bd6c9d90fba86bca6b8d16c469e786b8b2463cd8f6f57c", "path": "bundles/bloxd.io/main.js", "to_sha256": "d46c52f5aae5402ecc4514e3c8500e74b41d3319db7aa4900bbf027b716925ed"}`
- `{"chunk_id": "214", "detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from_sha256": "11526c54f4bdef8d284993b07e464ad92c6651a5b911433f561035c434203cff", "path": "bundles/bloxd.io/chunks/js/214.js", "to_sha256": "a68c7e0b47d3d21591c213b7da9cf45e054c41ec0d8a816f80a88c2dad0eacce"}`
- `{"chunk_id": "112", "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "a195b10c307cb7c78df9528cd470c38866e63426b78f079f5591befd318ee143", "path": "bundles/staging.bloxd.io/chunks/js/112.js", "to_sha256": "0d8df11a8dee787a0395be028db1908536d9eca0f08d58f99eb28b9caff6e030"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "189fea212940d63bd0bd6c9d90fba86bca6b8d16c469e786b8b2463cd8f6f57c", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "d46c52f5aae5402ecc4514e3c8500e74b41d3319db7aa4900bbf027b716925ed"}`
- `{"chunk_id": "217", "detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from_sha256": "202757129e3aab13c0b7d6e679fb71e4b271c8c5f2a445d220bd8fbcb7139fb1", "path": "bundles/staging.bloxd.io/chunks/js/217.js", "to_sha256": "20662ece23e8c31ede0ddccd378de8bdd94e83e59b00f6a256e3085f544d1470"}`
- `{"chunk_id": "215", "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "8c221cea128fcf785a9a8722e59214d8c1038f6fe39d188bf8e8584e52fbf735", "path": "bundles/staging.bloxd.io/chunks/js/215.js", "to_sha256": "2ca8cb9576d5c6c7ecd598769df3f89e3575084cf3d75bbfb3482fba6fb6d62c"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "189fea212940d63bd0bd6c9d90fba86bca6b8d16c469e786b8b2463cd8f6f57c", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "d46c52f5aae5402ecc4514e3c8500e74b41d3319db7aa4900bbf027b716925ed"}`
- `{"chunk_id": "214", "detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "11526c54f4bdef8d284993b07e464ad92c6651a5b911433f561035c434203cff", "path": "bundles/staging.bloxd.io/chunks/js/214.js", "to_sha256": "a68c7e0b47d3d21591c213b7da9cf45e054c41ec0d8a816f80a88c2dad0eacce"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
