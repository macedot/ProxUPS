# ProxUPS

ProxUPS records what a UPS feeding a Proxmox host is doing and shows it over time. This is the
language shared by the code, the docs and the tickets.

## Language

**UPS**:
The battery-backup unit that powers the host. ProxUPS watches it; it never commands it.
_Avoid_: device, battery, unit

**USB bridge**:
The chip inside a **UPS** that turns the UPS's serial protocol into USB; it is what the host sees
(identifiable by vendor:product id), and its maker is usually not the UPS maker.
_Avoid_: the USB device, serial adapter

**NUT server**:
The process that holds the newest values of every **UPS** and serves them on the network (NUT's
`upsd`). ProxUPS reads it and nothing else.
_Avoid_: NUT, the server, the source

**Driver**:
The process that talks to one **USB bridge** and feeds the **NUT server** (NUT's `nutdrv_qx`,
`usbhid-ups`, …).
_Avoid_: client, agent, module

**UPS variable**:
One named value of a **UPS** as published by the **NUT server**, such as `battery.charge`.
_Avoid_: metric, field, reading

**Status flag**:
One word of the `ups.status` **variable** describing how the **UPS** is right now (`OL` on line,
`OB` on battery, `LB` low battery, `CHRG` charging, …).
_Avoid_: status, state, condition

**Sample**:
All **variables** of one **UPS** captured at one instant.
_Avoid_: reading, point, record, row

**Poll**:
One cycle in which the **daemon** fetches a **sample** from every **UPS** it watches.
_Avoid_: scan, cycle, fetch, tick

**Event**:
A change between two **samples** that is worth remembering: **status flags** gained or lost
(on battery, on line, low battery), or communication with the **UPS** lost or restored.
_Avoid_: alert, incident, notification, log line

**Rollup**:
The averages and extremes of many **samples** over a fixed window, kept long after the samples
themselves are pruned.
_Avoid_: aggregate, summary, downsample

**Stale**:
A **UPS** whose newest **sample** is older than the **daemon** considers live.
_Avoid_: offline, dead, disconnected, down

**Daemon**:
The ProxUPS process on the host that **polls**, keeps the history, serves the **dashboard** and,
when tiers are configured, stops and starts **guests**.
_Avoid_: service, agent, collector, app

**Guest**:
A VM or LXC container managed by this Proxmox host (Proxmox's own word for both).
_Avoid_: VM, CT, container, instance (when both kinds are meant)

**Dashboard**:
The single web page the **daemon** serves: current **UPS** state, charts over time, **events**.
_Avoid_: UI, portal, frontend, page

**Monitor**:
ProxMenux Monitor, the web application a **plugin** attaches to.
_Avoid_: ProxMenux (that is the console menu), the web UI

**Plugin**:
The package that lets the **Monitor** install, show, update and remove ProxUPS.
_Avoid_: extension, addon, integration, app

**Guest action**:
One stop or start the **daemon** performs on a **guest**, with its reason and result kept in the
history. Every **guest action** is also a Proxmox task.
_Avoid_: command (reserved for the UPS, which ProxUPS never commands), job, operation

**Load shedding**:
Stopping **guests** by **tier** during an **outage** so the battery lasts longer.
_Avoid_: power limits, shutdown rules, throttling

**Tier**:
A named set of **guests** with the **trigger** that decides when load shedding stops them; tiers
fire in the order they are listed, once per **outage**.
_Avoid_: level, rule, limit, group

**Trigger**:
The condition a **tier** waits for while the **UPS** is on battery: time on battery, charge below,
runtime below, or load above — held for a settling time on fresh **samples** only.
_Avoid_: threshold, limit, condition

**Outage**:
The time from the **UPS** switching to battery until the **restore** of the **guests** load
shedding stopped is complete.
_Avoid_: event, failure, blackout (a blackout is only one cause of an outage)

**Stability window**:
How long wall power must be back before a **restore** starts, so a flicker does not restart
**guests** into a second outage.
_Avoid_: delay, grace period, cooldown

**Restore**:
Starting the **guests** that load shedding stopped, in their startup order, once the **stability
window** has elapsed. Nothing ProxUPS did not stop is ever started.
_Avoid_: restart, resume, bring back

**Tab**:
The place in a Monitor page where the **dashboard** is shown through the **gateway**.
_Avoid_: iframe, frame, view, window

**Gateway**:
The Monitor's own proxy that serves the **dashboard** on a Monitor port so the **tab** can show it.
_Avoid_: proxy, reverse proxy, tunnel

**Installer**:
The script that puts the **daemon**, the **NUT server** and the **driver** on a host and wires
them together.
_Avoid_: setup, bootstrap, script
