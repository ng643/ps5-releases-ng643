# ps5-releases-ng643

Download page and release files for the PS5 builds I use on my console.

**Live site:** https://ng643.github.io/ps5-releases-ng643/

## Builds

| Build | File | Size | SHA-256 |
| --- | --- | ---: | --- |
| kstuff-ng WarbandWaker, PR #3 no-TF with mprotect hook, works on 14.00 and 14.10 | [`kstuff-ng_WarbandWaker.elf`](docs/downloads/kstuff-ng_WarbandWaker.elf) | 2,062,904 bytes | `be2bab9519086636a41bc2d1fd12b544043155127c3e0785d686d09205145721` |
| ShadowMountPlus, v1.7beta12-10-gc6c6b2 with 14.10 TestKit offsets, PR #261, 14.10 TestKit only | [`ShadowMountPlus-1.7beta12-10-gc6c6b2-FW14.10-TestKit.elf`](docs/downloads/ShadowMountPlus-1.7beta12-10-gc6c6b2-FW14.10-TestKit.elf) | 3,532,232 bytes | `fbf7fdf1ddd11dd1a4004cd5b3dd5c4dba064f5d8e29d4c33797f7572f78b319` |

Checksums for the binaries and source archives are in [`docs/downloads/SHA256SUMS.txt`](docs/downloads/SHA256SUMS.txt).

### Playden 14.00 per-game lapy fix and FAKE77031 folder

Release: https://github.com/ng643/ps5-releases-ng643/releases/tag/playden-14.00-lapyfix

| File | Size | SHA-256 |
| --- | ---: | --- |
| [`Playden-FAKE77031-folder.zip`](https://github.com/ng643/ps5-releases-ng643/releases/download/playden-14.00-lapyfix/Playden-FAKE77031-folder.zip) (`FAKE77031/` folder for `/data/homebrew`) | 60,703,137 bytes | `06aa3bd45fe32ff664bb6db9942aa1882af9b4dc8195d71834319b388dec0581` |
| [`Playden-kit-lapy-fix.zip`](https://github.com/ng643/ps5-releases-ng643/releases/download/playden-14.00-lapyfix/Playden-kit-lapy-fix.zip) (patches installed kit over FTP in ~20s via `deploy_to_ps5.py`) | 55,689 bytes | `4e69bbfc0e2cd77b084de32bc4ecf1854308f8f3fa2bc114ab9daa06d1a7a9bd` |
| [`playden-kit-0.42-14xx-patched.zip`](https://github.com/ng643/ps5-releases-ng643/releases/download/playden-14.00-lapyfix/playden-kit-0.42-14xx-patched.zip) (full pre-patched runtime kit `playden-kit/` folder to drop into `/data/playden/kits/`, plus `fix_modes.py`) | 466,984,046 bytes | `893fa30a773118e0fd9e31bc0e33108b274e0f16b559de7ca29d8ec1e806626b` |

Fixes Playden 14.00 game tiles crashing with `SIGSYS` / `helper_errno=54` / `per-game-bootstrap` while Playden itself opens fine. Per-game `lapy.elf` and Playden's stock `lapy.elf` / `title-remover.elf` / `self-update-relaunch.elf` were built against pre-v0.45 SDK and exited before `main()` on 14.00.

**Rules when using this fix:**
- **DO NOT click "Reinstall kit"** in Playden Settings — it re-downloads upstream's unpatched kit and brings the crashes back.
- **DO NOT click "Download and install" on Playden app self-updates** — updating Playden replaces the patched `FAKE77031` helpers. Keep Playden on `0.13.0`.
- Fully close and reopen Playden after patching.
- Requirements: kstuff loaded, elfldr on port 9021, ShadowMountPlus loaded, FTP server running.
- Fresh folder install: FTP `FAKE77031/` to `/data/homebrew/FAKE77031` (no double nesting `FAKE77031/FAKE77031`), set `777`/`755` on `eboot.bin` and `sce_module/libc.prx` (avoids `CE-107750-0`), open Playden once to let it install its normal kit, close Playden, then run `python deploy_to_ps5.py <PS5_IP>` from `Playden-kit-lapy-fix.zip` once.

### FGNG (FrameGen NextGeneration) 14.23 builds

Release: https://github.com/ng643/ps5-releases-ng643/releases/tag/fgng-14.23-builds

| File | Supports GTA VI | SHA-256 |
| --- | --- | --- |
| [`ps5-fg-ng-14.23-port.zip`](https://github.com/ng643/ps5-releases-ng643/releases/download/fgng-14.23-builds/ps5-fg-ng-14.23-port.zip) | `01.002.001` (official FGNG 1.0.0 MOTION/FSR3 + LSFG4) | `426c1f206a687d8332ecbc3c3d5538e16d8f53555bf8d068e0cf5b7a46a560f7` |
| [`FGNG-1.003.001-14.23.zip`](https://github.com/ng643/ps5-releases-ng643/releases/download/fgng-14.23-builds/FGNG-1.003.001-14.23.zip) | `01.003.001` (`PPSA01547` / `PPSA38500`) and `01.002.001` (`PPSA38500`) | `f43f7f42761f3bd3a26c6cf8c4bebc21d9f2b18eb90900a9bf64cfe380a089b5` |

Close GTA VI, send the ELF once per boot to port `9021`, then start GTA VI (menu: Pause → Settings → FGNG Settings). Source and patch scripts are attached to the release (`FGNG-14.23-SOURCE-AND-PATCH.zip`, GPL-3.0).

## Compatibility and tested setup

- kstuff-ng works on PS5 firmware 14.00 and 14.10 TestKit
- ShadowMountPlus is built for PS5 firmware 14.10 TestKit only and does not work on 14.00
- Load `kstuff-ng_WarbandWaker.elf` first and wait for `FPKG patch installed successfully`
- Load `ShadowMountPlus-1.7beta12-10-gc6c6b2-FW14.10-TestKit.elf` second
- On 14.10 TestKit the pair was checked with a fake-package homebrew title, ShadowMountPlus library registration, and a folder-based game

Use these builds only on an already jailbroken console, keep the console offline, and do not update firmware.

## Source and license

Both projects are GPL-3.0. The binaries were built from these public commits:

- kstuff-ng: [`8aadb4e`](https://github.com/ng643/kstuff-ng/commit/8aadb4e482df618f8949e314275dda166a1bf063), PR [#3](https://github.com/mja00/kstuff-ng/pull/3)
- ShadowMountPlus: [`c6c6b22`](https://github.com/ng643/ShadowMountPlus/commit/c6c6b2271d6f8b56b224f58cda3bccd74d406e62), PR [#261](https://github.com/drakmor/ShadowMountPlus/pull/261)

Corresponding source archives are committed under [`docs/downloads/sources/`](docs/downloads/sources/), with license files in [`docs/licenses/`](docs/licenses/). See [`SOURCE.md`](SOURCE.md) for build provenance.

## Site

The static landing page is in [`docs/`](docs/) and is served with GitHub Pages. There is no build step.

Maintained by Rithik Janarthanan ([@ng643](https://github.com/ng643)). Not affiliated with Sony Interactive Entertainment, EchoStretch, mja00, or Drakmor. Use at your own risk.
