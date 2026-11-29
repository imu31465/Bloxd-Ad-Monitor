# Latest ad scan

- Generated: `2026-11-29T22:55:26Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2132**
- Unique content hashes scanned or reused: **1421**
- High-confidence detections: **18**
- Published filter rules (total): **14**
- Fixed filters: **14**
- Dynamic chunk filters: **0**

> Filter rules are emitted only for explicitly approved detector signatures in isolated lazy-loaded chunks. `main.js` is never blocked automatically. When a signature disappears, its rule is removed rather than retaining a potentially stale chunk ID.

## Current detections

| Environment | Detector | Chunk | Source file | Evidence |
|---|---|---:|---|---|
| `bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `bloxd.io` | `adinplay-video-adapter` | `173` | `bundles/bloxd.io/chunks/js/173.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `bloxd.io` | `aditude-instream-adapter` | `175` | `bundles/bloxd.io/chunks/js/175.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `admob-mobile-adapter` | `172` | `bundles/bloxd.io/chunks/js/172.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `coolmathgames-video-adapter` | `171` | `bundles/bloxd.io/chunks/js/171.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `173` | `bundles/preprod.bloxd.io/chunks/js/173.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `preprod.bloxd.io` | `aditude-instream-adapter` | `175` | `bundles/preprod.bloxd.io/chunks/js/175.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `172` | `bundles/preprod.bloxd.io/chunks/js/172.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `coolmathgames-video-adapter` | `171` | `bundles/preprod.bloxd.io/chunks/js/171.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `173` | `bundles/staging.bloxd.io/chunks/js/173.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `staging.bloxd.io` | `aditude-instream-adapter` | `175` | `bundles/staging.bloxd.io/chunks/js/175.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `172` | `bundles/staging.bloxd.io/chunks/js/172.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `coolmathgames-video-adapter` | `171` | `bundles/staging.bloxd.io/chunks/js/171.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |

## Filter rules

No rules were generated. The published list remains fail-open.

## Changes from previous scan

### Changed
- `{"chunk_id": "173", "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "a30bc623e327178ae5bf0713e09d39805a429bc0a2e6dfdf28b143fed5fe2b60", "path": "bundles/bloxd.io/chunks/js/173.js", "to_sha256": "aedab728fdf114dd4953b26523172fdbd6201d656410a09e7713e93fe3fcc6e1"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "92b8e8643c7a6b782d3ab1308542d0285df3fe2dfb22b44024ae1aa4df136fbc", "path": "bundles/bloxd.io/main.js", "to_sha256": "c955b69951d38f18cf4d2e1faf57a8f0eca96c52af191f360e5d2c1bb1eb07ae"}`
- `{"chunk_id": "175", "detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from_sha256": "706d5822a8c5e5be1ba37a68d7126693c15512c114b5397786772c34a0a8eaae", "path": "bundles/bloxd.io/chunks/js/175.js", "to_sha256": "89b48128fe435195ddaeb4aa3b8b9fa91ae46937418d5b19c2a9553f107fc937"}`
- `{"chunk_id": "172", "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "d37210bd86516c867b554cc4ccd9964dd917a8829d6a66fba0214788bdd61870", "path": "bundles/bloxd.io/chunks/js/172.js", "to_sha256": "589334e6b7c455970f981b3aa2e8882d3d999a0caf67180b3959f22afa7b23d7"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "92b8e8643c7a6b782d3ab1308542d0285df3fe2dfb22b44024ae1aa4df136fbc", "path": "bundles/bloxd.io/main.js", "to_sha256": "c955b69951d38f18cf4d2e1faf57a8f0eca96c52af191f360e5d2c1bb1eb07ae"}`
- `{"chunk_id": "171", "detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from_sha256": "d9ff2df21e9b98c89c2903549ff6b035769acd776e7a3905297ba0ad36ffabff", "path": "bundles/bloxd.io/chunks/js/171.js", "to_sha256": "210c3b81a9180f530e306881fc7977fff610a8ae6532afd4db31cc11a2f3ea7e"}`
- `{"chunk_id": "173", "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "a30bc623e327178ae5bf0713e09d39805a429bc0a2e6dfdf28b143fed5fe2b60", "path": "bundles/staging.bloxd.io/chunks/js/173.js", "to_sha256": "aedab728fdf114dd4953b26523172fdbd6201d656410a09e7713e93fe3fcc6e1"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "92b8e8643c7a6b782d3ab1308542d0285df3fe2dfb22b44024ae1aa4df136fbc", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "c955b69951d38f18cf4d2e1faf57a8f0eca96c52af191f360e5d2c1bb1eb07ae"}`
- `{"chunk_id": "175", "detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from_sha256": "706d5822a8c5e5be1ba37a68d7126693c15512c114b5397786772c34a0a8eaae", "path": "bundles/staging.bloxd.io/chunks/js/175.js", "to_sha256": "89b48128fe435195ddaeb4aa3b8b9fa91ae46937418d5b19c2a9553f107fc937"}`
- `{"chunk_id": "172", "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "d37210bd86516c867b554cc4ccd9964dd917a8829d6a66fba0214788bdd61870", "path": "bundles/staging.bloxd.io/chunks/js/172.js", "to_sha256": "589334e6b7c455970f981b3aa2e8882d3d999a0caf67180b3959f22afa7b23d7"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "92b8e8643c7a6b782d3ab1308542d0285df3fe2dfb22b44024ae1aa4df136fbc", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "c955b69951d38f18cf4d2e1faf57a8f0eca96c52af191f360e5d2c1bb1eb07ae"}`
- `{"chunk_id": "171", "detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "d9ff2df21e9b98c89c2903549ff6b035769acd776e7a3905297ba0ad36ffabff", "path": "bundles/staging.bloxd.io/chunks/js/171.js", "to_sha256": "210c3b81a9180f530e306881fc7977fff610a8ae6532afd4db31cc11a2f3ea7e"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
