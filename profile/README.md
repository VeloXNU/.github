<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="VeloXNU" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/VeloXNU/.github/blob/main/ARCHITECTURE.md"><img alt="Platform" src="https://img.shields.io/badge/Platform-Qualcomm%20ARM64-0284C7?style=flat-square"></a>
  <img alt="OS" src="https://img.shields.io/badge/OS-iPadOS%2027.2.1%20%26%2018.6.2-0EA5E9?style=flat-square">
  <img alt="GPU" src="https://img.shields.io/badge/GPU%20100%25-120Hz%20Pure%20C11%20Metal-2563EB?style=flat-square">
  <img alt="Memory" src="https://img.shields.io/badge/Memory-Full%20%3E4%20GiB%20RAM-059669?style=flat-square">
  <a href="https://github.com/VeloXNU/.github/blob/main/PORTING-GUIDE.md"><img alt="UniXNU" src="https://img.shields.io/badge/Ecosystem-UniXNU%20Compatible-6366F1?style=flat-square"></a>
  <img alt="Safety" src="https://img.shields.io/badge/HIL-fastboot%20boot%20only-1E293B?style=flat-square">
</p>

---

**VeloXNU** is a modular platform for bringing Darwin / XNU to Qualcomm Snapdragon ARM64 devices—designed so new boards onboard via **data-driven `board.toml` + Device Tree (`.dts`)**, reusable generic drivers (`metal2adreno`, `QcomMemorySetup`), an automated Android harvester, and brick-safe HIL verification (`VeloBench` & `VeloKit`).

## Architecture

```mermaid
flowchart LR
  L4["<b>L4 · Device Ports</b><br/>UniXNU-device-template<br/>UniXNU-qvanise · uefi-qvanise"]
  L3["<b>L3 · Generic Drivers &amp; UI</b><br/>metal2adreno · QcomMemorySetup · QcomUsbLink<br/>QcomUfs · QcomAppsSmmu · VeloBootUI · VeloLoop<br/>QcomPeripherals · QcomCamera · VeloLog"]
  L2["<b>L1–L2 · Core &amp; SoC</b><br/>XNU Patch Series<br/>Shared SoC Base"]
  L0["<b>L0 · HIL &amp; Lanes</b><br/>VeloBench · VeloKit"]

  L4 --> L3 --> L2
  L0 -. "Pack / Run / Promote" .-> L4
```

---

## Supported Devices

