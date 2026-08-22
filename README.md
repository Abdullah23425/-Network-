# 🏢 Enterprise Supply Chain Network Infrastructure & Security Simulation

![Cisco Packet Tracer](https://img.shields.io/badge/Simulator-Cisco%20Packet%20Tracer-blue?style=for-the-badge&logo=cisco)
![Configuration](https://img.shields.io/badge/Configuration-100%25%20CLI-orange?style=for-the-badge)
![Routing](https://img.shields.io/badge/Routing-OSPF%20Multi--Area-red?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-ZPF%20%26%20ACLs-green?style=for-the-badge)
![Subnetting](https://img.shields.io/badge/Addressing-VLSM%20Subnetting-purple?style=for-the-badge)

An enterprise-grade network infrastructure design and CLI simulation mirroring a large-scale **Supply Chain System**. Built entirely via Cisco Packet Tracer CLI, this project focuses on network security, high availability, inter-site routing, and zone-based traffic control.

---

## 📌 Full Network Topology Overview

<img width="1280" height="820" alt="1754003516041" src="https://github.com/user-attachments/assets/9d315c04-9a12-40a3-b753-63097466f3a0" />


*Complete logical topology incorporating Dual HQs, Shipping Infrastructure, ISP Public Network, and Internal User Networks.*

---

## 🏗 Network Architecture & VLSM Breakdown

The network is structured using **VLSM Subnetting** under the `192.168.1.0/24` range to isolate services and provide multi-department scalability[cite: 3]:

### 1. **HQ1 Subnet (`192.168.1.40/29` Inter-Switch Range)**
<img width="968" height="662" alt="1754003515327" src="https://github.com/user-attachments/assets/af0f9048-f8e7-42ee-98c9-365e02103cbe" />

* **Core Switch:** Cisco Catalyst 3560 Multilayer Switch (`3560-24PS`)[cite: 3].
* **Edge Routing:** Cisco ISR4331 (`Router3`) connected via `/30` WAN links[cite: 3].
* **Departmental VLANs:**
  * **VLAN 10:** `192.168.1.48 /29` (Hosts `.50`, `.51`)[cite: 3]
  * **VLAN 20:** `192.168.1.56 /29` (Hosts `.58`, `.59`)[cite: 3]
  * **VLAN 30:** `192.168.1.64 /29` (Hosts `.66`, `.67`)[cite: 3]

### 2. **HQ2 Subnet (`192.168.1.32/29`)**
<img width="963" height="687" alt="1754003515180" src="https://github.com/user-attachments/assets/3844d517-6d47-46bd-8eab-bca41cd5a806" />

* **Edge Routers:** Dual ISR4331/4321 Routers (`Router2` & `Router5`) interconnected via Serial interfaces (`192.168.1.96 /30`)[cite: 3].
* **Departmental VLANs:**
  * **VLAN 40:** `192.168.1.72 /29` (Hosts `.74`, `.75`)[cite: 3]
  * **VLAN 50:** `192.168.1.80 /29` (Hosts `.82`, `.83`)[cite: 3]
  * **VLAN 60:** `192.168.1.88 /29` (Hosts `.90`, `.91`)[cite: 3]

### 3. **Shipping Company Infrastructure (`192.168.1.0/28`)**
<img width="695" height="463" alt="1754003513936" src="https://github.com/user-attachments/assets/501957c6-2df1-4ebf-b452-33262bc67818" />

* **Server Farm:** Dedicated Web and Database Servers (`.5` and `.6`) with **Static NAT**[cite: 3].
* **Wireless LAN:** Integrated Access Point for mobile field devices (Tablets `.8`, Laptops `.9`)[cite: 3].
* **Layer 2 Security:** Hardened access switches (`S6`) with Port Security[cite: 3].

### 4. **Users / Branch Network (`192.168.1.16/28`)**
<img width="497" height="435" alt="1754003514156" src="https://github.com/user-attachments/assets/e546b5f5-ed69-4c00-953a-7bd981a7a898" />

* **DHCP Server:** Centralized IP pool distribution managed by `Router1`[cite: 3].
* **Hosts:** Dynamic addressing for clients (`PC6` through `PC10`)[cite: 3].

---

## ⚙️ Implemented Protocols & Key Features

| Layer / Domain | Technologies Implemented | Description |
| :--- | :--- | :--- |
| **Layer 2 Switching** | VLANs, 802.1Q Trunking, STP | Departmental isolation, trunk links, and loop prevention[cite: 3]. |
| **Layer 3 Routing** | Multi-Area OSPF, Inter-VLAN Routing | Dynamic route propagation and SVI/Router-on-a-Stick routing[cite: 3]. |
| **Network Services** | DHCP, Static NAT, PAT | Automated IP configuration and public-to-private address mapping[cite: 3]. |
| **Perimeter Security** | ZPF, Extended ACLs, SSH | Stateful firewall inspection, packet filtering, and secure management[cite: 3]. |

---

## 📂 Repository Structure

```text
.
├── Topology/
│   └── Enterprise_Supply_Chain_Final.pkt   # Cisco Packet Tracer Simulation
├── Configurations/
│   ├── HQ1_Core_Switch_3560.txt           # Multilayer Switch & SVI CLI Configs
│   ├── HQ1_Router3_ISR4331.txt            # Border Router & OSPF Configs
│   ├── HQ2_Routers_Config.txt             # Dual Router Redundancy Configs
│   ├── Shipping_Company_Router.txt        # Static NAT & Server DMZ Configs
│   └── User_Branch_Router1.txt            # DHCP & Edge Configs
├── Images/
│   ├── overall_topology.jpeg
│   ├── hq1_topology.jpeg
│   ├── hq2_topology.jpeg
│   ├── shipping_company.jpeg
│   └── users_network.jpeg
└── README.md
