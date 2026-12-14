# ProxUPS

**UPS history, charts and load shedding for a Proxmox VE host** — a small Go daemon on the host,
plus a **ProxMenux Monitor plugin** that shows it as a tab of the Hardware page.

ProxUPS reads a UPS through a NUT server (`upsd` on the host or anywhere reachable), keeps a local
history in SQLite, and serves a dashboard with time-series charts. When power fails it can
**shed load**: stop guests by tier (time on battery, charge, runtime, load) to stretch the battery,
and start back exactly what it stopped once wall power has been stable for a while — through the
Proxmox API with a least-privilege token. It never sends commands to the UPS; the host's own
shutdown stays `upsmon`'s job.

> **Status: planning complete, implementation not started.** The spec and the tracer-bullet
> tickets are GitHub issues (label `ready-for-agent`). Everything needed to build it is in this
> repository — no further research required.

## Documentation

| Document | What it holds |
|---|---|
| [`docs/plan.md`](docs/plan.md) | The implementation plan: facts, architecture, modules, config, storage, HTTP API, power tiers, plugin package, installer, security model, risks (R1–R28), test seams, tickets, decision log |
| [`GLOSSARY.md`](GLOSSARY.md) | The domain language used by code, docs and tickets (UPS, sample, poll, event, tier, load shedding, restore…) |
| `docs/research/` | Cited research notes: [`nut-protocol-and-shutdown.md`](docs/research/nut-protocol-and-shutdown.md) (NUT wire protocol, variables, `upsmon` semantics, Debian packaging), [`usb-0665-5161.md`](docs/research/usb-0665-5161.md) (the Cypress/Megatec-Q1 bridge and its quirks), [`go-building-blocks.md`](docs/research/go-building-blocks.md) (SQLite/DuckDB, charts, YAML, HTTP hardening, module pins), [`proxmox-ups-shutdown-ordering.md`](docs/research/proxmox-ups-shutdown-ordering.md) (how a PVE host shuts down with NUT) |
| `docs/external/` | Annotated digests of the external contracts the project depends on: [`proxmenux-plugin-contract.md`](docs/external/proxmenux-plugin-contract.md) (plugin package, validator limits, tab gateway, collector sandbox) and [`pve-api-guest-power.md`](docs/external/pve-api-guest-power.md) (Proxmox API endpoints, privileges, token/role bootstrap) |
| `docs/adr/` | Decisions that are hard to reverse: `0001` read the UPS through NUT only · `0002` SQLite for the history · `0003` control guests through the Proxmox API with a scoped token |
| `docs/agents/` | How agents work this repo: issue tracker (GitHub), triage labels, domain docs |

## Planned layout

```
cmd/proxups/            the daemon entry point
internal/config/        strict YAML config (ups list, poll, listen, retention, tiers)
internal/nut/           read-only NUT protocol client (LIST VAR once per poll)
internal/store/         SQLite history: samples, rollups, events, actions
internal/shed/          tier evaluation, restore, persisted shed state
internal/pve/           Proxmox API client (status, shutdown, stop, start)
internal/sampler/       the poll loop; events; status.json
internal/server/        HTTP API + embedded dashboard
dashboard/              static HTML/JS + vendored uPlot (no build step)
plugin/proxups/         the ProxMenux plugin package (manifest, install.sh, collector, lang)
deploy/                 systemd unit; install.sh / uninstall.sh at the root
```

## Build prerequisites (planned)

- Go 1.24 (`CGO_ENABLED=0`, linux/amd64 + linux/arm64); the only Go dependencies are
  `modernc.org/sqlite` v1.46.1 and `gopkg.in/yaml.v3` v3.0.1, plus a vendored uPlot file.
- On the host: Proxmox VE 8/9 and NUT (`nut-server`, installed by the installer when missing).
- Release, CI and installer conventions follow [ProxDnx](https://github.com/macedot/ProxDnx)
  (sha256-verified tarballs, vet + race tests + gosec, hardened systemd unit).

## License

[AGPL-3.0](LICENSE)
