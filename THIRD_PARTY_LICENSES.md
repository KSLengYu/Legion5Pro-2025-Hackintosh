# Third-Party Licenses & Scope

The root [MIT License](./LICENSE) (`Copyright (c) 2026 LEENTTC (KSLengYu)`) applies **only** to original work authored for this repository, including:
- `EFI/OC/config.plist`
- Custom ACPI SSDT patches (`EFI/OC/ACPI/SSDT-*.aml`)
- `LegionECMode.kext` (source maintained at [KSLengYu/LegionECMode-kext](https://github.com/KSLengYu/LegionECMode-kext))
- Repository documentation (`README.md`, `README.zh-CN.md`)

All third-party binaries, kexts, and UEFI drivers bundled under `EFI/` remain under their respective original copyrights and licenses:

---

## 1. OpenCore & Acidanthera Drivers / Kexts

- **License**: **BSD-3-Clause** (Copyright (c) Acidanthera and contributors)
- **Components**:
  - `BOOTx64.efi`, `OpenRuntime.efi`, `OpenCanopy.efi`, `AudioDxe.efi`, `ResetNvramEntry.efi`
  - `Lilu.kext`, `VirtualSMC.kext`, `SMCBatteryManager.kext`, `SMCLightSensor.kext`, `SMCProcessor.kext`, `SMCSuperIO.kext`, `WhateverGreen.kext`, `RestrictEvents.kext`, `NVMeFix.kext`, `BlueToolFixup.kext`, `BrightnessKeys.kext`, `AppleMCEReporterDisabler.kext`

---

## 2. GPL-Licensed Kexts

- **License**: **GPL-2.0 / GPL-3.0** (respective upstream authors)
- **Components**:
  - `RealtekRTL8111.kext`
  - `VoodooI2C.kext`, `VoodooI2CHID.kext`
  - `VoodooPS2Controller.kext`
  - `CpuTscSync.kext`

---

## 3. watchthelight-labs Drivers

- **Project**: https://github.com/watchthelight-labs
- **License**: **ISC / BSD-3-Clause / GPL-2.0** (per each upstream component's `LICENSE` / `NOTICE.md`)
- **Components**:
  - `EFI/OC/Kexts/WTLWireless.kext` (`v0.15.5`, MediaTek MT7925 Wi-Fi & Bluetooth)
  - `EFI/OC/Kexts/LegionCpuPower.kext`, `LegionBtFix.kext`, `LegionI2CArrowLake.kext`, `LegionITEKbdFix.kext`
  - `EFI/OC/Drivers/LegionCbmrFix.efi` (UEFI driver under `Drivers/`, not `Kexts/`)

---

## 4. Other Community Open-Source Kexts

- **License**: **Apache-2.0 / BSD-2-Clause / BSD-3-Clause / respective upstream open-source licenses**
- **Components**:
  - `LegionHybrid.kext` (**BSD-2-Clause**, [KSLengYu/LegionHybrid](https://github.com/KSLengYu/LegionHybrid), derived from [watchthelight-labs/WTLHybridGfx](https://github.com/watchthelight-labs/WTLHybridGfx))
  - `BtRpaFix.kext` (`org.local.BtRpaFix`, **Apache-2.0**, [KSLengYu/BtRpaFix-kext](https://github.com/KSLengYu/BtRpaFix-kext))
  - `AMFIPass.kext`, `BtLeDlFix.kext` (`com.itlmt7925.btledlfix`), `CpuTopologyRebuild.kext`, `USBToolBox.kext`, `UTBDefault.kext`, `YogaSMC.kext`

---

## 5. Proprietary / Vendor UEFI Drivers

- **License**: **Original vendor / proprietary terms** — explicitly **NOT** covered by this repository's MIT License.
- **Components**:
  - `HfsPlus.efi`, `apfs_aligned.efi`

---

> **Redistribution Note**: Anyone redistributing this EFI bundle or any component within `EFI/` must preserve all applicable upstream copyright notices, disclaimers, and license texts.
