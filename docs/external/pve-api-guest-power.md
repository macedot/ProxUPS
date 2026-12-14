# External notes: controlling guests through the Proxmox VE API (annotated)

> **Provenance.** Endpoint definitions, parameter names, defaults and privilege checks below were
> read from Proxmox VE's published API schema (`https://pve.proxmox.com/pve-docs/api-viewer/apidoc.js`,
> PVE 9.x, fetched 2026-12-14) and the PVE Admin Guide (`pve-admin-guide.html`, chapter 14 "Authentication
> and Access Control" for API tokens and `pveum`). Everything marked `UNVERIFIED` must be captured
> from a real host by the fake-API fixtures during implementation. This file exists so the `pve`
> module can be written without re-reading Proxmox sources.

## 1. Base URL, TLS, node

- `https://127.0.0.1:8006/api2/json` on the host itself. `pveproxy` serves
  `/etc/pve/local/pve-ssl.pem`, signed by the cluster CA `/etc/pve/pve-root-ca.pem`; the cert's
  SANs cover `127.0.0.1`, `::1`, `localhost` plus the node's own names and addresses, so a client
  that trusts the CA can use `https://127.0.0.1:8006`.
- The CA file is `root:www-data 0640` → an unprivileged daemon cannot read it; the installer copies
  it to `/etc/proxups/pve-root-ca.pem` (`0640 proxups:proxups`) and refreshes the copy on every run
  (the CA can be regenerated with `pvecm updatecerts`).
- `{node}` is the cluster node name (`hostname` of the host, `GET /nodes` lists them). ProxUPS v1
  is single-node: `{node}` = the local hostname.

## 2. Authentication — API token

- Header: `Authorization: PVEAPIToken=USER@REALM!TOKENID=UUID` (Admin Guide §14.3). The secret is
  shown once at creation and "cannot be retrieved afterwards" → the installer stores it in a
  0600 file. API tokens are stateless and allowed on every endpoint below (`allowtoken: 1` in the
  schema); endpoints that expose consoles are not usable with tokens (not needed).
- Privilege separation (`privsep`, default 1): the token has **its own ACL entries**, separate
  from the user's. PVE ACLs are **role-based**: `PUT /access/acl` requires `roles`; there is no
  per-token privilege list. So the least-privilege setup is a dedicated role holding exactly the
  two privileges ProxUPS needs, granted to the token on each guest path.

Bootstrap (root, idempotent — what `install.sh` does):

```bash
pveum role add ProxUPS-Power --privs "VM.PowerMgmt,VM.Audit"        # only if missing (POST /access/roles)
pveum user add proxups@pve                                           # only if missing (POST /access/users)
pveum user token add proxups@pve proxups --privsep 1                 # prints "value=…"; capture straight into /etc/proxups/pve-token (0600)
pveum acl modify /vms/<vmid> --tokens 'proxups@pve!proxups' --roles ProxUPS-Power   # once per configured guest (PUT /access/acl)
pveum user token permissions proxups@pve proxups                     # verification
```

Teardown (`uninstall.sh`): `pveum user token remove proxups@pve proxups`
(`DELETE /access/users/{userid}/token/{tokenid}`), `pveum acl delete /vms/<vmid> --tokens
'proxups@pve!proxups' --roles ProxUPS-Power` per guest, `pveum user delete proxups@pve`,
`pveum role delete ProxUPS-Power` when no ACL references it. The `--privsep 1` form means the
token needs no `User.Modify` beyond root's; all of this is run by root in the installer.

## 3. Endpoints used by ProxUPS

All paths are under `/api2/json`. Every `POST` returns a **task UPID string** in `data`; the
action is asynchronous — poll the task or the guest status.

| Call | Privilege (on `/vms/{vmid}`) | Parameters (defaults from the schema) | Returns |
|---|---|---|---|
| `GET /nodes/{node}/qemu/{vmid}/status/current` | `VM.Audit` | — | object: `status`, `qmpstatus`, `name`, `vmid`, `uptime`, `lock`, `ha`, `pid`, … |
| `GET /nodes/{node}/lxc/{vmid}/status/current` | `VM.Audit` | — | object: `status`, `name`, `vmid`, `uptime`, `lock`, `ha`, … |
| `POST /nodes/{node}/qemu/{vmid}/status/shutdown` | `VM.PowerMgmt` | `timeout` int (optional, **no default**), `forceStop` bool (default 0, "Make sure the VM stops"), `keepActive` (0), `skiplock` (root only) | UPID — ACPI event, clean shutdown |
| `POST /nodes/{node}/lxc/{vmid}/status/shutdown` | `VM.PowerMgmt` | `timeout` int (default **60**), `forceStop` (0) | UPID — `lxc-stop` style clean shutdown |
| `POST /nodes/{node}/qemu/{vmid}/status/stop` | `VM.PowerMgmt` | `timeout` (optional), `overrule-shutdown` bool (0, "Try to abort active 'qmshutdown' tasks before stopping"), `keepActive` (0), `skiplock` (root only) | UPID — "akin to pulling the power plug", may damage VM data |
| `POST /nodes/{node}/lxc/{vmid}/status/stop` | `VM.PowerMgmt` | `overrule-shutdown` (0, abort active `vzshutdown` tasks) | UPID — abrupt |
| `POST /nodes/{node}/qemu/{vmid}/status/start` | `VM.PowerMgmt` | `timeout` (default `max(30, memory GiB)`), migration-only params | UPID |
| `POST /nodes/{node}/lxc/{vmid}/status/start` | `VM.PowerMgmt` | `debug` (0) | UPID |
| `GET /nodes/{node}/tasks/{upid}/status` | task owner, or `Sys.Audit` on `/nodes/{node}` | — | object: `status` (`stopped` when finished), `exitstatus` (`OK` or the error text), `type` (`qmshutdown`, `vzshutdown`, `qmstop`, `vzstop`, `qmstart`, `vzstart`), `upid`, `node`, `pid`, `user`, `starttime` |
| `GET /cluster/resources?type=vm` | any valid token | `type` | array of guests cluster-wide (filtered by the token's ACLs) |
| `GET /nodes/{node}` / `GET /nodes` | any valid token | — | node index (status, name) |
| `GET /version` | any valid token | — | `{"version": "9.2.x", "release": "…", "repoid": "…", "kernel": "…"}` — useful for `-check-pve` |

`vmid` is an integer 100–999999999. ProxUPS passes `timeout` explicitly on every shutdown
(`shutdown_timeout`), never `skiplock`, and never `stop` unless `force_after` is configured.

### UPID format

`UPID:<node>:<pid hex>:<pstart hex>:<starttime hex>:<dtype>:<id>:<user>:` — example from the Admin
Guide: `UPID:pve1:00010D94:001CA6EA:6124E1B9:vzdump:100:root@pam:`. Treat it as an opaque string
in URLs (URL-encode it; it contains `:` and `@`).

### Reading guest state

- `status` for both kinds: `running`, `stopped`, and transitional values (`starting`, `stopping`,
  `locking`?, …). ProxUPS treats only `stopped` as stopped and `running` as running; anything
  else is "in transition" → keep polling within the wait budget.
- `lock` (e.g. `backup`, `migrate`, `snapshot`) means Proxmox itself holds the guest: do not
  force; record `skipped (lock: backup)` and move on.
- `ha` present → the guest is HA-managed; ProxUPS refuses such guests at config validation
  (`/etc/pve/ha/resources.cfg`) because the HA manager would restart them.

### Error handling

- `403` with "Permission check failed" → the token lacks `VM.PowerMgmt`/`VM.Audit` on that guest
  → loud startup error naming the missing grant (fixed by re-running the installer).
- `500` with a message in `data` for state errors (starting a running guest, shutting down a
  stopped one). Exact strings `UNVERIFIED`: the client must **not** string-match; it checks
  `status/current` after any failure and treats "already in the wanted state" as success.
- `pveproxy` closes idle keep-alive connections and limits concurrent requests per client
  (defaults not documented here): one connection at a time, per-request timeout of 30 s.

## 4. How this maps onto ProxUPS

- Stop: `status/shutdown` with `timeout = shutdown_timeout` → poll `tasks/{upid}/status` until
  `status == "stopped"`; if `exitstatus != "OK"` and `force_after` is set → `status/stop`.
  Already-stopped guests are skipped and not recorded as stopped by ProxUPS.
- Restore: `status/start` in `startup order=`, waiting `up=` seconds between order groups;
  "already running" is success.
- Every call is recorded with its UPID in the `actions` table; the same UPIDs appear in the
  Proxmox task log, which is also what ProxMenux's OCI watchdog consults
  (`proxmenux-plugin-contract.md` §11): stops through the API are never undone by it.
