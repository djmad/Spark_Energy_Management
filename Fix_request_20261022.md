# Fix request 2026-10-22 — lower `energy_control`'s available-memory abort floor from 12 GiB to 4 GiB; protect its unit from OOM

**From:** TradingAgents session (operator djmad), 2026-10-22
**To:** owner of `Spark_Energy_Management` / `energy_control.service`
**Status:** items 1–3 applied in the source tree on 2026-10-24 by the requester
(working copy, uncommitted: `energy_control/safety.py`, `deploy/energy_control.service`,
`tests/test_deploy_unit.py`, `doc/41-handoff-runbook.md`). Full suite: same failure set as
`HEAD` `ee99498` before the change (10 failures / 45 errors pre-existing, none memory-related).
`/opt/spark-energy` and the running service are untouched; deployment below is the operator's
step. Line numbers refer to `energy_control/safety.py` at `HEAD` (`ee99498`), identical to
the installed copy (`/opt/spark-energy`, installed 2026-10-07T20:27:46).

## Operator mandate (2026-10-22)

"The power manager service that controls CPU and GPU clocks and the fans must
always run — no threshold here. The LLM comes after it." The service must
therefore keep regulating regardless of how much memory the LLM and research
leave free.

## Impact (2026-10-22, journal of `energy_control.service`)

- 889 guard aborts `independent safety abort: insufficient available memory (owned=0)`
  and 29 systemd restarts (restart counter 45) between 09:25 and 21:34 CEST,
  concentrated 17:00–21:00 (about 270 aborts per hour) after the vLLM model
  came back at 17:45.
- Each abort puts the service into safe state (`{'guard': 2, 'gpu': 0, 'cpu': 0, 'fan': 0}`)
  and waits "for all sensors 5 C below their abort limits for 10 s"; the next
  start fails again while `MemAvailable` is below 12 GiB. No clock or fan
  regulation happens while this loops.
- Cause of the low memory: the vLLM recipe in production since 2026-10-20
  (Nemotron 3.5 Super 120B NVFP4, `gpu_memory_utilization` 0.72) reserves
  ~88 GiB of the 121.6 GiB unified memory plus 4–8 GiB CPU-side, and the
  12-worker research campaign peaks at ~15 GiB. `MemAvailable` sits at
  4–15 GiB all day, so the 12 GiB floor is crossed every few minutes. The
  TradingAgents side is reducing the research swing (its own design,
  `TradingAgents/docs/ops/MEMORY_PRIORITY_DESIGN_20261022.md`), but a
  production floor of 12 GiB cannot be met with this LLM configuration.

## Root cause

`energy_control/safety.py`:

- line 21: `MIN_AVAILABLE_MEMORY_BYTES = 12 * 1024**3`
- lines 234–236 in `CommissioningGuard` (production decision path):

  ```python
  if (type(snapshot.available_memory_bytes) is not int
          or snapshot.available_memory_bytes < MIN_AVAILABLE_MEMORY_BYTES):
      reasons.append("insufficient available memory")
  ```

  The reason latches (`self._latched_reasons`) and aborts the run.

`doc/02-design.md:89` and `doc/17-hardware-qualification-protocol.md:37`
describe the memory floor as a commissioning / hardware-qualification
condition ("at least 12 GiB available before admission"), not as a thermal or
actuator safety limit. In production it only takes the regulator offline at
the moment the machine is busiest.

## Requested change

1. `energy_control/safety.py` line 21: `MIN_AVAILABLE_MEMORY_BYTES = 4 * 1024**3`
   (operator decision 2026-10-22 21:5x CEST: "4 GB ist ok" — not removed).
   4 GiB sits above the TradingAgents RAM guard's 2 GiB whole-vLLM kill floor
   and below the research shed band (6 GiB), so the regulator stays up while
   the other guards act. If the 12 GiB value is still wanted for hardware
   qualification, keep it behind a commissioning flag; the production
   service must use 4 GiB. Tests reference the constant symbolically
   (`tests/test_safety.py:34,73`, `tests/test_temperature_slope.py:21`) and
   need no change.
2. `deploy/energy_control.service` (systemd unit): add
   `OOMScoreAdjust=-1000`, `MemoryMin=512M`, `Restart=always`, `RestartSec=2`
   so the kernel OOM killer never picks the regulator and a crash restarts it
   immediately. The service's own working set is small (about 100 MiB RSS).
3. Document in `doc/41-handoff-runbook.md` that memory is not a production
   abort condition; memory protection for the LLM and research is handled on
   the TradingAgents/Spark Dashboard side (research cgroup budget, vLLM
   `OomScoreAdj`, RAM guard).

## Deployment (operator, password required)

```sh
cd /home/djmad/Documents/Spark_Energy_Management
python3 -m unittest discover -s tests
sudo bash scripts/install-energy-control.sh
sudo systemctl daemon-reload && sudo systemctl restart energy_control
journalctl -u energy_control -f    # expect no "insufficient available memory" aborts
```

Rollback: `sudo bash scripts/uninstall-energy-control.sh --rollback` (newest
`/opt/spark-energy.prev-*`).
