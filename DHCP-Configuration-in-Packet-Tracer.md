Name: Michael Sargent 

Date: 2/2/2026  

Lab: NET-330 Module 3 - DHCP Server Configuration

---

## Objective

Configure a centralized DHCP server to automatically assign IP addresses to devices across multiple VLANs.

---

## DHCP Server Configuration

### Server Information

- **Server Name:** DHCP-01
- **IP Address:** 10.34.100.10
- **Location:** VLAN 1 (Management)

### DHCP Pools Created

| Pool Name | VLAN | Gateway | Start IP | Subnet Mask | Max Users |
|-----------|------|---------|----------|-------------|-----------|
| serverPool | 1 (Mgmt) | 10.34.100.1 | 10.34.100.100 | 255.255.255.0 | 50 |
| FacStaff-Pool | 100 | 10.34.1.1 | 10.34.1.100 | 255.255.255.0 | 100 |
| Student-Pool | 110 | 10.34.2.1 | 10.34.2.100 | 255.255.254.0 | 400 |
| Lab1-Pool | 130 | 10.34.12.1 | 10.34.12.20 | 255.255.255.192 | 40 |
| Lab2-Pool | 140 | 10.34.12.65 | 10.34.12.84 | 255.255.255.192 | 40 |

### Steps to Create DHCP Pools

1. Click DHCP-01 → Services tab → DHCP
2. Toggle Service to **ON**
3. Configure serverPool with Management VLAN settings
4. Click "Add" to create new pools for other VLANs
5. Enter pool name, gateway, start IP, subnet mask, and max users
6. Save each pool

---

## IP Helper-Address Configuration

### What is IP Helper-Address?

Commands configured on router/switch VLAN interfaces to forward DHCP broadcast requests to the DHCP server on a different VLAN.

### Why Needed?

DHCP uses broadcasts. Routers don't forward broadcasts by default. IP helper-address converts broadcasts to unicast and forwards them to the DHCP server.

### Commands Used (on East-Core-Switch)
```
enable
configure terminal
interface vlan 100
ip helper-address 10.34.100.10
exit
interface vlan 110
ip helper-address 10.34.100.10
exit
interface vlan 130
ip helper-address 10.34.100.10
exit
interface vlan 140
ip helper-address 10.34.100.10
exit
exit
write memory
```

### Verification
```
show running-config | include helper
```

Should show 4 lines (one for each client VLAN).

---

## Client Configuration

### Process

1. Click on each device (PC/Laptop)
2. Go to Desktop → IP Configuration
3. Change from **Static** to **DHCP**
4. Wait for IP assignment

### Results

- FacStaff devices: Received IPs in 10.34.1.100-199 range ✓
- Student devices: Received IPs in 10.34.2.100+ range ✓
- Lab1 devices: Received IPs in 10.34.12.20+ range ✓
- Lab2 devices: Received IPs in 10.34.12.84+ range ✓

---

## Testing & Verification

### Connectivity Tests Performed
```
ping 10.34.100.10    (DHCP server) - SUCCESS
ping [gateway-ip]    (local gateway) - SUCCESS
ping [other-vlan-ip] (cross-VLAN) - SUCCESS
```

All devices can communicate across VLANs successfully.

---

## Key Concepts

### Creating DHCP Pools

- Access: Server → Services → DHCP
- Create pool, configure gateway, start IP, subnet mask, max users
- Gateway must match VLAN interface IP on router
- Subnet mask must exactly match VLAN subnet

### Working with serverPool

- Default pool that cannot be deleted
- Used for Management VLAN (VLAN 1)
- Configure like any other pool

### IP Helper-Address

- Applied to VLAN interfaces (not physical ports)
- Syntax: `ip helper-address [DHCP-server-IP]`
- Required on ALL client VLANs (not server VLAN)
- Must save with `write memory`

---

### Common Mistakes to Avoid

- Forgetting to turn DHCP Service ON
- Wrong subnet mask (Student /23, Labs /26)
- Forgetting ip helper-address on one VLAN
- Not saving configuration

---

## Important Commands Reference

### Router Commands
```
configure terminal
interface vlan [number]
ip helper-address [dhcp-server-ip]
exit
write memory
```

### Client Commands
```
ipconfig              (view IP configuration)
ipconfig /release     (release DHCP lease)
ipconfig /renew       (request new IP)
```

### Verification
```
show running-config | include helper
show ip interface brief
```