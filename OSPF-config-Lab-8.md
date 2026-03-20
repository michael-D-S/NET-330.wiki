# Tech Journal — Configuring OSPF

## What is OSPF?

OSPF (Open Shortest Path First) is a link-state routing protocol used to dynamically share routing information between routers. Unlike static routing, OSPF routers automatically discover neighbors, share network topology information through Link State Advertisements (LSAs), and independently calculate the best path to every destination using Dijkstra's shortest path algorithm. This makes it far more scalable than static routes for any network with more than a handful of routers.

---

## Key Concepts Before You Start

- **Link-State Protocol** — Every router builds a complete map of the network and runs SPF independently to determine best paths
- **Areas** — OSPF uses areas to segment the network. All routers must belong to at least one area. Area 0 (the backbone) is always required; all other areas connect to it
- **Neighbor Adjacency** — OSPF routers form neighbor relationships by exchanging Hello packets on shared links. A neighbor must reach **FULL** state before routes are exchanged
- **Wildcard Masks** — Used in `network` statements. The wildcard is the bitwise inverse of the subnet mask (e.g. /24 = 0.0.0.255, /30 = 0.0.0.3, /29 = 0.0.0.7)
- **Process Number** — The OSPF process number is locally significant only. It does not need to match between routers

---

## Step 1 — Verify Interface Status

Before configuring anything, confirm which interfaces are available and their current state:
```cisco
show ip interface brief
```

On Cisco 2911 routers, interfaces are **administratively down by default**. You must manually bring them up. Look for the correct interface names (e.g. GigabitEthernet0/0, Serial0/0/0) so you assign IPs to the right ports.

---

## Step 2 — Assign IP Addresses to Interfaces

For each interface that will participate in OSPF, assign an IP and bring it up:
```cisco
interface GigabitEthernet0/0
 ip address <ip_address> <subnet_mask>
 no shutdown
```

**Tips:**
- Always run `no shutdown` — forgetting it is the most common reason a link stays down
- For point-to-point /30 links between routers, one router gets the first usable address and the other gets the second (only remaining) usable address
- LAN-facing interfaces get the gateway IP for that subnet (typically the first usable address)

---

## Step 3 — Set a Hostname

Give each router a meaningful hostname so it is identifiable in logs and screenshots:
```cisco
hostname <name>-RouterName
```

---

## Step 4 — Configure End Hosts

Any PCs or servers on a LAN subnet need a static IP (or DHCP) within their subnet, and their default gateway set to the router's LAN interface IP. Without a correct default gateway, hosts cannot send traffic off their local subnet regardless of how well OSPF is working on the routers.

---

## Step 5 — Enable OSPF

Create the OSPF process on each router:
```cisco
router ospf <process_number>
```

Then advertise each directly connected network:
```cisco
network <network_address> <wildcard_mask> area 0
```

You need one `network` statement for **every directly connected subnet** on that router. A router with three active interfaces needs three network statements.

### Wildcard Mask Reference

| Subnet Mask | CIDR | Wildcard Mask |
|---|---|---|
| 255.255.255.0 | /24 | 0.0.0.255 |
| 255.255.255.128 | /25 | 0.0.0.127 |
| 255.255.255.192 | /26 | 0.0.0.63 |
| 255.255.255.252 | /30 | 0.0.0.3 |
| 255.255.255.248 | /29 | 0.0.0.7 |

### What the `network` Statement Does
- Activates OSPF on any interface whose IP falls within the specified range
- Tells OSPF to advertise that subnet to neighbors

---

## Step 6 — Verify

### Check Neighbor Adjacencies
```cisco
show ip ospf neighbor
```
All expected neighbors should appear in **FULL** state. Common reasons a neighbor won't form:
- IP mismatch on one end of the link
- Missing `no shutdown` on an interface
- Mismatched OSPF area numbers
- Mismatched authentication (if configured)

### Check the Routing Table
```cisco
show ip route
```
Look for **O** entries — these are routes learned via OSPF. Every router should have O entries for all networks it is not directly connected to. If a network is missing, check that the router connected to it has the correct `network` statement.

### Check OSPF Interface Details
```cisco
show ip ospf interface
```
Confirms OSPF is active on the correct interfaces and shows the area, cost, and neighbor count per interface.

### Test End-to-End Connectivity
```
ping <destination_ip>
```
A successful ping across the network confirms full end-to-end routing. If the ping fails, work through the chain — verify the routing table on each hop between source and destination.

---

## Troubleshooting Reference

| Symptom | Likely Cause | Fix |
|---|---|---|
| Interface is down/down | `no shutdown` not run | `no shutdown` on the interface |
| Interface is up/down | Physical link issue or other end is down | Check the other router's interface |
| Neighbor stuck in INIT | One-way Hello packets | Check IP addressing on both ends of the link |
| Neighbor not forming at all | IP mismatch or wrong interface configured | Verify IPs with `show ip interface brief` |
| Route missing from table | Missing `network` statement | Add the correct `network` statement on the connected router |
| Ping fails despite correct routes | Default gateway missing on end host | Set the correct gateway on the PC |