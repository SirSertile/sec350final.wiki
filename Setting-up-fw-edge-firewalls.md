# Initial setup of zones and firewalls
* This will set up all firewalls for the WAN, DMZ, and LAN interfaces. This will lock down all traffic. 
## Configure Zones
* Set zone-policies for the appropriate interfaces 
```
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2
```
## Creating DMZ-WAN firewalls
* Run these commands
```
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN
```
## Creating DMZ-LAN firewalls
* Run these commands
```
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ
set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN
```
## Creating LAN-WAN firewalls
* Run these commands
```
set zone-policy zone WAN from LAN firewall name LAN-to-WAN
set zone-policy zone LAN from WAN firewall name WAN-to-LAN
```
## Setting up default rules
* VyOS will be unable to commit and save until you set a default action for each of the firewalls. We are setting the default action to drop
* Repeat this process for each of the firewalls
```
set firewall name (firewall name) default-action drop
set firewall name (firewall name) enable-default-log
```
* Commit and save