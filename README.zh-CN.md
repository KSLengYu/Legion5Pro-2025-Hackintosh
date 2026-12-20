# Lenovo Legion 5 Pro (2025) OpenCore EFI（混合模式）

[English](README.md) | [独显模式（`main` 分支）](https://github.com/KSLengYu/Legion5Pro-2025-Hackintosh/tree/main)

Lenovo Legion 5 Pro 2025（`16IAX10`，Core Ultra 7 255HX Arrow Lake-HX + RTX 5070 Laptop）BIOS 混合显卡模式（Dynamic Graphics）下的 OpenCore EFI，测试系统为 macOS 26.7.3，三码已脱敏。

> [!WARNING]
> 实验版本。仓库内置的 **WTLWireless**、**LegionHybrid** 以及需进系统后安装的 **WTLIntelGfx**、**NullMoth**、**xegfx-displayd**（**均不包含在本 EFI 内**）目前均为实验构建，仅在单机实测，请先用 FAT32 U 盘测试引导。

## EFI 内置 vs 进系统后安装

已内置于 `EFI/OC/`：

- **LegionHybrid.kext** `0.4.3`（[KSLengYu/LYLegionHybrid](https://github.com/KSLengYu/LYLegionHybrid)）：RTD3 `0 W` D3cold/D0 桥接（`RP01.MEJ0()`）、`GZFD` `0xe3`/`0xe7` 通知过滤、S3 睡醒钩子与 `NHDA@0,1` 状态保存恢复。
- **LegionECMode.kext** `2.0.3`（[KSLengYu/LYLegionECMode](https://github.com/KSLengYu/LYLegionECMode)）：五档切换、`MCHBAR + 0x59A0` 分档 PL1/PL2/Tau=`56 s`、`SEN1` 机身温控、`target_epp`/`epp_seq` 中继源。
- **LegionCpuPower.kext** `0.4.3`（`boot-args` 已带 `-legioncpunopl`）。
- **WTLWireless.kext** `0.15.5`（新版 AWDL 构建）、**BtLeDlFix.kext** `1.4.0`、**BtRpaFix.kext** `0.2.0`、`RealtekRTL8111.kext` `3.0.0`。
- **SSDT-PNLF.aml**（Darwin-only `APP0002` / `_CID="backlight"`，供 OLED 亮度调节）与 **SSDT-TPD0-APIC.aml**（`ELAN06FA` 原生 APIC GSI `0x20`，静置 `I2C1` `5,261/s -> 0/s`）。
- `config.plist` 已移除 `PciRoot(0x0)/Pci(0x2,0x0)` 的 `disable-gpu`，补入 `PC00.RP01.{RSTG,PWRG,WAKG}` + `_SB.PGPI.{SBRG,SRXO}` + `_WAK` ACPI 补丁，禁用 3 条 `VoodooI2C` 轮询补丁，并启用 `legionhybrid=arm nvrtd3=1 nvrtd3res=\_SB.PC00.RP01.PXP xegfx=1 xeintelfbsleep=1 -legioncpunopl xegfxextdp=desktop`。

首次进系统后自行安装（不在 EFI 内）：

- Intel 核显（`8086:7D67`）：[KSLengYu/WTLIntelGfx](https://github.com/KSLengYu/WTLIntelGfx)（`XeGfx`、`XeGfxIntelFB`、`XeGfxExtFB`、`XeGfxAccel`、`XeGfxAGDC`、`XeMTLDriver`）。
- 双显守护与 EPP 中继：[KSLengYu/LYLegionHybrid](https://github.com/KSLengYu/LYLegionHybrid)（`xegfx-displayd`、`autostart-boot.sh`、`legion-dgpu`、`shutdown-quiesce.sh`）。
- NVIDIA 独显（`10de:2d58`）：NullMoth `3.4.1`（`NVRM`、`NVRMFB`、`NVAccel`、`NVRMAGDC`）。
- 可选外接 DP 音频与 DDC 亮度：[KSLengYu/VoodooHDA-Legion](https://github.com/KSLengYu/VoodooHDA-Legion)、[KSLengYu/LYLegionMonitorHID](https://github.com/KSLengYu/LYLegionMonitorHID)。

## 三码与部署

1. 将 BIOS 显卡模式设为 **混合显卡 / Dynamic Graphics**。
2. 用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 按 `MacBookPro16,4` 生成三码，替换 `EFI/OC/config.plist -> PlatformInfo -> Generic` 里的占位符（`CHANGE_ME_SERIAL`、`CHANGE_ME_MLB_17CHARS`、`00000000-0000-0000-0000-000000000000`、`<112233445566>`）。
3. 先用 FAT32 U 盘引导进 macOS，再安装 **WTLIntelGfx**、**NullMoth 3.4.1** 与 **LegionHybrid** 守护脚本。

## 实测数据（macOS 26.7.3）

- 内置 OLED（`ATNA60HS01-0`）：`2560x1600 @ 165 Hz`（`1920x1200` HiDPI、ProMotion `60 <-> 165 Hz`），DPCD AUX 亮度 `4-500 nits`。
- 外接 DP 屏（RTX 5070）：从 D3cold 唤醒（`525 ms`）驱动 `2560x1440 @ 200 Hz`，零拷贝 `nvaccel_iop_flip=1`。
- 外接 DP 屏（Intel 核显 USB-C `TC1`/`TC2`，`xegfxextdp=desktop`）：Pipe C `2560x1440 @ 144 Hz`（`link=540000KHz x4`、`cr=1 eq=1`、`iir=00000000`）、双 `xeflip`（`debug.nvaccel_xeflip=1`），`LG ULTRAGEAR`（`unit=1`，`2560x1440@144.00Hz`）与内屏 `1920x1200@165.00Hz`（`unit=0`）重启后保持记忆（`extfb handoff: waited 550 ms`），DDC `54/100`，Pipe C 36 B ELD DP 音频正常，68 s S3 睡眠 / `4.468 s` 手动唤醒通过。
- 拔外屏 RTD3 待机：`rtd3_state=3`（经 `RP01.MEJ0()` 进 `0 W` D3cold，`EC0.GATY: 0x2 -> 0x0`），切档全程 `hpd_seq=0`。
- S3 睡眠唤醒（`xeintelfbsleep=1`）：插外屏双显、拔外屏 D3cold、睡时插线唤醒三种场景均通过（`WindowServer` PID 保留）。
- **LegionECMode 2.0.3** + **xegfx-displayd** EPP 中继：安静 `153`（`55/65 W`）、均衡 `64`（`70/125 W`）、狂暴 `32`（`120/185 W`）、超能 `0`（`130/190 W`），手动改值不被回盖，`WTLLegionCpuPower` `miss 0`。
- 触控板 **SSDT-TPD0-APIC.aml**：`"Interrupt Mode" = "APIC"`，静置 `I2C1` / `TPD0` 为 `0.00/s`（修复前 `5,261.12/s`），`Core 0` C6 `0.00% -> 24.53%`，安静档静置 `pkg 51 C / 15 W`。

## 局限

- 仅适用于 BIOS 混合显卡模式；独显直连模式请切换 [`main` 分支](https://github.com/KSLengYu/Legion5Pro-2025-Hackintosh/tree/main)。
- 未装 `shutdown-quiesce.sh` 时，手动关机/重启前需先执行 `sudo sysctl -w debug.nvaccel_xeflip=0; sleep 1`。
- 通过 OpenCore 进 Windows 仍会加载 `ACPI -> Delete`（`DMAR`）和 `ACPI -> Patch`，需完整 VT-d 隔离请按 F12 直选 Windows。
- `ScanPolicy=0`、`Timeout=3`，OpenCore 菜单保留 Windows Boot Manager。
- `XeGfxExtFB` 默认 8 bpc（不影响内屏 10 bpc）；这台 `16IAX10` 固件不响应 `pmset schedule wake` RTC 定时唤醒，S3 需按电源键、敲键盘或开盖唤醒。
- 无线随航快速拖动窗口仍可能卡顿，尚未确认完全修复。

## 致谢

Acidanthera（OpenCore、Lilu、VirtualSMC、RestrictEvents、VoodooI2C）、NullMoth（`1401`、`NVRM`）、[watchthelight-labs](https://github.com/watchthelight-labs)（`WTLIntelGfx`、`WTLWireless`、`LegionCpuPower`、`LegionBtFix`、`LegionI2CArrowLake`、`LegionITEKbdFix`、`LegionCbmrFix.efi`）、`itlmt7925`（`BtLeDlFix.kext`）、`KSLengYu`（`LegionHybrid`、`LegionECMode.kext`、`BtRpaFix.kext`、`SSDT-TPD0-APIC.aml`）。

## 协议

根目录 [MIT License](./LICENSE)（`Copyright (c) 2026 KSLengYu`）仅覆盖原创 `EFI/OC/config.plist`、自编 SSDT、`LegionECMode.kext` 与文档。`LegionHybrid.kext` 采用 BSD-2-Clause，`BtRpaFix.kext` 采用 Apache-2.0，第三方 OpenCore / Kext / UEFI 驱动保留各自原协议，见 [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md)。
