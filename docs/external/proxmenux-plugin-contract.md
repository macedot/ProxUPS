# External notes: the ProxMenux Monitor plugin contract (annotated)

> **Provenance.** Digest of `plugins/README.md` (the spec), `AppImage/scripts/plugins.py` (the
> validator — what it rejects is the truth), `plugin_collector.py`, `plugin_gateway.py`,
> `plugin_access.py` and `plugins/proxdnx/` (the known-good host-web-app example) of
> **MacRimi/ProxMenux, branch `develop`, commit `e881fd5` (2026-12-14)**. The plugin system is not
> in the `main` release 1.2.9 (its Menux tab shows "ProxMenux plugins: Coming soon").
> This file is an annotated copy so ProxUPS can be built without re-reading the ProxMenux repo;
> re-fetch and diff before publishing the plugin PR:
>
> ```bash
> git clone -q --depth 1 https://github.com/MacRimi/ProxMenux "$TMPDIR/pmx" && cd "$TMPDIR/pmx"
> git fetch -q --depth 1 origin develop
> git archive FETCH_HEAD plugins AppImage/scripts | tar -x -C "$TMPDIR/pmx-plugins"
> ```

## 1. What a plugin is

A plugin adds something another project develops to ProxMenux Monitor: **(a)** a web app shown in a
tab of a Monitor page, **(b)** a service that runs on the host, **(c)** blocks of information in a
Monitor page. The app stays its developer's: they maintain, release and decide how it works.
ProxMenux installs it from the Catalog (Menux tab → ProxMenux plugins), shows it where it
belongs, keeps it up to date and uninstalls it. A new plugin, or a new version, arrives as a
**pull request to `MacRimi/ProxMenux` targeting `develop`** that adds `plugins/<id>/`.

ProxUPS uses (a) + (b) + (c): a host daemon with a web dashboard as a tab of the **Hardware** page
plus one "UPS load shedding" block.

## 2. Folder layout

```
plugins/<id>/
  plugin.json        the manifest (validated by plugins.py)
  icon.svg           optional, ≤ 65 536 bytes (ICON_MAX_BYTES), shown as an image only
  app/               the commands that install, update and uninstall the app
  collector/         the program that reads the data of its blocks
  lang/<code>.json   texts of its blocks, per language (en, es, de, fr, it, pt, ru, sk, sv)
  README.md          what the plugin does and what it installs
```

No symlinks or special files. `.sh` runs with `/bin/bash`, `.py` with `/usr/bin/python3`
(`PYTHONDONTWRITEBYTECODE=1`); executable bits are preserved but not required.

Installed plugins live in `/usr/local/share/proxmenux/plugins/<id>/` (`PLUGINS_DIR`); state in
`state.json` there.

## 3. `plugin.json` — fields and validator limits

| Field | Required | Rule (validator) | Notes |
|---|---|---|---|
| `schema` | yes | `== 1` | |
| `id` | yes | `^[a-z0-9][a-z0-9-]{1,47}$`, must equal the folder name; `official` and `repositories` reserved | ProxUPS: `proxups` |
| `name` | yes | text ≤ 64 chars | Catalog card title |
| `version` | yes | text ≤ 32 chars | version of the **package** (semver, starts at `1.0.0`); raise only when the folder changes → the Catalog offers an update |
| `description` | no | ≤ 300 chars | Catalog card text |
| `author`, `license`, `homepage` | no | | shown in the Catalog sheet |
| `screenshots` | no | ≤ 10 items, each `^https://[^\s"'<>]{1,500}$` | cited under the image (`raw.githubusercontent.com` → cites the repo, else the site) |
| `monitor_api` | yes | a range expression such as `">=1 <2"` that includes the Monitor's `MONITOR_API = 1` | |
| `products` | yes | list, non-empty, of `pve` / `pbs` | a server of another product does not list the plugin |
| `architectures` | yes | list, non-empty, of `amd64` / `arm64` | |
| `page` | yes | one of `overview, apps, storage, network, hardware, vms, backup, logs, datastores` | ProxUPS: `hardware` |
| `area` | yes | one of the permission areas: `general, apps, guests, node, backup, logs` (PBS: `datastores, tasks`) | users whose profile lacks the area do not see the tab; ProxUPS: `node` |
| `permissions` | no | list of `host:service`, `root`, `network:any`, `monitor:api:read`, `read:<path>`, `monitor:read:<x>`, `exec:<x>` | shown before install; `host:service` and `root` make the administrator **type the plugin id** to confirm |
| `packages` | no | Debian package names `^[a-z0-9][a-z0-9.+-]{0,62}$` | shown before install; the commands must install only these and only when missing |
| `requires` | no | `label` (≤ 100 chars, required) plus any of `dmi_vendor`, `dmi_product` (substrings of DMI vendor/product), `usb` (`^[0-9a-f]{4}:[0-9a-f]{4}$`) | gates the install button; every key must match, within a key any value. ProxUPS has **none** (a UPS class may be networked or unlisted) |
| `app` | no | see §4 | |
| `collector`, `contributes` | no | see §6 | |

