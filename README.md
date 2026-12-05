# SEON v6 — Client-Minted Device Fingerprints, Sealed With a Custom Cipher

SEON's `agent.umd.js` (335 KB, v6.12.4) builds its entire device-fingerprint session **in the page, with zero network calls** — and the pre-encryption payload is a plain, readable **9,713-byte JSON tree** sitting right at the `JSON.stringify` boundary. Hook that one function and you own every signal before the custom cipher ever runs. The sharpest surprise: the wire session (`W;6.12.4;<salt>;<ciphertext>`) is sealed with a **homegrown non-WebCrypto cipher**, and rewriting the plaintext produces a *different, internally-valid* session with no payload MAC — even though the SDK ships its own anti-hook native-integrity layer that tries (and fails) to catch you.

---

## At a Glance

| | |
|---|---|
| **Read payload** | 🟢 Full 9,713-byte pre-encryption tree (`{"f":{...}}`, ~70 records) at `JSON.stringify` |
| **Tamper payload** | 🟢 Rewrite any signal before sealing → valid, distinct session |
| **Mint token** | 🟢 `getSession()` fully client-minted, zero network |
| **Verdict** | — Local harness only; no Fraud API key exercised (`n` = local-fulfill network-fingerprint error) |
| **Proof model** | Model 1/2 hybrid — client-minted opaque session string; 16 B random salt blocks verbatim replay, not live re-sealing |
| **Reviewed grade** | **4** (`dfp-redteam-seon`) |
| **Scope** | Authorized, own-stack only; all SEON telemetry fulfilled locally, nothing forwarded |
| **Atlas** | [dfp-redteam-index](https://github.com/JWally/dfp-redteam-index) · [Device Identity & Integrity dossier](https://github.com/JWally/dfp-redteam-index/blob/main/dossiers/02-device-identity-and-integrity.md) · [Integration & API Shapes](https://github.com/JWally/dfp-redteam-index/blob/main/guides/INTEGRATION_AND_API_SHAPES.md) · [Quirks & Novelties](https://github.com/JWally/dfp-redteam-index/blob/main/guides/QUIRKS_AND_NOVELTIES.md) · [Proof Models & Crypto](https://github.com/JWally/dfp-redteam-index/blob/main/guides/PROOF_MODELS_AND_CRYPTO.md) |

---

## How It Works & Integrates

SEON is a classic **Merchant-Backend Token-Relay** integration (see the [Integration & API Shapes guide](https://github.com/JWally/dfp-redteam-index/blob/main/guides/INTEGRATION_AND_API_SHAPES.md)). The flow:

1. The page loads `agent.umd.js` from `cdn.dfsdk.com` / `cdn.deviceinf.com` / `cdn.seonintelligence.com`.
2. The page calls `seon.getSession()` → returns an opaque `session` string.
3. The merchant forwards that string on checkout / signup / login to its own backend.
4. The backend calls SEON's **Fraud API v2** (`POST /SeonRestService/fraud-api/v2/`) synchronously and gets the verdict inline.

**Wire format:** `W;6.12.4;<16-byte random salt b64>;<custom-cipher ciphertext b64>` — ~2,832 B of high-entropy payload. The salt comes from a single `crypto.getRandomValues` call; the cipher is **custom** (no `crypto.subtle`, no AES-GCM anywhere in the bundle).

**Server API shape (what SEON returns vs. withholds):** SEON sits at the *transparent-telemetry* end of the disclosure spectrum. The Fraud API returns `fraud_score`, `state` (`APPROVE`/`REVIEW`/`DECLINE`), rich `device_details` (parsed OS/browser/device hash, VPN/proxy/Tor, emulator/VM flags), and — the interesting part — **`applied_rules[{id,name,operation,score}]`**, a full additive rule-by-rule ledger. That's great for fraud-ops explainability, but exposing `applied_rules` to untrusted callers would hand attackers a free scoring oracle. The rules are merchant-editable, so the weights *must* be visible to the merchant — the withholding is minimal by design.

---

## How We Took It Apart

Three chokepoints, all in-page:

- **`JSON.stringify` hook (the money shot).** The SDK builds the fingerprint as a JSON record tree `{"f":{...}}` and stringifies it *before* sealing. Hooking `JSON.stringify` captured the complete **9,713-byte, ~70-record** plaintext tree — canvas/webgl/audio hashes, WebRTC IPs, timezone, screen, connection, UA/languages/cores, CSS media, permissions, per-record status codes, and error strings.
- **`_0x20ba` decoder patch.** The bundle uses `_0x`-style base64+URI string obfuscation. Injecting a log into the in-flight decoder dumped **2,857 plaintext strings** — the full signal surface, endpoints, blocklists, and field names.
- **Tamper differential.** Patching `JSON.stringify` to rewrite tree fields before the SDK's own sealing ran produced three distinct sessions (tz/canvas rewrite, `webdriver` flip) — all internally valid, no payload MAC or integrity catch.

We also hooked `btoa`/`atob` (ciphertext + salt boundary), `crypto.getRandomValues`, `TextEncoder`, and `fetch` (fulfilled locally). The custom cipher itself was **not inverted** — we didn't need to, because the `JSON.stringify` chokepoint exposes the complete plaintext before encryption. The session confidentiality wasn't the target; the trust model was.

**The anti-hook layer we walked straight through.** The bundle *does* ship native-integrity checks — `[native code]`, `at Function.toString`, `at Object.apply`, `getOwnPropertyDescriptor(s)`, `getPrototypeOf` — i.e. it verifies `Function.prototype.toString` output and inspects stack frames for wrapped natives. It just never MACs the fingerprint tree, so a clean `JSON.stringify` wrapper that leaves `Function.prototype.toString` intact sails past it. The integrity layer guards the *SDK's own functions*, not the *payload*.

---

## Signals, Tells & Live Behavior

The record tree is lettered, and the values below are from this headless run:

| Key | Signal | Observed value |
|---|---|---|
| `f.2` | screen dims | `[22,38]` etc. |
| `f.3` | geolocation | `{lat:0,long:0,accuracy:0,status:-1}` |
| `f.5` | permissions | full permission list + granted/denied |
| `f.6` | WebGL renderer | `ANGLE (Google, Vulkan 1.3.0 (SwiftShader…))` |
| `f.8` | webdriver | `false` |
| `f.9` | devtools-open | `true` (CDP stack-frame probe) |
| `f.13` | canvas hash | `93b5d4a255d9a775736e677572c5b1ac` |
| `f.30` | incognito flag | `false` |
| `f.34` | pointer coords | `{x:-0.5,y:-0.5}` |
| `f.43` | network info | `{rtt:0,effectiveType:"4g",downlink:9.9,saveData:false}` |
| `f.46` | AI APIs | `{languageDetector:"absent",summarizer:"absent",ModelContext:"absent"}` |
| `f.49` | gzip blob | `H4sIAAAA…` (compressed signal blob) |
| `f.b` | UA | `Mozilla/5.0 … HeadlessChrome/148…` (×4 realms) |
| `f.c/d` | language(s) | `en-US` / `["en-US"]` |
| `f.e` | hw concurrency | `12` |
| `f.g` | local WebRTC IPs | `["192.168.68.75"]` |
| `f.h` | public WebRTC IP | `["107.210.133.127"]` |
| `f.j` | timezone | `America/Chicago` |
| `f.k` | tz offset | `-05:00` |
| `f.l` | platform | `Linux x86_64` |
| `f.m` | screen full | `{a:1280,b:720,…orientation:"landscape-primary"}` |
| `f.F` | CSS media | `{prefers-color-scheme,color-gamut,pointer,hover,…}` (30 fields) |
| `f.s` | sealed sub-blob | base64 blob, `c:900` |
| `f.V` | audio timing | `[90,11.1,73.9,0,…]` |
| `f.b` (outer) | browser hash | `13dbc0f0e79b21f7c7de439811634558` |
| `m` | SDK meta | `{t:1053,s:"js-6.12.4-umd-prod",i:"72c7862c…",c:124}` |
| `l` (outer) | large blob | encoded (behavioral/network) |
| `n` | network status | `Error: Network fingerprint is not valid` (local) |

**The 4th UA realm is a live `SharedWorker` construction, not a read.** Record `3` carries `"e":"SecurityError: Failed to construct 'SharedWorker': Access to shared workers is denied to origin 'null'."` — SEON actively *builds* a cross-realm worker and records the thrown error. It's backed by a full realm-hopping toolkit in the decoded table: `MessageChannel`/`port1`/`port2`/`postMessage`, `BroadcastChannel`, `ServiceWorker`/`ServiceWorkerContainer`/`ServiceWorkerRegistration`, `MutationObserver`, an offscreen `srcdoc` iframe (`appendChild` + `div` + `-9999px` + `position:absolute`), and a `createObjectURL` + `text/javascript` + `onconnect = function(e){ var port = e.port…` **blob-URL SharedWorker bootstrap**.

**Fraud-browser detection** is a whole subsystem, and it's wider than "affiliate links": a full **EasyList/AdGuard ad-blocker ruleset** (`easyList`, `easyListChina`, `easyListCookie`, `adGuardAnnoyances`, `adBlockFinland`) with honeypot elements (`#adblock-honeypot`, `.adblocker-root`, `.wp_adblock_detect`, `adBlockWarningRemoval`); a **macOS/iOS installed-app catalog** (`1Password.app`, `Bitdefender`, `Brave Browser.app`, `DuckDuckGo.app`, `Endpoint Security for Mac.app`, `ExpressVPN.app`, `Ghostery – Privacy Ad Blocker.app`, `LastPass.app`, `/private/var/mobile/Media/PhotoData/external`); native-app webview bridges (`AlipayJSBridge`, `ToutiaoJSBridge`, `byteWebBridge`, `TelegramWebviewProxy`, `TwitterJSBridge`, `KakaoTalk`, `LIFF`, `snapchat`, `JESR`, `FBNavbar`); a large `com.*` package catalog (`com.openai.chat`, `com.roblox.robloxmobile`, `com.duolingo.DuolingoMobile`, `com.google.ios.youtube`, …); and the full instrumentation/webdriver sweep — `frida`, `xposed`, `callPhantom`/`_phantom`, `callSelenium`/`_selenium`/`_Selenium_IDE_Recorder`, `__webdriver_script_fn`, `__driver_evaluate`, `__webdriver_evaluate`, `__selenium_evaluate`, `__fxdriver_evaluate`, `__driver_unwrapped`, `__webdriver_unwrapped`.

**The sensor/behavioral surface is far wider than pointer coords.** The decoded table carries `DeviceMotionEvent`, `DeviceOrientationEvent`, `Gyroscope`, `PressureObserver`/`PressureRecord` (a rare modern probe), `Clipboard`, `getBattery`, EME/DRM (`requestMediaKeySystemAccess`, legacy `MSMediaKeys`), `MediaCapabilities`, `AudioWorklet`, `OfflineAudioContext`, and **TTS voice enumeration** (`speechSynthesis`/`getVoices`). WebRTC is explicit: `stun:stun.l.google.com:19302`, `iceServers`, `createDataChannel`, `createOffer`, and the `onicecandidate`/`onicegatheringstatechange`/`oniceconnectionstatechange` hooks. There's also a full Performance side-channel (`PerformanceServerTiming`, `PerformanceObserver`, `PerformanceNavigationTiming`, `PerformanceResourceTiming`, `LargestContentfulPaint`, `PerformanceLongAnimationFrameTiming`, `NotRestoredReasonDetails`), UA-CH (`userAgentData`, `isWebKit`/`isTrident`/`isAndroid`), WebGL extension enumeration (`WEBGL_debug_renderer_info`, `getSupportedExtensions`), font metrics (`measureText`/`fontBoundingBoxAscent`), and a dedicated **JS-engine math fingerprint** record: `{"Math.acos(0.123)":1.4474840516030247,"Math.acos(Math.SQRT1_2)":0.7853981633974483,"Math.acosh(Math.PI)":1.811526272460853,…}`.

---

## Quirks & Novelties

- **WebMCP / browser-native AI-agent probing (`f.46`).** SEON doesn't just check `languageDetector`/`summarizer` — the decoded table also carries **`ModelContext`** (the browser-native **WebMCP** surface) and `outputLanguage`, alongside `duckduckgo`/`brave`. It's fingerprinting whether the browser exposes AI-agent tooling, not just on-device summarizers. A materially bigger AI-agent tell than a summarizer check.
- **Cross-realm construction trap.** The 4th UA record is a live `SharedWorker` construction that throws `SecurityError: … denied to origin 'null'`, backed by the `MessageChannel`/`BroadcastChannel`/`ServiceWorker`/`MutationObserver`/`srcdoc`-iframe/`createObjectURL` blob-worker toolkit above. SEON doesn't just read realms — it *builds* them and records the failure.
- **Anti-hook native-integrity layer.** `[native code]`, `at Function.toString`, `at Object.apply`, `getOwnPropertyDescriptor(s)`, `getPrototypeOf` — SEON verifies `Function.prototype.toString` output and inspects stack frames for wrapped natives. The *payload* has no MAC, but the *SDK* does try to detect hooks. (A clean `JSON.stringify` wrapper that leaves `toString` intact still walks through.)
- **CDP stack-frame devtools detection (`f.9`).** The devtools-open flag is backed by DevTools-protocol frame signatures — `callFunctionOn@`, `evaluate@` — plus autofill pseudo-class probing (`:autofill`, `:-webkit-autofill`) and keyboard-event names (`Tab`/`ArrowUp`/`ArrowDown`/`ArrowLeft`). It's protocol-frame inspection, not just a timing heuristic.
- **Configurable DNS exfil channel.** The SDK resolves hash-prefixed subdomains under `*.seondnsresolve.com` as an out-of-band resolver fingerprint — but the host is an **init option** (`dnsResolverDomain`), alongside `networkTimeoutMs`/`fieldTimeoutMs`/`maxLength`/`region`/`windowLocation`. `seondnsresolve.com` is the default, not the only target. Sneaky and firewall-friendly.
- **Installed-app + ad-blocker fingerprint.** A macOS/iOS app catalog (VPN, password managers, privacy browsers, EDR, `com.openai.chat`) plus a full EasyList/AdGuard ruleset with honeypot elements — SEON fingerprints security tooling and ad-blockers, not just affiliate links. The client carries the blocklist, not the server.
- **Custom cipher, no WebCrypto.** A homegrown `W;ver;salt;cipher` scheme with a single `getRandomValues` salt call — deliberately avoiding `crypto.subtle`/AES-GCM. The 16 B salt stops verbatim replay but not live re-sealing.
- **Gzipped sub-blob (`f.49`).** A `H4sI…` gzip stream embedded inside the JSON tree, produced by a `CompressionStream`-style pipeline (`pipeThrough`/`arrayBuffer`/`TextEncoder`) — a compressed signal blob nested in the plaintext.

---

## Strengths, Weaknesses & Builder Takeaway

**Copy:**
- Server-side Fraud API fusion — device telemetry paired with IP/email/phone/velocity/graph rules, kept strictly server-side.
- Explicit rule-explainability (`applied_rules`) surfaced to fraud-ops, not to the client.
- DNS side-channel adds resolver/network metadata the page can't easily fake — and it's configurable per deployment.
- Genuinely deep anti-detect surface: cross-realm construction, CDP-frame devtools detection, native-integrity anti-hook checks, installed-app + ad-blocker + webview-bridge catalogs, and a WebMCP AI-agent probe.

**Avoid:**
- Purely client-minted, zero-network session tokens. Any script that can hook `JSON.stringify` can launder every signal or mint unlimited fresh device IDs before the custom cipher ever runs.
- No MAC/integrity over the *payload* tree — the seal authenticates nothing the client didn't already control. The anti-hook layer guards the SDK's own functions, not the fingerprint, so a clean wrapper defeats it.

**Takeaway:** the client is a *carrier*, not a *proof*. SEON's real boundary is the Fraud API's server-side scoring (TLS/JA3/IP correlation, behavioral, device-history). Everything before that is attacker-controlled — and the SDK's own integrity checks are aimed at protecting its functions, not the data it ships.

---

## Demo, Artifacts & Files

**Watch the capture** (terminal capture of `scripts/demo-seon.py` printing the complete payload tree — canvas, webgl, fonts, screen, UA probes — as it exists before the custom cipher seals it, no truncation):

<img src="assets/videos/full-payload-demo.gif" width="720" alt="SEON full payload demo" />

<video controls preload="metadata" width="720"><source src="assets/videos/full-payload-demo.mp4" type="video/mp4"></video>

Reproduce it yourself:

```bash
python3 scripts/demo-seon.py artifacts/plaintext2.json
```

Full payload artifacts: [plaintext2.json](artifacts/plaintext2.json) ·
[full-tree.json](artifacts/full-tree.json) ·
[tamper-results.json](artifacts/tamper-results.json)
[Download the mp4](https://raw.githubusercontent.com/JWally/dfp-redteam-seon/main/assets/videos/full-payload-demo.mp4)

**See it live — screenshot of the full payload:**

![SEON — session format + readable pre-encryption tree + tamper differential (full page)](screenshots/seon-full.png)

*Full-page capture of `scripts/seon-visual.mjs` (headed demo): the client-minted session wire format, the complete 9,713-byte readable fingerprint tree (every record with value + status), and the tamper differential.*

**Files in this repo:**

- `SEON_WRITEUP_2026_10_31.md` — full writeup
- `SEON_WRITEUP_2026_10_31.pdf` — PDF version
- `SEON_PAYLOAD_SCREENSHOT_2026_10_31.pdf` — payload screenshot
- `scripts/` — `demo-seon.py`, `seon-visual.mjs`, and supporting harness
- `artifacts/` — `plaintext2.json`, `full-tree.json`, `tamper-results.json`
- `screenshots/` — `seon-full.png`
- `assets/videos/` — `full-payload-demo.gif`, `full-payload-demo.mp4`

---

## Honesty / Scope Notes

Authorized, own-stack only; **all SEON telemetry fulfilled locally** — no customer/prod traffic, nothing forwarded to SEON. We did **not** forge a server-side verdict or contact SEON's API; the `n` "Network fingerprint is not valid" status is from the local fulfill. The custom cipher is unbroken here — we read the *plaintext before encryption* (the same boundary every client-side red team uses), so session confidentiality wasn't the target; the trust model was.
