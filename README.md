# SEON v6 — Client-Minted Device Fingerprints, Sealed With a Custom Cipher

SEON's `agent.umd.js` (335 KB, v6.12.4) builds its entire device-fingerprint session **in the page, with zero network calls** — and the pre-encryption payload is a plain, readable **9,713-byte JSON tree** sitting right at the `JSON.stringify` boundary. Hook that one function and you own every signal before the custom cipher ever runs. The sharpest surprise: the wire session (`W;6.12.4;<salt>;<ciphertext>`) is sealed with a **homegrown non-WebCrypto cipher**, and rewriting the plaintext produces a *different, internally-valid* session with no client-side integrity complaint.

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
- **Tamper differential.** Patching `JSON.stringify` to rewrite tree fields before the SDK's own sealing ran produced three distinct sessions (tz/canvas rewrite, `webdriver` flip) — all internally valid, no client-side MAC or integrity catch.

We also hooked `btoa`/`atob` (ciphertext + salt boundary), `crypto.getRandomValues`, `TextEncoder`, and `fetch` (fulfilled locally). The custom cipher itself was **not inverted** — we didn't need to, because the `JSON.stringify` chokepoint exposes the complete plaintext before encryption. The session confidentiality wasn't the target; the trust model was.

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
| `f.9` | devtools-open | `true` (probe) |
| `f.13` | canvas hash | `93b5d4a255d9a775736e677572c5b1ac` |
| `f.30` | incognito flag | `false` |
| `f.34` | pointer coords | `{x:-0.5,y:-0.5}` |
| `f.43` | network info | `{rtt:0,effectiveType:"4g",downlink:9.9,saveData:false}` |
| `f.46` | AI APIs | `{languageDetector:"absent",summarizer:"absent"}` |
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

**Fraud-browser detection** is a whole subsystem: a large embedded list of ad-network / affiliate link-pattern selectors (`a[href^="…"]`, `.appguide-wrap`, etc.), native-app/emulator identifiers (iOS app bundles, `com.*` packages), and webdriver probes (`__webdriver_script_fn`, `__driver_evaluate`, `cdpDetected` family).

---

## Quirks & Novelties

- **On-device AI API probing (`f.46`).** SEON uniquely checks browser-native AI capabilities (`languageDetector`, `summarizer`) as a *browser-build/feature* fingerprint — not scanning for named AI-agent globals. A clever way to catch a browser that's newer (or weirder) than the UA claims.
- **Hash-prefixed DNS exfil (`*.seondnsresolve.com`).** The SDK resolves hash-prefixed subdomains under `*.seondnsresolve.com`, using DNS lookup resolution as an out-of-band network/resolver fingerprint channel alongside the offline-minted session string. Sneaky and firewall-friendly.
- **Affiliate/fraud-browser DOM selector catalog.** Ships a large embedded catalog of ad-network/affiliate DOM selectors and mobile package IDs *right inside the web agent* — the client carries the blocklist, not the server.
- **Custom cipher, no WebCrypto.** A homegrown `W;ver;salt;cipher` scheme with a single `getRandomValues` salt call — deliberately avoiding `crypto.subtle`/AES-GCM. The 16 B salt stops verbatim replay but not live re-sealing.
- **Gzipped sub-blob (`f.49`).** A `H4sI…` gzip stream embedded inside the JSON tree — a compressed signal blob nested in the plaintext.

---

## Strengths, Weaknesses & Builder Takeaway

**Copy:**
- Server-side Fraud API fusion — device telemetry paired with IP/email/phone/velocity/graph rules, kept strictly server-side.
- Explicit rule-explainability (`applied_rules`) surfaced to fraud-ops, not to the client.
- DNS side-channel adds resolver/network metadata the page can't easily fake.

**Avoid:**
- Purely client-minted, zero-network session tokens. Any script that can hook `JSON.stringify` can launder every signal or mint unlimited fresh device IDs before the custom cipher ever runs.
- No client-side MAC/integrity over the plaintext tree — the seal authenticates nothing the client didn't already control.

**Takeaway:** the client is a *carrier*, not a *proof*. SEON's real boundary is the Fraud API's server-side scoring (TLS/JA3/IP correlation, behavioral, device-history). Everything before that is attacker-controlled.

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
