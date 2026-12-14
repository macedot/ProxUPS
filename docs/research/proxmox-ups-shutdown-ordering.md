# Proxmox VE 8/9 + NUT: safe shutdown ordering for a USB UPS (Megatec Q1)

Research notes for ProxUPS (target: PVE 9.2 / Debian 13 / systemd 257 / `nutdrv_qx`, Megatec Q1). Sources fetched 2026-12-14;
git clones from `https://git.proxmox.com/git/<repo>.git`: pve-manager 354dda55, qemu-server 2f13e34, pve-container 44a1c93.
Anything not confirmed from a primary source is marked **UNVERIFIED**.

## Summary

- `pve-guests.service` (`Type=oneshot`, `RemainAfterExit=yes`) runs `pvesh ... create /nodes/localhost/stopall` in `ExecStop`; `TimeoutSec=infinity` means systemd never aborts it.
- `stopall`: reverse `startup order=`, batches of `max-workers` (CPU threads, ≤8), per-guest `timeout` **180 s** (`startup: down=` overrides), **force-stop=1** (hard stop after the timeout). No VM/CT config property named `shutdown` exists.
- systemd stops in inverse start order; units without an ordering edge stop simultaneously. Debian's `nut-monitor.service` has no edge to pve-guests and **no `ExecStop`**; the UPS is killed by `/usr/lib/systemd/system-shutdown/nutshutdown` only after *all* units stopped, gated on `upsmon -K`.
- Stock Debian/PVE is already "guests first, UPS last". Risks: custom `ExecStop=upsdrvctl shutdown` (load dies 30 s later), missing flag/hook (UPS never powers off; BIOS "last state" keeps host off), shutdown longer than remaining runtime, FSD/comm-loss/CAL edge cases.
- Q1 `shutdown.return` (default; `stayoff` opt-in): off after `offdelay` 30 s, on after `ondelay` 180 s once mains returns; BIOS must power on after AC loss.
- Proxmox has no UPS integration and no wiki page; official guidance is the HA chapter (UPS as HA requirement, HA "Shutdown Policy"). Staff point to `pve-guests` / `pvesh ... stopall`.

## 1. `pve-guests.service` at shutdown

- Upstream unit is `services/pve-guests.service` (not `data/`): `ExecStop=-/usr/bin/vzdump -stop`,
  `ExecStop=/usr/bin/pvesh --nooutput create /nodes/localhost/stopall`, `Type=oneshot`, `RemainAfterExit=yes`,
  `TimeoutSec=infinity`, `RefuseManualStart=true`, `RefuseManualStop=true`,
  `After=pveproxy.service pvestatd.service spiceproxy.service pve-firewall.service lxc.service pve-ha-crm.service pve-ha-lrm.service`,
  `WantedBy=multi-user.target`, `Alias=pve-manager.service`. **No `Before=` lines in the file.**
  https://git.proxmox.com/git/pve-manager.git (services/pve-guests.service); identical unit quoted by Proxmox staff
  "fabian" ("not a daemon, but a oneshot service called at startup ... and on shutdown (shutdown all running guests)"):
  https://forum.proxmox.com/threads/vm-shutdown-on-host-shutdown.106176/ (2022-05-16).
- The live host's `Before=shutdown.target multi-user.target pvescheduler.service proxmenux-oci-watchdog.service` and
  `After=... basic.target ... sysinit.target ...` are the *merged* view: `Conflicts=shutdown.target` + `Before=shutdown.target`
  + `After=sysinit.target basic.target` are implicit (`DefaultDependencies=yes`); `Before=multi-user.target` follows from
  `WantedBy=multi-user.target`; `pvescheduler.service` / `proxmenux-oci-watchdog.service` come from drop-ins
  (proxmenux is third-party). Packaging installs the unit unpatched (no `debian/patches` entry touches it).
  https://www.freedesktop.org/software/systemd/man/257/systemd.special.html (shutdown.target),
  https://www.freedesktop.org/software/systemd/man/257/systemd.service.html (DefaultDependencies=).
  **UNVERIFIED** on the host itself (`systemctl cat pve-guests.service` not run).
