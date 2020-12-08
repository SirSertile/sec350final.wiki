# Summary
## Setting up rsyslog on OSSEC Server
* Edit /etc/rsyslog.conf and comment out the lines referring to UDP/TCP reception
* Pull down the config file to the log server
  - ```wget -c https://raw.githubusercontent.com/SirSertile/sec350final/main/rsyslog.conf```
* Put this file in /etc/rsyslog.d/
* Restart the rsyslog service.
## Setting up firewalls to send firewall block events to OSSEC Server
* Start by allowing rsyslog logs to go to your log server
* Allow traffic on 514/udp going to 10.0.5.10 to traverse LAN-to-MGMT
* Allow traffic on 514/udp going to 10.0.5.10 to traverse DMZ-to-LAN
* Run this command on each firewall to send firewall block logs to our log server
  - ```set system syslog host 10.0.5.10 facility kern level debug```
