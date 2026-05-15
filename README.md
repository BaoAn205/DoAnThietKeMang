# Enterprise Network System Design

Enterprise multi-site network infrastructure design project developed using Cisco Packet Tracer. The system was designed for a company operating a centralized Data Center, two branch offices, and an e-commerce platform targeting scalability and secure communication.

## 📌 Project Overview
This project focuses on designing and simulating a scalable enterprise network architecture capable of supporting:
- 1 Headquarters (HQ)
- 2 Branch Offices
- Centralized Data Center
- Internal enterprise services
- Online e-commerce platform

The network was designed following a hierarchical architecture model (Core – Distribution – Access) with security, redundancy, and scalability considerations.

---

## 🛠 Technologies & Concepts
- Cisco Packet Tracer
- VLAN Segmentation
- Inter-VLAN Routing
- EIGRP Dynamic Routing
- EtherChannel
- Site-to-Site VPN
- NAT/PAT
- ACL (Access Control List)
- DHCP & DNS Services
- AAA Authentication
- IDS / Monitoring
- Network Security Hardening

---

## 🧠 Key Features
- Multi-site enterprise network design
- Centralized Data Center architecture
- Department-based VLAN segmentation
- Secure branch connectivity using Site-to-Site VPN
- DMZ zone for Web and Mail servers
- Dynamic routing using EIGRP
- Redundant Layer 3 links and EtherChannel
- Firewall and ACL-based security policies
- DHCP Snooping, Dynamic ARP Inspection, and Port Security
- Scalable infrastructure supporting future expansion

---

## 🏗 Network Architecture
The infrastructure includes:
- Core, Distribution, and Access layers at HQ
- Layer 3 switching and routing
- Separate VLANs for departments, servers, management, and security
- Internal Server Farm and DMZ deployment
- WAN connectivity between HQ and branches

The system was designed to support:
- ~200 users at HQ
- ~50 users per branch
- Future scaling to approximately 1 million online customers

---

## 🔐 Security Implementation
Security mechanisms implemented in the design include:
- Firewall deployment at HQ and branch offices
- ACL-based traffic filtering
- Site-to-Site IPSec VPN
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- Port Security against MAC flooding
- NAT/PAT configuration
- Network segmentation using VLANs
- Monitoring and IDS integration

---

## 📂 Repository Contents

```bash
.
├── Enterprise_Network_Design_Report.docx
├── Enterprise_Network_Topology.pkt
└── README.md
