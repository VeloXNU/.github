# Security & Hardware Safety Policy

## Reporting Vulnerabilities

Do not open public GitHub issues for trust-cache, code-signing, or boot-chain security vulnerabilities. Contact the VeloXNU maintainers privately via GitHub Security Advisories on the affected repository.

## Hardware Safety Baseline

- Automated testing (`VeloBench` and `VeloKit`) enforces a `fastboot boot`-only whitelist and forbids `flash` / `erase` / `set_active` commands.
- Guard Watchdog (`WDT_BARK_MS=30000`, `WDT_BITE_MS=45000`) ensures unattended boot hangs recover safely even on sealed-battery tablets/phones.
- Firehose (`05c6:9008`) loader uploads are strictly prohibited by policy.
