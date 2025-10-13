# 🌐 CMPG 325 - Computer Networks Semester Long Project (2025)

**North West University (NWU)**  
**Department of Computer Science**  
**Student Name:** *Morongwe Molaba*  
**Student Number:** *36544035*  
**Module:** CMPG 325 - Computer Networks  
**Project:** Network Topologies Design & Simulation using Cisco Packet Tracer  
**Submission Deadline:** 13 October 2025 @ 23:55  

---

## 🧠 Project Overview

This project demonstrates the design, simulation and documentation of various **computer network topologies** using **Cisco Packet Tracer**.  
It explores how different network structures operate, how devices communicate and how protocols like **ARP**, **ICMP** and **IPv6 NDP** are utilized for data exchange.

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
| 7 | [Basic Wireless Network](#-basic-wireless-network) | Connects devices wirelessly using access point. | `basic_wireless_network.pkt` |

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
│ ├── 🧩 hybrid_topology.pkt
│ └── 🧩 basic_wireless_network.pkt
│
├── 🖼️ screenshots/
│ ├── 🖼️ bus_topology.png
│ ├── 🖼️ mesh_topology.png
│ ├── 🖼️ star_topology.png 
│ ├── 🖼️ ring_topology.png
│ ├── 🖼️ extended_star_topology.png
│ ├── 🖼️ hybrid_topology.png
│ └── 🖼️ basic_wireless_network.png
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
- [📡 Basic Wireless Network](#-basic-wireless-network)
- [📹 Video Demonstration](#-video-demonstration)

---

## 🖧 Bus Topology

### 📘 Overview
The **Bus topology** was simulated in **Cisco Packet Tracer** using a linear arrangement of **five switches** (Switch0–Switch4), each connected to a single **PC** (PC0–PC4). These switches were interconnected using **Copper Crossover cables**, forming a shared communication backbone that mimics the behavior of a traditional bus topology.

This setup replicates how early Ethernet networks operated over coaxial cable, where all nodes shared a common transmission medium. While switches introduce some segmentation, the linear chaining preserves the conceptual essence of a bus topology.



---

### ⚙️ Network Configuration

| Device | IPv4 Address | Subnet Mask | IPv6 Address | Default Gateway |
|---------|---------------|--------------|---------------|-----------------|
| PC0 | 192.168.1.1 | 255.255.255.0 | 2001:db8:1::1/64 | N/A |
| PC1 | 192.168.1.2 | 255.255.255.0 | 2001:db8:1::2/64 | N/A |
| PC2 | 192.168.1.3 | 255.255.255.0 | 2001:db8:1::3/64 | N/A |
| PC3 | 192.168.1.4 | 255.255.255.0 | 2001:db8:1::4/64 | N/A |
| PC4 | 192.168.1.5 | 255.255.255.0 | 2001:db8:1::5/64 | N/A |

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

- 5 PCs (PC0 - PC5)
- 5 switches - acts as the shared medium
- 4 Copper Crossover cables (interconnecting switches)
- 4 Copper Straight Through cables (each connecting a PC to switch)

📷 **Topology Diagram:**

<p align="center">
  <img src="screenshots/bus_topology.png" alt="Network Topologies Overview" width="700">
</p>

---

### 🧠 Simulation Process

1. **Setup**  
   - Each PC was connected to its respective switch using **Copper Straight-Through cables**.
   - Switches were daisy-chained in a linear fashion to simulate a bus-like backbone.  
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
| PC1 | PC4 | ICMP (Ping) | ✅ Successful |
| PC2 | PC4 | ICMP (Ping) | ✅ Successful |
| PC0 | PC1 | IPv6 Ping | ✅ Successful |
| PC3 | PC4 | IPv6 Ping | ✅ Successful |

---

### 🔒 Security and Limitations

| Aspect | Description |
|--------|--------------|
| **Security** | No segmentation - all devices operate within the same broadcast domain. |
| **Limitation** | Increased traffic and potential broadcast storms as more devices are added. |
| **Reliability** | Failure of a central switch disrupts downstream communication. |
| **Scalability** | Limited - linear chaining is inefficient for large or high-performance networks. |



---

### 💭 Reflection

This simulation illustrates the conceptual structure of a **Bus topology** using modern switching hardware. While switches offer better performance than hubs, the linear chaining still exposes limitations in scalability, fault tolerance and broadcast control.

For modern networks, **Star** and **Hybrid topologies** using routers and managed switches are preferred, offering improved segmentation, reliability and scalability.

---

### 📁 Files Included
| File | Description |
|------|--------------|
| `bus_topology.pkt` | Cisco Packet Tracer simulation file |
| `screenshots/bus_topology.png` | Screenshot of the topology |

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
- **VTY password**
- **Password encryption enabled**
- **MOTD banner:** “No unauthorized access is allowed”
- **Unused interfaces (Fa0/6–24)** shut down
- **Configuration saved** to NVRAM

---

### 🌐 Protocols Used

| Protocol | Purpose |
|-----------|----------|
| **ARP (Address Resolution Protocol)** | Resolves IP addresses to MAC addresses before communication begins. |
| **ICMP (Internet Control Message Protocol)** | Used for connectivity testing through ping commands. |
| **IPv6 NDP (Neighbor Discovery Protocol)** | Handles IPv6 address resolution and neighbor verification. |

---

## 🧩 Topology Design

- **5 PCs**
- **5 Switches** (fully interconnected)
- **10 Copper Crossover cables** for switch to switch connections
- **6 Copper Straight Through cables** for switch to PC connections

---

## 📷 Topology Diagram

<p align="center">
  <img src="screenshots/mesh_topology.png" alt="Mesh Topology" width="700">
</p>

---

### 🧠 Simulation Process

1. **Setup**  
   - Each switch was connected to every other switch using **Copper Cross-Over cables** to form a full mesh network.
   - Each PC was connected to a switch using **Copper Straight-Through cables**
   - Devices were manually assigned IP addresses in the range **192.168.1.1 – 192.168.1.6** with subnet mask **255.255.255.0**.  

2. **Testing with Simulation Mode**  
   - **ARP Requests** confirmed address resolution between PCs.  
   - **ICMP Echo Requests (Ping)** verified connectivity between all nodes.  
   - Each link was tested individually to ensure redundancy worked correctly.

3. **Connectivity Results**  
   - Every PC could successfully ping every other PC directly.  
   - Network redundancy was verified by disabling a single link — communication still succeeded via alternate paths.


---

## 🧪 Connectivity Test Results

| Source | Destination | Protocol | Result |
|---------|--------------|-----------|--------|
| PC0 | PC1 | ICMP (Ping)    | ✅ Successful |
| PC0 | PC2 | ICMP (Ping)    | ✅ Successful |
| PC1 | PC3 | ICMP (Ping)    | ✅ Successful |
| PC2 | PC4 | ICMPv6 (Ping)  | ✅ Successful |
| PC3 | PC4 | ICMPv6 (Ping)  | ✅ Successful |
| PC4 | PC0 | ICMPv6 (Ping)  | ✅ Successful |

---

### 🔒 Security and Limitations

| Aspect | Description |
|--------|--------------|
| **Security** | Very secure - no single device controls traffic and data can use multiple routes. |
| **Limitation** | Complex and expensive to maintain due to the large number of connections required. |
| **Reliability** | Extremely high - multiple redundant paths prevent complete network failure. |
| **Scalability** | Poor - adding new devices increases the number of required connections exponentially. |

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

# ⭐ Star Topology

## 📘 Overview
The **Star topology** centers around a single switch (**Switch0**) with **6 PCs** connected to it.  
This is the most common topology in modern LANs, providing **centralized management** and **improved performance**.

---

## ⚙️ Network Configuration

| **Device** | **IPv4 Address** | **Subnet Mask** | **IPv6 Address** | **Default Gateway** |
|-------------|------------------|------------------|------------------|---------------------|
| PC0 | 192.168.10.1 | 255.255.255.0 | FD10:10::1/64 | N/A |
| PC1 | 192.168.10.2 | 255.255.255.0 | FD10:10::2/64 | N/A |
| PC2 | 192.168.10.3 | 255.255.255.0 | FD10:10::3/64 | N/A | 
| PC3 | 192.168.10.4 | 255.255.255.0 | FD10:10::4/64 | N/A |
| PC4 | 192.168.10.5 | 255.255.255.0 | FD10:10::5/64 | N/A |
| PC5 | 192.168.10.6 | 255.255.255.0 | FD10:10::6/64 | N/A |

---

## 🔒 Switch Security Configuration

Each switch was configured with:

- **User mode password**
- **Privileged EXEC mode password**
- **VTY password**
- **Password encryption** enabled
- **MOTD banner:** “No unauthorized access is allowed”
- **Unused interfaces (Fa0/7–24)** shut down
- **Configuration saved** to NVRAM

---

### 🌐 Protocols Used

| Protocol | Purpose |
|-----------|----------|
| **ARP (Address Resolution Protocol)** | Resolves IP addresses to MAC addresses before communication begins. |
| **ICMP (Internet Control Message Protocol)** | Used for connectivity testing through ping commands. |
| **IPv6 NDP (Neighbor Discovery Protocol)** | Handles IPv6 address resolution and neighbor verification. |

---

## 🧩 Topology Design

- **6 PCs**
- **1 Switch**
- **6 Copper Straight Through cables** for switch to PC connections

---

## 📷 Topology Diagram

<p align="center">
  <img src="screenshots/star_topology.png" alt="Star Topology" width="700">
</p>

---

### 🧠 Simulation Process

1. **Setup**  
   - Six PCs were connected to Switch0 using Copper Straight-Through cables.
   - Each PC was manually assigned IPv4 and IPv6 addresses.

2. **Testing with Simulation Mode**  
   - **ARP Requests** and **ICMP Echo Requests** were used to verify communication between all nodes.
   - The switch intelligently forwarded frames only to the destination port, minimizing broadcast traffic.

3. **Connectivity Results**  
   - All PCs could successfully communicate with one another.  
   - Both IPv4 and IPv6 protocols operated flawlessly.
     
---

## 🧪 Connectivity Test Results

| Source | Destination | Protocol | Result |
|---------|--------------|-----------|--------|
| PC0 | PC1 | ICMPv6 (Ping)  | ✅ Successful |
| PC0 | PC2 | ICMPv6 (Ping)  | ✅ Successful |
| PC1 | PC3 | ICMPv6 (Ping)  | ✅ Successful |
| PC2 | PC4 | ICMP (Ping)    | ✅ Successful |
| PC3 | PC5 | ICMP (Ping)    | ✅ Successful |
| PC4 | PC0 | ICMP (Ping)    | ✅ Successful |

---

### 🔒 Security and Limitations

| Aspect | Description |
|--------|--------------|
| **Security** | Fair - since all devices communicate through a central switch, traffic can be better managed and filtered.|
| **Limitation** | The central switch is a single point of failure. |
| **Reliability** | High - one device failure does not affect others. |
| **Scalability** | Excellent - new devices can be added easily by connecting them to the central switch without disrupting the network. |

---

## 💭 Reflection

The **Star topology** was **easy to set up and troubleshoot**.  
A failure in one cable only affects one device, but if the **central switch** fails, the entire network stops.  
This makes it ideal for **small to medium-sized LANs** where simplicity and cost-efficiency matter.

---

### 📁 Files Included
| File | Description |
|------|--------------|
| `star_topology.pkt` | Cisco Packet Tracer simulation file |
| `screenshots/star_topology.png` | Screenshot of the topology |

---

# 🔁 Ring Topology

## 📘 Overview
The **Ring topology** connects **6 switches** in a closed loop, each switch linked to one PC.  
Data travels in one direction around the ring until it reaches its destination, ensuring **predictable network paths**.

---

## ⚙️ Network Configuration

| **Device** | **IPv4 Address** | **IPv6 Address** | **Default Gateway** |
|-------------|------------------|------------------|---------------------|
| PC0 | 192.168.1.1 | FD00::1/64 | N/A |
| PC1 | 192.168.1.2 | FD00::2/64 | N/A |
| PC2 | 192.168.1.3 | FD00::3/64 | N/A |
| PC3 | 192.168.1.4 | FD00::4/64 | N/A |
| PC4 | 192.168.1.5 | FD00::5/64 | N/A |
| PC5 | 192.168.1.6 | FD00::6/64 | N/A |

---

## 🔒 Switch Security Configuration

Each switch was configured with:

- **User mode password**
- **Privileged EXEC mode password**
- **VTY password**
- **Password encryption** enabled
- **MOTD banner:** “No unauthorized access is allowed”
- **Unused interfaces (Fa0/4–24)** shut down
- **Configuration saved** to NVRAM

---

### 🌐 Protocols Used

| Protocol | Purpose |
|-----------|----------|
| **ARP (Address Resolution Protocol)** | Resolves IP addresses to MAC addresses before communication begins. |
| **ICMP (Internet Control Message Protocol)** | Used for connectivity testing through ping commands. |
| **IPv6 NDP (Neighbor Discovery Protocol)** | Handles IPv6 address resolution and neighbor verification. |

---

## 🧩 Topology Design

- **6 PCs**
- **6 Switches**
- **6 Copper Crossover cables** for switch to switch connections
- **6 Copper Straight Through cables** for switch to PC connections

---

## 📷 Topology Diagram

<p align="center">
  <img src="screenshots/ring_topology.png" alt="Ring Topology" width="700">
</p>

---

### 🧠 Simulation Process

1. **Setup**  
   - Six switches were connected in a closed loop using Copper Crossover cables.
   - Each PC was connected to a switch using Copper Straight-Through cables.
   - Each PC was assigned IPv4 and IPv6 addresses within the same subnet.

2. **Testing with Simulation Mode**  
   - Data frames traveled in one direction around the ring until they reached the destination.
   - ARP resolved MAC addresses and ICMP Ping verified reachability.
   - A link failure test showed that breaking one connection disrupted the ring.

3. **Connectivity Results**  
   - All PCs successfully exchanged packets when the ring was complete.
   - IPv4 and IPv6 both confirmed functional end-to-end communication.
     
---

## 🧪 Connectivity Test Results

| Source | Destination | Protocol | Result |
|---------|--------------|-----------|--------|
| PC0 | PC1 | ICMPv6 (Ping)  | ✅ Successful |
| PC0 | PC2 | ICMPv6 (Ping)  | ✅ Successful |
| PC1 | PC3 | ICMPv6 (Ping)  | ✅ Successful |
| PC2 | PC4 | ICMP (Ping)    | ✅ Successful |
| PC3 | PC5 | ICMP (Ping)    | ✅ Successful |
| PC4 | PC0 | ICMP (Ping)    | ✅ Successful |

All tests passed, confirming **bidirectional communication**.

---

### 🔒 Security and Limitations

| Aspect | Description |
|--------|--------------|
| **Security** | Moderate - devices communicate through neighboring switches, reducing unauthorized access. |
| **Limitation** | A single cable or switch failure can break the communication loop and disrupt the entire network. |
| **Reliability** | Fair - the topology depends heavily on each link in the ring. Adding or removing devices requires temporary network downtime. |
| **Scalability** | Limited - expansion requires breaking the ring and reconfiguring the connections, making it less flexible for large networks. |

---

## 💭 Reflection

The **Ring topology** demonstrated how data flows **sequentially** from one switch to the next.  
It offers **deterministic communication**, but a **single link failure** can disrupt the entire loop.  
Modern networks mitigate this by using **dual rings** or **redundant paths**.

---

### 📁 Files Included
| File | Description |
|------|--------------|
| `ring_topology.pkt` | Cisco Packet Tracer simulation file |
| `screenshots/ring_topology.png` | Screenshot of the topology |

---

# 🌟 Extended Star Topology

## 📘 Overview
The **Extended Star topology** combines multiple switches (**5**) connected in a hierarchy, with **12 PCs** distributed across them.  
This structure is **scalable** and suitable for **larger networks** like offices or labs.

---

## ⚙️ Network Configuration

| **Device** | **IPv4 Address** | **IPv6 Address** | **Default Gateway** |
|-------------|------------------|------------------|---------------------|
| PC0 | 192.168.50.1 | FD50::1/64 | N/A |
| PC1 | 192.168.50.2 | FD50::2/64 | N/A |
| PC2 | 192.168.50.3 | FD50::3/64 | N/A |
| PC3 | 192.168.50.4 | FD50::4/64 | N/A |
| PC4 | 192.168.50.5 | FD50::5/64 | N/A |
| PC5 | 192.168.50.6 | FD50::6/64 | N/A |
| PC6 | 192.168.50.7 | FD50::7/64 | N/A |
| PC7 | 192.168.50.8 | FD50::8/64 | N/A |
| PC8 | 192.168.50.9 | FD50::9/64 | N/A |
| PC9 | 192.168.50.10 | FD50::10/64 | N/A |
| PC10 | 192.168.50.11 | FD50::11/64 | N/A |
| PC11 | 192.168.50.12 | FD50::12/64 | N/A |

---

## 🔒 Switch Security Configuration

Each switch was configured with:

- **User mode password**
- **Privileged EXEC mode password**
- **VTY password**
- **Password encryption** enabled
- **MOTD banner:** “No unauthorized access is allowed”
- **Unused interfaces (Fa0/4–24)** shut down
- **Configuration saved** to NVRAM

---

### 🌐 Protocols Used

| Protocol | Purpose |
|-----------|----------|
| **ARP (Address Resolution Protocol)** | Resolves IP addresses to MAC addresses before communication begins. |
| **ICMP (Internet Control Message Protocol)** | Used for connectivity testing through ping commands. |
| **IPv6 NDP (Neighbor Discovery Protocol)** | Handles IPv6 address resolution and neighbor verification. |

---

## 🧩 Topology Design

- **12 PCs**
- **5 Switches**
- **4 Copper Crossover cables** for switch to switch connections
- **12 Copper Straight Through cables** for switch to PC connections

---

## 📷 Topology Diagram

<p align="center">
  <img src="screenshots/extended_star_topology.png" alt="Extended Star Topology" width="700">
</p>

---

### 🧠 Simulation Process

1. **Setup**  
   - Five switches were used to connect 12 PCs in a hierarchical structure.
   - Each PC was assigned IPv4 and IPv6 addresses manually.
   - One core switch connected to four access switches, forming the extended star pattern.

2. **Testing with Simulation Mode**  
   - ARP and NDP were used for MAC resolution and ICMP Ping verified communication across all PCs.
   - Connectivity was tested both within the same switch and between different switches.
   - All inter-switch connections functioned properly with no packet loss.
  
3. **Connectivity Results**  
   - Every PC successfully pinged devices connected to other switches.
   - IPv4 and IPv6 communications both confirmed.

---

### 🧪 Connectivity Test Results

| Source | Destination | Protocol | Result |
|---------|--------------|-----------|--------|
| PC0 | PC10 | ICMP (Ping) | ✅ Successful |
| PC2 | PC6 | ICMPv6 (Ping) | ✅ Successful |
| PC4 | PC11 | ICMP (Ping) | ✅ Successful |
| PC5 | PC7 | ICMPv6 (Ping) | ✅ Successful |

---

### 🔒 Security and Limitations

| Aspect | Description |
|--------|--------------|
| **Security** | High - traffic passes through multiple managed switches, allowing administrators to implement VLANs, port security and access control. |
| **Limitation** | The network still depends on the core switch — if it fails, communication between branches stops. |
| **Reliability** | Very High - device or cable failure in one branch does not affect other branches. |
| **Scalability** | Excellent - easy to expand by adding new switches or PCs to the network’s branches. Ideal for medium to large organizations. |

---

## 💭 Reflection

This topology merges **hierarchical scalability** and **fault isolation**.  
It’s highly practical for **real-world organizations** and **campus networks**, where multiple departments connect under one main switch.

---

### 📁 Files Included
| File | Description |
|------|--------------|
| `extended_star_topology.pkt` | Cisco Packet Tracer simulation file |
| `screenshots/extended_star_topology.png` | Screenshot of the topology |

---

# 🌐 Hybrid VLAN-Based Topology

## 📘 Overview
The **Hybrid topology** integrates multiple VLANs across managed switches to simulate a segmented enterprise network.  
It includes **four VLANs** serving different departments - **Servers, Development, Office and Workstations** — with a mix of **manual and DHCP-based IP assignment**.  
This design supports **logical separation**, **controlled broadcast domains** and **scalable IPv4/IPv6 deployment**.

---

## ⚙️ Network Configuration

| **Device**   | **VLAN** | **IPv4 Address** | **IPv6 Address**       | **Default Gateway** |
|--------------|----------|------------------|------------------------|---------------------|
| HTTP         | VLAN 1   | 192.168.1.1/24   | 2001:DB8:1::12/64      | 192.168.1.1         |
| DNS          | VLAN 1   | 192.168.1.3/24   | 2001:DB8:1::53/64      | 192.168.1.1         |
| DHCP         | VLAN 1   | 192.168.1.2/24   | 2001:DB8:1::45/64      | 192.168.1.1         |
| DevPC10      | VLAN 2   | DHCP             | 2001:DB8:2::1/64       | 192.168.2.1         |
| DevPC11      | VLAN 2   | DHCP             | 2001:DB8:2::2/64       | 192.168.2.1         |
| DevPC11      | VLAN 2   | DHCP             | 2001:DB8:2::3/64       | 192.168.2.1         |
| OfficePC4    | VLAN 3   | DHCP             | 2001:DB8:3::1/64       | 192.168.3.1         |
| OfficePC5    | VLAN 3   | DHCP             | 2001:DB8:3::2/64       | 192.168.3.1         |
| OfficePC6    | VLAN 3   | DHCP             | 2001:DB8:3::3/64       | 192.168.3.1         |
| Printer0     | VLAN 3   | 192.168.3.2      | 2001:DB8:3::/64        | 192.168.3.1         |
| WorkPC7      | VLAN 4   | 192.168.4.3      | 2001:DB8:4::1/64       | 192.168.4.1         |
| WorkPC8      | VLAN 4   | 192.168.4.4      | 2001:DB8:4::2/64       | 192.168.4.1         |
| WorkPC9      | VLAN 4   | 192.168.4.5      | 2001:DB8:4::3/64       | 192.168.4.1         |

> **Note:** IPv6 addresses were manually assigned across all VLANs.  
> No IPv6 default gateways were configured due to lack of unicast-routing support.  
> The company is currently in the process of upgrading to full IPv6 capability.

---

## 🔒 Switch Security Configuration

Each switch was configured with:

- **User mode password**
- **Privileged EXEC mode password**
- **VTY password**
- **Password encryption** enabled
- **MOTD banner:** “No unauthorized access is allowed”
- **Unused interfaces shut down
- **Configuration saved** to NVRAM

---

### 🌐 Protocols Used

| Protocol | Purpose |
|---------|---------|
| **ARP (Address Resolution Protocol)** | Resolves IPv4 addresses to MAC addresses before communication begins. |
| **ICMP (Internet Control Message Protocol)** | Used for connectivity testing through ping commands. |
| **IPv6 NDP (Neighbor Discovery Protocol)** | Handles IPv6 address resolution and neighbor verification. |

---

## 🧩 Topology Design

- **4 VLANs** (Servers, Dev, Office, Workstations)
- **Multiple managed switches**
- **DHCP Server** servicing VLAN 2 and VLAN 3
- **Manual IP assignment** for VLAN 1 and VLAN 4
- **Copper Straight-Through cables** for connecting PCs to switches
- **Copper Crossover cables** for interconnecting switches
- **Trunk links** between switches for VLAN propagation

---

## 📷 Topology Diagram

<p align="center">
  <img src="screenshots/hybrid_topology.png" alt="Hybrid Topology" width="700">
</p>

---

### 🧠 Simulation Process

1. **Setup**  
   - VLANs were created and assigned to respective switch ports.  
   - DHCP server configured to serve VLAN 2 and VLAN 3.  
   - IPv4 and IPv6 addresses assigned manually where required.  
   - Trunk ports enabled between switches to carry multiple VLANs.

2. **Testing with Simulation Mode**  
   - ARP and NDP verified MAC resolution across VLANs.  
   - ICMP and ICMPv6 used to test connectivity between devices.  
   - DHCP Discover → Offer → Request → ACK observed for VLAN 2 and 3.

3. **Connectivity Results**  
   - Devices within each VLAN communicated successfully.  
   - Cross-VLAN routing confirmed via default gateways.  
   - IPv6 communication verified within VLANs.

---

### 🧪 Connectivity Test Results

| Source     | Destination | Protocol      | Result         |
|------------|-------------|---------------|----------------|
| DevPC10    | DevPC11     | ICMP (Ping)   | ✅ Successful  |
| OfficePC4  | Printer0    | ICMP (Ping)   | ✅ Successful  |
| WorkPC7    | DNS         | ICMP (Ping)   | ✅ Successful  |
| DevPC10    | OfficePC4   | ICMPv6 (Ping) | ✅ Successful  |

---

### 🔒 Security and Limitations

| Aspect       | Description |
|--------------|-------------|
| **Security** | VLANs isolate traffic between departments; switch security hardening prevents unauthorized access. |
| **Limitation** | IPv6 routing not implemented - limits full dual-stack functionality. |
| **Reliability** | High - VLAN segmentation and switch redundancy improve fault tolerance. |
| **Scalability** | Excellent - easy to add new VLANs or devices without disrupting existing structure. |

---

## 💭 Reflection

This hybrid topology demonstrates **real-world enterprise segmentation** using VLANs and DHCP.  
It balances **manual control** and **automated IP assignment**, while preparing for **future IPv6 integration**.  
The design supports **departmental isolation**, **scalability** and **security**, making it ideal for growing organizations.

---

### 📁 Files Included

| File | Description |
|------|-------------|
| `hybrid_topology.pkt` | Cisco Packet Tracer simulation file |
| `screenshots/hybrid_topology.png` | Screenshot of the topology |

---

# 📡 Basic Wireless Network Topology

## 📘 Overview
This **Basic Wireless Network** was simulated in **Cisco Packet Tracer** to demonstrate how traditional computing devices and IoT components can coexist on a unified wireless infrastructure.  
All devices connect wirelessly to a central **Access Point**, which is linked to a **DHCP Server** for dynamic IP assignment.  
The topology reflects a typical smart office or home setup with centralized control and seamless device integration.

---

## ⚙️ Network Configuration

| **Device**     | **Connection Type** | **IPv4 Address** | **Default Gateway** |
|----------------|---------------------|------------------|---------------------|
| Server0        | Wireless             | DHCP             | 192.168.1.1         |
| PC0            | Wireless             | DHCP             | 192.168.1.1         |
| Laptop0        | Wireless             | DHCP             | 192.168.1.1         |
| Laptop1        | Wireless             | DHCP             | 192.168.1.1         |
| Laptop2        | Wireless             | DHCP             | 192.168.1.1         |
| Smartphone0    | Wireless             | DHCP             | 192.168.1.1         |
| Humidifier     | Wireless (IoT)       | DHCP             | 192.168.1.1         |
| Light          | Wireless (IoT)       | DHCP             | 192.168.1.1         |
| Fan            | Wireless (IoT)       | DHCP             | 192.168.1.1         |

> **Note:** All IPv4 addresses were assigned dynamically via DHCP from the server at `192.168.1.1`.  
> IPv6 addresses were manually assigned, but no IPv6 default gateway was configured due to lack of unicast-routing support.  
> The organization is currently in the process of upgrading to full IPv6 routing capability.

---

## 🔒 Access Point Security Configuration

- **SSID** configured with WPA2-PSK encryption
- **Passphrase** set for secure wireless access

---

### 🌐 Protocols Used

| Protocol | Purpose |
|---------|---------|
| **DHCP (Dynamic Host Configuration Protocol)** | Automatically assigns IPv4 addresses to all devices. |
| **ARP (Address Resolution Protocol)** | Resolves IPv4 addresses to MAC addresses before communication begins. |
| **ICMP (Internet Control Message Protocol)** | Used for connectivity testing through ping commands. |

---

## 🧩 Topology Design

- **1 Access Point**
- **1 DHCP Server**
- **1 Desktop PC**
- **3 Laptops**
- **1 Smartphone**
- **3 IoT Devices** (Fan, Light, Humidifier)
- **All devices connected wirelessly**
- **DHCP Server connected to Access Point**

---

## 📷 Topology Diagram

<p align="center">
  <img src="screenshots/basic_wireless_network.png" alt="Basic Wireless Network" width="700">
</p>

---

### 🧠 Simulation Process

1. **Setup**  
   - Access Point configured with WPA2-PSK and SSID.  
   - DHCP Server set to assign IPs in the `192.168.1.0/24` range.  
   - All devices configured to connect wirelessly using correct SSID and passphrase.  
   - IPv6 addresses manually assigned.

2. **Testing with Simulation Mode**  
   - DHCP packets (Discover → Offer → Request → ACK) observed for all devices.  
   - ARP verified MAC resolution.  
   - ICMP used to test connectivity between devices.

3. **Connectivity Results**  
   - All devices successfully received IP addresses via DHCP.  
   - Ping tests confirmed IPv4 communication across the network.

---

### 🧪 Connectivity Test Results

| Source       | Destination | Protocol      | Result         |
|--------------|-------------|---------------|----------------|
| Laptop0      | Server0     | ICMP (Ping)   | ✅ Successful  |
| Smartphone0  | PC0         | ICMP (Ping)   | ✅ Successful  |
| Fan          | Light       | ICMP (Ping) | ✅ Successful  |
| Humidifier   | Laptop2     | ICMP (Ping)   | ✅ Successful  |

---

### 🔒 Security and Limitations

| Aspect       | Description |
|--------------|-------------|
| **Security** | WPA2-PSK encryption secures wireless access; switch security prevents unauthorized configuration. |
| **Limitation** | No IPv6 routing - limits full dual-stack functionality. |
| **Reliability** | Moderate - wireless networks are prone to interference and signal degradation. |
| **Scalability** | Good = easy to add more wireless devices, but performance may degrade with high traffic. |

---

## 💭 Reflection

This wireless topology demonstrates how a small office or smart home can integrate traditional and IoT devices under a single access point.  
Using DHCP simplifies IP management, while manual IPv6 configuration prepares the network for future upgrades.  
Security and scalability are balanced for basic deployment scenarios.

---

### 📁 Files Included

| File | Description |
|------|-------------|
| `basic_wireless_network.pkt` | Cisco Packet Tracer simulation file |
| `screenshots/basic_wireless_networky.png` | Screenshot of the topology |
