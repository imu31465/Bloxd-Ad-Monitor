# Latest ad scan

- Generated: `2026-12-20T14:39:31Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2181**
- Unique content hashes scanned or reused: **727**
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
- `{"chunk_id": "112", "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "b7f4e387a4ba319b99aff5bb1a38792c762022552853ea5cd895f8acb3b90106", "path": "bundles/bloxd.io/chunks/js/112.js", "to_sha256": "a195b10c307cb7c78df9528cd470c38866e63426b78f079f5591befd318ee143"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "bcda47dd749bf968d70589209847af6fee34153fc8993e1b430d47eaf821c36e", "path": "bundles/bloxd.io/main.js", "to_sha256": "189fea212940d63bd0bd6c9d90fba86bca6b8d16c469e786b8b2463cd8f6f57c"}`
- `{"chunk_id": "217", "detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from_sha256": "0644afc7708c8641867a3f378844be6c57f629850f56a3de2426bdb85a190808", "path": "bundles/bloxd.io/chunks/js/217.js", "to_sha256": "202757129e3aab13c0b7d6e679fb71e4b271c8c5f2a445d220bd8fbcb7139fb1"}`
- `{"chunk_id": "215", "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "5deb7a3cd2e84e996e6e1f95bc71607751be794cf6e4acc9736ad5a39e79239e", "path": "bundles/bloxd.io/chunks/js/215.js", "to_sha256": "8c221cea128fcf785a9a8722e59214d8c1038f6fe39d188bf8e8584e52fbf735"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "bcda47dd749bf968d70589209847af6fee34153fc8993e1b430d47eaf821c36e", "path": "bundles/bloxd.io/main.js", "to_sha256": "189fea212940d63bd0bd6c9d90fba86bca6b8d16c469e786b8b2463cd8f6f57c"}`
- `{"chunk_id": "214", "detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from_sha256": "85fe9f12a405fefd5f33fab69e53065aa34d0e733cafec86dbe93d7ede91cb9b", "path": "bundles/bloxd.io/chunks/js/214.js", "to_sha256": "11526c54f4bdef8d284993b07e464ad92c6651a5b911433f561035c434203cff"}`
- `{"chunk_id": "112", "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "06f148dd31936756e4304047ca48d29365d548a54bdce7533435fb9a700dc525", "path": "bundles/preprod.bloxd.io/chunks/js/112.js", "to_sha256": "a195b10c307cb7c78df9528cd470c38866e63426b78f079f5591befd318ee143"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "0ada10e5f2f0b028e2d52b02e4cdc8a87e141b138a2cf4f7bf5f2bdefb89c164", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "189fea212940d63bd0bd6c9d90fba86bca6b8d16c469e786b8b2463cd8f6f57c"}`
- `{"chunk_id": "217", "detector_id": "aditude-instream-adapter", "environment": "preprod.bloxd.io", "from_sha256": "1c63d73611981e492d2c6a0065b9db003ed7e655a477a75b6a45463cb39982e7", "path": "bundles/preprod.bloxd.io/chunks/js/217.js", "to_sha256": "202757129e3aab13c0b7d6e679fb71e4b271c8c5f2a445d220bd8fbcb7139fb1"}`
- `{"chunk_id": "215", "detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from_sha256": "c2148a1891e084a4bef7dcdbf91df39871c303b2e75aa68b4c1d75a5016d7e6e", "path": "bundles/preprod.bloxd.io/chunks/js/215.js", "to_sha256": "8c221cea128fcf785a9a8722e59214d8c1038f6fe39d188bf8e8584e52fbf735"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from_sha256": "0ada10e5f2f0b028e2d52b02e4cdc8a87e141b138a2cf4f7bf5f2bdefb89c164", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "189fea212940d63bd0bd6c9d90fba86bca6b8d16c469e786b8b2463cd8f6f57c"}`
- `{"chunk_id": "214", "detector_id": "coolmathgames-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "3454fbf06d4dba357f0b17950178f058bc00abd264528dff2f76caa6b0a39b5c", "path": "bundles/preprod.bloxd.io/chunks/js/214.js", "to_sha256": "11526c54f4bdef8d284993b07e464ad92c6651a5b911433f561035c434203cff"}`
- `{"chunk_id": "112", "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "b7f4e387a4ba319b99aff5bb1a38792c762022552853ea5cd895f8acb3b90106", "path": "bundles/staging.bloxd.io/chunks/js/112.js", "to_sha256": "a195b10c307cb7c78df9528cd470c38866e63426b78f079f5591befd318ee143"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "bcda47dd749bf968d70589209847af6fee34153fc8993e1b430d47eaf821c36e", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "189fea212940d63bd0bd6c9d90fba86bca6b8d16c469e786b8b2463cd8f6f57c"}`
- `{"chunk_id": "217", "detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from_sha256": "0644afc7708c8641867a3f378844be6c57f629850f56a3de2426bdb85a190808", "path": "bundles/staging.bloxd.io/chunks/js/217.js", "to_sha256": "202757129e3aab13c0b7d6e679fb71e4b271c8c5f2a445d220bd8fbcb7139fb1"}`
- `{"chunk_id": "215", "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "5deb7a3cd2e84e996e6e1f95bc71607751be794cf6e4acc9736ad5a39e79239e", "path": "bundles/staging.bloxd.io/chunks/js/215.js", "to_sha256": "8c221cea128fcf785a9a8722e59214d8c1038f6fe39d188bf8e8584e52fbf735"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "bcda47dd749bf968d70589209847af6fee34153fc8993e1b430d47eaf821c36e", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "189fea212940d63bd0bd6c9d90fba86bca6b8d16c469e786b8b2463cd8f6f57c"}`
- `{"chunk_id": "214", "detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "85fe9f12a405fefd5f33fab69e53065aa34d0e733cafec86dbe93d7ede91cb9b", "path": "bundles/staging.bloxd.io/chunks/js/214.js", "to_sha256": "11526c54f4bdef8d284993b07e464ad92c6651a5b911433f561035c434203cff"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
