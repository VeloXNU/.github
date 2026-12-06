<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="VeloXNU" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <strong>High-Refresh Darwin / XNU Platform, Native Metal-to-Adreno GPU &amp; Brick-Safe HIL Tooling for Qualcomm Snapdragon</strong><br/>
  面向高通骁龙平台的高刷（120/144Hz）XNU/Darwin 开源驱动底座、纯 C11 原生 Metal 驱动与硬件在环自动化基建
</p>

<p align="center">
  <a href="https://github.com/VeloXNU/.github/blob/main/ARCHITECTURE.md"><img alt="Architecture" src="https://img.shields.io/badge/Architecture-5--Layer-0284C7?style=flat-square"></a>
  <a href="https://github.com/VeloXNU/.github/blob/main/PORTING-GUIDE.md"><img alt="Porting Ladder" src="https://img.shields.io/badge/Porting-5--Stage%20Ladder-059669?style=flat-square"></a>
  <img alt="UniXNU Compatible" src="https://img.shields.io/badge/UniXNU-Format%202%20Compatible-6366F1?style=flat-square">
  <img alt="Safety" src="https://img.shields.io/badge/HIL-fastboot%20boot%20only-1E293B?style=flat-square">
</p>

---

VeloXNU builds modular, data-driven drivers, >4 GiB physical RAM adoption kits, a clean-room pure C11 native Metal → Adreno GPU stack, and brick-safe hardware-in-the-loop (HIL) automation — fully compatible with the decentralized [UniXNU](https://github.com/UniXNU/UniXNU) (`unixnu` topic) ecosystem.

## Five-Layer Architecture

```mermaid
flowchart TB
  L4["Layer 4 · Thin Device Ports &amp; Harvesters<br/>UniXNU-qvanise · uefi-qvanise · UniXNU-device-template"]
  L3["Layer 3 · Pluggable Generic Components<br/>metal2adreno (MIT) · QcomMemorySetup · [Roadmap: Adreno750 / WCN7850 / DPU]"]
  L2["Layer 2 · Shared SoC Platform<br/>[Roadmap: UniXNU-sm8650-common — TLMM/PDC/SPMI, ADSP PAS, SCMI]"]
  L1["Layer 1 · Core &amp; XNU Patch Series<br/>UniXNU-compatible XNU patches (zba1:, QcomExtMemKpi, SMP/AMP)"]
  L0["Layer 0 · HIL &amp; Multi-Agent Infrastructure<br/>VeloBench (fastboot-boot queue &amp; EDL recovery) · VeloKit (lane orchestrator)"]

  L4 --> L3
  L4 --> L2
  L3 --> L1
  L2 --> L1
  L0 -. "Gates 1-3 + Brick-Safe Verification" .-> L4
```

---

## Repository Catalog

| Repository | Layer | License | Purpose |
| :--- | :---: | :---: | :--- |
| [**metal2adreno**](https://github.com/VeloXNU/metal2adreno) | L3 | `MIT` | Clean-room pure C11 native `Metal.framework` → Adreno A7xx+ Direct PM4 driver & AIR→NIR→`ir3` compiler |
| [**QcomMemorySetup**](https://github.com/VeloXNU/QcomMemorySetup) | L3 | `BSD-2-Clause-Patent` | Generic Qualcomm >4 GiB (`12–24 GiB`) physical RAM probe, UEFI DXE & XNU adoption driver |
| [**UniXNU-qvanise**](https://github.com/VeloXNU/UniXNU-qvanise) | L4 | `BSD-2-Clause-Patent` | Reference SM8650 port (`qvanise` / iPadOS 27.0.1 `24A446`, zero proprietary blobs) |
| [**uefi-qvanise**](https://github.com/VeloXNU/uefi-qvanise) | L4 | `BSD-2-Clause-Patent` | Mu/UEFI integration, TOML `boot-args` loader & `30s/45s` Guard Watchdog |
| [**UniXNU-device-template**](https://github.com/VeloXNU/UniXNU-device-template) | L4 | `BSD-2-Clause-Patent` | Turnkey Format-2 template repository + read-only Android hardware harvester |
| [**VeloBench**](https://github.com/VeloXNU/VeloBench) | L0 | `BSD-2-Clause-Patent` | Brick-safe HIL testbench (`fastboot boot` only, USB port isolation, 7-layer EDL recovery, React UI) |
| [**VeloKit**](https://github.com/VeloXNU/VeloKit) | L0 | `BSD-2-Clause-Patent` | Zero-context multi-agent lane orchestrator (`lane` → `pack` → `run` → tamper-proof `promote`) |

---

## Bring Up a New Device in 3 Steps

1. Click **Use this template** on [**UniXNU-device-template**](https://github.com/VeloXNU/UniXNU-device-template) to create `UniXNU-<your_board>`.
2. Run `harvester/veloxnu-android-harvester.sh` on a rooted stock Android session to collect `active.dtb`, `/proc/iomem`, panel timings, UFS LBA geometry, and firmware SHA-256 digests.
3. Follow the [5-Stage Porting Ladder](https://github.com/VeloXNU/.github/blob/main/PORTING-GUIDE.md) and tag your repository with the `unixnu` GitHub topic.

---

## Reference Hardware Milestone (`qvanise` · SM8650)

Verified via `VeloBench` (`fastboot boot` only, zero flash writes):
- **RAM**: `14,211 MiB` (`13.88 GiB`) adopted via `QcomMemorySetup` (up from 6 GiB window)
- **GPU**: Adreno 750 (`0x43051401`) HWSCHED + 36-bit SMMU + native `metal2adreno` & Turnip/Metal desktop acceleration
- **Display & Input**: `dpu-scanout=2`, `120/144Hz` `vsync` pacing, physical SPI multi-touch, hardware buttons & Hall cover
- **Connectivity & Audio**: WCN7850 Wi-Fi 7, Hamilton BT 5.4, 4× AW88261 AudioReach speakers + WCD939x mic, ADSP SEE sensors
- **Boot Telemetry**: Compressed `zba1:` `boot-args`, native USB CDC-ACM kernel serial (`QcomDwc3`), 2 MiB `RAMCON` crash dump

---

## Compliance & Hardware Safety

- **Zero Proprietary Blobs**: No Apple IPSWs, kernelcaches, trustcaches, or vendor firmware binaries are hosted in VeloXNU.
- **Brick-Safe Defaults**: Never run `fastboot flash` / `fastboot erase` or upload Firehose QDL (`05c6:9008`) loaders. Always boot ephemerally with `fastboot boot` and Guard Watchdog (`WDT_BARK_MS=30000`, `WDT_BITE_MS=45000`).
