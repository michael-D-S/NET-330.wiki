## Overview
This lab covered configuring Standard and Extended Access Control Lists (ACLs) on Cisco routers in Packet Tracer to control network traffic flow between zones.

---

## Commands to Configure a Standard ACL
Standard ACLs filter on source IP only (Layer 3). Used to block `192.168.11.0/24` from entering R2 on `Se0/0/0`:
```plaintext
R2(config)# ip access-list standard BLOCK_11
R2(config-std-nacl)# deny 192.168.11.0 0.0.0.255
R2(config-std-nacl)# permit any

R2(config)# interface Se0/0/0
R2(config-if)# ip access-group BLOCK_11 in
```

---

## Commands to Configure an Extended ACL
Extended ACLs filter on source, destination, protocol, and port (Layer 3 and 4).

**Goal 3 — Block `192.168.10.0/24` from reaching ISP (`200.200.200.1`):**
```plaintext
R2(config)# ip access-list extended BLOCK_10_ISP
R2(config-ext-nacl)# deny ip 192.168.10.0 0.0.0.255 host 200.200.200.1
R2(config-ext-nacl)# permit ip any any

R2(config)# interface Se0/0/0
R2(config-if)# ip access-group BLOCK_10_ISP out
```

**Bonus Task — Block ISP from File Server (192.168.20.210):**
```plaintext
Router1(config)# ip access-list extended BLOCK_ISP_FILE
Router1(config-ext-nacl)# deny ip 200.200.200.0 0.0.0.31 host 192.168.20.210
Router1(config-ext-nacl)# permit ip any any

Router1(config)# interface Se0/2/0
Router1(config-if)# ip access-group BLOCK_ISP_FILE in
```

**Bonus Task — Web Access Only to Web Server (192.168.20.201):**
```plaintext
Router1(config)# ip access-list extended WEB_ONLY
Router1(config-ext-nacl)# permit tcp any host 192.168.20.201 eq 80
Router1(config-ext-nacl)# deny ip any host 192.168.20.201
Router1(config-ext-nacl)# permit ip any any

Router1(config)# interface Fa0/0
Router1(config-if)# ip access-group WEB_ONLY out
```

---

## Verification Commands
```plaintext
show access-lists                        # Check rules and match counts
show ip interface [interface]            # Confirm ACL is applied and direction
show running-config | begin access-list  # View full ACL config
```

---

## Issues and Troubleshooting

### Issue 1 — ISP Could Still Ping File Server After ACL Was Applied
The deny rule was not blocking traffic despite the ACL being correctly applied to `Se0/2/0` inbound.

**Troubleshooting commands used:**
```plaintext
show access-lists
show ip interface Se0/2/0
```

`show access-lists` revealed the `permit ip any any` rule had 310 matches while the deny rule had 0. The deny and permit rules were in the wrong order — ACLs process top to bottom, so the permit was allowing all traffic before it ever reached the deny.

**Fix — Delete and recreate with correct rule order:**
```plaintext
Router1(config)# no ip access-list extended BLOCK_ISP_FILE
Router1(config)# ip access-list extended BLOCK_ISP_FILE
Router1(config-ext-nacl)# deny ip 200.200.200.0 0.0.0.31 host 192.168.20.210
Router1(config-ext-nacl)# permit ip any any
```

### Issue 2 — Wrong Wildcard Mask for ISP Subnet
Initially used `0.0.0.255` assuming a /24, but `show ip interface Se0/2/0` revealed the interface was a /27 (`200.200.200.1/27`), requiring wildcard mask `0.0.0.31`.

**Fix:**
```plaintext
Router1(config-ext-nacl)# no deny ip 200.200.200.0 0.0.0.255 host 192.168.20.210
Router1(config-ext-nacl)# deny ip 200.200.200.0 0.0.0.31 host 192.168.20.210
```

**Key takeaway:** Always verify the actual subnet mask on the interface with `show ip interface` before writing ACL rules — never assume the prefix length.