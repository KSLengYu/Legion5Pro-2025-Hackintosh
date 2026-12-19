# Lenovo Legion 5 Pro (2025) OpenCore EFI（独显模式）

[English](README.md) | [混合模式（`hybrid` 分支）](https://github.com/KSLengYu/Legion5Pro-2025-Hackintosh/tree/hybrid)

Lenovo Legion 5 Pro 2025（`16IAX10`，Core Ultra 7 255HX + RTX 5070 Laptop）BIOS 独显直连模式下的 OpenCore EFI，测试系统为 macOS 26.7.3，三码已脱敏。

> [!WARNING]
> 实验版本。仓库内置的 **WTLWireless** 无线/蓝牙驱动（`EFI/OC/Kexts/`）和需进系统后安装的 **NullMoth** 显卡驱动（**不包含在本 EFI 内**）均为临时/实验版本，请先用 FAT32 U 盘测试引导。

## 硬件与驱动

| 组件 | 硬件 / 驱动 | 备注 |
| --- | --- | --- |
| 系统版本 | macOS 26.7.3（`25G342`） | 此前亦于 26.7.2 验证 |
| CPU | Core Ultra 7 255HX (Arrow Lake-HX) | `RestrictEvents.kext` + `revpatch=sbvmm,cpuname` |
| GPU | RTX 5070 Laptop（`10de:2d58`） | NullMoth（`NVRM`/`NVRMFB`/`NVAccel`/`NVRMAGDC`），进系统后安装；核显通过 `disable-gpu` 屏蔽 |
| 内屏 | `2560x1600 @ 165Hz`（eDP） | 默认开 `nvfb10bit=1 nvfbvrr=1`，支持 HiDPI、ProMotion 与外接 FreeSync/Adaptive-Sync DP 可变刷新率（`48-200Hz`） |
| 触控板 | `ELAN06FA`（`TPD0`） | **SSDT-TPD0-APIC.aml** 原生 APIC GSI `0x20`（静置 `I2C1` `5,261/s -> 0/s`），含 S3 `_WAK` 恢复 |
| 无线 / 蓝牙 | MediaTek MT7925 | **WTLWireless.kext** `0.15.5`（`mtkfe=native mtknativeif=1 mtkawdl=1`）、**BtLeDlFix.kext** `1.4.0`、**BtRpaFix.kext** `0.2.0` |
| 连续互通 | AirDrop / 随航 / Watch 解锁 | 接力、通用剪贴板、连续互通相机、通用控制、即时热点（无线随航快速拖动仍可能卡顿） |
| 有线网卡 | Realtek RTL8111/8125 | `RealtekRTL8111.kext` `3.0.0` |
| 睡眠 | S3 / 自动睡眠 | 手动睡眠可进 S3 并正常唤醒；自动睡眠仅熄屏 |
| EC 功耗模式 | `_SB.GZFD.WMAA` + `MCHBAR + 0x59A0` | **LegionECMode.kext** `2.0.3` + **LegionCpuPower.kext** `0.4.3`（`-legioncpunopl`） |

## 三码与部署

**EFI/OC/config.plist** 中 `PlatformInfo -> Generic` 四项已换成占位符：

- `SystemSerialNumber`: `CHANGE_ME_SERIAL`
- `MLB`: `CHANGE_ME_MLB_17CHARS`
- `SystemUUID`: `00000000-0000-0000-0000-000000000000`
- `ROM`: `<112233445566>`

1. 先用 NullMoth 1401 工具生成初始 EFI。
2. 用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 按 `MacBookPro16,4` 生成三码填入 `EFI/OC/config.plist -> PlatformInfo -> Generic`，完整替换 `EFI` 目录。
3. 先用本 EFI 进 macOS（未装 NullMoth 前无硬解/加速属正常），再按 NullMoth 流程安装 NVIDIA 驱动与 `NMXAudio` 到 `/Library/Extensions/`，重建缓存后重启。

## 本分支合入的通用更新

- **LegionECMode.kext** `2.0.3`（[KSLengYu/LegionECMode-kext](https://github.com/KSLengYu/LegionECMode-kext)）：五档切换（`1`/`2`/`3`/`224`/`255`）、分档 `MCHBAR + 0x59A0` PL1/PL2/Tau=`56 s`、`_SB.IETM.SEN1._TMP` 机身温控、开机 35 s 后启动后台轮询、退出自定义 `255` 经均衡 `2` 中转 20 ms 与 S3 唤醒重刷。`boot-args` 已加 `-legioncpunopl` 避免与 `LegionCpuPower` 冲突。
- **LegionCpuPower.kext** `0.4.3`：改为可抢占的逐核 `thread_bind` HWP 刷新（默认 `hwpcheck=0`、`sched=0`）并补 S3 唤醒刷新。
- **WTLWireless.kext** `0.15.5`（新版 AWDL 构建）：离家环境 AirDrop / 随航 / Watch 解锁修复，扩容 Skywalk 包池与发送队列。
- 触控板原生 APIC 中断（[EFI/OC/ACPI/SSDT-TPD0-APIC.aml](EFI/OC/ACPI/SSDT-TPD0-APIC.aml)）：移除 `-vi2c-force-polling`，禁用 3 条 `VoodooI2C` 轮询内核补丁；新增三条限定 `DSDT` 的补丁（`_SB.PGPI.SBRG -> Method`、`_SB.PGPI.SRXO -> XRXO` `Skip=1, Count=1`、`_WAK -> ZWAK` `Skip=0, Count=1`），均受 `_OSI("Darwin")` 门控不影响 Windows。实测写入 `SHPO=0` 与 `PAD_CFG_DW0 = 0x80900102`（`RXINV=1`、`RXRAW1=0`、`GPIROUTIOXAPIC=1`），`I2C1` 静置中断从 `5,261.12/s` 降到 `0.00/s`。
- S3 与关机：[EFI/OC/ACPI/SSDT-GPRW.aml](EFI/OC/ACPI/SSDT-GPRW.aml) 屏蔽 `0x6D`/`0x6B`/`0x0D`/`0x89` 秒醒；[EFI/OC/ACPI/SSDT-FIXSHUTDOWN.aml](EFI/OC/ACPI/SSDT-FIXSHUTDOWN.aml) 在 `_PTS(3)`/`_PTS(5)` 清 `PC02.XHCI.PMEE` 与 `PC00.TXHC.PMEE`。
- 显示参数：`nvfbvrr=1` 开 ProMotion/VRR（外屏闪屏可删）；`nvfb10bit=1` 开 10-bit 扫描输出。直连 10-bit DP 屏可手动加 `nvfbbpc=10`（默认未开）。外接 2K 屏若只出 `1080p`/`720p`，可在 `/Library/Displays/Contents/Resources/Overrides/` 放 128 字节 Block-0 Override 恢复分辨率（测试上游 HDR 前先删）。

## 局限

- 独显模式下 RTX 5070 始终上电；需要核显 + 独显 RTD3 `0 W` D3cold 请切换到 [`hybrid` 分支](https://github.com/KSLengYu/Legion5Pro-2025-Hackintosh/tree/hybrid)。
- 未装 **LegionHybrid** 的 `xegfx-displayd` 时，若 `WTLLegionCpuPower` 的 `debug.legioncpu.epp` 不带 `CTLFLAG_KERN`，**LegionECMode 2.0.3** 的 `relay` EPP 中继不会自动写入。
- 自动睡眠仅关显示器，进 S3 需手动点睡眠。
- 通过 OpenCore 引导 Windows 时仍会应用 `ACPI -> Delete`（`DMAR`）和 `ACPI -> Patch`；需完整 VT-d 隔离请开机按 F12 直选 Windows。
- 无线随航快速拖动窗口仍可能卡顿，尚未确认完全修复。

## 致谢

Acidanthera（OpenCore、Lilu、VirtualSMC、RestrictEvents、VoodooI2C）、NullMoth（1401、NVRM）、[watchthelight-labs](https://github.com/watchthelight-labs)（`WTLWireless`、`LegionCpuPower`、`LegionBtFix`、`LegionI2CArrowLake`、`LegionITEKbdFix`、`LegionCbmrFix.efi`）、`itlmt7925`（`BtLeDlFix.kext`）、`KSLengYu`（`LegionECMode.kext`、`BtRpaFix.kext`、`SSDT-TPD0-APIC.aml`）。

## 协议

根目录 [MIT License](./LICENSE)（`Copyright (c) 2026 KSLengYu`）仅覆盖原创 `EFI/OC/config.plist`、自编 SSDT、`LegionECMode.kext` 与文档。`BtRpaFix.kext` 采用 Apache-2.0，第三方 OpenCore / Kext / UEFI 驱动保留各自原协议，见 [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md)。
