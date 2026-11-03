# Kernel 7.0.0-1024: `nvidia-ffa-ec` now binds the OEM eSPI service

Research date: 2026-11-03 17:07–17:15 CET (`date`). Read-only investigation; no system
changes. Scope: why `dgx_ec_fan_control` 0.1.3 stale-pending recovery is refused on
`7.0.0-1024-nvidia`, plus (scope addition) the energy_control fan-floor contract,
firmware state and the live write path.

## LIVE WARNING (observed during this research)

At **2026-11-03 17:12:18 CET** the current boot (`4a067cff…`, 7.0.0-1024) entered a new
stale-pending incident: `packet poll timed out: tx=4360 op=0x7 phase=completion`,
`incident=1 … end stage=oem-service ret=-16`, followed by continuous
`preflight failed: -110` (69 lines 17:12–17:14). `cur_state` and `fan1_input` now return
`Connection timed out`. energy_control logged `fan owner: fault: FanUnavailable:
fan-floor readback unavailable`, `safe state … 'fan': None`, `too many aborts … exiting
for systemd`; `NRestarts=5` at 17:14:15. The last confirmed floor before the incident was
state 10 (0x2bf2 = 11250 RPM; fans read 9000 / 11205 RPM at 17:11). This is the same
failure mode as the 2026-11-02 incident and will not self-recover on 1024 with 0.1.3.

## Summary

- `/boot/config-7.0.0-1019-nvidia` and `-1024` are identical for every FFA line
  (`CONFIG_ARM_FFA_TRANSPORT=y`, `CONFIG_ARM_FFA_SMCCC=y`, `CONFIG_TCG_ARM_CRB_FFA=y`,
  `CONFIG_NVIDIA_FFA_EC=y`). The driver was built-in in **both** kernels.
- The decisive change is commit **9c0c984e122c** "nvidia-ffa-ec: add OEM and standard FFA
  service UUIDs" (LP: #2167300, first shipped in Ubuntu-nvidia 7.0.0-1022.23, so present
  in 1024.25). It adds `884a63a0-3285-4120-83aa-eec008a0a546` (our OEM eSPI service,
  `arm-ffa-17`) and `a3e7f7cf-…` (`arm-ffa-5`) plus five other OEM UUIDs and the ACPI
  Physical Presence UUID to the driver's `ffa_device_id` table. The FF-A bus therefore
  binds `arm-ffa-17` to `nvidia-ffa-ec`, and our `dgx_ec_recovery_peer_get()` returns
  `-EBUSY` because `dev->driver` is set.
- What `nvidia-ffa-ec` does with `884a63a0`: **nothing on its own initiative** except an
  optional notification setup at probe (only if the ACPI `_DSD` notification map names
  that UUID). Its role is a generic relay: the ACPI FFH operation-region handler
  (`\_SB.FFA0.FFAC`) looks up the bound service by the UUID that AML puts in the packet and
  forwards it with `FFA_MSG_SEND_DIRECT_REQ2`. Under 1019 an AML request for `884a63a0`
  returned `-EINVAL`/status 1 ("not in list"); under 1024 it reaches the SP. The commit
  message says these OEM UUIDs carry "vendor management, EC RAM access, WMI BIOS
  attributes, SMBIOS extensions, and other custom services" that GB10 ACPI tables call.
- The driver exports **no symbols** (no `__ksymtab` entries, all functions static), has no
  sysfs/hwmon/chardev, does **not** take the FF-A device lock around its sends, and sets
  `suppress_bind_attrs = true` (commit c3812fffca24), so there is no `unbind` file. FF-A
  bus devices have no `driver_override`.
- Firmware did not change on 2026-11-02 (EC 3.5.8, UEFI 2.0.14, PD 0.5.22; last fwupd
  updates 2026-09-21/22). The 2026-11-02 apt run upgraded only kernel 1019→1024 plus the
  matching `nvidia-580-open` kernel module packages.
- No second writer of the fan floor was found: no thermal zone binds the
  `dgx_ec_fan_floor` cooling device, `stats/total_trans` = 3 equals the 3 kernel
  `cooling state=` lines, and they match energy_control's 60-s release cadence and its
  `fan.target`.
