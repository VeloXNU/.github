# VeloXNU Architecture & Decomposition Roadmap

## 1. Design Goal

VeloXNU is structured so that adding a new Qualcomm Snapdragon device requires **data and device-tree configuration (`board.toml` + `.dts`) rather than copying and patching C/C++ drivers**. At the same time, it remains 100% compatible with the upstream [UniXNU](https://github.com/UniXNU/UniXNU) federated `board.toml` / `feeds.toml` / `porting.toml` conventions.

## 2. Five-Layer Architecture

### Layer 0 — Hardware-in-the-Loop & Multi-Agent Tooling
- **`VeloBench`**: Serialized per-device execution queue (`fastboot boot` only), USB topology (`usb_ports`) filtering so multi-device hosts never cross-talk, 7-layer Sahara/EDL auto-recovery, `RAMCON` + USB CDC-ACM (`QcomDwc3`) + camera evidence capture, and React web console.
- **`VeloKit`**: Multi-agent workspace isolator (`lane start` with git worktrees and `params.override.toml`), Gate 1 local contract verifier (`pack`), Gate 2 hardware runner (`run`), and tamper-proof Gate 3 merger (`promote` reads raw `dump.bin` directly instead of trusting lane reports).

### Layer 1 — Core Build & XNU Patch Series
- Tracks upstream `UniXNU` OS profiles (`ipados-27.2.1-24B156`, `ipados-27.0.1-24A446`, `ipados-18.6.2-22G100` / `xnu-11417.140.69`, etc.) and exports kernel changes strictly as ordered `.patch` series against Apple OSS `xnu` tags (including native 16KB XNU `12377` backport, `8 GiB` `SHARED_REGION_SIZE_ARM64`, `zba1:` compressed `boot-args`, `QcomExtMemKpi` external memory slot, SMP/AMP/scheduler fixes).

### Layer 2 — Shared SoC Platform (`UniXNU-sm8650-common`, Phase 2 Extraction)
- Consolidates SoC-wide resources currently incubated in `UniXNU-qvanise`:
  - `sm8650.dtsi` and 2-cluster CPU topology (`CPUCP SCMI`)
  - Centralized TLMM Summary IRQ (`INTID 240`) + PDC + SPMI arbiter
  - ADSP PAS + GLINK/QRTR IPC stack & Gunyah Apps SMMU safe-mapping policy
  - GCC/GDSC + RPMh clock/power tables

### Layer 3 — Pluggable Generic Component Drivers
- **`metal2adreno`** *(published, MIT · 100% stack)*: Clean-room pure C11 native `Metal.framework` plugin & Direct PM4 Adreno A7xx+ driver + AIR→NIR→`ir3` compiler (`ABI 11`, DPU 9.2 UBWC 4.0 direct scanout, cross-process UBWC `0x7104`, GMU 4-RB FINEGRAIN HW preemption, A750 Descriptor Prefetch, `24B156` QuartzCore quirks), using Mesa `25.0.7` pure-C `nir`/`ir3`/`fdl`.
- **`QcomMemorySetup`** *(published)*: Cross-SoC (`SM8250`/`SM8550`/`SM8650`/`SM8750`) >4 GiB memory adoption kit (Android capture probe + UEFI DXE + XNU kernel driver + ASan/UBSan host suite).
- **`QcomUfs`** *(published)*: Portable JEDEC UFSHCI & Qualcomm UFS storage driver (`Verified-Root`, Direct DMA, `ReadAheadCache`) with host ASan/UBSan suite.
- **`QcomAppsSmmu`** *(published)*: Decoupled Qualcomm APPS SMMU Stage-1 takeover & multi-client stream manager for UFS, DPU, Wi-Fi, and Sensors.
- **`QcomUsbLink`** *(published)*: Universal dual-mode Qualcomm DWC3 USB3 & 3-log (`firmware`/`kernel`/`ios`) LZ4/CRC32C module with clean handoff to native `usbmuxd`.
- **`VeloBootUI`** *(published)*: Freestanding C99 32-bit framebuffer boot progress UI library for UEFI/ABL/bare-metal.
- **Phase 2 Component Extractions** *(incubating in `UniXNU-qvanise`)*:
  - `Adreno750` (36-bit `TCR2.PS`, `kind=16`, HWSCHED, `>80`-IB packet splitting)
  - `QcomWcn7850` (Wi-Fi 7 `ath12k` + Hamilton BT 5.4, pin/PCIe driven by DTS)
  - `QcomAudioAndSensors` (ADSP AudioReach + SEE HID bridge + pluggable codec/touch tables)
  - `Sm8650DpuDisplay` (zero-copy `dpu-scanout` + parameterized Dual-DSI VFP/HFP refresh switching)

### Layer 4 — Thin Device Repositories & Harvesters
- **`UniXNU-device-template`**: Format-2 template repository + `veloxnu-android-harvester.sh`.
- **`UniXNU-qvanise`** & **`uefi-qvanise`**: Flagship reference SM8650 port.
