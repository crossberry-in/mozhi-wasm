# Mozhi — Supported Platforms

Two runtimes, one language. This page lists every platform Mozhi runs on,
with the exact build used and how to get it.

| Runtime | Where it runs | How you get it |
|---|---|---|
| **WASM (this repo)** | any modern browser or Node.js ≥ 18 | jsDelivr CDN URL — nothing to install |
| **Native CLI (`mz`)** | Windows, macOS, Linux (glibc/musl), x86_64 + arm64 | installer or direct download |

---

## 1. WASM runtime (browser / Node.js) — every platform

The WASM build is architecture-independent. If the device runs a browser
with WebAssembly support (all evergreen browsers since ~2018) or Node.js ≥ 18,
the SDK works with zero installation:

| Platform | Status | Notes |
|---|---|---|
| Windows 10/11 (x86_64, arm64) | supported | Edge, Chrome, Firefox, Node.js ≥ 18 |
| macOS (x86_64, arm64) | supported | Safari, Chrome, Firefox, Node.js ≥ 18 |
| Linux desktop (x86_64, arm64) | supported | Chrome, Firefox, Node.js ≥ 18 |
| **Raspberry Pi OS** (arm64) | supported | Chromium/Firefox run the WASM runtime |
| **Android** | supported | Chrome/Firefox on Android; Termux Node.js ≥ 18 |
| iOS / iPadOS | supported | Safari 15+ (`WebAssembly.instantiateStreaming` + fallback) |
| ChromeOS | supported | Chrome/Chromium |
| Any static host as the *server* | supported | `application/wasm` MIME + CORS recommended; wrong MIME falls back to `ArrayBuffer` automatically |

