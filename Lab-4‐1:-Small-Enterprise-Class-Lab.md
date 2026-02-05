Michael Sargent
NET-330
2/5/2026

Lab 4-1: Small Enterprise Class Lab

Notes/Tech:

Equipment used:
1 Cisco Router
2 Cisco Switches (3750’s
3 Power Cables
1 Console Cable
4 Ethernet Cables
3 Workstations
1 to Console into switches and have Canvas/Lab materials
2 to boot to kali with USB tokens - they will be your Clinic and Admin PCs
Overview: 

Assigned IP’s to the West network within the larger network scheme. Configured three switches, one to act as a multi layer switch/router, and two to act as normal router having trunk port to direct traffic to the “Router” which hosts the Vlans and gateways. The end goal is to enable Vlan communication between them.

Issues:
-  First tried to use the Netgear switches, these required a proprietary application installation to set up the switches. So we switched to the catalyst switches. 
- We then ran into an issue of not being able to console into one of the catalyst switches. To fix this we got a different catalyst switch. 
-  When consoling into the first switch there was a password set on the switch. To fix this we had to reset the password using the following steps:
`Hold the “mode” button on the switch and power it on (plug it in)
After about 15 seconds there was an output similar to:
The system has been interrupted prior to initializing the
flash filesystem.  The following commands will initialize
the flash filesystem, and finish loading the operating'
system software:
flash_init
load_helper
boot
- Switch:
The switch is now in recovery mode. The “flash” will need to be mounted so that the conf files can be worked with. Type the command “flash_init” - this will initialize (aka mount) the flash file system.
Once initialized use the command “dir flash:” to see the contents of flash
From here the configuration and Vlan database can be deleted using the following commands:
del flash:config.text
del flash:vlan.dat
NOTE: on catalyst switches, these are synched with the configuration files on NVRAM - deleting them here will cause the switch to boot without startup-config. So it will boot to the factory-fresh default config
Type “boot” and the switch will boot to its factory fresh state. Type “N” for entering setup. 
- Another issue we ran into is that there was a pre-existing Vlan on the router. To fix this we deleted all Vlans on the router, and rebuilt them.
 
Screenshots:

Deliverable 1:

<img width="685" height="509" alt="image" src="https://github.com/user-attachments/assets/6c4b54af-f40e-4ba5-bcb5-dde9479c6473" />

Router to Chris’ PC (West Clinic):

<img width="530" height="85" alt="image" src="https://github.com/user-attachments/assets/b89c34fa-34ae-45e6-ac06-d1a0db25ecab" />

Router to Michael’s PC (West Admin):

<img width="532" height="74" alt="image" src="https://github.com/user-attachments/assets/a4c6e184-6ffb-4ff5-9f19-cd6e30080724" />

Chris Switch (West Clinic):

<img width="463" height="291" alt="image" src="https://github.com/user-attachments/assets/1c33dd7b-6b32-49bd-8347-cd94f0cfd249" />

Michael’s switch (West Admin):

<img width="469" height="255" alt="image" src="https://github.com/user-attachments/assets/4e671e50-c2ea-4bee-abd3-6d68b651a5f0" />

Commands we used:

Setting VLANS on a router:
Router(config)# interface gigabitethernet 0/0.XXX <- VLAN
Router(config-subif)# encapsulation dot1Q XXX
Router(config-subif)# ip address 192.168.10.1 255.255.255.0
Router(config-subif)# exit

Setting VLANS on a switch (Access):
Switch> enable
Switch# configure terminal
Switch(config)# interface fastethernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan XX
Switch(config-if)# exit

Setting VLANS on a switch (Trunk):
Switch> enable
Switch# configure terminal
Switch(config)# interface gigabitethernet 0/1
Switch(config-if)# switchport trunk encapsulation dot1q
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan XXX,XXX,...
Switch(config-if)# no shutdown
Switch(config-if)# exit

Show VLANS on switch:
Switch# show vlan brief
Show Vlans on Router:
Router# show ip interface brief

How to wipe an interface on a router:
Router> enable
Router# configure terminal
Router(config)# default interface gigabitethernet 0/0

Console into Catalyst Switch using Putty (Copied from Lab)
Plug serial console cable (light blue) into USB port on Workstation
Open Device Manager to see what COM port it is using: 

<img width="323" height="348" alt="image" src="https://github.com/user-attachments/assets/ca755a5b-c6cc-457e-8931-9e82b6fd63f2" />

Connect cable to console port on switch
Power on switch (plug it in if not already running)
Open Putty on Workstation
Under Connection - Go to Serial and enter the following
Serial Line to Connect: COM port from Step 2
Bits per sec    :  9600 
Data bits       :     8 
Parity          :  none 
Stop bits       :     1 
Flow control    :  none

<img width="248" height="236" alt="image" src="https://github.com/user-attachments/assets/37b539fb-f479-48c4-a8a6-bd2bff44d2c5" />

Under Session - Select Serial and change the COM port to the # from Step 2: 

<img width="414" height="384" alt="image" src="https://github.com/user-attachments/assets/f9ba0421-9771-45b2-8e61-c749c3187663" />

Click Open - Hit Enter and you should have access!



