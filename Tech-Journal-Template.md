Michael Sargent
NET-330, 1/15/2026

-----
#  Lab 1-1: Simple Network Hardware lab ,Tech Journal
-----
`Overview:`
This Lab was an introduction to using cisco routers in a hardware environment in order for two devices a Laptop and Server to ping one another over switches and a single router. We uses a CISCO 1841 router and NETGEAR switches. we hosted KALI Linux on the two client machines, screenshots of configuration and pings are found below.

## Screenshots:
<img width="539" height="500" alt="image" src="https://github.com/user-attachments/assets/13149b30-2895-464b-b4b9-1bad5fb16dbd" />

<img width="613" height="478" alt="image" src="https://github.com/user-attachments/assets/ddd837ad-0c8b-46fd-89ba-806c4fd7c67a" />

<img width="554" height="239" alt="image" src="https://github.com/user-attachments/assets/aede97e3-5966-47d5-a543-cb14b1bd1913" />

<img width="620" height="273" alt="image" src="https://github.com/user-attachments/assets/eee37491-106b-44aa-be69-ccd3a4b32e72" />


## Trouble Shooting:

Issues:
- There was an issue with putty where the session was configured but the session had to be switched to serial mode before the connection would work. 
- The first issue we encountered was attempting to run the ``` copy running-config startup-config ``` from  ``` Router(config)# ```. This issue was resolved by exiting from ``` (config) ``` and running the command from Router#. 
- Unable to ping the router from either machine. This issue was due to not turning on the ports for the ethernets on the router. After configuring the FastEthernets on the router they needed to be turned on. Without doing that they are administratively down. 
- The next issue we ran into was that we could not ping 192.168.3.10(laptop), this issue was due to cabling. The ethernet between the switch and the laptop was not properly connected. Fixing this connection solved the issue.



### Useful commands:

``` Router> enable
Router# configure terminal
Router(config)# interface [interface-name]
Router(config-if)# ip address [ip-address] [subnet-mask]
Router(config-if)# no shutdown
Router(config-if)# end
Router# write memory

How to reset a Cisco Router Password.

- Have Putty or some other terminal program running on port connected to the router console cable
- As router starts to boot send a break signal (Ctrl-Break on Putty)
- This should put the router in ROMMON mode. 
- Type ``` confreg 0x2142 ```  This sets a bit in the router to bypass the startup configuration
- Type ``` reset ``` to reboot the router. 
- Respond ``` no ``` to all startup questions
- Type ``` enable ``` to get into privileged mode
- Get the startup configuration into memory: ``` copy startup-config running-config ```
- Enter configuration mode by typing: ``` configure terminal ```
- Set a password by typing enable secret aSecretPassword
- Put the configuration register back to boot from startup:``` config-register 0x2102 ```
- Save your password:``` copy running-config startup-config ```
- You can now reboot or restart your router.


