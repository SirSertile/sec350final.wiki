# Summary
## Installing Graylog via Yum 
* Install prerequisites
  - ```yum install java-1.8.0-openjdk-headless.x86_64```
* Add the mongodb repository 
  - ```wget https://raw.githubusercontent.com/SirSertile/sec350final/main/mongodb-org-4.4.repo```
  - Move this file to /etc/yum.repos.d/
* Install mongodb
  - ```yum install -y mongodb-org```
* Enable and start mongodb 
* Add the graylog repository config and install graylog 
```
sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.0-repository_latest.rpm
sudo yum update && sudo yum install graylog-server
```
### Generating a password
* Add the epel-release repo
  - ```yum install -y epel-release```
* Install pwgen 
  - ```yum install -y pwgen```
* Generate a password. This goes into the password_secret filed
  - ```pwgen -N 1 -s 96```
* Create a hash of a new password. This goes into the root_password_sha2
  - ```echo -n (password) | shasum -a 256```
* Set http_bind_address to the address of log01
* Use firewall-cmd to open port 9000
* Enable and restart the graylog-server service. 
### Selinux
* Install policycoreutils-python
  - ```yum install -y policycoreutils-python```
* Run these commands to allow graylog to work
```
sudo setsebool -P httpd_can_network_connect 1
sudo semanage port -a -t http_port_t -p tcp 9000
sudo semanage port -a -t mongod_port_t -p tcp 27017
```
