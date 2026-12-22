# ps5-releases-ng643

Download page and release files for the PS5 builds I use on my console.

**Live site:** https://ng643.github.io/ps5-releases-ng643/

## Builds

| Build | File | Size | SHA-256 |
| --- | --- | ---: | --- |
| kstuff-ng WarbandWaker, PR #3 no-TF with mprotect hook, works on 14.00 and 14.10 | [`kstuff-ng_WarbandWaker.elf`](docs/downloads/kstuff-ng_WarbandWaker.elf) | 2,062,904 bytes | `be2bab9519086636a41bc2d1fd12b544043155127c3e0785d686d09205145721` |
| ShadowMountPlus, v1.7beta12-10-gc6c6b2 with 14.10 TestKit offsets, PR #261, 14.10 TestKit only | [`ShadowMountPlus-1.7beta12-10-gc6c6b2-FW14.10-TestKit.elf`](docs/downloads/ShadowMountPlus-1.7beta12-10-gc6c6b2-FW14.10-TestKit.elf) | 3,532,232 bytes | `fbf7fdf1ddd11dd1a4004cd5b3dd5c4dba064f5d8e29d4c33797f7572f78b319` |

Checksums for the binaries and source archives are in [`docs/downloads/SHA256SUMS.txt`](docs/downloads/SHA256SUMS.txt).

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
