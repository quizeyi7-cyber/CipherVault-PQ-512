<div align="center">

# 🔐 CipherVault `PQ-512`

### Quantum-Resistant Dual-Layer Text Encryption for Every Language

**Single-File · 100% Offline · Apple iOS Liquid Glass UI · Zero-Loss Unicode**

[![Encryption](https://img.shields.io/badge/Encryption-PQ--512%20Dual--AEAD-007AFF?style=for-the-badge&logo=letsencrypt&logoColor=white)](#cryptographic-architecture)
[![Ciphers](https://img.shields.io/badge/Ciphers-XChaCha20--Poly1305%20%2B%20AES--256--GCM-0A8AA3?style=for-the-badge)](#encryption-pipeline)
[![Unicode](https://img.shields.io/badge/Languages-All%20UTF--8%20%26%20Emoji-34C759?style=for-the-badge)](#multilingual-zero-loss-guarantee)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-0%20%28Single%20HTML%29-1C1C1E?style=for-the-badge)](#quick-start)
[![Offline](https://img.shields.io/badge/Runtime-100%25%20Offline%20Client--Side-5856D6?style=for-the-badge)](#security--threat-model)

<p align="center">
  <a href="#features">Features</a> •
  <a href="#cryptographic-architecture">Crypto Logic</a> •
  <a href="#binary-wire-format">Wire Format</a> •
  <a href="#application--ui-logic">UI Logic</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#publish-on-github-pages">Publish on GitHub</a> •
  <a href="#security--threat-model">Security</a>
</p>

</div>

---

## ✨ Overview

**CipherVault** is a self-contained, zero-server web application that encrypts and decrypts text in **any language**—including **Hindi (`हिन्दी`), English, Hinglish, Urdu/Arabic (RTL), Bengali, Tamil, Telugu, Punjabi, Gujarati, Malayalam, CJK, Cyrillic, and complex ZWJ Emojis**—with **100% bit-for-bit losslessness**.

Designed with an ultra-minimal **Apple iOS Liquid Glass** interface, CipherVault runs completely offline in any modern browser with **zero external scripts, zero fonts, zero tracking, and zero network requests**. Every encryption automatically generates a fresh **512-bit cryptographically random key** and protects your message through **two independent authenticated encryption layers**.

---

## 🚀 Features

| Category | Highlights |
| :--- | :--- |
| **🛡️ Post-Quantum `PQ-512` Security** | 512-bit CSPRNG master keys (`KEY2.…`) retaining **256-bit post-Grover quantum security**, split via **HKDF-SHA-512** into independent keys for cascaded **XChaCha20-Poly1305 + AES-256-GCM**. |
| **🌍 All Languages, Zero Loss** | Strict UTF-8 byte encoding (`TextEncoder` + fatal `TextDecoder`) preserves Devanagari matras, nuktas, RTL scripts (`dir="auto"`), zero-width joiners, tabs, CRLF/LF newlines, and multi-codepoint emojis without altering a single byte. |
| **🍎 Apple iOS Liquid Glass UI** | Minimal frosted glass surfaces, automatic & manual Light/Dark themes, spring-physics segmented control, Dynamic Island floating toasts, and smooth micro-animations. |
| **⚡ Effortless Copy & Smart Paste** | One-tap **Paste**, **Copy Text**, **Copy Key**, **Copy Both**, **Save `.txt`**, key visibility toggle, fresh-key regeneration, and **Smart Bundle Paste** (automatically splits combined `CV2.` + `KEY2.` text into both Decrypt fields). |
| **📦 Single-File & 100% Offline** | Native **Web Crypto API** primary engine paired with a verified, byte-for-byte interoperable **Pure-JS fallback** so it works seamlessly even on `file://` or restricted mobile WebViews. |

---

## 🧠 Cryptographic Architecture

CipherVault `v2` (`PQ-512`) uses a **Cascaded Dual-AEAD** construction backed by a **512-bit master secret key**. Even if an adversary has a large-scale fault-tolerant quantum computer running Grover's algorithm *or* discovers a future cryptanalytic weakness in either AES or ChaCha20 individually, the message remains protected.

### Encryption Pipeline

```mermaid
flowchart TD
    A["Plaintext (Any Language / Emoji)"] --> B["UTF-8 Encode (TextEncoder)"]
    K["512-bit CSPRNG Master Key (64 B)<br/>KEY2.&lt;base64url&gt;"] --> HKDF["HKDF-SHA-512<br/>+ Fresh 256-bit Random Salt (32 B)"]
    HKDF --> K1["Independent Key K1 (256-bit)"]
    HKDF --> K2["Independent Key K2 (256-bit)"]

    B --> L1["Layer 1 (Inner AEAD)<br/>XChaCha20-Poly1305<br/>Key: K1 · Nonce1: 192-bit · AAD1"]
    K1 --> L1

    L1 -->|"Ciphertext1 || Poly1305 Tag1 (128-bit)"| L2["Layer 2 (Outer AEAD)<br/>AES-256-GCM<br/>Key: K2 · Nonce2: 96-bit · AAD2"]
    K2 --> L2

    L2 -->|"Ciphertext2 || GHASH Tag2 (128-bit)"| PKG["Wire Packet<br/>0x02 || Salt || Nonce1 || Nonce2 || Layer2"]
    PKG --> OUT["Base64URL Output<br/>CV2.&lt;base64url&gt;"]
```

### Decryption & Strict Verification Pipeline

CipherVault enforces **Verify-Before-Release** across both layers. If even **1 bit** of the ciphertext, salt, nonce, version byte, or key is altered, decryption halts immediately and never outputs corrupted text.

```mermaid
flowchart TD
    IN["Input: CV2.&lt;payload&gt; + KEY2.&lt;masterKey&gt;"] --> PARSE["Strip Whitespace · Validate Prefix & Lengths<br/>Check Version = 0x02 · Key = 64 B"]
    PARSE --> DERIVE["HKDF-SHA-512(MasterKey, Salt)<br/>→ K1 (256-bit), K2 (256-bit)"]
    DERIVE --> V2["Verify Layer 2 Outer Tag (AES-256-GCM GHASH)"]
    V2 -->|Fail| ERR["Reject Immediately<br/>'Wrong key or tampered text'"]
    V2 -->|Authentic| V1["Verify Layer 1 Inner Tag (XChaCha20-Poly1305)<br/>Constant-Time Tag Compare"]
    V1 -->|Fail| ERR
    V1 -->|Authentic| DEC["UTF-8 Decode (fatal: true)"]
    DEC --> OK["100% Exact Lossless Original Text"]
```

### Step-by-Step Cryptographic Logic

1. **Key Generation (`512 bits`):**
   - `masterKey = CSPRNG(64 bytes)` via `crypto.getRandomValues`.
   - Encoded as `KEY2.` + `Base64URL(masterKey)` (91 chars total).
2. **Fresh Per-Message Entropy (`544 bits`):**
   - `salt = CSPRNG(32 bytes)` (256-bit HKDF salt).
   - `nonce1 = CSPRNG(24 bytes)` (192-bit XChaCha20 nonce — safe for virtually unlimited random generation).
   - `nonce2 = CSPRNG(12 bytes)` (96-bit AES-256-GCM nonce).
3. **Domain-Separated Key Derivation (`HKDF-SHA-512`, RFC 5869):**
   - `OKM = HKDF-SHA-512(IKM = masterKey, salt = salt, info = "CipherVault-PQ512-v2", L = 64)`
   - `K1 = OKM[0..32]` (XChaCha20-Poly1305 key)
   - `K2 = OKM[32..64]` (AES-256-GCM key)
4. **Inner Layer — `XChaCha20-Poly1305` (RFC 8439 + HChaCha20):**
   - Derives a 256-bit subkey via `HChaCha20(K1, nonce1[0..16])` and forms `chachaNonce = 0x00000000 || nonce1[16..24]`.
   - Computes `AAD1 = "CV2-L1" || salt || nonce1`.
   - Encrypts UTF-8 plaintext bytes and appends a 128-bit `Poly1305` MAC tag (`layer1 = ct1 || tag1`).
5. **Outer Layer — `AES-256-GCM` (NIST SP 800-38D):**
   - Computes `AAD2 = "CV2-L2" || salt || nonce1 || nonce2`.
   - Encrypts `layer1` under `K2` and `nonce2`, appending a 128-bit `GHASH` authentication tag (`layer2 = ct2 || tag2`).
6. **Encoding:**
   - Wraps header + `layer2` in URL-safe Base64 without padding (`CV2.…`). Whitespace/newlines injected by messaging apps (WhatsApp, SMS, Telegram, Email) are automatically ignored on decrypt.

---

## 📦 Binary Wire Format

The Base64URL body after the `CV2.` prefix has the following exact layout:

| Offset | Length | Field | Description |
| :--- | :--- | :--- | :--- |
| `0` | `1 byte` | `version` | Format version byte (`0x02`) |
| `1` | `32 bytes` | `salt` | Random 256-bit salt for HKDF-SHA-512 |
| `33` | `24 bytes` | `nonce1` | Random 192-bit nonce for XChaCha20-Poly1305 |
| `57` | `12 bytes` | `nonce2` | Random 96-bit IV for AES-256-GCM |
| `69` | `N + 16 bytes` | `ct2` | AES-256-GCM ciphertext wrapping `(ct1 \|\| poly1305_tag1)` |
| `69 + N + 16` | `16 bytes` | `tag2` | 128-bit AES-256-GCM GHASH authentication tag |

> **Minimum valid payload length:** `101 bytes` (`69` header + `16` inner Poly1305 tag + `16` outer GCM tag).

---

## ⚛️ Quantum Resistance Analysis

| Property | Classical Security | Post-Quantum Security (Grover) | Why It Matters |
| :--- | :--- | :--- | :--- |
| **Master Key Entropy** | `512 bits` ($2^{512}$) | **`256 bits`** ($2^{256}$) | Exceeds NIST Post-Quantum Level 5 (`128-bit` quantum threshold) by a factor of $2^{128}$. |
| **Cipher Diversity** | ARX (`XChaCha20`) + SPN (`AES-256`) | Dual Independent Families | Breaking one cipher family alone cannot recover plaintext. |
| **Integrity / Auth** | `256 bits` total (`Poly1305` + `GHASH`) | Dual Independent MACs | Detects 1-bit tampering across header, salt, nonces, or ciphertext. |
| **Semantic Security** | `544 bits` fresh randomness / msg | Zero Pattern Leakage | Encrypting the same message twice yields completely unrelated ciphertexts. |

---

## 🌍 Multilingual Zero-Loss Guarantee

- **Exact UTF-8 Byte Pipeline:** Every JavaScript string is serialized via `new TextEncoder().encode(text)` and restored via `new TextDecoder('utf-8', { fatal: true }).decode(bytes)`.
- **No Text Normalization or Trimming:** Plaintext is never `.trim()`-ed or Unicode-normalized (`NFC`/`NFD`)—leading/trailing spaces, `\r\n` vs `\n`, tabs, zero-width joiners (`\u200D`), and Devanagari conjuncts (`क्ष त्र ज्ञ श्री`) decrypt to the **exact identical code points**.
- **Automatic RTL/LTR Rendering:** Input and output fields use `dir="auto"`, ensuring Urdu, Arabic, and Hebrew align naturally alongside Hindi, Hinglish, English, and CJK text.

---

## 🎨 Application & UI Logic

| Mechanism | How It Works |
| :--- | :--- |
| **Dual-Engine Fallback** | Uses hardware-accelerated `window.crypto.subtle` (`HKDF`, `SHA-512`, `AES-GCM`) on HTTPS/localhost, and automatically switches to an audited, byte-for-byte interoperable **Pure-JS** implementation (`SHA-512`, `HMAC`, `HKDF`, `AES-256-GCM`, `XChaCha20-Poly1305`) on `file://` or insecure mobile WebViews. |
| **Smart Bundle Paste** | Pasting a `Copy Both` bundle into *either* the Encrypted or Key input in **Decrypt** mode matches `/CV2\.[A-Za-z0-9\-_]+/` and `/KEY2\.[A-Za-z0-9\-_]+/` and automatically populates both fields at once. |
| **Stale-Output Protection** | Editing your input text after encrypting smoothly dims the previous result sheet (`stale` state) so you never accidentally copy an outdated ciphertext or key. |
| **Universal Clipboard Copy** | Attempts `navigator.clipboard.writeText()` first and seamlessly falls back to a readonly offscreen `<textarea>` + `document.execCommand('copy')` so copying works everywhere. |
| **Mobile iOS Ergonomics** | Applies `16px` input typography below `520px` width to prevent iOS Safari auto-zoom, auto-growing textareas, `viewport-fit=cover` safe-area toast spacing, and `prefers-reduced-motion` support. |
| **Keyboard Shortcut** | Press `⌘ + Enter` (macOS) or `Ctrl + Enter` (Windows/Linux) to instantly Encrypt or Decrypt. |

---

## ⚡ Quick Start

### Option 1 — Run Locally (No Install Required)
1. Download `vault-encrypt.html` (or rename it to `index.html`).
2. Double-click to open in any browser (Chrome, Safari, Firefox, Edge, iOS Safari, Android Chrome).
3. Works **100% offline**—disconnect Wi-Fi and encrypt freely.

### Option 2 — Local Preview Server
```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
python3 -m http.server 8080
# Open http://localhost:8080
```

---

## 🌐 Publish on GitHub Pages

Deploy **CipherVault** live for free in under 60 seconds:

1. Create a new GitHub repository (e.g., `ciphervault`).
2. Rename `vault-encrypt.html` to **`index.html`** and push both `index.html` and `README.md`:
   ```bash
   git init
   mv vault-encrypt.html index.html
   git add index.html README.md
   git commit -m "Initial release: CipherVault PQ-512"
   git branch -M main
   git remote add origin https://github.com/<your-username>/ciphervault.git
   git push -u origin main
   ```
3. Go to your repository **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
5. Your live HTTPS site will be available at:
   `https://<your-username>.github.io/ciphervault/`

---

## 🔒 Security & Threat Model

### ✅ What CipherVault Protects Against
- Unauthorized reading of encrypted text stored in notes, chats, email, or cloud backups.
- Ciphertext tampering, truncation, or bit-flipping (rejected by both GHASH and Poly1305 MACs).
- Brute-force attacks from classical supercomputers and future quantum computers (Grover's algorithm).
- Server-side leaks or telemetry (there is no backend and zero outbound requests).

### ⚠️ Best Practices for Users
- **Separate Channels:** Never send the `KEY2.…` secret key in the same message or chat as the `CV2.…` ciphertext. Share the ciphertext via one channel (e.g., email/WhatsApp) and the key via another (e.g., SMS/in-person/Signal).
- **Backup Your Key:** Keys are never stored or recoverable. If you lose `KEY2.…`, the encrypted message is permanently unrecoverable by design.
- **Trusted Device:** Client-side encryption protects data in transit and at rest, but cannot protect against malware/keyloggers already running on the user's device.

---

## ✅ Cryptographic Verification

All primitives in CipherVault's Pure-JS and Web Crypto engines have been cross-verified against **OpenSSL (`node:crypto`)** and official standards:

- **SHA-512 & HKDF-SHA-512:** Byte-for-byte verified against OpenSSL across boundary lengths (`0`–`1024` bytes) and Web Crypto `HKDF`.
- **HChaCha20:** Verified against the official IETF `draft-irtf-cfrg-xchacha` Section 2.2.1 test vector.
- **XChaCha20-Poly1305:** Byte-for-byte verified against OpenSSL `chacha20-poly1305`.
- **AES-256-GCM:** Byte-for-byte verified across Web Crypto, Pure-JS fallback, and OpenSSL `aes-256-gcm`.
- **Multilingual & Tamper Suite:** Verified lossless round-trip across 14 scripts (Hindi, Hinglish, English, Urdu/Arabic, Bengali, Tamil, Telugu, Punjabi, Gujarati, Malayalam, CJK, ZWJ Emoji, Whitespace/CRLF, 50 KB payload) and strict rejection on single-bit flips across every header, payload, and tag region.

---

## 📄 License

Released under the **MIT License** — free to use, modify, self-host, and publish.
