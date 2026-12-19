# Lenovo Legion 5 Pro (2025) OpenCore EFI (dGPU Mode)

[中文](README.zh-CN.md) | [Hybrid Mode (`hybrid` branch)](https://github.com/KSLengYu/Legion5Pro-2025-Hackintosh/tree/hybrid)

OpenCore EFI for a Lenovo Legion 5 Pro 2025 (`16IAX10`, Core Ultra 7 255HX + RTX 5070 Laptop) running macOS 26.7.3 in BIOS Discrete Graphics mode, with SMBIOS redacted.

> [!WARNING]
> Experimental build. Both the bundled **WTLWireless** Wi-Fi/Bluetooth driver (`EFI/OC/Kexts/`) and the **NullMoth** NVIDIA driver (**not included in this EFI**; install into `/Library/Extensions/` after booting macOS) are interim builds. Test from a FAT32 USB backup first.

## Hardware and drivers

| Component | Hardware / Driver | Notes |
| --- | --- | --- |
| macOS | 26.7.3 (`25G342`) | Previously verified on 26.7.2 |
| CPU | Core Ultra 7 255HX (Arrow Lake-HX) | `RestrictEvents.kext` + `revpatch=sbvmm,cpuname` |
| GPU | RTX 5070 Laptop (`10de:2d58`) | NullMoth (`NVRM`/`NVRMFB`/`NVAccel`/`NVRMAGDC`), installed post-boot; iGPU disabled via `disable-gpu` |
| Panel | `2560x1600 @ 165Hz` (eDP) | `nvfb10bit=1 nvfbvrr=1` enabled by default; external FreeSync/Adaptive-Sync DP monitors support VRR (`48-200Hz`) |
| Trackpad | `ELAN06FA` (`TPD0`) | **SSDT-TPD0-APIC.aml** native APIC GSI `0x20` (`I2C1` idle `5,261/s -> 0/s`), S3 `_WAK` restore |
| Wi-Fi / BT | MediaTek MT7925 | **WTLWireless.kext** `0.15.5` (`mtkfe=native mtknativeif=1 mtkawdl=1`), **BtLeDlFix.kext** `1.4.0`, **BtRpaFix.kext** `0.2.0` |
| Continuity | AirDrop / Sidecar / Watch Unlock | Handoff, Universal Clipboard, Continuity Camera, Universal Control, Instant Hotspot (wireless Sidecar fast drag can still stutter) |
| Ethernet | Realtek RTL8111/8125 | `RealtekRTL8111.kext` `3.0.0` |
| Sleep | S3 / Auto Sleep | Manual S3 sleep/wake works; auto sleep turns off the display only |
| EC Power Mode | `_SB.GZFD.WMAA` + `MCHBAR + 0x59A0` | **LegionECMode.kext** `2.0.3` + **LegionCpuPower.kext** `0.4.3` (`-legioncpunopl`) |

## SMBIOS and install

`PlatformInfo -> Generic` in **EFI/OC/config.plist** uses placeholders:

- `SystemSerialNumber`: `CHANGE_ME_SERIAL`
- `MLB`: `CHANGE_ME_MLB_17CHARS`
- `SystemUUID`: `00000000-0000-0000-0000-000000000000`
- `ROM`: `<112233445566>`

1. Build an initial EFI with NullMoth's 1401 tool.
2. Generate `MacBookPro16,4` SMBIOS values with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS), write them into `EFI/OC/config.plist -> PlatformInfo -> Generic`, and replace the full `EFI` folder.
3. Boot macOS first (no GPU acceleration before installing NullMoth), then install the NullMoth NVIDIA and `NMXAudio` drivers into `/Library/Extensions/`, rebuild the kernel cache, and reboot.

## Universal updates in this branch

