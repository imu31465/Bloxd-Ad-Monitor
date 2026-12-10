# Latest ad scan

- Generated: `2026-12-10T04:19:20Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2277**
- Unique content hashes scanned or reused: **759**
- High-confidence detections: **18**
- Published filter rules (total): **14**
- Fixed filters: **14**
- Dynamic chunk filters: **0**

> Filter rules are emitted only for explicitly approved detector signatures in isolated lazy-loaded chunks. `main.js` is never blocked automatically. When a signature disappears, its rule is removed rather than retaining a potentially stale chunk ID.

## Current detections

| Environment | Detector | Chunk | Source file | Evidence |
|---|---|---:|---|---|
| `bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `bloxd.io` | `adinplay-video-adapter` | `103` | `bundles/bloxd.io/chunks/js/103.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `bloxd.io` | `aditude-instream-adapter` | `178` | `bundles/bloxd.io/chunks/js/178.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `admob-mobile-adapter` | `176` | `bundles/bloxd.io/chunks/js/176.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `coolmathgames-video-adapter` | `175` | `bundles/bloxd.io/chunks/js/175.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `103` | `bundles/preprod.bloxd.io/chunks/js/103.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `preprod.bloxd.io` | `aditude-instream-adapter` | `178` | `bundles/preprod.bloxd.io/chunks/js/178.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `176` | `bundles/preprod.bloxd.io/chunks/js/176.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `coolmathgames-video-adapter` | `175` | `bundles/preprod.bloxd.io/chunks/js/175.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `103` | `bundles/staging.bloxd.io/chunks/js/103.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `staging.bloxd.io` | `aditude-instream-adapter` | `178` | `bundles/staging.bloxd.io/chunks/js/178.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `176` | `bundles/staging.bloxd.io/chunks/js/176.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `coolmathgames-video-adapter` | `175` | `bundles/staging.bloxd.io/chunks/js/175.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |

## Filter rules

No rules were generated. The published list remains fail-open.

## Changes from previous scan

### Moved
- `{"detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from": ["179"], "to": ["178"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from": ["177", "bundles/bloxd.io/main.js"], "to": ["176", "bundles/bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from": ["176"], "to": ["175"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "preprod.bloxd.io", "from": ["179"], "to": ["178"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from": ["177", "bundles/preprod.bloxd.io/main.js"], "to": ["176", "bundles/preprod.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "preprod.bloxd.io", "from": ["176"], "to": ["175"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from": ["179"], "to": ["178"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from": ["177", "bundles/staging.bloxd.io/main.js"], "to": ["176", "bundles/staging.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from": ["176"], "to": ["175"]}`
### Changed
- `{"chunk_id": "103", "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "bce29e891f911df8f54d12cd9f9c033faf5005662b8bd74c5f989a386105bab1", "path": "bundles/bloxd.io/chunks/js/103.js", "to_sha256": "0d75400bc458789c97ff7ea598c63d1e9422f3a9685216a8ac4ba9160256eee5"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "1d80094368251db61ed664a77cbe772eac712bf135c1979b11153e415a3de659", "path": "bundles/bloxd.io/main.js", "to_sha256": "6f0d6dd3f94940ca18185e451333cefaf143b6e05c287e306b0f1f750f850b9c"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "1d80094368251db61ed664a77cbe772eac712bf135c1979b11153e415a3de659", "path": "bundles/bloxd.io/main.js", "to_sha256": "6f0d6dd3f94940ca18185e451333cefaf143b6e05c287e306b0f1f750f850b9c"}`
- `{"chunk_id": "103", "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "24c7b76f88f7b301dcebea45a4d267cbce7a698eec0123f7adaa42f97d1a4611", "path": "bundles/preprod.bloxd.io/chunks/js/103.js", "to_sha256": "0d75400bc458789c97ff7ea598c63d1e9422f3a9685216a8ac4ba9160256eee5"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "6ed970be727adc41e2b59ad932bbed61b42b9b618c3da63423f218d536221da2", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "6f0d6dd3f94940ca18185e451333cefaf143b6e05c287e306b0f1f750f850b9c"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from_sha256": "6ed970be727adc41e2b59ad932bbed61b42b9b618c3da63423f218d536221da2", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "6f0d6dd3f94940ca18185e451333cefaf143b6e05c287e306b0f1f750f850b9c"}`
- `{"chunk_id": "103", "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "bce29e891f911df8f54d12cd9f9c033faf5005662b8bd74c5f989a386105bab1", "path": "bundles/staging.bloxd.io/chunks/js/103.js", "to_sha256": "0d75400bc458789c97ff7ea598c63d1e9422f3a9685216a8ac4ba9160256eee5"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "1d80094368251db61ed664a77cbe772eac712bf135c1979b11153e415a3de659", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "6f0d6dd3f94940ca18185e451333cefaf143b6e05c287e306b0f1f750f850b9c"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "1d80094368251db61ed664a77cbe772eac712bf135c1979b11153e415a3de659", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "6f0d6dd3f94940ca18185e451333cefaf143b6e05c287e306b0f1f750f850b9c"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
