# Installation Guide

## Ruijie Reyee RG-EG105G V2

**Developer:** John Mindalano — DIAMODA Networks, Philippines

**Release:** v1.0.0-beta.1

**Status:** Experimental Beta

## 1. Hardware Compatibility

- Device: Ruijie RG-EG105G V2
- Target hardware revision: 1.01
- Platform: MediaTek MT7621
- OpenWrt target: ramips/mt7621

Other hardware revisions and router models are not currently supported.

## 2. Requirements

- Computer with Ethernet connection
- Compatible 3.3V USB-to-TTL serial adapter
- Serial terminal application
- TFTP server
- Original device-specific full-flash backup
- Stable power supply
- Basic knowledge of U-Boot and OpenWrt

## 3. Firmware Images

The release provides two firmware images:

- **initramfs-kernel.bin:** Temporary RAM-based OpenWrt image.
- **squashfs-sysupgrade.bin:** Persistent OpenWrt installation image.

Always verify the firmware checksums before use.

## 4. Development Validation

The following milestones were achieved on the development unit:

- Temporary OpenWrt boot
- Persistent OpenWrt installation
- Writable filesystem
- Successful reboot
- Successful power-cycle testing
- Original OpenWrt LuCI interface

## 5. Installation Status

The development installation involved U-Boot, TFTP and OpenWrt firmware installation tools.

The complete installation command sequence is still being reviewed. Permanent flashing instructions will be added once verified.

Do not upload the sysupgrade image directly through the original Ruijie web interface.

Do not erase or overwrite the bootloader, factory calibration data or device-specific partitions.

## 6. Recovery

Always create and securely retain a complete backup of your original flash contents before attempting installation.

Do not use another device's full-flash backup.

A complete factory recovery procedure has not yet been validated for public use.

## 7. Disclaimer

This firmware is experimental and intended for experienced developers.

Installation may void your warranty or permanently damage your device.

DIAMODA Networks is an independent development project and is not officially affiliated with Ruijie Networks, Reyee or OpenWrt.

## 8. Support

GitHub: https://github.com/DIAMODA-Networks

Website: https://diamodahotspot.com

---

**DIAMODA Networks**

Unlocking Hardware. Empowering Networks.

Proudly developed in the Philippines. 🇵🇭
