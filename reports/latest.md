# Latest ad scan

- Generated: `2026-12-24T07:56:03Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2115**
- Unique content hashes scanned or reused: **705**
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
| `bloxd.io` | `aditude-instream-adapter` | `220` | `bundles/bloxd.io/chunks/js/220.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `admob-mobile-adapter` | `218` | `bundles/bloxd.io/chunks/js/218.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `coolmathgames-video-adapter` | `217` | `bundles/bloxd.io/chunks/js/217.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `106` | `bundles/preprod.bloxd.io/chunks/js/106.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `preprod.bloxd.io` | `aditude-instream-adapter` | `220` | `bundles/preprod.bloxd.io/chunks/js/220.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `218` | `bundles/preprod.bloxd.io/chunks/js/218.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `coolmathgames-video-adapter` | `217` | `bundles/preprod.bloxd.io/chunks/js/217.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `106` | `bundles/staging.bloxd.io/chunks/js/106.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `staging.bloxd.io` | `aditude-instream-adapter` | `220` | `bundles/staging.bloxd.io/chunks/js/220.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `218` | `bundles/staging.bloxd.io/chunks/js/218.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `coolmathgames-video-adapter` | `217` | `bundles/staging.bloxd.io/chunks/js/217.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |

## Filter rules

No rules were generated. The published list remains fail-open.

## Changes from previous scan

### Moved
- `{"detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from": ["219"], "to": ["220"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from": ["217", "bundles/bloxd.io/main.js"], "to": ["218", "bundles/bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from": ["216"], "to": ["217"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "preprod.bloxd.io", "from": ["219"], "to": ["220"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from": ["217", "bundles/preprod.bloxd.io/main.js"], "to": ["218", "bundles/preprod.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "preprod.bloxd.io", "from": ["216"], "to": ["217"]}`
- `{"detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from": ["219"], "to": ["220"]}`
- `{"detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from": ["217", "bundles/staging.bloxd.io/main.js"], "to": ["218", "bundles/staging.bloxd.io/main.js"]}`
- `{"detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from": ["216"], "to": ["217"]}`
### Changed
- `{"chunk_id": "106", "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "32c9c4bf7b9cf940570c5d3440e42a45160df3b42d8ac525e248651037d68f3e", "path": "bundles/bloxd.io/chunks/js/106.js", "to_sha256": "40cec57585ef047c251447ba5d74f98dbef394dd9de99795196742cb0b35db7f"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "6ec801d76ea4384f294ba416cd776026a027345c2dee0ec8eb428793fa590835", "path": "bundles/bloxd.io/main.js", "to_sha256": "3987ad76b2429672643ef57859c94e35ae2732486970895934f1cb885c5ab835"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "6ec801d76ea4384f294ba416cd776026a027345c2dee0ec8eb428793fa590835", "path": "bundles/bloxd.io/main.js", "to_sha256": "3987ad76b2429672643ef57859c94e35ae2732486970895934f1cb885c5ab835"}`
- `{"chunk_id": "106", "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "dff2d2142206e1e60a1a2e5700ec69cf1afc1c8703357bf58c7061815110ec37", "path": "bundles/preprod.bloxd.io/chunks/js/106.js", "to_sha256": "40cec57585ef047c251447ba5d74f98dbef394dd9de99795196742cb0b35db7f"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "4aaaf26f3b136ce9853f77cc71b9a00ddb00f550f4e17929d8453063ccaa167d", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "3987ad76b2429672643ef57859c94e35ae2732486970895934f1cb885c5ab835"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from_sha256": "4aaaf26f3b136ce9853f77cc71b9a00ddb00f550f4e17929d8453063ccaa167d", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "3987ad76b2429672643ef57859c94e35ae2732486970895934f1cb885c5ab835"}`
- `{"chunk_id": "106", "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "32c9c4bf7b9cf940570c5d3440e42a45160df3b42d8ac525e248651037d68f3e", "path": "bundles/staging.bloxd.io/chunks/js/106.js", "to_sha256": "40cec57585ef047c251447ba5d74f98dbef394dd9de99795196742cb0b35db7f"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "6ec801d76ea4384f294ba416cd776026a027345c2dee0ec8eb428793fa590835", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "3987ad76b2429672643ef57859c94e35ae2732486970895934f1cb885c5ab835"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "6ec801d76ea4384f294ba416cd776026a027345c2dee0ec8eb428793fa590835", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "3987ad76b2429672643ef57859c94e35ae2732486970895934f1cb885c5ab835"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
