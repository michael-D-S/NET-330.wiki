# 📚 NET-330 Networking Study Guide

> Non-graded reference. Questions drawn from class readings, labs, assignments, and posted notes.

---

## Table of Contents
1. [Parsing IP Headers](#1-parsing-ip-headers)
2. [Subnet Masking and Valid Host Ranges](#2-subnet-masking-and-valid-host-ranges)
3. [Subnet Design & VLSM](#3-subnet-design--vlsm)
4. [VLANs](#4-vlans)
5. [Cisco IOS Basics](#5-cisco-ios-basics)
6. [DHCP](#6-dhcp)
7. [Hierarchical Internetworking Model](#7-hierarchical-internetworking-model)
8. [Network Address Translation (NAT)](#8-network-address-translation-nat)
9. [Domain Name System (DNS)](#9-domain-name-system-dns)

---

## 1. Parsing IP Headers

| Field | Description |
|---|---|
| **Version** | IP version (4 or 6) |
| **IHL** | Internet Header Length (in 32-bit words) |
| **DSCP/ToS** | Priority/QoS marking |
| **Total Length** | Size of packet (header + data), max 65,535 bytes |
| **Identification** | Used for fragment reassembly |
| **Flags** | DF = Don't Fragment, MF = More Fragments |
| **Fragment Offset** | Position of fragment in original datagram |
| **TTL** | Decremented at each hop; packet dropped at 0 |
| **Protocol** | 6 = TCP, 17 = UDP, 1 = ICMP |
| **Header Checksum** | Error-checking for the header |
| **Source IP** | 32-bit sender address |
| **Destination IP** | 32-bit recipient address |
| **Options** | Optional, variable-length field |

> Minimum IPv4 header size = **20 bytes**

---

## 2. Subnet Masking and Valid Host Ranges

### Rules
- **All 0s in host ID** = Network Address (not assignable)
- **All 1s in host ID** = Broadcast Address (not assignable)
- Usable hosts = **`2^(host bits) – 2`**
- Classless routing allows all 0s and 1s in the subnet ID → `2^n` possible subnets

### Private & Reserved Ranges

| Range | Purpose |
|---|---|
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Private (not routable on Internet) |
| `127.0.0.0/8` | Loopback |
| `169.254.0.0/16` | Link-local (auto-assigned when DHCP fails) |
| `224.0.0.0/4` | Multicast |

### Wildcard Masks
Inverse of subnet mask — switch all 1s and 0s. Used in Cisco ACLs and NAT.
- `255.255.255.0` → `0.0.0.255`
- `255.255.255.252` → `0.0.0.3`
- `255.255.240.0` → `0.0.15.255`

### Subnet Reference Table

| CIDR | Subnet Mask | Host Bits | Usable Hosts | Increment |
|---|---|---|---|---|
| /20 | 255.255.240.0 | 12 | 4094 | x.x.16.0 |
| /21 | 255.255.248.0 | 11 | 2046 | x.x.8.0 |
| /22 | 255.255.252.0 | 10 | 1022 | x.x.4.0 |
| /23 | 255.255.254.0 | 9 | 510 | x.x.2.0 |
| /24 | 255.255.255.0 | 8 | 254 | x.x.x.1 |
| /25 | 255.255.255.128 | 7 | 126 | .128 |
| /26 | 255.255.255.192 | 6 | 62 | .64 |
| /27 | 255.255.255.224 | 5 | 30 | .32 |
| /28 | 255.255.255.240 | 4 | 14 | .16 |
| /29 | 255.255.255.248 | 3 | 6 | .8 |
| /30 | 255.255.255.252 | 2 | 2 | .4 |

---

## 3. Subnet Design & VLSM

### Steps
1. Determine host bits needed per segment → select subnet mask
2. Arrange segments **largest to smallest**
3. Assign network addresses in order, no overlaps

### Increment Rules (valid network address patterns)
- `/22` → 3rd octet multiple of **4**
- `/23` → 3rd octet must be **even**
- `/24` → 3rd octet increments by **1**
- `/25` → 4th octet multiple of **128**
- `/26` → 4th octet multiple of **64**
- `/27` → 4th octet multiple of **32** (and so on...)

> Always start largest first — a multiple of 8 is also a multiple of 4 and 2.

### Finding Network/Broadcast/Host Range
- **Network Address** = all host bits = 0
- **Broadcast Address** = all host bits = 1
- **First usable** = network + 1 | **Last usable** = broadcast − 1

### Full VLSM Example (`153.129.0.0/16`)

| Segment | Hosts | CIDR | Network Address | First IP | Last IP |
|---|---|---|---|---|---|
| Lower Valley | 750 | /22 | 153.129.0.0/22 | 153.129.0.1 | 153.129.3.254 |
| West Valley | 325 | /23 | 153.129.4.0/23 | 153.129.4.1 | 153.129.5.254 |
| Castle | 100 | /25 | 153.129.6.0/25 | 153.129.6.1 | 153.129.6.126 |
| Mountain Pipes | 25 | /27 | 153.129.6.128/27 | 153.129.6.129 | 153.129.6.158 |

### Divide-in-Half Method
Increase the subnet mask by 1 to split a network into 2 equal halves. Repeat until you reach the desired number of subnets.

**Example — `192.168.1.0/24` → `/25`:**
- Lower: `192.168.1.0/25` → `192.168.1.1 – 192.168.1.126`
- Upper: `192.168.1.128/25` → `192.168.1.129 – 192.168.1.254`

---

## 4. VLANs

- A **Virtual LAN** groups devices across one or more switches into a shared broadcast domain — regardless of physical location.
- Traffic **cannot pass directly between VLANs** — requires a router or Layer 3 switch.
- VLANs are typically associated with specific IP subnets and are how VLSM is implemented on physical infrastructure.

### Port Types

| Type | Purpose | Details |
|---|---|---|
| **Access** | Connects end devices | Carries **one VLAN** only, untagged |
| **Trunk** | Connects switches | Carries **multiple VLANs**, tags packets with VLAN ID |

> VLAN IDs must be consistent across all switches.

### Cisco VLAN Commands
```
! Access Port
(config-if)# switchport mode access
(config-if)# switchport access vlan <id>

! Trunk Port
(config-if)# switchport mode trunk
(config-if)# switchport trunk allowed vlan <range>
```

---

## 5. Cisco IOS Basics

### Config Files
- **Startup-config** — saved version, loads on reboot
- **Running-config** — active version in memory
- Save with: `copy running-config startup-config` (or `copy run start`)

### Command Modes

| Mode | Prompt | How to Enter | Purpose |
|---|---|---|---|
| User EXEC | `Router>` | Start a session | Basic status/monitoring |
| Privileged EXEC | `Router#` | `enable` | Full admin access |
| Global Config | `Router(config)#` | `configure terminal` | Device-wide settings |
| Interface Config | `Router(config-if)#` | `interface <name>` | Per-interface settings |

**Tips:** `?` shows available commands | `TAB` auto-completes | `↑` recalls last command

---

## 6. DHCP

### Protocol Basics
- Automatically assigns IP configuration to clients
- **UDP Port 67** (server) / **UDP Port 68** (client)

### DORA Process
```
Client                        Server
  |---- DHCPDISCOVER -------->|  Broadcast: "Any DHCP servers?"
  |<--- DHCPOFFER ------------|  "Here's an available IP"
  |---- DHCPREQUEST --------->|  Broadcast: "I'll take that one"
  |<--- DHCPACK --------------|  "Confirmed — it's yours"
```
- `DHCPNAK` sent if server cannot fulfill the request
- Renewal attempt at **50% of lease (T1)**, rebind at **87.5% (T2)**

### Service Design Considerations

| Factor | Notes |
|---|---|
| **Redundancy** | Multiple servers / failover pairs |
| **Relay Agents** | Required when server is on a different subnet (forwards broadcasts as unicast) |
| **Lease Duration** | Short = faster reclaim; Long = less overhead |
| **Exclusions** | Block specific IPs from being assigned |
| **Reservations** | Bind specific IP to a MAC address |
| **Split Scope (80/20)** | 80% on primary, 20% on secondary server for redundancy |

### Common DHCP Options

| Option # | Name |
|---|---|
| 3 | Router (Default Gateway) |
| 6 | DNS Servers |
| 15 | Domain Name |
| 44 | WINS/NetBIOS Servers |
| 51 | Lease Time |

---

## 7. Hierarchical Internetworking Model

Multi-tier architecture for enterprise networks. Improves scalability, manageability, and fault isolation.

### The Layers

| Layer | Role | OSI | Typical Devices | Connects To |
|---|---|---|---|---|
| **Access (Edge)** | End-user connectivity; "desktop layer" | L2 | L2 Switches, APs | Distribution Switch |
| **Distribution** | "Smart layer" — routing, ACLs, QoS, inter-VLAN routing | L3 | L3 Switches, MLS | Access (down), Core (up) |
| **Core** | "Dumb and fast" backbone — high-speed forwarding only, no policy | L2 | High-speed chassis switches | Distribution, Border |
| **Border** | Connects enterprise to Internet — NAT, firewall, VPN | L3+ | Routers, Firewalls, IPS | Core (in), Internet (out) |

### Device Summary

| Device | Layer | Examples | Connects To |
|---|---|---|---|
| End-Station | Access | Laptop, Desktop, Printer | Switches, APs |
| Edge Switch | Access | 48-port Ethernet switch | Distribution Switch |
| Distribution Switch | Distribution | L2/3 MLS switch with fiber | Core Switch |
| Core Switch | Core | Chassis-based switch, lots of fiber | Other Core Switches, Border |
| Border Devices | Border | Router, Firewall, IPS | Internet |

---

## 8. Network Address Translation (NAT)

### What NAT Does
- **Remaps one IP address space to another** by modifying IP headers in transit (L3, often L4 too)
- Allows private hosts (`10.x`, `172.16.x`, `192.168.x`) to reach the Internet
- Router maintains a **translation table** to route reply packets back correctly
- Provides security — internal hosts are not directly reachable from outside

### Types of NAT

| Type | Mapping | Also Known As | Use Case |
|---|---|---|---|
| **Static NAT** | 1-to-1 permanent | Port Forwarding | Public-facing servers; doesn't scale |
| **Dynamic NAT** | Many-to-pool | — | When PAT isn't supported; pool can be exhausted |
| **PAT / NAT Overload** | Many-to-1 | IP Masquerading | Home/corporate outbound; uses port numbers to track sessions |

### IP Masquerading Detail
- Private source IP is replaced with a public IP on outbound packets
- Communication only works when **initiated from inside** the network
- Router uses **stateful translation tables** (flushed after inactivity to prevent port exhaustion)

### NAT Terminology

| Term | Meaning |
|---|---|
| **Inside Local** | Private IP of the internal host |
| **Inside Global** | Public IP representing the internal host externally |
| **Outside Local** | External host IP as seen from inside |
| **Outside Global** | Actual public IP of the external host |

### Cisco NAT Config (General Steps)
1. Tag interfaces: `(config-if)# ip nat inside` / `ip nat outside`
2. Set rules: static mappings or PAT/dynamic pool

---

## 9. Domain Name System (DNS)

### Purpose
Maps **hostnames to IP addresses** — because people remember names, not numbers, and IPs can change (load-balancing, virtualization).

### DNS Hierarchy
1. **Root Servers** — 13 named authorities (hundreds of physical servers worldwide)
2. **TLD Servers** — Handle `.com`, `.net`, `.org`, `.gov`, etc.
3. **Authoritative Servers** — Hold the actual records for a specific domain

### Resolution Methods

| Method | How It Works |
|---|---|
| **Iterative** | Server returns the address of the *next* server to ask — client does all follow-up queries |
| **Recursive** | Server does all the work on the client's behalf and returns the final answer |

> Local DNS servers typically only allow recursion for **local network clients**. An **Open Resolver** (allows outside recursion) can be abused in **DNS Amplification Attacks**.

### Resource Record Types

| Type | Maps | Purpose |
|---|---|---|
| **A** | Hostname → IPv4 address | Standard hostname lookup |
| **NS** | Domain → authoritative name server | Routes queries to the right server |
| **CNAME** | Alias → canonical name | Hostname aliases |
| **MX** | Domain → mail server | Email delivery routing |

Each record includes: **Name (FQDN)**, **Type**, **TTL** (cache duration in seconds), **Value**

### DNS TTL Tradeoff
- **Longer TTL** = fewer queries, slower propagation of changes
- **Shorter TTL** = more queries, faster propagation when records change

### nslookup
```
C:\> nslookup
> set type=ns
> .                  ← root servers
> edu.               ← .edu TLD servers
> champlain.edu.     ← champlain.edu authoritative server
```

---