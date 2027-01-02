# Dopamine27

A Dopamine fork for **A13 devices on iOS 27.0–27.2.1**, based on
[ezvxxx/DopaminePW](https://github.com/ezvxxx/DopaminePW).

Semi-untethered rootless jailbreak using the Terminus kernel exploit and
the momentarius SPTM bypass. Re-run the app after every full reboot.

## Supported devices

| Device | Chip | iOS |
|---|---|---|
| iPhone 11 | A13 | 27.0–27.2.1 |
| iPhone 11 Pro | A13 | 27.0–27.2.1 |
| iPhone 11 Pro Max | A13 | 27.0–27.2.1 |
| iPhone SE (2nd generation) | A13 | 27.0–27.2.1 |

A14 and newer are **not** supported. iOS 27.3 and later are **not**
supported (the Terminus exploit is patched there). Exact device/build
combinations vary; only some have been device-tested.

## What this fork changes

- momentarius A13 adaptation: cpuTTEP alias-scan path with automatic
  detection, bounded GPU power cycle (max 20 cycles / 126 s), L2 table
  descriptor attributes read from the live kernel.
- Terminus 27.0.1 flavor priority raised.
- **Sileo finalize fix:** `repairSileoExecutable` validated the bundled
  `sileo-persona-fixed.bin` against a hardcoded SHA-256 table, but the
  build re-signs the app directory with `ldid -s`, which also re-signs
  that file — so the hash never matched and finalize always failed with
  `BootstrapErrorDomain Code=-6 "Invalid bundled Sileo executable"`.
  This fork classifies stock vs patched by the two persona-check
  instruction bytes (offsets `0x9ea4` / `0x170110`, fallback
  `00 00 80 52`) instead of exact hash; code bytes survive re-signing.
- Added builds `24A5380h`, `24A437`, `24A435` to the iOS 27 A13 list.

Full diff: see `changes.patch`.

## Install

1. Download the IPA from Releases.
2. Sign it with your own Apple ID (e.g. iLoader / AltStore / SideStore).
   TrollStore does not work on iOS 27.
3. Open the app and tap Jailbreak. Sileo and Zebra are installed during
   finalize.

## Known issues

- **Tweak settings panes do not appear in the Settings app** on iOS 27
  (not on the main list, not in General). PreferenceLoader 2.2.6,
  Yves000's 2.3.3 fork and owngoal-dev's iOS 27 fork 2.4.2 were all
  tested; none showed panes. Workaround: install **TweakSettings**
  (CreatureCoding repo: `https://creaturecoding.com/repo/`) and manage
  tweak preferences from its own app. SnowBoard 2.0.6 injects fine and
  its settings open normally inside TweakSettings.
- Old tweaks targeting iOS ≤16 may install but do nothing (e.g. Cask 3).

## Credits

- [opa334](https://github.com/opa334) — Dopamine
- [ezvxxx/DopaminePW](https://github.com/ezvxxx/DopaminePW) — base fork
- sijan2 — iPhone 11 Pro iOS 27.2 work
- Terminus and momentarius authors — kernel exploit and SPTM bypass
- A13 adaptation and device testing by the maintainer of this fork

## Disclaimer

Experimental software. Jailbreaking can cause boot loops and data loss,
and unsupported firmware cannot be restored once signing windows close.
Back up your device first. Use at your own risk.
