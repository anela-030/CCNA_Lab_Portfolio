# Phase 02: CCNA v1.1 Network Fundamentals & Layer 1 Troubleshooting (Objectives 1.1–1.10)

![3-Tier Campus Topology](./topology_diagram.png)

## Overview
This phase covers Cisco CCNA v1.1 Domain 1 objectives (1.1–1.4), focusing on enterprise 3-tier campus architecture, Power over Ethernet (PoE/PoE+) verification, physical cabling standards, and Layer 1/Layer 2 speed and duplex troubleshooting in Cisco Packet Tracer.

---

## Lab 01: 3-Tier Campus Architecture & PoE Verification (`Lab-01_3Tier_Campus_PoE.pkt`)
**CCNA Objectives:** `1.1` (Network Components) & `1.2` (Network Topology Architectures)

### Architecture & Hardware Design
* **Perimeter / WAN Edge:** `Edge-Router` (Cisco ISR 4321) connected to `NGFW 1` (Cisco ASA 5506-X) via `Gig0/0/0` $\rightarrow$ `Gig1/1` for boundary filtering.
* **Core Tier:** Dual Cisco Catalyst `3650-24PS` multilayer switches (`Core-SW1`, `Core-SW 2`) providing high-speed Layer 3 backbone transport.
* **Distribution Tier:** Dual Cisco Catalyst `3650-24PS` multilayer switches (`Dist-SW1`, `Dist-SW 2`) wired in a full mesh to both Core switches for redundant routing and policy boundaries.
* **Access Tier:** Dual Cisco Catalyst `2960-24TT` switches (`Acc-SW1`, `Acc SW 2`) dual-homed to both Distribution switches, with Spanning Tree Protocol (STP) automatically blocking redundant loops.
* **Wireless & PoE Endpoints:** `Wireless LAN Controller0` (`WLC-3504`) connected to `Dist-SW1` (`Gig1/0/5`), with `Light Weight Access Point0` (`LAP-PT` on `Gig1/0/5`) and `7960 IP Phone0` (`Gig1/0/6`) powered via `Dist-SW 2`.

### Verification Commands
* `show power inline` (on `Dist-SW 2`): Confirmed active PoE power delivery (`Oper: on`) and IEEE class ratings for both the Lightweight AP and IP Phone.
* `show ip interface brief`: Verified Layer 1 (`Status: up`) and Layer 2 (`Protocol: up`) operational states across all active switch uplinks and endpoint ports.

---

## Lab 02: Cabling & Speed/Duplex Mismatch Troubleshooting (`Lab-02_Duplex_Speed_Troubleshooting.pkt`)
**CCNA Objectives:** `1.3` (Physical Interface & Cabling Types) & `1.4` (Interface & Cable Issues)

### Engineering & Hardware Selection Note
* Because IEEE 802.3ab Gigabit Ethernet (`1000BASE-T`) interfaces on the Catalyst `3650-24PS` are hardware-locked to full-duplex operation, duplex fault injection was executed on a `10/100 FastEthernet` interface (`Fa0/3`) on `Acc-SW1` (Catalyst `2960-24TT`) linked to `Edge-Router` (`Gig0/0/1`) over Copper Straight-Through cabling (`10.1.1.0/30`).

### Fault Injection, Diagnostics & Resolution
1. **Fault Injected:** Configured `Edge-Router` (`Gig0/0/1`, `10.1.1.1/30`) with `speed 100` / `duplex full` against `Acc-SW1` (`Fa0/3`, `Vlan1` `10.1.1.2/30`) with `speed 100` / `duplex half`.
2. **Diagnostics (`show interfaces` & `show ip interface brief`):**
   * Identified `up/down` (Layer 1 up / Layer 2 line protocol down) states during mismatched speed/negotiation states and `down/down (disabled)` states prior to port re-enablement.
   * Verified interface duplex/speed status lines (`Full-duplex, 100Mb/s` vs. `Half-duplex, 100Mb/s`) and inspected input/output error counters (`late collisions`, `runts`, `CRC errors`) following extended ICMP ping floods (`repeat 100`). *(Note: Packet Tracer abstracts Layer 1 electrical signaling, keeping physical error counters at `0` while accurately simulating interface state and duplex behavior.)*
3. **Resolution:** Restored `speed auto` and `duplex auto` across both endpoints, saved running configurations (`write memory`), and verified `up/up` status with 100% ICMP reachability.

---

## Lab 3: IPv6 Modified EUI-64 & Client OS Verification (Objectives 1.9 & 1.10)
* **Packet Tracer File:** `Lab-03_IPv6_EUI64_ClientVerify.pkt`

![IPv6 EUI-64 Topology](./ipv6_eui64_topology.png)

### Configuration & Architecture Summary
* **IPv6 Routing Activation:** Enabled `ipv6 unicast-routing` globally on `R1` so the router processes IPv6 traffic, sends Router Advertisements (RAs), and joins the `FF02::2` all-routers multicast group.
* **Global Unicast & Modified EUI-64:** Configured `2001:DB8:ACAD:1::/64 eui-64` on `GigabitEthernet0/0`. IOS generated the 64-bit host Interface ID by splitting the burned-in MAC address, inserting `FFFE` in the middle, and inverting the 7th (Universal/Local) bit.
* **Link-Local & Client Verification:** Confirmed `R1` auto-generated a matching `FE80::/10` Link-Local address and verified SLAAC/static IPv6 addressing and gateway reachability on `PC0` via `ipconfig /all` and ICMPv6 `ping`.

### Verification Output

**Router (`R1`) IPv6 Interface & EUI-64 Verification:**
![Router IPv6 CLI Verification](./ipv6_verification_cli.png)

**Client (`PC0`) IPv6 Configuration & ICMPv6 Ping Verification:**
![Client PC0 IPv6 Verification](./ipv6_pc0_verification.png)

```ios
R1# show ipv6 interface brief
R1# show ipv6 interface GigabitEthernet0/0
R1# show interface GigabitEthernet0/0 | include bia
```
