# The master table
```
 1.  1.   1.   1.   1.   1.    1.    1.
 128 64   32   16   8    4     2.    1
 128 192. 224  240. 248. 252.  254   255

1111 1111 = 255
1000 0000 = 128
1100 0000 = 192
1110 0000 = 224
1111 0000 = 240

```

# Directed Broadcast
- 172.16.255.255

# Local Broadcast
- 255.255.255.255

# VLAN to VLAN DHCP
- special config is needed. DHCP relay is required.

# Loopback - 16 million IPs lost!!
IPv4:127.0.0.0/8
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

# Terminal Emunator
- https://www.putty.org/
- serial port - 