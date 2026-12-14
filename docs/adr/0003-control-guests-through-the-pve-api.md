# Control guests through the Proxmox API with a scoped token

Load shedding has to stop and start guests on the host, and the obvious paths are closed or
wrong: ProxMenux hands plugins read-only Monitor tokens ("an app that needs to write to the Monitor
is not possible yet"), and `qm`/`pct` need root. We decided ProxUPS speaks to the Proxmox API at
`https://127.0.0.1:8006` with a privilege-separated API token (`proxups@pve!proxups`) that holds
`VM.PowerMgmt` + `VM.Audit` on the listed `/vms/<vmid>` only — through a dedicated role
(`ProxUPS-Power`), because Proxmox ACLs are role-based — created and revoked by the installer.
The daemon stays unprivileged and its write surface is exactly the configured guests.

## Consequences

- Every stop is a graceful `status/shutdown` task (optionally `status/stop` after `force_after`),
  so it appears in the PVE task log — and ProxMenux's OCI watchdog, which restarts only containers
  that "stopped on their own", leaves it alone (it checks `vzshutdown`/`vzstop` tasks).
- The cluster CA (`/etc/pve/pve-root-ca.pem`, `root:www-data 0640`) is copied into `/etc/proxups/`
  for the unprivileged daemon; the installer refreshes the copy on every run.
- A guest added to a tier without its ACL surfaces as a loud startup error; re-running the
  installer is the fix.
