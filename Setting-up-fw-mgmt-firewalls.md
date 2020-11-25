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
## Creating Rules for MGMT-to-LAN
* Rule 1
  - Allow all connections
```
set firewall name MGMT-to-LAN rule 1 action accept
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
### Opening ports in LAN-to-MGMT for a DC
* Open the following ports/protocols with the destination IP of 10.0.5.20
  - TCP/UDP port 88 for Kerberos
  - TCP port 135 for Kerberos 
  - TCP port 139 for NetBIOS Session Service 
  - TCP port 389 for LDAP
  - TCP port 455 for SMB and Net Logon
  - UDP port 53 for DNS
  - TCP/UDP port 464 for Kerberos Password Changes
  - TCP ports 5000-6000
* To specify TCP/UDP, user ```tcp_udp```
* Pages used for reference
  - [aventistech](https://www.aventistech.com/2020/02/firewall-ports-required-to-join-ad-domain/)
  - [Windows Manual](https://docs.microsoft.com/en-us/troubleshoot/windows-server/identity/config-firewall-for-ad-domains-and-trusts) 