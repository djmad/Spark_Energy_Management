# Changelog

## 0.1.4 — 2026-11-03

- Stale-pending recovery accepts the OEM eSPI service when it is bound to the
  built-in `nvidia-ffa-ec` driver (exact name, no owning module). Ubuntu-nvidia
  `7.0.0-1022` and later bind it there (commit `9c0c984e122c`), which made 0.1.3
  refuse every recovery with `end stage=oem-service ret=-16` on
  `7.0.0-1024-nvidia`. Any other driver is still refused; device lock, pinned
  transport validation, physical cross-checks, cooldown and fence are unchanged.
- OEM command-12 recovery reads retry `-EBUSY`/`-EAGAIN` up to 3 times at 50 ms;
  timeouts and other errors are not retried.
- Logging: `recovery peer <device> driver=<name>` at each admitted recovery; the
  `stage=oem-service` refusal now carries `reason=`.
- Tests: owner rule, busy retry/exhaustion, no timeout retry, refusal reason,
  `MODULE_VERSION` equals `dkms.conf`.
- `7.0.0-1024-nvidia` supported from this version; live recovery validation
  pending. Design: `docs/design/0.1.4-recovery-peer-bound-to-nvidia-ffa-ec.md`.

## 0.1.3-lenovo.1 — 2026-09-25

- Added strict support for Lenovo ThinkStation PGX product `30KL0005GF`.
- Validated Linux kernel `7.0.0-1019-nvidia` with Secure Boot enabled.
- Validated Lenovo EC 3.5.8 (`0x03000508`), UEFI 2.0.14, and USB PD 0.5.22.
- Confirmed 9000/13,500 RPM at cooling state 12 and verified state-0 rollback.
- Added a fixed maximum-at-boot systemd service with automatic stop rollback.
- Added Kernel 7.x installation and firmware-compatibility documentation.
- Added an English preservation of Z841973620's original EC research.
- Added detailed upstream authorship and provenance credits.

## Upstream base

The implementation begins from `dgx-spark-fan-control` 0.1.3 at commit
`deb2ea155f6698b769ff4977dea2119e3b32f460`. See [CREDITS.md](CREDITS.md).
