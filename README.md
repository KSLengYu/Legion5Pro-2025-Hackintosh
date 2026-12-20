# Lenovo Legion 5 Pro (2025) OpenCore EFI (Hybrid Mode)

[中文](README.zh-CN.md) | [dGPU Mode (`main` branch)](https://github.com/KSLengYu/Legion5Pro-2025-Hackintosh/tree/main)

OpenCore EFI for a Lenovo Legion 5 Pro 2025 (`16IAX10`, Core Ultra 7 255HX Arrow Lake-HX + RTX 5070 Laptop) running macOS 26.7.3 in BIOS Hybrid Graphics (Dynamic Graphics) mode, with SMBIOS redacted.

> [!WARNING]
> Experimental build. Bundled **WTLWireless** and **LegionHybrid** kexts (`EFI/OC/Kexts/`), plus the post-boot **WTLIntelGfx**, **NullMoth**, and **xegfx-displayd** components (**not included in this EFI**), are experimental builds tested on one machine. Test from a FAT32 USB backup first.

## What is bundled vs installed post-boot

Bundled in `EFI/OC/`:

- **LegionHybrid.kext** `0.4.3` ([KSLengYu/LYLegionHybrid](https://github.com/KSLengYu/LYLegionHybrid)): RTD3 `0 W` D3cold/D0 bridge (`RP01.MEJ0()`), `GZFD` `0xe3`/`0xe7` notify filter, S3 sleep/wake hooks, `NHDA@0,1` save/restore.
- **LegionECMode.kext** `2.0.3` ([KSLengYu/LYLegionECMode](https://github.com/KSLengYu/LYLegionECMode)): 5-mode EC switch, `MCHBAR + 0x59A0` PL1/PL2/Tau=`56 s`, `SEN1` skin guard, `target_epp`/`epp_seq` relay source.
- **LegionCpuPower.kext** `0.4.3` (`-legioncpunopl` set in `boot-args`).
- **WTLWireless.kext** `0.15.5` (updated AWDL build), **BtLeDlFix.kext** `1.4.0`, **BtRpaFix.kext** `0.2.0`, `RealtekRTL8111.kext` `3.0.0`.
- **SSDT-PNLF.aml** (Darwin-only `APP0002` / `_CID="backlight"` for OLED brightness) and **SSDT-TPD0-APIC.aml** (`ELAN06FA` native APIC GSI `0x20`, idle `I2C1` `5,261/s -> 0/s`).
- `config.plist` removes `disable-gpu` from `PciRoot(0x0)/Pci(0x2,0x0)`, adds `PC00.RP01.{RSTG,PWRG,WAKG}` + `_SB.PGPI.{SBRG,SRXO}` + `_WAK` ACPI patches, disables the 3 `VoodooI2C` polling patches, and sets `legionhybrid=arm nvrtd3=1 nvrtd3res=\_SB.PC00.RP01.PXP xegfx=1 xeintelfbsleep=1 -legioncpunopl xegfxextdp=desktop`.

Install inside macOS after first boot (not in EFI):

- Intel iGPU (`8086:7D67`): [KSLengYu/WTLIntelGfx](https://github.com/KSLengYu/WTLIntelGfx) (`XeGfx`, `XeGfxIntelFB`, `XeGfxExtFB`, `XeGfxAccel`, `XeGfxAGDC`, `XeMTLDriver`).
- Dual-GPU daemons and EPP relay: [KSLengYu/LYLegionHybrid](https://github.com/KSLengYu/LYLegionHybrid) (`xegfx-displayd`, `autostart-boot.sh`, `legion-dgpu`, `shutdown-quiesce.sh`).
- NVIDIA dGPU (`10de:2d58`): NullMoth `3.4.1` (`NVRM`, `NVRMFB`, `NVAccel`, `NVRMAGDC`).
- Optional external DP audio and DDC brightness: [KSLengYu/VoodooHDA-Legion](https://github.com/KSLengYu/VoodooHDA-Legion), [KSLengYu/LYLegionMonitorHID](https://github.com/KSLengYu/LYLegionMonitorHID).

## SMBIOS and install

1. Switch BIOS graphics mode to **Hybrid / Dynamic Graphics**.
2. Generate `MacBookPro16,4` SMBIOS values with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and replace the placeholders in `EFI/OC/config.plist -> PlatformInfo -> Generic` (`CHANGE_ME_SERIAL`, `CHANGE_ME_MLB_17CHARS`, `00000000-0000-0000-0000-000000000000`, `<112233445566>`).
3. Test from a FAT32 USB drive first, then install **WTLIntelGfx**, **NullMoth 3.4.1**, and **LegionHybrid** daemons inside macOS.

## Measured results (macOS 26.7.3)

- Internal OLED (`ATNA60HS01-0`): `2560x1600 @ 165 Hz` (`1920x1200` HiDPI, ProMotion LRR `60 <-> 165 Hz`), `4-500 nits` DPCD AUX brightness.
- External DP monitor (RTX 5070): `2560x1440 @ 200 Hz` via RTD3 wake (`525 ms` `D3cold -> D0`), zero-copy `nvaccel_iop_flip=1`.
- External DP monitor (Intel iGPU USB-C `TC1`/`TC2`, `xegfxextdp=desktop`): Pipe C `2560x1440 @ 144 Hz` (`link=540000KHz x4`, `cr=1 eq=1`, `iir=00000000`), dual `xeflip` (`debug.nvaccel_xeflip=1`), `LG ULTRAGEAR` (`unit=1`, `2560x1440@144.00Hz`) and internal `1920x1200@165.00Hz` (`unit=0`) persist across reboot (`extfb handoff: waited 550 ms`), DDC `54/100`, 36 B ELD Pipe C DP audio, 68 s S3 sleep / `4.468 s` manual wake passed.
- RTD3 idle unplugged: `rtd3_state=3` (`0 W` D3cold via `RP01.MEJ0()`, `EC0.GATY: 0x2 -> 0x0`), `hpd_seq=0` across mode switches.
- S3 sleep/wake (`xeintelfbsleep=1`): passed across dual-display plugged-in, unplugged D3cold, and wake-with-cable-plugged scenarios (`WindowServer` PID preserved).
- **LegionECMode 2.0.3** + **xegfx-displayd** EPP relay: Quiet `153` (`55/65 W`), Balanced `64` (`70/125 W`), Performance `32` (`120/185 W`), Extreme `0` (`130/190 W`), manual override preserved, `WTLLegionCpuPower` `miss 0`.
- Trackpad **SSDT-TPD0-APIC.aml**: `"Interrupt Mode" = "APIC"`, `I2C1` / `TPD0` idle `0.00/s` (down from `5,261.12/s`), `Core 0` C6 `0.00% -> 24.53%`, idle `pkg 51 C / 15 W` in Quiet mode.

## Limitations

- Requires BIOS Hybrid Graphics mode. For Discrete Graphics mode, use the [`main` branch](https://github.com/KSLengYu/Legion5Pro-2025-Hackintosh/tree/main).
- Before manual reboot or shutdown without `shutdown-quiesce.sh`, disable `xeflip` first (`sudo sysctl -w debug.nvaccel_xeflip=0; sleep 1`).
- `EFI/OC/config.plist` applies `ACPI -> Delete` (`DMAR`) and `ACPI -> Patch` before any OS booted through OpenCore; use F12 for full Windows VT-d isolation.
- `ScanPolicy` is `0` and `Timeout` is `3` so Windows Boot Manager stays visible in OpenCore.
- `XeGfxExtFB` defaults to 8 bpc (internal eDP 10 bpc is unaffected); `pmset schedule wake` RTC alarms do not wake this `16IAX10` from S3, so wake manually via power button, keyboard, or lid.
- Fast window dragging over wireless Sidecar can still stutter and is not confirmed fixed.

## Credits

Acidanthera (OpenCore, Lilu, VirtualSMC, RestrictEvents, VoodooI2C), NullMoth (`1401`, `NVRM`), [watchthelight-labs](https://github.com/watchthelight-labs) (`WTLIntelGfx`, `WTLWireless`, `LegionCpuPower`, `LegionBtFix`, `LegionI2CArrowLake`, `LegionITEKbdFix`, `LegionCbmrFix.efi`), `itlmt7925` (`BtLeDlFix.kext`), `KSLengYu` (`LegionHybrid`, `LegionECMode.kext`, `BtRpaFix.kext`, `SSDT-TPD0-APIC.aml`).

## License

The root [MIT License](./LICENSE) (`Copyright (c) 2026 KSLengYu`) covers only original `EFI/OC/config.plist`, custom SSDTs, `LegionECMode.kext`, and docs. `LegionHybrid.kext` is BSD-2-Clause, `BtRpaFix.kext` is Apache-2.0, and bundled OpenCore, third-party kexts, and UEFI drivers retain their upstream licenses; see [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md).
