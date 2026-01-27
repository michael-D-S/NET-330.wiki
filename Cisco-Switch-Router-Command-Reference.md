## Navigating Cisco IOS Modes

| Mode | Prompt | Command to Enter |
|------|--------|------------------|
| Privileged EXEC | `Switch#` | `enable` |
| Global Config | `Switch(config)#` | `configure terminal` or `conf t` |
| Interface Config | `Switch(config-if)#` | `interface <interface-name>` |
| Interface Range Config | `Switch(config-if-range)#` | `interface range <range>` |
| VLAN Config | `Switch(config-vlan)#` | `vlan <vlan-id>` |

**Navigation:**
- `exit` - Move back one level

---

## Creating VLANs

| Command | Use |
|---------|-----|
| `vlan 10` | Create VLAN 10 |
| `name SALES` | Name the VLAN |
| `no vlan 10` | Delete VLAN 10 |
| `show vlan brief` | Display all VLANs |
| `show vlan id 10` | Display specific VLAN |

**Example:**
```
Switch(config)# vlan 10
Switch(config-vlan)# name SALES
Switch(config-vlan)# exit
```

---

## Configuring Access and Trunk Ports

### Access Port Commands

| Command | Use |
|---------|-----|
| `switchport mode access` | Set port to access mode |
| `switchport access vlan 10` | Assign port to VLAN 10 |
| `spanning-tree portfast` | Enable fast transition (end devices only) |
| `no shutdown` | Enable the interface |

**Example:**
```
Switch(config)# interface gigabitethernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# no shutdown
```

### Trunk Port Commands

| Command | Use |
|---------|-----|
| `switchport mode trunk` | Set port to trunk mode |
| `switchport trunk encapsulation dot1q` | Set 802.1Q encapsulation |
| `switchport trunk native vlan 99` | Set native VLAN |
| `switchport trunk allowed vlan 10,20,30` | Specify allowed VLANs |
| `switchport trunk allowed vlan add 40` | Add VLAN to trunk |
| `switchport trunk allowed vlan remove 30` | Remove VLAN from trunk |

**Example:**
```
Switch(config)# interface gigabitethernet 0/24
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20,30
Switch(config-if)# no shutdown
```

**Verification:**
- `show interfaces status` - Show port status
- `show interfaces trunk` - Show trunk information
- `show vlan brief` - Show VLAN assignments

---

## Configuring Interface Ranges

| Command | Use |
|---------|-----|
| `interface range gi0/1 - 12` | Select contiguous interfaces |
| `interface range gi0/1 - 4, gi0/10 - 12` | Select non-contiguous interfaces |
| `interface range fa0/1 - 24, gi0/1 - 2` | Select different interface types |

**Examples:**

**Multiple Access Ports:**
```
Switch(config)# interface range gigabitethernet 0/1 - 12
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 10
Switch(config-if-range)# no shutdown
```

**Multiple Trunk Ports:**
```
Switch(config)# interface range gigabitethernet 0/23 - 24
Switch(config-if-range)# switchport mode trunk
Switch(config-if-range)# switchport trunk allowed vlan 10,20,30
Switch(config-if-range)# no shutdown
```

---

## Console Connection Settings

- Baud: 9600
- Data bits: 8
- Parity: None
- Stop bits: 1
- Flow control: Xon/Xoff

---

## Save Configuration

| Command | Use |
|---------|-----|
| `copy running-config startup-config` | Save configuration |
| `write memory` | Save configuration (short) |

---

## Multi-Layer Switch Routing

| Command | Use |
|---------|-----|
| `ip routing` | Enable routing |
| `interface vlan 100` | Configure VLAN interface |
| `ip address 10.25.100.1 255.255.255.0` | Set VLAN gateway IP |

---

## Router Interface

| Command | Use |
|---------|-----|
| `interface fastethernet 0/0` | Enter interface config |
| `ip address 192.168.1.1 255.255.255.0` | Set IP address |
| `no shutdown` | Enable interface |

---

## Password Recovery - Router

```
rommon> confreg 0x2142
rommon> reset
Router# copy startup-config running-config
Router(config)# enable secret NewPassword
Router(config)# config-register 0x2102
Router# copy running-config startup-config
```

---

## Password Recovery - Switch

1. Unplug power
2. Hold Mode button, reconnect power
3. Release after 15 seconds

---

## Factory Reset

**Router:**
```
rommon> confreg 0x2142
rommon> reset
Router# write erase
Router# reload
```

**Switch:**
```
Switch# write erase
Switch# delete vlan.dat
Switch# reload
```