The normal CLI install (`install.sh` in
[crossberry-in/mz-docs](https://github.com/crossberry-in/mz-docs)) is
unchanged and untouched by the WASM distribution — the browser runtime is an
addition, not a replacement.

---

### Native build verification status (v3.18.1 assets)

| Platform | Binary present | Checksum verified | Actually executed |
|---|---|---|---|
| Linux x86_64 | yes | yes (`checksums-sha256.txt` match) | **yes** — `--version` → `Mozhi 3.18.0`, program run verified on x86_64 Linux |
| Linux arm64 (incl. Raspberry Pi OS 64-bit) | yes | yes | no ARM host available in CI — static-link verification only |
| Android / Termux arm64 | yes | yes | no device available — `mozhi-interpreter-alpine-arm64` confirmed `statically linked` (runs on any arm64 Linux userland) |
| macOS x86_64 / arm64 | yes | yes | no macOS runner available |
| Windows x86_64 | yes | yes | no Windows runner available |
| WASM (all platforms) | yes | yes (`SHA256SUMS`) | **yes** — full Node.js test suite (85 assertions) against the real binary |

"Executed" means the binary was actually launched and produced correct output
on that platform during this release cycle. Untested rows have verified
artifacts (checksummed, correct file type) but no execution claim.

## 2. Native CLI (`mz`) — prebuilt binaries

Assets below are attached to the Mozhi releases on
[crossberry-in/mz-docs/releases](https://github.com/crossberry-in/mz-docs/releases)
(since v3.17.0, e.g. `v3.18.1`) and installed by
[mz-docs/install.sh](https://github.com/crossberry-in/mz-docs/blob/main/install.sh),
which auto-detects OS, libc (glibc/musl) and architecture (x86_64, arm64).

| Platform | Architecture | Asset | Installer route |
|---|---|---|---|
| Linux (Debian/Ubuntu/Fedora/Arch…) | x86_64 | `mozhi-interpreter-linux-x86_64` | install.sh (musl static fallback built in) |
| Linux (Alpine/musl) | x86_64 | `mozhi-interpreter-alpine-x86_64` (static) | install.sh auto-detects musl |
| Linux (Debian/Ubuntu/Fedora/Arch…) | arm64 | `mozhi-interpreter-linux-arm64` | install.sh |
| Linux (Alpine/musl) | arm64 | `mozhi-interpreter-alpine-arm64` (static) | install.sh auto-detects musl |
| macOS (Intel) | x86_64 | `mozhi-interpreter-macos-x86_64` | install.sh |
| macOS (Apple Silicon) | arm64 | `mozhi-interpreter-macos-arm64` | install.sh |
| Windows 10/11 (MSYS2/Git Bash) | x86_64 | `mozhi-interpreter-windows-x86_64.exe` | install.sh under MSYS/Git Bash |

TUI builds (`mozhi-tui-*`): `linux-amd64`, `linux-arm64`, `darwin-amd64`,
`darwin-arm64`, `windows-amd64.exe`.

Every release also ships `checksums-sha256.txt` — verify before running.

### Raspberry Pi

Requires a **64-bit OS** (Raspberry Pi OS 64-bit on Pi 3/4/5/Zero 2 W — the
same arm64 assets as Linux arm64 above; 32-bit armv7 builds are not
provided). The musl build is a statically linked ELF (verified:
`ELF 64-bit LSB executable, ARM aarch64, statically linked`), so it runs on
any arm64 Linux userland regardless of libc.

```sh
curl -fL -o mozhi "https://github.com/crossberry-in/mz-docs/releases/download/v3.18.1/mozhi-interpreter-alpine-arm64"
chmod +x mozhi && sudo mv mozhi /usr/local/bin/mz
```

Or the normal route: `install.sh` (auto-detects arm64 + glibc).

### Android / Termux

Android uses the bionic libc, so pick the **static** arm64 build (no libc
dependency — verified statically linked). Inside Termux:

```sh
curl -fL -o mozhi "https://github.com/crossberry-in/mz-docs/releases/download/v3.18.1/mozhi-interpreter-alpine-arm64"
chmod +x mozhi && mv mozhi $PREFIX/bin/mz
mz --version
```

Notes:

- `$PREFIX/bin` is already on PATH inside Termux.
- The static binary is self-contained — no `pkg`-installed runtime libraries
  are needed.
- Web alternative: open the
  [playground](https://cdn.jsdelivr.net/gh/crossberry-in/mozhi-wasm@v3.19.2/examples/playground/index.html)
  (or any page importing the SDK) in Chrome/Firefox on the same device — the
  WASM runtime needs no install at all.

### Windows without MSYS

Download `mozhi-interpreter-windows-x86_64.exe` directly from the release
page, rename to `mozhi.exe`, and put it on `PATH`.

---

## 3. Distribution formats ("internet formats")

| Format | Channel | Address |
|---|---|---|
| Classic `<script>` | jsDelivr | `…/gh/crossberry-in/mozhi-wasm@<tag>/dist/mozhi.min.js` |
| ES module (ESM) | jsDelivr | `…/gh/crossberry-in/mozhi-wasm@<tag>/dist/mozhi.mjs` (+ `mozhi.min.mjs`) |
| Web Worker | jsDelivr | `…/gh/crossberry-in/mozhi-wasm@<tag>/dist/mozhi.worker.js` |
| TypeScript definitions | jsDelivr | `…/dist/mozhi.d.ts`, `…/sdk/mozhi-sdk.d.ts` |
| WASM binary | jsDelivr | `…/gh/crossberry-in/mozhi-wasm@<tag>/dist/mozhi.wasm` |
| npm package | npm (optional, not yet published) | `@crossberry/mozhi-wasm` — appears on unpkg only after publish |
| Release archive | GitHub Releases | `mozhi-wasm-vX.Y.Z.zip` on this repo |
| Individual assets | GitHub Releases | every `dist/` file + `SHA256SUMS` |
| Integrity | SHA256SUMS / SRI | `sdk.verifyIntegrity(…)` or the `integrity` option |
| Native CLI binaries | GitHub Releases (mz-docs) | per-platform assets + `checksums-sha256.txt` |

All CDN URLs are version-pinned by exact tag; `latest` is rejected by the
SDK by design.
