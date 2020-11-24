# Summary
## Basic Setup
* Change the hostname to web01
* Make sure web01 is on the DMZ network
* Change the network information
  - IP: 10.0.10.10/24
  - Default Gateway: 10.0.10.2
  - Default DNS: 10.0.10.2
* Create a custom sudo user
## Installing and creating a webpage
* To do this, you may need to make an allow all traffic rule on the DMZ-to-WAN zone on fw-edge
* You may also need to make a NAT rule to allow the server to communicate out
* Make sure to update yum 
* Install httpd with yum 
  - ```yum -y install httpd```
* Create an index.html page at /var/www/html
* Enable and then restart httpd as a service
  - ```systemctl enable httpd```
  - ```systemctl restart httpd```
## Opening firewall
* Add port 80/tcp to the firewall and reload it
  - ```firewall-cmd --add-port=80/tcp --permanent```
  - ```firewall-cmd --reload```
