# 62 — Kernel 7.0.0-1028 and NVIDIA 580.196.07 check

27 December 2026. Read-only check by an agent after `apt-get dist-upgrade`
(20:05) installed `7.0.0-1028-nvidia` and the NVIDIA driver changed to
580.196.07 open. No claim, no hardware writes.

## Before the reboot (running 7.0.0-1027)

DKMS had built `dgx-spark-fan-control/0.1.4` for 1028 (20:06). The new module
had vermagic `7.0.0-1028-nvidia`, signer `djmads-spark Secure Boot Module
Signature key` (enrolled in MOK, Secure Boot on) and srcversion
`1A1C86AF4E4F1BCCCA9EB4C`, equal to the loaded 1027 build. `depmod` reported
no unresolved symbols. `CONFIG_NVIDIA_FFA_EC=y` was unchanged. GRUB entry 0
booted 1028, its initrd existed, and `modules-load.d` loads the module.

## After the reboots (running 7.0.0-1028)

Checked on two boots: `1d3fe511-0219-492b-8b48-47f5cc9a578a` (run
`f4e1b0cfb7ff43078d1d3651c8d86ecd`) and, after the NVIDIA driver change,
`41164a27-c833-4042-be15-c015dcb2405d` (run
`e904b46a91294799a58f10a7983fc4a5`).

| Check | Result |
| --- | --- |
| NVIDIA driver | 580.196.07 open, built for 1028, signed by Canonical, no NVRM errors |
| DKMS | 0.1.4 installed for 1027 and 1028 |
| Module | loaded 0.1.4, srcversion `1A1C86AF4E4F1BCCCA9EB4C` on disk and loaded, taint `O` only |
| Probe | `arm-ffa-18` packet service, pinned RPM 1260..9000 / 1890..13500, baseline 2700/4050 RPM, cooling device registered |
| Mailbox | no `preflight failed`, `packet poll timed out` or recovery on either boot |
| FF-A binding | `arm-ffa-17` → built-in `nvidia-ffa-ec` (no `initstate`) — unchanged |
| energy_control | `NRestarts=0`; new driver epoch seen, entry ceiling 1700 MHz written for the boot ID; `status.json` fresh |
| Fan floor | 12 at start, then one step per minute; status floor equals cooling device `cur_state` |
| Legacy units | `spark-cpu-thermal-guard`, `dgx-fan-max` masked |

The probe baseline read 2700/4050 RPM on both boots, so the `fan1=0 fan2=0`
seen on 1027 (doc/61) did not recur.

One `nvidia-smi` query was run by the agent during the first check, against
the single-hardware-talker rule (read only, nothing written). Later checks
used `/proc/driver/nvidia/version`, `modinfo` and `status.json`.

## Package cleanup

The operator removed kernel 1025 (`apt-get autoremove` 20:21, then purges).
Kernel 1027 stays installed as the GRUB fallback: the operator replaced the
decision of 28 November (only the running kernel) with "we also keep
previous.. for safty reasons", so the running and the previous kernel are kept
and only older ones are purged. Left for the operator:
`nvidia-firmware-580-580.95.05` (firmware of an older driver, no reverse
dependencies) and the config-only `nvidia-kernel-defaults`.

## State at end of check

21:04: energy_control active, policy COOLDOWN, GPU cap 1700 MHz, fan floor 10
(stepping down), no agent claim held. Nothing was changed.
