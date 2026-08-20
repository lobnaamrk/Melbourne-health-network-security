
# Melbourne Health Services — Network Security Infrastructure

## Project Overview

This project focuses on designing and implementing a **secure, scalable, and redundant enterprise network** for Melbourne Health Services using **Cisco Packet Tracer**.

The organization consists of two hospital locations:

* **Headquarters (HQ)**
* **Branch Hospital**

The two sites are connected through a **WAN connection**, with the HQ and Branch routers connected using a serial link. Each site has its own departments, VLANs, wireless networks, and multilayer switching infrastructure.

The network is designed following a **hierarchical network model** and focuses on the **CIA Triad**:

* **Confidentiality**
* **Integrity**
* **Availability**

---

##  Network Architecture

### Headquarters (HQ)

The HQ contains the following departments:

* Medical Lead Operation & Consultancy Services (MLOCS)
* Medical Emergency and Reporting (MER)
* Medical Records Management (MRM)
* Information Technology (IT)
* Customer Service (CS)
* Guest/Waiting Area (GWA)

Each department is placed in a **separate VLAN and subnet**.

### Branch Hospital

The Branch contains:

* Nurses & Surgery Operations (NSO)
* Hospital Labs (HL)
* Human Resources (HR)
* Marketing (MK)
* Finance (FIN)
* Guest/Waiting Area (GWA)

Each department is also isolated using a **dedicated VLAN and subnet**.

---

##  Network Design

The network follows a **Hierarchical Network Design Model**:

```text
                    INTERNET
                   /        \
                ISP 1      ISP 2
                  |          |
              HQ Router   Branch Router
                  |          |
                  |--- WAN ---|
                  |          |
              Multilayer  Multilayer
               Switches    Switches
                  |          |
             Access SWs  Access SWs
                  |          |
              End Devices / Wireless
```

The network consists of:

* 1 Core Router per site
* 2 Multilayer Switches per site
* Multiple Access Switches
* Cisco Access Points
* Dedicated Server-Side Network at HQ
* DHCP Server
* DNS Server
* Web Server
* Email Server
* Two ISP connections per site

---

##  IP Addressing & Subnetting

The base network provided for the internal network is:

```text
192.168.100.0
```

Subnetting is performed according to the number of users in each department.

### User Requirements

| Location | Users per Department |
| -------- | -------------------- |
| HQ       | ~60 users            |
| Branch   | ~30 users            |

Therefore:

* HQ departments use suitable `/26` subnets.
* Branch departments use suitable `/27` subnets.

Each VLAN receives its own dedicated subnet.

---

##  VLAN Segmentation

Every department is assigned a separate VLAN to improve:

* Security
* Network management
* Broadcast control
* Department isolation

Example:

```text
VLAN 10 → MLOCS
VLAN 20 → MER
VLAN 30 → MRM
VLAN 40 → IT
VLAN 50 → CS
```

Branch departments follow the same segmentation principle.

---

##  Inter-VLAN Routing

The **Multilayer Switches** perform both switching and routing.

**SVIs (Switch Virtual Interfaces)** are configured for each VLAN.

This allows devices from different VLANs to communicate when permitted by the network security policy.

```text
VLAN 10 ──┐
VLAN 20 ──┤
VLAN 30 ──┼── Multilayer Switch
VLAN 40 ──┤
VLAN 50 ──┘
```

---

##  Wireless Network

Each department is provided with a **wireless network using Cisco Access Points**.

This allows users to connect to their respective departmental network wirelessly while maintaining VLAN segmentation.

---

## 🖥️ Server-Side Network

A dedicated server site is located at the HQ.

The server network contains:

* **DHCP Server**
* **DNS Server**
* **Web Server**
* **Email Server**

Server devices use **static IP addresses**, while end-user devices obtain their addresses dynamically through DHCP.

---

##  Routing

### OSPF

**OSPF (Open Shortest Path First)** is configured as the dynamic routing protocol.

It is used to advertise routes between:

* Routers
* Multilayer Switches
* HQ Network
* Branch Network

This allows the network devices to dynamically learn available routes.

### Default Static Routing

Default static routes are also configured using **next-hop IP addresses** to forward traffic when no specific route exists.

---

##  Network Security

Several security mechanisms are implemented to protect the network.

### Access Control Lists (ACLs)

