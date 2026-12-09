# EC fan-mailbox outage on kernel 1024, fan module 0.1.4, fan floor 7

3 November 2026. Root agent session `0f15376f-929e-43ba-a59d-218d19927bb9`.
Boot `f001e9d5-812c-46e5-a719-425ff09cf5da`, kernel `7.0.0-1024-nvidia`.

## Incident (2–3 November)

- 2 Nov 12:12:35 CET a routine fan-speed read hit the known EC firmware
  "stale pending" state. The fan module's self-recovery needs the OEM FF-A
  service `arm-ffa-17`. Since Ubuntu-nvidia `7.0.0-1022` (commit
  `9c0c984e122c`, LP#2167300) the built-in `nvidia-ffa-ec` binds it, so module
  0.1.3 refused every recovery (`stage=oem-service ret=-16`).
- energy_control: guard "fan unhealthy" → fan owner "readback unavailable" →
  service exit → systemd restart, about 3,900 times over 28 h. Fans stayed at
  state 10, firmware control intact, temperatures uncritical.
- Forensics: `TradingAgents/docs/ops/EC_FAN_MAILBOX_INCIDENT_20261102.md`;
  kernel diff: `Thinkstation_PGX_fan_control/research/kernel-1024-nvidia-ffa-ec.md`.
- A warm reboot cleared the mailbox; it hung again after 72 min on 1024.

## Fix: fan module 0.1.4

- Recovery accepts `arm-ffa-17` when unbound or bound to the exact built-in
  `nvidia-ffa-ec`; BUSY retry 3 × 50 ms. Commit `0bf998f` in
  `Thinkstation_PGX_fan_control` (first commit of that checkout, local only).
- During deployment a mangled shell line overwrote `kernel/dgx_ec_fan_control.c`
  with the Makefile. The source was rebuilt from the reviewer's diff and the
  implementation agent's edit script; both agreed, and the compiled
  `srcversion 1A1C86AF4E4F1BCCCA9EB4C` equals the reviewed build.
- DKMS 0.1.4 for `7.0.0-1024-nvidia`, MOK-signed; 0.1.3 kept for 1019.
  Reboot 17:43 CET: 0.1.4 loaded, energy_control 0 restarts, mailbox answering.
- **Open:** live proof of recovery on 1024 (journal `recovery peer arm-ffa-17
  driver=nvidia-ffa-ec`, then `recovered idle-mailbox pending`).
  **Closed 9 December 2026** on `7.0.0-1027-nvidia`: first live recovery in
  108 ms, no energy_control restart — see
  [61](61-kernel-1027-and-first-live-mailbox-recovery.md).

## Clock sync

htpdate 1.3.7 hangs with several HTTPS hosts in one call, so every attempt hit
the 60 s timeout. `/usr/local/sbin/htpdate-sync` now queries one host at a time
(20 s each, first success wins); backup `htpdate-sync.bak-20261103`. First run
stepped +57.75 s. The machine has no battery RTC (`fake-hwclock`), so a hard
reset plus a failed sync caused the 42 min offset seen earlier that day.

## Fan floor 7

- Live override tests: 12 (9,000/13,500 rpm), 8, 7 (8,460/8,370 rpm at idle,
  GPU 34 °C, CPU ≈ 36 °C). Floor steps down one state per ≈ 60 s.
- Override removed; energy_control restarted once (18:02:18) to load the newly
  provisioned operator password — the broker reads it only at start.
- Operator committed `fan_min_state` 10 → 7 through the dashboard (audit
  outcome `verified`). After a start the floor holds until 300 s idle
  (`fan_idle_delay_s`), then steps down to 7.

## State at release

energy_control active, committed config (no override), GPU entry 1700 MHz,
production max 2400 MHz, fan floor 7 at idle (`twin` policy), vLLM and research
stopped by the operator. Agent claim released.
