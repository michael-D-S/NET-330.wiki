# BGP Configuration — Tech Journal

## What is BGP?

BGP (Border Gateway Protocol) is an exterior gateway protocol used to exchange routing 
information between autonomous systems (AS). An autonomous system is simply a network 
or group of networks under a single administrative control, identified by a unique AS number.

Unlike OSPF, which shares link-state topology data within a single organization, BGP shares 
reachability information between organizations. It does not auto-discover neighbors — every 
peer relationship must be manually defined. BGP uses TCP port 179 to establish sessions.

---

## Key Terms

| Term | Definition |
|---|---|
| AS (Autonomous System) | A network under one administrative domain, identified by an AS number |
| eBGP | BGP between routers in **different** autonomous systems |
| iBGP | BGP between routers in the **same** autonomous system |
| Peer / Neighbor | A router you have manually defined a BGP session with |
| Prefix | A network address being advertised (e.g. 10.10.1.0/24) |
| Redistribute | Importing routes from another protocol (like OSPF) into BGP |

---

## Example Network

This journal uses the following example network for all configurations.
```
AS 100 (Your Company)          AS 200 (ISP)              AS 300 (Partner)
                                                          
  10.10.1.0/24 ─── Router-A ─── Router-B ─── Router-C ─── 10.20.1.0/24
                  192.168.1.2   192.168.1.1   192.168.2.1
                                192.168.2.2   
```

| Device | AS | Interface IPs |
|---|---|---|
| Router-A | 100 | Fa0/0: 192.168.1.2/30, Fa0/1: 10.10.1.1/24 |
| Router-B | 200 | Fa0/0: 192.168.1.1/30, Fa0/1: 192.168.2.2/30 |
| Router-C | 300 | Fa0/0: 192.168.2.1/30, Fa0/1: 10.20.1.1/24 |

---

## Step-by-Step Configuration

### Step 1 — Configure Interfaces

Before BGP can form any neighbor relationships, all interfaces between peers must be up 
and reachable. Configure and verify each link before touching BGP.

**Router-A:**
```
enable
conf t

interface FastEthernet0/0
 ip address 192.168.1.2 255.255.255.252
 no shutdown

interface FastEthernet0/1
 ip address 10.10.1.1 255.255.255.0
 no shutdown
```

**Router-B:**
```
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.252
 no shutdown

interface FastEthernet0/1
 ip address 192.168.2.2 255.255.255.252
 no shutdown
```

**Router-C:**
```
interface FastEthernet0/0
 ip address 192.168.2.1 255.255.255.252
 no shutdown

interface FastEthernet0/1
 ip address 10.20.1.1 255.255.255.0
 no shutdown
```

Verify each link with `ping` before moving on. A BGP session cannot form if the 
peer IP is unreachable.

---

### Step 2 — Define the BGP Instance

Every router running BGP needs an instance tied to its AS number. This is the first 
command in every BGP configuration.
```
router bgp [AS-number]
```

**Router-A (AS 100):**
```
router bgp 100
```

**Router-B (AS 200):**
```
router bgp 200
```

**Router-C (AS 300):**
```
router bgp 300
```

---

### Step 3 — Define Neighbors (Peers)

BGP does not discover neighbors automatically. You must manually tell each router 
who its peer is and what AS that peer belongs to. If either side has the wrong 
remote-as value, the session will not establish.
```
neighbor [peer-IP] remote-as [peer-AS-number]
```

**Router-A** peers with Router-B, which is in AS 200:
```
router bgp 100
 neighbor 192.168.1.1 remote-as 200
```

**Router-B** peers with both Router-A (AS 100) and Router-C (AS 300):
```
router bgp 200
 neighbor 192.168.1.2 remote-as 100
 neighbor 192.168.2.1 remote-as 300
```

**Router-C** peers with Router-B, which is in AS 200:
```
router bgp 300
 neighbor 192.168.2.2 remote-as 200
```

---

### Step 4 — Advertise Networks

There are two ways to advertise networks into BGP:

**Option A — `network` statement (specific prefixes)**

The prefix you advertise must already exist in the local routing table exactly as 
written. If it does not exist in the table, BGP will silently ignore it.
```
network [network-address] mask [subnet-mask]
```

