# v5.1 mapping: real devices to emulated replacements

v5.1 implements the [v5.0 specification](../diagrams/v5.0.png) twice: **v5.1a** in GNS3 and **v5.1b** in containerlab. This file records what replaces each real device, why the replacement is equivalent for the claims being tested, and what is lost.

Replacements are chosen by **function and software family, not hardware.** None of the emulated images models a specific physical device.

## Devices

| Real device (v5.0) | v5.1a (GNS3) | v5.1b (containerlab) | Equivalent for the claims because | Lost |
|---|---|---|---|---|
| ISP (provider network) | vIOS router, IOS 15.9(3)M10 | Planned | Holds the WAN gateway `.1` at a fixed address | The real upstream network |
| ipTIME SG24A-mini, unmanaged | GNS3 built-in Ethernet switch, default settings (all ports access VLAN 1) | Linux bridge (`kind: bridge`) | Forwards frames with no configuration, like an unmanaged switch | Nothing relevant |
| Cisco Nexus 3164Q, NX-OS 9.3(16) | vIOS-L2, IOS `high_iron_20200929` | Planned | VLANs, trunks, LACP, SVIs and static routes, the functions the claims depend on | NX-OS syntax and behaviour, the hardware data plane, 40G links. Configs are translated from NX-OS to IOS. |
| Citrix NetScaler MPX 11500 running OPNsense | OPNsense VM (version to record), e1000 NICs (implied by the `em` names; *verify*) | OPNsense as VM-in-container (`generic_vm`), to be tested | Same OS and configuration model: LAGG, VLAN interfaces, NAT | The appliance hardware. Interface names change with the NIC type (`igb`/`ix` → `em`). |
| ZT Systems storage server, Ubuntu Server | Ubuntu Server VM (version to record) | Planned | Full VM with systemd, so the original netplan LACP configuration can be reproduced | PXE server role (deferred) |
| HPE ProLiant DL360 Gen9 ×24, Rocky Linux 10, diskless | Alpine Docker container ×8 (tag to pin) | Planned | IP hosts with a gateway, `ping` and `traceroute`, which the claims need | Server count (24 → 8), OS (Rocky → Alpine), diskless PXE boot |

## Ports

Port names are written as each device shows them. Entries marked *verify* were planned before the first boot and must be checked against the running project.

| Link | v5.0 (real) | v5.1a (GNS3) |
|---|---|---|
| ISP ↔ unmanaged switch | provider ↔ `1x` | `Gi0/0` ↔ port 0 |
| Unmanaged switch ↔ Nexus | `23x` ↔ `E1/2` | port 1 ↔ `Gi0/0` |
| Nexus ↔ OPNsense, Po10 | `E1/3-4` ↔ `10/1-2` | `Gi1/2-3` ↔ `em0-1` |
| Nexus ↔ storage server, Po20 | `E1/47-48` ↔ `ETH0-1` | `Gi1/0-1` ↔ `ens1-2` (*verify*) |
| Nexus ↔ servers | `E1/9-32` ↔ `eno49` (24 links) | `Gi2/0-3`, `Gi3/0-3` ↔ `eth0` (8 links) |
| Spare | | `Gi0/1-3`, kept free for adding a server and for v5.2 |

## Deviations

1. **24 → 8 servers.** vIOS-L2 has 16 interfaces (`Gi0/0`–`Gi3/3`). The switch role needs 1 uplink and 4 bundle members, leaving 11; 8 are used and 3 kept spare. None of the claims depends on the server count.
2. **NX-OS → IOS.** The Nexus configuration is translated to IOS for vIOS-L2. The claim about `NO_PUBLIC_SSH` depends on how NX-OS applies an ACL to an SVI without an address, so it is **deferred** until a Nexus 9000v image is available (containerlab kind `cisco_n9kv`).
3. **Po20's number** was chosen for the v5.0 specification; the original bundle number wasn't captured.
4. **The management layer** (VLAN 1, iLO and the other BMCs, the console server, WireGuard, the second WAN link) is out of scope until v5.2.
5. **Images are not included** in this repository. Each image is identified by name, version and checksum.
