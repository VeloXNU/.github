# VeloXNU

**High-Refresh-Rate Darwin / XNU Platform & Hardware-in-the-Loop Tooling for Qualcomm Snapdragon Devices**  
面向高通骁龙平台的高刷（120/144Hz）XNU/Darwin 开源驱动底座与硬件在环自动化测试基础设施

VeloXNU is an independent open-source organization building modular, data-driven drivers, >4 GiB physical RAM adoption kits, and brick-safe hardware-in-the-loop (HIL) automation compatible with the decentralized [UniXNU](https://github.com/UniXNU/UniXNU) ecosystem (`unixnu` topic).

---

## Five-Layer Architecture

```text
Layer 4  Thin Device Ports & Harvesters    UniXNU-qvanise, UniXNU-device-template
Layer 3  Pluggable Generic Components      QcomMemorySetup, metal2adreno (active) · Adreno750 / WCN7850 / DPU (roadmap)
Layer 2  Shared SoC Platform               UniXNU-sm8650-common (roadmap: TLMM/PDC/SPMI/ADSP PAS/SCMI)
Layer 1  Core & XNU Patch Series           UniXNU-compatible patch series (zba1:, extmem KPI, SMP/AMP)
Layer 0  HIL & Multi-Agent Infrastructure  VeloBench (HIL queue & EDL recovery) · VeloKit (lane orchestrator)
```

---

## Repository Catalog

| Repository | Layer | Purpose | Status |
| :--- | :---: | :--- | :--- |
| [**metal2adreno**](https://github.com/VeloXNU/metal2adreno) | L3 | Clean-room pure C11 native Metal-to-Adreno A7xx+ Direct PM4 GPU driver & AIR→NIR→`ir3` compiler (MIT) | Active |
| [**QcomMemorySetup**](https://github.com/VeloXNU/QcomMemorySetup) | L3 | Generic Qualcomm >4 GiB (12–24 GiB) physical memory probe, UEFI DXE, & XNU adoption driver | Active |
| [**VeloBench**](https://github.com/VeloXNU/VeloBench) | L0 | HIL testbench (`fastboot boot`-only queue, 7-layer EDL recovery, RAMCON/USB capture, React UI) | Active |
| [**VeloKit**](https://github.com/VeloXNU/VeloKit) | L0 | Zero-context multi-agent lane orchestrator (`lane` → `pack` → `run` → `promote`) with tamper-proof verification | Active |
| [**UniXNU-qvanise**](https://github.com/VeloXNU/UniXNU-qvanise) | L4 | Flagship SM8650 reference port (nubia Pad Pro / `qvanise`, iPadOS 27.0.1 `24A446`, blob-free) | Active |
| [**uefi-qvanise**](https://github.com/VeloXNU/uefi-qvanise) | L4 | Mu/UEFI integration, TOML `boot-args` loader, and 30s/45s Guard Watchdog for `qvanise` | Active |
| [**UniXNU-device-template**](https://github.com/VeloXNU/UniXNU-device-template) | L4 | Turnkey Format-2 device skeleton + Android root hardware harvester for new devices | Active |

---

## Reference Hardware Milestone (`qvanise` / SM8650)

Verified on physical SM8650 hardware via `VeloBench` (`fastboot boot` only, zero flash writes):
- **RAM**: `14,211 MiB` (`13.88 GiB`) adopted via `QcomMemorySetup` (up from 6 GiB window)
- **GPU**: Adreno 750 (`0x43051401`) HWSCHED + 36-bit SMMU + Turnip/Metal desktop acceleration
- **Display & Input**: `dpu-scanout=2`, 120/144Hz `vsync` pacing, physical SPI multi-touch, hardware buttons & Hall cover
- **Connectivity & Audio**: WCN7850 Wi-Fi 7, Hamilton Bluetooth 5.4, 4x AW88261 AudioReach speakers + WCD939x mic, ADSP SEE sensors
- **Boot Telemetry**: Compressed `zba1:` `boot-args`, native USB CDC-ACM kernel serial (`QcomDwc3`), 2 MiB `RAMCON` crash dump

---

## Bring Up a New Device

1. Use [**UniXNU-device-template**](https://github.com/VeloXNU/UniXNU-device-template) (`Use this template`).
2. Run `harvester/veloxnu-android-harvester.sh` on your rooted stock Android device to capture DTB, `/proc/iomem`, panel timings, UFS LBA geometry, and firmware SHA-256 inventory.
3. Follow the [5-Stage Porting Ladder](https://github.com/VeloXNU/.github/blob/main/PORTING-GUIDE.md) and publish with the `unixnu` GitHub topic.

---

## Compliance & Hardware Safety

- **Zero Proprietary Blobs**: No Apple IPSWs, kernelcaches, trustcaches, or vendor firmware binaries are hosted in any VeloXNU repository. Users extract firmware locally from their own hardware and validate SHA-256 digests via `proprietary-files.txt`.
- **Brick-Safe Defaults**: Never run `fastboot flash` / `fastboot erase` or upload Firehose QDL (`05c6:9008`) loaders. Always boot ephemerally with `fastboot boot` and Guard Watchdog (`WDT_BARK_MS=30000`, `WDT_BITE_MS=45000`).
- **License**: `BSD-2-Clause-Patent`.
