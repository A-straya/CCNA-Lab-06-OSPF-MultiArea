
[![CCNA Lab 06 — Enterprise OSPF Routing](assets/banner.svg)](assets/banner.svg)

![status](https://img.shields.io/badge/STATUS-NEIGHBOR%20FULL-00ffb0?style=for-the-badge&labelColor=010b0e)
![protocol](https://img.shields.io/badge/PROTOCOL-OSPF%20AREA%200-00e5ff?style=for-the-badge&labelColor=010b0e)
![platform](https://img.shields.io/badge/PLATFORM-Cisco%20Packet%20Tracer-0078d4?style=for-the-badge&labelColor=010b0e)
![devices](https://img.shields.io/badge/DEVICES-2%20ROUTERS%20%7C%202%20SWITCHES-ffb703?style=for-the-badge&labelColor=010b0e)
![operator](https://img.shields.io/badge/AUTHOR-Aya%20Hathout-00ffb0?style=for-the-badge&labelColor=010b0e)

### `R1(config)# router ospf 1` — enterprise dynamic routing lab

*ABC Technologies has expanded into two departments connected through dedicated routers. Static routing doesn't scale — this lab replaces it with OSPF so the routers automatically exchange routing information and keep both departments talking to each other.*

```
+ [BOOT]    R1 (1941) ...................................... ONLINE
+ [BOOT]    R2 (1941) ...................................... ONLINE
+ [BOOT]    SW1 / SW2 (2960) ................................ ONLINE
+ [OSPF]    router ospf 1 on R1 &amp; R2 ........................ ENABLED
+ [OSPF]    network statements advertised ................... DONE
+ [OK]      R1 &lt;-&gt; R2 neighbor adjacency .................... FULL
+ [OK]      PC1/PC2 &lt;-&gt; PC3/PC4 end-to-end connectivity ..... SUCCESS
```

---

## `0x00` — Overview

This project demonstrates the deployment of **Open Shortest Path First (OSPF)** in a small enterprise network. The lab replaces static routing with a dynamic routing protocol, allowing routers to automatically exchange routing information and maintain connectivity between different departments — practical enterprise routing concepts commonly found in real-world Cisco environments.

## `0x01` — Scenario

**ABC Technologies** has expanded its infrastructure into two departments connected through dedicated routers. As the network administrator, the objective is to deploy OSPF to create a scalable and reliable routing environment while ensuring seamless communication across the enterprise network.

---

## `0x02` — Objectives

- [x] Configure router hostnames
- [x] Configure IPv4 addressing
- [x] Configure OSPF Process ID
- [x] Configure Router IDs
- [x] Advertise connected networks
- [x] Establish OSPF neighbor relationships
- [x] Verify routing tables
- [x] Test end-to-end connectivity
- [x] Troubleshoot routing issues

---

## `0x03` — Devices

| Device | Quantity |
|---|---|
| Cisco 1941 Routers | 2 |
| Cisco 2960 Switches | 2 |
| PCs | 4 |

---

## `0x04` — Topology

[![Enterprise OSPF topology](assets/topology.svg)](assets/topology.svg)

🟢 LAN / access &nbsp;·&nbsp; 🔵 switch uplink &nbsp;·&nbsp; 🟠 router / OSPF process

```
            Administration Department

      PC1                    PC2
       |                      |
+-------------------------------+
|             SW1               |
+-------------------------------+
               |
            Gig0/0
               |
              R1
            Gig0/1
               |
====================================
          10.0.12.0 /30
====================================
               |
            Gig0/0
              R2
            Gig0/1
               |
+-------------------------------+
|             SW2               |
+-------------------------------+
       |                      |
      PC3                    PC4

             IT Department
```

---

## `0x05` — IP Addressing Plan

### Router interfaces

| Device | Interface | IP Address |
|---|---|---|
| R1 | G0/0 | 192.168.10.1 /24 |
| R1 | G0/1 | 10.0.12.1 /30 |
| R2 | G0/0 | 10.0.12.2 /30 |
| R2 | G0/1 | 192.168.20.1 /24 |

### PC addressing

| Device | IP Address | Gateway |
|---|---|---|
| PC1 | 192.168.10.10 | 192.168.10.1 |
| PC2 | 192.168.10.20 | 192.168.10.1 |
| PC3 | 192.168.20.10 | 192.168.20.1 |
| PC4 | 192.168.20.20 | 192.168.20.1 |

---

## `0x06` — Configuration Tasks

- [x] Configure router interfaces
- [x] Configure hostnames
- [x] Configure IPv4 addressing
- [x] Enable OSPF
- [x] Configure Router IDs
- [x] Advertise connected networks
- [x] Verify OSPF neighbors
- [x] Verify routing tables
- [x] Test end-to-end connectivity

---

## `0x07` — Verification Commands

```
show ip interface brief
show ip route
show ip ospf neighbor
show ip protocols
show ip ospf interface
ping
traceroute
```

---

## `0x08` — Expected Results

- [x] OSPF neighbor relationship is successfully established
- [x] Dynamic routes appear in both routing tables
- [x] All PCs communicate successfully across departments
- [x] The routing table updates automatically after topology changes

---

## `0x09` — Skills Practiced

| Skill | Applied in |
|---|---|
| Dynamic Routing | OSPF process configuration on R1 &amp; R2 |
| OSPF Configuration | Router IDs, network statements, area 0 |
| Cisco IOS CLI | Full router/switch command-line config |
| Enterprise Routing | Multi-department connectivity design |
| Network Verification | `show` command suite |
| Network Troubleshooting | Neighbor adjacency &amp; routing table checks |

---

## `0x10` — Real-World Applications

The concepts implemented in this lab are widely used in:

- Enterprise Networks
- Universities
- Hospitals
- Financial Institutions
- Government Organizations
- Corporate Campuses

---

## `0x11` — Future Improvements

- [ ] OSPF Authentication
- [ ] Route Summarization
- [ ] Default Route Advertisement
- [ ] Passive Interfaces
- [ ] IPv6 OSPF
- [ ] Multi-Area OSPF

---

## `0x12` — Repository Structure

```
CCNA-Lab-06-OSPF/
├── README.md
├── CCNA-Lab-06-OSPF.pkt
└── assets/
    ├── banner.svg
    └── topology.svg
```

---

🛰️ Cisco Packet Tracer lab · OSPF single-area enterprise routing · for learning purposes only

**Author:** Aya Hathout — *Network &amp; Cybersecurity Student*

⭐ If you found this project useful, consider giving it a star!

