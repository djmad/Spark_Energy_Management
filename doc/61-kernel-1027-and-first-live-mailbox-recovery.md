# 61 — Kernel 7.0.0-1027 check and first live EC mailbox recovery

9 December 2026, boot `aa9519d2-561b-490c-a953-9228b6c5fd7f` (up 10:51 CET),
energy_control run `7f695273166140f881231e7037be0f81`. Read-only check by an
agent; no claim, no hardware writes.

## Kernel 7.0.0-1027-nvidia compatibility

Installed kernels: `7.0.0-1025-nvidia` and `7.0.0-1027-nvidia` (older ones were
purged as the operator decided on 28 November).

| Check | Result |
| --- | --- |
| DKMS | `dgx-spark-fan-control/0.1.4` installed for 1025 and 1027 |
| Module | vermagic `7.0.0-1027-nvidia`, signer `djmads-spark Secure Boot Module Signature key`, Secure Boot on |
| Build identity | srcversion `1A1C86AF4E4F1BCCCA9EB4C` on disk and loaded (same as 1024/1025) |
| Probe | `arm-ffa-18` packet service, pinned RPM 1260..9000 / 1890..13500, cooling device registered |
| FF-A binding | `arm-ffa-17` → built-in `nvidia-ffa-ec` (`CONFIG_NVIDIA_FFA_EC=y`, no `initstate`) — unchanged |
| energy_control | active since 10:51:09, `NRestarts=0`, entry ceiling 1700 MHz written, `status.json` fresh |
| Fan floor | status floor 9 = cooling device `cur_state` 9 |
| Legacy units | `spark-cpu-thermal-guard`, `dgx-fan-max` masked |

Notes:
- The probe baseline read `fan1=0 fan2=0 RPM` (2700/4050 on 1025). Telemetry
  was valid afterwards (9000/10530 rpm at 11:14), so this looks like the EC
  reporting before the fans spun up at early boot. Watch it on the next boots.
- The usual `sysrq: Show backtrace of all active CPUs` at 10:51:11 is the
  `nvidia-bug-report` telemetry run, not a crash.

## First live stale-pending recovery (closes the open item in doc/60)

Under GPU load (cap 2400 MHz, policy RUN):

- 11:03:40 `operation=0x7 preflight failed: -16; original request not
  submitted` — mailbox busy at preflight; the request was not sent (fail-safe).
  The floor step 4 → 3 succeeded on the next attempt at 11:04:33.
- 11:05:30 telemetry read `op=0x7` (tx 1581) stuck: 100 polls, mailbox state
  `0x2`, `result=-110`. Incident 1 opened (`confirmed_state=3`,
  `attempted_floor=0x1194`, cached rpm 4500/4455).
- `recovery peer arm-ffa-17 driver=nvidia-ffa-ec` — the 0.1.4 peer rule
  accepted the built-in driver.
- `incident=1 end ret=0 elapsed_us=107795`, then
  `recovered idle-mailbox pending: floor=0x1194 state=3 count=1`.
- Floor commands continued at 11:05:33 (state 2) and afterwards up to 12 and
  back down; energy_control did not restart (contrast: about 3,900 restarts on
  2 November with 0.1.3).

All driver callers in the incident (pids 3612, 8856, 9305) belong to
`energy_control.service`, so the single-hardware-talker rule held.

## State at end of check

energy_control active, policy RUN, GPU cap 2400 MHz, fan floor 9, no agent
claim held. Nothing was changed.
