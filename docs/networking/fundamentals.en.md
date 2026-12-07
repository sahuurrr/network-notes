# Networking Fundamentals

Explore the principles of computer networking, communication models, network devices, and the technologies that connect digital systems.

**Domain:** Networking  
**Level:** Beginner  
**Focus:** Networking concepts, network devices, and the OSI model

---

## 1. What Is Computer Networking?

Computer networking connects two or more devices so they can exchange information and share resources.

Communication takes place through wired or wireless media, following established protocols that define how data is transmitted and received.

Common network resources include:

- Files and documents
- Printers and shared equipment
- Internet access
- Applications and network services

### Why Is Networking Important?

Networks form the foundation of modern digital communication. They enable collaboration, resource sharing, remote access, and interaction between systems across different locations.

## 2. The OSI Model

The **Open Systems Interconnection (OSI) Model** is a conceptual framework that divides network communication into seven layers.

Each layer represents a different set of responsibilities, from transmitting electrical or radio signals to supporting services used by applications.

| Layer | Name | Main Function |
|---|---|---|
| 7 | Application | Provides network services to applications |
| 6 | Presentation | Handles data representation, formatting, and encryption |
| 5 | Session | Manages communication sessions |
| 4 | Transport | Supports end-to-end data delivery |
| 3 | Network | Handles logical addressing and packet routing |
| 2 | Data Link | Handles framing and local network delivery |
| 1 | Physical | Transmits bits through physical media |

### Understanding the Layers

- **Layer 7 – Application:** Provides network services used by applications, including HTTP, DNS, and SMTP.
- **Layer 6 – Presentation:** Handles data representation, encoding, compression, and encryption.
- **Layer 5 – Session:** Establishes, coordinates, and terminates communication sessions.
- **Layer 4 – Transport:** Supports end-to-end communication through protocols such as TCP and UDP.
- **Layer 3 – Network:** Uses logical addresses, such as IP addresses, to forward packets between networks.
- **Layer 2 – Data Link:** Organizes data into frames and handles local delivery using MAC addresses.
- **Layer 1 – Physical:** Carries bits through copper cables, fiber optics, and radio signals.

### Why Does the OSI Model Matter?

The OSI model provides a structured way to understand communication and troubleshoot network problems.

Examples include:

- Physical connectivity and cable faults — Layer 1.
- VLAN and MAC address issues — Layer 2.
- IP addressing and routing problems — Layer 3.
- TCP and UDP communication issues — Layer 4.

The model serves as a reference rather than a strict representation of every real-world protocol or device. Some technologies operate across multiple layers.

## 3. Network Devices

Network devices are physical or virtual components that support communication across a network. Their roles include connecting endpoints, forwarding traffic, enforcing security policies, and delivering services.

### 3.1 Common Network Devices

| Device | Primary Function |
|---|---|
| Network Interface Card (NIC) | Connects a host to a network |
| Hub | Repeats incoming signals to other ports |
| Switch | Forwards Ethernet frames within a LAN |
| Router | Forwards IP packets between networks |
| Wireless Access Point (AP) | Bridges Wi-Fi clients into a network |
| Firewall | Enforces network security policies |
| Modem | Converts signals for certain access technologies |
| Optical Network Terminal (ONT) | Terminates a fiber-optic access connection |
| Server | Hosts network services and shared resources |

### 3.2 How Network Devices Work

**Network Interface Card (NIC)**

A NIC provides the interface between a host and its network. It may support Ethernet or Wi-Fi and can be integrated into the device or installed separately.

**Hub**

A hub is a Layer 1 device that repeats incoming signals to its other ports. It does not learn MAC addresses or make forwarding decisions.

**Switch**

A switch primarily operates at Layer 2. It learns source MAC addresses and uses a MAC address table to forward Ethernet frames through the appropriate ports.

Managed switches may also support VLANs, port security, and Spanning Tree Protocol.

![Network switch architecture](https://commons.wikimedia.org/wiki/Special:FilePath/Network-Switch-Architecture-Diagram.jpeg)

*Figure 1. Network switch architecture.*

<small>Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Network-Switch-Architecture-Diagram.jpeg) · Destination8infinity · CC BY-SA 4.0.</small>

