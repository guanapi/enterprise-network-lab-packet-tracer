# Enterprise HQ & Branch Network Lab (Cisco Packet Tracer)

A progressive, multi-stage Cisco networking lab built from scratch in **Packet Tracer** to reinforce core **CCNA** routing, switching, network services, and remote administration skills. The design starts from a minimal two-subnet LAN and scales into a small enterprise topology with VLAN segmentation, DHCP, NAT/PAT, single-area OSPFv2, a dedicated management VLAN, and SSHv2.

> **Status:** Levels 1–4 completed | Level 5 (Security hardening: Port Security & ACLs) in progress.

## Topology Overview

![Network Topology](images/topology.png)

```mermaid
flowchart LR
    ISP["ISP (Cisco 2911)<br/>Lo0: 8.8.8.8/32"]
    R1["R1 - HQ Router (2911)<br/>OSPF RID: 1.1.1.1"]
    R2["R2 - Branch Router (2911)<br/>OSPF RID: 2.2.2.2"]
    SW1["SW1 (2960)<br/>Mgmt: 192.168.40.2"]
    SW2["SW2 (2960)<br/>Mgmt: 192.168.40.3"]
    SW3["SW3 (2960)<br/>Mgmt: 192.168.30.2"]
    PC1["PC1 (VLAN 10 - Sales)<br/>DHCP"]
    PC3["PC3 (VLAN 20 - Support)<br/>DHCP"]
    PC4["PC4 (VLAN 10 - Sales)<br/>DHCP"]
    PC2["PC2 (VLAN 20 - Support)<br/>DHCP"]
    PC5["PC5 (Branch LAN)<br/>192.168.30.10/24"]

    ISP -- "200.10.10.0/30<br/>(NAT Outside)" --- R1
    R1 -- "10.0.12.0/30<br/>(OSPF Area 0)" --- R2
    R1 -- "802.1Q Trunk<br/>VLANs 10, 20, 40" --- SW1
    SW1 -- "802.1Q Trunk<br/>VLANs 10, 20, 40" --- SW2
    SW1 --- PC1
    SW1 --- PC3
    SW2 --- PC4
    SW2 --- PC2
    R2 -- "192.168.30.0/24" --- SW3
    SW3 --- PC5
```

## Technologies & Skills Demonstrated

- **Layer 2 Switching:** VLAN creation, access ports, IEEE 802.1Q trunks with explicit allowed VLAN lists (`10,20,40`).
- **Inter-VLAN Routing:** Router-on-a-Stick (ROAS) using subinterfaces (`Gi0/0.10`, `Gi0/0.20`, `Gi0/0.40`).
- **IP Services:** Cisco IOS DHCP server with excluded static ranges, DNS assignment, and **NAT Overload (PAT)** using a standard ACL (`NAT_POOL`).
- **Dynamic Routing:** Single-area **OSPFv2 (Area 0)** with manual Router-IDs, passive interfaces on LAN segments, and dynamic default route propagation (`default-information originate`).
- **Remote Management:** Dedicated Management VLAN (**VLAN 40**) for HQ switches and **SSHv2** with local authentication and encrypted secrets across all internal routers and switches.
- **Verification & Troubleshooting:** Structured OSI bottom-up diagnostics using `show` commands, ICMP testing, and `tracert`.

## Addressing & VLAN Plan

| Device | Interface | Role / VLAN | IP Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ISP** | `Gi0/0` | WAN Link (to R1) | `200.10.10.2` | `255.255.255.252` (`/30`) | N/A |
| **ISP** | `Loopback0` | Simulated Internet / DNS | `8.8.8.8` | `255.255.255.255` (`/32`) | N/A |
| **R1** | `Gi0/1` | WAN Link (`ip nat outside`) | `200.10.10.1` | `255.255.255.252` (`/30`) | `200.10.10.2` (static default) |
| **R1** | `Gi0/0.10` | VLAN 10 — Sales (`ip nat inside`) | `192.168.10.1` | `255.255.255.0` (`/24`) | N/A |
| **R1** | `Gi0/0.20` | VLAN 20 — Support (`ip nat inside`) | `192.168.20.1` | `255.255.255.0` (`/24`) | N/A |
| **R1** | `Gi0/0.40` | VLAN 40 — Management | `192.168.40.1` | `255.255.255.0` (`/24`) | N/A |
| **R1** | `Gi0/2` | HQ–Branch Link (`ip nat inside`) | `10.0.12.1` | `255.255.255.252` (`/30`) | N/A |
| **R2** | `Gi0/0` | HQ–Branch Link | `10.0.12.2` | `255.255.255.252` (`/30`) | Learned via OSPF (`O*E2`) |
| **R2** | `Gi0/1` | Branch LAN Gateway | `192.168.30.1` | `255.255.255.0` (`/24`) | N/A |
| **SW1** | `SVI Vlan40` | Management (Access: `Fa0/1` V10, `Fa0/2` V20; Trunks: `Gi0/1`, `Gi0/2`) | `192.168.40.2` | `255.255.255.0` (`/24`) | `192.168.40.1` |
| **SW2** | `SVI Vlan40` | Management (Access: `Fa0/1` V20, `Fa0/2` V10; Trunk: `Gi0/1`) | `192.168.40.3` | `255.255.255.0` (`/24`) | `192.168.40.1` |
| **SW3** | `SVI Vlan1`\* | Branch Switch Management | `192.168.30.2` | `255.255.255.0` (`/24`) | `192.168.30.1` |
| **PC1 / PC4** | `Fa0` | VLAN 10 — Sales | DHCP (`192.168.10.11+`) | `255.255.255.0` (`/24`) | `192.168.10.1` |
| **PC2 / PC3** | `Fa0` | VLAN 20 — Support | DHCP (`192.168.20.11+`) | `255.255.255.0` (`/24`) | `192.168.20.1` |
| **PC5** | `Fa0` | Branch Office PC | `192.168.30.10` | `255.255.255.0` (`/24`) | `192.168.30.1` |