Router-A advertising its local LAN:
```
router bgp 100
 neighbor 192.168.1.1 remote-as 200
 network 10.10.1.0 mask 255.255.255.0
```

Router-C advertising its local LAN:
```
router bgp 300
 neighbor 192.168.2.2 remote-as 200
 network 10.20.1.0 mask 255.255.255.0
```

**Option B — `redistribute` (import from another protocol)**

If the router is also running OSPF internally, you can pull all OSPF routes into 
BGP automatically instead of listing every network manually. This is useful when 
you have many internal networks to advertise.
```
router bgp 100
 neighbor 192.168.1.1 remote-as 200
 redistribute ospf 1
```

---

### Step 5 — Default Route and OSPF Integration (Edge Routers Only)

If your BGP router is also the edge of an OSPF domain (like a corporate router 
connecting to an ISP), internal routers need to know where to send traffic destined 
for external networks. Two additional commands handle this.

**Set a static default route pointing to the ISP:**
```
ip route 0.0.0.0 0.0.0.0 192.168.1.1
```

**Propagate that default route to all internal OSPF routers:**
```
router ospf 1
 default-information originate
```

Without `default-information originate`, routers inside your OSPF domain will have 
no way to reach external destinations — they will have no default route in their 
routing table.

---

### Full Configurations — Example Network

**Router-A (AS 100, edge router with OSPF internally):**
```
enable
conf t

interface FastEthernet0/0
 ip address 192.168.1.2 255.255.255.252
 no shutdown

interface FastEthernet0/1
 ip address 10.10.1.1 255.255.255.0
 no shutdown

ip route 0.0.0.0 0.0.0.0 192.168.1.1

router ospf 1
 network 10.10.1.0 0.0.0.255 area 0
 default-information originate

router bgp 100
 neighbor 192.168.1.1 remote-as 200
 redistribute ospf 1

end
copy run start
```

**Router-B (AS 200, ISP — transit router):**
```
enable
conf t

interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.252
 no shutdown

interface FastEthernet0/1
 ip address 192.168.2.2 255.255.255.252
 no shutdown

router bgp 200
 neighbor 192.168.1.2 remote-as 100
 neighbor 192.168.2.1 remote-as 300
 network 192.168.1.0 mask 255.255.255.252
 network 192.168.2.0 mask 255.255.255.252

end
copy run start
```

**Router-C (AS 300, partner network):**
```
enable
conf t

interface FastEthernet0/0
 ip address 192.168.2.1 255.255.255.252
 no shutdown

interface FastEthernet0/1
 ip address 10.20.1.1 255.255.255.0
 no shutdown

router bgp 300
 neighbor 192.168.2.2 remote-as 200
 network 10.20.1.0 mask 255.255.255.0

end
copy run start
```

---

## Verification Commands

Run these after configuration to confirm everything is working.

**Check BGP neighbor status:**
```
show ip bgp summary
```
The `State/PfxRcd` column tells you the session state. A number means established 
and routes are being received. Any text value (Idle, Active, Connect) means the 
session is not up.

| State | Meaning |
|---|---|
| Idle | Not attempting — interface down or neighbor IP wrong |
| Active | Attempting TCP but failing — check remote-as or routing to peer |
| Established (shows a number) | Session is up and routes are exchanging |

**Check what BGP has learned:**
```
show ip bgp
```

**Check the full routing table:**
```
show ip route
```
BGP routes appear with a `B` prefix. Your default route appears as `S*`.

---

## Common Mistakes

**Wrong remote-as value** — Both sides must agree. If Router-A says `neighbor x remote-as 200` 
but Router-B is actually in AS 300, the session will stay in Active state.

**Network not in routing table** — A `network` statement in BGP only works if that exact 
prefix already exists in the local routing table. If it is not there, BGP silently skips it. 
Use `show ip route` to confirm the prefix exists before troubleshooting BGP.

**Forgot `default-information originate`** — Internal routers will have no default route 
and cannot reach external networks even if the edge router can.

**Forgot `redistribute ospf 1`** — If using redistribution instead of network statements, 
external peers will not receive any of your internal routes without this command.

**Serial DCE side missing clock rate** — Serial links in Packet Tracer require `clock rate` 
on the DCE end. Hover the cable in PT to identify which side is DCE.