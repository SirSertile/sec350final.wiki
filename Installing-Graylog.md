# Summary
## Installing Graylog via Yum 
* Install prerequisites
  - ```yum install java-1.8.0-openjdk-headless.x86_64```
* Add the mongodb repository 
  - ```wget https://raw.githubusercontent.com/SirSertile/sec350final/main/mongodb-org-4.4.repo```
  - Move this file to /etc/yum.repos.d/
* Install mongodb
  - ```yum install -y mongodb-org```
* Add the graylog repository config and install graylog 
```
sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.0-repository_latest.rpm
sudo yum update && sudo yum install graylog-server
```
* Follow the instructions in /etc/graylog/server/server.conf
* Use the sha256sum command to generate a password for the password
* Set http_bind_address to the address of log01
* Use firewall-cmd to open port 9000
* Enable and restart the graylog-server service. 