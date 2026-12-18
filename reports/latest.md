# Latest ad scan

- Generated: `2026-12-18T02:17:00Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2172**
- Unique content hashes scanned or reused: **1448**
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

### Moved
- `{"detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from": ["209"], "to": ["217"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from": ["207", "bundles/bloxd.io/main.js"], "to": ["215", "bundles/bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from": ["206"], "to": ["214"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "preprod.bloxd.io", "from": ["209"], "to": ["217"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from": ["207", "bundles/preprod.bloxd.io/main.js"], "to": ["215", "bundles/preprod.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "preprod.bloxd.io", "from": ["206"], "to": ["214"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from": ["209"], "to": ["217"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from": ["207", "bundles/staging.bloxd.io/main.js"], "to": ["215", "bundles/staging.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from": ["206"], "to": ["214"]}`
### Changed
- `{"chunk_id": "112", "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "8cc10e96edee78e6d5929aea765e06cecdd7b691102fcf53cd18c8da1d2fbe0a", "path": "bundles/bloxd.io/chunks/js/112.js", "to_sha256": "b7f4e387a4ba319b99aff5bb1a38792c762022552853ea5cd895f8acb3b90106"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "c0a01a9d1663d0c60de210ffc793b8c641b5a52156b765d60c232903ab7f6599", "path": "bundles/bloxd.io/main.js", "to_sha256": "bcda47dd749bf968d70589209847af6fee34153fc8993e1b430d47eaf821c36e"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "c0a01a9d1663d0c60de210ffc793b8c641b5a52156b765d60c232903ab7f6599", "path": "bundles/bloxd.io/main.js", "to_sha256": "bcda47dd749bf968d70589209847af6fee34153fc8993e1b430d47eaf821c36e"}`
- `{"chunk_id": "112", "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "e3b62dd4be7c9f94eb8e40ab80adad7cd999018c1b8b8c93985acdd680f7f7a9", "path": "bundles/preprod.bloxd.io/chunks/js/112.js", "to_sha256": "06f148dd31936756e4304047ca48d29365d548a54bdce7533435fb9a700dc525"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "afb6209ea16ab686d9b59ef3088d9fa8856cf8458f5c15cff4aa3087745b6aa1", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "0ada10e5f2f0b028e2d52b02e4cdc8a87e141b138a2cf4f7bf5f2bdefb89c164"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from_sha256": "afb6209ea16ab686d9b59ef3088d9fa8856cf8458f5c15cff4aa3087745b6aa1", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "0ada10e5f2f0b028e2d52b02e4cdc8a87e141b138a2cf4f7bf5f2bdefb89c164"}`
- `{"chunk_id": "112", "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "8cc10e96edee78e6d5929aea765e06cecdd7b691102fcf53cd18c8da1d2fbe0a", "path": "bundles/staging.bloxd.io/chunks/js/112.js", "to_sha256": "b7f4e387a4ba319b99aff5bb1a38792c762022552853ea5cd895f8acb3b90106"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "c0a01a9d1663d0c60de210ffc793b8c641b5a52156b765d60c232903ab7f6599", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "bcda47dd749bf968d70589209847af6fee34153fc8993e1b430d47eaf821c36e"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "c0a01a9d1663d0c60de210ffc793b8c641b5a52156b765d60c232903ab7f6599", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "bcda47dd749bf968d70589209847af6fee34153fc8993e1b430d47eaf821c36e"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