- **Recommendation: option (a)** — allow-list the built-in `nvidia-ffa-ec` as the OEM peer
  owner (strict identity check), keep `device_trylock`, and add bounded `-EBUSY` handling
  for OEM reads. Confidence: high that this restores recovery on 1024; medium on the
  residual risk from concurrent AML traffic to the OEM service (unmeasured, see open
  questions). Until a fixed module is deployed, booting 1019 (option e) is the proven
  interim.

## Local evidence

| Item | Finding |
| --- | --- |
| Kconfig (headers) | 1019: `tristate`, `depends on ARM_FFA_TRANSPORT`; 1024: `bool`, `depends on ARM_FFA_TRANSPORT=y`, "Say Y". Both `depends on ACPI && ACPI_FFH`. Change from commit 55b8b76cb02b. Effective config identical (`=y`). |
| `include/linux/arm_ffa.h` | Only change: `ffa_device_register(…, struct device *parent)` and a mem-region offset fix; no API affecting our module. |
| `modules.builtin.modinfo` | 1019: `nvidia_ffa_ec.alias=acpi*:MSFT000C:*`; 1024 adds `acpi*:ARML0002:*`. No `arm_ffa:` aliases (built-in UUID tables are not exported as aliases). |
| ACPI | Only `MSFT000C:00` (`\_SB_.FFA0`) exists, bound to platform driver `nvidia-ffa`; no `ARML0002`. So this machine uses the legacy (MSFT000C, FFH offset 4) path; the ARML0002 code is inactive here. |
| `/proc/kallsyms` (1024) | `nvidia_ffa_ec_service_driver`, `nvidia_ffa_ec_service_ids`, `nvidia_ffa_control_service_driver/_ids`, `nvidia_ffa_lock`, `nvidia_ffa_notif_id_map`, `ffa_ec_legacy_spec`, probe/remove/notif functions, `nvidia_ffa_notification_setup_{msft000c,arml0002}`, `__initcall__kmod_nvidia_ffa_ec__…_nvidia_ffa_init3` (arch_initcall). All lower-case `t/d/b`: **no exported API**. |
| `/sys/bus/arm_ffa/drivers` | `nvidia-ffa-ec`: arm-ffa-5,7,8,9,10,11,12,13,16,17; `nvidia-ffa-control`: arm-ffa-6 (b510b3a3 notify service); no `bind`/`unbind` files for either. `dgx-ec-fan-control`: arm-ffa-18. |
| `arm-ffa-17` | `uuid 884a63a0-…`, `partition_id 0x8003`, attributes `driver modalias partition_id power subsystem uevent uuid` — **no `driver_override`**. |
| Unbound 0x8003 services | arm-ffa-14 (0bd66c7c-…), arm-ffa-15 (6c44c879-…), arm-ffa-18 (ours, 78b04d80-… is not in NVIDIA's table). |
| dmesg | `nvidia-ffa-ec` probes silently; no `Failed to send FFA messages`, no ACPI method aborts in 1019 (`475cec08…`) or 1024 boots. |
| Changelog | `/usr/share/doc/linux-modules-7.0.0-1024-nvidia/changelog.Debian.gz`, section 7.0.0-1022.23: "firmware: nvidia-ffa-ec: support FF-A EC services v1.3 and early ACPI consumers (LP: #2167300)" with the 10 SAUCE commits listed below. |

Per-boot fan-driver counters (journal):

| Boot | Kernel | `recovered idle-mailbox` | `end stage=oem-service` | `preflight -110` | `preflight -16` |
| --- | --- | --- | --- | --- | --- |
| `475cec08…` (11-01 → 11-02 11:07) | 1019 | 10 | 0 | 0 | 55 |
| `0e2a92d6…` (11-02 11:07 → 11-03 16:39) | 1024 | 0 | 3,287 | 57,963 | 357 |
| `4a067cff…` (current, since 11-03 16:00) | 1024 | 0 | 3 (from 17:12:18) | 54+ | 0 |

## Upstream source and diff

Repository: `https://git.launchpad.net/~canonical-kernel/ubuntu/+source/linux-nvidia/+git/resolute`
(noble's `linux-nvidia-7.0` is a backport of resolute `linux-nvidia`).

Files fetched (scratchpad, read only):
`…/plain/drivers/platform/arm64/nvidia-ffa-ec.c?h=Ubuntu-nvidia-7.0.0-1019.19` (829 lines) and
`?h=Ubuntu-nvidia-7.0.0-1024.25` (1186 lines); local copies were kept
in a temporary research directory (not preserved)
(`ffa-ec-1019.19.c`, `ffa-ec-1024.25.c`, `ffa-ec-1019-1024.diff`, `p-<sha>.patch`).

Commits touching the driver in 1024.25 that are absent in 1019.19 (`log/?qt=grep&q=nvidia-ffa-ec`;
author Abhishek Sahu, NVIDIA; BugLink LP #2167300):

| Commit | Subject | Relevance |
| --- | --- | --- |
| ee613295931b | add ARML0002 / DEN0077A v1.3 ALP5 support | New HID/FFH offset 2 path; inactive here (MSFT000C only). |
| 55b8b76cb02b | ACPI / firmware / platform: probe ARM FF-A early before consumer enumeration | Kconfig bool, FF-A bus at arch_initcall, early ACPI scan of FF-A bridge; driver now `arch_initcall`. |
| 91227663094b | map AML cookies to physical FFA notification IDs | Notification plumbing. |
| 02a9a6800825 | remove ACPI rescan workaround | — |
| 4a155672c187 | inline UUIDs in ffa_device_id tables | Refactor. |
| **9c0c984e122c** | **add OEM and standard FFA service UUIDs** | **Adds 884a63a0 → binds arm-ffa-17.** |
| 0290259bad44 | retry FFA send on transient failures | FFH relay retries `-EBUSY` for `NVIDIA_FFA_SEND_TIMEOUT_MS` (10 ms) with 0.5–1 ms backoff; "observed on GB10 … SP-originated notification arrives while … back-to-back AML FFH write". |
| c3812fffca24 | suppress driver bind/unbind | `suppress_bind_attrs = true` on all three drivers; explicitly to stop admin unbind. |

Key commit text (9c0c984e122c): "ACPI tables collected from GB10 platforms issue FFA requests
through the FFAC channel for service UUIDs not yet listed … Without a matching entry the FFA bus
framework does not create a per-service device … so the FFH handler cannot route the AML packet …
and the AML method aborts. … seven OEM-specific service UUIDs … cover platform-defined services
such as vendor management, EC RAM access, WMI BIOS attributes, SMBIOS extensions".

UUID table, 1019 → 1024: 1019 had management 330c1273, power 7157addf, battery 25cb5207, thermal
31f56da7, fan 7697530c, ucsi 65467f50, input e3168a99, time/alarm 23ea63ed. 1024 adds Physical
Presence 3dddfaa6 and OEM a3e7f7cf, **884a63a0**, 378daedc, 3592e053, 8a61cc5c, de5dca60, 73cc07ac.
Matching is by explicit UUID, not by partition or properties. `78b04d80` (our packet service) is
not listed in either version.

## What the 1024 driver does with the OEM service

1. `nvidia_ffa_ec_service_probe()` allocates a per-service object, adds it to the global list under
   `nvidia_ffa_lock`, then `nvidia_ffa_create_notifications()`: parses `\_SB.FFA0._DSD`; only if the
   map contains this UUID does it send NOTIFY_SETUP through the control service and
   `notify_request()`. Probe succeeded for arm-ffa-17 (no error lines).
2. `nvidia_ffh_handler()` → `nvidia_ffh_handler_msft000c()` → `nvidia_ffh_do_ffa_send()`: for any
   AML `FFAC` access whose packet UUID equals 884a63a0, it takes a device reference (no device lock,
   no per-service send mutex) and calls `ops->msg_ops->sync_send_receive2()` directly, retrying on
   `-EBUSY`. This is the only data path; there is no polling, telemetry, hwmon or periodic access.
3. No EXPORT_SYMBOL, sysfs, class or chardev. `nvidia_ffa_lock` is static and only guards the list.

Consequence: the device lock our module takes does not serialise against `nvidia-ffa-ec` sends
(it only excludes bind/unbind/remove). Whether AML actually sends to 884a63a0 at runtime cannot be
determined without the DSDT/SSDT (`/sys/firmware/acpi/tables/*` is root-only, mode 0400). No ACPI
method-abort lines in the 1019 boot suggest no AML path hit 884a63a0 there (it would have failed).

## Scope addition 1: energy_control fan contract vs. 1024

Contract (`Spark_Energy_Management/energy_control/fan.py`, README, `doc/01-findings.md`):
exactly one cooling device of type `dgx_ec_fan_floor`, `max_state` 12, state 0 = automatic (no
floor, fans not off), states 1–12 additive common RPM floors; writes only `cur_state`, read back
before/after and require equality; retries `EBUSY/EAGAIN/EINTR/EIO/ETIMEDOUT/EREMOTEIO` with
0.05/0.1/0.2 s; energy_control is the single hardware talker; never touches PWM, maximum speed or
raw EC registers.

| Contract element | 1024 status |
| --- | --- |
| Cooling device registration/type/max | Unchanged: `cooling_device26 dgx_ec_fan_floor`, max 12, registered "in automatic state" at 16:00:01. |
| hwmon | `hwmon12 dgx_ec_fan` with `fan1_input`, `fan2_input` (our driver). No other fan hwmon. |
| Other writer of the floor | None found: thermal zones 0–6 (`acpitz`, step_wise) have 0 `cdev*` bindings; `total_trans`=3 = 3 kernel `cooling state=` lines (16:00:16 → 12, 16:01:18 → 11, 16:02:18 → 10), matching `fan_release_step_s`=60 and status API `fan.target`=10. |
| `nvidia-ffa-ec` and the floor | It does not touch the packet service 78b04d80 (not in its table; an AML packet for it returns `-ENODEV`). It does bind the generic `fan` service 7697530c (arm-ffa-11) — **already in 1019** — so any AML fan control via that service is not new. |
| New in 1024 | AML can now reach 884a63a0 (OEM eSPI / probable "EC RAM access") and a3e7f7cf. If firmware AML used those to change EC fan state it would be a hidden writer, but no evidence of runtime AML traffic exists (no logs, no floor changes outside energy_control). |
| What does break the contract | Our recovery refusal: once the EC mailbox sticks pending, every `cur_state`/`fan*_input` read times out (`ETIMEDOUT`), energy_control retries 0.35 s, faults `FanUnavailable`, enters safe state and exits for systemd (observed 17:14). |

## Scope addition 2: firmware

- DMI: BIOS `S0QKT0EA`, date `07/13/2026`, bios_release 1.14, ec_firmware_release 3.5.
- `fwupdmgr get-devices` (no root needed): Embedded Controller **3.5.8**, UEFI Device Firmware
  **2.0.14**, UEFI Device Firmware (USB PD) **0.5.22**, TPM 7.2.4.1, dbx 20230501.
- `fwupdmgr get-history`: EC 3.5.8 at 2026-09-21 12:50 CEST, UEFI 2.0.14 at 2026-09-21, PD 0.5.22 at
  2026-09-22 08:56 CEST. Nothing on 2026-11-02.
- `/var/log/apt/history.log` 2026-11-02: 10:43 `apt-get upgrade` (tailscale, chatgpt, libbrotli1);
  10:48 `apt-get dist-upgrade` (linux-*-7.0.0-1024-nvidia, `linux-modules-nvidia-580-open-…-1024`,
  nvidia-fs, tools, hwe meta packages); 11:07 autoremove of 6.17.0-1032 leftovers. No fwupd,
  firmware, BIOS or EC packages.
- Matches `docs/SUPPORTED_FIRMWARE.md` and `docs/LENOVO_VALIDATION_20260925.md` (EC 3.5.8 /
  UEFI 2.0.14 / PD 0.5.22). The fan driver does not log the EC version at probe; its probe lines are
  identical in the 1019 and 1024 boots (partition 0x8003, properties 0x109, FF-A 1.2, RPM caps
  1260..9000 / 1890..13500, baseline 2700/4050). Only the kernel changed.

## Scope addition 3: write path in the current boot

16:00:01–17:12:17: three writes (states 12, 11, 10), readback consistent (`cur_state` 10, fans
9000/11205 RPM at 17:11, floor 0x2bf2 = 11250). Incident totals at 17:12:18: `floor_reads=373
floor_writes=3 telemetry=1803 recoveries=0`; the stuck transaction was an `op=0x7` telemetry read
(pid 3695), not a write. From 17:12:18 the write path is blocked (see Live warning).

## Adaptation options

### (a) Allow-list the built-in `nvidia-ffa-ec` as OEM peer owner — recommended
- Change `dgx_ec_recovery_peer_get()`: keep `bus_find_device` + `device_trylock` +
  `device_is_registered`; accept `dev->driver == NULL` **or** a driver whose `name` is
  `"nvidia-ffa-ec"` and whose `owner` is `NULL` (built-in; `ffa_driver_register(…, THIS_MODULE, …)`
  from built-in code passes NULL, so a loadable impostor cannot satisfy it). Optionally also require
  `IS_BUILTIN(CONFIG_NVIDIA_FFA_EC)` at build time. Reject any other driver.
- Holding the device lock while the NVIDIA driver is bound is safe: it only blocks remove/unbind,
  which are suppressed anyway.
- Add bounded `-EBUSY` retry (e.g. ≤ 50 ms, 0.5–1 ms backoff, mirroring 0290259bad44) on OEM
  command-12 reads, then fail closed; treat any other error as refusal (unchanged).
- Keep the existing reply-guard (status/response re-read and `memcmp`), which already detects a
  shared response overwritten by another requester.
- Evidence: driver sends only on behalf of AML, no lock, no state on the device; FF-A direct
  messages are synchronous per call, so responses cannot cross at the FF-A layer.
- Risk: AML-originated OEM eSPI traffic could interleave with our 3–4 recovery reads (EC-side
  sharing). Read-only reads plus the existing guards make the failure mode "refuse", not "wrong
  floor". Effort: small (≈ 20 lines + version bump 0.1.4 + re-run the 60-incident validation).

### (b) Use an `nvidia-ffa-ec` API — not possible
No exported symbols, no in-kernel interface (`__ksymtab` empty for the driver). Rejected.

### (c) Use mailbox state exposed by 1024 — not available
No sysfs/hwmon/debugfs from the driver. The only route to EC RAM through it is AML `FFAC`, which
the kernel does not let a module or user space invoke for arbitrary addresses. A recovery path
without the OEM service would need a different firmware primitive on 78b04d80 (none documented in
`docs/protocol.md`). Rejected for now.

### (d) Keep `nvidia-ffa-ec` off `arm-ffa-17` — not feasible without collateral damage
- No `driver_override` on the FF-A bus; `suppress_bind_attrs` removes `unbind`; built-in, so no
  `modprobe` blacklist.
- `initcall_blacklist=nvidia_ffa_init` would work technically (built-in arch_initcall) but disables
  the whole ACPI FFH relay and all EC services (battery, power, thermal, fan, UCSI, input,
  time/alarm), which 1019 had working — a regression beyond 1019. Rejected.
- Unbinding the FF-A core (`/sys/bus/platform/drivers/arm-ffa/unbind`) tears down all FF-A devices
  including ours and the TPM. Rejected.

### (e) Stay on (boot) 1019
Proven: 10/10 recoveries in boot `475cec08…`, 60/60 per incident report. Cost: misses 1020–1024
fixes including arm_ffa CVE fixes (e.g. CVE-2026-68400/68401). Suitable as interim only (GRUB
default/one-shot selection is a system change for the operator).

## Recommendation

Implement (a) as 0.1.4, validate on 1024 (reproduce or wait for incidents; require the same
recovery success as on 1019 and zero `reply-guard` false accepts), meanwhile run 1019 if the stuck
pending recurs before 0.1.4 is ready. Also add an energy_control-side note that `FanUnavailable`
during an EC mailbox incident is a kernel-module issue and the last written floor remains in the EC.

## Open questions

1. Does the DSDT/SSDT send AML packets to 884a63a0 at runtime (which methods, how often)? Needs
   root: `acpidump` + `iasl -d`, search for `884a63a0` mixed-endian bytes
   `a0 63 4a 88 85 32 20 41 83 aa ee c0 08 a0 a5 46`.
2. Does the `_DSD` notification map include 884a63a0 (i.e. did probe register notifications)?
3. Why does the stale pending occur more often on 1024 (57,963 −110 in one boot vs 55 −16 in the
   1019 boot)? Possibly the early FF-A probe / new OEM-service AML traffic changes EC mailbox timing;
   unproven.
4. Can the EC SP itself report BUSY to our OEM reads when AML traffic is in flight? NVIDIA's own retry window is only 10 ms; measure on 1024.
