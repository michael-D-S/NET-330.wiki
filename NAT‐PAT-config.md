# Configuring PAT

ALL IPs USED WITHIN THIS TECH JOURNAL ARE FOR EXAMPLE PURPOSES ONLY!

Refer to [NAT Config](https://github.com/michael-D-S/NET-330/wiki/NAT-Configuration), for the basic config of the interfaces and routers for NAT.
 
Define "Inside" and "Outside" interfaces See [NAT Config](https://github.com/michael-D-S/NET-330/wiki/NAT-Configuration)

Create Address Pool named "test" for the Public IP addresses that 192.168 clients can use. It only has 1 IP in the pool (30.0.0.120)
```
R1(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0
```
Create an access-list that defines which internal IP's can use the Public IP pool test
```
R1(config)#access-list 1 permit 192.168.0.0 0.0.0.255
```
Assign pool and access rule to interface with nat statement - basically saying that access-list 1 (192.168 addresses) can be translated to the PAT IP' from pool "test" when going from the "inside" to "outside". Overload states that the IP can be used by many (up to 64,000) clients.
```
R1(config)#ip nat inside source list 1 pool test overload
```

 If PAT is working, you should be able to connect the web service on the server from the browser on multiple PC's

To verify PAT, go to R1 and use this sh ip nat translations command.  It show how TCP ports are used to track connections in the  NAT Table _similar to the example below_:
```
R1#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 30.0.0.120:1        192.168.0.7:1      20.0.0.2:1         20.0.0.2:1
icmp 30.0.0.120:2        192.168.0.7:2      20.0.0.2:2         20.0.0.2:2
icmp 30.0.0.120:3        192.168.0.7:3      20.0.0.2:3         20.0.0.2:3
icmp 30.0.0.120:4        192.168.0.7:4      20.0.0.2:4         20.0.0.2:4
```