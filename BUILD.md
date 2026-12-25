# OpenWrt Firmware Build Guide

## Ruijie Reyee RG-EG105G V2

**Developer:** John Mindalano  
**Organization:** DIAMODA Networks  
**Country:** Philippines 🇵🇭  
**Release:** v1.0.0-beta.1

## 1. Build Information

| Property | Value |
|---|---|
| Device | Ruijie RG-EG105G V2 |
| Hardware revision | 1.01 |
| Platform | MediaTek MT7621 |
| Target | ramips/mt7621 |
| OpenWrt revision | r0-4f52292 |
| Build date | December 22, 2026 |
| Build environment | Linux / WSL |
| Firmware interface | Original OpenWrt LuCI |

## 2. Upstream Source

Official OpenWrt repository:

https://github.com/openwrt/openwrt

Base source commit:

`4f52292e57e6e19cb4df83103a64f2df507434aa`

## 3. Device-Specific Modifications

The firmware includes custom hardware support through the following files:

- `target/linux/ramips/dts/mt7621_ruijie_rg-eg105g-v2.dts`
- `target/linux/ramips/image/mt7621.mk`

The original hardware patches are included in the source archive.

## 4. Source Archive

Download the following files from the GitHub release page:

- `openwrt-eg105g-v2-beta1-source.tar.gz`
- `SOURCE-SHA256SUMS`

Verify the archive:

```
sha256sum -c SOURCE-SHA256SUMS
```

Extract the source archive:

```
tar -xzf openwrt-eg105g-v2-beta1-source.tar.gz
cd openwrt-eg105g-v2
```

The archive includes the OpenWrt source tree, original hardware modifications, build configuration, pinned feed revisions and downloaded package sources.

## 5. Build Environment

Use a supported Linux build environment with the required OpenWrt build dependencies.

Official build system documentation:

https://openwrt.org/docs/guide-developer/toolchain/install-buildsystem

## 6. Build Procedure

The original firmware was compiled using the OpenWrt build system.

The following is the intended source archive build procedure:

```
./scripts/feeds update -i
./scripts/feeds install -a
make defconfig
make download -j4
make -j2 V=s
```

A clean rebuild from the distributed archive has not yet been independently validated. Additional feed initialization or build environment adjustments may be necessary.

## 7. Firmware Output

Compiled firmware images are expected under:

`bin/targets/ramips/mt7621/`

Expected device images:

- `openwrt-ramips-mt7621-ruijie_rg-eg105g-v2-initramfs-kernel.bin`
- `openwrt-ramips-mt7621-ruijie_rg-eg105g-v2-squashfs-sysupgrade.bin`

## 8. Licensing

OpenWrt and its included components remain subject to their respective open-source licenses.

The source archive includes upstream licensing files and original hardware modifications.

## 9. Acknowledgments

Special thanks to the OpenWrt community and all open-source contributors.

This is an independent hardware porting project by DIAMODA Networks.

---

**DIAMODA Networks**

Unlocking Hardware. Empowering Networks.

Proudly developed in the Philippines. 🇵🇭