**Router**

A router primarily operates at Layer 3. It forwards IP packets between networks using information in its routing table.

Routers commonly connect local networks to external networks, including the Internet.

**Wireless Access Point (AP)**

An access point connects Wi-Fi clients to a network. In a typical infrastructure setup, it bridges wireless devices into the wired LAN.

**Firewall**

A firewall monitors and controls traffic according to security policies. Its inspection capabilities depend on the technology and configuration in use.

**Modem and Optical Network Terminal (ONT)**

A modem converts signals for certain access technologies, including cable and DSL.

An ONT terminates the optical connection in a fiber-to-the-premises network. It is not necessarily the same device as a router.

**Server**

A server delivers services to other systems, such as DNS, DHCP, file sharing, web hosting, and authentication.

The term describes a computing role rather than a particular hardware design.

### 3.3 Switch vs. Router

Although both devices handle network traffic, their forwarding decisions rely on different addressing information.

| Comparison | Switch | Router |
|---|---|---|
| Primary OSI Layer | Layer 2 | Layer 3 |
| Main Address | MAC address | IP address |
| Data Unit | Ethernet frame | IP packet |
| Main Role | Connects devices within a LAN | Connects different networks |
| Forwarding Information | MAC address table | Routing table |

These are typical functions. Layer 3 switches can also route IP traffic, while integrated network appliances may combine several roles.

### 3.4 How Network Devices Connect

A small office network may include:

- An ONT or modem for the ISP connection.
- A router for communication with external networks.
- A firewall for traffic protection.
- A switch for wired connections.
- Access points for Wi-Fi coverage.
- Servers for internal services.

The following illustration shows one example of a physical LAN arrangement.

![Physical topology of a small LAN](https://commons.wikimedia.org/wiki/Special:FilePath/LAN-physicalTopology.png)

*Figure 2. Physical topology of a typical LAN.*

<small>Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:LAN-physicalTopology.png) · Mattias.Campe · CC BY-SA 3.0 / GFDL 1.2 or later.</small>

Actual designs vary according to network requirements. Some functions may also be integrated into a single device.

### 3.5 Introduction to Network Topologies

A **network topology** describes the arrangement of devices and their connections. It can represent the physical layout of equipment or the logical paths used for communication.

Common types include:

- **Bus:** Devices share a common communication backbone.
- **Star:** Devices connect through a central point, usually a switch.
- **Ring:** Devices form a closed communication path.
- **Mesh:** Devices have multiple interconnections.
- **Tree:** Multiple network segments are arranged hierarchically.

![Common network topologies](https://commons.wikimedia.org/wiki/Special:FilePath/NetworkTopologies.svg)

*Figure 3. Common network topology structures.*

<small>Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:NetworkTopologies.svg) · Malyszkz · Public domain.</small>

### 3.6 Practical Lab — Basic LAN

**Objective:** Build a small LAN and verify communication between two computers.

**Required equipment:**

- 1 Cisco Catalyst 2960 switch
- 2 PCs
- Ethernet cables

**IP configuration:**

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | 192.168.10.20 | 255.255.255.0 |

**Procedure:**

1. Create the topology in Cisco Packet Tracer.
2. Connect both PCs to the switch.
3. Configure their IP addresses.
4. Test connectivity using `ping`.
5. Observe the switch's MAC address table.

A default gateway is unnecessary for this initial test because both computers belong to the same IP subnet.

### 3.7 Knowledge Check

Answer the following questions in your own words:

1. What distinguishes a switch from a router?
2. Why does a computer need a Network Interface Card?
3. What happens when one computer sends data to another on the same LAN?
4. How does an access point differ from a router?
5. What distinguishes physical topology from logical topology?

## 4. Practical Learning Notes

This knowledge library brings together technical explanations, configuration examples, troubleshooting references, and hands-on exercises.

The objective is to develop practical networking skills through a combination of conceptual understanding and direct experimentation.

### Related Topics

- Cisco Switching
- VLAN Configuration
- IP Addressing and Subnetting
- Routing Fundamentals
- Network Troubleshooting

---

*Part of the Network Notes Networking knowledge library.*