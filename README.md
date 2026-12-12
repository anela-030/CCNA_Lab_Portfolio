# Cisco CCNA 200-301 v1.1 Packet Tracer Lab Portfolio

Hands-on network engineering lab repository documenting enterprise switching, routing, IPv6 addressing, wireless LAN segmentation, and perimeter security implementations built and verified in **Cisco Packet Tracer**. Each lab maps directly to **Cisco CCNA 200-301 v1.1** exam domains and includes the `.pkt` topology file, architectural summaries, CLI verification captures, and `ios` `show` command outputs.

---

## Repository Structure & Lab Index

| Phase Folder | CCNA v1.1 Domains | Completed Labs | Key Technologies & Protocols |
| :--- | :--- | :--- | :--- |
| **[`Phase02_Network_Fundamentals`](./Phase02_Network_Fundamentals)** | Network Fundamentals, Network Access, IP Connectivity & Security Fundamentals (`1.1–1.10`, `2.1`, `2.7`, `3.1`, `5.6`) | • **Lab 01:** 3-Tier Campus Architecture & PoE Verification (`Lab-01_3Tier_Campus_PoE.pkt`)<br>• **Lab 02:** Layer 1/2 Duplex & Speed Troubleshooting (`Lab-02_Duplex_Speed_Troubleshooting.pkt`)<br>• **Lab 03:** IPv6 EUI-64 Addressing & Client Verification (`Lab-03_IPv6_EUI64_ClientVerify.pkt`)<br>• **Lab 04:** ROAS Inter-VLAN Routing, Segmented WLANs & Extended ACL Isolation (`Lab-04_ROAS_VLAN_WLAN_ACL.pkt`) | 3-Tier Campus Design, PoE/PoE+, Speed/Duplex Remediation, IPv6 EUI-64, 802.1Q VLANs & Trunks, 2.4 GHz Non-Overlapping WLANs (WPA2-PSK), Router-on-a-Stick (ROAS), Named Extended ACLs |
| **[`Phase-01_Switching_and_Edge_Security`](./Phase-01_Switching_and_Edge_Security)** | Enterprise Switching & Edge Routing | • Early Switching & Edge Routing Topologies | Catalyst Switching, Inter-VLAN Routing, Edge Connectivity |

*(Additional phase folders for Dynamic Routing / OSPF, Spanning Tree Protocol, NAT/DHCP, and Network Automation will be added as labs are completed.)*

---

## Core Technical Competencies Demonstrated

* **Enterprise Switching & VLAN Design:** 802.1Q trunking, access port assignment, VLAN segmentation (`Corp` vs. `Guest`), physical cabling standards, and Layer 1/Layer 2 speed/duplex mismatch troubleshooting.
* **Routing & IP Addressing:** Router-on-a-Stick (ROAS) subinterface configuration (`encapsulation dot1Q`), IPv4 subnetting, and IPv6 unicast addressing with EUI-64 interface ID generation.
* **Wireless LAN (WLAN) Architecture:** Access point provisioning, non-overlapping 2.4 GHz RF channel allocation (Channels 1 & 6), WPA2-PSK (AES) security, and SSID-to-VLAN mapping.
* **Network Security & Traffic Filtering:** Named Extended IPv4 Access Control Lists (`ISOLATE_GUEST`) applied inbound at ingress subinterfaces to enforce inter-VLAN isolation while permitting upstream connectivity.
* **Verification & Documentation:** Structured troubleshooting and state validation using Cisco IOS CLI (`show ip interface brief`, `show interfaces trunk`, `show ipv6 interface brief`, `show ip route`, `show access-lists`).

---

## How to Use This Repository

1. Open any phase folder above to inspect the full lab documentation, topology diagrams, and CLI verification screenshots.
2. Download the corresponding `.pkt` file and open it in **Cisco Packet Tracer** (v8.2 or newer recommended) to test connectivity and inspect running configurations.