ACLs are used to control which departments and networks are allowed to communicate.

For example:

```text
Internal Department → Authorized Server     ALLOW
Unauthorized Network → Server               DENY
Guest Network → Internal Network            DENY
```

Extended ACLs are used where more specific traffic filtering is required.

---

##  Site-to-Site IPsec VPN

A **Site-to-Site IPsec VPN** is configured between HQ and the Branch.

The VPN creates an encrypted tunnel across the network:

```text
HQ Network
     |
HQ Router
     |
[ Encrypted IPsec Tunnel ]
     |
Branch Router
     |
Branch Network
```

This protects communication between the two hospital locations and helps maintain:

* Confidentiality
* Integrity
* Secure communication

---

##  NAT & PAT

**Port Address Translation (PAT)** is implemented on the routers to allow multiple internal devices using private IP addresses to access the Internet through the router's public IPv4 address.

The provided public networks are:

```text
195.136.17.0/30
195.136.17.4/30
195.136.17.8/30
195.136.17.12/30
```

PAT uses the appropriate outbound router interface to translate internal private addresses to a public address.

---

##  SSH Remote Access

**SSH (Secure Shell)** is configured on:

* HQ Router
* Branch Router
* Multilayer Switches

SSH provides secure encrypted remote management instead of insecure remote-access protocols.

---

##  Port Security

Port Security is implemented on the **Server-Side Access Switch**.

The configuration allows:

* Only **one device per switch port**
* MAC address learning using **Sticky MAC**
* Violation mode set to **Shutdown**

Example:

```text
Server
   |
Fa0/1
   |
Switch

Allowed MAC → Sticky MAC

Unknown MAC
     ↓
Violation
     ↓
Port Shutdown
```

---

##  Basic Device Configuration

Network devices are configured with basic security and management settings, including:

* Hostnames
* Console passwords
* Enable passwords
* Login banners
* Disabled IP domain lookup

These configurations provide a basic security baseline for network devices.

---

##  Redundancy & Availability

The network is designed with redundancy to improve availability.

Each site has connections to **two ISPs**, providing an alternative path in case one ISP becomes unavailable.

This supports the **Availability** component of the CIA Triad.

---

##  CIA Triad

The network design follows the three principles of information security:

### Confidentiality

Protected using:

* VLAN segmentation
* ACLs
* IPsec VPN
* SSH

### Integrity

Supported using:

* IPsec encryption/authentication
* Controlled network access
* Secure management protocols

### Availability

Supported using:

* Two ISP connections
* Hierarchical network design
* Redundant network paths
* Dynamic routing with OSPF

---

##  Testing & Verification

After implementation, the network is tested to verify:

* VLAN connectivity
* Inter-VLAN communication
* DHCP address assignment
* DNS resolution
* OSPF neighbor relationships
* Routing table entries
* Internet connectivity
* NAT/PAT functionality
* ACL behavior
* SSH connectivity
* IPsec VPN communication
* Port Security violations
* Wireless connectivity

Useful verification commands include:

```bash
show ip interface brief
show vlan brief
show ip route
show ip ospf neighbor
show access-lists
show ip nat translations
show port-security
show mac address-table
```

Connectivity is tested using:

```bash
ping
traceroute
```

---

## Technologies & Concepts Implemented

1. Cisco Packet Tracer
2. Hierarchical Network Design
3. VLANs
4. Subnetting & IP Addressing
5. Inter-VLAN Routing
6. Switch Virtual Interfaces (SVIs)
7. DHCP
8. DNS
9. SSH
10. OSPF
11. Static Default Routing
12. NAT Overload / PAT
13. Standard ACLs
14. Extended ACLs
15. Site-to-Site IPsec VPN
16. Port Security
17. Sticky MAC Addressing
18. Wireless LAN
19. Cisco Access Points
20. ISP Router Configuration
21. Network Testing & Troubleshooting

---

##  Project Objective

The main objective of this project is to design and implement a **secure, reliable, and scalable hospital network infrastructure** that enables communication between departments and hospital locations while protecting sensitive information.

The final network provides:

* Department-level network segmentation
* Secure communication between HQ and Branch
* Controlled access between networks
* Dynamic IP addressing
* Secure remote management
* Internet connectivity
* Redundant ISP connections
* Encrypted site-to-site communication

All of these components are implemented and tested using **Cisco Packet Tracer**.
