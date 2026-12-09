# v5.1 lab journal

One entry per working session: what I did, what broke, how I fixed it, and how long it took. Times here are context for the [comparison](comparison.md), not measurements.

## 2026-12-10: planning v5.1a (GNS3)

**Decided**
- Build v5.1a in GNS3 first (familiar from CCNA study), then v5.1b in containerlab, and compare them with [standard tasks](comparison.md#standard-tasks) run after both exist.
- Replacements: ISP → vIOS; ipTIME → GNS3 built-in Ethernet switch; Nexus → vIOS-L2; NetScaler → OPNsense VM; ZT → Ubuntu Server VM; ProLiants → Alpine Docker containers. Details in the [mapping](mapping.md).
- 8 servers, because vIOS-L2 has 16 interfaces. `Gi0/1-3` stay spare.
- The `NO_PUBLIC_SSH` claim is deferred until a Nexus 9000v image is available.
- Workflow: v5.1a is finished with Claude in the Claude app (Claude edits the files, I review with `git diff`, then commit signed and push). From v5.1b on, I switch to Claude Code in my terminal, to build fluency with the development environment.

**Images available**
- vIOS `vios-adventerprisek9-m.spa.159-3.m10`
- vIOS-L2 `vios_l2-adventerprisek9-m.ssa.high_iron_20200929`
- ASAv 9.23.1 and Alpine desktop 3.23.3 (qcow2), not used in v5.1

**To record during the build**
- OPNsense and Ubuntu Server versions, and the Alpine image tag and digest
- Interface names after first boot: `ens1-2` on Ubuntu and `em0-1` on OPNsense
- Checksums of every image used
