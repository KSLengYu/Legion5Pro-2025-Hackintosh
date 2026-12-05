# Lenovo Legion 5 Pro (2025) OpenCore EFI

> [!WARNING]
> **实验版本说明 / Experimental Build Notice**
>
> **中文**：当前仓库为 **实验版本（Experimental）**。本配置中的 **WTL（`WTLWireless`）无线/蓝牙驱动**（已内置在 `EFI/OC/Kexts/` 中）以及需进系统后安装的 **NullMoth 显卡驱动**（**不包含在本 EFI 内**）均**尚未发布正式更新版本**，目前使用的均为临时/实验版本，部分功能与稳定性仍在持续验证中。使用前请务必通过备份 U 盘测试引导，自行承担风险。
>
> **English**: This repository is an **experimental build**. Both the **WTL (`WTLWireless`)** Wi-Fi/Bluetooth driver (bundled in `EFI/OC/Kexts/`) and the **NullMoth** NVIDIA driver (**NOT included in this EFI**; must be installed into `/Library/Extensions/` **after booting into macOS**) have **not yet been officially updated**, so the builds used here are experimental/interim versions. Always test from a backup USB drive first and use at your own risk.

[中文](#中文) | [English](#english)

---

## 中文

自用的 Lenovo Legion 5 Pro（2025，Arrow Lake-HX）OpenCore EFI，当前运行在 **macOS 26.7.3**（此前亦于 26.7.2 验证），三码已脱敏。

仓库里集成的 `LegionECMode.kext` 源码和单独打包版本维护在：[KSLengYu/LegionECMode-kext](https://github.com/KSLengYu/LegionECMode-kext)。

### 硬件与驱动情况

| 组件 | 硬件 / 驱动 | 备注 |
| --- | --- | --- |
| 系统版本 | macOS 26.7.3 | 当前测试环境（此前已验证 26.7.2） |
| CPU | Intel Core Ultra 7 255HX (Arrow Lake-HX) | `RestrictEvents.kext` + `revpatch=sbvmm,cpuname` |
| GPU | NVIDIA RTX 5070 Laptop (`10de:2d58`) | 配合 **NullMoth** 显卡驱动（`NVRM` / `NVRMFB` / `NVAccel` / `NVRMAGDC` 3.0，**不包含在本 EFI 中，需先引导进入 macOS 后再安装到 `/Library/Extensions/`**，目前仍为实验版本）；可选安装 [KSLengYu/nvenc (`blackwell-nvenc-nvdec`)](https://github.com/KSLengYu/nvenc/tree/blackwell-nvenc-nvdec) 以获得 Blackwell 全格式 NVENC + NVDEC 硬件编解码支持（H.264 / HEVC 8 & 10-bit / VP9 / AV1） |
| 内屏 | `2560x1600 @ 165Hz` (eDP) | `nvfb10bit=1 nvfbvrr=1` 默认开启：HiDPI、ProMotion / `165Hz` 可变刷新率与亮度调节可用；外接 DP 显示器可同时开启 VRR（如 `48-200Hz`），详见下方可选 `nvfbbpc=10` 与外屏 Display Override 说明 |
| 无线网卡 / 蓝牙 | MediaTek MT7925 | `WTLWireless.kext` `v0.15.5` + `mtkfe=native mtknativeif=1 mtkawdl=1` + `BtLeDlFix.kext` `v1.4.0` + `BtRpaFix.kext` `v0.2.0`，原生 Wi-Fi 与蓝牙全功能可用 |
| 连续互通 (Continuity) | AirDrop / 随航 / Watch 解锁等 | 完整支持 **隔空投送（AirDrop）**、**随航（Sidecar）**、**Apple Watch 自动解锁**、**接力（Handoff）**、**通用剪贴板（Universal Clipboard）**、**连续互通相机（Continuity Camera）**、**通用控制（Universal Control）** 与 **即时热点（Instant Hotspot）**（需登录同一 Apple ID 并开启 Wi-Fi 与蓝牙） |
| 有线网卡 | Realtek RTL8111/8125 | `RealtekRTL8111.kext` `v3.0.0` |
| 睡眠 | S3 / 自动睡眠 | 手动睡眠可正常进入 S3 并唤醒（已处理 XHCI / TXHC / RP09 / RP17 秒醒）；自动睡眠仅关闭显示器（Turn off display），不会进入 S3 |
| EC 功耗模式 | `_SB.GZFD.WMAA` | 集成 `LegionECMode.kext`，终端免密通过 `sysctl -w debug.legionec.mode=1/2/3` 切换 |

### 使用方法与三码设置

`EFI/OC/config.plist` 中 `PlatformInfo -> Generic` 的四项已替换成占位符：

- `SystemSerialNumber`: `CHANGE_ME_SERIAL`
- `MLB`: `CHANGE_ME_MLB_17CHARS`
- `SystemUUID`: `00000000-0000-0000-0000-000000000000`
- `ROM`: `<112233445566>`

部署流程：

1. 先用 **NullMoth 的 1401 工具** 构建一份初始 EFI（以及所需系统环境）。
2. 用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 按 `MacBookPro16,4` 生成一套新的三码与 `ROM`，填入本仓库的 `EFI/OC/config.plist -> PlatformInfo -> Generic`，然后**直接用本仓库的 `EFI` 完整替换**掉原来的 `EFI` 文件夹。
3. **注意：NullMoth 驱动不放在 EFI 中，必须先用本 EFI 引导进入 macOS 系统后再安装**（安装前首次进系统无显卡硬件加速属正常现象）。进入 macOS 后，按照 **NullMoth 工具**的流程将 NVIDIA 显卡驱动（`NVRM` / `NVRMFB` / `NVAccel` / `NVRMAGDC`）与声卡驱动（`NMXAudio`）安装到 `/Library/Extensions/` 并重建内核缓存重启。

建议先放 FAT32 U 盘测试引导，确认正常后再同步到内置硬盘 EFI 分区。

### 配置改动

- **MT7925 全功能网卡与连续互通支持**：升级 `WTLWireless.kext` 至 `v0.15.5` 并在 `boot-args` 中开启 `mtkawdl=1` 原生 AWDL；新增 `BtLeDlFix.kext` `v1.4.0`（修复 macOS 26 下 BLE Data Length 与扩展广播集检查）与自制 `BtRpaFix.kext` `v0.2.0`（修复蓝牙 RPA 私有地址解析），完整跑通 Wi-Fi、蓝牙以及 **AirDrop 隔空投送、随航（Sidecar）、Apple Watch 解锁、接力、通用剪贴板、连续互通相机、通用控制、即时热点** 等全套苹果生态功能。
- **有线网卡升级**：`RealtekRTL8111.kext` 升级至 `v3.0.0`。
- **S3 睡眠防秒醒**：[EFI/OC/ACPI/SSDT-GPRW.aml](EFI/OC/ACPI/SSDT-GPRW.aml) 配合 `config.plist` 里的 `GPRW -> XPRW` 重命名，屏蔽 `0x6D` / `0x6B` / `0x0D` / `0x89` 唤醒源；[EFI/OC/ACPI/SSDT-FIXSHUTDOWN.aml](EFI/OC/ACPI/SSDT-FIXSHUTDOWN.aml) 在 `_PTS(3)` 和 `_PTS(5)` 前清掉 `PC02.XHCI.PMEE` 与 `PC00.TXHC.PMEE`。手动点睡眠可正常进 S3；自动睡眠仅关闭显示器（Turn off display），没有 S3。
- **CPU 型号显示**：`RestrictEvents.kext` + `boot-args` 里的 `revpatch=sbvmm,cpuname`（配合 `NVRAM -> Delete` 清理旧缓存），系统里显示 `Intel(R) Core(TM) Ultra 7 255HX`。
- **EC 功耗模式**：集成 `EFI/OC/Kexts/LegionECMode.kext`，无需 `sudo` 即可切换安静/均衡/狂暴模式，具体说明见 [LegionECMode-kext](https://github.com/KSLengYu/LegionECMode-kext)。
- **显示特性与 Blackwell 硬件编解码扩展**：
  - `boot-args` 默认启用 `nvfb10bit=1 nvfbvrr=1`（支持内置屏 165Hz ProMotion 与外接显示器 VRR）；为避免部分 8-bit 面板或扩展坞带宽受限导致黑屏，公开版 `config.plist` 默认**未**写入 `nvfbbpc=10`——若使用直连 DisplayPort 10-bit 显示器，可自行在 `boot-args` 末尾追加 `nvfbbpc=10`。
  - 若外接 2K/QHD 显示器因 EDID CEA-861 电视块被 macOS 误判为 `IOFBtv`（默认列表只剩 `1080p` / `720p`），可通过 `/Library/Displays/Contents/Resources/Overrides/` 为对应 `VendorID` / `ProductID` 创建去除 CEA 电视块与传统低分时序的 128-byte EDID Display Override 来恢复原生分辨率默认列表（注意：此类精简 Override 会隐藏 CEA HDR 元数据块，后续测试 NullMoth 上游正式 HDR 支持前需先移除该 Override）。
  - VideoToolbox Blackwell（RTX 50 系列 `0xcfb7` / `0xcfb0`）完整 NVENC + NVDEC 硬件编解码分支维护在：[KSLengYu/nvenc (`blackwell-nvenc-nvdec`)](https://github.com/KSLengYu/nvenc/tree/blackwell-nvenc-nvdec)。

### 参考与致谢

用到了 Acidanthera（OpenCore、Lilu、VirtualSMC、RestrictEvents、VoodooI2C 等）、NullMoth（1401 工具与 NVRM 驱动）、[watchthelight-labs](https://github.com/watchthelight-labs)（联发科 MediaTek MT7925 无线/蓝牙驱动 `WTLWireless.kext`，以及 `LegionCpuPower`、`LegionBtFix`、`LegionI2CArrowLake`、`LegionITEKbdFix` 等联想适配 Kext 和位于 `EFI/OC/Drivers/` 的 `LegionCbmrFix.efi`）、`itlmt7925`（`BtLeDlFix.kext`）以及黑苹果社区的相关工具和资料。上述驱动分别基于 ISC、BSD-3-Clause 与 GPL-2.0 协议开源，二次分发时请保留其原版权与许可证声明。修改 EFI 前记得留好可引导的备份 U 盘。

### 开源协议与适用范围

本仓库根目录的 [MIT License](./LICENSE)（`Copyright (c) 2026 LEENTTC (KSLengYu)`）**仅适用于作者原创的 `EFI/OC/config.plist`、自编 ACPI SSDT 补丁、`LegionECMode.kext`、`BtRpaFix.kext` 及文档**。

`EFI/` 目录中捆绑的 OpenCore、第三方 Kext 及 UEFI 驱动均各自保留其原始版权与协议（BSD-3-Clause、GPL-2.0/3.0、ISC 及专有驱动原始条款），详见 [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md)。

---

## English

OpenCore EFI for a Lenovo Legion 5 Pro (2025, Arrow Lake-HX) running **macOS 26.7.3** (previously tested on 26.7.2), with SMBIOS redacted.

The bundled `LegionECMode.kext` source and standalone package live in a separate repository: [KSLengYu/LegionECMode-kext](https://github.com/KSLengYu/LegionECMode-kext).

### Hardware & drivers

| Component | Hardware / Driver | Notes |
| --- | --- | --- |
| macOS | macOS 26.7.3 | Tested OS version (previously verified on 26.7.2) |
| CPU | Intel Core Ultra 7 255HX (Arrow Lake-HX) | `RestrictEvents.kext` + `revpatch=sbvmm,cpuname` |
| GPU | NVIDIA RTX 5070 Laptop (`10de:2d58`) | Uses **NullMoth** NVIDIA driver (`NVRM` / `NVRMFB` / `NVAccel` / `NVRMAGDC` 3.0 — **NOT included in this EFI; must be installed into `/Library/Extensions/` after booting into macOS**; still an experimental build); optional [KSLengYu/nvenc (`blackwell-nvenc-nvdec`)](https://github.com/KSLengYu/nvenc/tree/blackwell-nvenc-nvdec) adds full Blackwell NVENC + NVDEC hardware encode/decode (H.264 / HEVC 8 & 10-bit / VP9 / AV1) |
| Internal Display | `2560x1600 @ 165Hz` (eDP) | `nvfb10bit=1 nvfbvrr=1` enabled: HiDPI, ProMotion / `165Hz` VRR, and brightness control work; external DP VRR (e.g. `48-200Hz`) also works — see optional `nvfbbpc=10` and Display Override notes below |
| Wi-Fi & Bluetooth | MediaTek MT7925 | `WTLWireless.kext` `v0.15.5` + `mtkfe=native mtknativeif=1 mtkawdl=1` + `BtLeDlFix.kext` `v1.4.0` + `BtRpaFix.kext` `v0.2.0`; native Wi-Fi and Bluetooth work with full features |
| Apple Continuity | AirDrop / Sidecar / Apple Watch Unlock, etc. | Full support for **AirDrop**, **Sidecar**, **Auto Unlock with Apple Watch**, **Handoff**, **Universal Clipboard**, **Continuity Camera**, **Universal Control**, and **Instant Hotspot** (requires signing in with the same Apple ID and enabling Wi-Fi + Bluetooth) |
| Ethernet | Realtek RTL8111/8125 | `RealtekRTL8111.kext` `v3.0.0` |
| Sleep | S3 / Auto Sleep | Manual sleep enters S3 and wakes normally (XHCI / TXHC / RP09 / RP17 instant wake fixed); auto sleep only turns off the display (Turn off display) and does not enter S3 |
| EC Power Mode | `_SB.GZFD.WMAA` | Uses `LegionECMode.kext` via `sysctl -w debug.legionec.mode=1/2/3` without `sudo` |

### Usage & SMBIOS setup

`PlatformInfo -> Generic` in [EFI/OC/config.plist](EFI/OC/config.plist) has been replaced with placeholders:

- `SystemSerialNumber`: `CHANGE_ME_SERIAL`
- `MLB`: `CHANGE_ME_MLB_17CHARS`
- `SystemUUID`: `00000000-0000-0000-0000-000000000000`
- `ROM`: `<112233445566>`

Setup steps:

1. Use **NullMoth's 1401 tool** first to generate an initial EFI.
2. Generate your own SMBIOS values (`MacBookPro16,4`) with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS), fill them into this repo's `EFI/OC/config.plist -> PlatformInfo -> Generic`, and **replace the entire `EFI` folder** with the one from this repository.
3. **Note: NullMoth drivers are NOT placed in the EFI — you must boot into macOS with this EFI first** (having no GPU hardware acceleration on first boot before installing NullMoth is expected). Once inside macOS, follow **NullMoth's tool** instructions to install the NVIDIA GPU drivers (`NVRM` / `NVRMFB` / `NVAccel` / `NVRMAGDC`) and audio driver (`NMXAudio`) into `/Library/Extensions/`, rebuild the kernel cache, and reboot.

Test from a FAT32 USB drive first before syncing to the internal EFI partition.

### Key changes in this config

- **Full MT7925 Wi-Fi/BT & Apple Continuity**: upgraded `WTLWireless.kext` to `v0.15.5` with `mtkawdl=1` in `boot-args`, added `BtLeDlFix.kext` `v1.4.0` (fixes macOS 26 BLE Data Length wait and Extended Advertising sets), and bundled custom `BtRpaFix.kext` `v0.2.0` (fixes Bluetooth RPA resolution). Enables full Wi-Fi, Bluetooth, **AirDrop**, **Sidecar**, **Apple Watch Auto Unlock**, **Handoff**, **Universal Clipboard**, **Continuity Camera**, **Universal Control**, and **Instant Hotspot**.
- **Ethernet update**: upgraded `RealtekRTL8111.kext` to `v3.0.0`.
- **S3 sleep wake fix**: [EFI/OC/ACPI/SSDT-GPRW.aml](EFI/OC/ACPI/SSDT-GPRW.aml) with the `GPRW -> XPRW` rename patch in `config.plist` blocks wake sources `0x6D`, `0x6B`, `0x0D`, and `0x89`; [EFI/OC/ACPI/SSDT-FIXSHUTDOWN.aml](EFI/OC/ACPI/SSDT-FIXSHUTDOWN.aml) clears `PC02.XHCI.PMEE` and `PC00.TXHC.PMEE` on `_PTS(3)` and `_PTS(5)`. Manual sleep enters S3 normally, while auto sleep only turns off the display (Turn off display) without entering S3.
- **CPU brand string**: `RestrictEvents.kext` + `revpatch=sbvmm,cpuname` in `boot-args` (with `NVRAM -> Delete` entries) displays `Intel(R) Core(TM) Ultra 7 255HX`.
- **EC power mode**: bundles `EFI/OC/Kexts/LegionECMode.kext` for passwordless Quiet/Balanced/Performance switching; see [LegionECMode-kext](https://github.com/KSLengYu/LegionECMode-kext) for details.
- **Display features & Blackwell hardware codec notes**:
  - `boot-args` includes `nvfb10bit=1 nvfbvrr=1` for 165Hz ProMotion on the internal panel and VRR on external monitors. `nvfbbpc=10` is intentionally omitted from the public `config.plist` to stay safe across 8-bit panels and docks; users with direct 10-bit DisplayPort monitors may optionally append `nvfbbpc=10` to `boot-args`.
  - If an external QHD/1440p monitor's CEA-861 TV VIC block causes macOS to flag `IOFBtv` and hide native `2560x1440` behind a `1080p` default strip, a 128-byte Block-0 Display Override under `/Library/Displays/Contents/Resources/Overrides/` restores the native resolution list (remember to remove that override before testing future upstream NullMoth HDR releases, as Block-0-only overrides hide CEA HDR metadata).
  - Full Blackwell (`0xcfb7` / `0xcfb0`) NVENC + NVDEC VideoToolbox support is maintained at [KSLengYu/nvenc (`blackwell-nvenc-nvdec`)](https://github.com/KSLengYu/nvenc/tree/blackwell-nvenc-nvdec).

### Credits

Built with OpenCore and kexts from Acidanthera (Lilu, VirtualSMC, RestrictEvents, VoodooI2C, etc.), NullMoth (1401 tool and NVRM driver), MediaTek MT7925 Wi-Fi and Bluetooth (`WTLWireless.kext`), the Legion kexts (`LegionCpuPower`, `LegionBtFix`, `LegionI2CArrowLake`, `LegionITEKbdFix`), and `EFI/OC/Drivers/LegionCbmrFix.efi` by [watchthelight-labs](https://github.com/watchthelight-labs) (ISC / BSD-3-Clause / GPL-2.0), `BtLeDlFix.kext` (`itlmt7925`), and the Hackintosh community. Keep a working bootable USB backup before modifying your EFI.

### License & Scope

The root [MIT License](./LICENSE) (`Copyright (c) 2026 LEENTTC (KSLengYu)`) applies **only to original configuration files (`EFI/OC/config.plist`), custom ACPI SSDT patches, `LegionECMode.kext`, `BtRpaFix.kext`, and documentation authored in this repository**.

All bundled OpenCore binaries, third-party kexts, and UEFI drivers under `EFI/` remain subject to their respective upstream copyrights and licenses (BSD-3-Clause, GPL-2.0/3.0, ISC, and proprietary vendor terms). See [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md) for details.
