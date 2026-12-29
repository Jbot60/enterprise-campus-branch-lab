# enterprise-campus-branch-lab
CCNA-LAB
# Enterprise Campus & Branch LAN (Cisco Packet Tracer)

Multi-tier enterprise campus and remote-branch network lab built in Cisco Packet Tracer to demonstrate switched redundancy, routed failover, dual-stack addressing, and control-plane/edge hardening.

![Topology](topology.png)

## Architecture Overview
- **Access Layer (`ASW1`, `ASW2`):** Dual-homed trunk uplinks (`Gig0/1` to `DSW1`, `Gig0/2` to `DSW2`) relying on Rapid-PVST for loop prevention rather than EtherChannel.
- **Distribution Layer (`DSW1`, `DSW2`):** Layer 3 SVIs with HSRP gateway redundancy, DHCP relay (`ip helper-address`), OSPF Area 0 participation, and matched `SALES_IN` extended ACLs.
- **WAN & Branch (`R1`, `R2`, `ISP`):** Routed campus-to-branch transit, NAT overload toward the ISP, and dual-stack IPv6 support.

## Key Protocols & Controls
| Layer / Area | Implementation |
| :--- | :--- |
| VLANs & Trunking | VLANs 10, 20, 30, 99; Native VLAN 999; 802.1Q trunks |
| Loop Prevention | Rapid-PVST |
| First-Hop Redundancy | HSRP across distribution SVIs |
| Routing | OSPF (Area 0), DHCP relay, NAT, dual-stack IPv6 |
| Access & Hardening | SSH v2 with VTY ACLs, DHCP snooping, port security, `SALES_IN` ACL |

## Validation & Fixes Applied
- Confirmed physical/neighbor mappings with `show cdp neighbors`.
- Verified `show etherchannel summary` reports `0` channel-groups on `ASW1`, `ASW2`, `DSW1`, and `DSW2` after removing unused bundle config.
- Aligned `SALES_IN` ACL rules and counters across `DSW1` and `DSW2` so failover traffic is not blackholed.
- Checked HSRP state (`show standby brief`) and OSPF adjacencies (`show ip ospf neighbor`) prior to export.

## Repository Structure
- `lab.pkt` — Packet Tracer source topology
- `topology.png` — Current logical topology capture
- `configs/` — Exported device running configurations
- `verification/` — Command outputs supporting the validation notes

> Note: Configs are sanitized for public sharing (no personal credentials, keys, or environment-specific secrets).
