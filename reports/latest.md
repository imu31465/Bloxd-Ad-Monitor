# Latest ad scan

- Generated: `2026-12-06T07:56:42Z`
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
- `{"chunk_id": "172", "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "11394e60e0a4d68321d3ef9f97117b49950d5e7c4d5c6fbd7e378a4f543ed1b4", "path": "bundles/bloxd.io/chunks/js/172.js", "to_sha256": "1c843349dc20eda9d3c36f39e27ae86a02e489677cdffd56ddbb17a6f6649421"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "bloxd.io", "from_sha256": "9f47bdde011f490a3b9420430ebe310dbbabff748808cdd153f2ddafd14d98f8", "path": "bundles/bloxd.io/main.js", "to_sha256": "c9edf6f9c80da089edbb29915a4ba4eae837e95680d922ce7946cdac1feca821"}`
- `{"chunk_id": "174", "detector_id": "aditude-instream-adapter", "environment": "bloxd.io", "from_sha256": "d42a2256abee87b778767008be9a9dbdb598f33f121df971543aa1b39b7ad35c", "path": "bundles/bloxd.io/chunks/js/174.js", "to_sha256": "df036f6b8127fa4e819e7b8b3c0ade59af57fddb014ee334c2fa7ec0ab3aacdc"}`
- `{"chunk_id": "171", "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "4c9c4d467a99789023e41cefe7efd577016d8cf48a4ca0df4b33fbb9ba4c0a90", "path": "bundles/bloxd.io/chunks/js/171.js", "to_sha256": "00ca279077e52b36170a00e57aada1d558dbc8bd2dcaf46c2293207e6e28d37d"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "bloxd.io", "from_sha256": "9f47bdde011f490a3b9420430ebe310dbbabff748808cdd153f2ddafd14d98f8", "path": "bundles/bloxd.io/main.js", "to_sha256": "c9edf6f9c80da089edbb29915a4ba4eae837e95680d922ce7946cdac1feca821"}`
- `{"chunk_id": "170", "detector_id": "coolmathgames-video-adapter", "environment": "bloxd.io", "from_sha256": "e27b4d44259d4ee9a5942b28ceb9b680df3a6a2c7e3eab63762c74daa7856c46", "path": "bundles/bloxd.io/chunks/js/170.js", "to_sha256": "f9991bed5ff15474d5525bc1d2193cab37fba86b8148410dbd56ae4d92c260d4"}`
- `{"chunk_id": "172", "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "be41b49fd852742d310e8d6457e80f8a2e4cbced800a983545f8feb1de703299", "path": "bundles/preprod.bloxd.io/chunks/js/172.js", "to_sha256": "26a3f662f527f8844f2824edcb66b81a75b69517822d12553cf9d3cb4638c403"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "369c3ecb8038688227edef94214dd146dd3f46cae1f90c11b8438a9898126d56", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "f5f9e34b34fb23aa40ddf280710d053beb2ead6dc62d1ebd117464273206ec2f"}`
- `{"chunk_id": "174", "detector_id": "aditude-instream-adapter", "environment": "preprod.bloxd.io", "from_sha256": "314d385fc86fa128fa99ae223f86b07c9c4f6793af93cae7728f3c0736967479", "path": "bundles/preprod.bloxd.io/chunks/js/174.js", "to_sha256": "99d9ddd7d6da59ae0aa8f6abed5f9b8516407379778e8e9da6e5c166b6a812b8"}`
- `{"chunk_id": "171", "detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from_sha256": "73e2130796dec5126b595d9ffdb47de60e491518b1a58d1ecb588a6e2ab733d2", "path": "bundles/preprod.bloxd.io/chunks/js/171.js", "to_sha256": "7e1d58531d02ca77fc7cbd513bf7c4bf27714e8482bc1f926cf18cd063731d0d"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "preprod.bloxd.io", "from_sha256": "369c3ecb8038688227edef94214dd146dd3f46cae1f90c11b8438a9898126d56", "path": "bundles/preprod.bloxd.io/main.js", "to_sha256": "f5f9e34b34fb23aa40ddf280710d053beb2ead6dc62d1ebd117464273206ec2f"}`
- `{"chunk_id": "170", "detector_id": "coolmathgames-video-adapter", "environment": "preprod.bloxd.io", "from_sha256": "199a4e44fea7beb70c76ed0813ad25238a00a714d070d3cee5f174d656e313c4", "path": "bundles/preprod.bloxd.io/chunks/js/170.js", "to_sha256": "0981b0ddab78430095e37c690255efb388bf6fed066b67d2819b1c4442433864"}`
- `{"chunk_id": "172", "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "11394e60e0a4d68321d3ef9f97117b49950d5e7c4d5c6fbd7e378a4f543ed1b4", "path": "bundles/staging.bloxd.io/chunks/js/172.js", "to_sha256": "1c843349dc20eda9d3c36f39e27ae86a02e489677cdffd56ddbb17a6f6649421"}`
- `{"chunk_id": null, "detector_id": "adinplay-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "9f47bdde011f490a3b9420430ebe310dbbabff748808cdd153f2ddafd14d98f8", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "c9edf6f9c80da089edbb29915a4ba4eae837e95680d922ce7946cdac1feca821"}`
- `{"chunk_id": "174", "detector_id": "aditude-instream-adapter", "environment": "staging.bloxd.io", "from_sha256": "d42a2256abee87b778767008be9a9dbdb598f33f121df971543aa1b39b7ad35c", "path": "bundles/staging.bloxd.io/chunks/js/174.js", "to_sha256": "df036f6b8127fa4e819e7b8b3c0ade59af57fddb014ee334c2fa7ec0ab3aacdc"}`
- `{"chunk_id": "171", "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "4c9c4d467a99789023e41cefe7efd577016d8cf48a4ca0df4b33fbb9ba4c0a90", "path": "bundles/staging.bloxd.io/chunks/js/171.js", "to_sha256": "00ca279077e52b36170a00e57aada1d558dbc8bd2dcaf46c2293207e6e28d37d"}`
- `{"chunk_id": null, "detector_id": "admob-mobile-adapter", "environment": "staging.bloxd.io", "from_sha256": "9f47bdde011f490a3b9420430ebe310dbbabff748808cdd153f2ddafd14d98f8", "path": "bundles/staging.bloxd.io/main.js", "to_sha256": "c9edf6f9c80da089edbb29915a4ba4eae837e95680d922ce7946cdac1feca821"}`
- `{"chunk_id": "170", "detector_id": "coolmathgames-video-adapter", "environment": "staging.bloxd.io", "from_sha256": "e27b4d44259d4ee9a5942b28ceb9b680df3a6a2c7e3eab63762c74daa7856c46", "path": "bundles/staging.bloxd.io/chunks/js/170.js", "to_sha256": "f9991bed5ff15474d5525bc1d2193cab37fba86b8148410dbd56ae4d92c260d4"}`

## Interpretation

A match means the configured signature was found in the archived JavaScript source. It does not prove the provider is selected for every player, region, or session. Blocking a detected adapter can affect the related ad flow; non-ad game logic is not intentionally targeted.
