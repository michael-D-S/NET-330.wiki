### Network Topology Overview

**Hierarchical Design:**
- **Border/Distribution:** 1x 3560-24PS (Hospital Router) - handles inter-VLAN routing
- **Core:** 3x 2960-24TT (North Core, Data Center Core, South Core)
- **Edge:** 3x 2960-24TT (North Wing, South Wing, Counseling Center)
- **Servers:** DNS (10.9.1.20) and DHCP (10.9.1.10) connected to Data Center Core

### Subnetting Design

**Requirements → Subnet Size:**
```
Default (150 IPs)    → /24 (255.255.255.0) = 254 usable
Clinic (300 IPs)     → /23 (255.255.254.0) = 510 usable
Visitor (300 IPs)    → /23 (255.255.254.0) = 510 usable
Office (300 IPs)     → /23 (255.255.254.0) = 510 usable
Counseling (150 IPs) → /24 (255.255.255.0) = 254 usable
```

**Subnet Allocation:**
```
VLAN 1  (Default):    10.9.1.0/24
VLAN 10 (Clinic):     10.9.10.0/23
VLAN 20 (Visitor):    10.9.20.0/23
VLAN 30 (Office):     10.9.30.0/23
VLAN 40 (Counseling): 10.9.40.0/24
```

### Hospital Router Configuration (3560 MLS)

**Enable Routing & Create VLANs:**
```cisco
enable
configure terminal
hostname Hospital-Router

ip routing  # CRITICAL for inter-VLAN routing

vlan 1
 name Default
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit
```

**Configure VLAN Interfaces (SVIs):**
```cisco
interface vlan 1
 ip address 10.9.1.1 255.255.255.0
 no shutdown
exit

interface vlan 10
 ip address 10.9.10.1 255.255.254.0
 no shutdown
exit

interface vlan 20
 ip address 10.9.20.1 255.255.254.0
 no shutdown
exit

interface vlan 30
 ip address 10.9.30.1 255.255.254.0
 no shutdown
exit

interface vlan 40
 ip address 10.9.40.1 255.255.255.0
 no shutdown
exit
```

**Configure Trunk Ports:**
```cisco
interface range fastEthernet 0/1-3
 switchport mode trunk
 no shutdown
exit
```

**Add DHCP Helpers:**
```cisco
interface vlan 10
 ip helper-address 10.9.1.10
interface vlan 20
 ip helper-address 10.9.1.10
interface vlan 30
 ip helper-address 10.9.1.10
interface vlan 40
 ip helper-address 10.9.1.10
exit
```

**Save Configuration:**
```cisco
end
write memory
```

### Core Switch Configuration (2960)

**Template for All Core Switches:**
```cisco
enable
configure terminal
hostname [North-Core|Data-Center-Core|South-Core]

# Create all VLANs
vlan 1
 name Default
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
vlan 40
 name Counseling
exit

# Trunk to Hospital Router (uplink)
interface fastEthernet 0/1
 switchport mode trunk
 no shutdown
exit

# Trunk to Edge Switch(es) (downlink)
interface fastEthernet 0/2
 switchport mode trunk
 no shutdown
exit

# South Core has TWO edge switches
interface fastEthernet 0/3
 switchport mode trunk
 no shutdown
exit

end
write memory
```

**Data Center Core - Server Connections:**
```cisco
# Ports for DNS and DHCP servers (VLAN 1)
interface range fastEthernet 0/2-3
 switchport mode access
 switchport access vlan 1
 spanning-tree portfast
 no shutdown
exit
```

### Edge Switch Configuration (2960)

**North Wing & South Wing Template:**
```cisco
enable
configure terminal
hostname [North-Wing|South-Wing]

# Create VLANs
vlan 1
 name Default
vlan 10
 name Clinic
vlan 20
 name Visitor
vlan 30
 name Office
exit

# Trunk to Core
interface fastEthernet 0/1
 switchport mode trunk
 no shutdown
exit

# Clinic VLAN - 6 ports
interface range fastEthernet 0/2-7
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
exit

# Visitor VLAN - 4 ports
interface range fastEthernet 0/8-11
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown
exit

# Office VLAN - 6 ports
interface range fastEthernet 0/12-17
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown
exit

end
write memory
```

