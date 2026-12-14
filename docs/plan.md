# ProxUPS — implementation plan (v0.3, research-backed, grill complete)

> Status: **planning only**. Nothing has been built, installed or changed on the dev host.
> Both grilling rounds are closed (Q1–Q14 decided "yes", 2026-12-14); §15 lists every decision and
> the three that are hard to reverse live in `docs/adr/`. Next steps per the Matt Pocock flow:
> `setup-matt-pocock-skills` on the repo (GitHub issue tracker), `/to-spec`, `/to-tickets`, then T0.
> Every fact below is backed by a cited research note under `docs/research/`:
> `nut-protocol-and-shutdown.md` (NUT), `usb-0665-5161.md` (USB), `go-building-blocks.md` (Go),
> `proxmox-ups-shutdown-ordering.md` (PVE). Where a note says `UNVERIFIED`, so does this plan.

## 1. What ProxUPS is

A Go daemon that runs on the Proxmox host, reads the state of a UPS every few seconds from a NUT
server on that host, keeps a local history, serves a small dashboard with time-series charts, and —
when configured — **sheds load during an outage**: it shuts down guests by tier to stretch the
battery, and starts back exactly what it stopped once wall power has been stable for a while.
It ships two ways, like ProxDnx: a `curl | bash` installer for anyone, and a **ProxMenux Monitor
plugin** package that shows the dashboard as a tab of the Monitor's Hardware page plus a status
block.

Non-goals for v1 are listed in §16. The sentence that bounds everything: **ProxUPS observes and
records the UPS; it never sends commands to the UPS. It may stop and start the guests it is
explicitly configured for, through the Proxmox API, and nothing else on the host.**

## 2. Facts established (2026-12-14)

### 2.1 The dev target host (a single-node PVE 9 host; its name, addresses and guests are deliberately not recorded here)

