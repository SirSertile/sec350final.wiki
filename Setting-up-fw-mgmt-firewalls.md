# Initial setup of zones and firewalls
* This will set up all firewalls for the MGMT and LAN interfaces. This will lock down all traffic. 
## Configure Zones
* Set zone-policies for the appropriate interfaces 
```
set zone-policy zone LAN interface eth0
set zone-policy zone MGMT interface eth1
```
## Creating MGMT-LAN firewalls
* Run these commands
```
set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT
set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN
```
## Creating Rules for LAN-to-MGMT
* Rule 1
  - Allow established connections
```
set firewall name LAN-to-MGMT rule 1 action accept
set firewall name LAN-to-MGMT rule 1 state established enable
```
* Rule 10
  - Allow packets to reach OSSEC server
  - Allow packets going to 10.0.5.10
  - Allow packets that are going to port 1514/udp
```
set firewall name LAN-to-MGMT rule 10 action accept
set firewall name LAN-to-MGMT rule 10 destination address 10.0.5.10
set firewall name LAN-to-MGMT rule 10 destination port 1514
set firewall name LAN-to-MGMT rule 10 protocol udp
set firewall name LAN-to-MGMT rule 10 description "Allows secure transmissions of logs to the OSSEC server
```
## Creating Rules for MGMT-to-LAN
* Rule 1
  - Allow all connections
```
set firewall name MGMT-to-LAN rule 1 action accept
```