**Counseling Center Switch:**
```cisco
enable
configure terminal
hostname Counseling-Center

vlan 1
 name Default
vlan 40
 name Counseling
exit

# Trunk to South Core
interface fastEthernet 0/1
 switchport mode trunk
 no shutdown
exit

# Counseling VLAN ports
interface range fastEthernet 0/2-13
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
 no shutdown
exit

end
write memory
```

### DNS Server Configuration

**Static IP Assignment:**
```
Desktop → IP Configuration → Static
IP Address: 10.9.1.20
Subnet Mask: 255.255.255.0
Default Gateway: 10.9.1.1
```

**Enable DNS Service:**
```
Services → DNS → Service: ON
```

**Add DNS Records:**
```
Name: ns.nine.com       Address: 10.9.1.20    [Add]
Name: dhcp.nine.com     Address: 10.9.1.10    [Add]
```

### Verification Commands

**Check VLAN Configuration:**
```cisco
show vlan brief
```

**Check Trunk Ports:**
```cisco
show interfaces trunk
```

**Check IP Routing:**
```cisco
show ip route
show ip interface brief
```

**Check Running Configuration:**
```cisco
show running-config
show running-config | include helper
show running-config | section vlan
```

**Check Spanning Tree:**
```cisco
show spanning-tree
```

### Client PC Testing

**Enable DHCP:**
```
Desktop → IP Configuration → DHCP
```

**Test Connectivity:**
```
Desktop → Command Prompt

ipconfig                    # View IP configuration
ipconfig /release          # Release DHCP lease
ipconfig /renew            # Renew DHCP lease
ping 10.9.1.10             # Ping DHCP server
ping 10.9.1.20             # Ping DNS server
ping 10.9.30.100           # Ping PC in different VLAN
nslookup dhcp.nine.com     # Test DNS resolution
nslookup ns.nine.com
```

### Issues Encountered & Resolutions

**Issue 1: DHCP Max Users Set Too Low**
- **Problem:** Initially set to 100 when requirement was 300
- **Impact:** Only first 100 devices would get IP addresses
- **Solution:** Set Max Users = actual requirement (300 for Clinic/Visitor/Office, 150 for Counseling)
- **Command:** Remove pool and re-add with correct value in PT

**Issue 2: Inter-VLAN Routing Not Working**
- **Problem:** PCs in different VLANs couldn't ping each other
- **Troubleshooting Steps:**
```cisco
  show ip route              # Check if VLAN networks appear
  show ip interface brief    # Check VLAN interfaces are up/up
  show running-config | include ip routing
```
- **Solution:** Verify `ip routing` enabled on Hospital Router
- **Additional Check:** Ensure all VLAN interfaces have `no shutdown`

**Issue 3: DHCP Not Working Across VLANs**
- **Problem:** Clients in VLANs 10/20/30/40 not getting DHCP addresses
- **Cause:** Missing `ip helper-address` on VLAN interfaces
- **Solution:** Add helper address to EACH VLAN interface
- **Verification:** `show running-config | include helper` (should see 4 entries)

**Issue 4: Trunk Not Passing VLANs**
- **Problem:** VLANs not working on edge switches
- **Troubleshooting:**
```cisco
  show interfaces trunk                # Check which VLANs allowed
  show interfaces fastEthernet 0/1     # Check port status
```
- **Solution:** Verify VLANs created on BOTH sides of trunk
- **Best Practice:** Create VLANs before configuring trunks

**Issue 5: DNS Not Resolving**
- **Problem:** `nslookup` returns "can't find..."
- **Troubleshooting Steps:**
  1. Check DNS server IP (Services → DNS → Service ON)
  2. Verify DNS records added correctly
  3. Check PC received DNS server via DHCP (`ipconfig`)
  4. Ping DNS server IP directly
- **Solution:** Ensure DHCP pools include DNS server field (10.9.1.20)
