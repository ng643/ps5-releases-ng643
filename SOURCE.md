# Source and build notes

These notes map each binary in `docs/downloads/` to the exact source it was built from. Both projects are GPL-3.0.

## kstuff-ng WarbandWaker

- Binary: `docs/downloads/kstuff-ng_WarbandWaker.elf`
- Source commit: [`8aadb4e482df618f8949e314275dda166a1bf063`](https://github.com/ng643/kstuff-ng/commit/8aadb4e482df618f8949e314275dda166a1bf063) on branch `pr/no-tf-mprotect`
- Base branch: `feat/14.00-no-tf` at `8823d2308273b7bfbac85cbf9fc6e7c2935ded5a` in `mja00/kstuff-ng`
- Pull request: https://github.com/mja00/kstuff-ng/pull/3
- Source archive: `docs/downloads/sources/kstuff-ng-8aadb4e-source.tar.gz`
- Submodule revisions included in the source archive: BearSSL `7bea48e5e850ab4cafbe68d3765cdaba13a86d6f`, ISA-L Crypto `e9560ce0820aad17961adba4b2d76a747f803ef6`
- Toolchain: PS5 Payload SDK
- Configuration: the upstream `feat/14.00-no-tf` defaults, with the no-TF P3/P2 flag set used for the tested build
- Compatibility: works on PS5 firmware 14.00 and 14.10 TestKit

## ShadowMountPlus

- Binary: `docs/downloads/ShadowMountPlus-1.7beta12-10-gc6c6b2-FW14.10-TestKit.elf`
- Source commit: [`c6c6b2271d6f8b56b224f58cda3bccd74d406e62`](https://github.com/ng643/ShadowMountPlus/commit/c6c6b2271d6f8b56b224f58cda3bccd74d406e62) on branch `pr/14.10-shellcore-offsets`
- Base: `40fea1ccd47cf3a8d30b2b46b4c87d10aa8abe7d` in `drakmor/ShadowMountPlus`
- Pull request: https://github.com/drakmor/ShadowMountPlus/pull/261
- Source archive: `docs/downloads/sources/ShadowMountPlus-c6c6b22-source.tar.gz`
- Toolchain: PS5 Payload SDK from pacbrew
- Configuration: upstream `1.7` build, with the 14.10 TestKit ShellCore offsets and version check from the PR
- Compatibility: PS5 firmware 14.10 TestKit only, does not work on 14.00

## Licenses

- kstuff-ng: GPL-3.0, copy at `docs/licenses/kstuff-ng-LICENSE`
- ShadowMountPlus: GPL-3.0, copy at `docs/licenses/ShadowMountPlus-LICENSE`
- Third-party notices: `docs/licenses/THIRD_PARTY_NOTICES.md`

The repository root `LICENSE` is the GPL-3.0 text used by kstuff-ng. The original notice files for bundled dependencies are kept in the source archives.
