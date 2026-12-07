# Latest ad scan

- Generated: `2026-12-07T15:04:27Z`
- Source manifest: [https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json](https://raw.githubusercontent.com/imu31465/Bloxd-Build-Monitor/main/.monitor-state.json)
- Environments: **3**
- JavaScript assets considered: **2235**
- Unique content hashes scanned or reused: **1490**
- High-confidence detections: **18**
- Published filter rules (total): **14**
- Fixed filters: **14**
- Dynamic chunk filters: **0**

> Filter rules are emitted only for explicitly approved detector signatures in isolated lazy-loaded chunks. `main.js` is never blocked automatically. When a signature disappears, its rule is removed rather than retaining a potentially stale chunk ID.

## Current detections

| Environment | Detector | Chunk | Source file | Evidence |
|---|---|---:|---|---|
| `bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `bloxd.io` | `adinplay-video-adapter` | `172` | `bundles/bloxd.io/chunks/js/172.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `bloxd.io` | `aditude-instream-adapter` | `174` | `bundles/bloxd.io/chunks/js/174.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `admob-mobile-adapter` | `171` | `bundles/bloxd.io/chunks/js/171.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `bloxd.io` | `coolmathgames-video-adapter` | `170` | `bundles/bloxd.io/chunks/js/170.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `preprod.bloxd.io` | `adinplay-video-adapter` | `172` | `bundles/preprod.bloxd.io/chunks/js/172.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `preprod.bloxd.io` | `aditude-instream-adapter` | `174` | `bundles/preprod.bloxd.io/chunks/js/174.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/preprod.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `admob-mobile-adapter` | `171` | `bundles/preprod.bloxd.io/chunks/js/171.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `preprod.bloxd.io` | `coolmathgames-video-adapter` | `170` | `bundles/preprod.bloxd.io/chunks/js/170.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdinPlaySdkAdaptor`, `aiptag`, `adplayer`, `renderBanner` |
| `staging.bloxd.io` | `adinplay-video-adapter` | `172` | `bundles/staging.bloxd.io/chunks/js/172.js` | `AdinPlaySdkAdaptor`, `api.adinplay.com`, `aiptag`, `startPreRoll`, `adplayer`, `renderBanner`, `aipDisplayTag` |
| `staging.bloxd.io` | `aditude-instream-adapter` | `174` | `bundles/staging.bloxd.io/chunks/js/174.js` | `AditudeSdkAdaptor`, `requestInstreamPlayer`, `edge.aditude.io`, `GenericVideoWrapper` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `main / non-chunk` | `bundles/staging.bloxd.io/main.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `admob-mobile-adapter` | `171` | `bundles/staging.bloxd.io/chunks/js/171.js` | `AdMobSdkAdaptor`, `ads.showRewarded`, `ads.showInterstitial`, `ads.showBanner`, `renderBanner` |
| `staging.bloxd.io` | `coolmathgames-video-adapter` | `170` | `bundles/staging.bloxd.io/chunks/js/170.js` | `CoolMathGamesSdkAdaptor`, `cmg-ads.js`, `cmgAdBreak`, `adBreakStart`, `adBreakComplete`, `adStartSoPause`, `adCompleteSoResume` |

## Filter rules

No rules were generated. The published list remains fail-open.

## Changes from previous scan

### Changed
- `{"chunk_id": "172", "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "1c843349dc20eda9d3c36f39e27ae86a02e489677cdffd56ddbb17a6f6649421", "path": "bundles/bloxd.io/chunks/js/172.js", "to_sha256": "fe1dc762f44be2c3fe51bf8adf849898d4e68b8173ce524eb2299918df2508ab"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "c9edf6f9c80da089edbb29915a4ba4eae837e95680d922ce7946cdac1feca821", "path": "bundles/bloxd.io/main.js", "to_sha256": "0dd23f067569f39e121e05b629aa6f84bbe7068be15a3c47c312a1bf63ffb274"}`
- `{"chunk_id": "174", "detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from_sha256": "df036f6b8127fa4e819e7b8b3c0ade59af57fddb014ee334c2fa7ec0ab3aacdc", "path": "bundles/bloxd.io/chunks/js/174.js", "to_sha256": "5d976659445b1d0e8a01d11aa9018fa525a5ef71ddcaad829d059dac7e6f2b00"}`
- `{"chunk_id": "171", "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "00ca279077e52b36170a00e57aada1d558dbc8bd2dcaf46c2293207e6e28d37d", "path": "bundles/bloxd.io/chunks/js/171.js", "to_sha256": "aa2a6c3e32d21a4a3f45e5aa7f9a73b2fd2914f4836edfa614eecab037c31aa3"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "c9edf6f9c80da089edbb29915a4ba4eae837e95680d922ce7946cdac1feca821", "path": "bundles/bloxd.io/main.js", "to_sha256": "0dd23f067569f39e121e05b629aa6f84bbe7068be15a3c47c312a1bf63ffb274"}`
- `{"chunk_id": "170", "detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from_sha256": "f9991bed5ff15474d5525bc1d2193cab37fba86b8148410dbd56ae4d92c260d4", "path": "bundles/bloxd.io/chunks/js/170.js", "to_sha256": "77293eeb98e4304d18e1864a8abdf68580da2e65a8610ca98c1f5e52abb5ada2"}`
- `{"chunk_id": "172", "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "1c843349dc20eda9d3c36f39e27ae86a02e489677cdffd56ddbb17a6f6649421", "path": "bundles/staging.bloxd.io/chunks/js/172.js", "to_sha256": "fe1dc762f44be2c3fe51bf8adf849898d4e68b8173ce524eb2299918df2508ab"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "c9edf6f9c80da089edbb29915a4ba4eae837e95680d922ce7946cdac1feca821", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "0dd23f067569f39e121e05b629aa6f84bbe7068be15a3c47c312a1bf63ffb274"}`
- `{"chunk_id": "174", "detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from_sha256": "df036f6b8127fa4e819e7b8b3c0ade59af57fddb014ee334c2fa7ec0ab3aacdc", "path": "bundles/staging.bloxd.io/chunks/js/174.js", "to_sha256": "5d976659445b1d0e8a01d11aa9018fa525a5ef71ddcaad829d059dac7e6f2b00"}`
- `{"chunk_id": "171", "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "00ca279077e52b36170a00e57aada1d558dbc8bd2dcaf46c2293207e6e28d37d", "path": "bundles/staging.bloxd.io/chunks/js/171.js", "to_sha256": "aa2a6c3e32d21a4a3f45e5aa7f9a73b2fd2914f4836edfa614eecab037c31aa3"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "c9edf6f9c80da089edbb29915a4ba4eae837e95680d922ce7946cdac1feca821", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "0dd23f067569f39e121e05b629aa6f84bbe7068be15a3c47c312a1bf63ffb274"}`
- `{"chunk_id": "170", "detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "f9991bed5ff15474d5525bc1d2193cab37fba86b8148410dbd56ae4d92c260d4", "path": "bundles/staging.bloxd.io/chunks/js/170.js", "to_sha256": "77293eeb98e4304d18e1864a8abdf68580da2e65a8610ca98c1f5e52abb5ada2"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