- `TimeoutStopSec` (= `TimeoutSec=`) is the wait for each `ExecStop=` and for the service to stop; "Pass 'infinity' to
  disable the timeout logic" — so systemd waits as long as `stopall` takes. `Type=oneshot` already disables the start
  timeout by default. https://www.freedesktop.org/software/systemd/man/257/systemd.service.html
- `stopall` API (`PVE/API2/Nodes.pm`, `name => 'stopall'`): `timeout` **default 180** (0..7200, "Timeout for each guest
  shutdown task"), `force-stop` **default 1** ("Force a hard-stop after the timeout"), `max-workers` = datacenter.cfg
  `max_workers`, else CPU threads clamped to 8. Iterates `order` descending (`sort { $b <=> $a }`), vmid descending within
  an order; per guest `timeout = int($d->{down} // $param->{timeout} // 180)` — the `startup: down=` delay is reused as that
  guest's stop timeout. HA-managed guests are excluded unless `vms` is given (`return if !$ha_managed &&
  vm_is_ha_managed`). Ends with syslog "all VMs and CTs stopped".
  https://git.proxmox.com/git/pve-manager.git (PVE/API2/Nodes.pm, `get_start_stop_list`, `stopall`, `create_stop_worker`);
  https://pve.proxmox.com/pve-docs/api-viewer/index.html#/nodes/{node}/stopall
- Worker dispatch: VM → `PVE::API2::Qemu->vm_shutdown(timeout, forceStop)`, CT → `PVE::API2::LXC::Status->vm_shutdown(...)`.
  https://git.proxmox.com/git/pve-manager.git (Nodes.pm `create_stop_worker`)
- VM side: `timeout` optional with **no schema default**; non-HA path passes it straight to `PVE::QemuServer::vm_stop`
  (unset → no timeout); HA path uses `timeout // 60` for `ha-manager crm-command stop vm:<id> <t>`; paused VMs are
  hard-stopped when `forceStop`. https://git.proxmox.com/git/qemu-server.git (src/PVE/API2/Qemu.pm, `vm_shutdown`).
  `qm shutdown --timeout`: "Wait maximal timeout seconds" (no default shown). https://pve.proxmox.com/pve-docs/qm.1.html
- CT side: `timeout` **default 60**, `forceStop` default 0 (`pct shutdown --timeout (default = 60)`).
  https://git.proxmox.com/git/pve-container.git (src/PVE/API2/LXC/Status.pm, `vm_shutdown`);
  https://pve.proxmox.com/pve-docs/pct.1.html
- Where documented: `qm.conf(5)` has **no `shutdown=` property** — only `startup: [[order=]\d+] [,up=\d+] [,down=\d+]`
  ("Shutdown in done with reverse ordering") and `watchdog: action=<...|shutdown>`; `pct.conf(5)` has the same `startup`.
  The 180 s figure is documented only in the API viewer (`stopall` → `timeout` default 180).
  https://pve.proxmox.com/pve-docs/qm.conf.5.html, https://pve.proxmox.com/pve-docs/pct.conf.5.html
- How long: worst case ≈ Σ over order-groups of max(guest stop time, 180 s); `force-stop` bounds each guest by its
  timeout. Observed 4 min 5 s ("Stopping PVE guests" 16:14:25 → "Stopped PVE guests" 16:18:30) in a forum log.
  https://forum.proxmox.com/threads/nut-with-ups-shutdown.119349/ **UNVERIFIED** for this host (measure with `journalctl -u pve-guests`).
- HA guests: "HA resources are handled when the HA services are stopped on shutdown (and what happens then depends on
  the configured policies)". https://forum.proxmox.com/threads/vm-shutdown-on-host-shutdown.106176/ (fabian, 2022-06-01)
