### How to Create DHCP Pools

**Access DHCP Server:**
1. Click Server → **Services** tab → **DHCP**
2. Toggle Service to **ON**

**Pool Configuration Fields:**
```
Pool Name: [descriptive name, e.g., "Clinic"]
Default Gateway: [VLAN gateway IP, e.g., 10.9.10.1]
DNS Server: [DNS server IP, e.g., 10.9.1.20]
Start IP Address: [first IP in pool, e.g., 10.9.10.100]
Subnet Mask: [match subnet design, e.g., 255.255.254.0]
Max Number of Users: [match requirement, e.g., 300]
```

**Critical:** Click **Add** after entering each pool!

### Working with Server Pools

**Example Pool for /23 Network (300 hosts):**
```
Pool Name: Clinic
Default Gateway: 10.9.10.1
DNS Server: 10.9.1.20
Start IP: 10.9.10.100
Subnet Mask: 255.255.254.0
Max Users: 300
```

**Example Pool for /24 Network (150 hosts):**
```
Pool Name: Counseling
Default Gateway: 10.9.40.1
DNS Server: 10.9.1.20
Start IP: 10.9.40.100
Subnet Mask: 255.255.255.0
Max Users: 150
```

**Verification:**
- Pools appear in list above form after clicking Add
- Service toggle must remain **ON**

### Assigning IP Helper Addresses

**Purpose:** Routes DHCP broadcasts across VLANs to DHCP server

**Configuration on Router/L3 Switch:**
```cisco
enable
configure terminal

interface vlan [VLAN_ID]
 ip helper-address [DHCP_SERVER_IP]
exit
```

**Example for Multiple VLANs:**
```cisco
interface vlan 10
 ip helper-address 10.9.1.10
exit

interface vlan 20
 ip helper-address 10.9.1.10
exit

interface vlan 30
 ip helper-address 10.9.1.10
exit

interface vlan 40
 ip helper-address 10.9.1.10
exit
```

**Verification:**
```cisco
show running-config | include helper
```

### Issues Encountered

**Issue 1: DHCP not working (PC gets 0.0.0.0)**
- **Cause:** Forgot to add `ip helper-address` on VLAN interfaces
- **Solution:** Configure helper address on each VLAN interface on the L3 switch/router
- **Verification:** `show running-config | include helper`

**Issue 2: Wrong subnet mask in pool**
- **Cause:** Used /24 (255.255.255.0) when needed /23 (255.255.254.0)
- **Solution:** Remove pool and re-add with correct mask
- **Remember:** /23 = 510 usable IPs, /24 = 254 usable IPs

**Issue 3: Max Users set too low**
- **Cause:** Set to 100 when needed 300
- **Solution:** Must match actual requirement or DHCP will stop at max
- **Best Practice:** Set to requirement or slightly higher

---