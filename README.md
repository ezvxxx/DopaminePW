<div align="center">
  <img src="https://github.com/opa334/Dopamine/assets/52459150/ed04dd3e-d879-456d-9aa3-d4ed44819c7e" alt="Dopamine" width="120">
  <h1>Dopamine (PW)</h1>
  <p><b>A rootless semi-untethered jailbreak for A13 on iOS 27.0 – 27.2.1.</b><br>
  iPhone 11 · iPhone 11 Pro · iPhone 11 Pro Max · iPhone SE (2nd generation)</p>
  <p><b>Latest Release</b> —
    <a href="https://github.com/ezvxxx/DopaminePW/releases/latest/download/Dopamine.ipa"><code>Dopamine.ipa</code></a> ·
    <a href="https://github.com/ezvxxx/DopaminePW/releases">All releases</a> ·
    <a href="https://github.com/ezvxxx/DopaminePW/issues">Issues</a>
  </p>
  <p>
    <a href="#what-is-dopamine-pw">What is Dopamine (PW)</a> ·
    <a href="#supported-devices">Supported devices</a> ·
    <a href="#features">Features</a> ·
    <a href="#install">Install</a> ·
    <a href="#build">Build</a> ·
    <a href="#verification">Verification</a> ·
    <a href="#credits--licenses">Credits</a>
  </p>
</div>

> **Status.** No device run has been performed on this tree. Treat the iOS 27 support as build-verified only. The Terminus engine sources are synced from [34306/jinsb](https://github.com/34306/jinsb) and require the iOS 27 SDK — Xcode 26.x cannot compile the Terminus iOS 27 layouts.

---

## What is Dopamine (PW)

**Dopamine (PW)** is a fork of [Dopamine](https://github.com/opa334/Dopamine) — a rootless, semi-untethered jailbreak — tracking [sijan2/Dopamine](https://github.com/sijan2/Dopamine) `3.x`.

This fork adds iOS 27 support for **A13 (H12)** devices. Kernel read/write comes from the **Terminus** engine synced from [34306/jinsb](https://github.com/34306/jinsb): the engine downloads (or loads from cache) the exact-build kernelcache, derives the kernel layout and ANE geometry with its patchfinder, validates the bundled HWX templates by size and SHA-256, and selects the usable read/write carrier. The A13 SPTM bypass is momentarius.

IPAs are built by GitHub Actions on every push to `main`, uploaded as the `DopaminePW-unsigned` artifact, and published to the [`main-latest` release](https://github.com/ezvxxx/DopaminePW/releases/tag/main-latest). They are ad-hoc signed — install with TrollStore or re-sign for your device.

## Supported devices

| Machine | Device |
| --- | --- |
| iPhone12,1 | iPhone 11 |
| iPhone12,3 | iPhone 11 Pro |
| iPhone12,5 | iPhone 11 Pro Max |
| iPhone12,8 | iPhone SE (2nd generation) |

iOS 27 range: **27.0 – 27.2.1** — builds `24A435` / `24A437` (27.0), `24A446` (27.0.1), `24B115` / `24B119` (27.2) and `24B156` (27.2.1).

Matching is done at runtime: the engine validates the live kernel and ANE geometry and refuses unknown or unsupported layouts rather than guessing addresses. The app's Terminus plugin currently enables the four `iPhone12,*` machines above. (The synced engine also carries iPad and other ANE-generation paths from jinsb, but the plugin gate in this fork does not enable them.)

Older iOS support — including iOS 15.0 – 18.7.1 and 26.0 – 26.0.1 — is inherited from upstream Dopamine and untouched by this fork.

## Features

- **Terminus kernel R/W engine (from jinsb)** — exact-build kernelcache patchfinder (`kpf`), derived kernel layout and ANE geometry, and bundled HWX templates checked by size and SHA-256.
- **ANE + socket carriers** — ANE F2 read/write carriers on A13, with the optional stable socket carrier where the derived geometry supports it; bulk-read sessions and exact-write rollback are used where available.
- **A13 SPTM bypass** — momentarius.
- **Full Dopamine userspace** — rootless Procursus bootstrap, Sileo and Zebra, ElleKit tweak injection, and the rest of the Dopamine 3.x stack.
- **Semi-untethered** — after a full reboot, open the app and run the jailbreak again.
- **CI builds** — every push to `main` produces an ad-hoc signed IPA on the self-hosted `xcode-27` runner.

## Install

1. Download [Dopamine.ipa](https://github.com/ezvxxx/DopaminePW/releases/latest/download/Dopamine.ipa) (or the latest CI artifact).
2. Install it with **TrollStore**, or re-sign it with your own certificate.
3. Open the app and press **Jailbreak**. The first run may download the exact-build kernelcache, so it needs network access if the image is not already cached.

After a full reboot the jailbreak is gone; open the app again and run it again.

## Build

CI only: [`.github/workflows/build.yml`](.github/workflows/build.yml) runs on a self-hosted runner labeled **`xcode-27`** with **Xcode 27** and the **iOS 27 SDK**. Xcode 26.x cannot compile the Terminus iOS 27 layouts.

The workflow builds `trustcache` (CRKatri) and the Procursus `ldid` from source, downloads the Procursus bootstraps, then runs `make -C BaseBin`, `make -C Packages` and `make -C Application`. Output is `Application/Dopamine.ipa`, uploaded as the `DopaminePW-unsigned` artifact and attached to the `main-latest` release.

## Verification

- **No device run has been performed on this tree.** Coverage is build/syntax-verified only; treat every device/build row as unconfirmed on hardware.
- The Terminus engine files come from `34306/jinsb` unchanged. The bridge in [`Terminus.m`](Application/Dopamine/Exploits/Terminus/Terminus.m) is adapted to the new `krw_init` API.
- The engine sources were syntax-checked; `krw_ane_read.m` and `krw_bulk.m` contain static assertions that require the expanded iOS 27 `vm_statistics64` layout, so a full compile needs the iOS 27 SDK.
- The Xcode project registers all engine sources, the `kpf` header search path, and all twelve `-sectcreate __HWX` templates.

## Credits & licenses

- [opa334/Dopamine](https://github.com/opa334/Dopamine) — the jailbreak.
- [sijan2/Dopamine](https://github.com/sijan2/Dopamine) — the `3.x` base.
- [34306/jinsb](https://github.com/34306/jinsb) — the Terminus engine synced into this fork.
- momentarius — the A13 SPTM bypass.
- [Ping-2o/lara-f2](https://github.com/Ping-2o/lara-f2) — A13 offset-profile groundwork used by earlier revisions of this fork.

Dopamine is licensed under MIT — see [LICENSE.md](LICENSE.md). Terminus is GPL-3.0 — see [LICENSE-terminus.txt](Application/Dopamine/Exploits/Terminus/LICENSE-terminus.txt). Third-party components keep their own licenses as listed in `Application/Dopamine/Resources/`.

Upstream website: https://ellekit.space/dopamine/