- `systemctl stop pve-manager` is refused ("Operation refused, unit pve-guests.service may be requested by dependency
  only"); the supported manual equivalent is `pvesh create /nodes/localhost/stopall`.
  https://forum.proxmox.com/threads/shutdown-all-guests-on-pve-5-1.44675/

## 2. systemd shutdown ordering and Debian's `nut-monitor.service`

- Ordering rule: "When two units with an ordering dependency between them are shut down, the inverse of the start-up
  order is applied. I.e. if a unit is configured with After= on another unit, the former is stopped before the latter if
  both are shut down. ... If two units have no ordering dependencies between them, they are shut down or started up
  simultaneously, and no ordering takes place."
  https://www.freedesktop.org/software/systemd/man/257/systemd.unit.html (Before=, After=)
- Consequence: a unit with `After=pve-guests.service` stops **before** pve-guests; a unit with `Before=pve-guests.service`
  stops **after** it. To stop a NUT unit after the guests you must write `Before=pve-guests.service` (or
  `After=nut-monitor.service` in a pve-guests drop-in) — **not** `After=pve-guests.service`. Same source.
- Sequence: `systemctl poweroff` → `shutdown.target` ("conflicts with all system services"; services implicitly get
  `Conflicts=` + `Before=shutdown.target`) → `umount.target` → `final.target` → `systemd-poweroff.service`, which
  replaces PID 1 with `/usr/lib/systemd/systemd-shutdown` (second phase: unmount, kill leftovers, "without taking any
  service or unit concept into account anymore").
  https://www.freedesktop.org/software/systemd/man/257/bootup.html,
  https://www.freedesktop.org/software/systemd/man/257/systemd.special.html
- Final-phase hooks: "Shortly before executing the actual system power-off/halt/reboot/kexec, systemd-shutdown will run
  all executables in /usr/lib/systemd/system-shutdown/. ... executed in parallel ... (A safety timeout of 90s is applied
  however.) Note that these executables are run after all services have been shut down, and after most mounts have been
  unmounted (the root file system as well as /run/ and various API file systems are still around though)."
  https://www.freedesktop.org/software/systemd/man/257/systemd-halt.service.html
- Debian trixie's shipped unit (nut-client 2.8.1-5+deb13u1, rendered from upstream `scripts/systemd/nut-monitor.service.in`;
  no Debian patch touches units):
  ```ini
  [Unit]
  Description=Network UPS Tools - power device monitor and shutdown controller
  After=local-fs.target network.target nut-server.service
  Wants=nut-server.service
  PartOf=nut.target
  [Service]
  EnvironmentFile=-/etc/nut/nut.conf
  ExecStartPre=-/usr/bin/systemd-tmpfiles --create /usr/lib/tmpfiles.d/nut-common-tmpfiles.conf
  ExecStart=/usr/sbin/upsmon -F
  ExecReload=/usr/sbin/upsmon -c reload
  PIDFile=/run/nut/upsmon.pid
  Restart=on-failure
  Type=simple
  [Install]
  WantedBy=nut.target
  Alias=upsmon.service
  ```
  → **no `ExecStop`** (upsmon gets SIGTERM), no `Before=`, nothing about `upsdrvctl`, `POWERDOWNFLAG` or pve-guests.
  https://deb.debian.org/debian/pool/main/n/nut/nut-client_2.8.1-5+deb13u1_amd64.deb (`usr/lib/systemd/system/nut-monitor.service`);
  source https://deb.debian.org/debian/pool/main/n/nut/nut_2.8.1.orig.tar.gz (`scripts/systemd/`),
  https://github.com/networkupstools/nut/tree/master/scripts/systemd. Note: salsa.debian.org / sources.debian.org are
  behind a JS anti-bot wall (unreachable from here), and `debian/nut-monitor.service` does not exist in the packaging.
- Bookworm (PVE 8, nut 2.7.4-13) is equivalent in substance: `After=local-fs.target network.target nut-server.service`,
  `ExecStart=upsmon`, `Type=forking`, `WantedBy=multi-user.target`, no `ExecStop`.
  https://deb.debian.org/debian/pool/main/n/nut/nut_2.7.4.orig.tar.gz (`scripts/systemd/nut-monitor.service.in`)
- The UPS kill is in nut-server's `/usr/lib/systemd/system-shutdown/nutshutdown` (0755): sources `/etc/nut/nut.conf`, then
  `if /usr/sbin/upsmon -K; then /usr/sbin/upsdrvctl shutdown || echo "Something failed"; [ -n "$POWEROFF_WAIT" ] && { sleep $POWEROFF_WAIT; systemctl reboot --force --force; }; else echo "SKIP: Not in FSD (killpower) mode"; fi`.
  Bookworm's is the one-liner `upsmon -K >/dev/null 2>&1 && upsdrvctl shutdown`.
  https://deb.debian.org/debian/pool/main/n/nut/nut-server_2.8.1-5+deb13u1_amd64.deb,
  https://github.com/networkupstools/nut/blob/master/scripts/systemd/nutshutdown.in
- `upsmon -K`: "Test for the shutdown flag. If it exists and contains the magic string from upsmon, then upsmon will exit
  with EXIT_SUCCESS." `upsdrvctl shutdown`: "assumes that the driver is no longer running, and starts a fresh instance via
  drivername -k. It is intended to be used as the last step in system shutdown, after the filesystems are no longer mounted rw."
  https://networkupstools.org/docs/man/upsmon.html, https://networkupstools.org/docs/man/upsdrvctl.html
- Resulting stock sequence on PVE: FSD → `FINALDELAY` 5 s → `SHUTDOWNCMD` → systemd stop jobs (pve-guests stops *before*
  pveproxy/pvestatd/lxc/pve-ha-* because of its `After=` edges; nut-monitor/nut-server/nut-driver stop at the same instant
  as pve-guests begins, since there is no edge) → systemd-shutdown → `nutshutdown` → `upsdrvctl shutdown` → `S<n>R<m>` →
  poweroff. Forum log confirms the first half: `nut-monitor.service: Succeeded` 16:13:23, `Stopping PVE guests` 16:14:25,
  `Stopped PVE guests` 16:18:30. https://forum.proxmox.com/threads/nut-with-ups-shutdown.119349/
- **Race A — output cut before guests finish**: only if someone adds `ExecStop=/usr/sbin/upsdrvctl shutdown` (or runs it from
  `SHUTDOWNCMD`/`upssched-cmd`): nut-monitor then stops simultaneously with pve-guests and the load dies `offdelay` (30 s)
  later while VMs still have up to 180 s each. The accepted reply in that same thread ("you need to manually call
  upsdrvctl shutdown in your shutdown scripts ... in upssched-cmd") recommends exactly this — do not follow it.
  https://forum.proxmox.com/threads/nut-with-ups-shutdown.119349/ Fix: `Before=pve-guests.service` drop-in (rule above),
  or simply keep the stock hook.
- **Race B — SHUTDOWNCMD fires but nothing powers the UPS off**: occurs when (a) `POWERDOWNFLAG` is unset ("The upsmon
  binary program does not have a built-in default, so this setting MUST be specified"), (b) nut-server/`nutshutdown` is absent
  (NUT inside an LXC, netclient-style install with a local driver), (c) `upsmon -K` fails (flag on an unmounted fs, config
  unreadable), (d) `upsdrvctl` cannot start `nutdrv_qx -k` (binary/`ups.conf` missing, USB busy), (e) the host is a NUT
  *secondary* (only primaries create the flag). Result: host halts on battery until the UPS exhausts it; when AC returns the
  load may come back, but an ATX board in "last state" keeps the host **off** until pressed.
  https://networkupstools.org/docs/man/upsmon.conf.html (POWERDOWNFLAG), https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#UPS_shutdown
  ("Shutdown scripts" warning: filesystems holding upsdrvctl, upsmon, the flag, ups.conf and the driver must still be mounted),
  https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#DataRoom (flag belongs on the *primary*),
  https://github.com/networkupstools/nut/blob/master/docs/FAQ.txt ("...the UPS comes back on, but my system stays off" → BIOS "always power on").
- **Race C — budget**: `TimeoutSec=infinity` means systemd never aborts `stopall`; if guests need longer than the runtime
  left at LB, the UPS dies mid-shutdown. NUT makes the same point for `FINALDELAY`: "don't make this too big, or your UPS
  battery may run out of power before the primary upsmon process shuts down that system."
  https://networkupstools.org/docs/man/upsmon.html

## 3. Recommended patterns (NUT docs + Proxmox community/staff)

- **Proxmox-official**: no UPS integration and no wiki page exist — the MediaWiki search API returns 0 hits for UPS, NUT,
  upsmon, nut-server, "network ups tools" (control query "ZFS" → 9 hits): https://pve.proxmox.com/mediawiki/api.php?action=query&list=search&srsearch=NUT
  The admin guide mentions UPS only as an HA hardware requirement ("redundant disks (Hardware Raid), redundant power supply,
  UPS systems, network bonding") and defines the HA **Shutdown Policy** (`ha: shutdown_policy=<value>`, Datacenter → Options →
  HA Settings; *Conditional* default: on poweroff "The LRM stops all managed services in this case"; *Migrate*, *Failover*,
  *Freeze* alternatives). https://pve.proxmox.com/pve-docs/chapter-ha-manager.html#_requirements,
  https://pve.proxmox.com/pve-docs/chapter-ha-manager.html#ha_manager_shutdown_policy. Cluster cold start: pve-guests waits
  for quorum before starting `onboot` guests. https://pve.proxmox.com/pve-docs/chapter-pvecm.html#_cluster_cold_start
- **Staff guidance** is limited to: pve-guests stops all running guests; use `pvesh create /nodes/localhost/stopall`; HA
  guests follow the policy. https://forum.proxmox.com/threads/vm-shutdown-on-host-shutdown.106176/. Community answer to
  "Does proxmox have integration with ups?": no — use NUT (or apcupsd). https://forum.proxmox.com/threads/does-proxmox-have-integration-with-ups.103362/
- **(a) Stock pattern** — `MONITOR ups@localhost 1 user pass primary`, `SHUTDOWNCMD "/sbin/shutdown -h +0"`, `POWERDOWNFLAG`,
  and the distro's late hook (`nutshutdown`) running `upsdrvctl shutdown`. The NUT manual prescribes exactly this ("Edit your
  shutdown scripts, and add upsdrvctl shutdown ... after the filesystems are remounted read-only ... A more elaborate example:
  .../scripts/systemd/nutshutdown.in"). Debian's README ships `SHUTDOWNCMD "/sbin/shutdown -h +0"` + `POWERDOWNFLAG /etc/killpower`.
  https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#UPS_shutdown,
  https://deb.debian.org/debian/pool/main/n/nut/nut_2.8.1-5+deb13u1.debian.tar.xz (`debian/nut.README.Debian`). Correct
  ordering on a single PVE host comes for free (§2).
- **(b) Custom `SHUTDOWNCMD` script** that stops guests first (`pvesh create /nodes/localhost/stopall`, then
  `systemctl poweroff`). NUT allows it: "If your system has special needs ... you may want to set this to a script which does
  customized local shutdown tasks before calling init or shutdown programs". Community variants: `upssched-cmd` calling
  `upsmon -c fsd` on `onbatt` after a timer (one user's 30 s "earlyshutdown" timer then fired even after a 2 s blip);
  `stopall` via the API instead of `init 0`. Caveats: `stopall` blocks (≤180 s per guest) *before* the OS shutdown starts —
  budget it; FSD latches in upsd (§5).
  https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#UPS_shutdown,
  https://forum.proxmox.com/threads/nut-client-configuration-help-needed-for-shutdown-proxmox-host.126278/,
  https://forum.proxmox.com/threads/cant-get-nut-to-shutdown-proxmox.100103/,
  https://forum.proxmox.com/threads/ups-shutdown-entire-cluster.82146/
- **(c) Ordering drop-in** — only needed if you move `upsdrvctl shutdown` into a unit's `ExecStop`. Correct form:
  `/etc/systemd/system/nut-monitor.service.d/ordering.conf` → `[Unit] Before=pve-guests.service` (stops *after* the guests).
  `After=pve-guests.service` would stop nut-monitor *first* (inverse rule). https://www.freedesktop.org/software/systemd/man/257/systemd.unit.html
  Upstream's own drop-in example (`nut-monitor.service.d/network.conf`) shows the mechanism. https://github.com/networkupstools/nut/tree/master/scripts/systemd
- **(d) upsmon as `primary`**: sets FSD, waits `HOSTSYNC` (15 s) for secondaries, waits `FINALDELAY` (5 s), creates
  `POWERDOWNFLAG`, calls `SHUTDOWNCMD`, exits. upsmon never calls `upsdrvctl` itself — the late hook does. "Don't set this to
  primary unless you really want to power this UPS off when this instance of upsmon needs to shut down for its own reasons."
  https://networkupstools.org/docs/man/upsmon.html (FORCED SHUTDOWNS, UPS CONNECTION TYPES AND UPSMON ROLES),
  https://networkupstools.org/docs/man/upsmon.conf.html
- **(e) Custom late unit** (`Before=shutdown.target`, `After=pve-guests.service`, `ExecStop=upsdrvctl shutdown`): a service
  ordered `After=pve-guests.service` **stops before** pve-guests (inverse rule), so this shape is wrong for shutdown; a
  unit-based hook also runs before `umount.target` / read-only remount, whereas NUT wants the kill after that. Prefer
  `/usr/lib/systemd/system-shutdown/` (what Debian ships). https://www.freedesktop.org/software/systemd/man/257/systemd.unit.html,
  https://www.freedesktop.org/software/systemd/man/257/systemd-halt.service.html,
  https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#UPS_shutdown
- **PVE 9 / Debian 13 pitfalls** reported Oct 2025–2026: upsd 2.8.1 logs "no listening interface available" when IPv6 is
  disabled (binds `::1` first; fix `LISTEN 127.0.0.1 3493`); brltty claiming USB-serial adapters; `/etc/nut/*.conf` renamed to
  `*.dpkg-old` on upgrade (symptom "Warning: no shutdown command defined!").
  https://forum.proxmox.com/threads/nut-ups-stopped-working-after-upgrade-from-pve-8-to-9.186786/,
  https://forum.proxmox.com/threads/nut-monitor-not-working-any-more-after-in-place-upgrade-to-pve9.173375/
- **Testing**: `upsdrvctl -t shutdown` (dry run), then `upsmon -c fsd` — "If your UPS just sits there and never resets the
  load, you are vulnerable to a power race and should add the 'reboot after timeout' hack at the very least."
  https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#UPS_shutdown ("Testing shutdowns")

## 4. Megatec Q1 shutdown → restart behaviour

- `nutdrv_qx` defaults: `offdelay` 30 s (`ups.delay.shutdown`), `ondelay` 180 s (`ups.delay.start`, "truncated to units
  of 60 seconds"). Q1 ranges: ondelay 0..599940 s, offdelay 12..600 s.
  https://networkupstools.org/docs/man/nutdrv_qx.html, https://github.com/networkupstools/nut/blob/master/drivers/nutdrv_qx.h
  (`DEFAULT_ONDELAY "180"`, `DEFAULT_OFFDELAY "30"`)
- On FSD / `upsdrvctl shutdown` / driver `-k`: "If you set stayoff in ups.conf when FSD arises the UPS will call a
  shutdown.stayoff shutting down after ups.delay.shutdown seconds and won't return (see KNOWN PROBLEMS), otherwise (standard
  behaviour) the UPS will call shutdown.return shutting down after ups.delay.shutdown seconds and then turn on after
  ups.delay.start seconds (if mains meanwhile returned)."
  https://networkupstools.org/docs/man/nutdrv_qx.html
- Wire command `SnRm` — "Shutdown after n minutes and then turn on after m minutes"; n = `.2`–`.9` (offdelay/6, i.e.
  ×6 s) below 60 s, else `01`–`10` (offdelay/60); m = `0001`–`9999` minutes (`ondelay` is held in minutes internally,
  `ups.delay.start` reported as `60 * ondelay`). Defaults therefore produce `S.5R0003` (off after 30 s, back 3 min after
  mains returns). Source comment: "'S01R0001' and 'S01R0002' may not work on early (GE) firmware versions. The failure mode is
  that the UPS turns off and never returns. The fix is to push the return value up by 2, i.e. S01R0003, and it will return
  online properly." https://github.com/networkupstools/nut/blob/master/drivers/blazer.c (`blazer_process_command`,
  `static long ondelay = 3; /* minutes */`), https://github.com/networkupstools/nut/blob/master/drivers/nutdrv_qx_q1.c
  (`shutdown.return` → `"S%s\r"` via `blazer_process_command`). **UNVERIFIED** for this unit — confirm with
  `upsdrvctl -t shutdown` and a real test.
- If the UPS does **not** restart the load on AC return (firmware quirk, `stayoff`, `R0000`): the host stays off until
  powered on manually. NUT covers this under the FAQ "power race" / "ATX power supply ... doesn't turn back on" entries;
  mitigations: BIOS "always power on", `POWEROFF_WAIT=<time>` in `nut.conf` (hook sleeps, then `systemctl reboot --force
  --force`). https://github.com/networkupstools/nut/blob/master/docs/FAQ.txt,
  https://github.com/networkupstools/nut/blob/master/scripts/systemd/nutshutdown.in,
  https://networkupstools.org/docs/man/nutdrv_qx.html ("KNOWN PROBLEMS": "Both load.off and shutdown.stayoff instant
  commands are meant to turn the load off indefinitely. However, some UPS models don't allow this.")
- Which doc covers "restart after power returns": Shutdown design — "All the systems lose power. Time passes. The power
  returns, and the UPS switches back on. All systems reboot and go back to work." — and "Testing shutdowns": "the computer
  will be forcibly powered off, may remain off for a few seconds to a few minutes (depending on the driver and UPS type), then
  will power on again." Vendor caveat (Warning): some devices "latch the 'FSD' again even if 'wall power' is available, but the
  remaining battery charge is below a threshold ... better and safer to stay dark until batteries become sufficiently charged."
  https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#UPS_shutdown
- Q1 quirk: "Some UPSes incorrectly report the 'Shutdown Active' bit as always on ... ups.status always contains FSD … and you
  know what this means" → `ignoresab`. https://networkupstools.org/docs/man/nutdrv_qx.html
- The old website pages "NUT Dumb Drivers" and "What is FSD?" no longer resolve (`/docs/dumb.html`,
  `/docs/user-manual.html` → 404; current manual is the chunked edition). Equivalent content: upsmon(8) "FORCED SHUTDOWNS"
  and the FAQ "I'm facing a power race" ("Contact closure units ... the 'kill power' line only functions when running on
  battery"). https://networkupstools.org/docs/man/upsmon.html, https://github.com/networkupstools/nut/blob/master/docs/contact-closure.txt.
  **UNVERIFIED** as page names. Likewise the freedesktop wiki "ShutdownTarget" page is gone (301 → wiki.freedesktop.org 404);
  systemd 257 man pages are used instead. **UNVERIFIED** (unavailable).
- The NUT FAQ page on the website (`/docs/faq.html`) returned 404 today; FAQ text above is from the 2.8.1 source tarball
  (`docs/FAQ.txt`) / GitHub master. https://deb.debian.org/debian/pool/main/n/nut/nut_2.8.1.orig.tar.gz

## 5. Edge cases

- **Secondary loses the primary**: "After a UPS becomes critical, the secondary will wait up to HOSTSYNC seconds for the
  primary to set the FSD flag. If that timer expires, the secondary upsmon will assume that the primary (or communications
  path to it) is broken and will shut down anyway." And: "If FINALDELAY on the secondary is greater than HOSTSYNC on the
  primary, the primary will give up waiting for that secondary upsmon to disconnect." https://networkupstools.org/docs/man/upsmon.conf.html
- **FSD latches**: "the 'FSD' flag can not be removed from the data server unless its daemon is restarted. If we do take the
  first step in critical mode, then we intend to go all the way." After `upsmon -c fsd` tests: restart upsd and ensure no
  POWERDOWNFLAG remains. https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#UPS_shutdown,
  https://networkupstools.org/docs/man/upsmon.html
- **MINSUPPLIES** (default 1): "When the current overall healthy UPS-protected external power value drops below the minimum
  required power value, upsmon starts the shutdown sequence"; a UPS that is "critical (on battery and low battery) or has been
  put into 'forced shutdown' mode ... no longer contributes". https://networkupstools.org/docs/man/upsmon.conf.html,
  https://networkupstools.org/docs/man/upsmon.html
- **Comm loss / DEADTIME** (default 15 s; POLLFREQ 5 s): "If the status fetch fails, the UPS is marked stale. If it stays
  stale for more than DEADTIME seconds, the UPS is marked dead. A dead UPS that was last known to be on battery is assumed to
  have changed to a low battery condition. This may force a shutdown if it is providing a critical amount of power to your
  system. This seems disruptive, but the alternative is barreling ahead into oblivion and crashing when you run out of power."
  Last-known on line → no shutdown, only `NOCOMM` every `NOCOMMWARNTIME` (300 s) plus per-poll "Data stale" / "Driver not
  connected" lines (`POLLFAIL_LOG_THROTTLE_MAX`). "DEADTIME should be a multiple of POLLFREQ and POLLFREQALERT ... take the
  larger of the two POLLFREQ values, and multiply by 3." https://networkupstools.org/docs/man/upsmon.conf.html,
  https://networkupstools.org/docs/man/upsmon.html ("DEAD UPSES")
- Notify names: `COMMOK` "Communication with the UPS has been established", `COMMBAD` "Communication with the UPS was just
  lost", `NOCOMM` "The UPS can't be contacted for monitoring", `FSD`, `SHUTDOWN`, `SHUTDOWN_HOSTSYNC`.
  The literal string "UPS not responding" is not in the NUT docs — **UNVERIFIED**. https://networkupstools.org/docs/man/upsmon.html
- **USB drop during an outage on PVE**: upsd declares data stale after `MAXAGE` (15 s); trixie's `nut-driver@.service` has
  `Restart=always`, `RestartSec=15s`, `ExecStop=upsdrvctl stop <dev>`. A driver death while on battery is respawned after
  15 s, but if the gap exceeds MAXAGE + DEADTIME the UPS goes "dead" and — last seen on battery — upsmon starts FSD.
  https://networkupstools.org/docs/man/upsd.conf.html, https://github.com/networkupstools/nut/tree/master/scripts/systemd
  (`nut-driver@.service.in`), trixie `nut-server` .deb (§2). The "re-enumerates every 5 minutes" behaviour of the specific
  Q1 unit is **UNVERIFIED** (hardware-specific); a Proxmox user reported a UPS failing to enumerate after power return on
  NUC-class hardware, fixed with a USB 2.0 hub: https://forum.proxmox.com/threads/nut-eaton-ups-unable-to-enumerate-usb-device-after-power-comes-back-on.128129/
- **Alarm + comm loss**: "When connection loss occurs in such an alarm state, the upsmon will by default consider the volatile
  UPS as critical/dead and this may lead to false shutdowns ... ALARMCRITICAL". https://networkupstools.org/docs/man/upsmon.html
- **Debian/trixie upsmon CAL bug**: `ST_CAL` was never cleared, so "a critical (OB+LB) state following a self-test is never
  acted upon and the shutdown is not triggered. Restarting upsmon was the only workaround." Fixed by
  `debian/patches/upsmon-clear-CAL-flag.patch` (Debian #1056190, NUT #2168, upstream 2.8.2) in 2.8.1-5+deb13u1 — require
  ≥ that version on the host. https://deb.debian.org/debian/pool/main/n/nut/nut_2.8.1-5+deb13u1.debian.tar.xz,
  https://github.com/networkupstools/nut/commit/b606d757660b85ba9123757609e6ac70a1684cbf
- **Stale POWERDOWNFLAG**: Debian's sample uses `/etc/killpower` (persistent). upsmon clears it at start, but if nut-monitor
  fails to start after an aborted FSD, the next *normal* shutdown satisfies `upsmon -K` and powers the UPS off. NUT: "Historic
  default was under /etc ... a persistent file could confuse the later shutdowns if it was not removed" → use
  `/run/nut/killpower`. https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#UPS_shutdown,
  `debian/nut.README.Debian` (deb tarball above)
- **SHUTDOWNEXIT** (2.8+): lets a secondary linger after `SHUTDOWNCMD` so the primary waits before cutting power — multi-host only. https://networkupstools.org/docs/man/upsmon.conf.html
- **Suspend-to-disk**: not usable on a PVE host (guests must stop anyway; upsd/upsmon latch FSD across resume). https://networkupstools.org/docs/user-manual.chunked/Configuration_notes.html#UPS_shutdown

## Implications for ProxUPS

- Keep Debian's stock `nutshutdown` hook; never run `upsdrvctl shutdown` from `SHUTDOWNCMD`, `upssched-cmd` or a unit `ExecStop`.
- If ProxUPS owns a unit that must stop after the guests, order it `Before=pve-guests.service` (never `After=`), keep `DefaultDependencies=yes`.
- Set `POWERDOWNFLAG /run/nut/killpower` explicitly, add `LISTEN 127.0.0.1 3493` if IPv6 is disabled, purge brltty, require nut ≥ 2.8.1-5+deb13u1.
- Budget: stopall worst case (Σ per order-group ≤ 180 s) + hook (`offdelay` 30 s, systemd 90 s safety) < `battery.runtime` at LB; keep `ondelay` ≥ 180 s; BIOS "power on after AC loss".
- Validate with `upsdrvctl -t shutdown`, then `upsmon -c fsd`; afterwards restart upsd and clear the flag.
