# 🌐 CMPG 325 - Computer Networks Semester Long Project (2025)

**North-West University (NWU)**  
**Department of Computer Science**  
**Student Name:** *Morongwe Molaba*  
**Module:** CMPG 325 - Computer Networks  
**Project:** Network Topologies Design & Simulation using Cisco Packet Tracer  
**Submission Deadline:** 13 October 2025 @ 23:55  

---

## 🧠 Project Overview

This project demonstrates the design, simulation and documentation of various **computer network topologies** using **Cisco Packet Tracer**.  
It explores how different network structures operate, how devices communicate and how protocols like **ARP**, **ICMP**, and **IPv6 NDP** are utilized for data exchange.

The project is divided into three main parts:
1. **Network Topologies Design & Simulation** — (Bus, Mesh, Star, Ring, Extended Star and a Hybrid Topology)  
2. **Individual Network Feature Configuration** — Advanced setup on a wireless network  
3. **Video Demonstration** — Overview, configuration explanation and testing

---

## 🧩 Topologies Implemented

| No. | Topology Type | Description | File |
|-----|----------------|-------------|------|
| 1 | [Bus Topology](#-bus-topology) | All nodes share one communication backbone through a hub. | `bus_topology.pkt` |
| 2 | [Mesh Topology](#-mesh-topology) | Multiple connections between nodes for redundancy. | `mesh_topology.pkt` |
| 3 | [Star Topology](#-star-topology) | Each device connects to a central switch, improving performance. | `star_topology.pkt` | 
| 4 | [Ring Topology](#-ring-topology) | Devices form a closed loop for equal data access. | `ring_topology.pkt` |
| 5 | [Extended Star Topology](#-extended-star-topology) | Multiple switches extend the star structure for scalability. | `extended_star_topology.pkt` |
| 6 | [Hybrid Topology](#-hybrid-topology) | Combines features of other topologies, with VLAN segmentation and IPv6. | `hybrid_topology.pkt` |

---

## 🧾 Tools & Technologies Used

| Tool | Purpose |
|------|----------|
| **Cisco Packet Tracer** | Network simulation and configuration |
| **GitHub** | Documentation and version control |
| **IPv4 / IPv6** | Network addressing and testing |
| **VLANs, DHCP, DNS, HTTP** | Used in Hybrid Topology |
| **ICMP, ARP, NDP** | Communication and connectivity verification |

---

## 🧰 Folder Structure

```
📁 CMPG325-NetworkProject/
│
├── 📂 topologies/
│ ├── 🧩 bus_topology.pkt
│ ├── 🧩 mesh_topology.pkt
│ ├── 🧩 star_topology.pkt 
│ ├── 🧩 ring_topology.pkt
│ ├── 🧩 extended_star_topology.pkt
│ └── 🧩 hybrid_topology.pkt
│
├── 🖼️ screenshots/
│ ├── 🖼️ bus_topology.png
│ ├── 🖼️ mesh_topology.png
│ ├── 🖼️ star_topology.png 
│ ├── 🖼️ ring_topology.png
│ ├── 🖼️ extended_star_topology.png
│ └── 🖼️ hybrid_topology.png
│
└── 📄 README.md
```
---

## 🚀 Quick Navigation

Jump directly to a topology section:

- [🖧 Bus Topology](#-bus-topology)
- [🌐 Mesh Topology](#-mesh-topology)
- [⭐ Star Topology](#-star-topology) 
- [🔁 Ring Topology](#-ring-topology)
- [🌟 Extended Star Topology](#-extended-star-topology)
- [⚡ Hybrid Topology](#-hybrid-topology)
- [📹 Video Demonstration](#-video-demonstration)
- [📖 Reflection](#-reflection)

---

## 🖧 Bus Topology

### 📘 Overview
The **Bus topology** was simulated in **Cisco Packet Tracer** using a single **Hub (Hub0)** that acts as the shared communication backbone.  
All six computers (PC0–PC5) are connected directly to the hub using **Copper Straight-Through cables**, representing a single broadcast domain.  
This setup replicates how early Ethernet networks using coaxial cables operated, where all nodes shared a common communication medium.

---

### ⚙️ Network Configuration

| Device | IPv4 Address | Subnet Mask | IPv6 Address | Default Gateway |
|---------|---------------|--------------|---------------|-----------------|
| PC0 | 192.168.1.1 | 255.255.255.0 | 2001:db8:1::1/64 | N/A |
| PC1 | 192.168.1.2 | 255.255.255.0 | 2001:db8:1::2/64 | N/A |
| PC2 | 192.168.1.3 | 255.255.255.0 | 2001:db8:1::3/64 | N/A |
| PC3 | 192.168.1.4 | 255.255.255.0 | 2001:db8:1::4/64 | N/A |
| PC4 | 192.168.1.5 | 255.255.255.0 | 2001:db8:1::5/64 | N/A |
| PC5 | 192.168.1.6 | 255.255.255.0 | 2001:db8:1::6/64 | N/A |

All devices belong to the same IPv4 and IPv6 subnet, allowing direct communication without the need for a router.

---

### 🌐 Protocols Used

| Protocol | Purpose |
|-----------|----------|
| **ARP (Address Resolution Protocol)** | Resolves IP addresses to MAC addresses before communication begins. |
| **ICMP (Internet Control Message Protocol)** | Used for connectivity testing through ping commands. |
| **IPv6 NDP (Neighbor Discovery Protocol)** | Handles IPv6 address resolution and neighbor verification. |

---

### 🧩 Topology Design

- 6 end devices (PC0–PC5)
- 1 Hub (Hub0) — acts as the shared medium
- 6 Copper Straight-Through cables (each connecting a PC to Hub0)
- No router or switch used (single network segment)

📷 **Topology Diagram:**

<p align="center">
  <img src="screenshots/bus_topology.png" alt="Network Topologies Overview" width="700">
</p>

---

### 🧠 Simulation Process

1. **Setup**  
   - All PCs were connected to **Hub0** using Copper Straight-Through cables.
   - Each PC was manually assigned IPv4 and IPv6 addresses.

2. **Testing with Simulation Mode**  
   - **ARP Requests** were observed as broadcasts from one PC to all others.  
   - **ICMP Echo Requests (Ping)** were used to confirm connectivity.  
   - The hub forwarded frames to all connected devices, mimicking a real bus medium.

3. **Connectivity Results**  
   - Every PC could successfully ping every other PC.  
   - IPv4 and IPv6 communication both tested successfully.

---

### 🧪 Connectivity Test Results

| Source | Destination | Protocol | Result |
|---------|--------------|-----------|--------|
| PC0 | PC3 | ICMP (Ping) | ✅ Successful |
| PC1 | PC5 | ICMP (Ping) | ✅ Successful |
| PC2 | PC4 | ICMP (Ping) | ✅ Successful |
| PC0 | PC1 | IPv6 Ping | ✅ Successful |
| PC3 | PC5 | IPv6 Ping | ✅ Successful |

---

### 🔒 Security and Limitations

| Aspect | Description |
|--------|--------------|
| **Security** | None implemented — all devices share the same collision and broadcast domain. |
| **Limitation** | High possibility of collisions and degraded performance as more devices are added. |
| **Reliability** | If the hub fails, the entire network goes down (single point of failure). |

---

### 💭 Reflection

This Bus topology demonstrates how early Ethernet networks operated using a single shared communication backbone.  
Although cost-effective and simple to configure, this design is inefficient for modern networks due to data collisions, limited scalability, and lack of fault tolerance.  

Modern networks use **Switches (Star Topology)** or **Routers (Hybrid)** to improve performance and segmentation.

---

### 📁 Files Included
| File | Description |
|------|--------------|
| `bus_topology.pkt` | Cisco Packet Tracer simulation file |
| `screenshots/bus_topology.png` | Screenshot of the topology |

---

### 🧾 Summary

✅ **IPv4 and IPv6 Configuration**  
✅ **ARP and ICMP Simulation**  
✅ **Successful Connectivity Tests**  
✅ **Full Documentation on GitHub**

---

# 🌐 Mesh Topology

## 📘 Overview
The **Mesh topology** provides high redundancy and reliability through multiple interconnections between switches and PCs.  
In this setup, **5 switches** and **5 PCs** were used, ensuring that data can travel along multiple paths.  
This design improves **fault tolerance** - if one link or switch fails, communication can still continue through alternate routes.

---

## ⚙️ Network Configuration

| **Device** | **IPv4 Address** | **Subnet Mask** | **IPv6 Address** | **Default Gateway** |
|-------------|------------------|------------------|------------------|---------------------|
| PC0 | 192.168.1.1 | 255.255.255.0 | FD00::1/64 | N/A |
| PC1 | 192.168.1.2 | 255.255.255.0 | FD00::2/64 | N/A |
| PC2 | 192.168.1.3 | 255.255.255.0 | FD00::3/64 | N/A |
| PC3 | 192.168.1.4 | 255.255.255.0 | FD00::4/64 | N/A |
| PC4 | 192.168.1.5 | 255.255.255.0 | FD00::5/64 | N/A |

Each PC connects to its respective switch and switches are interconnected to form a **full mesh**.  
All devices belong to the same **IPv4** and **IPv6** network for seamless communication.

---

## 🔒 Switch Security Configuration

Each switch was configured with:

- **User mode password**
- **Privileged EXEC mode password**
- **VTY (line 0–4) password**
- **Password encryption enabled**
- **MOTD banner:** “No unauthorized access is allowed”
- **Unused interfaces (Fa0/6–24)** shut down
- **Configuration saved** to NVRAM

---

## 🧩 Topology Design

- **5 PCs**
- **5 Switches** (fully interconnected)
- **10 Copper Crossover cables** for switch to switch connections
- **6 Copper Straight-Through cables** for switch to PC connections

---

## 📷 Topology Diagram

<p align="center">
  <img src="screenshots/mesh_topology.png" alt="Mesh Topology" width="700">
</p>

---

## 🌐 Protocols Used

| **Protocol** | **Purpose** |
|---------------|-------------|
| **ARP** | Resolves IP to MAC addresses |
| **ICMP** | Tests end-to-end connectivity |
| **NDP** | Verifies IPv6 neighbor connections |

---

## 🧪 Connectivity Test Results

| **Source** | **Destination** | **Protocol** | **Result** |
|-------------|------------------|---------------|-------------|
| PC0 | PC3 | ICMP (Ping) | ✅ Successful |
| PC1 | PC5 | IPv6 Ping | ✅ Successful |
| PC2 | PC4 | ARP + ICMP | ✅ Successful |

---

## 💭 Reflection

The **Mesh topology** proved highly **fault-tolerant** — any single link failure did not disrupt communication.  
However, it is **expensive and complex** to wire, making it less practical for large networks.  
It’s ideal for **critical environments** requiring maximum reliability, such as **data centers** or **backbone networks**.

---

### 📁 Files Included
| File | Description |
|------|--------------|
| `mesh_topology.pkt` | Cisco Packet Tracer simulation file |
| `screenshots/mesh_topology.png` | Screenshot of the topology |

---