*\*Update to `SVI Vlan30` if configured on VLAN 30 in the saved `.pkt` file.*

> **Note on ISP Simulation:** No return routes toward internal RFC 1918 subnets (`192.168.0.0/16`) are configured on `ISP`. Successful pings from HQ and Branch PCs to `8.8.8.8` confirm that NAT Overload (PAT) is translating traffic correctly.

## Build Progression

1. **Level 1 — Baseline Connectivity:** Two-subnet LAN with `R1`, `SW1`, `SW2`, `PC1`, and `PC2`. Verified directly connected routes (`C`) and initial ARP/ICMP flow.
2. **Level 2 — VLANs & Router-on-a-Stick:** Segmented traffic into VLAN 10 (Sales) and VLAN 20 (Support) across two switches, added `PC3` and `PC4`, configured 802.1Q trunk links, and migrated gateways to subinterfaces.
3. **Level 3 — DHCP & NAT/PAT:** Added a simulated `ISP` router (`8.8.8.8` Loopback), excluded static reservations (`.1–.10`), configured DHCP pools on `R1`, added a default static route, and implemented PAT (`overload`).
4. **Level 4 — Branch Office, OSPF & Remote Access (SSHv2):** Added `R2`, `SW3`, and `PC5`, enabled single-area OSPFv2 (`Area 0`) with default route propagation, extended PAT to `192.168.30.0/24`, created a dedicated Management VLAN (`VLAN 40`), and configured SSHv2 across all 5 internal devices.

## Key Troubleshooting Cases Resolved

Documenting real issues hit during implementation and how each was isolated:

| Symptom | Root Cause | Fix & Verification |
| :--- | :--- | :--- |
| Branch (`PC5`) could not reach HQ subnets or `VLAN 40` (`192.168.40.2` / `.3`) | Missing `network 10.0.12.0 0.0.0.3 area 0` statement on `R1`, preventing OSPF adjacency with `R2` | Added the `/30` transit network to OSPF; confirmed `FULL` neighbor state (`show ip ospf neighbor`) and `O` / `O*E2` routes on `R2` |
| Branch internet access (`8.8.8.8`) blocked after OSPF came up | `R1 Gi0/2` was missing `ip nat inside` even though `192.168.30.0/24` was already permitted in `NAT_POOL` | Applied `ip nat inside` on `Gi0/2`; confirmed translations in `show ip nat translations` |
| SSH access failed on `SW1` while working on routers | VTY lines used `login` instead of `login local`, and `ip ssh version 2` was missing | Updated VTY `0 4` and `5 15` to `login local` with `transport input ssh`, enabled SSHv2, and shut down unused `Vlan20` SVI |
| Unreachable switch SVIs during cross-subnet testing | `vlan.dat` membership and physical port alignment needed verification (`show run` does not list created VLANs) | Verified active VLANs via `show vlan brief`, trunk forwarding via `show interfaces trunk`, and port alignment on `SW2` (`Gi0/1` vs `Gi0/2`) |

## Verification Commands Used

```ios
! Routing & OSPF
show ip route
show ip ospf neighbor

! NAT/PAT & DHCP
show ip nat translations
show ip nat statistics
show ip dhcp binding

! Switching & VLANs
show vlan brief
show interfaces trunk
show ip interface brief

! Remote Access
show ip ssh
```

## Verification Evidence

- **OSPF Neighbors & Routing Table (`R2`):** ![OSPF](images/ospf-routing-table.png)
- **NAT/PAT Translations (`R1`):** ![NAT](images/nat-translations.png)
- **SSHv2 Remote Session (`PC5` → `SW2`):** ![SSH](images/ssh-verification.png)

## Planned Next Steps (Level 5)

- Enable **Port Security** on switch access ports.
- Restrict VTY access with **standard/extended ACLs** so SSH is only permitted from authorized management hosts.
- Add login banners, disable unused switch ports, and encrypt plain-text passwords (`service password-encryption`).

## Notes on Security & Reproduction

- All password hashes (`enable secret`, local user secrets) in `/configs` are replaced with `<REDACTED>`.
- Open `topology/enterprise-lab-v4.pkt` in **Cisco Packet Tracer** to inspect and test the live lab.