- **LegionECMode.kext** `2.0.3` ([KSLengYu/LegionECMode-kext](https://github.com/KSLengYu/LegionECMode-kext)): 5-mode switching (`1`/`2`/`3`/`224`/`255`), per-mode `MCHBAR + 0x59A0` PL1/PL2/Tau=`56 s`, `_SB.IETM.SEN1._TMP` skin guard, 35 s boot poll delay, Balanced bounce when leaving Custom `255`, and S3 wake refresh. `boot-args` includes `-legioncpunopl` so it does not fight **LegionCpuPower.kext**.
- **LegionCpuPower.kext** `0.4.3`: preemptible per-CPU `thread_bind` HWP passes (`hwpcheck=0`, `sched=0` defaults) and S3 wake HWP/MCHBAR refresh.
- **WTLWireless.kext** `0.15.5` (updated AWDL build): off-home AirDrop, Sidecar, and Watch unlock improvements plus expanded Skywalk packet pool and TX queues.
- Trackpad native APIC IRQ ([EFI/OC/ACPI/SSDT-TPD0-APIC.aml](EFI/OC/ACPI/SSDT-TPD0-APIC.aml)): removed `-vi2c-force-polling` and disabled all 3 `VoodooI2C` polling kernel patches; added `DSDT`-scoped `_SB.PGPI.SBRG -> Method`, `_SB.PGPI.SRXO -> XRXO` (`Skip=1, Count=1`), and `_WAK -> ZWAK` (`Skip=0, Count=1`). Gated by `_OSI("Darwin")` so Windows is untouched. Sets `SHPO=0` and `PAD_CFG_DW0 = 0x80900102` (`RXINV=1`, `RXRAW1=0`, `GPIROUTIOXAPIC=1`), dropping idle `I2C1` interrupts from `5,261.12/s` to `0.00/s`.
- S3 wake and shutdown: [EFI/OC/ACPI/SSDT-GPRW.aml](EFI/OC/ACPI/SSDT-GPRW.aml) blocks instant wakes (`0x6D`/`0x6B`/`0x0D`/`0x89`); [EFI/OC/ACPI/SSDT-FIXSHUTDOWN.aml](EFI/OC/ACPI/SSDT-FIXSHUTDOWN.aml) clears `PC02.XHCI.PMEE` and `PC00.TXHC.PMEE` on `_PTS(3)`/`_PTS(5)`.
- Display boot-args: `nvfbvrr=1` enables ProMotion/VRR (remove if an external display flickers); `nvfb10bit=1` enables 10-bit scanout. Optional `nvfbbpc=10` (omitted by default) forces 10 bpc link output on direct DP 10-bit monitors. If a QHD monitor hides `2560x1440` due to CEA-861 TV blocks, a trimmed 128-byte Block-0 override under `/Library/Displays/Contents/Resources/Overrides/` restores native resolutions (remove it before testing upstream HDR).

## Limitations

- `dGPU` mode keeps the RTX 5070 powered at all times; for Arrow Lake-HX iGPU + RTX 5070 RTD3 `0 W` D3cold, use the [`hybrid` branch](https://github.com/KSLengYu/Legion5Pro-2025-Hackintosh/tree/hybrid).
- Without **LegionHybrid**'s `xegfx-displayd`, **LegionECMode 2.0.3** `relay` mode cannot forward EPP to `debug.legioncpu.epp` unless `WTLLegionCpuPower` adds `CTLFLAG_KERN`.
- Automatic sleep turns off the display only; S3 requires manual sleep.
- `EFI/OC/config.plist` applies `ACPI -> Delete` (`DMAR`) and `ACPI -> Patch` before any OS loaded through OpenCore. Boot Windows via F12 for full VT-d isolation.
- Fast window dragging over wireless Sidecar can still stutter and is not confirmed fixed.

## Credits

Acidanthera (OpenCore, Lilu, VirtualSMC, RestrictEvents, VoodooI2C), NullMoth (1401, NVRM), [watchthelight-labs](https://github.com/watchthelight-labs) (`WTLWireless`, `LegionCpuPower`, `LegionBtFix`, `LegionI2CArrowLake`, `LegionITEKbdFix`, `LegionCbmrFix.efi`), `itlmt7925` (`BtLeDlFix.kext`), `KSLengYu` (`LegionECMode.kext`, `BtRpaFix.kext`, `SSDT-TPD0-APIC.aml`).

## License

The root [MIT License](./LICENSE) (`Copyright (c) 2026 KSLengYu`) covers only original `EFI/OC/config.plist`, custom SSDTs, `LegionECMode.kext`, and docs. `BtRpaFix.kext` is Apache-2.0, and bundled OpenCore, third-party kexts, and UEFI drivers retain their upstream licenses; see [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md).