## 4. `app` — the app the plugin installs

| Field | Rule | Notes |
|---|---|---|
| `runtime` | `host` today (`lxc` planned; `vm` planned) | |
| `port` | int 1–65535, not 8006/8007/8008 (`RESERVED_PORTS`) | the app's web port; omit for a service without web UI (then no address, no tab) |
| `modes` | non-empty list of `standalone` / `integrated` | `integrated` (sign in with the Monitor session) is planned; only `standalone` works today |
| `install` / `update` / `uninstall` | a list: program path **relative to the plugin folder** + args | run as root, from the plugin folder, in the Catalog terminal |
| `version` | path (leading `/`) of an endpoint answering **without sign-in** `{"version":"x.y.z"}` (other keys ignored) | fetched over `127.0.0.1:<port>` with a 2 s timeout; the Monitor shows this as the installed app version |
| `health` | path | reserved for a later Monitor version |
| `data` | list of absolute paths | shown before install/uninstall; **never deleted** by uninstall |

## 5. Commands — semantics the scripts must honor

- Run as **root**, cwd = the plugin folder, with `PROXMENUX_PLUGIN_ID`, `PROXMENUX_MODE`
  (`standalone`) and — only when `monitor:api:read` is declared — `PROXMENUX_MONITOR_URL` and
  `PROXMENUX_MONITOR_TOKEN` in the environment (never in the browser).
- Exit code `0` = success. After a failed install/update, or a terminal closed early, the sheet
  offers to run it again → **every command must be safe to run twice**.
- `update` runs only when the package `version` rises; the app may keep its own update mechanism.
- `uninstall` removes what `install` added **except `app.data`**; it must not ask questions (the
  user confirmed in the sheet). Without `uninstall`, uninstalling only removes the plugin folder.
- Leave the host as it was: install only missing packages and record which ones (ProxDnx writes
  `/root/.config/proxdnx/.proxmenux-packages`) so uninstall removes only those; check a port is
  free before taking it and name the process that holds it; print at the end what the user needs
  (address, first token, file to edit).
- Bash pitfalls (from the README): never name a function like a command it calls (`install`,
  `test`) — the function hides the command; with `set -o pipefail` add `|| true` where an empty
  `grep` is fine.
- Pattern (ProxDnx): `app/install.sh` downloads the project's **own** installer from
  `raw.githubusercontent.com/<owner>/<repo>/main/install.sh` into a temp file and runs it with
  the project's flags (`-y`, `--update`, `--uninstall`), after the package/port checks.

## 6. Tab, gateway, theme

- A plugin with `app.port` can open in a **tab** of its page (user choice at install; changeable
  later). The browser never talks to the app directly: the Monitor runs a **gateway** on a port
  of its own — first free port in **8100–8199** (`GATEWAY_FIRST_PORT`/`GATEWAY_LAST_PORT`) —
  with the Monitor certificate (TLS when the Monitor has one), and forwards every request to the
  app on `127.0.0.1:<app.port>`.
- Gateway behaviour (`plugin_gateway.py`): `http.server` HTTP/1.0 proxy (connection to the app
  with a 3600 s timeout); drops hop-by-hop headers; **drops `X-Frame-Options` and
  `Strict-Transport-Security`**; **rewrites CSP `frame-ancestors`** to the Monitor's origin
  (adds the header when the app sends no CSP); streams the body in 64 KiB chunks; answers 502
  "The app is not responding" when the app is down. **No WebSocket** (no `Upgrade` forwarding);
  SSE is unreliable → the app refreshes by **polling**.
- The app must work at the root of its origin (`/`). First load carries
  `?proxmenux_theme=light|dark&proxmenux_lang=<code>`; later changes arrive as
  `postMessage({type: "proxmenux:context", theme, lang})` to the iframe (check `event.origin`).
- Session cookies work inside the tab because gateway and Monitor are the **same site** (same
  host, different port).
- The gateway port is opened in the Proxmox firewall like the Monitor port and closed when the
  tab is turned off or the plugin uninstalled.

## 7. Reading the Monitor API (ProxUPS does not use it)

Declared with `monitor:api:read`. The installer then receives `PROXMENUX_MONITOR_URL`
(`http://127.0.0.1:8008`, or `https://` with the Monitor certificate) and
`PROXMENUX_MONITOR_TOKEN`: a read-only API token owned by the installing administrator, listed as
`Plugin <id>`, valid 365 days (`TOKEN_DAYS`), revoked on uninstall. **"The plugin never gets a
token that can change anything; an app that needs to write to the Monitor is not possible
yet."** → ProxUPS controls guests through the Proxmox API instead (`pve-api-guest-power.md`).

