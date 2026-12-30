# Latest ad scan

- Generated: `2026-12-30T10:35:41Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2133**
- Unique content hashes scanned or reused: **1422**
- High-confidence detections: **18**
- Published filter rules (total): **14**
- Fixed filters: **14**
- Dynamic chunk filters: **0**

> Filter rules are emitted only for explicitly approved detector signatures in isolated lazy-loaded chunks. `main.js` is never blocked automatically. When a signature disappears, its rule is removed rather than retaining a potentially stale chunk ID.

## Current detections

| Environment | Detector | Chunk | Source file | Evidence |
|---|---|---:|---|---|
| `bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `bloxd.io` | `adinplay-video-adapter` | `108` | `bundles/bloxd.io/chunks/js/108.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `bloxd.io` | `aditude-instream-adapter` | `225` | `bundles/bloxd.io/chunks/js/225.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `admob-mobile-adapter` | `223` | `bundles/bloxd.io/chunks/js/223.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `coolmathgames-video-adapter` | `222` | `bundles/bloxd.io/chunks/js/222.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `108` | `bundles/preprod.bloxd.io/chunks/js/108.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `preprod.bloxd.io` | `aditude-instream-adapter` | `225` | `bundles/preprod.bloxd.io/chunks/js/225.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `223` | `bundles/preprod.bloxd.io/chunks/js/223.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `coolmathgames-video-adapter` | `222` | `bundles/preprod.bloxd.io/chunks/js/222.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `108` | `bundles/staging.bloxd.io/chunks/js/108.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `staging.bloxd.io` | `aditude-instream-adapter` | `225` | `bundles/staging.bloxd.io/chunks/js/225.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `223` | `bundles/staging.bloxd.io/chunks/js/223.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `coolmathgames-video-adapter` | `222` | `bundles/staging.bloxd.io/chunks/js/222.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |

## Filter rules

No rules were generated. The published list remains fail-open.

## Changes from previous scan

### Changed
- `{"chunk_id": "108", "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "187dc2178de06b691017d75019deb6716570d5a13aea4044b5c08264bb2f6f7c", "path": "bundles/bloxd.io/chunks/js/108.js", "to_sha256": "0aec42eaf70d26361676406e61be45ab6dbaa858000c2e9d9683b3509c37d4b8"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "42d2588548809f3007779bfc67d0752d034c510aa141671d858fb9a56d0ffc05", "path": "bundles/bloxd.io/main.js", "to_sha256": "d649b5c35b3e6867df8e9ea6237d1eb3e19ce9b228e2bfdb708cb183091e70cb"}`
- `{"chunk_id": "225", "detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from_sha256": "b89c9e6ec3f9c0d2e254ed69addb7a19465d8bc67b70fda47749ffe0b5f10e06", "path": "bundles/bloxd.io/chunks/js/225.js", "to_sha256": "fc13f4a57043f0f3f96bd94a047a1109079692eccadc9b339dc25cf3dc84fd3b"}`
- `{"chunk_id": "223", "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "36e3b225af7522016a0efb9c4c67d72c94e0588a3f0c0e7c217ebf5d0ca50cbd", "path": "bundles/bloxd.io/chunks/js/223.js", "to_sha256": "547d65acdbe57e94a6a3112a8d84674c63ada619a51e03807e434cc88284bea3"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "42d2588548809f3007779bfc67d0752d034c510aa141671d858fb9a56d0ffc05", "path": "bundles/bloxd.io/main.js", "to_sha256": "d649b5c35b3e6867df8e9ea6237d1eb3e19ce9b228e2bfdb708cb183091e70cb"}`
- `{"chunk_id": "222", "detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from_sha256": "a80ce479eeaf9d271c4e4467db83911be929acb2687581e40d6e3a5104d0722d", "path": "bundles/bloxd.io/chunks/js/222.js", "to_sha256": "8f86d3a7891baf2c915677351295da47eca39d78918e2f6c19cf17fd74371f2d"}`
- `{"chunk_id": "108", "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "187dc2178de06b691017d75019deb6716570d5a13aea4044b5c08264bb2f6f7c", "path": "bundles/staging.bloxd.io/chunks/js/108.js", "to_sha256": "0aec42eaf70d26361676406e61be45ab6dbaa858000c2e9d9683b3509c37d4b8"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "42d2588548809f3007779bfc67d0752d034c510aa141671d858fb9a56d0ffc05", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "d649b5c35b3e6867df8e9ea6237d1eb3e19ce9b228e2bfdb708cb183091e70cb"}`
- `{"chunk_id": "225", "detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from_sha256": "b89c9e6ec3f9c0d2e254ed69addb7a19465d8bc67b70fda47749ffe0b5f10e06", "path": "bundles/staging.bloxd.io/chunks/js/225.js", "to_sha256": "fc13f4a57043f0f3f96bd94a047a1109079692eccadc9b339dc25cf3dc84fd3b"}`
- `{"chunk_id": "223", "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "36e3b225af7522016a0efb9c4c67d72c94e0588a3f0c0e7c217ebf5d0ca50cbd", "path": "bundles/staging.bloxd.io/chunks/js/223.js", "to_sha256": "547d65acdbe57e94a6a3112a8d84674c63ada619a51e03807e434cc88284bea3"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "42d2588548809f3007779bfc67d0752d034c510aa141671d858fb9a56d0ffc05", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "d649b5c35b3e6867df8e9ea6237d1eb3e19ce9b228e2bfdb708cb183091e70cb"}`
- `{"chunk_id": "222", "detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "a80ce479eeaf9d271c4e4467db83911be929acb2687581e40d6e3a5104d0722d", "path": "bundles/staging.bloxd.io/chunks/js/222.js", "to_sha256": "8f86d3a7891baf2c915677351295da47eca39d78918e2f6c19cf17fd74371f2d"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
