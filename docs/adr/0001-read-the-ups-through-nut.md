# Read the UPS through a NUT server, never directly

ProxUPS needs the state of a USB UPS (a Megatec/Q1 unit behind a Cypress HID bridge that
re-enumerates every few minutes) and must not become a driver project. We decided ProxUPS only
ever speaks the NUT protocol to an `upsd` — local or remote — and never opens the USB device
itself. The dialect probes, the bridge quirks, reconnect handling and the shutdown path belong to
NUT (`nutdrv_qx`, `upsmon`), which ProxMenux also relies on; a direct implementation would
re-create a safety-critical driver for one unit and would lose support for networked UPS servers.

## Considered Options

- Direct USB from Go (HID `SET_REPORT` over hidraw/libusb, Q1 dialect table): rejected — ~1k lines
  of safety-relevant code, CGO or raw ioctls, and the reply-desync fix NUT itself only has in 2.8.6.
- ProxMenux's NUT Server OCI app (driver + upsd in an LXC with USB passthrough): a valid source for
  other users — ProxUPS joins any answering `upsd` as a client instead of installing its own.

## Consequences

- ProxUPS is a read-only NUT client (`LIST`/`GET`, never `LOGIN`/`SET`/`INSTCMD`).
- The installer provisions NUT only when nothing answers on 127.0.0.1:3493.
- The Monitor's own `upsc` card works for free once `upsd` listens on the host.
