# Troubleshooting

Start with read-only observations:

```sh
uname -r
modinfo dgx_ec_fan_control
dgx-fan-control status
systemctl status dgx-fan-control.service
sudo journalctl -k -b | grep -E 'dgx|fan.floor|arm.ffa'
sudo journalctl -u dgx-fan-control.service -b -n 60
```

## Module rejected or cooling device absent

Check that the module was compiled for the running kernel (`modinfo` reports
`vermagic`), and that its signing certificate is enrolled. `Key was rejected
by service` usually requires checking signing/enrollment. `Invalid module
format` requires inspecting the kernel log and rebuilding for the exact kernel.

The module can load while its device probe rejects an unsupported transport or
capability response. Read the kernel log; do not remove validation checks.
This implementation matches the qualified Lenovo ThinkStation PGX product
`30KL0005GF` and its NVIDIA P4242 counterpart. Other GB10 boards have not been
qualified.

An older experimental driver may already own the relay. Do not load multiple
fan drivers or run a direct packet client alongside the controller. Restore
automatic control with the existing owner before replacing it.

## EIO, busy, or refused floor changes

The original research found boots where both the stock ACPI time-alarm read and
the fan packet service failed. Secure-partition status `0x05` indicated failure
of an eSPI mailbox-status read, while `0x0a` indicated mailbox busy. These are
different failures. A cold power cycle recovered the transport in the recorded
cases; an ordinary warm reboot was not a deterministic trigger or cure.

There is no demonstrated safe userland command to reinitialize that secure
transport. If an orderly automatic reset fails, retain the logs and arrange a
maintenance shutdown and cold power cycle. Do not repeatedly load competing
probes or access controller MMIO: even a normal-world read of the secure-owned
eSPI controller caused a watchdog reboot during the original investigation.

An ownership mismatch (`ESTALE` in version 0.1.1) also causes failure: the driver
will not overwrite an unknown existing floor. Avoid concurrent writers. Version
0.1.1 remembers its own attempted write and can reconcile it after transport
recovery, even when acknowledgement or readback failed. Version 0.1.0 could lose
ownership in this situation. Neither version can restore through a relay that
never completes its outstanding transaction.

## Persistent pending and service exit 69

Version 0.1.3 emits a numbered incident with recent transaction history,
submit/poll timing, mailbox/response evidence, and the recovery outcome.
See [incident logging](incident-logging.md) for fields, validity masks, and
journal collection commands. Preserve these logs before restarting or reloading.

A separate failure was observed on two systems running version 0.1.0: the stock
ACPI EC time read still worked, while successful FF-A poll calls continuously
returned packet state `2` (pending). No new fan request was being submitted.
This differs from a failed FF-A call or submission status `0x0a` (mailbox busy).
The live trigger remains unconfirmed. Further offline analysis reproduced a
firmware ordering defect that can leave the pending flag set **after the EC
has completed the request**. See the [firmware analysis](firmware-pending-analysis.md)
for that distinction, other failure paths, and the subsequent live recovery.

Versions 0.1.1 and later log preflight timeouts separately from submission failures. The
daemon retries transient transport errors after two and four seconds; after
three consecutive failures it attempts automatic restoration and exits 69.
Non-retryable errors, including an ownership mismatch, stop immediately. Both
the initiating error and any restoration failure remain in the journal. A
failed restoration means the current floor is **unverified**, not automatic.

Version **0.1.2** first attempts [bounded driver recovery](protocol.md#bounded-stale-pending-recovery-012)
when preflight or completion remains pending. A verified idle mailbox permits
one read-only resynchronization; successful recovery lets the current operation
continue without a daemon restart. The kernel logs `recovered idle-mailbox
pending` with the verified floor and count. It never repeats a timed-out setter.
Recovery attempts are limited to one per 30 seconds across all sysfs and
lifecycle callers. The daemon's retry/exit behavior above remains in effect
when recovery fails; a cooldown is not an automatic promise to retry forever.

Missing OEM service, one bound to any driver other than the built-in
`nvidia-ffa-ec` relay (0.1.4; earlier versions refuse any bound service), busy/changing mailbox status, invalid clock or
response bytes, another timeout, and inconsistent floor ownership all refuse
recovery. Retain the logs when this occurs. Do not repeatedly restart the
service to work around the cooldown or discard ownership by reloading.

### Kernel 7.0 1022 and later: recovery refused with `stage=oem-service ret=-16`

On `7.0.0-1022-nvidia` and later (observed on `7.0.0-1024-nvidia`, 2026-11-02/03)
the built-in `nvidia-ffa-ec` driver binds the OEM eSPI service `arm-ffa-17`.
Driver 0.1.3 and earlier then refuse every recovery before any EC read:

```text
incident=1 end stage=oem-service ret=-16 elapsed_us=…
preflight failed: -110
```

`cur_state` and `fan*_input` keep returning `Connection timed out`. Confirm the
binding with `readlink /sys/bus/arm_ffa/devices/arm-ffa-17/driver` (ends in
`nvidia-ffa-ec`). Version **0.1.4** accepts exactly that built-in relay as the
peer's owner and logs `recovery peer arm-ffa-17 driver=nvidia-ffa-ec` before
the usual recovery; refusals carry a `reason=` field, where `foreign-driver`
means some other driver owns the service. Install 0.1.4 and boot into it; do not
reload the module while the stale pending is active. Booting `7.0.0-1019-nvidia`
with 0.1.3 is the proven interim. See the
[0.1.4 design](design/0.1.4-recovery-peer-bound-to-nvidia-ffa-ec.md).

Systemd does not restart exit 69. Unexpected process crashes have a 30-second
restart delay and a three-start limit per five minutes. SIGTERM lets the daemon
perform its own cleanup, without a competing `ExecStop` writer.

On 2026-09-07, both machines had an **idle physical mailbox with a stale pending
flag**. A guarded, one-shot read-lower-floor retry recovered communication on
each. Their old drivers also remembered a different floor from the EC's actual
floor, so recovery required separately identifying and removing that floor,
verifying automatic control, and upgrading the driver. Neither machine rebooted.

Retain the kernel and service logs. The [operator diagnostic](../research/mailbox/README.md)
documents the version-pinned procedure and refusal conditions. It is research
tooling for the pinned older modules; 0.1.2 incorporates the guarded read path
directly in its driver and does not use the helper's private-layout access.
A busy or unreadable mailbox
is outside the demonstrated recovery. Do not unload/reload to discard ownership
state, remove the driver's pending check, or submit raw reset packets. After
communication and ownership are reconciled and status verifies state 0, restart explicitly:

```sh
dgx-fan-control status                    # require state=0/12
sudo systemctl reset-failed dgx-fan-control.service
sudo systemctl start dgx-fan-control.service
sudo journalctl -u dgx-fan-control.service -n 30
```

A successful restart must be followed by state, RPM, and temperature checks
under load, automatic restoration, and a longer soak before claiming stability.

## Fans stay fast, or curve stops following temperature

`automatic` removes the common lower clamp. Firmware hysteresis may keep the
fans fast until its own policy decides to reduce them. Check RPM and temperature
over time. The daemon's sensor-failure response requests maximum cooling; its
journal explains those transitions.

Stop the daemon before using `set-state`. Version 0.1.1 rereads the kernel state
on every sample, so normal suspend/resume needs no manual restart. Version
0.1.0 needs `sudo systemctl restart dgx-fan-control.service` after resume.

For an issue report, include board model, OS/kernel and firmware versions,
module version, the commands used, and relevant log excerpts. Remove hostnames,
serial numbers, network addresses, and unrelated application output.
