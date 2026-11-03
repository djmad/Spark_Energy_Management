# Fan drivers

energy_control sets the additive fan floor through the `dgx_ec_fan_control` kernel
module (Linux cooling device `dgx_ec_fan`). It never writes the embedded controller
directly. Both folders are GPL-2.0-only, and each keeps its own `LICENSE`. The
repository's CC BY-NC 4.0 licence does not apply to them.

| Folder | What it is | Use it for |
| --- | --- | --- |
| [`thinkstation-pgx-fan-control/`](thinkstation-pgx-fan-control/) | The documented Lenovo ThinkStation PGX adaptation, now `0.1.4`: stale-pending recovery also works on Ubuntu-nvidia `7.0.0-1022` and later (`7.0.0-1024-nvidia`), where the built-in `nvidia-ffa-ec` binds the OEM service. It carries the full credits for the Z841973620 EC research and Christopher Owen's driver, hardware validation, Secure Boot signing scripts, a userspace controller and systemd units. | **New installs.** Start with its README. |
| [`dgx-spark-fan-control/`](dgx-spark-fan-control/) | Byte-for-byte the source of the original reference DKMS module (0.1.3, still installed for `7.0.0-1019-nvidia`): upstream `deb2ea1` plus the Lenovo PGX platform match (`PROVENANCE.md`, `local-changes-vs-upstream-deb2ea1.patch`). | Reproducing the exact reference build. |

The two kernel sources share the 0.1.3 code base. `thinkstation-pgx-fan-control/`
adds the 0.1.4 recovery-peer rule and BUSY retry (see its `CHANGELOG.md`); use it on
kernels `7.0.0-1022` and later, where 0.1.3 cannot recover a stale-pending mailbox.

Load only **one** fan driver. With energy_control installed, do not run the fan
units shipped in these folders (`dgx-fan-max.service`, `dgx-fan-control.service`):
energy_control is the only fan-floor writer and conflicts with `dgx-fan-max`.
