# Resilient, Segmented and Secure Multi-Site Network

A simulated network for a fictional regional health-services organisation, built and tested in **Cisco Packet Tracer 9.0**. It replaces a flat, single-path network with a segmented, redundant design that connects a head office, seven sub-districts and a backup site.

**Author:** Trishia Maluleka

![Network topology](images/topology.png)

## The problem

A typical district health network is flat and has a single path to everything. One failed link or device can cut off a whole facility, every user can reach sensitive data, and faults are found slowly and by hand.

## The design

| Area | What was built |
|---|---|
| Segmentation | 13 VLANs: 7 head-office departments, voice, printers, servers, management, WAN-SD and core link. Addressing planned with /28, /27, /26 and /24 subnets under 10.91.0.0/16. |
| Core and gateways | Two Layer 3 core switches (Catalyst 3560) running HSRP, with Rapid-PVST and an LACP EtherChannel between them. Every department switch connects to both cores. |
| Routing and WAN | OSPF area 0 across all sites. Four head-office edge routers connect through a Frame Relay cloud (three circuits) that models the service provider. Sub-districts join through the WAN-SD segment (172.16.100.0/28). |
| Firewalls | Cisco ASA 5505: a perimeter pair, a server-room pair and one per sub-district. Inside/outside security levels with an inbound ACL. |
| Access control | Per-VLAN ACLs on the core keep departments apart. Only the ICT VLAN can reach the management VLAN. |
| Layer 2 security | Port security (sticky MAC, restrict), BPDU guard, PortFast and DHCP snooping on the access switches. |
| Services | Two DHCP servers (split pools, relayed with `ip helper-address`), a file/DNS server, and an NMS collecting syslog and SNMP. |
| Backup site | A wireless LAN (10.91.80.0/24) behind two routers sharing one gateway (HSRP group 80), with backup file and DHCP servers. |

Scale: 1 head office, 7 sub-districts, 1 backup site, 18 switches (2 Layer 3), 11 routers and 11 firewalls.

## Repository contents

| Path | Contents |
|---|---|
| `pkt/` | The Packet Tracer project file (`Network_project_3.3.pkt`). Open it in Cisco Packet Tracer 9.0 or later. |
| `configs/` | Running-config of every router, switch and firewall (40 files). |
| `docs/` | The full write-up: requirements, IP plan and subnetting, cabling, security and redundancy approach, configuration and testing. |
| `images/` | The topology diagram (PNG, SVG and an editable draw.io file). |

## How to use it

1. Install Cisco Packet Tracer 9.0 (free from Cisco Networking Academy).
2. Open `pkt/Network_project_3.3.pkt`.
3. Check the configuration, for example `show standby brief` on the core switches, `show ip ospf neighbor` on the routers and `show etherchannel summary` on the cores.
4. Test failover by shutting down CORE-SW1, one EtherChannel member link or a Frame Relay link, and watch traffic continue.

## Not built (future work)

IPsec VPN backup, SSH and AAA, DAI, IDS/IPS and ASA stateful failover. Each sub-district has a single router, firewall and switch, and the wireless network is open. Planned improvements: those controls, redundant devices at each site, WPA2, automated backup replication, 802.1X and IPv6.

## Skills shown

VLANs and trunking, inter-VLAN routing, HSRP, EtherChannel (LACP), OSPF, Frame Relay, ASA firewalls and ACLs, Layer 2 security, subnetting and IP planning, network testing and technical documentation.

## Note

This is a lab project built in a simulator. It uses private (RFC 1918) and documentation (RFC 5737) addresses and a lab SNMP community string. It contains no real patient data and must not be used as a production configuration.
