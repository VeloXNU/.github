# 5-Stage Device Porting Ladder

Follow this staged bring-up sequence when onboarding a new Qualcomm device using `UniXNU-device-template` and `VeloBench`:

| Stage | Goal | Key Components | Mandatory Exit Criteria |
| :---: | :--- | :--- | :--- |
| **Stage 1** | Brick-safe ephemeral boot + logs | `uefi-<dev>`, Guard WDT (`30s/45s`), `VeloBench` | `fastboot boot` reaches UEFI, writes `RAMCON` run-tag, auto-resets cleanly via Sahara/WDT back to fastboot/Android |
| **Stage 2** | XNU entry + full RAM + RootFS | `QcomMemorySetup`, `QcomUfs`, `QcomDwc3`, `zba1:` | `PID 1` reaches EL0, `hw.memsize` adopts high DRAM, root volume mounts, USB CDC-ACM logs captured |
| **Stage 3** | GPU-accelerated desktop | `Adreno750`, `AdrenoMetal`, `GopFramebuffer` | `IOAcceleratorES` registers, `backboardd` + `SpringBoard` render home screen without SMMU/CTXT faults |
| **Stage 4** | Daily-driver I/O | Touch plugin, `QcomWcn7850`, `BatteryProbe` | Multi-touch works, Wi-Fi DHCP + BT scan succeed, battery SOC & USB charging report accurately |
| **Stage 5** | High refresh, audio & sensors | `Sm8650DpuDisplay`, AudioReach, SEE HID | 120/144Hz pacing, speaker/mic audio, ALS auto-brightness & rotation |

## Hardware Safety Rules (Non-Negotiable)

1. **Never** run `fastboot flash`, `fastboot erase`, or modify UFS partitions. Always use `fastboot boot`.
2. **Never** relax the Guard Watchdog below/above `WDT_BARK_MS=30000` and `WDT_BITE_MS=45000` in default configs.
3. **Never** upload Firehose loaders to `05c6:9008` QDL ports.
4. Bind `usb_ports` explicitly in your `VeloBench` device `config.yaml` when multiple Android/Qualcomm devices share one host.
