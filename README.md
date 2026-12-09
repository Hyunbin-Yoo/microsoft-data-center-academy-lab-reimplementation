# Microsoft Data Center Academy lab: reimplementation

A software reimplementation of the 48-node lab I built at the Microsoft Data Center Academy (Busan, 2026). The original lab, its design history and its evidence are documented in [microsoft-data-center-academy-lab](https://github.com/Hyunbin-Yoo/microsoft-data-center-academy-lab). This repository rebuilds that lab in emulation to test whether the documented design works as described, then redesigns it with the lessons learned.

## Goals

1. **Replicate (v5).** Rebuild the final hardware design (v4.4) in emulation and check every claim the original documentation makes against a running lab.
2. **Redesign (v6).** Apply the lessons from the original lab, plus features the hardware couldn't support.
3. **Document to a professional standard.** Layered diagrams in standard notation, a mapping from each real device to its emulated replacement, and claims written as tests.

## Versions

| Version | Scope | Status |
|---|---|---|
| **v5.0** | Specification: the v4.4 data plane redrawn in standard notation, with the real hardware names and without the management layer | Done |
| **v5.1a** | Implementation in GNS3: the v5.0 topology with each device replaced by an emulated equivalent | Diagram done, build in progress |
| **v5.1b** | The same implementation in containerlab, then a [comparison](v5-replica/v5.1/comparison.md) of the two tools | Planned |
| **v5.2** | Management plane: management VLAN, emulated BMCs, console server, VPN access | Planned |
| **v6** | Redesign applying the lessons from the original lab | Planned |

## v5.0: specification

![v5.0 topology](v5-replica/diagrams/v5.0.png)

The left panel is the logical (L3) view; the right panel is the physical view, with L2 facts written on the links.

The PNG is an editable draw.io file: open it in [draw.io](https://app.diagrams.net) to edit the diagram itself.

Notes on the specification:

- **Two gateways on the data subnet, on purpose.** The Nexus keeps `.200` next to OPNsense's `.90`, as built in v4.4. That mix caused a routing loop in the original lab, and v5 is meant to reproduce it.
- **Po20** is a number chosen for this specification. The original bundle number for the ZT storage server's links wasn't captured.
- **The management layer is out of scope** until v5.2, so the ipTIME router, the HP 2530 and the second WAN link do not appear.

## v5.1a: GNS3 implementation

![v5.1a topology](v5-replica/diagrams/v5.1a.png)

Each node is labelled with its role and the image that implements it. The [mapping](v5-replica/v5.1/mapping.md) records what replaces each real device, the port translation and every deviation from v5.0. The main ones:

- **8 servers instead of 24**, because vIOS-L2 has 16 interfaces.
- **IOS instead of NX-OS** on the switch, with the configuration translated.

Progress is recorded in the [lab journal](v5-replica/v5.1/journal.md).

**Why two implementations.** v5.1 is built in GNS3, the tool I used for CCNA study, and then again in containerlab. Instead of assuming containerlab is better, I compare the two on standard tasks run after both builds exist: redeploying from the repo, adding a server, and diagnosing a broken link.

## Documentation conventions

These came from reviewing the v4.4 diagrams, which put L1, L2 and L3 on one page.

- **One question per diagram.** A device appears on a layer's diagram only if it makes decisions at that layer: every cable on the physical view, only devices with addresses on the L3 view.
- **L2 facts belong on the links:** access VLAN, trunk allowed list, port-channel name and protocol.
- **Subnets are drawn as segments.** Devices attach to a segment line, with the address on the attachment.
- **Port names as the device shows them**, in its CLI or printed on the chassis (`E1/2`, `10/1-2`, `1x`).
- **One icon family (Cisco19), chosen by role.** The vendor and model go in the label, not in the icon.
- **"Edge" always names its layer.** In v4.4 the Nexus is the physical edge (the uplink lands on `E1/2`), while OPNsense is the routing edge (it holds the public address and does NAT).
- **Every diagram has a legend and a title block** (version, date, author).

## Claims to test

These come from the original documentation and from reviewing it for this specification. v5.1 will check each one:

- [ ] Servers using `.200` and servers using `.90` on the same subnet can produce the routing loop described in the original lab.
- [ ] Traffic from VLAN 100 reaches the internet only through OPNsense (a traceroute from a server shows `.90`, then the ISP gateway).
- [ ] `NO_PUBLIC_SSH` on the Nexus's `Vlan999` has no effect once that interface has no address (from v4.3 on). *Deferred: needs NX-OS (a Nexus 9000v image), so vIOS-L2 can't test it.*
- [ ] Both LACP bundles (`Po10` and `Po20`) form and carry the VLANs shown on the physical diagram.

## Repository layout

```
README.md
v5-replica/
  diagrams/
    v5.0.png          v5.0 specification (editable draw.io PNG)
    v5.1a.png         v5.1a GNS3 implementation (editable draw.io PNG)
  v5.1/
    mapping.md        real devices → emulated replacements, ports, deviations
    comparison.md     GNS3 vs containerlab: biases, predictions, tasks, results
    journal.md        lab journal
```