| Fact | Evidence |
|---|---|
| Debian 13 trixie, kernel `7.0.14-26-pve`, x86_64, Go 1.24.4, gcc, sqlite3 3.46 CLI; IPv6 enabled (`disable_ipv6=0`); `brltty` not installed; **no HA resources** (`/etc/pve/ha/resources.cfg` empty) | `cat /etc/os-release`, `go version`, `sysctl`, `cat resources.cfg` |
| UPS bridge: `0665:5161 Cypress Semiconductor USB to Serial`, iManufacturer `INNO TECH`, iProduct `USB to Serial`, bcdDevice 0.03, **no USB serial number**. The NUT HCL has an explicit row "INNO TECH USB to Serial (interface chip) → `nutdrv_qx`"; the same ID is reported in NUT's tracker for Prolink PRO1501SFCU (`vendor = "INNO TECH"`, on Proxmox 8), Ippon, VOLT Polska, PowerWalker, Salicru, Belkin F6C1200-UNV — a family of rebranded Megatec/Q1 line-interactive units. The actual maker is still unknown until the driver answers. | `lsusb`, sysfs `1-3/*`; USB §1 |
| Kernel binds it to **hid-generic** (`hiddev0` + `/dev/hidraw0`); interface class 03 with a ~27-byte vendor descriptor, not a usb-serial tty (`cypress_m8` id table has no `0665:5161`). NUT does **not** use hidraw: `nutdrv_qx` claims the interface via libusb, detaches `hid-generic`, and speaks HID-class `SET_REPORT`/interrupt-IN (8-byte chunks) — the `cypress` transport. | `dmesg`, `modinfo`, USB §2 |
| **The device disconnects and re-enumerates every ~5 min 28 s** (09:04:46, 09:10:14, … 10:43:08), 3 s offline each; 207 disconnects in the ring buffer; `power/control=on`. **Cause: not documented anywhere in NUT (UNVERIFIED).** What *is* documented for this bridge: an 8-report (64-byte) buffer that leaves the driver one reply behind (#3563/#3720), oversized interrupt frames that wedge the link with `-EOVERFLOW` until a USB reset (#3448/#598), units whose USB port dies after days until the UPS is power-cycled (#2515), and a wiki note that controllers "may disconnect if there was no interaction for more than some time". The overflow/desync fixes exist **only in unreleased 2.8.6** — Debian ships 2.8.1. | `dmesg -T`, `journalctl -k`; USB §2 |
| `nutdrv_qx` survives a disconnect in 2.8.1: on `NO_DEVICE/IO/ACCESS/NOT_FOUND` it closes the handle, publishes `driver.state=reconnect.trying`, reopens on the next poll with the same vendorid/productid matcher; after 3 failed reads it marks data stale and `upsd` answers `ERR DATA-STALE` (upsd `MAXAGE` 15 s). Only `LIBUSB_ERROR_BUSY` (another driver holds the device) is fatal. | NUT §4 |
| NUT is **not** installed. Debian 13 packaging: `nut-server` = drivers + `upsd` + `upsdrvctl` + udev rule `62-nut-usbups.rules` (`0665:5161` → `MODE=664 GROUP=nut`) + `nut-driver@.service` (`Restart=always`, `RestartSec=15s`) + `nut-driver-enumerator.service/.path` (watches `ups.conf`) + the shutdown hook `/usr/lib/systemd/system-shutdown/nutshutdown`; `nut-server` **Depends on `nut-client`** (= `upsc`, `upsmon`, `nut.conf`, `upsmon.conf`, `nut-monitor.service`); `nut-monitor` is the GUI only. `MODE` in `nut.conf` is enforced by Debian's wrapper scripts: `upsd` runs for `standalone|netserver`, `upsmon` for `standalone|netserver|netclient`; drivers are not gated. Drivers start as root and drop to user `nut` after opening the device. Version 2.8.1-5+deb13u1. | `apt-cache policy`; NUT §5; packages.debian.org |
| Port **9976** was free on the dev host (9973 is ProxDnx's, 9975 another local tool's) → ProxUPS default port 9976 | `ss -Hltnp` |
| ProxDnx: `/usr/local/bin/proxdnx`, config `/root/.config/proxdnx/config.yaml` (0600), loopback API `127.0.0.1:9973`, auto-generated `api_token`, HttpOnly SameSite=Lax session cookie, `X-Frame-Options: DENY` + CSP `frame-ancestors 'none'` (the plugin gateway strips/rewrites both) | `systemctl cat proxdnx`, `main.go:448-718` |
| ProxMenux 1.2.9 at `/usr/local/share/proxmenux`, Monitor on `:8008` (http). Its **Hardware page already renders a "UPS Status" card** from a bundled `upsc -l` / `upsc ups@…` when a NUT server answers on the host | `web/messages/en/docs/monitor/dashboard/hardware.json`, `AppImage/scripts/flask_server.py:7571-7716` (develop) |
| **ProxMenux OCI watchdog** (`proxmenux-oci-watchdog.service`, 10 s loop) restarts an OCI LXC only when it "stopped on its own"; it never undoes a stop/shutdown/backup/migration — it checks PVE tasks (`vzstop`, `vzshutdown`, `qmstop`, …). So a stop issued **through the Proxmox API** (which records those tasks) is respected; killing processes by hand would be undone. | `oci/engine/remote/oci_watchdog.py` docstring + `STOP_TASKS` |
| **PVE API from an unprivileged user**: `/etc/pve/pve-root-ca.pem` is `root:www-data 0640` (not world-readable → copy it into `/etc/proxups/`); `/etc/pve/local/pve-ssl.pem` carries SANs for `127.0.0.1`, `::1`, `localhost` plus the node's own names and addresses → `https://127.0.0.1:8006` verifies against that CA | `ls -l /etc/pve/*.pem`, `openssl x509 -ext subjectAltName` |
| `pve-guests.service`: `ExecStop=pvesh … stopall`, `TimeoutSec=infinity`; `stopall` = reverse startup order, batches of ≤8 workers, 180 s per guest (`startup: order=…,down=` overrides), force-stop after the timeout, HA guests excluded | `systemctl cat/show pve-guests.service`; PVE §1 |
| ProxUPS repo `macedot/ProxUPS` exists with only the initial `.gitignore` commit | `gh api repos/macedot/ProxUPS/contents` |

### 2.2 What ProxMenux already offers around UPS (scope pressure)

- A **NUT Server** OCI app in its catalog (`oci/catalog/apps/nut-server.json`, status
  `generated-unvalidated`): `instantlinux/nut-upsd` in an LXC with the UPS USB device passed
  through; the installer renders `/etc/nut/*` for every UPS it finds, with a vendor → driver table
  (`oci/remote/oci_nut_config.py`: `VENDOR_DRIVERS['0665'] = 'nutdrv_qx'`, default `usbhid-ups`).
- **PeaNUT** and **Nutify** (web UIs for NUT with live dashboards) in the LXC app catalog.
- The Monitor's Hardware tab `upsc` card described above.

Consequence for ProxUPS: it must be the *host-level* answer (no LXC, no passthrough, history kept
on the host, plugin tab inside the Monitor) and must not fight an existing NUT server: if `3493`
already answers, ProxUPS joins it as a client instead of installing a second one (R8).

### 2.3 The ProxMenux plugin contract (branch `develop`, `plugins/README.md`; not in 1.2.9 main — Menux tab shows "ProxMenux plugins: Coming soon"). Distilled in the `proxmenux-plugin-authoring` skill.

- Folder `plugins/<id>/` = `plugin.json`, optional `icon.svg`, `app/` commands, optional
  `collector/` + `contributes` blocks, `lang/*.json`, `README.md`. Ships via **pull request to
  `MacRimi/ProxMenux` (develop)**. ProxDnx is already there: `plugins/proxdnx/` (page `apps`,
  permissions `host:service`, `root`, `monitor:api:read`, port 9973, `version: "/api/public/version"`).
- Commands run as **root** from the plugin folder, must be idempotent, get `PROXMENUX_PLUGIN_ID`,
  `PROXMENUX_MODE`, and (only with `monitor:api:read`) `PROXMENUX_MONITOR_URL` / `_TOKEN` — a
  **read-only** token: "The plugin never gets a token that can change anything; an app that needs
  to write to the Monitor is not possible yet."
- `app.version` endpoint must answer **without sign-in** `{"version":"x.y.z"}`; ports 8006-8008
  reserved; gateway ports from 8100.
- The tab is an **iframe behind an HTTP/1.0 reverse proxy** (Monitor cert, `frame-ancestors`
  rewritten, `X-Frame-Options` dropped). First load carries `?proxmenux_theme=light|dark&
  proxmenux_lang=<code>`; later theme changes arrive as `postMessage({type:"proxmenux:context",…})`.
  Monitor and gateway are the same site (same host, different port), so `SameSite=Lax` cookies work.
- Collector runs in `systemd-run` with `ProtectSystem=strict`, **`ProtectHome=yes`** (nothing under
  `/root` is visible), `PrivateTmp`, `DynamicUser` unless `root` declared, **`PrivateNetwork=yes`**
  unless `network:any` declared (it cannot reach the app on 127.0.0.1 → a readable status *file*),
  ≤256 MB, half a CPU.
- `requires.usb` lists vendor:product ids that gate the install button; `packages` are the Debian
  packages the commands add; `app.data` paths are never deleted.

### 2.4 ProxDnx precedent — what to copy verbatim

Installer (`install.sh`): root check, arch detect, release tarball + **sha256 against
`checksums.txt`, fail closed**, `--binary PATH` for dev builds, `-y`, bootstrap config under
`umask 077` and never overwrite, systemd unit, logrotate, post-install verification, ASCII banner.
Release: `CGO_ENABLED=0 go build -trimpath -ldflags "-s -w -X main.version=…"` for amd64 + arm64,
`softprops/action-gh-release`. CI: vet + `go test -race` + gosec in a separate job. Config
precedence: CLI flags > `PROXDNX_*` env > file > defaults; malformed values refuse startup naming the
variable. Auth: token generated on first start, logged once, `subtle.ConstantTimeCompare` (hash then
compare), 30-day HttpOnly cookie, `/healthz` + `/api/public/version` always open. Dashboard HTML via
`embed.FS`, GET/HEAD only. License AGPL-3.0.

## 3. Proposed architecture

```
 USB 1-3 ──libusb──▶ nutdrv_qx ──shared mem──▶ upsd 127.0.0.1:3493 ──▶ upsmon  (v1.1, optional [Q3])
 (0665:5161, Q1)      (Debian nut-server)           ▲                        └─▶ nutshutdown hook → upsdrvctl shutdown (PVE §2)
                                                      │ LIST VAR ups   (TCP text, 1 round trip per poll)
                                                      ▼
                               ┌──────────────────────── ProxUPS daemon (User=proxups) ───────────────────────┐
                               │  poller ─▶ normalize ─▶ events ─▶ store ─▶ /var/lib/proxups/proxups.db (SQLite WAL) │
                               │                              │                 raw · rollups · events · actions      │
                               │  shed: tiers ─▶ actions ─▶ pve client ── HTTPS 127.0.0.1:8006/api2/json (API token,│
                               │                                                   VM.PowerMgmt on listed guests only)  │
                               │  HTTP 127.0.0.1:9976 ─▶ /api/* (JSON, downsampled server-side) + embedded dashboard │
                               │  status.json (world-readable, for the plugin collector block)                           │
                               └────────────────────────────────────────────────────────────────────────────────┘
                                                    ▲                                                  ▲
                       ProxMenux Monitor gateway :81xx (iframe tab, Hardware page)              browser (standalone)
```

Modules (one interface each, deep rather than pass-through):

| Module | Interface (what callers see) | Notes |
|---|---|---|
| `config` | `Load(path) (*Config, error)` | strict YAML (`yaml.v3` `KnownFields(true)`), defaults, `PROXUPS_*` env, validation; every default asserted in tests |
| `nut` | `List() ([]string, error)`, `Variables(ups) (map[string]string, error)` | in-house ~200-line client on `net/textproto` (no Go NUT library is adoptable) [Q1 ✓]. One `LIST VAR <ups>` per poll; optional `USERNAME`/`PASSWORD`; **never `LOGIN`**; `SetDeadline` 2 s per command; one goroutine owns the connection, reconnect + backoff on any I/O error (upsd sheds idle clients after 60 s); typed errors for `ACCESS-DENIED`/`DATA-STALE`/`DRIVER-NOT-CONNECTED` |
| `normalize` | `ToSample(ups, vars, ts) (Sample, []string /*unknown*/)` | pure; fixtures captured from the real unit; status flags parsed into a set; numeric conversion here, never in the client |
| `events` | `Diff(prev, cur Sample) []Event` | pure; `on_battery`, `on_line`, `low_battery`, `replace_battery`, `comm_lost`, `comm_restored` |
| `store` | `Append(Sample)`, `Latest(ups)`, `Series(ups, var, from, to, maxPoints)`, `Events(from, to)`, `Actions(from, to)`, `StoppedByUs()`, `RecordAction(…)` , `Prune(now)` | SQLite; bucket choice (raw / 1m / 1h) and LTTB downsampling happen inside |
| `shed` | `Observe(Sample) []Decision`, `Restore(…) []Decision` | pure evaluation of the tiers over the sample stream + the persisted shed state (§7b); the executor (`sampler`) turns decisions into `pve` calls |
| `pve` | `Guest(vmid) (Type, Status, error)`, `Shutdown(vmid, timeout) (UPID, error)`, `Stop(vmid)`, `Start(vmid)` | Proxmox API client over `net/http` + `crypto/tls` with the copied CA; `Authorization: PVEAPIToken=…`; polls task UPIDs / `status/current`; no shell-outs |
| `sampler` | `Run(ctx, interval)` | the loop; backoff on errors; state transitions logged at INFO; writes `status.json` atomically each poll |
| `server` | `Handler()` | auth matrix, JSON endpoints, embedded assets, security headers |
| `dashboard` | static `index.html` + vanilla JS + vendored uPlot 1.6.32 (50 KB min, MIT) | no node/npm build; polling `fetch`; theme from CSS variables, chart colors read via `getComputedStyle` and the chart rebuilt on theme change |

CLI flags (ProxDnx convention): `-config`, `-version`, `-check` (one poll, print the variables,
non-zero on failure — the installer's verification step), `-once` (one poll + store + exit),
`-simulate ob|ol|charge=N` (dev/drill: feed a fake sample through the shed path, no NUT needed).

## 4. Data source [Q1 ✓] — NUT server vs direct USB in Go

| | **NUT (upsd on localhost)** — chosen | Direct USB from Go |
|---|---|---|
| Protocol coverage | `nutdrv_qx` ships the Qx dialect probes (`megatec`, `mustek`, `q1`, `voltronic`, `voltronic-qs-hex` seen on this very ID), the cypress transport quirks and the computed values | We would re-implement the HID SET_REPORT transport, the dialect table and the quirks for one unit |
| Reconnects (R1) | Driver closes/reopens the handle itself in 2.8.1; Debian's unit restarts it every 15 s if it dies | We own libusb re-opens, kernel-driver detach, udev |
| Shutdown path | `upsmon` + Debian's `nutshutdown` hook are the proven tools (v1.1) | Safety-critical code we should not write |
| ProxMenux synergy | Monitor Hardware card lights up for free via bundled `upsc` | None |
| Cost | apt `nut-server` (pulls `nut-client`), two more units on the host | None extra |
| Remote UPS (NAS, ProxMenux NUT LXC) | Works by pointing at another `host:port` | Not possible |

Decided: NUT is the data source; ProxUPS is a **pure reader** of it (`LIST`/`GET` need no
authentication on upsd 2.8.1 — reads are anonymous by design, writes/`LOGIN`/`FSD` are not).
The installer provisions NUT on the host when no `upsd` answers on 3493 [Q2 ✓].

## 5. Storage (decided) — SQLite, schema, retention

Dependencies policy (decided 2026-12-14, "keep it simple, trim later"): `modernc.org/sqlite` v1.46.1,
`gopkg.in/yaml.v3` v3.0.1, vendored uPlot 1.6.32 JS in `embed`, LTTB vendored as a file — everything
else stdlib. Measured cost of the SQLite driver: +4.1 MB binary (1.75 → 5.87 MB linux/amd64,
`CGO_ENABLED=0`), 14 compiled packages from 9 modules. Only the SQLite choice is expensive to
reverse (the store layer is written against SQL); yaml.v3 and uPlot are drop-in replaceable later
(ProxDnx's flat parser, SVG-in-Go).

**SQLite** via `modernc.org/sqlite` — pure Go, keeps `CGO_ENABLED=0` + static amd64+arm64 binaries,
single file, WAL. DuckDB (`duckdb-go/v2`) needs CGO, a C++ toolchain per target and a 127 MB static
archive for arm64 — for ≈ 0.5 writes/s. (Go §2–3.)

Toolchain facts that shape the build: on Go 1.24 the newest usable `modernc.org/sqlite` is
**v1.46.1** (SQLite 3.51.2; v1.46.2+ need Go 1.25, v1.60+ need 1.26). 3.51.2 carries the WAL-reset
corruption bug (fixed in 3.51.3) → `db.SetMaxOpenConns(1)` and `GOTOOLCHAIN=local` in CI so a stray
bump fails loudly. DSN: `journal_mode(WAL)`, `synchronous(NORMAL)`, `busy_timeout(5000)` (modernc
has no default), `_txlock=immediate`, `_time_format=sqlite`; store `ts` as INTEGER ms (never
`time.Time` params). `auto_vacuum=INCREMENTAL` must be set before any table exists.

Size at the default 10 s poll (one UPS, ~180 B/row with index):

| Table | Rows/day | Default retention | Rows kept | ≈ Size |
|---|---|---|---|---|
| `samples` (raw) | 8 640 | 7 d | 60 480 | 11 MB |
| `rollup_1m` | 1 440 | 90 d | 129 600 | 23 MB |
| `rollup_1h` | 24 | forever | 8 760 / yr | 1.6 MB / yr |

Schema (proposal — typed columns for what is charted, JSON for the long tail):

```
samples    (ups TEXT, ts INTEGER ms-UTC, charge, runtime_s, batt_v, batt_v_nom, in_v, out_v,
            load_pct, power_w, temp_c, status TEXT /* flags, "OL CHRG" */, extra TEXT /*JSON*/,
            PRIMARY KEY(ups, ts)) WITHOUT ROWID
rollup_1m   (ups, ts /*bucket start*/, n, avg+min+max per numeric, status_seconds TEXT /*JSON: flag→s*/)
rollup_1h   (same shape)
events     (id, ups, ts, kind, detail)          -- derived from status-flag transitions and comm state
actions    (id, ts, vmid, type, name, tier, action /*stop|force_stop|start|restore_skipped*/,
            result /*ok|failed|already*/, reason, task_upid, restored_at)   -- the shed audit trail
ups_meta   (ups, mfr, model, firmware, driver, protocol, first_seen, last_seen)
```

Retention: daily `Prune` (DELETE by `ts` in batches, then `PRAGMA incremental_vacuum`), rollups
written from raw every minute/hour so pruning raw never loses history. Queries for a range pick
the table by `range / maxPoints` and downsample with LTTB (vendored 102-line MIT `dgryski/go-lttb`)
to ≤ ~1 000 points, `null` for missing polls. `actions` rows are kept forever (a few per outage).

## 6. Configuration (proposal)

`/etc/proxups/config.yaml` (0600, bootstrapped by the installer, never overwritten) — **not under
`/root`**, so the plugin collector and a non-root daemon can read it (R4).

```yaml
ups:                               # one entry per UPS; the daemon polls each
  - name: ups                      # UPS name on the NUT server ("ups" is what the Monitor's upsc card expects)
    host: 127.0.0.1:3493           # upsd address (any reachable NUT server works)
    username: ""                   # only when upsd requires auth (it does not for reads by default)
    password_file: ""              # 0600 file with the password, re-read each poll (no secrets in YAML)
poll_interval: 10s                 # a status cadence: ups.status refreshes every 2 s (pollinterval), full values every 30 s (pollfreq) (R10)
listen: 127.0.0.1:9976
api_token: ""                      # "" = generated on first start and logged; "none" = open (loopback only)
data_dir: /var/lib/proxups
retention: { raw: 168h, minute: 2160h }   # 7 d / 90 d; hour rollups are kept forever
log_file: /var/log/proxups/proxups.log

# Power tiers (§7b). Absent = feature off. dry_run logs what would happen and touches nothing.
tiers:
  dry_run: true
  restore_after: 120s              # continuous on-line time before guests ProxUPS stopped are started
  shutdown_timeout: 180s           # graceful shutdown wait per guest
  # force_after: 300s              # optional: hard-stop a guest that ignored the shutdown
  - name: media                   # evaluated in list order, each fires once per outage
    trigger: { on_battery_for: 60s }
    guests: [101, 102, 103]          # placeholders — real guest lists are per-host configuration
  - name: heavy
    trigger: { on_battery_for: 300s, charge_below: 50 }
    guests: [201, 202, 203]
```

Precedence: flags > `PROXUPS_*` env > file > defaults; unknown keys refuse startup (typo guard).

## 7. HTTP API and dashboard

| Endpoint | Auth | Purpose |
|---|---|---|
| `GET /healthz` | open | liveness (installer + future plugin `health`) |
| `GET /api/public/version` | open | `{"version":"x.y.z"}` — plugin contract |
| `POST /api/login` | token | session cookie (30 d, HttpOnly, SameSite=Lax, Secure iff TLS) |
| `GET /api/status` | session | per UPS: latest variables, status flags, `stale` (last sample age), model, driver, protocol, daemon version, poll interval; **shed state**: armed/active tier, guests stopped by ProxUPS, dry-run flag |
| `GET /api/series?ups&var&from&to&points` | session | downsampled `{t,v[]}` for one chart, gaps as `null` (never interpolate across a comm loss) |
| `GET /api/events?from&to` | session | event list for the timeline |
| `GET /api/actions?from&to` | session | the shed audit trail (`actions` table) |
| everything else | — | 404/405 (Go 1.22 method mux patterns); GET/HEAD only — **no mutation endpoints** |

Dashboard (single page, served from `embed.FS`): header card (status badge, charge %, runtime,
load, input V, model), charts (charge %, battery V, input V, output V, load %, runtime), range
selector (1 h / 24 h / 7 d / 30 d / all), events timeline, **load-shedding panel** (tier states,
guests stopped by ProxUPS, action log, dry-run banner), amber `stale` banner when the last sample
is older than 3× poll interval. JS polls every `poll_interval`, pauses when the tab is hidden,
talks only to same-origin `/api/*`. Theming: colors from CSS variables; initial theme from
`?proxmenux_theme`, later `proxmenux:context` messages (`event.origin` checked); falls back to
`prefers-color-scheme`. Headers as ProxDnx (`X-Frame-Options: DENY`, CSP with `frame-ancestors
'none'`) — the gateway drops/rewrites both for the tab, so the standalone page stays un-framable.

## 7b. Power tiers — load shedding (decided, round 2)

Goal: stretch the UPS runtime during an outage by stopping guests in a configured order, and bring
back exactly what ProxUPS stopped once wall power has been stable for a while. **The host itself
stays `upsmon`'s job (v1.1).** Nothing here touches the UPS. Tiers bind to the first configured UPS
unless a tier names another with `ups:`.

**Control path [Q11]** — Proxmox API, not ProxMenux, not `qm`/`pct`:
- `https://127.0.0.1:8006/api2/json`, TLS verified against a copy of `/etc/pve/pve-root-ca.pem`
  (original is `root:www-data 0640`), `Authorization: PVEAPIToken=proxups@pve!proxups=<secret>`,
  secret in `/etc/proxups/pve-token` (0600 `proxups`).
- Privilege-separated API token created by the installer (`proxups@pve!proxups`) that holds a
  dedicated role `ProxUPS-Power` = `VM.PowerMgmt` + `VM.Audit`, granted on `/vms/<vmid>` for the
  configured guests only (PVE ACLs are role-based — `docs/external/pve-api-guest-power.md` §2).
  Nothing else. Uninstall revokes it.
- Why not the Monitor API: the plugin contract hands out **read-only** tokens ("an app that needs
  to write to the Monitor is not possible yet"). Why not `qm`/`pct`: they need root, and API calls
  record `vzshutdown`/`qmshutdown` tasks — which ProxMenux's OCI watchdog respects (never undoes a
  requested stop) and which show up in the PVE task log for the user.

**Model [Q10]**:
- A **tier** = `name` + `trigger` + `guests` (vmids). Tiers are evaluated in list order; each tier
  fires **once per outage** (an outage = from `on_battery` until the restore completes).
- Trigger — every listed condition must hold: `on_battery_for` (continuous `OB`), `charge_below`
  (%), `runtime_below` (s, only when the UPS reports runtime), `load_above` (%).
- Tiers evaluate **only while the UPS is on battery**. Stale samples, comm loss, `CAL`, `FSD`
  never trigger anything: the on-battery timer counts fresh `OB` samples only and freezes otherwise.
- Debounce: a trigger must hold for `for` (default 30 s) of fresh samples before the tier fires —
  a sub-30 s OB blip from the USB link (R1) is ignored.
- `battery.charge` is a voltage guess on Q1 (R2): prefer time-on-battery tiers; use `charge_below`
  only as a second gate.

**Actions [Q12]**:
- Stop = graceful `POST /nodes/<node>/{qemu|lxc}/<vmid>/status/shutdown` with `timeout`
  (`shutdown_timeout`, default 180 s), then wait on `status/current` until stopped;
  `force_after` (optional, default never) issues `status/stop`. Guests that are already stopped are
  skipped and **not** recorded as ours.
- Order: tiers in list order; within a tier reverse `startup order=`, then name; sequential.
- Every call is recorded in `actions` (vmid, tier, action, result, task UPID) and logged at INFO.
- Restore: when the UPS has been continuously on line for `restore_after` (default 120 s) and no
  tier is armed, start the guests ProxUPS stopped — in `startup order=` with `up=` delays — and
  treat "already running" as success (after a host reboot `pve-guests` may have started them first).
  Restore is idempotent across daemon restarts: the set lives in `actions`, not in memory.
- Never: touch a guest not listed in a tier; start a guest ProxUPS did not stop; act on an HA
  resource (config validation refuses vmids present in `/etc/pve/ha/resources.cfg`); act on the
  host itself; act on anything while the sample is stale.

**Safety defaults [Q13]**: feature off unless `tiers:` exists; `dry_run: true` by default — the
daemon logs every decision ("would stop 102 (example-vm): tier media") and touches nothing; flipped to
`false` after one controlled test. `-simulate ob|ol|charge=N` feeds a fake sample through the shed
path for a drill without pulling the plug. Startup validation via the API: every listed vmid must
exist and answer `status/current` (403 → loud error naming the missing `VM.PowerMgmt`).

**Interplay with v1.1 `upsmon`**: tiers stop guests early (runtime ↑); `upsmon` shuts the host at
low battery; after AC return the UPS restarts the host (BIOS "power on after AC loss"), `pve-guests`
starts the `onboot: 1` guests, and ProxUPS's restore only touches guests still stopped and recorded
as ours (e.g. `onboot: 0` ones). Documented, not special-cased.

## 8. ProxMenux plugin package (`plugin/proxups/`, PR to `MacRimi/ProxMenux` develop)

```json
{
  "schema": 1, "id": "proxups", "name": "ProxUPS",
  "version": "1.0.0",
  "description": "History and charts of your UPS on the Proxmox host, with load shedding: battery, input, load and events from NUT, and guests stopped and restarted by tier during an outage.",
  "author": "macedot", "license": "AGPL-3.0", "homepage": "https://github.com/macedot/ProxUPS",
  "monitor_api": ">=1 <2", "products": ["pve"], "architectures": ["amd64", "arm64"],
  "page": "hardware", "area": "node",
  "permissions": ["host:service"],
  "packages": ["nut-server"],
  "app": {
    "runtime": "host", "port": 9976, "modes": ["standalone"],
    "install": ["app/install.sh"], "update": ["app/install.sh", "--update"],
    "uninstall": ["app/install.sh", "--uninstall"],
    "version": "/api/public/version",
    "data": ["/etc/proxups", "/var/lib/proxups"]
  },
  "collector": {"command": ["collector/status.py"], "interval": 60, "timeout": 15},
  "contributes": [
    {"type": "block", "id": "shedding", "title": "shedding.title", "layout": [
      {"piece": "badge", "label": "shedding.state", "value": "shed_state"},
      {"piece": "key_value", "items": [
        {"label": "shedding.dry_run", "value": "dry_run", "format": "boolean"},
        {"label": "shedding.stopped", "value": "stopped_by_proxups"},
        {"label": "shedding.last_action", "value": "last_action"}]},
      {"piece": "status_list", "rows": "tiers"}
    ]}
  ]
}
```

- `app/install.sh` runs ProxUPS's own installer from `raw.githubusercontent.com/macedot/ProxUPS/main`
  (ProxDnx pattern), after: installing missing packages and recording them in
  `/etc/proxups/.proxmenux-packages` so `--uninstall` removes only those; checking that 3493 and 9976
  are free (or already ours); detecting the UPS bridge with `lsusb` and picking the driver from the
  vendor table. `--uninstall` runs ProxUPS's uninstaller (which revokes the PVE API token) and
  removes the recorded packages.
- **No `root` permission**: the daemon runs as `User=proxups` (TCP to upsd, HTTPS to the PVE API,
  `/var/lib/proxups`). Commands run as root anyway.
- **No `requires`** [Q7 ✓]: a USB-id gate would hide the plugin from anyone with a network NUT
  server or an unlisted UPS.
- **One Hardware-page block** [Q14]: "UPS load shedding" — tier states as a status list, guests
  stopped by ProxUPS, last action, dry-run badge — read from `status.json` by a ~40-line Python
  collector (no network, no DB, no root).
- The source of truth for the package lives in this repo under `plugin/proxups/`; the PR copies it.

## 9. Installer, NUT provisioning, PVE token, systemd unit

`install.sh` (ProxDnx shape) plus a NUT step and a PVE step:

1. Ports: refuse if 3493 is held by something that is not NUT; if NUT already answers there, skip
   provisioning and configure ProxUPS as a client (R8). If the UPS bridge is claimed by an LXC
   passthrough (ProxMenux USB passthrough / usbip), say so and stop.
2. Packages: `nut-server` (pulls `nut-client`) — recorded for the plugin's uninstall [Q8 ✓].
3. Detect the UPS: `lsusb` → vendor:product table (`0665→nutdrv_qx`, `06da→nutdrv_qx`,
   `0001→nutdrv_qx`, `0f03→nutdrv_qx`, default `usbhid-ups`, as ProxMenux does); two identical
   units → `busport`. Write `/etc/nut/ups.conf` (`[ups] driver=… port=auto vendorid=… productid=…
   desc="UPS"`), `/etc/nut/upsd.conf` (`LISTEN 127.0.0.1 3493` — explicit), `/etc/nut/nut.conf`
   (`MODE=netserver` in v1; `server` when upsmon is configured in v1.1). Back up any existing file
   first; never print passwords; the NUT user (v1.1) is generated by the installer and written to
   `/etc/nut/upsd.users` (root:nut 0640). Leave Debian's udev rule and `nut-driver@.service`
   alone — they already do the right thing (R9 resolved). Refuse if `/etc/killpower` exists (R17).
4. `systemctl enable --now nut-driver-enumerator.path nut-server.service` (the enumerator creates
   `nut-driver@ups.service` from `ups.conf`), then `proxups --check` as the verification (prints
   the variables the unit really exposes — the first thing the user sees).
5. **PVE API access** [Q11]: copy `/etc/pve/pve-root-ca.pem` → `/etc/proxups/pve-root-ca.pem`
   (`0640 proxups:proxups`, refreshed on every install run — the CA can rotate via
   `pvecm updatecerts`); create user `proxups@pve` and privilege-separated token
   `proxups@pve!proxups` if missing, write the secret straight into `/etc/proxups/pve-token`
   (`0600 proxups`, never echoed); create the role `ProxUPS-Power` (`--privs "VM.PowerMgmt,VM.Audit"`)
   and `pveum acl modify /vms/<vmid> --tokens 'proxups@pve!proxups' --roles ProxUPS-Power` for the
   vmids in `config.yaml` (idempotent; a missing grant for a newly added guest surfaces as a loud
   daemon error and is fixed by re-running the installer). Uninstall: `pveum user tokenremove`,
   remove the ACLs, the user and the role (`docs/external/pve-api-guest-power.md` §2).
6. `proxups.service`: `User=proxups`, `ProtectSystem=strict`, `ReadWritePaths=/var/lib/proxups
   /var/log/proxups`, `PrivateTmp`, `NoNewPrivileges`, `MemoryDenyWriteExecute`, empty
   `CapabilityBoundingSet`, `RestrictAddressFamilies=AF_INET AF_INET6`, `After=nut-server.service
   pveproxy.service` (`Wants`, not `Requires`: a remote upsd is valid; the API is only needed when
   tiers exist).

`uninstall.sh`: stop and remove the unit, binary, user, logrotate, PVE token/ACLs; leave
`/etc/proxups` and `/var/lib/proxups`; **leave NUT installed and configured** unless the plugin
recorded it as plugin-installed (then remove it) [Q8 ✓].

## 10. Repository layout [Q6 ✓], CI, release

`cmd/proxups/main.go` + `internal/{config,nut,store,shed,pve,sampler,server}/`, `dashboard/`
(embedded), `plugin/proxups/` (plugin package incl. `collector/status.py` + `lang/`),
`deploy/proxups.service`, `install.sh`, `uninstall.sh`, `examples/config.example.yaml`, `Makefile`,
`.github/workflows/{test,release}.yml`, `LICENSE` (AGPL-3.0), `GLOSSARY.md`, `docs/adr/`,
`docs/research/`. CI: vet + race tests + gosec (separate job), `GOTOOLCHAIN=local`, Go 1.24.
Release on `v*` tags: amd64 + arm64 tarballs + `checksums.txt`.

## 11. Security model (to be stated in the README like ProxDnx)

- Daemon unprivileged (`proxups`), loopback-only by default; non-loopback bind logs a loud warning
  and requires `api_token`.
- Token auth as in ProxDnx (hash-then-compare, length-leak-free, 30-day cookie); `/healthz` and
  `/api/public/version` open. **No mutation endpoints**: the dashboard never triggers an action.
- Read-only headers: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, restrictive CSP
  (`default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'self'; base-uri 'none'`)
  — the plugin gateway drops `X-Frame-Options` and rewrites `frame-ancestors` for the tab.
- No shell-outs in the daemon; no writes outside `data_dir`/`log_file`; atomic writes with temp +
  rename; secrets (NUT password, PVE API token) live only in 0600 files, never in YAML, logs or argv.
- NUT: `upsd` listens on `127.0.0.1` only (reads are anonymous on whatever it listens on);
  ProxUPS never authenticates as an `upsmon`/`admin` user.
- **PVE API**: least-privilege token (role `ProxUPS-Power` = `VM.PowerMgmt` + `VM.Audit`, on the listed guests only),
  TLS verified against the cluster CA copy, fixed base URL, per-request timeout, response size cap,
  no redirects; every action audited in `actions` + the PVE task log; the daemon's write surface is
  exactly the configured guests.

## 12. Risks and possible issues

| # | Issue | Severity | Mitigation / open item |
|---|---|---|---|
| R1 | **USB bridge re-enumerates every 5 min 28 s on the dev host** (cause undocumented). Under NUT the driver survives it (3 s gaps, `driver.state=reconnect.*`), but 2.8.1 lacks the 2.8.6 fixes for the bridge's **reply-desync (8-report buffer)** and **`-EOVERFLOW` wedge** bugs — both reported on this ID — so the link can go stale for long stretches until the driver is restarted. **With `upsmon`:** a comm loss while the UPS was last seen `OL` only warns (COMMBAD/NOCOMM) and never shuts the host down; while last seen `OB` the *first* failed poll marks it critical → immediate shutdown/power-off. A flaky link cannot cause a shutdown while mains is present; it only shortens an outage's runway (fail-safe, not dangerous). | high | Spike first (T0): run `nutdrv_qx` on the dev host for 24 h, count stale periods, watch for the desync/overflow signatures; if 2.8.1 wedges, a `nut-driver@ups` watchdog (restart after N min stale) or NUT ≥ 2.8.6 from source becomes a T0 decision [Q4 ✓]. Daemon: `comm_lost`/`comm_restored` events, gaps as `null`, stale banner. upsmon only in v1.1 [Q3 ✓]. |
| R2 | **Unknown UPS brand**: `INNO TECH` is the bridge, not the maker; dialect auto-detected (`megatec`/`mustek`/`q1`/`voltronic`…). `battery.charge` is **computed** from voltage (linear guess, "not reliable under load"), `battery.runtime` is not reported unless `runtimecal` is set, `ups.load`/`ups.temperature` are "bogus in some models"; `I` often goes unanswered on these bridges. | medium | Store and chart **voltage** alongside %; treat `charge`/`runtime` as estimates (label them); T0 validates values against the unit's panel and pins `protocol=`/`novendor`/`norating` if autodetect misfires. |
| R3 | **Shutdown ordering**: stock Debian/PVE is already guests-first / UPS-last (`nut-monitor.service` has no `ExecStop`; `upsdrvctl shutdown` runs from the `nutshutdown` hook after all units stop). The race exists only if someone adds `ExecStop=upsdrvctl shutdown` (a forum "fix"). Other caveats: `stopall` worst case (≤180 s per order-group) must fit `battery.runtime` at LB; Q1 `shutdown.return` sends `S.5R0003` (off after 30 s, on 180 s after mains returns — early firmware never returns with `R0001/2`); some 0665:5161 units silently ignore `shutdown.*` (#3535) → host never restarts on AC return; BIOS must be set to "power on after AC loss". | high (v1.1 only) | Out of v1 [Q3 ✓]; v1.1 per PVE §3/§5: keep the stock hook, `Before=pve-guests.service` for anything that must stop after the guests, `POWERDOWNFLAG /run/nut/killpower`, `LISTEN 127.0.0.1 3493`, then `upsdrvctl -t shutdown` dry run → `upsmon -c fsd` drill → restart upsd (FSD is latched). |
| R4 | Plugin collector sandbox has `ProtectHome=yes` and `PrivateNetwork=yes` → nothing under `/root` is visible and the app on 127.0.0.1 is unreachable. | low | ProxUPS uses `/etc/proxups` + `/var/lib/proxups` and writes a world-readable `status.json` for the block. |
| R5 | Plugin gateway is an HTTP/1.0 proxy without `Upgrade` → no WebSocket, SSE unreliable. | low | Polling only; server-side downsampling keeps responses small. |
| R6 | Session cookie inside the iframe: `SameSite=Lax` works only because Monitor and gateway are the **same site** (same host, different port). | low | Document; same pattern as the ProxDnx tab which already works. |
| R7 | Two UPS cards on the Hardware page (Monitor `upsc` card + ProxUPS tab/block). | cosmetic | The block shows only shedding state (no duplicate voltage/charge numbers) [Q14]. |
| R8 | Port 3493 already served (ProxMenux **NUT Server** OCI app, a Synology, another install) or the USB device claimed by an LXC passthrough → the host driver cannot open it (`LIBUSB_ERROR_BUSY` is fatal). | medium | Installer: if 3493 answers, become a client; if the device is claimed by a CT, say so and stop. |
| R9 | hid-generic owns the device; libusb must detach it; udev permissions. | resolved | Debian's `nut-server` ships `62-nut-usbups.rules` (`0665:5161` → `MODE=664 GROUP=nut`); the driver starts as root, opens the device, then drops to `nut`. libusb auto-detaches the kernel driver and re-attaches it on exit. No custom rules. |
| R10 | Poll faster than the driver → repeated samples; `ups.status` refreshes every `pollinterval` (2 s) but full variables only every `pollfreq` (30 s). | low | `poll_interval` 10 s is a status cadence; document that voltages/load update every 30 s unless `pollfreq` is lowered (T0 measures whether the bridge tolerates it). |
| R11 | DB on the root FS, WAL growth, disk full after months. | low | Retention + incremental vacuum (§5); sizes are tens of MB. |
| R12 | The plugin system is **unreleased** (develop only): the plugin PR cannot ship until ProxMenux ships "ProxMenux plugins". | low | Standalone installer is the primary path in v1; the plugin package is ready when the contract lands. |
| R13 | Secrets on command lines trip your approval gate (memory: ProxDnx). | process | Installer generates the NUT password and the PVE token itself and writes files; nothing secret in argv or output. |
| R14 | arm64 release matrix: DuckDB would break `CGO_ENABLED=0` cross-builds; `modernc.org/sqlite` > v1.46.1 would silently pull Go 1.25/1.26 via `GOTOOLCHAIN=auto`. | low | SQLite pinned at v1.46.1; `GOTOOLCHAIN=local` in CI; re-pin when CI moves to Go 1.25+. |
| R15 | Deploy chain forgetting the `go:embed` build step → stale assets (go-daemon-service rule). | process | Deploy = build on the dev host + `grep -ac <marker> binary` + restart + `--check`. |
| R16 | Power failure mid-write: SQLite WAL survives (`synchronous=NORMAL` may roll back the last txn — fine for metrics); half-written `status.json` avoided by temp+rename. **The shed state must survive a daemon crash mid-outage** — it lives in `actions`, never only in memory. | low | Standard. |
| R17 | PVE 9 pitfalls from the research: upsd's default `::1` bind when IPv6 is disabled (the dev host has IPv6 on, but be explicit), a stale `/etc/killpower` flag from an earlier shutdown, `.dpkg-old` configs after a NUT upgrade. | low | `LISTEN 127.0.0.1 3493`; installer refuses to proceed if `/etc/killpower` exists. |
| R18 | **False "on battery"**: a USB glitch or a driver status desync could flip `OB` for one poll and stop guests on healthy mains. | high | Tiers evaluate only on fresh samples, need `OB` for a continuous `for` window (default 30 s), and each tier has its own `on_battery_for`; `dry_run` on by default; `-simulate` for drills. |
| R19 | **Stale data mid-outage**: the USB link dies while on battery → no new samples. | medium | No new stops on stale data (conservative: nothing happens on unknown state); the on-battery timer freezes; v1.1 `upsmon` covers the endgame (first failed poll while `OB` → critical). Surfaced as `comm_lost` event + stale banner. |
| R20 | **Charge estimate errors** (R2) make `charge_below` tiers fire early or late. | medium | Prefer time-on-battery tiers; `charge_below` as a second gate only; the dashboard labels charge/runtime as estimates. |
| R21 | **Restore storm**: starting many guests at once spikes CPU/IO and the UPS load right after an outage. | low | Start in `startup order=` with `up=` delays, sequentially; `restore_after` stability window (default 120 s). |
| R22 | **A guest ignores graceful shutdown** (hung VM). | medium | `shutdown_timeout` then failure recorded; `force_after` opt-in for hard stop; restore still starts it later. |
| R23 | **PVE token leakage** = ability to stop/start the listed guests. | medium | 0600 file, least-privilege ACL, revoked on uninstall; token appears nowhere else (no logs). |
| R24 | **Double start after a host reboot**: `pve-guests` already started the `onboot: 1` guests before ProxUPS's restore runs. | low | "already running" = success; restore only touches guests recorded as stopped by ProxUPS. |
| R25 | **ProxMenux OCI watchdog** restarting a container ProxUPS stopped. | resolved | It never undoes a requested stop (checks `vzshutdown`/`vzstop` tasks); stops go through the PVE API, never by killing processes. |
| R26 | **CA copy goes stale** after `pvecm updatecerts` rotates the cluster CA → API calls fail with x509 errors. | low | Installer refreshes the copy on every run; the daemon logs the x509 cause and the fix. |
| R27 | **HA resources**: a guest in `/etc/pve/ha/resources.cfg` would be restarted by the HA manager. | low | Config validation refuses HA vmids (none on the dev host). |
| R28 | **Tier lists a non-existent vmid, a duplicate across tiers, or a guest without `VM.PowerMgmt`**. | low | Startup validation via the API (exists, type, readable); duplicates refuse startup. |

## 13. Testing seams (to confirm before any test is written)

1. `nut.Client` ↔ **fake upsd** in-process (`net.Listen("127.0.0.1:0")` speaking the text protocol:
   `BEGIN LIST VAR … / VAR ups name "value" / END LIST VAR`, `ERR DATA-STALE`, `ERR ACCESS-DENIED`,
   idle disconnect); fixtures are literal transcripts captured from the dev host in T0.
2. `store` ↔ real SQLite in a temp dir (no mocking of the DB); table tests over `Append/Series/
   Events/Actions/RecordAction/Prune` with fixed timestamps.
3. `normalize` / `events` — pure functions, table tests with the same fixtures (status-flag parsing
   and numeric conversion are where the bugs will be).
4. `shed` — pure evaluation over **sample sequences** (table tests): blip < `for` ignored, stale
   freezes timers, tier fires once per outage, restore only after `restore_after` of continuous
   `OL`, restore set == guests stopped by ProxUPS, HA/duplicate vmids refused; state reload from
   `actions` after a simulated crash.
5. `pve` ↔ **fake PVE API** (`httptest` + TLS): token header, 403 mapping, `shutdown` → UPID →
   `status/current` polling → stopped, "already running" on start, timeouts.
6. `server` — `httptest`: auth matrix (open / token / rejected), bucket selection, LTTB point cap,
   gaps, security headers, method checks (405), no mutation routes.
7. Installer — `bash -n` + `shellcheck` in CI; behavior verified on the dev host (target host is the gate).

## 14. Provisional tracer-bullet tickets (refined into the tracker by `/to-tickets` after the grill)

| # | Ticket | Blocked by | Delivers |
|---|---|---|---|
| T0 | **Spike on the dev host**: `apt install nut-server`, `ups.conf` `[ups] driver=nutdrv_qx port=auto vendorid=0665 productid=5161`, `MODE=netserver`, `LISTEN 127.0.0.1 3493`, start driver + upsd; observe 24 h (`upsc ups`, `driver.state`, stale periods, dmesg); `upsdrvctl -t shutdown` dry run only; write `docs/research/spike-the dev host-nut.md` (dialect, variable set, disconnect behaviour under polling, desync/overflow signatures, maker via `upsc ups ups.mfr`/`device.mfr`) | [Q4 ✓] | Facts that de-risk R1/R2/R9 and the fixture corpus |
| T1 | Scaffold: module, `cmd/`, `internal/`, Makefile, CI (vet/race/gosec, `GOTOOLCHAIN=local`), release workflow, LICENSE, README stub, GLOSSARY | — | A green CI on an empty daemon |
| T2 | Config package (incl. `tiers`) + `examples/config.example.yaml` | T1 | Strict config with every default asserted |
| T3 | NUT client + fake-upsd harness + fixtures from T0 → `proxups -check` prints variables on the dev host | T0, T2 | First vertical slice, demoable |
| T4 | Store: schema (incl. `actions`), `Append`, `Latest`, `Series` (buckets + LTTB), `Events`, `Actions`, `Prune` | T1 | History survives restarts |
| T5 | Sampler loop + events + `-once` + `status.json`; service installed on the dev host and collecting | T3, T4 | Data flowing on the real host |
| T6 | HTTP API + auth + public version + healthz | T4 | `/api/status`, `/api/series`, `/api/events`, `/api/actions` |
| T7 | Dashboard page (header, charts, ranges, events, stale banner, theme) | T6 | The user-visible product |
| T8 | Installer + uninstaller + systemd unit + NUT provisioning + PVE token/ACL/CA copy + logrotate | T5, T7 | `curl \| bash` on a clean host |
| T9 | Plugin package `plugin/proxups/` (+ `collector/status.py`, block, lang) + README + PR to ProxMenux develop | T8, T13 | Tab + shedding block in the Monitor |
| T10 | Docs: README (install, config, security model), config example, runbook reference in the homelab skill | T8, T13 | Users can install and trust it |
| T11 | (v1.1) `upsmon` shutdown integration with Proxmox ordering + pull-the-plug drill | T8, [Q3 ✓] | Host survives an outage and comes back |
| T12 | `pve` client + fake PVE API (TLS `httptest`): token auth, `status/current`, `shutdown`→UPID→stopped, `stop`, `start`, 403/x509/timeout mapping; `proxups -check-pve` lists the configured guests and their permissions | T2 | A verified, least-privilege control path |
| T13 | `shed`: tier evaluation + executor + restore + `actions` audit + `-simulate` (dry-run default); dashboard shedding panel + `status.json` fields | T5, T12 | Tiers stop guests in a simulated outage and restore them — logged, nothing touched |
| T14 | Live drill on the dev host: `dry_run: false` with a throwaway guest, `-simulate ob`, watch the PVE task log, then `ol` → restore; flip back to dry-run until a real outage or a pull-the-plug test | T13, T8 | Proof the feature behaves on the real host |

## 15. Open decisions

None. Round 1 **decided (yes for all, 2026-12-14)**: Q1 NUT as the only source · Q2 installer
provisions NUT only when 3493 is silent · Q3 v1 monitoring only, `upsmon` in v1.1 · Q4 spike on
the dev host · Q5 keep the three dependencies · Q6 `cmd/`+`internal/` layout · Q7 Hardware tab,
`host:service` only, no `requires.usb` · Q8 `nut-server` only, uninstall keeps a pre-existing NUT ·
Q9 10 s · raw 7 d · 1-min 90 d · 1-h forever · `127.0.0.1:9976` · `/etc/proxups` + `/var/lib/proxups`.
Round 2 **decided (yes for all, 2026-12-14)**: Q10 tiers fire once per outage, only on battery,
30 s debounce · Q11 control through the PVE API with a scoped token · Q12 graceful shutdown, restore
only what ProxUPS stopped after a 120 s stability window · Q13 `dry_run` by default + `-simulate` ·
Q14 dashboard shedding panel + one Hardware-page block. Decisions that are hard to reverse are
recorded in `docs/adr/0001…0003`.

Open, not design: the guest lists in the example `tiers:` of §6 are placeholders — the real ones
are configuration for the dev host.

## 16. Out of scope for v1

Notifications/webhooks, Prometheus `/metrics`, cluster or multi-host views, HA resources, an LXC/OCI
runtime, the Monitor's planned `integrated` sign-in, editing NUT settings from the UI, **manual guest
controls in the dashboard** (the PVE UI does that), **stopping the host itself** (`upsmon`, v1.1),
**sending any command to the UPS** (test, beep, shutdown), DuckDB.