| Device | SoC / GPU | Target OS | Support Summary | Port &amp; Detailed Report |
| :--- | :--- | :--- | :--- | :--- |
| **nubia Pad Pro (`qvanise`)** | Snapdragon 8 Gen 3 (`SM8650` / Adreno 750) | `iPadOS 27.2.1 (24B156)` &amp; `iPadOS 18.6.2 (22G100)` | **GPU 100%** (UBWC 4.0 Direct Scanout · GMU HW Preempt · Zero-Drop `120.0 FPS` on 18.6.2), **Native 16KB XNU (`rev 52`)**, **VeloBoot** 64G Dual-OS DSU &amp; Full Peripherals | [**UniXNU-qvanise**](https://github.com/VeloXNU/UniXNU-qvanise) · [27.2.1 Report (`rev 52`)](https://github.com/VeloXNU/UniXNU-qvanise/blob/main/docs/PROGRESS-REPORT-REV52.md) · [18.6.2 Report](https://github.com/VeloXNU/UniXNU-qvanise/blob/main/docs/PROGRESS-REPORT-IPADOS18.md) |
| *Next-Gen Target* | Snapdragon `SM8850` (Adreno 840) | `iOS / iPadOS` | `metal2adreno` **`a8xx` / Adreno 840 (18 MiB GMEM, 619 regs)** backend landed &amp; `fake_a840` Tier 1 tested | [**metal2adreno**](https://github.com/VeloXNU/metal2adreno) |
| *Add Your Device* | Snapdragon `SM8250–SM8850+` | `iOS / iPadOS` | Format-2 `board.toml` + Android Harvester + reusable L3 drivers | [**UniXNU-device-template**](https://github.com/VeloXNU/UniXNU-device-template) |

---

## Repositories

| Repository | Layer | License | Purpose |
| :--- | :---: | :---: | :--- |
| [**metal2adreno**](https://github.com/VeloXNU/metal2adreno) | L3 | `MIT` | **100% Native `Metal.framework` → Adreno A750 &amp; A840 (`SM8850`, 18 MiB GMEM) GPU driver** (`UBWC 4.0`, `GMU HW Preempt`, `ABI 11`, AIR→NIR→`ir3`) |
| [**QcomMemorySetup**](https://github.com/VeloXNU/QcomMemorySetup) | L3 | `BSD-2-Clause-Patent` | Generic Qualcomm >4 GiB physical RAM discovery probe, UEFI DXE & XNU adoption driver |
| [**QcomUfs**](https://github.com/VeloXNU/QcomUfs) | L3 | `BSD-2-Clause-Patent` | Portable JEDEC UFSHCI & Qualcomm UFS storage driver (`512 KiB` bounce DMA, `128 KiB` `vroot`, `ReadAheadCache`) |
| [**QcomAppsSmmu**](https://github.com/VeloXNU/QcomAppsSmmu) | L3 | `BSD-2-Clause-Patent` | Decoupled Qualcomm APPS SMMU Stage-1 takeover & multi-client stream manager |
| [**VeloBootUI**](https://github.com/VeloXNU/VeloBootUI) | L3 | `BSD-2-Clause-Patent` | Freestanding C99 boot progress UI + `VeloBoot` Dual-OS DSU discovery &amp; Turbo USB Flash (`1209:5642`) |
| [**QcomUsbLink**](https://github.com/VeloXNU/QcomUsbLink) | L3 | `BSD-2-Clause-Patent` | Universal dual-mode Qualcomm DWC3 USB3, `QUL_CTRL_REBOOT` &amp; 3-log (`firmware`/`kernel`/`ios`) LZ4/CRC32C module |
| [**QcomPeripherals**](https://github.com/VeloXNU/QcomPeripherals) | L3 | `BSD-2-Clause-Patent` | Unified SM8650/SM8550 peripherals stack (Wi-Fi 7, BT 5.4, Audio, Thermal, Battery, Sensors, Haptics, Biometrics) |
| [**QcomCamera**](https://github.com/VeloXNU/QcomCamera) | L3 | `BSD-2-Clause-Patent` | Standalone Qualcomm CAMSS + CSIPHY v2.2.0 (`OV13B10`/`OV20B40`) + Metal/NEON ISP + Apple `CMCapture` camera stack |
| [**VeloLoop**](https://github.com/VeloXNU/VeloLoop) | L3 | `BSD-2-Clause-Patent` | Cross-device modular kernel ABI (`VeloLilu`/`VeloHub`), zero-RootFS-edit `/var` closure, `VeloControl` app &amp; A/B OTA |
| [**VeloLog**](https://github.com/VeloXNU/VeloLog) | L3 | `BSD-2-Clause-Patent` | Hardware-agnostic offline UFS log engine with 4-layer anti-bloat compaction, FIFO quota eviction &amp; DT `ramoops` |
| [**UniXNU-device-template**](https://github.com/VeloXNU/UniXNU-device-template) | L4 | `BSD-2-Clause-Patent` | Turnkey Format-2 device skeleton + read-only Android hardware harvester |
| [**UniXNU-qvanise**](https://github.com/VeloXNU/UniXNU-qvanise) | L4 | `BSD-2-Clause-Patent` | Reference SM8650 **`iPadOS 27.2.1 (24B156)`** &amp; **`18.6.2`** 16KB XNU port (`qvanise`, **`rev 52`**, 64G DSU) |
| [**uefi-qvanise**](https://github.com/VeloXNU/uefi-qvanise) | L4 | `BSD-2-Clause-Patent` | Reference Mu/UEFI integration, TOML `boot-args` loader & `30s/45s` Guard Watchdog |
| [**VeloBench**](https://github.com/VeloXNU/VeloBench) | L0 | `BSD-2-Clause-Patent` | Brick-safe HIL testbench (`fastboot boot` only, USB port isolation, 7-layer EDL recovery, React UI) |
| [**VeloKit**](https://github.com/VeloXNU/VeloKit) | L0 | `BSD-2-Clause-Patent` | Zero-context multi-agent lane orchestrator (`lane` → `pack` → `run` → tamper-proof `promote`) |

---

## Bring Up a New Device in 3 Steps

1. Click **Use this template** on [**UniXNU-device-template**](https://github.com/VeloXNU/UniXNU-device-template) to create `UniXNU-<your_board>`.
2. Run `harvester/veloxnu-android-harvester.sh` on a rooted stock Android session to collect `active.dtb`, `/proc/iomem`, panel timings, UFS LBA geometry, and firmware SHA-256 digests.
3. Follow the [5-Stage Porting Ladder](https://github.com/VeloXNU/.github/blob/main/PORTING-GUIDE.md) and tag your repository with the `unixnu` GitHub topic.

---

## Compliance & Hardware Safety

- **Zero Proprietary Blobs**: No Apple IPSWs, kernelcaches, trustcaches, or vendor firmware binaries are hosted in VeloXNU.
- **Brick-Safe Defaults**: Never run `fastboot flash` / `fastboot erase` or upload Firehose QDL (`05c6:9008`) loaders. Always boot ephemerally with `fastboot boot` and Guard Watchdog (`WDT_BARK_MS=30000`, `WDT_BITE_MS=45000`).
