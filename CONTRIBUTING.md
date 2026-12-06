# Contributing to VeloXNU

Welcome! VeloXNU welcomes device ports, generic driver modularization PRs, and offline host tests.

## Core Rules

1. **Zero Proprietary Blobs**: Never commit Apple IPSWs, kernelcaches, trust caches, Data seeds, IMG4 headers, or vendor firmware binaries (`.bin`, `.mbn`, `.mdt`, `.tlv`, or hex-encoded C arrays). Reference inputs by SHA-256 and byte length in `proprietary-files.txt` and generate build headers locally via scripts.
2. **Zero Personal/Lab Secrets**: Never commit personal paths (`/home/...`, `/Users/...`), private hostnames, LAN IPs, SSH keys, or real device serial numbers.
3. **Offline Tests First**: Every kernel/driver change should ship with host ASan/UBSan or Python unit tests runnable in CI without physical hardware.
4. **Data-Driven over Hardcoding**: Parameterize GPIOs, UART indices, SMMU stream IDs, and panel timings via Device Tree (`.dts`) or `board.toml` instead of board-specific `#ifdef`s.
5. **UniXNU Compatibility**: Keep Format-2 `board.toml` / `porting.toml` / `feeds.toml` schemas compatible and tag published device repositories with the `unixnu` GitHub topic.

## License

All contributions are licensed under **BSD-2-Clause-Patent**.
