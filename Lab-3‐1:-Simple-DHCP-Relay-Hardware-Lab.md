Michael Sargent
NET-330, 1/29/2026

-----
#  Lab 3-1 DHCP Relay
-----
`Overview:`

Lab 3-1 DHCP Relay
Reconfigured the previous networking structure of the Router, Skiff and Foster switches and the Skiff server, to have the Skiff server host DHCP and configure leases for the Foster workstation.
## Trouble Shooting:

- Skiff server remained connected to internet instead of Router
- Ensure the correct interfaces are configured with the proper subnets
- IPhelper was set to the wrong interface and required reconfiguration
- Permanent configuration for DHCP
- Fix time drift

### Useful commands:
- Edit /etc/NetworkManager/NetworkManager.conf and set managed=true.

```sudo systemctl restart NetworkManager```
```
Router> enable
Router# configure terminal
Router(config)# interface FastEthernet 0/X
Router(config-if)# ip helper-address 10.1.1.50  ! IP of the DHCP server
Router(config-if)# exit
```
```
sudo timedatectl set-ntp true
```