## 8. Blocks and the collector

- A plugin can add up to **10 blocks** to its page (ids `^[a-z0-9][a-z0-9-]{0,31}$`), drawn by
  the Monitor with its own components after the page's own cards; nothing of the plugin runs in
  the browser; every value is text (no HTML/scripts). Each block shows discreetly which plugin
  it comes from. Up to **10 pieces** per block.
- `collector`: `{"command": ["collector/status.py"], "interval": 60, "timeout": 15}` —
  `interval` 30–86400 s, `timeout` 1–60 s. The Monitor runs it in a transient unit
  (`systemd-run --wait --pipe --quiet --collect`) with exactly these properties:
  `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp=yes`, `NoNewPrivileges=yes`,
  `ProtectKernelTunables=yes`, `ProtectControlGroups=yes`, `RestrictSUIDSGID=yes`,
  `MemoryMax=256M`, `CPUQuota=50%`, `RuntimeMaxSec=<timeout>`, `WorkingDirectory=<plugin folder>`,
  `Environment=PROXMENUX_PLUGIN_ID=<id>`, `PYTHONDONTWRITEBYTECODE=1`; plus `DynamicUser=yes`
  unless `root` is declared, and **`PrivateNetwork=yes`** unless a `network:` permission is
  declared. Consequences: no network (cannot reach the app on 127.0.0.1), nothing under `/root`
  or `/home`, read-only system except `/tmp` → **feed it a world-readable status file**.
- Output: one JSON object on stdout, exit 0, ≤ 1 MB, ≤ 500 rows per list:
  ```json
  {"schema": 1, "status": "ok", "message": "", "values": {"battery_pct": 97.0, "model": "…"},
   "rows": {"tiers": [{"name": "media", "detail": "60 s on battery", "status": "idle"}]}}
  ```
  `status` ∈ `ok | warning | error` (with the latter two, `message` is shown above the block).
  `values` = single values (text, number, true/false); `rows` = lists of rows. Keys use letters,
  digits, `_`, `.` and `-`. On failure (non-zero exit / bad output) the block keeps the **last
  good reading** with the reason; the last reading survives a Monitor restart. Write scratch to
  `/tmp`.
- Pieces: `stat` (`label,value,unit,format`), `key_value` (≤ 40 `items` of
  `label,value,unit,format`), `table` (`rows`, ≤ 12 `columns` of `key,label,unit,format`),
  `status_list` (`rows`; each row `name,detail,status`), `progress` (`label,value,max,unit,format`),
  `badge` (`value,label`), `text` (`value,label`). `value` names a key of `values`; `rows` names
  a list of `rows`. `format` ∈ `bytes, percent, number, date, duration, boolean`; `unit` is
  appended. A row/cell `status` of `ok, warning, critical, error, off` is coloured and named in
  the user's language; anything else is shown as is.
- Texts: `title` and every `label` may be a key of `lang/<code>.json`; fallback `lang/en.json`,
  then the literal text. Values are not translated.

## 9. What the user sees

1. Catalog → ProxMenux plugins: a card per plugin with its sheet (what it does, versions, what it
   asks for, what it installs, where it keeps data).
2. Install: confirmation (typing the id for `host:service`/`root`), the install command in the
   terminal, then the plugin enabled and, if chosen, its tab.
3. Update: when the folder brings a higher `version`, the card says so; updating copies the new
   folder and runs `update`. New permissions/packages or a moved port ask for confirmation again.
4. Uninstall: a summary of what is removed and kept, then the command; on failure the plugin stays
   "uninstall incomplete" with the reason and a button to retry.

## 10. Checklist for the ProxMenux pull request

- Folder name = `id`; every required field present; `version` starts at `1.0.0` and is raised on
  every package change.
- `permissions`, `packages`, `app.data` describe exactly what the commands do.
- Commands work on a fresh install, when run again, and after a failure; `uninstall` leaves
  nothing but `app.data`.
- Commands were run on a test server from the Catalog terminal.
- A short `README.md` says what the plugin installs, where, and what uninstalling keeps.

## 11. ProxUPS specifics

Final manifest (kept in this repo as `plugin/proxups/plugin.json`, copied verbatim by the PR):
`page: hardware`, `area: node`, `permissions: ["host:service"]` (the daemon runs as its own user;
the PVE API token is created by the installer, not a `root` daemon), `packages: ["nut-server"]`
(pulls `nut-client`), `app.port: 9976`, `app.version: "/api/public/version"`,
`app.data: ["/etc/proxups", "/var/lib/proxups"]`, one block `shedding` fed by `collector/status.py`
reading `/var/lib/proxups/status.json` (world-readable, written atomically every poll). The
installer (`app/install.sh`) follows the ProxDnx pattern and marks the packages it installed in
`/etc/proxups/.proxmenux-packages` (not under `/root`, so nothing host-specific hides there).
