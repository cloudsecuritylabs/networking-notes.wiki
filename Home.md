# Directed Broadcast
- 172.16.255.255

# Local Broadcast
- 255.255.255.255

# VLAN to VLAN DHCP
- special config is needed. DHCP relay is required.

# Loopback - 16 million IPs lost!!
IPv4:127.0.0.0/16
IPv6::1

# Loopback interface is completely diffrent (associated with Routers / switches)
10.1.1.1/32

# Switch - show mac address
```
Switch>en
Switch#show mac address-table 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0001.4227.44ee    DYNAMIC     Gig1/0/1
   1    00d0.bc80.bddb    DYNAMIC     Gig1/0/2
```
