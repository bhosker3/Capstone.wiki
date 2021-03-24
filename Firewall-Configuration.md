## VyOS Firewall Host

### Set Hostname
```
* set system host-name Gateway
```
### Set System Name Server
```
* set system name-server 8.8.8.8
```

### Establish Static Route
```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
```

### Configure Interfaces
```
* set interfaces ethernet eth0 address 10.0.17.70/24
* set interfaces ethernet eth0 description "WAN" 

* set interfaces ethernet eth1 address 10.0.5.1/24
* set interfaces ethernet eth1 description "LAN"

* set interfaces ethernet eth2 address 10.0.4.1/24
* set interfaces ethernet eth2 description "DMZ" 

* set interfaces ethernet eth3 address 10.0.6.1/24
* set interfaces ethernet eth3 description "OPT" 

* set interfaces ethernet eth4 address 10.0.7.1/24
* set interfaces ethernet eth4 description "MGMT"
```

### Configure NAT
```
* set nat source rule 10 description "NAT FROM LAN TO WAN"
* set nat source rule 10 outbound-interface eth0
* set nat source rule 10 source address 10.0.5.0/24
* set nat source rule 10 translation address masquerade

* set nat source rule 15 description "NAT FROM DMZ TO WAN"
* set nat source rule 15 outbound-interface eth1
* set nat source rule 15 source address 10.0.4.0/24
* set nat source rule 15 translation address masquerade

* set nat source rule 20 description "NAT FROM OPT TO WAN"
* set nat source rule 20 outbound-interface eth2
* set nat source rule 20 source address 10.0.6.0/24
* set nat source rule 20 translation address masquerade

* set nat source rule 25 description "NAT FROM MGMT TO WAN"
* set nat source rule 25 outbound-interface eth3
* set nat source rule 25 source address 10.0.7.0/24
* set nat source rule 25 translation address masquerade
```

### Configure DNS
```
* set service dns forwarding allow-from 10.0.4.0/24
* set service dns forwarding listen-address 10.0.4.1

* set service dns forwarding allow-from 10.0.5.0/24
* set service dns forwarding listen-address 10.0.5.1

* set service dns forwarding allow-from 10.0.6.0/24
* set service dns forwarding listen-address 10.0.6.1

* set service dns forwarding allow-from 10.0.7.0/24
* set service dns forwarding listen-address 10.0.7.1

* set service dns forwarding allow-from 10.0.17.0/24
* set service dns forwarding listen-address 10.0.17.70

* set service dns forwarding system
```

### 
